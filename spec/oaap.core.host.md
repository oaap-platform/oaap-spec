# oaap.core.host — Platform Installer & Node Baseline

- **ID:** `oaap.core.host`
- **Version:** 0.3.15
- **Maturity:** draft (0.3.15: adding or removing a profile MUST start or stop **every service of that profile** at once, not only at the next update -- `store` left out the twin's webhooks and the event bus, reference 0.1.566; 0.3.14: the menu shows **one key per line**, 2.7, reference 0.1.547; 0.3.13: a **text menu** for the common tasks, `oaap menu`, 2.7, reference 0.1.546; 0.3.12: adding or removing **`gateway-only`** brings the gateway back into every app network before it reports success, 2.5, reference 0.1.539; 0.3.11: the `fleet-hub` minute job **restarts its broker when one of its bridges is stuck** -- down 10 minutes without a connect attempt, every 30 minutes doubling to 6 hours; a pairing's bridge file is rewritten in the form of A4 once; a `broker` node that is an entry **judges the nodes paired through it** while their hub is away, RFC-0085 A4 §18; 0.3.10: profile **`fleet-hub`**, 2.5, RFC-0085 stage 2; 0.3.9: **what the node calls itself** -- alias, place, tags, 2.6, `oaap node alias|place|tags`, RFC-0082 stage 1; 0.3.8: reboot plan and protection verbs under
  `oaap node care`, 2.3, RFC-0069; 0.3.7: `oaap status` states the node's care
  state and `oaap node care` sets it, 2.3, per `oaap.core.updates` 2.6;
  0.2.1 adds the `oaap user` rescue commands, 2.3;
  0.3.0 adds **node profiles** — what a node is for — in 2.5, with the
  wizard question in 2.2 and `oaap node` in 2.3; 0.3.1 adds **wireless
  resilience** to the readiness step in 2.2, after a headless node lost
  its network for 38 hours over one failed handshake; 0.3.2 registers
  the second defined profile, **`store`** (`oaap.data.store` 0.1,
  RFC-0031 Schritt 1) — the first profile beyond `dev`; 0.3.3 registers
  the third, **`broker`** (`oaap.events.broker` 0.1, RFC-0032 D2),
  independent of `store`; 0.3.4: `broker` also carries the event relay
  of `oaap.data.twin` 0.3, and installer and update generate its secret
  `BROKER_RELAY_KEY`; 0.3.6 registers **`gateway-only`**, 2.5)
- **Based on:** RFC-0001 (initial capability set), RFC-0002 (bootstrap
  security), RFC-0003 (installer modes, node health), RFC-0008
  (server_admin), RFC-0011 (node profiles)

## 1. Purpose

`oaap.core.host` takes a **prepared operating environment** to a
**running OAAP platform** and hands over to the web portal for all
further setup. The hard prerequisite is only a supported Linux with
administrative access (provider-defined, e.g. Debian stable for the
reference); the container runtime is either already present or — with
explicit consent — installed by the installer itself. Onboarding MUST be as simple as
consumer NAS or router setup: run one installer, open one URL, create the
first admin. The capability also provides the minimal node-local baseline
(health status, version) that every node of a platform carries.

## 2. Interface

### 2.1 Installer modes

Per RFC-0003 the installer has three modes:

| Mode          | Meaning                                             | Status in 0.1         |
| ------------- | --------------------------------------------------- | --------------------- |
| `bootstrap`   | Create a new platform on this machine (controller)  | specified             |
| `join`        | Attach this machine to a platform as a worker       | reserved              |
| `remote join` | Controller provisions a worker over SSH (portal)    | reserved              |
| `prepare`     | Server readiness only (see 2.2 step 2), re-runnable | specified 0.2         |
| `restore`     | Recreate a platform from a platform backup          | in `oaap.data.backup` |

An installer MUST reject reserved/unknown modes with a clear,
human-readable message. `bootstrap` is the default mode. `prepare` is
not an RFC-0003 topology mode but a local convenience: it runs only the
server-readiness step, MAY be repeated anytime, and MUST NOT touch an
existing platform installation. `restore` behaves like `bootstrap`
seeded from a platform backup; its rules and tests live in
`oaap.data.backup` §2.3.

### 2.2 Bootstrap flow

A conformant installer MUST perform these steps in order:

1. **Runtime provisioning (optional)** — if the container runtime is
   missing, the installer SHOULD offer to install it (interactive
   confirmation or an explicit configuration flag; never silently).
   Without consent, the missing runtime is a preflight failure. This
   keeps the effective prerequisite down to "supported Linux with
   administrative access". Which runtimes can be provisioned is
   provider-defined (reference: Docker Engine; Podman is a candidate,
   see ADR-0004).
