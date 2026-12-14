# RFC-0146: Node-RED as a Core Component — Flows in Our World

- **Status:** **Accepted (2026-12-07)** — D1–D8 decided by Jörg one by one
  (§9), with his additions to D3 (a per-instance allowlist or, on test and
  demo systems, the palette manager switched on explicitly), D5 (Node-RED
  is also an integration layer: outward connections such as an external
  MQTT broker, both directions, are allowed) and D7 (a dashboard can also
  be public, per instance). Stage 0 measured on `oaap-test` (§11.1).
  Stage 1 built: package `node-red` 0.1.0 in `oaap-apps`, measured on
  `oaap-test` (§11.2). D9–D10 decided 2026-12-07 (§12); stage 2 built:
  rights per instance (manifest 0.28, reference 0.1.487) and the nodes
  `@oaap/node-red-platform` in `node-red` 0.2.1, measured on `oaap-test`
  (§11.3); the portal card „Rechte je Instanz“ (reference 0.1.488) measured
  on `oaap-test` (§12.4), with finding F10; D11 decided 2026-12-08 as (a),
  a write grant with its group (reference 0.1.489), measured (§12.5), with
  finding F11; D12 decided 2026-12-08 as (a), the origin per instance
  (reference 0.1.490), measured (§12.6). Stage 3 planned 2026-12-08 (§13),
  D13–D16 decided the same day, all as (a); D17 (SSH only inside) after
  F12; stage 3 built and measured on `oaap-test` (§13.5: reference 0.1.491,
  `node-red` 0.3.0, `forgejo` 15.0.11+oaap.5). Stage 4: D18–D21 decided
  2026-12-08 (§14.1), built and measured on `oaap-test` (§14.3: reference
  0.1.492, manifest 0.29, `node-red` 0.4.0). All four stages are built.
  §15 (2026-12-14): calls without a person — a flow as a service of another
  app (manifest 0.31 `calls`, destination target `app:`, reference 0.1.508,
  `node-red` 0.5.0), measured on `oaap-test`; solves F1 of RFC-0152 stage 5.
- **Date:** 2026-12-07
- **Authors:** Jörg (the need, I-74: Node-RED „ähnlich BookStack und Forgejo
  als Kernlösung“, open source that stays open, „in unsere Welt“: SSO,
  Forgejo versioning, test → production, real-time dashboards), Claude
  (design, measurement)
