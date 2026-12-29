# oaap.core.identity — Identity & Roles

- **ID:** `oaap.core.identity`
- **Version:** 0.6.45 (**a WebSocket opened by another site's page gets no person**, 2.3; **a broken push subscription is refused and costs nobody else a message**, 2.17; tests 32 and 33; reference 0.1.592). 0.6.44 (**the people an app invited follow the instance, not its name**, the section on invited people; test 31; reference 0.1.586). 0.6.43 (**subscriptions, keys and tickets limited to an instance end with it and follow its rename**, 2.7 and the display section; test 30; reference 0.1.585). 0.6.42 (0.6.42: **a gate's principal keeps its number**, whatever the length of the gate's name; reference 0.1.583). 0.6.41 (0.6.41: **whoami says when an account is locked**, to the browser that was signed in with it, 2.7; test 29; reference 0.1.573). 0.6.40 (0.6.40: **a sign-in sent by another site is not carried out**, 2.3; test 28; reference 0.1.570). 0.6.39 (0.6.39: **a new password separates the phones** paired with the old one, 2.4, and **a passkey is registered with the device key and never replaced**, 2.17; tests 26, 27; reference 0.1.564). 0.6.38 (0.6.38: **an app undoes only its own lock** -- a person an administrator locked stays locked, the people door in 2.14, test 25; reference 0.1.562). 0.6.37 (0.6.37: **an account that manages the node is no tenant_admin's to change**, even in the same tenant, 2.4; **a session and a phone belong to a person, not to a username**: a name given away again opens neither, 2.4 and 2.17; tests 23, 24; reference 0.1.559). 0.6.36 (0.6.36: **a display** -- a screen without a person that reaches one address of one app, paired by QR code and three digits; `X-OAAP-Terminal`; a terminal holds the roles of its own key and may be limited to an instance; 2.19, RFC-0159 stage 2a; reference 0.1.554). 0.6.35 (0.6.35: **a machine has no profile** -- `/auth/profile` and `/auth/password` refuse a machine principal with 403, so nobody in front of a terminal can rename it; 2.7, test 16; RFC-0159 D17; reference 0.1.553). 0.6.34 (0.6.34: **the brake also holds on the password page** -- a wrong current password counts like a failed login, per user and whatever address it comes from, so an open session is no place to guess the password behind it; §4 item 4; reference 0.1.548). 0.6.33 (0.6.33: **the login brake counts before it checks** -- a password attempt is recorded as a failure before the password is looked at and cleared by a success, so attempts sent at the same moment cannot pass the limit together; §4 item 4; reference 0.1.545). 0.6.32 (0.6.32: **no key under an API prefix is 401** -- `/verify` with `apis=` from the gateway answers a request without any credential under one of those prefixes 401 with `WWW-Authenticate: Bearer`, never the login redirect, a browser navigation excepted; 2.18, RFC-0147 F8; reference 0.1.501). 0.6.31 (0.6.31: **a subscription key** -- a key MAY carry `paths` and then passes `/verify` only under those prefixes of its instance, with a limit per minute and a count per day, API, class and result; app clients `api:<instance>.<label>` made through the internal API, their key by coupling `app-client`; 2.18, RFC-0147 §11; reference 0.1.500). 0.6.30 (0.6.30: **the sample accepts itself** -- `form=sample` gives a `ref` field whose sample is missing or fails the `ref` check the example `REF-0001`, the same value as the OpenAPI's example; F6 of RFC-0147 §10.5, 2.15; reference 0.1.499, vorgaenge 0.25.1). (0.6.29: **a gate's OpenAPI** -- the gate door answers `.../template?form=openapi` with the gate's OpenAPI 3.1, generated from its field list, `servers` the place the caller came to; same check as every template, 2.15, RFC-0147 §2; reference 0.1.498). (0.6.28: **a platform key as a coupling** -- ticket kind `platform-key`: `POST /internal/couplings` with the rules of the people's key door, asked again at redemption; redeemed at the same door, the key born then; `POST /internal/couplings/<id>/withdraw`; the principal of such a ticket is never deactivated or cleaned up, 2.15.2, RFC-0136 §13; reference 0.1.459). (0.6.27: **short links in the catalogue** -- `mobile_actions` adds `shortlink-pause {link, url}`, `shortlink-resume {link, url}` and `shortlink-retarget {link, url, from, to}`; the instance is the link's owner, `to` must be https, the title shows the address and from → to, RFC-0142 §20, 2.17; reference 0.1.422). (0.6.26: 0.6.26: **an action of the node** -- `mobile_actions` adds `reboot-postpone {at, to}` (the planned reboot one day later, RFC-0142 §19); its digest names no instance, `mobile_actions.instance_of` decides for identity and portal alike, 2.17; reference 0.1.421). (0.6.25: **versions in the catalogue** -- `mobile_actions` adds `promote {from, version, now}`, `rollback {artifact, version, now}` and `rebuild-back`; the question's title shows from → to, and the versions are part of the confirmed digest, 2.17, RFC-0142 §6 stage 3 second part, reference 0.1.420). 0.6.24 (0.6.24: **the second confirmation** -- before an action from the phone, `POST /auth/device/confirm` asks the pairing's passkey a question bound to exactly that action; `/verify?device=1` checks the answer (`X-OAAP-Device-Proof`, user verification required, one try, two minutes) and names the confirmed action's digest in `X-OAAP-Device-Confirmed`, copied at the `/m/api` door only, 2.17, RFC-0142 §6 stage 3, reference 0.1.419). 0.6.23 (0.6.23: **another node's app** -- a pairing from an app installed at another node records that app's origin; CORS for that origin at `/m/api` (a preflight answered by identity, the origin named by `/verify`) and for the phone's own doors; no passkey and no push for such a pairing; the home app reports its pairings elsewhere, 2.17, RFC-0142 §4a stage 2b, reference 0.1.418). 0.6.22 (0.6.22: **push to the paired phone** -- the node's VAPID key, the subscription per pairing, the choice of types per person, sending for the host's minute job, known push services only, 2.17, RFC-0142 §5, reference 0.1.417). 0.6.21 (0.6.21: **a phone paired to a person** -- pairing codes (10 minutes, once, per host), a device key made on the phone, device sessions (`oaapd_`, 8 hours) that count at `/verify?device=1` only and are renewed silently with the device key, a passkey kept for actions, separating and a list per actor, 2.17, RFC-0142 stage 2, reference 0.1.416). 0.6.20 (0.6.20: **several sign-ins in one browser** -- the session holds one sign-in per tenant, every request uses exactly one, chosen by the tenant of the instance or place (the gateway's `X-OAAP-Site-Tenant` on an instance's `/auth/*`); a missing one is added at that tenant's login; sign-out per place or `all=1`; at most 8; the refusal of another tenant is a page with „Mit anderem Konto anmelden“, §2.16; RFC-0137 stages 0 + 1, reference 0.1.390). 0.6.19 (0.6.19: **coupling tickets** -- a gate access handed over as a ticket with a one-time redemption code instead of a shown key: identity keeps the ticket with the SHA-256 of code and browser link, makes the principal inactive with it and the key only at redemption; the door `/couple-door/*` behind the gateway's `/platform/couple/*` answers 200 once, then 410, an unknown code 404 and counts it for the brake; the browser link redeems only on POST; `/internal/couplings` lists what the actor may see, §2.15.1; RFC-0136 stage 1, reference 0.1.386). 0.6.18 (0.6.18: **the ping names the last delivery** -- „Zuletzt angenommen: <time>“ from the node's counts (`gate-stats.json` beside `gates.json`, read-only), JSON `last_delivery`, §2.15; RFC-0135 stage 2b, reference 0.1.385). 0.6.17 (0.6.17: **a key from a hash** -- `issue_key` takes `secret_hash`, the hash of a secret its caller made; the record stores that hash and no readable key exists here; only a werkzeug password hash (scrypt or pbkdf2) is taken, §2.15; RFC-0135 stage 2, the portal's page „Tore“, reference 0.1.384). 0.6.16 (0.6.16: **a gate's access** -- Basic with the key as password and the gate's user name, taken at a gate only; one check for ping, templates, delivery and reading, the same 401 for every failure; `sap-user` never read, §2.15; RFC-0135 stage 1, reference 0.1.383). 0.6.15 (0.6.15: **an agent's assertion** -- fixed claims on a machine principal (`oaap machine propagate`) and the door `/platform/assertion` on every instance site, answered by identity only for a key limited to that instance, §2.11.1; RFC-0134 D10 a, reference 0.1.382). 0.6.14 (0.6.14: the authorization request MAY carry **`login_hint`** (OIDC Core 3.1.2.1) -- taken from the start's own parameter or from the `login_hint` in the return target, passed only when it is a plain name (`[A-Za-z0-9][A-Za-z0-9._@+-]{0,99}`), otherwise silently dropped; it prefills the provider's name field and proves nothing; the chat's QR code for the phone carries the verified e-mail, reference 0.1.379). 0.6.13 (0.6.13: **people invited by an app** -- `/people/v1` behind the gateway's door `/platform/people`: invite, resend, lock, unlock, read; the record made before the first login, role `partner`, limits, audit; RFC-0126 stage 1, reference 0.1.366). Before: 0.6.12 (bootstrap: **machine principals do not count** as users -- an app installed before the first administrator no longer locks the first-run wizard, and the first administrator is added next to the machine principals, never written over them, §2.5; found on a laptop demo node, I-68; reference 0.1.356). 0.6.11 (the people's key door `POST /internal/keys` refuses keys for the platform's machine principals (`instance:`, `remote:`, `client:`) and any scope with a dot (a platform capability such as `oaap.twin`, `oaap.authz.admin`, `oaap.cases.submit:<x>`), for every actor, audited as `key.refused`; one exception, RFC-0120 D2: a `client:` principal of the actor's own tenant with scope exactly `oaap.twin` and role `user` only -- until then a tenant_admin could mint them and act as an app on the twin, the authorization door or the cases door; the platform mints such keys itself, RFC-0120 §1.6, reference 0.1.346). 0.6.10 (the via check of 2.13 also for `oaap.ai.client:<chat>`, RFC-0104 stage 2). 0.6.9 (a seventh header **`X-OAAP-User-Idp`**: the person's binding at the tenant's OIDC identity provider as `<issuer> <sub>`, empty without one -- on the one list, so stripped, copied and kept out of the log like the others, 2.14, reference 0.1.307, RFC-0095 D2). 0.6.8 (**every node has its assertion key**: made at installation, on every update and at every app installation, never replaced -- 2.11, reference 0.1.302). 0.6.7 (**the discovery door**: `/verify?discover=` passes a gateway's catalog requests to a source without a person, the body parsed as JSON, the app seeing the gateway's machine principal -- 2.12.1, RFC-0073 §16, reference 0.1.300). 0.6.6 (**a client-sent `X-OAAP-Groups`/`X-OAAP-Tenant` is
  stripped** on every app route, 2.6; 0.6.5: **a bearer that is not ours** goes to the app when a
  session comes with it, 2.3, I-44; 0.6.4: **a chat acts as the person**, procedure A,
  RFC-0074 stage 1: `/verify?via=`, 2.13, and procedure I takes the
  platform's own assertion addressed to the gateway, 2.12; 0.6.3: **a person
  through an MCP gateway's door**,
  procedure I, RFC-0073 stage 2: `/verify?act=`, 2.12; 0.6.2: **a signed assertion of the person for the
  way out**: a sixth header `X-OAAP-User-Assertion`, 2.11; RFC-0066
  stage 1;
  0.6.1, **business authorization lives here**,
  `oaap.core.authorization` 0.1: one more state file and the routes
  `/internal/authz/*` and `/authz/effective`, 2.10; nothing changes for a
  node nobody grants anything on;
  0.6.0 (**a person's lifetime on the node**: users can be
  created on the node by command, a password somebody else chose must be
  changed at the first sign-in, a user carries two optional dates for
  dated deactivation and deletion, and a user can be deleted. See 2.4
  and 2.9; RFC-0046 §6)
- **Previous version:** 0.5.0 (a **second way to establish a session**: a
  tenant's own OIDC provider. Not a third method of *resolving* one —
  everything downstream, `/verify` included, cannot tell the
  difference, which is how RFC-0040 §6's promise that an app never sees
  the provider is kept structurally rather than by discipline. See 2.8;
  RFC-0041 K1/K4)
- **Earlier:** 0.4.0 (a user has an identity of its own — an
  immutable UUID, an e-mail field with a verification state, three
  further trusted headers, a deep link that survives the login, and a
  write lock on the user store; RFC-0040)
- **Maturity:** draft
- **Based on:** RFC-0001, RFC-0002, RFC-0007, RFC-0008, RFC-0026,
  RFC-0036, RFC-0038, RFC-0040, RFC-0046
- **Scope of this version:** the built-in provider with user
  management, plus — since 0.5.0 — logging in through a tenant's own
  OIDC provider (`oaap.core.tenant` 2.8). The built-in provider never
  goes away: the operator keeps a local password, and a tenant may keep
  local accounts beside a realm. Without that, a node's own login would
  depend on an app instance. 0.3.0 adds the `server_admin`
  role (RFC-0008) and free-form visibility groups (RFC-0007). 0.3.2
  adds the tenant membership of `oaap.core.tenant` 0.1 — a field and a
  migration, invisible while a node has one tenant. 0.3.3 makes that
  membership operative (`oaap.core.tenant` 0.2): the `tenant_admin`
  role, a tenant boundary the gateway enforces, and user management
  scoped to one tenant. Still invisible while a node has one tenant.
  0.3.4 names the self-service surface an app may use (2.7): the
  `/auth/*` guarantee on every entry point, and `GET /auth/whoami`.
  0.3.5 extends self-service (2.4) to a user's own `display_name`, per
  RFC-0036 D3 — the one field of their own record that carries no
  privilege. **0.4.0 applies RFC-0026's principle to the user record**
  (RFC-0040): the record gets an identity that is not its name, an
  e-mail field with a verification state, three further trusted
  headers, a login that returns the visitor to where they were going,
  and a lock on the file every change rewrites. Nothing is removed and
  nothing is renamed — the change is additive throughout, because
  `X-OAAP-User` is *de facto* immutable today and apps may already be
  relying on that.

## 1. Purpose

Provides user accounts, authentication, and the standard role model for
the platform. The built-in minimal identity provider (local user store,
username + password, managed in the portal) is the default and requires
no additional components.

Identity is the platform's single source of truth for *who* a request
belongs to and *which platform roles* they hold. Apps never authenticate
users themselves (deployment contract); they receive the verified
identity as trusted headers from the gateway and map platform roles to
their own business roles.

## 2. Interface

### 2.1 Standard roles

The standard roles from RFC-0002 and RFC-0008 exist on every
installation and are not user-definable in this version:

`server_admin`, `tenant_admin`, `support`, `admin`, `keyuser`, `user`,
`guest`, `partner`, `public`

`public` is a route marker (no authentication), never a role held by a
user account. A user account holds **one or more** of the other eight.

`support` (RFC-0039) is the read-only counterpart to `server_admin`:
the service provider who looks after this node and reads its node-wide
status surfaces, changing nothing. `partner` carries no platform
authority at all — it is the app-facing classification RFC-0002
defined, and nothing more.

`server_admin` (RFC-0008) is full platform administration authority —
users, groups, edge/external routing, backup, store, and the
visibility-group bypass (2.6). It is **never** forwarded to apps as
something app-specific to interpret; it exists only for platform/
CLI/portal gates. `admin` keeps its pre-0.3.0 meaning unchanged: an
app-facing role, forwarded to apps via `X-OAAP-Roles` exactly as
before, carrying no platform authority by itself. The two are granted
independently — a user can hold `admin` (full administrative function
inside one app) without holding `server_admin` (control of the OAAP
server itself), and vice versa.

`tenant_admin` (0.3.3, RFC-0008's deferred half) is administration
authority **inside one tenant** — the tenant of the holder's own user
record, never one named in a request. It is a platform role like
`server_admin`, is likewise never forwarded to apps as something to
interpret, and is bounded by three rules that `oaap.core.tenant` 2.3
states in full: it may not grant `server_admin`, it may not touch a
user of another tenant, and the tenant it acts in comes from the actor.
Without those, the role is a two-step path to the whole node.

### 2.2 User model

Each user account has at least:

| Field            | Rules                                                                           |
| ---------------- | ------------------------------------------------------------------------------- |
| `id`             | **the identity** (0.4.0): a UUID, assigned at creation, immutable and never reused — see below |
| `username`       | unique, immutable in this version, `[a-z0-9][a-z0-9._-]*`, 2–40 chars, lowercase — **a name, not the key** |
| `display_name`   | optional free text, max 80 characters; carried to apps since 0.4.0              |
| `email`          | optional address (0.4.0), max 254 characters; see the verification rule below    |
| `email_verified` | boolean (0.4.0); false unless somebody proved the address                        |
| `roles`          | non-empty subset of {server_admin, tenant_admin, support, admin, keyuser, user, guest, partner} |
| `groups`         | free-form visibility tags (RFC-0007), default empty — see 2.6                   |
| `tenant`         | the tenant this user belongs to (`oaap.core.tenant` 1.1); absent means the default tenant |
| `active`         | boolean; inactive users cannot sign in and existing sessions stop verifying     |
| `must_change_password` | boolean (0.6.0); while true a session reaches the password page and nothing else — see 2.9 |
| `deactivate_at`, `delete_at` | optional moments (0.6.0), UTC; acted on by a worker, never by a request — see 2.9 |
| `schedule_reason` | optional text, max 80 characters (0.6.0): why the dates exist, e.g. `cohort kurs-2026-10` |
| password         | stored only as a salted hash; minimum length 8                                  |

**The identity is not the name (0.4.0, RFC-0040 D1).** RFC-0026 settled
this principle for the platform — *identity is a UUID, and every name a
human reads is an alias that may change* — and applied it to instances
and tenants. The user record was the one place it was never applied.

- `id` MUST be a UUID, assigned when the record is created, **immutable
  and never reused**, including after deactivation. No operation
  changes it; a request that names one is ignored, not honoured.
- Existing records receive one on the first start after the update
  (2.5). An implementation MUST NOT leave a record without an `id`: the
  absence is not an error anybody sees, it is an app anchoring its
  permissions on an empty string.
- `username` keeps its present meaning, spelling and content
  (RFC-0040 D3). It is *de facto* immutable today only because no
  rename and no delete operation exists (2.4) — that is a gap, not a
  guarantee, and it is exactly why the identity is introduced before
  anybody writes a permission model against the name.
- **Renaming a user remains out of scope.** This version makes one
  possible later without breaking anyone; it does not offer one.

**The address, and whether anybody proved it (0.4.0, RFC-0040 §3.2).**
`email` and `email_verified` always travel together.

- Setting a **different** address MUST clear `email_verified`. An
  address that changed is an address nobody proved, and a flag left
  standing from the previous one is a lie the platform would then put
  in a header.
- The flag is set only by a deliberate assertion: in this version an
  administrator stating that the address belongs to the person, later
  the verification flow a foreign identity provider brings (RFC-0040
  §6). **This version adds no e-mail sending and no verification mail.**
- Validation is deliberately loose (one `@`, something either side of
  it, no spaces, at most 254 characters). The platform is not the
  arbiter of address syntax; the flag, not the pattern, is what says
  whether an address is real.

**Tenant membership (0.3.3).** A user belongs to exactly one tenant.
The field is written by the migration of `oaap.core.tenant` 1.5, and
from 0.3.3 it is **chosen when the account is created** and never
changed afterwards: moving a user between tenants is moving a person
between customers, and the honest form of that is a new account, not a
field edit. A tenant named in a create request MUST be one this node
has (`oaap.core.tenant` 2.5: unknown never means default), and a
`tenant_admin` may name only their own.

It still changes **nothing** on the app side: no new header, no change
to the login screen, and no way for an app to learn which tenant its
caller belongs to. The day an app needs to know, the boundary is in the
wrong place (RFC-0022 non-goals). What it does change is *where the
session may go* — see the tenant restriction in 2.3.

### 2.3 Authentication contract with the gateway

- Identity issues a session on successful login; the gateway calls
  identity's verify endpoint on **every** request to a protected route
  (forward auth, RFC-0002 default deny).
- On success, verify returns **five** trusted headers (0.4.0; the first
  two unchanged since RFC-0002) — **six since 0.6.2**, the sixth being
  `X-OAAP-User-Assertion` of 2.11, and the gateway copies them onto the
  upstream request. On failure it returns a redirect to the login page
  (browser flows) or 401/403.

  | Header | Content |
  | --- | --- |
  | `X-OAAP-User` | the username — a name, unchanged |
  | `X-OAAP-Roles` | comma-separated roles |
  | `X-OAAP-User-Id` | the `id` of 2.2 — **the thing an app anchors on** |
  | `X-OAAP-Display-Name` | the display name, may be empty |
  | `X-OAAP-Email` | a **verified** address, or empty — see below |
  | `X-OAAP-User-Assertion` | a signed assertion for the way out (2.11), or empty |

  - **All of them (five, six since 0.6.2) MUST be returned on every success, empty where there is
    no value.** A header the answer leaves out is a header whose
    client-sent value has nothing to overwrite it, and the
    anti-spoofing guarantee (4.6) works by overwriting. Apps MUST read
    empty and absent as the same thing.
  - **They MUST come from the one verify answer**, written by the same
    copy list the gateway already uses — one source, no second truth.
  - **An unverified address is NOT sent** (RFC-0040 D2). An address
    arriving in a platform header is read as proven whatever flag
    stands beside it, and handing over an unchecked claim is the wrong
    default. `X-OAAP-Email` therefore carries a verified address or
    nothing at all. (The requesting project asked for the address plus
    a flag; this is the narrower answer and can be widened later
    without breaking anybody.)
  - **Header encoding (RFC-0040 D4).** `X-OAAP-Display-Name` and
    `X-OAAP-Email` MUST be **UTF-8 percent-encoded** unless the value
    is printable ASCII *and* contains no `%`, in which case it is sent
    plain so the common case stays readable. The percent sign is
    included so that the instruction to apps has no exception:
    **always percent-decode.** Arbitrary Unicode in an HTTP header does
    not fail cleanly — it is mojibake in one app and a dropped header
    in another, discovered in production.
  - **The rule apps are given** (App Deployment Contract): *anchor on
    `X-OAAP-User-Id`, display `X-OAAP-User` and `X-OAAP-Display-Name`.*
    That is RFC-0026's sentence, one level down.
- Verify accepts an optional role restriction (`?roles=a,b`); the
  session must hold at least one of the listed roles (route-level
  authorization, spec `oaap.apps.runtime` 2.4). No bypass exists for
  this check — `server_admin` does not automatically satisfy a role
  restriction it is not itself listed in (RFC-0008: it carries no
  implied app-facing role).
- Verify accepts an optional group restriction (`?groups=a,b`,
  RFC-0007) — an ADDITIONAL check alongside roles: the session must
  hold at least one of the listed groups, **unless** it holds
  `server_admin`, which bypasses the group check unconditionally
  (2.6). Absent, this parameter changes nothing (today's behavior).
- Verify accepts an optional **tenant restriction** (`?tenant=<id>`,
  `oaap.core.tenant` 3.1) — the boundary of belonging, enforced here
  and nowhere else. The session's user must belong to the named tenant,
  **unless** it holds `server_admin` (RFC-0022 D5: the operator may
  reach everything, and the audit log is the counterweight). A tenant
  parameter naming a tenant this node does not have is refused, never
  treated as the default one. Absent, this parameter changes nothing —
  which is why nothing changes on a single-tenant node.
- **A refusal must be readable across origins** (RFC-0038 follow-up).
  Every refusal a generated gateway site can produce comes from here —
  the verify endpoint and the throttle check are the only forward-auth
  calls such a site makes — so the rule belongs here and nowhere else. A
  refusal answering a request whose `Origin` is **not** the origin of the
  site it was aimed at MUST carry that origin in
  `Access-Control-Allow-Origin`, add `Vary: Origin`, and expose
  `WWW-Authenticate`; it MUST NOT carry
  `Access-Control-Allow-Credentials`. A refusal that would be a redirect
  to the login form MUST instead be `401` with `WWW-Authenticate`, unless
  the request is a browser navigation. The full rule and its reasons are
  in `oaap.core.gateway`.
  The site's own origin is determined from the forwarding headers the
  gateway sets, never from the host identity itself was reached at —
  which is always the internal service address and therefore useless
  here.
- **A sign-in belongs to the page it is on** (0.6.40). `POST /auth/login` and
  `POST /auth/terminal` answer `403`, set no cookie and end no session when
  another site's page sent them; otherwise that page could sign a visitor in
  with an account of its own, unnoticed. `Sec-Fetch-Site` decides where the
  browser sends it: only `same-origin` and `none` pass, since a neighbour
  under the node's name (`same-site`) is another app. Without it (plain http)
  the host in `Origin` must be the host the visitor called; `null` does not
  pass. A request with neither header is no browser's form and is judged by
  its credentials alone.
- **A WebSocket belongs to the page it is on, too** (0.6.45). The browser
  sends the session's cookie with a WebSocket to every address under the
  node's name, and no CORS rule keeps the opening page from reading it. So
  `/verify` answers `403` to a WebSocket handshake that carries a session and
  comes from another site's page; the check is the one above, and on plain
  http the port must match as well, since there every instance is a port of
  the same host. The handshake is recognised by `Sec-WebSocket-Key`,
  `Sec-WebSocket-Version` or `Sec-Fetch-Mode: websocket`. An API key is not
  sent by itself and passes from anywhere; a handshake with neither
  `Sec-Fetch-Site` nor `Origin` is a script. An app reached without sign-in
  (`public`) is not asked here and has to check `Origin` itself.
- **A refused request keeps its return target (0.4.0, RFC-0040 §5).**
  Until 0.3.6 the loss was total: the refusal redirected to the login
  form with no return target, and a successful login redirected to `/`.
  Only the *instance* survived, because the browser stays on the same
  hostname. An invitation link is the ordinary case this breaks, and
  invitations are how every delegated-administration model brings
  people in.
  - The refusal MUST carry the originally requested **path and query**
    to the login form, and a successful login MUST return the visitor
    there.
  - **Only a local path may be accepted** (RFC-0040 D5): it MUST begin
    with a single `/`, MUST NOT begin with `//` or `/\`, MUST carry no
    scheme and no host, and MUST contain no control characters;
    anything else falls back to `/`. A return target taken from a URL
    is the classic open-redirect hole — a link to our own login page
    that sends the visitor to somebody else's site *after* they signed
    in — so the rule belongs in the specification, not in a code
    review. The value MUST be validated again when it comes back from
    the form: it travelled through the visitor's browser.
  - **A deliberate sign-out carries no return target.** Somebody who
    signs out asked to leave the page they were on.
  - A **fragment** (`#…`) is never involved: browsers do not send it to
    a server. It survives a redirect on its own if the browser carries
    it, and the platform makes no promise about that.
- **Fresh state per request:** verify MUST evaluate the *current* user
  store on every call. Deactivating a user or changing their roles or
  groups takes effect on their next request — waiting for re-login is
  not acceptable. (Sessions may cache the username, never the roles or
  groups.)
- **A bearer that is not ours (0.6.5, I-44).** An `Authorization: Bearer`
  whose token does not begin with `oaapk_` belongs to the app (a Keycloak
  console, a single-page app with its own OIDC tokens), not to the
  platform. If a session cookie comes with it, verify MUST resolve the
  **session** and ignore the token; the token travels on to the app as
  before, and roles, groups and the tenant boundary apply unchanged.
  Without a session the answer stays the machine's: 401 with
  `WWW-Authenticate`, never a redirect. A token that begins with
  `oaapk_` is always resolved as a key, valid or not, and a session beside
  it changes nothing -- a broken key MUST NOT be rescued by a cookie that
  happens to come along. Before 0.6.5 every bearer was read as a key, and
  an app with tokens of its own failed behind any signed-in route
  (found with Keycloak 0.1.6, 2026-11-09).

### 2.4 User management

- Managing users is restricted to sessions holding `server_admin`
  (RFC-0008 — this operates on the server itself) or, **within their
  own tenant only**, `tenant_admin` (0.3.3). The portal provides the
  UI; identity provides the operations.
- **A `tenant_admin` sees and changes only their own tenant's users.**
  A request naming a user of another tenant is answered exactly as a
  request naming a user who does not exist: "not found". Answering
  "forbidden" would confirm that the username is taken on this node,
  which is already an answer across the boundary.
- **A `tenant_admin` may not grant a role whose authority reaches past
  a tenant** — `server_admin` and `support` — and may not grant
  `tenant_admin` outside their own tenant. All are refused, not
  silently dropped.
- **An account that holds such a role is not theirs to change (0.6.37)**,
  even when it is registered in their own tenant: whoever sets the
  password of a `server_admin` is one from then on. For a user holding
  `server_admin` or `support`, a `tenant_admin` MUST be refused with 403
  and a sentence -- the account is in their list, so its existence is no
  secret -- for update, set password, delete, the bulk operations, and
  issuing a key or a platform-key coupling on that account. The holder's
  own self-service (password, display name, phones) and keys on oneself
  are untouched.
- Operations: **list** users (never exposing password hashes),
  **create** (username, initial password, roles, groups, display name,
  e-mail address), **update** (roles, groups, display name, e-mail
  address and its verification flag, active flag, the two dates of 2.9
  — not the username and **never** the `id`), **set password** (an
  administrator sets a new password for any user they may manage),
  **delete** (0.6.0, see below).
- **An address is created unverified (0.4.0).** Create accepts an
  address and stores it with `email_verified` false: an address an
  administrator types is not thereby proven. Asserting it is a
  separate, deliberate update. An assertion arriving together with a
  *changed* address MUST be refused (2.2) — and the refusal MUST be
  visible to whoever made it, not swallowed, or an administrator
  leaves the page believing an address was proven.
- **A user's `id` is visible to the administration surface**, so that
  the one field a support question is about can be looked up. An
  address is only ever shown together with its verification state.
- **A deleted person's sessions end with the account, also when the
  username is given away again (0.6.37).** A session names its person by
  username and `session_epoch`, so a new account MUST NOT start at an
  epoch an earlier account of that name can have had; the reference starts
  it at a random number (the clock is not enough: each password change
  counts one up). Accounts from before keep theirs.
- **Last-server_admin protection:** an operation that would leave the
  platform without at least one *active* user holding `server_admin`
  MUST be rejected (losing the last one would lock everyone out of
  user, edge, external-route and store management). There is no
  equivalent protection for `admin` any more — it is an ordinary
  app-facing role.
- **Self-service password change:** every signed-in user can change
  their own password by providing the current one.
- **A new password ends the phones too (0.6.39).** Whoever sets a password
  for somebody (portal, `oaap user password`), or removes a binding to a
  provider (`oaap user unbind`), separates that person's paired phones
  (2.17) and drops their open pairing codes, as the sessions end. On the
  self-service change the page names the paired phones and asks whether
  they stay; without the tick they are separated. A forced change has no
  such choice, and an open pairing code ends in every case. A password kept
  at a tenant's own provider is changed there, unseen by the platform: such a
  person's phones are separated on the page *Geräte*.
- **Self-service display name (RFC-0036 D3, 0.3.5):** every signed-in
  user can change their own `display_name` — the one field of their
  own record that carries no privilege, so there is no security reason
  it stayed admin-only. Every other field of the user record (roles,
  groups, tenant, username, active flag) stays admin-only, unchanged
  — this route touches nothing but the display name.
- **Deleting a user (0.6.0, RFC-0046 §6.4).** The open point of 0.5.0
  is decided for this case: **a user may be deleted.** The record
  disappears; the audit log keeps the username and the `id` as text
  (entries already written must stay readable), and an app that stored
  the username keeps a string that no longer resolves — which is what
  "the person is gone" should look like. Sessions of the deleted user
  stop verifying by themselves. The operation MUST be refused, with the
  reason, when:
  - the target holds `server_admin` (the node keeps its administrators;
    give the role away first);
  - the target is the last user holding `tenant_admin` of their tenant;
  - the target is the actor (nobody is told what happened afterwards);
  - the target has an API key that is neither revoked nor expired
    (revoke it first: deleting the principal would leave a credential
    naming nobody);
  - the target belongs to another tenant of a `tenant_admin` actor —
    answered "not found", as everywhere in this section.

  Whether a person's *instances* are gone is not identity's to know;
  the caller that owns that rule (the cohort tool, RFC-0046 §5) asks
  before it calls delete. **A deleted username may be created again**
  and is then a different person with a new `id` — which is exactly why
  apps anchor on the `id` (2.2).
- **Create on the node (0.6.0, RFC-0046 §6.1).** Besides the portal, a
  user can be created on the machine (`oaap user add <name> --roles …
  --groups … [--tenant …] [--password-file F | --generate]`) and by the
  same function from other tools on the node. The rules are the
  portal's, because it is one function: `tenant_admin` inside their
  tenant, an address stored unverified, no `server_admin` **by this
  door** (the node's administrators are made at setup or in the portal).
  `--generate` prints the password once and stores it nowhere but as a
  hash. `oaap user delete` and `oaap user schedule` are the matching
  commands for the operations above and 2.9; `oaap user delete` names
  what it deletes and asks for the name again unless `--yes`.

### 2.5 Bootstrap

The first user is created via the portal's first-run wizard, protected
by the one-time setup token (see `oaap.core.host` 2.2). Until setup is
completed, no other request is served. The first user receives the
roles `server_admin`, `admin` and `keyuser` (RFC-0008: the common
single-operator install needs no further role setup — this user can
both administer the platform and use every app's own admin functions,
and can designate further server admins).

"No user yet" means **no person** yet (0.6.12). Machine principals
(RFC-0027: an app instance, a remote node, a client) never sign in with
a password, so they do not count: an app installed before the first
administrator -- a profile run on a fresh node -- brings its machine
principal along, and the wizard still opens. The first administrator is
**added** to the user store next to them; the store is never written
over, since a lost machine principal cuts its app off. A setup that
names an existing machine principal is refused. A record without a kind
(written before RFC-0027) counts as a person.

**Identity backfill (0.4.0, RFC-0040 §7).** On every start, a record
without an `id` receives one, written once. This is deliberately
**not** guarded by a run-once flag, unlike the migrations below: those
change what a record *means* (a role granted, a tenant joined), so
repeating them would undo an operator's cleanup. Filling in a missing
identity changes no meaning and is idempotent — and without the flag it
also heals what a flag would miss: a user store restored from a backup
older than the update, a file edited on the machine, a creation path
nobody remembered. Together with the rule that every write assigns a
missing `id`, a record without an identity survives neither a write nor
a restart.

**Upgrade migration (RFC-0008, one-time):** on the first start after
adding `server_admin`, every existing user holding `admin` also
receives `server_admin`, so nobody presently trusted with the server
loses access when the two roles split apart. Recorded by a flag so it
runs exactly once; after this point the two roles are granted
independently.

### 2.6 Visibility groups (RFC-0007)

- `groups` is a free-form list of short tags on a user record — no
  group registry, no rename/delete workflow; a group exists the moment
  any user carries the tag (deliberately simple, matching the
  `oaap.apps.runtime` `visibility` field on app instances, spec 2.7).
- Validation mirrors usernames: lowercase `[a-z0-9][a-z0-9._-]*`, max
  40 characters, deduplicated.
- Checked by `/verify`'s optional `?groups=` parameter (2.3) —
  identity does not know about app instances or their visibility
  setting; the gateway config generator supplies the group list to
  check per route, exactly as it already does for roles.
- `server_admin` bypasses every group restriction unconditionally
  (2.1) — the platform administrator sees and reaches every instance
  regardless of visibility.
- No `X-OAAP-Groups` header exists or is planned — groups are a
  platform-level visibility switch, not part of the App Deployment
  Contract. An app that wants group-aware behavior has no API for that
  in this version. Because the name is in the platform's namespace, the
  gateway strips a **client-sent** `X-OAAP-Groups` (and `X-OAAP-Tenant`,
  which the platform does not set on an app request either) on every
  app route, at site level, before authentication (0.6.6; reference
  0.1.296). Until then both passed through unchanged — measured
  2026-11-17 — and an app that read them believed the client.

### 2.7 The self-service surface an app may use (0.3.4)

Apps render their own chrome. The platform owes them the *facts* about
the person in front of the screen and the *addresses* of the actions it
owns — never the widget.

- **`/auth/*` is reachable on every instance entry point**, not only on
  the portal, because the gateway reserves that prefix on every
  generated site (`oaap.core.gateway`). An app may therefore link to
  `/auth/password` and `/auth/logout` **relative to its own address**,
  with no platform change and no cross-origin request. This is a
  guarantee, not an accident of the current configuration.
- **`GET /auth/whoami`** answers the same question `/verify` answers,
  in a form a page can read: JSON describing **the caller and nobody
  else**. It authenticates exactly like every other route — a session
  cookie or an API key (RFC-0027), resolved by the one shared method
  list — and refuses an unauthenticated caller with 401 rather than a
  login redirect, because its caller is a script, not a browser
  following links.
- **Why nobody is signed in (0.6.41).** The 401 of a session carries
  `reason`: `locked` when this browser's own sign-in ended because its
  account was deactivated, else `signed-out`. A page needs the difference:
  a sign-in that ran out is repaired by signing in, a locked account is
  not. The answer comes from the browser's own signed cookie and MUST NOT
  be given for a name somebody merely claims; it is checked again on every
  question, ends with an unlock, a sign-out or a new sign-in, and is not
  given at another tenant's place. A page that calls its app in the
  background SHOULD ask without following redirects
  (`redirect: "manual"`), and ask `whoami` when it meets one.
- **Fields:** `username`, `id` (0.4.0 — the same value
  `X-OAAP-User-Id` carries), `display_name` (empty string when unset —
  never invented from the username), `email` (0.4.0 — a **verified**
  address or an empty string, exactly the rule the header follows;
  **not** percent-encoded, because JSON carries Unicode natively and
  D4's encoding exists only for HTTP headers), `roles` (exactly the
  list `X-OAAP-Roles` carries for this request), `kind` (`human` or
  `machine`), and `links`, an object holding the addresses the app may
  offer: `password` and `logout` for a human, `logout` only for a
  machine principal, which has no password to change. `logout` is a
  **POST**, not a link — a sign-out that any foreign page can trigger
  by embedding an image is a nuisance, not a feature. Identity accepts
  no GET there, so the rule enforces itself.
- **The roles field and the header MUST be the same list.** whoami is a
  second *reading* of one truth, never a second truth. An
  implementation that computes roles separately here is wrong even
  while the two agree.
- **No tenant is returned, and none will be.** The tenant boundary is
  enforced at the gateway before the app is reached (2.3,
  `oaap.core.tenant` 3.1). Handing an app its caller's tenant would
  invite the app to filter by it — a second, weaker enforcement one bug
  away from a leak between customers, and on a single-tenant node it
  would additionally make tenants visible where nothing may be
  (`oaap.core.tenant` 2.4).
- **No groups are returned**, for the reason 2.6 already gives for the
  absent header: visibility is a platform switch, not part of the App
  Deployment Contract.
- **The answer MUST NOT be cached** (`Cache-Control: no-store`): it
  describes the current session, and a shared cache holding it would
  hand one person's name to the next.
- **A machine principal has no self-service (0.6.35, RFC-0159 D17).**
  `/auth/profile` and `/auth/password` MUST refuse its session with 403,
  reading and writing alike. A terminal's session belongs to whoever
  stands in front of it; until 0.6.34 that person could change the
  terminal's display name, which apps show beside entries. The name is
  set where the machine is managed.
- Beyond this, no self-service exists in this version. A user can
  change their own display name (2.4, 0.3.5) and their own password;
  their roles, groups, tenant, active flag, `id` and **e-mail address**
  stay admin-only. The address is deliberately not self-service while
  the platform cannot send a verification mail: a self-set address
  could never be more than unverified, and would therefore reach no app
  anyway (2.3).

### 2.8 Logging in through a tenant's provider (0.5.0, RFC-0041)

The relying party is **this service**, not the gateway: everything an
OIDC client needs is already here — the reserved `/auth/*` surface on
every entry point, the session cookie and its epoch, the login throttle
and the return target. The gateway owns none of it and would need a
second notion of a session.

**This is not a third method in the resolution order.** It is a second
way to establish the session that the first method reads. `/verify`,
the identity headers, the tenant boundary and every app are unchanged,
and an app MUST NOT be able to tell how the person authenticated.

- The entry point decides which tenant's provider is offered, and
  therefore which tenant the principal belongs to
  (`oaap.core.tenant` 2.8, RFC-0041 K5). A host that names no tenant of
  this node offers nothing.
- The authorization request MUST carry `state`, `nonce` and PKCE, and
  the response MUST be checked against all three, plus the issuer, the
  audience and the expiry. It MAY carry `login_hint` (0.6.14): only a plain
  name passes, anything else is dropped without failing the login; the hint
  is a suggestion for the provider's name field, never an identity, and it
  changes nothing that is checked on the way back. A redirect on the back channel MUST be
  refused: on the token endpoint it is a request to send the client
  secret somewhere else.
- A provider that cannot be reached refuses the login with a sentence
  naming which provider and what failed. It MUST NOT fall back to a
  local password, and MUST NOT create a session on an unverified
  assertion.
- A record created this way has **no local password**, and the local
  login form MUST say so explicitly rather than rely on what a hashing
  library does with an empty value.
- The write lock of 0.4.0 §4 becomes load-bearing here: this is the
  first path on which user records are created by **incoming traffic**
  rather than by an administrator.
- An address a provider asserts is carried across with its verification
  flag and not without it — §2.2's rule is what keeps an unproven
  address out of `X-OAAP-Email` without anybody adding a line for
  foreign providers.

### 2.9 A person's lifetime (0.6.0, RFC-0046 §6)

**The forced change (D2).** `must_change_password` is set when a human
account is created and whenever an administrator sets a password for it
(portal, `oaap user password`); a machine principal has none. A caller
that really means an initial password to keep says so (`false`; on the
CLI `--keep-password`). It is cleared by the self-service change and
nowhere else.

While it stands, **a session** — the browser cookie — reaches the
password page and nothing else:

- the login answers with a redirect to `/auth/password`, carrying the
  place the person was going (2.3, the return target rules apply);
- `/verify` and `/auth/whoami` do not treat the session as a principal:
  a navigating browser is redirected to the password page, anything else
  (a script, a WebSocket upgrade) is answered `403` with the reason —
  never a redirect a script would follow into an HTML page and call
  success. The rule lives in the one function both read, so no route can
  forget it;
- the change MUST produce a *different* password than the one just used —
  otherwise the flag would fall and the handout's password would stand;
- the change is recorded (`user.password-changed`).

An **API key** is not a session and is not affected: it was issued
deliberately by an administrator for a principal, and the forced change
guards the *browser* way in with a password that another person knows.

**The dates.** `deactivate_at` and `delete_at` are moments, UTC, given as
`YYYY-MM-DD` (the start of that day) or with a time. Rules:

- settable by whoever may edit the user (2.4), on create and on update;
  in an update a field **absent** from the request keeps what the record
  has, and `""` clears it — an edit form that does not send them must
  not clear them by saying nothing;
- a moment **not in the future** is refused, not silently fired — except
  a value the record already holds (a date that has since passed does
  not make an unrelated edit impossible);
- `delete_at` MUST be after `deactivate_at` when both are set;
- a holder of `server_admin` gets no dates (the node's last
  administrator cannot leave on a timer);
- every change is recorded, with the reason.

**Nothing in this version acts on the dates.** They are data. The daily
worker that deactivates and deletes (RFC-0046 §5) is a later step; it
lives on the host because "an empty seat" (no instance of the person is
left) is a fact only the host knows, and it uses the operations above,
so that every refusal of 2.4 applies to it as well.

### 2.10 Business authorization (0.6.1, `oaap.core.authorization` 0.1)

Identity holds the state of what a person may do *inside* an app: the
declarations apps registered, the tenant's roles, collections and
assignments, in `authorization.json` (atomic write, its own lock). It does
not touch the platform roles: no function of this section can read or write
`roles` of a user.

- `/internal/authz/*` — internal key plus `actor`, like the user routes; a
  `tenant_admin` acts in their own tenant, a `server_admin` must name one.
  Every change is an entry in the tenant's log (`authz.*`).
- `GET /authz/effective?user=<id>` — authenticated **by identity itself**
  (no forward-auth header is trusted): a bearer key made for scope
  `oaap.authz` for an instance principal, nothing else. An unscoped key, the
  twin's key, a session — all refused. The answer is for the instance's own
  app and tenant, taken from what the host recorded when it minted the key;
  a person of another tenant is unknown (404), not an empty list.

The gateway routes `/authz/*` to identity with the identity headers
stripped. See `oaap.core.authorization` for the rules.

### 2.11 The person, signed, for the way out (0.6.2, RFC-0066 stage 1)

Where an app calls a destination **as the person it is serving**
(`oaap.net.destinations` 2.9), the destination must be able to tell
that person from a name the app made up. Verify therefore adds a sixth
header:

```text
X-OAAP-User-Assertion: <base64url header>.<base64url claims>.<base64url HMAC-SHA256>
```

- **Claims:** `v` (1), `sub` (the person's `id`), `usr` (username),
  `ten` (tenant id), `aud` (the instance of the verify call, its
  `?instance=` parameter), `iat`, `exp` (**5 minutes** later), `prop`
  (the propagated attributes below; may be empty).
- **Signed with the node's assertion key**, a random key the host
  keeps in its own directory, mounted read-only into identity and into
  the one service that checks assertions. Without that key verify
  returns the header **empty** — no assertion is better than one
  nobody can check. **Every node has the key (0.6.8):** the host makes
  it at installation, on every update and at every app installation,
  once, and never replaces a key that is there. Before 0.6.8 it was made
  only when a propagation destination was created or an app declaring
  `may_grant` was installed (`oaap.core.authorization` 2.12, the second
  reader of an assertion) — a chat or an MCP gateway needs it just as
  much and triggered neither, so a node could run a chat whose every
  round was refused (oaapx01, 2026-11-18). A list of who needs it was
  the defect; there is none. The node's status names a missing key and
  does not count the node as healthy.
- **Only for a person** (`kind: human`) and only when the call names an
  instance. A machine principal, an API key, or a verify without
  `instance` gets the header empty.
- **Propagated attributes** come from the tenant's provider at sign-in
  (2.8): claims named `sap_user` or `sap_user_<x>` (`<x>` lower-case
  letters and digits, at most 16), each a string of at most 64
  characters `[A-Za-z0-9_.@-]`, are stored on the user record
  (`idp.propagate`) and **replaced at every sign-in** — a claim the
  provider no longer sends disappears. Nothing else is propagated in
  0.6.2; a person with a local password has none.
- The gateway strips a client-sent `X-OAAP-User-Assertion` like every
  identity header, and strips it again on every destination call that
  is not a propagation (destinations 2.9.7). An app treats the header
  as opaque: it copies it, it never parses or trusts it.

#### 2.11.1 An agent's assertion (0.6.15, RFC-0134 D10 a)

- A **machine principal** (an agent of RFC-0067) MAY carry **fixed claims**
  (`fixed_propagate`), set only by the node's operator
  (`oaap machine propagate NAME --tenant T --set sap_user=USER | --clear`),
  audited as `machine.propagate`. They pass the same filter as a sign-in's
  claims (`sap_user`, `sap_user_<lower>`, values `[A-Za-z0-9_.@-]{1,64}`); a
  claim no sign-in could carry is refused. They are honoured **only** for kind
  `machine`; a person's claims come from their sign-in and nowhere else.
- The gateway's forward authentication still gives a key **no** assertion
  (2.11): the agent's assertion has its own door. Every instance site carries
  **`/platform/assertion`** (not in a login-only or rehearsal state); the block
  rewrites to identity's `/agent-assertion?instance=<this instance>&tenant=<its
  tenant>` whatever the client sent. Identity answers `200 {"assertion",
  "expires_in"}` (`Cache-Control: no-store`) only for a key that is **limited to
  exactly this instance**, whose principal is a machine **of the same tenant**
  with fixed claims; otherwise `401` (no key), `403` (another instance, an
  unscoped key, not a machine, another tenant) or `404` (no fixed claim, with
  the command to set one). The assertion is the one of 2.11 (same key, same
  five minutes, audience = this instance), so connect checks it unchanged.

### 2.12 A person through an MCP gateway's door: procedure I (0.6.3, RFC-0073 stage 2)

A verify call with `act=oaap.mcp.sources:<gateway>` comes only from the
door `oaap.apps.runtime` 2.32.1 writes (the parameter is part of the
generated `forward_auth` URI, never of a client request). It is answered by
a check of its own, every call, in this order:

1. **The gateway's key.** `Authorization: Bearer` must be an API key
   limited to **exactly** `oaap.mcp.sources:<gateway>` whose principal is
   the machine `instance:<gateway>`. An unlimited key — also one of that
   same principal — and a key limited to anything else are refused.
   Missing: `401`; wrong scope: `403`.
2. **The same tenant.** The gateway principal's tenant equals the tenant
   the door names; otherwise `403`.
3. **The act token** in `X-OAAP-Act-Token`: RS256 with at least 2048 bits
   against the key with its `kid` from the tenant provider's JWKS (fetched
   from the discovery document's `jwks_uri`, only on the issuer's own
   origin, an unknown `kid` refetched at most once a minute); `iss` exactly
   the tenant's issuer; `aud` contains the tenant's client (the platform's
   own client of the realm, 2.8) — a token addressed to the gateway is
   refused; `exp`/`nbf`/`iat` with 30 s leeway; `sub` present. Missing or
   failing: `401` with the reason as a sentence, never the token.
   **Or, since 0.6.4, the act assertion** in `X-OAAP-Act-Assertion`: the
   platform's own assertion (2.11) with `aud` = **this gateway** — what the
   gateway received at a chat's via door (2.13). Checked with the node's key
   like any assertion, `ten` = the door's tenant; the person is the record
   with that id, a person (`kind: human`), active, of that tenant, otherwise
   `403`. An assertion addressed to anything else — the chat, the source —
   is `401`. Both headers together are refused (`401`): one credential per
   call. With an act assertion step 4 does not apply (the platform named
   the person itself); the audit line carries `(A)` instead of `(I)`.
4. **The person** is the record bound to `{provider, sub}` in that tenant
   (2.8), and nothing the gateway says. **No binding: `403`** with
   „Diese Person hat sich an diesem Ort noch nie angemeldet — einmal im
   Portal anmelden.“ — this door creates no record. A deactivated record or
   a machine: `403`.
5. **Maintenance** of the source as for a session (RFC-0059).
6. **The route:** roles, visibility groups and tenant boundary exactly as
   the ordinary verify, against the person: `403` with the same sentences.

On success: `204` with the person's six headers (2.3, 2.11) built by the
same function as for a session, the assertion's `aud` = the source.
**Every act is a line `mcp.act` in the tenant's audit log** — subject the
source, actor the gateway principal, the person in the detail; refusals
(token, binding, route) with result `denied`. Never a token.

There is **no fallback**: a failed act is a refusal, never a call as the
gateway (RFC-0065 D8). The one exception is 2.12.1, and it carries only the
catalog requests.

#### 2.12.1 The discovery door: the catalog without a person (0.6.7, RFC-0073 §16)

A verify call with `discover=oaap.mcp.sources:<gateway>` comes only from the
discovery door `oaap.apps.runtime` 2.32.5 writes. Checked every call:

1. **The gateway's key and the same tenant** exactly as 2.12 steps 1 and 2.
2. **No person.** An `X-OAAP-Act-Token` or `X-OAAP-Act-Assertion` is
   refused (`401`): this door names nobody.
3. **The request.** `X-Forwarded-Method` is `POST` and `X-OAAP-MCP-Request`
   (the request body, put there by the door, strict base64 of UTF-8; a
   header that does not decode is `403`) is **parsed as JSON** — never
   matched as text — into exactly one JSON-RPC 2.0 request object without a
   duplicate key, at most 8 KiB, whose `method` is one of `initialize`,
   `notifications/initialized`, `ping`, `tools/list`, `resources/list`,
   `resources/templates/list`, `prompts/list` — or `resources/read` whose
   `params` hold only `uri` (and `_meta`) and whose `uri` begins with
   `ui://`: the views of MCP Apps the gateway pins with their tool
   (`oaap.ai.mcp-gateway` §4.3). Or `DELETE` (closing the session) without a
   body. Anything else — a call, a read, `prompts/get`, a
   batch, a response, a `GET`, no body — is `403` with the reason.
4. **Maintenance** of the source as for the gateway's principal (RFC-0059).
5. **The route** of the source against the **gateway's machine principal**:
   roles and visibility groups as the ordinary verify; `403` with a sentence
   naming the gateway's principal.

On success: `204` with the six headers of `instance:<gateway>` and an
**empty assertion** (2.11: no person is at the screen). An app that lists
differently per person shows the gateway the list for its principal; calls
still run as the person (2.12, 2.13). A line `mcp.discover` in the tenant's
audit log for each session opened (`initialize`) and for every refusal —
subject the source, actor the gateway principal; never the body.

### 2.13 A chat acts as the person: procedure A (0.6.4, RFC-0074 stage 1)

Since 0.6.10 (RFC-0104 stage 2) the same check also answers
`via=oaap.ai.client:<chat>`, the door to the tenant's model gateway
(`oaap.apps.runtime` 2.39): the key must then be limited to exactly
`oaap.ai.client:<chat>` (an MCP client key does not open it, nor the
other way round), and the audit word is `ai.via` instead of `mcp.via`.
Everything else below holds unchanged for both kinds.

A verify call with `via=oaap.mcp.client:<chat>` comes only from a via door
`oaap.apps.runtime` 2.32.3 writes on the chat's own site (the parameter is
part of the generated `forward_auth` URI, never of a client request). The
chat copies the assertion it received for the person on this very request
(2.11, `aud` = the chat) into `X-OAAP-Act-Assertion`. Checked every call, in
this order:

1. **The chat's key.** `Authorization: Bearer` must be an API key limited to
   **exactly** `oaap.mcp.client:<chat>` whose principal is the machine
   `instance:<chat>`. An unlimited key — also one of that principal — a key
   of another chat, and any other scope are refused. Missing: `401`; wrong
   scope: `403`.
2. **The same tenant.** The chat principal's tenant equals the tenant the
   door names; otherwise `403`.
3. **No provider token.** An `X-OAAP-Act-Token` at this door is refused
   (`401`): procedure A takes the platform's assertion, nothing else.
4. **The act assertion**: signature with the node's assertion key, `v`, not
   expired, `aud` exactly **the chat**, `ten` the door's tenant. Missing or
   failing: `401` with the reason as a sentence, never the assertion. An
   assertion addressed to the gateway or to any other instance is refused —
   a credential addressed to one party is never used at another.
5. **The person** is the record with the assertion's `sub`: a person
   (`kind: human`), active, of that tenant; otherwise `403`. A machine
   principal has no assertion (2.11) and therefore cannot use this door.
6. **Maintenance** of the gateway, and **its route**: the roles of the route
   that covers `/mcp` (without `public`), its visibility groups and the
   tenant boundary, against the person, as the ordinary verify.

On success: `204` with the person's six headers, **the assertion new and
addressed to the gateway**, built by the same function as for a session.
**Every call is a line `mcp.via`** in the tenant's audit log — subject the
gateway, actor the chat principal, the person and `(A)` in the detail;
refusals with result `denied`. Never an assertion, never a key.

There is **no fallback** (RFC-0074 §5.2): a missing, expired or foreign
assertion is a refusal, never a call as the chat.

### 2.14 The person's binding at the realm (0.6.9, RFC-0095 D2)

`/verify` puts a seventh header on every request it lets through:
**`X-OAAP-User-Idp: <issuer> <sub>`** -- the issuer and subject of the
person's binding at the tenant's OIDC identity provider (RFC-0091), and
an empty value when the person has no such binding or the subject would
not read unambiguously (a space in it). Always present, empty where
there is none: the overwrite rule of the five.

- It is an **identifier, never a token**: what an app can do with it is
  recognise that a call signed in at the realm (an MCP client with its
  own sign-in) was made by this person -- the MCP gateway's `/me`
  (`oaap.ai.mcp-gateway` §1a) shows those calls and lets them use the
  person's own credentials (§3.12).
- It stands on the **one list** of identity headers: stripped on every
  route the gateway does not authenticate, copied on every
  forward_auth, removed on every destination call that is not a
  propagation, filtered out of the access log. Sites written before
  are rewritten by the update (`_site_identity_stale`), including the
  platform's fixed Caddyfile.
- Every instance is told which headers this list holds
  (`OAAP_IDENTITY_HEADERS`, `oaap.apps.runtime` 2.37). An app believes
  `X-OAAP-User-Idp` only when it is named there -- an older platform
  would have let a client send it.

### 2.x People invited by an app (0.6.13, RFC-0126 stage 1)

Reached only through the gateway's door `/platform/people/*` of an
instance whose manifest says `people: {invite: true}` (`oaap.apps.runtime`
2.43), with that instance's key. identity believes the source only when its
principal `instance:<name>` names the instance the gateway names, and takes
the tenant from that principal's record. It acts at the tenant's realm only
with the realm's own invitation client (`oaap.core.tenant`: the switch), never
with the node's connector credential.

| Call | Does |
|---|---|
| `POST /people/v1/invite` `{email, name?, language?, ref?}` | refuses an address any person of the tenant has (`409`, never linked, D8); creates the realm login (`enabled`, address unverified, required actions verify-address and set-password, marker `oaap_invited_by = instance:<name>`, group `oaap-invited/<instance>`); creates the **platform record at once**: UUID, role **`partner`**, bound to `(provider, sub)`, `invited_by`, `ref`; has Keycloak send the mail (link valid 72 h, the tenant's `people_link_hours`); `201 {user_id, status: "invited", ref}` |
| `GET /people/v1` · `?ref=` · `/{user_id}` | only the people THIS instance invited: `invited · active · locked · expired`, `last_login`, `ref` |
| `POST /people/v1/{user_id}/resend` | only while `invited` or `expired` (`409` otherwise -- "forgot password" is the realm's way, RFC-0126 D11) |
| `POST /people/v1/{user_id}/lock` · `unlock` | disables / enables the realm login and the record; locking ends the person's sessions; `unlock` undoes only this app's own lock (0.6.38) |

- **Every call on an existing person reads the realm login first and
  refuses unless its marker names the calling instance.** Nothing changes a
  name, an address or a password; nothing deletes.
- **An administrator's lock is not the app's to undo (0.6.38).** The record
  notes a lock the app set (`people.app_locked`); `unlock` on a person locked
  without that note answers `409` and is audited as refused. An
  administrator's own lock or unlock removes the note, and an app locking a
  person who is locked already adds none.
- **The person follows the instance, not its name (0.6.44).** A removal files
  the people under the instance's identity (`invited_by: former:<id>`): no
  app reads, locks or hears of them. The same instance installed again gets
  them back; a different one under that name never does. A rename carries
  them over. The realm keeps the marker it was given; identity remembers that
  name (`people.mark`) and asks with it.
- **The first login** through the tenant's provider finds the binding and
  creates no second record (`first_login` does not apply). **The role sync**
  (`oaap.core.tenant` 2.8.1) never raises an invited person above `partner`;
  only a tenant admin by hand, which ends the app's hold.
- **Limits** (D5): 20 invitations an hour and 100 a day per instance, 3 mails
  a day per address; only mails that went out count. `429` with the reason.
- **Audit**: `people.invite`, `people.resend`, `people.lock`,
  `people.unlock`, with the instance and the result, refusals included.


### 2.15 A gate's access (0.6.16, RFC-0135 stage 1)

A **gate** is a named way in of one tenant, `/gate/<name>` on the tenant's
place (RFC-0135 §2). The gates live in a file the node owns (`gates.json`,
read-only for identity); each **access** is a machine principal with one key
whose scope is exactly `oaap.gate:<tenant>/<name>`.

- **Basic is taken here and nowhere else.** At a gate the credential is either
  `Authorization: Bearer <key>` or `Authorization: Basic base64(user:key)` --
  the password is the key, the user is the gate's user name (by default the
  gate's name). A Basic password that is not in the platform's key form is no
  gate credential. On every other path Basic stays the app's business (the
  rule of I-44 for foreign bearers).
- **One rule, one function** (`gate_access`): the gate exists in the tenant
  the gateway names; the key is valid, its scope is exactly this gate's (an
  unlimited key or one of an instance or of another gate does not pass); the
  principal is a machine of the same tenant; with Basic the user name matches.
  Every failure gives the **same** answer -- `401`, short text (or JSON on
  `Accept: application/json`), `WWW-Authenticate: Basic realm="OAAP-Tor
  <name>"` -- so an address tells a stranger nothing (D6).
- A client's **`sap-user`** header (SM59 sends it) is never read: it says what
  SAP believes, not who calls.
- **The gate door** `/gate-door/<name>[/template]`: reached only from the
  gateway's block on the tenant's place, which names the tenant in
  `X-OAAP-Gate-Tenant` (and the target in `X-OAAP-Gate-Target`) after stripping
  what a client sent. `GET` on the address is the **ping** (RFC-0135 §4), `GET
  .../template?form=sample|placeholders|fields|openapi` the templates (§5), both after
  the check above. `form=openapi` (0.6.29, RFC-0147 §2) is the gate's OpenAPI 3.1 as JSON,
  generated from the field list the delivery is checked against: ping, delivery (the field list
  as the body's schema, `additionalProperties: false`, an example the check accepts), reading by
  `ref`, templates, Basic with the gate's user or Bearer; `servers` is the origin the caller came
  to (scheme from `X-Forwarded-Proto`, host as the gateway passes it; nothing that is not an
  origin); `info.version` follows the field list. A form, not a path: no `ref` is hidden.
  `form=sample` (0.6.30) is a delivery the gate's own check accepts: a `ref` field without a
  sample, or with one the `ref` check refuses, gets `REF-0001` -- the value of the OpenAPI's
  example, both from one function of `gates`. Anything else that reaches the door (a delivery to a gate
  without a target) is `503` after the check.
- **`/verify?gate=<tenant>/<name>`** (forward_auth of a delivery and of a
  reading by `ref`): the same check; on success `204` with the identity
  headers of the principal (no assertion -- a key is not a person) plus
  `X-OAAP-Gate-Access` (the principal) and `X-OAAP-Gate-Label` (the key's
  label, percent-encoded).
- **The ping's last line** (0.6.18, RFC-0135 stage 2b): „Zuletzt
  angenommen: <time> (gezaehlt jede Minute)“ or „noch nie“, read from
  `gate-stats.json` beside `gates.json` (the node counts the gateway's access
  log every minute); in the JSON answer `last_delivery`.
- **An access from the portal** (0.6.17, RFC-0135 stage 2): the portal makes
  the secret, shows `oaapk_<id>_<secret>` once and hands the host only
  `generate_password_hash(secret)`; the host issues the key with
  `issue_key(..., secret_hash=...)`, which stores that hash (form checked:
  scrypt or pbkdf2, otherwise refused) and returns no secret. The readable key
  never passes the spool, the host or identity.

#### 2.15.1 Coupling tickets (0.6.19, RFC-0136 stage 1)

A gate access MAY be handed over as a **coupling ticket** instead of a shown
key. The issuer (the portal, or `oaap gate couple` on the host) makes a
redemption code (`c1_` + 32 random bytes, base64url) and a browser link id (a
random UUID) and hands identity only their **SHA-256**; the ticket itself
(`OAAP-COUPLE1.<base64url(JSON)>`, RFC-0136 §2) is built by the issuer and
never stored.

- **Issue** (`coupling_create`, called by the host): the gate MUST exist; a
  machine principal `gate-<name>-<n>` (40 characters at most: the name is cut,
  never the number; `n` is the first free one) is created **inactive** with the ticket,
  no key (RFC-0136 D4). The record in `couplings.json` holds tenant, gate,
  scope, principal, label, address, the gate's user, key validity, the two
  hashes, `issued`, `until` (the window: 1 minute to 7 days, default 15
  minutes) and the issuer. Audited `coupling.issue`.
- **Redeem** -- `POST /couple-door/redeem` with `{"code"}` (JSON or form) and
  `POST /couple-door/<uuid>`; the tenant comes from `X-OAAP-Couple-Tenant`,
  which only the gateway's block on the tenant's place sets after stripping a
  client's. Under the user store's lock: a code of this tenant, open and in
  its window → the principal is activated, `issue_key` makes a key limited to
  `oaap.gate:<tenant>/<gate>` with `created_by` `coupling:<id>`, the ticket is
  marked redeemed (time, client address, key, `via` code or link) → `200`
  with `kind, key, user, address, expires, label, sm59`. A redeemed,
  expired or withdrawn ticket, a removed gate → `410` with one sentence
  (audited `coupling.refused` with the reason); an unknown code, a code of
  another tenant or a malformed one → `404` with one sentence, counted per
  client address (`X-OAAP-Client`, set by the gateway) for the login brake;
  a braked address → `429`. Every answer is `no-store`.
- **The browser link**: `GET`/`HEAD /couple-door/<uuid>` shows the label, the
  gate and a button and redeems **nothing** (a link preview spends nothing);
  the button's `POST` redeems and shows the key once with the SM59
  parameters; a second `POST` → `410`.
- **Withdraw** (`coupling_withdraw`, called by the host for the portal and
  `oaap gate withdraw`): an open ticket of the tenant becomes withdrawn, its
  principal stays inactive without a key. Audited `coupling.withdraw`.
- **List**: `GET /internal/couplings?actor=` -- a `server_admin` every
  tenant, a `tenant_admin` their own (from the actor's own record), nobody
  else; never a hash.
- A ticket that ended unredeemed more than 30 days ago leaves the store, and
  with it the inactive principal it made if that never held a key; a freed
  name may be given again (the log tells the two apart by ticket and key id).

#### 2.15.2 Platform keys as coupling tickets (0.6.28, RFC-0136 stage 2)

A key of the people's key door (`POST /internal/keys`, RFC-0027) MAY be handed
over as a coupling ticket of kind **`platform-key`**. The portal makes code and
link and sends identity only their SHA-256.

- **Issue** -- `POST /internal/couplings` with `actor, principal, roles,
  instance, label, days, window, code_hash, link_hash`. The rules are the
  key door's, judged from the actor's own record (`key_coupling_refusal`):
  a `tenant_admin` only in their own tenant; no platform principal
  (`instance:`, `remote:`, `client:` except the twin case) and no capability
  as `instance`; at least one assignable role, never `server_admin`; no role
  the actor or the principal does not hold; the principal exists and is
  active. The principal is **not** made or changed -- it was there before.
  The record holds kind, tenant (the principal's), principal, roles,
  instance, label, `address` (the tenant's place as the platform prints it,
  RFC-0115 §5; none → `400`), key validity, the hashes, `issued`, `until`
  and the issuer. Answer `201` with the public record plus `redeem` and
  `browser`. A refusal is audited `coupling.refused` in the principal's
  tenant (`403`, unknown principal `404`).
- **Redeem** -- the same door as 2.15.1. For a `platform-key` ticket the
  issuer's rights are asked **again** with the same function: an issuer who
  lost the role or was deactivated, a principal deactivated or without the
  role → `410` (audited with the reason), no key. Otherwise `issue_key`
  makes the key (`created_by` `coupling:<id>`) → `200` with `kind, key,
  principal, roles, instance, address, expires, label, use`. The browser
  page shows the key with its use (`Authorization: Bearer`), no SM59.
- **Withdraw** -- `POST /internal/couplings/<id>/withdraw` with `actor`: a
  `tenant_admin` in their own tenant, a `server_admin` anywhere; a gate's
  ticket → `400` (it goes through the host, 2.15.1); not open → `409`.
- The principal of a `platform-key` ticket is never deactivated on withdraw
  and never removed by the 30-day clean-up (it may be a person); only a
  gate's ticket made its principal and may take it away.

### 2.16 Several sign-ins in one browser (0.6.20, RFC-0137 stages 0 + 1)

Every tenant under the node's names shares one session cookie (the scope of
2.3; a tenant's own domain has its own, RFC-0115). The cookie therefore MUST
NOT hold a single person: it holds **one sign-in per tenant**.

- **The record.** `accounts` = `{<tenant id>: {user, epoch, at, idp?,
  idp_out?}}` and `last` = the tenant id of the newest sign-in. The form
  before (`user`, `epoch` at the top level) is read as a list of one and
  rewritten, so an update signs nobody out. A terminal (RFC-0028) keeps that
  old form with exactly one person and no list.
- **Choosing.** Every session-shaped answer (`/verify`, `/auth/whoami`, the
  self-service pages, logout) uses exactly ONE sign-in, chosen by the tenant
  the request is about, never by anything the browser sends:
  1. `/verify`: the instance's `tenant` parameter. An identity page on an
     instance's address: the header `X-OAAP-Site-Tenant`, which the gateway
     sets inside that site's `/auth/*` block only (a client-sent one is
     stripped at site level, like the names of 2.3's
     `NOT_PLATFORM_HEADERS`; it never reaches an app). A tenant's place: its
     host.
  2. The sign-in of that tenant. Without one, a `server_admin`'s sign-in
     (the member wins where the browser holds one); otherwise none -- the
     browser is not signed in **there** and gets the answer of an anonymous
     visitor (the login of that tenant, `tenant=` in the link; 401 for a
     script).
  3. No tenant in the context (the node's own name, a LAN address) or a
     tenant the node does not have: the newest sign-in, so the boundary of
     2.3 refuses an unknown tenant exactly as before.
  Each chosen sign-in is checked as before (active, epoch, must change
  password); one that fails -- signed out elsewhere, deactivated, now in
  another tenant -- leaves the list alone, the others stay.
- **Signing in** (password or provider) **adds** the sign-in. A second one of
  the same tenant replaces the first. At most **8**; the oldest goes. The
  provider's id token hint (`idp_out.hint`) is kept for the newest provider
  sign-in only (the cookie's size limit); older ones keep `idp_out.tenant`.
  The login page names the persons already signed in.
- **Signing out** (`POST /auth/logout`) ends the sign-in chosen for this
  place and revokes that person's sessions (epoch) as before; `all=1` ends
  every sign-in of the browser. The provider sign-out goes to the provider of
  the first ended realm sign-in.
- **The refusal of another tenant** (2.3) stays for what still reaches it;
  for a navigating browser it is a page with „Mit anderem Konto anmelden“,
  which leads to the login of the instance's place and keeps the existing
  sign-ins; a script gets the sentence as before (stage 0).

- Session secret and setup token are generated at install time
  (`oaap.core.host`); the user store lives in the platform data
  directory and is included in platform backups (future
  `oaap.data.backup`).
- No configuration keys are exposed to apps.

### 2.17 A phone paired to a person (0.6.21, RFC-0142 stage 2)

A third answer to „which principal is this“, beside the cookie and the
API key: a **device session** of a phone paired to a person
(`oaap.core.portal` 2.29, `/m/`).

- **Pairing code.** `POST /internal/devices/code {actor, host}` (the
  portal, on behalf of the signed-in person, human accounts only) returns
  an 8-character code (no 0/O/1/I/L), valid **10 minutes, once, at that
  host only**; only its hash is stored. A new code of the same person at
  the same host replaces the open one.
- **Pairing.** `POST /auth/device/pair {code, name, key}` (public, behind
  `/auth/*`): `key` is the public half of a **device key** the app made
  itself -- WebCrypto ECDSA P-256, *not extractable*, exported `raw`
  (65 bytes, base64url). Identity records `{id, user, tenant, host, name,
  created, last_seen, key}` and answers a **device token**
  `oaapd_<12 hex>_<secret>` valid **8 hours**, the person (`who`) and a
  WebAuthn registration challenge. Wrong codes are braked per client
  (the login throttle).
- **Where the token counts.** Only at `/verify?device=1` -- the parameter
  is written by the gateway at the phone's door (`/m/api/*`), never by a
  client. Everywhere else a device token is refused with 403 („a phone's
  session opens /m/api only“), never rescued by a cookie beside it.
  Roles come from the live user store as for a session, **including
  `server_admin`** (unlike an API key, RFC-0027 D2): the token
  reaches one surface, lasts 8 hours and is renewed only with the
  phone's own key. A deactivated person, a person moved to another
  tenant, a separated device: 401 at once.
- **Bound to the person's `id` (0.6.37).** The record also holds `uid`, the
  account's immutable `id`; `/verify`, renewal and the push switch compare it, so a
  new account under an old username does not inherit the phone. Deleting
  an account separates its phones and drops its open pairing codes. Phones
  paired before are bound once, at the first start, to the account that has
  the name then; one whose account is gone is separated.
- **Renewal, silent.** `POST /auth/device/renew {device, ts, sig}`:
  `sig` is the device key's ECDSA signature (raw r||s, base64url) of
  `oaap-device-renew|<device>|<ts>`; `ts` within 5 minutes of the
  server's clock and newer than the last one used. A fresh token
  replaces the old one. No fingerprint for opening the app (RFC-0142 D3,
  D12).
- **Passkey.** `POST /auth/device/passkey` with the device token: no
  body → a fresh challenge; `{clientDataJSON, attestationObject, sig}` → a
  WebAuthn registration. `sig` (0.6.39) is the device key's signature over
  `oaap-device-passkey|<device>|<challenge>|<base64url SHA-256 of
  attestationObject as sent>`: the token alone registers nothing. A pairing
  that has a passkey keeps it -- asking again answers 409 `{have: true}`; a
  new one needs a new pairing. The registration is checked for type, challenge (once, 10 minutes),
  origin `https://<host>`, RP ID hash, user presence, ES256 only;
  attestation `none`. Kept for the second confirmation of actions
  (RFC-0142 §6, stage 3).
- **Separating.** `POST /internal/devices/<id>/revoke {actor}` -- the
  person, their `tenant_admin`, a `server_admin`; `POST
  /auth/device/forget` with the token -- „Abmelden“ on the phone.
  `GET /internal/devices?actor=` lists what the actor may see (the node,
  the tenant's people, one's own), never a hash or key. A separated device
  stays listed 30 days. Audit: `device.pair`, `device.passkey`,
  `device.revoke`.
- **Several identities on one phone** (RFC-0142 §4a) are several pairings:
  each its own key and token; the request is the account whose token it
  carries.
- **Push** (0.6.22, RFC-0142 §5). `GET /auth/device/push` with the
  device token answers the node's VAPID public key (made once by
  identity, `vapid.json`, 0600), whether this pairing has push on, the
  types the person may choose (`server_admin`: every type;
  `tenant_admin`: the types a tenant hears) and the person's choice --
  the critical and health types until they choose. `POST` with
  `{sub}` (the browser's `PushSubscription`) switches this pairing on,
  `{sub: null}` off, `{types}` keeps the choice -- **one choice per
  person**, for all their phones. The subscription's endpoint must be
  https at a known push service (Google FCM, Mozilla, Apple, Microsoft
  WNS); identity never posts to another address. Its key must be a point
  of P-256, else `400`; one kept from before that cannot be used counts as
  failed for that phone only (0.6.45). Several pairings on one
  phone share one subscription. `POST /internal/devices/push
  {messages: [{type, title, tag, users}]}` (the host's minute job, which
  decided who a message is for) sends one Web Push per subscription:
  encrypted for the phone (RFC 8291, `aes128gcm`), signed for the push
  service (VAPID, RFC 8292, `sub` the pairing's address), `Urgency: high`
  for critical types, TTL 6 hours. Not to a separated phone, one not seen
  for 30 days, a person gone, deactivated or moved, or a type the person
  did not choose. The push service's 404/410 drops the subscription from
  every pairing that had it. Audit: `device.push` (on/off). The page
  *Geräte* shows „Push an“.
- **Another node's app** (0.6.23, RFC-0142 §4a, stage 2b). An app
  installed from one node (its *home*) may pair with this node, too: it
  posts the code to `https://<this node>/auth/device/pair`, and the
  browser's `Origin` -- another host than this one, https, no path --
  is recorded as the pairing's `home`. Such a pairing gets no passkey
  challenge (a passkey is bound to its domain; its actions confirm at
  home) and no push (`POST /auth/device/push` with a subscription is
  refused: the app's subscription belongs to its home node's key, D11).
  **CORS.** The phone's doors `/auth/device/*` answer any https origin
  (`Access-Control-Allow-Origin` echoed, never `Allow-Credentials`):
  each wants a code, a signature or a token, never a cookie. `/m/api` is
  stricter: the gateway sends a browser's preflight (OPTIONS) to
  `/auth/device/preflight`, which answers only an origin some live
  pairing names as `home`; the call itself goes through `/verify?device=1`,
  which for a foreign pairing's token answers `X-OAAP-Device-Origin:
  <home>`. The gateway strikes a client's copy of that header and copies
  identity's at the `/m/api` door only; the portal answers CORS for
  exactly that origin. `POST /auth/device/foreign {foreign: [{host,
  user}]}` (a home pairing's token) keeps the list of the phone's
  pairings elsewhere -- at most 20, shown on *Geräte* as a reminder to
  separate them there too when the phone is lost.
- **The second confirmation** (0.6.24, RFC-0142 §6, stage 3). An action
  sent from the phone is confirmed with the pairing's passkey, again,
  every time -- a stolen unlocked phone does not suffice. `POST
  /auth/device/confirm {instance, action, params}` (the pairing's token)
  cleans the request with the shared catalogue of phone actions
  (`mobile_actions`: maintenance, login-required, restart, wake,
  ai-fetchers, the site check's "run now"; since 0.6.25 promote,
  rollback and rebuild-back with the versions from and to as fields, so
  the confirmed digest names them and the title shows them; since 0.6.26
  the node's own `reboot-postpone {at, to}`, whose instance is "" --
  `mobile_actions.instance_of`, whatever the phone sent; since 0.6.27
  a short link's `shortlink-pause`/`-resume {link, url}` and
  `shortlink-retarget {link, url, from, to}` (`to` an https address),
  whose instance is the link's owner; nothing of
  RFC-0142 D6 is in it, so nothing else can be asked for) and answers a WebAuthn challenge
  bound to the digest of instance, action and cleaned fields, with the
  passkey's credential id and the relying party (the pairing's host).
  Two minutes, one try. The phone sends the assertion with the action
  itself, base64url JSON in `X-OAAP-Device-Proof`; the gateway's
  `forward_auth` hands it to `/verify?device=1`, which checks type
  `webauthn.get`, challenge, origin, the relying party's hash, user
  presence **and user verification**, the signature with the stored key
  and a counter that must grow when the authenticator keeps one. A good
  answer adds `X-OAAP-Device-Confirmed: <digest>` to the headers; a bad
  one stops the call (403, the reason) and is audited
  (`device.confirm`, denied). The question is spent either way. The
  gateway strikes a client's `X-OAAP-Device-Confirmed` and copies
  identity's at the `/m/api` door only, like the origin of stage 2b. A
  pairing from another node's app has no passkey here and is refused
  (its actions belong to its own node); a pairing without a passkey is
  refused with the way to add one.


### 2.18 A subscription key: an app's own API (0.6.31, RFC-0147 §11)

An **app client** is a machine principal `api:<instance>.<label>` of the
tenant with the role `user` and a record `app_client` {instance, label,
paths [{name, path}], rate, created, created_by}. Made, listed, limited and
removed only through the internal API, on behalf of a tenant_admin in their
own tenant or a server_admin in the tenant named (`POST /internal/app-clients`,
`GET /internal/app-clients[?instance=]`, `POST …/rate`, `POST …/key`, `POST
…/remove`). The portal names the instance and the prefixes from the instance's
record (`oaap.apps.runtime` 2.51). `api:` is a platform prefix: the people's
key door issues nothing for it.

**A key with `paths`.** A key record MAY carry `paths`, only together with an
`instance`. Such a key:

- passes `/verify` only when the gateway's `X-Forwarded-Uri` lies under one of
  its prefixes, matched by whole segments (`/api/v1` covers `/api/v1/x`, never
  `/api/v10`); a path with `..`, an encoded slash, dot or backslash never
  matches. Otherwise `403 insufficient_scope` naming the prefixes. On every
  other caller of the key method -- no forwarded path -- it is refused (fail
  closed, as for `instance`);
- keeps the instance check, the two role ceilings and the live roles of
  RFC-0027 unchanged;
- is limited to the client's `rate` calls per minute (default 120, 1 to 6000),
  counted in the brake every worker shares; above it `429 rate_limited` with
  `Retry-After`;
- is counted per day, key, API name (`-` for a refused path), class (`read`
  for GET/HEAD/OPTIONS, else `write`) and result at the gate (`passed`,
  `refused`, `limited`), kept 400 days, with the newest refusal in words per
  key -- never a path below the prefix, a query, a body or an address. What
  the app answered is not seen here (RFC-0147 D12).

**No credential at all (F8, 0.6.32).** With `apis=<prefix>[,…]` on the call
(the gateway writes it from the instance's record, `oaap.core.gateway` 0.2.32),
a request without session or key whose path lies under one of the prefixes is
answered `401` with `WWW-Authenticate: Bearer error="invalid_request"` and a
sentence naming the subscription key -- never the redirect to the login form,
which a client would follow to 200 and HTML. A browser navigation (fetch
metadata) still gets the login form.

The key of an app client is born by **coupling** kind `app-client` (RFC-0136,
the paths come from the client's record at redemption, the answer names them)
or shown at once (`POST /internal/app-clients/key`). Removing the client
revokes every key of it and removes the principal.

### 2.19 A display (0.6.36, RFC-0159 §14)

A **display** is a terminal (RFC-0028) with a bound: one browser, one app instance, one address and what lies below it.
Whoever stands in front of it reaches nothing else.

**The record.** A key with `terminal: true`, an `instance`, exactly one entry in `paths` and `display: {place, origin, title}`.
Its secret is made, hashed and thrown away, and `/verify` refuses such a key as a bearer. Its principal is
`display:<instance>.<key id>`: machine, role `user`, the place as display name, at most one visibility group. `display:`
is a platform prefix; the people's key door issues nothing for it.

**The session** names the key in `display_key` and carries neither `terminal_key` nor `user`, so an older version takes
it for a browser without a sign-in. It is read at `/verify` only; every other page answers as to nobody. On every call the
service MUST refuse unless the key is live, its principal active, `instance` present and equal to the key's, and
`X-Forwarded-Uri` lies under the key's path by the rules of 2.18.

| Case | Navigation | Script |
|---|---|---|
| ended | 303 `/auth/terminal` | 401 `{"error": "display_ended"}` |
| another address | 403 page with the way back | 403 `{"error": "display"}` |
| maintenance | the page, reloading every 60 s, no sign-in link | 503 as for everybody |
| `/auth/login`, `/auth/logout`, `/auth/oidc/start`, `/auth/oidc/callback`, `POST /auth/terminal` | 403 page | 403 |

Without fetch metadata (plain http in a LAN) a request that accepts HTML counts as a navigation.

**Pairing.** All of it works only where the gateway sent `X-OAAP-Site-Display` (`oaap.core.gateway` 0.2.39).

| Call | Who | Answer |
|---|---|---|
| `GET /auth/terminal` | the screen | QR code of `<origin><choose>?c=<code>`, code, three digits; 429 above 10 open pairings per client address or 200 per node. A live display goes back to its view |
| `POST /auth/terminal/poll` | the screen, every 2 s | `{"state": "open" \| "gone"}`, or once `{"state": "paired", "next": <path>}` with the session |
| `GET /auth/terminal/state` | the display's page, at least once a day (runtime 2.32.10) | `{"state": "ok", "until", "place"}`; writes the cookie again; 401 `display_ended` |
| `GET /internal/displays/pairing?actor&code` | portal | `{"instance", "tenant"}` |
| `POST /internal/displays/pair` | portal | `{actor, code, digits, instance, view, title, place, days, group}` → 201 with the public key record |
| `POST /internal/displays/<id>/extend`, `/remove` | portal | `{actor, days}`, `{actor}` |

- A code lives 5 minutes, a screen shows new ones for 30 minutes and then waits for a tap. Only keyed hashes of code,
  digits and the browser's secret are stored, in memory shared by the workers.
- Only a `tenant_admin` of the instance's tenant or a `server_admin` pairs. A code of another tenant and an unknown one get
  the same answer; wrong codes are braked per actor.
- Everything a person can mistype is checked before the digits count. The third wrong attempt ends the pairing.
- The session goes to the browser that holds the pairing's secret, once.
- 1 to 365 days. *Extend* counts from now and refuses an ended display. *Remove*, and revoking its key anywhere, removes
  the principal as well.
- Audit: `display.pair`, `display.refused`, `display.extend`, `display.revoke` with place and view, never the code.

**`X-OAAP-Terminal`** joins the headers of 2.3 and is always sent: `display:<key id>`, `workplace:<key id>`, or empty. An app
narrows what a display gets by it. A client that sends it itself is overwritten.

**Workplace terminals, two changes.** Their session holds the roles that key **and** principal carry (D15); the update names
once every terminal that loses a role. A key made for a terminal and limited to an instance can now be enrolled, and
the limit holds on every request. Keys with `paths`, a capability's scope or without the terminal mark are refused there.

**When the instance goes or is renamed**, its displays and the terminals limited to it end. They name the instance by its key, so
the next instance under that name would be open to them otherwise.

**The same holds for every other access limited to an instance (0.6.43)**: an API subscription (`api:<instance>.<label>`), a key
limited to it -- a person's too --, and an open ticket for either. When the instance goes, they end. When it is renamed they
follow, because it is the same instance: a partner's key keeps working at the new address, within its prefixes as before.

**The key store** is written under a lock from read to write, so noting a key's last use cannot undo a revocation.

## 4. Security requirements

1. Passwords are stored as salted hashes (state of the art; the
   reference uses werkzeug's scrypt-based default). Plaintext passwords
   never touch disk or logs.
2. Session cookies are HttpOnly and SameSite=Lax at minimum.
3. Management operations are only reachable through a
   server_admin-authenticated surface; the identity-internal API is
   never exposed through the gateway. **The internal API additionally
   requires a shared platform key** (RFC-0015 addendum A4): being on the
   internal container network is not proof of anything, because every
   app instance runs on that same network. The key is held only by the
   platform services that legitimately call the internal API (the
   portal) and is delivered to them at install time; identity **fails
   closed** — a missing key disables the internal API rather than
   opening it. Login, `/verify` and app traffic do not use the internal
   API and are unaffected. Without this, code inside any installed app
   container could create itself a `server_admin` account. Superseded
   in full once each app runs on its own network (RFC-0015 A4 step 2),
   which removes the reachability rather than guarding it.
4. Failed logins return a generic error (no username enumeration). The
   login brake counts an attempt **before** the password is checked, as one
   step across all workers; a success clears it (0.6.33). Counting after
   the check lets every attempt sent at the same moment read the same old
   count. Changing one's own password runs under the same brake for the
   **current** password, counted per user and not per address (0.6.34):
   whoever holds the session chooses the address, never the user.
5. Role, group and deactivation changes act on the next request (see 2.3).
6. Anti-spoofing is the gateway's duty (deployment contract guarantee
   1); identity supports it by being the only source of the trusted
   headers.
7. **Every change to the user store happens under an exclusive lock**
   (0.4.0, RFC-0040 D6). The store is rewritten whole on every change —
   read, modify, write — so two concurrent changes lose one of them,
   and lose it *silently*: the surviving file is complete and valid, it
   simply does not contain what the other writer did. **The lock MUST
   span the read**, not merely the write; a lock taken around the write
   alone protects a copy that was already stale.
   This is unreachable while an administrator creates accounts one at a
   time, and ordinary the moment records are created by **incoming
   traffic** — which is what a foreign identity provider and
   self-registration bring. It is required here rather than in the
   version that needs it, because by then the fault is live. Reads need
   no lock: the store is swapped in atomically, so a reader sees the
   old file or the new one, never half of either.
8. **A user record without an `id` MUST NOT be producible** (0.4.0).
   Every write assigns a missing one, and every start backfills
   (2.2, 2.5). This is belt and braces on purpose: an identifier whose
   absence is silent has caught this platform repeatedly, and here the
   damage would land in an outside application's authorization model.
9. `server_admin` is never forwarded to apps as anything they should
   treat specially — it is a platform gate only (2.1). Granting it only
   to another `server_admin` (never to a user holding merely `admin`)
   is enforced structurally: the management surface itself requires
   `server_admin` to reach at all (requirement 3).

## 5. Conformance tests (described)

1. **Create and sign in** — server_admin creates user `verwaltung` with
   role `keyuser`; that user can sign in and reaches a `keyuser` route.
2. **Role enforcement** — a route restricted to `keyuser,admin` returns
   403 for a session holding only `user`.
3. **Fresh roles** — changing a signed-in user's roles is reflected in
   the trusted headers of their very next request (no re-login).
4. **Immediate deactivation** — deactivating a signed-in user causes
   their next request to be rejected/redirected to login.
5. **Last-server_admin protection** — removing `server_admin` from (or
   deactivating) the only active server_admin is rejected; removing
   plain `admin` from the last admin is NOT rejected (it carries no
   platform protection).
6. **Self-service password** — a user can change their own password
   with the correct current password; a wrong current password is
   rejected; the new password works, the old one no longer does.
7. **No hash exposure** — the user list operation never contains
   password hashes.
8. **Group bypass** — a route restricted to `?groups=finanzen` returns
   403 for a session with neither `finanzen` in its groups nor
   `server_admin` in its roles; a session with `server_admin` (but not
   `finanzen`) still passes.
9. **admin/server_admin independence** — a user holding only `admin`
   cannot reach `/users`, `/store`, `/instances` or `/health`; a user
   holding only `server_admin` (not `admin`) can manage users but does
   not automatically gain any app's own admin-level function.
10. **Internal API requires the platform key** (RFC-0015 A4) — a request
    to any `/internal/*` route without the shared key is rejected (401);
    the same request with the key succeeds. With no key configured on
    the node, every `/internal/*` route is disabled (503), never open.
    The guard is by path prefix, so a newly added internal route is
    covered without a per-route change.
11. **The tenant boundary holds at the gateway** (0.3.3) — a session
    whose user belongs to tenant A receives 403 on a route verified
    with `?tenant=<B>`, and the upstream app is never reached; the same
    session with `server_admin` passes; without the parameter nothing
    changes.
12. **A `tenant_admin` is bounded** (0.3.3) — they can create, list and
    change users of their own tenant; a request naming a user of
    another tenant answers "not found", not "forbidden"; granting
    `server_admin` or `support`, or naming a foreign tenant on create,
    is refused. Granting `partner` is allowed (RFC-0039): it reaches
    nowhere past the tenant.
13. **whoami answers about the caller** (0.3.4, 2.7) — a signed-in user
    receives their own username, display name and roles; the `roles`
    field is byte-identical to the `X-OAAP-Roles` header the same
    session receives from `/verify`; an unauthenticated caller receives
    401 and no body describing anybody; an API key receives the key's
    effective (narrowed) roles, not the principal's full set.
14. **whoami leaks no boundary** (0.3.4, 2.7) — the answer contains no
    tenant and no groups, on a single-tenant node and on a multi-tenant
    one alike; it carries `Cache-Control: no-store`.
15. **The `/auth/*` guarantee** (0.3.4, 2.7) — on an instance's own
    entry point, `/auth/password`, `/auth/logout` and `/auth/whoami`
    reach identity and not the app, even when the app declares a route
    of the same path.
16. **Self-service display name touches nothing else** (0.3.5, RFC-0036
    D3) — a signed-in user changing their own `display_name` cannot,
    through the same request, change their roles, groups, tenant,
    username or active flag; a name over 80 characters is rejected with
    no change made; an unauthenticated request is redirected to login,
    never accepted. A terminal's session gets 403 on both self-service
    pages, reading and writing, nothing is stored, and the terminal
    goes on working (0.6.35).
17. **Every user has an identity, and it does not move** (0.4.0) — a
    user store written before the update has an `id` on every record
    after the first start, including inactive ones; a second start
    assigns none anew; changing a display name, a password, roles or
    the active flag leaves it untouched; an `id` named in a create or
    update request is ignored; a record appended without one is
    written with one.
18. **All headers, every time** (0.4.0, 2.3; six since 0.6.2) — a successful verify
    returns exactly the listed headers, with an empty value where the
    record has none, never a shorter list; `X-OAAP-User-Id` is the
    stored `id`; `X-OAAP-User` is byte-identical to what the same
    session received before the update.
19. **An unverified address reaches nobody** (0.4.0, RFC-0040 D2) — an
    address stored without the flag appears neither in
    `X-OAAP-Email` nor in whoami; asserted, it appears in both;
    changing the address while asserting it clears the flag and empties
    the header again, and the refusal is reported to the caller.
20. **A non-ASCII display name survives** (0.4.0, RFC-0040 D4) — a
    display name containing umlauts arrives percent-encoded and decodes
    to the original; a pure-ASCII name without `%` arrives plain; an
    ASCII name containing `%` arrives encoded, so percent-decoding is
    correct for every value.
21. **The return target is local or nothing** (0.4.0, RFC-0040 D5) — a
    refused request to `/einladung?tok=x` sends the visitor to the
    login form and, after a successful login, back to
    `/einladung?tok=x`; each of `//host`, `/\host`, `https://host/`,
    `host`, a value with a control character and an over-long value
    lands on `/` instead, both when it arrives from the gateway and
    when it comes back from the form; the login form itself is not a
    return target; a comma in the path is not truncated.
22. **The user store is never written without the lock** (0.4.0,
    RFC-0040 D6) — every operation that changes a user holds it across
    read and write, including the ones on the machine (CLI) rather than
    through the portal; two concurrent creations of different users
    both survive.
23. **Node-wide accounts** (0.6.37, 2.4) — a `tenant_admin` of the same
    tenant gets 403 for password, update, delete and key on an account
    holding `server_admin` or `support`, and the record is unchanged; a
    `server_admin` may do each of these.
24. **A name is not a person** (0.6.37, 2.4, 2.17) — delete an account,
    create one with the same username: the old browser session and the old
    phone are both refused.

25. **An administrator's lock holds against the app** (0.6.38) — an app
    invites a person, an administrator locks them: the app's `unlock` is
    409, also after the app sent `lock` first; the app's own lock it can undo.
26. **A new password ends the phones** (0.6.39, 2.4) — reset a person's
    password: their phone's token is 401, its renewal is refused, an open
    pairing code redeems nothing, other people's phones stay. Change one's
    own with the tick: the phone stays; without it: separated.
27. **The token alone makes no second confirmation** (0.6.39, 2.17) — a
    registration without `sig`, with another phone's, or signed for another
    credential is refused; with a passkey present no challenge is given.
28. **Another site signs nobody in** (0.6.40, 2.3) — post the right password
    to `/auth/login` and a valid key to `/auth/terminal` with
    `Sec-Fetch-Site: cross-site`, then `same-site`, then with a foreign
    `Origin` alone: each time `403` and no cookie. From the own page both
    succeed, over http in the home network too.
29. **A locked account is told so** (0.6.41, 2.7) — sign in, deactivate the
    account, call `/verify` (303), then `/auth/whoami`: 401 with `reason`
    `locked`. A browser that never held the sign-in, a stale one of an
    active account and the same browser at another tenant's place get
    `signed-out`; after an unlock and after a sign-out it is `signed-out`.
30. **An access ends or moves with its instance** (0.6.43) — an API
    subscription, a person's key limited to the instance and an open
    ticket: after a removal none opens a new instance of the same name;
    after a rename all open it under the new name only, and a
    subscription still only its prefixes. Another instance's stay.
31. **Invited people follow the instance** (0.6.44) — after a removal a
    different app under the same name lists none of them and can lock none;
    the same instance installed again, or renamed, still has them.
32. **Another site's page opens no WebSocket** (0.6.45, 2.3) — with a session,
    a handshake from the own page is `204`; with `Sec-Fetch-Site: same-site`
    or `cross-site`, with a foreign `Origin` alone, with `null`, from another
    port on plain http and without `Sec-WebSocket-Key` (HTTP/2) it is `403`.
    With an API key it passes; an ordinary request is judged as before.
33. **One broken subscription stays one** (0.6.45, 2.17) — a key that is no
    point of the curve is refused; with such a one in the store the other
    phones still get their message.
23. **The forced change holds on every way in** (0.6.0, RFC-0046 §6.2)
    — a user created with the flag signs in and is redirected to
    `/auth/password`; `/verify` answers a script `403` and a navigation
    a redirect to the password page with the target; `/auth/whoami`
    does not answer for the session; changing to the *same* password
    keeps the flag; a wrong current password keeps it; a different one
    clears it, records it and lets the session through; a hostile
    return target ends on `/`. An administrator setting a password sets
    the flag again and ends the person's existing sessions; a machine
    principal has no password to set.
24. **The dates are data, and silence does not clear them** (0.6.0) — a
    date is stored as the start of its day; a past moment, a deletion
    not after the deactivation, an unreadable date and any date on a
    `server_admin` are refused; an update without the date fields keeps
    them, an explicit `""` clears one; nothing fires on save.
25. **Deletion refuses what it must** (0.6.0, RFC-0046 §6.4) — a
    `server_admin`, the last `tenant_admin` of a tenant, the actor
    themselves and a user with a valid key are refused with the reason;
    a user of another tenant is "not found"; after the key is revoked
    the deletion succeeds, the record is gone and the audit line keeps
    name and `id`.
26. **One implementation** (0.6.0) — `oaap user add|delete|schedule|
    password` run the very functions identity itself uses for the
    portal; `add` refuses `server_admin` at its door.
- **A display reaches its view and nothing else** (0.6.36, 2.19) — every `/verify` address the generated gateway configuration
  holds refuses it, except its own instance with a path under its own; `..`, `%2e`, `%2f`, a longer segment and a missing path are
  refused; a second browser with the code but not the secret gets no session; ended means refused at the next call.

## 6. Dependencies

None (foundation; the gateway depends on identity, not vice versa).

## 7. Maturity

**Recorded, not fixed here (0.4.0, RFC-0040 §4.1).** Verify parses the
*entire* user store and scans it linearly **on every request**. At a
dozen users that is free; at a thousand it is a few hundred kilobytes
of JSON per request across the workers; at ten thousand it does not
hold. The administration list has no paging and no search, and the
store is per node rather than per tenant, so backup-per-tenant
(`oaap.core.tenant` D7) does not cover identities. None of that is
addressed in this version — it is written down because the direction
towards a foreign identity provider is what makes those numbers
plausible, and because the answer given to an outside project should
match what is recorded.

`draft` — v0.2.0 added user management to the v0.1 outline; v0.3.0
adds the `server_admin` role (RFC-0008) and visibility groups
(RFC-0007); v0.3.3 adds `tenant_admin` and the tenant boundary
(`oaap.core.tenant` 0.2); v0.3.4 names the app-facing self-service
surface (2.7); v0.3.5 extends self-service to the user's own
`display_name` (RFC-0036 D3); v0.4.0 gives the user record an identity
of its own, an e-mail field with a verification state, three further
trusted headers, a login that returns the visitor to where they were
going, and a lock on the user store (RFC-0040); v0.5.0 adds the second
way to establish a session (2.8, RFC-0041); v0.6.0 adds create on the
node, the forced password change, two dates and deletion (2.9,
RFC-0046). Open points for later versions: 2FA (required by the
internet hardening profile), the daily worker for the dates (RFC-0046
§5), per-app service accounts, moving a user
between tenants (2.2 deliberately has no such operation), managed
group objects (RFC-0007 kept groups
free-form deliberately; revisit if renaming-safety or a full overview
of groups in use becomes a real need).

## German summary / Deutsche Zusammenfassung (server_admin & Sichtbarkeitsgruppen, v0.3.0)

**server_admin (RFC-0008):** Neue Rolle für die echte
Server-Verwaltung (Benutzer, Gruppen, Edge/externe Routen, Backup,
Store) — nie an Apps weitergereicht. `admin` bleibt unverändert die
App-Rolle ohne Server-Wirkung; beide werden unabhängig vergeben. Der
Ersteinrichtungs-Benutzer bekommt beide Rollen. Bestehende
Installationen: alle heutigen `admin`-Träger bekommen beim Update
einmalig zusätzlich `server_admin` — niemand verliert Zugriff. Nur
`server_admin` darf weitere `server_admin` vergeben (strukturell
erzwungen, da die Benutzerverwaltung selbst `server_admin` erfordert).
Der Schutz „mindestens ein aktiver Administrator bleibt" gilt jetzt
für `server_admin`, nicht mehr für `admin`.

**Sichtbarkeitsgruppen (RFC-0007):** Freie Stichworte je Benutzer
(`groups`), keine Gruppen-Verwaltung — eine Gruppe existiert, sobald
irgendein Benutzer sie trägt. `/verify` prüft optional `?groups=...`
zusätzlich zu den Rollen; `server_admin` sieht immer alles. Kein neuer
Header an Apps — der Deployment Contract bleibt unverändert.

## Deutsche Zusammenfassung (interne API mit Plattform-Schlüssel, v0.3.1)

Ein bei der Beantwortung von RFC-0015 gefundener Sicherheitsfehler ist
geschlossen. Die interne API von Identity (`/internal/*`, u. a.
Benutzer anlegen samt Rollen) war allein dadurch geschützt, „im
Container-Netz erreichbar" zu sein — **jede installierte App läuft aber
in genau diesem Netz.** Damit konnte Code in jedem App-Container sich
selbst ein `server_admin`-Konto anlegen und die ganze Plattform
übernehmen (von außen nicht erreichbar, aber jede installierte App,
auch fremde Images, hätte es gekonnt). Neu: Jeder Aufruf von
`/internal/*` braucht einen **gemeinsamen Plattform-Schlüssel**, den
nur die berechtigten Plattformdienste (das Portal) besitzen und der bei
der Installation erzeugt wird. Identity **verweigert im Zweifel** —
fehlt der Schlüssel, ist die interne API abgeschaltet, nicht offen.
Anmeldung, `/verify` und App-Verkehr laufen nicht über die interne API
und sind unberührt. Der Schutz per Pfad-Präfix deckt auch künftige
`/internal/*`-Routen automatisch ab. Bestehende Knoten bekommen den
Schlüssel bei `sudo oaap update` erzeugt und die beiden Dienste einmal
neu erzeugt. **Die eigentliche Lösung** ist ein eigenes Netz je App
(RFC-0015 A4, Schritt 2) — dieser Schlüssel schließt die Lücke sofort,
bis die Netz-Trennung die Erreichbarkeit ganz beseitigt.

## Deutsche Zusammenfassung (Self-Service Anzeigename, v0.3.5, RFC-0036 Teil B)

**Eine neue Seite, `/auth/profile`, analog zu `/auth/password`.** Jeder
angemeldete Nutzer kann seinen eigenen Anzeigenamen selbst ändern, ohne
einen Admin zu bitten — bisher ging das nur beim Passwort. Bewusst
klein geschnitten: Rollen, Gruppen, Mandant, Benutzername und
Aktiv-Status bleiben unverändert Admin-Sache, weil sie eine
sicherheitsrelevante Entscheidung tragen; der Anzeigename trägt keine.

## Deutsche Zusammenfassung (die Person hinter dem Namen, v0.4.0, RFC-0040)

**Das Prinzip galt schon — nur nicht für Benutzer.** RFC-0026 hat
festgelegt: Die Identität ist eine unveränderliche Kennung, jeder Name,
den ein Mensch liest, ist ein Alias. Für Instanzen und Mandanten war das
umgesetzt; der Benutzersatz war die einzige Stelle ohne dieses Prinzip.
`X-OAAP-User` trägt den Anmeldenamen, und der Anmeldename *war* der
Schlüssel — gutgegangen ist das nur, weil es weder Umbenennen noch
Löschen gibt. Das ist eine Lücke, keine Zusage.

**Was jetzt drin ist, und was sich für heute laufende Apps ändert:
nichts.** Alles ist *zusätzlich*. `X-OAAP-User` behält Namen,
Schreibweise und Inhalt.

1. **Eine Kennung je Benutzer** — eine UUID, beim Anlegen vergeben,
   unveränderlich, **nie wieder vergeben**, auch nach dem Deaktivieren
   nicht. Bestandsbenutzer bekommen sie beim ersten Start nach dem
   Update. Kein Auftrag kann sie ändern; steht eine im Auftrag, wird
   sie ignoriert. **Die Regel für Apps lautet ab jetzt: auf die
   Kennung verankern, den Namen anzeigen.**
2. **Ein E-Mail-Feld mit Prüfmerkmal** — vorher gab es gar keines. Eine
   Adresse, die ein Administrator eintippt, ist damit *nicht* bewiesen:
   das Häkchen „geprüft" ist ein zweiter, bewusster Schritt, und
   **ändert sich die Adresse, fällt das Häkchen**. Die Plattform
   verschickt in dieser Version keine Post; das Feld ist die Stelle, an
   die später ein Identitätsanbieter eine geprüfte Adresse schreibt.
3. **Drei weitere Kopfzeilen an Apps** — Kennung, Anzeigename, E-Mail,
   neben den zwei unveränderten. Immer alle fünf, leer wo es keinen Wert
   gibt: eine *fehlende* Kopfzeile hätte nichts, was einen vom Besucher
   mitgeschickten Wert überschreibt — und genau davon lebt die
   Fälschungssicherheit. **Eine ungeprüfte Adresse bekommt keine App zu
   sehen** (was in einer Plattform-Kopfzeile steht, gilt dort als
   bewiesen, egal welches Merkmal danebensteht). Umlaute werden
   prozentkodiert, weil beliebiges Unicode in HTTP-Kopfzeilen nicht
   sauber scheitert, sondern in einer App als Zeichensalat ankommt und
   in der nächsten ganz fehlt.
4. **Ein tiefer Link übersteht die Anmeldung** — bisher gingen Pfad und
   Query verloren, erhalten blieb nur die Instanz. Ein Einladungslink
   ist der Alltagsfall, den das kaputt machte. Angenommen wird
   **ausschließlich ein Pfad auf dieser Plattform**; alles andere landet
   auf `/`. Sonst wäre die eigene Anmeldeseite ein Sprungbrett auf eine
   fremde Seite — die klassische Form einer überzeugenden Phishing-Falle.
5. **Eine Sperre auf der Benutzerdatei** — sie wird bei jeder Änderung
   komplett neu geschrieben, und zwei gleichzeitige Änderungen verlieren
   eine davon **lautlos**: die überlebende Datei ist vollständig und
   gültig, sie enthält nur nicht, was der andere getan hat. Heute
   praktisch unerreichbar, weil ein Administrator Konten einzeln anlegt
   — nicht mehr unerreichbar, sobald Sätze durch **eingehenden Verkehr**
   entstehen (Selbstregistrierung, fremder Identitätsanbieter). Die
   Sperre umfasst das Lesen mit, nicht nur das Schreiben: eine Sperre um
   das Schreiben allein schützt eine Kopie, die schon veraltet war.

**Aufgeschrieben, aber nicht behoben:** Die Prüfung zerlegt bei *jeder*
Anfrage die ganze Benutzerdatei und sucht linear. Ab etwa tausend
Benutzern ist das spürbar, bei zehntausend trägt es nicht. Die
Benutzerliste im Portal hat kein Blättern und keine Suche, und die Datei
liegt je Knoten, nicht je Mandant — die Mandantensicherung erfasst
Identitäten deshalb nicht. Das gehört zu dem RFC, das den Speicher
ändert, nicht zu diesem.

## Deutsche Zusammenfassung (0.5.0, RFC-0041 — der zweite Weg zur Sitzung)

Ein Mandant kann seinen **eigenen Anmeldedienst** haben, und der
OIDC-Client ist *dieser* Dienst, nicht das Gateway: Hier liegt schon
alles, was ein OIDC-Client braucht — `/auth/*` an jedem Eingang, das
Sitzungs-Cookie, die Drosselung, das Rücksprungziel.

**Und es ist keine dritte Methode.** Es ist ein zweiter Weg, die
Sitzung anzulegen, die Methode 1 ohnehin liest. `/verify`, die
Kopfzeilen, die Mandantengrenze, jede App — alles unverändert. Genau so
bleibt die Zusage aus RFC-0040 §6 („die App sieht den Anbieter nie")
**strukturell** wahr und nicht nur diszipliniert: Es gibt gar nichts,
woran eine App den Unterschied merken könnte.

Der Host entscheidet, welcher Anbieter angeboten wird — und damit,
welchem Mandanten der Prinzipal gehört. Eine Adresse, die keinen
Mandanten dieses Knotens nennt, bietet nichts an.

Geprüft werden `state`, `nonce`, PKCE, Aussteller, Empfänger und
Ablauf. Eine Weiterleitung auf dem Rückkanal wird verweigert: Am
Token-Endpunkt ist sie die Bitte, das Client-Geheimnis woandershin zu
schicken.

Ein Satz, den ein Anbieter angelegt hat, hat **kein** lokales Passwort,
und das Anmeldeformular sagt das ausdrücklich, statt sich darauf zu
verlassen, was eine Bibliothek mit einem leeren Wert tut.

Die Schreibsperre aus 0.4.0 wird hier erst wichtig: Das ist der erste
Weg, auf dem Benutzersätze durch **eingehenden Verkehr** entstehen und
nicht durch einen Verwalter.

Und eine Regel von damals trägt hier ohne Zutun: Eine Adresse, die
niemand bestätigt hat, wandert nicht in `X-OAAP-Email`. Auf oaap-test
gemessen — der Anbieter nannte eine unbestätigte Adresse, OAAP hat sie
gespeichert und keiner App gezeigt.

**Der eingebaute Anbieter verschwindet nie.** Sonst hinge die Anmeldung
eines Knotens an einer App-Instanz.

## Deutsche Zusammenfassung (0.6.0, RFC-0046 — die Lebenszeit einer Person)

Die Kohorte (Schulungsplätze aus einer Vorlage) braucht vier Dinge von
der Anmeldung, die es bisher nicht gab:

1. **Benutzer per Befehl anlegen** — `oaap user add`, mit denselben
   Regeln wie im Portal (es ist dieselbe Funktion). `server_admin` wird
   an dieser Tür *nicht* vergeben. `--generate` druckt das Passwort
   **einmal** und speichert es nirgends außer als Hash.
2. **Passwortzwang beim ersten Anmelden** (Jörgs D2): Ein von einem
   anderen vergebenes Passwort ist eines, das ein anderer kennt. Solange
   der Zwang steht, erreicht eine *Sitzung* nur die Passwortseite —
   `/verify` und `whoami` lassen sie nicht als Person durch; ein Browser
   wird zur Passwortseite geleitet (mit dem gemerkten Ziel), ein Skript
   bekommt `403` mit Grund. Das neue Passwort muss ein *anderes* sein.
   API-Schlüssel sind keine Sitzungen und bleiben unberührt.
3. **Zwei Termine je Benutzer** (D3): `deactivate_at` und `delete_at`,
   mit Grund. Sie sind in dieser Version **nur Daten** — der tägliche
   Lauf, der sie umsetzt, kommt später und sitzt auf dem Wirt, weil nur
   der weiß, ob ein Platz „leer" ist. Ein Termin in der Vergangenheit
   wird abgelehnt statt ausgelöst; ein Speichern *ohne* die Felder lässt
   sie stehen (das Portal-Formular wusste nichts von ihnen), nur ein
   ausdrückliches Leer löscht; ein server_admin bekommt keine.
4. **Löschen** — der offene Punkt aus 2.4 ist damit für diesen Fall
   entschieden. Der Datensatz verschwindet, das Protokoll behält Namen
   und Kennung. Verweigert wird es bei server_admin, beim letzten
   tenant_admin eines Mandanten, beim eigenen Konto und solange ein
   gültiger API-Schlüssel da ist; ein Benutzer eines fremden Mandanten
   ist „nicht gefunden". Ein gelöschter Name kann neu vergeben werden —
   dann ist es eine andere Person mit neuer Kennung, und genau deshalb
   hängen Apps an der Kennung.

## Deutsche Zusammenfassung (0.6.2, RFC-0066 Stufe 1 — die Zusicherung für den Weg hinaus)

`/verify` liefert eine **sechste Kopfzeile** `X-OAAP-User-Assertion`:
eine mit dem **Zusicherungsschlüssel des Knotens** (HMAC-SHA256)
unterschriebene, **5 Minuten** gültige Aussage „diese Person, dieser
Mandant, für **diese Instanz**". Darin stehen die vom Anmeldedienst
übernommenen Attribute `sap_user` bzw. `sap_user_<x>`, die bei jeder
Anmeldung neu geschrieben werden. Nur für Menschen und nur, wenn der
Aufruf eine Instanz nennt; sonst bleibt die Zeile leer — ebenso, wenn
der Schlüssel fehlt. Die App reicht sie unverändert an eine
Destination mit Principal Propagation weiter (`oaap.net.destinations`
2.9); an jede andere Destination streicht das Gateway sie.

## Deutsche Zusammenfassung (0.6.3, RFC-0073 Stufe 2 — eine Person durch die Tür eines MCP-Gateways)

`/verify` kennt einen zweiten Weg: `act=oaap.mcp.sources:<gateway>`, nur aus
der generierten Tür auf der Seite des Gateways. Geprüft wird bei jedem Aufruf:
(1) der Schlüssel ist genau auf diese Tür beschränkt und gehört
`instance:<gateway>` — ein unbeschränkter Schlüssel öffnet sie nicht;
(2) Gateway und Quelle im selben Mandanten; (3) das Act-Token: RS256 gegen die
veröffentlichten Schlüssel des Realms, Issuer des Mandanten, Audience = der
Plattform-Client (ein Token für das Gateway wird abgewiesen), nicht
abgelaufen; (4) die Person kommt **nur aus der Bindung** {Anbieter, sub} —
ohne Bindung eine Ablehnung mit Satz, es wird niemand angelegt;
(5) Wartung; (6) Rollen, Sichtbarkeit und Mandantengrenze der Route der Quelle.
Erfolg: die sechs Kopfzeilen der Person. Jeder Akt steht als `mcp.act` im
Mandantenprotokoll, auch die Ablehnungen, nie ein Token. Kein Rückfall auf
das Gateway.

## Deutsche Zusammenfassung (0.6.4, RFC-0074 Stufe 1 — ein Chat handelt als die Person)

`/verify` kennt einen dritten Weg: `via=oaap.mcp.client:<chat>`, nur aus der
generierten Tür auf der **eigenen** Seite eines Chats. Geprüft wird jedes Mal:
(1) der Schlüssel ist genau auf diese Tür beschränkt und gehört
`instance:<chat>`; (2) Chat und Gateway im selben Mandanten; (3) kein
Act-Token eines Anbieters; (4) die **Act-Zusicherung** — die Zusicherung, die
die Plattform dem Chat für diese Person gab, unverändert kopiert: Signatur,
nicht abgelaufen, adressiert an **den Chat**, richtiger Mandant; (5) die
Person ist ein aktiver Mensch dieses Mandanten; (6) Wartung und Route des
Gateways. Erfolg: die sechs Kopfzeilen der Person mit einer **neuen**
Zusicherung, adressiert an das Gateway. Jeder Aufruf steht als `mcp.via` im
Mandantenprotokoll. Kein Rückfall auf den Chat.

Verfahren I (2.12) nimmt seit 0.6.4 neben dem Act-Token auch die eigene
Zusicherung an, adressiert an **das Gateway** (`X-OAAP-Act-Assertion`) — das,
was das Gateway an der via-Tür bekam. Beides zugleich wird abgelehnt.
Gemessen auf oaap-test am 08.11.2026: 24/24 (`oaap-lab/assistent-probe`).

## Deutsche Zusammenfassung (0.6.5, I-44 — ein fremdes Token neben der Sitzung)

Bis 0.6.4 las die Anmeldeprüfung **jedes** `Authorization: Bearer …` als
OAAP-Schlüssel. Eine App, die im Browser eigene Tokens schickt (die
Keycloak-Konsole, eine Web-App mit eigenem OIDC), bekam deshalb hinter einer
angemeldeten Route „malformed key“, obwohl die Person angemeldet war. Jetzt
gilt: Beginnt das Token **nicht** mit `oaapk_` und kommt eine Sitzung mit,
entscheidet die Sitzung, und das Token geht unverändert an die App. Rollen,
Gruppen und Mandantengrenze gelten wie immer. Ohne Sitzung bleibt es bei 401
(eine Maschine bekommt nie ein Anmeldeformular). Ein Token mit `oaapk_` ist
immer ein Schlüssel, auch ein kaputter. Eine Sitzung rettet ihn nicht.

**0.6.7 (RFC-0073 §16):** Die Erkundungs-Tür. Ein MCP-Gateway darf den
Katalog einer Quelle seines Mandanten ohne Person lesen. identity bekommt den
Inhalt der Anfrage als eine Kopfzeile, liest ihn als JSON und lässt nur die
Listen durch (Werkzeuge, Ressourcen, Vorlagen, Prompts, dazu Aufbau und Abbau
der Verbindung). Aufrufe werden abgewiesen. Die App sieht das Gateway als
Maschinen-Benutzer, ohne Zusicherung.

**0.6.8 (L18):** Jeder Knoten hat seinen Zusicherungsschlüssel. Bisher entstand er nur bei einer Destination mit Principal Propagation oder einer App mit `may_grant`; ein Chat oder MCP-Gateway brauchte ihn auch, löste ihn aber nicht aus -- auf oaapx01 wurde deshalb jede Chat-Runde abgelehnt. Jetzt macht ihn die Installation, jedes Update und jede App-Installation, einmal; ein vorhandener bleibt. `oaap status` meldet einen fehlenden Schlüssel.

## Deutsche Zusammenfassung (Nachtrag 0.6.9)

Eine siebte Kopfzeile: **`X-OAAP-User-Idp`** nennt die Bindung der Person
an den Anmeldedienst des Mandanten als „Issuer Kennung“, leer ohne
Bindung. Sie ist eine Kennung, kein Token. Damit erkennt das MCP-Gateway
auf `/me` Aufrufe mit eigener Anmeldung (Claude Code) als die der Person.
Sie steht auf der einen Liste und wird deshalb überall entfernt, kopiert
und aus dem Protokoll gehalten wie die anderen, auch in der festen
Caddyfile.

## Deutsche Zusammenfassung (0.6.12 — Maschinenkonten sperren die Einrichtung nicht)

„Noch kein Benutzer“ heißt jetzt „noch keine **Person**“. Wird auf einem
frischen Knoten eine App vor dem ersten Admin installiert (etwa durch ein
Profil), bringt sie ihr Maschinenkonto mit (RFC-0027). Bisher lehnte die
Ersteinrichtung dann mit 409 ab, und niemand kam je in den Knoten. Jetzt
zählen Maschinenkonten nicht mit, und der erste Admin wird **neben** ihnen
angelegt -- die Benutzerdatei wird nicht mehr überschrieben, sonst wäre
die App abgeschnitten. Gefunden beim Demo-Spike am 23.11.2026 (I-68).

## Deutsche Zusammenfassung (0.6.11 — keine Plattform-Schlüssel über die Tür für Personen)

Über die Tür, mit der Portal und CLI Schlüssel für Personen ausstellen, gibt es keine Schlüssel
mehr für die Maschinen-Prinzipale der Plattform (`instance:`, `remote:`, `client:`). Ebenso
keine Schlüssel mit einer Begrenzung, die eine Fähigkeit der Plattform nennt (`oaap.twin`,
`oaap.authz.admin`, `oaap.cases.submit:…`). Das gilt für jeden, der ausstellt. Bis 0.1.346
konnte eine Mandanten-Verwaltung solche Schlüssel ausstellen und damit als eine App am Zwilling,
an der Berechtigungstür oder an der Vorgangstür auftreten (gemessen auf oaap-test). Solche
Schlüssel stellt jetzt nur noch die Plattform selbst aus.

## Deutsche Zusammenfassung (Nachtrag 0.6.13 — Einladung durch eine App, RFC-0126 Stufe 1)

Eine App mit `people: {invite: true}` kann über ihre Tür `/platform/people`
Personen einladen. identity legt im Realm des Mandanten den Login mit der
Markierung der App an und lässt Keycloak die Mail schicken („Adresse
bestätigen, Passwort setzen“). Den Plattform-Datensatz mit UUID und der Rolle
`partner` legt identity sofort an, gebunden an den Login. Die erste Anmeldung
findet ihn also und legt keinen zweiten an. Die App sieht, sperrt, entsperrt
und lädt erneut nur ihre eigenen Eingeladenen ein, und erneut einladen nur,
solange noch nicht bestätigt ist. Doppelte Adressen werden abgewiesen. Es
gibt Mengengrenzen, und jeder Aufruf steht im Audit-Protokoll. identity
benutzt dafür nur den Zugang des einen Realms, nie den Host-Zugang.

## Deutsche Zusammenfassung (Nachtrag 0.6.14 — Name vorausgefüllt)

Der Start der Anmeldung über den Realm darf `login_hint` an den Anbieter weitergeben.
Der Wert kommt als eigener Parameter oder steckt in der Rückkehradresse (`next`),
etwa wenn der QR-Code des Chats die Adresse samt `?login_hint=` trägt. Nur ein
schlichter Name passiert, alles andere fällt still weg, die Anmeldung läuft trotzdem.
Keycloak füllt damit nur das Namensfeld vor. Kennwort, `state`, `nonce` und PKCE
bleiben, wie sie sind (Referenz 0.1.379).

## Deutsche Zusammenfassung (Nachtrag 0.6.16 — der Zugang eines Tors, RFC-0135 Stufe 1)

Ein **Tor** ist ein benannter Weg in einen Mandanten (`/gate/<name>` auf dem
Ort des Mandanten). Jeder **Zugang** ist ein Maschinenkonto mit einem
Schlüssel, der genau auf dieses Tor beschränkt ist. identity nimmt am Tor
**Basic** an – Passwort = Schlüssel, Benutzer = Benutzername des Tors – und
nur dort; sonst bleibt Basic Sache der App. Eine Regel in einer Funktion: Tor
im Mandanten vorhanden, Schlüssel gültig und genau für dieses Tor, Maschine
desselben Mandanten, bei Basic der richtige Benutzer. Jeder Fehlschlag gibt
dieselbe kurze 401 – ein unbekanntes Tor sieht aus wie ein falscher
Schlüssel. Die Kopfzeile `sap-user` aus SM59 wird nie gelesen. Ping und
Vorlagen beantwortet identity selbst; Lieferung und Lesen nach `ref` prüft
`/verify?gate=` und nennt den Zugang.

## Deutsche Zusammenfassung (Nachtrag 0.6.17 — ein Schlüssel aus einem Hash, RFC-0135 Stufe 2)

`issue_key` nimmt jetzt auch `secret_hash`: den Hash eines Geheimnisses, das
der Aufrufer selbst gemacht hat. Gespeichert wird dieser Hash; einen lesbaren
Schlüssel gibt es dann hier nie. Angenommen wird nur die Form eines
werkzeug-Passwort-Hashes (scrypt oder pbkdf2). So stellt die Portalseite
„Tore“ einen Zugang aus: Das Portal macht den Schlüssel und zeigt ihn einmal,
Spool, Knoten und identity sehen nur den Hash.

## Deutsche Zusammenfassung (Nachtrag 0.6.18 — der Ping nennt die letzte Annahme)

Der Ping eines Tors endet jetzt mit „Zuletzt angenommen: <Zeit>“ (oder „noch
nie“). identity liest das aus der Zählung des Knotens (`gate-stats.json` neben
`gates.json`); im JSON steht es als `last_delivery`.

## Deutsche Zusammenfassung (Nachtrag 0.6.19 — Kopplungen, RFC-0136 Stufe 1)

Ein Zugang zu einem Tor kann jetzt als **Kopplung** übergeben werden statt als
gezeigter Schlüssel. Wer ausstellt (Portal oder `oaap gate couple`), macht
einen Einlöse-Code und einen Link; identity bekommt nur deren SHA-256, legt den
Prinzipal **inaktiv** an und erzeugt den Schlüssel erst beim Einlösen. Die Tür
`/platform/couple/redeem` antwortet einmal mit 200 und dem Schlüssel samt
SM59-Angaben, danach mit 410; ein unbekannter Code bekommt 404 und zählt für
die Bremse. Der Browser-Link zeigt bei GET nur eine Seite mit Knopf, erst der
Klick (POST) löst ein. Zurückziehen geht, solange das Ticket offen ist. Die
Liste zeigt jedem Verwalter nur seinen Mandanten. Alles steht im Protokoll
(`coupling.issue`, `.redeem`, `.refused`, `.withdraw`).

## Deutsche Zusammenfassung (Nachtrag 0.6.20 — mehrere Anmeldungen in einem Browser, RFC-0137 Stufe 0 + 1)

Alle Mandanten unter dem Knotennamen teilen ein Anmelde-Cookie. Bisher hielt es
eine Person: Wer sich bei Mandant B anmeldete, war bei Mandant A abgemeldet.
Jetzt hält die Sitzung **je Mandant eine Anmeldung** (höchstens 8). Jede Anfrage
nimmt genau eine: die des Mandanten der aufgerufenen Instanz oder des Orts. Auf
der Adresse einer Instanz sagt das Gateway identity mit `X-OAAP-Site-Tenant`,
wessen Instanz es ist; eine App bekommt diese Kopfzeile nie. Fehlt die Anmeldung
für diesen Mandanten, kommt dessen Anmeldeseite, und die neue Anmeldung wird
dazugelegt. Ein server_admin wird nur genommen, wenn der Browser kein Mitglied
dieses Mandanten hält. Abmelden gilt für den Ort, `all=1` für alle. Alte Cookies
werden gelesen, niemand fliegt beim Update raus; Terminals bleiben bei einer
Person. Die Ablehnung „anderer Mandant“ zeigt im Browser den Knopf „Mit anderem
Konto anmelden“.


## Deutsche Zusammenfassung (Nachtrag 0.6.21 — ein Handy, an eine Person gekoppelt, RFC-0142 Stufe 2)

Neben Cookie und API-Schlüssel gibt es jetzt eine dritte Antwort auf „wer
ist das“: die **Gerätesitzung** eines gekoppelten Handys. Das Portal holt
im Namen der angemeldeten Person einen **Code** (8 Zeichen, 10 Minuten,
einmal, nur für diese Adresse). Die App löst ihn unter `/auth/device/pair`
ein und schickt dabei den öffentlichen Teil eines **Geräteschlüssels**,
den sie selbst erzeugt hat (WebCrypto P-256, nicht exportierbar). Sie
bekommt ein **Token** `oaapd_…` für 8 Stunden.

Das Token gilt **nur** an der Tür des Handys (`/verify?device=1`, vom
Gateway für `/m/api/*` geschrieben); überall sonst 403. Es trägt die
lebenden Rollen, auch `server_admin`. Deaktiviert, umgezogen oder
getrennt: sofort 401. **Erneuert wird still** mit der Unterschrift des
Geräteschlüssels, jeder Zeitstempel einmal, die Uhr höchstens 5 Minuten
daneben. Ein **Passkey** (Fingerabdruck/Gesicht, ES256) wird hinterlegt
und geprüft; gebraucht wird er erst für die Aktionen (Stufe 3).
**Trennen**: die Person, ihr tenant_admin, ein server_admin, oder
„Abmelden“ auf dem Handy. Mehrere Konten auf einem Handy sind mehrere
Kopplungen.


## Deutsche Zusammenfassung (Nachtrag 0.6.22 — Push aufs Handy)

Ein gekoppeltes Handy kann **Push** einschalten. Die App holt mit ihrem
Token den öffentlichen Push-Schlüssel des Knotens (identity erzeugt ihn
einmal) und gibt das Abo des Browsers an ihre Kopplung. Die Person wählt
die **Meldungsarten** selbst, eine Wahl für alle ihre Handys, und nur aus
dem, was ihre Rolle per Mail bekommt. Angenommen werden nur Abos bekannter
Push-Dienste (Google, Mozilla, Apple, Microsoft). Verschickt wird von
identity: verschlüsselt fürs Handy (RFC 8291), unterschrieben mit dem
Schlüssel des Knotens (VAPID), ein Push je Abo, auch wenn zwei Konten
darauf liegen. Kein Push an getrennte Handys, an Handys, die 30 Tage nicht
da waren, oder an deaktivierte Konten. Meldet der Push-Dienst das Abo als
weg, fällt es.


## Deutsche Zusammenfassung (Nachtrag 0.6.23 — andere Knoten in derselben App)

Die App eines Knotens kann sich jetzt auch mit **anderen Knoten** koppeln.
Sie schickt den Code an den anderen Knoten. Der merkt sich die Herkunft der
App (nur https) und erlaubt genau dieser Herkunft, seine Lage über `/m/api`
zu lesen. Den Preflight des Browsers beantwortet identity. Die Herkunft
nennt `/verify` in einer Kopfzeile, die das Gateway nur an der Tür `/m/api`
weitergibt und vorher streicht. Eine solche Kopplung bekommt **keinen
Passkey** (der gehört zur Domain) und **keinen Push** (das Abo gehört zum
Schlüssel des Heimatknotens); von dort bleibt die Mail. Die App am eigenen
Knoten meldet ihre fremden Kopplungen, und *Geräte* erinnert daran, sie bei
einem verlorenen Handy auch dort zu trennen.


## Deutsche Zusammenfassung (Nachtrag 0.6.24 — die zweite Bestätigung)

Eine Aktion vom Handy wird jedes Mal mit dem **Passkey** bestätigt, also mit
Fingerabdruck oder Gesicht. Ein gestohlenes, entsperrtes Handy reicht nicht.
Die App fragt identity nach einer Frage für **genau diese Aktion** (Instanz,
Aktion, Felder). Die Antwort des Passkeys schickt sie mit der Aktion mit;
`/verify` prüft sie (Nutzerprüfung Pflicht, ein Versuch, zwei Minuten) und
nennt das bestätigte Digest in einer Kopfzeile, die das Gateway nur an der
Tür `/m/api` weitergibt. Was es am Handy gibt, steht in einer Datei für
identity und Portal (`mobile_actions`): Wartung, Anmeldung erzwingen, Neu
starten, Aufwecken, KI-Abrufer, Seiten-Check jetzt. Alles aus D6 fehlt
dort und lässt sich deshalb nicht einmal erfragen.

## Deutsche Zusammenfassung (Nachtrag 0.6.27 — Kurzlinks im Katalog)

Der Katalog der Handy-Aktionen kennt jetzt drei Aktionen für einen
Kurzlink: pausieren, fortsetzen und umleiten. Die Instanz ist die
Besitzerin des Links; die Frage des Fingerabdrucks nennt die Adresse und
beim Umleiten von → nach, und genau das ist bestätigt.

## Deutsche Zusammenfassung (Nachtrag 0.6.26 — eine Aktion des Knotens)

Der Katalog der Handy-Aktionen kennt jetzt eine Aktion des Knotens: den
geplanten Neustart um einen Tag verschieben (`reboot-postpone`, mit von und
nach). Sie nennt keine Instanz; ob eine Aktion eine braucht, sagt eine
Funktion (`instance_of`) für identity und Portal zugleich.

## Deutsche Zusammenfassung (Nachtrag 0.6.25 — Versionen im Katalog)

Der Katalog der Handy-Aktionen kennt jetzt auch Test → Produktion, Zurück
auf ein behaltenes Paket und Zurück auf das vorige Abbild. Die Versionen
von und nach sind Felder der Aktion: Sie stehen in der Frage des
Fingerabdrucks und im bestätigten Digest.

## Deutsche Zusammenfassung (Nachtrag 0.6.28 — Plattformschlüssel als Kopplung, RFC-0136 Stufe 2)

Auch ein gewöhnlicher Plattformschlüssel (Seite „Schlüssel ausstellen“) kann
jetzt als **Kopplung** übergeben werden. Es gelten dieselben Regeln wie beim
angezeigten Schlüssel: nur im eigenen Mandanten, keine Rolle, die man selbst
oder der Prinzipal nicht hat, keine Prinzipale der Plattform. Neu ist: Diese
Regeln werden **beim Einlösen noch einmal geprüft**. Hat die Ausstellerin
ihre Rolle inzwischen verloren, oder ist der Prinzipal deaktiviert, entsteht
kein Schlüssel (410). Der Prinzipal wird dabei nie angelegt, deaktiviert oder
aufgeräumt. Es kann eine Person sein, und sie war vorher schon da.
Zurückziehen geht über `POST /internal/couplings/<id>/withdraw`.

## Deutsche Zusammenfassung (0.6.32 — ohne Schlüssel unter einem API-Präfix: 401; RFC-0147 F8)

Nennt das Gateway die API-Präfixe einer Route (`apis=`), so bekommt ein Aufruf ganz ohne Anmeldung
unter diesen Präfixen 401 mit einem Satz zum Abo-Schlüssel und keine Weiterleitung zur Anmeldeseite.
Ein Browser, der direkt dorthin navigiert, sieht weiter die Anmeldung.

## Deutsche Zusammenfassung (0.6.31 — der Schlüssel eines Abos; RFC-0147 §11)

Ein **App-Client** ist ein Maschinen-Benutzer `api:<instanz>.<name>` des Mandanten mit der Rolle
`user`. Sein Eintrag nennt die Instanz, die Pfade und die Grenze. Anlegen, Grenze setzen, Schlüssel
ausstellen und Entfernen läuft nur über die interne API, im Auftrag eines Mandanten-Admins.

Ein Schlüssel mit `paths` ist an `/verify` an drei Regeln gebunden:

- Er gilt nur, wenn der weitergereichte Pfad unter einem seiner Präfixe liegt, nach ganzen
  Abschnitten. `..` und kodierte Schrägstriche passen nie. Sonst antwortet die Plattform mit 403.
  Wo kein Pfad weitergereicht wird, wird er abgewiesen.
- Er hat eine Grenze je Minute, standardmäßig 120. Darüber antwortet die Plattform mit 429 und
  `Retry-After`.
- Er wird gezählt je Tag, Schlüssel, API, lesend/schreibend und Ergebnis, mit der letzten
  Abweisung in Worten. Pfade, Anfragen, Inhalte und Adressen werden nicht gezählt.

Übergeben wird der Schlüssel per Kopplung `app-client` oder sofort angezeigt. Wer ein Abo
entfernt, zieht alle seine Schlüssel zurück.

## Deutsche Zusammenfassung (0.6.30 — das Muster besteht die eigene Prüfung)

Die Vorlage `form=sample` eines Tors liefert jetzt immer eine Lieferung, die das Tor selbst
annimmt. Hatte das ref-Feld kein eigenes Beispiel (oder eines mit Leerzeichen), stand dort
bisher `...`, und das lehnt die Prüfung ab. Jetzt steht dort `REF-0001`, derselbe Wert wie im
Beispiel der OpenAPI-Beschreibung.

## Deutsche Zusammenfassung (0.6.29 — die OpenAPI eines Tors; RFC-0147 §2)

Wer einen Schlüssel eines Tors hat, holt unter `/gate/<name>/template?form=openapi` die
OpenAPI-Beschreibung des Tors. Sie entsteht aus derselben Feldliste, gegen die das Tor jede
Lieferung prüft: Pflichtfelder, Arten und Längen stimmen also immer, und das Beispiel darin besteht
die Prüfung. Es ist eine vierte Form der Vorlage und keine neue Adresse, damit keine `ref` verdeckt
wird. Ohne gültigen Zugang antwortet das Tor wie bei jeder Vorlage mit 401.

## Deutsche Zusammenfassung (0.6.33 — die Anmeldebremse zählt vor der Prüfung)

Bisher zählte ein falsches Passwort erst nach der Prüfung. Kamen viele
Versuche im selben Augenblick, lasen alle denselben alten Zählerstand, und
es wurden rund 20 statt 5 Passwörter geprüft. Jetzt wird jeder Versuch
zuerst gezählt; die richtige Anmeldung räumt den Zähler wieder ab.

## Deutsche Zusammenfassung (0.6.35 — eine Maschine hat kein Profil)

Die Seiten „Profil“ und „Passwort“ lehnen ein Maschinenkonto jetzt ab (403), beim Öffnen und beim
Speichern. Bisher konnte jeder, der vor einem Terminal steht, dessen Anzeigenamen ändern, etwa in den
Namen eines Kollegen. Apps zeigen diesen Namen neben Einträgen. Das Terminal selbst läuft weiter.

## Deutsche Zusammenfassung (0.6.36 — ein Bildschirm, der genau eine Ansicht zeigt)

Ein Bildschirm in der Halle zeigt eine Ansicht einer App, ohne dass jemand angemeldet ist. Er wird mit QR-Code und drei
Ziffern gekoppelt: Der Bildschirm zeigt beides, ein Administrator scannt, wählt die Ansicht und tippt die Ziffern ab. Danach
erreicht der Bildschirm nur diese eine Adresse und was darunter liegt. Portal, andere Apps, Anmelden und Abmelden sind zu.
Trennen wirkt beim nächsten Aufruf. Apps erfahren über `X-OAAP-Terminal`, dass ein Bildschirm oder ein Terminal ruft.

Für vorhandene Terminals ändern sich zwei Dinge. Sie haben nur noch die Rollen, die auch ihr Schlüssel trägt; das Update nennt
einmal, wen das trifft. Und ein Terminal lässt sich jetzt wirklich auf eine Anwendung begrenzen. Wird eine Instanz gelöscht oder
umbenannt, enden ihre Bildschirme und Terminals. Sonst sähen sie die nächste Instanz mit demselben Namen.

## Deutsche Zusammenfassung (0.6.37 — Konten, die den Knoten verwalten; Name ist nicht Person)

- Ein Mandanten-Admin darf ein Konto mit `server_admin` oder `support` nicht
  mehr ändern, auch wenn es zu seinem Mandanten gehört: kein Passwort, keine
  Rollen, kein Löschen, nicht gesammelt, kein Schlüssel darauf. Vorher konnte er
  das Passwort eines Server-Admins setzen und sich damit anmelden.
- Wird ein Konto gelöscht und der Name neu vergeben, gelten alte Anmeldungen im
  Browser und gekoppelte Handys nicht für das neue Konto. Das Update meldet
  niemanden ab.

## Deutsche Zusammenfassung (0.6.38 — eine App hebt nur ihre eigene Sperre auf)

Eine App darf Personen, die sie eingeladen hat, sperren und wieder entsperren. Bisher konnte sie damit auch eine Sperre
aufheben, die ein Administrator gesetzt hatte. Jetzt merkt sich der Datensatz, ob die App gesperrt hat; nur das nimmt sie
zurück. Personen, die eine App vor dem Update gesperrt hat, entsperrt einmalig ein Administrator.

## Deutsche Zusammenfassung (0.6.39 — neues Passwort, Handys und Fingerabdruck)

Setzt jemand ein Passwort zurück, werden jetzt auch die gekoppelten Handys der Person abgemeldet, nicht nur die Browser.
Beim eigenen Passwortwechsel nennt die Seite die Handys und fragt, ob sie angemeldet bleiben; ohne Haken werden sie
abgemeldet. Einen Fingerabdruck hinterlegt nur noch das Handy selbst, mit seinem Geräteschlüssel. Ein vorhandener wird nie
ersetzt: Für einen neuen trennt man das Handy im Portal und koppelt es neu. Wer sich über einen eigenen Anbieter (Keycloak)
anmeldet, ändert sein Passwort dort; das sieht die Plattform nicht, die Handys trennt man dann unter „Geräte“.

## Deutsche Zusammenfassung (0.6.40 — keine Anmeldung von einer fremden Seite)

Eine fremde Webseite konnte einen Browser mit ihrem eigenen Zugang anmelden, ohne dass man es merkte. Die Anmeldung mit
Passwort und die Anmeldung eines Terminals gelten jetzt nur noch von der eigenen Seite aus; auch eine andere App am selben
Knoten kommt nicht mehr durch. Skripte ohne Browser sind nicht betroffen.

## Deutsche Zusammenfassung (0.6.41 — „Dein Konto ist gesperrt“)

Wurde ein Konto gesperrt, während jemand damit arbeitet, konnte eine App das bisher nicht von einer abgelaufenen Anmeldung
unterscheiden. Jetzt nennt die Auskunft `/auth/whoami` den Grund: `locked` oder `signed-out`. Das erfährt nur der Browser,
der selbst mit diesem Konto angemeldet war; nach fremden Konten kann man damit nicht fragen. Nach dem Entsperren meldet man
sich normal neu an.

## Deutsche Zusammenfassung (0.6.42 — Nummer am Zugang eines Tors)

Jeder Zugang zu einem Tor bekommt einen technischen Benutzer `gate-<Name>-<Nummer>`. Bei langen
Namen wurde die Nummer abgeschnitten; die Suche nach einem freien Namen endete dann nie und hielt
alle Anmeldungen auf. Jetzt wird der Name gekürzt, nie die Nummer.

## Deutsche Zusammenfassung (0.6.43 — Zugänge, die an einer Instanz hängen)

- API-Abos, auf eine Instanz begrenzte Schlüssel (auch die von Personen) und offene Tickets enden mit der Instanz.
- Beim Umbenennen ziehen sie mit. Der Schlüssel eines Partners gilt weiter, in denselben Pfaden.

## Deutsche Zusammenfassung (0.6.44 — eingeladene Personen)

- Wen eine App eingeladen hat, der gehört zur Instanz, nicht zu ihrem Namen. Eine andere App unter dem alten Namen sieht und
  sperrt niemanden davon.
- Wird dieselbe App wieder installiert oder umbenannt, behält sie ihre Personen.

## Deutsche Zusammenfassung (0.6.45 — Live-Verbindungen und Push)

- Eine Live-Verbindung (WebSocket) mit Anmeldung nimmt die Plattform nur noch von der eigenen Seite der App an. Seiten anderer Apps,
  auch unter demselben Knotennamen, bekommen 403. API-Schlüssel gehen weiter. Apps ohne Anmeldung müssen das selbst prüfen.
- Ein Handy mit unbrauchbarem Push-Schlüssel wird abgelehnt. Ein altes, defektes Abo hält die Meldungen der anderen nicht mehr auf.
