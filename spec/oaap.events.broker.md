# oaap.events.broker — The MQTT Broker per Node

- **ID:** `oaap.events.broker`
- **Version:** 0.9
- **Maturity:** draft (0.9: **a locked principal stops reading** -- each
  topic check also asks whether the key's principal still exists and is active,
  §2.4; reference 0.1.564; 0.8: **keys of app instances**, §2.4, and a limit of
  256 KB per message, §3 -- RFC-0162 stage 1; 0.7: commands from the hub, RFC-0089 stage 1 —
  a node key also **reads its own commands**
  (`oaap-fleet/control/+/cmd/<node>/#`), and the hub's principal
  **`oaap.command`** publishes them and does nothing else, §2.4; 0.6: the auth plugin **caches identity's answers
  for 60 seconds**, §3 — without it a persistent session that came back
  with a backlog got nothing until every queued message had been checked
  with identity, one call each; a hub's bridge to an entry with 100000
  queued gave up waiting and tried again every minute, RFC-0085 A4 §18.4,
  measured 2026-11-24; 0.5: a tenant key **reads** its own tree
  and no longer writes there — only platform principals publish under
  `oaap/<tenant>/`, §2.4, RFC-0127 D11, closing the hole measured there
  in §1.5 (F3); 0.4: a persistent session expires after 7 days
  without its client, and the broker starts only once identity answers,
  §3 — RFC-0085 §15, measured 2026-11-13 (expiry with a 1-hour bound: discarded after 3601 s); 0.3: the platform principal **`oaap.watch`** — reads only:
  the broker's own counters under `$SYS/broker/`, the node branches, the
  bridged branch and the fleet tree, §2.4, RFC-0085 stage 2 — measured
  2026-11-12; 0.2.2: a second publisher with the relay principal — the node's own
  care event, `oaap.core.updates` 2.7.8, from the host, §2.3/§2.4 — measured 2026-11-05;
  0.2.1: the broker keeps its data and its place, §2.1 — measured 2026-10-22; 0.2 adds the platform principal `oaap.relay`,
  §2.4, with which `oaap.data.twin` 0.3's outbox relay publishes — the
  first thing that actually arrives on the topic tree)
