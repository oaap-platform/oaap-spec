# oaap.core.gateway — HTTP Gateway (outline)

- **ID:** `oaap.core.gateway`
- **Version:** 0.2.42 (**the caller's `Connection` ends at the gateway**: it names headers a proxy drops, so it is put right before anything else; section „Hop-by-hop headers of the caller“; reference 0.1.588). 0.2.41 (**the self-check waits for no app**: one time for each whole answer, 60 seconds for an instance, after the messages; reference 0.1.583). 0.2.40 (**every target by its full name**: `<container>.<network>`, so that no other network's container answers for it; section „Targets by their full name“; reference 0.1.556). 0.2.39 (**a screen can be paired at an app's address**: `X-OAAP-Site-Display` in the `/auth/*` block, `X-OAAP-Terminal` among the identity headers; RFC-0159 §14; reference 0.1.554). 0.2.38 (**an edge asks before it fetches a certificate**: the node behind says whether it serves the name; edge section, reference 0.1.549). 0.2.37 (**an `ETag` may come back as it went out**: the gateway takes its compression mark out of `If-Match`; section „Base hardening“, reference 0.1.544). 0.2.36 (**the login cookie ends at the gateway**: an app no longer receives `oaap_session`; section „The login cookie ends at the gateway“; reference 0.1.540). 0.2.35 (**one request, one connection to the app**: the gateway does not reuse upstream connections; section „One request, one upstream connection“; reference 0.1.539). 0.2.34 (**the portal's own APIs ask for a key**: the portal's default route carries `apis=/api/v1/tenant,/api/v1/operator` on its forward-auth call, so a request without any credential there gets 401 instead of the login redirect, a browser navigation excepted; section „An app's API prefixes ask for a key“; RFC-0089 §12.2, reference 0.1.536). 0.2.33 (**routes match by whole segments**: a declared route `/x` covers `/x` and what lies below `/x/`, never `/xyz` -- the reading identity and the runtime already had; section „Route semantics“; RFC-0148 F1, reference 0.1.502). 0.2.32 (**an app's API prefixes ask for a key**: on a route serving a prefix the instance declares in `apis`, forward auth carries `&apis=`; identity answers a request without any credential there 401 instead of the login redirect, a browser navigation excepted; section „An app's API prefixes ask for a key“; RFC-0147 §11 F8, reference 0.1.501). 0.2.31 (**the access log keeps a campaign key**: of the query string, exactly one `utm_campaign=<key>` (lower-case letters, digits, hyphen, starting with a letter or digit) is written, everything else of it still is not -- the page statistics count a campaign's arrivals from this log; section „The permanent access log“, RFC-0144 §17; reference 0.1.426). 0.2.30 (**base hardening, stage 3** (RFC-0140): an instance's aliases may redirect (301) to its canonical name instead of serving -- switch `alias_mode` per instance, `serve` for aliases that existed before, `redirect` for an instance's first alias from now on; section „Base hardening“; reference 0.1.402). 0.2.29 (**base hardening, stage 2** (RFC-0140): every instance site sets `Strict-Transport-Security: max-age=31536000` on an answer that went out over https (TLS at the site or at the edge), `X-Content-Type-Options: nosniff` and `Referrer-Policy: strict-origin-when-cross-origin` -- each only where the app set none, switchable off per instance; section „Base hardening“; reference 0.1.401). 0.2.28 (**base hardening, stage 1** (RFC-0140): every instance site compresses (`encode zstd gzip`, switchable off per instance) and refuses `TRACE`, `TRACK` and `CONNECT` with 405 at the gateway; the public-route brake counts in one place every identity worker shares, so the limit is the limit and not the limit times the worker count; sections „Base hardening“ and „Public-route throttling“; reference 0.1.400). 0.2.27 (**the switch „KI-Abrufer“** per instance -- `allow` (default), `training` or `all`: the gateway answers `/robots.txt` itself with one group for the shut-out tokens and refuses every other request whose User-Agent names a shut-out fetcher with 403; search engines never; section „AI fetchers“; reference 0.1.397). 0.2.26 (**a test instance stays out of search engines**: every site of an instance on the test channel or of a rehearsal carries `X-Robots-Tag: noindex, nofollow`, deferred so it replaces the app's own; a production instance never; section „Search engines and the channel“; I-81 idea 1, reference 0.1.395). 0.2.25 (0.2.25: **gates** -- a block `/gate/*` on the tenant's place: delivery and reading pass identity's gate check and go to the target with the gate's description in headers no client can set; ping and templates to identity; gate headers stripped on every instance site, section „Gates on the tenant's place“; RFC-0135 stage 1, reference 0.1.383). 0.2.24 (0.2.24: a kernel **without** MPTCP has no switch to set, and a container runtime refuses a container that asks for one -- there the gateway starts without it, since nothing on that kernel can negotiate MPTCP, section „Plain TCP listeners“; found on WSL2, I-68; reference 0.1.356). 0.2.23 (0.2.23: **login on every route** per instance -- an operator switch on the instance record makes every route of that instance ask identity, the manifest's `public` ones included, RFC-0092; 0.2.22: 0.2.22: **secret files refused** on every instance site -- see that section, RFC-0084)
- **Maturity:** draft (outline — full specification to follow;
  an edge route covers **two** levels below its host (`*.*.host`), so a
  tenant's instances behind an edge are forwarded, 2026-11-07 after a
  measurement on `oaap-demo`; behind an edge the edge is the only trusted
  proxy, so apps see the visitor's scheme (rule 5 of the backend side);
  the **care listener**, `/platform/care.json` on a port the host never
  publishes, answering every container network the gateway joins,
  2026-11-05 per RFC-0069 stage 3;
  `/platform/cases/node` on every `vorgaenge` site, the node's own
  door for its reboot case, 2026-11-05 per RFC-0069 stage 2;
  the gateway's listeners are plain TCP — Multipath TCP off in its
  namespace, 2026-11-05 after CVE-2026-98432;
  `/platform/cases/submit` on every instance site, the door of an app's
  backend, 2026-10-16 per RFC-0061 §3.2;
  `/platform/*` reserved on every instance site, with an attested
  feedback route to the tenant's `vorgaenge` instance, 2026-10-16 per
  RFC-0061 stage 1;
  the public-route brake counts per route, not per instance, and
  may be overridden per route, 2026-09-29 per the RFC-0010 amendment;
  the exposure zone `t.<external host>` with on-demand certificates and
  the public download route `/connect/client`, 2026-09-26 per RFC-0033
  stage 3;
  the public tunnel route `/connect/tunnel` and `via` destinations
  handed to the connector service, 2026-09-25 per RFC-0033 stage 2;
  a destination listener on an unpublished port that knows its
  caller by network, and the internal health listener restricted to
  the platform network, 2026-09-25 per RFC-0033 stage 1;
  five identity headers instead of two, derived from one list, a
  login redirect that carries a return target, and open connections
  that survive a platform update and not only a deployment,
  2026-09-22 per RFC-0040;
  open streams survive a gateway reload, and the permanent access log
  is filtered like the diagnosis log, 2026-09-18 (reference 0.1.102 /
  0.1.103, from the Handball-Infoboard's first letter);
  a refusal is readable across origins and a time-boxed per-instance
  access log added 2026-09-17 per RFC-0038;
  §Edge routing added 2026-08-07 per RFC-0006; visibility groups
  parameter added 2026-08-07 per RFC-0007; per-instance public
  hostnames added 2026-08-08 per RFC-0009; public-route throttling and
  the WebSocket forward-auth fix added 2026-08-08 per RFC-0010;
  app-network membership added 2026-08-12 per RFC-0016; per-instance
  hostnames extended to a canonical name plus aliases 2026-08-12 per
  RFC-0018; fleet status route added 2026-08-23 per RFC-0021)
- **Based on:** RFC-0001, RFC-0002, RFC-0003, RFC-0006, RFC-0007,
  RFC-0008, RFC-0009, RFC-0010, RFC-0016, RFC-0018, RFC-0027, RFC-0038,
  RFC-0061

## Purpose

The single HTTP(S) entry point of the platform. Every request to the
portal or any app passes through it; the default policy is **deny** —
a route is only reachable for an authenticated identity whose roles
permit it, unless the route is explicitly marked `public` in the app's
configuration (none by default). Apps can rely on authentication having
happened and never see credentials.

## Interface (sketch)

- **Route registration**: apps declare their routes, required roles, and
  any `public` exceptions in their manifest; the platform configures the
  gateway from that — apps never configure the gateway directly.
- **Identity propagation**: the gateway passes the verified identity and
  roles to apps via trusted headers or tokens (mechanism to be resolved
  with `oaap.core.identity`). **Anti-spoofing guarantee**: identity
  headers arriving from clients are stripped/overwritten on every
  route, including `public` ones — apps can trust their presence.
  Since RFC-0040 there are **five** of them (`oaap.core.identity` 2.3),
  and the guarantee is per header, not per pair: the strip list and the
  copy list MUST both be the complete set. A header the copy list omits
  is a header whose client-sent value nothing overwrites, which is the
  spoofing hole itself rather than a missing feature. An implementation
  MUST therefore derive every place that names these headers —
  forward-auth copy lists, the strip blocks of unauthenticated routes,
  and the access log's field filter — from **one** list.
  **One list is not enough on its own.** A route's gateway configuration
  is generated when the app is deployed and then kept, so a node that
  updates its platform keeps every site file written under the old list
  — the constant cannot reach the past. An implementation MUST therefore
  carry a changed list into the configuration already on disk as part of
  the update, and MUST NOT require the operator to redeploy each app to
  close the hole. Measured on `oaap-test` at 0.1.107: the platform
  update rewrote the node-wide configuration and left all thirteen app
  routes naming the previous two headers.
- **A login redirect carries a return target** (RFC-0040 §5): the
  refusal a forward-auth call produces names the path and query the
  caller asked for, so a login returns the visitor there rather than to
  `/`. The gateway needs no rule of its own for this — it passes the
  refusal through — but it MUST make the original request address
  available to the forward-auth endpoint, which is the only place it
  still exists (the auth call's own URI is the verify path).
  `oaap.core.identity` 2.3 holds the validation rule; a `Location`
  keeps its path and loses its query in the access log, so the target
  is not written there.
- **Visibility groups** (RFC-0007): an installed instance may carry an
  additional `visibility` restriction (`oaap.apps.runtime` 2.7,
  operator-set, never in the app manifest). When set, every non-public
  route's forward-auth call for that instance gains a `groups=`
  parameter alongside `roles=`, checked by `oaap.core.identity` 2.3/2.6
  — `server_admin` bypasses it unconditionally (RFC-0008). No new
  header is forwarded to apps; the App Deployment Contract is
  unaffected.
- **Login on every route** (RFC-0092, 0.2.23): an instance MAY carry
  the operator switch `login_required` (instance record, never the
  manifest). While it is set, every route of that instance — on every
  entry point — MUST ask identity, including a route the manifest
  declares `public`; such a route gets the forward-auth call of a
  non-public route with an empty role list (plus the instance's
  visibility groups) and no longer counts as public for the throttle.
  Role-gated routes, `/auth/*`, the `/platform/*` blocks and doors that
  carry their own credential are unchanged; no method is opened that
  was not open before. Enforced where the site is written, never by
  rewriting the stored routes.
- **Route semantics**: declared paths are prefix matches by whole
  path segments -- a route `/x` covers `/x` and everything below `/x/`,
  never `/xyz` (0.2.33, RFC-0148 F1: a bare text prefix let a public
  route `/public` open `/public-anything`, and a forge's door `/oaap`
  swallowed every owner whose name begins with `oaap`). A path declared
  with a trailing `/` covers what lies below it. The longest covering
  declared prefix wins; requests under no declared route are rejected
  at the gateway. The original `Host` header is preserved;
  `X-Forwarded-Proto`/`X-Forwarded-For` are set. Additional ports an
  app opens are never published.
- **Fleet status route** (RFC-0021): `GET /fleet/status` is carried
  like the deploy hook — no forward auth, client-sent identity headers
  stripped, authorization by a fleet key that the portal validates
  (`oaap.fleet.status` 0.1). Served on the platform apex of every
  published name; never on app instance sites.
- **`/platform/*` on every instance site** (RFC-0061 §3.0/§3.1, 0.2.16).
  Every entry point of an instance — LAN port, automatic name, own
  names, aliases; the one body they share — reserves, ahead of every app
  route:
  1. `/platform/feedback*`: forward auth like a non-public route of that
     instance (its route roles, visibility groups, tenant, instance),
     then proxied — path unchanged — to the `vorgaenge` instance of
     the **same tenant** (on the source's own channel if there is one,
     else production for a test source; a production source MUST NOT
     report into a test instance; never a rehearsal). On that proxy the gateway sets
     the **source headers** `X-OAAP-Source-Instance`, `-App`, `-Version`
     and `-Tenant` from the instance's record. With no such instance the
     route answers 404.
  2. `/platform/*`: public and static, as on the platform apex (the
     feedback script, the theme, the tenant logos), identity headers
     stripped.
  3. `/platform/cases/submit` (0.2.17, RFC-0061 §3.2): forward auth with
     no roles and the instance `oaap.cases.submit:<this instance>` — the
     only credential that passes is the key minted for this instance's
     machine principal (`oaap.apps.runtime` 2.24). Proxied with the
     same source headers to the same `vorgaenge` instance; 404 without
     one.
  4. `/platform/cases/node` (0.2.19, RFC-0069 stage 2), on a
     `vorgaenge` site **only**: forward auth with no roles and the
     instance `oaap.cases.node:<this instance>` — the key the platform
     minted for the node's principal `platform:<this instance>` in this
     tenant, and nothing else (`oaap.core.updates` 2.7.6). Proxied with
     the source headers naming this instance as the source, to the
     instance itself; 404 where it does not receive. An app's site
     never carries this block.

  The source headers MUST be stripped from **every** request of every
  instance site before any handler runs; otherwise a client could send
  them straight to the `vorgaenge` instance's own address and claim any
  source. The proxy target lives in another instance's record, so an
  implementation MUST rewrite the sites of a tenant when its `vorgaenge`
  instance is installed, removed or moved, and MUST carry the blocks
  into site files already on disk at update — the `/platform/*` lesson
  of 0.1.117, a third time. Measured before this version: on an instance
  site `/platform/feedback.js` reached the app's catch-all route and came
  back 404 from the app.
- **Topology** (RFC-0003): the gateway runs on the controller and also
  publishes apps that run on worker nodes; a worker whose controller is
  down is not reachable through the gateway.
- **App network membership** (RFC-0016): each app instance runs on its
  own network (`oaap.apps.runtime` 2.11); the gateway is the only core
  service that joins those networks, which is how it proxies to apps
  that are otherwise isolated from identity, portal and each other. The
  membership is re-established whenever the gateway is recreated (every
  platform update), or apps become unreachable (502).
- **TLS termination** and port configuration (see `oaap.core.host`).

## Edge routing (RFC-0006)

A node whose gateway owns the shared public entry point can forward
requests for **other platforms' hostnames** to the platform that owns
the name. Only the entry is shared; the platforms stay autonomous.

### Edge side

- **Routing table**: administrator-maintained entries
  `hostname → target address[:port]`. Each entry covers the hostname
  **and** its subtree two levels deep (`host`, `*.host`, `*.*.host`) —
  RFC-0005 level 3 gives every app instance a subdomain, so a platform
  owns a subtree, and a tenant's instance is `<instance>.<label>.<node>`
  (`oaap.core.tenant` 2.4), an exposure `<name>.t.<node>`. A wildcard
  covers exactly one label; with `*.host` alone a tenant's instance fell
  through to the edge's own sites (measured 2026-11-07: a name two levels
  below a routed host answered with the edge's own login). Nothing the
  platform names lies deeper, so the route does not reach further. An
  edge written before carries the second level on the next update.
  CLI: `oaap edge add <hostname> <target>` / `list` / `remove`.
- The edge terminates TLS and obtains/renews certificates for all
  routed names (it is the only node that can answer ACME challenges).
  HTTP requests for routed names are redirected to HTTPS at the edge;
  ACME challenges are excepted.
- **Subdomain certificates are obtained on demand.** The edge cannot
  know the backend's app instance names, and wildcard certificates
  require a DNS challenge the platform does not assume. Certificates
  for names below a routed hostname are therefore obtained at
  handshake time, gated by a platform approval endpoint.
- **The edge asks the node behind (0.2.38).** Lying below a configured
  edge route is necessary, not sufficient: before a certificate is
  fetched the edge asks the owning platform
  `GET http://<target>/edge/serves?domain=<name>`, answered with
  `{"serves": true|false}`.
  - The answering platform MUST derive it from the sites its gateway
    actually runs with (node, tenant places, portal names, instances,
    their sandbox origins, aliases, former names still served, a
    tenant's own domains) plus the exposures alive at that moment. It
    MUST answer only the edge configured with `--behind-edge`, judged by
    the connection's peer address (`403` otherwise), and `503` while it
    has no list -- never a "no" it does not know.
  - `false`: no certificate is fetched, and one that exists is neither
    loaded nor renewed (one already in the running gateway's memory
    serves until its restart).
  - **No answer** (not reached, `5xx`, or a platform too old to know the
    question): no NEW certificate. A name that already holds one keeps
    it, also through renewal -- a node that is away for a while must not
    lose its addresses' certificates.
  - Order of an update: the nodes behind first, the edge last.
  - The platform measures and shows on the node (`oaap status`, portal):
    new certificates within 168 h per configured host (warning from 40
    of the CA's 50), names that exist and got none in the last 24 h because of the quota,
    and a node behind that gives no answer.
  - Not solved: more than 50 REAL new names per registered domain and
    week. That needs a wildcard certificate and with it a DNS challenge.
- Forwarding preserves the original `Host` header unchanged and sets
  `X-Forwarded-Proto`/`X-Forwarded-For` (contract guarantee 2 holds
  through the chain).
- A routed hostname MUST NOT equal the edge's own external hostname.
  Names not in the table are never forwarded.
- The edge does not log request bodies (RFC-0006 trust section).

### Backend side (behind-edge mode)

A platform served through an edge is switched into behind-edge mode:
`oaap external set <hostname> --behind-edge <edge-address>`.

In this mode the gateway, for the external hostname and its subtree:

1. serves the full external site over **plain HTTP** (the edge already
   terminated TLS) and suppresses the usual HTTP→HTTPS redirect —
   otherwise the chain loops;
2. does not attempt ACME for these names (it cannot succeed — the
   ports live at the edge);
3. accepts requests for these hostnames **only from the configured
   edge address**; any other client gets `403` (this is also what makes
   trusting `X-Forwarded-*` acceptable: they can only come from the
   edge). Local entry points (LAN address, app listener ports) are
   unaffected;
4. keeps every RFC-0002 guarantee: identity headers are stripped and
   re-set by this gateway regardless of what the edge forwarded;
5. **believes the edge's `X-Forwarded-Proto`/`-For`** and nobody
   else's: the edge's address — exactly that one, never a range — is
   the gateway's only trusted proxy, so an app sees the scheme and the
   client the visitor used. Without it every app behind an edge believed
   it was served over plain http (measured 2026-11-07: the MCP gateway
   announced an `http://` resource to clients that reached it over
   https, which a client checking the resource refuses). Rule 3 made
   the trust *acceptable*; this rule makes it *real*.

`oaap external show` reports the mode. Switching back to direct mode
(`oaap external set <hostname>` without the flag) restores TLS sites
and the redirect.

### Displays (0.2.39, RFC-0159 §14)

- **`X-OAAP-Terminal`** is the eighth identity header (`oaap.core.identity` 2.19): copied on every forward_auth, stripped on
  every route without one, filtered from the access log. The list stands in three places, the generator, the fixed
  `Caddyfile` and the connector's service; a test compares them. Existing sites are rewritten by the update.
- **`X-OAAP-Site-Display: <instance> <path> <choose>`** is set inside the `/auth/*` block of an instance whose record
  has a `display` (`oaap.apps.runtime` 2.32.10), and nowhere else. It is stripped wherever `X-OAAP-Site-Tenant` is, and on the
  portal's address. Never for a rehearsal.

### Unavailability page (reserved)

When a routed backend does not answer, the edge serves a configurable
page; the same mechanism will serve deliberately-offline routes
(maintenance, incident response). Templates range from plain text to
an OAAP-branded page to custom content. Details are deferred to the
full specification; RFC-0006 resolved question 3 records the decision.

## Per-instance public hostnames (RFC-0009, extended by RFC-0018)

Besides the automatic `<instance>.<external hostname>` subdomains
above, an app instance MAY register public hostnames **of its own** —
names that do not derive from the node's name and therefore survive the
app moving to another node. Since RFC-0018 that is **one canonical name
plus zero or more aliases**: the canonical name is the one the platform
reports and that is meant to be embedded in shipped clients; aliases are
additional names, fully reachable, under the same protection. The
gateway serves **one site per name** — canonical and each alias alike:

1. built from the **same** route/role/group block as every other entry
   point of that instance — default deny, reserved `/auth/*`,
   anti-spoofing and visibility groups apply unchanged. An own name (or
   an alias) grants an app nothing extra; a name is a front door, not a
   permission;
2. in **direct** mode: a TLS site with ACME plus an explicit
   HTTP→HTTPS redirect, per name;
3. in **behind-edge** mode: plain HTTP, no ACME, no redirect, and only
   from the edge address — points 1–4 of the backend-side rules above
   apply verbatim, for the same reasons; the edge needs one route per
   name;
4. **additive** — the automatic node subdomain keeps working, so
   clients can migrate gradually;
5. **collision-refusing**: a name is rejected if it is or lies under
   the node's own external hostname, if an edge route on this node
   covers it, or if any instance already holds it **as a canonical name
   or an alias**; symmetrically, an edge route that would capture a
   local instance's hostname is rejected. The gateway never silently
   resolves such a conflict. An alias may be registered only once the
   instance has a canonical name; removing the canonical name while
   aliases remain is refused.

DNS and port forwarding for **every** name are the operator's
responsibility (RFC-0006's division of labour, unchanged); on a restore
all names travel with the app and each must be repointed by hand.

## Public-route throttling (RFC-0010)

A `public` route receives no authentication — that is its definition.
The gateway therefore applies the one control it still can: a limit on
**requests per client address per instance**, checked before the app is
reached.

- On by default (reference default: 300 requests per 60 s), adjustable
  per instance and switchable off by `server_admin`.
- **One budget per route** (since 0.2.15, RFC-0010 amendment): the
  bucket is (instance, route, client address), where the route is the
  declared path prefix the gateway matched — `/vote/app.js` counts
  under `/vote`, and what only the catch-all matches counts under `/`.
  The instance's limit applies to each public route on its own, so
  one route's volume cannot starve another's.
- **Per-route override** by `server_admin`: another value, or off (with
  a warning). It names a route the manifest declares `public`; an
  override whose route no longer exists has no effect and is reported.
  Overrides survive a redeploy. The manifest has **no** field for it —
  an app cannot raise its own brake.
- Each route's budget is shared by every entry point the instance has
  (LAN listener, node subdomain, canonical name and every alias) — a
  limit that can be bypassed by changing entry point is not a limit.
- The **gateway determines the client address**: the TCP peer in direct
  mode, the address vouched for by the edge in behind-edge mode. A
  client-supplied `X-Forwarded-For` is never used, and the edge
  overwrites that header with the peer it sees, so the chain cannot be
  seeded by the client.
- **One count per bucket** (0.2.28, RFC-0140 F1): every worker of the
  service that answers the check shares the buckets (the reference keeps
  them in one SQLite file in identity's `/dev/shm`). Before, each gunicorn
  worker counted on its own, and the effective ceiling was the limit
  times the worker count -- measured on oaap-test: the first `429` of a
  300-per-minute route came at request 594. Should the shared count fail,
  a worker falls back to counting on its own for that request rather than
  failing it; a restart still forgets the counts.
- Checked **once per request**, so streaming responses and WebSocket
  connections pay it at setup only (guarantee 7 unaffected).
- Exceeding it yields `429` with `Retry-After`; the app is not reached.
- It is a **volume brake, not authentication**: per-address limits do
  not stop a distributed key-guessing attack, and the count is
  approximate (see RFC-0010 for the full list of what it does not
  promise). Apps on public routes remain responsible for their own
  credential lockout.

**Forward-auth and protocol upgrades.** The authentication subrequest
is a plain `GET`; the original request's hop-by-hop headers
(`Connection`, `Upgrade`) MUST NOT be forwarded to it. Passing them on
makes a WSGI auth service answer `400`, which forward-auth returns to
the client — breaking every WebSocket handshake before the app is
reached. This applies to every forward-auth call: platform apex, app
routes and the throttle check alike.

## Secret files are refused (0.2.22, RFC-0084)

Every instance site -- through the one body all entry points share --
refuses a request for a well-known secret path **before the app is
reached**, whether the file exists or not: `.env*`, `.git/` `.svn/` `.hg/`,
private keys and `*.pem`/`*.key`, `.aws/` `.npmrc` `.htpasswd` and other
credential files, `vercel.json` `serverless.*` `docker-compose*.yml` and CI
files, `wp-config.php*` and PHP backups, `*.sql` `*.sqlite` `*.db` `*.bak`
dumps -- at the end of the path, under any prefix, case-insensitively.
`/config.json` and `/.well-known/` are deliberately not on the list.

- Implemented as `rewrite` of the matching path to a reserved path whose
  one handler asks identity: Caddy runs `rewrite` before every `handle`, so
  no app route, however sorted, sees the request.
- Identity answers `404 Not found` (`no-store`) -- nothing tells a scanner
  whether the file exists -- and counts per instance and hour in the brake's
  format (distinct clients as keyed hashes, at most 50; minutes; never an
  address).
- The `server_admin` may allow one category for one instance, with a reason
  in the tenant's log: `oaap guard allow <instance> <category> --reason`.
- The node also asks every running instance directly once a day for such
  files (`oaap guard scan`); a file that answers with its content is the
  critical notification `exposure.found` (`oaap.core.notifications`). Each
  request has one time in all, however slowly the app answers, and an
  instance 60 seconds; what was not checked by then is said. The scan runs
  after the outbox, so no app holds back a message.
- Sites written before 0.2.22 are rewritten once by the update
  (`migrate-guard`).

## A refusal must be readable across origins (RFC-0038 follow-up)

A page on another origin calls an app on this node and the gateway
refuses it — no session, no or a wrong API key, too many requests. Until
0.2.7 that refusal carried no CORS header, so the browser did not report
"not authenticated": it reported a **CORS error**, and the status the
caller actually received was invisible to the script and to the person
debugging it. (Found the hard way on 2026-09-15: hours spent on a CORS
question whose answer — *this one call carries no key* — was in the
gateway's access log the whole time.)

Therefore, when a refusal is produced for a request carrying an `Origin`
that is **not** the origin of the site itself:

- The refusal MUST carry `Access-Control-Allow-Origin` reflecting that
  origin, `Vary: Origin` **added** to whatever the response already
  varies on, and `Access-Control-Expose-Headers: WWW-Authenticate`.
- It MUST NOT carry `Access-Control-Allow-Credentials`. A cookie-bearing
  cross-origin call therefore still cannot read the refusal, so no
  foreign page can use one to probe whether its visitor has a session on
  this node. The case this serves is the one that is meant to work: an
  API key in `Authorization` (RFC-0027), which is not a credential in the
  CORS sense.
- A refusal that would be a **redirect to the login form** MUST instead
  be answered `401` with `WWW-Authenticate` and a message naming the way
  in, **unless the request is a browser navigation** (fetch metadata:
  `Sec-Fetch-Mode: navigate` or `Sec-Fetch-Dest: document`), where the
  login form is the right answer and the redirect stands. A 303 to an
  HTML page is useless to `fetch()`: the browser follows it, the login
  page answers `200` without CORS headers, and the script reports a CORS
  error on a URL it never called.
- A same-origin refusal is unchanged — no CORS header, and the login
  redirect stays.
- Every other status keeps its meaning: only a **redirect** is
  reinterpreted, never a `403`, a `429` or anything else.

This belongs to the **one** place that produces gateway refusals
(`oaap.core.identity`'s forward-auth endpoints — the role/tenant check
and the throttle check are the only forward-auth calls a generated site
makes). A rule written per site would be a rule forgotten at one site.

**Known remaining gap:** a `404` the gateway itself answers for a path an
instance declares no route for carries no CORS header either. It is the
same class of problem and deliberately not fixed here — it needs headers
on the gateway side rather than in identity.

## One request, one upstream connection (0.2.35)

The gateway MUST open a new connection to an app for every request and
MUST NOT hand a connection to a further request. An app therefore needs
no support for persistent connections, whatever HTTP server it brings.

- Applies to every path from the gateway to an app: app routes on every
  entry point, the platform's doors into an app, calls between apps,
  guest stacks, the health and event listener, edge forwarding.
- A WebSocket or SSE stream holds its connection for as long as it is
  open; nothing changes for it.
- Exempt: an `https://` target outside the node (destinations).
- An implementation MUST enforce the rule in one place, so that a route
  added later has it. The reference completes every generated site file
  and checks all of them again before each reload.
- A node updated from an earlier version rewrites its sites once.

## Targets by their full name (0.2.40)

The gateway is a member of every instance's network, and the container
runtime asks a short name in ALL networks of the asking container.
Measured 2026-12-24: a container with the alias `oaap-app-<other>` in one
instance's network received every request meant for that other app while
both were running; one with the alias `identity` answered the login check
whenever the real service was away, and so let everybody in.

- The gateway MUST address every service and app of this node by a name
  that is looked up in that target's own network only. The reference
  writes `<container>.<network>`, for the platform's own services
  `<service>.oaap_default`.
- Another service that is a member of several instance networks MUST do
  the same (the connect service, the broker).
- An alias that spells out such a full name still wins over it. The
  gateway MUST NOT be a member of a network where a container carries the
  full name of a container in another network. A manifest cannot declare
  one (`oaap.apps.runtime`, reserved service names); a guest stack can, so
  it is checked before joining and at every sweep (`oaap.apps.stacks` §5).
- While the real service is away the answer is an error, never another
  container's.
- A node updated from an earlier version rewrites its sites once.

**Deutsche Zusammenfassung:** Das Gateway hängt in den Netzen aller Apps.
Ein kurzer Name wird in allen diesen Netzen gesucht, deshalb konnte sich
eine App als eine andere oder als der Anmeldedienst ausgeben. Jetzt nennt
das Gateway immer Container und Netz. Fehlt der echte Dienst, kommt ein
Fehler, nie die Antwort eines Fremden.

## Memory follows the configuration (0.2.40)

A gateway holds its whole configuration in memory, twice during a reload.
Measured 2026-12-24 on a node with 82 instances: 8 MB of configuration,
750 to 835 MB resident, 1.07 GB at the peak.

- The reference runs the collector at 30 % growth instead of Go's 100 %
  (`GOGC`; a node may override it with `OAAP_GATEWAY_GOGC` in `.env`).
- It MUST be a share, not a fixed limit: with 300 MiB the live
  configuration sat just below the limit and the collector used two cores
  without a pause.
- An update that replaces the gateway container connects it to the app
  networks first. Until then every app is unreachable (24 s measured).

**Deutsche Zusammenfassung:** Das Gateway räumt seinen Speicher früher
auf, als Anteil am echten Bedarf. Eine feste Grenze wäre falsch: Liegt der
Bedarf knapp darunter, räumt es ohne Pause. Legt ein Update das Gateway neu
an, kommt es sofort zurück in die Netze der Apps.

## The login cookie ends at the gateway (0.2.36)

The gateway MUST remove the platform's login cookie (`oaap_session`) from
every request it passes to an app. An app learns who is calling from the
identity headers. The cookie would let it act as that person at the portal
and at every other app of the node, so it is not an app's to have.

- Removes exactly this one cookie. An app's own cookies pass unchanged, and
  the remaining `Cookie` header stays well-formed.
- Applies to every path from the gateway to an app, public routes and
  WebSocket handshakes included, enforced in the same one place as the rule
  above.
- Kept towards the parts of the platform that read it: identity, portal and
  the connector, which checks the visitor of an exposure and removes the
  cookie itself before a request leaves for the exposed target.
- Kept by edge forwarding (RFC-0006): the login behind an edge is the inner
  node's own, and the inner node's gateway removes it towards its apps.
- An app that read the cookie was relying on something never promised.
  RFC-0027 §3.8 noted that apps receive it; since this version they do not.

## Hop-by-hop headers of the caller (0.2.42)

`Connection` names headers that a proxy removes before it passes a request
on (RFC 9110 §7.6.1). A gateway that obeys this after it wrote the identity
headers lets a caller remove them again. Therefore:

- Every site that proxies, the default site and an edge's sites included,
  replaces the caller's `Connection` before any other rule: `Upgrade` when
  the caller's value names it, otherwise the header is removed.
- A header the gateway vouches for reaches the target whatever the caller sent.
- A WebSocket handshake passes as before.
- Existing sites learn it with the update.

## Open streams survive a configuration change (0.2.8, sharpened in 0.2.11)

Every deployment of **any** app reloads the gateway configuration. A
WebSocket or SSE stream opened under the previous configuration MUST NOT
be closed by that reload. (Measured before the rule, on oaap-test with
Caddy 2.11.4: a held stream died in the same second as the reload, so a
deployment of one app cut the open connections of every other app on the
node.)

- Applies to every path from the gateway to an app: app routes on every
  entry point, edge forwarding (RFC-0006) and the broker's WebSocket
  listener (RFC-0032).
- The reference keeps such a stream for up to **12 hours** after the
  reload that retired its configuration (`stream_close_delay`). A stream
  is not guaranteed to live forever.
- Not covered, by design: a stream to an app that is **itself**
  redeployed or restarted ends with its container. The nightly backup
  also stops containers briefly (RFC-0029). Clients therefore MUST still
  reconnect; the guarantee is that a **neighbour's** deployment is not
  one of the reasons.
- A node updated from an earlier version rewrites its generated sites
  once, during the update.
- **A platform update is a configuration change, not an exception**
  (0.2.11). The rule above says *reload*, and an implementation may
  read that as leaving it free to **restart** the gateway process when
  the platform's own configuration changes. It is not: what the
  operator was promised is that open connections survive, and the
  mechanism that delivers it — holding a stream on the retired
  configuration — exists only across a reload. A restart walks past it
  and cuts every connection on the node. An implementation MUST
  therefore apply a changed gateway configuration by reloading, on the
  update path as on the deployment path.
- **If the reload is refused, the implementation MUST NOT continue
  quietly.** A refused reload leaves the gateway serving the previous
  configuration while the files on disk describe another — a node
  routing by yesterday's rules, which is worse than a cut stream
  because nothing says so. It MUST either make the new configuration
  take effect by other means, restart included, or fail loudly; and
  where it falls back to a restart it MUST say that connections were
  cut.
- Not obtainable, and not required: when the gateway's own image or
  container definition changes, the container is replaced and its
  connections end with it. The guarantee covers configuration changes.

Found the hard way, 2026-09-22: the reference had honoured this on all
thirty deployment paths and on none of the update path, so from 0.1.102
to 0.1.108 every platform update that touched the shipped configuration
— most of them — cut every open connection on the node, on a promise
the specification had already made.

## The permanent access log (0.2.8)

The gateway writes an access log for every **published** name (platform
apex, automatic instance names, an instance's own names and aliases, and
edge routes). The LAN entry points write none. The same field rules as
for the time-boxed diagnosis log (next section) apply to it, from **one**
definition shared by both:

- MUST NOT be written: the request's **query string**, the **value** of
  `Authorization`, `Proxy-Authorization` and `Cookie`, any `Set-Cookie`,
  the `X-OAAP-*` identity headers, the query string of a `Location`, and
  bodies.
- **One exception (0.2.31, RFC-0144 §17):** of the query string, exactly
  one `utm_campaign=<key>` is kept when the key consists of lower-case
  letters, digits and hyphens and starts with a letter or digit -- the
  form the tenant's short-link service gives a campaign key. Every other
  parameter, and a `utm_campaign` of any other form, is dropped as
  before. A campaign key is no secret and names no person; the page
  statistics need it to count a campaign's arrivals. The same rule holds
  for the diagnosis log, from the same definition.
- The **presence** of `Authorization` and `Cookie` is kept as a fixed
  placeholder.
- The **path** is written in full. A secret an app puts into the path
  therefore lands in this log. Apps are told to carry device or share
  keys in the URL **fragment** (`#…`), which a browser never sends to a
  server, and to exchange it for something short-lived after loading.
  The log belongs to the node operator and is not part of the backup.

(Until 0.2.7 this log kept full URIs. The operator of bdt-hub was told
on 2026-08-08 that this would be examined; it was fixed only when the
second app with keys in its links asked the same question.)

## A time-boxed per-instance access log (RFC-0038 D3)

An instance's gateway sites MAY be asked to write an access log of their
own — **only** while a diagnosis window is open for that instance
(`oaap.core.portal` 2.4). This specification does **not** introduce
permanent per-instance logging.

- Opening adds the log to **every** entry point of that instance (LAN
  listener, automatic name, canonical name and every alias) and reloads
  the gateway gracefully; closing or expiry removes it, reloads again and
  **deletes** the file and any rolled predecessors. An entry point left
  out would be a blind spot exactly where somebody is looking for one.
- Collection begins when the window opens. The portal says so, because
  the first question otherwise is why the list is empty.
- The file MUST be bounded in size, so an hour of a hammered route
  cannot turn a diagnosis into a disk problem.
- **These fields MUST NOT be written:** the request's **query string**,
  the **value** of `Authorization` or `Proxy-Authorization`, the value of
  `Cookie`, any `Set-Cookie`, the `X-OAAP-*` identity headers, the query
  string of a `Location`, and bodies. This is a MUST of this
  specification, not a property inherited from whatever the reference's
  log implementation happens to default to.
- The **presence** of `Authorization` or `Cookie` MUST be preserved
  (a fixed placeholder in place of the value). It is the one fact that
  tells *the caller sent no key* apart from *the key was wrong* — which
  is precisely the question this feature exists to answer — and a plain
  deletion would throw it away.
- A `Location` keeps its path, because it is what distinguishes "sent to
  the login form" from every other redirect.

## Destination listener (`oaap.net.destinations` 0.1, 0.2.12)

The gateway carries one more internal listener: the path apps call to
reach a destination they are bound to (`oaap.net.destinations` 2.3).

- **Not published on the host.** Only containers reach it, over the
  networks the gateway shares with them.
- **The caller is the network the connection comes from**, matched by
  the source address against the instance network's ranges
  (`remote_ip`, never a header: a header is the client's word). The
  mapping is rewritten whenever an instance network is created or
  removed, because the container runtime hands a freed range to the
  next network.
- Per binding it strips identity and forwarding headers, sets the
  destination's authentication (replacing whatever the app sent), sets
  the target's own `Host`, and forwards with the path after
  `/destinations/<need>` appended to the target's base path.
- **Order is written, not sorted.** In the reference the steps sit in a
  Caddy `route` block. Inside a plain `handle`, Caddy orders directives
  by its own table and runs `rewrite` before `uri strip_prefix` —
  measured on `oaap-test` 2026-09-25, the target received
  `/base/destinations/echo/orders/42`.
- A destination whose secret is missing (after a restore) answers 503
  with a sentence; it is never called without its credential.
- Everything unbound answers 403 with a sentence; a rehearsal's network
  gets its own sentence.

The internal **health** listener (runtime 2.11) follows the same rule
since 0.2.12: it answers callers from the platform network only.

The internal **care** listener (0.2.20, `oaap.core.updates` 2.7.7,
RFC-0069 stage 3) is the third never-published port. It serves one
path, `/platform/care.json`, and answers **every** container network
the gateway joins — the node's reboot plan (when, how urgent, held,
state; never which kernel or why) is every instance's business. The
document is a file next to the site files, written by the node's
minute job and served without caching; 404 before the first
measurement. `/platform/care.json` MUST NOT be served on any published
site — the public `/platform/*` static block never carries it.

**Since 0.2.13 (`oaap.net.connector` 0.1):**

- A binding to a `via` destination runs the same steps and forwards to
  the connector service at `/via/<tunnel>/<offer>`, adding three
  headers of its own — the gateway's key for that service, the calling
  instance, the destination with its tenant. They are set, never passed
  through: whatever the app sent under those names is overwritten.
- **`/connect/tunnel` is a public route** on the `:80` site and on every
  generated site for a registered name: no session, identity headers
  stripped, like the deploy hook. Exactly this path — the connector
  service's `/via` is not reachable from outside. The route survives a
  reload (`stream_close_delay`), because a tunnel is a held stream. The
  generated sites are carried forward by an update step, not only by
  the next change to them (the `/platform/*` lesson of 0.1.117).

**Since 0.2.14 (`oaap.net.connector` 0.2, exposures):**

- **The exposure zone.** On a node with an external hostname the gateway
  serves `*.t.<external host>` — one site for every name in it, in the
  node's direct mode with **on-demand TLS** approved per name (the
  approval endpoint says yes to exactly a live exposure's name, nothing
  else under the zone), behind an edge as plain `http` with the edge
  guard. It carries `/auth/*` to identity like every generated site; every
  other path is handed to the connector service, which decides who may
  pass (`forward_auth` to the service, not to identity, because the
  tenant differs per exposure) and then carries the call into the tunnel.
  The gateway adds the service's own key and the requested host, set,
  never passed on. The stream survives a reload like a tunnel does.
- **`/connect/client` is a public route**, exact, on the `:80` site and on
  every generated site for a registered name: the laptop client of
  `oaap.net.connector` 2.8.5 is downloaded from the node it talks to. It
  is a static file with no secret.
- The site holds the service's key and is therefore written like the
  destination listener: 0600, its own file, regenerated with the other
  generated sites and carried forward by an update step.

## Plain TCP listeners (0.2.18, 0.2.24)

The gateway's public listeners MUST NOT negotiate **Multipath TCP**
unless an operator asks for it on purpose. Nobody decided that they
should: the reference gateway is written in Go, and since Go 1.24 every
listener accepts MPTCP by default — so on 2026-11-05 every OAAP gateway
was an MPTCP listener, and an MPTCP listener was exactly the path of a
remote kernel fault (CVE-2026-98432). A door that opened by a language
default is the kind of surface this spec exists to name.

- The switch is set **when the gateway's container starts**, in the
  gateway's own network namespace (`net.mptcp.enabled=0`; the reference
  sets it in the compose definition of the service). Setting it on a
  *running* gateway does nothing: a listener keeps what it was created
  with (measured on oaap-test, 2026-11-05 — the sysctl flipped and the
  listener kept negotiating). A gateway that already runs therefore
  needs one recreate, which `oaap update` does on the version that
  introduces this.
- A kernel **without** MPTCP (WSL2 under Docker Desktop, found
  2026-11-23, I-68) has no such switch, and the container runtime
  refuses to start a container that asks for it -- the gateway would
  never come up. There is nothing to switch off on such a kernel, so the
  gateway starts without the switch (0.2.24). The node decides at
  install and at every update from the kernel itself (the reference
  looks for `/proc/sys/net/mptcp/enabled`); on a kernel that has MPTCP
  the definition stays exactly as above.
- The node **measures** it rather than trusting the definition:
  `gateway_mptcp` in the care state (`oaap.core.updates` 2.6, fleet
  document `host`), read from the gateway's namespace. A node whose
  gateway negotiates MPTCP is told so with the recommendation.
- Clients that offer MPTCP fall back to TCP without noticing; no
  function of the platform depends on it.

## Gates on the tenant's place (0.2.25, RFC-0135 stage 1)

A tenant with at least one gate gets one block `/gate/*` on every site of
its place -- `<label>.<node>`, its own domain (RFC-0115), and the apex for the
default tenant. Nothing else of the place changes.

- **First, strip**: the gate headers (`X-OAAP-Gate-Tenant`, `-Target`,
  `-Access`, `-Label`, `-Name`, `-Process`, `-Fields`) and the identity
  headers, whatever a client sent. The gate headers are also stripped at site
  level on **every instance site**, so the target can believe them.
- **Body limit**: 64 KB (`413` above).
- **Delivery and reading** (`POST /gate/<name>`, `GET|HEAD /gate/<name>/<ref>`),
  only when the gate's process has a target: forward_auth to
  `/verify?gate=<tenant>/<name>` (copying the identity headers and
  `X-OAAP-Gate-Access`/`-Label`), then the path becomes
  `/platform/cases/gate[/<ref>]` and goes to the target -- the tenant's
  `vorgaenge` instance the process names, else its production one, never a
  rehearsal, never another tenant's. The gateway adds `X-OAAP-Gate-Name`,
  `-Tenant`, `-Process` and `-Fields` (base64url of compact JSON, written
  from the gate's record) and the source headers with `gate:<name>` as the
  instance and `gate` as the app; the `Authorization` header (the key) does
  not travel on.
- **Ping and templates** (`GET|HEAD /gate/<name>`, `/gate/<name>/template`),
  and everything else under `/gate/`: to identity's gate door with the tenant
  and the target key in headers. An unknown gate goes there too and gets the
  answer of a wrong key.
- The block is rewritten with the place sites whenever a gate, a process or
  the instances change.

## Search engines and the channel (0.2.26, I-81 idea 1)

Whether a site belongs in a search engine is not the app's call -- the
platform knows which instance is a test and which is live, and a switch in
every app (the website starter's `WEB_NOINDEX`) is the thing somebody
forgets on the day a site goes live.

- **Every site of an instance on the test channel, and of a rehearsal**
  (RFC-0030), carries `X-Robots-Tag: noindex, nofollow` on every answer:
  the app's pages, a login redirect, a 404, `/platform/*`. Written at site
  level in the one body every entry point shares (LAN port, automatic
  name, the instance's own names and aliases), and **deferred**, so it is
  set when the response is written and replaces whatever the app said.
- **A production instance never** carries it from the gateway, also when
  its record names no channel. Whether a live site wants to be indexed is
  then the app's content (its own header, `<meta name="robots">`,
  `robots.txt`).
- Read from the instance record, like the rehearsal: an instance that
  changes channel (a reinstall with `--channel`) gets the rule with the
  site that is written then. No setting, nothing to carry over on
  promotion.
- The address an app publishes (canonical link, `og:url`, a sitemap)
  comes from `OAAP_INSTANCE_NAMES` (`oaap.apps.runtime` 2.8.1), the first
  entry -- the test address in the test instance, the customer's domain
  once it is the canonical name of the live one.

## AI fetchers (0.2.27)

Whether a site feeds AI models is the operator's decision about the
instance, not something every app has to build. One switch on the
instance record, `ai_fetchers: {block, since, by, reason}`:

| Level | Shut out |
|---|---|
| `allow` (default, no field) | nothing -- the gateway does not touch `/robots.txt`; the app's own, if any, goes out unchanged |
| `training` | crawlers that collect for a model: GPTBot, ClaudeBot, anthropic-ai, CCBot, Bytespider, Amazonbot, meta-externalagent, Google-Extended, cohere-ai, Applebot-Extended |
| `all` | additionally fetchers for search answers and for a person asking a chat right now: OAI-SearchBot, ChatGPT-User, Claude-SearchBot, Claude-User, PerplexityBot, Perplexity-User, MistralAI-User |

- **Two levers**, because a robots.txt is a request a fetcher may ignore:
  - the gateway answers **`/robots.txt`** itself (`text/plain`, cached an
    hour): one group naming the shut-out tokens with `Disallow: /`, then
    `User-agent: *` / `Allow: /`. While the switch is on this replaces an
    app's own robots.txt.
  - every **other** request whose User-Agent contains a shut-out fetcher's
    name (case-insensitive) gets **403** with a short sentence -- the app,
    `/platform/*` and `/auth/*` included. Written at site level in the
    body every entry point shares, as a rewrite to a reserved path ahead of
    the secret-file guard, like the guard itself.
- **`/robots.txt` is never refused**: a 4xx there reads as "everything
  allowed" (RFC 9309 2.3.1.3).
- **Search engines are never touched** (Googlebot, Bingbot, Applebot, …).
  `Google-Extended` and `Applebot-Extended` are robots.txt tokens their
  crawlers read; no request carries them, so they appear only in the file.
- A fetcher is what its User-Agent says. One that lies is not caught --
  the switch is the operator's statement plus a barrier for the honest and
  the careless, not a defence.
- **One table** (`site_stats`): the 403, the robots.txt, the portal's list
  and the page statistics read the same names, so they cannot disagree.
  The page statistics count a 403 to a named fetcher as *abgewiesen*
  (`oaap.core.portal` 2.24).
- The switch is the operator's: an app update keeps it (like
  `login_required`), it is independent of the channel (a test instance
  carries `noindex` anyway), and every change goes into the tenant's log
  (`instance.ai-fetchers`). Set by `oaap app ai-fetchers <instance>
  allow|training|all [--reason]` or the portal (spool action
  `ai-fetchers`, judged by the host like `login-required`).

## Base hardening (0.2.28–0.2.30, RFC-0140 stages 1 to 3)

What every tenant's site should have and none should have to think of is
written once, into the body every entry point of an instance shares (LAN
listener, automatic name, canonical name, aliases).

- **Compression.** `encode zstd gzip` at site level. An answer that already
  carries `Content-Encoding` (an app that compresses itself) is left alone;
  images, video and answers under 512 bytes are not compressed (Caddy's
  defaults). Streams keep coming in pieces: the encoder is flushed with
  every flush of the upstream (measured in RFC-0140 stage 0: server-sent
  events one second apart arrived one second apart). A protocol upgrade
  (WebSocket) is not touched. Measured gain on a public site of oaap-test:
  5.4 MB → 1.6 MB for a first visit.
- **An `ETag` may come back as it went out** (0.2.37). A compressed answer
  is another representation, so the encoder marks its strong `ETag`:
  `"111"` leaves as `"111-zstd"` or `"111-gzip"`. The app never learns of
  the mark; therefore the gateway takes it off again on the way in. For
  `If-None-Match` Caddy does that itself. For `If-Match` it does not, and
  a client that wrote back exactly what it had read got `412` (measured
  2026-12-23, found by BDT with the app `personas`). Every site that
  compresses now removes `-gzip` and `-zstd` at the end of each tag in
  `If-Match`, also in a list; `*` and every other tag pass unchanged. A
  site with compression off changes nothing. Consequence for an app: its
  own `ETag`s must not end in `-gzip` or `-zstd` where only that ending
  tells two states apart. A tag inside a request body (a batch) is the
  app's to read.
- **Switch** on the instance record, `hardening: {compress: false, since,
  by}` -- present only while compression is off; an app update keeps it;
  every change goes into the tenant's log (`instance.hardening`). Set by
  `oaap app hardening <instance> --compress on|off` (`server_admin`);
  without an option it shows the state.
- **Methods no app needs.** `TRACE`, `TRACK` and `CONNECT` are refused
  with `405` on every instance site, always, as a rewrite to a reserved
  path ahead of every other rewrite (AI fetchers, secret files) and every
  handle block. Before, the answer depended on the app (a 500 from one,
  a 502 for `CONNECT` from the gateway itself). There is deliberately no
  list of *allowed* methods: WebDAV apps need `PROPFIND`, `MKCOL` and
  others.
- **Existing sites** learn both at the update (`migrate-hardening`,
  idempotent, silent when nothing is to do); a switched-off compression
  is never switched back on by it.
- **Base headers** (0.2.29, stage 2), each with Caddy's `?` -- written
  only when the app's answer has no such header, so an app that knows
  better keeps its value (measured: Keycloak keeps its
  `includeSubDomains` and `no-referrer`):
  - `Strict-Transport-Security: max-age=31536000` -- without
    `includeSubDomains`/`preload`, the tenant decides about its other
    names. Only on an answer the browser got over https: the site speaks
    TLS itself (direct mode), or the request carries
    `X-Forwarded-Proto: https`, which behind an edge only the edge can set
    (`trusted_proxies`). A LAN `http://` port sends none; a forged
    `X-Forwarded-Proto` there buys nothing, a browser ignores HSTS on
    plain http (RFC 6797 §8.1).
  - `X-Content-Type-Options: nosniff` and
    `Referrer-Policy: strict-origin-when-cross-origin` on every answer.
  - Deliberately not: `Content-Security-Policy`, `X-Frame-Options` /
    `frame-ancestors`, `Permissions-Policy` -- a wrong default breaks an
    app without anybody seeing why (RFC-0140 §3, D4).
  - Switch `hardening.headers` like `compress`: `oaap app hardening
    <instance> --headers on|off` (`server_admin`), one switch per call,
    stored only while off, kept by an update, logged as
    `instance.hardening`. The update's `migrate-hardening` writes the
    headers into existing sites and never back into a switched-off one.
- **An alias that redirects** (0.2.30, stage 3). The instance record's
  `alias_mode` is `"serve"` (RFC-0018: every alias a front door) or
  `"redirect"`: then each alias site holds nothing but
  `redir https://<canonical>{uri} permanent` -- its own site and
  certificate, the edge guard behind an edge, the access log (the site
  statistics see a 301 and count no page view), and in direct mode the
  `http://` form goes to the canonical https name in one hop. The
  canonical site is unchanged byte for byte; the automatic node names
  keep serving; `OAAP_INSTANCE_NAMES` still lists the aliases.
  - Absent means `serve`, so no existing site changes on an update (D3).
    An instance that gets its **first** alias from this version on is
    stored as `redirect`; an instance that already serves aliases keeps
    serving when it gets another. An explicit `serve` is stored and
    survives removing and re-adding aliases. (The RFC's working name
    `aliases: serve|redirect` collides with the alias list on the record,
    hence `alias_mode`.)
  - `oaap app address aliases <instance> serve|redirect`, and in the
    portal the button in the „Aliasse“ card (the instance admin who may
    add aliases, D6); one door `alias_mode_set`, logged as
    `instance.aliases`, kept by an update like the aliases themselves.

## An app's API prefixes ask for a key (0.2.32, RFC-0147 §11 F8)

On an instance whose record names `apis` prefixes (`oaap.apps.runtime` 2.51),
the forward-auth call of the route that serves a prefix carries
`&apis=<prefix>[,<prefix>]` -- written from the record, on the external sites
and on the instance's LAN site. Identity answers a request **without any
credential** under such a prefix with `401` and `WWW-Authenticate: Bearer`
and a sentence naming the subscription key, never with the redirect to the
login form, unless the request is a browser navigation (fetch metadata, as in
"A refusal must be readable across origins"). Everything else -- other paths
of the app, a navigation, a request with a session or a key -- is unchanged.

**The portal's own APIs (0.2.34, RFC-0089 §12.2).** The portal's default
route -- on the base site and on every site that serves the portal -- carries
`?apis=/api/v1/tenant,/api/v1/operator` on its forward-auth call, with the
same effect for those prefixes. Every other portal path is unchanged.

## Dependencies

`oaap.core.identity`

## Maturity

`draft`

## German summary / Deutsche Zusammenfassung (Edge-Abschnitt + Sichtbarkeitsgruppen)

**Sichtbarkeitsgruppen (RFC-0007):** Ist für eine Instanz eine
Gruppen-Einschränkung gesetzt, hängt das Gateway an jede
Rollenprüfung zusätzlich `groups=...` an — geprüft von Identity,
`server_admin` sieht immer alles. Kein neuer Header an Apps.

Ein Knoten mit dem öffentlichen Eingang (Portfreigabe) kann Anfragen
für die Hostnamen **anderer** Plattformen an deren Adresse
weiterreichen: Der Administrator pflegt eine Tabelle `Hostname → Ziel`
(`oaap edge add/list/remove`); jeder Eintrag gilt für den Namen und
zwei Ebenen darunter (`*.host`, `*.*.host` — die zweite Ebene trägt die
Instanzen eines Mandanten, `<instanz>.<mandant>.<knoten>`; bis 0.2.20
landeten sie im eigenen Portal des Edge, gemessen 07.11.). Hinter dem
Edge glaubt das Gateway dessen `X-Forwarded-*` (nur dieser einen Adresse),
sonst hielte jede App die Verbindung für http. Der Edge holt die Zertifikate für alle Namen und
leitet HTTP auf HTTPS um. Die Zielplattform wird mit
`oaap external set <name> --behind-edge <edge-adresse>` in den Modus
„hinter Edge" geschaltet: Sie liefert ihre externe Site dann über
HTTP aus (kein Umleitungs-Loop), versucht keine eigenen Zertifikate
mehr und akzeptiert Anfragen für diese Namen **nur von der
Edge-Adresse** (sonst 403). Alle Sicherheitsgarantien bleiben: Auch
hinter dem Edge verwirft das eigene Gateway die Identitäts-Header und
setzt sie nach eigener Anmeldung neu. Die konfigurierbare
„Nicht erreichbar"-Seite (auch für bewusst offline genommene Routen)
ist reserviert und wird in der Vollspezifikation ausgearbeitet.

## Deutsche Zusammenfassung (eigene Adressen je Instanz, v0.2.2)

**Neu (RFC-0009):** Eine App-Instanz kann einen **eigenen öffentlichen
Namen** bekommen — zusätzlich zur automatischen Adresse
`<instanz>.<knotenname>`. Hintergrund ist bdt-hub: Dessen Adresse wird
in ausgelieferte Clients eingebaut, und die dürfen nicht am Namen der
Maschine hängen, auf der die App zufällig gestartet ist.

Wichtig: Es ist **dieselbe** Absicherung wie bei jeder anderen Adresse
derselben App — Rollen, Sichtbarkeitsgruppen, default deny und die
reservierte Anmelde-Route gelten unverändert. Direkt am Internet gibt
es ein normales Zertifikat plus HTTP→HTTPS-Umleitung; hinter einem Edge
Klartext-HTTP ohne Umleitung und nur vom Edge annehmbar (sonst
Endlosschleife — dieselbe Regel wie bei Knotennamen seit RFC-0006).
Die alte Adresse bleibt gültig, damit Clients in Ruhe umziehen können.
Namenskonflikte werden abgelehnt statt stillschweigend aufgelöst.
DNS-Eintrag und Portfreigabe bleiben Sache des Betreibers.

**Erweiterung (RFC-0018, v0.2.5):** Aus dem einen eigenen Namen werden
**ein Hauptname plus beliebig viele Aliasse**. Der Hauptname ist DIE
Adresse (wird gemeldet, in Clients eingebaut); Aliasse sind gleichwertig
erreichbar, aber nicht „die" Adresse — und stehen unter genau demselben
Schutz (kein Schlupfloch). Das Gateway liefert **ein Site je Name**
(direkt je ein Zertifikat + Umleitung, hinter Edge je eine Edge-Route).
Kollisionen werden gegen **alle** Namen jeder Instanz geprüft. Ein Alias
geht erst mit vorhandenem Hauptnamen; den Hauptnamen zu entfernen,
solange Aliasse hängen, wird abgelehnt. Beim Umzug reisen **alle** Namen
mit und werden einzeln zum Umbiegen gemeldet.

## Deutsche Zusammenfassung (Drosselung öffentlicher Routen, v0.2.3)

**Neu (RFC-0010):** Öffentliche Routen bekommen eine Bremse — Anfragen
pro Client-Adresse und Instanz, standardmäßig an, je Instanz
einstellbar. Ein Budget gilt für alle Zugänge einer Instanz zusammen,
sonst ließe es sich durch Wechseln des Zugangs umgehen. Wer der Client
ist, entscheidet das Gateway (direkter Peer bzw. die vom Edge
bezeugte Adresse), nie ein vom Client geschickter Header. Geprüft wird
einmal pro Anfrage, Streams und WebSockets zahlen also nur beim
Verbindungsaufbau. Wichtig und ausdrücklich festgehalten: Das ist eine
**Mengenbremse, keine Zugangskontrolle** — Details in RFC-0010.

**Behobener Fehler:** Die Anmeldeprüfung (`forward_auth`) darf die
Upgrade-Header einer Anfrage nicht mitbekommen. Tat sie es, antwortete
der Identity-Dienst mit 400 und **jeder WebSocket-Verbindungsaufbau
scheiterte** — auf allen authentifizierten Routen, seit es sie gibt.

## Deutsche Zusammenfassung (v0.2.7 — eine Ablehnung muss lesbar sein, und ein befristetes Protokoll je Instanz)

**Erstens: „CORS-Fehler" war fast immer die falsche Auskunft.** Ruft eine
Seite von einer anderen Herkunft (Origin) eine App auf diesem Knoten und
das Gateway lehnt ab — keine Anmeldung, kein oder ein falscher
API-Schlüssel, zu viele Anfragen —, dann trug diese Ablehnung bisher
keine CORS-Kopfzeile. Der Browser meldete deshalb nicht „nicht
angemeldet", sondern „CORS-Fehler", und der wahre Status war für das
Skript und für den Menschen davor unsichtbar. Am 15.09. hat das Stunden
gekostet; die Antwort („dieser eine Aufruf trägt keinen Schlüssel") stand
die ganze Zeit im Zugriffsprotokoll des Gateways.

Jetzt verbindlich, für Ablehnungen an Aufrufe mit **fremder** Herkunft:

- Die Ablehnung spiegelt die Herkunft in `Access-Control-Allow-Origin`,
  ergänzt `Vary: Origin` und macht `WWW-Authenticate` lesbar.
- **Kein** `Access-Control-Allow-Credentials`. Ein Aufruf mit Cookie kann
  die Antwort also weiterhin nicht lesen — keine fremde Seite kann so
  ausmessen, ob ihr Besucher hier angemeldet ist. Bedient wird der Weg,
  der gedacht ist: ein API-Schlüssel in `Authorization` (RFC-0027).
- Eine Ablehnung, die eine **Umleitung zum Anmeldeformular** wäre, wird
  zu `401` mit einem Satz, der den Weg hinein nennt — **außer** bei einer
  echten Navigation im Browser, wo das Formular genau richtig ist. Für
  ein Skript ist eine Umleitung auf eine HTML-Seite nutzlos: Der Browser
  folgt ihr, die Anmeldeseite antwortet 200 ohne CORS-Kopfzeilen, und das
  Skript meldet einen CORS-Fehler zu einer Adresse, die es nie gerufen
  hat.
- Gleiche Herkunft bleibt unverändert, und nur eine **Umleitung** wird
  umgedeutet — ein 403 oder 429 behält seinen Status.

Die Regel gehört an die **eine** Stelle, die Gateway-Ablehnungen erzeugt
(die Forward-Auth-Endpunkte von `oaap.core.identity`). Eine Regel je Site
wäre eine Regel, die an einer Site vergessen wird.

**Offen geblieben:** Ein `404`, das das Gateway selbst für einen Pfad
ohne erklärte Route gibt, trägt weiterhin keine CORS-Kopfzeile. Gleiche
Klasse, bewusst nicht hier gelöst — das braucht Kopfzeilen im Gateway
statt in der Identität.

**Zweitens: das befristete Protokoll je Instanz (RFC-0038 D3).** Die
Sites einer Instanz dürfen ein eigenes Zugriffsprotokoll schreiben —
**nur** solange für diese Instanz ein Diagnose-Fenster offen ist. Ein
Dauerprotokoll je Instanz gibt es ausdrücklich nicht. Öffnen fügt es an
**jedem** Eingang der Instanz hinzu (LAN-Port, automatischer Name, eigene
Namen, Aliasse) und lädt das Gateway sanft neu; Schließen oder Ablauf
entfernt es und **löscht** die Datei. Aufgezeichnet wird ab dem Öffnen,
und die Datei ist in der Größe begrenzt.

**Was dabei nie geschrieben werden darf** — ein MUSS dieser Spezifikation
und keine Eigenschaft, die man von der Voreinstellung eines Log-Moduls
erbt: der Query-Teil der Anfrage, der **Wert** von `Authorization` und
`Cookie`, jedes `Set-Cookie`, die `X-OAAP-*`-Kopfzeilen, der Query-Teil
eines `Location` und Inhalte. Erhalten bleiben muss dagegen die
**Tatsache**, dass ein Nachweis dabei war (ein fester Platzhalter statt
des Werts): Genau sie unterscheidet „kein Schlüssel geschickt" von
„falscher Schlüssel" — die Frage, für die es dieses Fenster gibt.

## Deutsche Zusammenfassung (v0.2.8 — offene Verbindungen überstehen das Neuladen, und das Dauerprotokoll wird gefiltert)

**Erstens: Ein Ausrollen trennt keine fremden Verbindungen mehr.** Jedes
Ausrollen irgendeiner App lädt die Konfiguration des Gateways neu. Bis
0.2.7 wurden dabei **alle** offenen WebSocket- und SSE-Verbindungen
**aller** Apps des Knotens getrennt — auf oaap-test gemessen, in
derselben Sekunde. Jetzt verbindlich: Ein Neuladen trennt keine
bestehende Verbindung. Die Referenz hält sie bis zu 12 Stunden an der
alten Konfiguration fest. Gilt für App-Routen an jedem Eingang, für die
Edge-Weiterleitung und für den Broker. **Nicht** geschützt, und so
gewollt: eine Verbindung zu einer App, die **selbst** neu ausgerollt
wird — ihr Container stoppt. Auch das nächtliche Backup stoppt Container
kurz. Clients müssen also weiterhin neu verbinden können; nur das
Ausrollen des Nachbarn ist kein Grund mehr dafür.

**Zweitens: Das Dauerprotokoll schreibt keine Schlüssel mehr.** Das
Gateway protokolliert jeden Zugriff auf einen veröffentlichten Namen
(Portal, Instanz-Namen, eigene Adressen, Edge); die LAN-Eingänge nicht.
Bis 0.2.7 stand dort die vollständige Adresse samt Query-Teil. Jetzt
gelten dieselben Regeln wie für das Diagnose-Protokoll, aus **einer**
gemeinsamen Definition: kein Query-Teil, keine Werte von
`Authorization`/`Cookie` (nur die Tatsache, dass einer dabei war), kein
`Set-Cookie`, keine `X-OAAP-*`, kein Query-Teil in `Location`. **Der Pfad
bleibt vollständig** — ein Schlüssel, den eine App in den Pfad legt,
steht weiterhin im Protokoll. Empfehlung an Apps: Geräte- und
Freigabeschlüssel ins **Fragment** der Adresse (`#…`) legen, das der
Browser nie an einen Server schickt. Die Prüfung war bdt-hub am 08.08.
zugesagt und ist erst jetzt eingelöst, als die zweite App dieselbe
Frage stellte.

## Deutsche Zusammenfassung (v0.2.9/0.2.10 — fünf Kopfzeilen aus einer Liste, und der Weg in die Dateien, die schon liegen)

**Erstens: Es sind jetzt fünf Identitäts-Kopfzeilen, nicht zwei.**
Neben Anmeldename und Rollen bekommt eine App die unveränderliche
Kennung, den Anzeigenamen und — nur wenn sie geprüft ist — die
E-Mail-Adresse. Die Fälschungssicherheit gilt **je Kopfzeile, nicht je
Paar**: Strippen und Kopieren müssen beide die vollständige Menge
nennen. Denn geschützt wird nicht durch Weglassen, sondern durch
**Überschreiben** — eine Kopfzeile, die die Prüfantwort nicht mitbringt,
hat nichts, was den mitgeschickten Wert ersetzt, und geht durch. Deshalb
muss eine Umsetzung **alle** Stellen, die diese Namen führen, aus
**einer** Liste ableiten: die Kopierlisten, die Strip-Blöcke der
öffentlichen Routen und den Feldfilter des Zugriffsprotokolls. Fehlt
ein Name im Filter, stehen Name und E-Mail-Adresse einer Person in einer
Datei, die nicht im Backup liegt und dem Betreiber gehört.

**Zweitens, und das ist der Nachtrag vom 22.09.: Eine Liste allein
reicht nicht.** Die Gateway-Konfiguration einer Route entsteht **beim
Ausrollen der App** und bleibt dann liegen. Ein Knoten, der die
Plattform aktualisiert, behält also jede Datei, die unter der alten
Liste geschrieben wurde — die Konstante reicht nicht in die
Vergangenheit. Auf oaap-test nach dem Update auf 0.1.107 gemessen: die
knotenweite Konfiguration war neu, **alle dreizehn App-Routen standen
weiter auf zwei Kopfzeilen**. Neu verbindlich: Das Update muss eine
geänderte Liste in die bereits liegenden Dateien tragen, und es darf
**nicht** verlangen, dass der Betreiber dafür jede App neu ausrollt.
Sonst bliebe die Lücke genau so lange offen, wie jemand braucht, um zu
merken, dass sie da ist.

## Deutsche Zusammenfassung (v0.2.11 — ein Update ist keine Ausnahme)

**Die Zusage aus 0.2.8 stand, der Update-Weg hielt sie nicht.** Dort
steht: Ein **Neuladen** der Gateway-Konfiguration trennt keine offene
Verbindung. Das ließ sich so lesen, als dürfe die Plattform beim
eigenen Update den Gateway-Prozess **neu starten** — und genau das tat
die Referenz von 0.1.102 bis 0.1.108. Ein Neustart geht an der
12-Stunden-Schonfrist vorbei, die die Verbindung an der alten
Konfiguration festhält; er trennt alles. Betroffen war fast jedes
Update, weil sich die ausgelieferte Konfiguration fast immer ändert.
Gefunden am 22.09. auf oaapx01, wo LiveKit-Signalisierung und die
Hallendisplays des Handball-Infoboards daran hängen.

Verbindlich ist jetzt: **Eine geänderte Gateway-Konfiguration wird
neu geladen — auf dem Update-Weg genauso wie beim Ausrollen.**

**Und der zweite Teil ist so wichtig wie der erste:** Wenn das
Neuladen abgelehnt wird, darf die Umsetzung **nicht stillschweigend
weitermachen**. Sonst bedient das Gateway weiter die vorige
Konfiguration, während die Dateien etwas anderes sagen — ein Knoten,
der nach gestrigen Regeln routet, und niemand erfährt es. Das ist
schlimmer als eine getrennte Verbindung. Also: entweder die neue
Konfiguration anders durchsetzen (Neustart eingeschlossen) oder laut
scheitern — und wo neu gestartet wird, muss gesagt werden, dass
Verbindungen abgerissen sind.

**Nicht erreichbar und nicht gefordert:** Ändert sich das Abbild des
Gateways selbst, wird der Container ersetzt und seine Verbindungen
enden mit ihm. Die Zusage gilt für Konfigurationsänderungen.

## Deutsche Zusammenfassung (v0.2.12 — Destinations-Port und ein Gesundheits-Port, der nur noch dem Portal antwortet)

Das Gateway hat einen weiteren internen Port, **8098**. Über ihn
erreichen Apps die Destinationen, an die sie gebunden sind. Er wird
nicht nach außen veröffentlicht. Das Gateway erkennt die aufrufende
Instanz an der Absenderadresse der Verbindung, also daran, aus welchem
Instanznetz sie kommt, und nie an einer Kopfzeile. Es entfernt
Identitäts- und Weiterleitungs-Kopfzeilen, setzt die Anmeldung der
Destination (die der App wird ersetzt) und leitet an das Ziel weiter.

**Befund beim Messen:** In einem gewöhnlichen `handle`-Block sortiert
Caddy die Anweisungen selbst und schreibt den Pfad um, *bevor* es das
Präfix abschneidet. Der erste echte Aufruf kam deshalb unter
`/base/destinations/echo/orders/42` an statt unter `/base/orders/42`.
Die Schritte stehen jetzt in einem `route`-Block, der die geschriebene
Reihenfolge einhält.

Der interne Gesundheits-Port 8099 antwortet seit dieser Version nur
noch dem Plattformnetz. Vorher war er aus jedem App-Netz erreichbar.

## Deutsche Zusammenfassung (v0.2.15 — ein Eimer je Route)

Die Bremse auf öffentlichen Routen zählt jetzt **je Instanz, Route und
Client-Adresse**, nicht mehr je Instanz und Adresse. Route ist das
Präfix aus dem Manifest, nach dem das Gateway verteilt. Der Grenzwert
bleibt der der Instanz und gilt für jede öffentliche Route für sich;
der `server_admin` kann ihn je Route überschreiben oder abschalten, die
App selbst nicht. Anlass: In einer Sporthalle teilen sich Anzeigegeräte
und abstimmende Kinder-Handys eine Adresse, und die Abstimmung darf die
Anzeige nicht ausbremsen (Nachtrag zu RFC-0010, Jörg 29.09.).

## Deutsche Zusammenfassung (v0.2.14 — die Freigabe-Zone)

Auf einem Knoten mit externem Namen bedient das Gateway jetzt
**`*.t.<Name des Knotens>`**: die Zufallsnamen der Freigaben
(`oaap.net.connector` 2.8). Zertifikate kommen bei Bedarf, und zwar nur
für einen Namen, der gerade eine lebende Freigabe ist; dahinter steht
kein Platzhalter-Zertifikat und kein DNS-Schlüssel auf dem Knoten. Wer
durchgelassen wird, entscheidet der Verbindungsdienst (Anmeldung des
Mandanten, oder öffentlich, wenn jemand `--public` gesagt hat).
Neu ist außerdem die öffentliche Route **`/connect/client`**: Von dort
lädt man den Laptop-Client herunter.

## Deutsche Zusammenfassung (v0.2.13 — die Tunnel-Route)

Neu ist die öffentliche Route **`/connect/tunnel`**. Über sie baut ein
innerer Knoten seinen Tunnel zu diesem Knoten auf (RFC-0033 Stufe 2).
Sie braucht keine Anmeldung im Portal, weil der Verbindungsdienst den
Schlüssel selbst prüft. Sie gilt genau für diesen Pfad, und ein
Neuladen des Gateways trennt den Tunnel nicht. Sie steht auch auf den
erzeugten Sites für registrierte Namen. Ein Update-Schritt trägt sie
in bestehende Dateien nach, denn ein innerer Knoten im Internet wählt
den **Namen** des äußeren Knotens.

Eine Destination mit `via`-Ziel läuft im Gateway durch dieselben
Schritte wie eine direkte. Weitergeleitet wird aber an den
Verbindungsdienst, mit drei eigenen Kopfzeilen: dem Schlüssel des
Gateways, der aufrufenden Instanz und der Destination samt Mandant.
Was die App unter diesen Namen schickt, wird überschrieben.

## Deutsche Zusammenfassung (v0.2.16 — `/platform/*` auf jeder Instanzadresse, RFC-0061 Stufe 1)

Bisher beantwortete das Gateway `/platform/*` nur auf der Portal-Adresse
des Knotens. Auf der Adresse einer App landete `/platform/feedback.js`
bei der App selbst und kam als 404 zurück. Seit 0.2.16 reserviert jede
Instanzadresse zwei Blöcke, vor allen Routen der App:

1. **`/platform/feedback…`** mit Anmeldeprüfung wie eine geschützte
   Route dieser App. Das Gateway leitet weiter an die `vorgaenge`-Instanz
   **desselben Mandanten**: bevorzugt auf demselben Kanal; eine Test-App
   sonst an Produktion, eine Produktions-App aber nie an eine
   Testinstanz; nie an eine Generalprobe. Dabei setzt es die
   **Herkunftszeilen** (Instanz, App, Version, Mandant), die die App
   nicht fälschen kann. Gibt es im Mandanten keine `vorgaenge`-Instanz,
   antwortet die Route mit 404.
2. **`/platform/*`** öffentlich und statisch, wie auf dem Portal. Dort
   liegen das Feedback-Script, das Theme und die Logos.

Die Herkunftszeilen streicht das Gateway **auf jeder Anfrage** jeder
Instanzadresse, bevor irgendetwas anderes läuft. Sonst könnte ein Client
sie direkt an die eigene Adresse der `vorgaenge`-Instanz schicken.

Das Ziel steht im Eintrag einer **anderen** Instanz. Deshalb schreibt die
Plattform die Sites eines Mandanten neu, wenn dessen `vorgaenge` kommt,
geht oder umzieht. Ein Update trägt die Blöcke außerdem in die Dateien
nach, die schon auf dem Knoten liegen. Das ist zum dritten Mal dieselbe
Lehre wie bei 0.1.117.

## Deutsche Zusammenfassung (v0.2.22 — Geheimnisdateien, RFC-0084)

Jede Instanz-Site weist Anfragen nach `.env`, `.git/`, Schlüsseln,
Zugangsdateien, Deploy-Konfigurationen, PHP-Sicherungen und
Datenbank-Abzügen ab, bevor die App sie sieht — mit 404, ob die Datei
existiert oder nicht; gezählt wie die Bremse. Ausnahmen je Instanz und
Kategorie nur durch den server_admin, mit Grund. Dazu prüft der Knoten
täglich selbst, ob eine Instanz solche Dateien herausgibt.

## Deutsche Zusammenfassung (v0.2.24 — Kernel ohne MPTCP)

Ein Kernel **ohne** MPTCP (WSL2 unter Docker Desktop, gefunden beim
Demo-Spike am 23.11.2026, I-68) kennt den Schalter `net.mptcp.enabled`
nicht, und Docker startet einen Container, der ihn verlangt, gar nicht
erst -- das Gateway käme nie hoch. Auf so einem Kernel gibt es nichts
abzuschalten; das Gateway startet dort ohne den Schalter. Der Knoten
entscheidet bei der Installation und bei jedem Update am Kernel selbst.
Auf jedem Kernel mit MPTCP bleibt die Definition genau wie bisher.

## Deutsche Zusammenfassung (v0.2.18 — die Listener des Gateways sind reines TCP)

Die öffentlichen Listener des Gateways dürfen **kein Multipath TCP**
aushandeln, es sei denn, ein Betreiber will das ausdrücklich. Niemand
hat es je entschieden: Das Referenz-Gateway ist in Go geschrieben, und
seit Go 1.24 nimmt jeder Listener MPTCP von sich aus an — am 05.11.2026
war damit jedes OAAP-Gateway ein MPTCP-Listener, und genau so ein
Listener war der Weg des Kernel-Fehlers CVE-2026-98432. Der Schalter
wird **beim Start des Gateway-Containers** in dessen Netz-Namensraum
gesetzt (`net.mptcp.enabled=0` in der Compose-Definition); auf einem
laufenden Gateway bewirkt er nichts, ein Listener behält, womit er
angelegt wurde (gemessen auf oaap-test). Ein laufendes Gateway braucht
darum einmal ein Neuanlegen — das tut `oaap update` mit der Fassung,
die das einführt. Der Knoten **misst** es (`gateway_mptcp` im
Pflegestand), statt der Definition zu glauben. Clients fallen unbemerkt
auf TCP zurück; nichts an der Plattform hängt an MPTCP.

## Deutsche Zusammenfassung (v0.2.17 — die Tür für das Backend einer App, RFC-0061 §3.2)

Jede Instanzadresse hat neben `/platform/feedback` jetzt
`/platform/cases/submit`. Dort fragt das Gateway keine Rolle, sondern
nennt als Instanz `oaap.cases.submit:<diese Instanz>`. Durch kommt damit
nur der Schlüssel, den die Plattform genau dieser Instanz ausgestellt
hat. Weitergeleitet wird wie beim Feedback: an das `vorgaenge` des
eigenen Mandanten, mit Herkunftszeilen vom Gateway. Ohne `vorgaenge`
antwortet die Tür mit 404.

## Deutsche Zusammenfassung (0.2.23 — Anmeldung auf allen Routen)

Je Instanz kann der Betreiber den Schalter `login_required` setzen (am
Instanzsatz, nie im Manifest). Dann fragt jede Route dieser Instanz die
Anmeldung ab, auf jedem Eingang, auch die Routen, die das Paket als
`public` erklärt. Routen mit Rollen, `/auth/*`, die `/platform/*`-Blöcke
und Türen mit eigenem Schlüssel bleiben unverändert (RFC-0092).

## Deutsche Zusammenfassung (Nachtrag 0.2.25 — Tore, RFC-0135 Stufe 1)

Hat ein Mandant ein Tor, bekommt jede Site seines Ortes einen Block
`/gate/*`. Zuerst werden die Tor- und die Identitäts-Kopfzeilen gestrichen
(die Tor-Kopfzeilen auch auf jeder Instanz-Site), Inhalte über 64 KB
abgelehnt. Eine Lieferung (`POST`) und das Lesen nach `ref` fragen identity
(`/verify?gate=`) und gehen dann an `/platform/cases/gate` der
`vorgaenge`-Instanz des Mandanten – mit der Beschreibung des Tors in
Kopfzeilen, die kein Client setzen kann, ohne den Schlüssel. Ping, Vorlagen
und alles Unbekannte unter `/gate/` beantwortet identity.

## Deutsche Zusammenfassung (0.2.26 — Test-Instanzen bleiben aus Suchmaschinen heraus, I-81 Idee 1)

Jede Seite einer Test-Instanz und einer Generalprobe schickt vom Gateway
`X-Robots-Tag: noindex, nofollow` mit, auf jeder Antwort und an jedem Eingang;
die Angabe ersetzt, was die App selbst sagt. Eine Produktivinstanz bekommt sie
nie. Damit braucht keine Webseite mehr einen eigenen Schalter wie `WEB_NOINDEX`,
den man beim Livegang umlegen muss. Die eigene Adresse für Canonical-Link,
Vorschaubild und Sitemap nimmt die App aus `OAAP_INSTANCE_NAMES` (die erste ist
die Hauptadresse) statt aus einem Schalter wie `SITE_URL`.

## Deutsche Zusammenfassung (0.2.27 — Schalter „KI-Abrufer“)

Je Instanz entscheidet der Betreiber, ob KI-Abrufer die Seite lesen dürfen:
**zulassen** (Standard, die Plattform greift nicht ein), **Training sperren**
(Crawler, die für Modelle sammeln: GPTBot, ClaudeBot, CCBot, Bytespider,
Google-Extended, Applebot-Extended, …) oder **alle sperren** (zusätzlich
KI-Suchen und Abrufe für eine Frage im Chat: ChatGPT-User, Claude-User,
Perplexity, Mistral). Ist der Schalter an, beantwortet das Gateway
`/robots.txt` selbst und weist die gesperrten Kennungen bei jeder anderen
Anfrage mit 403 ab. Die robots.txt ist nur eine Bitte, die 403 gilt auch für
Abrufer, die sie nicht lesen. `/robots.txt` selbst wird nie abgewiesen, denn
ein Fehler dort hieße „alles erlaubt“. Suchmaschinen sind nie betroffen. Wer
sich mit falscher Kennung ausgibt, kommt durch. Ein Update der App übernimmt
den Schalter, jede Änderung steht im Mandantenlog. Die Seitenstatistik zählt
die Abweisungen je Abrufer.

## Deutsche Zusammenfassung (0.2.28 — Grundhärtung Stufe 1, RFC-0140)

Jede Instanzseite komprimiert jetzt am Gateway (`encode zstd gzip`). Apps,
die selbst packen, bleiben unberührt, Streams laufen weiter stückweise, eine
öffentliche Testseite schrumpft beim ersten Besuch von 5,4 MB auf 1,6 MB. Der
Betreiber kann die Kompression je Instanz abschalten (`oaap app hardening
<instanz> --compress off`); ein Update der App behält das, jede Änderung
steht im Mandantenlog. `TRACE`, `TRACK` und `CONNECT` weist das Gateway auf
jeder Instanzseite mit 405 ab, bevor irgendetwas anderes greift; eine Liste
erlaubter Methoden gibt es bewusst nicht (WebDAV). Bestehende Seiten lernt
das Update. Die Drosselung öffentlicher Routen zählt jetzt an einer Stelle,
die alle Identity-Prozesse teilen: die Grenze ist die Grenze, nicht mehr das
Doppelte (gemessen: erste 429 bei Anfrage 594 statt 301).

## Deutsche Zusammenfassung (0.2.29 — Grundhärtung Stufe 2, RFC-0140)

Jede Instanzseite setzt jetzt drei Sicherheits-Header, aber nur, wenn die
App selbst keinen gesetzt hat: HSTS (ein Jahr, ohne Subdomains) nur bei
Antworten über https, auch hinter einem Edge, nie am LAN-Port;
`nosniff` und `Referrer-Policy: strict-origin-when-cross-origin` immer.
CSP, Einbett-Schutz und Kamera/Mikro-Regeln bewusst nicht. Abschaltbar je
Instanz mit `oaap app hardening <instanz> --headers off`, bestehende Seiten
lernt das Update.

## Deutsche Zusammenfassung (0.2.30 — Grundhärtung Stufe 3, RFC-0140)

Aliasse einer Instanz können jetzt mit 301 auf den Hauptnamen umleiten,
statt dieselbe Seite selbst auszuliefern — eine Suchmaschine sieht dann
eine Adresse statt zwei. Schalter `alias_mode` je Instanz: bestehende
Aliasse liefern weiter aus, der erste Alias einer Instanz ab jetzt leitet
um. Umschalten mit `oaap app address aliases <instanz> serve|redirect`
oder im Portal in der Karte „Aliasse“; das Update behält die Wahl.

## Deutsche Zusammenfassung (0.2.31 — Kampagnen-Kurzname im Zugriffsprotokoll)

Das Zugriffsprotokoll des Gateways schreibt weiterhin keinen Query-Teil,
mit einer Ausnahme: genau ein `utm_campaign=<Kurzname>` bleibt stehen,
wenn der Kurzname die Form hat, die der Kurzlinkdienst vergibt
(Kleinbuchstaben, Ziffern, Bindestrich). Alles andere (Token, Suchwörter,
E-Mail-Adressen, `utm_source`) fällt weg. Ohne diese Ausnahme konnte die
Seitenstatistik keine Ankünfte aus Kampagnen zählen. Das ist bei der
Messung auf oaap-test aufgefallen.

## Deutsche Zusammenfassung (0.2.32 — API-Präfixe verlangen einen Schlüssel, RFC-0147 F8)

Erklärt eine App `apis`, so nennt das Gateway der Identitätsprüfung auf der Route mit diesem Präfix
die Präfixe (`&apis=/api/v1`), auf den externen Seiten und auf dem LAN-Port der Instanz. Ein Aufruf
ganz ohne Anmeldung bekommt dort 401 mit einem Satz zum Abo-Schlüssel und keine Weiterleitung mehr
zur Anmeldeseite. Ein Browser, der die Adresse direkt aufruft, landet weiter auf der Anmeldung.
Andere Pfade der App bleiben, wie sie sind.

## Deutsche Zusammenfassung (0.2.33 — Routen gelten für ganze Pfadsegmente, RFC-0148 F1)

Eine Route `/x` gilt für `/x` und alles unter `/x/`, aber nicht mehr für `/xyz`. Bisher prüfte das
Gateway nur den Textanfang. So öffnete eine öffentliche Route `/public` auch `/public-irgendwas` ohne
Anmeldung, und die Einrichtungstür `/oaap` eines Forgejo fing jeden Besitzer ab, dessen Name mit
`oaap` beginnt. Die Identitätsprüfung und die Laufzeit lasen die Routen schon immer nach ganzen
Segmenten, jetzt tut es das Gateway auch. Die Reihenfolge der Routen bleibt, wie sie war.

## Deutsche Zusammenfassung (0.2.34 — die APIs des Portals verlangen einen Schlüssel, RFC-0089 §12.2)

Die Standard-Route des Portals nennt der Identitätsprüfung jetzt die Präfixe `/api/v1/tenant` und
`/api/v1/operator`, auf der Grundseite und auf jeder Seite, die das Portal ausliefert. Ein Aufruf ganz
ohne Anmeldung bekommt dort 401 mit einem Satz statt der Weiterleitung zur Anmeldeseite. Ein Browser,
der die Adresse direkt aufruft, landet weiter auf der Anmeldung. Die übrigen Portalseiten bleiben, wie
sie sind.

## Deutsche Zusammenfassung (0.2.36 — der Anmelde-Cookie endet am Gateway)

Das Gateway nimmt den Anmelde-Cookie der Plattform (`oaap_session`) aus jeder Anfrage heraus, bevor sie
eine App erreicht. Wer anfragt, erfährt die App aus den Identitäts-Kopfzeilen. Eigene Cookies einer App
bleiben unverändert. Anmeldedienst, Portal und Connector bekommen ihn weiter, weil sie ihn auswerten.
Ein Edge reicht ihn durch, denn dahinter ist es die Anmeldung des anderen Knotens.

## Deutsche Zusammenfassung (0.2.37 — die Revision darf zurück, wie sie kam)

Komprimiert das Gateway eine Antwort, hängt es an deren Revision (`ETag`) die
Packart: aus `"111"` wird `"111-zstd"`. Schickte ein Programm diesen Wert beim
Ändern als `If-Match` zurück, hielt die App ihn für veraltet. Jetzt entfernt
das Gateway den Zusatz auf dem Rückweg, einmal für alle Apps. Beim Lesen
(`If-None-Match`) tat Caddy das schon. Wo die Kompression aus ist, ändert sich
nichts. Bestehende Seiten lernt das Update. Der Zwilling war nie betroffen,
seine Adressen werden nicht komprimiert.

## Deutsche Zusammenfassung (0.2.38 — der Edge fragt vor dem Zertifikat nach)

Ein Edge holt Zertifikate für die Knoten hinter sich. Bisher holte er für
jeden Namen unter einer Route eins, auch für erfundene. Scanner konnten so
das Wochenkontingent von Let's Encrypt verbrauchen (50 neue je Domain).
Jetzt fragt er den Zielknoten, ob es den Namen dort gibt. Der antwortet aus
genau den Seiten, mit denen sein Gateway läuft, und nur dem eigenen Edge.
Sagt er nein, gibt es kein Zertifikat. Antwortet er nicht, gibt es kein
neues, vorhandene bleiben aber gültig und werden erneuert. Beim Update sind
deshalb zuerst die Knoten dahinter dran, zuletzt der Edge. `oaap status`
zeigt die neuen Zertifikate der Woche und warnt bei Ablehnungen.

## Deutsche Zusammenfassung (0.2.39 — Bildschirme koppeln)

Das Gateway sagt dem Anmeldedienst auf der Adresse einer App, dass dort ein Bildschirm gekoppelt werden kann und welche Ansicht
erlaubt ist. Schickt ein Browser diese Kopfzeile selbst, wird sie entfernt. Neu unter den Identitäts-Kopfzeilen ist
`X-OAAP-Terminal`. Das Update schreibt vorhandene Seiten neu.

## Deutsche Zusammenfassung (0.2.41 — die Selbstprüfung wartet auf keine App)

Einmal am Tag fragt der Knoten jede App nach geheimen Dateien. Antwortete eine App
absichtlich sehr langsam, blieben Benachrichtigungen liegen. Jetzt hat jede Anfrage eine
feste Gesamtzeit, jede App höchstens 60 Sekunden, und die Benachrichtigungen gehen vorher hinaus.

## Deutsche Zusammenfassung (0.2.42 — die Kopfzeile `Connection` endet am Gateway)

Mit `Connection` benennt ein Aufrufer Kopfzeilen, die ein Vermittler vor dem Weiterreichen entfernt.
Das galt bisher auch für die Angaben, die das Gateway selbst geprüft hat, etwa den Benutzernamen. Jetzt setzt das
Gateway diese Kopfzeile am Eingang neu. WebSockets laufen weiter wie bisher, vorhandene Seiten lernt das Update.
