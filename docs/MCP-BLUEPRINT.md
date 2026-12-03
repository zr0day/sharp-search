# Blueprint : construire un MCP server sur le modèle de sharp-search

> Rétro-ingénierie de `sharp-search` (v1.1.1) pour en extraire un modèle réutilisable.
> Principe directeur : **zéro SDK, zéro framework, stdlib uniquement** pour le protocole ; toute la
> valeur est dans les tools, le packaging Docker et le durcissement.

---

## 1. Vue d'ensemble

```
            stdio (JSON-RPC NDJSON)            ┌──────────── container (USER non-root) ────────────┐
 Agent  ◄──────────────────────────────────►   │ server.py  ── protocole MCP + registry de tools    │
 (Claude Code,   ou --http (POST /mcp)         │   │                                                 │
  Codex, Cursor)                               │   ├─ search ─► SearXNG (subprocess, 127.0.0.1:8888)│
                                               │   └─ fetch  ─► fetch.py (curl_cffi, SSRF guard)    │
                                               │                  └─► challenge (Deno sandbox)      │
                                               └────────────────────────────────────────────────────┘
```

| Fichier | Rôle | Réutilisable tel quel ? |
|---|---|---|
| `src/server.py` | Protocole MCP (JSON-RPC), registry `TOOLS`, dispatch, transports stdio + HTTP | **Oui** : c'est le squelette générique (~150 lignes hors logique métier) |
| `src/fetch.py` | Logique métier du tool `fetch` (HTTP, SSRF guard, HTML→Markdown) | Non, mais les patterns (pin IP, deadline globale, exceptions "agent-facing") oui |
| `challenge/challenge.mjs` | Exécution de JS non fiable dans happy-dom, compilé en binaire Deno sans permissions | Pattern "sandbox d'un composant à risque" |
| `searxng/settings.yml` | Config du backend embarqué | Pattern "backend tiers dans le même container, en loopback" |
| `Dockerfile` | Multi-stage : build du sandbox + image de base = le backend | Oui (structure) |
| `Makefile` | `build` / `test` (offline) / `check` (e2e) / `bots` (bench) | Oui |
| `tests/` | Unit offline `--network none`, e2e bash sur les 2 transports, bench | Oui (structure) |
| `server.json` + `.github/workflows/image.yml` | Publication GHCR multi-arch + MCP Registry via OIDC | Oui |

---

## 2. Le cœur : protocole MCP sans SDK

MCP = JSON-RPC 2.0. Un server "tools only" n'a besoin que de **4 méthodes** :