- **Based on:** RFC-0032 (events, states, and the unified namespace —
  this spec is build-order step 1: the broker; step 2, the relay and
  the `states` table, lives in `oaap.data.twin` 0.3 §2.13), RFC-0011
  (node profiles — this spec registers the profile `broker`, see
  `oaap.core.host` 2.5), RFC-0015 (non-HTTP endpoints — the transport
  this spec uses, referenced not redesigned), RFC-0027 (machine
  principals — how a client authenticates), RFC-0022 (tenant as
  boundary — the topic tree's own boundary-at-the-edge principle)

## 1. Purpose

One **MQTT broker per node**, offered as a platform service — gated by
its own node profile, `broker`, **independent of `store`**: a
back-office tenant has a digital twin but no reason to run real-time
messaging, exactly as a small node has no reason to run Postgres
(`oaap.data.store`).

This spec establishes the broker, its topic tree, and how a client
proves who it is. **Since 0.2 something publishes to it:** the outbox
relay of `oaap.data.twin` 0.3 (§2.13 there) reads every tenant's
`events` table and publishes each row on the tree of §2.2. That relay
is the twin's, not this spec's — this spec only adds the one principal
it logs in with (§2.4) and the service's place beside the broker
(§2.1).

Out of scope for 0.2: a simulated-machine reference app (build-order
step 3), RFC-0028's presence-event MQTT adapter (step 4), a real device
(step 5), guaranteed delivery/edge sync (a separate future capability,
tentatively `oaap.events.queue`, RFC-0032 §2).

## 2. Interface

### 2.1 The service

- A platform service `broker` (Mosquitto with the `mosquitto-go-auth`
  plugin — see §3), reachable on the platform network at all times.
- **Node profile `broker`** (new, registering with RFC-0011 /
  `oaap.core.host` 2.5): a node carries the service only when profiled
  for it, **independent of `store`**. A node without the profile MUST
  NOT run the service.
- **The relay rides on the same profile** (0.2): `oaap.data.twin` 0.3's
  `relay` service is started and stopped together with `broker` — no
  broker, no relay (decision of 2026-09-12). A node with `store` but
  without `broker` keeps recording events; they wait in the outbox and
  the portal says so (`oaap.core.portal` 2.5).
- Two listeners, two very different reachability rules:
  - **WebSocket (port 9001), for browsers.** Reached **only** through
    the gateway's `/broker/*` route, never published to the host
    directly — the same posture `oaap.data.twin`'s `/twin/*` already
    uses. The gateway's `forward_auth` gates *establishing the tunnel*
    to a session with role `user`; the MQTT `CONNECT` inside it still
    needs its own valid key (§2.4) — two gates for this transport only.
  - **Raw TCP (port 1883), for devices that cannot speak HTTP and carry
    no identity (RFC-0015 Stage 1).** Reachable on the platform network
    unconditionally (the relay above, and the simulated-machine
    reference app of build-order step 3, need no host port at all), but
    published to the **host** only when the node ALSO carries the node
    profile `exposed` (RFC-0015's existing purpose: an operator grants
    a non-HTTP port that bypasses the gateway). `broker` alone never
    opens a port on the host — this spec reuses `exposed` rather than
    inventing a second grant mechanism for one platform service.
- `install.sh`/`migrate.sh`: an existing node that gains the `broker`
  profile gets the service on its next update, matching `store`'s own
  pattern; a node without the profile is never touched. **Every**
  compose call that (re)creates the broker — the profile command, the
  update, the migration's safety net — MUST name the same file set,
  including the `exposed` overlay when both profiles are held; a call
  that names the base file alone recreates the broker without its raw
  port (found in the update path while building 0.2, before any node
  held both profiles).
- **Its data directory belongs to the broker's user** (0.2.1).
  `<data>/data/broker` is `/mosquitto/data`, and Mosquitto runs as
  uid 1000. The minute run (`oaap broker sync`) gives the directory to
  that user. Before 0.2.1 nobody created it, so Docker made it for root
  at the first start. On every node measured (`oaap-demo`, `oaap-test`)
  the broker had never saved its database, and retained messages and
  sessions were lost at every restart.
- **A node with the profile has a running broker** (0.2.1). The same
  minute run starts the broker, with the file set above, when the
  container has exited or is missing. On 2026-10-22, after a reboot of
  `oaap-demo`, Docker restored every container but the broker and left
  no word in its log. The broker stayed down until somebody looked.
  Stopping it on purpose is `oaap node remove-profile broker`.

### 2.2 The topic tree (RFC-0032 D1/§1.1)

```
oaap/<tenant-id>/<type-key>/<object-id>/<group-key>
```

The same identifiers `oaap.data.twin` already assigns and exposes —
nothing about the tree needs translating twice. Tenant first, not
last, so one ACL rule (§2.4) scopes a client to `oaap/<tenant-id>/#` —
the same boundary-at-the-edge principle RFC-0022 uses at the gateway.
Not modelled after i3x or RAMI 4.0's site/area/line/asset (RFC-0032
§1.1 — i3x turned out to be a query API, not a topic-naming standard).

An event that concerns a whole object rather than one of its groups
(a merge or unmerge) is published one level up, on
`oaap/<tenant-id>/<type-key>/<object-id>`.

### 2.3 The message on the wire (RFC-0032 §1.3, not this spec's decision)

Already decided by RFC-0031/RFC-0032: each publish is the twin's own
thin `events` row (`kind`, `object_id`, `group_key`, `origin` — no
payload fields; the relay adds the row's `id` and `recorded_at` so a
subscriber can order and de-duplicate), as JSON, **retained**, QoS 1.
A subscriber arriving after the fact still sees the last message on
each topic without a separate round trip. Published by
`oaap.data.twin` 0.3's relay (§2.13 there), not by anything in this
spec.

**A second publisher (0.2.2):** the node's own care event,
`oaap/<tenant-id>/node/<hostname>` (`oaap.core.updates` 2.7.8 — type
`node`, object the hostname, no group level), published by the
platform's minute job from the host with the relay principal of §2.4,
retained, QoS 1, the same envelope fields plus the plan's facts. It is
the first message on the tree that no twin row stands behind: a
subscriber of `oaap/<tenant-id>/node/#` hears when the node will reboot.

### 2.4 Authentication and authorization (RFC-0032 D2, RFC-0027 reused)

No local password file, no local ACL file — every `CONNECT` and every
topic action (publish AND subscribe, wildcards included) is checked
**live** against `oaap.core.identity`, the same "ask the one service
that knows" posture `/verify` already uses for every HTTP route.

**Clients — apps, devices, browsers — use an RFC-0027 key:**

