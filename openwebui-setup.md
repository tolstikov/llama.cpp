# Open WebUI setup: connect to llama-swap

Step-by-step setup of Open WebUI on this machine, connected to the llama-swap OpenAI proxy so one
connection exposes all model keys with auto start/stop. Verified facts (25-12-2025): no docker or
podman installed, system python 3.14 (too new for the pip route), llama-swap management API and
/v1/models proxy on :8080 (all interfaces, no api key), qwen4-uncens-q4 loaded on :5807, port 3000
free, 8 model keys configured (agentic-harness-3d-coder-q5, deepseek-r1-distill-q8, gpt-oss-120b,
ornith-q4, qwen3-coder-q8, qwen4-heretic-q4, qwen4-multilang-q4, qwen4-uncens-q4).

Architecture: Open WebUI -> http://127.0.0.1:8080/v1 (llama-swap proxy, routes by model key,
start/stop with TTL) -> llama-server. Connecting to :5807 directly would only work for the one
model that happens to be loaded.

## 1. Install Docker

```sh
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
newgrp docker        # or log out/in
```

## 2. Run Open WebUI

```sh
docker run -d \
  --name open-webui \
  --network host \
  -e PORT=3000 \
  -v open-webui:/app/backend/data \
  --restart always \
  ghcr.io/open-webui/open-webui:main
```

- --network host + PORT=3000: Open WebUI defaults to 8080 internally, which would collide with
  llama-swap.
- :slim tag instead of :main for a smaller image (no GPU/speech extras needed - inference runs
  outside the container).
- First start takes a minute (DB init).

## 3. First run

http://localhost:3000 - the first registered account becomes the admin.

## 4. Reaching the admin UI (0.14.3)

0.14.3 has no literal "Admin Panel" item in the avatar menu (verified in the 0.14.3 source,
src/lib/components/layout/Sidebar/UserMenu.svelte). For an admin account the avatar menu shows
instead: **Playground**, the docs links, and **User Management** (UserIcon -> /settings/admin/users).
The full admin panel lives at the **/admin** URL (routes: /admin, /admin/settings/[tab],
/admin/users, /admin/functions, ...); the layout guard redirects non-admins back to /.
The settings modal (avatar -> Settings) also carries the Admin sections.

If none of the admin-only entries (User Management / Playground) appear in the avatar menu, the
account role is not 'admin'. Check and fix (container name open-webui, data in the open-webui
volume at /app/backend/data/webui.db):

```sh
sudo docker exec open-webui python3 -c "
import sqlite3
db = sqlite3.connect('/app/backend/data/webui.db')
print(db.execute('select id, email, role from auth').fetchall())"

sudo docker exec open-webui python3 -c "
import sqlite3
db = sqlite3.connect('/app/backend/data/webui.db')
db.execute(\"update auth set role='admin' where email='you@example.com'\")
db.commit()"
```

Then sign out and back in (the role is cached in the session).

## 5. Connect llama-swap

1. http://localhost:3000/admin -> Settings -> **Connections** (src/lib/components/admin/Settings/
   Connections/OpenAIConnection.svelte) -> add an OpenAI API connection
   (equivalently: avatar -> Settings -> Admin -> Connections)
2. URL: http://127.0.0.1:8080/v1
3. API key: anything non-empty (e.g. sk-localhost) - llama-swap has no --api-key
4. Save; it validates against /v1/models

## 6. Enable models

