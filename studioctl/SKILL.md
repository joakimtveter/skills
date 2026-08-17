---
name: studioctl
description: Run, preview and debug an Altinn Studio app locally with the studioctl CLI.
---

# studioctl — local development for Altinn apps

`studioctl` is the recommended CLI for working on an Altinn Studio app outside the Studio
web editor. It authenticates against Altinn Studio, clones app repos, starts the LocalTest
platform in containers, and runs the app itself against it.

Version at time of writing: `v0.1.0-preview` — breaking changes are possible, so when a
command behaves unexpectedly, check `studioctl <command> --help` before assuming the docs
here are still accurate.

## Requirements

- A container runtime for LocalTest: Docker, Podman or similar.
- The .NET SDK, because `studioctl run` starts the app as a normal local process by default.
- A data model in the app (`App/models/*.schema.json`). LocalTest cannot instantiate an app
  without one, so this fails before the browser ever shows anything.

`studioctl doctor` checks the first two — container runtime, .NET SDK, auth, hosts entries,
and every LocalTest container and health endpoint. Run it first whenever something is off;
it is much faster than guessing whether the runtime or the platform is broken.

It does **not** check the app layer. Its `App` section only reports that an app directory was
found and how it was detected, so an app with no data model still prints `All checks passed!`
and then fails at instantiation. Verify `App/models/*.schema.json` yourself.

## The core loop

Run these from anywhere inside the app repo; the app directory is auto-detected.

```bash
studioctl env up --open   # start LocalTest (detached by default), open the browser
studioctl run             # build and run the app against LocalTest
```

Then open <http://local.altinn.cloud:8000> and log in with a test user. Note the port —
`local.altinn.cloud` without `:8000` is the older app-localtest setup and will not work here.

Stop with `Ctrl+C` in the terminal running the app, then `studioctl env down`.

### Reaching the app directly

Everything you do in the browser goes through LocalTest on port 8000, so that address is all
you need day to day. The app's *own* Kestrel port is a different matter: `--random-host-port`
defaults to **true**, which sets `Kestrel__EndPoints__Http__Url=http://127.0.0.1:0` and lets
the OS pick a fresh port on every run. So there is no stable app URL to bookmark for Swagger
or direct API calls.

Two ways out: read the actual port from the `studioctl run` output or `studioctl app ps`, or
pin it with `--random-host-port=false`, which uses `5005`. `studioctl app env` prints the
resolved value without starting anything — useful for checking which port you are about to
get, and for wiring up your own launcher.

## Commands worth knowing

| Command | What it does |
|---|---|
| `studioctl env up [--open]` | Start LocalTest. `--detach` defaults to true. |
| `studioctl env status` | Is the platform up, and on which ports. |
| `studioctl env logs` | Stream logs from the LocalTest containers. |
| `studioctl env down` | Stop LocalTest. |
| `studioctl env reset [-y]` | Delete persisted LocalTest data (instances, blobs). Use when old instances confuse a test. |
| `studioctl run [-d]` | Build and run the app. `-d`/`--detach` runs it in the background. |
| `studioctl app logs [-f] [--tail N]` | Logs from a detached app run. |
| `studioctl app ps` | List running apps and their endpoints. |
| `studioctl stop [--all]` | Stop apps started with `run --detach`. |
| `studioctl doctor` | Diagnose missing tools and environment problems. |
| `studioctl app update [-allow-major]` | Update Altinn.App NuGet packages and frontend version. |
| `studioctl app upgrade [KIND]` | Migrate the app structure itself. `KIND` is `frontend-v4`, `backend-v8` or `v9` (default `v9`). Not the same as `app update` — this rewrites the app, not just version numbers. |
| `studioctl auth login` / `auth status` | Authenticate against Altinn Studio (needed for clone/push). |
| `studioctl app clone` / `apps search` | Find and clone an app repo from Studio. |
| `studioctl env hosts status\|add\|remove` | Manage the `local.altinn.cloud` hosts-file entries. |
| `studioctl server up\|status\|down\|logs` | Manage the background studioctl-server. |
| `studioctl self update` / `self install` | Update or (re)install the binary, server and localtest resources. |
| `studioctl shell alias [-a NAME]` | Add a shell alias (default `s`) for studioctl. |

