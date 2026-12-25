# RFC-0085: Pairing and Fleet Observation — Every Node Reports to One Hub, Service Providers Receive Profiles

- **Status:** **Accepted (2026-11-12, D1–D11 as recommended)** — stage 1
  measured and live (§14); **stage 2 built, measured on oaap-test and
  rolled out on Jörg's word (2026-11-12/13, reference 0.1.271, §15)**;
  the real bridge cut and oaap-demo stopped measured 2026-11-13, both
  mailed; reference 0.1.272 (session expiry, broker start order) staged
  on oaap-test, not pushed; **amendment A2 (2026-11-14, Jörg: as
  recommended, domain objid.info): the twin per node cut along AAS
  submodels, with semantic IDs -- stage 4 data part and RFC-0086 stage 2
  built in reference 0.1.279 (§16)**; **amendment A3 (2026-11-15, Jörg:
  "Ja, bauen"): stage 3, pairing by file from the portal -- built in
  reference 0.1.290 and measured on oaap-test (§17), not yet rolled out**;
  **amendment A4 (2026-11-24, after the oaapx02 outage): bridge watchdog,
  daily reminders for the fleet's matters, the entry judges its own nodes
  while their hub is away, go-auth answer cache against the backlog loop
  -- built in reference 0.1.377 and measured on oaap-test (§18);
  decisions D-A4.1–D-A4.5 taken by Jörg 2026-11-25, all (a) as built;
  not pushed, not rolled out**
- **Date:** 2026-11-12
- **Authors:** Jörg (the need: "monitor my nodes and get fleet management
  going; collect health data through a broker on oaapx01 and route it to
  oaap-demo; everything fail-safe through queuing; internal nodes send to
  oaap-demo directly, external ones through oaapx01; statistics and
  monitoring; watch the other brokers and the expected signs of life;
  build an infrastructure picture from the topic prefixes; feed external
  dashboards over MQTT; a twin per node; FleetView was not trivial — it
  must become simpler and operable from the portal, a pairing by key
  exchange; several service providers — hardware, security, AMS — as
  receivers with data profiles, each with its own twin; our twins live on
  oaap-demo"), Claude (facts read in reference 0.1.264 and on oaap-demo,
  design)
- **Depends on:** RFC-0021 (fleet status, and its outlook on
  partner-managed fleets), RFC-0031 (twin), RFC-0032 / `oaap.events.broker`
  (broker, topic tree), RFC-0051 (node metrics, queue), RFC-0052 (sender),
  RFC-0054 (node and operator keys, TLS), RFC-0080 /
  `oaap.core.notifications` (alerts), RFC-0082 (alias, place, tags),
  RFC-0039 (`support` vs. `partner`)
- **Not part of this RFC:** time series as a platform capability (RFC-0086,
  next — this RFC only says where its data comes from); acting on nodes
  from the hub (RFC-0021 stage 2); collecting new hardware or security
  measurements (this RFC reserves their branches, §3); payload traces.

## Summary

The pieces of a fleet observation exist, and both ends are measured: every
node samples, stores and queues its metrics (RFC-0051); a sender delivers
the queue to an MQTT broker and deletes nothing the broker has not
acknowledged (RFC-0052); the broker binds node keys to one node name and
protects the metrics branch (RFC-0054). FleetView shows the fleet by
polling. **What is missing is the middle** — nobody receives, nobody
watches, nothing is set up — and the setup that exists asks for
hand-copied keys in environment variables.

This RFC makes the middle one shape:

1. **One hub.** Every node pairs **once**, with the hub (oaap-demo, tenant
   `oaap-ops`). Nodes that cannot reach the hub send to an **entry**
   (oaapx01), and the hub opens a bridge **outward** to the entry, so the
   home network opens no port.
2. **Pairing by code, in the portal.** The hub shows a one-time code; the
   node's portal takes it, shows what will leave the node, and asks for
   confirmation. Keys are exchanged by the platforms and never shown.
3. **The node decides what leaves; the hub decides who sees it.** Neither
   can widen the other's decision.
4. **Liveness by expectation.** A node that has not reported within its
   interval is silent; the hub alerts through RFC-0080. Hub and entry
   watch each other, so the loss of the hub is reported too.
5. **Service providers receive profiles, never node access.** A profile is
   a set of topic classes and a node selection; the broker enforces it. A
   provider receives into its own tenant on the hub (with its own twin) or
   with a read key into its own tools.
6. **Every node gets a twin** in `oaap-ops`; the topic tree creates the
   objects, the twin holds the relations, and the infrastructure picture
   is drawn from the twin.

## 1. Facts (read 2026-11-12, reference 0.1.264)

1. **The sender holds no connection.** Once a minute it opens one
   connection, publishes the pending queue (QoS 1, retained) to
   `oaap-node/<node-id>/metrics/<series>`, and disconnects (RFC-0052 §2).
   Its `CONNECT` sets user, password and clean start and **no will**
   (`metrics_sender.connect_packet`, flags `0xc2`). **An MQTT Last Will
   therefore cannot tell a dead node from a finished run**, and this RFC
   does not use one (§6). The node keeps up to 7 days in its queue.
2. **The broker** is `oaap.events.broker`: Mosquitto with mosquitto-go-auth,
   checked live against identity on the broker's own node; `persistence
   true`; **no `max_queued_messages` set** (the Mosquitto default applies).
   Node keys write only `<root>/<own name>/#` and cannot subscribe;
   operator keys carry grants on trees outside the tenant trees; writing
   under the metrics root is refused to every key but the node's own
   (RFC-0054 §5–§6). **Grants cannot be changed after issue** (RFC-0054
   §9.2, stage 4). TLS on 8883 is published only with `exposed`.
3. **Where it runs:** the profile `broker` is on oaap-test and oaap-demo;
   **not on oaapx01**. **No sender is configured on any node** — the
   Raspberry Pi's was removed after the measurement of 2026-10-02.
4. **FleetView 0.3.5** runs on oaap-demo (production). It polls
   `GET /fleet/status` per node with a fleet key; nodes and keys are typed
   into `FLEETVIEW_NODES` / `FLEETVIEW_KEYS`. Strictly read-only. Jörg:
   "not trivial" — the reason for §4.
5. **oaap-demo** carries the profiles `broker`, `dev`, `exposed` — **not
   `store`**, so it holds no twin today. The tenant **`oaap-ops`** was
   created on 2026-11-12 (no users, no instances). Disk: 229 GB free.
6. **Alerts are per node.** RFC-0080 sends mail from the node that sees
   the problem (types today: `instance.down`, `instance.rebuild`,
   `login.locked`, `backup.failed`, `backup.missing`, `disk.full`,
   `exposure.found`, `reboot.planned`). Nothing notices a node that has
   stopped, because that node is the one that would send.
7. **Care events already use a broker:** where `broker` runs, the reboot
   plan publishes retained messages under `oaap/<default>/node/#` — on the
   node's own broker, in a tenant tree.
8. **`/fleet/status` 0.9** carries `node`, `alias`, `place`, `tags`
   (RFC-0082), versions, instances and `attention` markers.
9. **The twin has relations** with validity (`valid_from`/`valid_to`) and
   a query that walks relations outward from one object, depth 2 by
   default, at most 5 (`oaap.data.twin`).
10. **RFC-0021's outlook fixes the trust model for providers:** trust is
    created by the owner; a provider gets rights on the central node, never
    on the managed nodes; revocation is immediate and complete because the
    provider never held a node key; several providers in parallel; the
    owner sees who did what.

**Open facts, measured in stage 1 before anything depends on them** (all
three measured on 2026-11-12, §14):

- **F1.** A message that arrives over a bridge **the local broker opened**:
  does mosquitto-go-auth check it with `aclcheck`, and under which user? If
  yes, the hub's rule "only the node writes its branch" refuses every
  bridged value, and §5.4 needs its alternative.
  **Measured: not checked at all** — §5.4 is rewritten accordingly.
- **F2.** The entry's queue for a bridge that is away: what Mosquitto keeps
  by default, what it drops first, and how it can be counted.
  **Measured: 1000 messages, the newest are dropped, the queue survives a
  broker restart, `$SYS/broker/publish/messages/dropped` counts the loss.**
- **F3.** The size of a real `/fleet/status` document on oaapx01 (the
  largest node) as one MQTT message.
  **Measured in parts: about 11 kB (2 kB compressed) — no limit near.**

## 2. The picture

```text
 internal node ──────────────── TLS ─────────────┐
 internal node ──────────────── TLS ─────────────┤
                                                  ▼
 external node ── TLS ──► ENTRY broker      HUB broker (oaap-demo)
 external node ── TLS ──►  (oaapx01)  ◄──── bridge, opened by the hub
                              │               │
                              │               ├─ fleet service (§6, §8)
                              │               │    └─► twin of oaap-ops
                              │               ├─► provider tenant A (own twin)
                              │               ├─► provider tenant B (own twin)
                              │               └─► read key → external dashboard
                              └─ watches the hub (§6.3)
```

Words used in this RFC:

| Word | Meaning |
|---|---|
| **node** | an OAAP node that reports |
| **hub** | the node whose broker collects everything and whose platform watches (oaap-demo) |
| **entry** | a broker node that takes reports from nodes that cannot reach the hub (oaapx01); every entry is bridged to exactly one hub |
| **observation tenant** | a tenant on the hub that receives data into its twin: `oaap-ops` for the owner, one per provider |
| **service provider** | a company that receives a profile (hardware, security, AMS). Not the role `partner` and not the role `support` (RFC-0039): a provider receives data and acts on nothing |
| **profile** | which classes (§3) of which nodes a receiver gets |

The hub is also an entry for the nodes that reach it directly.

## 3. The topic tree of the fleet

The root stays **`oaap-node`** (configurable, RFC-0052 §2). It has readers
already — the sender's default, the broker's protection rule, RFC-0054's
key kinds — and a renamed root would have to be carried through all of
them. Below the node name, the first level is a **class**: one class per
kind of data, so that a profile is a list of topic filters and the broker
enforces it without logic of its own.

| Class | Topic | Content | Retained | Personal data possible |
|---|---|---|---|---|
| `alive` | `oaap-node/<n>/alive` | every run: time, sequence number, platform version, the interval the node promises | yes | no |
| `metrics` | `oaap-node/<n>/metrics/<series>` | as today (RFC-0051) | yes | no |
| `status` | `oaap-node/<n>/status` | the `/fleet/status` document, on change and at least hourly | yes | **business data** (tenant labels, instance names) |
| `events` | `oaap-node/<n>/events/<type>` | the node's RFC-0080 messages (§6.4), with the same type names | no | **yes** (`login.locked` names an account) |
| `security` | `oaap-node/<n>/security/…` | reserved: open CVEs, waiting updates, image findings | — | no |
| `hw` | `oaap-node/<n>/hw/…` | reserved: SMART, temperatures, hardware inventory | — | no |
| `backup` | `oaap-node/<n>/backup/…` | reserved: generations, vault state | — | no |

Infrastructure topics, written by the platform of the broker node, never
by a node key:

| Topic | Written by | Content |
|---|---|---|
| `oaap-node/<hub>/bridge/<entry>` | the hub's broker (Mosquitto bridge notification) | `1` connected, `0` not; retained |
| `oaap-node/<b>/broker` | the broker node's minutely job | clients connected, messages queued and dropped, uptime |
| `oaap-fleet/control/<entry>/…` | the hub | commands to the entry (§4.5) — the only tree the bridge carries outward |
| `oaap-via/<entry>/<n>/…` | the hub's bridge only (§5.4) | on the hub: everything node `<n>` sent through `<entry>`, same classes as under `oaap-node/<n>/` |

The "infrastructure picture from the prefixes" (Jörg) reads this tree:
node names, which broker a node reports to, which entry is bridged to which
hub. **The tree gives groups, not relations**; §9 turns it into objects and
relations in the twin.

## 4. Pairing

### 4.1 What the operator does

1. **At the hub:** the server_admin opens *Flotte → Knoten koppeln* in the
   portal, chooses the way in (direct, or an entry by name) and gets a code:
   valid 15 minutes, usable once, shown as a text block and a QR code.
