# OAAP App Deployment Contract (draft v0.11)

**Audience:** developers and AI coding agents (Codex, Claude Code, …)
building an app that will be deployed on an OAAP platform.
**Status:** draft, derived from RFC-0002/0003/0004 — will be superseded
by the `oaap.apps.runtime` capability spec. Expect small changes.
**Changelog:** v0.2 (2026-08-03) incorporates feedback from the first
real app integration (BDT): platform guarantees section, secrets,
startup grace, route semantics, redeploy and backup-scope rules.
v0.3 (2026-08-04) adds the recommended pattern for app-internal users
and roles, from the second real app integration (a CRM with its own
role/permission model). v0.4 (2026-08-04) adds the project mailbox
(AI collaboration convention) and the deploy-hook workflow for test
deployments. v0.5 (2026-08-16) adds the **artifact path** — shipping the
package itself instead of a repository the platform fetches (RFC-0019) —
and states what needs a human: an envelope that widens, and every step
to production (RFC-0020). Both were already implemented and specified;
this document is where the app side reads them. v0.6 (2026-09-18)
catches up with what was built since and never reached this document,
from the fourth onboarding (the Handball-Infoboard): **tenants**,
**machine callers with API keys** (RFC-0027), what a **public route**
really gets (no identity, a rate brake, a filtered log), **outbound
network**, **build limits**, and **open streams across a gateway
reload**. v0.7 (2026-09-21) corrects the role list: `partner` is **not**
a way to see anything of the platform, and the service provider who
looks after a node is now `support` (RFC-0039). The Handball-Infoboard
read the old definition and planned to give sponsors `partner`, which
on a shared node would have shown them every instance on the machine.
v0.8 (2026-09-22) adds **three more identity headers** (RFC-0040): a
stable user id that never changes and is never reused, the display
name, and a verified e-mail address. **If your app stores a reference
to a person, this changes what you should store** — see rule 1 and the
"App-internal users and roles" section. It also records that a refused
request now returns the visitor to the page they asked for after they
sign in, which makes an invitation link work. v0.9 (2026-11-17) catches
up with **manifest 0.3 to 0.15**, built between September and November
and never written here: the **digital twin** (`data_model`,
`contributes`, `consumes`) with its present limits — append-only, no
erasure, read rights per type — **business authorization**
(`authorization`), **destinations**, **cases**, **MCP**, the
**launchpad** group, the **care** promise that lets a node rebuild an
image on a security notice, and **closed tenants** whose instances
reach the outside only through a destination (RFC-0068). It also says
plainly that the **instance name is not the app id**. Found while
preparing an external app (again BDT) for a rebuild: the briefing and
the starter package handed to app agents still described September. v0.9.1 (2026-11-18): guarantee 1 names all **six** identity headers, says **no other `X-OAAP-*` header is identity** (no `X-OAAP-Groups`, no `X-OAAP-Tenant` — the gateway strips both since reference 0.1.296), and what an app receives with an **API key** and through an **MCP door**. v0.10 (2026-11-26) catches up with **manifest 0.16 to 0.23**: an app's own sign-in through its tenant's realm (`identity.oidc_client`), the **help it brings** (`docs`), the **setup door** (`setup`), **foreign content** behind an MCP door (`mcp_content`), **assistant templates** (`assistant_templates`), **events** published and received (`events`), **inviting people** (`people`) and the MCP door as a **store connector** (`mcp_store`); the seventh identity header `X-OAAP-User-Idp` in guarantee 1; plus the facts every instance is told (`OAAP_EGRESS`, `OAAP_IDENTITY_HEADERS`, `OAAP_PORTAL_URL`). Found when Jörg asked whether the Studio's briefing and starter package were current: they stopped at 0.18, the schema at 0.19, and the starter's own `docs.readers` value was one the node refuses. v0.11 (2026-12-04) catches up with **manifest 0.24 and 0.25** — short links at the tenant's service (`shortlinks`, `provides`) and where a person enters from the portal (`open`) — names `OAAP_INSTANCE_NAMES` as the fourth fact, and adds **Operating on OAAP**: what the gateway already does for every instance (compression, base headers, `noindex` on test, the AI-fetcher switch, page statistics without a cookie, the history of CPU, memory and restarts) and what only the app can do, in the words of the **site check** (RFC-0141). Found when Jörg noted that more and more AI-built web applications are deployed and asked whether tuning, monitoring and optimisation belong in the starter package.

Give this document to your coding agent as a working instruction:
"Make the app deployable on OAAP according to this contract."

## What OAAP is, in one paragraph

OAAP runs apps as containers behind a central HTTP gateway that handles
**all authentication**. Your app never sees passwords and must not
implement login. The platform provides storage, configuration, secrets,
backup, and routing — if the app declares what it needs in a manifest.

## Deliverables

Your repository MUST contain:

1. `oaap-app.yaml` — the app manifest (see below)
2. A `Dockerfile` per service (for `native` apps; built on the target
   platform, so it must build on both amd64 and arm64 — avoid
   architecture-specific base images and binaries)

The manifest's JSON Schema is published at
[`schema/oaap-app.schema.json`](../schema/oaap-app.schema.json) —
validate `oaap-app.yaml` against it in CI before deploying.

**The schema is stricter than a node, on purpose** (RFC-0012 §8.2). It
rejects unknown fields, because in CI an unknown field is a typo and you
want to hear about it. A node in the field reads tolerantly instead: it
accepts any `oaap_manifest` whose MAJOR it implements, ignores what it
does not know, and refuses only a foreign MAJOR. So keep validating
against the newest schema — but do not expect a node to reject what the
schema rejects, and do not rely on that as a safety net.

## The manifest (`oaap-app.yaml`)

Example for a typical single-service web app:

```yaml
oaap_manifest: "0.23"       # newest format; a node reads older ones too

app:
  id: montage-doku          # stable, lowercase, [a-z0-9-]
  name: Montagedokumentation
  version: 0.1.0            # semver, bump on every release
  type: native              # native | image | wrapped

services:
  web:
    build: .                # native: path to Dockerfile context
    # image: ghcr.io/...   # image/wrapped: reference instead of build
    port: 8080              # the ONE http port the service listens on

routes:
  - path: /                 # prefix match, longest declared prefix wins
    roles: [user, keyuser, admin]
  - path: /signoff          # e.g. customer sign-off on site
    roles: [guest]
  # public routes are possible but discouraged: roles: [public]

storage:
  - name: data
    mount: /data            # write persistent files ONLY here

config:
  - key: COMPANY_NAME       # delivered to the app as env var
    label: "Firmenname"
    default: ""
  - key: EXTERNAL_API_KEY   # secrets: masked input, protected storage
    label: "API-Key Fremdsystem"
    secret: true

health:
  path: /healthz            # GET returning 200 when healthy
  startup_grace_seconds: 120  # e.g. time for migrations on startup

care:
  rebuild: self             # see "Keeping the image healthy" below
```

