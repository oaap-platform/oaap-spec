# RFC-0089: Commands to a Node over the Fleet Path — Signed, Named Verbs the Node Accepts, Answers on the Way Back

- **Status:** **Accepted (2026-11-16, D1–D6 as recommended — Jörg: „Weiter
  wie empfohlen“).** **Stage 1 built 2026-12-05** (reference 0.1.431,
  `oaap.events.broker` 0.7), §7. **Stage 2 built 2026-12-05** (reference
  0.1.435), §8. **Stage 3 built 2026-12-05** (reference 0.1.436), §9.
  **Stage 4 built 2026-12-05** (reference 0.1.437, fix 0.1.438; D7–D10 as recommended —
  Jörg: „Weiter wie empfohlen“), §10. All stages built.
  **Gaps closed 2026-12-20** (reference 0.1.527; Jörg chose L1–L5, L7,
  L9), §11 — built and tested without a broker, not yet measured.
  **L6 built 2026-12-20** (reference 0.1.528, Jörg: „Bau L6“), §11.5.
  **L8 built 2026-12-20** (reference 0.1.531, Jörg: „Ok“ to the order
  L8 next), §12 — measured on oaap-demo 2026-12-20.
  **Chat without a key 2026-12-20** (reference 0.1.533, fix 0.1.534), §12.1 —
  measured on oaap-demo up to the gateway's catalogue; the call by a person
  in a chat not measured (no hub tenant with an AI gateway of its own).
  **Closed 2026-12-20** (Jörg: „RFC-0089 so abschließen“). Open by choice:
  the chat call (measure it when a hub tenant gets a chat with a model).
  401 instead of 303 without a key on `/api/v1/tenant` built afterwards
  (§12.2, reference 0.1.536).