2. **Server readiness (optional, each change with explicit consent)** —
   a platform node must behave like a server, but consumer hardware and
   default OS installs often do not. The installer SHOULD detect and,
   with consent (interactive confirmation or an explicit configuration
   flag; never silently), fix at least:
   - **Keep-awake:** the machine must never suspend, hibernate, or
     sleep on lid close / power key (typical mini-PC and laptop
     defaults). Reference: mask the systemd sleep targets and override
     the logind lid/key handling.
   - **Stable network address:** if the primary interface is on DHCP,
     the address can change with the next lease — breaking bookmarks,
     WireGuard peers, and app URLs. The installer SHOULD offer to make
     the **current** address permanent (recommended default) or to use
     a **different, user-chosen** address in the same subnet. A
     different address MUST be refused if it is the gateway, the
     network, or the broadcast address, or if it answers on the network
     (best-effort probe; a silent machine may still own an address —
     say so). A changed address MUST NOT be activated live — it becomes
     active at the next boot and the installer says so clearly (a live
     switch would cut remote sessions, and a wrongly chosen address
     would strand the machine). Name resolution MUST keep working after
     the switch: the DHCP-provided resolvers are carried over into the
     static configuration (on ifupdown systems nobody maintains
     `/etc/resolv.conf` afterwards — Debian's dhcpcd even empties it at
     boot). The installer MUST keep a backup of the previous network
     configuration and document the rollback. Keeping the current
     address MUST NOT interrupt connectivity.

   - **Wireless resilience:** on a node whose primary interface is
     wireless, a **single failed association must not take the node off
     the network permanently**. Reference incident: inside a mesh
     network the 4-way handshake fails occasionally; the connection
     manager reads that as a wrong passphrase, asks for credentials,
     receives no answer on a machine without a screen, and stops
     retrying for good — one node was offline for 38 hours while the
     machine itself kept running. The installer SHOULD therefore offer
     to (a) remove the retry limit and (b) install a periodic check
     that restores the connection when the default gateway stops
     answering. This treats the symptom, not the cause (access points
     and connection manager disagreeing), and the node's own
     documentation SHOULD say so. Two constraints:
     - The check MUST NOT be installed when its own precondition does
       not hold — if the gateway does not answer a probe *now*, a
       probe-based watchdog would reconnect forever. Refuse and say why.
     - It MUST be reversible and its rollback documented, like every
       other readiness fix.

     Nodes of this platform are headless by design (workshop
     appliances, on-site IoT gateways). Nobody is standing next to them
     to retype a passphrase, which is what makes this a platform
     concern rather than a user's networking problem.
   - **Admin access:** default OS installs may lack a privilege-
     escalation path for the regular user (e.g. a Debian netinstall
     with a root password ships without `sudo`). When running as root,
     the installer SHOULD offer to establish it (reference: install
     `sudo`, add the invoking or repository-owning user to the sudo
     group). When running as non-root **without** such a path, the
     installer MUST print actionable guidance (e.g. the exact `su`
     command) instead of a bare "must run as root".

   All fixes are host-level settings: they survive `oaap uninstall`
   and are NOT reverted by it (documented behavior). They are also
   available standalone and repeatable via the `prepare` mode, e.g. for
   machines installed before this capability version.
3. **Preflight** — verify the operating environment: OS baseline
   present, container runtime available, sufficient resources (providers
   MUST document their minimums), required ports free. On failure:
   report all problems in human-readable form and terminate **without
   changing the system** (a runtime installed in step 1 with consent
   remains — it is an explicitly requested change).
4. **Install core** — install and start the core capabilities
   `oaap.core.gateway`, `oaap.core.identity`, `oaap.core.portal`. These
   ship with the installer; they are never fetched from an app store
   (bootstrap problem — the store itself needs the core).
5. **Generate secrets** — all platform secrets are generated locally and
   randomly, unique per installation. There are **no default
   credentials** of any kind.
6. **Hand over** — print the setup URL together with a **one-time setup
   token** to the console. The portal's first-run wizard requires this
   token and creates the first admin user; until that user exists the
   platform serves nothing else (RFC-0002). The wizard MAY additionally
   ask **what the node is for** (2.5) — the natural moment for a
   question that describes the machine. It MUST be optional and MUST
   default to "nothing special".

Running `bootstrap` on a machine that already hosts a platform MUST NOT
destroy or reconfigure anything; the installer terminates with a clear
message.

### 2.3 Node commands

Every node provides a local command-line entry point (reference name:
`oaap`; providers MAY rename but MUST provide equivalents):

- `oaap status` — one-screen health summary of **this node**: core
  services up/down, disk space, platform version, the node's profiles
  (2.5), since 0.3.7 the node's **care state** (`oaap.core.updates`
  2.6: reboot required, automatic updates, gateway listeners — each
  line with its recommendation), and (on workers, later) connection
  state to the controller. Intended for technicians and service
  partners; end users consume health through the portal, which is
  responsible for whole-landscape health (RFC-0003).
- `oaap node care` / `oaap node care auto-updates on` /
  `oaap node care reboot-window <HH:MM|off>` (0.3.7, `oaap.core.updates`
  2.6) — show the care state, measured afresh; switch the
  distribution's automatic security updates on, the platform writing
  the switch itself; set or clear the hour at which the node reboots
  itself after a kernel update. `care` alone is a display and MAY run
  unprivileged (it then shows the last measurement); the two settings
  MUST require local administrator privileges.