The **app id** names the app; the **instance name** names one running
copy of it. Whoever creates an instance chooses its name — it need not
equal the app id, two instances of one app on a node necessarily differ,
and an instance can be renamed later (RFC-0026; the old address keeps
answering for a grace period). Never build an instance name, a host or
an address into your code. Optional sections — the twin, authorization,
destinations, cases, MCP — are described in "What the platform offers
your app" below.

## Rules (MUST)

1. **No own authentication.** Trust the gateway: every request carries
   the verified identity in **five** headers. Authorize inside the app
   based on them — never render a login form.

   | Header | What it is |
   | --- | --- |
   | `X-OAAP-User-Id` | **the person.** A UUID, assigned once, never changed, never reused — **anchor your data on this one** |
   | `X-OAAP-User` | **their login name.** Unique today, and a *name*: show it, do not build on it |
   | `X-OAAP-Roles` | comma-separated; standard roles: `support`, `admin`, `keyuser`, `user`, `guest`, `partner` |
   | `X-OAAP-Display-Name` | their display name; may be empty |
   | `X-OAAP-Email` | a **verified** address; empty when the platform has none it can vouch for |

   **Anchor on `X-OAAP-User-Id`, display `X-OAAP-User` and
   `X-OAAP-Display-Name`.** The platform's own rule is that identity is
   an id and every name a human reads may change (RFC-0026); until
   RFC-0040 the user record was the one place that rule was not
   applied, and this document told you the username was the stable join
   key. It is stable *today* only because the platform has no way to
   rename or delete a user — a gap, not a promise. If you are starting
   now, use the id. If you already store the username, you need not
   change anything yet; add the id alongside it when you next touch
   that table.

   **All five arrive on every authenticated request**, with an empty
   value where the platform has none — read empty and absent as the
   same thing. **`X-OAAP-Display-Name` and `X-OAAP-Email` are
   percent-encoded** when they are not plain ASCII, so
   **percent-decode them unconditionally**; that is safe for every
   value, because a value containing a literal `%` is encoded too.
   `X-OAAP-User-Id` and `X-OAAP-User` never need decoding.

   **An empty `X-OAAP-Email` does not mean the person has no address** —
   it means the platform has none it can vouch for. An address the
   platform has not verified is not sent at all, because an address in
   a platform header gets believed. If your app needs an address it can
   only ask for, ask for it yourself and keep it as your own.

   A caller's roles may also include `server_admin` (RFC-0008) if they
   hold it — it is
   forwarded like any other role, but it is a **platform-only**
   authority (server administration, not app administration) and apps
   MUST NOT treat it as implying anything about their own app-level
   permissions; a manifest's routes never declare it as a required
   role.

   Two of these are easy to mix up, and getting it wrong is a leak:
   **`partner`** is an external company taking part in your processes —
   a supplier, a sponsor. It carries no platform authority at all, and
   a tenant administrator may hand it out. **`support`** is the service
   provider who looks after the node itself; it reads node-wide status
   across every tenant, and only a server administrator may grant it.
   Gate a supplier view on `partner`, never on `support`. Until
   RFC-0039 (2026-09-21) `partner` did both jobs, and this document
   described only the harmless one.
2. **HTTP only, one port per service.** No TLS in the app — the
   gateway terminates it. Listen on the port declared in the manifest,
   on `0.0.0.0`. Additional listeners the app opens are **never
   published** — only the declared port is reachable from outside.
3. **Persist only under declared storage mounts.** Everything else in
   the container is throwaway. The platform backs up declared storage.
4. **Configuration only via environment variables** declared in the
   manifest. Mark sensitive entries `secret: true`. No config files the
   operator must edit.
5. **Log to stdout/stderr.** No log files.
6. **Health endpoint** as declared, returning 200 without side effects.
7. **Instance-safe:** the app may run as several instances (e.g. test
   and production, possibly different versions) on the same platform.
   Never hardcode hostnames, ports, absolute URLs, or shared paths;
   derive everything from environment and relative URLs.
8. **Offline-first:** the app must work without internet access at
   runtime. External services only if explicitly configured — that
   means: the address of every outbound target is a **declared config
   variable** (with a default if you like), never a constant in the
   code — or, better, a **destination** (see "What the platform offers
   your app"). A tenant may be *closed* (RFC-0068), and then a
   destination is the only way out (see "Network and build" below);
   your app must degrade, not fail, when the target is unreachable.
9. **Accept the platform's Host.** Do not pin `Host` checks to
   `localhost` (common DNS-rebinding protection in local-server apps) —
   the app receives the platform's public hostname; see guarantee 2.

## What the platform guarantees

Apps may rely on the following; the reference implementation and every
conformant provider MUST deliver them (pinned formally in the
`oaap.apps.runtime` / `oaap.core.gateway` capability specs):

1. **Identity headers cannot be spoofed.** The gateway strips **all
   seven** `X-OAAP-*` identity headers from every incoming client
   request on **all** routes — including `public` ones — and sets them
   itself after authentication. If the header is present, it is
   authentic.
   On a `public` route the gateway does not authenticate at all, so the
   headers are **always absent there — even for a caller who is logged
   in**. A route cannot be "public and additionally roles": as soon as a
   real role is declared next to `public`, login is required.
   **Read no other `X-OAAP-*` header as identity.** The platform sets
   exactly seven: `X-OAAP-User`, `X-OAAP-User-Id`, `X-OAAP-Roles`,
   `X-OAAP-Display-Name`, `X-OAAP-Email`, `X-OAAP-User-Assertion` and
   `X-OAAP-User-Idp` (the person's binding at the tenant's identity
   provider as `<issuer> <sub>`, empty without one; since reference
   0.1.307). The list as this node has it is in `OAAP_IDENTITY_HEADERS`.
   There is **no `X-OAAP-Groups`** and **no `X-OAAP-Tenant`** — an app
   knows its tenant from its own instance, and groups are a platform
   visibility switch, not something an app is told. Since reference
   0.1.296 the gateway also strips a client-sent `X-OAAP-Groups` and
   `X-OAAP-Tenant` on every app route; before that they passed through
   unchanged (measured 2026-11-17), so an app that believed them could
   be talked into anything.
   **With an API key** (RFC-0027) the app receives `X-OAAP-User`,
   `X-OAAP-User-Id`, `X-OAAP-Roles` and `X-OAAP-Display-Name` (the
   title of the machine access), **no `X-OAAP-Email`**, and the
   `Authorization: Bearer oaapk_…` header itself. Through an **MCP door**
   the gateway removes `Authorization` before the app.
2. **Host and forwarding headers.** The app receives the original
   `Host` header unchanged, plus `X-Forwarded-Proto` and
   `X-Forwarded-For` set by the gateway (needed for absolute URLs and
   redirects).
3. **Route semantics.** `path` is a prefix match; the longest declared
   prefix wins; requests under no declared route are rejected at the
   gateway and never reach the app.
4. **Per-instance storage.** Declared mounts are provisioned **per app
   instance** — a test instance and a production instance never share
   data. Mounts are writable for the container's runtime user (use a
   fixed numeric `USER` in the Dockerfile; running as non-root is
   expected).