- **Date:** 2026-11-16
- **Authors:** Jörg (the need: reboot, backup, later a service portal for
  tenant owners, "on the same event-broker path the health data comes to
  us"), Claude (facts read in the reference code, design)
- **Depends on:** RFC-0085 (pairing, hub, entry, bridge, the reserved control
  tree), RFC-0052 (the node's sender and outbox), RFC-0054 (broker keys and
  ACL), RFC-0069 (reboot plan, protection, urgency), RFC-0081 (backup classes
  and tenant backup), RFC-0080 (notifications), RFC-0088 (tenant universe on
  the hub), RFC-0022 (tenant as boundary)

## Summary

The fleet path carries health data **from** every node **to** the hub. Jörg
asked whether the same path can carry commands the other way — reboot,
backup — and later let a tenant owner trigger such things for their own
tenant from a service portal.

It can, and RFC-0085 already reserved the place: the bridge carries exactly
one tree outward, `oaap-fleet/control/<entry>/#`, and nothing uses it yet.
This RFC fills it with **commands**: a closed list of named **verbs** without
free arguments or a shell, each command **signed** by the hub with a secret
only the hub and that node share, **expiring**, **never retained**, and
executed only if the **node itself accepts that verb**. The node answers on
its own branch, the way its health data already travels, and both sides keep
an audit line. A reboot is never executed remotely as such: a command can
only create a reboot **plan** under RFC-0069, so an instance's protection
and the urgency rules hold exactly as they do on the node.

The governing sentence mirrors RFC-0085 §4.4:

> **The hub decides what it asks. The node decides what it does.
> Neither can widen the other's decision.**

## 1. Facts (read in the reference code, 2026-11-16)

1. **The outward tree exists and is empty.** The entry's bridge key holds
   write `oaap-fleet/control/<entry>/#` (RFC-0085 §4.3, "the hub's commands");
   the hub-to-entry bridge maps only this tree outward (§5.3). The one planned
   use, revoking a node, moved to HTTPS (§17, "the branch stays reserved").
   `mqtt_acl.py` names `oaap-fleet` "the hub's commands" for later.
2. **A node key cannot subscribe at all** (`mqtt_acl.py`: "a stolen node key
   reads nothing, not even its own branch"). Receiving needs a new, narrow
   read grant.
3. **The node has no listener.** The sender (`metrics_sender.py`, its own
   minimal MQTT client, no library) connects, publishes the outbox (QoS 1)
   and disconnects on each minute run of `oaap-instance-watch`. A command
   therefore reaches a node at its next run — within about a minute — if it
   waits in a persistent session.
4. **What the verbs would call exists:** a reboot plan by hand
   (`oaap node care reboot at … --reason …`, RFC-0069 2.7.1: announced,
   protection and urgency applied, cancel), a node backup and a tenant backup
   (`oaap backup`, RFC-0081), restart / standby / wake of an instance.
5. **No asymmetric signatures without a new dependency:** the standard
   library has HMAC-SHA256 (already used for pairing codes), not Ed25519.
6. **Pairing already gives hub and node a moment of shared trust** (the
   node code, HMAC with the pairing secret, RFC-0085 §17). A per-node secret
   can be handed over at the same moment.

## 2. Proposal

### 2.1 The way

- The hub publishes a command on
  `oaap-fleet/control/<entry>/cmd/<node>/<command-id>`, **QoS 1, never
  retained** (a retained command would be replayed at every reconnect). For a
  node paired directly with the hub, `<entry>` is the hub itself.
- The bridge carries it to the entry, unchanged (it does today for this tree).
- The node key gains **one** read grant: subscribe
  `oaap-fleet/control/<entry>/cmd/<node>/#` — its own commands, nothing else.
  The sender connects with a **persistent session** (clean session off), so a
  command published while the node was away arrives at its next run.
- **No new port, no listener, no long-lived connection.** Latency is the
  sender's minute.

### 2.2 The command

```json
{"id": "c-20261116-2d1f", "verb": "backup.run", "args": {},
 "scope": "node", "by": "joerg (server_admin, hub oaap-demo)",
 "issued": "2026-11-16T21:04:00Z", "expires": "2026-11-16T21:19:00Z",
 "nonce": "9f2c…", "sig": "hmac-sha256:…"}
```

- `sig` is HMAC-SHA256 over the canonical JSON without `sig`, with the
  **command secret** of this node. The secret is created at pairing (the
  claim answer, RFC-0085 §17.2), stored 0600 on both ends, never sent again.
  The entry carries commands but **cannot forge** one; a hub can only sign
  for nodes it paired.
- The node refuses — and says so (§2.5) — a command whose signature does not
  verify, that has expired (clock tolerance 2 min), whose `id` it has seen
  (journal of the last 7 days), whose verb it does not accept (§2.4), whose
  `args` are not exactly the verb's, or whose `scope` it does not allow.

### 2.3 The verbs — a closed list

| Stage | Verb | Args | What the node does |
|---|---|---|---|
| 1 | `ping` | — | answers with version, uptime, clock |
| 2 | `status.send` | — | sends the status class now instead of at the next change |
| 2 | `backup.run` | — | a node backup now (RFC-0081), result in the answer |
| 2 | `reboot.plan` | `at`, `reason` | a reboot **plan** as by hand (RFC-0069 2.7.1): announced, protection and urgency apply; `at` no sooner than the plan's minimum lead |
| 2 | `reboot.cancel` | `reason` | cancels the stored plan |
| 3 | `backup.tenant` | `tenant` | that tenant's backup now |
| 3 | `instance.restart` / `.standby` / `.wake` | `instance` | the instance verb, within the command's scope |

**Never a verb:** a shell, a script, a file, a configuration value, a secret,
an installation, a platform update. Anything that would need free text is
not a command — it is work for a person on the node. (A remote *update*
would be its own RFC: it changes what runs, not when.)

### 2.4 The node decides

In *Flotte → Kopplung*, beside the classes it offers, the node lists the
verbs it **accepts**. Default: `ping` and `status.send` only. Everything else
is switched on by the node's server_admin, per verb. The hub reads the
accepted list from the status class and shows a verb the node does not accept
as *nicht angenommen*, not as a button that would fail. The hub cannot widen
the list; a refused verb is answered, not silently dropped.

### 2.5 The answer

The node answers on its own branch, through its outbox (RFC-0052, QoS 1):
`oaap-node/<node>/cmd/<command-id>` — it reaches the hub through the bridge
as `oaap-via/<entry>/<node>/cmd/<command-id>` like every other value.

```json
{"id": "c-20261116-2d1f", "state": "done", "at": "…", "text": "backup 2.1 GB, 4 min"}
```

`state` is one of `accepted`, `refused` (with the reason: signature, expired,
seen, verb not accepted, scope), `done`, `failed` (with the reason). The hub
shows each command with its last state; **no answer within the expiry is
shown as "keine Antwort", never as refused** — the lesson of RFC-0019 (no
answer is not a refusal).

### 2.6 The record

- **Hub:** audit line per command (who, verb, node, scope, id), and per
  answer.
- **Node:** audit line per command received, with its verdict; a
  tenant-scoped verb also in that tenant's audit (RFC-0022 spec 1.7).
- **Notifications** (RFC-0080) as the node already sends them: a reboot plan
  made by command is announced exactly like one made by hand, naming the hub
  and the person.

### 2.7 The tenant owner's service portal (stage 4)

The command carries `scope: "tenant:<label>"` for tenant verbs. The node
checks that the instance or backup belongs to that tenant **and** that its
operator allows that verb for that tenant (a per-tenant list beside §2.4).
Who may issue a tenant command on the hub — the tenant owner's identity on
the hub and its link to the tenant object of RFC-0088 — is the open part and
is left to stage 4 (D5). Until then only the hub's server_admin issues
commands.

## 3. Threats, and what stops them

| Threat | Stopped by |
|---|---|
| stolen node key | reads only its own commands, which are signed and expiring; cannot answer for another node (writes only its branch) |
| compromised entry | can drop or delay commands (shown as "keine Antwort"), cannot forge or change one (HMAC) |
| replay | expiry, id journal, never retained |
| compromised hub | can only send verbs the node accepts; no shell; a reboot only as a plan with protection; every command in the node's own audit |
| wrong node | the node's name is in the topic and in the signed body; a body for another node is refused |

## 4. Decisions for Jörg

- **D1 — The broker path.** Commands go over the fleet broker (the reserved
  tree), not as an HTTPS pull from the hub. *Recommended:* yes — the path
  exists end to end, also through the bridge to oaapx01; external nodes
  cannot be reached from the hub anyway, and a pull would need a second
  channel and a second key.
- **D2 — HMAC with a per-node secret** instead of Ed25519. *Recommended:*
  HMAC — standard library, the same mechanism as pairing codes; Ed25519 would
  be the first cryptography dependency of the platform.
- **D3 — Default: only `ping` and `status.send` accepted;** every other verb
  switched on per node. *Recommended:* yes (the node decides, §2.4).
- **D4 — A reboot only as a plan** (RFC-0069), never an immediate reboot by
  command. *Recommended:* yes; "now" stays a decision of a person on the node.
- **D5 — The tenant owner's portal is stage 4,** after a hub-side identity
  for tenant owners (RFC-0088). Until then the hub's server_admin only.
  *Recommended:* yes.
- **D6 — Expiry 15 minutes by default, at most 24 hours.** *Recommended:*
  yes; a command that arrives late is refused and reported, never executed.

## 5. Stages

1. **Transport, `ping`, answer, audit** — the grant, the persistent session,
   signature and journal; measured oaap-demo (hub) → oaap-test (direct) and
   → oaapx01 (through the entry bridge), including a hub restart and a node
   away for an hour with a command waiting.
2. **`status.send`, `backup.run`, `reboot.plan`, `reboot.cancel`** with the
   accepted list in the node portal and the hub's command view (FleetView).
3. **Tenant and instance verbs** with `scope`.
4. **The tenant owner's service portal.**

## 6. Out of scope

Remote software updates (their own RFC), free commands or scripts, file
transfer, commands between nodes (only hub → node), a live connection with
sub-second latency.

## 7. Stage 1 as built (2026-12-05)

Reference 0.1.431: `services/fleet_cmd.py` (the rules), the sender
(`metrics_sender.handle_commands`), `mqtt_acl` (§2.1 grant, principal
`oaap.command`), the fleet service (answers into `state.json`
`commands`), CLI `oaap fleet command …`. Where it differs from §2:

- **The secret is made by the node, not at pairing.** The claim answer
  passes the entry, and the entry must not know it (§3). `oaap fleet
  command enable` on the node makes it (0600, `command.secret` beside the
  sender's configuration) and `oaap fleet command key` prints a key text
  `OAAP-CMD1.…`; a person carries it to the hub (`oaap fleet command add`,
  stdin), as with a pairing file. It also works for nodes paired by hand
  before RFC-0085 stage 3.
- **The node subscribes `oaap-fleet/control/+/cmd/<node>/#`**, any
  entry: it need not know through which entry its hub reaches it. The hub
  takes the entry from where the fleet service last saw the node (`--via`
  overrides).
- **The publisher is a platform principal `oaap.command`**
  (`BROKER_COMMAND_KEY`), not an operator key: an operator key expires
  within a year and would silence commands without a word (the reason
  `oaap.watch` is a principal).
- **An id the node has already judged gets no answer** (logged as
  `ignored`): a QoS-1 redelivery must not overwrite the first answer, and
  a replay learns nothing. The journal is written before the verb runs.
- **The persistent session is only on while commands are enabled**
  (clean start off, session expiry 7 days = the brokers'
  `persistent_client_expiration`). With commands off the sender connects
  as before.
- `alive` carries `commands`: the verbs the node accepts (§2.4); the
  verbs of stage 2 can be accepted already and are answered „noch nicht“.

CLI — node: `oaap fleet command enable | show | accept <verb> | refuse
<verb> | key | disable`; hub: `oaap fleet command add | send <node> <verb>
[--ttl 15m] [--wait 120] [--via <entry>] | list [<node>]`. The hub's list
says `wartet` before expiry and `keine Antwort` after it, never
`abgelehnt` (§2.5).

**Measured 2026-12-05 on oaap-test** with a simulated node `simcmd`
(its own node key, the node's own broker): ping answered with version,
uptime and clock; `status.send` answered „Stufe 2“, `backup.run` „nicht
angenommen“; a foreign or wider subscription refused in the SUBACK; two
commands sent before a broker restart arrived after it, the one with a
1-minute expiry was answered „abgelaufen“; a second run sent no second
answer.

**Measured 2026-12-05 on the real path** (fleet on 0.1.433/0.1.434, hub
oaap-demo): ping to oaap-test (direct) answered in 27 s, to oaapx01
through the entry bridge (`oaap-fleet/control/oaapx01/#` out, the answer
in under `oaap-via/oaapx01/`) in 49 s. **Finding:** the first ping right
after `enable` was lost on both nodes — the persistent session came into
being only with the next send, and a broker keeps QoS-1 messages only for
a session that exists. 0.1.434: `enable` connects once persistently,
subscribes its own filter and acknowledges nothing; re-measured on
oaap-test, a ping sent right after `enable` answered in 30 s. Commands stay
enabled on oaap-test and oaapx01 (ping, status.send).

## 8. Stage 2 as built (2026-12-05)

Reference 0.1.435. All five verbs of §2.3 stages 1–2 run; which ones a
node takes is still its own list (§2.4, default `ping`, `status.send`).

| Verb | What the node does | Answer |
|---|---|---|
| `status.send` | forgets the digest of the last status sent, so the publish of the same run sends it | `done` |
| `backup.run` | `systemctl start --no-block oaap-backup.service` — the nightly unit, its lock, its record | `accepted` at once, then `done`/`failed` from `backup-last.json` |
| `reboot.plan` | a hand-made plan as `oaap node care reboot at` (RFC-0069 2.7.1), urgency `care`, `via: command <id>` | `done` with the time |
| `reboot.cancel` | the stored plan cleared, as by hand | `done` (also: „Kein gespeicherter Plan.“) |

Where it differs from or adds to §2:

- **A result that comes later.** `backup.run` takes minutes; the sender
  runs every minute with a 20-second budget. So the host's action
  returns *later*: the node answers `accepted` with a sentence, keeps the
  command in `command-pending.json` and asks on every run whether the
  backup record has moved past the moment it was started. Then it sends a
  second answer, `done` (size, downtime, duration) or `failed` (the
  backup's own reason); after four hours without a result, `failed`. The
  hub shows the last state per id (§2.5), so `accepted` turns into
  `erledigt`. A backup already running is followed, not started twice;
  the run of last night is never taken for the result.
- **`reboot.plan` never sooner than 24 h** (D4 read strictly): a shorter
  lead, or `now`, is answered `failed` — that is the act of a person on
  the node (`--critical`, `now` stay CLI-only). `at` is
  `YYYY-MM-DD HH:MM` on the node's clock, `reason` is required, at most
  200 characters; the hub (`make`) and the node (`judge`) check the same
  rule, so a signed command with a bad `at` is refused by the node. The
  plan is announced exactly like one by hand (tenant logs, inboxes,
  broker), naming the hub and the person; protections hold it.
- **The host's verbs are handed to the sender** as plain callables
  (`appctl.fleet_cmd_actions`); the sender knows no backup and no reboot.
  A verb accepted but without an action answers `failed`, never silence.
- **CLI:** `oaap fleet command send <node> reboot.plan --at 'YYYY-MM-DD
  HH:MM' --reason "…"`, `… reboot.cancel [--reason "…"]`; `--wait` shows
  `angenommen` and keeps waiting for the final answer.
- **The hub's command view (§5 stage 2) is the card „Kommandos“ on the
  portal page „Flotte“** (server_admin only), not a separate FleetView:
  per node with a key, when it was last seen and the verbs it accepts
  (from `alive.commands`), a button only for those, „Neustart planen“
  with time and reason, the verbs it does not accept named with „only
  the node can switch them on“; the last 30 commands with their state.
  On every node the same card lists its own accepted verbs with a toggle
  (§2.4) and the last commands received. The host writes
  `apps/fleet-command-view.json` every minute (no secret); a click goes
  through the spool (`fleet-command`) and the host judges the role again.
  **Enabling and carrying the key stay at the command line**: the key
  text is the secret and is never on a page. *(Superseded by §11 L4: the
  card can switch on and show the key once.)*

Tested without a broker: `test_fleet_cmd.py` (stage-2 block: status
sent again, `accepted` then `done`, no third answer, the four-hour limit,
a verb without action) and `test_fleet_cmd_stage2.py` (the host's
actions, the card, the view without secrets); mutations of the status
reset, the time limit and the 24-hour rule each turn a check red.

## 9. Stage 3 as built (2026-12-05)

Reference 0.1.436. The four verbs inside one tenant run: `backup.tenant`
(`tenant`), `instance.restart`, `instance.standby`, `instance.wake`
(`instance`). Still only the hub's server_admin sends them (D5); the
node's own list decides which it takes (§2.4).

**Scope.** A command carries `scope: "node"` (any tenant on the node, the
default) or `"tenant:<label>"`. The rule is one function on both ends
(`fleet_cmd.scope_problem`, in `make` and `judge`): a node verb
(`backup.run`, `reboot.*`, `ping`, `status.send`) is never sent in a
tenant's scope — a tenant's command never reboots the node; `backup.tenant`
only for the scope's own tenant. Whether an *instance* belongs to the
tenant only the node knows: the sender asks its host (`actions["scope"]`)
after the signature and before anything runs, and outside the scope the
answer is `refused`. An instance of another tenant and an instance that
does not exist get **the same sentence**, so a tenant's scope learns
nothing about the others — the shape stage 4 gives a tenant owner. The
scope is inside the signed body; widening it breaks the signature.

| Verb | What the node does | Answer |
|---|---|---|
| `backup.tenant` | starts the unit the tenant's own timer starts (`oaap-tenant-backup@<id>`, RFC-0081 stage 2) — same lock, same record; only for a tenant with its own archive (class `node`: „its data is in the node backup, backup.run“) | `accepted`, then `done`/`failed` from the tenant's backup record |
| `instance.*` | the same function as the portal's buttons and `oaap app restart\|standby\|wake`, in a transient unit of its own (`oaap-fleet-command-<id>`, runner `oaap fleet command run <id>`) — a wake waits up to 3 min, the sender has 20 s | `accepted`, then `done`/`failed` from the file the unit writes |

- The job file the unit reads (verb, instance, person) is 0600 beside the
  sender's configuration; the person never stands on a command line.
- The unit acts as `server_admin` in the name of „<person> -- Kommando
  <id>“; the functions file their own line in the tenant's log
  (`instance.restarted`, …), a refused run is filed `denied`.
  `backup.tenant` adds a line `fleet.command` (§2.6); the situation picture
  names it „Kommando der Zentrale“.
- A wake whose app does not answer within its wait is `failed`. A unit
  that ended without writing a result (killed, node rebooted) is reported
  `failed` after a 90-second grace, not after the half hour's limit.
- A deployment in flight refuses an instance verb at once (`failed`).
- **CLI:** `oaap fleet command send <node> backup.tenant --tenant <label>`,
  `… instance.restart|standby|wake --instance <name> [--scope tenant:<label>]`.
  **Card „Kommandos“:** per node a form „Mandant oder Instanz“ (only the
  tenant verbs the node accepts), with „nur innerhalb dieses Mandanten“;
  the list shows target and scope.

Not yet: the operator's per-tenant list of allowed verbs (§2.7) and who
issues a tenant command on the hub — both stage 4.

**Measured 2026-12-05 on the real path:** the hub oaap-demo (still
0.1.434, the commands made with the 0.1.436 rules from a one-off script)
to oaap-test (0.1.436). `instance.restart` of `vuebung-aprobe` in scope
`tenant:vuebung`: `accepted` after 50 s, the unit done in 4 s, `done`
after 105 s; the same in scope `tenant:zzz-probe`: `refused` „Instanz
außerhalb des Geltungsbereichs“ after 70 s, nothing ran; `standby`
`done` after 125 s, `wake` `done` („is running“) after 120 s;
`backup.tenant zzz-probe`: `accepted` after 55 s, `done` „0.21 GB in
18 s“ after 120 s. Each act stands in the tenant's log with „<person> --
Kommando <id>“. The instance is a test-channel one, so no
`instance.down` was opened.

Tested without a broker: `test_fleet_cmd_stage3.py` (rules, the sender's
scope question, the host's check, `backup.tenant`, the unit, card);
mutations of the scope question, the node-verb rule, the grace and the
tenant check each turn a check red.

## 10. Stage 4 as built (2026-12-05)

The open part of §2.7 and D5 — who issues a tenant command on the hub,
and what the node's operator allows per tenant — decided as recommended:

- **D7 — The tenant owner is the hub's own tenant_admin.** No new identity:
  a person with the role tenant_admin of a tenant **on the hub** (the
  hub's login, the hub's tenant object of RFC-0088 as the anchor). The
  hub's server_admin **links** that hub tenant to a tenant label on a node
  (`oaap fleet command link <node> --tenant <label there> --for <tenant
  here>`, or the card „Kommandos“). Links live on the hub
  (`fleet/command-links.json`), one tenant here may hold several.
- **D8 — The node keeps a second list, per tenant.** Beside the accepted
  list of §2.4, the operator opens tenant verbs for one tenant's owner
  (`oaap fleet command accept <verb> --tenant <label>`, or the card).
  Only the four tenant verbs can be opened. A verb must be both accepted
  and opened. The hub's server_admin is **not** bound by this list —
  it was the operator's own choice to accept the verb from the hub at all.
- **D9 — The role travels signed.** A tenant owner's command carries
  `role: "tenant_admin"` inside the signed body; one of the hub's
  server_admin carries no role field. So a node of stage 3 still takes
  the server_admin's commands and refuses the new kind as „unbekannte
  Felder“ (fail closed). The node refuses a tenant owner's command
  outside `tenant:<label>`, with a node verb, or with a verb not opened for
  that very label („… ist für diesen Mandanten hier nicht freigegeben“).
  The scope check of §9 still applies on top.
- **D10 — The hub learns only what was opened.** `alive.command_tenants`
  names `{label: [verbs]}` only for tenants with something opened, so the
  hub learns no other label of the node.

**The tenant owner's card „Service auf anderen Knoten“** on the hub's
page „Flotte“ shows, per link of the caller's own tenant, the verbs that
are both accepted and opened there: „Mandant sichern“ as a button, the
instance verbs with an instance field. The host takes node and label only
to find the link of the **actor's** tenant (from identity, never from the
request) and fixes the scope to it; there is no scope field. The list
below shows only the commands sent for this tenant (the view file holds
all; the portal filters on the server). The sender line reads
„<person> (tenant_admin <tenant here>, hub <hub>)“; the act stands in
the node's tenant log with role tenant_admin, and in the hub tenant's own
log as sent.

**The server_admin's card** gains „Mandanten-Besitzer auf dieser Zentrale“
(links, with what the node opened, link and unlink) on a hub and „Für
Mandanten-Besitzer freigegeben“ (per tenant, with a warning where a verb
is opened but not accepted) on a node.

**Measured 2026-12-05 on the real path,** node side: the hub oaap-demo
(still 0.1.434; the commands made with the 0.1.437 rules from a one-off
script, removed afterwards) to oaap-test (0.1.437), where the operator had
opened only `instance.restart` for `vuebung`. Three tenant-owner commands
sent at once: `instance.restart vuebung-aprobe` in `tenant:vuebung`
`done` („restarted“) within 131 s; `instance.wake` in the same scope
`refused` „instance.wake ist für diesen Mandanten hier nicht
freigegeben“; `instance.restart` in `tenant:zzz-probe` `refused` with the
same sentence for that label. The node's log names „oaap-admin
(tenant_admin oaap-ops, hub oaapi01)“. **Finding:** the hub's fleet
service (`twin/fleet.py`) keeps only named fields of `alive`, so
`command_tenants` was dropped on the hub and the card would have shown
„nothing opened“ for ever; fixed in 0.1.438 and covered by a check. The
hub half (links, the card, the sender line) is tested without a broker
and waits for the fleet run to be seen on oaap-demo.

Tested without a broker: `test_fleet_cmd_stage4.py` (rules, the node's
list and its announcement, the role in the host and the unit, links and
sending on the hub, the card); mutations of the owner check, the
card's tenant filter, the fixed scope and the sender's list each turn a
check red.

## 11. Gaps closed (2026-12-20)

A review of the built stages against §2–§10 found what was promised and
missing, half built, or only reachable from the command line (an
integrator or operator without a shell had no way in). Jörg chose L1–L5,
L7 and L9: „Dazu auch L4“. Reference 0.1.527; `test_fleet_cmd_gaps.py`
(rules, hub, card steps, page), nine mutations each turn a check red.
Not measured on the real path yet (§11.4).

### 11.1 What was built

- **L1 — The hub forgets a node's key.** `oaap fleet command remove
  <node>` and „Schlüssel entfernen“ per node on the card: the key goes
  from `command-keys.json`, and with it every link of a hub tenant to that
  node (it would send into nothing). Audit `command.key-remove` with the
  number of links, and a line in each affected hub tenant's log. The sent
  list and the logs stay. Before, a node that switched commands off stayed
  on the hub's card for ever.
- **L2 — The hub records answers (§2.6).** Once a minute (the view's
  run) `fleet_cmd.settle` compares the sent list with the answers the
  fleet service holds: each new state — `accepted`, then `done` — is one
  audit line `command.answer` (id, node, verb, state, text), and „keine
  Antwort“ once when the expiry has passed without one; a late answer
  after that is still recorded. A tenant owner's command also goes into
  that hub tenant's log, with the person, role tenant_admin, result
  `ok`/`denied` and the answer's text — before, that log had only
  „gesendet“.
- **L3 — A tenant owner's list is not pushed out.** The hub kept the
  last 200 sent commands of all kinds, and the fleet service the last 200
  answers of all nodes; a busy operator pushed an owner's rows off the
  card, although a comment promised otherwise. Now `fleet_cmd.trim` keeps
  the last 200 *and* each hub tenant's own last 30, and `settle` copies
  each answer into its entry of the sent list, so it outlives the fleet
  service's 200. Two writers (a send, the minute's settle) take a lock.
- **L4 — Switching on and carrying the key from the card.** This
  changes §8's „never on a page“, decided by Jörg:
  - on the node, the server_admin's card has „Kommandos einschalten“
    (the same function as `oaap fleet command enable`: secret, accepted
    list `ping`/`status.send`, the broker session), „Schlüssel für die
    Zentrale zeigen“ and „Kommandos ausschalten“;
  - the key text is **shown once, to the person who asked**: the host
    writes it into the job's result (0600 in the 0700 job directory),
    never into the view file the page reads; the portal shows it only if
    the job's `by` is the caller, then shreds the result and writes it
    again without the key — a reload, or another server_admin, sees only
    the banner. Audit `command.key-show` with the person;
  - on a hub (profile `fleet-hub`, also before its first key) the card
    has „Schlüssel eines Knotens hinzufügen“: the pasted text goes
    through the spool to the same function as `oaap fleet command add`
    (line breaks ignored, at most 2048 characters); a key for a known
    node replaces the old one. As with a pairing file, the request file
    is removed once the host has handled it.
  The rest of §8 holds: the role is judged again on the host; a
  tenant_admin has none of these steps.
- **L5 — Orphans are cleared,** in the same minute run: on a hub, a link
  whose hub tenant was deleted or whose node has no key any more; on a
  node, what was opened for a tenant label no tenant carries any more
  (deleted, or renamed — the new label is opened anew, and the hub's link
  must name it too). Each is audited. **Never on an empty tenant list:**
  a failed read must not close everything.
- **L7 — Documentation:** the scenario „Kommandos der Zentrale“ in
  `oaap-docs/szenarien/` and a section in the hand-written CLI reference.
- **L9 — Small things:** the dead branch „noch nicht (Stufe 2)“ in
  `judge` is gone (all verbs are built); the server_admin's form „Mandant
  oder Instanz“ offers the tenant labels and instances the node reported
  (what is opened for owners, V37) as a choice list, free text still
  allowed.

### 11.2 CLI

Hub: `oaap fleet command remove <node>`. The rest is unchanged.

### 11.3 Not built (for later, Jörg's call)

- ~~L6~~ — built, §11.5.
- ~~L8~~ — built, §12.

### 11.4 To be measured (with the later tests)

R14 (the hub half of stage 4 on the real path, oaap-demo), now with
§11: switch on on oaap-test from the card, show the key once (reload
shows nothing), paste it on oaap-demo, ping; an owner's command and its
answer in the hub tenant's log; remove the key and see the links go; a
deleted test tenant's link cleared within a minute. Still open from
stage 1: a hub restart and a node away for an hour; stages 2–4 through
the bridge to oaapx01.

### 11.5 L6 — A notification when a command does not succeed (2026-12-20, reference 0.1.528)

The minute run on the hub (§11 L2) also queues a notification
(`oaap.core.notifications` 0.24) for each settle event whose state is
`refused`, `failed` or „keine Antwort“; `accepted` and `done` are no news.

- **Type** `command.failed`: operations, scope `tenant`, an event (once per
  command and state; a late `failed` after „keine Antwort“ is told too).
  Subject „Kommando ohne Erfolg: <verb> an <node>: <answer>“; the body
  names the verb and its target, the node, the answer and its reason,
  who sent it, when, until when, and the id; the link leads to `/flotte`.
- **Who hears it:** the scope the command was sent for. A tenant owner's
  command (stage 4) goes to that hub tenant's lists — its mandatory list
  holds its tenant_admins, so the sender is among them; the node hears it
  only through an explicit type line, like every tenant-scope type. The
  operator's command goes to the node's lists (Serverbesitzer). If the hub
  tenant was deleted meanwhile, the node's lists hear it rather than
  nobody. It is a list notification, not a personal one: who issued the
  command stands in the text; a person-bound recipient (as RFC-0143 for
  instances) would be its own step.
- **„keine Antwort“ is worded as what it is:** the node did not answer by
  the expiry — not a refusal; it may be unreachable or have commands
  switched off; the command is void, send it again if needed.
- The rule is one pure function (`fleet_cmd.notice`), the queueing in
  `fleet_command_settle`; test `test_fleet_cmd_notice.py` (27 checks, seven
  mutations each turned a check red).

To be measured with R14 on the real path: an owner's command refused by
the node → a mail to the hub tenant's tenant_admins; a command to a node
that is off → „keine Antwort“ after the expiry (done, §11.6).

### 11.6 R14 measured (2026-12-20, hub oaap-demo and node oaap-test on 0.1.528)

`command.failed` was routed to a test list (subject prefix „[MESSUNG]“) on
the hub and in the hub tenant `test`, and taken away afterwards.

| Step | Result |
|---|---|
| Operator's `reboot.cancel`, verb refused on the node | refused at once; mail to the node's list 60 s later, wording as §11.5 |
| Owner's `backup.tenant` (hub tenant `test` → `zzz-probe` on oaap-test), not opened for that tenant | refused; „gesendet“ and „abgelehnt [denied]“ in `test`'s own log; mail to `test`'s list with „Mandant: OAAP Testmandant“ and the sender as tenant_admin |
| The same once opened (`accept backup.tenant --tenant zzz-probe`) | accepted → done (0.21 GB in 20 s), three lines in `test`'s log, no mail |
| `ping --ttl 1m` to the node with commands off | „keine Antwort“ at the first minute run after expiry + 120 s; one mail |
| A throwaway hub tenant linked, then removed (L5) | its link gone 48 s later, audited „Mandant oder Schlüssel nicht mehr da“ |
| `fleet command remove oaap-test` (L1) | key and its one link gone; enable, key carried by pipe, ping done in 17 s |

The owner's command was issued by calling the card's own function
(`_fleet_command_service`) on the hub, not by a click in the portal; the
card itself, and L4 (switch on and show the key once from the card), are
left for Jörg's tests with a portal login.

**Found — a backlog on the first run (fixed in 0.1.529, below):** the
hub went from 0.1.526 straight to 0.1.528. Its sent list held commands from
5–15 December without the field `answer` that L2 (0.1.527) writes. The first
settle took every old answer as new and L6 mailed ten of them — nine to the
node's mandatory list (Serverbesitzer), one to `oaap-ops`. Once only: the
entries now carry `answer`. A hub that has sent commands before 0.1.527
would do the same. Also seen: enabling commands again starts with the
default verbs (ping, status.send); the operator opens the rest anew — as
designed, worth a word in the scenario.

**Fixed (0.1.529):** news only while it is news. `fleet_cmd.notice` takes
the settle run's time; a command whose expiry lies more than `NOTICE_LATE`
(6 h) in the past is still recorded — fleet audit, the tenant's log, the
answer in the sent list — but no longer told. This covers the upgrade from
before 0.1.527 and a hub that was off for longer than that; a restart of a
few hours still tells what came in meanwhile. Test
`test_fleet_cmd_notice.py` part D.

**Measured 2026-12-20 on 0.1.529** (hub oaap-demo, node oaap-test cut off
from the broker by a local firewall rule, alerts on a test list):

- **Hub restart with a command waiting:** a ping (expiry 30 min) sent to
  the cut-off node, then the hub rebooted (back in about 3 min, all
  containers up). The command still waited after the restart; once the
  node was let through it was `done` within 2 min. No alert.
- **Node away for an hour:** two pings, expiry 90 and 30 min. The node
  fell silent (`node.silent` opened after 5 min); the 30-minute one went
  to „keine Antwort“ at its expiry, one mail. Back after 61 min, the node
  answered the 90-minute one `done` and refused the other „abgelaufen“;
  `node.silent` closed.
- **Finding:** the late refusal was mailed as well — one command, two
  mails ("keine Antwort", then "abgelehnt").

**Fixed (0.1.530), Jörg: one mail per command.** Once "keine Antwort" was
told for a command (`silent` in the sent list), a later answer — refused
„abgelaufen“ or failed — is recorded (fleet audit, tenant log, sent list)
but not told again (`fleet_cmd.notice`). Test `test_fleet_cmd_notice.py`
part E.

**Measured 2026-12-20 through the bridge** (Jörg: „Messung oaapx01
bestätigt“; hub oaap-demo 0.1.531, node oaapx01 0.1.529, every command
„über oaapx01“). Only what disturbs no tenant: `backup.run` (stops every
app for minutes) and `reboot.plan` (announced to every tenant) were left
out; the instance verbs only on `oaap-web-help`, the help of Jörg's own
tenant oaap-web; `instance.restart` accepted and opened for oaap-web only
for the measurement and refused again afterwards.

- Stage 1–2: `ping` done in 4 s (version 0.1.529), `status.send` done,
  `backup.run` refused „wird hier nicht angenommen“.
- Stage 3: the operator's `instance.restart oaap-web-help` done (about a
  minute); the same verb with `--scope oaap-web` for `ais-mg` refused
  „Instanz außerhalb des Geltungsbereichs“ — nothing happened.
- Stage 4, through the L8 face: hub tenant oaap-ops linked to oaap-web on
  oaapx01; the opened verbs reached the hub over the bridge (the API listed
  `instance.restart` and the two instances); an MCP `fleet_service_send`
  of `instance.wake` refused with the sentence, of `instance.restart
  oaap-web-help` done; oaap-web's own log on oaapx01 names „oaap-ops-admin
  (Mandant oaap-ops, hub oaap-demo) — Kommando … (tenant_admin)“.
- Notifications: the refusal of the scoped restart reached the test list.
  **The refusal of `backup.run` went to the real mandatory list** (one
  mail to Jörg) — the test list was set only after it; a slip in the
  measurement, not in the code.

With this every stage is measured on the LAN path and through the bridge.

## 12. L8 — A tenant owner's commands for integrators and the chat (2026-12-20, reference 0.1.531)

The card „Service auf anderen Knoten“ (§10) gets a second and a third
door, both under the management API (`oaap.core.management` 0.1.3 §2.9) and
with the same key from „Zugänge“:

- **REST:** `GET /api/v1/tenant/fleet-commands` (the caller's links with
  the verbs both accepted and opened there and the reported instances; the
  last 30 commands sent for the caller's tenant), `POST` the same path with
  `{node, tenant, verb, instance}` → `202` and a job whose result names the
  command.
- **MCP:** `POST /api/v1/tenant/mcp`, JSON-RPC with JSON answers and no
  session (like the twin's door): `fleet_service_list` reads,
  `fleet_service_send` writes (`readOnlyHint: false`, so a gateway approves
  it and the chat confirms each call). The send waits up to 12 s for the
  host's sentence and the command's number.

**Decided here, as the card already does (Jörg may change them):**

- **D11 — Only the tenant owner.** A `server_admin` gets `403` on all
  three; the operator sends from the page or the CLI. A key cannot carry
  `server_admin` anyway (RFC-0027 D2), so no key ever sends a node verb.
- **D12 — One way in.** Both doors write the same spool request as the
  card (`action: fleet-command`, `op: service`); the host finds the link of
  the actor's tenant again and fixes the scope to it. The portal's card,
  the REST door and the MCP face read the same function
  (`fleet_api.service_view`).
- **D13 — Nothing beyond the card, nothing of others.** Fields other than
  `node`, `tenant`, `verb`, `instance` are refused (`scope`, `for` above
  all); the answers carry no other tenant's link or command and not the
  caller's own tenant id.
- **D14 — A brake:** with 10 of the tenant's commands still „wartet“ a new
  one is refused (`429`).

**Not in this stage:** the hub portal as a source of the tenant's MCP
gateway (so the chat finds the tools without a key of its own) — today a
client connects to `/api/v1/tenant/mcp` with a key; a page listing of the
door under „Schnittstellen“.

Tested without a broker: `test_fleet_cmd_api.py` (rules, REST door, MCP
face, the host's command number); six mutations — the role check, the
tenant filter, the link check, the opened-verb check, the field check and
the stripped tenant id — each turn checks red.

**Measured 2026-12-20 on the real path** (hub oaap-demo on 0.1.531, node
oaap-test on 0.1.529; hub tenant `oaap-ops` linked to `vuebung` there,
only `instance.restart` opened for it; a one-day key of the existing
tenant_admin `oaap-ops-admin` with the role tenant_admin only, kept on the
hub, revoked afterwards):

- REST list: only the oaap-ops link, verbs `instance.restart`, the 22
  instances of vuebung, the tenant's earlier commands. Refused with `400`
  and the sentence: `instance.wake` (not opened), a field `scope`, the node
  verb `reboot.cancel`, a node not linked. Without a key: `303` to the
  login (the gateway, as for every `/api/v1/tenant` route).
- REST send `instance.restart vuebung-aprobe`: `202`, the job `done` with
  `command`; the node accepted, then `done` („restarted“) in about a
  minute; the node's log names „oaap-ops-admin (tenant_admin oaap-ops, hub
  oaap-demo)“.
- MCP: `initialize`, `tools/list` (list reads, send writes), the refusal
  of `instance.wake` as `isError` with the sentence, a send answered with
  the command's number, `done` a minute later in `fleet_service_list`;
  `GET` is `405`.
- A second key, of `ais-admin` (tenant `ais`, not linked): empty lists,
  the same send refused „nicht verknüpft“.
- **Finding (small, not fixed):** the list's `state` is the raw value
  (`accepted`, `done`, `refused`, `failed`, „wartet“, „keine Antwort“),
  while the description of `fleet_service_list` names German words
  (angenommen, erledigt, …). **Aligned in 0.1.532:** the API answers one
  set of English codes — `waiting`, `accepted`, `done`, `failed`,
  `refused`, `ignored`, `no_answer` (`unknown` for anything else); the
  hub's own rows and the page keep their words. The tool's description
  says in German what each code means (`oaap.core.management` 0.1.4).
  Tested: every state the hub can write has a code, the description names
  every code, the list carries codes only; three mutations turn it red.

### 12.1 The chat without a key (2026-12-20, reference 0.1.533)

What §12 left out: the hub portal is now a **source of the tenant's MCP
gateway** (`oaap.core.management` 0.1.5 §2.9), the way the picture `lage`
is (RFC-0142 §7). The platform names the source `fleet-service` to every
MCP gateway of a hub tenant with at least one link; the gateway's door
carries the signed-in person to the portal's `/fleet-service/mcp` and sets
the gateway's tenant in `X-OAAP-Fleet-Tenant`. The two tools are the same
as at `/api/v1/tenant/mcp`, so the chat finds them with the person's own
login.

- **D15 — Only where something is linked.** The source is named only on a
  hub whose tenant has a link; elsewhere both tools would only say
  „nothing linked“. Linking, unlinking, forgetting a node's key and the
  minute's pruning rewrite the gateway's site.
- **D16 — The door only narrows.** The door asks identity for
  `tenant_admin` at the gateway's tenant; the portal checks again that the
  person is `tenant_admin` of exactly that tenant. The catalogue is open to
  whoever the door lets through (the discovery door carries the gateway's
  machine principal); a tool call by anyone else gets a sentence and no
  job. A `server_admin` stays with the page and the CLI (D11).
- **D17 — The gateway's rules hold.** Nothing reaches a chat without the
  operator approving it into a view; `fleet_service_send` is writing and
  confirmed in the chat (RFC-0154). No automatic approval.

Tested without a node: `test_fleet_cmd_door.py` (the list entry and the
door blocks, rewrites on link changes, the refusal rule, the portal path
for owner, user, server_admin, another tenant's owner and the machine
principal); three mutations — the tenant check in the portal, the header
the door sets, the rewrite after forgetting a key — each turn checks red.

**Measured 2026-12-20 on oaap-demo (CS 1235),** with an MCP gateway and a
chat installed for the hub tenant `oaap-ops` for the measurement and
removed afterwards; `oaap-ops` linked to `vuebung` on oaap-test with only
`instance.restart` opened; `command.failed` routed to the test list.

- Linking rewrote the gateway's site at once (the door
  `/platform/mcp/to/fleet-service` appeared); the gateway's sync named
  „neu: fleet-service“ among 4 sources. Unlinking took the door off the
  site again.
- **Finding, fixed in 0.1.534:** the gateway could not read the catalogue —
  identity answered `403` „the gateway's principal lacks a role of the
  source's route“. The discovery door carries the gateway's machine
  principal, whose only role is `user`; 0.1.533 asked `tenant_admin` there
  too. Now the discovery door asks `tenant_admin,user`, the person's door
  stays `tenant_admin` (D16 unchanged: the portal refuses every tool call
  of a machine). After the update: „Katalog von ‚fleet-service‘ gelesen:
  2 Tools … Als Gateway gelesen (Erkundungs-Tür)“.
- The two tools were approved into a view for the platform's chats
  (`fleet_service_list` read, `fleet_service_send` write). **Finding (not
  changed):** the gateway rates a new source red, so the view turned red
  and a green conversation could not use it; the operator sets the server
  `fleet-service` to green (the data does not leave the node). The
  scenario names this step.
- **Not measured: a call by a person in the chat.** A chat uses only the
  AI gateway of its own tenant, and `oaap-ops` has none; a destination to
  the AI gateway of `ais` on the same node failed (`502`, the platform
  gateway cannot reach the node's own LAN ports — the hardening, as
  meant). Jörg decided to stop here; the chat step stays for a tenant with
  a model of its own.
- Cleaned up: the measurement key at `ais-mg` revoked, its file shredded,
  the destination removed; link undone, `instance.restart` closed again on
  oaap-test; gateway and chat of `oaap-ops` removed with their data; the
  test list removed. No `command.failed` mail was sent.

### 12.2 401 instead of 303 without a key (2026-12-20, reference 0.1.536)

Jörg's call after closing („2“). A script calling `/api/v1/tenant/...` or
`/api/v1/operator/...` without any credential was redirected (303) to the
login form, like every portal path; a client following it saw 200 and HTML.
Now the portal's default route carries `apis=/api/v1/tenant,/api/v1/operator`
on its forward-auth call -- the mechanism apps have had since RFC-0147 F8
(`oaap.core.gateway` 0.2.34). Identity answers such a request with 401 and
`WWW-Authenticate: Bearer`; a browser navigating there still gets the login
form; every other portal path is unchanged. Both places that write the
portal's route (the base Caddyfile and `appctl._portal_site_body()`) name the
same URI, `appctl.PORTAL_VERIFY_URI`; `test/test_portal_api_401.py` checks
that they agree.

## Zusammenfassung (deutsch)

**Kommandos auf dem Flottenweg zum Knoten.** Heute fließen Gesundheitsdaten
vom Knoten zur Zentrale. Jörg fragte, ob derselbe Weg Kommandos zurück
tragen kann (Neustart, Sicherung, später ein Serviceportal für
Mandanten-Besitzer). Ja, und der Platz ist schon reserviert: Die Brücke trägt
genau einen Baum nach außen, `oaap-fleet/control/<entry>/#`, ungenutzt.

**Vorschlag:**

- Die Zentrale veröffentlicht ein Kommando dort, nie „retained“, mit Ablaufzeit.
- Es ist signiert mit einem Geheimnis, das nur Zentrale und dieser Knoten
  kennen (HMAC, beim Koppeln vereinbart). Die Zwischenstation (Eingang
  oaapx01) kann es weiterleiten, aber nicht fälschen.
- Der Knoten holt es bei seinem minütlichen Lauf ab, er braucht dafür keinen
  offenen Port.
- Es gibt nur **benannte Verben** ohne freie Eingaben und ohne Shell: `ping`,
  `status.send`, `backup.run`, `reboot.plan`, `reboot.cancel`, später Mandanten-
  und Instanzverben.
- **Der Knoten entscheidet**, welche Verben er annimmt. Voreingestellt sind
  nur `ping` und `status.send`, alles andere schaltet sein Betreiber frei.
- Ein Neustart ist **immer ein Plan nach RFC-0069**: angekündigt, und der
  Schutz einer Instanz gilt.
- Die Antwort (angenommen, abgelehnt mit Grund, erledigt, fehlgeschlagen)
  kommt auf dem gewohnten Weg zurück. „Keine Antwort“ heißt nie „abgelehnt“.
- Beide Seiten protokollieren jedes Kommando.

**Zu entscheiden (D1–D6),** jeweils mit Empfehlung:

- D1: Broker-Weg statt HTTPS.
- D2: HMAC statt neuer Kryptobibliothek.
- D3: Standard nur `ping` und `status.send`.
- D4: Neustart nur als Plan.
- D5: Serviceportal für Mandanten-Besitzer erst Stufe 4.
- D6: Ablauf 15 Minuten, höchstens 24 Stunden.

**Stufen:** 1 Transport und `ping`, 2 Sicherung und Neustartplan, 3 Mandanten-
und Instanzverben, 4 Serviceportal.

**Stufe 1 gebaut (05.12.2026, Referenz 0.1.431), §7:** Das Geheimnis macht
der Knoten selbst (`oaap fleet command enable`). Ein Mensch trägt es als
Schlüsseltext zur Zentrale (`oaap fleet command add`), damit der Eingang es
nie sieht. Veröffentlicht wird mit dem Plattform-Konto `oaap.command`. Eine
schon bearbeitete Nummer bekommt keine zweite Antwort. Gemessen an einem
simulierten Knoten auf oaap-test: `ping` kommt an und wird beantwortet,
Wartendes übersteht einen Broker-Neustart, Abgelaufenes wird abgelehnt.
Echter Weg gemessen über die Zentrale oaap-demo: Ping an oaap-test in
27 s, über die Brücke an oaapx01 in 49 s. Befund: Der erste Ping direkt
nach dem Freischalten ging verloren, weil die Sitzung beim Broker erst mit
dem nächsten Senden entstand. Ab 0.1.434 legt `enable` sie sofort an,
nachgemessen: 30 s.

**Stufe 2 gebaut (05.12.2026, Referenz 0.1.435), §8:** Alle fünf Verben
laufen: `status.send`, `backup.run`, `reboot.plan`, `reboot.cancel` und
`ping`. `backup.run` startet die nächtliche Sicherungseinheit und
antwortet sofort mit „angenommen“. Das Ergebnis (Größe, Ausfall, Dauer
oder der Fehlergrund) folgt als zweite Antwort, spätestens nach vier
Stunden als „fehlgeschlagen“. Ein Neustart per Kommando ist ein Plan wie
von Hand, mindestens 24 Stunden voraus und nie „kritisch“. Er wird mit
Zentrale und Person angekündigt, und der Schutz einer Instanz gilt.
Im Portal gibt es auf der Seite „Flotte“ die Karte „Kommandos“, nur für
den Server-Admin. Die Zentrale hat dort Knöpfe je Knoten, aber nur für
die Verben, die der Knoten annimmt, und eine Liste der letzten
Kommandos. Jeder Knoten hat dort seine eigene Liste zum Umschalten.
Einschalten und Schlüssel tragen bleiben an der Kommandozeile.

**Stufe 3 gebaut (05.12.2026, Referenz 0.1.436), §9:** Vier Verben
innerhalb eines Mandanten: `backup.tenant` (eigenes Archiv des Mandanten,
dieselbe Unit wie sein Timer), `instance.restart`, `instance.standby`,
`instance.wake` (dieselben Funktionen wie die Knöpfe, in einer eigenen
Unit; Antwort „angenommen“, Ergebnis nachgereicht). Ein Kommando trägt
den Geltungsbereich `node` oder `tenant:<kürzel>`. Ein Knotenverb geht nie
im Bereich eines Mandanten. Ob eine Instanz zum Mandanten gehört, prüft
der Knoten; außerhalb lehnt er ab, und für eine fremde wie für eine
unbekannte Instanz mit demselben Satz. Das ist die Form, die Stufe 4
einem Mandanten-Besitzer gibt. Noch offen (Stufe 4): die Liste je
Mandant, was der Betreiber erlaubt, und wer auf der Zentrale für einen
Mandanten sendet.

**Stufe 4 gebaut (05.12.2026, Referenz 0.1.437), §10, D7–D10 wie
empfohlen:** Der Mandanten-Besitzer ist der Mandanten-Admin eines
Mandanten **auf der Zentrale**, also keine neue Identität. Der Server-Admin
der Zentrale verknüpft diesen Mandanten mit einem Mandanten auf einem
Knoten. Der Knoten führt eine zweite Liste je Mandant: Sein Betreiber gibt
dem Besitzer einzelne Mandantenverben frei. Nur was angenommen **und**
freigegeben ist, läuft. Das Kommando trägt die Rolle `tenant_admin`
mitsigniert; ein Knoten der Stufe 3 lehnt es deshalb ab. Der Knoten meldet
der Zentrale nur die Mandanten, für die etwas freigegeben ist. Auf der
Zentrale hat der Besitzer die Karte „Service auf anderen Knoten“: Er
sieht nur die eigenen Verknüpfungen und Zeilen, und der Geltungsbereich
kommt fest aus der Verknüpfung. Beide Mandantenprotokolle nennen Person
und Rolle.

Gemessen auf dem echten Weg (Knotenseite, Zentrale oaap-demo noch 0.1.434
mit Einmalskript, oaap-test 0.1.437, für vuebung nur „Instanz neu
starten“ freigegeben): Neustart erledigt binnen 131 s; Aufwecken und ein
Neustart im Bereich zzz-probe abgelehnt („… ist für diesen Mandanten hier
nicht freigegeben“). Befund: Der Flottendienst der Zentrale verwarf die
Freigaben aus „alive“; behoben in 0.1.438. Die Zentralen-Hälfte
(Verknüpfung, Karte „Service“) ist ohne Broker getestet und wird nach dem
Flottenlauf auf oaap-demo sichtbar.

**Lücken geschlossen (20.12.2026, Referenz 0.1.527), §11.** Jörg hat L1–L5,
L7 und L9 gewählt, „Dazu auch L4“. Ohne Broker getestet, noch nicht auf
dem echten Weg gemessen.

- **L1:** Die Zentrale kann den Schlüssel eines Knotens wieder entfernen
  (`oaap fleet command remove <knoten>` oder Knopf „Schlüssel entfernen“).
  Die Verknüpfungen von Mandanten zu diesem Knoten gehen mit.
- **L2:** Die Zentrale protokolliert jede Antwort, und „keine Antwort“
  einmal nach Ablauf. Das Kommando eines Mandanten-Besitzers steht mit
  Ergebnis auch im Protokoll seines Mandanten, vorher nur „gesendet“.
- **L3:** Die Liste des Besitzers wird nicht mehr verdrängt: Die
  Zentrale behält die letzten 200 Kommandos und dazu je Mandant seine
  letzten 30. Die Antwort wird in die Liste kopiert und überlebt so den
  Flottendienst.
- **L4:** Einschalten und Schlüssel tragen gehen auch im Portal. Der
  Schlüssel erscheint **einmal**, nur für die Person, die ihn angefordert
  hat. Danach löscht das Portal ihn aus dem Auftragsergebnis. An der
  Zentrale fügt man ihn in ein Feld ein. Das ändert den Satz aus §8
  „nie auf einer Seite“.
- **L5:** Einmal pro Minute wird bereinigt: Verknüpfungen zu gelöschten
  Mandanten oder Knoten ohne Schlüssel, Freigaben für Mandantenkürzel, die
  es nicht mehr gibt. Nie bei leerer Mandantenliste.
- **L7:** Szenario „Kommandos der Zentrale“ in `oaap-docs`, Abschnitt in
  der CLI-Referenz.
- **L9:** Toter Zweig entfernt, Auswahllisten für Mandant und Instanz im
  Formular des Server-Admins.

**L6 gebaut (20.12.2026, Referenz 0.1.528), §11.5:** Lehnt ein Knoten ein
Kommando ab, schlägt es fehl oder kommt bis zum Ablauf keine Antwort,
verschickt die Zentrale eine Nachricht (Typ `command.failed`, Kategorie
Betrieb). Beim Kommando eines Mandanten-Besitzers geht sie an den Verteiler
dieses Mandanten, also an seine Mandanten-Admins und damit auch an den
Absender. Beim Kommando des Betreibers geht sie an den Verteiler des
Knotens. Ist der Mandant inzwischen gelöscht, bekommt der Knoten sie.
„Keine Antwort“ wird als solche benannt, nicht als Ablehnung. Erledigt und
angenommen lösen keine Nachricht aus.

**L8 gebaut (20.12.2026, Referenz 0.1.531), §12:** Was die Karte „Service
auf anderen Knoten“ kann, geht jetzt auch über die Verwaltungs-API
(`/api/v1/tenant/fleet-commands`, Liste und Senden) und als MCP-Tür
(`/api/v1/tenant/mcp`, Werkzeuge `fleet_service_list` und
`fleet_service_send`), mit einem Schlüssel aus „Zugänge“. Nur für
Mandanten-Besitzer; der Server-Admin bleibt bei Seite und CLI. Beide Türen
legen denselben Auftrag ab wie die Karte, der Host prüft die Verknüpfung
neu. Keine fremden Felder, nichts von anderen Mandanten, höchstens zehn
wartende Kommandos. **Gemessen 20.12.** an oaap-demo (0.1.531) mit einem
Tagesschlüssel von oaap-ops-admin: REST und MCP listen nur die eigene
Verknüpfung, lehnen Nicht-Freigegebenes, fremde Felder, Knotenverben und
fremde Knoten mit Satz ab; zwei Neustarts von vuebung-aprobe auf oaap-test
erledigt, im Knotenprotokoll als tenant_admin oaap-ops. Ein Schlüssel von
ais-admin sieht nichts und darf nichts. Kleiner Befund: Die Liste nennt die
Zustände englisch (done, refused …), die Werkzeugbeschreibung deutsch.
**Angeglichen in 0.1.532:** REST und MCP liefern jetzt durchgehend englische
Codes (waiting, accepted, done, failed, refused, ignored, no_answer) statt
eines Gemischs mit „wartet“ und „keine Antwort“; die Werkzeugbeschreibung
erklärt jeden Code auf Deutsch. Die Seite „Flotte“ bleibt bei den deutschen
Wörtern.
**Chat ohne Schlüssel (0.1.533, §12.1):** Auf der Zentrale nennt die
Plattform jedem MCP-Gateway eines verknüpften Mandanten die Quelle
`fleet-service`, so wie die Lage. Die Tür bringt die angemeldete Person
zum Portal; nur der Besitzer genau dieses Mandanten darf Werkzeuge
aufrufen, alle anderen sehen nur den Katalog. Der Betreiber des Gateways
gibt die zwei Werkzeuge in eine Sicht frei, Senden wird im Chat bestätigt.
**Gemessen 20.12. an oaap-demo (CS 1235):** Verknüpfen schreibt die Site
des Gateways sofort neu, das Gateway findet die Quelle. Befund: Den Katalog
durfte es zunächst nicht lesen, weil seine Maschinen-Kennung nur die Rolle
`user` hat – behoben in 0.1.534, danach „2 Tools gelesen“. Zweiter Befund:
Eine neue Quelle ist im Gateway rot; der Betreiber stellt `fleet-service`
auf grün, sonst kann ein grünes Gespräch sie nicht nutzen. Nicht gemessen:
der Aufruf im Chat selbst, weil oaap-ops kein eigenes KI-Gateway hat und
das von ais für andere Mandanten gesperrt ist. Alles wieder abgebaut.

**Abgeschlossen am 20.12.** (Jörg: „RFC-0089 so abschließen“). Bewusst offen: der Aufruf im Chat (messen, sobald ein Mandant auf einer Zentrale einen Chat mit Modell hat). 401 statt 303 ohne Schlüssel unter `/api/v1/tenant` danach gebaut (§12.2, Referenz 0.1.536): Ein Skript ohne Anmeldung bekommt unter `/api/v1/tenant` und `/api/v1/operator` jetzt 401 mit einem Satz statt der Weiterleitung zur Anmeldeseite; ein Browser, der dorthin navigiert, landet weiter auf der Anmeldung.

**Über die Brücke gemessen (20.12., oaapx01):** ping, status.send erledigt,
backup.run abgelehnt (nicht angenommen); Neustart von oaap-web-help durch
den Betreiber erledigt, außerhalb des Geltungsbereichs abgelehnt; ein
Besitzer-Kommando per MCP über die Brücke erledigt und im Protokoll von
oaap-web vermerkt. backup.run und reboot.plan bewusst nicht ausgeführt
(Kunden). Eine Ablehnungs-Mail ging versehentlich an den echten Verteiler.
Damit sind alle Stufen im LAN und über die Brücke gemessen.

**Gemessen (R14, 20.12., §11.6):** Zentrale oaap-demo und Knoten oaap-test auf
0.1.528. Ablehnung durch den Knoten, Besitzer-Kommando abgelehnt und
erledigt, „keine Antwort“, Waisen (48 s) und `remove` laufen wie beschrieben;
die Mails kamen an, Erfolg bleibt still. Das Besitzer-Kommando lief über die
Funktion der Karte, nicht per Klick; Karte und Schlüssel im Portal (L4)
testet Jörg. **Befund:** Beim ersten Abgleich nach dem Sprung 0.1.526 → 0.1.528
hielt die Zentrale alte Antworten (5.–15.12.) für neu und schickte zehn
Mails, neun an den Verteiler „Serverbesitzer“. **Behoben in 0.1.529:**
Liegt der Ablauf eines Kommandos mehr als sechs Stunden zurück, hält die
Zentrale die Antwort weiter fest (Protokoll, Liste), schickt aber keine
Mail mehr. Gemessen 20.12.: Neustart der Zentrale mit wartendem Kommando übersteht
es (erledigt nach Rückkehr); Knoten eine Stunde weg: „keine Antwort“ mit
einer Mail, nach Rückkehr erledigt bzw. „abgelaufen“ abgelehnt – das
meldete eine zweite Mail; seit 0.1.530 nur noch eine Mail je Kommando. **Offen:** Stufen
2–4 über die Brücke nach oaapx01.

## 13. An answer counts only from the node that was asked (CS 1332, 2026-12-24, reference 0.1.559)

The hub matched answers by command id alone. It now also requires the node
of the command and its way: the entry it was sent through, or the node's own
login at the hub's broker. The way a command takes comes from the hub's own
record (RFC-0085 §19), no longer from the newest message.

**Deutsche Zusammenfassung.** Eine Antwort zählt nur, wenn sie vom gefragten
Knoten auf dem Weg des Kommandos kommt. Den Weg nimmt die Zentrale aus ihrem
eigenen Verzeichnis, nicht mehr aus der neuesten Meldung.

## 14. The secret ends with the pairing, and no message ends the run (CS 1347, 2026-12-25, reference 0.1.565)

- A node that unpairs, removes its sender, pairs with another hub or sets
  another target by hand MUST delete its command secret. The former hub could
  otherwise still command it when both hubs use the same entry. Pairing anew
  with the same hub keeps it. Commands are switched on again by the operator,
  with a new key.
- A command that cannot be read or checked (over 16 KB, nested without end,
  letters that cannot be compared) is refused or dropped, and logged. It MUST
  NOT end the sender's run: the node would look silent.

**Deutsche Zusammenfassung.** Wer die Kopplung löst oder die Zentrale wechselt,
hat danach die Kommandos ausgeschaltet; der alte Schlüssel gilt nicht mehr. Ein
kaputtes Kommando wird abgelehnt oder verworfen und hält den Sender nicht mehr
auf.