| Méthode | Réponse |
|---|---|
| `initialize` | `protocolVersion` (écho de celle du client), `capabilities: {tools: {}}`, `serverInfo` |
| `ping` | `{}` |
| `tools/list` | `{tools: TOOLS}` |
| `tools/call` | `{content: [{type: "text", text}], isError?}` |
| *notification* (pas d'`id`) | **aucune réponse** (`notifications/initialized` etc.) |
| autre | erreur `-32601 Method not found` |

Erreurs JSON-RPC : `-32700` (parse), `-32600` (pas un objet). Spec : <https://modelcontextprotocol.io/specification>.

### 2.1 Deux niveaux d'erreur — point clé

- **Erreur protocole** (JSON-RPC `error`) : méthode inconnue, JSON invalide.
- **Erreur de tool** (`result.isError: true` + message texte) : tout ce que l'**agent** doit lire pour corriger son appel.
  sharp-search définit `ToolError` / `Unreadable` : messages courts, actionnables, sans stacktrace.
  Toute autre exception → `traceback` sur **stderr** + message générique à l'agent.

```python
class ToolError(Exception):
    """An error message for the agent."""
```

### 2.2 Définition des tools : minimaliser le contexte

Le README mesure la taille des définitions de tools (974 chars pour 2 tools vs 49 861 pour Scrapling).
Chaque caractère de `description` est payé dans le contexte de l'agent à **chaque** session :

- 1 phrase de description, orientée usage ("Use fetch to read a page").
- `inputSchema` minimal, `required` explicite, defaults/bornes dans la description.
- `annotations: {readOnlyHint, openWorldHint}` pour que le client ajuste ses permissions.
- Arguments **validés et bornés côté serveur** (`number()`, `max(1, min(x, MAX))`), jamais confiance au schéma.

### 2.3 Sorties longues : pagination par offset

`fetch` tronque à `PAGE_CHARACTERS = 40000` et termine par
`[Characters 0-40000 of 123456. Use offset=40000 to continue]`. Les pages sont gardées dans un LRU
(`OrderedDict`, `KEPT_PAGES = 16`) pour qu'un `offset > 0` ne refetch pas. Pattern à reprendre pour
tout tool qui renvoie du volume (logs, dumps, résultats SQL).

---

## 3. Transports

### 3.1 stdio (défaut)

- Une ligne JSON par message (NDJSON) sur stdin/stdout.
- **stdout est sacré** : `protocol_output()` duplique le fd 1 pour le protocole puis redirige fd 1 → stderr,
  ainsi tout `print` ou sous-process (SearXNG) qui écrit sur stdout ne corrompt pas le flux.
- Concurrence : `ThreadPoolExecutor(8)` + lock d'écriture ; les réponses peuvent sortir dans le désordre (OK en JSON-RPC, corrélation par `id`).
- À l'EOF de stdin, le `with pool:` attend les appels en cours.

### 3.2 Streamable HTTP (`--http`)

Implémentation volontairement réduite : `POST /mcp` → une réponse JSON, **pas de SSE, pas de session**.

| Cas | Code |
|---|---|
| requête avec `id` | 200 + JSON |
| notification | 202 |
| `GET` / `DELETE` | 405 (`Allow: POST`) |
| path ≠ `/mcp` | 404 |
| `Origin` ≠ localhost | 403 (anti DNS-rebinding / CSRF navigateur) |
| body vide ou > 1 MiB | 400 |

> ⚠️ Pas d'authentification : écoute sur `0.0.0.0:8080` **dans** le container, à publier uniquement en
> `-p 127.0.0.1:8080:8080`. Pour exposer à distance : reverse proxy (Cloudflare Tunnel + Access, ou
> Traefik/Coolify + OAuth2/mTLS). Ne pas ajouter d'auth maison dans le server.

### 3.3 Signaux

PID 1 dans Docker ignore SIGTERM sans handler → `signal.signal(SIGTERM, lambda *_: os._exit(0))`.

---

## 4. Patterns de robustesse et sécurité

| Pattern | Implémentation sharp-search | À reprendre pour… |
|---|---|---|
| Limite de concurrence globale | `threading.BoundedSemaphore(4)` autour de `call_tool` (budget RAM chiffré en commentaire) | tout tool coûteux |
| Deadline globale, pas par requête | `deadline = monotonic() + 30`, propagée à chaque sous-requête et redirect | appels chaînés |
| Backend lazy + auto-restart | `start_engine()` sous lock, relancé si `poll() is not None`, retry 30 s sur `ConnectionRefused` | DB/service embarqué |
| Backend en loopback only | SearXNG sur `127.0.0.1`, secret aléatoire à chaque démarrage, redirects non suivis | idem |
| **Anti-SSRF** | résolution DNS → check `is_global` (+ IPv4-mapped, NAT64) → **pin de l'IP** dans curl (`CONNECT_TO`) → redirects suivis manuellement et re-vérifiés | tout tool qui prend une URL |
| Bornes I/O | `MAX_BYTES = 2 MiB`, `MAX_REDIRECTS = 5`, content-type texte only | tout input externe |
| Sandbox de code non fiable | JS exécuté dans un binaire `deno compile` **sans permission** (sauf 2 env vars), `ulimit -d` + timeout 10 s via `/bin/sh -c 'ulimit … && exec'` | parsers/exécution de contenu tiers |
| Feature flags CLI | `--no-fallbacks`, `--http` ; arguments inconnus → usage + exit | options de comportement |
| Runtime non-root | `USER searxng` | toujours |

Durcissement runtime recommandé (repris du README) :

```bash
docker run -i --rm --read-only --tmpfs /tmp --cap-drop ALL --security-opt no-new-privileges --memory 512m <image>
```

---

## 5. Packaging Docker

```dockerfile
# Stage 1 : composant compilé (ici le sandbox Deno), cross-compilé pour TARGETARCH
FROM --platform=$BUILDPLATFORM denoland/deno:2.9.8 AS challenge
ARG TARGETARCH
...
RUN deno compile --frozen --no-prompt --target "$target" --allow-env=... --output challenge challenge.mjs

# Stage 2 : on part de l'image du backend (SearXNG) → son venv Python fournit déjà lxml, curl_cffi…
FROM searxng/searxng:<tag-daté>
LABEL io.modelcontextprotocol.server.name="io.github.<owner>/<name>"   # exigé par le MCP Registry
COPY --from=challenge /build/challenge /app/challenge
COPY src/*.py /app/
USER searxng
ENTRYPOINT ["/usr/local/searxng/.venv/bin/python", "/app/server.py"]
```

Choix notables :
- **Réutiliser l'image du backend comme base** : pas de second runtime Python, image 376 MB.
- Tags **pinnés** (deno, searxng daté, `--frozen` sur le lockfile).
- `ENTRYPOINT` sans shell → les args `docker run … --http` passent directement au server.

---

## 6. Tests

| Cible | Où | Réseau | Contenu |
|---|---|---|---|
| `make test` | dans l'image, `--network none` | ❌ | unittest : protocole, parsing, SSRF, limites sandbox ; backends mockés (`mock.patch.object(server, "searxng", …)`) et serveur HTTP local |
| `make check` | host, `tests/check.sh` | ✅ | e2e stdio **et** HTTP via vrais messages JSON-RPC : "stdout ne contient que du JSON-RPC", rejet IP privée, 405/403/202 |
| `make bots` | dans l'image | ✅ | benchmark de taux de réussite sur sites réels |

Le point clé : `server.answer(message)` est une **fonction pure** (dict → dict), donc testable sans transport :

```python
server.answer({"jsonrpc": "2.0", "id": 1, "method": "tools/call", "params": {"name": "x", "arguments": {}}})
```

---

## 7. CI/CD et publication

Sur tag `v*` (`.github/workflows/image.yml`) :
1. `make test` (avant buildx, sinon l'image n'est pas chargée localement).
2. Build multi-arch `linux/amd64,linux/arm64`, push GHCR, tags semver `X.Y.Z`, `X.Y`, `X` (cache GHA).
3. Job `registry` : télécharge `mcp-publisher`, **vérifie sa signature cosign**, patche `server.json`
   (version + image) depuis le tag, `login github-oidc` (pas de secret), `publish`.

`server.json` (schéma officiel) déclare un package `registryType: oci`, `transport: stdio`.

Installation côté client :

```bash
claude mcp add -s user <name> -- docker run -i --rm --pull=always ghcr.io/<owner>/<name>
```

---

## 8. Template pour un nouveau MCP

### 8.1 Arborescence

```
my-mcp/
├── src/
│   ├── server.py          # copie du squelette ci-dessous
│   └── backend.py         # logique métier, exception Unreadable/ToolError
├── tests/
│   ├── test.py            # offline
│   └── check.sh           # e2e stdio + http
├── Dockerfile
├── Makefile
├── server.json
└── .github/workflows/image.yml
```

### 8.2 `src/server.py` — squelette générique

```python
"""MCP server: <description>. Usage: server.py [--http]"""
import json, os, signal, sys, threading, traceback, urllib.parse
from concurrent.futures import ThreadPoolExecutor
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

NAME, VERSION = "my-mcp", "0.1.0"
HTTP_PORT, MAX_BODY = 8080, 1 << 20
WORK = threading.BoundedSemaphore(4)
MAX_OUTPUT = 40000

TOOLS = [
    {
        "name": "lookup",
        "description": "Look up X by Y. Returns Z.",
        "inputSchema": {
            "type": "object",
            "properties": {"query": {"type": "string", "description": "What to look up"}},
            "required": ["query"],
        },
        "annotations": {"readOnlyHint": True, "openWorldHint": False},
    },
]


class ToolError(Exception):
    """An error message for the agent."""


def string(arguments, key):
    value = arguments.get(key)
    return value.strip() if isinstance(value, str) else ""


def number(value, default):
    return int(value) if isinstance(value, (int, float)) and not isinstance(value, bool) else default


# ---- Logique métier ---------------------------------------------------------

def lookup(query):
    if not query:
        raise ToolError("The query is empty")
    return f"result for {query}"


HANDLERS = {"lookup": lambda a: lookup(string(a, "query"))}


# ---- Protocole ----------------------------------------------------------------

def call_tool(name, arguments):
    handler = HANDLERS.get(name)
    if handler is None:
        raise ToolError(f"Unknown tool: {name}")
    text = handler(arguments)
    return text[:MAX_OUTPUT]


def answer(message):
    id = message.get("id")
    if id is None:
        return None  # notification
    params = message.get("params") if isinstance(message.get("params"), dict) else {}
    method = message.get("method")
    if method == "initialize":
        result = {"protocolVersion": params.get("protocolVersion") or "2025-11-25",
                  "capabilities": {"tools": {}}, "serverInfo": {"name": NAME, "version": VERSION}}
    elif method == "ping":
        result = {}
    elif method == "tools/list":
        result = {"tools": TOOLS}
    elif method == "tools/call":
        arguments = params.get("arguments") if isinstance(params.get("arguments"), dict) else {}
        try:
            with WORK:
                result = {"content": [{"type": "text", "text": call_tool(params.get("name"), arguments)}]}
        except Exception as error:
            if not isinstance(error, ToolError):
                traceback.print_exc()
                error = "internal error"
            result = {"content": [{"type": "text", "text": str(error)}], "isError": True}
    else:
        return {"jsonrpc": "2.0", "id": id, "error": {"code": -32601, "message": "Method not found"}}
    return {"jsonrpc": "2.0", "id": id, "result": result}


def answer_line(data):
    try:
        message = json.loads(data)
    except ValueError:
        return {"jsonrpc": "2.0", "id": None, "error": {"code": -32700, "message": "Parse error"}}
    if not isinstance(message, dict):
        return {"jsonrpc": "2.0", "id": None, "error": {"code": -32600, "message": "Invalid Request"}}
    return answer(message)


# ---- Transports ---------------------------------------------------------------

def serve_stdio():
    out = os.fdopen(os.dup(1), "w")
    os.dup2(2, 1)  # tout print/sous-process parasite part sur stderr
    lock = threading.Lock()

    def reply(line):
        message = answer_line(line)
        if message is not None:
            with lock:
                out.write(json.dumps(message) + "\n")
                out.flush()

    with ThreadPoolExecutor(max_workers=8) as pool:
        for line in sys.stdin.buffer:
            if line.strip():
                pool.submit(reply, line)


class Handler(BaseHTTPRequestHandler):
    protocol_version = "HTTP/1.1"

    def do_POST(self):
        if not self.allowed():
            return
        length = int(self.headers.get("content-length") or 0)
        if not 0 < length <= MAX_BODY:
            return self.send(400)
        message = answer_line(self.rfile.read(length))
        if message is None:
            return self.send(202)
        self.send(400 if message.get("id") is None else 200, json.dumps(message).encode())

    def do_GET(self):
        if self.allowed():
            self.send(405)

    do_DELETE = do_GET

    def allowed(self):
        origin = urllib.parse.urlsplit(self.headers.get("origin") or "http://localhost").hostname
        if self.path != "/mcp":
            self.send(404)
        elif origin not in ("localhost", "127.0.0.1", "::1"):
            self.send(403)
        else:
            return True
        return False

    def send(self, status, body=b""):
        self.send_response(status)
        if body:
            self.send_header("content-type", "application/json")
        if status == 405:
            self.send_header("allow", "POST")
        self.send_header("content-length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def log_message(self, *args):
        pass


def main():
    options = set(sys.argv[1:])
    if not options <= {"--http"}:
        sys.exit(__doc__.strip())
    signal.signal(signal.SIGTERM, lambda *_: os._exit(0))
    if "--http" in options:
        ThreadingHTTPServer(("0.0.0.0", HTTP_PORT), Handler).serve_forever()
    else:
        serve_stdio()


if __name__ == "__main__":
    main()
```

### 8.3 `Dockerfile` minimal (sans backend embarqué)

```dockerfile
FROM python:3.13-slim
LABEL io.modelcontextprotocol.server.name="io.github.<owner>/my-mcp"
RUN useradd -r -u 10001 mcp
COPY src/ /app/
USER mcp
ENTRYPOINT ["python", "-u", "/app/server.py"]
```

Avec backend : partir de l'image officielle du backend (comme SearXNG ici), le lancer en
`subprocess.Popen` lazy sur `127.0.0.1`, et ajouter un stage de build pour tout binaire compilé.

### 8.4 `Makefile`

```makefile
IMAGE := my-mcp
.PHONY: build test check
build:
	docker build -t $(IMAGE) .
test: build
	docker run --rm --network none -v "$(CURDIR)/tests/test.py:/app/test.py:ro" -w /app --entrypoint python $(IMAGE) -m unittest -v test
check: build
	./tests/check.sh $(IMAGE)
```

### 8.5 Smoke test manuel

```bash
printf '%s\n' \
  '{"jsonrpc":"2.0","id":0,"method":"initialize","params":{"protocolVersion":"2025-11-25"}}' \
  '{"jsonrpc":"2.0","method":"notifications/initialized"}' \
  '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"lookup","arguments":{"query":"test"}}}' \
  | docker run -i --rm my-mcp
```

Debug interactif : `npx @modelcontextprotocol/inspector docker run -i --rm my-mcp`.

---

## 9. Portage Go (optionnel)

Le squelette se transpose 1:1 : `bufio.Scanner` (buffer augmenté à 1 MiB) sur stdin, `json.Unmarshal`
vers `map[string]any`, une goroutine par ligne + `sync.Mutex` sur l'encoder stdout, semaphore
`chan struct{}` de taille 4, `net/http` pour `/mcp`. Avantage : binaire statique `FROM scratch` /
`distroless`, image < 20 MB, pas d'interpréteur. Alternative SDK officiel :
<https://github.com/modelcontextprotocol/go-sdk> (gère SSE/sessions si besoin).

---

## 10. Checklist avant release

- [ ] Descriptions de tools < ~500 chars au total par tool, arguments bornés côté serveur
- [ ] Erreurs agent (`isError`) distinctes des erreurs protocole ; aucune stacktrace vers l'agent
- [ ] stdout = JSON-RPC uniquement (test e2e dédié)
- [ ] Sorties longues paginées (`offset`) et tronquées
- [ ] Concurrence et RAM bornées (semaphore, `--memory`)
- [ ] Inputs externes : SSRF guard si URL, tailles max, timeouts globaux
- [ ] Composants à risque sandboxés (permissions nulles, ulimit, timeout)
- [ ] HTTP : check `Origin`, bind localhost côté host, auth déléguée au reverse proxy
- [ ] Container non-root, tags d'images pinnés, lockfiles `--frozen`
- [ ] Tests offline `--network none` + e2e sur les deux transports
- [ ] CI : test → build multi-arch → GHCR → MCP Registry (OIDC, binaire vérifié par cosign)
- [ ] Logs : pas de données sensibles des arguments (RGPD) ; stderr uniquement