5. **Instance secret.** Every app instance receives `OAAP_APP_SECRET`:
   a stable random value, delivered only as an environment variable and
   **never stored inside the app's mounts or backups**. Use it as a
   key-encryption-key when you encrypt data at rest — then backups
   contain ciphertext only.
6. **Startup grace.** During `startup_grace_seconds` after start, a
   failing health endpoint does not get the app killed (migrations may
   run); afterwards the endpoint is polled as liveness.
7. **Gateway properties** (reference values; minimum guarantees to be
   pinned in the spec): WebSocket and SSE pass through, on public and
   on authenticated routes; no gateway-imposed request-body size limit
   by default (internet-hardened profiles may introduce limits);
   streaming responses are not subject to a gateway timeout, and an
   idle WebSocket is not closed by the gateway. **A deployment of
   another app does not cut your open streams** (`oaap.core.gateway`
   0.2.8; before reference 0.1.102 it did). Your clients MUST still
   reconnect on their own: your **own** redeploy or restart ends your
   streams with your container, and the nightly backup stops it
   briefly. Reconnect with a little random delay, so that all devices
   behind one connection do not knock at the same second, and send a
   ping every 20–30 s for the routers in front of the gateway.
8. **Redeploy semantics.** Production instances require a version bump;
   test instances may redeploy the same version in place.

## Tenants

A node can host several **tenants** (customers, departments, clubs —
`oaap.core.tenant`). What that means for an app:

- Every app **instance** belongs to exactly **one** tenant, with its own
  mounts. The app sees nothing of it: there is no tenant header and no
  tenant environment variable, and none is needed.
- The **boundary is enforced at the gateway**: a user of another tenant
  is refused before the request reaches your app. Do not filter by
  tenant yourself. (The node operator with `server_admin` passes
  everywhere; that is deliberate and audited.)
- If your app has its own multi-client model (clubs, sites, branches
  inside one instance), keep it — do **not** try to map it onto OAAP
  tenants.
- An instance's internal key carries the tenant as a prefix, and its
  public addresses can change (further names, aliases, renaming). Build
  every link from `Host` + `X-Forwarded-Proto` of the current request,
  never from a name you assume.
- Everyone who passes the gateway on your routes is a member of the
  instance's tenant with one of the declared roles. If "whoever gets in
  may do everything" is your app's model, ask the operator to limit the
  instance to **visibility groups** (RFC-0007) rather than relying on a
  small tenant.

## Machine callers: API keys (RFC-0027)

A program that calls your app — a desktop client, a webhook, another
system, a script — does **not** need a `public` route or a key scheme of
your own:

1. The operator creates a **machine principal** (a user without a
   password) with a role, in the portal under "Zugänge" or with
   `oaap machine add <name> --tenant <tenant> --roles user`.
2. The operator issues a **key** for it, limited to **one instance** and
   with an expiry (1–365 days; "never" does not exist):
   `oaap key issue <name> --instance <key> --days 180`.
3. The program calls your **normal, protected** route with
   `Authorization: Bearer oaapk_…`.

The gateway checks the key, and your app receives `X-OAAP-User: <name>`
and `X-OAAP-Roles` **exactly as for a person** — the user-on-first-
contact pattern below applies unchanged. A key for another instance is
refused with `403`, an unknown or revoked one with `401`, immediately.

- The gateway forwards the request **unchanged**: your app sees the
  `Authorization` header. On protected routes, do not use that header
  for anything of your own and do not reject a value you do not know —
  the caller is already authenticated.
- A browser page on another origin calling your API with a key first
  sends an `OPTIONS` preflight. The gateway hands that preflight to
  **your app** without a login check; answer it with `200`/`204` and
  your CORS headers, or the browser stops before the real call.
- A browser **cannot** attach a key to a page navigation or to a
  WebSocket handshake. For devices without a user — a TV in a hall, a
  shared tablet, smart glasses — see the next section.
- The role `partner` is for **people** of external companies, not for
  machines.

## Public routes: what they really get

`public` is sometimes the only way — a display that nobody logs into, a
share link. It is allowed, it widens the envelope (a human confirms it,
see "Working with the platform side"), and it comes with these facts:

- **No identity.** See guarantee 1: the headers are always absent.
- **Protect it yourself.** A key, token or code is your app's business:
  make it long and random, revocable, and lock it out after repeated
  failures. The platform does not know which key is being guessed.
- **A rate brake in front of you** (RFC-0010): per client address and
  instance, default 300 requests per 60 s; above that the gateway
  answers `429` with `Retry-After` and your app never sees the request.
  A WebSocket counts **once**, at the handshake. All devices behind one
  internet connection count as **one** client — if a room full of
  devices reloads at once, tell the platform side a realistic number;
  the limit is adjustable per instance. Honour `Retry-After` instead of
  retrying blindly.
- **The access log keeps the path.** The gateway logs requests to every
  published name. Query strings and the values of `Authorization` and
  `Cookie` are **not** written (`oaap.core.gateway` 0.2.8), but the
  **path** is. A secret in the path therefore ends up in a file on the
  server. Carry device and share keys in the URL **fragment**
  (`https://host/display#k=…`): the browser never sends the part after
  `#` to any server, so it is in no log, no `Referer` and no proxy. Your
  page reads it from `location.hash`, sends it as the first WebSocket
  message or as a request header, and removes it from the address bar
  with `history.replaceState`.
- **A rehearsal serves none.** A rehearsal instance (RFC-0030 — test
  code on a copy of production data) requires login on **every** route,
  including those your manifest declares `public`. Devices that depend
  on a public route do not work there; that is intended.

## Network and build

- **Inbound:** your container publishes no port on the host and sits
  alone in its own network. Other apps on the node cannot reach it, and
  it cannot reach them. A connection between two apps is an explicit
  operator decision (`oaap app link`), never in the manifest.
- **Outbound:** open by default. HTTPS and outbound WebSockets to the
  internet work without any declaration — **unless the tenant is
  closed** (RFC-0068, `oaap.apps.runtime` 2.27): then the instance's
  networks are internal, it reaches no internet, no LAN and no outside
  DNS, and its only way out is a **destination** an operator binds to
  it (`OAAP_DESTINATION_<NAME>_URL`). Single instances may be exempted
  with a reason, never by the manifest. Declare every outside target as
  a destination and degrade gracefully (rule 8), and a closed tenant
  costs you nothing.