2. **At the node:** the server_admin opens *Flotte → Kopplung*, pastes the
   code. The node shows **who** receives (the hub's alias), **through
   which** broker, and **which classes** it will send, as checkboxes
   (default: `alive`, `metrics`, `status`, `events`), with the
   personal-data marker of §3 next to `events`. Confirm.
3. **Done.** The node sends its first `alive` and `status`; the hub's
   portal shows the node as *gekoppelt* within a minute. No key, address or
   environment variable is typed anywhere.

The same steps exist as commands (`oaap fleet pair-code`, `oaap fleet pair
<code>`, `oaap fleet unpair`), calling the same functions as the portal.

### 4.2 What the platforms do

The code carries: the hub's name, the entry's HTTPS address and broker
address, the fingerprint of the certificate the node must see there, a
one-time secret, the expiry, and a MAC over all of it (§4.3).

1. The node calls `POST /fleet/pair` **at the entry** (for direct pairing:
   at the hub) over HTTPS, verifying the fingerprint, with the code, its
   node name and the classes it offers.
2. The entry checks the MAC, the expiry and that the secret is unused,
   issues a **node key** on its broker bound to the node name (RFC-0054),
   and answers with user, secret, broker address and CA.
3. The node configures its sender exactly as `oaap metrics sender set`
   does, stores which classes it offers, and records the pairing (hub,
   entry, time) in a file the portal reads.
4. The entry announces nothing separately: the hub learns of the node
   from the node's own first `alive` and `status`, which reach it over the
   bridge like every later message. No second channel.

**Name conflicts:** a node name for which the entry holds an active node
key is refused ("already paired"), unless the code was made as a
replacement for that node (a reinstalled node).

### 4.3 The trust between hub and entry

An entry must accept the hub's codes, and the hub must reach the entry's
broker. That is a pairing one level up, made once per entry with the same
steps: the hub shows an *entry code*, the entry's server_admin pastes it
in *Flotte → Eingang für Zentrale*. The entry then

- issues an **operator key** for the bridge with two grants: read
  `oaap-node/#` (what flows to the hub) and write
  `oaap-fleet/control/<entry>/#` (the hub's commands, §4.5);
- stores a **pairing secret** shared with the hub, with which the hub signs
  node codes (HMAC-SHA256 — the standard library has it, no new
  dependency);
- watches the bridge client (§6.3).

The hub configures its side of the bridge (§5.3) from the answer.

### 4.4 The rule

> **The node decides what leaves it. The hub decides who sees it.
> Neither can widen the other's decision.**

The hub cannot ask a node for a class the node does not offer; a node can
withdraw a class at any time in *Flotte → Kopplung*, and the hub shows the
class as *nicht angeboten*, not as missing data. (Same sentence, same
direction as RFC-0033: the inner side decides what is reachable.)

### 4.5 Unpairing

- **From the node:** *Kopplung lösen* removes the sender, its secret and
  the offered classes, and tells the entry (best effort). The queue stays
  (RFC-0052).
- **From the hub:** *Knoten entfernen* publishes a revoke command on
  `oaap-fleet/control/<entry>/revoke/<n>`; the entry revokes the node key.
  The node's next run is refused, it stops sending (RFC-0052 waits the long
  backoff after an authorization refusal) and its portal says *Kopplung vom
  Empfänger aufgehoben*. **Revocation never depends on the node.**
- The hub keeps the node's twin object and history; the object is marked
  *entkoppelt* with the time (§9).

### 4.6 What becomes of fleet keys

The hub no longer needs to reach a node: the status document arrives as
the `status` class. `GET /fleet/status` and fleet keys stay as they are
(other readers, Uptime Kuma, scripts), but the hub does not use them, and
FleetView's environment variables are retired with stage 4 (§10).

## 5. Delivery and queuing

### 5.1 Three buffers, none of them silent

| Where | Holds | Bound | Counted |
|---|---|---|---|
| node outbox (RFC-0051) | everything not acknowledged by the entry or hub | 7 days, size | yes, today |
| entry, bridge session | everything for the hub while the bridge is away | **24 hours**, set as a message count (`max_queued_messages`, §14 F2) | yes, `$SYS/broker/publish/messages/dropped` into `oaap-node/<entry>/broker` |
| hub, fleet service session | everything for the receiver while it is down | persistent session, QoS 1 | yes |

A loss is always counted where it happens and shown in the hub's portal;
nothing is dropped without a number.

### 5.2 The ways in

- **Internal node → hub:** TLS on the hub's 8883, the node's CA of the hub
  (RFC-0054 §2). The plain port (`broker-plain`) is not used for the fleet.
- **External node → entry:** TLS on the entry's public 8883 with the
  certificate the gateway already holds. oaapx01 needs `broker` (and has
  `exposed` to confirm in stage 1).

### 5.3 The bridge

Opened **by the hub**, outbound — the home network publishes no port for
the fleet. Mosquitto bridge settings in short (measured on 2026-11-12,
§14):

```text
connection entry-<entry>
address <entry>:8883                      # TLS, verifying the entry's certificate
remote_username / remote_password         # the operator key of §4.3
cleansession false                        # persistent session = the entry's queue
topic # in 1 oaap-via/<entry>/ oaap-node/ # remote oaap-node/<n>/… → local oaap-via/<entry>/<n>/…
topic # out 1 oaap-fleet/control/<entry>/ oaap-fleet/control/<entry>/
notifications true
notifications_local_only true             # the key may not write on the entry
notification_topic oaap-node/<hub>/bridge/<entry>
```

The remapping (`oaap-via/<entry>/`) is what makes §5.4 possible: on the
hub, the topic itself says through which entry a value came.

*For Jörg:* a bridge is a broker that logs into another broker as a
client and forwards selected topics. In SAP terms it resembles a qRFC
queue between two systems: what cannot be delivered waits, in order, and
is delivered when the connection is back.

### 5.4 Trust on the bridged branch

The hub's rule (RFC-0054 §6): *writing under the root is refused to every
key except the node's own.* A bridged value was written by the node — on
the entry, where the entry's broker enforced the same rule (measured: a
node key writing another node's branch is refused there).

**F1 measured that the hub does not check bridged messages at all:**
Mosquitto hands a publish that arrives over a bridge the hub opened to
its subscribers without asking go-auth (§14). Without more, an entry
could therefore place `oaap-node/oaap-demo/alive` on the hub, and no
subscriber could tell it from the real one — MQTT does not say who
published. The earlier fallback ("the fleet service drops bridged values
of nodes not paired through that entry") cannot be built that way.

The rule is therefore made from two parts that need no check on the
bridged path:

1. **The topic carries the origin.** The bridge remaps (§5.3): what an
   entry carries arrives on the hub as `oaap-via/<entry>/<n>/…`, never as
   `oaap-node/…`. A direct node writes `oaap-node/<n>/…` as before.
2. **Nobody but a bridge can write `oaap-via/`.** The hub's check refuses
   writes under `oaap-via/#` to every key (as for the metrics branch,
   RFC-0054 §6) and `parse_grants` refuses such grants. A bridge is the
   only writer there, because bridged messages pass without a check.

The fleet service accepts `oaap-via/<entry>/<n>/…` only for nodes paired
through `<entry>` and counts everything else as `bridge.foreign`. An entry
can lie only about its own nodes — which it could anyway, since it holds
their keys. Profiles (§7) expand a node to the path it actually uses.

### 5.5 History is the receiver's job

Retained messages keep the last value of each topic, not the history
(RFC-0052 §2). The fleet service (§8) reads with a persistent session and
writes each value on arrival; where the values are kept is RFC-0086.

## 6. Liveness, brokers, alerts

### 6.1 A node that falls silent

Each `alive` carries the interval the node promises (default 60 s). The
hub's fleet service raises **`node.silent`** when no `alive` has arrived
for **5 minutes** (the threshold of `instance.down`), and **`node.back`**
when one arrives again, with the silent span. A node whose status is
*unknown* — never seen since pairing, or after a hub restart before the
first full interval — is **unknown**, not fine and not silent (the rule of
`instance.down`).

A silent node behind an entry whose bridge is down is **not** reported as
silent: the hub cannot know. It is shown as *unbekannt, Eingang getrennt*,
and the bridge alert (§6.2) carries the list of nodes behind it.

### 6.2 Brokers and bridges

- **`bridge.down`**: the notification topic of an entry's bridge has been
  `0` for 5 minutes. **`bridge.back`** with the span and how many messages
  the entry kept and dropped in between.
- **`broker.queue`**: an entry's bridge queue above 50 % of its bound
  (§5.1) — warn before it starts dropping.
- **`node.loss`**: a node reports (in `alive`) that its own outbox dropped
  data (RFC-0051 counts it today).

### 6.3 Who watches the hub

The hub cannot report its own death. **Each entry watches its hub:** if the
hub's bridge client has not been connected to the entry for 10 minutes,
the entry raises **`hub.unreachable`** through its *own* RFC-0080 lists
(the entry's server owner). oaapx01 is on the internet, so it can still
mail when the house is dark. With one entry this is a mutual watch
(hub ↔ oaapx01); a fleet without any entry has no outside watcher, and the
hub's portal says so.

### 6.4 Alerts stay RFC-0080

All new types (`node.silent`, `node.back`, `node.loss`, `bridge.down`,
`bridge.back`, `broker.queue`, `hub.unreachable`) are types of
`oaap.core.notifications`, routed through lists, sent by the platform of
the hub (or the entry), with the weekly report (RFC-0083) as an option.
Each node keeps sending its own alerts by mail as today; it **also**
publishes them as class `events`, so the hub sees the whole fleet's alerts
in one place. A node's alert is never sent twice by mail: the hub shows
node events, it does not re-mail them unless a list at the hub says so.

## 7. Service providers and profiles

### 7.1 A profile

| Field | Example |
|---|---|
| name | `hardware` |
| classes | `alive`, `metrics`, `hw` |
| nodes | all / by tag (`tag:werk`) / a list |

Suggested starting set: `hardware` (alive, metrics, hw), `security`
(alive, security, events), `betrieb` (alive, metrics, status, events,
backup), `voll` (all). Profiles live at the hub, edited by its
server_admin.

MQTT filters cannot express tags. A profile is therefore **expanded** into
one filter per node and class (`oaap-node/n1/metrics/#`, …), and expanded
again when a node is paired, unpaired or its tags change. That requires
**changing a key's grants after issue** — today not possible (fact 2). This
RFC asks for that change to RFC-0054, for the keys that belong to a
provider subscription only, made by the hub's platform, audited (D8).

### 7.2 A subscription

The owner (the hub's server_admin) gives a provider a **subscription**:
one profile, one way of delivery, a start and optionally an end.

- **Into a provider tenant on the hub.** The provider gets a tenant on the
  hub (`ops-<provider>`); the fleet service writes the profile's data into
  that tenant's twin (§9). The provider's people log into their tenant
  with ordinary tenant roles; they see their twin and their fleet app,
  nothing of `oaap-ops`.
- **Into the provider's own tools.** The hub issues an operator key with
  the profile's read grants. The provider connects a dashboard, Grafana,
  or a bridge from their own broker (outbound from them). This is also the
  way for **any external dashboard** of the owner's.

### 7.3 Ending, auditing, personal data

- Ending a subscription revokes its key or stops writing into the tenant,
  **at once** (RFC-0021 outlook, point 3). The provider tenant keeps what
  it received; deleting it is a separate, confirmed step.
- The hub keeps a ledger per subscription: profile, nodes, delivery, who
  started, changed and ended it, when. The owner sees it in the portal
  (RFC-0021 outlook, point 5).
- A profile containing a class marked "personal data possible" (§3) shows
  that in the portal when it is given to a provider, with the sentence that
  passing personal data to a service provider needs a data-processing
  agreement. The platform does not check agreements; it says when one is
  needed.

### 7.4 Several providers

Several subscriptions coexist, also two providers with the same profile
during a change of provider (RFC-0021 outlook, point 4). Nothing about a
provider is ever configured on a node.

## 8. Where the logic runs

The receiving, the watching, the alerts and the provider deliveries need
platform rights — issuing keys, RFC-0080, writing into several tenants'
twins. They run in a **platform service on the hub**, `fleet`, started by
a new node profile **`fleet-hub`** (requires `broker` and `store`). The
fleet app in a tenant is the **face**: it reads its tenant's twin (and
later its time series) and shows lists, the picture, alerts and statistics.
It holds no key and talks to no broker. Pairing pages are portal pages of
the platform, not of the app, because they issue keys (§4).

## 9. A twin per node

In the twin of `oaap-ops`, the fleet service maintains:

| Type | Object | Created when |
|---|---|---|
| `oaap.fleet.node` | one per paired node | first `alive` or `status` |
| `oaap.fleet.broker` | the hub and each entry | pairing of the entry |
| `oaap.fleet.instance` | one per instance in a node's `status` | appears in `status` |

Groups, by origin (RFC-0031: each statement in the group of its source):

- `status` — from the status document (version, alias, place, tags,
  attention markers), written by the fleet service;
- `liveness` — last seen, interval, silent spans, pairing state;
- `latest` — the last value of each metric series;
- `owner` — **written by people, never by the fleet service**: location,
  hardware, purchase date, warranty, notes.

Relations (with validity, fact 9): node *reports through* broker; entry
*is bridged to* hub; instance *runs on* node; node *is in place* — from
`place` (RFC-0082). The **infrastructure picture** is the twin's relation
query from the hub object, drawn by the fleet app: tags and places become
groups, brokers and bridges become edges, a silent node or a broken bridge
gets its colour from `liveness`.

**Provider twins** carry the same types, but only the groups and objects
their profile covers; a provider may add its own groups (origin =
provider), for example a maintenance contract. The owner's groups never
appear there.

## 10. FleetView

FleetView becomes the fleet app of §8: same name, new major version,
installed in `oaap-ops` (and in each provider tenant). It reads the twin;
it has no environment variables for nodes or keys. The present 0.3.5 stays
until the new one shows all five nodes; then it is removed from
oaap-demo's `default` tenant.

### 10.1 Built (2026-11-15, FleetView 1.0.0, reference 0.1.293)

Jörg, in chat, after FleetView 0.4 on oaapi01 still said `oaap-demo` and
did not show oaapx02: *"Wir machen gleich richtig vor und bauen 2"* (the
twin-reading FleetView, not a fix of the old one).

- **The read.** The twin had no list for apps: an app read objects only
  by id (oaap.data.twin §2.6). Added `GET /twin/objects?type=` (0.7
  §2.6a): every object of a bound type, each as §2.6 answers it, at most
  500.
- **The app.** FleetView 1.0.0 declares `consumes: FleetNode,
  FleetInstance`; the install binds them and issues the instance's own
  key. Every minute it reads both lists, joins instances to nodes by
  `fleetIsPartOf`, and shows a node under its **alias** (RFC-0082) with
  the node name beside it while they differ. State: liveness first
  (`removed`, `silent`, `unknown` as the hub judged), else the worst of
  core services and instances. Pairing buttons as in 0.4 (§17). The
  config is the read interval only; `FLEETVIEW_NODES`/`FLEETVIEW_KEYS`
  are gone.
- **Where it may run.** Only where the fleet types are registered (a hub
  that ran `oaap fleet hub twin`); elsewhere the install refuses the
  binding. In another tenant of the hub it installs and reads an empty
  list -- the twin is per tenant, so a customer tenant never sees the
  fleet.
- **Not upgraded in place.** An 0.x instance in `default` would bind the
  types for `default` and show nothing. 1.0 is installed new in
  `oaap-ops`; the old instance and its fleet keys go once 1.0 shows the
  fleet.
- **Measured on oaap-test** (reference 0.1.293 staged; the fleet's types
  registered for tenant `fleetprobe`; nodes written by the hub's own
  writer `fleet_sink` -- oaap-test's real status document, a stand-in
  `probe-x` with alias `probe-umbenannt` behind an entry `fvprobe` and
  judged silent, and a removed one): FleetView 1.0.0 installed in
  `fleetprobe` read 7 nodes through the gateway; `probe-umbenannt
  (probe-x)` *Stumm, über fvprobe*, the removed node last, oaap-test with
  its 39 instances. The door: no `?type=` 400, an unbound type 403, a
  wrong key 401. The same app in tenant `zzz-probe`: *Noch keine Knoten*.
  Found and fixed: the host-care attention kinds (`reboot_required`,
  `images_open`, …) were shown raw.

## 11. Decisions asked of Jörg

1. **One hub; nodes pair once with it; providers only through the hub**
   (§2, §7)? Recommended: yes. Alternative: providers pair with nodes
   directly — contradicts RFC-0021's outlook (node keys spread, revocation
   per node).
2. **Keep the root `oaap-node`, classes as the first level below the node**
   (§3)? Recommended: yes.
3. **The status document travels as class `status`; the hub stops polling**
   (§4.6)? Recommended: yes — external nodes need no inbound reachability.
4. **Pairing by a one-time code (15 min) signed with a secret shared
   between hub and entry, entries paired once with the same steps** (§4)?
   Recommended: yes. Alternative: public-key signatures (needs a library on
   every node).
5. **Default classes `alive`, `metrics`, `status`, `events`;** `security`,
   `hw`, `backup` reserved now and filled by later RFCs (§3)? Recommended:
   yes.
6. **The bridge is opened by the hub; the entry keeps 24 hours** (§5)?
   Recommended: yes.
7. **Liveness by expectation, no Last Will; alert after 5 minutes; each
   entry watches its hub** (§6)? Recommended: yes.
8. **Profiles expanded into per-node grants, and provider keys whose grants
   the hub's platform may change** — an amendment to RFC-0054 (§7.1)?
   Recommended: yes.
9. **Providers receive into a tenant on the hub or with a read key; never a
   role on a node** (§7.2)? Recommended: yes.
10. **A platform service `fleet` on a profile `fleet-hub`; the app is the
    face** (§8)? Recommended: yes. Alternative: everything inside the app —
    an app would then issue keys and send platform alerts.
11. **oaap-demo gets `store` and becomes the hub; oaapx01 gets `broker`
    and becomes the first entry** (stage 1)? Recommended: yes.

## 12. Stages and what is measured

Each stage is built and measured on oaap-test first (as hub stand-in or as
entry, together with oaap-demo), then rolled out on Jörg's word.

1. **The chain by hand, with what exists.** `store` on oaap-demo, `broker`
   on oaapx01; the bridge configured by hand; node keys issued with
   `oaap key issue --kind node`; senders on all five nodes (internal to
   oaap-demo, external to oaapx01). **Measured:** F1–F3; metrics of all
   five arriving at oaap-demo; the bridge cut for an hour with the backlog
   caught up and counted; oaap-demo rebooted with nothing lost.
2. **The new classes and the watch.** `alive`, `status`, `events` from the
   node; the `fleet` service with `node.silent`/`back`, `bridge.down`/
   `back`, `broker.queue`, `hub.unreachable` at the entry. **Measured:** a
   node switched off is reported after 5 minutes and back after power-on;
   the bridge cut is one alert, not five; oaap-demo stopped → mail from
   oaapx01.
3. **Pairing in the portal.** Hub, entry, node; unpairing from both sides;
   the five nodes of stage 1 re-paired by code. **Measured:** a pairing
   without typing a key; an expired, a reused and a forged code refused; a
   node removed at the hub refused at its next run.
4. **Twins and the face.** Types, groups and relations in `oaap-ops`;
   FleetView's new version; the picture. **Measured:** five node objects
   with relations; a silent node coloured in the picture; FleetView 0.3.5
   removed.
5. **Statistics** on RFC-0086's default store.
6. **Providers.** Profiles, subscriptions, the RFC-0054 amendment, a test
   provider tenant on the hub and a read key into an external dashboard.
   **Measured:** a provider sees exactly its profile; a tag change widens
   and narrows its grants; ending a subscription cuts it at once.

## 13. Out of scope

Acting on nodes from the hub or by a provider (RFC-0021 stage 2); the
content of `security`, `hw` and `backup` (own RFCs); time series storage
(RFC-0086); payload traces; more than one hub; checking data-processing
agreements.

## 14. Stage-1 measurements (2026-11-12, oaap-test)

All on oaap-test (reference 0.1.264, broker image
`iegomez/mosquitto-go-auth:3.0.0-mosquitto_2.0.18`); the second broker was
a throwaway container of the same image on the compose network. Nothing on
oaap-demo or oaapx01 was changed. Afterwards: broker template restored and
compared byte for byte, all probe keys revoked, two retained probe messages
cleared, and an empty `oaap-node/#` verified.

**F1 — the hub does not check bridged messages.** Hub = the real broker,
with a bridge to a throwaway "entry" added to its template for the test.
A retained value and an `alive` published anonymously on the entry under
`oaap-node/fakenode/…` reached a reader on the hub. With
`auth_opt_log_level debug`, the hub's log shows `Received PUBLISH from
f1-bridge-local` followed directly by the delivery: **no `aclcheck` for
the bridge**, only the read check for the reader. The bridge's own local
subscription was not checked either, and neither was its notification
topic. Counter-check: the same topic published directly on the hub by an
operator key with no node identity never reached the reader. A control
command published on the hub under `oaap-fleet/control/f1entry/…`
reached the entry over the same bridge.

**F2 — the entry's queue.** Entry = the real broker, hub = a throwaway
broker opening the bridge with an operator key (`read oaap-node/#`, `write
oaap-fleet/control/<entry>/#`) and remapping to `oaap-via/<entry>/`. A node
key published 1505 numbered QoS 1 messages: 5 with the bridge up, 600
after the bridge was cut **by the network** (not by a stop), 900 more after
a **restart of the entry broker** during the outage. Then the bridge was
reconnected.

| Setting | Arrived | Lost | Note |
|---|---|---|---|
| Mosquitto default | 1005 of 1505 | the newest 500 | 5 live + exactly 1000 queued; one log line "Outgoing messages are being dropped", no number |
| `max_queued_messages 100000` | 1505 of 1505 | none | no duplicates, in order, across the broker restart |

- The bound is **a message count per client, global for the broker**
  (`max_queued_messages`, and `max_queued_bytes` for memory) — not a time.
  "24 hours" (D6) is therefore set as a count: nodes behind the entry ×
  messages per node and minute × 1440, with headroom. It applies to every
  persistent session on that broker alike.
- What is kept are the **oldest** messages; the newest are refused.
- **The queue survives a restart of the entry broker** (`persistence
  true`, written on a clean stop).
- **Counting:** `$SYS/broker/publish/messages/dropped` counts exactly the
  overflow (throwaway check: bound 10, 25 sent to an offline persistent
  session → counter 15, 10 delivered on reconnect). The go-auth check
  refuses `$` topics to every key today, so the broker watch (§6.2) needs a
  platform principal allowed to read `$SYS/broker/#` (as `oaap.relay` is a
  platform principal for publishing). Other counters present in 2.0.18:
  `store/messages/count`, `store/messages/bytes`, `clients/connected`,
  `load/publish/dropped/{1,5,15}min`.
- The `seq` in `alive` (§3) gives a second, end-to-end count: the hub sees
  the gap whoever dropped.
- `persistent_client_expiration` is not set (read from the configuration,
  not measured): the bridge session on the entry never expires.
- **Remapping works**: everything arrived as `oaap-via/oaap-test/f2node/…`;
  a node key publishing `oaap-node/oaap-demo/alive` was refused at the
  entry and never reached the hub.
- Detecting the cut: with `keepalive_interval 10` the entry dropped the
  bridge client after ~25 s ("exceeded timeout"); messages sent in that
  window were not lost.

**F3 — size of the status document.** Measured on oaap-test (schema 0.9):
7.9 kB with 37 instances, 1.2 kB without instances, 181 bytes per instance
on average (214 at most), 1.5 kB gzip. oaapx01 was only read: 27 instances,
41 public names. Estimate: 1.2 kB + 27 × 0.2 kB + 41 names × ~0.11 kB
(the size of a name row is estimated, not measured) ≈ **11 kB, about 2 kB
compressed**. Mosquitto sets no message size limit by default; hourly and
on change, this is negligible. A real document from oaapx01 needs a fleet
key there — a change on that node, not made.

**The chain, built on Jörg's word (2026-11-12 evening, reference
0.1.268).** oaap-demo carries `store`; oaapx01 carries `broker` (TLS 8883
with the gateway's certificate for `oaap.joomp.de`) and
`max_queued_messages 100000`; the bridge from oaap-demo to oaapx01 is up
as configured in §5.3 (`data/broker-conf.d/`, new in 0.1.267 — the
template belongs to `oaap update`). Senders with node keys: oaap-test,
raspberrypi, oaap-bernd and oaap-demo to oaap-demo, oaapx01 to itself.
Measured on the hub with a read key: retained values under
`oaap-node/{oaap-test,raspberrypi,oaap-bernd,oaap-demo}/…` and
`oaap-via/oaapx01/oaapx01/…`, bridge notification `1`. Found on the way:
from inside the house the hub's public name does not reach 8883 (no
hairpin NAT, no IPv6 route) — the internal senders connect with
`--address 10.10.10.75` and verify the certificate for
`oaap-demo.duckdns.org` (new in 0.1.268).

**The bridge cut for an hour (2026-11-12, 18:55–19:55 UTC).** The hub's
bridge file was moved aside and the hub's broker restarted; a persistent
subscriber on the hub (`oaap-via/oaapx01/#`, QoS 1) recorded every
arrival with its time. After the bridge was back: **for each of the nine
series of oaapx01, all 60 minutes of the cut arrived, no gap, and none of
them before the reconnect** — they waited in the entry's queue. The
entry's log shows the bridge client closing and reconnecting exactly one
hour apart and **no drop**. The subscriber saw 38 repeated `(topic, t)`
pairs: retained values sent again at each resubscription and QoS 1
redelivery — the reason the time-series writer must be idempotent
(RFC-0086 §3).

**oaap-demo rebooted (Jörg: "starte oaap-demo neu", 20:32:37 UTC, back
20:33:43).** A persistent subscriber on the hub (`--restart always`,
clean session off) recorded every node's `cpu`. Afterwards: 19 containers
before and after with the same names, none unhealthy; the bridge
reconnected by itself (the file in `broker-conf.d/` survives a reboot as
it survives an update). **Every minute of every node arrived** — the four
others and oaapx01 through the bridge, across the hub's absence. The one
minute missing is oaap-demo's own 20:33: the node itself measured nothing
while it booted (its local `raw.jsonl` goes from 20:32 to 20:34) — no
loss in transport. **Stage 1 is measured completely.**

**What follows for the build:** §5.3 and §5.4 as rewritten; on the hub
the check refuses writes under `oaap-via/#` (amendment A1 below, accepted); the
entry's broker gets `max_queued_messages` sized for 24 hours; a platform
principal for `$SYS`.

## 15. Stage 2 — built and measured (2026-11-12, oaap-test, reference 0.1.271)

**What was built.**

- **The node** (metrics sender, RFC-0052): `alive` on every run — also
  with nothing queued, so that a quiet node is still heard — with time,
  a sequence number that grows with every *delivered* `alive`, version,
  interval (60 s), lost samples and dropped events; `status` (the node's
  `/fleet/status` document, fetched every 5 minutes with a fleet key the
  node issues itself, `status-sender@<node>`, published when it changed
  and at least hourly; the field `time` is left out of the comparison);
  `events/<type>` — every RFC-0080 notification as queued, not retained;
  `broker` — a broker node's own counters.
- **Every broker node**: a broker watch in the minute job reads `$SYS`
  and the hubs' bridge state as the new platform principal `oaap.watch`
  (`oaap.events.broker` 0.3).
- **The hub**: profile `fleet-hub` (needs `broker` and `store`), service
  `fleet` (the twin's image, persistent session) writes what it sees to
  `data/fleet/state.json`; `oaap fleet hub show`.
- **The judging** (services/fleet_watch.py, pure) runs in the hub's
  minute job; types in `oaap.core.notifications` 0.6. A closing mail names
  how long it lasted.

**Departures from §6–§8, each for a reason found while building:**

1. **The judging and the mail are the host's minute job, not the `fleet`
   container.** Only the host sends RFC-0080 mail (its outbox, lists,
   limits, retry); the service only writes what it saw. Same split as
   `instance.down` (runtime view → host). A stale or disconnected service
   keeps open matters open.
2. **`oaap.watch` instead of an operator key** for the service and the
   broker watch: no key may read `$SYS` (measured: the auth plugin asks
   about `$SYS` too, the key rules refuse `$`), and an operator key
   expires after a year — a platform watcher must not fall silent then.
3. **`node.back` / `bridge.back` are the closing mails** of `node.silent`
   / `bridge.down` ("Behoben", with `Dauer:`), not types of their own.
4. **Bridge notification topic for the outside watch:**
   `oaap-fleet/bridge/<entry>/<hub>`, with `notifications_local_only
   false`, so that the entry gets `1`/`0` (and the will `0`) too; the
   bridge's key on the entry needs a write grant on
   `oaap-fleet/bridge/<entry>/#`. The stage-1 topic
   `oaap-node/<hub>/bridge/<entry>` is still read.
5. **`broker.queue` is approximated** as stored minus retained messages
   (`$SYS` has no per-session queue length).
6. **A node behind a returning bridge gets two minutes** before it can
   be silent (measured below: otherwise one open and one close mail per
   node behind the bridge).
7. **Only the hub's own bridges are judged**, and an entry counts only
   `oaap-fleet/bridge/<itself>/<hub>` — a node that is hub and entry at
   once (the test bench) otherwise judged the other side's bridge.

**Measured on oaap-test** as hub *and* entry: two simulated nodes with
real node keys sending `alive` every minute to oaap-test, a throwaway
entry `sim-entry` with node `sim-c` behind it and oaap-test's bridge to
it, and a throwaway hub `sim-hub` whose bridge goes into oaap-test with an
operator key. Mails to a list `Flottentest` with the test mailbox only.

| | |
|---|---|
| `oaap.watch` | reads `$SYS`: 53 counters within 3 s (retained); a probe key: refused |
| the real sender of oaap-test → oaap-demo (0.1.268) | `alive` seq 2, `status` 8.5 kB, accepted |
| the hub sees | three nodes, `sim-c` via the entry, `sim-b`'s event, its bridge `up` |
| `sim-a` switched off | *SCHWEIGT* at 5:15 (its last `alive` was up to a minute before the cut), `node.silent` mailed at the next minute |
| the bridge cut (entry stopped) | **one** `bridge.down` mail naming `sim-c`; `sim-c` *unbekannt, Eingang getrennt* — no mail of its own |
| `sim-hub` stopped (the entry's view) | `hub.unreachable` mailed after 10:37 |
| `sim-b`'s outbox reports 3 lost | one `node.loss` mail |
| all back | *Behoben* mails with `Dauer: 8 Minuten` (node, bridge), `4 Minuten` (hub) |
| **found** | at the bridge's return `sim-c`'s last `alive` was 13 minutes old: *silent* for one minute, an open and a close mail — fixed (departure 6); **repeated: a 6.5-minute cut, `sim-c` *unbekannt, gerade zurück*, then *da*; only `bridge.down` open/close** |

Counter-checks: without the grace rule, and without the own-bridge filter,
the test turns red at exactly the check for it. Tests:
`test_fleet_watch.py` (38, the receiving part in the twin's image),
`test_metrics_sender.py` (98, the new classes in their own section).

**Roll-out (Jörg's word, 2026-11-12, 23:30–00:05 local).**

- Reference 0.1.271 pushed; all five nodes updated from git, none
  unhealthy, identity knows `BROKER_WATCH_KEY` everywhere.
- oaapx01: a new bridge key **547ad644** (grants `oaap-node/#` read,
  `oaap-fleet/control/oaapx01/#` write, `oaap-fleet/bridge/oaapx01/#`
  write — grants cannot be changed on a key); the secret piped straight
  into the bridge file on oaap-demo, never shown; the old key 835dfe66
  revoked after the bridge was up with the new one. The bridge file
  (backup beside `broker-conf.d/`) now has `notifications_local_only false`
  and `notification_topic oaap-fleet/bridge/oaapx01/oaap-demo`.
- oaap-demo: profile `fleet-hub`. `oaap fleet hub show`: all five nodes
  at 0.1.271, oaapx01 via the bridge, the bridge up, three brokers.
  oaapx01's broker watch: hub `oaap-demo` up.
- A list `Flotte` (Jörg's address) on oaap-demo and oaapx01, the five
  fleet types routed to it; a probe from oaapx01 was accepted.

**Measured on the real hub:** oaap-test's minute timer stopped for 7
minutes — *SCHWEIGT* at 310 s, `node.silent/oaap-test` opened at the next
minute (330 s), closed within two minutes of the timer running again.

**Found on the way:**

1. **oaap-demo has no mailbox** (`oaap mail set`): the hub judges, but its
   mails fail ("failed" in the log). Which mailbox it sends from is
   Jörg's decision.
2. **Persistent sessions of revoked keys live for ever.** Two of the
   stage-1 measurement subscribers (`cut-sub`, `reboot-sub`, clean session
   off, keys revoked) still had their sessions and subscriptions on
   oaap-demo: for every matching message the broker asked identity, which
   answered "unknown key" — about 16 times a minute, and Mosquitto would
   keep queueing for them. Discarded by taking over their client ids once
   with a clean session: 32 errors in two minutes before, 0 after.
   `persistent_client_expiration` is still not set (§14) — a bound that
   outlives the entry's 24-hour queue (for example 7 days) would end such
   sessions by itself; a decision for Jörg.
3. Every node's `lost` stands at 36 000 – 50 000: the outbox's counter
   from the months before a sender was configured. `node.loss` reports only
   an increase, so it stays quiet.

**2026-11-13, on Jörg's word** ("Postfach ist eingerichtet", "Erlaubnis
erteilt für oaap-demo stoppen", "mach weiter wie empfohlen"). oaap-demo
now sends from its own mailbox; a probe to `Flotte` was accepted.

*The real bridge cut*, by the network: a `DOCKER-USER` rule on oaap-demo
dropping its traffic to oaapx01:8883, 06:16:58–06:23:58 UTC, removed by a
trap.

| | |
|---|---|
| the hub sees the bridge down | 06:17:42 (44 s, the keepalive) |
| oaapx01 behind it | *unbekannt, Eingang oaapx01 getrennt* — no `node.silent` |
| `bridge.down/oaapx01` mailed | 06:23:18, *sent* |
| the bridge back | 06:25:49 — **111 s after the rule was gone** (Mosquitto's reconnect back-off) |
| *Behoben* mailed | 06:26:22, *sent* |
| oaapx01's `alive` | seq 458 → 466 across the cut, **gaps 0** — the entry's queue delivered |

*oaap-demo stopped* (minute job and docker, 06:34:09–06:47:33 UTC, started
again by the same unit also on interruption):

| | |
|---|---|
| oaapx01: hub down | after ~30 s; its queue for the hub grew to 122, **dropped 0** |
| `hub.unreachable/oaap-demo` **mailed by oaapx01** | 06:44:10 (10 min after the stop), *sent* |
| oaap-demo back | 19 containers before and after, none unhealthy; bridge up 06:47:25 |
| *Behoben* mailed by oaapx01 | 06:48:14, *sent* |
| **found** | the hub's fleet service counts **8 gaps** in oaapx01's `alive` |

**Finding 4 — the broker started before identity.** Docker starts every
container at once. The bridge handed the entry's backlog to the hub's
broker in its first second; identity was not listening yet, each ACL call
for the fleet service's subscription was refused (*connection refused*,
30-odd times within a second), and those messages were not delivered to
it — the retained values were kept, the entry dropped nothing. The
stage-1 reboot (§14) lost nothing only because the timing was luckier.
Fixed in 0.1.272: the broker's command waits up to 90 s until identity
answers at all; measured on oaap-test with identity stopped for 15 s —
"identity answered after 15 s", no refused call. The same command now
refuses to start without the auth plugin line (my first version of the
wait lost a space and left the broker on oaap-test with a configuration
of four lines: TLS listener only, no auth — Mosquitto 2.0 then admits
nobody; found by reading the written file, fixed before anything left
oaap-test).

**Finding 5 — the auth plugin writes the internal key into the broker's
log** whenever an identity call fails (the key travels in the URL's query
string, §3 of `oaap.events.broker`). Docker logs are root-only; with the
start order fixed such lines are rare. Not changed.

**Session expiry (Jörg: "wie empfohlen").** `persistent_client_expiration
7d` in the broker's template (0.1.272, `oaap.events.broker` 0.4);
migrate.sh restarts a running broker once whose written configuration
lacks it, and leaves a recreated one alone (both cases measured on
oaap-test). The expiry itself is measured on a throwaway broker with the
smallest bound (1 hour) on oaap-test: a persistent session (`stale`,
clean session off) subscribed, left, one QoS 1 message queued for it;
the broker logged *Expiring client stale* **3601 s after the
disconnect**, `$SYS/broker/clients/disconnected` went from 1 to 0, and
joining again as `stale` delivered nothing — session and queue gone.

**Finding 6 — false `node.silent` after the hub returned** (read from
the notify log after the measurement, not seen live): at 06:51, four
minutes after oaap-demo was back, oaap-test, raspberrypi and oaap-bernd
were *silent* for one to two minutes — an open and a close mail each. A
node that cannot reach the hub waits longer and longer between tries
(the metrics sender's backoff: 1, 2, 4, 8, at most 15 minutes); the hub's
warm-up was two minutes. And a second fault on the way: a matter whose
node became *unknown* (bridge cut, warm-up) was closed with *Behoben* —
"unknown is never mailed as Behoben" held only for an untrusted source.
Fixed in 0.1.273: after the fleet service started or reconnected
(`connected_since` in `state.json`), a node whose last `alive` is from
before gets 17 minutes (the sender's longest wait plus two) before it can
be silent; a matter whose subject is unknown stays open. A node that
really died while the hub was away is reported up to 17 minutes after the
hub's return instead of two. Tests: 10 new checks, 5 red without the
rules; the hub path of the minute job exercised with faked files.

**Measured live (Jörg: "ja, push, Flottenupdate inkl. oaapx01 - dann
messen"), fleet on 0.1.273:** oaap-demo stopped again, 09:40:18–09:53:50
UTC, the hub watched for 20 minutes after. The three direct nodes came back
2:50, 3:52 and 4:55 after the fleet service started (raspberrypi, oaap-test,
oaap-bernd) — the same delay as in the morning; until then *unbekannt
(Dienst startet gerade)*, then *unbekannt (Zentrale gerade zurück, Sender
holt auf)*, then *da*. **No `node.silent`, no matter opened, no mail from
the hub.** oaapx01 mailed `hub.unreachable` at 09:51:19 (11 min after the
stop) and closed it at 09:54:19. 19 containers before and after, none
unhealthy; `connected_since` written 5 s after the service started.

**Fleet on 0.1.272 (Jörg: "commit, push und danach flottenupdate inkl.
oaapx01"), 08:28–08:34 UTC:** all five nodes from git, none unhealthy,
every broker with the 7-day expiry; the brokers of oaap-demo and oaapx01
were recreated by the update, the bridge was back 16 s after oaapx01's —
no mail.

**Cleaned up on oaap-test:** the retained bridge value of the throwaway hub
`sim-hub` had kept `hub.unreachable/sim-hub` open since 2026-11-12 22:33
(one mail then); cleared with a one-day key, the matter closed.

## 16. Amendment A2 — the twin per node, cut along AAS submodels (2026-11-14)

**Why.** Before the first node twin is written, its groups get the shape
a later Asset Administration Shell export needs, so nothing has to be
renamed then (I-51, "standard outside, own model inside"). The research
behind it -- which IDTA submodel templates fit which of our data, verified
against the published templates -- is `program/aas-zuordnung-knotendaten.md`
in the root repository.

**Decided (Jörg, 2026-11-14, all as recommended):**

1. **Domain** of OAAP's own semantic IDs: `objid.info` -- stored only in
   the short form `oaap-aas:...`, expanded against one setting
   (`oaap.data.model` 0.2 §2.9), so it can still move.
2. **Groups along the submodels**, replacing §9's `status`/`latest`:

   | Object (type key) | Group | Semantic ID (fit) |
   |---|---|---|
   | node (`FleetNode`) | `oaap.software` -- platform version, OS, profiles | IDTA 02007 Software Nameplate (good) |
   | | `oaap.placement` -- alias, place, tags, address, entry; *reportsThrough* a broker | own `Placement/0/1` |
   | | `oaap.hostcare` -- kernel, reboot, auto-updates, advisories, images, protections | own `HostCare/0/1` (02030/02043 in development) |
   | | `oaap.services` -- core services and the worst state | own `CoreServices/0/1` |
   | | `oaap.attention` -- count, kinds, detail | own `Attention/0/1` (projection of 02010) |
   | | `oaap.dns` -- public address, names, problems | own `DnsNames/0/1` |
   | | `oaap.liveness` -- state, since, interval, losses | own `Liveness/0/1` |
   | | `owner.contact`, `owner.nameplate` -- **people only** | IDTA 02002 Contact Information, 02006 Digital Nameplate |
   | instance (`FleetInstance`) | `oaap.appsoftware` -- app, version, name | IDTA 02007 |
   | | `oaap.runtime` -- channel, state, origin, addresses; *isPartOf* the node | own `InstanceRuntime/0/1`; relation IDTA 02011 IsPartOf |
   | broker (`FleetBroker`) | `oaap.broker` -- role; *bridgedTo* the hub | own `Broker/0/1` |

   Every attribute and relation key is registered with the prefix
   `fleet` (`fleetKernelRunning`, `fleetIsPartOf`): those keys are
   node-wide, and a generic `state` would collide with an app's types.
3. **The fleet service writes through the twin's own write rules**
   (`oaap.data.twin` 0.5 §2.15), origin `platform:fleet`. The host
   registers the types with that origin and activates them for the tenant.
4. **Series** (RFC-0086 stage 2) instead of the `latest` group: the nine
   metrics of the sender (cpu, mem, disk, req, lat, tx, rx, conn, ctop) as
   number series of the node object; the liveness state and each core
   service's state as text series; a broker's queue and a bridge's state
   as series of the broker object. A value that changes each minute
   belongs in a series, never in a group row (groups are append-only
   history).

**How it runs.** `oaap fleet hub twin [<tenant>]` on the hub (default
`oaap-ops`): the tenant's twin schema, the types registered and
activated, time series enabled, `/fleet/hub.json` naming tenant and hub.
Every 30 s the fleet service writes what arrived: a new status document
(objects found by source key -- the node by its name, an instance as
`<node>/<name>`, a broker as `broker:<node>`), every node's liveness from
the **host's verdict** (`verdict.json`, written each minute by the rule
the mails use, `fleet_watch.view`; older than 180 s = no verdict =
`unknown`), and the metric points. What could not be written stays
pending; points beyond 50 000 are dropped oldest first and counted. An
instance that left a node's status stays in the twin with state
`removed`.

**Measured (2026-11-14, oaap-test, throwaway PostgreSQL 16, the twin's
tables from appctl itself):** `test_fleet_twin.py` 43/43 -- objects,
groups, relations and series from one document; the same document again
writes no row, no relation, no event (counter-check without the relation
correction: red, 2 relation rows and 2 events per resend); a restart of
the service finds its objects again; a vanished instance turns `removed`;
a silent node turns `silent` without sending anything; the fleet cannot
write a person's `owner.contact`; a database outage keeps everything
pending. Not yet measured: a live hub with the five real nodes for a
week (the stage's own measurement, §12 stage 5 / RFC-0086 stage 2).

**Measured live (2026-11-14, oaap-test staged with 0.1.279, profile
`fleet-hub` added for the measurement, tenant `fleetprobe`).** `oaap fleet
hub twin fleetprobe` registered 76 types. A simulated node `sim-d` with a
real node key (one day, revoked afterwards) sent a status document with
two instances, `alive` and the nine metrics through the platform broker:

| | |
|---|---|
| after one flush | `sim-d`, `demo-a`, `demo-b` in the twin; *demo-a/demo-b isPartOf sim-d*, *sim-d reportsThrough oaap-test*; nine number series with a point a minute |
| status without `demo-b`, new kernel | `demo-b` `warn` → `removed`, kernel 6.12.116 → 6.12.117, the old rows kept as history |
| `sim-d` stopped sending | the host's verdict *SCHWEIGT* after 401 s; the twin's liveness `up` → `silent` at the same minute, with nothing arriving; the text series `state` `up` 19:58–20:06, then `silent` |
| ~15 minutes of flushes every 30 s | 76 attribute rows and 4 relation rows in all -- unchanged values write nothing, live as in the test |

**Found:**

1. **A foreign hub bridging into the node** (the test bench is hub and
   entry at once) was written with role `entry`. Fixed: `remote-hub`;
   live, the old row stays as history.
2. **`oaap node add-profile fleet-hub` started the fleet service on an old
   image** -- the image of the last build that had the profile (here from
   stage 2). A real `oaap update` builds every active profile, so a hub is
   not affected; a node that gains the profile later is. Re-running the
   staging (with the profile now active) built it. Proposal for the next
   platform round: `add-profile` builds the services it starts.
3. **The test hub mailed its real list.** While oaap-test was hub, the
   minute job judged the leftover simulated nodes of stage 2 (`sim-a`,
   `sim-b`, retained `alive` from 2026-11-12) and `sim-d` and sent four
   mails (`bridge.down` once, `node.silent` three times) to the node's
   mandatory list. Stage 2 had routed a list `Flottentest` with the test
   mailbox for exactly this; this measurement did not. The four open
   matters were removed from the notify state without a closing mail, the
   retained messages of `sim-d` cleared, the profile removed again.

**Rolled out on the hub (Jörg's word, 2026-11-14 evening).** Reference
0.1.279 pushed; oaap-demo updated from git (9/9 core services).
`oaap fleet hub twin oaap-ops` failed there first: **oaap-demo's store had
no `oaap_model` schema** (no app ever registered a type there; oaap-test
had one), and the command created the twin schema, whose grants name it,
before the registry. Worked around by `oaap data model types` (creates
the registry), then the command succeeded (76 types); fixed in 0.1.280
(registry first, a check in `test_fleet_twin.py`). Within two minutes:
all five real nodes with all seven groups, 59 instances, 3 brokers, 72
series. The week of five real nodes runs from here.

## 17. Amendment A3 — pairing by file, built (stage 3, 2026-11-15)

Jörg, in chat: *"Ein einfacher Kopplungsprozess aus dem Portal heraus wäre
schön. Sowas wie Download Kopplung und Upload in FleetView mit Wizard?"* —
then *"Ja, bauen."* §4 stands; A3 settles what §4 left open and changes
three things, each for a reason found while building.

### 17.1 The pairing file

A code of §4 is **a file and a text at once**: `OAAP-PAIR1.` followed by
base64url of a JSON object, saved as `<name>.oaap-pair`, or pasted (line
breaks a mail client adds are ignored). The portal offers it as a download
and as text; no QR code in this stage (it would need a library). Two kinds:

| File | Made at | Taken at | Carries |
|---|---|---|---|
| `node-code` | hub (*Flotte → Zentrale: Knoten koppeln*) | node (*Flotte → Kopplungsdatei einspielen*) | hub, entry, the entry's HTTPS name and broker, the certificate pin, the node's name, `replace`, a nonce, expiry (15 min), HMAC-SHA256 with the pairing secret the entry shares with the hub; for a direct pairing in the hub's LAN also `address` (HTTPS) and `broker_address` |
| `entry-offer` | entry (*Flotte → Angebot für eine Zentrale*) | hub (*Flotte → Eingang hinzufügen*) | entry, HTTPS name, broker, pin, a one-time token, expiry (15 min) |

**Rule: a file goes to the party that makes the call.** The node calls the
entry, so the node code goes hub → node, as §4.1 said. The *entry* pairing
is turned round against §4.3 (there the hub showed an entry code): the hub
sits in a home network that no one can call, so it is the hub that calls
the entry, and the offer goes entry → hub. The entry still decides — it
makes the offer.

**Pinning.** Every call checks the SHA-256 of the HTTPS certificate named
in the file, not a CA chain: the file was handed over by a person and is
the trust anchor; a self-signed gateway works like a public one. The pin
is what the *caller* sees — through the public name, and for a LAN
pairing through the edge in front of the node if there is one (measured:
oaap-test behind oaap-demo speaks no TLS for its public name itself). A
certificate renewed between making and using a file (≤ 15 min) refuses;
make a new file.

### 17.2 The doors

`POST /fleet/pair/{claim,entry,revoke,unpair}` on the portal of the entry
(or of the hub, for a direct pairing), under `/fleet/*` where the gateway
strips identity headers. The portal judges nothing that matters: it takes
the call, hands it to the host through the spool (action
`fleet-pair-public`, among the actions that name no person because each
carries its own proof) and waits up to 25 s; a busy worker (a build) gives
503 and the request is withdrawn, so nothing half-happens. Same brake as
the deploy hook (five failures in five minutes, then one a minute).

| Door | Proof | Effect |
|---|---|---|
| `claim` | the node code (HMAC, expiry, nonce unused, name matches) | a node key (365 days, label `pair:<hub>`), CA if the broker uses the node's own |
| `entry` | the offer's token (digest kept, once) | an operator key (read `oaap-node/#`, write `oaap-fleet/control/<entry>/#` and `oaap-fleet/bridge/<entry>/<hub>`, the bridge's own notification -- missing until 0.1.292, see §17.7) and a new pairing secret |
| `revoke` | HMAC with the pairing secret over hub, node, time, nonce; ≤ 5 min old; once | revokes the node keys **this hub's pairings** issued; a hand-made key stays |
| `unpair` | the node's own key | revokes that key |

**Change to §4.5:** the hub revokes over HTTPS (`revoke`), not by a command
on `oaap-fleet/control/<entry>/revoke/<n>`. The hub reaches the entry by
HTTPS anyway (it made the entry pairing that way), and the entry then needs
no listener on the control branch; the branch stays reserved.

A code is spent by its first try, also a refused one (a name conflict
without `replace`): one code, one try.

### 17.3 What the hub writes

Taking an offer, the hub writes `data/broker-conf.d/bridge-<entry>.conf`
exactly as stage 1 wrote it by hand (§5.3; a CA file beside it when the
entry's broker uses its own CA), keeps a hand-made file of the same name
in `data/fleet-pair/` (not in `conf.d`, where Mosquitto would read it
twice) and restarts its broker — a bridge is not reloaded by SIGHUP. The
pairing secrets live in `data/fleet-pair/pair.json` (0600, mounted in no
container); the portal reads `apps/fleet-pair-view.json`, which holds no
secret, token or MAC.

### 17.4 Classes and removal

- **`alive` is not optional** (§4.1 showed it as a checkbox): without it
  the hub cannot tell a silent node from a removed one. `metrics`,
  `status`, `events` are chosen at pairing and changed later; the sender
  honours them (what is not offered is taken off the queue unsent), and
  `alive` carries `classes`, which the hub keeps and shows ("bietet: …").
  A sender configured by hand, without `classes`, sends everything as
  before.
- **A node removed at the hub is `removed`**, never `silent`, in the
  mails, in `oaap fleet hub show` and in the twin's liveness — until an
  `alive` newer than the removal arrives (a new code clears the mark).

### 17.5 Commands

`oaap fleet pair show | code <node> [--via <entry>] [--lan] [--replace]
[--out <file>] | offer | entry <file> | apply <file> [--classes …] |
classes --classes … | unpair | remove <node>` — the same functions as the
portal (`fleet_pair_*` in appctl, rules in `services/fleet_pair.py`).

### 17.6 Measured (oaap-test, reference 0.1.290, 2026-11-15)

oaap-test was hub and entry for the test (profiles `exposed` and
`fleet-hub` added, both removed afterwards); its fleet matters and
oaap-demo's `node.silent` were routed to the test list first (the lesson
of §16).

1. **Direct pairing in the LAN, by command:** code → apply → the call went
   through the edge oaap-demo, pinned; the entry issued a node key and
   returned its own CA; the sender connected with TLS to 10.10.10.96. The
   hub's fleet service received `alive` seq 1 within a minute, later with
   `classes: [alive, metrics, status]`.
2. **Refused:** the same code again (*schon benutzt*), a code with the
   node name changed (*ungültig*), junk at the door (HTTP 400), the
   offer used twice (HTTP 403), a code applied 16 minutes after it was
   made (*abgelaufen*).
3. **Removed at the hub:** the key revoked at once; the node's next run
   *the broker refused the login (0x87)*; the hub showed `removed`, no
   matter opened.
4. **The entry way through the real door:** an offer from oaap-test,
   taken by a stand-in hub `probehub` (operator key with exactly the two
   grants, pairing secret, CA), a node code signed with that secret
   accepted, the signed revoke revoked one key, the same revoke again and
   one without a valid MAC refused.
5. **Unpair from the node:** first measurement failed — identity's
   `_by_key` needs a request (its brake reads the client address) and the
   host's check crashed (*Schlüsselverwaltung antwortet nicht*); the check
   now compares the hash itself (the door brakes). Measured again: the
   entry revoked the node's key.
6. **The portal (click test inside the container, gateway headers):** the
   page, the wizard, the file once with download, the confirmation page,
   junk refused, a foreign origin and a tenant_admin refused, the offer.

**Not measured:** the bridge written by the hub against a real second
broker — covered by the end-to-end test (`test_fleet_pair.py` D1), and the
first real case is the rollout: oaapx01 offers, oaap-demo takes it (its
hand-made `bridge-oaapx01.conf` is replaced; the old operator key
`547ad644` is then revoked by hand on oaapx01).

### 17.7 Found in the first real use (2026-11-15)

- **The operator key lacked the bridge's notification grant.** oaapx01 was
  paired as entry for oaap-demo by offer (reference 0.1.290). The bridge
  ran, but its `1` on `oaap-fleet/bridge/oaapx01/oaap-demo` was refused at
  the entry; the `0` the old session left stayed retained, and the
  entry's broker watch opened `hub.unreachable` nine minutes later. The
  key now carries `write oaap-fleet/bridge/<entry>/<hub>` (0.1.292); an
  entry paired before must be paired again (offer, entry) to get it.
- **A fresh node showed no pairing card.** The minutely job wrote the
  portal's view only after a pairing or on a hub; now on every node
  (0.1.292). Workaround before: `oaap fleet pair show` writes it.
- oaapx02 was then paired by file through oaapx01, from the two portals
  (Jörg): it reached the hub within a minute with all four classes.

## 18. Amendment A4 — what the oaapx02 outage taught (2026-11-24)

**Status:** proposed and built in reference 0.1.377 (§18.6), measured on
oaap-test; **decisions D-A4.1 to D-A4.5 taken by Jörg on 2026-11-25, all
(a) as recommended and built (§18.5)**. Not pushed, not rolled out.

### 18.0 What happened (read on oaap-demo and, read-only on Jörg's word, on oaapx01)

| When (UTC) | What |
|---|---|
| 20.11. 04:09 | oaapx01's broker starts (reference update); the hub's bridge connects at 04:10 from the LAN's public address 87.153.6.109 |
| 20.11. 08:32:56 | oaap-demo's broker logs *Expiring client bridge-oaapx01 due to timeout* — and never again *Connecting bridge*. The LAN's public address had changed (today 91.1.39.149). |
| 20.11. 08:38 | `bridge.down`/oaapx01 mailed once to the list *Flotte*. Nothing after that. |
| 20.11.–24.11. | oaapx01 and oaapx02 stand at *unbekannt, Eingang getrennt* on the hub. Nobody judges them. |
| 24.11. 05:23 | kernel 6.12.118 security notices, `reboot.planned` on two nodes |
| 24.11. 05:32:04 | oaapx02's last `alive` at oaapx01 (seen in oaapx01's broker log, before: one a minute). oaapx02 does not come back (Hetzner; Jörg's matter). No mail. |
| 24.11. 21:24 | oaap-demo's broker restarted on Jörg's word: the bridge tries again every ~50 s, oaapx01 accepts TCP but answers the TLS ClientHello only late or not at all; oaapx01's broker at **76 % CPU**, `mosquitto.db` 31 MB (the bridge session's backlog, `max_queued_messages 100000`); the hub never gets its CONNACK — abort, again, every ~60 s. |
| 24.11. evening | Read by the parallel session with Jörg's word: the bridge session's queue on oaapx01 was **full** (100000/100000, *Outgoing messages are being dropped for client oaap-hub-oaap-demo*) — Mosquitto then drops the **newest** messages, the last minutes of a node exactly when they matter. While reconnecting, **oaap-demo's** broker ran at 99.9 % CPU (go-auth over HTTP, *No cache set*); its bridge lost the keepalive and reconnected, and the entry sent everything again. `keepalive_interval 300` instead of 30 did **not** help. |
| 24.11. 21:37 | Resolved by hand: one connection with `cleansession true` (the backlog discarded), then back to `false`; the bridge file on oaap-demo is as before. The bridge is up, oaapx01 *da*; oaapx02's last `alive` 05:32:04 UTC (0.1.355). |

Four gaps, one per part of the chain:

1. **A stuck bridge has no watchdog** (§18.1).
2. **A long matter is mailed once** (§18.2).
3. **Behind a cut bridge nobody judges** (§18.3) — the entry saw oaapx02
   fall silent in its own broker and said nothing.
4. **The backlog of the persistent bridge session turns into a loop**
   (§18.4).

An open question the outage also raises, to be read on oaapx01 with
Jörg's word: oaapx01's `hub.unreachable` (critical, daily reminder since
stage 2) should have mailed from 20.11. 08:42 on. Either it did and went
unnoticed, or the entry still believed the hub connected (a half-open TCP
session the entry never timed out). `data/notify/state.json` and
`metrics/broker-watch.json` on oaapx01 answer it.

### 18.1 The bridge watchdog

**Known fault.** Mosquitto issue #3049 describes exactly this: from 2.0.16
on (the fleet runs 2.0.18), after *Expiring client <bridge local id> due
to timeout* a bridge does not reconnect and forwards nothing, until the
broker is restarted. No fix is published. Measurement 1 (§18.6) tried to
reproduce it on oaap-test.

**Rule (hub, minute job, `fleet_watch.kick_due`):** a bridge of this hub
that has been **down for 10 minutes** and whose broker log shows **no
`Connecting bridge entry-<e>` line in those 10 minutes** is stuck. The
hub restarts its broker (`docker restart oaap-broker-1`; persistence
keeps sessions and retained values, the direct nodes reconnect with their
outbox). At most **every 30 minutes, doubling up to 6 hours** while it
does not help; the count starts anew when the bridge is up again.

A bridge that **keeps trying and fails** is not stuck — the entry is
down, refuses, or chokes (§18.4). A restart of the hub's broker does not
help it, so the watchdog leaves it alone; the matter `bridge.down` and
its reminders (§18.2) carry it.

Each restart is an audit line (`bridge.kick` in the fleet log), stands in
`data/fleet/kicks.json`, in `oaap fleet hub show` beside the bridge, and
in the text of `bridge.down` (*Der Wachhund hat den Broker … neu
gestartet*).

*For Jörg:* the watchdog is the automatic version of what you did by
hand on 24.11.: "Broker neu starten". It only does it when the broker has
clearly stopped trying, and with growing pauses, so it can never restart
the broker every minute.

### 18.2 Reminders for the fleet's matters

RFC-0080 D6 reminds only **critical** matters daily. The fleet's matters
are *health* (`node.silent`, `bridge.down`, `broker.queue`, `link.down`)
and were mailed once. A catalogue entry may now say `remind: <hours>`;
the four fleet types say 24 (`notify.remind_hours`). The reminder is the
existing one: subject *Erinnerung: …*, body *Besteht weiterhin: …*, with
the matter's current text (how long, what the watchdog did). Other health
types (`disk.full`, `instance.down`) stay as D6 decided.

With this, 20.11. would have sent `bridge.down` again on 21., 22., 23. and
24.11.

### 18.3 The entry judges its own nodes while their hub is away

The entry has always seen its nodes: their `alive` is retained in its
broker. Since A4 its minutely broker watch also reads the `alive` of the
nodes **paired through it** (`data/fleet-pair/pair.json`, entry side;
`oaap.watch` may read `oaap-node/#` already) into `broker-watch.json`
(`nodes: {name: {hub, t}}`), and `fleet_watch.entry_conditions` judges
them by the same five minutes as the hub:

- A node is the **entry's** to report when it falls silent **while its
  hub has been away for 10 minutes** (`hub.unreachable` time) — precisely:
  its last `alive` plus five minutes plus one minute job is not before the
  moment the hub left. The entry raises `node.silent` through its **own**
  lists (oaapx01 is on the internet; it can mail when the house is dark).
- A node that was **already silent before the hub left** was the hub's to
  judge and is not opened a second time.
- An entry's open `node.silent` **stays the entry's** until the node is
  back — also after the hub returns. Then *Behoben* is true.
- After a restart of the entry's broker the senders get the catch-up time
  (`CATCHUP`, 17 minutes) as on the hub; a node with no `alive` in the
  broker is *unknown* and keeps an open matter open.

**The hub defers.** The entry names the nodes it holds a matter for in its
broker document (`held`, class `broker`, which reaches the hub over the
bridge). The hub shows such a node *SCHWEIGT (der Eingang oaapx01 meldet
es)* and opens nothing of its own — one mail per silence, not two. A
matter the hub had opened before stays open (no false *Behoben*). A
broker document older than three minutes counts as none.

`bridge.down` names the nodes behind it and says that the entry speaks
for them; `hub.unreachable` at the entry says the same from its side.

With this, oaapx01 would have mailed *Knoten schweigt: oaapx02* on 24.11.
at about 05:38.

### 18.4 The backlog: not the queue, the questions

The obvious suspects were the size of the queue and the CPU. Measurement
2 (§18.6) cleared both: a plain Mosquitto 2.0.18 hands a bridge 100000
queued messages in 5 s. Measurement 3, through oaap-test's **real**
broker, found the cause: **go-auth asks identity once for every message
Mosquitto sends** — also for every queued message of a persistent session
that reconnects, and before that client receives anything. One question
costs about 3 to 6 ms. 10000 queued took 30 s (identity at 87 % CPU);
the hub's bridge waits 1.5 × `keepalive_interval` = 45 s for its CONNACK,
then gives up and comes again — and the entry starts over. 100000 can
never get through. That is the loop of oaapx01 since 24.11. 21:24, and
"TLS ClientHello not answered" was the single-threaded broker busy asking.

The same happens on the **hub**: every bridged message it hands to a
local subscriber (the fleet service, `oaap.watch`) is a question too —
read on oaap-demo the same evening: 99.9 % CPU, its own bridge lost the
keepalive, the entry started over. Both ends need the cache; a longer
keepalive alone does not help (300 s measured on oaap-demo without
effect; 120 s on oaap-test was enough only for 10000 messages).

And a **full** queue is worse than a slow one: Mosquitto drops the
**newest** messages once `max_queued_messages` is reached, so after a day
away the hub would receive the oldest day and lose the last minutes. With
the cache a day's backlog drains in seconds; the entry's own judgement
(§18.3) no longer depends on the bridge; and `broker.queue` warns at half
the bound — now with a daily reminder (§18.2).

The fix, in the order of their effect:

1. **go-auth's answer cache, 60 seconds**, on every broker (template,
   `oaap.events.broker` 0.6). Measured: 100000 queued arrive in 11 s over
   one connection, publishing is 50 times faster. The price: a revoked key
   or a withdrawn grant can work up to 60 s longer.
2. **A patient bridge:** `keepalive_interval 120` in the hub's bridge
   file — up to three minutes for a CONNACK; measured without the cache,
   10000 then got through in 34 s.
3. **No local persistent session for the bridge:** `local_cleansession
   true` — the hub's own broker keeps no session for its bridge client,
   so there is nothing of it to expire (§18.1; a precaution: measurement 1
   could not reproduce the fault, with or without it); what waits for the hub
   stays where it belongs, in the entry's queue (`cleansession false`).
   What the hub publishes towards the entry (`oaap-fleet/control/…`) while
   the bridge is away is not kept — nothing uses that branch yet;
   RFC-0089's commands will have to carry their own expiry anyway.
4. The **bound stays** at 100000 (§5.1, D6: 24 hours) — with the cache
   the backlog of a day drains in seconds. Sending `alive` outside the
   queue (a second, clean bridge connection for the retained classes) was
   considered and is not needed.

Existing bridge files written by a pairing get the new form once
(`bridge_files_upgrade`, minute job, old file kept in `data/fleet-pair/`,
broker restarted once); a hand-made file is left alone.

**What this means today:** the loop was ended by hand on 24.11. 21:37
(the backlog discarded). It will come back after the next long outage
until both ends have the cache — reference 0.1.377 on oaapx01 **and**
oaap-demo (each update restarts its broker once).

### 18.5 Decisions (Jörg, 2026-11-25)

Each with prepared answers; **(a) was recommended and built — Jörg chose
(a) for all five on 2026-11-25.**

**D-A4.1 — The bridge watchdog.**
(a) The hub restarts its own broker when a bridge has been down for 10
minutes without a single connect attempt; every 30 minutes, doubling to
6 hours; only bridges configured in `broker-conf.d`.
(b) Only say it in `bridge.down` ("hängt, bitte Broker neu starten"), no
automatic restart.
(c) As (a), and additionally move the fleet to a Mosquitto newer than
2.0.18 once a go-auth image for it exists (an RFC-0070 image step of its
own; 2.0.19 also fixed spurious TLS errors, #3054).

**D-A4.2 — Reminders.**
(a) The four fleet matters (`node.silent`, `bridge.down`, `broker.queue`,
`link.down`) daily while open, like critical ones.
(b) Every matter daily, whatever its category (also `disk.full`,
`instance.down`).
(c) As today: once.

**D-A4.3 — Who judges behind a cut bridge.**
(a) The entry judges the nodes paired through it while their hub has been
away for 10 minutes, mails through its own lists, keeps its matter until
the node is back; the hub defers (`held`).
(b) The entry always judges its own nodes and the hub never does (one
judge per node; a bigger change, and the hub's portal would show the
entry's verdict second-hand).
(c) Nobody: keep *unbekannt*, rely on `bridge.down` and its reminders.

**D-A4.4 — The backlog.**
(a) go-auth cache 60 s on every broker, bridge `keepalive_interval 120`
and `local_cleansession true`, bound unchanged (100000).
(b) As (a) with a cache of 300 s (faster still, a revoked key lives five
minutes).
(c) No cache (every answer fresh): bridge `keepalive_interval 120` and a
smaller bound on the entry (e.g. 10000, about an hour of the fleet) —
older data is dropped and counted.

**D-A4.5 — Order of the rollout (when Jörg gives the word).**
(a) oaapx01 and oaap-demo together (both brokers get the cache; oaap-demo
also the watchdog and the bridge file in the new form, which restarts its
broker once), then the other nodes.
(b) Only oaap-demo first, oaapx01 later — leaves the entry's side of the
loop open until then.
(The backlog of 20.–24.11. is already gone: the parallel session ended
the loop by hand on 24.11. 21:37.)

**Already decided by Jörg (24.11., "wie empfohlen", relayed by the
parallel session) and built (§18.7, §18.8):** the disk forecast on the
node, and the importance of mails.

### 18.7 The disk forecast (`disk.trend`, `disk.soon`)

The weekly reports of 23.11. showed oaap-demo +101.1 GB and oaap-test
+95.4 GB in one week (oaap-test peaked at 96 %: Docker images and build
cache). `disk.full` only fires at a fixed threshold. **The node itself**
now estimates when its data disk will be full — from its own metrics
tiers (RFC-0051: `5m` for a day, `30m` for a week), so it warns also
when the hub is blind (`services/disk_trend.py`, minute job):

- **linear:** the least-squares slope of the last 24 hours;
- **exponential**, only when the growth really accelerates: the mean rate
  of the last 6 h at least that of the last 24 h, the 24-hour rate at
  least 1.5 × the 7-day rate and at least 1 point a day (with at least 3
  days of data). The rate is then taken to grow like e^(kt), k from the
  24 h and 7 d windows (midpoints 72 h apart; at most a doubling a day),
  integrated from the day's rate until the free space is used up;
- the **earlier** credible time counts;
- **noise guards:** below 0.25 percentage points a day is no growth; a
  window needs 6 h of data and 12 points; **hysteresis** — a warning opens
  below 48 h and closes above 60 h, a critical one opens below 12 h and
  closes above 18 h.

Two types, because the category decides reminder and importance:
**`disk.trend`** (health, below 48 h) and **`disk.soon`** (critical, below
12 h, reminded daily, never "report only"). The text names the fill
level, the growth in points and GB a day, the estimate and its kind, and
the usual causes (`docker system df`). RFC-0128 (freeing disk space,
accepted the same day) couples its pressure run to `disk.trend` and
`disk.full` (its stage 3); the type names are kept for it. oaap-demo today (181 GB free, about
14 GB a day) would be about 12 days — no alarm. `disk.full` stays.

**Measured backwards on oaap-test's own week** (tiers `2h` and `30m`,
each moment judged only with the data it had then): the first design took
k from the 6 h and 24 h windows and doubled at most hourly — it said
*full in 27 hours* on 20.11. at 51 % and 0.15 points a day, and changed
state nine times. With the rule above, four changes:

| UTC | Fill | Matters | Estimate |
|---|---|---|---|
| 21.11. 21:30 | 69.2 % | `disk.trend` | exponential, 29 h (6.7 points a day) |
| 22.11. 12:00 | 82.4 % | `disk.trend`, `disk.soon` | exponential, 11.9 h (26 points a day) |
| 23.11. 03:00 | 63.8 % | `disk.trend` | linear, 28 h (after the clean-up) |
| 23.11. 05:00 | 63.8 % | — | linear, 70 h |

The disk actually stood at 94.4 % thirteen hours after the critical one
(23.11. 01:00), before it was cleaned up — the warning came a day ahead,
the critical one half a day.

### 18.8 How important a mail looks

Sparingly, so nobody gets used to it:

| Mail | Symbol before the subject | Headers |
|---|---|---|
| critical begins (or a critical event) | 🔴 | `Importance: high`, `X-Priority: 1` |
| a health matter begins | 🟠 | — |
| reminder | 🔁 | only if critical |
| *Behoben* | ✅ | — |
| operations, security notices, events of health, weekly report, test | none | — |

The symbol stands first, before a list's prefix (`🔴 [MESSUNG] [oaap-demo]
…`), because that is what the eye catches in a full inbox
(`notify.subject_mark`, `marked_subject`, `importance_headers`).

### 18.6 Built and measured

**Built (reference 0.1.377, not pushed):**
`services/disk_trend.py` (new, §18.7), `services/fleet_watch.py` (`kick_due`, `bridge_attempts`,
`bridge_connections`, `entry_node_rows`, `entry_conditions` with `held`,
`entry_held_names`, `view`'s `owner`), `services/notify.py`
(`remind_hours`, `remind: 24` for the four fleet types, `disk.trend`,
`disk.soon`, `subject_mark`, `importance_headers`),
`services/fleet_pair.py` (bridge form A4, `bridge_form`, `bridge_fields`),
`services/broker/mosquitto.conf.template` (cache), `migrate.sh` (restart
once for the cache), `appctl.py` (`fleet_bridge_watchdog`,
`_broker_log_since`, `bridge_files_upgrade`, broker watch reads the paired
nodes' `alive`, `_entry_held_write`, `oaap fleet hub show` shows the
watchdog), portal text. Tests: `test/test_fleet_a4.py` (new),
`test_fleet_affected.py` adjusted.

**Measured on oaap-test (2026-11-24, throwaway containers, image
`iegomez/mosquitto-go-auth:3.0.0-mosquitto_2.0.18`):**

| # | What | Result |
|---|---|---|
| 1 | The stuck bridge reproduced? Three throwaway hubs (as today with `persistent_client_expiration 1h`; the same with `local_cleansession true`; without expiry) bridging to one entry that is **paused** for 70 minutes (TCP accepted, nothing answers) | **not reproduced:** all three came back by themselves within minutes after the pause (38–41 connect attempts each, never *Expiring*), and all three delivered a probe afterwards. The trigger of 20.11. is more than silence — likely the address change leaving a half-open connection. The watchdog does not need to know the trigger; `local_cleansession true` works (hub B) but its preventive value is **not proven** |
| 2 | Backlog through a **plain** Mosquitto (no go-auth) | 10000 queued: bridge up after 0.27 s, all in 3.3 s; 100000: all in 5.3 s, entry CPU peak 60 %. *(`mosquitto_pub -l` delivers only ~34000 of 100000 in one run — a measuring trap, fed in parts of 10000.)* |
| 3a | Backlog through oaap-test's **real** broker (go-auth asking identity, TLS 8883), 10000 queued, bridge `keepalive_interval 30` | publishing 10000 took 63 s; after reconnecting **nothing arrives**: *New bridge connected … Bad socket read/write: A TLS error occurred* (TLS), *Broken pipe* (plain port), again every ~50 s — the loop of oaapx01 |
| 3b | the same, `keepalive_interval 120` | all 10014 after 34 s; meanwhile broker 27 % CPU, **identity 87 %** — the questions |
| 3c | the same with **go-auth's cache** (60 s in the build; 300 s in the measurement), TLS, keepalive 30 | publishing 10000 in 1.3 s; 10000 queued arrive in < 3 s; **100000 in 11 s**, one connection |
| 3d | `auth_opt_cache` lines in a file of `broker-conf.d` | *Error: An auth_opt_ option exists in the config file without an auth_plugin* — the broker does not start (oaap-test's broker was down about 4 minutes; the lines belong in the template) |
| 4 | **Watchdog, live** on oaap-test as hub (profile `fleet-hub`), a hand-made bridge `a4e` to a throwaway entry | **found:** the first run restarted the broker for `sim-entry`, a simulation's retained `0` of 14.11. with no bridge configured — fixed: only bridges with a `connection entry-<e>` in `broker-conf.d`, for the watchdog and for `bridge.down`. Entry stopped: 12.5 minutes down, 7 connect attempts, **no restart** (correct). Bridge set to `start_type manual` (no attempt any more): *(see M4 below)* |
| 5 | **The entry judges, live**: oaap-test as entry, `blnode` paired through it (pair file), hub `blhub` (a throwaway hub with a real operator key) killed at 22:12:25 | `hub.unreachable/blhub` at 22:23:20; the broker had restarted at 22:13:15, so the catch-up time held the node *unknown* until 22:30:15; **`node.silent/blnode` at 22:30:21** with the entry's text, `held: ["blnode"]` in the broker document. Hub back at 22:32: `hub.unreachable` closed, `node.silent` **stayed** with the entry. A fresh `alive` at 22:34:35: `node.silent` closed at 22:35:21. |
| 6 | **Reminder, live**: `last_sent` of `bridge.down/a4e` set 25 h back | the next minute: `bridge.down remind` |
| 7 | **Disk forecast** against oaap-test's real tiers | today: shrinking (−3.2 points a day), no forecast; backwards over the week see §18.7 |

All routed to a test list `Flottentest`, delivery *only in the weekly
report* — no mail left oaap-test during the measurement.

Tests: `test_fleet_a4.py` (new, 90+ checks incl. appctl with a fake
docker and a fake SMTP: the real `EmailMessage` carries `Importance` and
`X-Priority` only when critical), `test_notify.py` and
`test_fleet_affected.py` adjusted; Linux runner (`test/runner/run.sh`, on
oaap-test without Docker Desktop) 14 files green.

## Decision record (2026-11-12)

Jörg, in chat: "wie empfohlen, rollout später". All eleven decisions of
§11 follow the recommendation:

- **D1** one hub, nodes pair once, providers only through the hub;
- **D2** root `oaap-node`, classes as the first level;
- **D3** status as class `status`, the hub stops polling;
- **D4** one-time code, 15 minutes, HMAC with a secret per entry; entries
  paired with the same steps;
- **D5** default classes `alive`, `metrics`, `status`, `events`;
  `security`, `hw`, `backup` reserved;
- **D6** bridge opened by the hub, the entry keeps 24 hours;
- **D7** liveness by expectation, alert after 5 minutes, each entry
  watches its hub;
- **D8** profiles expanded into per-node grants; provider keys whose
  grants the hub's platform may change (amendment to RFC-0054);
- **D9** providers receive into a tenant on the hub or by read key, never
  a role on a node;
- **D10** platform service `fleet` on profile `fleet-hub`, the app is the
  face;
- **D11** oaap-demo gets `store` and becomes the hub, oaapx01 gets
  `broker` and becomes the first entry.

"Rollout später": stages are built and measured on oaap-test; changes on
oaap-demo and oaapx01 (profiles, bridge, senders) and the fleet roll-out
of reference 0.1.265 wait for Jörg's word.

**Amendment A1 (proposed 2026-11-12 after F1; accepted by Jörg the same
day: "A1 bestätigt"):** values
from an entry arrive on the hub under `oaap-via/<entry>/<n>/…` (bridge
remapping), and no key may write `oaap-via/#` — the origin is in the
topic, because the hub's broker does not check bridged messages (§5.4,
§14). The alternative would be to trust the entry for every node name,
which lets one entry speak for nodes of another or for the hub.

## Deutsche Zusammenfassung

**Worum es geht.** Die Bausteine für die Flottenüberwachung liegen fast
alle schon da und sind gemessen: Jeder Knoten misst, speichert und reiht
seine Messwerte in eine Warteschlange (RFC-0051); der Sender schickt sie
per MQTT an einen Broker und löscht nur, was der Broker bestätigt hat
(RFC-0052); der Broker bindet Knotenschlüssel an einen Knotennamen
(RFC-0054). **Es fehlt die Mitte**: Niemand empfängt, niemand wacht,
nichts ist eingerichtet — und das Einrichten von FleetView verlangt
abgetippte Schlüssel in Umgebungsvariablen.

**Der Vorschlag in sechs Sätzen.**
1. **Eine Zentrale:** Jeder Knoten koppelt sich *einmal* mit oaap-demo
   (Mandant `oaap-ops`). Externe Knoten senden an einen **Eingang**
   (oaapx01); oaap-demo baut die Brücke dorthin *von innen nach außen* auf,
   das Heimnetz öffnet keinen Port.
2. **Koppeln per Code im Portal:** Die Zentrale zeigt einen Einmal-Code
   (15 Minuten), das Portal des Knotens nimmt ihn, zeigt *was* den Knoten
   verlässt, und fragt nach Bestätigung. Schlüssel tauschen die Plattformen
   untereinander, niemand sieht sie.
3. **Der Knoten entscheidet, was er hergibt; die Zentrale entscheidet, wer
   es sieht.** Keiner kann die Entscheidung des anderen erweitern.
4. **Lebenszeichen als Erwartung:** Meldet sich ein Knoten 5 Minuten nicht,
   alarmiert die Zentrale über den Verteiler (RFC-0080). Zentrale und
   Eingang bewachen sich gegenseitig — fällt oaap-demo aus, mailt oaapx01.
5. **Dienstleister bekommen Datenprofile, nie Zugriff auf Knoten:** Ein
   Profil ist eine Auswahl von Datenklassen und Knoten (z. B. per Tag); der
   Broker setzt es durch. Ein Dienstleister bekommt einen eigenen Mandanten
   auf oaap-demo mit eigenem Zwilling — oder einen Leseschlüssel für seine
   eigenen Werkzeuge (das ist auch der Weg für externe Dashboards).
6. **Jeder Knoten bekommt einen Zwilling** in `oaap-ops`; die Topics legen
   die Objekte an, der Zwilling hält die Beziehungen, daraus wird die
   Infrastruktur-Grafik gezeichnet.

**Ein Befund, der meinen Chat-Vorschlag korrigiert:** Der Sender hält keine
Verbindung, er verbindet sich jede Minute neu und trennt wieder, ohne
„Last Will". Ein Last Will kann einen toten Knoten also nicht von einem
fertigen Lauf unterscheiden. Darum: Lebenszeichen als Erwartung („alle 60 s
ein `alive`"), nicht über MQTT-Mechanik.

**Datenklassen** unter `oaap-node/<knoten>/`: `alive`, `metrics` (gibt es
schon), `status` (das bisherige `/fleet/status`-Dokument, jetzt per Broker —
die Zentrale muss die Knoten nicht mehr abfragen), `events` (die Meldungen
des Knotens; **kann personenbezogen sein**), reserviert `security`, `hw`,
`backup`. Ein Profil ist schlicht eine Liste solcher Klassen.

**Ausfallsicherheit:** drei Puffer hintereinander — Knoten (7 Tage),
Eingang (24 Stunden, eingestellt als Nachrichtenzahl), Empfangsdienst
der Zentrale (dauerhafte Sitzung).
Jeder Verlust wird dort gezählt, wo er passiert. Eine Brücke ist ein
Broker, der sich bei einem anderen Broker als Client anmeldet und
ausgewählte Topics weiterreicht — vergleichbar mit einer qRFC-Queue
zwischen zwei SAP-Systemen.

**Wo die Logik läuft:** Empfang, Wache, Alarme und Belieferung der
Dienstleister brauchen Plattformrechte und laufen darum als
Plattformdienst `fleet` auf einem neuen Knotenprofil `fleet-hub`. FleetView
wird das Gesicht davon: liest nur den Zwilling, keine Schlüssel, keine
Umgebungsvariablen.

**Drei offene Fakten, am 12.11. auf oaap-test gemessen (§14):**

- **F1:** Der Broker der Zentrale prüft Werte, die über die Brücke
  ankommen, **überhaupt nicht**. Ohne Gegenmaßnahme könnte ein Eingang
  also im Namen jedes Knotens sprechen, und kein Empfänger sähe den
  Unterschied. Daraus folgt **Nachtrag A1 (am 12.11. von Jörg bestätigt):** Die Brücke
  schreibt alles vom Eingang X auf der Zentrale unter
  `oaap-via/X/<knoten>/…` um, und diesen Zweig darf kein Schlüssel
  beschreiben. Die Herkunft steht dann im Topic.
- **F2:** Der Eingang hält von Haus aus nur **1 000 Nachrichten**. Darüber
  hinaus werden die neuesten verworfen, mit einer einzigen Protokollzeile.
  Mit höherer Grenze kamen alle 1 505 an, auch über einen Neustart des
  Eingangs hinweg. „24 Stunden“ wird darum als Anzahl eingestellt. Der
  Zähler `$SYS/broker/publish/messages/dropped` zählt die Verluste genau.
- **F3:** Ein Statusdokument von oaapx01 hat etwa 11 kB, gepackt etwa
  2 kB. Das ist unkritisch.

**Elf Entscheidungen (§11), am 12.11. von Jörg alle wie empfohlen angenommen** ("wie empfohlen, rollout später"); die wichtigsten: eine
Zentrale statt direkter Dienstleister-Kopplung (D1), Status per Broker
statt Abfrage (D3), Koppeln per signiertem Einmal-Code (D4), Lebenszeichen
als Erwartung (D7), Profilschlüssel mit änderbaren Rechten als Nachtrag zu
RFC-0054 (D8), Plattformdienst statt Logik in der App (D10), oaap-demo
bekommt `store`, oaapx01 bekommt `broker` (D11).

**Stufen:** (1) die Kette von Hand mit dem, was es gibt, gemessen inkl.
Brückenausfall und Neustart; (2) neue Klassen und Wache mit Alarmen;
(3) Koppeln im Portal; (4) Zwillinge und neues FleetView mit Grafik;
(5) Statistik auf Basis von RFC-0086; (6) Dienstleister und Profile.

**Schon erledigt (12.11.):** Mandant `oaap-ops` auf oaap-demo angelegt
(leer). Dabei gefunden: `oaap tenant create` übergeht `--dry-run`
stillschweigend und legt wirklich an — Fehler im CLI, wird behoben.

**Stufe 2 (12.11. spät, Referenz 0.1.271, auf oaap-test gemessen, nicht
ausgerollt, §15).** Jeder Knoten schickt jetzt jede Minute ein
Lebenszeichen, sein Statusdokument bei Änderung (spätestens stündlich)
und seine Meldungen. Auf der Zentrale (neues Profil `fleet-hub`) liest
der Dienst `fleet` alles mit; der Minutenjob entscheidet und mailt:
Knoten schweigt (5 Minuten), Brücke getrennt (5 Minuten, eine Mail mit
den Knoten dahinter statt einer je Knoten), Warteschlange halb voll,
Messwerte verloren, und auf dem Eingang „Zentrale nicht erreichbar“ (10
Minuten). Die „Behoben“-Mail nennt die Dauer. Gelesen wird mit einem
neuen Plattform-Benutzer `oaap.watch`, der nur liest — ein
Bedienschlüssel liefe nach einem Jahr ab, und `$SYS` darf kein Schlüssel
lesen. Gemessen mit simulierten Knoten, Eingang und Zentrale: alles kam
wie geplant; gefunden wurde ein Fehlalarm bei der Rückkehr einer Brücke
(behoben, nachgemessen). Offen bis zum Rollout: ein echter Knoten aus,
die echte Brücke getrennt, oaap-demo aus → Mail von oaapx01.

**Rollout Stufe 2 (12./13.11., auf Jörgs Wort).** Alle fünf Knoten auf
0.1.271. oaap-demo trägt `fleet-hub` und sieht alle fünf Knoten, oaapx01
über die Brücke. Die Brücke nutzt einen neuen Schlüssel (547ad644), der
alte ist widerrufen; oaapx01 sieht nun selbst, ob die Zentrale verbunden
ist. Liste „Flotte“ mit Jörgs Adresse auf beiden Knoten. Gemessen am
echten Knoten: oaap-test 7 Minuten stumm → nach 5½ Minuten „schweigt“,
danach „behoben“. **Aber: oaap-demo hat kein Postfach** — die Zentrale
urteilt richtig, kann aber nicht mailen. Nebenbei zwei verwaiste
Sitzungen alter Messabonnenten entfernt (sie erzeugten 16 Fehler pro
Minute). Offen: Postfach für oaap-demo, die echte Brücke trennen,
oaap-demo stoppen → Mail von oaapx01.

**13.11. morgens (auf Jörgs Wort).** oaap-demo mailt jetzt aus eigenem
Postfach. Die echte Brücke war 7 Minuten getrennt: eine Mail „Brücke
getrennt“ nach gut 6 Minuten, „Behoben“ nach der Rückkehr, oaapx01 dahinter
nicht als „schweigt“ gemeldet, kein Lebenszeichen verloren. oaap-demo war
13 Minuten aus: **oaapx01 hat nach 10 Minuten „Zentrale nicht erreichbar“
gemailt** und nach dem Wiederanlauf „Behoben“ — die Wache von außen
funktioniert. Gefunden: Beim Wiederanlauf startet der Broker vor identity,
und 8 Lebenszeichen von oaapx01 erreichten den Flottendienst nicht. Behoben
in 0.1.272 (Broker wartet auf identity), dazu der Sitzungsablauf nach 7
Tagen (am Wegwerf-Broker mit 1 Stunde gemessen: nach 3601 s verworfen).
0.1.272 ist auf oaap-test erprobt, nicht gepusht.

**Nachtrag 13.11. (0.1.273, lokal).** Im Protokoll nach dem Stopp gefunden:
Vier Minuten nach der Rückkehr von oaap-demo meldete die Zentrale drei
Knoten kurz als „schweigt“ (je Öffnen und „Behoben“). Die Sender warten
nach Fehlschlägen immer länger, bis zu 15 Minuten; die Zentrale gab nur 2.
Jetzt bekommen Knoten nach einer Rückkehr der Zentrale 17 Minuten zum
Aufholen. Dazu ein zweiter Fehler: Eine offene Meldung wurde mit „Behoben“
geschlossen, sobald der Knoten nur „unbekannt“ war (etwa hinter einer
getrennten Brücke) — jetzt bleibt sie offen. Flotte vorher auf 0.1.272,
alle fünf, ohne Mail.

**Nachgemessen (13.11., Flotte 0.1.273):** oaap-demo noch einmal 13 Minuten
aus. Die drei direkten Knoten kamen wieder 3 bis 5 Minuten nach der
Zentrale zurück und standen so lange auf „unbekannt, Sender holt auf“ —
**kein Fehlalarm, keine Mail der Zentrale.** oaapx01 meldete „Zentrale
nicht erreichbar“ und „Behoben“ wie geplant.

**Nachtrag A2 (14.11.2026, auf Jörgs Wort wie empfohlen).** Der Zwilling je
Knoten ist entlang der Teilmodelle der Verwaltungsschale geschnitten:
Software, Platzierung, Pflege, Kerndienste, „braucht einen Menschen“,
Namen, Lebenszeichen; dazu `owner.contact` und `owner.nameplate`, die nur
Menschen pflegen. Jede Gruppe trägt eine semantische ID: wo eine
IDTA-Vorlage passt, deren ID, sonst unsere eigene in der Kurzform
`oaap-aas:…`, die erst bei der Ausgabe mit `objid.info` ausgeschrieben wird
(die Domain bleibt änderbar). Statt einer Gruppe „letzte Werte“ gibt es
Zeitreihen am Knoten. `oaap fleet hub twin` richtet das auf der Zentrale
ein; der Flottendienst schreibt alle 30 Sekunden über dieselben
Schreibregeln wie die Schnittstelle. Gemessen auf oaap-test gegen eine
echte Datenbank, 43/43, und live auf oaap-test mit einem simulierten
Knoten: Objekte, Beziehungen, Zeitreihen, eine entfernte Instanz, ein
Knoten, der schweigt. Befunde: Rolle einer fremden Zentrale (behoben);
`add-profile` startet den Dienst mit einem alten Abbild (Vorschlag:
beim Hinzufügen bauen); die Test-Zentrale hat vier Fehlalarme an den
echten Verteiler geschickt, weil diesmal kein Testverteiler eingerichtet
war. Die Woche mit fünf echten Knoten steht noch aus.

**Nachtrag A3 (15.11.2026, Jörg: „Ja, bauen“) — Kopplung per Datei aus dem
Portal (§17).** Gebaut in Referenz 0.1.290, auf oaap-test gemessen, nicht
ausgerollt.
- **Ablauf:** Die Kopplungsdatei (`.oaap-pair`, zugleich Text zum
  Einfügen) geht an den, der anruft. Die Zentrale erzeugt unter *Flotte →
  Zentrale: Knoten koppeln* eine Datei; am Knoten wird sie unter *Flotte →
  Kopplungsdatei einspielen* hochgeladen. Eine Prüfseite zeigt Zentrale,
  Weg und Namen sowie Häkchen für das, was den Knoten verlässt. Mit
  „Koppeln“ holt sich der Knoten seinen Schlüssel selbst beim Eingang. Den
  Eingang selbst koppelt man einmal andersherum: Der Eingang erzeugt ein
  Angebot, die Zentrale lädt es hoch, ruft den Eingang an, holt ihren
  Brückenschlüssel und schreibt ihre Brücke.
- **Sicherheit:** Jede Datei gilt 15 Minuten und genau einmal. Ein Anruf
  prüft den Fingerabdruck des Zertifikats aus der Datei.
- **Abweichungen von §4:** Das Entfernen an der Zentrale geht per HTTPS
  mit Unterschrift statt über einen Steuer-Topic. Das Lebenszeichen ist
  Pflicht. Ein entfernter Knoten heißt „entfernt“ und löst keine
  Verstummt-Mail aus.
- **Gemessen:** direkt und über einen Eingang. Abgelehnt wurden ein
  doppelt benutzter, ein gefälschter und ein abgelaufener Code, ein
  doppeltes Angebot und ein Widerruf ohne Unterschrift. Ein entfernter
  Knoten wird vom Broker abgewiesen; ein Knoten, der sich selbst
  entkoppelt, verliert seinen Schlüssel. Der Klicktest der Seite lief
  durch.
- **Zwei Fehler durch die Messung gefunden und behoben:** Hinter einem
  Edge muss der Anruf über den Edge gehen. Die Schlüsselprüfung beim
  Selbst-Entkoppeln stürzte außerhalb einer Anfrage ab.
- **Ausrollen:** Erster echter Fall wäre oaapx01 als Eingang für oaap-demo
  (dabei wird die von Hand geschriebene Brücke ersetzt), danach oaapx02 per
  Datei.

**FleetView 1.0 gebaut (15.11.2026, Referenz 0.1.293, §10.1).** Jörg:
„Wir machen gleich richtig vor und bauen 2“. FleetView liest die Flotte
jetzt aus dem Zwilling der Zentrale statt jeden Knoten einzeln mit eigenem
Schlüssel zu fragen.
- **Neu im Zwilling:** Apps können alle Objekte eines gebundenen Typs
  auflisten (`GET /twin/objects?type=`, oaap.data.twin 0.7).
- **FleetView 1.0.0** bindet `FleetNode` und `FleetInstance`. Jeder
  gekoppelte Knoten erscheint von selbst, unter seinem Alias (der feste
  Name klein daneben). Das Lebenszeichen der Zentrale geht vor der
  Selbstauskunft. Keine Knotenliste, keine Schlüssel mehr.
- **Installiert wird neu in `oaap-ops`** auf der Zentrale, nicht als
  Update der alten Instanz. In einem anderen Mandanten bleibt die Liste
  leer; ein Kundenmandant sieht die Flotte also nie.
- **Gemessen auf oaap-test** mit echten Knotenobjekten, über den echten
  Gateway-Weg. Gegenproben: ohne Typ, fremder Typ, falscher Schlüssel,
  anderer Mandant. Ein Befund (unübersetzte Hinweisarten) wurde behoben.

## Deutsche Zusammenfassung — Nachtrag A4 (24.11.2026, Ausfall von oaapx02)

**Was geschah.** Am 20.11. um 08:32 UTC hängte sich die Brücke der Zentrale
oaap-demo zu oaapx01 auf, kurz nachdem die öffentliche IP des Hausnetzes
gewechselt hatte. Mosquitto 2.0.18 versuchte danach nie wieder, sich zu
verbinden; das ist ein bekannter Fehler (#3049). `bridge.down` wurde einmal
gemailt und dann vier Tage nicht mehr. oaapx01 und oaapx02 standen an der
Zentrale nur auf „unbekannt“. Am 24.11. um 05:32 UTC verstummte oaapx02.
oaapx01 sah das in seinem eigenen Broker, sagte aber nichts. Nach dem
Neustart des Brokers auf oaap-demo am Abend kam die Brücke nicht durch:
Der Rückstau auf oaapx01 erzeugte eine Schleife.

**Die vier Lücken und was gebaut ist (Referenz 0.1.377, nicht gepusht):**

1. **Wachhund.** Ist eine Brücke der Zentrale zehn Minuten getrennt und
   steht in dieser Zeit kein einziger Verbindungsversuch im Broker-Log,
   startet der Minutenjob den Broker der Zentrale neu. Das geschieht
   höchstens alle 30 Minuten, mit doppeltem Abstand bis sechs Stunden, und
   nur für Brücken, die wirklich konfiguriert sind. Eine Brücke, die es
   weiter versucht und scheitert, fasst er nicht an, denn dort hilft ein
   Neustart nicht.
2. **Erinnerung.** Die vier Flottenlagen (Knoten schweigt, Brücke getrennt,
   Warteschlange, Verbindung getrennt) kommen jetzt täglich wieder, solange
   sie bestehen, genau wie kritische Lagen.
3. **Urteil am Eingang.** Der Eingang liest die Lebenszeichen der Knoten,
   die über ihn gekoppelt sind. Fehlt deren Zentrale seit zehn Minuten und
   verstummt ein Knoten, meldet der Eingang `node.silent` über seine
   eigenen Verteiler. oaapx01 hätte am 24.11. gegen 05:38 gemailt. Die
   Lage bleibt beim Eingang, bis der Knoten zurück ist. Die Zentrale
   überlässt ihm den Knoten, damit nur eine Mail kommt.
4. **Rückstau.** Gemessen: Nicht die Größe der Warteschlange ist das
   Problem. Ein nackter Mosquitto liefert 100000 Nachrichten in 5 Sekunden.
   Der Fehler liegt darin, dass go-auth für jede Nachricht, die der Broker
   verschickt, identity fragt, auch für jede wartende beim Wiederverbinden
   und noch bevor die Brücke ihre Bestätigung (CONNACK) bekommt. Bei 10000
   wartenden dauert das 30 Sekunden. Die Brücke wartet aber nur 45
   Sekunden, gibt dann auf und kommt von vorn; bei 100000 kommt sie nie
   durch. Abhilfe: go-auth merkt sich die Antworten 60 Sekunden lang. Dann
   sind 100000 Nachrichten in 11 Sekunden durch. Dazu bekommt die Brücke
   mehr Geduld (`keepalive_interval 120`) und keine eigene gespeicherte
   Sitzung mehr in der Zentrale (`local_cleansession true`). Die Grenze
   von 100000 bleibt.

Die parallele Sitzung fand am selben Abend auf oaap-demo dasselbe von der
anderen Seite: Der Broker der Zentrale lief mit 99,9 % CPU (go-auth ohne
Zwischenspeicher), ein Keepalive von 300 Sekunden half nicht, und die
Warteschlange auf oaapx01 war voll (Mosquitto verwirft dann die
**neuesten** Nachrichten). Gelöst hat sie es einmalig von Hand
(`cleansession true`, Rückstau verworfen); seit 21:37 UTC steht die
Brücke. Damit es nicht wiederkommt, brauchen **beide** Seiten den
Zwischenspeicher, also 0.1.377 auf oaapx01 und oaap-demo.

5. **Platten-Vorhersage** (von Jörg entschieden, gebaut). Der Knoten
   schätzt aus seinen eigenen Messwerten, wann die Datenplatte voll ist:
   linear über 24 Stunden und exponentiell nur dann, wenn der Zuwachs
   wirklich schneller wird: Der letzte Tag wächst mindestens 1,5-mal so
   schnell wie die Woche und mindestens einen Punkt am Tag, und die
   letzten 6 Stunden bestätigen das. Es zählt der frühere Zeitpunkt.
   Rückblickend über die Woche von oaap-test gerechnet: Warnung am 21.11.
   bei 69 %, kritisch am 22.11. bei 82 %, 13 Stunden später stand die
   Platte auf 94 %. Der erste Entwurf hatte noch Fehlalarme bei winzigem
   Zuwachs und wurde deshalb vorsichtiger gemacht. Unter 48 Stunden kommt `disk.trend` (Warnung), unter
   12 Stunden `disk.soon` (kritisch, täglich erinnert). Ein Rauschschutz
   (mindestens 0,25 Punkte am Tag, genug Daten) und eine Hysterese (zu
   erst über 60 bzw. 18 Stunden) verhindern Fehlalarme. `disk.full` mit
   fester Schwelle bleibt.
6. **Wichtigkeit von Mails** (entschieden, gebaut). Im Betreff steht vorn
   🔴 kritisch, 🟠 Warnung (Gesundheitslage beginnt), 🔁 Erinnerung oder
   ✅ Behoben. Alles andere bleibt ohne Symbol. Nur kritische Mails tragen
   `Importance: high` und `X-Priority: 1`.

**Rollout nur auf Jörgs Wort** (D-A4.5).

**Entscheidungen (§18.5), am 25.11. von Jörg alle mit (a) getroffen**,
so wie gebaut:
- D-A4.1 Wachhund startet den Broker selbst neu (a), nur melden (b), (a)
  plus neuere Mosquitto-Version (c);
- D-A4.2 Erinnerung täglich für die Flottenlagen (a), für alle Lagen (b),
  keine (c);
- D-A4.3 der Eingang urteilt, solange die Zentrale fehlt (a), immer (b),
  nie (c);
- D-A4.4 Zwischenspeicher 60 s (a), 300 s (b), keiner und dafür kleinere
  Warteschlange (c);
- D-A4.5 Reihenfolge: oaapx01 und oaap-demo zusammen, dann der Rest (a),
  oder erst nur oaap-demo (b).

**Offene Frage:** oaapx01 hätte seit dem 20.11. `hub.unreachable`
(kritisch, täglich) mailen müssen. Ob es das tat, zeigt
`data/notify/state.json` auf oaapx01. Das lässt sich nur mit Jörgs Wort
lesen.

## 19. Amendment A5 — an entry speaks for its own nodes only (CS 1332, 2026-12-24, reference 0.1.559)

An entry's bridge forwards whatever its broker holds. That a node really
sits behind that entry was the topic's claim, and the hub took the newest
one. Three rules close this:

- **One way per node.** The hub keeps, in its pairing file, through which
  entry each node speaks (`hub.ways`), and hands it to the fleet service as
  `data/fleet/ways.json`. Messages (alive, status, broker, metrics, events,
  command answers) under a name on another way are not taken; they are
  counted in `state.json` `foreign` and shown on the page and in
  `oaap fleet hub show`. A name not known yet keeps the first way it is seen
  on. A hub from before this record starts with the newest way of each node.
- **Moving a node** needs the hub's operator: a pairing code through the new
  entry lets both ways count until the node speaks on the new one (at most
  an hour after the code expired), then only that one. For a node moved by
  hand: `oaap fleet pair way <node> [--via <entry>]`.
- **Names** of nodes and entries in topics MUST match
  `[a-z0-9][a-z0-9-]{1,39}`; others are not placed.

At the entry:

- **„As replacement“ (§4.2) covers the hub's own nodes.** A code with
  `replace` is refused when an active key of that node was not issued by a
  pairing of this hub (another hub's, or made by hand); the entry's operator
  revokes it first. A hub that is itself the entry may replace any.
- **A known hub is not taken over by an offer.** An entry offer names no
  hub, so the entry refuses it for a hub it already knows, and for its own
  name. To couple a hub anew: `oaap fleet pair offer <hub> --replace`, or
  „Ersatz für“ on the page; the hub's former operator key is revoked.

**Deutsche Zusammenfassung.** Die Zentrale merkt sich je Knoten, über welchen
Eingang er spricht, und übernimmt unter diesem Namen nichts, was auf einem
anderen Weg kommt. Bestehende Flotten laufen ohne Zutun weiter. Zieht ein Knoten
um, genügt ein neuer Kopplungscode über den neuen Eingang; bei Umzug von Hand
`oaap fleet pair way`. Am Eingang ersetzt eine Zentrale nur noch eigene Knoten,
und eine vorhandene Zentrale lässt sich nur mit einem Angebot neu koppeln, das
genau für sie erzeugt wurde.

## 20. Amendment A6 — an entry sends a hub away, and the door stays small (CS 1347, 2026-12-25, reference 0.1.565)

- **Removing a hub at the entry.** `oaap fleet pair remove-hub <hub>`, or
  „Entfernen“ beside the hub on the page. The entry MUST drop the pairing
  secret, revoke the hub's operator key and every node key its pairings
  issued, and withdraw an open renewal offer. Revoking the operator key alone
  is not enough: the hub could still sign node codes. The nodes must be paired
  anew. The entry's broker watch does not report a removed hub as unreachable.
- **The door `/fleet/pair/*`.** A node that is no entry refuses at once. A call
  that is bound to fail (unknown hub, expired code, no open offer) is refused
  without the host. One call at a time waits for the host, over all of the
  portal's workers; another gets 503. Every call that does not end well counts
  against the caller's address, also a busy host's 503 and a 504. A body
  without a length is refused with 411.
- **Leaving a hub ends its commands**, see RFC-0089 §14.

**Deutsche Zusammenfassung.** Der Eingang kann eine Zentrale jetzt ganz
entfernen: Ihr Schlüssel, ihr Recht auf neue Codes und die Schlüssel der von ihr
gekoppelten Knoten enden zusammen. Die Kopplungsadresse lehnt sofort ab, was
sicher scheitert, und lässt nur einen Anruf zur Zeit auf den Knoten warten. So
bleibt das Portal auch bei vielen Anrufen erreichbar.