- The MQTT **password** carries the full RFC-0027 key token
  (`oaapk_<id>_<secret>`); the MQTT **username** MUST be that same key's
  id, in the clear. A mismatch refuses — the check exists so a
  copy-paste or field-ordering mistake refuses loudly rather than
  silently authenticating as the wrong half of the pair.
- Only an **unscoped** machine key is accepted. A key issued with an
  `instance` scope (RFC-0027 D5 — the kind `oaap.data.twin`'s own
  internal key uses for `/twin/*`) MUST be refused here: that scoping
  is for one app's HTTP calls through a specific gateway route, not for
  a broker connection.
- Every topic a connected client touches MUST fall inside
  `oaap/<tenant>/` for **that key's own tenant** (§2.2) — a literal
  publish topic and a subscription filter are checked the same way; a
  filter like `oaap/<tenant>/#` is inside the boundary, a bare `#` or
  another tenant's prefix is not.
- **Inside that tree a tenant key reads and subscribes; it never
  publishes (0.5, RFC-0127 D11).** Until 0.4 it could write there too,
  and RFC-0127 §1.5 measured what that allows: a key of the lowest role
  put a retained message in the relay's format onto a twin topic, and a
  later subscriber received it as the object's current state. The tree
  is the platform's: the relay (below) writes the twin's states, later
  the event bus of RFC-0127 §9 its events. The refusal names the reason
  ("only the platform publishes in a tenant's tree").

**The platform relay uses its own principal (0.2):**

- Username **`oaap.relay`**, password the node secret
  **`BROKER_RELAY_KEY`** (§3). Decision of 2026-09-12, chosen over one
  RFC-0027 key per tenant: a key is confined to its own tenant's tree,
  and the relay publishes for every tenant on the node; a per-tenant
  key would also expire (RFC-0027 caps validity) and silently stop the
  relay a year later. The relay container already holds every tenant
  schema's database credential, so a cross-tenant broker principal
  gives it nothing it could not already reach.
- The name contains a dot, which no RFC-0027 key id (hex digits) can
  ever contain — the two paths cannot be confused, by syntax rather
  than by a reservation someone has to remember.
- It may **publish only** — never subscribe, never read — and only to a
  literal topic of the shape of §2.2 (with or without the group level)
  whose `<tenant-id>` is a tenant this node knows.
- Since 0.2.2 the platform's minute job on the host presents the same
  principal for the node's care event (§2.3), from the broker's
  container address on the platform network, with a client id of its
  own (`oaap-node-care`) so that it never displaces the relay's
  session. The secret stays where §3 says; the host reads it from the
  platform's own environment file and stores it nowhere else.

**The fleet's watching principal (0.3, RFC-0085 stage 2):**

- Username **`oaap.watch`**, password the node secret
  **`BROKER_WATCH_KEY`** (generated like `BROKER_RELAY_KEY`, on every
  node). The other half of the relay: it **reads only** — never
  publishes — and only `$SYS/broker/#`, `<root>/#`, `oaap-via/#` and
  `oaap-fleet/#`; not a tenant tree, not a bare `#`, not `$SYS/#`.
- Why a principal and not a key: no RFC-0027 key may read `$SYS` — the
  broker's auth plugin asks identity about `$SYS` too, and the key rules
  refuse every `$` topic (measured 2026-11-12) — and an operator key
  expires after at most a year, which would silence a platform watcher
  without a word.
- Who presents it: the minute job of every broker node (client id
  `oaap-broker-watch`: the broker's counters, and on an entry whether its
  hub's bridge is there), and on a hub the `fleet` service (client id
  `oaap-fleet-hub`, persistent session). `$SYS` values are retained by
  the broker: a subscription has all 53 of them within three seconds
  (measured).

**Commands from the hub (0.7, RFC-0089 stage 1):**

- A **node key** may subscribe to and receive exactly
  `oaap-fleet/control/+/cmd/<its node>/#` — its own commands, through any
  entry. Everything else stays as before: no other topic, not its own
  branch. A command is signed per node and expiring, so reading it gives
  a stolen key nothing to use.