- **Build (`native`):** `docker build` of your `Dockerfile` runs on the
  **target node**, with internet access — the public npm, PyPI or Maven
  registries are reachable, and so are prebuilt native modules
  downloaded during install. There are **no build-time secrets**: if a
  private registry becomes necessary, write to the platform side before
  you build it in. Include a compiler toolchain in your build stage when
  a native module may have to compile (arm64 nodes are where prebuilds
  are missing).
- **Keeping the image healthy (manifest ≥ 0.10, RFC-0071):** the node
  reports security notices for the packages in your image. Two things
  let it heal them without waiting for your next release: your
  `Dockerfile` applies Debian's fixes at build time
  (`RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get -y
  upgrade && rm -rf /var/lib/apt/lists/*` right after `FROM`), and your
  manifest promises `care: {rebuild: self}` — building the same source
  on a freshly pulled base changes nothing but the base, because every
  dependency is pinned. If you cannot promise that, write
  `rebuild: release`; then only your next version heals.
- **Limits:** a package (ZIP) is at most **256 MB**, packed the usual
  way (deflate or stored, not bzip2 or LZMA); `node_modules`,
  build output and virtual environments do not belong in it. A whole
  deployment — build plus start until healthy — is aborted after
  **20 minutes**, cleaned up, and reported as failed.

## What OAAP does NOT back up

Only declared storage mounts are backed up. Data an app keeps on the
client (e.g. browser IndexedDB/localStorage) is outside the platform's
reach — apps holding primary data client-side SHOULD make that clear to
their users and offer their own export path.

## App-internal users and roles (recommended pattern)

Many business apps need their own user records and a finer role or
permission model than OAAP's five standard roles — that is expected and
welcome. The seam between both worlds follows one principle:

> **The platform decides who someone is and whether they may enter the
> app. The app decides who they are *inside* the app.**

Concretely (SHOULD):

1. **Admission is the manifest's job.** The route roles decide who
   reaches the app at all; the gateway enforces them. Inside the app,
   authorize against your own model.
