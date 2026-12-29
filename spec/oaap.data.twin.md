# oaap.data.twin — The Digital Twin

- **ID:** `oaap.data.twin`
- **Version:** 0.38 (**a share an app laid stays that instance's after a rename**, §2.33; reference 0.1.585). 0.37 (0.37: **the dates beside a value are checked too**, §2.19; reference 0.1.581). 0.36 (0.36: **the client's calls a minute hold at its receivers too**, §2.26; reference 0.1.574). 0.35 (0.35: **a partner never holds the platform up, and a share only reads** -- the `hooks` service bounds every delivery and every read of an incoming share in time and size, and what goes wrong with one webhook, share or tenant stays there (§2.25, §2.30); a share's key writes nothing but its own webhooks, a share limited to groups hands over no time series (§2.29); a call to the twin carries at most 8 MB (§2.17); reference 0.1.568). 0.34: **a share holds on every read** -- an integration client reads only through `/twin/v1` too, never through the app routes; the periods, the status history, the edges, the change feed and the types answer a share only its groups, no personal attribute it does not name, no person and no reason (§2.29; reference 0.1.542). 0.33: **a modelling client makes its first type over MCP** -- the tool `twin_define_types` at `/twin/v1/mcp` for a client with `models`, also before it owns a type (§2.36; Vorprüfung V8, reference 0.1.514). 0.32 (0.32: **what a modelling tool in a browser needs** -- a modelling client declares the annotations of a relation type and grows them on its own relation types (`extend_tenant_type` takes relation types); `GET /twin/v1/model` answers a relation's annotations and the groups that carry it; a batch runs as a dry run (every operation tried, every refusal named, nothing kept) and takes `if_match`/`if_none_match` per operation by the headers' rule; a client may name browser origins, the door then answers CORS for exactly those (§2.43-§2.45; reference 0.1.505). 0.31 (0.31: **what a connector needs** -- the door's list searches words (`q`), reads several or all types in one call, takes alternatives (`any`), filters by status, orders by title or by creation and counts; every listed object of a type with a status carries it; every current object read answers a `version` and `ETag`, and the door's writes on one object take `If-Match` (412 when the object changed) and the upsert `If-None-Match: *` (create only); a modelling client gives group, attribute and relation types a `semantic_id` and adds one where none was; `GET /twin/v1/model` answers them (§2.40-§2.42; reference 0.1.504). 0.30 (0.30: **the door's description for the portal** -- `GET /internal/twin/openapi` gives the tenant admin's portal the door's OpenAPI: without `client` the paths only, with `client=<label>` exactly the document that client gets from `/twin/v1/openapi.json`, built by the same function; a client of another tenant `404`, a person without `admin`, `tenant_admin` or `server_admin` `403` (§2.39); RFC-0147 stage 3, reference 0.1.497). 0.29 (0.29: **writing over MCP, a limit per client, a client's key by coupling** -- a client that writes (its `writes`, or the types it modelled) gets five writing MCP tools (`twin_upsert`, `twin_set_group`, `twin_add_period`, `twin_set_status`, `twin_batch`), each one write of the door through its own route, an object named by id or by the client's own key; a reading client neither sees nor calls them; retire stays REST only (§2.36); an integration client makes at most its `rate` calls a minute (default 120), REST and MCP together, above it `429` with a sentence and `Retry-After`, counted as usage (§2.38); `GET /twin/v1/mcp` answers a caller that is none 403 first; the client's key travels by coupling kind `twin-client` (`oaap.core.portal` 0.3.96); RFC-0147 stage 2, reference 0.1.496). 0.28 (0.28: **the door over MCP and the clients' usage** -- `POST /twin/v1/mcp` serves the door's reads as nine reading MCP tools with the same callers, key and rights as REST, each tool running one GET of the door through its own route (§2.36); every call of an integration client is counted per day, face, operation and result class, with its last refusal in words, read by the tenant admin's page *Integration* (§2.37); RFC-0147 stage 1, reference 0.1.495). 0.27.1 (0.27.1: **a client brings its tenant's twin** -- `add-client` and the portal's job make the tenant's twin schema with its secret when the tenant has none yet (before, only an app install did, and the client's every call answered 409 "this tenant has no twin yet"); §2.17, I-92 spike P4 B1, reference 0.1.493). 0.27 (0.27: **the origin per instance** -- an instance of a package whose tenant grants twin rights per instance (`instance_rights` with `twin`, `oaap.apps.runtime` 2.47) writes under `app:<app-id>:<instance>`, every other instance under `app:<app-id>` as before; two such instances never share keys, groups or objects; such an instance still writes the group types its package defines; §2.35, RFC-0146 D12, reference 0.1.490). 0.26 (0.26: **a group granted per instance** -- an instance writes a group type that is not active for its tenant when its tenant granted it with a write right (a `contributes` binding marked `(instance right)` whose `group_key` names it, `oaap.apps.runtime` 2.47); a group type a manifest names on its binding opens nothing; a group stays its creator's; §2.34, RFC-0146 D11, reference 0.1.489). 0.25 (0.25: **an app lays a share** -- an app whose manifest declares `shares` (manifest 0.27: `from`, `relations`, `reads`, `groups`, `personal` with reasons, `link`) lays, with its platform key, one share per root object it owns of type `from` (`POST /twin/v1/shares {root, ref, title, site}`), only while the tenant admin's switch `app_shares` is on; the shape comes from the registry, never from the call; the principal is `client:app-<instance>-<hex>`, its record a row in the tenant's `app_shares`, decided by the same `in_share` as every share; identity issues the `twin-share` ticket to the instance, checking the switch at issue and at redemption; the app lists and ends its own shares, the tenant admin ends any; removing the app ends them all; the replica carries `link` and `by`, the partner's object page shows *Beim Anbieter bestellen*; §2.33; RFC-0145 §14 D14-D18, reference 0.1.483-0.1.484). 0.24 (0.24: **what `bestand` needed** -- a relation type may declare `annotations`, attribute keys whose values ride on the relation itself (`relations.annotations`, checked like attribute values, an undeclared key refused by name, a changed value supersedes the row), read with the relation on every read (§2.32); an instance writes at `/twin/v1` (upsert, by-key read, group, period, retire, status, batch) under origin `app:<id>` with its platform key, types and webhooks stay with clients (§2.32); an app writes its own group types (same origin as the definition) once their object type is active for the tenant (§2.32); a share follows `^key` backwards, from the target to every object pointing at it, each direction only for its own keys (§2.29, §2.32); RFC-0123 stage 1, RFC-0125 §8 in part, RFC-0145 §14.1, reference 0.1.479-0.1.482). 0.23 (0.23: **the second fence for persons** -- every `/internal/twin/*` route that carries a person refuses, before it reads anything, a person holding none of `user`, `keyuser`, `admin`, `tenant_admin`, `server_admin` -- reads as well as writes; a contact holding only `partner` (RFC-0126) is refused at the twin as at the portal; §2.12; RFC-0123 D21 recorded as met, RFC-0145 §9 and §13.6, reference 0.1.478). 0.22 (0.22: **removing an incoming share** -- the partner's `tenant_admin` removes an incoming share with its name typed: the replica is erased whole (each object its own `object.erased`, one row in the trace for all), the share's row with its key and bell secret goes, and after the commit a live share's bell is unregistered at the provider; from then on its bell answers `410` to a ring as well as to a note, and the provider's `hooks` service stops that webhook at once and closes its path; the referencing side of every foreign key of the twin's tables is indexed (without, removing 11 109 copies ran over 10 minutes); §2.31b; RFC-0145 §13.4, reference 0.1.475-0.1.476). 0.21 (0.21: **the erasure note after a share's end** -- a share's webhook keeps its URL and secret after the client is removed; every erasure queues a note per share webhook (`erasure_notes`); the `hooks` service posts it to an ended share's bell, signed as every webhook, with the ids only (`share.erased`), and drops it for a live share once the bell has passed the event; the partner's bell takes it only for an ended incoming share and erases those copies whole with its trace; a 410 or the `tenant_admin` closes the path; §2.31a; RFC-0145 §13 D10-D13, reference 0.1.473-0.1.474). 0.20 (0.20: **erasure** -- a `tenant_admin` (an object of the platform: `server_admin`; the operator: `oaap data twin erase`) erases an object after a preview, with its title typed and a reason: its details with their whole history, events, snapshots, event-store copies, time series and merged objects, with `whole` also the hull; a trace without title, key or value in `erasures`; `object.erased` in the feed (with the type) and in every share's feed that held it, so the partner's replica erases it too; the relay empties its retained topics; §2.31, §2.30; RFC-0090 D6, RFC-0145 stage 3, reference 0.1.471-0.1.472). 0.19 (0.19: **personal fields and the end of a share** -- a share names each personal attribute that may leave with a reason (`personal: {key: reason}`, `add-client --share-personal`), its export carries those (before, every export left every personal attribute out), its `model` answers them with the reasons, the ticket shows them; the partner keeps them in `share_in.personal`; the first refusal stamps `ended_at` -- the replica stays, marked *Freigabe beendet* on the page and on every replica object (`replica` on the object reads), a later successful read takes the mark away; §2.29, §2.30; RFC-0145 stage 3 without `object.erased`, reference 0.1.469). 0.18 (0.18: **the incoming share** -- the partner's side of a share: coupling kind `twin-share` hands the share's key to the partner's platform (never shown); its twin keeps it in `share_in`, the `hooks` service reads the provider's `/twin/v1` (`GET /twin/v1/model`, `export`, `changes`) and writes a **read-only replica** under `share:<label>` with types `t.<tenant>.<Label><Type>`; a doorbell (a webhook of the share on the partner's `/twin/v1/inbound/share/...`) or every 15 minutes; `share.left` marks, a refused read (401/403) ends the reading; the portal's *Integration* page issues the ticket and redeems it, §2.30; RFC-0145 stage 2, reference 0.1.464-0.1.467). 0.17 (0.17: **a partner's share** -- an integration client whose record names a root object and the relations followed down from it reads only that subtree of its types: every read of `/twin/v1`, the change feed and its webhooks decide by one function (`in_share`); only the share's groups, no personal attribute unless named; an object that drops out or comes back is `share.left` / `share.entered` in the share's own feed; `oaap data twin add-client --share-root --share-relations [--share-groups]` and the portal's *Integration* page, §2.29; RFC-0145 stage 1, reference 0.1.461-0.1.463). 0.16.7 (0.16.7: **the tree in bulk** -- `GET .../tree` reads one level in a fixed handful of queries instead of loading every node, opens chosen nodes below the depth with `?expand=`, says on a closed node how many children it has (`more`) and stops at 2 000 nodes (`truncated`), §2.10; RFC-0123 D26, reference 0.1.460). 0.16.6 (0.16.6: **the campaign mirror** -- a platform writer with origin `platform:shortlinks` puts a tenant's campaigns (`Campaign`, `shortlinksPartOf`) and short links (`ShortLink`, `shortlinksBelongsTo`) with their daily counts (series `calls`, `arrived`, `stayed`, policy `long`) into the tenant's twin after the daily pull; RFC-0144 §18, reference 0.1.427). 0.16.5 (0.16.5: **clients for events only and the door outside** -- `add-client --events` makes a client with no right in the twin (refused together with `--reads`/`--writes`/`--models`); a webhook in `oaap-v1` is refused for a client that reads nothing; `/twin/v1/*` is reachable at the node's external name with a client's key, for clients only (an instance's or remote reader's key `403`, no bearer `401`) (`oaap.events.bus` 0.10 §2.17, RFC-0127 D14/D15, reference 0.1.373); 0.16.4: **receivers for CloudEvents and the inbound route at the external name** -- a receiver may declare `events` (ext. types, the sender's type in `from`) beside or instead of its mapping; the node's external name passes `/twin/v1/inbound/*` (before, the generated external sites answered a sender with the login page) (`oaap.events.bus` 0.9 §2.16, RFC-0127 D8, reference 0.1.372); 0.16.3: **webhooks in the CloudEvents format** -- `format: cloudevents` on registration (default `oaap-v1`), an OPTIONS handshake before the first POST, the client's twin changes and its granted event types in one signed `application/cloudevents-batch+json` (`oaap.events.bus` 0.8 §2.15, RFC-0127 D7, reference 0.1.371); 0.16.2: **the twin in the envelope** -- in the transaction that moves the watermark the relay also writes each published row as `oaap.twin.object.created|changed|retired|statuschanged.v1` into the tenant's event store, while an instance of the tenant holds a grant for that type (§2.13, `oaap.events.bus` 0.5 §2.12, RFC-0127 D10, reference 0.1.368); 0.16.1: **the relay keeps up with a burst** -- a batch is published without waiting for each confirmation and committed once, and no sleep follows a pass in which a tenant filled its batch; one source about 190 events a second instead of 60, two about 130 each instead of 41 (§2.13, RFC-0127 §1.6/§1.12, reference 0.1.365); 0.16: **writing MCP tools** -- `twin_set_group`, `twin_add_period`, `twin_set_status` on the twin's MCP source, as the signed-in person with the portal's rights and rules, `readOnlyHint: false`, so a gateway approves each and the chat confirms every call (§2.28); RFC-0120 stage 5, reference 0.1.352; 0.15: 0.15: **status** -- an object type may declare a status with its values, initial value and allowed transitions (who may make each); a change off the declaration is refused naming what is allowed, a declared one is appended with who, when and why, read with the object and its history, and published as `status.changed` on `.../<object>/status` (§2.27); RFC-0120 stage 4, reference 0.1.351; 0.14: 0.14: **inbound webhooks** -- a system that only speaks webhooks posts to a receiver of an integration client, signed with the receiver's secret; a mapping in JSON the tenant admin declares turns the payload into a batch under the client's rights and origin, the delivery id making a retry harmless (§2.26); RFC-0120 D13, reference 0.1.350; 0.13: 0.13: **modelling and sync** -- an integration client may write (`writes`) and model (`models`): types of its tenant with the object type in the tenant's namespace, upsert by its own key, its own groups and periods, batches under an id, retiring the objects it owns, renames by the owner; webhooks for the changes it may read, signed, in order, with retries; every current read leaves a retired object out (§2.22-2.25); RFC-0120 stage 3, reference 0.1.349; 0.12: **values in time** -- values checked against the registry's value types on every door (§2.19); **periodic attributes**: several values of one attribute coexist, each for a period with unit, source and quality, written as periods and read per period (§2.20); the time series readable by persons and integration clients (§2.21); RFC-0120 stage 2, reference 0.1.348; 0.11: **reads of the door `/twin/v1`** -- filtered lists with a cursor (`where` checked against the registry's value types), one object, neighbourhood, shortest paths, export (JSON, GraphML; personal attributes left out), change feed; every read answers as the twin looked at one moment `at` (date-time; recorded time and validity), only objects of the caller's types, an edge only between visible objects; §2.18, RFC-0120 stage 1, reference 0.1.347; 0.10: **integration clients and the door `/twin/v1`** -- `client:<label>`, a program outside the platform in one tenant, reading exactly the types the operator bound it to (`oaap data twin add-client --tenant --reads`, key scoped `oaap.twin`, shown once, at most 365 days); `GET /twin/v1/types` (the caller's bound types with access read/write and `semantic_iri`) and `GET /twin/v1/openapi.json` (OpenAPI 3.1 of the door as the caller sees it), for every twin principal; a client writes nothing yet, §2.17, RFC-0120 stage 0, reference 0.1.346; 0.9: 0.9: the twin as an MCP source -- every MCP gateway of the tenant finds the source `twin` with three read tools, carried as the signed-in person, §2.16, RFC-0118 P6, reference 0.1.341; 0.8: the list searches and pages -- `q` matches words in the title, `offset` skips rows; an app's list report no longer reads all and cuts at 500, §2.6a, RFC-0118 P6, reference 0.1.340; 0.7: `GET /twin/objects?type=` -- an app lists every object of a type it is bound to, §2.6a, RFC-0085 §10, reference 0.1.293; 0.6: the read `affected` -- what depends on a fleet object, §2.10a, RFC-0087 §6, reference 0.1.285; 0.5: the write rules in one module shared by the API and the platform's own writer; an unchanged **relation** writes nothing either, and a group PUT that changes nothing records no event -- §2.15; the person-facing type list answers `semantic_iri` -- `oaap.data.model` 0.2 §2.9; RFC-0085 amendment A2)
- **Maturity:** draft
- **Based on:** RFC-0033 §6 / D10 (0.4 adds the remote reader, §2.14:
  a reader on another node, reached through a tunnel,
  `oaap.net.connector`); RFC-0032 (events, states and the unified namespace — 0.3
  builds its build-order step 2: the outbox relay and the `states`
  table, §2.13; relay decisions of 2026-09-12 recorded there);
  RFC-0031 (data model & digital twin — Twin is Schritt 3
  of the build order: Store, Model, Twin, reference apps, browser, then
  broker) §3, §6, §8, §9; `oaap.data.store` (every tenant's twin is a
  schema in it); `oaap.data.model` (the registry this service reads —
  and, since 0.2, also writes one row into, §2.11); RFC-0027 (machine
  principals — an instance authenticates as itself); RFC-0016 (app
  network isolation — why this service sits behind the gateway, not
  beside the app); RFC-0015 addendum A4 (the `/internal/*` guard
  pattern 0.2 reuses for the portal, §2.12)

## 1. Purpose

The **only service an app talks to for shared tenant data** (RFC-0031
§2). It answers *which objects exist, who says what about them, and
what held when?* — the instance layer beneath `oaap.data.model`'s type
layer. An owner creates an object with its own core group; a
contributor writes into its own group on someone else's object; a
consumer reads. Origin and tenant come from the caller's own
credential, never from anything the request says (§4).

**0.1 built RFC-0031 §9's own minimum**: steps 1–3 of the eight-step
conformance scenario — an owner creates an object with its core group;
a reader gets an object back with every group its type is bound to;
a contributor writes into its own group on a foreign object. Recorded
time is kept always (append, never overwrite, §2.3).

**0.2 builds the Bauplan's Schritt 5 (the twin browser) on top,
additively — nothing 0.1 could already do is narrowed:**