`studioctl run` also takes `-m container` to run the app as a container image instead of a
local process, and `--dev-frontend` to serve assets from a local frontend dev server. Both
are for specific debugging needs; the default process mode is what you want day to day.

## The pieces behind the CLI

Three things run in the background, and knowing which one is misbehaving saves a lot of
blind restarting:

- **studioctl-server** tracks detached app runs. `app ps`, `app logs` and `stop` all ask the
  server what exists, so if it is down they report nothing found even though your app is
  very much running. Check with `studioctl server status`, and read `studioctl server logs`
  when the CLI itself acts strangely rather than the app.
- **The LocalTest containers** are the mock Altinn platform (`env ...`).
- **The hosts-file entries** make `local.altinn.cloud` resolve to your machine. `studioctl
  env hosts status` shows whether they are present; `env hosts add` writes them (this needs
  elevated privileges, since it edits the system hosts file). If the browser cannot reach
  the address at all while `env status` says everything is up, this is the usual cause.

`studioctl self update` upgrades the binary *and* the server and localtest resources
together. Since this is a preview release, do this before spending long on a weird bug — the
fix may already be out. `studioctl shell alias` sets up `s` as a shortcut if you type these
commands often.

## What a change requires before you see it

This is the part that wastes the most time, so check it before restarting anything:

| Changed | Needed to see it |
|---|---|
| Layouts, `Settings.json`, text resources, other JSON | Reload the page. |
| Prefill (`*.prefill.json`), instantiation logic | **Create a new instance** — prefill only runs at instantiation, so an already-open instance will never show it. Go back to <http://local.altinn.cloud:8000> and start the app again. |
| C# files | Stop the app (`Ctrl+C`) and `studioctl run` again. |
| `applicationmetadata.json`, process BPMN | Restart the app; existing instances may be stuck on the old process and need a fresh one. |

For a tighter C# loop, run the app with `dotnet watch` from the `App` folder instead of
`studioctl run` — it hot-reloads on source changes. You still need `studioctl env up` first,
and you have to feed it the environment yourself: `studioctl app env` prints exactly the
variables that connect an app to LocalTest.

## Logging in and choosing an actor

LocalTest ships with standard test users, and the choice matters more than it looks: an
instance owned by a *person* has no organisation data attached, so anything that reads from
Enhetsregisteret (ER prefill, org-based validation) silently does nothing and only logs
"organisation is not defined".

To test a flow "as a person on behalf of a company", log in as a user with a role in an
organisation, and make sure the *actor/party selection* actually lands on that organisation.
Two things commonly prevent that:

- The test user's profile has `doNotPromptForParty: true` with their own person party
  preselected, so the frontend never asks.
- `partyTypesAllowed.person` is `true` in `applicationmetadata.json`, so a person party is a
  legal choice for the app.

Setting `partyTypesAllowed.person: false` forces the actor picker to appear and is usually
the right answer for forms that are only ever submitted on behalf of a business.

## Troubleshooting

**`env up: start environment: resource exists but is not managed by this graph: container:localtest-<name>`**
Leftover containers from a hand-rolled `app-localtest` stack. studioctl refuses to adopt
resources it did not create. Remove the old ones and retry:

```bash
docker compose down -v          # from the old app-localtest checkout, if you have it
docker rm -f $(docker ps -aq --filter name=localtest)
studioctl env up
```

If it then fails on a `network:` resource, delete that too:

```bash
docker network ls --filter name=localtest
docker network rm <name>
```

Use the Podman equivalents (`podman ...`) if that is your runtime.

**Port 8000 or 5101 already taken** — something else is bound to a port LocalTest wants.
Those are the two it binds; `doctor` probes both. (Port 80 belongs to the older app-localtest
stack, so if something is fighting you there, you are looking at the wrong thing.)
`studioctl env status` shows what studioctl thinks is running; `lsof -i :8000` shows the
actual holder.

**The app starts but the form will not instantiate** — almost always a missing or invalid
data model, or a prefill/metadata config error thrown at instantiation. `studioctl app logs`
(or the terminal running `studioctl run`) has the exception; the browser only shows a
generic error.

**Stale instances after config changes** — `studioctl env reset -y` wipes persisted
LocalTest data so you start from a clean message box.