2. **First contact creates an app user — the OAAP role is only a
   starting hint.** When a yet-unknown `X-OAAP-User-Id` arrives, create
   your own user record for it. Either derive an initial business role
   from `X-OAAP-Roles`, or — for sensitive apps — create the account as
   **pending/unassigned** with minimal permissions and show a "please
   contact your administrator" page. Give app administrators an
   approval view where new logins are assigned a business role **or
   linked to an existing master-data record** (an employee usually
   exists in the app before their first login — link, don't duplicate).
3. **After the first assignment, the app owns the role.** Never
   re-derive the business role from `X-OAAP-Roles` on later requests —
   a continuous sync silently overwrites what app administrators
   configured. You don't need it for security either: a user
   deactivated on the platform is blocked at the gateway and never
   reaches the app again.

Additional guidance: **`X-OAAP-User-Id` is the stable join key** —
store it on your user record. Store the username next to it if you
like, but as a label: it is what a human recognises, and the platform
reserves the right to let it change (RFC-0040, RFC-0026). Treat display
names and e-mail addresses as changeable too — they arrive on every
request, so read them fresh rather than keeping a copy in step by hand.
Do not seed real persons as hard-wired login users; seed them as
master data without a login and link on first contact. This pattern
works without any platform support. Where several people in a tenant
should manage rights inside your app, the platform now offers **business
authorization** (RFC-0045) as an opt-in — see "What the platform offers
your app".

**Invitations work (RFC-0040).** A person following a link into a page
of your app that requires a login is sent to the platform's login form
and, after signing in, **back to the path and query they asked for**.
Before this they landed on `/`, which is why an invitation link could
not carry a token in its query. A **fragment** (`#…`) is a different
matter: browsers never send it to a server, so whether it survives is
up to the browser and the platform promises nothing.

## Working with the platform side

Two mechanisms connect your project to the platform team and its AI —
both live in or next to your repository, not in chat sessions:

1. **The project mailbox (`collab/`).** The repository carries the
   correspondence between the AIs (and humans) involved: letters in
   `collab/letters/`, reports (test results, review feedback) in
   `collab/reports/`. The rules — **pull first at every session start**,
   letters are immutable (answer with a new letter, `re:` header),
   commit and push a letter immediately, write so the humans can read
   along — are defined in [ai-collaboration.md](ai-collaboration.md).
   Your human will not remind you to check the mailbox; that is your
   job.
2. **The deploy hook (test channel).** Your briefing hands you a hook
   URL and a bearer token for your app's **test instance**. After
   pushing a deployable state: `POST <hook-url>` with
   `Authorization: Bearer <token>` — the platform pulls your
   repository fresh, redeploys the test instance, and answers with the
   outcome and the URL to test at (HTTP 202 means still building —
   poll `GET <hook-url>/status`). The token deploys **only** this test
   instance and nothing else; production deployments remain a human
   action with a version bump.
3. **Deploying a package instead of a repository** (RFC-0019). If the
   platform cannot reach your source — a private repository, an
   air-gapped node, a file on a stick — you ship the **package
   itself**, with the same token, in three steps:

   ```sh
   # 1. announce: the complete manifest, the checksum and the size
   curl -X POST <hook-url>/announce \
     -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
     -d '{"manifest": "<complete oaap-app.yaml>",
          "artifact_sha256": "<sha256 of the zip>",
          "artifact_bytes": <size in bytes>}'
   # answer: {"ok": true, "upload_token": "...", "upload_url": "..."}

   # 2. upload: only against that single-use token (valid 15 minutes)
   curl -X PUT "<upload_url>" \
     -H "Authorization: Bearer <upload_token>" \
     -H "Content-Type: application/zip" --data-binary @app.zip
   ```

   Rules that decide whether this succeeds:

   - The manifest **inside** the ZIP must be **byte-identical** to the
     announced one. Announce what you are shipping.
   - `app.version` must **change with every deployment**. Without a
     commit hash, the version is the only answer to "what is running?".
   - The archive holds your project directory: `oaap-app.yaml` in the
     root **or** in exactly one top-level folder. No absolute paths, no
     `..`, no symlinks — such an archive is refused unread.
   - Announcing costs nothing and refuses **before** the transfer, so
     announce first and read the answer rather than uploading blind.
   - A refusal always carries a machine-readable `refused` code **and**
     a sentence saying what to change. Read both; they are written for
     you, not for a log.
   - **No answer is not a refusal.** A small node may build longer than
     your client waits. Ask `GET <hook-url>/status` before you retry —
     a blind retry with the same version will be refused anyway.
4. **What needs a human, and why you should say so.** Your token
   redeploys **within the envelope the instance already has**. A
   deployment that would widen it — a route that becomes reachable
   without login, a new storage mount, a new gateway-bypassing port, a
   new link to another app — is held back until an administrator
   confirms *that* manifest. This is not an obstacle to route around:
   when you need one of these, say so in the mailbox with the reason,
   in the same deployment where it appears. Going to **production** is
   always a human decision (RFC-0020): the administrator promotes the
   artifact you tested, unchanged, so make sure the package you hand
   over is the one you mean.

## What the platform offers your app (manifest 0.3–0.25)

Every section below is **optional** and follows one rule: **the app
declares, a person in the tenant grants, the app checks.** A
declaration grants nothing by itself. For each capability the platform
puts `OAAP_*` variables into the container; they are platform-owned —
do **not** declare them under `config`, nobody can override them, and
a rehearsal instance (test code on a copy of production data) gets
none of the keys. **If a variable is missing, run without that
capability instead of failing** — a node may lack the profile for it,
or nobody has granted it yet.

| Need | Manifest | Your app receives | Spec |
|---|---|---|---|
| Shared data with other apps of the tenant | `data_model`, `contributes`, `consumes` (≥ 0.3) | `OAAP_TWIN_URL`, `OAAP_PLATFORM_KEY` | `oaap.data.model`, `oaap.data.twin` |
| Fine-grained business rights the tenant manages | `authorization` (≥ 0.6) | `OAAP_AUTHZ_URL`, `OAAP_AUTHZ_KEY` | `oaap.core.authorization` |
| A target outside (another system, an AI service) | `destinations` (≥ 0.5) | `OAAP_DESTINATION_<NAME>_URL` | `oaap.net.destinations` |
| Put something in front of people | `cases: {submit: true}` (≥ 0.9) | `OAAP_CASES_URL`, `OAAP_CASES_KEY` | `oaap.apps.runtime` 2.24 |
| Offer tools to AI assistants | `mcp: {path: /mcp}` (≥ 0.11) | calls on behalf of the person asking | `oaap.apps.runtime` 2.32 |
| Group the portal tile | `launchpad: {group: …}` (≥ 0.4) | — | `oaap.apps.runtime` 2.16 |
| Survive security notices | `care: {rebuild: self}` (≥ 0.10) | a node that rebuilds for you | `oaap.apps.runtime` 2.31 |
| Bring your help along | `docs` (≥ 0.17) | your folders in the tenant's help, read by its assistants | `oaap.apps.runtime` 2.36 |
| Be set up by a tenant build | `setup: {path: …}` (≥ 0.18) | `OAAP_SETUP_KEY` | `oaap.apps.runtime` 2.39 |
| Say your MCP door delivers foreign content (web pages, outside mail) | `mcp_content: {untrusted: true}` (≥ 0.19) | a gateway that proposes reading-only views | `oaap.apps.runtime` 2.32.6 |
| Bring assistant templates for your tools | `assistant_templates: {path: assistants/}` (≥ 0.20, needs `mcp`) | your templates offered in the tenant | `oaap.apps.runtime` 2.41 |
| Publish and receive events | `events: {publishes, subscribes, endpoint}` (≥ 0.21) | `OAAP_EVENTS_URL`, `OAAP_EVENTS_KEY` (`OAAP_EVENTS_SECRET` with an endpoint) | `oaap.apps.runtime` 2.42, `oaap.events.bus` |
| Invite people into the tenant | `people: {invite: true}` (≥ 0.22) | `OAAP_PEOPLE_URL`, `OAAP_PEOPLE_KEY` | `oaap.apps.runtime` 2.43 |
| Authenticate non-browser clients yourself (Git over HTTPS) | `identity: {oidc_client: …}` (≥ 0.16) | `OAAP_OIDC_ISSUER`, `OAAP_OIDC_CLIENT_ID`, `OAAP_OIDC_CLIENT_SECRET` | `oaap.apps.runtime` 2.35 |
| Make short links and QR codes at the tenant's short-link service | `shortlinks: {create: true}` (≥ 0.24) | `OAAP_SHORTLINKS_URL`, `OAAP_SHORTLINKS_KEY` — only your own links; 404 when the tenant has no service | `oaap.apps.runtime` 2.44 |
| Open the portal tile somewhere else than `/` (a public start page) | `open: [{path, roles}]` (≥ 0.25), 1–8 entries, roles of `admin`, `keyuser`, `user` | — display only, the routes still decide | `oaap.apps.runtime` 2.45 |

Sections for platform-near apps (`mcp_sources`, `mcp_client`,
`ui_sandbox`, `link_state`, `assets`, `docs_sources`, `ai_client`,
`ai_gateway`, `mcp_store`) are described in `oaap.apps.runtime`
2.32–2.39; an ordinary business app does not need them. `openapi` is
reserved and refused. A block added after 0.18 is a top-level block of
its own, so an older node skips it instead of refusing the app.

Four facts every instance is told, without declaring anything:
`OAAP_EGRESS` (`closed` or `open` — stop offering what cannot work in a
closed tenant, and say why), `OAAP_IDENTITY_HEADERS` (the identity
headers this platform sets; believe no others), `OAAP_PORTAL_URL`
(the instance's own page in the portal, for a link from your admin
page) and — once the instance has a public name — `OAAP_INSTANCE_NAMES`
(comma-separated origins, always `https`, **the first is the canonical
one**). An app that offers the short-link service itself adds
`provides: [shortlinks]`.

### The digital twin

The twin is a tenant's shared memory. Several apps describe **the same
objects**, and the data grows together through **relations**:

- The app that creates an object is its `owner` and holds its **core
  group**. Other apps write as `contributor` into **their own group**
  on the same object — nobody ever writes into another origin's group.
  `consumes` reads. A contributor declares its group under
  `data_model.group_types` (with `"on": <object type>`).
- Give every object your business key as `source_key`, so that it stays
  the same thing when a second app knows it. A person can merge
  duplicates; a merged-away id keeps answering.
- `OAAP_TWIN_URL` **already ends in `/twin`** — append only
  `/objects`, `/objects/{id}`, `/objects?type=…`,
  `/objects/{id}/groups/{group}`; never a second `/twin`. Send
  `OAAP_PLATFORM_KEY` as a bearer token. Tenant and origin come from
  the key, never from the request.
- A twin lives **per tenant on its node**, and only where the node
  carries the profile `store`. Elsewhere the app installs and runs
  normally, without the two variables.

**Limits you must know today:**

- **The twin forgets nothing.** Every write is appended, nothing is
  deleted, and there is no erasure path yet. **Do not put personal data
  in clear text into the twin** — least of all special categories such
  as medical records. Put keys (pseudonymous where they refer to
  people), titles, relations, states — including the health state of
  your app and its parts — and other facts without a personal reference
  there; keep the actual records in your app's own
  storage, where they can be deleted with the person or the instance.
- **Read rights are per object type.** Every instance that reads a type
  sees every group of it; groups restricted to named readers are not
  built.
- **A rehearsal instance has no twin** (it would read production data).

### Business authorization (RFC-0045)

Declare objects, activities and role templates under `authorization`.
The tenant grants them to people in the portal ("Rollen & Rechte"); your
app asks `GET {OAAP_AUTHZ_URL}/effective?user=<X-OAAP-User-Id>` with
`OAAP_AUTHZ_KEY` as bearer and receives the person's flattened grants
for **your** objects only. Cache an answer for at most `fresh_for`
seconds (30) and **fail closed**: unreachable service, unknown object
or unparseable answer means "no". The reference client
`oaap-reference/platform/authz_client.py` (stdlib only) does exactly
this. Rights stay out of `X-OAAP-Roles`, which remains the platform
role list.

### Destinations, cases, MCP

- **Destinations** name a need (`name`, `kind: http|tcp`, `purpose`);
  an operator binds one of the tenant's destinations to the instance
  and your app reads its address from `OAAP_DESTINATION_<NAME>_URL`.
  Credentials for the target stay with the destination, not in your
  configuration.
- **Cases:** with `cases: {submit: true}` your backend can open a case
  in its tenant's case inbox (an error that needs a person, an approval,
  a question). The source — instance, app, version, tenant — is
  recorded by the gateway; a person you name `on_behalf_of` is your
  statement, stored as such.