- **Depends on:** `oaap.apps.manifest` (identity.oidc_client, consumes,
  cases.submit, routes), RFC-0091 stage 3 (an app's own realm client),
  RFC-0110 (BookStack, the pattern of a wrapped core app), RFC-0121
  (Forgejo connector), RFC-0120 (twin `/twin/v1`), RFC-0061/RFC-0123 D15
  (cases submit), RFC-0127 (event door), RFC-0054 (broker), RFC-0068
  (closed tenant), RFC-0135 (gates), RFC-0136 (coupling), RFC-0086
  (dashboards), RFC-0134 §3a (one door for every trigger)
- **Idea:** I-74 in `program/capability-ideas.md`

## Summary

Node-RED (Apache-2.0, OpenJS Foundation) becomes a package `node-red` that
the platform knows the way it knows Forgejo and BookStack: persons sign in
through the tenant's realm, a small realm group per instance edits flows,
everyone else reads or only sees the dashboard. A tenant runs several
instances, one per purpose (team, project, hall), each with its own narrow
keys. Flows are a Node-RED *project* in a Forgejo repository per instance;
production receives a released commit of the test instance. The platform's
doors (twin, cases, events, MCP, AI, gates) reach a flow through keys the
manifest asks for; foreign systems through coupling or Node-RED's own
encrypted credential store. Outward connections are free unless the tenant
is closed. Dashboard 2.0 serves real-time pages behind a role route, and an
instance may switch one on for the public (a hall display).

Stage 0 measured all of it except the sign-in of a real person: a probe
package on `oaap-test` got its realm client, the realm accepts its callback,
a flow read the twin and opened a case, Node-RED committed and pushed its
project to Forgejo, Exec is gone, the palette cannot install, Dashboard 2.0
serves a page.

## 1. Facts (checked 2026-12-07)

1. `node-red` 5.0.10 — Apache-2.0. `@flowfuse/node-red-dashboard` 1.39.0 —
   **Apache-2.0** (npm metadata and the repository's LICENSE). The licence
   condition of I-74 is met for both. `passport-openidconnect` 0.1.2 — MIT.
2. n8n was checked on 2026-11-26 and fails the condition (I-74): SSO and
   Git are enterprise features under their own licence.
3. Node-RED signs persons in through `adminAuth` with a passport strategy;
   its callback is `<httpAdminRoot>/auth/strategy/callback`.
4. Node-RED keeps *projects* as Git repositories under `<userDir>/projects`
   and can stage, commit, push and pull through its admin API.
5. The admin API accepts a custom token through `adminAuth.tokens` and a
   header named in `adminAuth.tokenHeader`.

## 2. Words

- **instance** — one Node-RED of a tenant, for one purpose (D1).
- **editors** — the realm group of an instance that may change flows (D2).
- **door** — a platform endpoint a flow calls with a key the manifest asked
  for (twin, cases, events, MCP, AI, people, short links).
- **machine token** — the platform's own key into an instance's admin API
  (§11.1 F3); never given to a person.

## 3. The package `node-red`

- One service: Node-RED pinned to an exact version, with the vetted extra
  nodes baked in (D3), started with a settings file the package owns.
- Editor at `/editor` (route roles: admin, keyuser — the instance's
  editors decide inside), dashboard at `/dashboard` (route roles per D7),
  HTTP-in flows at `/` behind the gateway.
- `identity.oidc_client` with the callback `/editor/auth/strategy/callback`;
  `groups_claim: true`. Without a client nobody signs in to the editor.
- Exec removed (`nodesExcludes`), Function on (D4), external modules in
  Function off, palette install off unless D3 says otherwise.
- `credentialSecret` generated per instance; Node-RED's credential store is
  encrypted with it.
- The package replaces the image's own `HEALTHCHECK` (§11.1 F5) and checks
  `/editor/auth/login`.
- A setup door (RFC-0104) at `/oaap/setup`, opened by `OAAP_SETUP_KEY`
  only. Stage 1 knows one kind, `editors` (a further realm group whose
  members edit). The project remote and its deploy key follow with
  stage 3. *(Changed while building stage 1: the door is a Node-RED plugin
  inside the same process, so it needs neither the machine token nor a
  second service; the package carries no machine token until stage 3
  needs one.)*

## 4. Who may do what (D2)

The realm's `groups` claim decides at sign-in: a member of the instance's
editor group (`OAAP_NR_EDIT_GROUP`, default `/oaap-verwalter`) or of a
group the setup door added gets `permissions: "*"`, everyone else `read`.
Node-RED fixes the permission in the session at sign-in; the session
lasts 8 hours, so a person who leaves the group loses the right within a
working day. Dashboard viewers need no Node-RED account at all; the
gateway route decides.

## 5. Nodes and palette (D3, D4)

- Default: a vetted list of extra nodes inside the package (Dashboard 2.0
  and what the platform's own nodes `@oaap/node-red-*` need); the palette
  manager is off.
- Per instance, configurable:
  - an **allowlist** of further modules (`externalModules.palette.allow`),
    installed from the registry on that list only;
  - **palette open** for test and demo systems — explicitly switched on,
    shown on the instance page as a warning, never the default.
- Exec off everywhere. Function on, with a warning on the instance page
  (code runs inside the container with the instance's keys).

## 6. Connections (D5, D8)

- **Outward** (HTTP, MQTT, TCP, databases): free while the tenant's egress
  is open (RFC-0068). An external MQTT broker in both directions is a
  normal use: Node-RED is also an integration layer. The instance page
  lists the targets the flows name (read from the deployed flows). A
  closed tenant's egress rules apply unchanged.
- **Platform doors**: through keys the manifest asks for (`consumes`,
  `cases.submit`, `events`, MCP/AI client keys) — environment variables a
  flow reads with `env.get()`. The OAAP broker is reached with a key
  limited to named topics (RFC-0054) as the default for platform events;
  events from the platform come through the event door (RFC-0127).
- **Foreign systems**: by coupling (RFC-0136) or Node-RED's encrypted
  credential store.

## 7. Versioning and test → production (D6)

Each instance's flows are a Node-RED project in a Forgejo repository of the
tenant (connector RFC-0121). Persons commit in the editor. Production
receives a commit released on the test instance (RFC-0143 promotion);
production does not edit. Git access is a per-repository **deploy key**
(§11.1 F4): Node-RED keeps HTTPS credentials only in memory.

## 8. Dashboards (D7)

Dashboard 2.0 behind a role route. Per instance, an operator may switch on
a **public** dashboard path (hall display, no sign-in), shown on the
instance page; the editor never becomes public. The dashboard's socket
(`/dashboard/socket.io`) goes through the gateway as a WebSocket.

## 9. Decisions (decided 2026-12-07, one by one)

| | Decision |
|---|---|
| D1 | Several instances per tenant, one per purpose, each with its own narrow keys |
| D2 | A small realm group per instance edits; others read or only see the dashboard |
| D3 | Vetted node list in the package as default; per instance an allowlist, or the palette manager explicitly on for test/demo systems |
| D4 | Exec off; Function on, with a warning |
| D5 | Outward connections free while egress is open (e.g. external MQTT, both directions); instance page lists the targets; platform events via event door, OAAP broker with a topic-limited key |
| D6 | Node-RED projects + one Forgejo repository per instance; production gets a released commit of the test instance |
| D7 | Dashboard 2.0 with role route, plus an optional public dashboard per instance |
| D8 | Platform doors via instance keys from the manifest; foreign access via coupling or Node-RED's encrypted credential store |
| D9 | Twin types and event types are granted **per instance** by the tenant (manifest 0.28 `instance_rights`), not by the package's manifest (§12.1, decided 2026-12-07) |
| D10 | MCP and AI only in a flow a signed-in person starts, with that person's rights; AI for flows without a person through a destination `ki` per instance; no machine rights (§12.2, decided 2026-12-07) |
| D13–D16 | The platform makes the repository and the deploy keys; production gets the commit the test instance runs; nobody edits a released production instance; credentials stay per instance (§13.3, decided 2026-12-08) |
| D17 | Git over SSH only inside, through an app link; no published SSH port; HTTPS with a token later as its own way (§13.5, decided 2026-12-08) |
| D18–D21 | A public dashboard is the whole dashboard of an instance; its inputs stay usable; the tenant admin (portal, with a tick) or the operator opens it; targets show scheme, host and port only (§14.1, decided 2026-12-08) |

## 10. Stages

0. **Measure** (done, §11.1).
1. **Package `node-red`** in `oaap-apps`: settings, health, setup door,
   editor group, D3/D4 switches, docs.
2. **Platform nodes `@oaap/node-red-*`**: case, event, twin, MCP, AI —
   each reads its key from the environment, no key in a flow.
3. **Test → production** with Forgejo deploy key and RFC-0143 promotion.
4. **Dashboards**: public path per instance, instance page lists targets
   (RFC-0086).

## 11. Progress

### 11.1 Stage 0 measured on `oaap-test` (2026-12-07)

A throw-away package `node-red-probe` 0.0.3 (Node-RED 5.0.10, Dashboard
1.39.0, passport-openidconnect 0.1.2) was installed as `inv1-inv1-nr` in
the tenant `inv1` (realm `inv1` on the connector `auth`, apps `vorgaenge`,
`sortiment`, `bestand`).

| | Measured | Result |
|---|---|---|
| M1 | realm client by `oaap idp app auth --instance inv1-inv1-nr` | client `oaap-app-inv1-nr` made, container recreated with the three variables |
| M1 | `/editor/auth/login` | `{"type":"strategy", … "Anmeldedienst"}` |
| M1 | `/editor/auth/strategy` → realm | 302 to the realm; the realm answers 200 with its login form (redirect URI accepted) |
| M1 | container → realm (token exchange path) | 200 on the discovery document (the node itself cannot, hairpin; the container can) |
| M1 | gateway without session | 303 to `/auth/login` |
| M2 | Node-RED project `nr-probe`, remote in `ws375-git` (Forgejo 15.0.11), commit and push through the admin API | commit `9a5c07c` by `oaap-platform` on `main` in Forgejo |
| M3 | flow → twin `/twin/v1/objects?type=StockArticle` with `OAAP_PLATFORM_KEY` | 200, five articles |
| M3 | flow → cases submit with `OAAP_CASES_KEY` | 201, case `V-2026-0004` in `inv1-vorgaenge`, queue `eingang` |
| M4 | node list | Exec absent, Function, MQTT in and `ui-chart` present (76 types) |
| M4 | palette install | route absent (404); admin API without token 401 |
| M5 | Dashboard 2.0 page `/dashboard/lage` fed by a flow counting twin articles | 200; „Dashboard 2.0 (v1.39.0) started at /dashboard“ |
| — | footprint | 77 MiB RAM idle; image 1.27 GB |

**Findings**

- **F1** `OAAP_INSTANCE_NAMES` carries origins (`https://…`), not host
  names; the first probe built `https://https://…`.
- **F2** Node-RED's callback lies under `<httpAdminRoot>/auth/`; `/auth/`
  belongs to the platform (runtime 2.4), so the editor lives at `/editor`.
- **F3** `adminAuth.tokens` must resolve `{username, permissions}`; with it
  the platform reaches the admin API without a person — the setup door
  needs no second service.
- **F4** HTTPS credentials of a project remote live only in Node-RED's
  memory (none in `.git/config`); a restart forgets them → deploy key.
- **F5** The image's own `HEALTHCHECK` requires `/data/settings.js` and
  reports the container unhealthy otherwise → the package replaces it.
- **F6** `editorTheme.palette.editable` is deprecated; use
  `externalModules.palette.allowInstall`.
- **F7** A `storage[].service` in a one-service app is skipped with a
  warning; leave it out.
- **Not measured:** the sign-in of a real person and the `groups` claim
  deciding editor or reader, and the dashboard socket through the gateway
  → scenario R38 for Jörg.

Left on `oaap-test` for R38: instance `inv1-inv1-nr`; in `ws375-git` the
user `nrprobe` with the private repository `nr-probe`.

### 11.2 Stage 1 built and measured on `oaap-test` (2026-12-07)

Package `node-red` 0.1.0 (`oaap-apps/apps/node-red`): Node-RED 5.0.10,
Dashboard 1.39.0, passport-openidconnect 0.1.2, the settings file of the
package, the plugin `@oaap/node-red-setup` (setup door), docs. 11 unit
tests (`node --test`) for the door, the palette switch, the permission
and the origin. Installed as `inv1-flows` in `inv1`.

| | Measured | Result |
|---|---|---|
| S1 | install, `config set --generate`, `oaap idp app auth --instance inv1-flows` | client `oaap-app-flows`; credential secret, setup key, client and instance names in the container |
| S2 | container health (F5) | `healthy` with the package's own check |
| S3 | setup door inside the container: no key, wrong key, identity headers only | 403 each |
| S3 | `GET`, dry, make, again, secret field, bad body, remove, remove the configured group | kinds `[editors]`; `would_make`, `made`, `present`, `refused`, 400, `removed`, `conflict` |
| S3 | the platform's own call (`setup_call` through `gateway:8099/s/inv1-flows`) | `GET` and dry `POST` answered as above |
| S4 | `OAAP_NR_PALETTE` allowlist → `yes` → off | palette enabled; unknown value logged and kept off; „Palette editor disabled“ |
| S5 | public routes without a session (`/editor/`, `/dashboard/`, `/oaap/setup`) | 303 to the platform's sign-in |
| S6 | Dashboard 2.0 page `/dashboard/lage` (a clock fed every 5 s) | 200; socket.io bound at `/dashboard/socket.io` |
| — | footprint | 96 MiB RAM; image 1.27 GB |

The stage-0 probe `inv1-inv1-nr` is removed (its realm client disabled,
its platform keys revoked). Scenario R38 now runs against `inv1-flows`.

### 11.3 Stage 2 built and measured on `oaap-test` (2026-12-07)

Reference 0.1.487 (manifest 0.28 `instance_rights`, `oaap app rights`,
runtime 2.47; `test_instance_rights.py`, 13 related reference tests green)
and package `node-red` 0.2.1 (nodes `@oaap/node-red-platform`, 9 unit tests
with a recording `fetch`). `inv1-flows` updated 0.1.0 → 0.2.0 → 0.2.1.

| | Measured | Result |
|---|---|---|
| T1 | install 0.2.0 | case, MCP client and AI client keys issued; healthy |
| T2 | `grant read StockArticle`, `grant publish app.nodered.inv1flows.alarm.raised.v1` | `OAAP_PLATFORM_KEY`/`OAAP_TWIN_URL`, then `OAAP_EVENTS_KEY`/`OAAP_EVENTS_URL` issued, container recreated each time |
| T3 | refusals | a foreign namespace (`app.nodered.other…`) and an instance whose manifest has no `instance_rights` (`inv1-bestand`) refused with the sentence |
| T4 | doors from inside the container | twin `types` names only `StockArticle:read`; query StockArticle 3 objects; StockNode refused „may read: StockArticle“; own event 202 with an id; a foreign type 403; feed 200; case inboxes `eingang`, `service` |
| T5 | real flows (inject → node → debug) | `oaap twin` returned the objects, `oaap event out` the event id, `oaap ai` without a person stopped with the D10 sentence, caught by a catch node |
| T6 | `revoke read` → `grant read` | the twin answers `[]` at once, then `StockArticle:read` again |
| T7 | update 0.2.0 → 0.2.1 | grants kept; binding `declared_as = (instance right)` in `oaap_model.bindings`; `events-catalog.json` carries the granted type; publish works after the update |
| T8 | audit | one `instance.rights` line per grant and revocation, with the tenant |
| — | footprint | 66 MiB RAM |

**Findings**

- **F8** A tenant without an MCP or AI gateway has no list door on the
  client's site (`_via_lines` writes nothing): the list answers 404. The
  nodes say „Im Mandanten ist kein KI-/MCP-Gateway installiert“ (0.2.1).
- **F9** A twin refusal for a type not granted comes as 400 („may not
  read type …“), not 403; the node shows the sentence either way.
- **Not measured:** MCP and AI **with a person** (HTTP-in behind the
  gateway with a real sign-in; `inv1` has neither gateway) and a twin
  write grant; the portal page for the tenant admin (the CLI and the spool
  path come first) → scenario R39 and the next step of stage 2. The portal
  page and the write grant: §12.4.

## 12. Stage 2: rights per instance and platform nodes (D9, D10)

Found while planning stage 2 (2026-12-07): the platform grants an instance
twin types and events **from its package's manifest** -- the same for every
instance of the package. One Node-RED for the hall needs other types than
one for purchasing (D1). And the MCP and AI client keys open nothing
without the **assertion of a person** on the same request (RFC-0074 §3.2,
RFC-0104 §4); a flow that runs at night has none.

### 12.1 Rights per instance (D9)

Manifest 0.28 `instance_rights: {twin: true, events: true}`
(`oaap.apps.runtime` 2.47). The package `node-red` declares both. The
tenant admin (portal) or the operator (`oaap app rights`) grants per
instance:

| Kind | What the instance may then do |
|---|---|
| `read <type>` | read objects of a registered type (`consumes`) |
| `write <type>` | create objects of the type and write their groups, as owner (the integration client's write) |
| `publish <event-type>` | publish a type under `app.nodered.<instance>.` (audience `tenant` or `addressed`) |
| `subscribe <event-type>` | read the type from its feed; another app's type still needs `oaap events grant` |

The grants live in the registry (`granted`), survive every install and
are written to the twin's bindings (`declared_as: "(instance right)"`) and
into the instance's `events`. The first grant mints the key; the container
is recreated.

### 12.2 MCP and AI only for a person, AI also through a destination (D10)

- **MCP** only in a flow a signed-in person starts through **HTTP-in**
  behind the gateway: the node passes the person's
  `X-OAAP-User-Assertion` (from `msg.req`) with `OAAP_MCP_CLIENT_KEY` to the
  via door and acts with the person's rights. Without a person it stops
  with a sentence. An assertion lives five minutes.
- **AI** the same way for a person; for flows without a person through a
  destination `ki` bound to the instance (`OAAP_DESTINATION_KI_URL`): the
  key stays on the platform, the operator binds it per instance.
- No machine rights at MCP or AI (I-41: an assistant has no rights of its
  own).

### 12.3 The nodes `@oaap/node-red-platform`

One node module baked into the package; no node holds a key, each reads
its door from the environment and says in its status when the door is
missing.

| Node | Door | Environment |
|---|---|---|
| `oaap case` | open a case, list the inboxes | `OAAP_CASES_URL`, `OAAP_CASES_KEY` (`cases.submit`) |
| `oaap twin` | read, query, write (batch), status | `OAAP_TWIN_URL`, `OAAP_PLATFORM_KEY` (D9) |
| `oaap event out` | publish a CloudEvent | `OAAP_EVENTS_URL`, `OAAP_EVENTS_KEY` (D9) |
| `oaap event in` | read the feed every n seconds, one message per event | the same |
| `oaap ai` | chat completion: destination `ki`, else the via door with the person | `OAAP_DESTINATION_KI_URL`, `OAAP_AI_CLIENT_*` |
| `oaap mcp` | list tools, call a tool, as the person | `OAAP_MCP_CLIENT_*` |

### 12.4 The portal card and the write grant (measured 2026-12-07)

The instance page has on the tab *Netz* the card „Rechte je Instanz“
(`oaap.core.portal` 0.3.94 §2.31, reference 0.1.488): every grant as a row
with „Entziehen“, a form per kind the package allows, a spool request
`rights` the host judges again with the function of `oaap app rights`. Measured
on `oaap-test` against `inv1-flows`, the real page from the portal container
and the real worker:

| # | What | Result |
|---|---|---|
| P0 | page as the tenant admin of `inv1` | card with both grants, five forms, the tenant's object types offered |
| P0b | page as the tenant admin of another tenant / as a user | 404 / 403 |
| P1 | grant `write StockArticle` from the portal | „Recht vergeben.“; registry, marked binding `contributes` owner; the twin answers `types` with read and write |
| P1c | create a `StockNode` (not granted) with the instance key | 403 „may not create objects of 'StockNode'“ |
| P2 | an unknown type | the sentence of `oaap app rights` on the page, nothing stored |
| P3 | a spool request naming a plain user of the tenant (past the portal) | refused by the worker, `instance.rights` `denied` with the name |
| P6 | revoke from the portal | „Recht entzogen.“; binding gone; creating answers 403 at once |
| — | audit | `instance.rights` with the person and the role (`ev23-ta (tenant_admin)`) |

- **F10** A write grant on another app's object type creates **no** object:
  a new object needs its owner's core group, the twin accepts a group type
  only when it is active for the tenant or belongs to the writer itself
  (`twin_sync._group_type`), the app's group types (`sortiment.article`) are
  active only for their own app, and an instance may not register types
  (`POST /twin/v1/types` is for clients with `models`). Measured: 404
  „group type 'sortiment.article' is not active for this tenant“. Reading and
  refusing work; writing is a grant without effect today.
- **D11 (decided 2026-12-08 by Jörg: (a), §12.5)** What a write grant gives a Node-RED instance.
  (a) **Recommended:** the grant names the group as well (`write
  StockArticle sortiment.article`), the platform activates exactly that group
  type for the tenant and the instance writes it as a second writer beside the
  owning app -- visible in the object's history; (b) the instance gets its own
  group type (`nodered.<instance>`) registered at the first write grant, it
  creates objects with its own group and never touches the app's data;
  (c) a write grant only for the tenant's own types (`t.<tenant>.*`), an
  app's types stay read-only for flows.

### 12.5 D11 built: a write grant names its group (measured 2026-12-08)

`oaap app rights <i> grant write <type> --group <group type>` and the field
*Gruppe* on the portal card (`oaap.apps.runtime` 0.2.96, `oaap.data.twin` 0.26
§2.34, `oaap.core.portal` §2.31, reference 0.1.489). The group must attach to
the type; it rides on the instance's write binding (`group_key`, the column a
manifest's `contributes ... group` fills) and the twin accepts exactly that
group type from this instance, only on a binding marked `(instance right)`.
Not as recommended in §12.4: nothing is activated for the whole tenant -- the
grant stays one instance's. Measured on `oaap-test` against `inv1-flows`:

| # | What | Result |
|---|---|---|
| Q1 | portal: write `StockArticle` with group `sortiment.article` | „Recht vergeben.“; binding `contributes` with `group_key` |
| Q2 | a group of another type (`bestand.node`) | „attaches to 'StockNode', not 'StockArticle'“ |
| Q3 | create a `StockArticle` with that group, the instance key | 201, read back with the group, owner `app:node-red` |
| Q4 | write `sortiment.article` on the Sortiment's own object | 403 „group … belongs to 'app:sortiment'“ -- the Sortiment's data stay its own |
| Q5 | CLI: revoke only the group | the type stays writable, `group_key` empty, creating answers 404 again |
| Q6/Q7 | retire the probe object, revoke the write from the portal | 200; binding gone |

- **F11** The twin's origin of an instance is `app:<app-id>` (§2.32), the same for
  every instance of a package. Two Node-RED instances in one tenant share
  their keys (`by-key`) and own each other's groups and objects -- the rights
  are per instance (D9), the data are not.
- **D12 (decided 2026-12-08 by Jörg: (a), §12.6)** (a) **Recommended:** a package with
  `instance_rights` writes under the origin `app:<app-id>:<instance>`, every
  other app keeps `app:<app-id>` (nothing existing moves; node-red has no
  objects yet but the probe, retired); (b) the origin per instance for every
  app (a migration of existing keys and group owners); (c) leave it, one
  writing Node-RED per tenant.

### 12.6 D12 built: the origin per instance (measured 2026-12-08)

The twin names an instance of a package with `instance_rights` `twin`
`app:<app-id>:<instance>` (`resolve_instance` → `instance_origin`,
`oaap.data.twin` 0.27 §2.35, reference 0.1.490); the package's own group types
stay its own (the definition's origin up to the instance's last `:`); the
portal says „App node-red (inv1-flows)“. Measured on `oaap-test`:

| # | What | Result |
|---|---|---|
| R2 | `inv1-flows` creates with the key of the probe of §12.5 (owner `app:node-red`) | a new object (201): the key of the old origin is not its own |
| R3 | read back | owner and group origin `app:node-red:inv1-flows` |
| R4 | the portal's object page | „App node-red (inv1-flows)“ |
| R5 | `inv1-sortiment`, `inv1-bestand` read `StockArticle` | 200, as before (`app:<id>`) |
| R6/R7 | retire the probe, revoke the write | 200; revoked |

## 13. Stage 3: flows in Forgejo, test → production (planned 2026-12-08)

### 13.1 What is there

- Promotion (RFC-0020, `promote_artifact`) installs the test instance's
  **package** into production; the volume `/data` (flows, projects, the
  encrypted credential store) stays where it is. Today a promoted
  production Node-RED therefore starts with its own, empty flows.
- Node-RED projects are on (`projects.enabled`, workflow `manual`):
  persons commit in the editor; stage 0 pushed a project to Forgejo
  (§11.1 M2), but HTTPS credentials live only in memory (F4).
- The Forgejo connector (RFC-0121, store package `forgejo`) has a setup
  door with one kind, `area` (an organization). It knows no repository and
  no deploy key.
- Node-RED encrypts `flows_cred.json` with `OAAP_NR_CREDENTIAL_SECRET`,
  generated per instance: a credential file of the test instance cannot be
  read by production, and should not be (test talks to test systems).

### 13.2 The plan

1. **The instance holds the key.** The setup plugin creates an SSH key
   pair per instance in `/data/oaap/git/` on first start and shows the
   public key through its door (`GET /oaap/setup?kind=git`). The private
   key never leaves the volume.
2. **A repository per instance pair** in the tenant's Forgejo, named
   after the test instance, holding the Node-RED project. The test
   instance's key is a **writing** deploy key, the production instance's
   key a **reading** one.
3. **Persons commit, the instance pushes.** Editors commit in the editor
   as themselves (author = their realm name); the plugin pushes the
   project with the instance's deploy key after each commit, so no person
   needs a key of their own and nothing lives only in memory.
4. **Production receives a commit.** A promotion (portal or `oaap app
   promote`) carries the commit the test instance has deployed; after the
   package is installed the platform asks production's setup door
   (`kind: release`, `{commit}`) to fetch that commit with its reading key,
   check it out and load the flows. Production records the commit
   (`source.flows_commit`), and a rollback goes back to the previous one.
5. **Production does not edit.** On a production instance that received
   a release the editor reads for everyone (D2's edit group applies only
   off production). Refined while building: a production instance without
   a test partner stays editable, otherwise a tenant with one Node-RED
   could never change a flow.
6. **Credentials per instance.** Credentials are not carried. Flows take
   addresses and secrets from environment values (`${OAAP_…}`) or from
   each instance's own credential store; the instance page lists the
   nodes whose credentials are empty after a release.

### 13.3 Decisions (decided 2026-12-08: all four as (a))

| | Question | Options (recommended first) |
|---|---|---|
| D13 | Who makes the repository and registers the deploy keys? | (a) the platform through the Forgejo setup door, new kind `repo` with deploy keys (store package `forgejo` +oaap.5); (b) a person in Forgejo by hand, the instance page shows the key to paste; (c) no Forgejo: the platform copies the flows from test to production itself |
| D14 | What does production receive? | (a) the commit the test instance has **deployed** at the moment of promotion; (b) a tag a person sets in Forgejo („freigegeben-…“); (c) the newest commit on `main` |
| D15 | Who may edit on production? | (a) nobody, the editor only reads; (b) the edit group, with a warning that the next release overwrites; (c) a separate emergency group |
| D16 | Credentials on production? | (a) per instance, never carried; environment values and the instance's own store, list of empty ones on the instance page; (b) carried with a shared credential secret for the pair |

### 13.4 Stage 3 steps after the decisions

| # | Step | Measured on `oaap-test` by |
|---|---|---|
| 1 | key per instance, door `kind=git`; push after commit | a commit by `ev23-ta` arrives in Forgejo with the instance's key, author `ev23-ta` |
| 2 | Forgejo door `repo` (D13 a) | repository with a writing and a reading deploy key; a second call changes nothing |
| 3 | promotion carries the commit, door `release` | `inv1-flows-test` → `inv1-flows`: production runs exactly that commit; rollback runs the previous |
| 4 | production reads only (D15) | `ev23-ta` sees the flows on production and cannot deploy |

### 13.5 Built and measured (2026-12-08)

**D17 (Jörg, 2026-12-08, after F12):** Git speaks SSH only inside: Forgejo
accepts keys, the platform links each Node-RED instance with the Forgejo
instance (RFC-0016), no SSH port is ever published — several instances on
one node would otherwise mean open ports and confusion. A platform-supported
way over HTTPS with a token, also for external parties into a tenant's
Forgejo, is noted for later (I-91).

What was built: reference 0.1.491 (`OAAP_INSTANCE_CHANNEL`, runtime 2.48;
`oaap app flows connect|status|release`; the promotion carries the commit;
the record keeps `flows`), `node-red` 0.3.0 (key per instance, setup kinds
`git` and `release`, push after a commit, read only on a released
production instance), `forgejo` 15.0.11+oaap.5 (setup kind `repo` with the
deploy keys `oaap-writer`/`oaap-reader`, `OAAP_FORGEJO_INTERNAL_SSH`).

**Findings**

- **F12** Forgejo ran with SSH off on the platform; deploy keys work only
  over SSH. The image starts `sshd` anyway; Forgejo accepts keys only with
  `DISABLE_SSH=false` → D17.
- **F13** Creating a repository in an organisation needs the scope
  `write:organization`; the connector lacked it (403) → added in +oaap.5.
- **F14** A promotion demanded a higher package version, but flows change
  far more often than the package. The same version now promotes the flows
  only: nothing installs, there is no envelope to weigh, production gets
  the commit.
- **F15** "Deployed = committed" compared the flow file with the commit,
  not with what Node-RED runs. The door now compares the running flows
  (admin API with the process's own token) with the committed file; a
  test instance that runs anything else, or does not say, is not
  promotable.

**Measured on `oaap-test`** (tenant `inv1`; `inv1-git` Forgejo +oaap.5,
`inv1-halle-test` → `inv1-halle`, Node-RED 0.3.0; the editor's commit was
made in the container as `ev23-ta`, as the editor makes it):

| # | What | Result |
|---|---|---|
| S1 | Forgejo with internal SSH | `DISABLE_SSH = false` in `app.ini`, port 22 only in the container, nothing published (`docker port` empty) |
| S2 | key of the instance | `id_ed25519` 0600 in `/data/oaap/git`, the door shows only the public half |
| S3 | `oaap app flows connect inv1-halle-test --forgejo inv1-git` | link network `oaap-link-inv1-git-inv1-halle-test`; repository `inv1/halle` (private) with `oaap-writer`; the instance pushed its commit within 15 s; author `ev23-ta` in Forgejo |
| S4 | promotion of a directory install | refused (same bytes only from a package or a Git commit) — reinstalled from a zip, `flows` kept |
| S5 | promotion → new `inv1-halle` | package installed, `oaap-reader` (read only) added, address given, commit `8815569` loaded via reload (audit user `oaap-platform`); the flow answers „Stand eins“; status: the editor reads only |
| S6 | second commit, same package version | flows only (F14): production „Stand zwei“, nothing installed |
| S7 | `oaap app flows release inv1-halle --previous` | back to „Stand eins“, the record names the commit before |
| S8 | a commit Node-RED does not run | status „runs OTHER flows than this commit“, the promotion refuses with that sentence, production unchanged; after a restart it promotes („Stand drei“) |
| S9 | the test instance reinstalled | the link holds, the next commit was pushed |

Not yet measured with a person: signing in to the production editor
(read only for the edit group) and a commit from the editor itself → R40.

## 14. Stage 4: dashboards without login, outward targets (2026-12-08)

### 14.1 Decisions (decided 2026-12-08)

Checked on the running Node-RED before planning: Dashboard 2.0 sends every
viewer, on connecting, the whole UI (`ui-config` with all pages, groups and
widgets) and every widget message to every connection (`ui_base.js`); there
is one base per instance. A single page cannot be made public safely, and a
visitor's button press reaches the flows.

| | Decision | Options |
|---|---|---|
| D18 | **The whole dashboard** of an instance is opened; a hall display gets an instance of its own (D1) | (a) whole dashboard ✔ · (b) only a page a flow builds itself |
| D19 | **Inputs stay usable** on a public dashboard — anyone with the address can trigger flows through its widgets | (a) view only · (b) inputs allowed ✔ |
| D20 | **The tenant admin** of the instance (portal, a tick as second confirmation) **or the operator** (`--confirm-public`) opens it; logged; never in a rehearsal | (a) both ✔ · (b) operator only |
| D21 | **Targets**: scheme, host and port only, from the running flows; a target set at runtime by its node type | (a) ✔ · (b) the whole URL without credentials |

### 14.2 What was built

- **Manifest 0.29** `routes[].may_be_public` (runtime 2.50): not on `/`, not
  on a public route, without effect in a socket app. The record keeps the
  declaration (`public_optional`) and the decision (`public_opened`) apart;
  `opened_paths_of()` is the one rule, `site_body` applies it. Rehearsal,
  maintenance and „login on every route“ win. Braked like a declared public
  route. `oaap app public <instance> [open|close <path>] [--confirm-public]`,
  portal card „Ohne Anmeldung“ (tab *Zugang*), worker action `public`,
  tenant log `instance.public-route`.
- **Targets** (D5/D21): setup door kind `targets` (one item `flows`, not a
  list read), `oaap app targets <instance>`, portal card „Ziele nach außen“
  (tab *Netz*) with „Neu lesen“, refreshed after every flows release; the
  node keeps scheme, host, port, node types and counts only.
- **`node-red` 0.4.0**: `/dashboard` is `may_be_public`; `targets.js` reads
  HTTP request, HTTP proxy, WebSocket client, MQTT broker, TCP (client
  side), UDP out and nodes of allowed extra modules with host and port;
  disabled nodes and tabs and the platform's own nodes do not count.

### 14.3 Measured on `oaap-test` (2026-12-08)

`inv1-flows` (production, raised 0.2.1 → 0.4.0, page `/dashboard/lage`) and
`inv1-halle-test` (test, 0.4.0, no dashboard).

| # | What | Result |
|---|---|---|
| P1 | open without the second confirmation | refused with the sentence |
| P2 | `oaap app public inv1-flows open --confirm-public`, LAN port | `/dashboard/lage` 200, all seven assets 200, `socket.io` polling 200, WebSocket upgrade 101; `/editor/` and `/` 303 |
| P3 | the same through the edge (`flows.inv1.oaap-test…duckdns.org`) | `/dashboard/lage` and `socket.io` 200, `/editor/` and `/` 303 |
| P4 | three page loads at once | 24 × 200; the site brakes `/dashboard` at 300 per 60 s |
| P5 | portal as `ev23-ta` (tenant_admin) | card shows the state; close, open without tick (refused in the portal), open with tick — each takes effect at once; log names `ev23-ta`/`tenant_admin` |
| P6 | portal as `ev23-user` (user) | 403, the dashboard stays as it was |
| P7 | update of an instance with an opened route (test instance, same zip) | still opened afterwards |
| P8 | three untriggered nodes added (HTTP with user, password and token in the URL; MQTT over TLS; UDP without address) | `https api.example.org`, `mqtts broker.example.org:8883`, „set at runtime: udp out“; no user, password, path or query anywhere; portal card the same |
| P9 | `oaap app targets inv1-git` (Forgejo) | „names no targets“; no card on its page |

**Finding F16** The first portal page answered 500: in Jinja
`i.targets.items` is the method `dict.items`, not the key. Renamed to
`rows`; `test_public_route_portal.py` renders both cards since.

Afterwards both instances are behind the login again and `inv1-flows` runs
its original flows. Not measured with a person: a hall display on a real
screen and a phone → R41.

## 15. Calls without a person: a flow as a service of another app (2026-12-14)

Finding F1 of RFC-0152 stage 5: a service task in `vorgaenge` calls a service
without a person, through a platform destination. A flow's HTTP-in sits behind
the instance's route `/`, which needs a signed-in person; a `direct`
destination may not name a container on an instance network (destinations
2.1), so the gateway could not reach a flow at all. Jörg: „Löse F1 für
Node-RED“.

### 15.1 What was built (reference 0.1.508, manifest 0.31, `node-red` 0.5.0)

- **Manifest 0.31 `services.<s>.calls: /<path>`** — the one path under which
  other apps of the same tenant call this service without a person. Never `/`,
  never `..`. `node-red` declares `/dienst`: editor, dashboard and setup door
  are not below it. A node before 0.31 ignores the key, and nothing becomes
  reachable.
- **Destination target `app:<instance>`** (destinations 2.13) — another
  instance of the same tenant whose service declares `calls`; http only, no
  credential. The tenant's administrator adds it like any destination and
  binds it to the calling instance.
- **The gateway** drops every identity header and the caller's own
  `Authorization` and `Cookie`, sets `X-OAAP-Source-Instance`, `-App` and
  `-Tenant` itself (every instance site strips them from a client, so a flow
  may believe them), strips `/destinations/<need>`, prefixes the declared path
  and passes the call to the container on the instance network. A missing,
  sleeping or rehearsal instance, or one that takes no calls, gets 502 with a
  sentence, asked at every write of the listener.
- **D10 stays:** no person goes along, so the MCP and AI nodes stop with their
  sentence; AI without a person stays the destination `ki`.
- **Closed tenants (RFC-0068):** an app target is refused for a closed
  instance and cannot be allowed — the called app's own way out is not
  visible from the caller.

### 15.2 Measured on `oaap-test` (2026-12-14)

`appctl.py` 0.1.508 copied directly (backup `appctl.py.0.1.507`), `node-red`
0.5.0 installed as `vuebung-flows` with three measuring flows written to
`/data/flows.json` (no editor sign-in), destination `flows` = `app:flows`
bound to `vuebung-vorgaenge` (0.31.0).

| # | Measured | Result |
|---|---|---|
| F1 | GET `/destinations/flows/wer` from `vorgaenge`, with forged `X-OAAP-User`, `-Roles`, `-User-Assertion`, `-Source-Instance`, `-Source-Tenant`, `Authorization` | 200; the flow saw source `vuebung-vorgaenge`/`vorgaenge`/tenant id, no user, no roles, no assertion, no `Authorization`, path `/dienst/wer` |
| F2 | POST `/destinations/flows/preis` | 200, `{"fields": {"preis": 960}, ...}` |
| F3 | eleven paths that try to leave `/dienst` (`../offen`, `x/../../offen`, `%2e%2e/offen`, `..%2foffen`, `%2E%2E%2Feditor/`, `../editor/`, `../../editor/`, `//../offen`, `../oaap/setup`, `flowsx/wer`, `x/..`) | ten got the listener's 403 (its matcher sees the cleaned path), `x/..` reached Node-RED as `/dienst/x/..` → 404; never the flow `/offen`, the editor or the setup door |
| F4 | the same call from `vuebung-chat` (not bound) | 403 |
| F5 | `/dienst/wer` and `/offen` from outside without sign-in, also with forged headers | 303 to the login, unchanged |
| G1–G3 | process `messung-flow`: user task „Betrag erfassen“ (8000), service task `flows` `/preis` | the app's own tick called the flow after ≤ 30 s; `preis` = 960; „Preis aus dem Flow abgeschlossen: Preisliste aus Node-RED, gerufen von vuebung-vorgaenge“; case V-2026-0051 closed |
| G4 | the same with `/gibtsnicht` | „Versuch 1 gescheitert (HTTP 404)“, skipped by the lead with a reason, V-2026-0052 closed |

Tests: `test_destinations_app.py` (40 checks); the 29 reference tests that
touch the manifest version or destinations unchanged green.

## Non-goals

- n8n or another flow engine as a core component.
- A flow engine of our own.
- Node-RED as the place where business data is owned (the twin and the
  apps stay owners).

## Deutsche Zusammenfassung

**Worum es geht:** Node-RED wird ein Paket `node-red`, das die Plattform
kennt wie Forgejo und BookStack. Anmeldung über den Realm des Mandanten,
eine kleine Gruppe je Instanz bearbeitet, alle anderen lesen oder sehen nur
das Dashboard. Mehrere Instanzen je Mandant, je Zweck.

**Entschieden (D1–D8, von dir einzeln):** mehrere Instanzen; kleine
Bearbeiter-Gruppe; geprüfte Knotenliste, je Instanz eine Positivliste oder
für Test/Demo der Palette-Manager ausdrücklich an; Exec aus, Function an
mit Warnung; Verbindungen nach außen frei bei offenem Abfluss (z. B.
externer MQTT-Broker in beide Richtungen), die Instanzseite zeigt die
Ziele; Projects + Forgejo-Repo je Instanz, Produktion bekommt einen
freigegebenen Commit; Dashboard 2.0 mit Rollen, je Instanz auch öffentlich
schaltbar; Plattformtüren über Schlüssel aus dem Manifest, fremde Zugänge
über Kopplung oder den verschlüsselten Zugangsspeicher.

**Lizenz:** Node-RED und Dashboard 2.0 sind beide Apache-2.0. Die Bedingung
aus I-74 ist erfüllt.

**Stufe 0 gemessen auf oaap-test (Probe `inv1-inv1-nr` im Mandanten inv1):**
Realm-Client angelegt, der Realm nimmt die Rücksprungadresse an und zeigt
das Anmeldeformular; ein Flow liest den Zwilling (fünf Artikel) und eröffnet
einen Vorgang (V-2026-0004); Node-RED committet und pusht sein Projekt nach
Forgejo; Exec fehlt, die Palette kann nichts installieren; eine
Dashboard-Seite läuft. 77 MiB Speicher im Leerlauf.

**Befunde:** Instanznamen kommen mit `https://`; der Editor muss unter
`/editor` liegen, weil `/auth/` der Plattform gehört; ein Maschinen-Token
öffnet die Admin-API für die Plattform (Einrichtungstür ohne Zusatzdienst);
Git-Zugangsdaten hält Node-RED nur im Speicher → in Stufe 3 ein
Deploy-Schlüssel je Repo; die eingebaute Gesundheitsprüfung des Abbilds
muss das Paket ersetzen.

**Offen für dich (R38):** Anmeldung als echte Person, Gruppe entscheidet
Bearbeiten oder Lesen, Dashboard live über das Gateway.

**Stufen:** 1 Paket, 2 Plattform-Knoten `@oaap/node-red-*`, 3 Test →
Produktion, 4 Dashboards öffentlich und Zielliste.

**Stufe 1 gebaut (07.12.):** Paket `node-red` 0.1.0, auf oaap-test als
`inv1-flows` gemessen: gesund mit eigener Prüfung, Einrichtungstür (Art
`editors`, zusätzliche Bearbeiter-Gruppen) nur mit Schlüssel, auch über den
echten Weg der Plattform; Palette-Schalter off/allowlist/open; ohne
Sitzung leitet das Gateway zur Anmeldung um; Dashboard läuft. Geändert beim
Bauen: Die Einrichtungstür läuft als Plugin im selben Prozess, ein
Maschinen-Token ist erst in Stufe 3 nötig. Die Probe ist entfernt.

**Stufe 2 gebaut (07.12.):** Zwei Entscheidungen beim Planen: D9 –
Zwillings- und Ereignistypen vergibt der Mandant je Instanz (Manifest 0.28
`instance_rights`, Kommando `oaap app rights`, Plattform 0.1.487); D10 – MCP
und KI nur im Auftrag einer angemeldeten Person über HTTP-in, KI ohne
Person über eine Destination ki, keine Maschinenrechte. Paket `node-red`
0.2.1 mit sechs Knoten (Vorgang, Zwilling, Ereignis senden und empfangen,
KI, MCP). Auf oaap-test gemessen: Vergabe gibt Schlüssel und startet den
Container neu, Entzug wirkt sofort, Vergaben überleben ein Update, fremder
Namensraum und Pakete ohne `instance_rights` werden abgewiesen, echte Flows
lesen den Zwilling und senden Ereignisse, die KI hält ohne Person mit einem
Satz an. Offen: MCP und KI mit echter Person, Schreib-Vergabe im Zwilling,
die Portalseite für den Mandanten-Admin.

Portalkarte „Rechte je Instanz“ gebaut (0.1.488) und gemessen: Der
Mandanten-Admin vergibt und entzieht im Reiter *Netz*, der Knoten prüft
jeden Auftrag selbst, ein fremder Admin und ein Benutzer kommen nicht
durch, jede Änderung steht mit Namen im Protokoll. Befund F10: Eine
Schreib-Vergabe auf einen Typ einer anderen App legt heute kein Objekt an,
weil die Gruppe dieser App für Node-RED nicht freigegeben ist. Offene
Entscheidung D11: Gruppe mitvergeben (empfohlen), eigene Gruppe je Instanz,
oder Schreiben nur in eigenen Typen des Mandanten.

D11 am 08.12. entschieden (a) und gebaut (0.1.489): `grant write StockArticle
--group sortiment.article`, auch im Portal. Gemessen: Node-RED legt eigene
Artikel an, die Gruppen des Sortiments bleiben dessen (403). Befund F11: alle
Instanzen eines Pakets schreiben als `app:node-red` und teilen sich ihre
Daten. Offen D12: Herkunft je Instanz für Pakete mit Rechten je Instanz
(empfohlen), für alle Apps, oder so lassen.

D12 am 08.12. entschieden (a) und gebaut (0.1.490): Node-RED schreibt als
`app:node-red:<instanz>`, alle anderen Apps wie bisher. Gemessen: eigenes
Objekt mit eigener Herkunft, das Portal nennt die Instanz, Sortiment und
Bestand lesen unverändert.

Stufe 3 geplant (08.12., §13): Heute nimmt eine Promotion nur das Paket mit, die Flows bleiben in der Testinstanz. Plan: Jede Instanz hat einen eigenen SSH-Schlüssel; ein Forgejo-Repository je Paar Test/Produktion, Test schreibt, Produktion liest; Personen committen im Editor, die Instanz pusht; die Promotion bringt den freigegebenen Commit nach Produktion, Zurück geht auf den vorigen; Produktion bearbeitet niemand; Zugangsdaten bleiben je Instanz. Jörg entschied am selben Tag D13–D16 jeweils (a): Die Plattform legt Repository und Deploy-Schlüssel über die Forgejo-Tür an; Produktion bekommt den in Test deployten Commit; in Produktion bearbeitet niemand; Zugangsdaten bleiben je Instanz.

Stufe 3 gebaut und gemessen (08.12., §13.5). Nach Befund F12 (Forgejo hatte SSH aus, Deploy-Schlüssel gehen nur über SSH) entschied Jörg D17: SSH nur intern über einen App-Link, nie ein offener SSH-Port; HTTPS mit Token später als eigener Weg, auch für Externe (I-91). Gebaut: Plattform 0.1.491 (`oaap app flows connect|status|release`, Promotion nimmt den Commit mit, `OAAP_INSTANCE_CHANNEL`), Node-RED 0.3.0, Forgejo 15.0.11+oaap.5 (Art `repo`). Weitere Befunde: F13 dem Konnektor fehlte `write:organization`; F14 eine Promotion verlangte eine höhere Paketversion – jetzt geht bei gleicher Version nur der Flow-Stand; F15 die Prüfung „deployt = committet“ verglich nur die Datei – jetzt vergleicht sie, was Node-RED wirklich laufen hat. Auf oaap-test: Repository und Schlüssel angelegt, Push nach dem Commit, Promotion in eine neue Produktion mit genau dem Commit, zweite Promotion nur Flows, zurück auf den vorigen, ein nicht laufender Commit wird abgewiesen. Offen mit Person: R40.

Stufe 4 entschieden, gebaut und gemessen (08.12., §14). Vorher geprüft: Dashboard 2.0 schickt jedem Betrachter alle Seiten und alle Werte einer Instanz. Jörg entschied D18–D21: Geöffnet wird das ganze Dashboard einer Instanz, für eine Hallenanzeige also eine eigene Instanz; Eingaben bleiben möglich; öffnen dürfen der Mandanten-Admin im Portal mit Haken und der Betreiber; Ziele nur als Schema, Host und Port. Gebaut: Plattform 0.1.492 mit Manifest 0.29 (`may_be_public`), `oaap app public` und `oaap app targets`, zwei Portalkarten; Node-RED 0.4.0 mit der Einrichtungsart `targets`. Gemessen auf oaap-test mit `inv1-flows`: Dashboard und Socket ohne Anmeldung, auch über die Edge, Editor bleibt zu; Portal als Mandanten-Admin öffnet und schließt, ein Benutzer bekommt 403; Ziele ohne Benutzer, Passwort, Pfad und Query. Befund F16: Die erste Portalseite brach ab, weil Jinja `items` als Methode las. Alle vier Stufen sind gebaut. Offen mit Person: R38–R41.

Aufrufe ohne Person (14.12., §15): Befund F1 aus RFC-0152 Stufe 5 – eine
Service-Aufgabe der Vorgänge ruft ohne Person, die HTTP-Eingänge eines Flows
verlangten aber eine Anmeldung. Gebaut: Manifest 0.31 `services.<s>.calls`
(der eine Pfad, unter dem andere Apps des Mandanten ohne Person rufen; nie `/`,
nie `..`), das Destination-Ziel `app:<instanz>` (nur derselbe Mandant, nur
http, ohne Schlüssel) und Node-RED 0.5.0 mit `calls: /dienst`. Das Gateway
nimmt jede Identität und die Schlüssel des Aufrufers weg und setzt selbst,
welche Instanz ruft (`X-OAAP-Source-Instance`). Editor, Dashboard und
Einrichtungstür bleiben unerreichbar; MCP und KI halten ohne Person weiter an
(D10); eine geschlossene Instanz ruft keine App. Gemessen auf oaap-test: Der
Vorgang V-2026-0051 holte über die Destination `flows` den Preis aus einem
Flow in `vuebung-flows`; gefälschte Kopfzeilen kamen nicht an; elf
Ausbruchsversuche aus `/dienst` blieben ohne Erfolg; von außen gilt weiter die
Anmeldung.