Admin Panel -> Settings -> External Connections -> the connection -> Models (or "fetch from
connection"): all 8 llama-swap keys appear. Toggle on qwen4-uncens-q4 (and others), pick it in the
chat model dropdown, optionally set as default (Admin Panel -> Settings -> Interface).

Chat templates are server-side (--jinja in the llama-swap cmd): Open WebUI sends plain
/v1/chat/completions messages and the GGUF chat template is applied by the server. No extra config.

## 7. Cold start caveat

TTL 600 s: the model unloads after 10 min idle; the next message pays a ~36 GiB reload (~1-2 min).
Pre-warm:

```sh
curl -X POST http://127.0.0.1:8080/start/qwen4-uncens-q4
```

Or raise ttl in ~/.config/llama-swap/config.yaml (watched, but a running model keeps its TTL until
restarted).

## Notes

- Remote machine: llama-swap binds *:8080, so Open WebUI can run anywhere on the LAN with
  connection URL http://<host-ip>:8080/v1.
- No /v1/embeddings: RAG/knowledge-base features in Open WebUI won't work; chat, function calling
  and title generation are fine.
- pip fallback: python 3.14 is too new (Open WebUI targets 3.11); needs a 3.12 venv (deadsnakes) +
  pip install open-webui + open-webui serve --port 3000. Docker is the supported path.
- Manage: docker stop/start open-webui; update = docker pull + docker rm -f + re-run step 2 (data
  survives in the open-webui volume).

## 8. Restricting models per user (0.14.3)

Mechanism: access grants per workspace model, principal_type user | group | team | anyone,
permission read | write. Enforced server-side in both the model list (openai.py:731-747 filters
/v1/models) and every chat completion (openai.py:425 -> check_model_access), so a direct API POST
of a non-permitted model id is rejected, not just hidden. Admins bypass; model owners always have
access. Env BYPASS_MODEL_ACCESS_CONTROL=true disables enforcement (default False).

1. Groups: Admin Panel -> Users -> Groups tab -> create a group (e.g. qwen4-users), add members.
   Teams also work but need the enable_teams feature flag; groups are out of the box and support
   inherited membership.
2. Model access: avatar -> Workspace (/workspace/models) -> Models -> open the model -> lock
   (Access) button in the model editor -> AccessControlModal: visibility Private, add grant
   group/user with read, save.
3. A model with no grants stays public. Restrict each gated model individually; a user in several
   groups sees the union.
4. Prerequisite: models must be in the Open WebUI DB (fetched from the connection; re-fetch after
   adding models to the llama-swap config).

Caveat: enforcement is in Open WebUI, not llama-swap - anyone with http://<host>:8080/v1 + a dummy
key can call any model key directly. Proxy-level hardening would need per-model --api-key entries
in the llama-swap config plus separate WebUI connections; usually not worth it on a LAN.

## 9. Troubleshooting: "Model not found" for a user

All denial branches of check_model_access raise the same 403 detail "Model not found"
(utils/access_control/__init__.py). The container log carries the exact reason:

```sh
sudo docker logs open-webui 2>&1 | grep -a "Model access denied" | tail -5
```

| reason | meaning | fix |
|---|---|---|
| model_unregistered | no row in the model table for the requested id (live connection model; admin-only for direct use) | register the row (see below) |
| model_read_denied | row exists, user's read grant does not match | check group membership, grant principal type, grant row saved |
| model_inactive | row exists but is_active = 0 | Workspace -> Models -> enable |
| base_model_unregistered | base hop: base_model_id points at a row that is missing OR itself has a base_model_id (chains are rejected under this same reason) | base row must exist, be active, be a leaf (base_model_id null), and be readable by the user |
| base_model_read_denied | base hop row exists but the user lacks read on it | grant the base row too |

Access semantics (verified in source): has_grant_expression is a pure .exists() over access_grant
rows - zero grant rows means DENY, not public; Public visibility is an explicit
principal_type='user', principal_id='*' row. base_model_id = "actual upstream model for proxied
requests": the request leaves WebUI under the base id (the llama-swap key), which is why an alias
row needs its base registered.

State dump:

```sh
sudo docker exec open-webui python3 -c "
import sqlite3
db = sqlite3.connect('/app/backend/data/webui.db')
print('-- model rows --')
for r in db.execute('select id, name, user_id, is_active, base_model_id from model'): print(r)
print('-- model grants --')
for r in db.execute(\"select resource_id, principal_type, principal_id, permission from access_grant where resource_type='model'\"): print(r)"
```

### What actually happened here (27-12-2026)

Rows: 6 connection models (qwen4-multilang-q4, qwen4-heretic-q4, qwen3-coder-q8, gpt-oss-120b,
deepseek-r1-distill-q8 - all is_active=0 - plus ornith-q4 active) and an alias row `qwen4-acces`
(active, base_model_id='qwen4-uncens-q4'). The base had NO row -> base_model_unregistered.

Registering `qwen4-uncens-q4` via Workspace -> Models -> Create failed with "A model with the ID
'qwen4-uncens-q4' already exists. Please select a different ID to proceed." - that error is a
FRONTEND-only guard (CreateModel.svelte:22 checks $baseModels, the live list including llama-swap
connection models). The backend create endpoint only checks DB rows and would have accepted it.
(The backend's own MODEL_ID_TAKEN has different text: "Uh-oh! This model id is already registered...")

### Fix: insert the row directly

```sh
sudo docker exec -i open-webui python3 - <<'EOF'
import sqlite3, time, uuid
db = sqlite3.connect('/app/backend/data/webui.db')
now = int(time.time())
db.execute(
    "insert into model (id, user_id, base_model_id, name, params, meta, version_id, is_active, updated_at, created_at)"
    " values ('qwen4-uncens-q4', 'bd406f1b-bddf-4195-943e-4d4d59730f80', null, 'qwen4-uncens-q4', '{}', '{}', null, 1, ?, ?)",
    (now, now))
db.execute(
    "insert into access_grant (id, resource_type, resource_id, principal_type, principal_id, permission, created_at)"
    " values (?, 'model', 'qwen4-uncens-q4', 'user', '*', 'read', ?)",
    (str(uuid.uuid4()), now))
db.commit()
for r in db.execute('select id, base_model_id, is_active from model'): print(r)
EOF
```

- base_model_id=null: the row must be a leaf
- grant ('user','*') = Public; for group-only use ('group','<group_id>') (id from select id, name from "group")
- params/meta '{}' are fine (pydantic fills ModelParams/ModelMeta defaults)
- checks read sqlite live; if the dropdown lags, sudo docker restart open-webui

After the insert both paths work: the qwen4-acces alias (base hop resolves) and direct selection of
qwen4-uncens-q4. Cleanup option: delete the alias, grant users on qwen4-uncens-q4 directly.

Enabling the other models for users: flip is_active to 1 (Workspace -> Models -> edit) and grant
each - inactive rows give model_inactive, the same "Model not found" message.

## Related

- rebuild-manual.md - rebuild + deploy llama-server into /opt/llama.cpp/hip
- 25-12-2025-update.md - the perf work log and PR body
- Current measured perf (25-12-2025, MTP on, acceptance 27-50%): tg 42-73 t/s (~50 sustained),
  pp 1116 t/s on a 489-token prompt; test scripts /tmp/perf-test.py and /tmp/perf-test2.py