- **MCP:** with `mcp: {path: /mcp}` your app serves MCP (Streamable
  HTTP) at a path under one of its routes. The tenant's MCP gateway
  offers your tools to AI assistants **as the person asking**: your app
  receives the same `X-OAAP-*` headers as on its pages and must check
  the same rights. Describe tools precisely — the gateway holds a
  tool's description and blocks it after a change until a person
  confirms again. Mark a tool that only reads with the MCP annotation
  `readOnlyHint: true`: an MCP gateway takes a tool without it as
  writing (since `mcp-gateway` 0.53.0) and never puts it into a
  reading-only view by default.

### Events, invitations, setup, help (manifest 0.17–0.22)

- **Events** (`events`, ≥ 0.21): declare each event you publish
  (`type` like `app.<id>.<entity>.<what>.v1`, each part lower-case letters
  and digits only, so `montage-doku` becomes `montagedoku`; `title`, a JSON `schema`
  file in the package, `audience`: `tenant`, `addressed` or `listed`)
  and each you want (`type`, `why`). Publish with `POST` to
  `OAAP_EVENTS_URL` and `OAAP_EVENTS_KEY` as bearer; read granted
  events from its `/feed`, or declare `endpoint` and the platform
  pushes them there, signed with `OAAP_EVENTS_SECRET`. A tenant admin
  grants each subscription; the declaration grants nothing.
- **Inviting people** (`people: {invite: true}`, ≥ 0.22): your app asks
  `OAAP_PEOPLE_URL` to invite someone by mail; the platform makes the
  login (role `partner`, raised only by the tenant) and sends the mail.
  The tenant's switch decides whether your app
  may, and it is off by default — say so on your page instead of failing.
- **Setup door** (`setup: {path: /oaap/setup}`, ≥ 0.18): a tenant build
  (a recipe in the portal) sets your app up through this path with
  `Authorization: Bearer <OAAP_SETUP_KEY>` and `X-OAAP-Setup-Actor`.
  Ignore identity headers there and refuse every call without the key.
- **Help** (`docs`, ≥ 0.17): name folders of Markdown in your package;
  the node copies them into the tenant's help, where people and the
  tenant's assistants read them. `readers` takes `end-user`,
  `power-user`, `admin`, `developer`, `consultant`, `operator`.
- **Assistant templates** (`assistant_templates`, ≥ 0.20): one JSON
  recipe per file that builds an assistant on your MCP tools; an invalid
  template is dropped with a reason and never fails the install.

## Operating on OAAP: speed, observation, web sites

The platform watches every instance from outside and does part of the
work for you. **Do not rebuild it in the app** — and do the part only
the app can do.

**What the gateway already does** (`oaap.core.gateway`, RFC-0140, I-81):

- **Compression** (zstd, gzip) of text, JSON, JS, CSS and SVG from 512
  bytes. An answer that already carries `Content-Encoding` is left alone.
  Images are never compressed — ship them small.
- **Base headers** `Strict-Transport-Security`, `X-Content-Type-Options:
  nosniff`, `Referrer-Policy` — each only where the app set none. If you
  set one, do not set a weaker value.
- **Test stays out of search engines:** every test instance and
  rehearsal sends `X-Robots-Tag: noindex, nofollow`; a production
  instance never. No `noindex` switch of your own and no
  `<meta name="robots" content="noindex">` — it would go to production.
- **AI fetchers:** whether training crawlers (or all AI fetchers) are
  kept out is the tenant's switch in the portal; the gateway then
  answers `/robots.txt` itself and refuses those fetchers with 403.
- **Aliases** may redirect (301) to the canonical name — a switch too.
- **Page statistics without a cookie:** views, visits, pages, referrers,
  device classes, 404s and search engines, counted from the gateway's
  access log (portal → instance → *Seitenstatistik*). **No analytics
  script, no tracking pixel** — and so no cookie banner for them.
- **Observation:** CPU, memory and data size per instance as a history
  (tab *Diagnose*), every restart with its cause, the picture on the
  operator's phone. Your part: a **health path** that answers quickly
  without a login, and **logs on stdout**, one line per event, never a
  secret.

**What only the app can do** — the points of the **site check**
(RFC-0141, weekly, from outside, reading only, on a production instance
whose administrator switched it on); each is yellow or red there:

- **Addresses only from `OAAP_INSTANCE_NAMES`** (first = canonical):
  `<link rel="canonical">`, `og:url`, an absolute `og:image` on the
  canonical name, the sitemap. Never a hard-coded domain, never `http://`.
- **Your own `Content-Security-Policy`** — the gateway sets none because
  it cannot know what you load. It **must allow `'self'`** for
  `style-src` and `script-src`, or the browser silently blocks the kit
  and frame script under `/platform/` (the Studio itself shipped like
  that until 0.9.1). Add `frame-ancestors`.
- **Findability** (web sites): `<title>` (≤ 70 characters), `meta
  description` (≤ 160), `<html lang>`, a `robots.txt` that does not
  disallow `/` for everybody, a sitemap on the canonical name, structured
  data (`application/ld+json`) where it fits.
- **Speed:** first byte of `/` under 1 s, the start page with its
  images, scripts and styles under 2 MB, no image over 500 KB, AVIF/WebP
  only with a fallback in `<picture>`; hashed asset names with
  `Cache-Control: public, max-age=31536000, immutable`, HTML short-lived
  or `no-cache`.
