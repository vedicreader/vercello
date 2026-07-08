---
name: vercello
description: >
  Vercel from Python: serverless deployments, Blob storage, and a Runtime
  Cache decorator for functions and methods with in-process local fallback.
---

# vercello

Deploy serverless apps to Vercel, store files in Vercel Blob, cache function results in the Vercel Runtime Cache — all from Python.

## Setup

```sh
pip install vercello
export VERCEL_TOKEN=your_token            # required for deploys
export VERCEL_TEAM_ID=team_xxx            # only for team-scoped accounts
export BLOB_READ_WRITE_TOKEN=your_token   # required for Blob
```

## Key functions

| Function | Returns | Description |
|----------|---------|-------------|
| `@cached` / `@cached(ttl, tags, key)` | wrapped fn | Cache sync/async functions and methods in Runtime Cache (in-process fallback locally) |
| `expire(f, *args, **kw)` | `None` | Drop the cached entry for one exact call |
| `expire_tag(*tags)` | `None` | Invalidate every entry carrying any of these tags |
| `cache_key(f, args, kwargs, prefix, meth)` | `str` | Stable key `<module>.<qualname>:<sha256[:16]>` |
| `on_vercel()` | `bool` | True when running on Vercel |
| `blob_put(path, data, access, overwrite)` | `AttrDict(url, ...)` | Upload bytes/str/Path to Blob |
| `blob_get(url_or_path)` | `bytes` | Download blob content |
| `blob_head(url_or_path)` | `AttrDict` | Blob metadata (size, uploaded_at, ...) |
| `blob_ls(prefix, limit)` | `L[AttrDict]` | List blobs |
| `blob_rm(*urls_or_paths)` | `None` | Delete blobs |
| `Vercel(token, team)` | client | Projects, env vars, deployments |
| `Vercel().project(name)` | `AttrDict\|None` | Get project or None |
| `Vercel().env(name, {K: v})` | `AttrDict` | Upsert encrypted project env vars |
| `Vercel().deployments(name)` | `L[AttrDict]` | Recent deployments |
| `collect_files(src, include, exclude)` | `L[AttrDict(file, data, sha, size)]` | Deployable files with sha1 digests |
| `wait_ready(vc, dep_id, tout)` | `AttrDict` | Poll deployment until READY |
| `vercel_deploy(name, src, env, ...)` | `AttrDict(url, name, id)` | Full pipeline: project → env → upload → deploy → wait (idempotent) |
| `vercel_app(src, entrypoint, app)` | `AttrDict` | Scaffold requirements.txt + vercel.json for an ASGI app |
| `mv_skill_md(dry_run, dir)` | `None` | Install SKILL.md to `.agents/` and `~/.claude/` |

## Common patterns

### Cache functions and methods

```python
from vercello.core import *

@cached                              # bare — 1h default ttl
def expensive(x): ...

@cached(ttl=60, tags=['blog'])       # parametrized
def render_post(slug): ...

class Post:
    def __cache_key__(self): return self.slug   # equal objects share cache entries
    @cached(ttl=3600, tags=['blog'])
    def render(self, width): ...

expire(render_post, 'hello-world')   # drop one entry
expire_tag('blog')                   # drop all tagged entries
```

Async functions are cached with the same decorator (`AsyncRuntimeCache` underneath). `VERCELLO_NOCACHE=1` bypasses every `@cached`.

### Blob round-trip

```python
r = blob_put('avatars/me.png', Path('me.png'))
data = blob_get(r.url)
blob_rm(r.url)
```

### Deploy an ASGI app (FastHTML, FastAPI, Starlette)

`vercel_deploy` is idempotent — re-running re-deploys the existing project.

```python
from vercello.core import *
root = Path(__file__).resolve().parent

def deploy2prod():
    vercel_app(root)                 # requirements.txt from pyproject deps + vercel.json
    r = vercel_deploy('myapp', root, env=dict(
        MODE='production', JWT_SCRT='...', TURSO_DATABASE_URL='...',
        TURSO_AUTH_TOKEN='...', TURSO_SYNC='0'))
    print(f'deployed: {r.url}')
```

The entrypoint (default `main.py`) must expose the ASGI callable as `app`:

```python
from myapp.app import myapp as app
```

### Install this skill

```python
mv_skill_md(dry_run=False)   # writes to .agents/skills/vercello/ and ~/.claude/skills/vercello/
```

## Env vars

| Var | Used by | Notes |
|-----|---------|-------|
| `VERCEL_TOKEN` | `Vercel()`, `vercel_deploy` | Required for deploys |
| `VERCEL_TEAM_ID` | `Vercel()` | Team scope, optional |
| `BLOB_READ_WRITE_TOKEN` | `blob_*` | Required for Blob |
| `VERCEL` | `on_vercel()`, `@cached` | Set by the Vercel runtime |
| `VERCELLO_NOCACHE` | `@cached` | Set to 1 to bypass all caching |

## Gotchas

- `@cached` pickles values — cache only your own app's data, never payloads from untrusted sources.
- Off Vercel, the Runtime Cache falls back to a per-process in-memory cache (the SDK prints a one-time notice). Entries there don't survive restarts — that's expected dev behavior.
- `None` results ARE cached (the pickle envelope disambiguates a cached `None` from a miss).
- Vercel's filesystem is read-only except `/tmp` — apps must keep state in Turso/Postgres/Blob, not local files.
- `collect_files` excludes `.git`, `data`, `backups`, `nbs`, `*.ipynb`, `.env`, etc. by default (see `DEF_EXCLUDES`); use `include=` as a whitelist for tight deploys.
- Deployment file uploads are sha1-addressed; identical content is deduped server-side, so re-deploys are cheap.
- `expire_tag` is global (tags are not namespaced), so pick specific tag names.