- `oaap node care reboot at <YYYY-MM-DD HH:MM | now> --reason "…"
  [--critical]` / `oaap node care reboot cancel` /
  `oaap node care protect <instance> --reason "…" [--until YYYY-MM-DD]`
  / `oaap node care release <instance>` (0.3.8, `oaap.core.updates`
  2.7, RFC-0069) — plan a reboot by hand with a reason, or cancel the
  stored plan (a computed one returns the next minute with a fresh
  lead); protect an instance against a `care` reboot until a day
  (default 7 days, at most 30), with a reason, or release it. All four
  MUST require local administrator privileges and are filed in the
  tenant logs (`oaap.core.tenant` 1.7). The care display shows the
  plan, its urgency and the live protections. (RFC-0069 wrote
  `oaap instance protect`; the reference puts every care verb under
  `node care`, one door for the host's care.)
- `oaap node show` / `oaap node add-profile <p>` /
  `oaap node remove-profile <p>` (RFC-0011) — read and change what this
  node is for (2.5). `show` is a pure display and MAY run unprivileged;
  changes MUST require local administrator privileges. Adding a profile
  that widens what the platform may do SHOULD state the trade in the
  same breath.
- `oaap version` — platform version of this node.
- `oaap setup-token` — print the setup URL and one-time setup token
  again, for finishing an interrupted installation (e.g. over SSH when
  the console output was lost). Only valid while the first admin does
  not yet exist; once setup is completed the command MUST refuse and
  say so. Requires local administrator privileges.
- `oaap uninstall [--purge] [--yes]` — remove the platform from **this
  node**: stop and remove all core services and platform artifacts so
  that a fresh `bootstrap` is possible afterwards. User data is
  **kept** by default; `--purge` additionally deletes all platform
  data. The command MUST require an explicit confirmation unless
  `--yes` is given, and MUST require local administrator privileges.
- `oaap update` — **reserved**. Platform updates are performed by a
  single update engine on the node (specified in a future update
  capability) with three triggers: the portal (default for end users),
  a scheduler (automatic updates), and this command (technicians,
  service partners, and recovery when the portal is unavailable).
  Until that capability exists, implementations MUST reject the
  command with a clear message.
- `oaap user list` / `oaap user password <username> [password]`
  (RFC-0008) — a rescue path for exactly the scenario `oaap
  setup-token` already covers for the very first login: the portal
  (or the operator's session) is unusable and there is no other way
  back in. `list` prints every account's roles, groups and active
  state (never a password hash); `password` sets a new password for
  one account (prompted, hidden input, if not given as an argument)
  and signs out that account's existing sessions, same as a
  self-service password change. Requires local administrator
  privileges — root already implies full control of the user store
  (a file on disk), so this adds no new trust boundary, only a safer,
  audited-by-being-explicit path than editing the file by hand.

### 2.4 Handover contract

After successful bootstrap, **all** further administration happens in
the portal. The installer performs no post-setup configuration and is
not needed again until a `join` or reinstall.

### 2.5 Node profiles (RFC-0011)

A node carries a set of **profiles** describing what it is for. The set
is part of the node's own state, **empty by default**, and a node with
no profile MUST behave exactly as a node that knows nothing about
profiles — including after an update.

- **Only profiles that have an effect exist.** An implementation MUST
  reject an unknown profile name rather than store it, and MUST ignore
  an unknown name that reaches its state file by other means. A profile
  that can be set and does nothing is a silent misconfiguration.
- **Profiles are not authorization.** They gate *platform behaviour*,
  never a person's access to anything; who may do what stays a question
  of roles and groups (RFC-0002/0007/0008). They are also not the
  topology (RFC-0003): a worker can be a development node, so can a
  controller.
- **Visible, not hidden state.** `oaap status` and the portal's health
  page MUST state the node's profiles, so a node that behaves
  differently from its neighbour explains itself.
- **Set on the machine.** Profiles MUST be changeable only through the
  node's own command line (local administrator = `server_admin`,
  RFC-0008) — with exactly one exception, the first-run wizard (2.2),
  which is authorised by the setup token and MUST be refused once the
  first admin exists. The reason is structural: a profile that the
  portal could grant itself would not be a per-node decision at all,
  and `dev` below deliberately makes the portal more powerful.

**Defined profile in 0.3: `dev`** — this node is a workbench. Its
effects live in `oaap.apps.runtime` 2.6 and are exhaustive: the portal
may create test instances, and it may install from a package source
that no configured store source lists. Everything else is unchanged.
Implementations MUST NOT attach further behaviour to `dev` without
specifying it.

**Defined profile in 0.3.2: `store`** — this node carries the managed
Postgres of `oaap.data.store` 0.1. Its effect is exhaustive and lives
entirely in that spec: the `store` platform service is started (and
kept up to date) only on a profiled node; a node without it MUST report
`store: not carried` and MUST NOT run the service. This is the first
profile whose absence removes a **capability** (data-model/twin) rather
than a convenience — the health page and the portal MUST say so in
those words, not merely omit the option.

**Defined profile in 0.3.3: `broker`** — this node carries the MQTT
broker of `oaap.events.broker` 0.1, **independent of `store`**: a
back-office tenant has a twin but no reason to run real-time messaging.
Like `store`, its effect is exhaustive and lives entirely in that spec,
and the platform service is started/stopped (and kept up to date) only
on a profiled node. The raw device port that spec establishes is
published only when the node ALSO carries `exposed` — `broker` alone
never opens a port on the host.

**Since 0.3.4, `broker` also carries the event relay** of
`oaap.data.twin` 0.3 (§2.13 there): `oaap node add-profile broker`
starts `broker` and `relay` together, `remove-profile` stops both — the
relay's watermark stays in each tenant schema, so events recorded
meanwhile are published once the profile is back. Its secret,
`BROKER_RELAY_KEY`, is generated by the installer and, on a node that
reaches this version by updating, by the migration step — on every
node, whether or not it carries `broker`, like
`STORE_SUPERUSER_PASSWORD` before it. Every compose call that
(re)creates the broker, the update's own included, MUST name the
`exposed` overlay when both profiles are held (`oaap.events.broker`
§2.1).

**Defined profile in 0.3.5: `sideload`** (RFC-0037 D1) — on this node a
`server_admin` may install an **uploaded** package straight into a
**production** instance from the portal. Its effects are exhaustive and
live in `oaap.apps.runtime` 2.14.2: create a production instance from an
uploaded package, update an existing one from an uploaded package, and
nothing else. It does **not** imply `dev` and `dev` does not imply it; a
node may hold both.

This profile is the one whose cost has to be stated, the way `dev`'s
was. `oaap.apps.runtime` 2.6 holds the property that *a compromised
portal can at worst install apps the operator already chose to trust*,
because the portal names an app id and the host resolves it against the
configured sources. **On a `sideload` node that property is given up for
production:** a compromised portal, or a stolen `server_admin` session,
can put arbitrary code into a production instance. The compensating
controls are the whole design — off by default, set at the machine,
`server_admin` only, the envelope shown in full and confirmed, a visible
origin, an audit entry, and the ordinary rollback — and whether the
trade is right is a **per-node** decision. It is reasonable on a node
that runs its owner's own apps and questionable on one that hosts other
people's tenants.

Removing it stops the portal offering uploads. Nothing that was
sideloaded is removed or changed: such instances keep running, can still
be updated at the machine, and can still be rolled back.

**Defined profile in 0.3.6: `gateway-only`** — on this node the per-
instance gateway listeners (RFC-0005 level 1, default 8100–8199) are
**not reachable from the network**; apps are reached through the gateway
on 80/443 by name. Its effect is exhaustive: the bind address under which
the node publishes that range changes from all interfaces to loopback.
The listeners themselves, the routes, 80 and 443 are unchanged. Without
the profile the range is published on all interfaces, as before.
Implementations MUST apply it to every way the gateway is (re)created —
an update included — and MUST NOT depend on a per-caller file set for
that. Recreating the gateway drops its links to the app networks
(RFC-0016): whatever recreates it MUST restore them in the same step, and
MUST report each network it could not restore and end with an error
(0.3.12). All apps are away for that time — measured 26 to 38 s with 78
networks. A node SHOULD carry it when it has a public address and no host
firewall in front. It is **not** a firewall: it does not govern 80, 443,
the `exposed` ports or any other service. Verification MUST happen from
another machine; a scan from the node itself passes either way.

**Defined profile in 0.3.10: `fleet-hub`** (RFC-0085 §8) — this node's
broker collects the fleet's reports, and the platform service `fleet`
watches them: it reads every node's `alive`, `status`, `events` and
`broker` (directly or through an entry's bridge) and the bridges' state
as the platform principal `oaap.watch` (`oaap.events.broker` 0.3), and
writes what it saw into the node's data directory. The judging and the
mail are the node's minute job (`oaap.core.notifications` 0.6:
`node.silent`, `bridge.down`, `broker.queue`, `node.loss`; 0.8: `link.down`
from the fleet service's `affected.json`, RFC-0087 §6). It needs
`broker` and `store`; `add-profile` refuses without them, and
`remove-profile broker`/`store` refuses while `fleet-hub` is held. Every
compose call for `fleet` MUST name the `broker` and `store` profiles and
the broker's overlay with it: a service whose dependency sits in an
inactive profile is "undefined" to compose (measured on oaap-test
2026-11-12). `oaap fleet hub show` states what the service sees.
Since 0.3.11 (RFC-0085 A4 §18) the same minute job also watches the
hub's own bridges: one that has been down for 10 minutes and whose
broker log shows no `Connecting bridge entry-<e>` in that time is stuck
(Mosquitto issue #3049); the job restarts `oaap-broker-1`, at most every
30 minutes, doubling up to 6 hours, and records it in
`data/fleet/kicks.json` and the fleet log (`bridge.kick`). A bridge file
written by a pairing in an older form is rewritten with the same keys
(the old one kept in `data/fleet-pair/`) and the broker restarted once;
a hand-made file is never touched. On a `broker` node that is an entry,
the broker watch reads the `alive` of the nodes paired through it and the
minute job raises `node.silent` for one that falls silent while its hub
has been away for 10 minutes; the entry's broker document names them
(`held`) and the hub opens nothing of its own for them.

**Restore** (`oaap.data.backup` 2.3): profiles describe the machine,
not the service, and are therefore **not** restored from a backup.

### 2.6 What the node calls itself (0.3.9, RFC-0082)

A node declares three things about itself, for the fleet -- not a name
anybody outside needs to know:

- **Alias** -- `[a-z0-9][a-z0-9-]{0,38}[a-z0-9]`, e.g. `oaapx01`: the node's
  identifier in mail subjects, archive names, the fleet document and
  (RFC-0082 stage 2) the topic tree. **Unset, it is the OS hostname**,
  first label, lowercased, any other character a hyphen.
- **Place** -- 0 to 6 levels, each `[a-z0-9][a-z0-9-]{0,30}`, written
  `de/datacenter1/group3`: the prefix under which the node will appear in a
  topic tree. Empty by default.
- **Tags** -- up to 10 flat labels of the same rule (`kunde-cls`, `test`):
  groups across the hierarchy.

Rules:

- Kept in `apps/node-identity.json` (0644 -- the portal reads it, nothing
  secret), written only on a change; every change is a line in the node's
  log (`node.identity`). A stored value that breaks a rule is **ignored, not
  trusted** (as profiles are, 2.5) -- a hand-edited or restored file must not
  put a slash into a topic.
- **Nothing changes until an alias is set:** mail subjects keep the external
  host name, archives the raw hostname. Readers that match on the old name
  (a receiver's `backup-receive.sh --source`) must be told the new one; the
  command says so.
- The file also carries `default`, the normalized hostname, kept current by
  the minute job -- the portal's container cannot see the host's name.
- Set by **`server_admin`** only: `sudo oaap node alias|place|tags <value>`
  (`-` resets), or the form under *Gesundheit -> Knoten* (a spool request
  `node-identity`, judged again from the actor's record). `oaap node show`
  and `oaap node alias` print all three.
- **Uniqueness** cannot be known on one node; it is checked where nodes meet
  (FleetView, a broker -- RFC-0082 stage 3).
- The alias **travels with the node archive** (it lives in `apps/`); the
  restore prints "this node calls itself ... -- if this is a COPY, give it
  its own" (`oaap.data.backup` 2.3).

### 2.7 The text menu (0.3.13)

`oaap menu` leads an operator to the common tasks by numbers, for commands
whose syntax nobody keeps in mind. It is a way to the commands of 2.3, not
a second door: every change it makes is one ordinary command.

- It MUST run what it shows and nothing else, and it MUST NOT hold rules
  of its own; refusals are those of the command.
- Two keys mean the same **everywhere**, text prompts included: `0` goes
  one step back, `q` quits. No entry may use them. End of input and Ctrl-C
  at a prompt quit. Every key a screen offers stands on **its own line**,
  all keys in one column, back and quit last (0.3.14).
- A change MUST be described in words, followed by the exact command, and
  MUST start only after the operator typed `j`. An empty line or any other
  key starts nothing. A command that only reads runs without a question.
- Instances, tenants, apps and persons are **chosen from a numbered list**,
  not typed. Long lists come in pages and can be narrowed by letters; a
  row keeps its number while they are.
- `oaap menu 2 2` answers the first menus from the command line. Such
  numbers MUST NOT confirm a change; a wrong one discards the rest.
- Numbers of entries are stable: a new entry goes to the end.
- It MUST NOT offer what cannot be taken back or shows a secret (removing
  with data, keys, uninstall): these stay with the command or the portal.
- It needs a terminal and local administrator privileges, no additional
  package, and stays readable at 45 columns. Names from tenants and
  packages MUST be shown without control characters.

Stage 1: node state; updating the platform, bulk runs (all, one tenant or
some apps; `oaap.core.portal` 2.7) with their progress and stop; per app
log, restart, standby, maintenance, address; backup schedule and a backup
now. The language is the portal's (German); the commands stay English.

## 3. Configuration

Configurable at install time (sensible defaults for everything):

- HTTP/HTTPS ports of the gateway (default 80/443)
- Data directory for all platform state (provider-defined default)
- Hostname/IP used in the printed setup URL
- Server-readiness consent for non-interactive runs (provider-defined
  flags; reference: `OAAP_SERVER_MODE=1|0` for keep-awake,
  `OAAP_STATIC_IP=current|<address>|skip` for the stable address,
  `OAAP_WLAN_WATCHDOG=1|0` for wireless resilience)

Everything else is configured in the portal after setup.

## 4. Security requirements

- No default passwords or preshared secrets; every secret is generated
  locally at install time.
- Until the first admin exists, only the setup wizard route is reachable
  and it requires the one-time setup token; every other route is denied
  (default deny, RFC-0002).
- The setup token is invalidated the moment the first admin is created;
  the wizard is disabled afterwards.
- The installer MUST NOT transmit any data off the machine (no
  telemetry, no registration) — the platform works fully offline after
  the installation artifacts are available.

## 5. Conformance tests (described)

1. **Happy path**: on a freshly prepared machine, `bootstrap` exits
   successfully, prints setup URL and token; the wizard is reachable at
   the URL.
2. **Default deny before admin**: before the first admin exists, every
   route except the wizard is denied.
3. **Token required**: the wizard refuses to run without the valid
   setup token.
4. **Wizard closes**: after admin creation, login works and both wizard
   and token are permanently invalid.
5. **Idempotence**: re-running `bootstrap` on an installed system
   changes nothing and says so.
6. **Preflight safety**: with a missing prerequisite (e.g. no container
   runtime), the installer reports the problem and leaves the system
   unchanged.
7. **Node status**: after bootstrap, `oaap status` reports all core
   services healthy; stopping a core service is reflected on the next
   invocation.
8. **Offline**: bootstrap and operation succeed without internet access,
   given locally available installation artifacts.
9. **Uninstall round-trip**: `oaap uninstall --yes` removes the platform;
   a subsequent `bootstrap` on the same machine succeeds. Without
   `--purge`, platform data survives the round-trip; with `--purge`,
   no platform data remains.
10. **Token recovery**: before the first admin exists, `oaap setup-token`
    prints the valid setup URL and token; after setup is completed it
    refuses with a clear message.
11. **Runtime provisioning**: on a supported Linux without a container
    runtime, the installer offers to install one; with consent the
    subsequent bootstrap succeeds, without consent preflight fails and
    the system is unchanged.
12. **Keep-awake**: on a system with sleep/suspend enabled, the
    installer offers the keep-awake fix; with consent, suspend and
    hibernate are inhibited (reference: sleep targets masked, lid/key
    handling overridden) and the setting survives a reboot; without
    consent the system is unchanged.
13. **Stable address**: on a DHCP-configured system, the installer
    offers to make the current address permanent or to set a chosen
    free address; with consent the address is statically configured and
    survives reboot and DHCP-lease changes; choosing the current
    address does not interrupt existing connections; the gateway,
    network, and broadcast addresses and an address that answers on the
    network are refused; a changed address is activated only at the
    next boot; without consent the system is unchanged. A backup of the
    previous network configuration exists and the rollback is
    documented.
14. **Prepare mode**: `prepare` runs only the server-readiness step,
    also on a machine with an existing platform installation, which it
    leaves untouched; running it twice is harmless (idempotent).
15. **Admin access**: on a system without a privilege-escalation path
    for the regular user, a root run offers to establish it (with
    consent the user's `sudo` works after re-login; without consent
    the system is unchanged), and a non-root run prints actionable
    guidance instead of failing bare.
16. **User rescue**: `oaap user list` shows every account's username,
    roles, groups and active state and never a password hash;
    `oaap user password <username> <newpw>` changes only that
    account's password and signs out its existing sessions (its next
    request, even mid-session, is rejected); a nonexistent username is
    refused with a clear message and no side effect; running without
    root is refused.

17. **Wireless resilience**: on a wireless node the installer offers the
    resilience fix; with consent the retry limit is gone and the
    periodic check is active and survives a reboot; a simulated
    connection loss is recovered without anyone touching the machine;
    with a gateway that does not answer probes the step refuses and
    explains why; on a wired node the step does nothing; the rollback
    restores the previous behaviour.
18. **Node profiles** (RFC-0011): a fresh node reports no profile and
    behaves as before; `oaap node add-profile dev` is reflected by
    `oaap status`, the portal's health page, and the behaviour in
    `oaap.apps.runtime` 2.6; `remove-profile` reverts all of it; an
    unknown profile name is refused with the list of available ones,
    and an unknown name written into the node's state file by hand has
    no effect; changing profiles without root is refused; after the
    first admin exists, no portal request can change them.
19. **`store` profile** (0.3.2, `oaap.data.store` 0.1): a node without
    the profile answers `store: not carried` and never starts the
    service; `oaap node add-profile store` is reflected the same way as
    `dev` in `oaap status` and the health page, and the portal states
    that data-model/twin capabilities are unavailable on an unprofiled
    node instead of failing opaquely at first use.
20. **`broker` profile** (0.3.3, `oaap.events.broker` 0.1): settable
    independently of `store`; `oaap node add-profile broker` starts the
    service the same way `store` does; adding or removing `exposed`
    while `broker` is held republishes/unpublishes the raw device port
    without a container restart the operator has to trigger by hand.
21. **`broker` carries the relay** (0.3.4): adding the profile starts
    `relay` beside `broker`, removing it stops both; a node updated to
    this version has `BROKER_RELAY_KEY` afterwards whether or not it
    carries `broker`; and an update of a node holding `broker` AND
    `exposed` leaves port 1883 published.

## 6. Dependencies

None — `oaap.core.host` is the foundation. It **bootstraps**
`oaap.core.gateway`, `oaap.core.identity`, and `oaap.core.portal`, which
MUST be part of every provider's installer distribution.

## 7. Maturity

`draft` — becomes `beta` once the reference implementation passes the
described conformance tests end-to-end.

## German summary / Deutsche Zusammenfassung (`oaap user`, v0.2.1)

**Neuer Rettungsweg (2.3):** `oaap user list` zeigt alle Benutzer samt
Rollen/Gruppen/Status direkt aus der Datei — kein Portal-Login nötig.
`oaap user password <benutzer> [passwort]` setzt ein neues Passwort
(ohne Angabe: versteckte Eingabeaufforderung) und meldet bestehende
Sitzungen dieses Benutzers automatisch ab. Beides erfordert root — wer
root auf der Maschine hat, hat ohnehin volle Kontrolle über die
Benutzerdatei; der Befehl macht den sicheren Weg nur bequemer als
Handbearbeitung der Datei. Anlass: Jörg hat sich auf `oaap-bernd`
ausgesperrt (falscher Benutzername probiert) — mit `oaap user list`
wäre das sofort sichtbar gewesen.

## Deutsche Zusammenfassung (Knoten-Profile, v0.3.0)

**Ein Knoten sagt jetzt, wofür er da ist (2.5, RFC-0011).** Er trägt
null oder mehr **Profile**; ohne Profil verhält er sich exakt wie
bisher — auch nach einem Update. Sichtbar sind sie in `oaap status` und
auf der Gesundheitsseite, damit niemand rätseln muss, warum eine
Maschine sich anders verhält als ihre Nachbarin.

**Gesetzt wird auf der Maschine**, mit `sudo oaap node add-profile dev`
(anzeigen: `oaap node show`). Genau eine Ausnahme: Der
Einrichtungsassistent fragt beim allerersten Start danach — der
natürliche Moment, und autorisiert durch das Setup-Token. Danach kann
kein Portal-Aufruf mehr etwas daran ändern.

**Warum diese Härte?** Weil das Profil `dev` das Portal absichtlich
mächtiger macht (es darf dann aus jeder genannten Git-Quelle
installieren). Ein Profil, das sich das Portal selbst geben könnte,
wäre keine Entscheidung je Knoten, sondern nur eine umständliche
Schreibweise für „gilt überall". Deshalb: Maschine oder Assistent,
sonst nichts.

**Es gibt nur Profile, die etwas bewirken.** Ein unbekannter Name wird
abgelehnt statt gespeichert — und einer, der von Hand in die Datei
gerät, bleibt wirkungslos. Ein Profil, das man setzen kann und das
nichts tut, wäre eine stille Fehlkonfiguration.

**Beim Wiederherstellen** aus einem Backup werden Profile **nicht**
übernommen: Sie beschreiben die Maschine, nicht den Dienst.

## Deutsche Zusammenfassung (Profil `store`, v0.3.2)

**Zweites Profil, erstes mit einer echten Fähigkeit dahinter.** `dev`
macht das Portal mächtiger; `store` entscheidet, ob ein Knoten
überhaupt das verwaltete Postgres aus `oaap.data.store` trägt — und
damit, ob Digitaler Zwilling und Typregister auf diesem Knoten möglich
sind. Ohne das Profil sagt `oaap data store status` ausdrücklich
„nicht getragen", statt den Dienst gar nicht zu erwähnen oder beim
ersten Zugriff unklar zu scheitern. Ein Knoten, der das Profil neu
bekommt, erhält den Dienst beim nächsten Update; einer ohne wird nie
angefasst — kein Postgres auf dem Raspi, das niemand wollte.

## Deutsche Zusammenfassung (Relais am Profil `broker`, v0.3.4)

**`broker` bringt jetzt das Ereignis-Relais mit** (`oaap.data.twin`
0.3): `oaap node add-profile broker` startet Broker und Relais
gemeinsam, `remove-profile` stoppt beide. Der Stand, bis wohin
veröffentlicht wurde, liegt in jedem Mandantenschema — was in der
Zwischenzeit geschrieben wird, geht raus, sobald das Profil wieder da
ist.

**Das Geheimnis des Relais** (`BROKER_RELAY_KEY`) entsteht bei der
Installation bzw. beim Update — auf jedem Knoten, auch ohne `broker`,
damit es am Tag des Profilwechsels schon da ist.

**Ein Fund beim Bauen, gleich behoben:** `oaap update` hat den Broker
bisher ohne die Zusatzdatei für den Geräte-Port neu erzeugt. Auf einem
Knoten mit `broker` **und** `exposed` wäre Port 1883 nach jedem Update
zu gewesen. Noch trägt kein Knoten beide Profile.

## Deutsche Zusammenfassung (Profil `broker`, v0.3.3)

**Drittes Profil, unabhängig vom zweiten.** `broker` entscheidet, ob ein
Knoten den MQTT-Broker aus `oaap.events.broker` trägt — getrennt von
`store`, weil ein reiner Backoffice-Mandant einen Zwilling hat, aber
keine Echtzeit-Geräte oder -Browser. Wie bei `store` startet und stoppt
das Profil selbst einen echten Dienst. Der rohe Geräte-Port dieses
Dienstes öffnet sich nicht schon mit `broker` allein, sondern erst,
wenn der Knoten zusätzlich `exposed` trägt — Auf- und Abnehmen von
`exposed` wirkt sofort, ohne dass der Betreiber den Container selbst
neu starten muss.

## Deutsche Zusammenfassung (WLAN-Absicherung, v0.3.1)

**Ein misslungener Handshake darf einen Knoten nicht dauerhaft
aussperren.** Der Anlass ist der Raspberry Pi vom 7./8.8.: Beim Wechsel
zwischen den Funkzellen eines Mesh-Netzes scheitert der Handshake
gelegentlich, NetworkManager hält das für ein falsches Passwort, fragt
nach Zugangsdaten — und bekommt auf einer Maschine ohne Bildschirm
keine Antwort. Nach zwei Minuten gibt er endgültig auf und versucht es
**nie wieder**. Einmal 38 Stunden offline, bei laufender Maschine.

Der Installer bietet auf WLAN-Knoten jetzt zwei Handgriffe an
(nachfragen, nicht stillschweigend; `OAAP_WLAN_WATCHDOG=1` für
unbeaufsichtigte Installationen): die Wiederholungsgrenze aufheben und
einen Zwei-Minuten-Wächter einrichten, der das Standard-Gateway prüft
und die Verbindung sonst zurückholt.

**Zwei Ehrlichkeiten dazu**, beide in der Spec verankert:

- Das behandelt das **Symptom**, nicht die Ursache (Zugangspunkte und
  NetworkManager sind sich uneinig). Der Knoten sagt das auch so.
- Der Wächter wird **nicht** eingerichtet, wenn das Gateway schon bei
  der Installation keine Pings beantwortet — sonst würde er in einer
  Endlosschleife alle zwei Minuten neu verbinden. Dann lieber gar
  nichts, mit Begründung.

Warum das überhaupt Plattformsache ist: Unsere Knoten sind dem Zielbild
nach **kopflose Geräte** — Werkstattrechner, IoT-Gateway am Standort.
Dort steht niemand, der ein Passwort nachreicht.

## Deutsche Zusammenfassung (2.3, v0.3.8 — Neustart-Plan und Schutz, RFC-0069)

Vier Befehle mehr unter `oaap node care`: `reboot at "2026-11-07 04:15"
--reason "…"` plant einen Neustart von Hand (mit `--critical` als
kritisch), `reboot cancel` nimmt den gespeicherten Plan zurück (ein
berechneter kommt eine Minute später mit frischem Vorlauf wieder),
`protect <instanz> --reason "…" [--until 2026-11-12]` schützt eine
Instanz gegen einen Pflege-Neustart (Standard 7 Tage, höchstens 30),
`release <instanz>` hebt den Schutz auf. Alle vier brauchen
Administratorrechte und stehen im Mandanten-Log. Die Anzeige zeigt
Plan, Dringlichkeit und Schutze.

## Deutsche Zusammenfassung (2.3, v0.3.7 — der Pflegestand in `oaap status`)

`oaap status` zeigt seit 0.3.7 den **Pflegestand** des Knotens
(`oaap.core.updates` 2.6): Neustart nötig (laufender gegen installierter
Kernel), automatische Updates (Programm, Schalter, Zeitgeber), die
Gateway-Listener — jede Zeile mit ihrer Empfehlung. Dazu `oaap node
care` (Anzeige, frisch gemessen), `oaap node care auto-updates on` und
`oaap node care reboot-window 04:15 | off`. Die Anzeige darf ohne
`sudo` laufen und zeigt dann die letzte Messung; die beiden Einstellungen
brauchen Administratorrechte.

## Deutsche Zusammenfassung (2.5, v0.3.6 — das Profil `gateway-only`)

Ein Knoten mit öffentlicher Adresse soll nur über das Gateway und seine
Namen erreichbar sein. `sudo oaap node add-profile gateway-only` bindet
die Instanz-Ports 8100–8199 an Loopback und erzeugt nur das Gateway neu;
`80` und `443` bleiben. Das ist **keine Firewall** — es schließt genau
diese Portreihe. Prüfen muss man von einer anderen Maschine aus.

## Deutsche Zusammenfassung (2.5, v0.3.5 — das Profil `sideload`)

Ein neues Knotenprofil, **ab Werk aus** und nur an der Maschine
einschaltbar (`sudo oaap node add-profile sideload`). Es erlaubt genau
zweierlei und sonst nichts: ein `server_admin` darf im Portal ein
**hochgeladenes** Paket in eine **Produktiv**-Instanz installieren — in
eine neue oder in eine bestehende. Es zieht `dev` nicht nach sich und
`dev` nicht dieses; ein Knoten darf beide tragen.

**Der Preis, offen gesagt** — so wie er seinerzeit für `dev` genannt
wurde: Normalerweise gilt, dass ein gekapertes Portal schlimmstenfalls
Apps installieren kann, denen der Betreiber ohnehin vertraut, weil das
Portal nur eine App-Kennung nennt und der Knoten sie gegen die
eingetragenen Quellen auflöst. **Auf einem `sideload`-Knoten gilt das für
Produktion nicht mehr:** Ein gekapertes Portal oder eine gestohlene
Administrator-Sitzung kann beliebigen Code in eine Produktiv-Instanz
bringen. Dagegen steht die ganze Bauform — aus ab Werk, an der Maschine
geschaltet, nur `server_admin`, Rahmen vollständig gezeigt und
bestätigt, Herkunft sichtbar, Protokolleintrag, normaler Rückschritt.
Ob der Tausch richtig ist, ist eine Entscheidung **je Knoten**: auf einem
Rechner mit den eigenen Apps vernünftig, auf einem mit fremden Mandanten
fragwürdig.

Das Profil wieder wegzunehmen nimmt dem Portal den Upload — es entfernt
und ändert **nichts** an dem, was schon sideloaded wurde.


## Deutsche Zusammenfassung (0.3.11 — Wachhund und Urteil am Eingang)

Der Minutenjob einer Zentrale (`fleet-hub`) startet ihren Broker neu, wenn
eine ihrer Brücken hängt: zehn Minuten getrennt und in dieser Zeit kein
einziger Verbindungsversuch im Log (bekannter Fehler von Mosquitto 2.0.18,
so am 20.11. mit der Brücke zu oaapx01 geschehen). Höchstens alle 30
Minuten, der Abstand verdoppelt sich bis sechs Stunden; jeder Neustart
steht in `data/fleet/kicks.json` und im Flottenprotokoll. Eine
Brückendatei der Kopplung in alter Form wird einmal mit denselben
Schlüsseln neu geschrieben. Ein Eingang beurteilt die über ihn gekoppelten
Knoten jetzt selbst, solange ihre Zentrale fehlt, und meldet `node.silent`
über seine eigenen Verteiler; die Zentrale überlässt ihm diese Knoten.

## Deutsche Zusammenfassung (2.7, v0.3.13 — Textmenü)

`oaap menu` führt über Nummern zu den häufigen Aufgaben, damit man die
Befehle nicht behalten muss. `0` ist überall Zurück, `q` überall Beenden.
Vor jeder Änderung stehen ein Satz und der genaue Befehl, erst `j`
startet. Apps, Mandanten und Personen wählt man aus Listen. `oaap menu 2 2`
springt direkt an eine Stelle, bestätigt aber nie. Löschen mit Daten,
Schlüssel und Deinstallation gibt es im Menü bewusst nicht. Stufe 1:
Zustand, Aktualisieren und Neubauen, Apps, Sicherung.