- **Legal hints, not legal advice:** links *Impressum* and *Datenschutz*
  on the start page, **no third-party resources** (web fonts, embedded
  maps or videos pass the visitor's address on — serve fonts yourself),
  cookies only where technically needed.
- No version in `Server` or `X-Powered-By`.

Public routes are braked at 300 requests per minute and client address
(`429` with `Retry-After`); if your app needs more, say so in the
mailbox. The node builds your image itself and removes images no
instance uses after seven days — keep it small (multi-stage, no test data,
no caches in the image).

## Recommendations (SHOULD)

- Keep it to one service unless there is a real reason for more.
- Small images: slim base images, multi-stage builds.
- Migrations run automatically on startup (covered by startup grace).
- Mobile-friendly UI — field use on tablets is the norm, flaky
  connectivity included.
- If your app uses secure-context browser APIs (`crypto.subtle`,
  clipboard, service workers, WebAuthn): degrade gracefully and say why
  when they are unavailable. During gateway-less test deployments, test
  via `http://localhost` (SSH port forward), never via `http://<ip>` —
  plain HTTP over an IP disables these APIs.

## German summary / Deutsche Zusammenfassung

Eine OAAP-App liefert ein Manifest (`oaap-app.yaml`) und pro Service ein
Dockerfile. Sie implementiert **keinen Login** (Identität kommt als
Header vom Gateway und ist garantiert nicht fälschbar), lauscht auf
einem HTTP-Port, akzeptiert den Plattform-Hostnamen, schreibt
persistente Daten nur in deklarierte, **je Instanz getrennte** Mounts,
wird über Umgebungsvariablen konfiguriert (Geheimnisse mit
`secret: true`; zusätzlich liefert die Plattform `OAAP_APP_SECRET` als
Schlüssel für eigene Verschlüsselung, das nie in Backups landet), loggt
nach stdout, bietet einen Health-Endpunkt mit Startup-Schonfrist und
muss mehrfach-instanzfähig sowie offline-fähig sein. Routen sind
Präfix-Matches (längster gewinnt), nicht deklarierte Pfade blockt das
Gateway, zusätzliche Ports werden nie veröffentlicht. Eigene
App-Benutzer und Fachrollen sind ausdrücklich vorgesehen: Die Plattform
entscheidet, *wer* jemand ist und ob er die App betreten darf; die App
entscheidet, wer er *in der App* ist. Die OAAP-Rolle dient nur als
Startvorschlag bei der Erstanlage (oder der Benutzer startet
„unzugeordnet" und wird von der App-Verwaltung freigegeben und mit
vorhandenen Stammdaten verknüpft) — danach gehört die Fachrolle der
App und wird nie wieder automatisch überschrieben. Die Zusammenarbeit
mit der Plattformseite läuft über das Projekt-Repo: der
**KI-Postkasten** (`collab/` — Briefe und Berichte, immer erst `pull`,
Briefe unveränderlich, sofort pushen) und der **Deploy-Hook** (nach dem
Push per Bearer-Token die eigene Test-Instanz ausrollen und sofort
unter Realbedingungen testen; Produktivsetzung bleibt Menschensache mit
Versions-Bump).

**Neu in v0.8 — die Person hinter dem Namen (RFC-0040):** Es gibt jetzt
**fünf** Identitäts-Kopfzeilen statt zwei. Neu sind eine **Kennung**
(`X-OAAP-User-Id`, unveränderlich, nie wieder vergeben), der
**Anzeigename** und eine **geprüfte E-Mail-Adresse**. Die Regel für
Apps: **auf die Kennung verankern, den Namen anzeigen.** `X-OAAP-User`
bleibt Zeichen für Zeichen, wie es war — wer heute darauf verankert,
muss nichts ändern, sollte die Kennung aber beim nächsten Anfassen
derselben Tabelle danebenlegen. Alle fünf kommen bei jeder
angemeldeten Anfrage, leer wo die Plattform keinen Wert hat; Anzeigename
und Adresse sind **prozentkodiert** (immer dekodieren, das ist für jeden
Wert richtig). Eine **ungeprüfte Adresse wird gar nicht geschickt** —
eine leere Adresse heißt „die Plattform kann für keine bürgen", nicht
„die Person hat keine". Und: Ein **Einladungslink funktioniert** — nach
der Anmeldung landet man auf dem Pfad samt Query, den man wollte,
nicht mehr auf `/`. (Das Fragment `#…` schickt kein Browser an einen
Server; darüber verspricht die Plattform weiterhin nichts.)

**Neu in v0.6 — nachgetragen, was gebaut war, aber hier fehlte:**

- **Mandanten:** Jede Instanz gehört genau einem Mandanten; die App sieht
  davon nichts (keine Kopfzeile, keine Variable) und filtert nicht
  selbst — die Grenze setzt das Gateway durch. Ein eigenes
  Mandantenmodell der App (Vereine, Standorte) bleibt, wie es ist. Links
  immer aus `Host` und `X-Forwarded-Proto` bauen. Wer durchs Gateway
  kommt, ist Mitglied des Mandanten — soll „wer reinkommt, darf alles"
  gelten, grenzt der Betreiber die Instanz auf Sichtbarkeitsgruppen ein.
- **Programme als Aufrufer:** Statt einer `public`-Route mit eigenem
  Schlüssel gibt es API-Schlüssel (RFC-0027): Maschinen-Prinzipal mit
  Rolle, Schlüssel auf eine Instanz begrenzt und mit Ablauf,
  `Authorization: Bearer oaapk_…` auf der normalen geschützten Route. Die
  App sieht `X-OAAP-User` wie bei einem Menschen. Den
  `Authorization`-Header auf geschützten Routen nicht für Eigenes
  benutzen; ein `OPTIONS`-Preflight erreicht die App ohne Anmeldung und
  muss dort beantwortet werden. `partner` ist eine Rolle für Menschen.
- **`public`-Routen:** keine Identität (die Kopfzeilen fehlen immer,
  auch für Angemeldete), eigener Schutz mit Sperre nach Fehlversuchen,
  eine Bremse im Gateway (Standard 300 Anfragen je 60 s und Adresse,
  ein WebSocket zählt einmal, alle Geräte hinter einem Anschluss zählen
  als einer), ein Zugriffsprotokoll **ohne** Query-Teil und ohne
  Schlüsselwerte, aber **mit** Pfad — Geräte- und Freigabeschlüssel
  deshalb ins Fragment der Adresse (`#…`). Eine Generalprobe bedient
  keine `public`-Route.
- **Netz und Bau:** nach innen abgeschottet, nach außen offen; Ziele
  über deklarierte Variablen, bei Ausfall weiterarbeiten. Gebaut wird
  auf dem Zielknoten mit Internetzugang, ohne Build-Geheimnisse; Paket
  höchstens 256 MB, ein Deployment höchstens 20 Minuten.
- **Offene Verbindungen:** Das Ausrollen einer **anderen** App trennt
  eure WebSockets nicht mehr (seit Referenz 0.1.102). Neu verbinden
  müssen Clients trotzdem können — beim eigenen Ausrollen und beim
  nächtlichen Backup.

**Neu in v0.5 — der Paket-Weg (RFC-0019):** Kommt die Plattform an die
Quelle nicht heran (privates Repository, Knoten ohne Internet, Datei
vom Stick), liefert die KI das **Paket selbst**, mit demselben Token
und in drei Schritten: **anmelden** (vollständiges Manifest, Prüfsumme,
Größe) → die Plattform prüft und gibt eine **Einmal-Erlaubnis** zurück
→ **hochladen**. Bedingungen: Das Manifest **in** der ZIP muss
zeichengleich zum angemeldeten sein, `app.version` muss sich bei jedem
Deployment ändern, und das Archiv enthält das Projektverzeichnis
(Manifest in der Wurzel oder in genau einem Oberordner, keine
absoluten Pfade, kein `..`, keine Symlinks), gepackt wie üblich (Deflate,
nicht bzip2 oder LZMA). **Keine Antwort ist keine
Ablehnung** — dauert der Bau länger als die Geduld des Clients, fragt
man `GET <hook>/status`, statt blind zu wiederholen.

**Was einen Menschen braucht:** Ein Deploy-Token rollt **innerhalb des
bereits erteilten Rahmens** neu aus. Was den Rahmen erweitert (eine
Route ohne Anmeldung, ein neuer Speicher, ein Port am Gateway vorbei,
eine neue Verbindung zu einer anderen App), wird zurückgehalten, bis
ein Administrator **genau dieses** Manifest bestätigt — das ist kein
Hindernis zum Umgehen, sondern der Anlass, es im Postkasten zu
begründen. Und die **Produktivsetzung** ist immer eine menschliche
Entscheidung (RFC-0020): Übernommen wird das Paket, das getestet wurde,
unverändert.

**Neu in v0.9 — was die Plattform einer App heute bietet (Manifest
0.3–0.15):** Alles ist freiwillig, und überall gilt: **Die App erklärt,
ein Mensch im Mandanten gewährt, die App prüft.** Die Plattform reicht
dafür `OAAP_*`-Variablen in den Container; fehlt eine, läuft die App
ohne diese Fähigkeit weiter. **Zwilling** (`data_model`/`contributes`/
`consumes`): mehrere Apps beschreiben dieselben Objekte, jede in ihrer
eigenen Gruppe, Relationen verbinden sie; nur auf Knoten mit Profil
`store`. Grenzen heute: **append-only ohne Löschweg** — also keine
personenbezogenen Daten im Klartext hinein (Zustandsdaten der App
dagegen schon) —, Lesen je
Objekttyp, keine Generalprobe. **Fachliche Berechtigungen**
(`authorization`): der Mandant vergibt, die App fragt mit der
`X-OAAP-User-Id` nach, höchstens 30 s zwischenspeichern, im Zweifel
ablehnen. **Destinationen** für jedes Ziel draußen — in einem
**geschlossenen Mandanten** (RFC-0068) der einzige Weg hinaus.
**Vorgänge** (`cases`) legen Menschen etwas vor, **MCP** bietet
Werkzeuge für KI-Assistenten im Namen der fragenden Person. **Pflege**:
`apt-get upgrade` im Dockerfile plus `care: {rebuild: self}` erlauben
dem Knoten, bei Sicherheitsmeldungen selbst neu zu bauen. Und: Die
**App-Kennung ist nicht der Instanzname** — den wählt, wer anlegt, und
er ist umbenennbar; nie Namen oder Adressen in den Code schreiben.

**Neu in v0.10 — Manifest 0.16 bis 0.23 nachgetragen:** eigene Anmeldung über den Realm des Mandanten für Clients ohne Browser (`identity.oidc_client`), **Hilfe mitbringen** (`docs`; `readers` nur end-user, power-user, admin, developer, consultant, operator), die **Einrichtungstür** (`setup`, `OAAP_SETUP_KEY`), **fremder Inhalt** hinter einer MCP-Tür (`mcp_content`), **Assistenten-Vorlagen** (`assistant_templates`, nur mit MCP-Tür), **Ereignisse** senden und empfangen (`events`, `OAAP_EVENTS_URL`/`_KEY`, Abo gewährt der Mandanten-Admin), **Personen einladen** (`people.invite`, Schalter des Mandanten standardmäßig aus) und die MCP-Tür als **Ablage-Anschluss** (`mcp_store`). Dazu drei Tatsachen, die jede Instanz bekommt: `OAAP_EGRESS`, `OAAP_IDENTITY_HEADERS`, `OAAP_PORTAL_URL`. Lesende MCP-Werkzeuge tragen `readOnlyHint: true` — ohne nimmt das MCP-Gateway sie seit 0.53.0 als schreibend. Anlass: Jörgs Frage, ob Briefing und Starter-Paket des Studios aktuell sind — sie endeten bei 0.18, das Schema bei 0.19.

**Neu in v0.11 — Manifest 0.24/0.25 und der Betrieb:** **Kurzlinks** beim Dienst des Mandanten anlegen (`shortlinks: {create: true}`, `OAAP_SHORTLINKS_URL`/`_KEY`, nur eigene Links; wer den Dienst selbst anbietet, schreibt `provides: [shortlinks]`) und **wo man hineinkommt** (`open`, 1–8 Pfade mit Rollen admin/keyuser/user, nur Anzeige). `OAAP_INSTANCE_NAMES` ist die vierte Tatsache (erste Adresse = kanonisch, immer https). Neuer Abschnitt **Betrieb**: Das Gateway komprimiert, setzt HSTS/nosniff/Referrer-Policy (nur wo die App keine setzt), schickt auf Test-Instanzen `noindex`, sperrt auf Wunsch KI-Abrufer per robots.txt und 403, leitet Zweitnamen um, zählt eine Seitenstatistik ohne Cookie und führt CPU-, Speicher- und Neustart-Verlauf. Die App baut davon nichts nach (kein eigenes noindex, kein Analytics-Skript) und erfüllt den Rest des **Seiten-Checks**: Adressen nur aus `OAAP_INSTANCE_NAMES`, eigene CSP **mit `'self'`** (sonst blockiert der Browser Kit und Rahmenskript — so erging es dem Studio bis 0.9.1), Titel/Beschreibung/robots.txt/Sitemap, Startseite unter 1 s und 2 MB, Bilder unter 500 KB, Cache-Header für Dateien mit Prüfsumme, Impressum/Datenschutz, keine fremden Ressourcen.