- The hub's principal **`oaap.command`**, password **`BROKER_COMMAND_KEY`**
  (generated by the update like the others, on every node; held by
  identity, read by the host's `oaap fleet command send`): **publishes
  only**, and only a literal `oaap-fleet/control/<entry>/cmd/<node>/<id>`
  with an id `c-YYYYMMDD-xxxxxxxx`. What it may say there is the node's
  decision (signature, accepted verbs), not the broker's.
- Measured 2026-12-05 on oaap-test with a simulated node: a foreign or
  wider subscription is refused in the SUBACK; three commands sent while
  the node was away arrived at its next run, also across a broker
  restart; a redelivery got no second answer.

**App instances (0.8, RFC-0162):**

- A third kind of broker key, `instance`, beside `node` and `operator`. The platform makes it for an instance with a tree
  or a grant (`oaap.apps.runtime` 2.54); no person can issue one. It opens the broker and nothing else, belongs to a tenant,
  has no expiry date and is revoked with the instance.
- It reads and writes `oaap-app/<its tenant>/<its instance>/#` when the instance has a tree of its own, and reads **or**
  writes the filters granted to it. A grant outside `oaap-app/<its tenant>/` never counts, whatever the record says.
- Everything else is refused: `oaap/`, `oaap-node/`, `oaap-via/`, `oaap-fleet/`, `$SYS`, `#`, `oaap-app/#`, another tenant's
  tree, a tree of its own tenant without a grant, a filter wider than the grant.
- The broker is reached as `oaap-mqtt:1883` inside the instance's own network. The way is unencrypted: that network holds the
  instance's containers, the gateway and the broker.

Identity exposes two internal routes for this
(`/mqtt-auth/getuser`, `/mqtt-auth/aclcheck`, matching the
`mosquitto-go-auth` HTTP backend's own contract) — deliberately
**not** under `/internal/*`: that prefix's guard checks a request
header, and the broker's auth plugin has no configuration option to
set one. The same shared platform key instead travels in the query
string, which is safe here because the call never leaves the
platform network (`auth_opt_http_host` names the container, not a
public address).

Both routes ask for the same standing: the key neither revoked nor
expired, and — unless it is a node's, an operator's or an instance's key,
which has no person behind it — its principal present and active (0.9).
`aclcheck` MUST ask this too: a connection can outlive the login by weeks,
and locking an account must reach it. With the cache of §3 it does within
60 seconds.

A browser or a device that never obtained a key (no session, or a
session without a machine key of its own) simply cannot connect — this
spec does not build a way to mint one automatically from a logged-in
session; an operator issues a machine key today the same way for a
broker client as for any other (`oaap.core.identity`'s existing "Zugänge"
surface, RFC-0027).

## 3. Configuration

- Broker image: `iegomez/mosquitto-go-auth` (Mosquitto plus the
  `mosquitto-go-auth` plugin, so every CONNECT is a live decision
  rather than a static file) — provider-defined exact tag, pinned.
- The platform's existing `INTERNAL_API_KEY` is reused as the shared
  secret between the broker's auth plugin and identity's two routes
  (§2.4) — no new secret for that call.
- `BROKER_RELAY_KEY` (0.2): the relay principal's password, generated
  by the installer and — for a node that reaches 0.2 by updating — by
  the migration step, whether or not the node carries `broker`, so it
  is in place the day the profile is added. Held by `identity` (which
  checks it) and `relay` (which presents it) only — not by the broker,
  the twin, or the portal; since 0.2.2 also read by the host's minute
  job for the care event (§2.3), from the platform's environment file.
- Data path: under the platform data directory (MQTT persistence —
  retained messages, session state — never a tenant's own tree).
- Raw device port: 1883. WebSocket listener: 9001 (internal only, see
  §2.1).
- **Session expiry (0.4):** a persistent session (clean session off)
  whose client has not connected for **7 days** is discarded, with its
  queue and its subscriptions (`persistent_client_expiration 7d`). Found
  on the hub (RFC-0085 §15): the sessions of two revoked keys stayed for
  ever, and the broker asked identity about them for every matching
  message ("unknown key", about 16 a minute). 7 days outlast the entry's
  24-hour queue (RFC-0085 D6) many times over; a bridge whose hub stays
  away longer starts with an empty queue. A node that reaches 0.4 by
  updating has its running broker restarted once by the migration step
  (the configuration is written at container start); persistence keeps
  sessions and retained values across that restart.
- **Answer cache (0.6):** the auth plugin keeps identity's answers —
  who a key is, and whether it may read or write a topic — for **60
  seconds** (`auth_opt_cache true`, `go-cache`, `auth_opt_auth_cache_seconds
  60`, `auth_opt_acl_cache_seconds 60`, emptied at start). Mosquitto checks
  the ACL again for every message it **sends**, also for the queued ones
  of a persistent session that reconnects, and it does so before that
  client receives anything. Measured on oaap-test (RFC-0085 §18.6): 10000
  queued for a bridge took 30 s of identity calls (identity at 87 % CPU),
  100000 never arrived because the bridge gave up waiting for its CONNACK
  after 45 s and came again — the loop on oaapx01 of 2026-11-24. With the
  cache: 100000 in 11 s, one connection; publishing 10000 took 1.3 s
  instead of 63 s. **The price:** a revoked key, or a grant taken away,
  can still work for up to 60 seconds (a node key revoked at the hub is
  refused at its next minutely run at the latest one minute later). The
  options MUST stand in the configuration after `auth_plugin`; in a file
  of `data/broker-conf.d/` they are refused and the broker does not start
  (measured). A node that reaches 0.6 by updating has its running broker
  restarted once by the migration step, like 0.4.
- **Message size (0.8):** `max_packet_size 262144`. A client that sends more is disconnected and the broker logs it.
  Chosen over `message_size_limit`, which drops the message and confirms it to the sender (measured 2026-12-24). The
  largest platform message is a node's status with 21 KB.
- **The way to identity (0.8)** is its full name, `identity.oaap_default`. The broker is in the networks of apps now, and a
  short name is answered by whoever carries it there while identity is being recreated (measured 2026-12-24).
- **Start order (0.4):** the broker starts only once identity answers
  (waiting at most 90 s), and never with a configuration that lacks
  the auth plugin. Every delivery is an ACL call to identity; when
  the node starts all containers at once, a bridge hands over its
  backlog in the broker's first second, and refused calls drop those
  messages for every local subscriber (measured on oaap-demo: 8 of
  oaapx01's `alive` never reached the fleet service; retained values
  were kept).

## 4. Security requirements

- `allow_anonymous` MUST be `false`. No local password file, no local
  ACL file — the plugin has nothing to fall back to if identity is
  unreachable, and a `CONNECT` MUST be refused, not allowed, when the
  auth backend cannot be reached.
- The shared secret used for the auth-plugin callback MUST fail closed
  if unconfigured, exactly like `oaap.core.identity`'s existing
  `/internal/*` guard — a node whose key was never generated loses
  broker access loudly, not silently.
- A scoped (RFC-0027 D5) machine key MUST be refused for broker access
  (§2.4) — this spec's own boundary, distinct from and no looser than
  the boundary that scoping exists for elsewhere.
- A tenant key MUST NOT publish anywhere under `oaap/<tenant>/`, its own
  tenant's included (0.5, RFC-0127 D11); only platform principals do.
- The relay principal (§2.4) MUST fail closed as well: on a node without
  `BROKER_RELAY_KEY`, `oaap.relay` MUST NOT connect — not even with an
  empty password — and MUST NOT be granted any topic. When configured,
  it MUST be refused every subscribe and every read, every wildcard,
  every topic outside `oaap/<known tenant-id>/…`.
- The raw device port MUST NOT be published to the host unless the
  node carries `exposed`, and MUST stop being published the moment
  `exposed` is removed while `broker` is still held (no stale port
  surviving a profile change) — and MUST NOT be lost by an update of a
  node that holds both (§2.1).
- The WebSocket listener MUST NOT be published to the host directly —
  reachable only through the gateway's `forward_auth`-gated route.

## 5. Conformance tests (described)

1. **Profile gating:** a node without the `broker` profile runs no
   broker service and has nothing listening on 1883 or 9001. A node
   that gains the profile gets the service on its next update; one
   that never had it is never touched.
2. **Port gating, both directions:** with `broker` alone, port 1883 is
   NOT reachable from outside the platform network. Adding `exposed`
   makes it reachable within seconds, without a manual container
   restart; removing `exposed` again closes it the same way, while the
   broker itself keeps running.
3. **Authentication:** an unscoped, valid RFC-0027 machine key connects
   successfully (username = key id, password = full token); a
   malformed token, a username that does not match the key id, an
   unknown or revoked key, and an instance-SCOPED key are all refused.
   No anonymous connection succeeds.
4. **Authorization:** a connected client may read and subscribe
   (including wildcard filters) anywhere under its own
   `oaap/<tenant>/...` tree and nowhere else — checked with a literal
   topic, a same-tenant wildcard filter, another tenant's tree, and a
   bare `#`. **Since 0.5 it may not publish there:** a publish onto its
   own tenant's twin topic, retained, is refused, and a later subscriber
   receives nothing from it (RFC-0127 §1.5 repeated, expecting the
   opposite result).
5. **WebSocket path:** `/broker/*` refuses a request with no session
   (same as any other protected route) before ever reaching the
   broker; a logged-in session's WebSocket upgrade reaches the broker's
   9001 listener, where the same authentication/authorization rules
   (tests 3–4) still apply to the MQTT session inside it.
6. **The relay principal (0.2):** `oaap.relay` with the node's
   `BROKER_RELAY_KEY` connects; with a wrong or empty password it does
   not, and on a node without the secret it never does. Connected, it
   may publish to `oaap/<known tenant>/<type>/<object>[/<group>]`, and
   is refused a subscription, a read, a wildcard, an unknown tenant's
   tree and anything outside `oaap/`.
7. **The node's care event (0.2.2):** on a `broker` node with an inbox, a
   reboot plan by hand (`oaap node care reboot at …`) puts one retained
   message on `oaap/<inbox tenant>/node/<hostname>` that a tenant key's
   subscriber receives, with the plan's time and urgency and without a
   kernel version; a protection and a cancellation each put the next;
   with the broker stopped the message waits in the pending file and
   arrives once the broker is back, in order. On a node without the
   profile nothing is published and no file is written.

## 6. Dependencies

`oaap.core.host` (RFC-0011 node profiles, §2.5 — this spec registers
the name `broker` there), `oaap.core.identity` (the two routes that
decide every CONNECT and every topic action; the RFC-0027 key a client
authenticates with; the relay principal's check), `oaap.data.twin`
(the topic tree's vocabulary — tenant, type, object, group — the
`events` row shape of §2.3, and, since 0.3, the relay that publishes
it), `oaap.core.gateway` (the `/broker/*` route and its
`forward_auth`).

## 7. Maturity

`draft` — becomes `beta` once conformance tests 1–6 pass on the
reference platform (`oaap-test`), including the port-gating round trip
(test 2) verified with an actual external client, not only a container
on the platform network. Tests 1–5 passed there on 2026-09-11/12
(CURRENT_STATE 135 and 137, the WebSocket path of test 5 with a real
MQTT-over-WebSocket client through a logged-in session). Test 7 passed
on `oaap-test` on 2026-11-05 (RFC-0069 §13).

## Deutsche Zusammenfassung (v0.1)

**Ein MQTT-Broker je Knoten**, unabhängig vom Profil `store`: ein reiner
Backoffice-Mandant hat einen digitalen Zwilling, aber keinen Grund für
Echtzeit-Nachrichten. Diese Spec baut den Broker, den Themenbaum und die
Anmeldung.

**Zwei Wege, zwei sehr unterschiedliche Regeln.** Der WebSocket-Weg
(Port 9001) ist nie direkt erreichbar, nur durch die Gateway
(`/broker/*`), genau wie beim digitalen Zwilling — die Gateway sichert
den Tunnel mit einer angemeldeten Sitzung, der eigentliche MQTT-Connect
darin braucht trotzdem einen echten Schlüssel. Der rohe Geräte-Port
(1883) ist im Plattformnetz immer erreichbar, aber am Host nur, wenn
der Knoten **zusätzlich** das Profil `exposed` trägt — dieselbe
Freigabe, die RFC-0015 für genau diesen Zweck schon vorsieht, nicht neu
erfunden.

**Keine lokale Passwortdatei, keine lokale ACL-Datei.** Jeder Connect
und jede Themen-Aktion wird live gegen den Identity-Dienst geprüft: das
MQTT-Passwort trägt den vollen RFC-0027-Schlüssel, der Benutzername
muss dessen eigene ID sein. Nur ein **nicht** an eine Instanz gebundener
Schlüssel wird akzeptiert — ein instanzgebundener wie der des Zwillings
selbst wird hier abgelehnt. Jedes Thema muss innerhalb des eigenen
`oaap/<mandant>/...`-Baums liegen (RFC-0032 §1.1) — dieselbe
Randschärfe, die RFC-0022 an der Gateway schon verlangt.

## Deutsche Zusammenfassung (Nachtrag v0.2)

**Jetzt kommt etwas an.** Das Relais aus `oaap.data.twin` 0.3 liest die
`events` jedes Mandanten und veröffentlicht sie im Themenbaum —
„retained", damit ein später Abonnent die letzte Nachricht je Thema
trotzdem sieht. Das Relais selbst gehört zum Zwilling; diese Spec regelt
nur, **wie es sich am Broker anmeldet**, und dass es mit dem Profil
`broker` kommt und geht.

**Eigenes Plattform-Geheimnis statt Schlüssel je Mandant** (Jörgs
Entscheidung vom 12.09.): Benutzer `oaap.relay`, Passwort
`BROKER_RELAY_KEY`, beim Installieren oder beim Update automatisch
erzeugt. Ein RFC-0027-Schlüssel darf nur in den Baum seines eigenen
Mandanten; das Relais veröffentlicht aber für alle — und ein Schlüssel
liefe nach spätestens einem Jahr ab. Das Relais kennt ohnehin schon die
Datenbank-Zugänge aller Mandanten, bekommt also nichts dazu.

**Eng gefasst:** `oaap.relay` darf **nur veröffentlichen**, nie
abonnieren oder lesen, nur in wörtliche Themen der Form
`oaap/<bekannter Mandant>/<typ>/<objekt>[/<gruppe>]`. Fehlt das
Geheimnis auf dem Knoten, gibt es den Benutzer schlicht nicht — auch
nicht mit leerem Passwort.

**Ein Fund beim Bauen:** Das Update zog den Broker bisher immer nur mit
`docker-compose.yml` hoch, ohne die Zusatzdatei für den Geräte-Port. Auf
einem Knoten mit `broker` **und** `exposed` hätte jedes `oaap update`
Port 1883 geschlossen. Noch trägt kein Knoten beide Profile; behoben,
bevor es einen trifft.

## Deutsche Zusammenfassung (Nachtrag v0.2.2)

**Ein zweiter Sender mit dem Relais-Prinzipal.** Seit RFC-0069 Stufe 4
(`oaap.core.updates` 2.7.8) legt der Minutenlauf des Knotens — vom Host
aus, nicht aus einem Container — das Neustart-Ereignis des Knotens auf
`oaap/<mandant>/node/<knoten>`: gehalten, mit Termin, Dringlichkeit, Grund
in Worten, Schutz und Zustand, ohne Kernel-Version. Er meldet sich als
`oaap.relay` mit dem `BROKER_RELAY_KEY` des Knotens, mit eigener Client-ID
(`oaap-node-care`), damit er das Relais des Zwillings nie verdrängt. Es ist
die erste Nachricht auf dem Baum, hinter der keine Zwillingszeile steht.
Prüfung 7 beschreibt die Messung.

## Deutsche Zusammenfassung (Nachtrag v0.2.1)

Zwei Fehler, gefunden am 22.10. auf oaap-demo, beide mit der Minuten-Routine
(`oaap broker sync`) behoben:

- **Der Broker konnte nie speichern.** Seinen Datenordner hat niemand
  angelegt. Docker hat ihn beim ersten Start selbst gemacht, für root.
  Mosquitto läuft aber als uid 1000. Auf oaap-demo und oaap-test fehlten
  deshalb nach jedem Neustart die gespeicherten Nachrichten und Sitzungen.
  Jetzt bekommt der Broker-Benutzer den Ordner.
- **Nach einem Neustart blieb der Broker aus.** Docker hat alle anderen
  Container wieder gestartet, nur diesen nicht, und dazu nichts
  protokolliert. Jetzt startet ihn die Minuten-Routine, wenn er fehlt und
  der Knoten das Profil hat. Gewollt abschalten heißt: Profil entfernen.

## Deutsche Zusammenfassung (Nachtrag v0.4)

Eine Sitzung, deren Teilnehmer sich 7 Tage nicht mehr gemeldet hat, wirft
der Broker jetzt von selbst weg, samt Warteschlange und Abos. Anlass: auf
oaap-demo hingen noch zwei Sitzungen alter Messabonnenten, deren
Schlüssel längst widerrufen waren; der Broker fragte für jede passende
Nachricht bei identity nach (etwa 16-mal pro Minute „unbekannter
Schlüssel“). 7 Tage sind ein Vielfaches der 24 Stunden, die ein Eingang
puffert. Beim Update startet der Broker einmal neu, damit er die neue
Einstellung liest; gespeicherte Sitzungen und Werte bleiben erhalten.
Außerdem startet der Broker erst, wenn identity antwortet (höchstens 90
Sekunden Wartezeit), und nie ohne seine Anmeldeprüfung. Gefunden beim
Stopp von oaap-demo: Docker startet alle Container gleichzeitig, die Brücke
lieferte den Rückstau von oaapx01 in der ersten Sekunde, identity lief noch
nicht, und jede Zustellung an den Flottendienst wurde abgelehnt.

## Deutsche Zusammenfassung (Nachtrag v0.5)

Ein Mandantenschlüssel darf im Baum seines Mandanten `oaap/<mandant>/…`
jetzt nur noch lesen und abonnieren, nicht mehr veröffentlichen. Dorthin
schreibt nur noch die Plattform, also das Relais des Zwillings und später
der Ereignisbus aus RFC-0127. Anlass ist die Messung vom 24.11. (RFC-0127
§1.5): Ein Schlüssel mit der niedrigsten Rolle konnte eine gefälschte,
gehaltene Zustandsnachricht auf ein Zwilling-Thema legen, und jeder spätere
Abonnent hielt sie für echt. Die Ablehnung nennt den Grund. Heute schreibt
kein Mandantenschlüssel legitim dorthin: Keine App spricht MQTT, das Relais
und das Pflegeereignis des Knotens melden sich mit dem Plattform-Prinzipal
`oaap.relay` an, Knotenschlüssel schreiben außerhalb von `oaap/`.

## Deutsche Zusammenfassung (Nachtrag v0.6)

Der Broker merkt sich die Antworten von identity jetzt 60 Sekunden lang:
wer ein Schlüssel ist und ob er ein Thema lesen oder schreiben darf.
Bisher fragte er für **jede** Nachricht neu, auch für jede, die beim
Wiederverbinden einer gespeicherten Sitzung aus der Warteschlange kommt,
und zwar bevor dieser Client überhaupt etwas bekommt. Gemessen am 24.11.
auf oaap-test (RFC-0085 §18.6): 10000 wartende Nachrichten kosteten 30
Sekunden Rückfragen, bei 100000 gab die Brücke der Zentrale nach 45
Sekunden auf und kam von vorn. Das war die Schleife auf oaapx01. Mit dem
Zwischenspeicher sind 100000 Nachrichten in 11 Sekunden durch, das Senden
von 10000 dauert 1,3 statt 63 Sekunden. Der Preis: Ein widerrufener
Schlüssel oder ein entzogenes Recht wirkt bis zu 60 Sekunden nach. Die
Einstellung muss in der Vorlage hinter `auth_plugin` stehen; in einer
Datei unter `data/broker-conf.d/` lehnt Mosquitto sie ab und startet
nicht (gemessen). Beim Update startet ein laufender Broker einmal neu.

## Deutsche Zusammenfassung (Nachtrag v0.7)

Kommandos der Zentrale (RFC-0089 Stufe 1). Ein Knotenschlüssel darf jetzt
genau eines lesen: seine eigenen Kommandos unter
`oaap-fleet/control/+/cmd/<knoten>/#`. Sie sind signiert und laufen ab.
Neu ist das Plattform-Konto `oaap.command` mit dem Geheimnis
`BROKER_COMMAND_KEY`. Es darf nur Kommandos veröffentlichen, sonst nichts.
Gemessen am 05.12. auf oaap-test: Fremde Abos lehnt der Broker ab.
Kommandos, die ankamen, während der Knoten weg war, erreichen ihn auch
nach einem Broker-Neustart beim nächsten Lauf.

## Deutsche Zusammenfassung (Nachtrag v0.8)

Apps bekommen eigene Schlüssel für den Broker (RFC-0162 Stufe 1). Ein solcher Schlüssel erreicht den Themenbaum der
eigenen Instanz und die Teile, die der Mandant freigibt, sonst nichts: weder Zwilling noch Flotte noch andere Mandanten.
Nur die Plattform stellt ihn aus. Eine Nachricht darf höchstens 256 KB groß sein; wer mehr schickt, wird getrennt. Der Broker
fragt den Anmeldedienst jetzt unter seinem vollen Namen, damit kein App-Container für ihn antworten kann.

## Deutsche Zusammenfassung (Nachtrag v0.9)

Wird ein Konto gesperrt oder gelöscht, endet auch das Mitlesen über eine schon offene MQTT-Verbindung, spätestens nach
60 Sekunden. Bisher galt die Sperre nur für neue Anmeldungen. Schlüssel von Knoten und Apps sind davon nicht betroffen.