- **`?at=`** (§9 step 7's first half) — validity filtering on every
  read, shared by the app-facing and the new person-facing routes
  alike (§2.8).
- **Merge and unmerge** (§9 step 6, §3.6) — an `aliases` table, human-
  triggered candidate detection, and transparent resolution on every
  read and write: an id that was merged away keeps answering, forever
  (D3), and groups of both objects are kept and shown together (§2.9).
- **A second authentication path**, `/internal/*`, for the portal
  only — never through the gateway, never with an RFC-0027 key. The
  portal already authenticates the actual person; this service only
  re-checks their ROLE per action (§2.12, §4).
- **Tenant type creation** (Bauplan Schritt 5: "Typen des Mandanten
  anlegen") — deliberately narrow: a tenant_admin may add a new GROUP
  type (plus the attribute types it needs) onto an object type that
  already exists, never a new object type, never a change to one that
  already exists (§2.11).
- **A tree** (§9 step 7's second half), read one level at a time in
  bulk since 0.16.7 (§2.10; it was built by repeated reads until RFC-0123
  stage 0 measured it too slow at 1 111 nodes).

**0.3 builds RFC-0032's build-order step 2 — the other end of the
outbox, additively again:**

- **The outbox relay** — a second process from the same image, its own
  compose service `relay`, carried by the node profile `broker` (not
  `store`): it publishes every `events` row to `oaap.events.broker`,
  retained, on the twin's topic tree (§2.13).
- **`states`** — one row per published group change, holding that
  group's attribute snapshot; written only by the relay (§2.13).
- **`GET /internal/twin/outbox`** — per tenant, how many events wait and
  when the relay last reported, for the portal's health page (§2.13,
  `oaap.core.portal` 2.5).

Concretely still NOT built, named here rather than silently missing:

- **`/twin/references`** (fuzzy search over titles/source keys, D6's
  reference tuple) — still nothing to search.
- **Restricted groups** (D7's second half) — the read rule is still the
  simple half only: an instance may read every group of a type it
  contributes to or consumes, and a person sees every group of their
  own tenant's object; marking one group `restricted` to named readers
  is still not implemented.
- **The rehearsal's own schema copy** (D8, §9 step 8) — unchanged from
  0.1: a rehearsal instance still gets no twin credential at all,
  deliberately (§2.2, §4).
- **The outbox reader** (RFC-0032) — every write still appends one
  `events` row (§2.3); nothing reads that table yet.
- **The AAS repository API** (own, later RFC) reads this service's
  model; it does not exist yet.

## 2. Interface

### 2.1 Where the twin lives

One schema per tenant in `oaap.data.store`'s Postgres, `twin_<tenant-
id>` — never the tenant's Kürzel (RFC-0025/0026, the same rule
`oaap.data.store` and `oaap.data.model` already apply). Its own
Postgres role, created and its password shown exactly once, exactly as
`oaap.data.store` 0.1 §2 already promises: "never for an app, only for
`oaap.data.twin`." In 0.1 that promise is kept literally — the
password is written straight into a root-only file
(`apps/twin-secrets.json`, `0600`) that only this service's own
container mounts, never printed to a terminal, never touched by
`appctl` again after it is written.

The service itself is a small platform container (`twin`, like
`identity`/`portal`), gated by the SAME node profile as `oaap.data.store`
(RFC-0011) — `docker-compose.yml`'s `profiles: ["store"]` on both, so
one `oaap node add-profile store` starts both halves of the capability
and one `remove-profile` stops both. It is reached **only** through the
gateway's `/twin/*` route (`Caddyfile`) — an app instance's own network
(RFC-0016) cannot see the `twin` container directly, so there is no
other path in.

### 2.2 Authentication (RFC-0031 §8, E1)

An instance that `contributes` or `consumes` a type (`oaap.data.model`
manifest sections) is issued a machine principal `instance:<name>`
(RFC-0027 3.1) and an API key for it, at install time, minted once and
never rotated by a later redeploy — the same stability rule
`OAAP_APP_SECRET` already follows. The key arrives in the container as
`OAAP_PLATFORM_KEY`; `OAAP_TWIN_URL` (`http://<gateway>/twin`) says
where to send it. Both are platform-owned and refused by `oaap app
config` like `OAAP_APP_SECRET` already is.

**`OAAP_TWIN_URL` already ends in `/twin`.** The Caddyfile's `handle
/twin/*` block forwards the path unchanged (no `strip_prefix`) because
this service's own Flask routes are registered with that prefix
(`/twin/objects`, not `/objects`) — so a caller appends only the
sub-path §2.4–§2.7 name (`{OAAP_TWIN_URL}/objects`, `{OAAP_TWIN_URL}
/objects/{id}`, …), never a second `/twin` segment. This section's own
route headers below name the path as reached from the gateway's root
for readability, which reads as "append the whole thing" if not read
this closely — exactly the mistake Partnerverwaltung's first build made
against the real service on `oaap-test` (RFC-0031 Schritt 4,
2026-09-10): a 404 from THIS service's own Flask app, not from the
gateway or `identity`, is the tell that the path was doubled, not the
auth.

The key **is** issued with RFC-0027's `--instance` scoping (D5) — to
`oaap.twin`, a reserved value, never the calling app's own name. This
was not the first version of this section: 0.1's first build left the
key unscoped, reasoning that "nothing else on the node was ever issued
`instance:<name>`'s key" is what limits it. That answers who can
*present* the key, not *where* `identity`'s `/verify` accepts it —
without a `--instance` value, a key is refused nowhere but by role and
tenant (D5 exists precisely because an app's own site always names
itself in its `forward_auth` call). An unscoped twin key therefore
authenticated against every *other* app's own route asking only role
`user` in the same tenant, not only `/twin/*` — found live on
`oaap-test` (RFC-0031 Schritt 3's own live verification, 2026-09-10) by
testing the very claim this paragraph used to make. `oaap.twin` closes
it the same way D5 closes it everywhere else, and can never collide
with a real app: `app.id` matches `[a-z0-9][a-z0-9-]{1,38}[a-z0-9]`,
which never contains a dot. `twin` additionally refuses any caller
whose verified principal does not start with `instance:` — a human
session reaching this route, however it got the header, is refused
outright; this is defense in depth, not a substitute for the scoping
above.

A **rehearsal instance gets neither.** D8 (a rehearsal's own copy of
the tenant's twin schema) is not built; the tenant's `twin_<id>` schema
is the production one, so a rehearsal that could reach it would read
and write live customer data — exactly what RFC-0030 exists to
prevent. `appctl` therefore does two things, not one: the copied
`instance.env` a rehearsal starts from has `OAAP_PLATFORM_KEY`/
`OAAP_TWIN_URL` scrubbed before anything is installed (same function
that already scrubs `OAAP_APP_SECRET` and manifest-declared secrets),
and the install that follows does not mint a replacement for a
rehearsal either. The app simply cannot reach `oaap.data.twin` from a
rehearsal in 0.1 — honestly, not silently.

**0.4: a second kind of caller, `remote:<label>`** — a reader on
another node (§2.14). Everything above holds for it: it presents an
RFC-0027 key scoped to `oaap.twin`, and the tenant comes from the
principal, never from the request. What changes is where the name is
looked up.

### 2.3 The model in 0.1

Per tenant schema: `objects`, `source_keys`, `groups`, `attributes`,
`relations`, `activities`, `events` — every one **append-only**
(RFC-0031 §3.4 D5, "recorded time always"): a write is a new row; an
old value is marked `superseded_by` the new row's id, never deleted,
never edited in place. `current_attributes`/`current_relations`/
`current_activities` are views (`WHERE superseded_by IS NULL`) — the
service reads only these, never the base tables, for exactly the
reason RFC-0031's bauplan names: "die Sichten sind kein Komfort,
sondern die API."

A **group** is the unit of ownership (§3.3): recorded once, with the
origin that first wrote it, and never reassigned. `attributes`/
`relations`/`activities` all carry `valid_from`/`valid_to` (nullable,
unfiltered in 0.1 — see §1) and `recorded_at`/`recorded_by` always.
`relations` point at a second object (`target_id`); `activities`
optionally name one as their target and carry a `status` plus the
planning fields RFC-0031 §3.4 reserves for them, though nothing in 0.1
updates a status after creation. `events` records `kind`/`object_id`/
`group_key`/`origin` on every write — the outbox (§1). Since 0.3 two
more tables sit beside them, `states` and `relay_watermark`, both
belonging to the outbox relay (§2.13).

`oaap.data.model`'s tables (`oaap_model.*`) are read directly, with a
`GRANT SELECT` given to every tenant's schema role at provisioning
time — "a registry the twin reads" (RFC-0031 §2), taken literally.

### 2.4 `GET /twin/types`

The types active for the caller's tenant, and the caller's own
bindings (`oaap_model.bindings WHERE instance = <caller>`) — what this
instance may create, read or write, in its own words, without it
having to keep its own copy of the manifest it was installed from.

### 2.5 `POST /twin/objects`

Create an object. Body: `{"type", "title", "source_key"?, "group":
{"key", "attributes"?, "relations"?, "activities"?}}`. Refused unless
the caller holds a `contributes` binding with `role: owner` for
`type` (RFC-0031 §3.3: "the owner is the origin that created it").
Writes the object row, an optional source key, the named group as the
owner's core group, its attribute/relation/activity rows, and one
`events` row. Returns `{"id": "urn:oaap:obj:<uuid>"}` — the exported
form RFC-0031 §3.2 recommends; the bare UUID is accepted back on every
read/write endpoint too.

### 2.6 `GET /twin/objects/{id}`

Refused unless the caller's bindings include `type_key` in **either**
direction (`contributes` or `consumes`) — RFC-0031 D7's simple half:
"an instance may read the types it consumes, all groups of them."
Returns the object's header and every group that exists on it, each
with its current attributes, relations and activities. No `restricted`
filtering still (§1). `?at=` is honoured since 0.2 (§2.8); if the
requested id was merged away, the object answers as its canonical
object instead, with a `merged_from` field naming the id it was asked
under (§2.9) — the request never fails just because the id it named no
longer stands alone.

### 2.6a `GET /twin/objects?type={key}` — every object of a type (0.7)

The list beside §2.6, for an app that holds no ids yet (RFC-0085 §10:
the fleet app reads the fleet from its tenant's twin). The same rule as
§2.6: refused (403) unless the caller's bindings name `type` in either
direction; a remote reader (§2.14) reads the types it was given. `?type=`
missing → 400. Answers `{"objects": [...], "truncated": bool}`, each
object exactly as §2.6 answers it (header and every group with its
current attributes, relations and activities), ordered by title; `?at=`
is honoured (§2.8). A merged-away alias is no row of its own (§2.9). At
most 500 objects; a longer list says `truncated: true` rather than
cutting silently. No filter on group or value in 0.7 -- the fleet of a
few nodes is small, and a query language is a later question.

**Search and pages (0.8, RFC-0118 P6).** `?q=` keeps the objects whose
title contains every word of it (case-insensitive, at most eight words,
`%` and `_` taken literally); `?offset=n` skips the first `n` rows of the
same order. The answer carries `offset`. A list report asks for one page
at a time and offers "Weitere" while `truncated` is true. Still no filter
on group or value.

The tenant is the caller's, as everywhere: an app of tenant B bound to
the same type lists tenant B's objects -- an empty list, never tenant
A's (measured on oaap-test, 2026-11-15: FleetView installed in a second
tenant of the same node read nothing).

### 2.7 `PUT /twin/objects/{id}/groups/{group}`

Write into one group. Refused unless the caller `contributes` to the
object's type. If the group already exists under a **different**
origin, refused — RFC-0031 §3.3's "nobody else writes there," enforced
here, not trusted from the caller. Otherwise creates the group (first
writer becomes its origin) or appends to it: each attribute/relation
key is compared to its current row, and a value that has not actually
changed writes nothing — the history stays honest, not a row per
identical PUT. Records one `events` row. Returns `204`. Since 0.2, the
object id (and a relation's own target id, §2.9) is resolved through a
merge first — a contributor holding an id from before a merge keeps
writing into the right place.

### 2.8 `?at=` — validity (§9 step 7's first half)

Every app-facing AND person-facing read accepts `?at=<YYYY-MM-DD>`. A
day, not a moment — the date slider Schritt 5 asks for offers exactly
that, and it is the only granularity RFC-0031 §3.4's validity axis
needs. An attribute or relation row is included only if `valid_from`
(when set) is on or before `at`, and `valid_to` (when set) is strictly
after it — the same half-open interval the earlier model used. An
unparsable `?at=` is treated as "now" (no filter), not as an error, the
same tolerant reading this platform already gives an unrecognised
store-list field.

### 2.9 Merge and unmerge (§9 step 6, §3.6)

An `aliases` table per tenant schema (`alias_id` primary key,
`canonical_id`, `merged_at`/`merged_by`, `unmerged_at`/`unmerged_by`
nullable): `alias_id` stops being its own object and answers as
`canonical_id` from then on, forever resolvable (D3). Unmerge sets
`unmerged_at` rather than deleting the row, so a merge's history
survives being undone.

Detection (`GET /internal/twin/candidates`, person-facing only) is a
platform hint, nothing more (§3.6): the SAME normalised title, created
by DIFFERENT origins, neither already merged away. Merge (`POST
/internal/twin/merge`, body `{"keep", "drop"}`) and unmerge (`POST
/internal/twin/unmerge`, body `{"drop"}`) are human acts, `tenant_admin`
only, each recording one `events` row with `origin:
"tenant:<username>"` so the audit trail names who acted, not only that
a write happened.

**Deliberately not restricted to one type**, on EITHER end (detection
or merge itself) — an earlier build did restrict both, on the reading
that a cross-type merge is "a mistake, not a duplicate." That reading
did not survive contact with the reference scenario this step exists
to resolve (RFC-0031 Bauplan Schritt 4, 2026-09-10): Mitarbeiterverwal-
tung creates "Anna" as a `Mitarbeiter` (owner `app:mitarbeiterverwal-
tung`), independently of Partnerverwaltung's existing "Anna" as a
`Kontaktperson` (owner `app:partnerverwaltung`) — the SAME real person,
TWO DIFFERENT types, because neither app knows the other's model. A
same-type restriction would have made this service unable to surface,
let alone resolve, the one duplicate it was named for — found live on
`oaap-test` while verifying this step, before the candidate list was
ever shown to a person. The canonical object's own type is what every
future read reports; the merged-away object's groups are kept and
shown alongside it regardless, since the loader below unions by object
id, never by type.

Every read (app- and person-facing) resolves a requested id to its
canonical id FIRST, then loads groups from the union of the canonical
id and every id merged into it: "groups of both objects are kept;
nothing is overwritten" (§3.6), literally. A group_key collision
between the two objects' own groups (only possible after a merge —
"nobody else writes there" only ever protected ONE live object) is
resolved by suffixing the second occurrence with a short form of its
own object id, so nothing is silently dropped; this never fires for an
object that was never merged.

### 2.10 `GET /internal/twin/objects/{id}/tree?at=&depth=&expand=` — the tree

Person-facing only (§2.12's authentication path applies). Follows
relations outward from one object, `?at=` applied at every hop. The
answer is the root as a nested node `{id, type, title, via?, children,
more?}`; the root also carries `nodes` (how many are in the answer) and
`truncated` when the walk stopped.

- **Which nodes are open.** Every node above `depth` (default 2, max 5),
  and every node named in `expand` (object ids, bare or as URN, comma
  separated, at most 50; anything else in the list is ignored). A node
  in `expand` that the walk does not reach — because a node above it is
  closed — opens nothing.
- **A closed node** carries `more`: how many children opening it would
  show, not counting objects already in the answer. A node with none
  carries no `more`.
- **Each object once**, where the breadth-first walk meets it first;
  children are ordered by relation key, then title, then id.
- **The same rules as the object page (§2.9):** a merged-away id answers
  as its canonical object and its relations count there, a relation
  target is resolved forward, a relation counts only in a group the
  object has, a retired object is absent from a read of now and of a day
  on or after its retirement; with `at`, an ended or not yet valid
  relation is absent for that day, without `at` every relation counts,
  as on the object page.
- **Bounded.** The walk stops at **2 000 nodes**; the node it stopped
  at says through `more` what is missing.
- **Cost (0.16.7, RFC-0123 D26).** One level is read in a fixed handful
  of queries — aliases, relations, targets' aliases, targets' headers
  and retirements — whatever its width; it no longer loads each node
  with §2.9's loader. RFC-0123 §1.4 S6 measured the old way at 8.2 s for
  1 111 nodes and a timeout at depth 4.

The portal's tree page renders it without script: down to the depth
everything is open, below it a link „aufklappen (n)“ adds the node to
`expand`, „zuklappen“ takes it out (`oaap.core.portal` 0.3.91).

### 2.10a `GET /internal/twin/objects/{id}/affected` — what depends on it (0.6)

Person-facing only, like the tree. From one fleet object (RFC-0087), the
open relations read **backwards** — `usesTunnel`, `usesExternal`,
`behind`, `reaches`, `bindsTo` — breadth first, each object once, at most
200 rows (`truncated` says so). Every row carries kind, title, node, the
tenant (`heldBy`, `destOf`), its distance, the relation it was reached by
and the row it depends on; `tenants` sums them up, and a tunnel names its
two ends. A tunnel that *reaches* an affected instance is listed as a
whole: the twin does not know which of its offers a destination calls, so
such a row reads "possibly affected". Today's state only (no `?at=`). The
walk is one pure function the hub's fleet service also uses for its
`link.down` matter (`oaap.core.notifications` 0.8), so the page and the
mail never disagree. Not a fleet object: 404.

### 2.11 `POST /internal/twin/types` — tenant type creation

Bauplan Schritt 5: "Typen des Mandanten anlegen." Deliberately narrow,
to RFC-0031 §9 step 5's own example and nothing wider: `tenant_admin`
only, body `{"on", "group_key", "group_title"?, "attributes": [{"key",
"title"?, "value_type"?}]}` — a brand-new GROUP type (plus the
attribute types it needs), attached to an OBJECT type that already
exists and is already active for the tenant. Refuses outright if the
object type is not active, if the group key is not `namespace.name`
lowercase, or if ANY of the new keys already exist anywhere in the
registry — **create only**, never a version diff: `oaap.data.model`'s
own additive/destructive comparison (`type_change_kind`) stays
exclusively `appctl.py`'s code path, run by a human on the host, never
reachable from a tenant's own session. A person adding one group to an
existing object type — the ONE case RFC-0031 §9 actually names — is
enough for this step; a new OBJECT type, or a CHANGE to an existing
one, from the browser is explicitly deferred, not half-built.

The new rows are written with `origin: "tenant:<tenant-id>"` (never the
bare word `"tenant"` — see `oaap.data.model` 0.2's own Nachtrag for
why) through the SAME per-tenant Postgres role every other write in
this tenant's schema already uses, granted `INSERT` (never `UPDATE`/
`DELETE`) on `oaap_model.type_definitions`/`activations` for exactly
this purpose (§4).

### 2.12 The person-facing API (`/internal/*`)

Everything under `/internal/twin/*` (§2.8–§2.11, plus `GET
/internal/twin/types`, `GET /internal/twin/objects?type=`, `GET
/internal/twin/objects/{id}`, `GET /internal/twin/merges`, `PUT
/internal/twin/objects/{id}/groups/{group}`) is reached ONLY from the
portal, over the platform's internal network — never through the
gateway, never with an RFC-0027 key. Guarded exactly as `identity`'s
own `/internal/*` (RFC-0015 addendum A4): a shared `INTERNAL_API_KEY`,
checked by path PREFIX in a `before_request` hook so a future route
under it is covered the day it exists, not by a per-route decorator
someone can forget. `twin` is the THIRD holder of this key, after
`identity` and `portal`.

The portal relays who is asking as three trusted headers
(`X-OAAP-Person-User`, `X-OAAP-Person-Tenant`, `X-OAAP-Person-Roles`)
— it has already authenticated the actual person through its own
login and its own gateway forward-auth; this service only re-checks
their ROLE per action, the exact split identity's own `/internal/*`
comment already describes for itself: "this layer only establishes
that the caller IS the portal [...]; [the caller] is responsible for
admin authorization of its callers." RFC-0031 §6's own sentence, taken
literally: "the twin browser uses the same API with a person's session
instead of an instance credential" — except the session itself never
reaches this container.

Role gating, as Bauplan Schritt 5 names the roles: `user`/`keyuser`/
`admin`/`tenant_admin` may all READ (types, objects, the tree — no
binding filter, unlike an instance: RFC-0031 §3.3 treats the tenant as
an origin like any other, and every person of it may see its own
twin); `admin`/`keyuser`/`tenant_admin` may additionally WRITE into a
`tenant`-origin group (§2.7, origin literally `"tenant"` — schema-
scoped already, no cross-tenant namespace question the way §2.11's
type registry has); `tenant_admin` alone may view merge candidates,
merge, unmerge, and create a type.

**The second fence (0.23).** The portal's role gates are the first
fence; the twin does not rely on them alone. Every route that takes a
person refuses with `403` and the sentence „Zugriff verweigert: der
Zwilling erfordert eine Mandantenrolle (user, keyuser, admin oder
tenant_admin).“ when the relayed roles hold none of `user`, `keyuser`,
`admin`, `tenant_admin`, `server_admin` (the operator's pages: erasure of
platform objects, shares, receivers) -- before any database read, for
reads as for writes. `partner` -- the role of a contact invited by an
app (RFC-0126) -- is deliberately not among them: a contact's view of its
stock is a share to its own tenant (RFC-0145), never a door into the
provider's twin. Each route checks its narrower role on top, as above.
The MCP door (§2.16) admits the same four reader roles; `/twin/v1` takes
keys only.

### 2.13 The outbox relay and `states` (0.3, RFC-0032 §1.4/§1.5)

Two decisions RFC-0032 left open were taken by Jörg on 2026-09-12, both
following the recommendation: the relay runs as **its own service**
(not inside `twin`, whose two web workers would publish twice and whose
crash would restart nobody), and it authenticates at the broker with
**its own platform secret** (`oaap.events.broker` 0.2 §2.4), not with
one RFC-0027 key per tenant.

**Where it runs.** Compose service `relay`: the `twin` image, command
`relay.py`, node profile **`broker`** — no broker, no relay. It needs
no port and no gateway route; it only calls out, to `store` (as each
tenant's own schema role, from the same read-only `twin-secrets.json`
`twin` mounts) and to `broker` (platform network, port 1883). It does
not depend on `store` in compose — on a node with `broker` but without
`store` it finds no twin schema and idles.

**Two tables per tenant schema**, provisioned by the same host-side
`_twin_ensure_tables` as every other, and reaching an existing tenant
through `oaap data store migrate-twin` on update:

- `states (id, event_id UNIQUE, object_id, group_key, recorded_at,
  payload jsonb)` — RFC-0032 §1.4's table, plus `event_id`: it ties a
  snapshot to the event it answers, and its uniqueness is what makes a
  re-published row harmless. Append-only. Written ONLY by the relay.
- `relay_watermark (id = 1, last_event_id, updated_at, checked_at,
  last_error)` — exactly one row: the relay's bookkeeping, not twin
  data, and therefore the one table here that is updated in place.

**What it does, per tenant, in event-id order:**

1. Read the events past `last_event_id` (joined to `objects` for the
   type key).
2. Work out the topic (`oaap.events.broker` §2.2):
   `oaap/<tenant>/<type>/<object>/<group>` for a group event,
   `oaap/<tenant>/<type>/<object>` for an object-wide one (merge,
   unmerge). A row without an object (`type.created`) has no place in
   a tree of objects and is passed over — watermark advanced, nothing
   published.
3. For a group event, read that group's current attributes — the
   snapshot.
4. Publish the thin row (`id`, `kind`, `object_id`, `group_key`,
   `origin`, `recorded_at`), **retained, QoS 1, over MQTT v5**, and wait
   for the broker's acknowledgement. v5, not 3.1.1, is a requirement,
   not a preference: under 3.1.1 a broker acknowledges a publish it
   refused on ACL grounds exactly like one it accepted, so a
   misconfigured principal would advance the watermark over messages
   that went nowhere. Under v5 the refusal comes back as a reason code,
   and a refused publish stops this tenant at that row.
5. Only then, in **one** transaction: insert the `states` row (if any)
   and move `last_event_id` forward (never backward). A crash between
   4 and 5 re-publishes one row on restart — a retained message is
   simply replaced, and `event_id` refuses a second snapshot.

**When the broker is away** (or refuses, or the secret is missing),
nothing is skipped and nothing is lost: the tenant stops at the first
unpublished row and the reason goes into `last_error`. The relay also
writes `checked_at` at least once a minute while idle, so silence is
distinguishable from calm.

**A backlog** — events recorded before the relay first ran, or while
the broker was away — is published in order, but each `states` row
holds the group's snapshot at the moment the relay READ it (RFC-0032
§1.4's own wording), not the value at the time of the event. The
append-only tables above keep that history; `states` is not a second
copy of it.

**`GET /internal/twin/outbox`** — for each tenant: `pending` (events
past the watermark), `watermark`, `checked_age` (seconds since the
relay last reported, by Postgres's clock, so a clock difference between
containers cannot make a live relay look silent) and `last_error`; or
`error` when a schema lacks the relay tables. The one `/internal/twin/*`
route without person headers: it answers a node-wide operator question
and returns counts and ages only — never an object, a group or a
value. It still sits behind the prefix guard (§2.12).

**Pace (0.16.1, RFC-0127 step 1.6).** Per tenant and pass at most 200
rows. The relay publishes a pass's rows one after another **without
waiting for each confirmation**, then waits for all of them (at most
30 s); the `states` rows and the watermark move in **one** transaction
to the last row the broker confirmed in order — a refused publish still
stops the tenant at exactly that row, and what follows it is published
again (harmless, §1.5). After a pass it sleeps `RELAY_POLL_SECONDS` (2 s)
**only when no tenant filled its batch**; while a backlog remains the
next pass follows at once, and every tenant still gets its turn each
pass. Measured on `oaap-test` 2026-11-24 (RFC-0127 §1.12): one source
193 events a second (before: 64), lag at most 11 s for 6,000 events
(before: 83 s); two sources 131 each (before: 41).

**The twin in the envelope (0.16.2, RFC-0127 D10).** In the same
transaction as the `states` rows and the watermark, the relay writes each
published row whose bus type an instance of the tenant holds a live grant
for into the tenant's event store (`oaap.events.bus` 0.5 §2.12): exactly
once per row, since copy and watermark commit together. Rows nobody holds a
grant for are not copied (Jörg, 2026-11-24) — this journal stays the record.
The MQTT payload on the twin's topics is unchanged. Since the relay runs only
on a node with the broker profile, so does the copy.

### 2.14 The remote reader (0.4, RFC-0033 §6 / D10)

An app on **another node** reads this node's twin live, through a
tunnel (`oaap.net.connector`): the inner node offers its own front door
(`http://gateway:80/twin`), the outer node binds its app to a `via`
destination, and the destination carries the key this section
issues. The app on the outer node never sees the key
(`oaap.net.destinations` 2.3).

Measured before this section existed (2026-09-25, `oaap-test` ↔
`oaap-demo`): the call went through the tunnel and `identity` accepted
the key — and this service refused it, because 0.3 looked every caller
up in the LOCAL instance registry, where a reader on another node is
not. RFC-0033 §6 had expected "no extra work"; this section is the
extra work.

- **Created on the node that holds the data, by its operator:**
  `oaap data twin add-reader <label> --tenant <t> --reads <type>[,<type>…]`.
  It creates the machine principal `remote:<label>` in that tenant,
  records the reader, and issues one key scoped to `oaap.twin`
  (shown once, 90 days by default, at most 365 — RFC-0027 D3). The
  types named MUST be active for that tenant. There is no default:
  a reader reads exactly the types listed.
- **The record** lives next to the instance registry
  (`twin-readers.json` in the reference): label, tenant, types, who
  created it and when. It holds no secret. The service resolves
  `remote:<label>` there exactly as it resolves `instance:<name>` in
  the registry: the principal name comes from `identity`'s verification,
  everything else from a file only the operator writes.
- **Read-only, by construction and said out loud.** A remote reader
  gets one `consumes` binding per listed type and nothing else, so
  §2.6 and §2.4 answer it and §2.5 and §2.7 cannot. Both write routes
  refuse it with their own sentence before they look at bindings.
  Writing across nodes belongs to the owning side (RFC-0031 §3.3,
  RFC-0033 §6: a replica never becomes owner), and is not part of 0.4.
- **Its origin is `remote:<label>`**, wherever an origin is shown.
- `oaap data twin readers` lists them; `oaap data twin remove-reader
  <label>` revokes every key of the principal, deactivates it (principals
  are kept, like keys, for their history) and removes the record — the
  next call is refused by `identity`, and a key issued earlier that
  somehow was not revoked would still be refused here, because the
  record is gone.
- A rehearsal is not involved: the reader is not an instance.

**Measured** (reference 0.1.130, 2026-09-25): `oaap-test` holding the
data and offering `http://gateway:80/twin` through its connector,
`oaap-demo` outer with a `via` destination bound to an app. Through the
tunnel the app got `GET /types`, and a `Firma` object whole; an object
of another type → 403; `POST /objects` and `PUT …/groups/core` → 403
with the read-only sentence; after `remove-reader` the next call → 401
from `identity`.

**Why not a stand-in instance in the registry.** Registering the remote
app as a fake local instance would have worked without a line of code
here, and every other reader of the registry would then have had to
know that one entry does not run on this node. A second name space with
its own file keeps the registry true.

### 2.15 One write rule, two doors (0.5, RFC-0085 amendment A2)

The rules of §2.5/§2.7 -- a group belongs to the origin that created it,
a value repeated unchanged writes nothing, every write appends one
`events` row -- live in one module (`twin_write`) that two callers use:

- the API, for an app's instance credential; the binding check stays at
  this door;
- the **platform's own writer**, the hub's fleet service (RFC-0085 §9,
  amendment A2), with origin `platform:fleet` and the tenant's schema role
  (`/platform-apps/twin-secrets.json`, read-only, as the twin itself). It
  finds its objects by source key under its origin, and it can never write
  a group another origin created -- `owner.*` groups written by people
  stay theirs.

Two corrections came with it, both to match what §2.7 already said: an
**unchanged relation** (same target, same validity) writes nothing --
before, every PUT appended a new relation row; and a PUT that writes
nothing records **no** `events` row (the first PUT of a group still does,
as the group was created). Found 2026-11-14 while building the fleet's
writer, which repeats the same relations every half minute; the
counter-check without the correction is red (`test_fleet_twin.py`).

### 2.16 The twin as an MCP source (0.9, RFC-0118 P6 / D7)

An assistant should see the tenant's objects -- a customer, a project, a
machine -- the way a person in the portal's twin browser sees them, and
nothing more. The twin is not an app instance, so it does not declare
`mcp:` (RFC-0073); the platform names it instead.

**The source.** On a node with the profile `store`, the source list of
every consuming MCP gateway (`mcp_sources: {read: true}`, not a
rehearsal, RFC-0073 D2) names one more source, `twin`
(`app: "oaap.data.twin"`, `channel: "platform"`), with a door and a
discovery door on the gateway's own site like every other source
(RFC-0073 §4, §16). Its `address` is the door as well: the twin takes no
agent key (procedure T), so a call without a person is refused. If an
instance of the same tenant is itself called `twin` and declares a door,
that instance is the source of that name and the platform twin is not
listed -- one name, one source. The gateway treats the twin like any
other source: red until the operator approves tools into a view
(RFC-0065 D9).

**The door.** Exactly the blocks of RFC-0073 (`/verify?act=` resp.
`?discover=` with the gateway's sources key and, at the door, the
person's credential), with these values: roles `admin, keyuser,
tenant_admin, user` (the readers of §2.12), no visibility group, the
gateway's tenant, target `twin:8000`, path `/mcp`. After `forward_auth`
the block **sets** `X-OAAP-Twin-Tenant` to the gateway's tenant id --
overwriting whatever the client sent. That header is the tenant the twin
reads; it never comes from the body. `/mcp` is not under `/twin/*`, so the
public route never reaches it; only these blocks do.

**The service.** `POST /mcp` on `twin`: JSON-RPC over Streamable HTTP,
JSON answers only, no session (the shape of every OAAP app door). Without
`X-OAAP-Twin-Tenant` -- 403. `initialize`, `ping`, `tools/list`,
`prompts/list` and `resources/list` answer anyone the door let through
(the discovery door lets only these through, as the gateway's machine
principal). `tools/call` needs a **person**: `X-OAAP-User` set and not a
machine principal (`instance:`, `remote:`), and one of the reader roles;
otherwise the result is an error sentence (`isError: true`), never data.

| Tool | Arguments | Answer |
|---|---|---|
| `twin_types` | -- | the tenant's active types: `key`, `kind`, `title`, `semantic_iri` where defined |
| `twin_search` | `q` (words in the title), `type` (optional), `offset` | at most 50 objects `{id, type, title, owner}`, ordered by title, merged-away aliases excluded, `more: true` when there is a next page; `q` as §2.6a (every word, `%`/`_` literal) |
| `twin_object` | `id` (`urn:oaap:obj:<uuid>` or the bare uuid), `at` (optional date, §2.8) | as §2.12's object page: header, every group with attributes, relations (each target with its title) and activities, `merged_aliases` |

All three are read-only (`readOnlyHint: true`), and their descriptions
are fixed -- a changed description locks a tool in the gateway until it
is approved again. There is no writing tool: writing into the twin stays
with an app's own credential (§2.5/§2.7) and the portal (§2.12).

What a person may see through the twin is what §2.12 already grants:
every reader of the tenant sees its whole twin. An assistant adds no
reach of its own -- the call is the person's (RFC-0073 §4), and the
gateway's view decides which of the three tools the assistant has at all.

### 2.17 Integration clients and the door `/twin/v1` (0.10, RFC-0120 stage 0)

- **Principal `client:<label>`**: a program outside the platform (a graph viewer, a modelling
  tool, a dashboard), one tenant, made by the operator with
  `oaap data twin add-client <label> --tenant <t> --reads <types> [--days N]`, or by the
  tenant's administration on the portal page *Zugänge → Integration* (RFC-0120 D2): the page
  makes and removes the client through a host job (`twin-client-add` / `twin-client-remove`, own
  tenant only, active types only) and issues its key straight from identity, shown once -- the
  job never carries a key. Its key is scoped `oaap.twin` (§2.2), shown once, at most 365
  days; `remove-client` revokes every key and deactivates the principal. The record
  (`twin-clients.json`: tenant, types, key id, expiry -- no secret) is written by the host only;
  the twin reads it like the readers' file (§2.14). The tenant comes from that record, never from
  the request.
- **The tenant's twin comes with the client** (0.27.1): a tenant with no app carrying a data model
  has no twin schema; making a client makes it (schema, role, secret, tables -- the same function
  an app install calls), before the key is issued. A schema made by hand without its secret is
  repaired the same way. Without a running store nothing is made.
- **Rights:** one `consumes` binding per type it was given. In this version a client **writes
  nothing**: objects, groups and series points answer 403 with a sentence (RFC-0120 stage 3).
- **`GET /twin/v1/types`** -> `{"v": 1, "api": "v1", "caller", "types": [{"key", "kind",
  "title", "access": ["read"|"write"], "semantic_iri"?, "groups"?, "attributes"?,
  "relations"?}]}` -- only the types the caller is bound to; for any twin principal
  (`instance:`, `remote:`, `client:`).
- **`GET /twin/v1/openapi.json`**: OpenAPI 3.1 of the door as this caller sees it (bearer
  scheme, paths, `x-oaap-types`). The app routes `/twin/*` above are unchanged.
- **Keys of platform principals** (`instance:`, `remote:`, `client:`) and keys with a scope that
  names a platform capability (a dot: `oaap.twin`, `oaap.authz…`, `oaap.cases.submit:…`) are
  never issued through the people's key door; only the platform mints them
  (`oaap.core.identity`, RFC-0120 §1.6) -- with one exception: the key of a `client:` of the
  actor's own tenant, scoped exactly `oaap.twin`, role `user` only (D2).
- **For events only** (0.16.5, RFC-0127 D14): `add-client … --events` (portal: "Nur
  Ereignisse") makes a client with no binding at all, `events: true` in its record; it holds
  webhooks (`format: cloudevents` only -- `oaap-v1` is refused for a client that reads nothing)
  and receivers with `events` (`oaap.events.bus` §2.16, §2.17).
- **At the node's external name** (0.16.5, RFC-0127 D15): the generated external sites pass
  `/twin/v1/*` with the same identity check as the node's own address; there the twin admits only
  a `client:` (the gateway's `X-OAAP-Twin-Door: external`), and no bearer is `401` before
  identity. `instance:` and `remote:` keys stay inside the node and the connector.

### 2.18 Reads of the door `/twin/v1` (0.11, RFC-0120 stage 1)

For every twin principal (`instance:`, `remote:`, `client:`), with the caller's bindings (§2.17:
any binding of an object type, active for the tenant, lets it read). A request the caller can fix
answers 400 with a sentence (`{"error"}`); an object that does not exist **or** is of a type the
caller may not read answers 404 alike.

- **The moment `at`** (every read except the feed): a date-time (`2026-11-22T10:00:00Z`) or a date
  (= the end of that day, UTC); default now. A row counts that was **recorded** by then and not
  superseded by then (recorded time, §3.4) and whose **validity** contains that day; an object
  counts that was recorded by then; a merge counts that happened by then and was not undone.
  Every answer names its moment (`at`). Without `at` a relation whose `valid_to` has passed is
  gone (unlike the app routes' unfiltered `current_*` read, §2.6).
- **Visibility:** only objects of the caller's types; a relation appears only when both ends are
  visible (its target is never named otherwise); a merged-away id answers as its canonical
  object (`merged_from`), its groups and relations counted there.
- **`GET /twin/v1/objects?type=&where=&fields=&limit=&cursor=&at=`** -> `{"v", "at", "objects":
  [{"id", "type", "title", "owner", "groups": {g: {"origin", "attributes": {k: value},
  "relations": [{"key", "target"}]}}}], "next"}` ordered by (title, id). `where` (repeatable, at
  most 8, all must hold): `<group>.<attr><op><value>` with op `= != < <= > >=`,
  `<group>.<attr> in a,b` or `<group>.<attr> has`; the attribute must be registered, belong to
  the group where the group type lists its attributes, the value fit its `value_type` (numbers
  compare as numbers, `bool` only with `=`/`!=`/`in`). `fields` names the groups to answer
  (empty: none). `limit` 1..500 (default 100); `next` is an opaque cursor; one page looks at most
  20 000 objects and then answers with a `next` to go on.
- **`GET /twin/v1/objects/{id}?at=`** -- one object in the same shape.
- **`GET /twin/v1/objects/{id}/graph?depth=&relations=&direction=&types=&at=`** -> `{"nodes":
  [{"id", "type", "title", "depth"}], "edges": [{"source", "key", "target", "group"}],
  "truncated"}` -- depth 1..5 (default 2), direction `out|in|both` (default both), `types` the
  node types the walk enters, at most 2000 nodes.
- **`GET /twin/v1/paths?from=&to=&relations=&direction=&max=&length=&at=`** -> up to `max`
  (1..10, default 3) shortest paths of at most `length` hops (1..6), each `{"length", "nodes",
  "edges"}`, plus the nodes' titles.
- **`GET /twin/v1/export?types=&relations=&format=json|graphml&attributes=1|0&at=`** -- nodes and
  edges in one document; JSON with the types' `semantic_iri`, GraphML 1.0 with every attribute as
  `<group>.<attr>`. Attributes whose attribute type says `"personal": true` are left out (RFC-0120
  D10). At most 20 000 nodes (`truncated`).
- **`GET /twin/v1/changes?since=&types=&limit=`** -> `{"changes": [{"id", "at", "kind", "object",
  "type", "group", "origin", "merged_from"?}], "next", "more"}` -- the events (§2.3) of objects of
  the caller's types after the event id `since`, in order; `limit` 1..1000 (default 200);
  `since=now` answers no change and the newest `next`. An event joins the feed 5 seconds after it
  was recorded, so a transaction that took a lower id but committed later is not skipped.
- `GET /twin/v1/openapi.json` (§2.17) describes these paths.
- **Not in this version:** JSON-LD, value events. Limits per client: §2.38. Words, several
  types, alternatives, status, order, count and versions: §2.40, §2.41. Inbound webhooks:
  §2.26. Writing: §2.22-2.25. Periods and series: §2.20, §2.21. Graph walks run over one load of the visible edges (no recursive SQL yet; measured
  with the fleet twin, revisited if they get slow).

### 2.19 Values checked on every door (0.12, RFC-0120 stage 2)

Every write of attributes -- an app's `POST /twin/objects` and `PUT …/groups/{group}`, a person's
group write through the portal, the platform's own writers (fleet, tenant assets) and every period
(§2.20) -- checks each value against its attribute type in `oaap.data.model` **before anything is
written**. One function decides (`twin_values.check` in the reference):

| value_type | accepted | stored |
|---|---|---|
| text | a string | as given |
| int | an integer, or a string of digits | an integer |
| decimal | a number, or a string that is one (`1.5`, `1,5`) | a number |
| bool | `true`/`false`, or those strings | `true`/`false` |
| date | `2026-11-22` | as given |
| datetime | `2026-11-22T10:00:00Z` | as given |
| enum | a string; one of the type's `values` when it lists them | as given |
| ref | `urn:oaap:obj:<uuid>` | as given |

`null` always fits (it clears), and so does an empty string for every type but text (a form's
empty field; the fleet's "none"), stored as `null`. An attribute that is not registered is not
checked. A value that does not fit refuses the **whole** write with 400 and a sentence naming the
attribute and its type -- the other values of that write are not written either. Only the
platform's own writers (origin `platform:…`) are not refused for one bad value: that value is left
out and logged, so one odd reading of one node never stops the fleet's twin. A periodic attribute
(§2.20) in a group write is refused with a sentence pointing to `…/periods`.

**The dates beside a value (0.37).** `valid_from`/`valid_to` of a group or a relation are a date
(`2026-01-31`; a date-time counts as its day), `planned_start`, `planned_end`, `started_at` and
`finished_at` of an activity a date or a date-time; empty means none. Anything else -- also a year
before 1 or after 9999, and `infinity` -- refuses the write like a value of the wrong type. The
database accepts more than its readers can hold, and one such row used to end every read of its
type for the whole tenant. A row that is already there reads as the nearest date there is, so it
can be seen and corrected.

### 2.20 Periodic attributes (0.12, RFC-0120 stage 2, D4)

An attribute type may say **`"periodic": true`** (and a **`"unit"`**, `oaap.data.model` §2.2). Such
an attribute holds **several values side by side**, each for a **period**: a KPI per year or
quarter (CO₂e 2024, CO₂e 2025), not a measurement (that is a series, §2.21). Table `periods` in the
tenant's schema, append-only like every other: `value`, `valid_from` and `valid_to` as
date-times (`valid_to` exclusive), `unit`, `source`, `quality` (`measured`, `calculated`,
`estimated`, `reported`), who and when.

- **Write:** `POST /twin/objects/{id}/groups/{group}/periods` (an app, with `contributes` on the
  object's type, into its own group -- §2.15) and `POST /internal/twin/objects/{id}/groups/{group}/periods`
  (a person through the portal: roles admin, keyuser or tenant_admin, into a tenant group, which
  the first period creates). Body `{"attribute", "value", "valid_from", "valid_to", "unit"?,
  "source"?, "quality"?}`; a **date** as `valid_from` is that day's 00:00 UTC, a date as `valid_to`
  is the **last day the period covers** (2025-01-01 .. 2025-12-31 is the year 2025); without
  `unit` the attribute type's unit is kept. The value is checked (§2.19). Answers 201
  `{"written": true, "period"}`, or 200 with `written: false` when the same period with the same
  value, unit, source and quality is already there.
- **Rules:** periods of one attribute of one object **must not overlap** (409 naming the period
  in the way) -- except that **the same bounds again correct** the period (the old row is
  superseded, never deleted). **`"value": null` withdraws** a period (404 if there is none to
  withdraw). An attribute that is not periodic is refused as a period (400), and the attribute
  must belong to the group when the group type lists its attributes. One event `period.written`
  per write.
- **Read per period:** `GET /twin/v1/objects/{id}/periods?attribute=<group>.<attr>&from=&to=&at=`
  (a client, §2.18), `GET /twin/objects/{id}/periods` (an app with any binding on the type),
  `GET /internal/twin/objects/{id}/periods` (a person) -> `{"object", "periods": [{"group",
  "attribute", "value", "valid_from", "valid_to", "unit", "source", "quality", "recorded_at",
  "recorded_by"}]}`, oldest first, withdrawn ones left out. `from`/`to` keep the periods that
  overlap that window; `at` answers as recorded then (a correction made later is not yet there).
- **Read as the object's value:** in every object read (§2.18, `GET /twin/objects/{id}`, the
  portal, the MCP door) a periodic attribute's value is that of the period that **contains the
  moment** -- or, if none does, of the **latest period that ended before it** (the last known
  value), with its bounds: on `/twin/v1` under the group's `periods`, elsewhere next to the value
  (`"periodic": true`, `valid_from`, `valid_to`, `unit`, …). Filters (`where`, §2.18) compare
  that value. A period that begins later never counts.
- **`at` stays both axes** (§2.18): an object recorded today does not exist at `at=2024-07-01`.
  To read the value of a past period as it is known today, read the periods with `from`/`to`.
  The portal's date (a validity day, §2.12) picks the period of that day.

### 2.21 Series for persons and clients (0.12, RFC-0120 stage 2)

The time series of `oaap.data.timeseries` (until now reachable for app keys only) are read by:

- **integration clients** -- `GET /twin/v1/series?object=`, `GET /twin/v1/series/{id}/range?from=&to=&step=`,
  `GET /twin/v1/series/{id}/latest`; only series of objects of a type the client may read; any
  other answers 404 like a missing one;
- **persons** through the portal -- `GET /internal/twin/series?object=` and
  `GET /internal/twin/series/{id}/range`; a person reads the tenant's whole twin (§2.12). The
  object page draws each number series (at most eight) as a line with its min-max band over 24
  hours, 7 days, 30 days or a year.

A tenant without time series answers 409 (the client) or shows none (the portal). Writing series
stays with apps (RFC-0086).

### 2.22 Clients that write (0.13, RFC-0120 stage 3)

An integration client's record (`twin-clients.json`, written by the host only) carries, besides
`reads`, **`writes`** -- the object types it creates objects of (as owner) and writes its own
groups on -- and **`models: true`** -- it may create types of its tenant (§2.23, RFC-0120 D8). A
modelling client is owner of every object type it created itself, without the operator naming
it again. The tenant admin sets both on *Zugänge -> Integration* (fields *Schreibt*,
*Modelliert*); the operator with `oaap data twin add-client <label> --tenant <t> [--reads]
[--writes] [--models]`.

- The **origin** of everything a client writes is `client:<label>`. The twin's write rule holds
  unchanged (§2.15): a group belongs to the origin that created it; a group a person (`tenant`),
  an app or the platform created is refused with 403 and a sentence naming its owner. **This is
  the sync rule: nobody overwrites anybody.**
- A client writes -- and, since 0.34, reads -- **only through `/twin/v1`**; the app routes
  (`/twin/types`, `/twin/objects`, `/twin/series`, `/twin/points`) refuse it (403) with a sentence
  pointing there: they know no share (§2.29). Writing series stays with apps.
- **A call carries at most 8 MB (0.35)** -- on every route of the twin, whoever calls; the gateway
  holds the same limit on `/twin/*` and, at the node's external name, on `/twin/v1/*`. Counted
  while the body is read, so a call without a `Content-Length` is bounded too. The MCP face and an
  inbound delivery keep their 1 MB.
- A client's group write is stricter than an app's: the group type must be registered, active
  for the tenant and attached to the object's type; attributes and relations only from the group
  type's lists; a relation's target is named by id or by the client's own key and must be an
  object the client may read. Every value is checked (§2.19).
- Every write answers JSON; a refusal is `{"error": "<sentence>"}` with 400, 403, 404 or 409, and
  nothing of the call is written.

### 2.23 Types of the tenant (0.13, RFC-0120 D8, D9)

`POST /twin/v1/types` (client with `models`) `{"object_type"?: {"key", "title", "title_plural"?,
"semantic_id"?}, "on"?: <object type>, "groups": [{"key", "title", "attributes": [{"key", "title",
"value_type", "values"?, "unit"?, "periodic"?, "personal"?}], "relations": [{"key", "title", "to",
"title_inverse"?}]}]}`:

- The object type is registered as **`t.<tenant label>.<key>`** (D9) with origin
  `tenant:<tenant-id>` and `created_by` = the client. Without `object_type`, the groups go `on` an
  object type the client may write.
- Attribute, relation and group keys stay node-wide (an attribute key has no dots, §2.5). A key
  already registered with the **same meaning** is **reused** (attribute: `value_type`, `values`,
  `unit`, `periodic`; relation: `from`, `to`); with another meaning it is refused (409). A
  relation's `to` may name a type of the same body by its short key.
- **Additive only** (`oaap.data.model` §2.5): a group type of this tenant that this client created
  may gain attributes and relations; nothing is removed or changed. A group type made by someone
  else is not changed (403).
- The same body again registers nothing: 200 `{"created": [], "unchanged": [...]}`; 201 when
  something was registered. One event `type.created`.

### 2.24 Upsert, batches, retire (0.13, RFC-0120 stage 3)

- **Upsert by the client's own key:** `PUT /twin/v1/objects/by-key/{key}` `{"type", "title",
  "groups": {<group>: {"attributes", "relations": [{"key", "target" | "target_key"}]}}}` finds the
  object the client knows as `{key}` (`source_keys`, origin `client:<label>`) or creates it (owner
  of the type needed; the first group is the owner's core group) -> `{"id", "created", "written",
  "renamed"}`, 201 when created, 200 otherwise. The same call twice makes one object; two calls
  at once with the same key too (a lock per key). `GET /twin/v1/objects/by-key/{key}` reads it.
  A key is the client's own: another client's key `APP-1` is another object.
- **Rename:** a new `title` from the owner renames; the old title is kept in `renames`, so a read
  with an earlier `at` answers the title of then. Another origin's title is refused.
- **Groups and periods:** `PUT /twin/v1/objects/{id}/groups/{group}`,
  `POST /twin/v1/objects/{id}/groups/{group}/periods` (§2.20) -- into the client's own groups.
- **Batch:** `POST /twin/v1/batch {"id", "operations": [...]}` -- up to 500 operations `upsert`
  (as above, with `key`), `group`, `period`, `retire` (each naming its object by `object` or by
  the client's `key`, so a later operation can use an object an earlier one created) in **one
  transaction, all or nothing**: one bad operation answers its number and sentence and nothing
  is written. The answer is kept under `(client, id)`; **the same id again answers it with
  `"replayed": true` and writes nothing**.
- **Retire:** `POST /twin/v1/objects/{id}/retire {"reason"?}` -- only the owner. The object stays
  in the history (a read with an earlier `at` sees it), leaves **every current read** (the door's
  lists, export, graph, paths; an app's and a person's reads; the MCP door) and is never written
  again (409). Retiring twice writes nothing. A relation ends as before, with `valid_to`. Erasure
  stays RFC-0090. Events `object.retired`, `object.renamed`.

### 2.25 Webhooks (0.13, RFC-0120 stage 3, D6)

A client registers a URL and gets every change it may read posted there -- the same entries the
change feed answers (§2.18: id, at, kind, object, type, group, origin; no values, so D10 holds):

- `POST /twin/v1/webhooks {"url", "types"?, "kinds"?, "own"?}` -> 201 with an id and the
  **secret, shown once**; `GET /twin/v1/webhooks` (state, delivered, failures, last answer; never
  the secret); `DELETE /twin/v1/webhooks/{id}`; `POST /twin/v1/webhooks/{id}/resume`. At most
  five per client. `types` narrows to some of its types, `kinds` to some of `object.created`,
  `group.written`, `period.written`, `object.retired`, `object.renamed`, `object.merged`,
  `object.unmerged`. The client's own writes are left out unless `own: true`.
- **Delivery** (the service `hooks`, the twin's image): `POST <url>` with `{"hook", "events": [...]
  (at most 50, oldest first), "next"}`, header **`X-OAAP-Signature: t=<unix seconds>,v1=<hex>`**,
  `<hex>` = HMAC-SHA256 with the secret over `<t>.<body>`; the receiver recomputes it and refuses
  an old `t`. The cursor moves only after a 2xx: **in order, at least once** -- a receiver
  deduplicates by event id; a sync that lost one reads the change feed from `next`. An event is
  posted once it is 5 seconds old (the feed's settling) -- measured 7 s from a person's save to
  the receiver.
- **Retries:** a failure waits 2^n seconds (at most an hour); after 10 failures in a row the
  webhook **stops** -- the client's list and the tenant admin's page *Integration* show it with
  the last answer; `resume` delivers everything from where it stopped.
- **Only to the internet:** `https`; no user or password in the URL; never a name of the
  platform's network or a private, loopback or link-local address -- checked at registration and
  again before every connection, which goes to the checked address (no second lookup), no
  redirect followed. The operator may name exceptions (`OAAP_TWIN_HOOK_ALLOW`, host names or
  addresses, e.g. a test receiver in the LAN; `http` allowed for them).
- **A closed tenant** (RFC-0068) registers none (409) and posts none -- its webhooks wait.
  "Only to destinations it has bound" is not built.
- The client's **current** rights decide at each delivery; a removed client's webhooks stop.
- **One receiver holds up no other (0.35).** A delivery ends after 15 seconds in all, however slowly
  the answer trickles (5 seconds for one step), and counts as a failure. A tenant's webhooks get
  30 seconds a round; the next round goes on behind the last one served. Whatever goes wrong with
  one webhook is counted there -- the others, and the other tenants, are served. A host no name can
  have (an empty label, one over 63 characters) is refused at registration (`400`).

### 2.26 Inbound webhooks: receivers with a mapping (0.14, RFC-0120 D13)

A system that only speaks webhooks (a modelling tool, a ticket system, an IoT or SaaS platform)
pushes its changes into the twin. It holds no OAAP key: it posts to a **receiver** of an
integration client, signed with the receiver's secret, and a **mapping** turns the payload into
the operations of a batch (§2.24). They run under the client's rights, with the client's origin,
in one transaction -- the same write rule as the client's own writes; nothing new may write.

- **Registering** (the client's key, i.e. the tenant admin who holds it):
  `POST /twin/v1/receivers {"name", "signature"?, "mapping"}` -> 201 with the receiver's
  **URL** `/twin/v1/inbound/<client>/<name>` and its **secret, shown once**;
  `GET /twin/v1/receivers` (state, received, written, refused, last answer, the mapping; never the
  secret); `PUT /twin/v1/receivers/{name} {"signature"?, "mapping"}` replaces the mapping and keeps
  the secret; `DELETE /twin/v1/receivers/{name}`. A name is `[a-z0-9][a-z0-9-]{0,38}`; at most
  five per client; a mapping at most 16 KB. A client without `writes` or `models` registers none
  (403). The tenant admin's page *Integration* lists every receiver of the tenant's clients with
  its state.
- **Signature** (`signature.scheme`), checked before anything is read:
  - `oaap` (default): `X-OAAP-Signature: t=<unix seconds>,v1=<hex>`, HMAC-SHA256 over `<t>.<body>`
    -- the outbound form (§2.25); a `t` older than 5 minutes fails;
  - `hmac-sha256`: the header `signature.header` carries `<signature.prefix><hex>`, HMAC-SHA256
    over the raw body (the form GitHub, Gitea/Forgejo and many SaaS use, e.g. header
    `X-Hub-Signature-256`, prefix `sha256=`); no time stamp -- a replay writes nothing because of
    the delivery id;
  - `token`: the header `signature.header` carries the secret itself (systems that can only send
    a fixed header). Weakest; named.
  Every comparison is constant-time. A failed check answers 401 and counts as `refused`; nothing
  else is recorded.
- **The mapping** (JSON, no code, nothing fetched):

  ```json
  {"id": {"header": "X-Delivery"},
   "items": "data.changes",
   "rules": [
     {"when": {"$.event": ["created", "updated"]},
      "upsert": {"key": "id", "type": "t.werk.Application", "title": "name",
                 "groups": {"ea.app": {"attributes": {"appName": "name", "cost": "cost.amount",
                                                      "criticality": {"value": "low"}},
                                       "relations": [{"key": "dependsOn",
                                                      "target_key": "parent"}]}}}},
     {"when": {"$.event": "deleted"}, "retire": {"key": "id", "reason": {"value": "deleted"}}}]}
  ```

  - A **path** is a dotted string into the current item (`cost.amount`, `tags.0`); a path that
    starts with `$.` reads from the body's root (the envelope). `{"value": x}` is a constant.
  - `items` (a path from the root) names the list the body carries; each element is one item.
    Without it the body is one item; an object at the path is one item.
  - `rules` (at most 20) are tried in order per item; the **first whose `when` holds** makes the
    item's operation. `when` maps paths to a value or a list of values, all must hold; without
    `when` a rule always holds. An item no rule takes is **skipped** and counted.
  - `upsert` makes the batch operation `upsert` (§2.24): `key` (a path, required), `type` and the
    group keys are **literal** -- what a mapping may write is visible in the mapping, never taken
    from a payload; `title` and every attribute are a path or a constant, `relations` name their
    target by the client's own key (`target_key`, a path). A path that finds nothing leaves its
    attribute out (it is not written as empty); a key that finds nothing refuses the delivery.
  - `retire` makes `retire` with `key` and `reason`.
  - Checked at registration: the shape, the keys' syntax, and that every `type` is one the client
    writes now. The client's **current** rights decide again at every delivery.
- **The delivery id** makes a retry harmless: `id` is a path or `{"header": ...}`; without it the
  hash of the body. The batch runs under `in:<receiver>:<hash of the id>` -- **the same delivery
  again answers `replayed` and writes nothing** (§2.24).
- **Answer to the sender:** 200 `{"batch", "replayed", "operations", "skipped"}` (all skipped:
  200 with `operations: 0`, nothing recorded); 400 not a JSON body; 401 the signature; 404 no such
  client or receiver (one answer for both); 413 a body over 1 MB; 429 more than the minute allows (below); **422** the mapping or the write
  rule refused it -- the sentence names the item and the operation, **nothing of the delivery is
  written**, the receiver keeps it as its last answer. More than 500 operations from one delivery
  -> 422.
- **Not for a closed tenant's sake:** a receiver takes data in, it sends nothing out, so RFC-0068
  does not stop it.
- **As many as the client may call (0.36).** The client's calls a minute (`rate`, 120 unless the
  operator set another; RFC-0147 D7) also bound what its receivers take together, in a budget of
  its own: a sender that hammers does not lock the client's key out. A signed delivery counts one;
  one with CloudEvents (`oaap.events.bus` §2.16) counts one per event. A delivery is refused when
  the ones before it used the minute up, so one with more events than the limit still passes and
  the next waits: 429 with a sentence and `Retry-After`, nothing written, kept as the receiver's
  last answer. A request whose signature fails does not count -- a stranger could use the minute
  up otherwise.
- The route `/twin/v1/inbound/*` is the one part of `/twin/*` the gateway passes **without**
  verifying a key: it strips every identity header, and the twin trusts only the signature.

### 2.27 Status as a declared transition (0.15, RFC-0120 stage 4, D7)

An object may have a **status** -- `planned -> active -> retired`, `open -> in_work -> done` --
when its object type **declares** one in the registry (`oaap.data.model` 0.5 §2.11). The status
is not an attribute: it changes only along a declared transition, every change is appended with
who, when and why, and every change is an event. The table `states` keeps its relay meaning
(§2.13); this is called **status** (D7).

- **The declaration** (on the object type): `"status": {"values": [...], "initial"?,
  "transitions": [{"from", "to", "by"?}]}`. `values` are 1..50 keys `[a-z][a-z0-9_]{0,39}`;
  `initial` is one of them (default: the first) -- the status of an object nobody changed yet;
  a transition names two different values; `by` is a subset of `owner` (the object's owner
  origin), `writers` (an app or client that may write the type), `persons` (a person who may
  write the tenant's groups: admin, keyuser, tenant_admin). Without `by`, all three may.
  - A modelling client declares it with its type: `POST /twin/v1/types {"object_type": {"key",
    ..., "status": {...}}}` (§2.23). On a type it created, the same call **adds** values and
    transitions; it never removes one, never changes `initial` or a transition's `by` (409).
  - An app declares it in its manifest's `data_model.object_types` (`oaap.data.model` §2.2).
  - A type without a declaration has no status; its objects answer none.
- **Changing it:** `POST /twin/v1/objects/{id}/status {"to", "reason"?}` (a client),
  `POST /internal/twin/objects/{id}/status` (a person, the portal's object page), a batch
  operation `{"op": "status", "object" | "key", "to", "reason"?}` (§2.24), and a rule
  `"status": {"key", "to", "reason"?}` in an inbound mapping (§2.26; `to` a path or a constant).
  Checked in this order, each with its sentence:
  - the type declares no status -> 409; `to` is not one of its values -> 400;
  - the object is retired -> 409 (§2.24);
  - `to` is the current status -> 200 `{"written": false}`, nothing appended, no event;
  - no declared transition from the current status to `to` -> **409, naming the values that are
    allowed from here**;
  - the transition's `by` does not include the caller -> 403, naming who may.
  Otherwise one row is appended (`statuses`: from, to, reason, origin, recorded_by, recorded_at --
  append-only like every twin table) -> `{"id", "from", "to", "at", "written": true}`.
- **Reading it:** the object read of the door (`GET /twin/v1/objects/{id}`) and of the portal
  carry `"status": {"value", "since", "by"}` (`since` and `by` empty while it is still the
  initial one); `?at=` answers the status of then. `GET /twin/v1/objects/{id}/status[?at=]` adds
  the **history**, newest first. The portal's object page shows the status, a form with the
  values a person may go to from here, and the history.
- **Events:** each change records `status.changed` (§2.18's change feed and §2.25's webhooks
  carry it with `"status": {"from", "to"}`; a webhook may name the kind). The relay publishes it
  on **`oaap/<tenant>/<type>/<object>/status`** (retained) with from, to, origin and reason --
  values a subscriber needs without reading back; a status is not personal data (D10 holds).
- **Not in this version:** writing a status through an app's own routes (`/twin/objects`);
  declaring a status in the portal's form *Typ anlegen*; status by MCP
  tool (stage 5).

### 2.28 Writing MCP tools (0.16, RFC-0120 stage 5)

The twin's MCP source (§2.16) gets three **writing** tools. They act **as the signed-in person**
with exactly the person's rights on the portal's object page -- never as an app or a client:

| Tool | What | The portal's equivalent |
|---|---|---|
| `twin_set_group` | `{id, group, attributes}` -- values into a **tenant group** (origin `tenant`) of the object; the group is created when the tenant has none yet | *Speichern* in a tenant group |
| `twin_add_period` | `{id, group, attribute, value, valid_from, valid_to, unit?, source?, quality?}` -- one period of a periodic attribute in a tenant group (§2.20) | *Werte mit Zeitraum* |
| `twin_set_status` | `{id, to, reason?}` -- a status change along a declared transition, as `persons` (§2.27) | the status card |

- Each carries `readOnlyHint: false` (`destructiveHint: false`, `idempotentHint: true` for the
  first two -- the same values again write nothing). A gateway therefore treats them as
  **writing**: none is in a view until a tenant admin approves it (`oaap.ai.mcp-gateway`), and in
  the chat the person **confirms every call** before it runs (`oaap.ai.assistants` §2).
- **Who:** a person with a writing role (admin, keyuser, tenant_admin -- the roles of the
  portal's group write); every other caller gets a sentence (`isError`), the same as a reader
  without a role. The discovery door lists them; it never calls them.
- **The same rules, one implementation:** the tool calls the function the portal's route calls
  -- the group type must be active for the tenant and attach to the object's type; a group
  another origin owns is refused naming its owner; values are checked (§2.19); a retired object
  is not written (409); a transition not declared is refused naming the allowed ones. Every
  refusal is a sentence the assistant can read back to the person.
- **Audited** like a write in the portal: origin `tenant`, `recorded_by` the sign-in name, the
  event's origin `tenant:<sign-in name>` -- the change feed and webhooks see who it was. The
  gateway records the call and its confirmation in its own usage log.
- **Not offered:** creating objects, relations of their own and series points (`twin_create_object`,
  `twin_relate`, `twin_add_points` in RFC-0120 §4.8) -- a person cannot do them on the portal
  either; they follow when the portal can.
- The source's `instructions` say which tools write and that the assistant says beforehand what
  it will write. Version of the source: 0.16.

### 2.29 A partner's share: a client scoped to a subtree (0.17, RFC-0145 stage 1)

A **share** is an integration client (§2.17) whose record in
`twin-clients.json` carries a `share`:

```json
{"tenant": "<id>", "reads": ["t.prov.Knoten"],
 "share": {"root": "<uuid>", "relations": ["hasPart"], "groups": ["stock.loc"],
           "personal": {"contactEmail": "Ansprechpartner des Kunden, Vertrag §3"},
           "ended": null}}
```

- **Scope.** An object is in the share at a moment when it is the root, or
  the target of a listed relation from an object in the share, valid on that
  day, and of a type the client reads. An object of another type ends the
  way down. A merged-away id counts as its canonical object (as the tree,
  §2.10). `ended` set: the scope is empty.
- **One decision.** `in_share(conn, share, ids, at)` (`twin_share.py`)
  decides for every read of §2.18 -- `objects`, `objects/{id}` with
  `status`, `periods`, `graph`, `paths`, `export` (JSON, GraphML) --
  through the snapshot every read builds, for the time series (§2.21)
  before the series is asked, and for the change feed and every webhook
  (§2.25) through the one function that reads the feed. An object outside
  answers as one of a type the key may not read (`404`); an edge or a
  relation shows only when both ends are inside.
- **Groups and personal attributes.** Without `groups` every group, with it
  only those; an attribute marked `personal` leaves only when `personal`
  names it -- on every read, the export included (RFC-0145 D3). Since 0.19
  `personal` is `{key: reason}`: a personal attribute leaves only by name
  and with a reason of 8 to 200 characters; the list of 0.17 (names without
  reasons) is still read, with empty reasons. An export without a share
  still leaves every personal attribute out.
- **What a share's answers leave out (0.34).** The same rule holds where a
  read does not answer whole groups: `periods` lists only the share's groups
  and no personal attribute it does not name, and leaves out `recorded_by`;
  `status` leaves out `recorded_by` and `reason` of every change; `graph`,
  `paths` and `export` show an edge only when its group is one of the
  share's -- so a share that names `groups` must name the group that carries
  its relations, or its partner reads the objects without the tree; `types`
  names only the share's groups; the feed and the webhooks leave out
  `group.written` and `period.written` of another group, and any other entry
  answers `group: null` instead of its name. The share still decides its
  scope along its relations, whatever group carries them.
- **The present is kept.** The scope now is held in `share_members`; it is
  walked again (level by level, §2.10) only when an event of one of the
  share's types, a merge or an unmerge came after the last check. A read
  with `at` in the past builds the scope from the relations as they were
  recorded then -- the snapshot every read builds -- so a relation that
  ended and was written again since counts as it was (reference 0.1.463).
- **Leaving and coming back.** When the scope differs from the last check,
  `share_feed` keeps one `share.left` or `share.entered` per object at the
  position of the newest event at that check. `GET /twin/v1/changes`
  answers them in order between the events, with `id` = that position, a
  `seq` of their own (deduplicate these by `seq`), `origin: "share"`, no
  type and no group -- again on a second read from the same cursor (at
  least once). The first check of a share records the scope without
  entries: the partner's first load is the export. Webhooks in `oaap-v1`
  carry them; in `cloudevents` (§2.15 of `oaap.events.bus`) they have no
  event type yet and a share's webhook gets no bus events.
- **A share reads only.** `add-client` refuses `--share-root` together with
  `--writes`, `--models` or `--events`, and without `--reads`; the root is
  an object id, `--share-relations` names at least one relation. Since 0.35
  the door says so too: of the writes of `/twin/v1` a share has its webhooks
  (the partner's bell), every other -- types, objects, groups, periods,
  status, batch, receivers -- is `403`; a receiver a share registered before
  takes nothing (`404`).
- **Groups and time series (0.35).** A series stands beside the groups, so a
  share's `groups` cannot name one. A share **with** `groups` therefore hands
  over none: `/twin/v1/series?object=` answers an empty list with a `note`,
  a series' values `404`. A share without `groups` hands over every group and
  every series of its objects, as before.
- **Made** by `sudo oaap data twin add-client <label> --tenant <t> --reads
  <types> --share-root <id> --share-relations <keys> [--share-groups
  <keys>] [--share-personal 'key=reason; key2=reason']`, or by the tenant
  admin on the portal's page *Integration* (one line `key = reason` each),
  section *Freigaben für Partner* (a job, as for every client); the key is
  issued there as for every client. `GET /internal/twin/shares` (tenant
  admin, `admin`, `server_admin`) answers each share with its root, the
  root's title, relations, types, groups, the personal attributes it names
  with their reasons (0.19) and the scope's size now.

### 2.30 The incoming share: a read-only replica at the partner (0.18, RFC-0145 stage 2)

The partner's side of §2.29. A share reaches the partner's platform by a
**coupling of kind `twin-share`** (RFC-0136, `oaap.core.portal` *Integration*):
a platform-key ticket for the share's client `client:<label>`, role `user`,
scoped `oaap.twin`, that says before redemption what is shared (root and its
title, relations, types, groups, the personal attributes with their reasons
since 0.19) and the twin's address
(`twin`: `<place>/twin/v1`). It carries no browser link: identity refuses to
redeem it by link (`GET` and `POST` answer `400` with a sentence) -- the key
would be shown to a person. The partner's tenant admin pastes the ticket on
the page *Integration → Eingehende Freigaben*; the portal posts the code to the
ticket's `redeem` (trusting only the ticket's `ca` for a non-public address)
and hands the answer to its twin; the key is neither shown nor logged.

- **`GET /twin/v1/model`** (every caller of §2.18): the object types it reads,
  the group types it may meet on them with their attribute definitions, and
  the relation types between them; a group or relation bound to a type the
  caller does not read is left out; a share answers only its groups and no
  personal attribute it does not name, and (0.19) `personal: {key: reason}`
  for the personal attributes it sends.
- **`share_in`** (one row per incoming share in the partner's twin): label,
  the provider's address and principal, what the ticket showed, the key (read
  by the puller only, answered by no route), the feed cursor, state (`new`,
  `live`, `refused`), the doorbell, counts, the last error; since 0.19
  `personal` (the model's `personal`, written at every load) and `ended_at`.
  `share_in_left` marks replica objects that left the scope.
- **The puller** runs in the `hooks` service, per tenant (nothing while the
  tenant's outbound traffic is closed, RFC-0068); it reaches the provider over
  https only, every address checked to lie on the internet as for a webhook
  (`OAAP_TWIN_HOOK_ALLOW` the exception), no redirect followed.
  - *First load:* the cursor first (`changes?since=now`), then `model` and
    `export`; the replica's types are registered (`twin_sync.create_types`,
    origin `tenant:<partner>`, made by `share:<label>`): the object type
    `t.prov.Knoten` as `t.<tenant>.<Label>Knoten`; a group per type it is met
    on, `<ns>.<type>.<group>`; a relation per pair of types,
    `<ns><Source><Relation><Target>` (`ns` = `s` + tenant + label; group and
    relation types are node-wide and attach to one type, one pair). An
    attribute key is reused when its meaning is the same, otherwise the share
    is refused with the registry's sentence. Objects are upserted under the
    origin `share:<label>` with the provider's id as source key, in
    transactions of 500; then the relations. A periodic attribute is not
    copied yet.
  - *Then:* `changes?since=<cursor>` page by page; the changed objects are read
    one by one (`objects/{id}`) and written, more than 200 at once read the
    export again; a relation the provider no longer has ends today in the
    replica. `share.left` (or `404` for an object read again) marks the object
    in `share_in_left` -- it stays as it was, and the relation that led to it
    ends with its parent's next write; `share.entered` takes the mark away;
    `object.retired` retires the replica object. The cursor moves only after
    the replica's transaction committed; the same change read twice writes
    nothing.
  - *Writing:* the first load into an empty replica writes the same rows and
    events as the door in a few statements, the door's checks made once per
    group type and attribute type; the export read again into a filled replica
    sends only objects whose title, groups, values or relations differ through
    the door -- the rest writes nothing and costs nothing. The replica's types
    are registered whole (the tenant's role may add to the registry, never
    change a row): a group the provider later widens is a sentence on the page,
    not a changed registry row.
  - *When:* every 15 minutes (`OAAP_SHARE_POLL_S`), or at once when the
    doorbell rang: at the first load the puller registers a webhook of the
    share (§2.25) pointing at `<partner place>/twin/v1/inbound/share/<tenant
    id>/<id>`; a post there whose `X-OAAP-Signature` fits the webhook's secret
    marks the share due. The route takes no key (the gateway's inbound block)
    and reads nothing of the body beyond the signature.
  - *Bounded (0.35):* the provider's answers are foreign input. One read has
    300 seconds of waiting for the provider and 256 MB over all its calls, and
    at most 100 pages of the feed (the next read goes on from there); `more`
    with a `next` that does not advance is a failure. An answer of the wrong
    form is a failure with a sentence at the share, never the end of the
    service. After a failure the share waits 60 seconds, or four times as
    long as the read took; a ring does not shorten that. Incoming shares are
    read beside the webhooks, so a slow provider delays none of them.
  - *Refused:* `401`/`403` from the provider ends the reading: state `refused`
    with the sentence on the page; nothing more is read until the tenant admin
    asks again (`POST /internal/twin/incoming/{id}/again`).
  - *The end (0.19, RFC-0145 D6):* the first refusal stamps `ended_at` (a
    second keeps the first date). The replica stays as it was and receives
    nothing more; the page says *Freigabe beendet am …*. A later successful
    read (the provider issued a new coupling for the same share, the admin
    asked again) clears `ended_at`. Without a doorbell after the end -- the
    provider's webhook stops with its client -- the partner notices at its
    next regular read, within 15 minutes.
- **A replica object says what it is (0.19).** The person-facing object read
  (`/internal/twin/objects/{id}`) and `/twin/objects/{id}` answer, for an
  object whose owner origin is `share:<label>`, `replica: {share, address,
  personal: {key: reason}, ended_at}`; the portal's object page shows it
  (the provider, the personal attributes with their reasons, the end).
- **Read-only.** An object whose owner origin is `share:<label>` is changed by
  that origin alone: a group write, a new group, a period, a status change and a
  merge by any other origin are refused (`409`) with a sentence naming the
  incoming share; the partner relates its own objects **to** replica objects.
- **The page.** `GET /internal/twin/incoming` (tenant admin, `admin`,
  `server_admin`) lists each incoming share with what the ticket showed, state,
  objects, objects that left, last read, the last error, the personal
  attributes with their reasons and `ended_at` (0.19) -- never the key or the
  doorbell's secret; `POST /internal/twin/incoming` takes a redeemed share from
  the portal.
- **An erasure reaches the replica (0.20, §2.31).** `object.erased` in the
  share's feed erases the copy whole, before anything else of the same read,
  with the partner twin's own trace (by `share:<label>`, reason *beim Anbieter
  gelöscht*) and its own `object.erased`. Once the share has ended
  (`ended_at`), the partner's `tenant_admin` may erase a copy by hand; while
  it is live that is refused (`409`) -- the next read would bring it back.

### 2.31 Erasure (0.20, RFC-0090 §6 and D6)

The one place rows of twin data are deleted. Distinct from retiring (§2.23,
the object stays in the history): the details are not kept anywhere the
platform controls.

- **Who.** A person with `tenant_admin` erases objects of their tenant's twin;
  an object whose owner origin is `platform:*` only a person with
  `server_admin`; a replica object (§2.30) only after its share ended. The
  operator on the node erases any object with `oaap data twin erase <object>
  --tenant <t>` (recorded as `operator:<user>`).
- **Always explicit.** `GET /internal/twin/objects/{id}/erase` answers the
  preview -- title, type, owner, rows per table, objects merged into it, time
  series, rows of other objects pointing at it, the shares holding it --
  `shares_live` (their client exists: the partner erases too) and
  `shares_ended` (client removed: the partner hears nothing, its copy
  stays; 0.1.472) -- `allowed` and `why` -- counts only, never a value. `POST` with `confirm`
  (the title, typed exactly; runs of whitespace count as one), `reason`
  (8-200 characters, no names -- the trace keeps it) and `whole`; anything
  else is `409`/`400` and erases nothing. The CLI without `--confirm` prints
  the preview. An alias id erases its canonical object.
- **What goes.** For the object and every object merged into it: its groups
  with every attribute, relation, activity and period row (the whole
  history), its events (an earlier `object.erased` excepted), the relay's
  `states`, its statuses and old titles, its copies in the event store
  (`bus_events`), its time series with all points. With `whole` also the
  hull: the object row, its source keys, its merges, its retirement, and the
  relations and activities of other objects that point at it. Without
  `whole` the hull stays -- id, type, title, source keys, the relations of
  other objects to it (RFC-0090 §5) -- and so does a retirement.
- **The trace.** One row in `erasures`: when, by whom, origin, type, number
  of objects, rows and series, whole or hull, the reason. Never a title, a
  key or a value. `GET /internal/twin/erasures` (`tenant_admin`,
  `server_admin`) and `oaap data twin erasures --tenant <t>` read it; the
  time-series audit records only the number of series and points.
- **The event.** One `object.erased` row in `events`, carrying the type in
  `events.type_key` since the object row may be gone. The change feed
  (§2.18) answers it with the type; webhooks deliver it, in CloudEvents as
  `oaap.twin.object.erased.v1` (data: type and origin only). A share whose
  scope held the object gets `object.erased` in its own feed at the event's
  position (§2.29) -- whatever the scope says afterwards -- and hears of it
  only there.
- **Retained messages.** The relay publishes nothing retained for
  `object.erased`; it empties (zero-length retained publish) the object's
  own topic, its `status` topic and each of its groups' topics, from
  `erasure_clear`, before moving its watermark past the erasure, and deletes
  that row once done. A snapshot read before an erasure and written after it
  is dropped (the relay writes `states` and event-store copies only while
  their event still exists).
- **What erasure cannot reach, said plainly** (the portal's page says it):
  backups made before the erasure keep the object until they expire; an
  archive the vault already pulled is out of the node's reach; what a client
  or partner copied is theirs -- a partner through a live share erases it
  with the provider (§2.30), a partner whose share has ended hears of it by
  a note to its bell while the path is open (0.21, §2.31a).
- **Not part of 0.20:** persons erased with a user (RFC-0088 D3), erasure up
  the chain to the hub (RFC-0090 D9), hull and archive by time (RFC-0090 §5).

### 2.31a The erasure note after a share's end (0.21, RFC-0145 §13)

After a share's end its key is revoked and its feed unread; the doorbell's
secret is the one thing both sides still hold.

- **The path.** A share's webhook (§2.25, the partner's bell) keeps its URL
  and secret when the client is removed: the `hooks` service stops it and
  stamps `webhooks.ended_at`. The path is open until the partner answers
  `410` or the provider's `tenant_admin` closes it
  (`POST /internal/twin/erasure-paths/{hook}/close` with the share's name
  typed, the portal's page *Löschungen im Zwilling*, `oaap data twin
  erasures --tenant <t> --close-path <hook>`; `notes_closed_at`, the reason
  in `notes_closed_why`). A webhook stopped for a removed client before
  0.21 is dated from `stopped_at` by the schema's care. There is no fixed period (D11), and the partner
  cannot switch the notes off (D12).
- **The outbox.** In the erasure's transaction one row per webhook of every
  share that held the object and whose path is open goes into
  `erasure_notes` (event, webhook, share, object id). The `hooks` service
  decides at delivery:
  - **live share** (client present): the feed carries the erasure; the row is
    done (`feed`) once the webhook's cursor has passed the event;
  - **ended share**: one POST per webhook with up to 200 ids,
    `{"kind": "share.erased", "share": "<label>", "ids": [...], "at": "<time>"}`
    -- ids only, no type, title, key, value or reason (D13) -- signed
    `X-OAAP-Signature` with the webhook's secret, with the address checks and
    backoff of §2.25; `2xx` -> `sent` with the partner's `{erased, unknown}`;
    `410` -> `gone`, the path closes; after 10 failures `given_up`;
  - path closed or webhook removed: `closed`.
  A row's object id is dropped in every final state.
- **The partner.** Its bell route (`/twin/v1/inbound/share/<tenant>/<id>`)
  takes `share.erased` only for an incoming share with `ended_at` set:
  signature with `bell_secret` and a fresh `t`, else `401`; a live share
  `409` (its feed carries erasures); malformed ids `400`; an incoming share
  that is gone `410`. Each id is looked up by source key among the objects
  owned by `share:<label>` -- never another share's copy, never the
  partner's own objects -- and erased whole as `object.erased` does, with
  the trace *beim Anbieter nach Ende der Freigabe gelöscht (Freigabe
  <label>)*. Answer `200 {erased, unknown}`; a repeat erases nothing.
- **What the provider sees.** The preview and result name the ended shares a
  note will reach (`shares_noted`) apart from those whose path is closed; the
  trace route answers `notes` (per erasure and share: state, erased at the
  partner, last error -- never an id) and `paths` (per share webhook: live,
  ended, closed with why).
- **Limits.** A partner whose node is gone or whose bell moved is not
  reached (`given_up`); its `tenant_admin` can still erase the copy by hand.
  A live share revoked between the bell's delivery and the partner's read
  misses that erasure. A target without OAAP gets the note only on a webhook
  it registered.

### 2.31b Removing an incoming share (0.22, RFC-0145 §13.4)

- **Who and how.** The partner's `tenant_admin` (or `server_admin`; erasing,
  §2.31) with the share's name typed: `POST /internal/twin/incoming/{id}/remove`
  `{confirm}`, the portal's *Integration → Eingehende Freigaben → entfernen*.
  Refused (`409`) while the share is being read.
- **A live share's bell** is unregistered at the provider AFTER the removal
  committed (`DELETE /twin/v1/webhooks/{bell_hook}` with the share's key); a
  failure is only said -- the `410` at the next ring stops it. The
  provider's key stays valid until the provider ends the share -- the
  partner cannot revoke it.
- **The replica** goes whole as §2.31 erases: every object owned by
  `share:<label>`, each with its own `object.erased` (a share of the replica
  hears of it), **one** row in `erasures` for all (by the person, reason
  *eingehende Freigabe entfernt (Freigabe <label>)*, the number of objects,
  the most frequent type). Then the row in `share_in` with key and bell
  secret, and its `share_in_left`. The replica's types stay registered (a
  tenant gets no UPDATE or DELETE on the registry); the name can be redeemed
  again.
- **The provider learns it** from the bell: an incoming share that is gone
  answers `410` to a ring as well as to a note. A `410` to a ring stops the
  webhook at once (`stopped_at`, `ended_at`), closes its path
  (`notes_closed_why` *der Partner hat die Freigabe entfernt (410)*) and marks
  waiting notes `gone` -- no ten failures first.
- **Indexes** (0.1.476): every foreign key's referencing side
  (`attributes`, `relations`, `activities` by object and group, `aliases`
  by canonical, `renames` by object) and what points at an object
  (`relations`, `activities` by target) -- without them each deleted group
  scanned whole tables.

### 2.32 What `bestand` needed (0.24, RFC-0123 stage 1, RFC-0145 §14.1)

- **Relation annotations** (RFC-0125 §8, the first part). A relation type
  in a manifest may name `annotations: [attrKey, ...]`, attribute types of
  the same manifest. A relation written with `annotations: {key: value}`
  keeps them in `relations.annotations` (jsonb); each value is checked
  against its attribute type as a group value is (§2.19); a key the
  relation type does not declare is refused with its name; a change of a
  value supersedes the row like a change of validity. Every read that
  answers a relation answers its annotations (personal ones only where the
  reader may see personal attributes). `bestand` keeps a contact's duty on
  a node this way: `stockResponsibleFor` with `{stockRole: responsible}`.
- **Instances write at `/twin/v1`.** The instance's platform key (§2.2)
  may upsert, read by key, write a group, add a period, retire, set a
  status and send a batch at `/twin/v1`, under origin `app:<app id>` and the
  rules of §2.22-§2.24 for the types it contributes. Types (§2.23) and
  webhooks (§2.25) stay with integration clients (`403`); an empty batch is
  `400`.
- **Own group types.** An app writes a group type of its own manifest
  (the definition's origin is the app's) once the group's object type is
  active for the tenant; installing activates object types only, and a
  group type no longer needs an activation of its own for its author.
- **Shares follow relations backwards.** In a share's `relations` (§2.29)
  `^key` follows `key` from the target to every object whose relation
  points at it, valid at the moment of the read and with merges resolved as
  for `children` (§2.10). Each direction answers only for its own keys: a
  share listing `hasPart` and `^stockPartOf` never reaches a parent through
  a `stockPartOf` found downwards. `appctl` and the portal accept `^key`.

### 2.33 An app lays a share (0.25, RFC-0145 §14, D14-D18)

- **The shape is the manifest's** (D17). An app declares at most one
  `shares` block (manifest 0.27): `from` (an object type it contributes),
  `relations` (keys followed from the root, `^key` backwards, §2.32),
  `reads` (`from` among them), optional `groups` (absent: every group),
  `personal` (`{attribute: reason}`, each reason 8-200 characters, D18) and
  `link` (an app path, `{ref}` replaced by the share's ref). `appctl` checks
  it, keeps it in the registry entry (`shares`) and prints it once at the
  install (`NOTE (RFC-0145 D14)`).
- **Consent is the tenant admin's** (D14). `app_shares` in the tenant's
  record, off by default; `oaap tenant shares <tenant> on|off|show` or the
  switch on the portal's *Integration* page (management op
  `app-shares-switch`: the tenant's own `tenant_admin`, or a
  `server_admin`). Switching off refuses new shares and their redemption;
  running shares keep running.
- **The door** (D15). With its platform key the instance calls
  `POST /twin/v1/shares {root, ref, title, site, window?}`. Refused: no
  `shares` in the registry entry (`403`), the switch off (`403`), a root that
  does not exist (`404`), is not owned by the app or not of type `from`
  (`403`), a live share for the same root (`409`). On success the twin
  writes a row in the tenant's `app_shares` (principal
  `client:app-<instance>-<6 hex>`, instance, root, ref, title, the shape,
  `link`), asks identity (`POST /internal/app-shares`, internal key) for a
  `twin-share` coupling of that principal with scope `oaap.twin` and role
  `user`, and answers `201 {id, ticket, until, link}`. When identity
  refuses, the row is rolled back. Identity checks again at issue and at
  redemption: the instance is an active machine of the tenant, the switch is
  on, the principal is the instance's own. The tenant comes from the
  registry, never from the call.
- **One rule for reading.** `resolve_client` finds an `app-` label in the
  tenant's `app_shares` (the tenant from the instance's registry entry) and
  builds the same record as a client's (`share: {root, relations, groups,
  personal}`); `in_share` decides every read, the feed and webhooks as for
  every share (§2.29). An ended row resolves to nothing.
- **The ticket is shown once** (D16). The app shows it only to the person it
  names (in `bestand` the account's `account_admin` contact); the twin
  never shows it again. `GET /twin/v1/shares` lists the app's own shares
  without tickets.
- **The end.** `POST /twin/v1/shares/<id>/end` (the app, its own shares
  only), `POST /internal/twin/app-shares/end` (the tenant admin, from the
  *Integration* page), and removing the instance (every share of it) stamp
  `ended_at`/`ended_by`, revoke the principal's keys and deactivate it.
  The partner's next read is refused and its replica stays, marked ended,
  as for every share (§2.30).
- **The way back.** The share's summary carries `link` (made absolute with
  the `site` the app passed) and `by` (the instance); the partner keeps it
  in `share_in.summary`, every replica object's `replica` answers both, and
  the partner's object page shows *Beim Anbieter bestellen* while the share
  runs. The portal's *Integration* page lists app shares with *angelegt von
  <instance>*, the ref and the end.

**After a rename (0.38)** the share keeps the principal it was laid with, so the partner's key goes on; its row names the
instance as it is called now, and that row alone says whose share it is. An instance under the old name has none of it.

### 2.34 A group granted per instance (0.26, RFC-0146 D11)

A writer may write a group type when it is active for the tenant, or when it
is the writer's own (same origin as its definition, §2.32), and since 0.26
also when the tenant granted it to this instance: a `contributes` binding of
the instance with `declared_as: "(instance right)"` whose `group_key` names
the group type (`oaap.apps.runtime` 2.47, `oaap app rights ... grant write
<type> --group <group type>`). Only such a binding counts -- the `group_key` a
manifest puts on its own binding opens nothing. The rule of §2.15 is
untouched: a group belongs to the origin that created it, so the instance
creates objects of the type with that group and writes the groups it
created, and a group another app created on its own object is refused with
its owner's name. Revoking the grant removes the binding; the next write of
that group type is refused.

### 2.35 The origin per instance (0.27, RFC-0146 D12)

The origin of an instance is `app:<app-id>` (§2.32), the same for every
instance of a package. For a general package that one tenant runs several
times, each instance with its own rights (`instance_rights` with `twin`,
`oaap.apps.runtime` 2.47), the origin is **`app:<app-id>:<instance>`**: its
keys (`source_keys`), the groups it creates and the objects it owns are its
own, and another instance of the same package meets them as any foreign
writer -- a group it did not create is refused with its owner's name, its key
finds nothing. The group types the package itself defines (origin
`app:<app-id>`) stay its own: §2.32's rule compares the definition's origin
with the writer's origin or the writer's origin up to its last `:`. Every
other instance keeps `app:<app-id>`, so nothing written before moves; the
portal names such an origin „App <app-id> (<instance>)“.

### 2.36 The door over MCP (0.28, RFC-0147 stage 1; writing 0.29, stage 2)

`POST /twin/v1/mcp` -- JSON-RPC over Streamable HTTP, JSON answers only, no session (`GET`
answers 405 to a caller, 403 with a sentence to anyone else, 0.29). It is under `/twin/v1/*`, so the node's own address and the external sites
(RFC-0127 D15) reach it with the same identity check; at the external name only a `client:`.

- **Who:** exactly the callers of `/twin/v1` (`instance:`, `remote:`, `client:` -- a share
  client too, §2.29); anyone else 403 with a sentence before any JSON-RPC is read. Persons keep
  the platform source behind an MCP gateway (§2.16, §2.28).
- **One rule, two doors:** a tool reads no table. Each tool names one GET of the door; the
  service runs it through the door's own route, as the caller (the identity headers the gateway
  set), in a nested request. A tool therefore never answers more than the route: the caller's
  types, a share's subtree, `at`, a 404 alike for a missing object and one of a type it may not
  read. A route's refusal comes back as the tool's error, `HTTP <status>: <sentence>`.
- **Tools** (all `readOnlyHint: true`; descriptions English and fixed, the caller's types come
  from `twin_types`, RFC-0147 D4):

| Tool | GET of the door |
|---|---|
| `twin_types` | `/types` |
| `twin_list` | `/objects` -- `type`, `where` (at most 8), `fields`, `limit` 1..100 (default 50), `cursor`, `at` |
| `twin_object` | `/objects/{id}` or `/objects/by-key/{key}` (`id` or `key`, not both) |
| `twin_status` | `/objects/{id}/status` |
| `twin_graph` | `/objects/{id}/graph` |
| `twin_paths` | `/paths` |
| `twin_periods` | `/objects/{id}/periods` |
| `twin_series` | `/series?object=`, `/series/{id}/latest` or `/series/{id}/range` |
| `twin_changes` | `/changes` |

- Arguments are checked before a route runs: an id is `urn:oaap:obj:<uuid>` or a uuid, a key
  is encoded into the path, numbers stay in their range; anything else is a sentence. A
  successful answer carries the route's JSON as text and as `structuredContent`.
- The OpenAPI of the door names the face (`/mcp`) and its tools.

**Writing tools (0.29, RFC-0147 D5).** An integration client that writes -- the types of its
`writes`, and the object types it created itself with `models` (the door's own bindings decide,
not the record's list) -- gets five more tools in `tools/list`, each `readOnlyHint: false`
(`idempotentHint` true except `twin_set_status`). Each is one write of the door through its own
route, with the route's checks and sentences, in a nested request as the caller:

| Tool | Write of the door |
|---|---|
| `twin_upsert` | `PUT /objects/by-key/{key}` -- `key`, `type` and `title` for a new object, `groups` |
| `twin_set_group` | `PUT /objects/{id}/groups/{group}` -- `attributes`, `relations`, `valid_from`, `valid_to` |
| `twin_add_period` | `POST /objects/{id}/groups/{group}/periods` -- `attribute`, `value`, `valid_from`, `valid_to`, `unit`, `source`, `quality` |
| `twin_set_status` | `POST /objects/{id}/status` -- `to`, `reason` |
| `twin_batch` | `POST /batch` -- `id`, `operations` (all or nothing, the same id again writes nothing) |

- `twin_set_group`, `twin_add_period` and `twin_set_status` name their object by `id` or by
  `key` (the client's own key, not both); a key is turned into the id by the door's own
  `GET /objects/by-key/{key}` first, so a key the client may not read is refused there.
- A reading client (no writable type), an app instance and a remote reader see only the nine
  reading tools; calling a writing tool answers a sentence and writes nothing.
- **Defining types (0.33, Vorprüfung V8).** A client with `models` gets the tool
  `twin_define_types` in `tools/list` whether or not it owns a type yet (`readOnlyHint: false`,
  `idempotentHint: true`): one `POST /types` of the door as the caller, with that route's checks
  -- `object_type` `{key, title, semantic_id?, status?}` for a new object type, or `on` for a type
  the client writes, and `groups`. Before, a modelling client saw the writing tools only after its
  first own type and had no tool to make it. A client without `models` neither sees nor calls it.
  The tool is a tool of this door, which a client reaches with its own key; it is not on the
  twin's MCP source of the tenant's gateways (§2.16), so no gateway approves it.
- Retiring an object stays REST only (`POST /objects/{id}/retire`).
- The server's `instructions` name the tenant, the types the client reads and the types it
  writes, or that it reads only.

### 2.37 Usage of the integration clients (0.28, RFC-0147 §5, D6)

- **Counted:** every call of a `client:` at `/twin/v1` -- per day, client, face (`rest`,
  `mcp`), operation (the route's rule with its method, e.g. `GET /twin/v1/objects/<oid>`, or
  the tool or JSON-RPC method) and result class (`2xx`, `4xx`, `429`, `5xx`). An MCP call
  counts once: the nested GET of a tool is not counted again. Never an argument, a body, an
  object id or an address. Apps and remote readers are not counted.
- **The last refusal** of each client: when, face, operation, status and the sentence (at most
  200 characters).
- **Where:** the tables `client_usage` and `client_refusals` of the tenant's twin schema
  (bookkeeping: counters are updated, rows older than 400 days deleted). The service counts in
  memory and writes at most every ten seconds; a restart loses at most those seconds, and
  counting never fails a call.
- **Read:** `GET /internal/twin/usage?days=` (person API, `admin`, `tenant_admin`,
  `server_admin`; 1..400, default 30) -> per client the total, calls and refusals per face,
  calls per day, the eight operations used most, and the last refusal. The portal's page
  *Integration* shows it (`oaap.core.portal` 0.3.95).
- `limited` (0.29): the calls refused at the client's limit (§2.38). A report for billing
  follows in a later RFC.

### 2.38 The limit per client (0.29, RFC-0147 §5, D7)

- An integration client makes at most `rate` calls a minute at `/twin/v1` -- REST and MCP share
  the one budget; an MCP request counts once (the nested requests of a tool do not). `rate`
  comes from the client's record (`twin-clients.json`, 1..6000); without it 120.
- Above it the door answers `429` with `{"error": "'<client>' made more than <rate> calls in
  this minute -- ...; again in <s> s"}` and `Retry-After: <s>` (the seconds to the next
  minute). The refusal is counted (§2.37, face `mcp` operation `limit`, or the route on REST)
  and is the client's last refusal. A refused call counts against the minute too.
- The counter is one row per client and minute in the tenant's UNLOGGED table `client_rate`
  (every worker of the service sees the same budget); rows older than five minutes are
  deleted by the service. A store that does not answer, or a schema not yet migrated, lets
  the call through -- the limit protects, it never breaks the door (logged once).
- Apps and remote readers have no limit here.
- The tenant admin sets `rate` on the page *Integration* (a host job `twin-client-rate`,
  audited `twin.client.rate`; the default again drops the field).

### 2.39 The door's description for the portal (0.30, RFC-0147 §7)

- `GET /internal/twin/openapi` (internal key, a person in the headers as every `/internal/twin/*`
  route, §2.12) answers the door's OpenAPI 3.1 for the page „Schnittstellen“ of the portal
  (`oaap.core.portal` 0.3.97).
- Without `client`: the paths of the door, `x-oaap-types` empty. With `client=<label>`: the
  document that client gets itself from `GET /twin/v1/openapi.json` -- the same function
  (`openapi_doc` over the client's bindings), never a wider one.
- A label that is no client of the person's tenant: `404`. A person holding none of `admin`,
  `tenant_admin`, `server_admin`: `403`.

### 2.40 Lists for a connector: words, several types, status, order, count (0.31)

`GET /twin/v1/objects` (§2.18) takes, besides `where`, `fields`, `limit`, `cursor` and `at`:

- **`type`** -- one object type, a comma list, or **left out: every object type the caller
  reads**. Every type named must be one it reads (400 naming what it reads). A `where` term on
  an attribute that a listed type does not carry simply does not hold for its objects.
- **`q`** -- up to 8 words (at most 200 characters); an object is listed when **every word**
  occurs, ignoring case, in its title **or** in a value of a `text` or `enum` attribute of a group
  the caller sees. An attribute whose type says `"personal": true` is never searched, so a
  search cannot find what an export leaves out. `qin=title` searches the titles only (no group
  is loaded, the fast form).
- **`any`** -- repeatable, at most 8 terms in the form of `where`; when given, **at least one**
  must hold (`where`: all must hold; both together: all `where` and one `any`).
- **`status`** -- a comma list of status values; only objects whose type declares a status
  (§2.27) and whose status at the moment `at` is one of them. A value that none of the listed
  types declares answers 400 naming the values they declare.
- **`order`** -- `title` (default: title, then id), `-title`, `created`, `-created` (the
  moment the object was recorded, then id). A `cursor` belongs to its order and its query; one
  from another order answers 400.
- **`count=true`** -- the answer adds `count`, the number of objects that match the whole query
  (not the page), and `count_exact`: false when the scan stopped at its limit (§2.18: 20 000
  objects looked at) -- `count` is then what was found so far.
- **The status in the list:** every listed object of a type that declares a status carries
  `"status": {"value", "since", "by"}` as the object read does (§2.27), read for the page in
  one query.
- **`version`** (§2.41) on every listed object of a current read (no `at`).

### 2.41 Versions: `ETag` and `If-Match` (0.31)

- **The version of an object** is the id of the newest event (§2.3) recorded for it or for an
  object merged into it -- any write by anyone changes it: a group, a period, a status, a
  rename, a retirement, a merge. A current read (no `at`) answers it as `"version"` in the body
  and, for `GET /twin/v1/objects/{id}` and `GET /twin/v1/objects/by-key/{key}`, as the header
  **`ETag: "<version>"`**. A read with `at` answers neither (a past state is not a thing to
  write against). Index `events (object_id, id)` makes it one lookup.
- **`If-Match`** on the door's writes on one object -- `PUT .../objects/by-key/{key}` (when the
  object exists), `PUT .../objects/{id}/groups/{group}`, `POST .../groups/{group}/periods`,
  `POST .../objects/{id}/status`, `POST .../objects/{id}/retire`: the write locks the object's
  row, compares, and when the version differs answers **412** `{"error", "version"}` with the
  current `ETag` and writes nothing. `If-Match: *` only demands that the object exists. A
  malformed value answers 400. Every write that names an object answers `ETag` and `version`
  after it. Two callers that both send `If-Match` are serialised by the lock: the second gets
  412. A writer that sends none (an app, a person, the platform) is not stopped by it -- it
  writes other groups (§2.15), but its write still moves the version.
- **`If-None-Match: *`** on `PUT .../objects/by-key/{key}`: create only -- the client already
  knowing an object under that key answers 412 with its `ETag`.
- **Not in this version:** `If-Match` on the single MCP tools (a batch takes it per operation since
  0.32, §2.44); weak validators; `If-None-Match` on reads (no 304).

### 2.42 Semantic IDs from a modelling client (0.31, `oaap.data.model` §2.9)

- `POST /twin/v1/types` (§2.23) takes `semantic_id` on the object type **and** on every group,
  attribute and relation entry. Each is checked like an app's (`oaap.data.model` §2.9: an IRI,
  an IRDI, or `oaap-aas:<Submodel>/<major>/<minor>[/<Element>…]`); anything else answers 400
  before anything is written. A group stands for an AAS submodel, an attribute for one of its
  elements.
- **Additive, as the registry demands:** a new type keeps the `semantic_id` it was registered
  with. On an object or group type this client created, a `semantic_id` where there was none is
  **added** (an additive change, `oaap.data.model` §2.9, through `extend_tenant_type`); a
  different one answers 409. An attribute or relation type keeps the one it was registered with:
  a reuse with the same one or none is a reuse, with another one -- or one where it had none --
  409 naming the key (attribute and relation keys are node-wide; pick another key).
- **Reading:** `GET /twin/v1/model` answers on types, groups, attributes and relations
  `semantic_id` as stored and `semantic_iri` expanded (`OAAP_SEMANTIC_BASE`); `GET
  /twin/v1/types` answers `semantic_iri` on the object types as before.

### 2.43 Annotations of a relation from a modelling client (0.32)

- `POST /twin/v1/types` (§2.23) takes `annotations` on a relation entry: a list of at most 20,
  each **an attribute key** already registered (an attribute type of any origin) or **an
  attribute entry** as in a group's `attributes` (`{key, value_type, values?, unit?,
  semantic_id?, personal?}`), registered or reused as an attribute type by the rules of §2.23 --
  but attached to no group. A periodic attribute is refused (a relation carries one value per
  key, §2.32). Everything is checked before anything is written.
- **A new relation type** declares them as `annotations` (§2.32); a relation write then carries
  `annotations: {key: value}`, checked like attribute values, an undeclared key refused by name.
- **Reuse:** a relation type keeps what it declares. On a relation type **this client created**
  (origin `tenant:<tenant>`, `created_by` this client), annotation keys it does not declare yet
  are **added** -- additive, through `extend_tenant_type`, which since 0.32 takes relation types
  too: `key`, `from`, `to` and `created_by` stay, `annotations` only grow. On any other relation
  type the entry's annotations must already be declared, else 403 naming who made it. Removing
  one is never possible (an entry that lists fewer keys changes nothing).
- **Reading:** `GET /twin/v1/model` answers on each relation `annotations` (each with `key`,
  `title`, `value_type`, `values`, `unit`, `semantic_id`/`semantic_iri` as on attributes; a
  personal one only where a share names it), `title_inverse` when declared, and `groups`: the
  group types of the readable model that list the relation. A group entry itself is unchanged
  (a replica of a share reads it, §2.30).

### 2.44 The batch: a dry run, and versions per operation (0.32)

- **`"dry_run": true`** on `POST /twin/v1/batch` (§2.24): every operation runs as in a real
  batch, each in its own savepoint of the one transaction; a refused operation is rolled back to
  its savepoint and noted, the next one runs on; at the end the whole transaction is rolled
  back. The answer is 200 `{"id", "dry_run": true, "ok", "results", "refused"}`: `results` as a
  real run would answer them (`created`, `written` -- 0 is "unchanged"), an operation that was
  refused has `{"op", "refused": true}` in its place; `refused` lists `{"operation": n, "error",
  "code"}` (and `"version"` for 412). An object a dry run would create is gone afterwards; its
  id in `results` is no id to write to. Nothing is kept under the batch's id -- the same id may
  run for real next; an id that already ran answers its stored result with `"replayed": true`,
  as without `dry_run`. No event, no webhook, no change in the feed. Counted as one call; the
  limits of a batch (500 operations) are the same. Over MCP, `twin_batch` takes `dry_run` too.
- **Versions per operation:** an operation on one object -- `group`, `period`, `status`,
  `retire`, and an `upsert` whose key already names an object -- takes **`"if_match"`**: a
  version (a number, as `ETag` gives it, with or without its quotes), a list of them, or `"*"`;
  an `upsert` takes **`"if_none_match": "*"`** (create only). The check is the headers' one
  (§2.41, one function for both), made when the operation runs: against the object as the
  operations before it in this batch left it -- name the version on the first operation per
  object. When it does not hold, the whole batch answers **412** `{"error": "operation n: ...",
  "operation": n, "version"}` and nothing is written; in a dry run it is a line of `refused` with
  `"code": 412`.

### 2.45 A browser as a client: origins (0.32)

- **The record:** an integration client may name `origins`: at most 10, each
  `https://<host>[:<port>]`, or for development `http://localhost[:<port>]` and
  `http://127.0.0.1[:<port>]`; lowercase, no path, no wildcard. The tenant admin sets them on
  the portal's page *Integration* (a job, `twin-client-origins`, as the limit per client,
  §2.38); an empty list takes them away. Without origins nothing changes.
- **The question first:** a browser asks before a call with a key (`OPTIONS`, no key). The
  gateway passes `OPTIONS /twin/v1/*` (not `/twin/v1/inbound/*`) to the twin without identity,
  at the node's external name and at its own address. The twin answers **204** with
  `Access-Control-Allow-Origin: <origin>`, `-Methods: GET, POST, PUT, OPTIONS`, `-Headers:
  Authorization, Content-Type, If-Match, If-None-Match`, `-Max-Age: 600`, `Vary: Origin` when
  **some** client of this node names the origin, else **403** without these headers. The
  question has no key, so it decides nothing but that the call may be sent.
- **The call:** the twin's answer to a client's call carries `Access-Control-Allow-Origin:
  <origin>`, `Access-Control-Expose-Headers: ETag, Retry-After` and `Vary: Origin` only when
  **the calling client** names the request's `Origin`. Another client's origin gets none, and
  the browser hides the answer from the page. Never `Access-Control-Allow-Credentials`: the key
  travels in `Authorization`, a cookie counts nothing at `/twin/v1`.
- **Refused before the twin** (no key: the gateway's 401; a wrong key: identity's 401/403): no
  CORS header -- the page sees a network error, not the sentence.
- **The key in a browser** is the integrator's choice: whoever opens the page holds the key.
  A product with a backend of its own calls from there and needs no origin.

## 3. Configuration

- `apps/twin-secrets.json` (`0600`, root and the `twin` container's
  mount only): `{"twin_<tenant-id>": {"role", "password"}}`, written by
  `appctl._twin_ensure_schema`, read by nothing else.
- `OAAP_PLATFORM_KEY`, `OAAP_TWIN_URL` in an instance's `instance.env` —
  platform-owned (§2.2), present only when the manifest declares
  `contributes`/`consumes` and the instance is not a rehearsal.
- The node profile `store` (RFC-0011) — carries `twin` exactly as it
  carries `oaap.data.store` itself; neither runs without it.
- No manifest-level configuration of its own: `oaap.data.model`'s
  `data_model`/`contributes`/`consumes` sections are what an app
  declares; this capability only serves what they already said.
- `INTERNAL_API_KEY` (0.2) — the same platform secret `identity` and
  `portal` already hold, added to this container's environment so the
  portal may reach `/internal/*` (§2.12). Absent, that surface fails
  closed with `503`, exactly like identity's own.
- The compose service `relay` (0.3, §2.13) — node profile `broker`, the
  `twin` image with command `relay.py`, the same read-only
  `twin-secrets.json` mount, no port. `BROKER_RELAY_KEY` in its
  environment (and identity's), nowhere else — `twin` itself does not
  hold it. `RELAY_POLL_SECONDS` (default 2) sets how often it looks.

## 4. Security requirements

- **A share** (§2.29) is decided by `in_share` alone, on every path of
  `/twin/v1`, the feed and the webhooks; a test carries a bait of another
  account under the same types on every path. A share never writes.
- **An incoming share** (§2.30): the share's key travels by coupling only and
  is shown to nobody -- a `twin-share` ticket is not redeemed by a browser
  link; no route answers it. A replica object is written by its puller alone.
  The puller reaches only addresses on the internet. A refused read ends the
  reading.
- The caller's tenant and origin come from its resolved credential
  (`X-OAAP-User: instance:<name>` → the registry's own record of that
  instance), never from a request field. A body that named a tenant
  would be ignored even if sent — nothing in 0.1's request handling
  reads one.
- A human session reaching `/twin/*`, however it authenticated, is
  refused: `X-OAAP-User` must start with `instance:`. A person reaches
  this service ONLY through `/internal/*` (§2.12), never `/twin/*`,
  and only via the portal — never directly, and never with an RFC-0027
  key of their own.
- `/internal/*` fails closed twice over (§2.12): no `INTERNAL_API_KEY`
  configured → `503`; present but wrong or absent on the request →
  `401`. Every route under the prefix is covered by ONE `before_request`
  hook, not a per-route decorator — the exact fix RFC-0015 addendum A4
  made for `identity`, reused here rather than re-derived.
- Every `/internal/*` route re-checks the caller's ROLE for its own
  action (§2.12) — the portal having verified the person is necessary,
  not sufficient; a `user` reaching a `tenant_admin`-only action (merge,
  type creation) is refused here, not only hidden in the portal's UI.
- A tenant-created type (§2.11) can only ever ADD a brand-new key — the
  connecting role's `GRANT INSERT` on `oaap_model.type_definitions`/
  `activations` carries no `UPDATE`/`DELETE`, and the service's own
  code refuses a key that already exists before any row is touched.
- The E1 key is **always** issued with RFC-0027 `--instance` scoping,
  to the reserved value `oaap.twin` — never left unscoped, and never
  scoped to the calling app's own name (§2.2: an unscoped key
  authenticates against every other app's own route asking the same
  role, in the same tenant — not only `/twin/*`). Both the Caddyfile's
  `/twin/*` block and `appctl.py`'s `_twin_issue_instance_key` name the
  exact same value (`TWIN_KEY_SCOPE`); the two drifting apart silently
  reopens the gap §2.2 describes, so a change to one without the other
  is a bug, not a variant.
- A write outside the caller's own group is refused with a plain
  reason, at the service, before any row is touched (§2.7).
- The schema-role credential lives in exactly one place a container
  mounts read-only; `appctl` never prints it, and the mount is `:ro`
  even for `twin` itself, since only `_twin_ensure_schema` (running on
  the host, as the Postgres superuser via `docker exec`) ever writes
  DDL or grants — the service only ever does DML.
- A rehearsal instance is refused this capability entirely (§2.2) —
  the one place 0.1 deliberately trades completeness for the guarantee
  RFC-0030 exists to make, rather than half-implementing D8 under time
  pressure.
- Every write is recorded, with `recorded_by`, and appends an `events`
  row — nothing is silently dropped, whether or not a relay is running
  to read it.
- The relay (§2.13) MUST NOT advance a tenant's watermark past a row the
  broker has not acknowledged as accepted — an unreachable broker, a
  timeout and a refusal all stop that tenant at that row. It MUST speak
  a protocol version in which a refused publish is reported (MQTT v5),
  since under 3.1.1 a refusal is acknowledged like a success.
- `states` is written by the relay only, never by an app, a person or
  `twin` itself — the same rule `events` already follows: both are
  projections of an ordinary write, never a second way to produce data.
- `GET /internal/twin/outbox` returns counts, ages and error texts
  only — never an object id, a group, or a value.

## 5. Conformance tests (described)

1. **Owner creates, with its core group** (§9 step 1): an instance
   bound as owner of `Customer` creates one with a `crm.core` group
   carrying attributes and a relation with `valid_from` set; `GET
   .../objects/{id}` returns them; a second instance NOT bound to
   `Customer` gets refused.
2. **Contributor writes into its own group** (§9 step 3, partial — full
   RACI needs Schritt 4's reference apps): an instance bound as
   `contributor` writes a new group on the owner's object; the SAME
   write attempted by a third instance with no binding to that type is
   refused; the owner's OWN core group cannot be touched by the
   contributor even by naming it explicitly.
3. **Nobody else writes there:** two different origins attempting to
   write the SAME `group_key` on one object — the second is refused,
   naming the group's actual owner.
4. **A rehearsal cannot reach the twin:** an app declaring `contributes`/
   `consumes`, rehearsed (RFC-0030), has neither `OAAP_PLATFORM_KEY` nor
   `OAAP_TWIN_URL` in its environment after install, even though its
   production sibling does.
5. **A node without a working store:** installing such an app anyway
   installs cleanly; the CLI states plainly that the twin schema was
   NOT provisioned, matching `oaap.data.model`'s own wording for the
   same situation.
6. **`?at=`** (§9 step 7, first half): a relation valid from 2024-06
   onward is absent from a read with `?at=2024-01-01` and present with
   `?at=2024-12-01` and with no `?at=` at all.
7. **The tree** (§9 step 7, second half): `GET .../tree?depth=2` from
   an object with one relation returns exactly one child, carrying the
   relation's own key as `via`; `?at=` narrows it the same way test 6
   does for a plain read. Since 0.16.7: the same edges as the old
   per-node read for depths 1–4 and three days; the number of queries per
   level does not grow with its width; `more`, `expand` (at most 50) and
   `truncated` as in §2.10.
8. **Merge and unmerge** (§9 step 6, §3.6): staff management creates
   "Anna Müller" independently of partner management's existing
   "Anna"; a `tenant_admin` merges the two; a read of EITHER id
   afterwards returns groups from BOTH; unmerge splits them back into
   two independently-readable objects, groups intact on each side.
9. **A person is not an instance, and vice versa:** `/twin/*` refuses
   `X-OAAP-Person-*` headers exactly as it always refused a bare human
   session (they are simply not `X-OAAP-User: instance:...`);
   `/internal/*` refuses a caller without `INTERNAL_API_KEY` even if
   it presents a perfectly valid RFC-0027 instance key.
10. **Tenant type creation stays additive:** a `tenant_admin` adds a
    `crm.satisfaction`-shaped group to `Firma`; a SECOND attempt using
    the identical `group_key` is refused, naming the key, not silently
    treated as "already done."

11. **An event reaches the broker, and its snapshot `states`** (0.3,
    §2.13): a group write on a node carrying `store` and `broker`
    appears as a retained message on
    `oaap/<tenant>/<type>/<object>/<group>` carrying the event's id and
    kind and no attribute value; the tenant's `states` gains exactly one
    row for that event id, holding the group's attributes;
    `relay_watermark.last_event_id` equals the event's id.
12. **Nothing is lost while the broker is away:** with the broker
    stopped, a group write leaves `pending` at 1 and the portal's health
    page says so; started again, the same event is published, `pending`
    returns to 0, and `states` still holds exactly one row for it.
13. **A refused publish stops the relay, loudly:** a publish the broker
    refuses is not counted as delivered — the watermark stays, and
    `last_error` names the refusal.

14. **A remote reader reads what it was given, and nothing else:** a
    key of `remote:<label>` with `--reads a` gets `GET /twin/types`
    (bindings: `a` as `consumes`) and `GET /twin/objects/{id}` for an
    object of type `a`; an object of type `b` → 403; `POST
    /twin/objects` and `PUT …/groups/…` → 403 with a sentence naming
    read-only; after `remove-reader` the same key → refused.
15. **A remote reader of tenant A never reads tenant B:** the tenant is
    the record's, and no request field changes it.
16. **The list (0.7, §2.6a):** an app bound to `a` gets every object of
    `a` in its tenant with its groups; `?type=b` (unbound) → 403;
    without `?type=` → 400; a wrong key → refused at the gateway; the
    same app in another tenant → an empty list.

17. **Values are checked on every door (0.12, §2.19):** a text for an `int` attribute, an
    invalid date, a value outside an `enum` -> 400 with the attribute's name, and the other
    values of the same write are not written; `"120"` for an `int` is stored as `120`; `""` for a
    date as `null`; a `platform:` writer loses only the bad value.
18. **Periods (0.12, §2.20):** CO₂e 2024 and 2025 coexist; Q1 2025 -> 409; 2025 again with
    other values supersedes, the same values again -> 200 `written: false`; `null` withdraws, a
    second withdrawal -> 404; a non-periodic attribute as a period -> 400; a periodic one in a
    group write -> 400; `at` before a correction reads the old value; the object read shows the
    period containing the moment or the last one ended, with its bounds.
19. **Series (0.12, §2.21):** a client reads the series of an object of its types and a range;
    a series of a type it may not read -> 404 (list and range); a person reads any series of the
    tenant.

20. **Clients that write (0.13, §2.22):** a client without `writes` creates nothing (403); a
    client writes a group a person created -> 403 naming `tenant`, the person's value stays; a
    client never writes through the app routes; a client of another tenant reads and writes
    nothing of this one (404).
21. **Types (0.13, §2.23):** without `models` -> 403; the object type is `t.<label>.<key>`; the
    same body again -> 200, nothing registered; an attribute added -> registered, the others
    unchanged; the same attribute key with another value type -> 409.
22. **Upsert, batch, retire (0.13, §2.24):** the same upsert twice -> one object; a wrong value ->
    400 and no object; a relation by the target's key; a rename read back with an earlier `at`;
    a batch with a bad second operation -> 400 naming it, the first not written; the same batch
    id twice -> `replayed`, no event; a retired object -> 404 now, 200 with an earlier `at`, 409
    on any write; another owner's object -> 403.
23. **Webhooks (0.13, §2.25):** a URL into the platform's network or a private address -> 400; a
    person's change reaches the receiver signed, the client's own does not; a forged body or an
    old `t` fails the check; a 500 -> waits, cursor unmoved; after the limit -> stopped and shown
    in the portal; resume -> the backlog; a closed tenant -> 409 and nothing posted; a removed
    client -> stopped.
24. **Inbound webhooks (0.14, §2.26):** a forged or missing signature -> 401, nothing written;
    a delivery maps to upserts and a retire under the client's origin; the same delivery again ->
    `replayed`, nothing written; an item no rule takes -> skipped; a mapping naming a type the
    client does not write -> 400 at registration; a write the rule refuses (a person's group) ->
    422, nothing of the delivery written, the sentence on the receiver; another client's receiver
    name -> 404; the secret never in a list.
25. **Status (0.15, §2.27):** a type without a declaration -> 409; a value not declared ->
    400; a transition not declared -> 409 naming the allowed ones; a declared one ->
    appended, read with the object and in the history, `?at=` before it answers the
    old status, the event in the change feed with from and to and on the relay's
    `.../status` topic; the same status again -> nothing; `by` without the caller ->
    403; a retired object -> 409; adding a value to the declaration works, changing
    `initial` -> 409; in a batch and an inbound mapping the same rules.
26. **Writing MCP tools (0.16, §2.28):** the three tools listed with `readOnlyHint: false`; a
    person with a writing role writes a tenant group, a period, a status, recorded with the
    sign-in name; a reader without a writing role, a machine principal and the discovery door
    get a sentence; an app's group -> refused naming the owner; a wrong value, a retired object,
    an undeclared transition -> refused with the portal's sentence.
27. **A partner's share (0.17, §2.29):** a bait -- an object of another
    account under the same types -- is named by no read: `objects`,
    `objects/{id}` (+`status`, `periods`, `graph`), `paths`, `export` (JSON,
    GraphML), `series`, `changes`, a webhook; a client without a share sees
    it; only the share's groups, no personal attribute; a relation ended
    today -> `share.left` for the object and everything below it, again on a
    second read, `share.entered` when it comes back, nothing of it for
    another client; no new event of the share's types -> no new walk; `at`
    yesterday walks yesterday's tree; an ended share reads nothing.

28. **An incoming share (0.18, §2.30):** the share's model has only its
    group and no personal attribute; the first load writes exactly the
    subtree under `share:<label>`, types `t.<tenant>.<Label>…`, a group per
    type, the relations per pair, no bait, no personal field; a second read
    writes nothing; a change at the provider arrives, one at the bait does
    not; `share.left` marks and ends the relation, `share.entered` takes the
    mark away; a group, a new group, a status and a merge by another origin
    are refused; the doorbell is registered and lets read only with a fitting
    signature; a revoked key -> `refused`, nothing more read; no answer names
    the key; a `twin-share` ticket refuses the browser link, its code gives
    the client's key scoped to the twin with the twin's address.

29. **Personal fields and the end (0.19, §2.29, §2.30):** a share that names
    a personal attribute with a reason answers it in `model` (with the
    reason), `export` and `objects/{id}`, the bait's value never; a share
    that does not name it, and an export without a share, leave it out;
    `--share-personal` without a reason, with a reason under 8 characters or
    with a malformed key is refused; the partner's replica carries the named
    attribute, `share_in.personal` the reasons, every replica object
    `replica` with share, address and reasons; a refused read stamps
    `ended_at` once (a second refusal keeps the date), the replica stays with
    its values, the object read says ended, a later successful read clears it.

30. **Erasure (0.20, §2.31):** the preview counts and names no value; a
    person without `tenant_admin`, a `tenant_admin` on a platform object and
    anyone on a replica of a live share are refused; a wrong title or a short
    reason erases nothing; with the hull kept, every detail row, event,
    snapshot, status, old title, event-store copy and time series of the
    object and its merged objects is gone while object, title, keys and the
    relations of others stay; `whole` removes those too and an alias stops
    answering; nothing in the twin holds the title, a key or a value
    afterwards; the trace has exactly when, who, type, counts and reason;
    the feed answers `object.erased` with the type; the relay empties the
    object's topics retained and writes no snapshot of an object erased
    meanwhile; a share's partner loses the copy (also of a named personal
    attribute) and keeps a trace of its own; the bait's erasure reaches no
    share; the operator's command previews, erases a platform object and
    reads the trace.

31. **The note after the end (0.21, §2.31a):** an erasure queues one note
    per share webhook with an open path and none for the bait; for a live
    share nothing is sent and the note is done once the bell's cursor passed
    the event; a removed client's webhook is stopped with `ended_at`, URL
    and secret kept; the preview names the ended share as noted; a note with
    a wrong secret or a stale time (`401`), to a live share (`409`), with a
    malformed id (`400`) or naming one of the partner's own objects erases
    nothing; the real note carries exactly kind, share, ids and time, erases
    those copies of the ended share whole with the partner's trace, and an
    id both shares hold leaves the live share's copy; a repeat erases
    nothing; the provider keeps state and counts without the ids; closing a
    path needs the share's name and `tenant_admin`, is refused for a live
    share, takes waiting notes with it, and later erasures queue none; a
    `410` closes the path.

32. **Removing an incoming share (0.22, §2.31b):** a wrong name (`409`), a
    person without `tenant_admin` (`403`) or a read in progress (`409`)
    removes nothing; removing an ended share erases every copy of it and
    nothing of another share or the partner's own objects, writes one trace
    row by the person with the number and one `object.erased` per object,
    and drops the row; its bell then answers `410` to a note and to a ring;
    the provider's webhook answered `410` on a ring stops, its path closes,
    its notes go `gone`; removing a live share unregisters its bell at the
    provider first; the name can be redeemed again; an empty share is
    removed with no trace row.

33. **A share on every read (0.34, §2.29):** on an object inside the share,
    a period of another group or of a personal attribute the share does not
    name, a relation of another group, the person and the reason of a status
    change and the name of another group in the feed are answered to a client
    without a share and not to the share; every app route answers a client
    `403`, an ended share too.

34. **A partner holds nothing up (0.35, §2.17, §2.25, §2.29, §2.30):** a
    provider that answers an export of the wrong form, or `more` for ever,
    and a receiver whose answer trickles are each noted where they belong,
    and the next webhook, share and tenant is served; a share's key gets
    `403` on every write but its webhooks; a share with `groups` sees no
    series, one without sees them; a body over 8 MB is refused with and
    without a `Content-Length`.
35. **A date is a date (0.37, §2.19):** `0044-03-15 BC` and `12026-01-01` as `valid_from` of a
    relation or a group, or as a time of an activity, get `400` and write nothing; an object that
    already carries such a row is still read (`test/test_round22.py`).

Step 8 of RFC-0031 §9 (the rehearsal's own copy, D8) is the only one
still out of scope (§1) and not a conformance test here yet.

## 6. Dependencies

`oaap.data.store` (every tenant's twin is one of its schemas, provi-
sioned by the same host-side DDL pattern `oaap.data.model` already
uses); `oaap.data.model` (the registry read directly, `oaap_model.*`,
granted per tenant schema — and, since 0.2, also written to for a
tenant-created type, §2.11); `oaap.apps.runtime` (the install hook that
mints the E1 key and provisions the schema — one place, like the
`data_model` hook it sits beside); RFC-0027 (machine principals — the
credential mechanism, and specifically D5's `--instance` scoping,
which this capability relies on to keep the E1 key from reaching any
route beyond `/twin/*`, §2.2); RFC-0016 (app network isolation — the
reason this service is reached
through the gateway and not by a direct network link); RFC-0030 (the
rehearsal rule this capability currently satisfies by refusal, §2.2,
until D8 is built); RFC-0015 addendum A4 (the `/internal/*` guard
pattern, reused for the person-facing API, §2.12); `oaap.core.portal`
(the only caller of `/internal/*` — it authenticates the person and
relays who is asking, §2.12).

## 7. Maturity

`draft` — becomes `beta` once conformance tests 1–13 pass on the
reference platform (`oaap-test`), and step 8 of RFC-0031 §9 (the
rehearsal's own copy, D8) has its own capability-spec addendum once
built — the one piece 0.2 still satisfies by refusal alone (§1, §4).

## Deutsche Zusammenfassung (Nachtrag v0.37 — auch die Daten neben einem Wert)

„Gültig ab“ und „gültig bis“ sowie die Zeiten einer Aktivität werden jetzt vor dem Schreiben
geprüft: ein echtes Datum zwischen Jahr 1 und 9999, sonst 400. Vorher nahm die Datenbank auch
„44 vor Christus“ an, und danach ließ sich im ganzen Mandanten kein Objekt dieser Art mehr lesen.
Steht so eine Zeile schon da, erscheint sie als nächstliegendes Datum und lässt sich berichtigen.

## Deutsche Zusammenfassung (Nachtrag v0.35 — ein Partner hält nichts auf)

Der Dienst `hooks` stellt für alle Mandanten eines Knotens Webhooks zu und liest eingehende
Freigaben. Ab jetzt hat jede Zustellung eine Gesamtfrist (15 Sekunden) und jedes Lesen einer
Freigabe eine Obergrenze (300 Sekunden Warten, 256 MB, 100 Seiten). Eine unbrauchbare Antwort wird
an der Freigabe oder am Webhook vermerkt und später neu versucht; alle anderen laufen weiter.

Der Schlüssel einer Freigabe darf an der Tür `/twin/v1` nur noch lesen und seine Webhooks
verwalten. Beschränkt sich eine Freigabe auf bestimmte Gruppen, gibt sie **keine Zeitreihen** mehr
heraus; ohne Gruppenangabe bleibt es wie bisher. Ein Aufruf des Zwillings ist höchstens 8 MB groß.

## Deutsche Zusammenfassung (Nachtrag v0.34 — die Freigabe gilt auf jedem Leseweg)

Ein Partner liest nur noch über `/twin/v1`. Die älteren Adressen für Apps
(`/twin/objects` und andere) kannten die Freigabe nicht und weisen Partner
und andere Integrations-Clients jetzt ab. Innerhalb der Freigabe gilt die
Auswahl der Gruppen und persönlichen Felder nun auch für Zeitabschnitte,
Beziehungen, Typen und die Liste der Änderungen. Wer einen Wert oder Status
geschrieben hat und warum, erfährt ein Partner nicht mehr. Wichtig beim
Anlegen: Wer Gruppen auswählt, muss die Gruppe mit nennen, in der die
Beziehungen des Teilbaums stehen; sonst sieht der Partner die Objekte ohne
ihren Zusammenhang.

## Deutsche Zusammenfassung (Nachtrag v0.25 — Apps legen Freigaben an)

Eine App darf jetzt selbst Freigaben für Partner anlegen, je Objekt, das
ihr gehört (RFC-0145 §14). Welche Form die Freigabe hat (Wurzeltyp,
Beziehungen, Typen, Gruppen, persönliche Felder mit Grund, Rückweg-Link),
steht fest im Manifest (`shares`, Manifest 0.27). Die App wählt nur, für
welches Objekt. Das geht erst, wenn der Mandanten-Admin den Schalter
„Apps dürfen Freigaben anlegen“ einschaltet (Portal, Integration). Das
Ticket zeigt die App einmal, und zwar nur der Person, die sie dafür
vorsieht (in `bestand` dem Konto-Admin). Beenden können die App und der
Mandanten-Admin; wird die App entfernt, enden alle ihre Freigaben. Beim
Partner zeigt die Kopie den Link „Beim Anbieter bestellen“. Gemessen auf
oaap-test (0.1.483/0.1.484): Anlegen 0,38 s, Einlösen 0,23 s, genau
2 Objekte, das zweite Konto bleibt draußen, nach dem Ende 401 in 2,1 s.

## Deutsche Zusammenfassung (Nachtrag v0.7 — die Liste für Apps)

Neue Leseabfrage für Apps: `GET /twin/objects?type=<Typ>` liefert alle
Objekte eines Typs, jedes so vollständig wie die Einzelabfrage. Es gilt
dieselbe Regel: nur für einen Typ, den die App gebunden hat (`contributes`
oder `consumes`). Höchstens 500 Objekte; eine längere Liste sagt das
(`truncated`). Der Mandant ist immer der der App: Dieselbe App in einem
anderen Mandanten bekommt eine leere Liste. Anlass ist FleetView 1.0, das
die Flotte aus dem Zwilling der Zentrale liest (RFC-0085 §10).

## Deutsche Zusammenfassung (Nachtrag v0.6 — Betroffenheit)

Neue Leseabfrage `GET /internal/twin/objects/{id}/affected`: Von einem
Objekt der Flotte aus werden die Beziehungen rückwärts gelesen — wer nutzt
es, wer bindet das, wer erreicht das — mit Ort, Mandant und Entfernung je
Zeile. Ein Tunnel, der eine betroffene Instanz erreicht, steht als Ganzes
da („möglicherweise betroffen“), weil der Zwilling nicht weiß, welches
Angebot eine Destination nutzt. Dieselbe Funktion nutzt die Zentrale für
ihre Meldung `link.down`; Seite und Mail sagen also dasselbe.

## Deutsche Zusammenfassung (Nachtrag v0.5 — eine Schreibregel, zwei Türen)

Die Schreibregeln des Zwillings stehen jetzt in **einem** Modul. Die
Schnittstelle für Apps nutzt es, und ebenso der eigene Schreiber der
Plattform, der Flottendienst der Zentrale (Herkunft `platform:fleet`). Der
Flottendienst findet seine Objekte über den Quellschlüssel und kann eine
Gruppe, die ein anderer angelegt hat, nie beschreiben. Die Gruppen
`owner.*`, die Menschen pflegen, bleiben also deren Gruppen. Zwei
Korrekturen stellen nur her, was §2.7 schon versprach: Eine **unveränderte
Beziehung** schreibt keine Zeile mehr (vorher bei jedem Schreiben eine
neue), und ein Schreiben ohne Änderung erzeugt kein Ereignis. Die Typliste
nennt die semantische ID ausgeschrieben (`semantic_iri`).

## Deutsche Zusammenfassung (Nachtrag v0.4 — der entfernte Leser)

Eine App auf einem **anderen Knoten** kann den Zwilling dieses Knotens
live lesen, durch den Tunnel aus RFC-0033 Stufe 2. Bisher schlug der
Zwilling jeden Aufrufer in der Instanzliste des eigenen Knotens nach,
und ein Leser von anderswo stand dort nicht. Gemessen am 25.09.: Der
Tunnel trug den Aufruf, die Anmeldung nahm den Schlüssel an, und der
Zwilling lehnte ab.

Jetzt legt der Betreiber des Knotens, der die Daten hält, einen
**entfernten Leser** an:
`oaap data twin add-reader <label> --tenant <t> --reads <typ,typ>`.
Das erzeugt den Maschinen-Prinzipal `remote:<label>` im Mandanten und
eine Eintragung mit den erlaubten Typen, und es stellt einen Schlüssel
aus. Der Schlüssel wird einmal angezeigt und gehört in die Destination
auf dem äußeren Knoten, nicht in die App.

- **Nur lesen.** Der Leser bekommt je Typ eine Nutzungs-Bindung und
  sonst nichts. Beide Schreibwege lehnen ihn mit einem eigenen Satz ab.
  Schreiben über Knoten hinweg wäre eine eigene Entscheidung, denn die
  Daten gehören der Seite, die sie hält.
- **Nur die genannten Typen, nur der eigene Mandant.** Kein Typ ist
  voreingestellt, und der Mandant kommt aus der Eintragung, nie aus der
  Anfrage.
- **Warum keine Schein-Instanz** in der Instanzliste: Jeder andere Leser
  dieser Liste müsste dann wissen, dass ein Eintrag gar nicht auf diesem
  Knoten läuft.

## Deutsche Zusammenfassung (Nachtrag v0.3 — das Ereignis-Relais)

**Die `events`-Tabelle hat jetzt einen Leser.** Seit RFC-0031 legt jede
Schreibung im Zwilling eine Zeile in `events` ab; niemand holte sie ab.
Das **Relais** (RFC-0032 Bauplan Schritt 2) veröffentlicht sie am Broker
— `oaap/<mandant>/<typ>/<objekt>/<gruppe>`, bei einer Zusammenführung
eine Ebene höher —, „retained", damit ein später Abonnent die letzte
Nachricht je Thema trotzdem sieht. Die Nachricht bleibt dünn: *dass*
sich etwas geändert hat, nicht *was*; den Wert holt man beim Zwilling.

**Jörgs zwei Entscheidungen vom 12.09.:** Das Relais ist ein **eigener
Dienst** (`relay`, gleiches Image wie `twin`) am Profil **`broker`** —
ohne Broker kein Relais, die Ereignisse warten dann, und das Portal
sagt es. Und es meldet sich mit einem **eigenen Plattform-Geheimnis**
an (`oaap.events.broker` 0.2), nicht mit einem Schlüssel je Mandant.

**`states`**: je veröffentlichter Gruppenänderung eine Zeile mit dem
Stand der Gruppe in dem Moment, in dem das Relais sie liest. Schreibt
nur das Relais. Bei einem Rückstand (Broker war weg, oder das Relais
lief noch nie) ist das der *heutige* Stand, nicht der vom Zeitpunkt des
Ereignisses — die Geschichte steht weiter in den append-only-Tabellen,
`states` ist keine zweite Kopie davon.

**Verlustfreiheit, konkret:** Erst bestätigt der Broker die
Veröffentlichung, dann schreiben Schnappschuss und Wasserstand in
**einer** Transaktion. Absturz dazwischen → eine Nachricht geht beim
Neustart ein zweites Mal raus, was nichts schadet. Das Relais spricht
**MQTT v5**, weil unter 3.1.1 ein Broker auch eine *verweigerte*
Veröffentlichung wie eine angenommene bestätigt — dann liefe der
Wasserstand über Nachrichten hinweg, die nie ankamen.

**Fürs Portal** meldet `/internal/twin/outbox` je Mandant, wie viele
Ereignisse warten und wie lange sich das Relais nicht gemeldet hat —
Zählungen und Zeiten, nie Werte.

## Deutsche Zusammenfassung (v0.2)

**Der einzige Dienst, mit dem eine App für gemeinsame Mandantendaten
spricht** (RFC-0031 Schritt 3), jetzt ergänzt um Schritt 5: den
Zwillings-Browser im Portal. Objekte, Gruppen, Attribute, Relationen
und Aktivitäten je Mandantenschema (`twin_<mandant-id>` im `store`),
**append-only**. Herkunft und Mandant kommen für eine App weiterhin
ausschließlich aus ihrem Berechtigungsnachweis (Maschinen-Prinzipal
`instance:<name>`, RFC-0027) — für einen MENSCHEN neu seit 0.2 aus
einem zweiten, ausschließlich dem Portal vorbehaltenen Zugang (siehe
unten), nie aus der Anfrage selbst.

**0.2 baut Schritt 5, additiv — nichts, was 0.1 schon konnte, wird
enger:** `?at=` (der Datumsregler) auf jedem Lesen; der Baum, aus
wiederholten Lesevorgängen aufgebaut, nicht aus einer rekursiven
Datenbankabfrage; Zusammenführen und Auflösen von Dubletten (§3.6) —
menschliche Handlungen, protokolliert, jederzeit umkehrbar, weil
Gruppen nie verschmolzen, nur umgehängt werden; Anlegen eines
Mandanten-Typs — bewusst schmal: nur eine neue Gruppe an einem schon
vorhandenen Objekttyp, nie ein ganz neuer Objekttyp, nie eine Änderung
eines bestehenden. Ein zweiter Berechtigungsweg (`/internal/*`)
erschließt all das für einen Menschen, ohne den bestehenden,
maschinen-only Weg (`/twin/*`) im Geringsten zu verändern: das Portal
weist sich mit demselben geteilten Schlüssel aus, den `identity` schon
verlangt (RFC-0015 Nachtrag A4), und reicht die bereits geprüfte
Person als drei vertrauenswürdige Kopfzeilen weiter — die eigentliche
Anmeldung verlässt das Portal nie.

**Bewusst noch nicht gebaut**: Referenzsuche, `restricted`-Gruppen, der
Outbox-Leser (RFC-0032), und vor allem **die Generalprobe (D8)** —
unverändert seit 0.1: eine Generalprobe bekommt absichtlich **gar
keinen** Zwilling-Schlüssel, weil ihre eigene Schema-Kopie noch nicht
existiert. Lieber ehrlich verweigert als halb gebaut.

**Ein echter Fund beim Bau, nicht nur im Code:** die Herkunft eines
mandanteneigenen Typs hieß bislang das bloße Wort `tenant` — dieselbe
Zeichenkette für jeden Mandanten des Knotens. Zwei Mandanten, die
zufällig denselben Schlüssel wählen, hätten sich damit unbemerkt einen
Typ geteilt. Jetzt `tenant:<mandant-id>`, wie `app:<id>`/`model:<id>`
es schon vormachen — Einzelheiten in `oaap.data.model` 0.2s eigenem
Nachtrag.

**Nachtrag nach der ersten Live-Prüfung (2026-09-10):** der Maschinen-
Schlüssel wird jetzt mit RFC-0027s `--instance`-Bindung ausgestellt, auf
den reservierten Wert `oaap.twin` — nicht mehr ungebunden. Ein
ungebundener Schlüssel wird von `identity` nirgends außer nach Rolle
und Mandant abgewiesen; er hätte damit auch jede andere App im selben
Mandanten mit derselben Rolle geöffnet, nicht nur `/twin/*` — live auf
`oaap-test` nachgewiesen, siehe CURRENT_STATE 125.

**Nachtrag nach Schritt 4 (2026-09-10):** die Referenz-Apps
Partnerverwaltung (Owner) und RACI (Contributor) beweisen RFC-0031 §9
Schritt 1 und 3 jetzt live auf `oaap-test`, mit echtem Postgres —
Owner legt mit Kern-Gruppe an, Contributor schreibt seine eigene
Gruppe auf einem fremden Objekt, und ein Leser sieht beide Gruppen
zusammen. Dabei fiel eine zweite Stolperstelle auf: `OAAP_TWIN_URL`
endet bereits auf `/twin`, weil die Caddyfile-Route den Pfad
unverändert weiterleitet; ein Aufrufer hängt nur den Unterpfad an
(`{OAAP_TWIN_URL}/objects`), nie ein zweites `/twin` — §2.2 nennt das
jetzt ausdrücklich, nachdem Partnerverwaltungs erster Bau genau diesen
Fehler machte (404 vom Zwilling selbst, nicht vom Gateway — das
Erkennungszeichen).

Der Dienst läuft als eigener, kleiner Plattform-Container (`twin`),
am selben Knotenprofil `store` wie `oaap.data.store` selbst, erreichbar
ausschließlich über die Gateway-Route `/twin/*` — eine App-Instanz kann
ihn wegen der Netz-Isolation (RFC-0016) sonst gar nicht erreichen. Das
Schema-Passwort (RFC-0031 §7: „einmal gezeigt, nie einer App, nur
`oaap.data.twin`") liegt in einer Datei, die ausschließlich dieser
Container lesend mountet.

## Deutsche Zusammenfassung (0.9)

Der Zwilling wird eine MCP-Quelle. Auf einem Knoten mit dem Profil
`store` findet jedes MCP-Gateway eines Mandanten in seiner Quellenliste
zusätzlich die Quelle `twin`. Sie hat eine Tür auf der Seite des Gateways
wie jede App-Quelle, und die Tür trägt die angemeldete Person durch
identity. Der Mandant kommt aus einer Kopfzeile, die nur diese Tür setzt.

Drei Lesewerkzeuge:
- `twin_types`: die Objekttypen.
- `twin_search`: Suche im Titel, wahlweise je Typ, 50 je Seite.
- `twin_object`: ein Objekt mit Gruppen, Beziehungen (mit Titeln) und Aktivitäten.

Ohne Person gibt es nur den Katalog. Schreiben geht über MCP nicht.
Wie jede Quelle ist der Zwilling im Gateway rot, bis der Betreiber
Werkzeuge in eine Sicht freigibt.

## Deutsche Zusammenfassung (0.8)

Die Liste der Objekte eines Typs kann jetzt suchen (`q`: alle Wörter im
Titel) und blättern (`offset`). Damit liest eine App nicht mehr alles und
schneidet bei 500 ab (RFC-0118 P6).

## Deutsche Zusammenfassung (0.10 — Integrations-Clients und die Tür /twin/v1, RFC-0120 Stufe 0)

Ein Integrations-Client `client:<name>` ist ein Programm außerhalb der Plattform, etwa ein
Graph-Viewer, ein Modellierungswerkzeug oder ein Dashboard. Er gehört zu einem Mandanten und liest
genau die Typen, für die der Betreiber ihn bindet (`oaap data twin add-client`). Sein Schlüssel
gilt nur für den Zwilling, wird einmal gezeigt und läuft höchstens 365 Tage. Die neue Tür
`/twin/v1` nennt dem Aufrufer seine Typen (`/twin/v1/types`) und beschreibt sich selbst als
OpenAPI 3.1 (`/twin/v1/openapi.json`). Schreiben kann ein Client noch nicht; das kommt mit Stufe 3.
Schlüssel für Plattform-Prinzipale und mit Plattform-Begrenzungen stellt nur die Plattform aus.

## Deutsche Zusammenfassung (0.11 — die Lesewege der Tür /twin/v1, RFC-0120 Stufe 1)

Ein Programm außerhalb der Plattform kann den Zwilling seines Mandanten jetzt richtig lesen:

- **Listen** je Typ, nach Titel geordnet, seitenweise mit einer Blätter-Marke. Gefiltert wird
  nach Attributwerten, passend zum Werttyp des Attributs (Zahl, ja/nein, Datum, Text; dazu
  `in` und `has`). Ein falscher Filter wird mit einem Satz abgelehnt.
- **Ein Objekt** einzeln abrufen.
- **Nachbarschaft** eines Objekts bis Tiefe 5 sowie die **kürzesten Wege** zwischen zwei Objekten.
- **Export** aller Knoten und Kanten als JSON oder GraphML, also das, was ein Graph-Viewer lädt.
  Persönliche Attribute fehlen darin.
- **Änderungs-Feed** in Reihenfolge, für einen Abgleich, der nichts verpassen darf.

Jede Antwort gilt für einen Zeitpunkt `at` (ohne Angabe: jetzt) und gibt so wieder, wie der
Zwilling damals aussah. Gezeigt werden nur Objekte der Typen, für die der Aufrufer gebunden ist.
Eine Beziehung erscheint nur, wenn beide Enden sichtbar sind.

## Deutsche Zusammenfassung (0.12 — Werte mit Zeitraum, geprüfte Werte, Messreihen; RFC-0120 Stufe 2)

- **Werte werden geprüft, an jeder Tür:** App, Portal, Flotte und Zeiträume prüfen jeden Wert
  gegen den Werttyp seines Attributs, bevor etwas geschrieben wird. Ein falscher Wert lehnt den
  ganzen Schreibvorgang ab, mit einem Satz. „120“ für eine ganze Zahl wird zur Zahl 120; ein
  leeres Feld ist „kein Wert“. Nur die Plattform selbst (Flotte) verliert bei einem falschen Wert
  nur diesen einen, damit ein seltsamer Messwert nie den Flottenzwilling anhält.
- **Werte mit Zeitraum:** Ein Attributtyp kann sagen `"periodic": true` (mit Einheit). Dann
  stehen mehrere Werte nebeneinander, jeder für einen Zeitraum, mit Quelle und Güte – eine
  Kennzahl je Jahr oder Quartal. Zeiträume eines Attributs dürfen sich nicht überschneiden;
  dieselben Grenzen noch einmal korrigieren, `null` zieht zurück; nichts wird gelöscht.
  Eingetragen wird von einer App oder im Portal auf der Seite des Objekts (Formular „Werte mit
  Zeitraum“), gelesen je Zeitraum (Liste, Zeitfenster) und als Wert des Objekts: der Zeitraum,
  der jetzt gilt, sonst der zuletzt abgelaufene – mit seinen Grenzen, damit niemand 2025 für
  heute hält.
- **Messreihen für Personen und Clients:** Ein Integrations-Client liest die Reihen der Objekte,
  die er lesen darf; eine Person sieht sie auf der Objektseite als Verlaufslinie (24 Stunden bis
  ein Jahr). Gemessene Werte bleiben Reihen, gemeldete Kennzahlen sind Zeiträume (D4).

## Deutsche Zusammenfassung (0.13 — Modellieren und Abgleich; RFC-0120 Stufe 3)

- **Clients dürfen schreiben:** Ein Integrations-Client bekommt neben „liest“ jetzt „schreibt“
  (Typen, deren Objekte er anlegt und auf denen er seine eigenen Gruppen pflegt) und „modelliert“
  (er darf eigene Typen des Mandanten anlegen). Die Mandanten-Verwaltung setzt beides auf der
  Seite *Zugänge → Integration*. Alles, was ein Client schreibt, hat die Herkunft
  `client:<name>`. Die Schreibregel des Zwillings gilt unverändert: Eine Gruppe, die eine Person,
  eine App oder die Plattform angelegt hat, wird ihm mit dem Namen des Besitzers verweigert –
  niemand überschreibt jemanden.
- **Typen des Mandanten:** Ein modellierender Client legt Objekttypen an; sie heißen
  `t.<Mandantenkürzel>.<Name>`. Attribut-, Beziehungs- und Gruppenschlüssel werden
  wiederverwendet, wenn sie schon mit derselben Bedeutung existieren, und abgewiesen, wenn sie
  etwas anderes bedeuten. Nur hinzufügen, nie wegnehmen; derselbe Aufruf noch einmal ändert nichts.
- **Abgleich:** Upsert über den eigenen Schlüssel des Werkzeugs (zweimal = ein Objekt), Beziehungen
  über den Schlüssel des Ziels, Umbenennen nur durch den Besitzer (der alte Titel bleibt lesbar),
  Stapel bis 500 Schritte in einer Transaktion unter einer Kennung (dieselbe Kennung noch einmal
  schreibt nichts), Stilllegen statt Löschen: weg aus allem Lesen von heute, in der Geschichte
  noch da, nie wieder beschrieben.
- **Webhooks:** Ein Client meldet eine https-Adresse im Internet an; jede Änderung, die er lesen
  darf, geht signiert dorthin (HMAC mit einem Geheimnis, das er einmal sieht), in Reihenfolge,
  ohne seine eigenen. Fehler: wachsende Wartezeit, nach zehn Fehlversuchen angehalten, im Portal
  sichtbar, wieder aufnehmbar ohne Verlust. Nie ins Netz der Plattform; ein geschlossener Mandant
  verschickt keine. Eingehende Webhooks: siehe 0.14 (§2.26).

## Deutsche Zusammenfassung (0.14 — eingehende Webhooks; RFC-0120 D13)

- **Empfänger:** Ein System, das nur Webhooks kann, schickt seine Änderungen an einen Empfänger
  eines Integrations-Clients: `/twin/v1/inbound/<client>/<name>`. Es braucht keinen OAAP-Schlüssel,
  sondern signiert mit dem Geheimnis des Empfängers. Das Geheimnis wird einmal gezeigt.
  Unterstützt sind drei Formen: unsere eigene Signatur, HMAC über den Rumpf (wie bei GitHub oder
  Forgejo) und ein fester Token im Header (die schwächste, benannt).
- **Zuordnung (wie ein Mapping beim eingehenden IDoc):** JSON, kein Code, der Zwilling holt nichts
  selbst. Sie legt fest, wo die Liste im Rumpf steht, welche Regel bei welchem Ereignis greift,
  welches Feld der Schlüssel ist und welches Feld in welches Attribut welcher Gruppe geht. Typ und
  Gruppen stehen fest in der Zuordnung und kommen nie aus der Nachricht. Daraus wird ein Stapel
  (§2.24) mit den Rechten und der Herkunft des Clients: dieselbe Schreibregel, alles oder nichts.
- **Wiederholung schadet nicht:** Die Zustell-Kennung (ein Feld, ein Header oder sonst der Hash
  des Rumpfs) wird zur Stapelkennung. Dieselbe Zustellung noch einmal schreibt nichts.
- **Antworten:** 200 geschrieben; 401 Signatur falsch; 404 unbekannt; 413 zu groß; 422 die
  Zuordnung oder die Schreibregel hat abgelehnt. Dann ist nichts geschrieben, und der Satz steht
  auf der Seite *Integration*.

## Deutsche Zusammenfassung (0.15 — Status; RFC-0120 Stufe 4)

- **Status am Typ erklärt:** Ein Objekttyp kann einen Status festlegen: die Werte (z. B. geplant,
  aktiv, stillgelegt), den Anfangswert und die erlaubten Übergänge. Je Übergang lässt sich
  festlegen, wer ihn machen darf: der Besitzer des Objekts, die Schreibenden (Apps oder Clients)
  oder Personen. Ein modellierender Client legt das mit seinem Typ an und kann später nur
  ergänzen. Eine App legt es in ihrem Manifest fest.
- **Wechseln:** über die Tür, im Portal auf der Objektseite, als Schritt eines Stapels oder aus
  einer Zuordnung für eingehende Webhooks. Ein Übergang, der nicht erklärt ist, wird abgewiesen;
  der Satz nennt, wohin es von hier aus geht. Jeder Wechsel wird angehängt, mit wer, wann und
  warum; nichts wird überschrieben.
- **Lesen:** Der Status kommt mit dem Objekt, mit Stichtag auch der von damals, auf Wunsch mit
  der ganzen Geschichte. Jeder Wechsel ist ein Ereignis (`status.changed`): im Änderungs-Feed, in
  den Webhooks und auf dem Broker unter `…/<Objekt>/status` mit von, nach, wer und warum.
- **Noch nicht:** Status über die eigenen Wege einer App, ein Filter nach Status in Listen, ein
  Status im Portal-Formular *Typ anlegen*, Status per MCP-Werkzeug (Stufe 5).

## Deutsche Zusammenfassung (0.16 — schreibende MCP-Werkzeuge; RFC-0120 Stufe 5)

- Die MCP-Quelle des Zwillings hat drei schreibende Werkzeuge: `twin_set_group` (Werte in eine
  Mandantengruppe), `twin_add_period` (ein Wert mit Zeitraum) und `twin_set_status` (Status
  wechseln). Sie handeln als die angemeldete Person, mit genau den Rechten und Regeln der
  Objektseite im Portal; dahinter steckt derselbe Code.
- Sie sind als schreibend gekennzeichnet. Ein Gateway nimmt sie deshalb erst in eine Sicht auf,
  wenn die Mandanten-Verwaltung sie freigibt. Im Chat bestätigt die Person jeden Aufruf.
- Nur Personen mit Schreibrolle (admin, keyuser, tenant_admin). Alles wird wie im Portal mit dem
  Anmeldenamen festgehalten; Änderungs-Feed und Webhooks sehen, wer es war.
- Nicht angeboten: Objekte anlegen, eigene Beziehungen, Messpunkte – das kann eine Person im
  Portal auch nicht.

## Deutsche Zusammenfassung (0.16.1 — Relais ohne Pause bei Rückstau; RFC-0127 Stufe 1.6)

Das Relais wartet nicht mehr auf die Bestätigung jeder einzelnen Nachricht. Es
schickt einen Stapel ab und wartet dann auf alle Bestätigungen zusammen. Der
Wasserstand rückt in einem Schritt bis zur letzten bestätigten Zeile vor. Steht
noch ein Rückstau an, folgt der nächste Durchgang sofort statt nach 2 Sekunden;
jeder Mandant kommt dabei weiter in jedem Durchgang dran. Gemessen: Bei einer
Quelle schafft das Relais 193 Ereignisse pro Sekunde statt 64, bei zwei Quellen
je 131 statt 41.

## Deutsche Zusammenfassung (0.16.5 — Clients nur für Ereignisse, Tür nach außen; RFC-0127 D14/D15)

- `oaap data twin add-client <name> --tenant <t> --events` legt einen Client an, der im Zwilling
  nichts liest und nichts schreibt. Er bekommt freigegebene Ereignistypen über einen Webhook im
  CloudEvents-Format und kann über Empfänger eigene Ereignisse hereinreichen. Im Portal gibt es
  dafür das Kästchen „Nur Ereignisse". Zusammen mit Lese- oder Schreibtypen wird `--events`
  abgelehnt.
- Ein Webhook im alten Format `oaap-v1` wird für einen Client abgelehnt, der nichts liest, weil er
  nichts tragen würde.
- `/twin/v1` ist jetzt auch an der externen Adresse des Knotens erreichbar, mit derselben
  Schlüsselprüfung wie am Knoten selbst. Dort kommen aber nur Integrations-Clients durch.
  Schlüssel von Apps und entfernten Lesern bekommen 403, eine Anfrage ohne Schlüssel 401.

## Deutsche Zusammenfassung (0.16.6 — Kampagnen-Spiegel)

Nach dem täglichen Abruf schreibt der Knoten die Kampagnen und Kurzlinks
eines Mandanten in dessen Zwilling: Objekte `Campaign` (mit „Teil von“ zur
Elternkampagne) und `ShortLink` (mit „gehört zu“ seiner Kampagne), dazu
Tageszahlen als Reihen (`calls`, bei Kampagnen hochgerollt, und
`arrived`/`stayed`). Herkunft `platform:shortlinks`, nur Zahlen, kein Ziel,
keine Adresse. Der Wegweiser bleibt der Herr, der Zwilling ist Spiegel.

## Deutsche Zusammenfassung (0.16.7 — der Baum gebündelt; RFC-0123 D26)

Der Baum eines Objekts wird jetzt Ebene für Ebene mit wenigen Abfragen
gelesen, statt jeden Knoten einzeln zu laden. Bisher dauerte das bei 1 111
Knoten 8,2 s, und bei Tiefe 4 brach der Dienst ab (RFC-0123 S6). Bis zur
Tiefe (Vorgabe 2, höchstens 5) ist alles offen. Darunter öffnet `expand`
einzelne Knoten (höchstens 50). Ein geschlossener Knoten sagt mit `more`,
wie viele Kinder er hat. Bei 2 000 Knoten ist Schluss (`truncated`). Die
Regeln bleiben dieselben wie auf der Objektseite: Zusammenführung,
stillgelegte Objekte, Gültigkeit am Stichtag. Das Portal zeigt dazu
„aufklappen (n)“ und „zuklappen“, ohne JavaScript.

## Deutsche Zusammenfassung (0.17 — Freigabe für Partner; RFC-0145 Stufe 1)

Eine Freigabe ist ein Integrations-Client, der nur einen Teilbaum liest:
ab einem Wurzelobjekt (dem Konto eines Kunden) entlang der genannten
Beziehungen nach unten, nur Objekte der Typen, die er liest. Ein Objekt
eines anderen Typs beendet den Weg. Eine Funktion, `in_share`, entscheidet
für jeden Leseweg von `/twin/v1`, die Zeitreihen, den Änderungsstrom und
die Webhooks. Was draußen liegt, antwortet wie ein Objekt eines fremden
Typs mit 404. Es gehen nur die genannten Gruppen mit, personenbezogene
Felder nur einzeln benannt.

Der Teilbaum wird gemerkt und nur neu gegangen, wenn ein Ereignis eines
seiner Typen dazukam. Fällt ein Objekt heraus oder kommt zurück, steht im
Strom der Freigabe `share.left` bzw. `share.entered`, an der richtigen
Stelle und bei erneutem Lesen wieder. Angelegt wird eine Freigabe mit
`oaap data twin add-client … --share-root --share-relations` oder im Portal
unter *Integration → Freigaben für Partner*. Eine Freigabe schreibt nie.

## Deutsche Zusammenfassung (0.22 — eingehende Freigabe entfernen; RFC-0145 §13.4)

Der Partner kann eine eingehende Freigabe jetzt selbst entfernen.

- **Wer und wie:** Der tenant_admin tippt den Namen der Freigabe ein, im
  Portal unter *Integration → Eingehende Freigaben*. Solange die Freigabe
  gerade gelesen wird, wird abgelehnt.
- **Was geschieht:** Die Kopie wird ganz gelöscht. Jedes Objekt bekommt sein
  eigenes `object.erased`, in der Spur steht für alle zusammen eine Zeile mit
  der Anzahl. Danach verschwindet die Zeile der Freigabe samt Schlüssel und
  Klingel-Geheimnis. Die Typen der Kopie bleiben registriert, der Name kann
  wieder eingelöst werden.
- **Laufende Freigabe:** Nach dem Löschen meldet die Plattform die Klingel
  beim Anbieter ab. Den Schlüssel beim Anbieter kann der Partner nicht widerrufen; er bleibt
  gültig, bis der Anbieter die Freigabe beendet.
- **Der Anbieter erfährt es** über die Klingel: Sie antwortet jetzt auf ein
  Klingeln wie auf eine Löschnachricht mit 410. Der Webhook hält dann sofort
  an und der Weg schließt sich, ohne vorher zehn Fehlversuche abzuwarten.
- **Indizes** (0.1.476): Jeder Fremdschlüssel der Zwillingstabellen hat jetzt
  einen Index auf der verweisenden Seite. Ohne ihn dauerte das Entfernen
  einer Kopie mit 11 109 Objekten über zehn Minuten.

## Deutsche Zusammenfassung (0.21 — Löschnachricht nach dem Ende einer Freigabe; RFC-0145 §13)

Eine Löschung erreicht jetzt auch den Partner einer beendeten Freigabe.

- **Der Weg:** Der Schlüssel ist nach dem Ende widerrufen, aber das
  Geheimnis der Klingel bleibt auf beiden Seiten. Der Webhook der Freigabe
  steht beim Anbieter still, mit Datum des Endes, Adresse und Geheimnis
  bleiben.
- **Anbieter:** Jede Löschung legt je Webhook einer Freigabe, die das Objekt
  hielt, eine Nachricht in den Ausgang. Bei einer laufenden Freigabe trägt
  der Strom die Löschung, die Nachricht wird nicht gesendet. Bei einer
  beendeten schickt der Dienst `hooks` eine signierte Nachricht an die
  Klingel. Sie trägt nur die Kennungen, keinen Typ, Titel oder Wert.
- **Partner:** Seine Klingel nimmt die Nachricht nur bei einer beendeten
  Freigabe an. Er löscht genau diese Kopien ganz, nie Kopien einer anderen
  Freigabe oder eigene Objekte, und führt eine Spur. Falsches Geheimnis,
  alte Zeit, laufende Freigabe: nichts wird gelöscht.
- **Sichtbar:** Vorschau und Seite „Löschungen“ sagen je beendeter Freigabe,
  ob die Nachricht angekommen ist.
- **Schließen:** Der Weg bleibt offen, bis der Partner mit 410 antwortet oder
  der tenant_admin ihn ausdrücklich schließt (Name der Freigabe tippen).

## Deutsche Zusammenfassung (0.20 — Löschen im Zwilling; RFC-0090 D6, RFC-0145 Stufe 3)

Löschen gibt es jetzt, ausdrücklich und mit Spur ohne Inhalt.

- **Wer:** Der tenant_admin löscht im eigenen Zwilling, Objekte der Plattform
  nur der server_admin, der Betreiber am Knoten mit `oaap data twin erase`.
  Eine Kopie aus einer Freigabe löscht der Anbieter. Ist die Freigabe
  beendet, darf der Partner sie selbst löschen.
- **Wie:** Erst kommt eine Vorschau, die nur zählt und keine Werte zeigt.
  Dann wird der Titel genau eingetippt und ein Grund angegeben (8–200
  Zeichen, ohne Namen).
- **Was:** Werte samt ganzer Geschichte, Ereignisse, Schnappschüsse,
  Statuswechsel, frühere Titel, Kopien im Ereignisspeicher, Zeitreihen und
  zusammengeführte Objekte. Wahlweise geht auch die Hülle (Objekt, Titel,
  Schlüssel, Beziehungen anderer darauf); ohne das bleibt sie stehen.
- **Spur:** Sie hält nur fest, wann, wer, welcher Typ, wie viele Zeilen und
  aus welchem Grund. Nie Titel, Schlüssel oder Wert.
- **Weitergabe:** `object.erased` geht in den Änderungsstrom, mit Typ. Jede
  Freigabe, die das Objekt enthielt, bekommt es in ihren eigenen Strom. Der
  Partner löscht dann seine Kopie ganz und führt eine eigene Spur. Das
  Relais leert die gespeicherten MQTT-Nachrichten des Objekts.
- **Was Löschen nicht erreicht:** ältere Sicherungen bis zu ihrem Ablauf,
  was der Tresor schon abgeholt hat, und den Partner einer schon beendeten
  Freigabe.

## Deutsche Zusammenfassung (0.19 — personenbezogene Felder und Ende einer Freigabe; RFC-0145 Stufe 3)

Eine Freigabe nennt jedes personenbezogene Feld, das mitgehen darf,
einzeln und mit Begründung (`--share-personal 'feld=Begründung'`, im Portal
eine Zeile je Feld). Nur diese Felder gehen mit, auch im Export. Bisher ließ
der Export jedes personenbezogene Feld weg, auch ein genanntes. Modell und
Ticket nennen die Felder mit Begründung. Beim Partner stehen sie an der
eingehenden Freigabe und auf jedem Objekt der Kopie.

Lehnt der Anbieter das Lesen ab, vermerkt der Partner das Datum
(`ended_at`). Die Kopie bleibt, bekommt aber nichts mehr, und Seite und
Objekte sagen „Freigabe beendet am …“. Gelingt ein späteres Lesen wieder,
verschwindet der Vermerk. Was noch fehlt, ist `object.erased`, denn eine
Löschung im Zwilling gibt es noch nicht (RFC-0090).

## Deutsche Zusammenfassung (0.18 — eingehende Freigabe; RFC-0145 Stufe 2)

Die Seite des Partners. Der Anbieter erzeugt an seiner Freigabe eine
Kopplung der neuen Art `twin-share`. Das Ticket zeigt vorher, was geteilt
wird, und hat keinen Browser-Link, denn ein Mensch soll den Schlüssel nie
sehen. Der Partner fügt das Ticket auf seiner Plattform unter *Integration →
Eingehende Freigaben* ein. Sein Portal löst ein und gibt den Schlüssel direkt
an den eigenen Zwilling (Tabelle `share_in`).

Der Dienst `hooks` holt dann selbst ab. Zuerst nimmt er die Marke im
Änderungsstrom, dann das Modell (`GET /twin/v1/model`, neu) und den Export.
Daraus legt er beim Partner Typen an (`t.<Mandant>.<Name>Knoten`, Gruppen je
Typ, Beziehungen je Typenpaar) und schreibt die Objekte als Kopie unter
`share:<Name>`, mit der Kennung des Anbieters als Schlüssel. Danach liest er
den Strom ab der Marke: bei Klingeln sofort, sonst alle 15 Minuten.

Ein Objekt, das aus der Freigabe fällt, bleibt in der Kopie und wird als
ausgetreten markiert. Seine Beziehung endet wie beim Anbieter. Die Kopie ist
schreibgeschützt; der Partner hängt seine eigenen Objekte an sie an. Lehnt
der Anbieter ab (Schlüssel widerrufen), hört das Lesen auf, und die Seite
sagt es.

## Deutsche Zusammenfassung (0.24 — was `bestand` brauchte; RFC-0123 Stufe 1, RFC-0145 §14.1)

Vier Dinge kamen beim Bau der App `bestand` dazu. **Beziehungen tragen
Werte** (erster Teil von RFC-0125 §8): Ein Beziehungstyp nennt im Manifest
seine `annotations`, das sind Attributtypen. Deren Werte stehen an der
Beziehung selbst, werden wie Gruppenwerte geprüft und mit der Beziehung
gelesen. So hält `bestand` fest, wofür ein Ansprechpartner zuständig ist.
**Instanzen schreiben über `/twin/v1`** mit ihrem Plattformschlüssel:
Anlegen, Gruppen, Zeiträume, Status, Stapel. Typen und Webhooks bleiben
den Integrations-Clients vorbehalten. **Eigene Gruppentypen** darf eine App
schreiben, sobald der Objekttyp im Mandanten aktiv ist. **Freigaben folgen
Beziehungen rückwärts** (`^stockPartOf`), weil `bestand` den Baum vom Kind
zum Elternknoten schreibt. Jede Richtung gilt nur für ihre eigenen
Schlüssel, deshalb klettert eine Freigabe nie nach oben.

## Deutsche Zusammenfassung (0.26 — Gruppe je Instanz vergeben; RFC-0146 D11)

Eine Instanz darf eine Gruppe schreiben, die im Mandanten nicht aktiv ist,
wenn der Mandant sie ihr mit einem Schreibrecht vergeben hat. Nur eine solche
Vergabe zählt, nicht eine Gruppe, die ein Manifest an seine Bindung schreibt.
Gruppen gehören weiter dem, der sie angelegt hat.

## Deutsche Zusammenfassung (0.27 — Herkunft je Instanz; RFC-0146 D12)

Eine Instanz eines Pakets mit Rechten je Instanz (Node-RED) schreibt im
Zwilling als `app:node-red:<instanz>`. Zwei solche Instanzen teilen sich
keine Schlüssel, Gruppen oder Objekte mehr. Alle anderen Apps schreiben wie
bisher als `app:<app>`; nichts Bestehendes zieht um. Das Portal zeigt
„App node-red (inv1-flows)“.

## Deutsche Zusammenfassung (0.27.1 — der Client bringt den Zwilling mit)

Ein Mandant ohne App mit Datenmodell hatte keinen Zwilling. Ein Integrations-Client bekam zwar
einen Schlüssel, jeder Aufruf endete aber mit 409 „this tenant has no twin yet“ (Spike P4 zu I-92,
Befund B1). Jetzt legen `add-client` und der Portal-Auftrag den Zwilling an, falls er fehlt, und
zwar vor dem Schlüssel. Ein von Hand angelegtes Schema ohne Geheimnis wird dabei repariert.
Referenz 0.1.493.

## Deutsche Zusammenfassung (0.30 — die Beschreibung der Tür für das Portal; RFC-0147 Stufe 3)

Das Portal holt die OpenAPI-Beschreibung der Tür über `GET /internal/twin/openapi`. Ohne Client
sind es nur die Pfade. Mit `client=<name>` ist es genau das Dokument, das dieser Client selbst
unter `/twin/v1/openapi.json` bekommt, aus derselben Funktion. Ein Client eines anderen
Mandanten ergibt 404, eine Person ohne Admin-Rolle 403. Die Seite „Schnittstellen“ zeigt das
Dokument lesbar.

## Deutsche Zusammenfassung (0.29 — Schreiben über MCP, Grenze je Client; RFC-0147 Stufe 2)

- **Schreiben über MCP:** Ein Client, der schreibt, bekommt fünf zusätzliche Werkzeuge:
  Objekt anlegen oder ändern über den eigenen Schlüssel, Gruppe schreiben, Wert mit Zeitraum
  anlegen, Status ändern, Stapel. Jedes läuft über die Schreibroute der Tür, mit ihren
  Prüfungen und Sätzen. Das gilt auch für einen modellierenden Client, der seine selbst
  angelegten Typen schreibt (gefunden auf oaap-test). Ein lesender Client sieht diese
  Werkzeuge nicht. Stilllegen gibt es weiterhin nur über REST.
- **Grenze je Client:** Standardmäßig sind 120 Aufrufe pro Minute erlaubt, REST und MCP
  zusammen. Darüber antwortet die Tür mit 429, einem Satz und `Retry-After`. Gezählt wird in
  einer Tabelle des Mandanten, damit alle Prozesse dasselbe Budget sehen. Der Mandanten-Admin
  stellt die Grenze auf der Seite *Integration* ein.
- **Übergabe:** Den Schlüssel eines Clients übergibt die Kopplung `twin-client`.

## Deutsche Zusammenfassung (0.28 — die Tür über MCP und die Nutzung der Clients; RFC-0147 Stufe 1)

- **`/twin/v1/mcp`:** Die Lesewege der Tür stehen jetzt auch als neun lesende MCP-Werkzeuge
  bereit. Es gelten derselbe Schlüssel, dieselben Aufrufer und dieselben Rechte wie bei REST.
  Jedes Werkzeug ruft intern genau eine GET-Route der Tür auf, als derselbe Aufrufer. Ein
  Werkzeug kann deshalb nie mehr sehen als die Route.
- **Englisch:** Die Beschreibungen der Werkzeuge sind englisch und fest. Die Typen des Clients
  liefert `twin_types`. Am externen Namen kommt nur ein Client herein.
- **Nutzung:** Jeder Aufruf eines Clients wird gezählt, je Tag, Eingang (REST/MCP), Operation
  und Ergebnisklasse. Gezählt werden nie Inhalte oder Kennungen. Dazu kommt die letzte
  Abweisung in Worten. Die Daten liegen 400 Tage im Zwilling des Mandanten. Die Seite
  *Integration* zeigt sie dem Mandanten-Admin.
- Schreibende Werkzeuge, die Grenze je Client und die Übergabe per Kopplung folgen in Stufe 2.

## Deutsche Zusammenfassung (0.31 — was ein Connector braucht)

- **Suchen:** Die Liste `GET /twin/v1/objects` sucht mit `q` nach Wörtern. Jedes Wort muss im
  Titel oder in einem Text- oder Auswahlwert einer sichtbaren Gruppe vorkommen.
  Personenbezogene Attribute werden nie durchsucht. Mit `qin=title` sucht sie nur in den Titeln.
- **Mehrere Typen:** `type` darf eine Liste sein oder ganz fehlen. Dann liefert die Liste alle
  Typen, die der Client lesen darf.
- **Oder-Filter:** Mit `any` muss mindestens eine von mehreren Bedingungen gelten. `where`
  bleibt „alle müssen gelten“.
- **Status:** `status=a,b` filtert nach dem Status. Jedes Objekt in der Liste trägt seinen
  Status.
- **Sortieren und zählen:** `order` sortiert nach Titel oder Anlagezeitpunkt, auf- oder
  absteigend. `count=true` liefert die Zahl der Treffer.
- **Versionen:** Jedes Objekt hat eine Version, die Nummer seines letzten Ereignisses. Lesen
  liefert sie als `ETag`. Schreiben mit `If-Match` antwortet 412, wenn sich das Objekt
  inzwischen geändert hat. `If-None-Match: *` legt nur neu an. Im Stapel gibt es das noch nicht.
- **Semantische IDs:** Ein modellierender Client kann auch Gruppen, Attributen und Beziehungen
  eine semantische ID geben. Eine Gruppe steht dabei für ein AAS-Teilmodell. Wo keine war, kann
  er an eigenen Objekt- und Gruppentypen eine nachtragen; ändern geht nie. `GET /twin/v1/model`
  zeigt die IDs.

## Deutsche Zusammenfassung (0.32 — was ein Modellierungswerkzeug im Browser braucht)

- **Zusatzattribute an Beziehungen:** Ein modellierender Client kann beim Anlegen einer
  Beziehung `annotations` angeben, also Werte, die auf der Kante selbst stehen (z. B.
  „Abhängigkeitsart“, „Versatz“). An eigenen Beziehungstypen darf er später weitere ergänzen,
  nie welche entfernen. `GET /twin/v1/model` zeigt sie jetzt, dazu die Gruppen, die eine
  Beziehung tragen.
- **Probelauf:** Ein Stapel mit `"dry_run": true` führt jede Operation probeweise aus, nennt
  jede Abweisung mit ihrer Nummer und nimmt am Ende alles zurück. So kann ein Werkzeug vor dem
  Abgleich zeigen, was neu, geändert oder unverändert wäre.
- **Versionen im Stapel:** Jede Operation kann `if_match` (bzw. beim Anlegen
  `if_none_match: "*"`) tragen. Die Regel ist dieselbe wie bei den Headern. Hält sie nicht,
  antwortet der ganze Stapel 412 und schreibt nichts.
- **Aufrufe aus dem Browser:** Der Mandanten-Admin kann einem Client im Portal Herkünfte
  geben (z. B. `https://bdt.example.org`). Die Tür beantwortet dann die Vorabfrage des Browsers
  und gibt die Antworten nur für diese Herkünfte frei. Der Schlüssel liegt dann im Browser --
  das entscheidet der Anbieter des Werkzeugs; mit eigenem Backend braucht es keine Herkunft.

## Deutsche Zusammenfassung (Nachtrag v0.36)

Der Empfänger für fremde Webhooks und Ereignisse hat jetzt dieselbe Grenze wie die übrigen Aufrufe
eines Integrations-Clients: 120 je Minute, solange der Betreiber nichts anderes festlegt. Jedes
Ereignis einer Lieferung zählt einzeln. Wer darüber liegt, bekommt 429 und die Zeit, nach der er
es wieder versuchen darf. Lieferungen und eigene Aufrufe des Clients zählen getrennt, und Anfragen
ohne gültige Signatur zählen gar nicht: Ein Fremder kann den Eingang so nicht sperren.

## Deutsche Zusammenfassung (Nachtrag v0.38 — Freigaben nach dem Umbenennen)

Eine Freigabe bleibt bei der Instanz, die sie angelegt hat, auch unter neuem Namen. Der Schlüssel des Partners gilt weiter.
