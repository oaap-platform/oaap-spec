# oaap.apps.runtime — App Runtime

- **ID:** `oaap.apps.runtime`
- **Version:** 0.2.124 (**a folder a package names is a folder of the package**: no part of its path is a link, 2.55; reference 0.1.590). 0.2.123 (**a short link belongs to the instance, not to its name**, 2.44; reference 0.1.587). 0.2.122 (**what a removed app left goes only to the same app, and an app that takes its name is not its successor**, 2.25; reference 0.1.586). 0.2.121 (**what is held under an instance's name follows a rename and never reaches the next instance**, 2.25; reference 0.1.585). 0.2.120 (**the envelope covers what a package reaches inside the platform**: data, events, keys, business roles, 2.14; reference 0.1.584). 0.2.119 (**what a short-link service answers is bounded, and costs only its own tenant**, 2.44; reference 0.1.583). 0.2.118 (**a container name never replaces another instance's**, 2.12; bounds for `uses`, 2.34; a look into an image is bounded, 2.31; reference 0.1.582). 0.2.117 (**course material never follows a participant's link**, 2.21; reference 0.1.581). 0.2.116 (**two acts on one list, and dates that move while the daily sweep runs**, 2.56.1, 2.56.2; reference 0.1.580). 0.2.115 (**a manifest is weighed before it is built**, 2.57; reference 0.1.579). 0.2.114 (**every state file of the node, not only the registry**, 2.56.1; reference 0.1.578). 0.2.113 (**changes made at the same time all stand**, 2.56; reference 0.1.577). 0.2.112 (**an own content never takes a name of the node's lists, and one tenant's damaged content never holds up the page**, 2.55.1; reference 0.1.574). 0.2.111 (**a content is at most 50 levels deep**, 2.55; reference 0.1.567). 0.2.110 (**what a package may reach**: an app-to-app link across tenants is `server_admin`'s alone, 2.11; the package path and the build directory lie in the package, and no package stands on an image the node built for an instance, 2.14; reference 0.1.562). 0.2.109 (**a content package** and the type `case-process`, 2.55.2; the names of the types are data, not code; RFC-0161 stage 3; reference 0.1.561). 0.2.108 (**a tenant's own content**: upload, „Als Vorlage speichern“ through the setup door, 2.55.1; RFC-0161 stage 2; reference 0.1.560). 0.2.107 (**what an app brings for other apps**: manifest 0.38 `content`, `content_types`, `setup_recipes`, 2.55; RFC-0161 stage 1; reference 0.1.557). 0.2.106 (**MQTT for app instances**: manifest 0.37 `mqtt` and `instance_rights.mqtt`, reserved service names, 2.54; RFC-0162 stage 1; reference 0.1.555). 0.2.105 (**an app says what a screen may show**: manifest 0.36 `display`, 2.32.10; RFC-0159 §14.3; reference 0.1.554). 0.2.104 (**until when is my data in an archive**: manifest 0.35 `backup.covered` -- after every successful archive the platform writes the start of the run into the named storage; `oaap.data.backup` 2.10, RFC-0076 §5, reference 0.1.537). 0.2.103 (**the catalog for the gateway**: manifest 0.34 `mcp_catalog.roles` -- an app opens its MCP catalog to the gateway's principal at the discovery door, calls keep the route's roles; 2.32.8, RFC-0073 §16 D15a, reference 0.1.535). 0.2.102 (**the tenant's front**: manifest 0.33 `front` -- the app may be shown on its tenant's address, the place moves to `<portal name>.<address>`; `session`, `when` -- 2.53, RFC-0115 §18, reference 0.1.522). 0.2.101 (**calls without a person**: manifest 0.31 `services.<s>.calls` -- the one path under which other apps of the tenant call the service through a destination `app:<instance>`, never `/`, never `..`; recorded on the service, asked by the destination listener -- 2.52, RFC-0146 §15, reference 0.1.508). 0.2.100 (**an app's own API as an offering**: manifest 0.30 `apis` -- name, title, a prefix under a route with sign-in, an OpenAPI file in the package that the node hands to the portal; a subscription key reaches only these prefixes, 2.51, RFC-0147 §11; reference 0.1.500). 0.2.99 (**a route opened per instance**: manifest 0.29 `routes[].may_be_public` lets the tenant admin or the operator serve that route without login for one instance, with a second confirmation; the record keeps the declaration (`public_optional`) and the decision (`public_opened`) apart, the site applies it, never a rehearsal, maintenance or `login_required`; braked like a declared public route; **outward targets** an app names at its setup door (`kind=targets`, scheme, host and port only), read on request and after a flows release, kept dated in the record -- 2.50, RFC-0146 §14, reference 0.1.492). 0.2.98 (**the channel an instance runs on**: every instance.env carries `OAAP_INSTANCE_CHANNEL` -- `production`, `test` or `rehearsal` -- written at every install, update and promotion; a fact like `OAAP_EGRESS`; Node-RED reads only on a production instance that received a release from test -- 2.48; **flows in Git go with a promotion**: a test instance with a flows repository promotes exactly the commit it runs, refused before anything installs when that is not committed, not what runs, or not pushed; the same package version promotes the flows only; the record keeps `flows` -- 2.49, RFC-0146 §13, reference 0.1.491). 0.2.97 (**the origin per instance** (D12): an instance of a package with `instance_rights` `twin` writes in the twin under `app:<app-id>:<instance>` -- 2.47, `oaap.data.twin` 0.27 §2.35, RFC-0146 §12.6). 0.2.96 (**a write grant names its group** (D11): `write <type> --group <group type>` -- a registered group type attaching to that type; the group rides on the write binding (`group_key`), the twin lets the instance write exactly that group type, a group staying its creator's; revoking with `--group` takes only the group -- 2.47, `oaap.data.twin` 0.26 §2.34, RFC-0146 §12.4). 0.2.95 (**manifest 0.28 `instance_rights`**: a general integration package lets the tenant grant twin types (read, write as owner) and event types (publish under `app.<app-id>.<instance>.`, subscribe) per instance; the tenant admin in the portal or the operator with `oaap app rights`; registry `granted`, kept across installs; bindings `declared_as: "(instance right)"`; keys minted on the first grant; never in a rehearsal -- 2.47, RFC-0146 §12). 0.2.94 (**a warning for `service:` in an app with one service**: a storage or endpoint entry that names its service in an app with ONE service is valid, but the node gives a single service the empty name and does not honour it -- the mount is skipped, the data land in the container's anonymous volume (measured with the package `portainer` 0.1.0); validation warns, and the review of an uploaded package shows it as a note; deliberately not reinterpreted, because an instance installed that way keeps its data in that volume -- 2.12, reference 0.1.455). 0.2.93 (**manifest 0.26 `docker_socket`**: a service holds the node's Docker socket -- only with the node profile `stacks`, confirmed only at the command line (`--confirm-docker-socket`), never in a rehearsal; every route of such an app is rewritten to `server_admin` where the manifest is validated, never `public`; the package names it in `must_understand`, so an older node refuses it; the profile cannot be removed while an instance holds the socket -- 2.46, RFC-0122 §8, the package `portainer`, reference 0.1.442-0.1.444). 0.2.92 (**manifest 0.25 `open`**: where a person enters the app from the portal -- a list of `{path, roles}`, the first entry whose roles meet the caller's; the registry keeps it, the launchpad tile and the instance list open there; display only -- 2.45, reference 0.1.415). 0.2.91 (**manifest 0.24 `shortlinks: {create: true}` and `provides: [shortlinks]`**: an app asks for short links at its own door `/platform/shortlinks`, with `OAAP_SHORTLINKS_KEY` (scope `oaap.shortlinks:<name>`, an instance key) and `OAAP_SHORTLINKS_URL`; behind the door the gateway speaks to the tenant's short-link service as `platform:shortlinks` and names the instance in the source headers; an app offers the service with `provides` -- 2.44, RFC-0144 stage 1, reference 0.1.410). 0.2.90 (**`OAAP_INSTANCE_NAMES` always names `https`**, also behind an edge: the scheme the public reaches a name under, not the one the node's gateway serves -- 2.8.1, I-81, reference 0.1.399). 0.2.89 (**the image an instance runs is named after the instance**: install and rebuild build `oaap-inst/<instance>[-<service>]:<tag>` instead of the shared `oaap-app/<id>[-<service>]:<tag>` -- on a node with the containerd image store an image is gone once its last tag moves, and a rebuild or install of one instance blinded the image reading of its siblings (oaapx01 2026-11-25: 29 containers); instances built before move at their next install or rebuild, removal takes the instance's name along; a rebuild records when it pulled its base (`base.pulled`) -- RFC-0130 stage 1, reference 0.1.378). 0.2.88 (**a new version that changes the shape of an instance leaves no old container**: before the containers of the new shape are created, every container the registry records for the instance and the new shape no longer names is removed -- one service to two (`oaap-app-<inst>` to `oaap-app-<inst>-web`), two to one, a renamed service; measured 2026-11-24 with `forgejo` 15.0.11 -> two services: the old container kept running beside the new one on the same storage, two Forgejo processes on one SQLite database -- 2.12; **a version with build metadata builds**: `15.0.11+oaap.1` is valid semver but `+` is not allowed in a Docker tag, so the image tag carries `_` instead (`15.0.11_oaap.1`), and build metadata does not order (`15.0.11+oaap.1` is never older than `15.0.11`) -- reference 0.1.376). 0.2.87 (**manifest 0.23 `mcp_store: {kind}`**: an app says its MCP door is a store connector of that kind (`bookstack`, ...); the node checks only the form, the registry keeps `mcp_store`, the source list names `store_kind`, and the portal offers "Für den Chat freigeben" -- 2.32.7, `oaap.core.portal` 2.20, reference 0.1.375). 0.2.86 (**manifest 0.22 `people: {invite: true}`**: an app invites people without platform authority; the node mints `OAAP_PEOPLE_KEY` (scope `oaap.people.invite:<name>`, an instance key) and `OAAP_PEOPLE_URL`, and the gateway serves `/platform/people` on the instance's site, passed to identity -- 2.43, RFC-0126 stage 1, reference 0.1.366). 0.2.85 (**the push into the app**: manifest 0.21 `events.endpoint`; the node mints `OAAP_EVENTS_SECRET` once for such an app, writes `events-secrets.json` (root only) with every registry save, and the gateway's internal listener carries `/e/<instance>` to the declared path, without identity headers -- 2.42, `oaap.events.bus` 0.3, reference 0.1.363). 0.2.84 (**the case door records the pair**: after identity, `/platform/cases/submit` asks the twin service once more (`forward_auth` to `/bus/v1/relate`), which records which instance submits to which inbox -- the record addressed events are checked against; the request reaches the inbox unchanged and is never stopped by the record; the events door serves only `/` and `/feed` -- gateway block format 11, 2.42, `oaap.events.bus` 0.2, reference 0.1.362). 0.2.83 (**manifest 0.21 `events`**: an app declares the events it publishes (type, title, JSON schema in the package, audience) and wants (type, why); the node checks the block and every schema at install, keeps it in the registry, writes `events-catalog.json` with every registry save, mints `OAAP_EVENTS_KEY` (scope `oaap.events:<name>`, an instance key after RFC-0062) with `OAAP_EVENTS_URL`, and the gateway serves `/platform/events` on the instance's site -- 2.42, `oaap.events.bus` 0.1, RFC-0127 stage 1.2, reference 0.1.361). 0.2.82 (**the command line generates only when asked**: `oaap app config set <instance> <KEY> --generate` produces the kind the manifest declares, only into an empty key, never replacing, the value printed nowhere; `oaap app install` still generates nothing and names every empty generatable key with that command -- 2.8, BookStack stage 1, reference 0.1.359). 0.2.81 (**install watches whether the instance runs**: after every install the node watches the containers until the app answers or 20 s pass; a container that restarts, exits or is missing is said at once -- a `WARNING` with the last log lines, a `NOTE` for the portal's message, an audit line `instance.not-running` -- and the command line exits with 3; the install is not undone -- 2.11, F2 of the Forgejo upgrade measurement 2026-11-23, reference 0.1.358). 0.2.80 (**an app's own doors go to the service that owns the path**: the setup, links and assets doors on the internal listener (`/s/`, `/l/`, `/a/`) go to the service of the longest route that covers the declared path, the health doors stay at the primary -- 2.12, RFC-0110 stage 1, reference 0.1.357). 0.2.79 (manifest 0.20 **`assistant_templates: {path}`**: an app with an MCP door brings assistant templates in its package; the node copies the valid ones per tenant like its documentation, drops the others with a reason, never fails the install because of them -- 2.41, RFC-0119 stage 1, reference 0.1.342). 0.2.78 (a recipe run names itself to the setup door: `X-OAAP-Setup-Recipe: <id>@<major>` next to `X-OAAP-Setup-Actor`, only with a valid value; an app that does not know it skips the header -- 2.39, RFC-0117 stage 2, reference 0.1.338). 0.2.77 (manifest 0.19 **`mcp_content: {untrusted: true}`**: an app says its MCP door delivers foreign content such as web pages; the registry keeps it and the source list names it as `untrusted_content: true`, a proposal to the consuming gateway, never its decision -- its own block because nodes before 0.19 refuse unknown keys under `mcp:` -- 2.32.6, RFC-0116 stage 2, reference 0.1.337). 0.2.76 (every instance is told **`OAAP_EGRESS=closed|open`**: whether its tenant's egress is closed (RFC-0068), written wherever a container is (re)created -- install, restart, the move of `oaap tenant egress`; a fact, not a door: an app stops offering what cannot work there, as `recherche` drops `web_fetch` -- 2.40, RFC-0116 stage 1, reference 0.1.335). 0.2.75 (an **update from the store never goes back**: when the version the store offers is older than the one an instance runs -- a test instance the deploy hook took ahead -- the store page shows "neuer als der Store" instead of an update button, and the node refuses such an update on every store path, the test channel included; going back stays a deliberate rollback, 2.6, Jörg on oaapx01, reference 0.1.328). 0.2.74 (the setup door has a **list read**: `GET ?kind=<kind>` without `id` answers `{"v": 1, "kind", "items": [{"id", "title", "light"?, "light_min"?}]}` -- what the app has of that kind, to choose from in a recipe, never a credential, a key or an address; an older app's 400 is not a failure, 2.39, RFC-0109 §4). 0.2.73 (**each instance and link network gets its own `/26` from `172.16.0.0/16`**, chosen free of Docker's networks and the host's addresses and routes, so a node is no longer limited to Docker's ~31 default networks and needs no `daemon.json` -- 2.11, reference 0.1.317). 0.2.72 (manifest 0.18, RFC-0104 stage 2: **`setup`** -- a tenant build sets an app up through its door, `OAAP_SETUP_KEY`, the internal listener `gateway:8099/s/<name>`; **`ai_client`/`ai_gateway`** -- a chat reaches its tenant's model gateway without a key, `/platform/ai/gateways` and a via door per gateway, 2.39, reference 0.1.315). 0.2.71 (every instance is told **`OAAP_PORTAL_URL`**: its own page in the portal, as the tenant's administration reaches it -- 2.38, reference 0.1.308). 0.2.70 (every instance is told **`OAAP_IDENTITY_HEADERS`**: the identity headers this platform sets and strips everywhere else, so an app can tell which ones it may believe -- 2.37, reference 0.1.307). 0.2.69 (**an app brings its documentation**: manifest 0.17 `docs:` (help products: folder, title, language, audience, readers, folder → document type, media) and `docs_sources: {read: true}`; the node copies exactly the declared folders at every install, update, promotion and removal into the tenant's documentation directory and mounts it read-only at `/oaap/docs` into the tenant's instances that declare `docs_sources` -- 2.36, RFC-0094 stage 1). 0.2.68 (**an app signs in itself through its tenant's realm**: manifest 0.16 `identity.oidc_client` {redirect_paths, groups_claim}; once a connector made the client (`oaap.core.tenant` 2.9.2) the instance gets `OAAP_OIDC_ISSUER`, `OAAP_OIDC_CLIENT_ID`, `OAAP_OIDC_CLIENT_SECRET`, record `oidc_idp` -- 2.35, RFC-0091 stage 3). 0.2.67 (**the discovery door**: a consuming gateway's site carries, next to each door of procedure I, `/platform/mcp/discover/<source>`, which passes only the catalog requests without a person; the body goes to identity as one header -- 2.32.5, RFC-0073 §16, reference 0.1.300). 0.2.66 (**the tested package into the catalog**: `catalog-put` hands an instance's retained package to a package catalog of the node through its inbox, not released; **`visible_to`** on a catalog entry limits it to named tenants, judged by the host on every resolution -- 2.6, RFC-0050 §9, reference 0.1.295). 0.2.65 (**a declared health path the app never built** (404/405) is not the app's verdict: the probe asks its home page, and an answer below 400 there is *reachable*, the missing path named; install says so at once -- 2.11, reference 0.1.294). 0.2.64 (**an app MAY declare an `assets` door** (manifest 0.15): it names its assets -- model names, sources -- and how they hang together, and the node asks it for the fleet status document -- 2.34, RFC-0087 §8.2). 0.2.63 (**a tunnel app MAY declare a `link_state` door** (manifest 0.14): the node asks it how its tunnel and its targets are, for the fleet status document -- 2.33, RFC-0087 §8.1). 0.2.62 (**a config key MAY declare `file: true`**: its value is a file, stored as one base64 line, and the portal offers an upload -- 2.8; **a tunnel (`tun`, 2.23) is confirmed in the store** by a `server_admin`'s tick naming the app, besides `--confirm-tun` -- RFC-0060 stage 4). 0.2.61 (**promotion from a Git test instance** by its recorded commit -- 2.14.1). 0.2.60 (**a build that upgrades OS packages is built without the layer cache**, and "unchanged" compares the package lists -- 2.31.1, RFC-0071 §16; **a portal tick confirms a widening** by the fingerprint of exactly the reported lines -- 2.14, I-43). 0.2.59 (**a second kind of generated value, `vapid`**, and a build step may generate into an empty key -- 2.8, RFC-0079). 0.2.58 (**the envelope rule on every way in**: directory and
  Git installs too, the report reaches the portal, I-43, 2.14). 0.2.57 (**a second origin for the views of MCP Apps**,
  manifest 0.13 `ui_sandbox`, 2.32.4, RFC-0075). 0.2.56 (**a chat acts at its tenant's gateways as the person**,
  RFC-0074 stage 1: manifest 0.12 `mcp_client: {use: true}`, the list
  `/platform/mcp/gateways` and a via door per gateway on the chat's own site,
  procedure A; the door of 2.32.1 also strips the act assertion; 2.32.3;
  0.2.55: **sign-in settings of a gateway**, RFC-0073 stage 3: five
  platform-owned variables written when a connector made the gateway's clients,
  record `mcp_idp`; 2.32.2; 0.2.54: **the MCP door for a person**, RFC-0073 stage 2:
  `/platform/mcp/to/<source>` on a consuming gateway's own site, procedure I;
  2.32.1; 0.2.53: **MCP sources**, RFC-0073 stage 1: manifest 0.11
  `mcp: {path}` and `mcp_sources: {read: true}`, the list on a gateway's
  own site; new 2.32; 0.2.52: **what a rebuild builds from**, RFC-0071 §15:
  the retained package or the commit a Git install recorded; manifest
  0.10 `care.rebuild: self | release`, the author's promise that gates
  self-heal; new 2.31; 0.2.51: **the rebuild**, RFC-0071 stage 2: the same
  retained package on a freshly pulled base, the running image kept as
  the one predecessor, back to it when the new container does not
  answer; new 2.30; 0.2.50: **the base record**, RFC-0071 stage 1: every
  built service records the base its image stands on, and the node reads
  upstream and the advisories inside every image; new 2.29; 0.2.49:
  **the care door**, RFC-0069 stage 3: every
  instance is told `OAAP_CARE_URL`, where the node says when it reboots
  and how urgent, never which kernel; new 2.28;
  0.2.48 (**no link to an open AI gateway** from a closed instance, and the sweep
  writes the destination listener, RFC-0068 stage 3; 2.27;
  0.2.47 (**closed egress**, RFC-0068: the network of a closed instance is
  internal, one node rule, read back from Docker, fail closed; new 2.27;
  0.2.46 (**disk grants**, RFC-0063: one grant base per
  instance at `/oaap/disks`, `rslave`, the start rule before any
  container is removed, none for a rehearsal; new 2.26;
  0.2.45 (**platform keys follow the instance**, RFC-0062:
  revoked at removal, reissued at rename, renewed 30 days before they
  expire, orphans cleared at update; new 2.25;
  0.2.44 (**an app's backend opens a case**, manifest 0.9 /
  RFC-0061 §3.2: `cases: {submit: true}` hands the instance
  `OAAP_CASES_KEY` and `OAAP_CASES_URL`, new 2.24;
  0.2.43 (**`/auth/` and `/platform/` are reserved route
  prefixes**, RFC-0061 §3.0: a manifest route under either is refused at
  install, 2.4 item 1;
  0.2.42 (**a network tunnel inside one container**,
  manifest 0.8 / RFC-0060 stage 0: a service MAY declare `tun: true` and
  its container gets `/dev/net/tun` + `NET_ADMIN`, nothing else; the
  operator confirms once at install, never in a rehearsal — new 2.23;
  0.2.41 (**standby and maintenance**, RFC-0059 stage 1: an
  instance MAY be put to sleep (`state: standby`) and stays asleep over
  update, redeploy and reboot; a sleeping instance's address shows a waking
  page; a maintained instance lets only administrators pass; new 2.22;
  0.2.40 (**cohort-owned shared folders and trainer seats**,
  RFC-0058: a cohort mounts one directory into several of its instances,
  read-write or read-only, kept on the instance record; trainer seats; new
  2.21; `oaap cohort create --dry-run` creates nothing;
  0.2.39 (**shared memory per service**, manifest 0.7:
  a service MAY declare `shm`, the size of its container's `/dev/shm`;
  recorded at install and applied at every (re)creation — new 2.20;
  0.2.38 (**the store updates a NAMED instance**, 2.6: the
  request names the instance, test first where a test instance exists;
  0.2.37 (**a package catalog as a store source**, RFC-0050
  stage 2: a store source MAY be `catalog:<instance>` — an instance of this
  node whose storage carries the list and the ZIP packages; the one-click
  install gains a per-install channel choice; 2.6;
  0.2.36 (**business authorization**, `oaap.core.authorization`
  0.1 / RFC-0045 stages 1+2: manifest 0.6 may declare an `authorization`
  section; the install registers it with identity BEFORE any image is
  built, stops on a destructive change unless `--confirm-authorization`,
  and puts `OAAP_AUTHZ_URL` / `OAAP_AUTHZ_KEY` into the platform-owned
  environment — never for a rehearsal; new 2.8.3;
  0.2.35 (**`oaap cohort extend`**, RFC-0046 §5: the end of a
  course moves later and the dates computed from it move with it; 2.19;
  0.2.34 (**the cohort's daily sweep**, RFC-0046 stage 4:
  `oaap cohort sweep`, run once a day by a systemd timer, stops a cohort's
  instances after `ends` and deactivates and deletes people on their dates;
  it never deletes an instance; 2.19; 0.2.33 (**the cohort**, RFC-0046 stage 3: `oaap cohort`
  makes *N* seats — user, group, instance, seeds, material — in one tenant
  from one template file and removes them again; an instance may carry a
  `cohort` note; new 2.19. Nothing changes for a node that never runs the
  command; 0.2.32 (**resource limits per instance**, RFC-0046 §7:
  an instance may carry `resources: {memory, cpus, pids}`, set by the
  node's administrator and applied whenever its containers are created —
  new 2.18. No default, so nothing changes for an instance nobody
  limited; 0.2.31 (**destinations**, `oaap.net.destinations` 0.1 /
  RFC-0033 stage 1: manifest 0.5 may declare destination needs, a
  binding puts `OAAP_DESTINATION_<NEED>_URL` or handed-over fields
  into the platform-owned environment, and a rehearsal gets none —
  2.15.2 gains a fifth refusal, new 2.8.2. And 2.11's health endpoint
  is now ENFORCED as platform-network-only: the sentence "apps cannot
  reach that endpoint" was measured false on oaap-test 2026-09-25;
  0.2.30 (**the instance tells the app its own names**,
  RFC-0043: `OAAP_INSTANCE_NAMES` in the platform-owned environment —
  the canonical name first, then the aliases, then the automatic node
  addresses, each an origin with the scheme the gateway serves it
  under; information, not authorisation. Every change of names
  recreates the container; a regeneration of the gateway only
  refreshes the file and names what is stale — new 2.8.1, and 2.4.3
  rule 3 now lists the platform-owned set. Found while writing it: an
  app that publishes its own address had no way to know it;
  0.2.29 (**sideloading**, RFC-0037: on a `sideload` node a
  `server_admin` may install an uploaded package straight into
  production, after a review the host produces and the person confirms
  — new 2.14.2, a second exception in 2.6, and the CLI's ZIP path gains
  the same rules. Found while writing it: that path ran the envelope
  review only for test instances, so a widening reached production from
  the command line unannounced;
  0.2.28 (a redeploy **keeps the channel** the instance is
  on, and data an installed instance is using may not be reported as
  left behind or deleted as such: sharpened 2.3 and 2.16;
  0.2.27 (a **restart** operation — a recreate, refused
  during a deployment, audited — and **bounded container logs** as a MUST
  of the reference container shape, plus `oaap app logs`/`oaap app
  restart` at the machine: new 2.17, RFC-0038 D4/D5. Found while writing
  it: container logs on every node in the fleet were unbounded;
  0.2.26 (manifest **0.4** adds an optional `launchpad`
  section — `group` (a section label, RFC-0036 D2) and `embeddable`
  (reserved, no effect yet, RFC-0036 D1) — in the new 2.16; not a
  `must_understand` feature, same reasoning as `app.class` in 2.10;
  0.2.25 (`_install_from_dir`, the same choke point that
  hands `data_model`/`contributes`/`consumes` to `oaap.data.model`, now
  hands the latter two to `oaap.data.twin` 0.1 too — a machine-
  principal key and a tenant's twin schema, RFC-0031 Schritt 3, E1;
  no new manifest field, so no MINOR bump — see 2.2;
  0.2.24 (manifest **0.3** adds three optional sections —
  `data_model`, `contributes`, `consumes` — read by `oaap.data.model`
  0.1 (RFC-0031 Schritt 2); the names were reserved in RFC-0012 §8.3,
  the sections themselves are specified there, not here — this spec
  only says how the manifest tolerates them (2.2) and where the
  install path hands them off (2.2);
  0.2.23 a **rehearsal instance** — the code of a test
  instance on a copy of production data, refusing four things by
  default and disappearing on a date — RFC-0030, 2.15;
  0.2.22 an instance gets an immutable `id`; its data
  lives at `tenants/<tenant-id>/instances/<instance-id>/`, so renaming
  a tenant or an instance moves nothing — RFC-0026. Removing an
  instance without deleting its data records what was left and under
  which identity, which is what keeps the promise that reinstalling
  the same name recovers it;
  0.2.21 lets a retained package be **downloaded** by `server_admin`,
  which is how a tested package reaches a second node — 2.14;
  0.2.22 lets a config key the app itself defines declare
  `generate: token`, so the portal produces a value the platform's own
  storage can carry — 2.8;
  0.2.19 made an instance name belong to its tenant (RFC-0025); the registry key, the containers, the network, the data
  directory, the deploy token and the deploy hook use a key composed
  from the tenant's frozen short name, while the ADDRESS keeps carrying
  the name the customer chose)
- **Maturity:** draft (0.2 adds remote deployment via deploy tokens;
  0.2.1 adds the one-click store install in 2.6 with test 17; 0.2.2
  adds instance visibility in 2.7 and moves platform-level portal
  operations from `admin` to `server_admin`, per RFC-0007/RFC-0008;
  0.2.3 spells out instance **configuration** in 2.8 — promised since
  2.3/2.4.3 but never described in interface terms, and missing from
  the reference implementation until it blocked a real production
  rollout; 0.2.4 answers the open question in 2.6 — instances MAY be
  created from the portal, on a node whose profile says it is a
  workbench, per RFC-0011; 0.2.5 works RFC-0012 in — manifest version
  handling in 2.2 (strict schema, tolerant node, `must_understand`),
  resolution by trust class in 2.6, and store sources as objects that
  survive a move in the new 2.9. Both old rules were traps: the
  manifest version was an equality check, so the first manifest 0.2
  would have been rejected by every node in the field, and an app id
  resolved to the first configured source, which made a foreign list a
  takeover path; 0.2.6 adds the **application class** in the new 2.10 —
  a manifest may say it is a `service`, and a service gets no launchpad
  tile, overridable per instance. Manifest 0.2 and the first field the
  version tolerance of 2.2 was built for; 0.2.7 spells out in 2.8 what
  `secret: true` promises and what it does not — exposure through the
  platform's surfaces, not encryption at rest, and therefore nothing
  about backups. Nothing changes; an unstated promise about credentials
  was the risk, per RFC-0013 §5; 0.2.8 adds per-instance network
  isolation and app-to-app links in the new 2.11, per RFC-0016 — closing
  structurally the escalation the 0.1.29 key only guarded; 0.2.9 adds
  multi-container apps in the new 2.12 and moves the health probe through
  the gateway, since isolated apps are no longer reachable by name;
  0.2.10 adds non-HTTP endpoints in the new 2.13 — an app may declare one
  gateway-bypassing port, published only on an operator grant on an
  `exposed` node, per RFC-0015; 0.2.11 adds the reachability self-test to
  2.13 (RFC-0015 Q4 stage 1) and the `fixed: true` endpoint option for
  servers that advertise their own port, per RFC-0017 §5.1; 0.2.12
  reverses 2.5's rule that a deploy request may never upload a package —
  fetching from a private source forces the node to hold a FOREIGN
  credential in cleartext, so an artifact is admitted instead, through
  the three-phase exchange and the envelope rule of the new 2.14, per
  RFC-0019; 0.2.13 closes the one gap that left: before an instance
  exists there is no token, so 2.14 gains the single-use **instance
  creation grant** an administrator issues — the same handshake one
  level up — and the rule that a lost answer is not a refusal; 0.2.14
  adds **promotion to production** in the new 2.14.1, per RFC-0020:
  the tested artifact itself goes live, by a server_admin, never by a
  token; 0.2.23 adds the **rehearsal instance** in the new 2.15, per
  RFC-0030 — an ordinary production-channel instance with two more
  recorded facts, carrying a copy of production data, which is why the
  four refusals of 2.15.2 are the substance of it and not its trim;
  0.2.26 adds **launchpad hints** in the new 2.16, per RFC-0036 D1/D2:
  a `group` label the portal renders as a section heading, and a
  reserved `embeddable` flag with no reader yet)
- **Based on:** RFC-0001 (capability model), RFC-0002 (roles/gateway),
  RFC-0003 (placement), RFC-0004 (manifest/app types), RFC-0005
  (addressing), RFC-0007 (visibility groups), RFC-0008 (server_admin),
  RFC-0011 (node profiles), RFC-0012 (store sources and list format),
  RFC-0015 (non-HTTP endpoints),
  RFC-0016 (app isolation and multi-container apps),
  RFC-0026 (instance identity), RFC-0029 (backups),
  RFC-0036 (launchpad/shell, Teil B),
  RFC-0030 (rehearsal instances);
  platform side of the App Deployment Contract
  (`docs/app-deployment-contract.md`)

## 1. Purpose

Installs and operates apps from their manifests: build or pull, wire
behind the gateway, provision storage/config/secrets, and run **multiple
instances of the same app** (e.g. production and test, possibly in
different versions) safely side by side. The user experience is
"pick an app, click install" in the portal; the runtime delivers every
guarantee the deployment contract promises to apps.

## 2. Interface

### 2.1 App sources

An app is installed from a **package**: a directory/archive containing
`oaap-app.yaml` and (for `native`) the build contexts. Sources in 0.1:
local upload and git URL. Store directories are a later capability;
the core never comes from a store (RFC-0001).

### 2.2 Manifest processing

- Validate `oaap-app.yaml` against the published JSON Schema (part of
  this capability; CI-usable). Invalid manifests are rejected with
  human-readable errors before anything is changed.
- **Version handling is asymmetric on purpose** (RFC-0012 §8.2). The
  schema is an authoring tool and MUST stay strict — unknown fields are
  a typo where they are written. A **node** MUST read tolerantly:
  `oaap_manifest` is `MAJOR.MINOR`; a node accepts every manifest whose
  MAJOR it implements, ignores fields it does not know, and refuses only
  a foreign MAJOR. A higher MINOR is reported, not rejected. Without
  this rule, every extension of the manifest format would be a flag day
  for every node already in the field.
- **`must_understand`** is the exception that makes the rule above safe:
  a manifest MAY name features a reader has to understand to install the
  app correctly. A node that does not implement one of them MUST refuse
  **that app**, with a message naming the feature — rather than install
  something half-understood. Only features whose omission breaks the
  install belong here; optional additions do not.
- **Manifest 0.2** adds one field: `app.class` — see 2.10. It is the
  first use of the tolerance above, and deliberately a mild one, so
  that the mechanism is proven by something whose omission costs an
  untidy launchpad rather than a broken install.
- **Manifest 0.3** adds three optional sections, reserved in
  RFC-0012 §8.3 and specified in `oaap.data.model` 0.1 (RFC-0031
  Schritt 2): `data_model` (types this package ships), `contributes`
  (data regions it writes into) and `consumes` (data regions it
  reads). Structural validation of their shape and everything that
  happens with them at install — registration, binding, the
  declaration sentence — is that capability's job, described in its
  own spec, not repeated here; this spec's only stake is that a node
  older than 0.3 ignores all three by the same tolerance rule above
  (`must_understand` is not used — an app installs and runs
  identically without them, only its data-model declarations go
  unregistered) and that `_install_from_dir` is the one place, across
  every install path (local, Git, uploaded artifact, remote deploy
  hook), that hands them to `oaap.data.model` — so a package installed
  any of those four ways is registered exactly the same way.
- **Manifest 0.7** adds one optional field per service: `shm` — see
  2.20. Additive like 0.2: a node that ignores it starts the container
  with Docker's default, which is a crashing browser, not a broken
  install — so `must_understand` is not required, but an app whose
  purpose IS the browser may well name it.
- **Manifest 0.8** adds one optional field per service: `tun` — see
  2.23. Additive as well: a node that ignores it creates the container
  without the tunnel device, which is an app that cannot connect, not
  a door left open — so `must_understand` is not required.
- The same choke point (`_install_from_dir`) hands `contributes`/
  `consumes` to `oaap.data.twin` 0.1 too (RFC-0031 Schritt 3): the
  instance's machine-principal key (RFC-0027) and its tenant's twin
  schema are provisioned right beside `oaap.data.model`'s own
  registration/binding call, on the same manifest sections, so a
  package installed any of the four ways gets both or neither — never
  a twin credential without a matching binding. Not for a rehearsal
  instance: see `oaap.data.twin` 0.1 §2.2.
- `native`: build images **on the target node** (build on device).
  `image`/`wrapped`: pull the referenced images.
- The **compose converter** (RFC-0004) imports an existing
  docker-compose stack and generates a `wrapped` manifest for review —
  it is tooling on top of this interface, not a separate install path.

### 2.3 Instances

- Installing creates a named **instance** (e.g. `montage-doku` and
  `montage-doku-test`). Every instance has its own: version, config
  values, storage (strictly separate), `OAAP_APP_SECRET`, entry point
  (port/subpath/hostname per RFC-0005), and portal tile.
- **Channels**: an instance is marked `production` or `test`.
  Production accepts a new deployment only with a version bump; test
  instances may redeploy the same version in place.
- **A redeploy keeps the channel the instance is on** (0.2.28). The
  channel is a property of the **instance**, like its tenant — not an
  argument of the act of deploying. A default channel MAY exist, but it
  MUST apply only where there is no instance yet. An implementation
  whose default reaches an existing instance moves it without being
  asked to, and what moves with it is not cosmetic: promotion to
  production drops the deploy token (2.5) and every open artifact grant
  (RFC-0019).
- **Changing the channel MUST be an explicit act, and MUST say what it
  costs.** It stays possible in both directions; it just may not happen
  by omission. Where the operator asks for it, the implementation MUST
  name the consequence (the dropped token and grants going up; the
  regained same-version redeploy coming back down).
- **The version rule asks about the channel the instance LANDS on**, not
  the one it currently has. "Same version onto production is refused"
  protects production from being overwritten; applied to the instance's
  current channel it also blocks the one command that takes an instance
  back off production — which turns an accidental promotion into a
  one-way door.

  *Measured on the reference at 0.1.109: of the four paths that install,
  three (portal store install, rollback/redeploy, deploy hook) already
  inherited the instance's channel. The CLI stood alone against them,
  and its flag defaulted to `production`.*
- Instances can be stopped, started, reconfigured, and removed
  independently. Removing an instance offers keep-or-purge for its
  storage (mirroring `oaap uninstall` semantics).
- **Data an installed instance is using MUST NOT be reported as left
  behind, and MUST NOT be deletable as such** (0.2.28). Where an
  implementation records what a removal kept — so that reinstalling
  under the same name recovers it — that record becomes **false** the
  moment such a reinstall happens, and a false record here is not
  cosmetic: the deletion it invites is addressed by the very identity
  the reinstall recovered. The implementation MUST therefore drop the
  record when the data is taken back into use, and any deletion command
  MUST refuse by asking **which directory it is about to delete**, not
  by matching the name it was given against a registry key — on a node
  with named tenants those two are not the same string.
- Placement (RFC-0003): an instance MAY be pinned to a node (e.g. a
  test worker); default is the controller.

### 2.17 Restart, and bounded container logs (RFC-0038 D4/D5)

**Restart is a recreate.** The runtime MUST offer an operation that
brings an instance's service containers back from their recorded shape —
the **same** operation a configuration save already performs, not a
lighter "restart the process" path.

- **One path.** Install, restore, configuration save and restart then
  produce the identical container. A second, lighter path would be the
  one that drifts.
- **It heals more.** A container that is "up" but lost its network link
  or its published port comes back whole.
- **It is not new behaviour.** Anything written inside the container
  outside declared storage (2.8) is already lost on every deploy and
  every configuration save; apps MUST NOT rely on it. A restart makes
  that no worse.
- It MUST be **refused while a deployment of that instance is queued or
  running** (RFC-0024) rather than queued behind it: recreating
  containers that a build is in the middle of replacing has no defined
  outcome.
- It MUST produce a tenant audit entry (`oaap.core.tenant` 1.7), from
  the portal and from the CLI alike.

**Container logs MUST be bounded.** The reference container shape MUST
carry a size limit per container (reference: 3 × 10 MB). Docker's
default `json-file` driver keeps logs **without any limit** unless told
otherwise, so a chatty app fills the disk slowly and invisibly — and a
diagnosis window (`oaap.core.portal` 2.4) that points a person at "the
log" would be pointing at a file that can be gigabytes.

- Set **per container**, not host-wide: a node may run containers that
  are not the platform's, and their owner decides for them.
- Existing containers receive it at their **next recreate** (deploy,
  configuration save, restart). A platform update MUST NOT force a
  recreate of every instance for this: that would make an update an
  outage of every app on the node for a benefit that can wait.

**Reading a log at the machine.** The node CLI MUST offer the
instance's container log (`oaap app logs <instance>`) and the restart
(`oaap app restart <instance>`) without any window: whoever is at the
machine already has the container runtime, and pretending otherwise
would be theatre. The window in the portal exists because the portal
hands the log to somebody who does **not** have the machine.

### 2.18 Resource limits per instance (0.2.32, RFC-0046 §7)

An instance MAY carry a `resources` record in its registry entry:

| field    | meaning                                  | accepted                              |
|----------|------------------------------------------|---------------------------------------|
| `memory` | hard memory limit of each container      | `<n>m` or `<n>g`, at least `64m`      |
| `cpus`   | CPU time of each container, in cores     | 0.1 to 256                            |
| `pids`   | processes and threads of each container  | 16 to 100000                          |

- **Operator-owned, like configuration.** It is set on the machine
  (`oaap app resources <instance> [--memory …] [--cpus …] [--pids …]
  [--clear]`) or by the node's `server_admin` on the instance page. A
  `tenant_admin` does not set it: a limit is the node's protection, and
  the party the limit is for must not be the one who lifts it. The
  worker re-checks the role; the spool is data, not trust.
- **No default.** An instance without the block runs exactly as
  before, and a platform update MUST NOT invent limits for existing
  instances.
- **Applied at (re)creation, from the registry.** The limit is read from
  the instance's registry entry by the one function that creates
  containers, **not** from what its caller passes: a configuration save
  and a restart pass no record, an install passes only the identity, and
  a limit that depended on the door would be lifted by the first
  configuration save. Setting or clearing it recreates the containers
  (the operation of 2.17) and is **refused while a deployment of the
  instance is queued or running**.
- **Swap counts.** `memory` limits RAM **and** swap together
  (`--memory-swap` equal to `--memory`). Docker's default, when only
  `--memory` is given, is twice the memory: measured on `oaap-test`
  (2026-09-30), a container limited to 256m held 400 MB without a single
  OOM event, because the rest went to swap.
- **Every service container.** A multi-service app has no single "the"
  container; each one gets the limit, and the node-wide sum counts it
  once per service.
- **Given fields merge.** `--cpus 2` does not drop a memory limit that is
  already there; only `--clear` removes the block.
- **Values are checked, twice.** A bad value is refused where it is
  given. The stored record is checked **again** when a container is
  built, and a record that no longer parses (a hand-edited registry)
  yields a container **without** the limit rather than a `docker run` that
  fails and leaves the instance without a container.
- **A limit is only a limit if the kernel enforces it.** A machine
  without the memory cgroup accepts the flag, prints one warning and
  enforces nothing. The command MUST show that warning, so the sum below
  is not read as a promise the machine cannot keep.
- **The sum is a fact on the health page.** The page shows the sum of
  memory limits against the machine's RAM, states it as a warning when
  the sum exceeds the RAM, and names the instances **without** a memory
  limit separately — they are not zero, and "12 seats of 3 GB and three
  unlimited apps" is a different sentence from "36 GB". The row is
  absent while no instance has a memory limit. It is a statement about
  intent, not a reservation: nothing is refused because the sum is high.
- Every change is a tenant audit entry `instance.resources` naming who,
  the previous and the new value.

### 2.19 The cohort (0.2.33, RFC-0046 §2–§4)

A **cohort** is *N* seats in one tenant, made from one **template** — a
directory with `cohort.yaml`, the seed files and the course material — and
removable with one command. The command family is `oaap cohort create |
add | reset | list | stop | start | material update | handout | export |
remove | secret`; the functions behind it are the body of the stage-2 API
(RFC-0046 §8), so nothing is built twice.

- **The template is data, and holds no secret.** A config value that is a
  credential is `{secret: <name>}`, the name of a secret the tenant stored
  once (`oaap cohort secret set`); a literal value in a field whose name
  reads like a credential (`PASS`, `SECRET`, `TOKEN`, `KEY`) is **refused
  where the template is read**. All problems of a template are reported
  together. A role `server_admin`, a seed path that is absolute or holds
  `..`, a seed source outside the template directory, and a name that is
  too long once composed (user 40, group 40 characters) are refused.
- **A seat is** the user `<cohort>-<prefix>-<id>` with the group
  `<cohort>-<id>` **and** the cohort group `<cohort>`; one instance per app
  `<cohort>-<app>-<id>`, **visible to the seat's group only**; a shared app
  (`shared: true`) exists once as `<cohort>-<app>` and is visible to the
  cohort group. There is **no new ownership relation**: the group is the
  seat's key (RFC-0007).
- **Configuration, seeds, limits and visibility exist before the first
  start.** The installer offers a hook between the environment file and
  the first container: config values (named secrets resolved, a multiline
  key stored `;`-separated as the portal stores it), seed files and
  material are written there, owned by the image's user, so the app finds
  them on its **first** run. Limits (2.18) and the group restriction are in
  the instance's first registry entry, not applied by a second recreate.
- **Seeds fill, `reset` replaces.** A seed never overwrites a file that is
  there (the participant may have changed it); `reset` does. A seed is
  written below the instance's own storage only, and not through a link
  the participant made inside it.
- **The handout is written once.** `create` and `add` write user names and
  initial passwords to a file that is created exclusively (`O_EXCL`), mode
  `0600`, **before the first user exists**, row by row and flushed — and
  **never inside the template's directory** (that is somebody's
  repository). The node keeps only hashes; `oaap cohort handout` refuses
  and names `oaap user password <user>` for a seat that lost its own. A
  seat whose install fails still gets its row: a password exists nowhere
  else. Users have `must_change_password` (identity 2.9).
- **Idempotent and reporting.** `create` on a half-made cohort finishes it
  from the template it was *started* from (the node stores a copy) and
  says which objects existed; on a complete one it refuses. Every command
  ends with a table: seat, user, instance, state, address. Checks that
  cost nothing come first: an unstored secret, a user date in the past, an
  unusable handout path all stop the run **before** a user exists.
- **The daily sweep** (0.2.34, RFC-0046 §5). `oaap cohort sweep`, from the
  timer `oaap-cohort-sweep` (04:40, `Persistent=true`: a node that slept
  still sweeps), does three things and only these. The day **after** `ends`
  it **stops** the instances of the cohort — once (`ended` is recorded, so a
  trainer who starts them again is not overruled tomorrow) and without
  deleting anything. A person whose `deactivate_at` has come and who is
  still active is **deactivated**, and that date is cleared (it fired; a
  manual reactivation stands). A person whose `delete_at` has come is
  **deleted**, but only when their seat holds **no instance**; otherwise the
  date waits and the log says so once ("waiting for removal"). Identity's
  refusals (2.4: `server_admin`, the last `tenant_admin`, a valid API key)
  are reported with their reason, once in the log, and every morning on the
  screen. The sweep acts on every person whose date has come, cohort or not.
  Every action is a tenant audit entry `cohort.end` or `cohort.sweep`,
  actor "cohort sweep". `--dry-run` says what would happen and changes
  nothing. No date ever deletes an instance or its storage (RFC-0030 D4).
- **Moving the end** (0.2.35). `oaap cohort extend <cohort> <date>` moves
  `lifetime.ends` in the stored template **later** (an earlier or equal date
  is refused) and moves the people's dates with it, but only a date that is
  still the one the template computed: a date a trainer set by hand for
  somebody stays theirs, and the command says so. It forgets that the cohort
  "ended" (so the sweep stops it again at the new end) and that a deletion was
  waiting or refused. It starts nothing and reactivates nobody — that stays
  the trainer's call (`start`, the user's own switch); the command points at
  `oaap cohort start`. New dates not in the future are refused. Audit entry
  `cohort.extend`; `--dry-run` shows what would move.
- **Dates are data until the sweep runs.** With `lifetime.ends`, each user gets `deactivate_at`
  and `delete_at` (`ends` plus the template's periods) and the reason
  `cohort <name>`. The sweep (above) acts on them, and no date ever
  touches an instance (RFC-0030 D4); `stop` is the only thing that stops
  the instances, and it is a person's command.
- **Deleting says what it deletes.** `reset` and `remove` name the
  instances and whether their storage goes, and ask for the seat's or the
  cohort's name (or `--yes`); without a terminal they refuse. `remove`
  keeps the storage unless `--purge`, and deletes users only with
  `--users` (identity refuses `server_admin`, the last `tenant_admin` and
  a user with a valid API key).
- **The limit of this stage.** The command line acts with node authority,
  as `machine add` and `user add` do; "the tenant comes from the actor"
  (RFC-0046 §4) bites in stage 2, where the actor is a session or a key. A
  template's `git:` source is taken as written on the node and is
  restricted there.
- **`create --dry-run`** reads and checks everything (template, dates,
  secrets, sources, handout path) and prints seats, apps, shared folders
  and the handout path; it writes no record, no template copy, no user, no
  instance and no handout file.
- Every step is a tenant audit entry `cohort.create`, `cohort.add`,
  `cohort.reset`, `cohort.stop`, `cohort.start`, `cohort.material`,
  `cohort.export`, `cohort.remove` naming cohort and seat.

### 2.20 Shared memory per service (0.2.39, manifest 0.7)

A service MAY declare the size of its container's `/dev/shm`:

```yaml
services:
  desktop:
    build: .
    port: 3000
    shm: 1g
```

- **Why.** Docker gives every container 64 MB of shared memory. Chromium
  and everything built on it — a browser, VS Code, an Electron app — put
  their renderers' frame buffers there and crash when it runs out, after
  minutes, not at start. A desktop in the browser (`oaap-lab`, 2026-10-14)
  is the first app that cannot run without more; the project it was
  derived from set 1 GB in its compose file.
- **An app property, not an operator limit.** `resources` (2.18) is what
  the node *allows* an instance; `shm` is what the service *needs*, known
  to its author. It therefore lives in the manifest, is recorded in the
  service's registry record at install, and is applied by the one
  function that creates containers (`--shm-size`), at every (re)creation
  and through every door — exactly like the service's image and port.
  An operator does not set it, and `resources` does not touch it.
- **Values.** `<n>m` or `<n>g`, at least `64m` (Docker's default — a
  smaller value could only take away what every container has). A bare
  number is refused where the manifest is validated: Docker would read
  it as bytes. The recorded value is checked **again** when a container
  is built; a record that no longer parses yields a container **without**
  the flag rather than a `docker run` that fails.
- **Counts against the limit.** `/dev/shm` is a tmpfs and its pages are
  the container's memory; a `resources.memory` of 3g with `shm: 1g`
  leaves the processes 2 GB. The health page's sum (2.18) is unchanged:
  the limit is the limit.
- **No default, nothing changes** for a service that does not declare
  it, and an instance installed before this field was recorded gets no
  flag until it is reinstalled or redeployed from a manifest that has it.

### 2.21 Cohort shared folders and trainer seats (0.2.40, RFC-0058)

A cohort template MAY declare directories owned by the **cohort**, not by
one instance, and trainer seats:

```yaml
shared_storage:
  - name: gemeinsam        # read-write for every seat
    mount: /gemeinsam
    access: rw
  - name: schulung         # participants read, trainers write
    mount: /schulung
    access: ro
    source: material/      # initial content, a directory in the template
trainers: 1                # seats t01 … (at most 9)
```

- **Where it lives.** `<data>/cohorts/<tenant>/<cohort>/shared/<name>`,
  **outside** `tenants/<tenant>`: neither the node backup nor the tenant
  archive carries it (a course is a transient landscape, RFC-0046).
  `cohort export` carries the current content as `shared-content/<name>`.
  `remove --purge` names the folders and deletes them with the cohort;
  `reset` and `stop`/`start` never touch them.
- **Recorded on the instance.** The registry entry carries
  `shared_mounts: [{name, mount, host, ro}]`. It is kept by a redeploy
  (like `resources`) and read in the single place that creates containers,
  so every door applies it. A shared mount **replaces** an own storage
  entry on the same mount point; `ro` adds `:ro` to the bind.
- **Roles.** Participants get each folder with the template's `access`;
  trainer seats get every folder read-write, the group `<cohort>-trainer`
  in addition to their seat group, and see all seats of the cohort. A
  trainer is no `tenant_admin`.
- **Content, never the directory.** `material update` empties and refills
  the **content** of a shared folder; the directory keeps its inode (a
  bind mount follows the inode — a deleted and recreated directory leaves
  running containers on an empty old one). The update is not atomic: a
  reader may see an empty folder for a moment.
- **Never through a link (0.2.117).** Seeds, material and shared folders
  are written as root into folders a participant can change at the same
  time. No folder is entered and no file opened through a symbolic link
  below the destination, also when it appears during the copy; owners are
  set on what was opened. `material update` replaces a link that stands in
  the way, and names what it could not put in place.
- **No promises between writers.** Containers of one image share the user
  id, so permissions agree; the platform adds no locking.
- **Rehearsal.** A rehearsal carries no `shared_mounts`; it never binds the
  live folder.
- **Limit.** Handling of `remove` for a cohort whose seats were removed by
  hand is not specified here; the owner of a read-only mount is the
  image's business (the platform chowns only for an image that declares a
  uid).

### 2.22 Standby and maintenance (0.2.41, RFC-0059)

Two states of one instance record, both kept by the platform and neither
carried by the container.

```yaml
state: standby            # absent = running; "waking" while being started
standby: {since: ..., by: ...}
maintenance: {since: ..., by: ..., message: "..."}   # absent = off
```

**Standby.** `oaap app standby <instance>` stops the instance's containers
(SIGTERM, 30 s grace), keeps storage, network, route and users, and records
the state. The record is the fact, so **every door that makes containers**
(`recreate_instance_containers`: configuration save, resources, restart,
redeploy, update, restore) MUST create a sleeping instance's containers with
`docker create` and MUST NOT start them. `oaap app wake <instance>` starts
them, waits until the primary service answers HTTP (default 180 s), clears the
state and only then hands the address back. Standby and wake write the tenant
audit entries `instance.standby` and `instance.wake`.

**What the visitor sees.** Order matters: the record and the gateway site are
written *before* the containers stop, and the site is written back *after* the
app answers. While `standby`/`waking`, **every route of every entry point**
(LAN port, names, aliases — the one site body, not a copy per door) is
rewritten to the platform's waking page, after the route's own
`forward_auth`. The page is a 503 with `Retry-After`. It wakes the instance
only when the request passed that authentication (header `X-OAAP-Wake: auto`,
proved by the gateway key `apps/wake-key`); a `public` route shows the page and
**never** wakes. A GET never wakes; only a POST does (a prefetch or a link
preview must not start containers). Wake is idempotent. Open: capacity check on
wake (RFC-0046 §6 note), and the unmeasured usable-desktop time after the
first HTTP answer.

**Maintenance.** `oaap app maintenance <instance> on|off [--message TEXT]`.
The instance keeps running. The gateway site asks identity on **every** route,
a `public` one included (as a rehearsal does), and identity answers `503`
with `Retry-After` and the configured text (HTML, or JSON for a caller that
accepts only JSON) to everybody **except** `server_admin` and the
`tenant_admin` of the instance's tenant. An anonymous visitor gets the page,
not a login form, and the page links `/auth/login` for the administrator. The
state reaches identity through `apps/instance-modes.json`, written
synchronously by the command, so the switch holds from that moment. The text
is shown escaped.

**Status.** `oaap status` does not count a sleeping instance's containers as a
failure; it reports `n in standby`. `oaap app list` marks `STANDBY` and
`MAINTENANCE`; the instance state view carries `mode`.

**Portal buttons (RFC-0059 stage 2).** The instance view (tab Diagnose) shows
a card "Standby und Wartung": the current state, and only the step that is
possible now (put to sleep / wake; maintenance on with a visitor text / off).
Each button queues the same worker action the CLI runs (`standby`, `wake`,
`maintenance`), under the same rule as a restart: `server_admin`, or the
`tenant_admin` of that instance's tenant (another tenant's instance answers
404); refused while a deployment runs. The host judges again.

Automatic standby (RFC-0059 stage 3, opt-in): an instance record may carry
`standby_after` (minutes, at least 5). The platform counts, from the gateway's own
numbers, whether any request of the instance is in flight (an open WebSocket is) or
was finished since the last minute; an instance out of use for that long is put to
standby by the platform (`by: auto-standby`). Every doubt counts as use, an instance
in maintenance or with a deployment in flight is never put to sleep. Waking on the
next use is the waking page above. A cohort template (RFC-0046) MAY set
`standby_after` for the whole cohort and per app (the app wins, `off` = never); the
platform writes it into each instance record it creates and re-applies it on
`cohort reset` (RFC-0059 stage 4).

Not in this version: a tenant default text for maintenance.

### 2.23 A network tunnel inside one container (0.2.42, manifest 0.8, RFC-0060)

A service MAY declare that it holds a network tunnel:

```yaml
services:
  vpn:
    image: ...
    port: 8080
    tun: true
```

- **What it grants, exactly.** The device `/dev/net/tun` and the
  capability `NET_ADMIN` for **that service's container** — `docker run
  --device /dev/net/tun --cap-add NET_ADMIN`. Nothing else: no
  `--privileged`, no host network, no other capability, no sysctl and
  no route on the host. The container stays on its instance network
  alone (2.11). Other services of the same app get nothing.
- **What `NET_ADMIN` lets the app do.** Change routes, addresses and
  packet filters inside its **own** network namespace. It cannot touch
  the host's or another container's. That the app uses it only for its
  tunnel is a promise of the app (RFC-0060 §4, "known limit"), not one
  the platform enforces; the platform enforces the namespace boundary.
- **Applied like `shm`** (2.20): recorded in the service's registry
  record at install, applied by the one function that creates
  containers, at every (re)creation and through every door. A recorded
  value that is not exactly `true` yields a container **without** the
  grant, never a failing `docker run`.
- **Asked for once, by the operator** (RFC-0060 D2). An install that
  would grant `tun` to a service which does not have it yet stops
  **before anything is built** and says what the app will be able to
  do, unless the caller confirmed (`oaap app install … --confirm-tun`).
  Only the node's command line can confirm, which makes it a
  `server_admin` decision: every other door — store, portal, deploy
  hook, uploaded artifact, cohort, profile — is refused for a first
  grant. A redeploy of an instance whose service already holds the
  grant does not ask again. `false` or no field: no question, no grant.
- **Never in a rehearsal** (RFC-0060 D6, RFC-0030). A rehearsal's
  services are recorded without the grant and created without it, and
  the install says so; the app must report that it has no tunnel rather
  than retry. A rehearsal is not asked the question, since it gets
  nothing to confirm.
- **Values.** `true` or `false`. Anything else is refused where the
  manifest is validated.
- **No default, nothing changes** for a service that does not declare
  it. An instance installed before this field was recorded gets the
  grant only by a reinstall or redeploy that asks the question.
- Not in this version: confirming the grant from the portal (RFC-0060
  stage 4).

### 2.11 Instance networks and isolation (RFC-0016)

Each app instance runs on **its own network**, isolated from every
other app and from the platform's own services.

- On install the platform creates a per-instance network
  (`oaap-inst-<instance>` in the reference); all container(s) of the
  instance join it and resolve each other by name.
- The **gateway** joins each instance network so it can proxy in. The
  identity and portal services do **not** — an app can reach the
  gateway and its own siblings, and nothing else. This is what makes
  the platform's internal APIs unreachable from an app (closing the
  escalation of RFC-0015 A4 structurally; the internal-API key of
  `oaap.core.identity` 4.3 remains as defence in depth).
- The gateway's membership MUST be restored whenever the gateway is
  recreated (a platform update does this): after recreating core
  services, the platform reconnects the gateway to every instance
  network. A node that skips this leaves apps unreachable (502).
- **App-to-app links** are the only way one app reaches another, and
  they are an explicit operator decision, never in the manifest:
  a link `A → B` is recorded in the registry (survives redeploy),
  realised as a **dedicated network** both instances' primary
  containers join (not by placing A on B's own network — B's private
  containers stay private), and revocable (revocation tears the
  dedicated network down). Removing an instance tears down its network
  and every link that referenced it.
- **A link stays inside one tenant (0.2.110).** It goes past the gateway,
  so past sign-in, roles and the tenant boundary. A `tenant_admin` MAY
  link two instances of their own tenant; across tenants only
  `server_admin` MAY. The host judges the target, not only the portal; a
  target of another tenant MUST be answered like a name that does not
  exist, and MUST NOT be offered for choice.
- **The platform gives each network it creates its own small range
  (0.2.73).** Docker's default address pools hold about 31 networks; a
  node with one network per instance (plus links) runs out, and the
  next install fails with "all predefined address pools have been fully
  subnetted" (measured on oaapx01, 2026-11-19, 33 networks). The node
  MUST NOT fix this host-wide (`/etc/docker/daemon.json`, a Docker
  restart): a node may carry containers that are not OAAP's, and a
  restart stops every app. Instead every instance and link network is
  created with an explicit range: the first `/26` (62 addresses) of
  `172.16.0.0/16` that overlaps no range of an existing Docker network,
  no address of the host and no route of the host -- 1024 networks.
  When none is free, or Docker refuses the range as overlapping (a
  race), the next one is tried; when the pool is exhausted the network
  is created without a range, as before, and the error, if any, is
  Docker's. Existing networks keep their ranges.
- Outbound internet access is unchanged (on by default). Per-app egress
  control is a possible later, profile-gated capability, out of scope
  here.

Because apps are isolated, the platform's own services can no longer
reach them by container name either — including the portal's health
probe. The health check therefore goes **through the gateway** (the one
core service on every app network): the gateway exposes an internal,
platform-network-only endpoint that proxies to each instance's health
path, and the portal asks it. **Apps MUST NOT be able to reach that
endpoint.** Until 0.2.31 this sentence said they *could not*, because
they are not on the platform network — but the gateway listens on
every interface it has, and it has one in every instance network.
Measured on `oaap-test` 2026-09-25: a container on one app's network
got `200` for another app's health page. The endpoint therefore
checks the caller's source address against the platform network's
ranges and answers everything else with 403; when the ranges cannot
be read, nothing matches.

**A declared health path the app never built (0.2.65).** The node cannot
make every app meet its rules -- an AI-built web site on oaapx02
(2026-11-15) declared `/healthz`, answered it with 404 and its home page
with 200, and the node, with FleetView, read *Auffällig*. So a declared
path that answers **404 or 405** is not taken as the app's verdict:

- The internal endpoint carries a second route per instance whose
  health path is not `/`: `/r/<name>`, the app's home page.
- The probe asks `/r/<name>` only after `/h/<name>` said 404/405. An
  answer below 400 there counts as **reachable** (state `ok`, label
  *Erreichbar*); the detail names the missing path and says to check
  the manifest. A 5xx, no answer, or a home page that also fails stays
  what it was -- that is a broken app.
- **Install says so at once:** once the app answers at all (up to 20 s),
  the declared path is asked; on 404/405 a `NOTE` (home page answers) or
  a `WARNING` (it does not) is printed. Never a refusal: it is a hint.

**Install watches whether the instance runs (0.2.81).** Measured on
`oaap-test` 2026-11-23: an older Forgejo installed over a database a
newer one had migrated exited at once and restarted in a loop (gateway
502), and the install said "Installed". So after every install:

- The node watches the instance's containers until the primary service
  answers HTTP (any status) with all containers running, or 20 s pass.
  An instance in standby is not watched; an app without an HTTP port
  is watched for the 20 s.
- A container that **restarts** (a restart count above 0 counts even
  while it runs again), **exits**, is **dead** or **missing** means the
  instance does not run. Install then prints `Installed '<name>' ... --
  but it does NOT run`, a `WARNING` naming each container (state, exit
  code, restarts, out of memory) with its last log lines, and a `NOTE`
  line that the portal's deployment message carries. The tenant audit
  log gets `instance.not-running` (result `failed`).
- The command line (`oaap app install`) then exits with **3**. Other
  doors (portal, store, profile, deploy) keep their result "installed":
  the instance IS installed, and treating it as "nothing installed"
  would trigger their undo paths.
- The install is **not undone**: an older version, a backup or a fix is
  the operator's decision (an update that migrates data is one-way).
- An app that is merely slow -- running, not answering within 20 s --
  is not a problem here; the health page says the rest. A runtime that
  cannot be asked says nothing.

### 2.12 Multi-container apps (RFC-0016)

An app MAY declare more than one service. Each service runs as its own
container on the instance's network (2.11) and answers to its bare
service name there (so a wrapped compose stack's cross-references —
a UI addressing `db`, a bridge addressing `prosody` — keep working).

- **Routes** name their target service (`service:` on the route). The
  field may be omitted only when the app has exactly one service, so
  every single-service manifest stays valid. Each route is proxied to
  its service's container and port.
- **Storage** entries likewise name their service (default: the primary
  service). Each mount is attached to the container that owns it.
  In an app with ONE service, leave `service:` out on storage and
  endpoints: the node gives a single service the empty name, so a named
  service does not match and the mount is skipped (the endpoint not
  published). Validation warns about it (`WARNING:`), and the review of an
  uploaded package lists it among its notes (0.2.94). It is not
  reinterpreted: an instance installed that way has its data in the
  container's anonymous volume, and mounting the empty storage over it
  would hide them.
- The **primary service** is the one serving `/` (else the first route's
  service, else the first service). It carries the app-level health
  check and the instance's default entry point.
- Non-web services (a database, an internal broker port) carry no route
  and are never published — the same rule as a single-service app, now
  meaningful.
- **The app's own doors** on the internal listener — setup (`/s/`, 2.39),
  links (`/l/`, 2.33) and assets (`/a/`, 2.34) — go to the service of the
  **longest route that covers the declared path**, the service the gateway
  would send a person to; a path no route covers goes to the primary
  service. The health doors (`/h/`, `/r/`) stay at the primary service.
  (0.2.80; measured with `bookstack`, RFC-0110 stage 1, 2026-11-23: its setup door
  `/oaap/setup` lies under the route `/oaap` of a helper service, and the
  internal listener had sent it to the primary service.)

- **A version that changes the shape** -- one service to two, two to one, a
  service renamed -- changes the container names (`oaap-app-<inst>` becomes
  `oaap-app-<inst>-<service>`). Before the containers of the new shape are
  created, the node MUST remove every container the registry records for the
  instance that the new shape no longer names; storage stays where it is
  (`<instance>/storage/<name>`), only the container goes. (0.2.88; measured
  2026-11-24 with `forgejo` 15.0.11 gaining a second service: the old container
  kept running beside the new one on the same storage.)
- **One container name, one instance (0.2.118).** Instance name and service
  name are joined with a hyphen, and both may contain hyphens: instance `r23`
  with service `web` and instance `r23-web` give the same container name, and
  with it the same image name and the same kept predecessor. The node MUST NOT
  replace what belongs to another instance. It refuses, naming the container
  name but never its holder: a new instance whose name is a container of
  another; an install or update whose services would take one, **before the
  first build**; a rename; and every other (re)creation, before the first
  container is removed. (Measured on oaap-test, 2026-12-28: the second app
  removed the first one's container, overwrote its image and answered under
  its address, while the node reported itself healthy.)
- **Image tags.** A built service's image is `oaap-app/<app>[-<service>]:<tag>`
  where the tag is the version with `+` written as `_`: semver build metadata
  (`15.0.11+oaap.1`, a package of an upstream version) is valid in a manifest,
  `+` is not in a Docker tag. Build metadata does not order. (0.2.88)

The manifest otherwise is unaffected: a single-service app declares
routes and services exactly as before. Isolation, gateway bridging,
links and multi-service wiring are the platform's and the operator's
concern, not extra work for the app author.

### 2.13 Non-HTTP endpoints (RFC-0015)

An app MAY **declare** at most one non-HTTP endpoint (e.g. a media or
device port) in its manifest: `name`, `protocol` (`udp`/`tcp`/`both`),
`container_port`, an optional wished-for host port, an optional
`fixed` flag, a mandatory `reason`, and an optional `service`.
Declaration is **not** publication.

- Nothing is opened until a `server_admin` **grants** it per instance,
  and only on a node carrying the `exposed` profile — granting a
  gateway-bypassing port is exactly the power that profile marks a node
  as willing to give. The profile is checked wherever the grant is
  applied, not only where the button is.
- The platform **assigns the host port** — the wished-for one if free,
  else the next free in a reserved range — and tells the app via
  `OAAP_ENDPOINT_PORT`. The app never chooses its published port; a
  wish is a wish, not a demand. **Exception — `fixed: true`** (RFC-0017
  §5.1): a server that advertises its own port to clients (a media
  server's ICE candidates carry the exact number) cannot accept a
  reassigned one. A fixed endpoint is published unchanged (`host_port ==
  container_port`, which MUST lie in the reserved range) and a grant on
  a node where the port is taken **fails loudly** rather than picking
  another. This is the only case where the port is a requirement.
- A granted endpoint **bypasses the gateway entirely**: no
  authentication, no role check, no throttling, no access log. The app
  alone controls who it admits. The grant surface MUST say this plainly
  and require confirmation — it is the `public` route one notch further
  (a `public` route still passes through the gateway; this does not).
- The address is **node-local**: the edge cannot forward it, and it is
  never carried in a backup. A granted endpoint **survives redeploy**
  (the operator's decision to open a port is not undone by a
  deployment); on **restore** the grant is dropped and reported, because
  the assigned port and the router forward belong to the machine.
- The platform states the **router forward** the operator must create,
  and **checks the port's reachability** (RFC-0015 decision Q4, stage 1
  in 0.1.33): a self-test from the node confirms the port answers at the
  node's public address (TCP by connecting, UDP by a STUN request), and
  reports "not confirmed from here" rather than a false failure when the
  router does not hairpin. An outside reflector (stage 2) is a later
  increment. Detail is in `oaap.core.portal` §2.5.

### 2.14 Artifact deployment (RFC-0019)

A deployment MAY bring its own package instead of naming a source the
node fetches. The reason is not convenience: fetching from a private
repository forces the node to store a **foreign credential in
cleartext**, and thus in every backup. An artifact is a package, not an
access right.

- The exchange has **three phases**. (1) The client *announces* the new
  version, the complete manifest, the artifact's SHA-256 and its size.
  (2) The node validates that announcement and answers with a
  **single-use upload grant** — short-lived (15 min), bound to that
  instance, that manifest and that checksum. (3) The artifact is
  accepted **only** against the grant, and is verified again before
  anything is unpacked. The manifest inside the artifact MUST be
  byte-identical to the announced one; without that check the
  announcement would be decoration.
- The grant is **not a second trust factor** — whoever holds the deploy
  token can also announce. It exists so a bad deployment is refused
  before the transfer, and so the upload endpoint is not permanently
  open.
- **The envelope rule.** A deploy token redeploys an instance **within
  the envelope already granted to it**; anything that widens the
  envelope requires a human. Refused outright: a changed app id, an
  invalid manifest, a manifest or checksum that does not match the
  announcement, and an **unchanged version** (with no commit hash, the
  version is the only record of what runs). Refused pending an
  administrator's confirmation: new routes reachable without login, **a
  route that accepts a role it did not accept before** (a role added to
  a path the instance had, or on a new path a role no route of the
  instance named — for example `partner` for people outside the
  organisation; an instance with no recorded routes asks nothing), new
  declared endpoints (2.13), new storage mounts, and **what the package
  reaches inside the platform**: a type of the tenant's twin it did not
  read or write before (also more fields, `owner` instead of
  `contributor`, another group), an event type it did not receive, a
  platform key it did not have (cases, people, short links, MCP sources,
  MCP and AI gateways, administering business roles) and, for a test
  instance, business roles people hold that would allow more. A type only
  this package defines and nobody registered yet is not a widening. Where
  the comparison cannot be made, that itself needs the confirmation.
  Everything else
  deploys unattended — the normal case MUST stay frictionless.
  A confirmation is bound to the announced manifest, never to the
  instance in general.
  **The first installation of an instance is reported, not held:** it has
  nothing to be compared with, so the roles its routes accept beyond
  `user` and the routes reachable without login are named in the install
  output (`NOTE: first installation …`) and written to the tenant's log
  (`instance.roles-beyond-user`, `instance.public-routes`). Nothing is
  refused.
- Refusals MUST carry a machine-readable reason **and** a sentence
  stating what to change: the recipient is usually an AI with nobody
  next to it.
- The artifact is **retained on the node** with its checksum and receipt
  time, together with at least three predecessors, so that a redeploy
  has a source, the running package can be named, and a rollback is an
  ordinary installation. Retained artifacts live with the instance and
  therefore travel in backups — an artifact-deployed instance is the
  first whose backup is self-contained.
- A retained package MAY be **downloaded** from the node (0.2.21). This
  is what makes "the same bytes" work across a *node* boundary the way
  promotion (2.14 below) already makes it work inside one. Four rules:
  - **`server_admin` only.** For that role the download grants nothing
    new — the same file is one `scp` away — while for a `tenant_admin`
    it would be a genuinely new power: taking away software that a
    supplier put into their tenant. That is a question about ownership,
    not about the platform, and it is left open here rather than
    answered by a button.
  - **The node authorizes it, not the portal.** The request goes
    through the same queue as every change, and only an affirmative
    answer from the host releases the file. A read that crosses the
    tenant boundary must be decided where the registry is
    authoritative.
  - **It is recorded in the tenant's audit log**, like every other
    operator action inside a tenant (`oaap.core.tenant` 1.7, RFC-0022
    D5). The operator may reach everything; the record is the
    counterweight. That the same operator could also take the file by
    other means is a reason the log cannot be complete — not a reason
    to leave out the entries that can be written.
  - **Only a package the instance actually retains** may be named. The
    file name is not a path: it is checked against the retained list,
    never joined onto a directory.
- **Unpacking an untrusted archive** MUST reject absolute paths, paths
  escaping the package root, and links or special files; MUST bound
  entry count and unpacked size, checking the size **while** unpacking
  rather than trusting the archive's own headers; MUST unpack into a
  fresh directory and replace the instance only after every check has
  passed.
- **A package reaches nothing beside itself (0.2.110)**, whatever way it
  came (archive, Git, folder) and at every build — install, update,
  rebuild, restore:
  - the package path and `services.<name>.build` are directories inside
    the package. An absolute path, `..`, or a link that leads outside
    MUST be refused, also for the `Dockerfile` itself;
  - the image a node built for an instance holds that instance's files.
    No package may stand on one: as `image`, in `FROM`, `COPY --from`, a
    build mount, through a variable or a base image's `ONBUILD`. The
    text of a `Dockerfile` cannot prove this; the builder MUST enforce
    it (the reference hands BuildKit a source policy, and a missing
    policy fails the build).
- Artifact deployment is **test-channel only**, like every deploy token
  (2.5). Announce and upload are throttled like the hook and MUST NOT
  reveal whether an instance exists. Moving an instance to production,
  or removing it, invalidates its grants.
- Creating the **first** instance from an artifact needs privilege
  rather than a token: the portal offers it on a node with the profile
  `dev` (2.6, RFC-0011).
- An administrator MAY instead issue an **instance creation grant** so
  the creation can happen from an app (Studio, RFC-0019 Studio section)
  without that app ever holding a standing permission. Such a grant is
  **single-use, short-lived, bound to one instance name and the test
  channel**, revocable before use, and recorded like any other change.
  It stands in for the deploy token in phase 1 only; phases 2 and 3 are
  unchanged, which is the point — creation is the same handshake one
  level up, not a second path. It is **spent when the instance is
  actually created**, not when the package is announced, so a failed
  upload does not cost the administrator's permission. There is nothing
  to widen on a first package: the manifest IS the envelope the
  administrator agreed to when issuing the grant. The node MUST re-check
  the `dev` profile, the free name and the grant itself when the package
  arrives — a queued request is data, not trust.
- A client MUST NOT read a lost answer as a refusal. A node may need
  longer to build than any client waits; the deployment continues and
  the node's log is the binding record. Clients SHOULD say "outcome
  unknown" and point at that record rather than report a failure.

#### 2.14.2 Sideloading — an uploaded package into production (RFC-0037)

On a node carrying `sideload`, a `server_admin` MAY install an
**uploaded** package into a production instance — a new one or an
existing one. It is promotion's sibling and deliberately the weaker of
the two: the bytes arrive from a browser, so *"this is what was
tested"* is something a person asserts by comparing a checksum, not
something the platform can prove. Everything below exists to make that
assertion an informed one.

**Two steps, and the second MUST NOT be reachable without the first.**

1. **Review.** The upload is written to the spool and the **host**
   reads it: the untrusted-archive rules of 2.14 (paths, links, entry
   count, size while unpacking), then manifest validation (2.2,
   including `must_understand`). It answers with the app id, name,
   version, size and **SHA-256**; whether the target is new or an
   update, and of which version; and the envelope — for an update the
   **widening against the target**, for a new instance the **whole
   envelope**, since there is nothing to compare against. It MUST be
   named in full and MUST NOT be summarised as a count: an unread
   confirmation is worse than a refusal.
2. **Confirm and install.** The confirmation names the **checksum** and
   the target it was given for. The reviewed package MUST expire — the
   reference keeps it at most fifteen minutes, the upload grant's own
   lifetime.

**The host re-checks everything at install time**, because the spool
between the two steps is data and not trust, and because the target may
have changed in between (another upload, a promotion, a rollback). It
MUST refuse when the file under that name is no longer the file whose
checksum was confirmed.

**An update follows 2.14.1's rules**, because it is the same act with a
different origin of the bytes: production channel, same app id, higher
version, envelope reviewed against the target and confirmed, and the
instance keeps its data, configuration, addresses, visibility, tile,
brake, endpoints and links.

**An uploaded package may only update an instance that already gets its
updates from a package** (RFC-0037 D3) — one that was sideloaded,
promoted, or installed from a ZIP at the machine. An instance following
a store list or a Git URL MUST be refused, and the refusal MUST name
the source it follows and the fact that the switch is made at the
machine. An instance has **one** answer to *where do my updates come
from*; without this rule the other source would later offer an "update"
that overwrites the uploaded code, and nothing would see the conflict
coming. This is also the nearest thing to Android's signature rule that
unsigned packages allow: an app that did not come from a package may
not be replaced by one from a browser.

**What is recorded.** The instance's source MUST name its origin — who
uploaded it, when, and the checksum — so *"where did this come from?"*
is answerable for an instance with no test instance behind it. The act
MUST produce a tenant audit entry (`oaap.core.tenant` 1.7) carrying the
confirmed widenings in full. Retention applies as always, so the way
back is the ordinary rollback.

**`server_admin` only.** Not `tenant_admin`, not an app, not a deploy
token, not a spendable grant, not a schedule. Every sideload has a
person in it; there is no unattended path.

**Where a tested package with the same checksum already lies on the
node**, the implementation SHOULD point at promotion (2.14.1) before
the person chooses this path — the same thing with a proven origin.

**The same rules apply at the machine.** `oaap app install <zip>`
exists without the profile, because there the person is the authority
(2.1) — but where it targets a **production** instance it MUST apply
the higher-version rule, MUST report the envelope widening, MUST take
an explicit confirmation before proceeding, and MUST record the origin.
Until 0.2.29 the reference ran that review only for test instances, so
a widening reached production from the command line unannounced while
promotion, the other way in, had shown it all along.

**Every way in, one rule (0.2.58, I-43).** The same review applies to an
install from a **directory** or a **Git URL** (the store's Git sources
among them), not only to a ZIP: against a production instance a widening
MUST be reported and MUST take an explicit confirmation; against a test
instance it MUST be reported. Where the install was started from the
portal, the report MUST reach what the portal shows for that request (a
widening on a test instance that only a console saw is not reported), and
a refusal MUST name a way the person can take from there -- update a test
instance and promote it (2.14.1), or confirm at the machine. Until 0.2.57
the reference compared only ZIP packages; a directory or Git install
widened production silently (found with keycloak 0.1.7, 2026-11-09).

**A confirmation names what it confirms (0.2.60, I-43).** A confirmation
given in a browser MUST count only for the widenings the person was shown.
The node answers a refused production update with the reported lines and a
**fingerprint** over exactly those lines (16 hex digits of SHA-256 over the
sorted lines); the portal shows the lines with a required tick box whose
value is that fingerprint; the node accepts the confirmation only if the
fingerprint equals the one it computes for the package it is about to
install. A newer package that widens something else is asked about again.
At the machine `--confirm` stays a plain yes: the person reads the NOTE
lines on the same screen.

**One review per install.** A path that has weighed the envelope with its
own confirmation (the ZIP branch, promotion, sideloading, the deploy token —
all of them install through the retained-artifact step) MUST NOT be
reviewed a second time without that confirmation. Found 2026-11-11: since
0.2.58 the directory rule ran again inside the artifact step and refused
every confirmed widening of a production instance on these paths — a
confirmed promotion included. Fixed in reference 0.1.252, measured.

#### 2.14.1 Promotion to production (RFC-0020)

**From Git, too (0.2.61).** A test instance installed from a Git URL with a
recorded commit (2.31) MAY be promoted like a retained artifact: the node
checks out exactly that commit (never the branch's newer state) and installs
it into production, recording the commit, the source and `promoted_from`.
Without a recorded commit the promotion is refused with the way to get one
(one store update of the test instance). Found 2026-11-11: the store refused
the production update of an app with a test instance ("update the test
instance and promote it") while a Git test instance offered no promotion —
a dead end for every app from the store's Git sources.

A retained artifact MAY be **promoted** from a test instance to a
production instance of the same app: the package that was tested is
installed again, unchanged, into production. This is one of two portal paths from
an uploaded package to production (2.14.2 is the other), and the only
one that moves **bytes, not permissions** — nothing is fetched, nothing
is uploaded, no credential is involved. Where both are available, an
implementation SHOULD say so: promotion proves the origin, sideloading
only asserts it.

- Promotion is a **`server_admin` action** and MUST NOT be delegated to
  any token or spendable grant. Production instances still never carry
  a deploy token (2.5).
- The source MUST be a test instance running from a retained artifact —
  the only case where "the same bytes" is provable. The target MUST be
  the **same app id** and on the production channel; it MAY be created
  by the promotion, which is 2.6's one exception to "the portal creates
  test instances".
- The artifact's version MUST be **higher** than what production runs.
  Going back is a rollback, not a promotion.
- The **envelope is reviewed against the target**, not against the test
  instance: a package can be unremarkable next to its test instance and
  still widen what production may do. A widening is not refused — the
  human the envelope rule asks for is present — but it MUST be reported
  in full and confirmed explicitly before the promotion runs.
- The target keeps its own data, config values, address(es), visibility,
  tile, brake, endpoints and links. Only the package moves.
- The target's source MUST record where it came from, so "what runs in
  production?" is answerable with a test instance and a checksum.
  Retention applies as usual, so the way back is the ordinary rollback.

### 2.15 Rehearsal instances (RFC-0030)

A **rehearsal instance** (*Generalprobe*) carries the **code of a test
instance** and a **copy of a production instance's data**, and exists to
answer one question no test instance can answer: *does this version come
up on THIS data?* It is created to be looked at once and then thrown
away.

It is **not a third channel.** A rehearsal is an ordinary instance on
the `production` channel — frozen, no deploy token — that records two
more facts: where its data came from, and when it goes away. A channel
governs how deployments are treated (2.3/2.5), and a rehearsal wants
production's answers to both; a third channel would only add a third
case to every channel check to arrive back where it started.

#### 2.15.1 What is recorded

An instance MAY carry a `rehearsal` block. Its presence is what makes it
a rehearsal; nothing else in the record distinguishes one.

```json
"rehearsal": {
  "of": "<registry key of the production instance the data came from>",
  "code_from": "<registry key of the test instance the package came from>",
  "archive": "/var/backups/oaap/oaap-backup-…tar.gz",
  "archive_created": "2026-09-06T02:00:11Z",
  "created": "2026-09-08T09:14:03Z",
  "expires": "2026-09-15T09:14:03Z",
  "extensions": 0
}
```

- The block MUST name the **archive** the data came from and **when that
  archive was written**. A rehearsal on two-week-old data is a rehearsal
  on two-week-old data, and the age MUST be stated rather than silently
  accepted.
- `expires` MUST exist on a rehearsal and MUST NOT exist on any other
  instance. An automatic deletion that can reach an ordinary instance is
  a foot-gun with a timer.
- `extensions` counts how often the expiry has been moved. A rehearsal
  extended six times has stopped being temporary, and the count is what
  makes that visible instead of remembered.

#### 2.15.2 The five refusals

A rehearsal holds a copy of live customer data. Reading it is not what
makes it dangerous — **acting** is: sending the real dunning e-mail,
calling the real webhook, writing into the shared database. The runtime
MUST therefore refuse all four of the following, by default and without
being asked:

1. **No address of its own.** A rehearsal MUST NOT inherit and MUST NOT
   be given an own hostname or alias (RFC-0009/RFC-0018). It answers
   under the node's automatic name and through the portal, nowhere else.
2. **No public route.** Every route of a rehearsal MUST require a login,
   including one the manifest declares `public`. This MUST be enforced
   where the gateway site is generated; the stored routes MUST NOT be
   rewritten, because a manifest copy that no longer says what the
   manifest says is a second, untrue record.
3. **No app-to-app links.** Links (RFC-0016) MUST NOT be carried over
   and MUST NOT be added to a rehearsal. A copy of A that still links to
   production B is not a copy, it is a second writer.
4. **No copied secrets.** No config value declared `secret: true` is
   copied. The fields come up empty and whoever created the rehearsal
   fills in what it actually needs. An app that will not start without
   its secret SHOULD say so loudly — that is the correct outcome; a
   rehearsal that starts quietly and mails real customers is not.
5. **No destination bindings** (`oaap.net.destinations` 2.6, 0.2.31).
   The copied environment loses every `OAAP_DESTINATION_*` variable and
   every handed-over field before a container exists, and they are not
   offered as "fill this in": the answer to a missing destination is a
   deliberate binding with `--rehearsal-exception`, which the tenant's
   log records — never a pasted production credential.

In addition, a rehearsal gets its **own `OAAP_APP_SECRET`**, never the
original's. An app that encrypted stored data with it finds its own data
unreadable — that is the rehearsal doing its job: it has found a real
restore problem before the real restore did.

A rehearsal MUST be **unmistakable** wherever instances are shown: its
own badge and its remaining lifetime beside its name.

#### 2.15.3 Creating one

Creation extracts **one instance's subtree** out of a backup archive
(`oaap.data.backup`) into the new instance's own data directory, and
then installs the **retained package of the named test instance** — the
same bytes RFC-0020 would promote (2.14.1).

- It MUST be refused when there is **no archive**, and the refusal says
  so: without a backup there is no rehearsal, which is a usable message.
- The **age of the archive** MUST be stated before the copy runs.
- **Free space MUST be checked first** and a shortfall refused loudly. A
  rehearsal doubles an instance's disk use for its lifetime, and
  discovering that at 90 % full is discovering it too late.
- The extracted data MUST land under the **new** instance's identity
  (RFC-0026 3.2); the source instance MUST be untouched.
- Ownership MUST be preserved on extraction as it was on writing, or the
  container can no longer write its own mount (guarantee 7).
- `server_admin` MAY create one, and so MAY the `tenant_admin` of the
  production instance's own tenant — it is their data and their release.
  Creation, extension and deletion MUST be recorded in the tenant's
  audit log, naming who and from which archive.

A rehearsal is **not redeployable** and offers **no promotion**. If the
package was wrong, it is deleted and another is built. The tested bytes
come from the test instance; a rehearsal is a verdict, not a source.

#### 2.15.4 Expiry

- Default lifetime **7 days**, extendable at any time in steps of 7, by
  anyone who could have created it, with the remaining time visible
  rather than buried.
- At expiry the instance is **removed and its data deleted**. A copy of
  production data that expires into a directory nobody looks at is the
  worst of both worlds.
- The sweep that does this MUST touch **only** instances carrying a
  `rehearsal` block. An ordinary instance that happens to carry an
  `expires` field MUST survive it.
- **Removing a rehearsal by hand deletes its data too**, whether or not
  the caller asked to purge. Keeping data is the safe default for every
  other instance (2.3); here it is the opposite — what would be left
  behind is a copy of live customer data in a directory nobody looks at,
  and the retention record would offer it to the next instance of the
  same name. The expiry deletes for that reason, and a manual removal
  must not be the way around it.

Two consequences follow and MUST be stated rather than discovered:

- **While a rehearsal exists, every backup archive carries a second copy
  of that production instance's data**, and carries it for as long as
  the archive is kept — which outlives the rehearsal. The archive stays
  complete; `oaap backup create` says so when it is writing one.
- **A restore does not start a rehearsal.** Its record and its data come
  back with everything else, but bringing unreleased code up on a copy
  of customer data while a machine is still being rebuilt is the worst
  moment for it. The sweep removes it when its date passes; until then
  it can be started deliberately.

#### 2.15.5 Shared data holding

> **A rehearsal never shares a data source with production. What cannot
> be copied cannot be part of a rehearsal.**

Today an instance's data is its own directory, so "copy the data" is a
directory copy. Every future capability that offers **shared** data
holding (a database, a digital twin) MUST be able to answer *how do I
make an isolated copy of myself?* A capability that cannot answer is not
rehearsal-capable, and an instance using it MUST **refuse to be copied,
with the reason named** — never half-copy and point the rest at
production. App-to-app links are today's small version of this problem,
which is why 2.15.2 does not carry them over.

### 2.4 Contract delivery (what the runtime MUST provide)

For every instance, the runtime delivers the contract guarantees:

1. Gateway routes from the manifest (prefix match by whole path
   segments -- `/x` covers `/x` and `/x/…`, never `/xyz`, `oaap.core.gateway`
   0.2.33 --, longest wins, undeclared paths rejected), role enforcement, identity headers set
   and spoofing-stripped on every listener. **`/auth/` and `/platform/`
   are the platform's own on every instance site** (`oaap.core.gateway`
   0.2.16, RFC-0061 §3.0): a manifest route equal to `/auth` or
   `/platform` or below either MUST be refused at install — it would be
   declared and never reached. `/authors` or `/platformx` are not under
   them and stay allowed.
2. Storage mounts per instance, writable for the container's runtime
   user; included in platform backup.
3. Config as env vars; `secret: true` entries stored protected and
   masked in the portal. `OAAP_APP_SECRET` generated per instance,
   stable across restarts, delivered only as env var, never written
   into app storage or backups. The platform-owned variables —
   `OAAP_APP_SECRET`, `OAAP_PLATFORM_KEY`, `OAAP_TWIN_URL` and
   `OAAP_INSTANCE_NAMES` (2.8.1) — are never listed for editing and
   never settable by an operator (2.8).
4. Health supervision honoring `startup_grace_seconds`; restart policy
   for crashed services.
5. App containers attach only to internal networks — no container port
   is ever published directly; every entry point is a gateway listener.

### 2.4.4 Tenancy of an instance (0.2.18)

Every instance record carries the tenant it belongs to
(`oaap.core.tenant` 1.1); absent means the default tenant. A **deploy
token stores no tenant** — it is bound to one instance and the instance
already knows. A **creation permit does**, because it is issued before
the instance exists, and whoever issues it chooses the tenant then.

An instance's tenant is decided once, when it is first installed, and a
**redeploy can never move it**: the value already on the record wins
over anything a request, a permit or a caller supplies. A redeploy that
could change the tenant is a redeploy that could hand one customer's
instance to another.

While a node has one tenant this changes no output, no route and no
hostname. From `oaap.core.tenant` 0.2 onward:

- **Names.** An instance name belongs to a **tenant**, not to the node
  (RFC-0025). Two tenants may each hold a `viewer`. Every node-scoped
  identifier of an instance — its registry key, its containers, its
  per-app network, its gateway site file, its data directory, its
  deploy token, its creation permit and its deploy hook path — uses a
  **key** composed once from the tenant's frozen short name
  (`oaap.core.tenant` 1.1/2.4):

      key = <slug>-<name>      in a tenant
      key = <name>             in the default tenant

  Composed at creation and never recomputed, so nothing can move an
  instance between tenants and a tenant rename touches no identifier.
  Before an instance is created, **both** must be free: the key on the
  node and the name inside the tenant.

  The **address is built from the name, not from the key**: an instance
  keyed `cls-viewer` is served under `viewer.<label>.<node>`, plus one
  such name per unexpired former label of that tenant
  (`oaap.core.tenant` 1.6). An instance of the default tenant keeps
  `<instance>.<node>` and gains nothing (RFC-0018). An instance's *own*
  registered hostname (RFC-0009) is chosen in full and carries neither
  key nor label.
- **Access.** Every authenticated route of an instance is verified
  against that instance's tenant (`oaap.core.identity` 2.3): a session
  from another tenant is refused at the gateway, before the app is
  reached. Routes the app declares public are unaffected — there is no
  session there to place.
- **Administration.** A `tenant_admin` may install, remove, configure
  and issue tokens for the instances of their own tenant, and sees no
  other tenant's instances at all.

### 2.5 Remote deployment (deploy tokens)

Purpose: close the development loop for a project's AI coding agent —
push to the project repository, trigger a deployment, test the running
result immediately, without a platform administrator in the loop. This
is the smallest working core of the Studio idea.

- Every instance installed from a remote source records its **package
  source** (e.g. git URL, path, ref). Remote deployment normally means
  "fetch the recorded source again" — a deploy request can never
  supply a *different* source. A request MAY bring the package itself
  (2.14), which is a different thing: it names no source at all and
  costs the node no credential.
- An administrator MAY create a **deploy token** for a **test-channel
  instance**: an opaque random secret bound to exactly one instance,
  shown once at creation, revocable at any time. The platform stores
  only a digest of the token. Tokens for production-channel instances
  MUST NOT exist; moving an instance to `production` invalidates its
  tokens.
- The platform exposes a **deploy hook**: an HTTP endpoint per
  instance, reachable through the gateway on the platform's entry
  points, authorized **solely** by the instance's deploy token (bearer
  credential — no session, no identity headers). On success the
  platform fetches the source fresh, redeploys the instance
  (same-version redeploy is test-channel semantics per 2.3), and
  responds with the outcome and the instance's entry URL.
- Every remote deployment MUST be **audited**: time, instance, source
  revision, outcome — visible to administrators in the portal.
- Failed token attempts MUST be throttled like login attempts, and
  responses MUST NOT reveal whether an instance name exists.

The production path is unchanged and deliberately excluded: promoting
to production remains a human action with a version bump.

### 2.6 Portal integration

Install/instance management and the store happen in the portal,
restricted to `server_admin` (RFC-0008 — this operates on the
platform itself, not on one app's own data); app **configuration**
(an installed instance's own settings) stays `admin`/`keyuser` per
RFC-0002, unchanged. Each instance appears as a role- and
group-filtered launchpad tile (portal spec, RFC-0007). Deploy tokens
are created and revoked by server_admins in the portal (instance
object page), and the deploy audit trail is visible there.

**One-click store install.** A server_admin MAY install an app
directly from the portal's store page. The trust model mirrors 2.5
("a request can never supply a source"):

- The portal request names **only the app id and the source it was
  seen in**. It carries no package source, no manifest, no version —
  nothing installable.
- The privileged host side resolves the app id **against the
  platform's configured store sources** (the same list the store page
  reads) and installs from what *that* lookup returns. An app id that
  no configured source lists is refused, and so is a source id that is
  not configured. A compromised portal can therefore at worst install
  apps the server_admin already chose to trust by configuring their
  source, and can only *choose among* those sources — never add one.
- **When several sources list the same app id, the highest trust class
  wins**; configured order decides only within one class (RFC-0012 §3).
  Resolving by order alone made a foreign list a takeover path: claim a
  known id, sit above the real list, collect the one-click install.
- **An installed instance records the source it came from**, and a
  later resolution for that instance prefers it as long as that source
  still lists the app. Changing an instance's source stays possible and
  becomes a deliberate, reported act instead of a silent one.
- **Installing from an `unverified` source MUST take an explicit
  confirmation**, and the confirmation MUST reach the deploy log: who
  accepted which source, when, for which app. This is a brake against
  inattention, not a security boundary — what protects against a
  compromised portal is the resolution rule above.
- One-click installs land on the **production channel** (installing
  from the store means using the app); test instances for development
  remain a deliberate choice (CLI, or the portal on a development
  node — see below). Re-clicking an installed app follows the redeploy
  semantics of 2.3 — same version on production is refused, a newer
  listed version updates.
- Every one-click install is **audited** like a remote deployment
  (time, app, source, outcome) and visible to server_admins.

**Channel choice (0.2.37, RFC-0050 §6 answer 4).** A NEW instance from the
store takes one decision per install, made by the person installing: **straight
to production** (the default, as above) or **with a test instance** — the
instance is then called `<app>-test`, lands on the test channel, and goes live
by promotion (RFC-0020). The request carries `channel` = `test` or
`production`; anything else is production, and the host decides again. An
existing instance keeps the channel it has (2.3); the choice is not offered
for an installed app.

**Updating a named instance (0.2.38).** An app may be installed several times
and under names that are not its app id. "Update" therefore names the
INSTANCE: the request carries the instance key as `update` and the app id as
`app_id` (the source is searched for the app, never for the instance name). The
host judges again: the instance exists, belongs to that app, and — for a
`tenant_admin` — to the acting tenant (2.3 rule 3); the instance keeps its
channel and its tenant, an operator acting on a tenant's instance included. A
request that names no existing instance never creates one.

**Test first, where a test instance exists (0.2.38).** A PRODUCTION instance
whose tenant also holds a TEST instance of the same app (a rehearsal does not
count) is not updated from the store directly; the host refuses and names the
test instance. That one is updated, and production follows by promotion
(RFC-0020), which carries the tested bytes. A production instance WITHOUT a
test instance is updated directly, under the version and envelope rules of 2.3.

**A further instance (0.2.38).** A second instance of an installed app is a
separate act with its own name (`new` = true, the name in `instance`, the app
id in `app_id`): a name that is already taken in the tenant is refused, never
read as "update the holder of that name".

**A package catalog as a source (0.2.37, RFC-0050 stage 2).** A store source
whose address is `catalog:<instance key>` names an instance of THIS node — the
package catalog app (`package-catalog`) or any app that writes the same files.
Nothing is fetched over a network: the host reads, from the instance's storage
`data`, the list `store.json` (store list format 0.2 whose entries carry
`package{zip, sha256, size}` instead of `package{git, path}`, `zip` a relative
path of plain names) and the packages beside it. Rules, because everything in
that directory is written by an app:

- the list is **validated entry by entry**; an entry that cannot be trusted is
  left out, a list that is not valid is an **error shown to the operator**,
  not an empty store;
- a package path is relative, plain, and reaches a **regular file inside the
  storage** without passing a symbolic link — refused by the kernel where the
  platform allows (`O_NOFOLLOW` per component), not by a check that has already
  finished;
- the host copies the package to a directory it owns, compares **size and
  SHA-256 of the copy** with the list, and installs THE COPY through the ZIP
  path of 2.5 — so the envelope rule, the version rule (production takes a
  higher version only) and the channel rule are the ones every ZIP install
  has;
- what the list says about a package (app id, version) is **held against the
  manifest inside** before anything is built; a mismatch refuses the install;
- the instance records `store_source` (so "update to vX" resolves against the
  same list) and is **not** marked as sideloaded (RFC-0037): the source is the
  answer to "where did this come from";
- the portal never reads the storage: the host writes it a copy of each
  catalog's list **without file paths** (`apps/catalog-<source id>.json`), with
  the state view; a catalog it cannot read is written as an error the store
  page shows. A refusal by the catalog reaches the person with its reason, not
  as "not listed".

The source is added with `oaap store add-catalog <instance>` (trust class
`verified` by default; `--trust unverified` asks for a confirmation on every
install). Only the operator adds it; a request can pick among configured
sources and never add one — the rule of this section is unchanged.

**A catalog that mirrors a marketplace (RFC-0077, `oaap.dist.marketplace`
0.1).** The package catalog MAY follow a marketplace feed through a bound
destination (`upstream`, bearer = a machine key). This changes nothing on the
host: what arrives is checked and taken in by the catalog app with its own
rules and then appears in `store.json` like an uploaded package, and the host
applies every rule above to it. The node never talks to the marketplace.

**Which tenants see an entry — `visible_to` (0.2.66, RFC-0050 §9).** An entry
of a catalog's list MAY carry `visible_to`: a non-empty list of tenant labels.
Absent means every tenant (RFC-0050 §6 answer 1). Rules:

- a `visible_to` that is not a non-empty list of valid labels makes the entry
  **unusable** (left out), never "everybody" — a damaged filter must not become
  the widest one;
- the store page shows a `tenant_admin` only the entries that name their
  tenant (or carry no filter), and nothing says that others exist; a
  `server_admin` sees every entry with its filter;
- the host judges again when it resolves an install or an update: an entry
  whose `visible_to` does not name the tenant the instance is in (update) or
  lands in (new) **does not resolve**, whoever asks — the operator included —
  and the refusal names the filter, not "not listed". The same holds for
  every other way that resolves a store id into a tenant (profiles, cohort
  templates).

**The tested package into the catalog — `catalog-put` (0.2.66, RFC-0050 §9).**
A `server_admin` MAY hand the retained package of an instance that runs from
an uploaded package (2.14) to a package catalog that is a store source of this
node: portal (instance → Deployment → "In den Katalog übernehmen") or
`oaap app catalog-put <instance> [--catalog <source|instance>]`. Rules:

- only a **retained package** — the bytes that were tested; an instance from
  Git or a store list is refused (it is distributed from there);
- the host writes into `inbox/` of the catalog's storage the ZIP and then,
  last, a note (`<app>-<version>-<sha12>.json`: SHA-256, tenant label,
  instance name, channel, the person). That directory is written by the app,
  so the host goes through directory handles that do not follow symbolic
  links; a link in place of `inbox` is refused, not followed;
- the **catalog is the only writer of its state**: it checks the checksum
  against the note and the package under its upload rules, takes it in **not
  released**, records the origin, and answers in `<stem>.result.json`; the
  host reads the answer (bounded wait) and passes it to the person — a refusal
  with its reason, and no answer as "not answered yet", never as refused;
- releasing stays a person's act in the catalog. A tenant_admin cannot hand
  over (the catalog supplies other tenants).

**Creating instances from the portal — only on a `dev` node.** The rule
above ("a request can never supply a source") is what makes a
compromised portal survivable, and it is kept for every ordinary node.
On a node whose profile says it is a workbench (`oaap.core.host` 2.5,
RFC-0011), a server_admin MAY additionally create instances from the
portal:

- **Test channel only.** Portal-created instances land on the test
  channel; the production path stays the one-click store install. This
  is the same reasoning as 2.5: creating a test instance is a
  development act, and the profile is what says that development
  happens here.
- **The package source MAY be named by the request** — the case a
  brand-new app repository is always in, before any store list carries
  it. The host MUST still refuse anything that is not a remote Git
  source (no local paths — that would let the portal build an image
  from arbitrary files on the machine, a different power altogether).
- The host side MUST re-check the profile itself. The portal deciding
  it is allowed would make the profile a portal setting.
- **What is given up must be stated, not buried:** on a `dev` node, a
  compromised portal can install code the operator never chose to
  trust. That is a reasonable trade on a workbench and a bad one on a
  machine holding customer data — hence per node, not globally.
- Creating an instance is **audited** like every other deployment.

An implementation without node profiles behaves exactly as before: no
node has `dev`, so the portal creates nothing.

**The second exception: production from an uploaded package, on a
`sideload` node** (RFC-0037, 0.2.29). Where the node carries `sideload`
(`oaap.core.host` 2.5), a `server_admin` MAY create **or** update a
**production** instance from a package uploaded in the portal. The
rules are 2.14.2's; what belongs here is the boundary: this is the only
other case in which a portal request results in production code, it is
`server_admin` only, and the host MUST re-check the profile itself —
for the same reason as `dev`, that a profile the portal could assume
would not be a per-node decision.

### 2.7 Visibility (RFC-0007)

Every registry instance carries an optional `visibility` setting,
alongside — never inside — the manifest-derived `roles`:

- **`{}` (default, "all")**: unchanged behavior — role check only.
- **`{"groups": [g1, g2, ...]}`**: an ADDITIONAL restriction, checked
  by the gateway/identity alongside the role check (both must pass;
  `oaap.core.identity` 2.6, `oaap.core.gateway` "Visibility groups").
  This is an **operator decision made after installation**, per
  instance — never in the app's distributed manifest (a store package
  does not know an operator's teams).
- Set via `sudo oaap app visibility <instance> all` /
  `sudo oaap app visibility <instance> groups g1,g2,...` — updates the
  registry, regenerates that instance's Caddy site(s) (LAN and, if
  registered, external subdomain — the same generator function serves
  both), and reloads the gateway. Same mechanics as `oaap external
  set`/`oaap edge add`.
- The portal offers the same control on `/instances` (list report +
  object page, server_admin only) — since its registry mount is
  read-only, the change is queued through the same host-side worker
  that already applies store installs (2.6), not written directly.
- Visibility **survives reinstall/redeploy** of the same named
  instance (like the port assignment in 2.3) — a redeploy must not
  silently reopen a group-restricted instance.
- `server_admin` bypasses every visibility restriction (RFC-0008).

### 2.8 Instance configuration

An instance's config values (2.3) are **operator-owned and editable for
the life of the instance** — install time is not the only chance to set
them. The deployment contract promises apps exactly this ("no config
files the operator must edit", rule 4), so the runtime must offer it:

- **Only declared keys.** The editable set is the manifest's `config`
  block of the installed version. Neither CLI nor portal can introduce
  an environment variable the app never declared, and `OAAP_APP_SECRET`
  is platform-owned — never listed, never settable.
- **Secrets are write-only.** A `secret: true` value is never rendered
  back into a page or printed by the CLI; the portal shows only whether
  it is set. Submitting an empty secret field means "keep the stored
  value" — clearing one is an explicit `unset`.
- **A change takes effect immediately.** Config reaches apps as
  environment variables, which container runtimes bake in at start —
  the runtime therefore **recreates the container** rather than
  restarting it. Storage, entry point, port, version, visibility and
  deploy token are untouched; the app is briefly unavailable.
- **No version bump, on either channel.** Configuring is not deploying:
  the production-channel rule "same version is refused" (2.3) governs
  *code*, not settings. An operator must be able to fix a wrong or
  missing value on a production instance without inventing a release.
- **Operator values outrank manifest defaults.** A redeploy — including
  one triggered by a deploy token — keeps what the operator set; a
  default only fills a key that has no value yet.
- **`server_admin` only**, in CLI and portal alike (RFC-0008): config
  values steer the platform's own instance and routinely contain
  credentials. This does not touch an app's *own* in-app settings,
  which stay `admin`/`keyuser` (2.6).
- **List-valued keys can grow.** `set --append` (0.2.15) appends the
  new entry to the current value with `;` instead of replacing it —
  needed for keys that hold one entry per subject (FleetView's node
  and key lists were the driver): a secret list cannot be re-entered
  wholesale, because the operator can never read the stored value
  back.
- **A key MAY declare `file: true`** (0.2.62): its value is the content
  of a file -- an OpenVPN `.ovpn` with comments, a certificate, a realm
  export. It is stored and handed to the container as **one base64
  line** (the rule below: a config value stays one line), and the portal
  offers a **file upload** instead of a text field and encodes it itself;
  no file chosen keeps the stored value, an empty file or one above
  256 kB is refused. The app decodes. A platform older than 0.2.62
  ignores the field; the value is then set by hand, base64-encoded.
- **A list-valued key MAY declare `multiline: true`** (0.2.16), and the
  portal then offers **one line per entry** instead of a single-line
  field. This is a presentation rule with a hard boundary behind it:

  > **On the wire a config value stays one line.** The portal splits
  > and joins; what is stored and handed to the container is the
  > `;`-separated form.

  The reason is not taste. Config values reach an app as environment
  variables, and the runtime carries them in a **line-based** env file
  (reference: `instance.env`, passed as `--env-file`). A newline inside
  a value would tear that file apart and, on the next read, silently
  swallow half the configuration — a corruption that surfaces long
  after the edit. The restriction that follows is stated plainly rather
  than hidden: **no entry may itself contain `;`**, and an entry that
  does is **refused with a message naming it**, never split silently.

  Until 0.2.16 there was no such declaration, and apps invented the
  same workaround twice independently (FleetView's node list, the AI
  gateway's suppliers and aliases). A convention arrived at twice
  belongs in the platform. An app that declares it keeps working on an
  older node — the manifest rule of 2.2 is "strict schema, tolerant
  runtime", so an older node ignores the key and shows a single-line
  field.
- **A key the app itself defines MAY declare `generate: token`**
  (0.2.22), and the portal then offers to **produce the value** instead
  of asking a human to invent one. Three rules make this more than a
  convenience:

  > **The platform generates what its own storage can carry.**

  A value typed by a person comes from wherever they got it — a
  password generator's output routinely contains `;`, which a
  list-valued key refuses (2.8 above), or `=` and whitespace, which the
  line-based env file cannot carry safely. The generated value is
  URL-safe base64 without padding: 32 bytes of randomness, alphabet
  `[A-Za-z0-9_-]`, no separator, no quoting problem, safe in an env
  file, in a `;`-list, in a URL and on a command line.

  - **It is opt-in, and the manifest is the only place that knows.**
    Most secret keys hold *somebody else's* credential — a supplier
    key, a fleet key, the root key of a foreign system. Generating a
    value there is not helpful, it is wrong. Only a key whose value
    **this app defines** may declare it.
  - **The value must be readable until it is saved.** A generated
    secret that is written straight into write-only storage is lost to
    the operator who has to hand it to the other side. The portal shows
    it, says plainly that it will not be shown again, and only then
    stores it.
  - **Generating is not storing.** Producing a value changes nothing;
    the operator saves the form as they would with a typed one. An
    abandoned page leaves no trace and no audit entry.

  An app that declares it keeps working on an older node — "strict
  schema, tolerant runtime" (2.2): the older node ignores the key and
  shows an ordinary field.
- **`generate: vapid`** (0.2.59, RFC-0079) is the second kind: the
  32-byte big-endian private scalar of a NIST P-256 key (`1 ≤ k < n`,
  drawn again otherwise) as base64url without padding — the Web Push
  (VAPID) private key. The app derives the public key itself. The same
  three rules apply. Any other value of `generate` is recorded as "no".
- **A tenant build may generate** (RFC-0079, RFC-0055 §17): a step
  `app.config` with `generate: true` produces a value of the kind the
  manifest declares, **only into an empty key**. A value that is there —
  generated earlier or typed by hand — is never replaced, because
  replacing a push key voids every subscription of the instance. Note,
  audit trail and deploy log name the key and the kind, never the value.
- **The command line generates only when asked** (0.2.82, BookStack stage 1,
  2026-11-23): `oaap app config set <instance> <KEY> --generate` follows the
  tenant build's rule -- the kind the manifest declares, only into an
  empty key, never replacing; it takes no value and no `--append`. The
  value is printed nowhere and the deploy log names the key and the kind.
  `oaap app install` does not generate; after an install it names every
  empty key that declares `generate:`, each with that command.
- **Auditable without leaking.** Every change is recorded with
  instance, key name, actor and time — values never appear in any log.

**What `secret: true` promises, and what it does not.** The promise is
about *exposure through the platform's own surfaces*, and it is worth
stating outright rather than leaving to inference — an unstated promise
about credentials is the kind somebody later relies on:

- **It does promise:** the value is never rendered into a page, never
  printed by the CLI, never written to a log or an audit record, and
  never returned by any API the portal offers. It reaches the app only
  as an environment variable. Submitting an empty field keeps the
  stored value, so a secret cannot be cleared by accident.
- **It does not promise encryption at rest.** The value is stored as
  plain text in the instance's own environment file, readable by root
  and by nothing else (mode 0600). Root already owns the platform, so
  this weakens nothing that was not already true — but it means
  "secret" is a UI property, not a cryptographic one.
- **It therefore does not promise anything about backups.** A platform
  backup contains every instance's configuration, and so contains every
  secret. The backup interface says so in as many words
  (`oaap.data.backup`); a backup file is a credential store and must be
  guarded like one.
- **There is no rotation, expiry, or record of last use**, and a value
  is available to the whole app process rather than to the one purpose
  it was issued for.

None of this is a defect for the case config was built for — an app's
own settings on a single-tenant node. It becomes one as soon as an app
needs credentials for *outbound* work against several targets, because
the declared-key model gives it a fixed set of keys and no way to add
one at runtime. RFC-0013 §5 is the first real case; it deliberately
defers the general answer until that case is built, rather than
guessing at the shape.

### 2.8.1 The instance's own names (RFC-0043, 0.2.30)

An instance may own several public names — a canonical name and
aliases (RFC-0018) — besides the automatic node address every
instance gets. An app that **publishes** an address (a short link, a
QR code, an address in a mail) needs the name the operator chose, not
the `Host` of whichever request is in front of it. The runtime tells
it:

- **`OAAP_INSTANCE_NAMES`** is set in the container environment of
  every instance that has at least one public name: comma-separated
  **origins**, each with scheme and never a path. **Order is
  meaning**: the canonical name first, then the aliases in the order
  they were registered, then the automatic node addresses last (the
  current one first, then the unexpired former ones, 2.4). An app that
  wants "the" address takes the first entry.
- **The scheme is the one the public reaches the name under:
  always `https`** (0.2.90) — on a node with its own TLS and behind an
  edge that terminates TLS alike, so the app never guesses it. Until
  0.2.89 a node behind an edge said `http`, the scheme its own gateway
  serves; every app that publishes an address had to turn it back, and
  a site wrote `http://` into its sitemap and canonical link (I-81). An
  app that still turns `http://` into `https://` keeps working. A
  running container learns the new form at its next start.
- **Absent, not blank,** when the instance has no public name at all
  (no name of its own and a node without an external hostname). The
  app then falls back to the request's `Host`, as before.
- **Information, not authorisation.** Whether a name reaches the
  instance is decided at the gateway and only there. An app MUST NOT
  refuse a request because its `Host` is missing from the list, and
  MUST NOT accept one because it is present. The list answers one
  question: *under which names may I publish myself?*
- **A change of names recreates the container.** `address set`,
  `alias-add`, `alias-remove`, `address remove` and a change of the
  node's external hostname all go through one door, from the CLI and
  from the portal alike, and that door ends with the container. A
  regeneration of the gateway that changes no name (a platform
  update, a tenant rename) refreshes the stored environment but does
  not restart every app on the node; `oaap app address show` then
  says which running container still carries old names, and
  `oaap app restart` hands over the new ones. What the app reads is
  the **container's** environment — `address show` reports that, not
  the file.
- **A rehearsal (2.15) lists its own names,** never the production
  instance's: the copied environment is scrubbed of the variable and
  the install computes it afresh.
- The variable is platform-owned like `OAAP_APP_SECRET` (2.4.3 rule
  3): never listed, never settable. An app MAY let its administrator
  add names of its own or choose a default among them; it MUST NOT
  hide a platform name (RFC-0043 N3).

### 2.8.2 Destinations (`oaap.net.destinations` 0.1, 0.2.31)

Manifest 0.5 adds a `destinations` section in which an app declares the
external targets it *can* use. A declaration grants nothing. An
operator binds a tenant's destination to the instance, and only then
does the platform-owned environment change:

- an `http` binding sets `OAAP_DESTINATION_<NEED>_URL`, an address on
  the gateway; the credential stays with the platform;
- a `tcp` binding fills the fields the declared need names (`host`,
  `port`, `user`, `password`) — **handover**, said so wherever the
  binding is shown.

Bindings survive a redeploy like links do. A binding or unbinding
recreates the container, because the environment is what the app reads.
Every `OAAP_DESTINATION_*` variable and every handed-over field is
platform-owned (2.4.3 rule 3): never listed as config, never settable,
and a manifest whose handed-over field collides with a `config` key or
an `OAAP_*` name is invalid. The rules themselves live in
`oaap.net.destinations`.

### 2.8.3 Business authorization (`oaap.core.authorization` 0.1, 0.2.36)

Manifest 0.6 adds an `authorization` section: the objects, activities,
fields and role templates an app can have *allowed* inside it. A
declaration grants nothing; a tenant builds roles from it (`oaap authz`).
At install, **before any image is built**, the declaration is registered
with identity and compared with the registered one (additive, destructive,
unchanged). A destructive change names the roles and assignments that would
lose something and stops the install unless the operator passes
`--confirm-authorization`. A package that no longer has the section
after it had one is the same kind of change.

The instance receives `OAAP_AUTHZ_URL` and `OAAP_AUTHZ_KEY` — platform-owned
like the twin's (2.4.3 rule 3), minted once, scoped to `oaap.authz`, never
for a rehearsal (it would read the production tenant's grants). The rules
live in `oaap.core.authorization`.

### 2.9 Store sources (RFC-0012 §2/§4)

A **store source** is a list of apps a node may install from. It is a
node-level fact, maintained by `server_admin`, and it is an **object**,
not a URL with a label:

- **`id`** — stable identity, never the URL. Everything else refers to
  it: the resolution rule of 2.6, the installed instance, the log
  record. Renaming or moving a list MUST NOT change its id.
- **`url`**, **`name`**, **`origin`** (who publishes it, shown to the
  user verbatim), **`enabled`**.
- **`trust`** — `platform` ("von uns", what the installation shipped) ·
  `verified` ("geprüft", curated by us or a selected partner) ·
  `unverified` ("muss bestätigt werden", anything else). An operator
  MAY set `verified` and `unverified`; `platform` is reserved for
  shipped sources, so that "von uns" means the same thing on every
  node. Finer distinctions belong in `origin` as text, not in more
  classes.
- Sources the installation ships additionally carry **`shipped`** and
  **`shipped_url`** — the URL as delivered.

**Shipped sources MUST survive a move.** An update reconciles them: for
each shipped id, if the node's stored URL still equals its
`shipped_url`, both follow the new URL; if they differ, the operator
edited it and the entry is left alone and the difference **reported**.
`enabled`, `name` and `trust` set by the operator are never
overwritten, and a removed shipped source stays removed — the removal
is remembered by id. Without this, the day one of our lists moves every
node in the field strands, visibly only as an empty store.

**Migration is a one-time act, not a rule.** A node upgrading from the
old `{url, name}` form derives id and trust class **once**, from the URL
prefix, and writes the result down. A trust class recomputed from the
URL on every lookup would silently change when a repository is renamed.

### 2.10 Application class and the launchpad tile (RFC-0012 §1.2)

A manifest MAY declare **`app.class`** — what the app *is*, as opposed
to `app.type` (2.2), which says how it is *packaged*:

| value      | meaning                                          |
|------------|--------------------------------------------------|
| `frontend` | has a user interface — the default when absent   |
| `service`  | used by other software, not by a person directly |

- **A `service` gets no launchpad tile by default.** Every instance got
  one until now, which put purely machine-facing apps on the launchpad
  as tiles leading to a page no human wants.
- **The node decides from the manifest it installed, never from a store
  list.** A list is a description; it must not be able to change what a
  stranger's launchpad shows, and the answer has to survive a source
  being disabled, removed or unreachable — and exist at all for an app
  installed straight from Git, which no list mentions. The runtime
  therefore records the class in the instance registry at install time.
  The store list carries `app_class` too, generated from the same
  manifest field (RFC-0012 §1.3), for filtering and labelling.
- **An unknown value counts as `frontend`.** Same rule as everywhere
  else in the format (RFC-0012 §8.1), and the safe direction: a tile
  too many is untidy, a missing tile hides a working app.
- **`app.class` is not a `must_understand` feature** (2.2). A node that
  ignores it shows one tile too many — untidy, not broken — and
  refusing the app instead would be the greater harm.
- **The operator overrides it per instance**, in the registry alongside
  — never inside — the manifest-derived class, exactly like visibility
  (2.7): `auto` (default, follow the class), `on` (always show),
  `off` (never show). Set via
  `sudo oaap app tile <instance> auto|on|off`; the portal offers the
  same control on the instance object page, queued through the
  host-side worker because its registry mount is read-only.
- The override **survives reinstall/redeploy** of the same named
  instance, like the port assignment (2.3) and visibility (2.7). The
  class itself does not: it is re-read from each installed manifest,
  because it describes the app and the app may have changed.
- **A hidden tile is not access control.** It is the same UX-only layer
  as the role and group filter (portal spec 2.2): the instance keeps
  its routes, its roles and its URL, and the gateway keeps enforcing
  them. Hiding an app from a user is what visibility groups (2.7) are
  for.

### 2.16 Launchpad hints: section label and an embeddable reserve (RFC-0036 D1/D2)

A manifest MAY declare a **`launchpad`** section — a developer hint
about how the tile is *displayed*, never about who may *see* it (that
stays 2.7/2.10, the operator's decision):

| field        | type    | meaning                                        |
|--------------|---------|-------------------------------------------------|
| `group`      | string  | a section label; tiles sharing one are shown under a heading. Absent/empty means the pre-existing, unlabelled bucket. Max 40 characters. |
| `embeddable` | boolean | reserved; has no effect yet — see below.        |

- **`group` is display only, like `app.class` (2.10).** It is read from
  the manifest at install time, never from a store list, for the same
  offline-answer reason 2.10 gives; a redeploy re-reads it, because it
  describes the app, not the operator's decision about this instance.
  There is no per-tenant reordering or renaming in this version — that
  would be an operator decision on top, deliberately not built until a
  concrete need shows it (RFC-0036 D2, narrower than Jörg's original
  tenant-design-editor idea, same reasoning RFC-0035 D3 used for a
  platform-wide theme before a per-tenant one).
- **`embeddable` does nothing today.** The launchpad (portal spec 2.6)
  opens every tile as a normal link, target `_blank` — an app stays a
  separate page, per RFC-0016's network isolation, which a shell cannot
  paper over without weakening it. RFC-0036 D1 decided to keep that for
  now, but reserved this field so a future embedded shell mode has a
  name to read without a breaking manifest change — the same non-
  breaking-reserve pattern RFC-0035 D3 used for a future per-tenant
  theme. An app that sets it `true` is only stating that it was built
  with that future mode in mind (e.g. it does not depend on full
  browser chrome); nothing enforces or checks the claim yet.
- **Neither field is a `must_understand` feature** (2.2). A node that
  ignores `group` shows the tile without a heading; one that ignores
  `embeddable` loses nothing, since nothing reads it yet.

### 2.24 Cases from an app's backend (0.2.44, manifest 0.9, RFC-0061 §3.2)

An app MAY declare that its backend opens cases in its tenant:

```yaml
cases:
  submit: true
```

- **What the instance gets.** Two platform-owned variables (2.8, never
  operator-editable):
  - `OAAP_CASES_KEY`: an API key (RFC-0027) of the instance's machine
    principal `instance:<name>`, limited to the pseudo-instance
    `oaap.cases.submit:<name>`;
  - `OAAP_CASES_URL`: `http://<gateway>:<the instance's own port>/platform/cases/submit`.
- **One door, one instance.** The gateway passes
  `oaap.cases.submit:<name>` as the instance only in the
  `/platform/cases/submit` block of that instance's own site
  (`oaap.core.gateway` 0.2.17). The key therefore opens nothing else —
  not the app's own pages, not another instance's door.
- **What the case records.** The source (instance, app, version,
  tenant) comes from the gateway, as for the feedback button. A person
  the app names `on_behalf_of` is the app's statement, stored as such,
  not an attestation (RFC-0061 §3.2).
- **Minted once**, like the twin and authorization keys; never for a
  rehearsal (it would write into the production tenant's inbox). A
  redeploy without the field stops handing the key to the app. Its
  life follows the instance like the other platform keys (2.25).
- **Values.** `true` or `false`; anything else is refused where the
  manifest is validated. No field: nothing changes.

### 2.25 Platform keys follow the instance (0.2.45, RFC-0062)

The platform's keys of an instance — `OAAP_PLATFORM_KEY` (twin),
`OAAP_AUTHZ_KEY`, `OAAP_AUTHZ_ADMIN_KEY` (
`oaap.core.authorization`), `OAAP_CASES_KEY` (2.24) — belong to the
machine principal `instance:<key>`. Identity and the twin find the
instance by that name, so a key must not outlive the instance it was
made for:

- **Removal** (with and without `--purge`) MUST revoke every key of the
  principal, delete the principal and drop the instance's
  authorization record. A kept `instance.env` MUST lose the key
  variables, so a reinstall under the same name mints fresh keys and is
  unreachable by the old ones. Best effort: if identity is down the
  removal completes, says so, and the update step below clears the rest.
- **Rename** MUST reissue the keys under the new key before the
  containers are recreated, carry the administration flag over, and
  retire the old principal.
- **Renewal.** A key that expires within 30 days, or that identity no
  longer accepts, MUST be renewed: a new key into `instance.env`, the
  running instance's containers recreated, then the old key revoked. A
  sleeping instance (2.22) gets the new key without a recreate, since
  waking recreates. A daily timer at 04:30 does this
  (`oaap app instance-keys renew`); a rehearsal holds no keys and is
  skipped.
- **What already lies on a node.** An update step revokes the keys and
  deletes the principals of instances that no longer exist and drops
  their authorization records, once; it is silent when there is nothing.

**Everything else held under the name (0.2.121).** The same rule holds for what others hold *for* the instance and what its
tenant granted *to* it: API subscriptions, every key limited to it, open tickets for either, its data bindings, the shares it
laid, its event grants, the origin it writes under (`app:<id>:<instance>`), and the gate process or short-link service that
names it. A rename -- of the instance or of its tenant -- carries them over. A removal ends them. And before a **new** instance
takes a name, whatever still lies under it is ended; if that cannot be done, nothing is installed. An update lists what lies
under names no instance has and changes nothing; `oaap app instance-keys clear --name <name>` ends it.

**Left-behind data belongs to the app that wrote it (0.2.122).** A removal without `--purge` keeps storage and `instance.env`
so that reinstalling recovers them. That promise is made to the same app, so the note of a removal records the app id. Another
app under that name is refused -- at the announcement, at the upload review, and at the install -- until an administrator
purges what is left (`oaap app purge <name> --tenant <label> --yes`; the label says whose, when several tenants left data under one
name) or a different name is chosen. The message names the earlier app; it is the same tenant's. A note written
before 0.2.122 has no app id; there the app's name has to match.

**The name is not the identity (0.2.122).** The gateway tells the backend's case door the instance's id (`X-OAAP-Source-Id`)
beside its name, and every site strips the header from a client. A service that lets an app work on what it handed in earlier
compares the id: after a purge the name may be anyone's, the id is not given again.

**Who chose the package (0.2.122).** An entry of the MCP source list carries `"from_operator": true` when the operator of the
node chose where the package came from (store source, Git address, directory, or a ZIP a server_admin put in). `app` is what a
package calls itself; whoever treats an app id specially checks both.

**A name that still answers is taken (0.2.121, RFC-0026 3.3).** While a renamed instance answers under its former name or node
key, no other instance of the tenant gets that name; the renamed one itself may go back to it. Two sites for one address make
the gateway refuse its whole configuration, for every tenant. The refusal never says who holds the name.

### 2.26 Disk grants: one base per instance (0.2.46, RFC-0063)

An instance that holds grants (`oaap.data.disks` 0.1, `disk_grants` on
its registry record) is created with exactly one extra mount on its
**primary** service:

```text
--mount type=bind,src=/srv/oaap/grants/<instance-id>,dst=/oaap/disks,bind-propagation=rslave
```

The rules for that mount:

- **What the app sees:** `/oaap/disks/<grant>`, one folder per grant,
  read-only unless the grant says `rw`. Grants made or taken later
  appear and disappear in the running container, without a restart.
- **What the app does not see:** a disk, an archive mount, or anything
  else of the host. The base is keyed by the instance id, so a rename
  moves nothing.
- **The registry is asked**, not the caller, as for `resources` and
  `shared_mounts`, so the door that recreates the container does not
  decide.
- **The start rule:** a mandatory grant whose source is not there
  refuses the (re)creation **before** any container is removed. This is
  `DiskAbsent`, a `DiagnoseRefused`, and `wake` asks the same rule. An
  optional grant shows an empty, unwritable placeholder.
- **A rehearsal** gets neither the base nor a grant. A redeploy keeps
  `disk_grants`, and a removal unmounts them and removes the base.
- **An app MUST NOT rely** on a grant being present at its start after a
  reboot. Docker starts the container before the boot unit has opened
  the disks, and until then the placeholders are empty and read-only.

### 2.27 Closed egress: the mechanism (0.2.47, RFC-0068)

The rule belongs to the tenant (`oaap.core.tenant` 2.12). Here is what it does to an instance.

- **Every network a closed instance joins is internal** and has a bridge named `oaapc<hash>`:
  its own and every link network. One closed end makes a link network internal; an existing
  ordinary one is replaced.
- **One node rule** drops what arrives on such a bridge: `INPUT -i oaapc+ -j DROP`, IPv4 and
  IPv6. `oaap-egress.service` sets it before `docker.service` on every node, written by
  install and update alike.
- **Docker's answer decides.** Before any container is removed, every door that recreates a
  closed instance asks Docker about its network and the node about its rule, and refuses
  if either is wrong. Waking asks too. The flag cannot be changed, so
  `oaap tenant egress <label> --close --yes` moves an instance: containers removed, network
  replaced, containers made again, the gateway reconnected.
- **A sweep every minute** (`appctl.py egress-sweep`, in the instance watch) sets a missing
  rule and stops a running closed instance that is on a wrong network. Both go to the tenant
  log. Without a closed instance it asks Docker nothing.
- **An update does not repair into the open**: it warns about a faulty closed instance and
  leaves it.
- **Refused while closed:** a non-HTTP endpoint (2.13, RFC-0015) and `tun: true` (2.23), at the
  grant, at install before anything is built, and at start. Closing a tenant is refused while
  an instance that is not excepted holds one. An open remote access or a running deployment
  blocks moving the instance, in either direction.
- **`oaap status`** shows one line with what Docker and the node say, `FAULT` makes the node
  DEGRADED. Nothing on a node without a closed instance. It only reads.
- **No link to an open AI gateway** (0.2.48, RFC-0068 stage 3). A link between a closed instance
  and an open instance of the app `ai-gateway` is refused at `oaap app link add`, at the
  portal's request, and when the link network is built, so a restored link gets no wire. Over a
  link the app holds its own key, and nobody can read that key's light; a destination holds it
  on the platform (`oaap.net.destinations` 2.10.1). Closing, ending an exception, excepting the
  gateway or opening its tenant are refused while such a link would result. A closed gateway may
  be linked.
- **The sweep also writes the destination listener** while a closed instance exists
  (`oaap.net.destinations` 2.10.1).

Building an image is not affected: it happens outside the instance network and holds no
instance data.

### 2.28 The care door: every instance is told when the node reboots (0.2.49, RFC-0069 stage 3)

Every instance — every channel, a rehearsal too — receives one more
platform-owned variable (2.8, never operator-editable):

- `OAAP_CARE_URL`: `http://<gateway>:<care port>/platform/care.json`,
  the node's care door (`oaap.core.updates` 2.7.7, `oaap.core.gateway`
  0.2.20).

It is an **address, not a credential**: the door needs no key, answers
only inside the node, and says when the node reboots and how urgent —
`reboot_at`, `at_local`, `urgency`, `held`, `state`, `measured` — never
which kernel or why. An app that reads it MUST treat 404 and every
error as "no plan"; a door that does not answer holds nothing. Existing
instances learn the address in their recorded environment at the
platform update and in their container at its next restart — an update
is not the moment to restart every app on the node (2.22's rule). The
first reader is the desk (`webtop` 0.1.10).

### 2.29 The base record: what an image stands on (0.2.50, RFC-0071 stage 1)

An image the node builds from a package stands on the base its
Dockerfile names, as the node holds it — the build does not pull again
(RFC-0071 §1), so every later build stands on the base of the day the
node first pulled it. The deploy therefore records, per built service,
right after the build:

- `base.ref` — the `FROM` reference of the final stage (followed through
  stage aliases; a reference with a variable, or `scratch`, is not
  guessed and stays empty);
- `base.digest` — the index digest the node holds for that reference
  (`RepoDigests`), i.e. the base the build actually used;
- `base.built` — when.

A foreign image (`image:` in the manifest) is its own base: its local
digest is read from the image itself and needs no record. An instance
built before 0.2.50 has no record; its base is **unknown, never fresh**
until its next build.

The node reads, beside the record (`oaap.core.updates` 2.9): once a day
the upstream index digest of every distinct reference, and the Debian
advisories inside every image the instances run — with no network,
read-only, without pulling, as the image's own user, never inside a
running container. One word per instance, the worst of its services:
`fresh` (base equals upstream, 0 open), `behind` (upstream moved, 0
open — informative), `open` (advisories inside), `unknown` (no record,
no package database in the image, the image the container runs was
removed, or no upstream answer for a week), `stale` (the upstream answer
is older than two days). Reading is 0.2.50; the rebuild is 2.30.

### 2.30 The rebuild: the same package on a fresh base, with a way back (0.2.51, RFC-0071 stage 2)

`oaap app rebuild <instance>` and the button "Neu bauen" on the card
**Abbild** (a `tenant_admin` of the instance's tenant or the
`server_admin`; the worker judges role and tenant from the actor's
record, another tenant's instance is one the node does not have) run one
function:

1. **Refused before anything changes** when the instance is held by a
   reboot protection (`oaap.core.updates` 2.7.2), in standby, in a
   deployment, or has a built service and **no bytes in service** to
   build from (2.31: the retained package or the recorded Git commit) — a
   path or a branch may have moved since the install, and a rebuild must
   not be a silent update. A service that runs a foreign image needs no
   package: its rebuild is a pull.
2. Every base reference (the `FROM` of 2.29) and every foreign image is
   **pulled**. A refused pull changes nothing.
3. **Test first:** a production instance whose tenant holds a test
   instance of the same app is rebuilt only when that test instance
   already stands on the bases just pulled (its base record). A
   rehearsal does not count.
4. The image each service **runs** is tagged as its **predecessor**
   (`oaap-prev/<instance>[-<service>]:prev`) — exactly one per service,
   moved by every attempt, removed with the instance.
5. Built services are built from the bytes in service (2.31); the build MUST
   stand on the digest just pulled. A failing build re-points the tag to
   the predecessor and changes nothing else. When no image changed
   (upstream had not moved) nothing is recreated.
6. The containers are recreated and the instance must **answer** within
   120 s (the same probe as standby's wake: any HTTP status line). It
   answers: the new base record is kept, the tenant's log says
   `instance.rebuild` with the old and the new image id. It does not: the
   tag goes back to the predecessor, the containers are recreated from
   it, the previous base record returns, and the log says so with
   result `failed`.

`--back` (and the button "Zurück auf das vorige Abbild") re-points every
service to its predecessor and recreates. The instance carries the last
rebuild as `rebuild` (`state`: `running`, `done`, `unchanged`,
`build-failed`, `fallback`, `back`, `error`; time; who) for the card. A
rebuild by the node itself, in the window, is RFC-0071 stage 3; the
platform's own images are stage 4.

### 2.31 What a rebuild builds from, and the author's promise (0.2.52, manifest 0.10, RFC-0071 §15)

**The bytes in service.** A rebuild (2.30) builds a built service from
the bytes the instance runs, and from nothing that may have moved since:

- the **retained package** (RFC-0019), or
- the **recorded commit** of a Git install: every install from a Git URL
  records the commit it checked out (`source.commit`, 40 hex digits). The
  rebuild fetches the repository (a blobless clone where the server
  allows it) and checks out exactly that commit, detached; a commit the
  repository no longer has (rewritten history) is a refusal, never a
  fallback to the branch.

A Git install from before the commit was recorded, a path install, and a
missing package are refused with that sentence. One store update or
reinstall records the commit; from then on the rebuild works. "The
current state of the branch" is an **update**, not a rebuild: it stays
the store update's (RFC-0050 — through the test instance where one
exists). A credential inside a Git URL never appears in a sentence.

**The author's promise (manifest 0.10).**

```yaml
care:
  rebuild: self      # or: release
```

`self` promises that building the same source again on a freshly pulled
base changes nothing but the base — the dependencies are pinned (a
lockfile, exact versions), the build fetches nothing unpinned. `release`
says only a new version heals. A missing field counts as `release`. Any
other word, or `care` that is not an object, is a manifest error (a typo
must not decide what the node does by itself). The node keeps the word
verbatim on the instance (`care_rebuild`).

**Self-heal.** The node may rebuild an instance **by itself** (RFC-0071
stage 3) only when both hold: the rebuild has bytes in service to build
from (above; an instance of foreign images only needs none) **and** the
app declares `care.rebuild: self`. A person may rebuild by hand without
the promise. The card "Abbild" and `oaap node care images` say per
instance what a rebuild would build from (package, commit, pull) and
"self-heal: possible / not possible, because …" — one function behind
both.

**A look into an image is bounded (0.2.118).** The node runs a program of the
image to learn its user and its package list. That program is the image
author's. It runs without network, read-only, with 256 MB, one processor and
64 processes; the node reads at most 8 MB of its output and ends it at the
time limit, and its container is removed then too. An image whose list does
not fit counts as unknown.

#### 2.31.1 A build that upgrades OS packages (0.2.60, RFC-0071 §16)

A Dockerfile whose final stage runs an OS package upgrade (`apt-get`/`apt`
`upgrade`, `dist-upgrade`, `full-upgrade`, `apk upgrade`) MUST be built
without the layer cache on every build path (install, store update,
restore, rebuild) — otherwise the cached layer of an earlier build on the
same base is reused and the upgrade never runs again. The base record says
whether the build upgrades (`base.upgrades`). A rebuild of a built service
on an unchanged base digest whose image has the same dpkg list as the
running one MUST keep the running image and report "unchanged" — whatever
the image id says (a no-cache build, and even a cached build of a freshly
unpacked package, gets a new one). The answer to "will
a rebuild help" (`oaap.core.portal` 2.14) uses `base.upgrades`: an upgrading
build is expected to help even when the base equals upstream. Upgrading
Debian's packages is a change of the base layer, compatible with
`care.rebuild: self`.

### 2.32 MCP sources: a door in the manifest, a list on the gateway's own site (0.2.53, manifest 0.11, RFC-0073 stage 1)

An app that serves MCP (Streamable HTTP) declares **one** door:

```yaml
mcp:
  path: /mcp
```

- `path` is a local path (no scheme, no `//`, no `..`, no query) under one
  of the app's own `routes`; the route's roles guard it like any page.
  Anything else is refused where the manifest is validated.
- The platform records the path in the instance's registry record and
  interprets nothing else: it does not speak MCP and does not read tools.
- **`openapi:` is reserved** and refused with a sentence naming I-39.

A gateway app declares that it reads the sources of its tenant:

```yaml
mcp_sources:
  read: true
```

- **What the instance gets.** Two platform-owned variables (2.8):
  `OAAP_MCP_SOURCES_KEY`, an API key (RFC-0027) of `instance:<name>`
  limited to the pseudo-instance `oaap.mcp.sources:<name>`, and
  `OAAP_MCP_SOURCES_URL`,
  `http://<gateway>:<the instance's own port>/platform/mcp/sources`.
  Minted once, never for a rehearsal; renewed, reissued at rename and
  retired at removal like the other platform keys (2.25). A redeploy
  without the field stops handing the key to the app.
- **The door.** Only the site of an instance with `mcp_sources` carries
  `/platform/mcp/sources`, before `/platform/*` and every app route. The
  gateway asks identity for that key and no role; the answer is JSON,
  `{"v": 1, "sources": [...]}`, `Cache-Control: no-store`, written into the
  site by the generator.
- **The list.** Instances of **the same tenant on this node** that declare
  `mcp:`, not a rehearsal, not the gateway itself, sorted by name. Each
  entry: `name`, `app`, `version`, `channel`, `path`, `address` — the
  door as the platform gateway serves it on the source's own port, behind
  the source's routes (procedure T with an agent key) — `door`, the
  block on the gateway's own site that carries a signed-in person (2.32.1),
  and since 0.2.67 `discover`, the block that carries only the catalog
  requests without a person (2.32.5).
- **Stale never.** The site marker carries a digest of the list, so the
  site is rewritten whenever a source comes, goes or changes, by the same
  refresh that keeps the feedback block current (block format 6).
- An instance in maintenance or a rehearsal serves no list.

#### 2.32.1 The door for a person: procedure I (0.2.54, RFC-0073 stage 2)

The same site carries, for **each source in its list**, a door
`/platform/mcp/to/<source>` (with and without a trailing slash), before
`/platform/*` and every app route:

```text
handle /platform/mcp/to/<source> {
    rewrite * <the source's mcp.path>
    forward_auth identity:8000 {
        uri /verify?roles=<roles of the source's route>&groups=<its visibility groups>
                   &tenant=<tenant>&instance=<source>&act=oaap.mcp.sources:<gateway>
        copy_headers <the six identity headers>
    }
    request_header -Authorization
    request_header -X-OAAP-Act-Token
    request_header -X-OAAP-Act-Assertion
    reverse_proxy <the container behind that route>
}
```

(Since 0.2.56 the gateway may present, instead of the act token, the act
assertion it received at a chat's via door — `oaap.core.identity` 2.12; the
door strips it like the token.)

- **Two credentials, both required:** the gateway's sources key as
  `Authorization: Bearer`, and in `X-OAAP-Act-Token` the person's provider
  token, exchanged by the gateway for one addressed to the platform's own
  client of the tenant's realm. What identity checks is
  `oaap.core.identity` 2.12; the answer is the person's six headers with the
  assertion addressed to the source.
- **The route of the source applies to the person:** the roles of the
  route that covers the MCP path (the longest prefix, without `public`) and
  the source's visibility groups, fresh on every call.
- **The source never sees either credential.** Caddy runs `forward_auth`
  before `request_header`, so identity reads both and the app gets neither;
  client-sent identity headers are overwritten by `copy_headers`.
- **Only for sources in the list** — same tenant, this node, a door
  declared, not a rehearsal; RFC-0073 §4.1 check 4 is enforced where the
  door is written. A source that leaves the list takes its door with it.
- **Stale never.** The digest in the site marker covers the list **and**
  what each door asks (roles, groups, target), so a source changing its
  route roles or its visibility rewrites the gateway's site. `request_header
  -X-OAAP-Act-Token` is not an identity strip; the check for stale identity
  lists ignores it.
- **One hop, inside the platform.** The gateway calls its own site; no
  instance opens a connection to another instance's port (RFC-0068).

#### 2.32.5 The discovery door: the catalog without a person (0.2.67, RFC-0073 §16)

Next to each door of 2.32.1 the same site carries
`/platform/mcp/discover/<source>` (with and without a trailing slash), and
each list entry names it as `discover`:

```text
handle /platform/mcp/discover/<source> {
    request_body {
        max_size 8KB
    }
    rewrite * <the source's mcp.path>
    forward_auth identity:8000 {
        uri /verify?roles=<roles of the source's route>&groups=<its visibility groups>
                   &tenant=<tenant>&instance=<source>&discover=oaap.mcp.sources:<gateway>
        header_up X-OAAP-MCP-Request {http.request.body_base64}
        copy_headers <the six identity headers>
    }
    request_header -Authorization
    request_header -X-OAAP-Act-Token
    request_header -X-OAAP-Act-Assertion
    request_header -X-OAAP-MCP-Request
    reverse_proxy <the container behind that route>
}
```

- **One credential:** the gateway's sources key. No person — identity
  refuses an act token or an assertion here (`oaap.core.identity` 2.12.1).
- **The body goes to the check.** A forward auth sees headers only, and the
  method of an MCP call is in the body. `{http.request.body_base64}` reads
  the body and puts it back; identity receives it base64-encoded as
  `X-OAAP-MCP-Request` (a header carries no line break) and the app receives
  the same bytes, never the header (measured on Caddy 2.11.4, 2026-11-18).
  Only the catalog methods pass.
- **The app sees the gateway's machine principal** `instance:<gateway>`,
  with an empty assertion; the source's route roles and visibility groups
  apply to that principal.
- **Exactly where the door of 2.32.1 is**, and stale never by the same
  marker (block format 8). `request_header -X-OAAP-MCP-Request` is not an
  identity strip; the check for stale identity lists ignores it.

#### 2.32.6 Foreign content: `mcp_content` (0.2.77, manifest 0.19, RFC-0116 stage 2)

```yaml
mcp:
  path: /mcp
mcp_content:
  untrusted: true
```

- **Meaning.** The app's MCP door delivers content nobody in the tenant
  wrote -- web pages, mails from outside -- which can address a model. The
  consuming MCP gateway proposes the mark that keeps such a source in views
  whose entries all read (`oaap.ai.mcp-gateway` §3.6a). It is a proposal:
  the gateway's operator decides.
- **Valid** only next to `mcp:` with a door; only the key `untrusted`, a
  boolean. Anything else is refused with a sentence at install.
- **Its own block, not a key under `mcp:`.** Nodes before manifest 0.19
  refuse unknown keys under `mcp:` (one door per app, 2.32) but skip unknown
  top-level blocks (2.2), so an app declaring it still installs there --
  without the proposal.
- **Registry and list.** The record keeps `mcp_untrusted` (re-read on every
  install, like `mcp`); the source list of 2.32 adds
  `"untrusted_content": true` to that source's entry and leaves the field out
  otherwise, so an older gateway sees nothing new.

#### 2.32.7 A store connector: `mcp_store` (0.2.87, manifest 0.23, RFC-0121)

```yaml
mcp:
  path: /oaap/mcp
mcp_store:
  kind: bookstack
```

- **Meaning.** The app's MCP door is a connector of `oaap.work.stores` for
  stores of that kind. The tenant's MCP gateway can then record it as a
  store system, and the portal offers "Für den Chat freigeben" on the
  instance page (`oaap.core.portal` 2.20).
- **Valid** only next to `mcp:` with a door; only the key `kind`, lower
  case, 2 to 24 characters (`^[a-z][a-z0-9-]{1,23}$`). The node checks the
  **form only**: which kinds exist is the MCP gateway's knowledge, so a new
  kind needs no platform update. Anything else is refused with a sentence
  at install.
- **Its own block**, like `mcp_content` (2.32.6): nodes before 0.23 skip it.
- **Registry and list.** The record keeps `mcp_store` (the kind, `''` when
  none; re-read on every install, like `mcp`); the source list of 2.32
  adds `"store_kind": "<kind>"` to that source's entry and leaves the field
  out otherwise. What the gateway was told -- gateway, store name, profiles,
  who and when -- is kept as `chat_store` and survives a redeploy.

#### 2.32.8 The catalog for the gateway: `mcp_catalog` (0.2.103, manifest 0.34, RFC-0073 §16 D15a)

```yaml
mcp:
  path: /mcp
mcp_catalog:
  roles: [user]
```

- **Meaning.** Roles that may **read** the app's MCP catalog at the discovery
  door (RFC-0073 §16) besides the roles of the door's route. Only the tenant
  gateway's machine principal passes that door, and only with catalog
  requests; the door of procedure I keeps the route's roles, so every call
  still runs as the person.
- **Valid** only next to `mcp:` with a door; an object with only `roles`, a
  non-empty list of role names (`^[a-z][a-z0-9_]{1,31}$`), never `public` or
  `server_admin`. Anything else is refused with a sentence at install. A
  public route stays public.
- **Its own block**, like `mcp_store` (2.32.7): nodes before 0.34 skip it.
- **Registry.** The record keeps `mcp_catalog` (the sorted list, `[]` when
  none; re-read on every install, like `mcp`). The roles belong to the door
  description, so a change rewrites the gateway's site (marker, 2.32).

#### 2.32.9 The backup signal: `backup` (0.2.104, manifest 0.35, RFC-0076 §5)

`backup: {covered: <storage name>}` asks for the signal of `oaap.data.backup`
2.10. An object with only `covered`, which must name one of the app's own
storages; anything else is refused with a sentence at install. The registry
keeps `backup_covered` (`''` when none), re-read on every install. Nodes
before 0.35 skip the block; the app then never sees the file and must treat
its data as not covered.

#### 2.32.10 Views for a screen: `display` (0.2.105, manifest 0.36, RFC-0159 §14.3)

```yaml
display:
  path: /anzeige              # only addresses below it can be given to a display
  choose: /tafeln/bildschirm  # where a signed-in person picks the view
```

- Both are required, nothing else is allowed. Paths follow the rules of `apis` (2.51), never `/`. Both MUST lie under a route that asks
  for the role `user`, not a public one and not one with `may_be_public`; `choose` MUST NOT lie below `path`.
- `choose` gets `?c=<code>` and leads the person on to the portal:
  `$OAAP_PORTAL_URL/bildschirm?pfad=<view>&titel=<name>&c=<code>` (`OAAP_PORTAL_URL` is the instance's page, 2.38). The view lies **below** `path`, by whole segments.
- Everything the view loads, scripts included, MUST lie below the view: the gateway lets a display reach nothing else. The page calls
  `/auth/terminal/state` at least once a day and opens `/auth/terminal` on 401 `display_ended`. A page that holds a stream open SHOULD ask
  every 20 s and empty itself on that 401: revoking refuses the next request, it does not end an open stream.
- The app sees `X-OAAP-Terminal: display:<id>` (`oaap.core.identity` 2.19) and SHOULD refuse such a call everywhere but on its view.
- The registry keeps `display` (`{}` when none), re-read on every install. Nodes before 0.36 skip the block and offer no pairing.

#### 2.32.2 Sign-in settings of a gateway (0.2.55, RFC-0073 stage 3)

When a connector has made a gateway's clients (`oaap.core.tenant` 2.9.1),
the instance gets five more platform-owned variables (2.8):

| Variable | Value |
|---|---|
| `OAAP_MCP_IDP_ISSUER` | the issuer of the tenant's space, as the tenant's provider record names it |
| `OAAP_MCP_IDP_AUDIENCE` | the id of the gateway's confidential client |
| `OAAP_MCP_IDP_SECRET` | its secret |
| `OAAP_MCP_IDP_SIGNIN` | the id of the public client persons sign in with |
| `OAAP_MCP_IDP_PLATFORM_AUDIENCE` | the id of the tenant's own client, the target of the exchange |

- Written only by that request (`oaap idp mcp`, or the portal's button),
  never at install; only for an instance with `mcp_sources`, never for a
  rehearsal. Writing them recreates the container like a config save.
- A redeploy keeps them. They are dropped when the manifest no longer
  declares `mcp_sources`, when the sign-in is switched off, and at
  removal — also from a kept `instance.env`.
- The registry record carries `mcp_idp`: connector, space, issuer, the two
  clients, the tenant's client, when and by whom, and `off` once switched
  off. Never the secret. A redeploy keeps it; the portal reads it.
- An app reads them as **defaults**: a value of its own configuration
  that an operator set wins.

#### 2.32.3 A chat at its tenant's gateways: procedure A (0.2.56, manifest 0.12, RFC-0074 stage 1)

An app that acts at its tenant's MCP gateways **as the person speaking to
it** declares:

```yaml
mcp_client:
  use: true
```

- **What the instance gets.** Two platform-owned variables (2.8):
  `OAAP_MCP_CLIENT_KEY`, an API key of `instance:<name>` limited to the
  pseudo-instance `oaap.mcp.client:<name>`, and `OAAP_MCP_CLIENT_URL`,
  `http://<gateway>:<the instance's own port>/platform/mcp/gateways`. Minted
  once, never for a rehearsal; renewed, reissued at rename and retired at
  removal like the other platform keys (2.25); a redeploy without the field
  stops handing the key to the app. The registry record carries
  `mcp_client: true`.
- **The list.** Only the site of an instance with `mcp_client` carries
  `/platform/mcp/gateways`, before `/platform/*` and every app route; the
  gateway asks identity for that key and no role. The answer is written into
  the site: `{"v": 1, "gateways": [...]}`, `Cache-Control: no-store`. Its
  entries are the instances of **the same tenant on this node** that declare
  `mcp_sources` (that is what makes an app a gateway of its tenant), not a
  rehearsal, not the chat itself, sorted by name: `name`, `app`, `version`,
  `channel`, `via` — the door on the chat's own site.
- **The via door**, one per gateway in the list:

```text
handle /platform/mcp/via/<gateway>/* {
    uri replace /platform/mcp/via/<gateway>/ /mcp/ 1
    forward_auth identity:8000 {
        uri /verify?roles=<roles of the gateway's route covering /mcp>&groups=<its visibility groups>
                   &tenant=<tenant>&instance=<gateway>&via=oaap.mcp.client:<chat>
        copy_headers <the six identity headers>
    }
    request_header -Authorization
    request_header -X-OAAP-Act-Assertion
    request_header X-OAAP-MCP-Client <chat>
    reverse_proxy <the container behind that route>
}
```

- **Two credentials, both required:** the chat's client key as
  `Authorization: Bearer`, and in `X-OAAP-Act-Assertion` the assertion the
  platform gave the chat for the person on this request. What identity
  checks is `oaap.core.identity` 2.13; the answer is the person's six headers
  with the assertion addressed to the gateway.
- **The gateway sees neither credential**, only the person's headers and the
  name of the chat, which the door **sets itself** and never takes from the
  request. On the gateway's own public `/mcp` route the platform strips
  client-sent identity headers as always, so the three headers that make a
  request procedure A (`X-OAAP-MCP-Client`, `X-OAAP-User-Id`,
  `X-OAAP-User-Assertion`) can only arrive together through a via door.
- **The path** `/platform/mcp/via/<gateway>/<view>` becomes `/mcp/<view>` at
  the gateway. The gateway is part of the path because a tenant may have
  several (RFC-0074 §3.2 sketched `/platform/mcp/via/<view>/`).
- **Stale never.** The site marker carries a digest of the list and of what
  each door asks (block format 7), so a gateway that comes, goes or changes
  its route rewrites the chat's site. An instance in maintenance or a
  rehearsal serves neither list nor doors. `request_header
  -X-OAAP-Act-Assertion` is not an identity strip; the check for stale
  identity lists ignores it.
- **One hop, inside the platform.** The chat calls its own site; no instance
  opens a connection to another instance's port (RFC-0068).

#### 2.32.4 A second origin for the views of MCP Apps (0.2.57, manifest 0.13, RFC-0075 D6)

```yaml
ui_sandbox:
  path: /ui-sandbox
```

A host that shows the views of MCP Apps (extension `io.modelcontextprotocol/ui`)
must render them through a sandbox proxy on **another origin** than its own.
An app declaring `ui_sandbox` gets one:

- **The name.** For every automatic address `<instance>.<rest>` (spec 2.4) the
  gateway also serves `<instance>--ui.<rest>`. The suffix `--ui` is reserved:
  no instance may be installed under or renamed to a name ending in it. A
  name another instance already holds as an automatic address is left out
  (fail closed). A rehearsal gets none. Own names and aliases get no
  sandbox twin.
- **What it serves.** Exactly the declared path (and below it); everything
  else answers `404`. No login: there is no `forward_auth`, and nothing that
  could carry a session reaches the app or the browser — client-sent identity
  headers, `Cookie` and `Authorization` are removed before the app,
  `Set-Cookie` after it. The response carries
  `Content-Security-Policy: frame-ancestors <the instance's own origins>`
  (the names of `OAAP_INSTANCE_NAMES`).
- **What the app learns.** `OAAP_UI_SANDBOX_ORIGINS`: the sandbox origin(s),
  comma-separated, always `https`, maintained with `OAAP_INSTANCE_NAMES`
  (2.8.1); absent when the app declares no sandbox.
- **What it does not do.** The platform does not render, read or check the
  views; enforcing their CSP is the sandbox page's duty (RFC-0075 §2.2).

### 2.33 A tunnel app says how its tunnel and its targets are (0.2.63, manifest 0.14, RFC-0087 §8.1)

An app that holds a tunnel (2.23) MAY declare **one** door:

```yaml
link_state:
  path: /oaap/links
```

- `path` follows the rule of `mcp:` (2.32): a local path (no scheme, no
  `//`, no `..`, no query, not `/`) under one of the app's own `routes`.
  Anything else is refused where the manifest is validated. Only `path`
  is known.
- **Recorded, not interpreted.** The registry record carries it as
  `link_state` (not `links`, which is the partner list of 2.11). The
  internal health endpoint (gateway port 8099, platform network only,
  2.11) gains `/l/<name>` → that path beside `/h/<name>`, for instances
  that declare it and no other.
- **The answer** is JSON: `{"v": 1, "tunnel": {"state": "ok"|"down"},
  "targets": {"<name>": {"state": "ok"|"down"}}}`, names being the app's
  own target names (those a `through` destination names). The node reads
  exactly these fields with exactly these two words; anything else,
  addresses included, is ignored and never leaves the node.
- **Who asks, and when.** The node, when it builds its fleet status
  document (`oaap.fleet.status` 0.11, 2 s per instance, like the health
  probe). An instance in standby or maintenance is not asked; its
  targets count as `paused`. No answer or a bad one counts as `unknown`.
- The app decides how it knows: vpn-client 0.2.0 opens a TCP connection to
  each target every 30 s while its tunnel stands.
- A node before 0.2.63 ignores the field (a newer manifest minor is read,
  RFC-0012 §8.2); the app works as before.

### 2.34 An app names its assets and how they hang together (0.2.64, manifest 0.15, RFC-0087 §8.2)

An app MAY declare **one** door where it names its assets:

```yaml
assets:
  path: /oaap/assets
```

- `path` follows the rule of 2.33. Only `path` is known. The registry
  record carries it as `assets`; the internal health endpoint gains
  `/a/<name>` → that path, for instances that declare it and no other.
- **The answer** is JSON:
  `{"v": 1, "assets": [{"kind", "name", "state", "uses", "destination"}]}`.
  - `kind`: `model` or `source`. The list grows by this specification,
    never by an app; an asset of another kind is ignored.
  - `name`: the app's own name for it (letters, digits, `.`, `_`, `-`,
    at most 81 characters, starting with a letter or digit).
  - `state` (optional): `ok`, `down` or `idle` (no recent attempt).
  - `uses` (a `model` only): names of `source` assets of the same answer; at
    most 20 per model and 400 in the whole answer are kept (0.2.118).
  - `destination` (a `source` only): the name of a destination as the app
    receives it (`OAAP_DESTINATION_<NAME>_URL`, oaap.net.destinations),
    compared case-insensitively with `_` read as `-`. It counts only when
    a destination of that name is bound to this instance.
  - At most 200 assets are read. The node reads exactly these fields;
    anything else -- addresses, upstream model ids, keys, persons -- is
    ignored and never leaves the node.
- **Who asks, and when.** The node, when it builds its fleet status
  document (`oaap.fleet.status` 0.12, 2 s per instance, like 2.33). An
  instance in standby or maintenance is not asked (`paused`); no answer
  or a bad one counts as `unknown`. Neither replaces what the hub knew.
- The app decides how it knows: ai-gateway 0.7.0 names its model names
  and sources, checks a source behind a platform destination every 60 s
  with its connection test, and judges a source at an outside provider
  only by real requests of the last 15 minutes.
- **One door, more readers.** The fleet is the first reader and takes
  what `oaap.fleet.status` rule 5 allows. A later reader (the tenant's
  own twin, capability idea I-53) may take more of the same answer --
  fields added by a later version of this section, never by an app.
- A node before 0.2.64 ignores the field (RFC-0012 §8.2).

### 2.36 An app brings its documentation; help reads its tenant's (0.2.69, manifest 0.17, RFC-0094 stage 1)

```yaml
oaap_manifest: "0.17"
docs:                              # a list; one mapping counts as a list of one
  - product: bdt                   # default app.id; unique per tenant
    title: "BDT – Business Daily Tools"
    path: app/help/                # a folder in the package
    entry: index.md                # in that folder
    icon: icon.svg                 # in that folder (read from stage 2)
    color: "#0a6ed1"
    lang: de
    audience: [user, keyuser, admin]   # default [admin]
    readers: [end-user]            # end-user | power-user | admin | developer | consultant | operator
    kinds: {faq.md: faq, kacheln/: function, quickstart/: tutorial}
    media: [png, svg]              # besides .md; html only when named
    context: {}                    # reserved
docs_sources:                      # the consumer side (help)
  read: true
```

- **Validation** refuses unknown fields, paths that leave the package, an
  unknown document type (the fixed list of RFC-0094 §4.1), an unknown
  reader, an unknown media type, more than eight products, a product id
  twice. Defaults never widen: `audience` `[admin]`, no `html`.
- **What the node does.** At every install, update and promotion (all
  through the same install path) of an instance whose manifest declares
  `docs:`, it copies — from the unpacked package of exactly that install,
  nothing else of the package — each declared folder, only `.md` and the
  declared media types, no link followed, no path leaving the folder, at
  most 5,000 files and 50 MB per product (an `html` file at most 20 MB),
  into `tenants/<tenant-id>/docs/<instance-id>/<version>/<product>/`, with
  `docs.json` beside it (instance key and name, app, version, channel,
  the products with file counts, dropped products with the reason). A
  product that breaks a limit is dropped and named in the install output;
  **the install never fails because of documentation**. The previous
  version's folder is replaced; a rehearsal publishes nothing.
- **`tenants/<tenant-id>/docs/index.json`** lists every current set with
  the instance's current key, name, channel and visibility (RFC-0007);
  rewritten at every publish, removal and rename. Files `0644`, folders
  `0755`, owned by the node.
- **Removal** removes the instance's folder and rewrites the index.
- **The mount.** An instance whose manifest declares `docs_sources:
  {read: true}` gets `tenants/<its tenant>/docs` **read-only** at
  `/oaap/docs` in its primary service. Never another tenant's, never in a
  rehearsal. The directory is the boundary: no listener, no key, no route.
- The tenant's log carries `instance.docs` (version, products with file
  counts, dropped products).
- A node before 0.2.69 ignores both sections (RFC-0012 §8.2): the app
  installs, its documentation stays inside its package.

### 2.35 An app signs in itself through its tenant's realm (0.2.68, manifest 0.16, RFC-0091 stage 3)

An app that must authenticate non-browser clients itself (Git over
HTTPS) and therefore serves a reasoned `public` route MAY ask for its
own client in its tenant's identity space:

```yaml
oaap_manifest: "0.16"
identity:
  oidc_client:
    redirect_paths: [/user/oauth2/oaap/callback]
    groups_claim: true        # the client carries the `groups` claim
```

- **`redirect_paths`**: one to four local paths, each `/`-rooted, no
  `//`, no `..`, no query, not under `/auth/` or `/platform/` (2.4).
  **`groups_claim`**: `true` or `false` (default `false`). No other key
  is known; an unknown one is refused, like `mcp_client`.
- **The declaration grants nothing.** The client is made by a connector
  on an operator's request (`oaap idp app <connector> --instance
  <name>`, `oaap.core.tenant` 2.9.2), never at install; install names
  that command when the tenant's provider was made by a connector, and
  otherwise says that the app keeps its own accounts.
- Once made, the instance gets three platform-owned variables (2.8):

| Variable | Value |
|---|---|
| `OAAP_OIDC_ISSUER` | the issuer of the tenant's space |
| `OAAP_OIDC_CLIENT_ID` | `oaap-app-<instance>` |
| `OAAP_OIDC_CLIENT_SECRET` | its secret |

- Written only by that request; writing them recreates the container
  like a config save. A redeploy keeps them. They are dropped when the
  manifest no longer declares the client (the client is then disabled),
  when the operator switches it off, and at removal — also from a kept
  `instance.env`. A rehearsal never gets them.
- The registry record `oidc_idp` carries connector, space, issuer,
  client id, redirect URIs, when and by whom, and `off` once disabled.
  Never the secret. A redeploy keeps it.
- **Without the three variables the app MUST work with its own
  accounts** — a node without a managed realm, or one before 0.2.68,
  which ignores the section (RFC-0012 §8.2).
- The groups claim carries full realm group paths (`/forgejo-admins`).
  What the app makes of them is its own business and never a platform
  role (`oaap.core.tenant` 2.9.2).

### 2.37 Which identity headers an app may believe (0.2.70, RFC-0095 D2)

Every instance.env carries **`OAAP_IDENTITY_HEADERS`**: the identity
headers of this platform, comma-separated -- the ones `/verify` sets on
an authenticated route and the gateway strips on every other
(`oaap.core.identity` 2.14). Written at installation and by the update
for every existing instance; a running container learns it at its next
recreate, as with `OAAP_CARE_URL`.

- An app MUST NOT believe an identity header that is not named there.
  The reason is concrete: a platform before 0.1.307 neither set nor
  stripped `X-OAAP-User-Idp`, so a client could send it to an app
  route; the list tells the app which platform it runs on.
- A header named there is present on every authenticated request,
  empty where there is no value.
- `OAAP_INSTANCE_NAMES` (RFC-0043) remains the way an app learns its
  own public address -- help 0.5.0 links its reading pages with it, the
  MCP gateway 0.17.0 its `/me`.

### 2.38 The instance's page in the portal (0.2.71, L5)

Every instance.env carries **`OAAP_PORTAL_URL`**: the instance's page in
the portal, `https://<label>.<node>/instances/<name>` (the tenant's
place, `oaap.core.tenant`) or `https://<node>/instances/<name>` in the
default tenant. Empty without an external name or for a tenant the node
does not have. Written at installation and by the update for every
existing instance; a running container learns it at its next recreate,
as with `OAAP_CARE_URL`.

- An address, never a permission: the page asks for sign-in and the
  portal's own roles as always.
- An app uses it where it tells its administration to act in the
  portal (the MCP gateway's sign-in tab: card MCP, „Anmeldung
  einrichten“). Without it, the app names the way in words.

### 2.39 The setup door and the model way without a key (0.2.72, manifest 0.18, RFC-0104 stage 2)

```yaml
setup:
  path: /oaap/setup      # a local path under one of the app's routes, not /
ai_client:
  use: true              # a chat: reach the tenant's model gateways
ai_gateway:
  serve: true            # a model gateway: be one of them
```

- **`setup`.** The instance gets `OAAP_SETUP_KEY`, random, made once at
  install, kept in its environment, never shown, dropped when the
  manifest drops `setup`, not carried over to a reinstalled instance.
  The gateway's internal listener (2.11, `:8099`, platform network only)
  carries `handle /s/<name>` → the declared path, query kept. A tenant
  build calls it from inside the identity container with key and body
  on standard input: `Authorization: Bearer <OAAP_SETUP_KEY>`,
  `X-OAAP-Setup-Actor: <who>`, and (0.2.78, RFC-0117 stage 2) in a recipe
  run `X-OAAP-Setup-Recipe: <id>@<major>` -- a header, not a field of an item,
  because an app skips an unknown header and would refuse an unknown field.
  The calls and answers are RFC-0104 §3.1;
  the build steps are `app.setup` and the read `setup.ready` (RFC-0055
  §2). An app ignores identity headers on its setup path and refuses
  every call without the key.
- **List read (0.2.74, RFC-0109 §4).** `GET ?kind=<kind>` **without**
  `id` lists what the app has of that kind: `{"v": 1, "kind", "items":
  [{"id", "title", "light"?, "light_min"?}]}` -- ids, a short title and a
  light where the app knows one; **never** a credential, a key, a digest
  or an address. `GET` without `kind` stays the list of kinds; an
  unknown kind is `400`. A recipe's `setup_item` parameter is chosen from
  it (`oaap.core.tenant` 2.13); an app without the read answers `400`
  and the recipe takes the typed value.
- **`ai_client` / `ai_gateway`.** The same machinery as 2.32.3, a second
  kind: `OAAP_AI_CLIENT_KEY` (scope `oaap.ai.client:<name>`, minted,
  renewed, reissued and retired like `OAAP_MCP_CLIENT_KEY`) and
  `OAAP_AI_CLIENT_URL` (`…/platform/ai/gateways` on the chat's own
  site); the list names the instances of the same tenant on this node
  with `ai_gateway`, not a rehearsal; the door `/platform/ai/via/<gw>/*`
  is rewritten to `/v1/` at the gateway, asks identity with
  `via=oaap.ai.client:<chat>` (`oaap.core.identity`: the same check as
  procedure A, audit word `ai.via`), strips `Authorization` and
  `X-OAAP-Act-Assertion` and sets `X-OAAP-AI-Client: <chat>` itself. The
  site marker carries `ai:<digest>`, so a model gateway that comes or
  goes rewrites the chat's site.
- **What the model gateway believes:** only `X-OAAP-AI-Client`,
  `X-OAAP-User-Id` and `X-OAAP-User-Assertion` together, because the
  platform strips the two identity headers on its public `/v1`
  (`oaap.ai.gateway`: client grants).

### 2.40 Closed or open (0.2.76, RFC-0116 stage 1)

Every instance.env carries **`OAAP_EGRESS`**: `closed` when the instance
is closed by its tenant's egress rule (RFC-0068 — a rehearsal is always
closed in a closed tenant, an instance with an exception is open),
otherwise `open`. Written at installation and wherever a container is
(re)created: a restart, a configuration save, the move of `oaap tenant
egress --close|--open`. Only into an instance.env that exists, and only
when it says something else.

- A fact, not a door: the network closes, not the variable. An app uses it
  to stop offering what cannot work there and to say why (`recherche`
  leaves `web_fetch` out of its catalog).
- Absent (an instance not recreated since the platform update): the app
  treats it as unknown and says, when a call fails, that a closed tenant
  might be the reason.

### 2.41 An app brings assistant templates (0.2.79, manifest 0.20, RFC-0119 stage 1)

```yaml
oaap_manifest: "0.20"
mcp:
  path: /mcp
assistant_templates:               # its own block: nodes before 0.20 skip it
  path: assistants/                # a folder in the package, one JSON file per template
```

- **Validation** refuses another field, a path that leaves the package, and the
  block in a manifest without an MCP door (`mcp.path`).
- **What the node does.** At every install, update and promotion (the same
  install path as 2.36) it reads `*.json` directly in that folder of exactly
  that install's unpacked package -- no link followed, at most 20 templates of
  64 KB each -- checks each as a recipe (`oaap.core.tenant` 2.13) and by the
  rules for an app's template (`oaap.core.tenant` 2.13, *Templates an app
  brings*), and copies the valid ones to
  `tenants/<tenant-id>/assistant-templates/<instance-id>/` with
  `templates.json` (instance key and name, app, version, the templates with
  their versions, the dropped files with the reason). A template that fails is
  dropped and named in the install output; **the install never fails because of
  a template**. The previous version's folder is replaced; removal deletes it;
  a rehearsal copies nothing. Audit `instance.assistant_templates`.

### 2.42 An app publishes and receives events (0.2.83, manifest 0.21, RFC-0127 stage 1.2)

```yaml
oaap_manifest: "0.21"
events:                            # its own block: nodes before 0.21 skip it
  publishes:
    - {type: app.<id>.<entity>.<what>.v1, title: "…", schema: events/x.json}
  subscribes:
    - {type: app.<other>.<entity>.<what>.v1, why: "…"}
```

The block, the door, the store, grants and the feed are `oaap.events.bus`
(0.1, §2.2–§2.8). What this spec adds is the instance's side:

- **Validation** in two steps: the shape in `validate_manifest` (every schema
  stands in as an empty object), then at install every schema file of exactly
  that install's unpacked package (no path out of it, at most 32 KB, the
  schema subset of `oaap.events.bus` §2.3). A fault refuses the install.
- **The record** keeps the checked block (`events`, the schemas inline); every
  registry save writes `events-catalog.json` (0644, no secret) from it -- so
  install, update, promotion, rename and removal reach the twin service
  without a step of their own. A rehearsal is never in the catalogue.
- **The key** `OAAP_EVENTS_KEY` (principal `instance:<name>`, scope
  `oaap.events:<name>`) and `OAAP_EVENTS_URL`
  (`http://<gateway>:<port>/platform/events`) -- minted once, never for a
  rehearsal or an artefact, taken out of the environment when an update drops
  the block; an instance key like the others (RFC-0062: removed, reissued on
  rename, renewed). Both are reserved names.
- **The door** on the instance's site (the gateway block's format 10):
  `/platform/events` and `/platform/events/*`, in a `route` so that
  `forward_auth` asks identity for exactly that scope before the path is
  rewritten to the twin service's `/bus/v1/…`; the source headers name the
  instance. Not served in maintenance or for a rehearsal. Since 0.2.84 only
  the exact paths `/platform/events`, `/platform/events/` and
  `/platform/events/feed`.
- **The case door records** (0.2.84, `oaap.events.bus` 0.2 §2.9): after
  identity accepted the instance's case key, a second `forward_auth` to the
  twin service (`/bus/v1/relate?from=<instance>&to=<inbox>`, copying nothing
  back) records the pair. Only where the site has an inbox.
- **The push** (0.2.85, `oaap.events.bus` 0.3 §2.10): `events.endpoint`
  brings `OAAP_EVENTS_SECRET` (minted once, reserved, dropped with the
  endpoint) and a route `/e/<instance>` on the internal listener (:8099,
  platform network only) to that path, identity headers removed; never for a
  rehearsal.

### 2.43 An app invites people (0.2.86, manifest 0.22, RFC-0126 stage 1)

```yaml
oaap_manifest: "0.22"
people:
  invite: true          # a literal true; its own block -- nodes before 0.22 skip it
```

- **The key** `OAAP_PEOPLE_KEY` (principal `instance:<name>`, scope
  `oaap.people.invite:<name>`) and `OAAP_PEOPLE_URL`
  (`http://<gateway>:<port>/platform/people`): minted once, never for a
  rehearsal or an artefact, taken out when an update drops the block; an
  instance key (RFC-0062). Both are reserved names. Minting it does not let
  the app invite anybody: the tenant's switch (`oaap.core.tenant`, people
  invited by apps) decides that, and is off by default.
- **The door** on the instance's site (gateway block format 12):
  `/platform/people` and `/platform/people/*`, in a `route`, `forward_auth`
  for exactly that scope, rewritten to identity's `/people/v1/…` with the
  source headers. The calls are `oaap.core.identity`'s (people invited by an
  app). Not served in maintenance or for a rehearsal.

### 2.44 An app asks for short links, an app offers them (0.2.91, manifest 0.24, RFC-0144 stage 1)

```yaml
oaap_manifest: "0.24"
shortlinks:
  create: true          # the need: a literal true, like people.invite
provides: [shortlinks]  # the offer: names this platform knows; others are ignored
```

- **The key** `OAAP_SHORTLINKS_KEY` (principal `instance:<name>`, scope
  `oaap.shortlinks:<name>`) and `OAAP_SHORTLINKS_URL`
  (`http://<gateway>:<port>/platform/shortlinks`): minted once, never for a
  rehearsal or an artefact, taken out when an update drops the block; an
  instance key (RFC-0062). Both are reserved names.
- **The door** on the instance's site: `/platform/shortlinks` and
  `/platform/shortlinks/*`, in a `route`, `forward_auth` for exactly that
  scope (no roles). Then the gateway proxies to the tenant's short-link
  service (`oaap.core.tenant`, the tenant's short-link service) at
  `/api/v1/…` of the contract `oaap.work.shortlinks`, **as the machine
  principal `platform:shortlinks`** (user, id `platform:shortlinks`, role
  `user`; the app's other identity headers removed) and with the source
  headers naming the instance. The provider takes the source instance as
  the **owner** of every link made there and shows the instance only its
  own links. Since 0.2.123 the door also names the instance's id
  (`X-OAAP-Source-Id`, removed from every client's request), and the
  platform tells the service which id each name of the tenant has today
  (`PUT owners`, contract 0.4). The id decides: an instance that takes a
  removed one's name MUST NOT see or change its links, and a renamed
  instance keeps its own. The platform holds no key at the provider. A tenant without a
  service, or one whose service no longer qualifies: the same check, then
  404. Not served in maintenance or for a rehearsal (its links would be real
  links made from a copy). The site's marker carries `sl:<target>`, so a new
  service rewrites the sites that carry a door.
- **The offer** `provides` is kept in the registry (`provides`, the need as
  `shortlinks_create`). It does not make an instance the service: the
  tenant names one (`oaap tenant shortlinks`).
- **What the service answers is an app's answer.** The platform gives each
  call one time in all, however slowly it arrives, and reads to a bound.
  A count is a whole number from 0 to 10^12, anything else counts 0; at most
  2,000 campaigns, 16 levels. Each tenant is worked through on its own: an
  answer the platform cannot use MUST NOT keep another tenant's view,
  picture or weekly report from being written.

### 2.45 Where a person enters (0.2.92, manifest 0.25)

An app whose root is public and shows nothing to the people who run it
(the Wegweiser: `/` is the redirect for the world) says where a person
enters from the portal:

```yaml
oaap_manifest: "0.25"
open:
  - path: /admin
    roles: [admin]
  - path: /manage        # no roles: everyone
```

- A list of 1 to 8 entries `{path, roles?}`; `path` is an app path
  (`/...`, no host, no `..`), `roles` a list of `admin`, `keyuser`,
  `user`. The node refuses anything else at install.
- The registry keeps the entries (`open`). The portal's launchpad tile
  and its instance list open the first entry whose roles meet the
  caller's (an entry without roles is for everyone); when none does, the
  route rule of the tile decides as before (`oaap.core.portal`).
- Display only: the gateway judges every request by the routes.

### 2.46 The Docker socket for one container (0.2.93, manifest 0.26, RFC-0122 §8)

A service MAY declare that it holds the node's Docker socket:

```yaml
must_understand: [docker_socket]
services:
  portainer:
    build: portainer
    port: 9000
    docker_socket: true
```

- **What it grants.** `-v /var/run/docker.sock:/var/run/docker.sock` for
  **that service's container**. Whoever controls that container controls
  every container on the node and is root on it. This is the one grant of
  this kind; it exists for the operator's tool for guest stacks
  (`oaap.apps.stacks`, the package `portainer`).
- **Only with the node profile `stacks`** (RFC-0122 §10.1). Without it an
  install is refused **even when confirmed**, and a recorded grant is not
  applied when a container is (re)created. The profile cannot be removed
  while an instance holds the socket.
- **Asked for once, at the command line.** An install that would grant
  the socket to a service which does not hold it yet stops before anything
  is built, unless the caller passed `--confirm-docker-socket`. No other
  door confirms it -- not the store, not the portal, not a deploy hook. A
  redeploy of an instance that already holds it does not ask again.
- **The door is the `server_admin`'s.** Every route of an app with a
  socket-holding service is rewritten to `roles: [server_admin]` where the
  manifest is validated -- whatever the manifest says, `public` included.
  A manifest cannot name `server_admin` itself (2.5); it names `admin`, and
  the node rewrites. Because the rewrite sits in validation, the envelope
  comparison of a redeploy, the site, the record and the tile read the
  same routes. Platform doors that every instance carries
  (`/platform/context.json`, the case door with an instance key) stay as
  they are; they never reach the app.
- **Never in a rehearsal.** A rehearsal is not asked and gets nothing.
- **Applied like `tun`** (2.23): recorded in the service's registry
  record, applied by the one function that creates containers; only the
  literal `true` grants.
- **`must_understand: [docker_socket]`.** A node before manifest 0.26
  would install such a package without the socket and with the manifest's
  routes; naming the feature makes it refuse instead (RFC-0012 §8.2).
- **Values.** `true` or `false`; anything else is refused at validation.

### 2.47 Rights per instance (0.2.95, manifest 0.28, RFC-0146 §12)

A general integration package -- one package, many instances, each for
another purpose (RFC-0146 D1: Node-RED) -- cannot name in its manifest the
twin types and events every instance needs. Such a package MAY declare
that the tenant grants them per instance:

```yaml
instance_rights:
  twin: true      # types to read and to write, per instance
  events: true    # event types to publish and to receive, per instance
```

- **A declaration grants nothing.** Without a grant the instance reads,
  writes, publishes and receives nothing more than its manifest says.
- **Who grants.** The tenant's administrator for an instance of their
  tenant (the portal's card „Rechte je Instanz“, `oaap.core.portal`
  2.31, through the spool), the node's operator at the
  command line (`oaap app rights <instance> grant|revoke <kind> <what>`,
  `oaap app rights <instance>` shows). Each grant and revocation is one
  line in the tenant's audit log (`instance.rights`).
- **Kinds.**
  - `read <type-key>` / `write <type-key>` (with `twin`): a registered
    type of the platform, activated for the tenant on grant. A read is a
    `consumes` binding; a write is a `contributes` binding as owner -- the
    instance creates objects of the type and writes their groups, the
    integration client's write (`oaap.data.twin` §2.17). The bindings carry
    `declared_as: "(instance right)"`; an install never removes them and
    never writes them from the manifest.
  - Since 0.2.96 (D11, RFC-0146 §12.4) a write MAY name a **group type**
    (`--group`, the portal's field *Gruppe*): a registered group type that
    attaches to the object type (`on`), refused otherwise. A new object
    needs its owner's core group, and an app's group types are active only
    for their app; the grant puts the group on the write binding
    (`group_key`) and the twin accepts exactly that group type from this
    instance (`oaap.data.twin` 0.26 §2.34). A group stays its creator's: the
    instance writes the groups it created, never another app's group on
    another app's object. One group per written type; granting another
    replaces it, `revoke write <type> --group <g>` takes only the group,
    `revoke write <type>` the type and its group.
  - Since 0.2.97 (D12): such an instance writes in the twin under its own
    origin `app:<app-id>:<instance>` (`oaap.data.twin` 0.27 §2.35), so two
    instances of the package never share keys, groups or objects.
  - `publish <event-type>` (with `events`): a type under the instance's
    own namespace `app.<app-id>.<instance>.` (dashes dropped, as in
    `oaap.events.bus` §2.1), with a title and the audience `tenant`
    (default) or `addressed`; its schema is any object. Two instances of
    one package never share a type.
  - `subscribe <event-type>` (with `events`): a type it wants, with a
    reason. A type of another app still needs that tenant's grant
    (`oaap events grant`), exactly as for a type in a manifest; the
    instance reads it from its feed (`OAAP_EVENTS_URL/feed`). A push needs
    `events.endpoint` in the manifest.
- **Applied.** The registry keeps the grants in `granted` beside the
  instance's record, kept across every install like `throttle`. The record's
  `events` is the manifest's declaration with the granted types added, so
  the catalogue, the door and the key read one place. The first twin grant
  mints `OAAP_PLATFORM_KEY` and `OAAP_TWIN_URL`, the first events grant
  `OAAP_EVENTS_KEY` and `OAAP_EVENTS_URL`; the container is recreated when
  its environment changed. A revocation removes the binding or the type at
  once; the keys stay, and open nothing that is not granted.
- **A manifest that drops a kind** keeps its grants in the record but
  applies none of them; `oaap app rights` names them as not applied.
- **Never in a rehearsal.** A rehearsal gets no grant and applies none.
- **Values.** `twin`, `events` and, since 0.2.106, `mqtt` (2.54) take `true` or
  `false`; any other key or value is refused at validation. A node before 0.28 ignores the block, and
  the instance gets no rights beyond its manifest.

### 2.48 The channel an instance runs on (0.2.98, RFC-0146 §13)

Every instance.env carries **`OAAP_INSTANCE_CHANNEL`**: `production` or
`test` as the instance's record says, `rehearsal` for a rehearsal. Written
at installation, update and promotion (`_install_from_dir`), platform-owned
(an operator cannot set it).

- A fact, not a permission: the platform's doors judge by the record, never
  by this variable. An app uses it to behave as its channel asks -- Node-RED
  lets nobody edit a production instance once it received a release from
  its test instance (RFC-0146 D15).
- Absent (an instance not reinstalled since the platform update): the app
  treats the instance as not production.

### 2.49 Flows in Git at a promotion (0.2.98, RFC-0146 §13)

A test instance whose record carries `flows` (`oaap app flows connect`: a
repository in a Forgejo instance of the same tenant, reached over SSH through
an app link only) promotes its flows with its package:

- **Exactly the commit it runs.** Asked at its setup door (`kind=git`) before
  anything installs: the running flows must equal the committed flow file and
  the commit must be pushed. Otherwise the promotion refuses with the reason.
- **After the package**, the production instance is linked with the Forgejo
  instance, its public key is registered as the reading deploy key, it gets the
  address and then the commit (`kind=release`). A failure here leaves the
  package installed and names `oaap app flows release <instance> <commit>`.
- **The same package version promotes the flows only**: nothing installs, no
  envelope is weighed, the production instance gets the commit.
- **The record keeps `flows`** (repository, commit, previous commit) across
  installs; `oaap app flows release <instance> --previous` goes back.
- Only public keys pass the setup doors; credentials of the flows never travel.

### 2.50 A route opened per instance, outward targets (0.2.99, RFC-0146 §14)

**Opened routes.** A manifest 0.29 route MAY carry `may_be_public: true`. It
is refused on `/`, on a route whose roles hold `public`, and is without effect
in an app holding the Docker socket (2.46). A node before 0.29 ignores the key,
so the route stays behind the login.

- **Who:** the tenant admin of the instance (portal, with a tick as the
  second confirmation) or the operator (`oaap app public <instance> open
  <path> --confirm-public`; `close <path>`; without action it lists).
- **Record:** `public_optional` (the paths the manifest allows, re-read at
  every install) and `public_opened` (`{path: {since, by}}`, the decision,
  kept across installs while the package still allows the path; a path it no
  longer allows is closed and said). The stored `routes` stay the manifest's.
- **Effect:** the one body every entry point shares serves an opened path
  with no `forward_auth`, like a declared public route, and brakes it like
  one. Never in a rehearsal (2.15.2), never while the instance is maintained
  or asks for a login on every route (RFC-0092); those win.
- **Log:** `instance.public-route` in the tenant log, also for a refusal.
- Every place that reports public routes (the situation of a tenant, the
  throttle) counts an opened path as public.

**Outward targets.** An app MAY answer `GET ?kind=targets&id=flows` at its
setup door with `{"v":1,"kind":"targets","items":[{"scheme","host","port",
"types","nodes"}],"runtime":[{"type","nodes"}]}`: the hosts its running
configuration speaks to, without path, query or user; a target set at runtime
only by its type. Deliberately a read of one item, not a list read (2.39, a
list never names an address). The node keeps scheme, host, port, types and
counts only, drops anything else, records `targets: {at, items, runtime}` and
keeps it across installs. Read by `oaap app targets <instance>`, the portal's
"Neu lesen" (tenant admin) and after every flows release (2.49).

### 2.51 An app's own API as an offering (0.2.100, manifest 0.30, RFC-0147 §11)

A manifest MAY declare `apis`, a list of at most four entries:

```yaml
apis:
  - name: docs                 # [a-z][a-z0-9-]{1,30}, unique, not "mcp"
    title: Hilfe lesen         # 1-60 characters, as the portal shows it
    path: /api/v1              # a prefix, never "/", no trailing "/"
    openapi: api/openapi.json  # optional: a .json file in the package, OpenAPI 3.x
    writes: false              # optional
```

- `path` MUST lie under one of the app's routes with sign-in -- the longest
  matching route decides, as at the gateway -- and MUST NOT lie under a
  `public` route or one marked `may_be_public`: a route without sign-in has no
  subscription. Two prefixes of one app MUST NOT overlap. The node refuses the
  package otherwise.
- The node copies each named `openapi` file at install, before the instance's
  record is complete, into `apps/app-apis/<instance id>/<name>.json` (read by
  the portal). It follows no link, takes no path outside the package, and
  refuses a file over 512 KiB, without JSON, without `openapi: 3.x` or without
  `paths` -- it says so and the install goes on without that description. A
  rehearsal publishes nothing; removing the instance removes the files.
- The instance record carries `apis` as declared. The prefixes are what a
  subscription key of an app client may reach (`oaap.core.identity` 2.18);
  the app's `mcp` door is a second face the subscription may choose.
- The top-level key `openapi` stays reserved (RFC-0073 D1, I-39).

The app needs nothing else: the platform passes the app client as a machine
principal with the role `user`, through the same identity headers as a person.

### 2.52 Calls without a person (0.2.101, manifest 0.31, RFC-0146 §15)

A service MAY declare `calls: /<path>`: the one path under which other apps
of the same tenant call it **without a person**, through a destination
`app:<instance>` (`oaap.net.destinations` 2.13). A path of letters, digits
and `. _ ~ -` segments; never `/`, never `..`; anything else is a manifest
error. The node records it on the service (`calls`) at install, and the
destination listener asks the record at every write -- a hand-edited value
outside the shape opens nothing. A node before 0.31 ignores the key, and the
service takes no such calls. The app MUST NOT put anything below that path
that needs a person: no identity header arrives there, and the source
headers name the calling instance.

### 2.53 The tenant's front (0.2.102, manifest 0.33, RFC-0115 §18)

```yaml
front:
  when: {WEBBAU_MODE: [single, outlet]}   # optional: only where the configuration matches
  session: false                          # optional: default false
```

- **Meaning.** The app may be its tenant's front: the operator (stage 2: the tenant admin too) sets
  `oaap tenant front <label> <instance>`, and the tenant's address (`<label>.<node>`, its former labels,
  the apex of an active own domain) shows the instance's site, served, not redirected. The tenant's
  place (portal, login) answers at `<portal name>.<address>`, `portal` by default.
- **Valid:** `true`, `false`, or an object with only `session` (boolean) and `when` (configuration key
  -> value or list of values, as `apis[].when`). The record keeps `front: {session}` or `{}`.
- **The session.** Without `session: true` the gateway removes `Cookie` on the way to the app on the
  front's names; `/auth/*` and the identity check of a gated route still see it.
- **Never** in the default tenant, never a rehearsal; a front that stops qualifying (removed, moved,
  reinstalled without `front`) leaves the address to the place again.
- **Older nodes** ignore the key (manifest minor tolerance); nothing changes there.

### 2.54 MQTT for app instances (0.2.106, manifest 0.37, RFC-0162)

```yaml
mqtt: true               # every instance gets a topic tree of its own
instance_rights:
  mqtt: true             # an instance may be let into other trees
```

- **The own tree** is `oaap-app/<tenant-id>/<instance>/…`. The instance reads and writes everything below it. It gets it at
  install, without a question; the output of the install and the instance page name it.
- **Grants into another tree** (2.47): `mqtt-read <instance>[/part]` and `mqtt-write <instance>[/part]`. Part is one or more
  topic levels; `+` stands for one whole level, `#` is never written: a grant always covers the part and everything below
  it. The other instance MUST exist, belong to the same tenant, have a tree of its own and be no rehearsal.
- **The environment** of an instance that has a tree or a grant:

  | Variable | Value |
  |---|---|
  | `OAAP_MQTT_HOST`, `OAAP_MQTT_PORT` | `oaap-mqtt`, `1883` -- inside the instance's network only, unencrypted |
  | `OAAP_MQTT_USER`, `OAAP_MQTT_PASSWORD` | the instance's key (`oaap.events.broker` 0.8 §2.4) |
  | `OAAP_MQTT_TREE` | `oaap-app/<tenant-id>/<instance>`; empty without a tree of its own |
  | `OAAP_MQTT_GRANTS` | a JSON list of `{"filter", "access"}` (`read` or `write`); `[]` without grants |

  The platform writes them; a manifest or a person cannot set them.
- **A changed grant recreates the container**, because an MQTT client does not repeat a refused subscription. The broker
  remembers an answer for 60 seconds per client id, so an app MUST NOT reuse a fixed client id across starts, or it repeats
  a refused subscription after a minute.
- **The network.** The broker joins the network of an instance with a tree or a grant, and no other, with a lower gateway
  priority like the gateway's. The link is made before the container starts and put back after every recreation of the
  broker by one function: in the update, in the minute run and wherever the platform recreates the broker. An instance
  that has neither any more loses the link.
- **The key** has no expiry date and ends with the instance. `oaap app mqtt <instance>` shows tree, grants and links;
  `oaap app mqtt <instance> renew` replaces the key and recreates the container. A rename makes a new key and a new tree,
  and carries the grants of others along; their containers are recreated.
- **Removal** ends the key, removes the grants of others into the tree and clears the messages kept in it, so that a later
  instance of the same name does not find them. A rename clears the old tree too.
- **A rehearsal** gets nothing of this. **Without the profile `broker`** the install says what is missing and goes on; the
  app has no `OAAP_MQTT_*` and MUST say so itself. Once the profile is there, `oaap app mqtt <instance> renew` gives it the way.
- **Reserved service names.** A manifest MUST NOT name a service like one of the platform: `broker`, `bus`, `connect`,
  `fleet`, `gateway`, `hooks`, `identity`, `portal`, `relay`, `store`, `twin`, `oaap-mqtt`, and none starting with `oaap-` (0.1.556: `oaap-app-<other>`
  took that app's requests). The name of a service is a name in the
  instance's network, and the gateway and the broker are in it: measured 2026-12-24, such a container answered every
  request meant for the platform's service while that one was being recreated. Validation refuses it; the runtime sets no
  such name for an instance installed before.
- **For app authors.** Use fixed topics: every new topic is a question to identity (100 a second is the bearable order).
  A message may have 256 KB; a larger one ends the connection. Keep (`retain`) states, never commands.

### 2.55 Content and setup recipes (0.2.107, manifest 0.38, RFC-0161)

```yaml
# the app that brings something
content:       {path: content/}      # files `oaap.content/1`
setup_recipes: {path: setup/}        # recipes `oaap.tenant-recipe/1` (oaap.core.tenant 2.13)

# the app that takes something, only with `setup.path`
content_types:
  - {type: nodered-flow, title: "Flow für Node-RED", runs_code: true}
```

- **A content** is one JSON file of at most 1 MB with exactly these fields: `content` (`oaap.content/1`), `type`, `id`,
  `version` (`x.y.z`), `title`, `summary`, `params` (`{name: {kind: text|word|bool, label, default}}`, at most 30) and `body`
  (an object or a text). `id` MUST begin with `<app-id>-`. At most 20 per app. Objects and lists stand at most **50 levels**
  inside one another (0.2.111); the depth is judged before anything walks or writes out the file.
- **No secret.** A field named like one (`password`, `token`, …) with a value, a key of a known form or an assignment of a
  password in a program refuses the file, naming the place and never the value. `${NAME}` is a reference, not a secret.
- **A type** begins with the app's id, except the types a spec names: `nodered-flow` (`node-red`), `case-process`
  (`vorgaenge`), `assistant-template` (`mcp-gateway`). `runs_code: true` says that the content is a program; the release
  page says so too. A type no receiver in the tenant declares counts as a program.
- **Hand-over.** At install and update the node copies what is valid, per tenant and instance, and says what it dropped and
  why. Only `*.json` directly in the folder is read, no link is followed -- not the file, not the folder, and no part of the
  path above it (the same for the folders of `assistant_templates` and `setup_recipes`). An invalid file never fails the install. The
  files leave with the instance; **what was set up from them stays**. A rehearsal hands over nothing.
- **At the receiver's setup door** (RFC-0104) a content is one item:

  ```json
  {"kind": "content", "type": "nodered-flow", "id": "halle-boden@<instance id>", "version": "1.0.0", "title": "…",
   "params": {"THEMA": "acme-halle"}, "changed": "stop", "body": {}}
  ```

  `id` names the content **and the instance it comes from**, so two instances of one app never share a piece. `params` are
  complete: the values of the recipe, else the defaults. Every content travels in a request of its own.
- **The receiver answers** `present`, `would_make`/`made`, `outdated` (dry run only: an older version stands there
  untouched and would be replaced), `conflict` or `refused`, each with a sentence that says what the content does.
- **Changed by a person.** `changed` decides: `stop` (default) answers `conflict`; `keep` answers `present` and leaves it;
  `beside` puts the new version next to it, switched off. Overwriting is not offered.
- **Undo** (`remove`) deletes the piece only if nobody changed it. If the run replaced an older version, that one comes back.
- **The platform knows no type.** It reads the header, checks size and secrets, and passes the body on.

#### 2.55.1 A tenant's own content (0.2.108, RFC-0161 stage 2)

- **The same file, another origin.** Own content is the file of 2.55 with every limit and the check against secrets; only
  the app prefix of `id` falls away. `id` has at most 35 characters; `index` and `packages` are refused (0.2.112): the node
  keeps its lists beside the contents under these names. At most 50 per tenant. It is stored in the tenant's
  folder on the node and travels with the node's and the tenant's archive. At a receiver's door its origin is `eigen`:
  `<id>@eigen`.
- **Two ways in:** an upload, and „Als Vorlage speichern“, which asks an app of the tenant for a piece (below).
- **Never silently over another.** The same version with a different content is refused; a higher version replaces the older
  one; the same file again changes nothing. „Als Vorlage speichern“ raises the version itself when the piece has changed.
- **Deleting** removes the file. What was set up from it stays.
- **Damage stays with its tenant (0.2.112).** The page is written for all tenants at once. What cannot be read of one tenant is
  left out and named in the node's log; the others see their current state.
- **Setting up** goes through a recipe the node makes for the one content (`eigen-<id>`: the need `ziel`, the content's
  `params`, and `geaendert` = `stop|keep|beside`). Preview, run, protocol and undo are those of `oaap.core.tenant` 2.13.
  Who may do it stands there as well.
- **Reading from an app.** A receiver that can hand something out answers the kind `content-export` at its setup door:

  ```
  GET ?kind=content-export                      → {"v": 1, "kind": "content-export", "items": [{"id", "type", "title", "note"?}]}
  GET ?kind=content-export&type=<t>&id=<piece>  → {"v": 1, "piece": {"title", "params", "body"}, "notes": ["…"]}   or {"v": 1, "note": "…"}
  ```

  An item with `note` cannot be saved, and the note says why. `notes` name what was left out. The app MUST leave out
  credentials; the platform checks for secrets again. An answer has at most 1.25 MB. An app without the kind is named as one
  that cannot hand anything out yet.
- **In the preview an own content stands alone.** No earlier step of the run can grant what is missing, so the receiver
  answers `refused` in the dry run already, naming the grant.
- **`nodered-flow`.** One tab with the configuration nodes it uses, also those shared with other tabs. A topic in the MQTT
  area of an app becomes the param `THEMA` with `mqtt_trees` (`read`, `write`), so the flow finds the app of the other
  tenant; the value is the instance's name, with or without the tenant in front if it is unambiguous. Refused with a
  sentence: subflows and links to other tabs. Groups of the editor fall away.
- **`assistant-template`.** The body is an exchange file of `oaap.ai.assistants` with exactly one assistant and `from`, at most
  64 KB. It is no recipe: „Vorlage öffnen“ opens the node's template prefilled. It carries **no writing tool and no
  light**; the person chooses them again. An assistant that was not made from a template cannot be saved.

#### 2.55.2 Content packages and `case-process` (0.2.109, RFC-0161 stage 3)

- **A content package** is a ZIP of at most 4 MB, for contents that no app carries:

  ```
  oaap-content.json        {"package": "oaap.content-package/1", "id", "version", "title", "summary"}
  content/<name>.json      1 to 20 contents (2.55); the names give the order in which they are set up
  README.md, LICENSE       allowed, not read
  ```

  Any other file, a path outside, a link or an encrypted entry refuses the package. One folder around
  everything is accepted. `id` has at most 30 characters.
- **A package carries no recipe.** It comes from a stranger's hand, and a recipe may touch other apps. The node makes the
  recipe `eigenpaket-<id>`: one need per receiving app (`ziel_<app>`), one step per content, `geaendert` once. A value with
  the same name in several contents is asked once; if kind or default differ the package is refused. `assistant-template` is
  no step; it stands under the tenant's own templates.
- **Its contents are the tenant's own contents** (2.55.1), with every rule there. Each knows its package and leaves with it,
  not alone. An id that another own content already has refuses the package. A new version of the package replaces the whole;
  a content whose text changed needs a higher version of its own. All or nothing is stored.
- **Who may** is judged over all contents: if one type is a program, the operator must have allowed that type.
- **Names of types** that do not begin with their app's id stand in a data file of the platform (`content-types.json`).
  Code of the platform MUST NOT name a type, except `assistant-template`, which a page of the portal opens.
- **`case-process`.** `body` is a BPMN model as text, in the subset of RFC-0152; `runs_code: false`. `${NAME}` in the text is a
  value of `params`; the receiver escapes it for XML. A name without a param refuses the content. The key of the process is
  the content's id.
  - The dry run says: how many steps, which roles, whether it starts by itself, and which services it calls, naming a
    destination that is not assigned to the instance yet.
  - A process of that key that this content did not make is a `conflict`, unless the newest version is the same model.
  - `outdated`/`made`: the new model becomes the next version. Running cases stay on theirs.
  - `beside` publishes under the key `<id>-neu`; refused for a model that a timer starts, because nothing would keep it off.
  - `remove` withdraws the version the content made. `conflict` if a case, open or closed, uses it, or if a person published a
    newer one. The version before is then the newest again.

### 2.56 Changes at the same time (0.2.113)

Several processes change the instance registry: the deploy worker, timers, the
command line. An install reads it, builds an image for minutes and writes a
record at the end.

- **No change is undone by a process that read the registry earlier.** Saving
  MUST apply what the process itself changed since it read, on top of what the
  registry says at that moment. This holds above all for what restricts access
  (visibility, login, granted rights): lost without a word, it would open an
  app.
- **Nobody waits for a build.** The registry is locked for reading, merging and
  writing only, never while an image is built or a container started.
- **Both changed the same value:** the later save stands.
- **Removed meanwhile:** a setting does not bring an instance back. An install
  of it does, because its container runs. An instance is recognised by its
  identity, not by its key, so a rename at the same time loses nothing.
- **Changed while it was itself installed:** the instance's site is written
  again from the merged record, so the door follows the registry. Container
  settings (limits, environment) take effect with the next recreation.
- **A new instance's gateway port** is reserved before the build. The
  reservation ends when the installing process ends.

#### 2.56.1 Every state file of the node (0.2.114)

The rules of 2.56 hold for every file the platform's command line and worker
keep for themselves: tenants, destinations and their secrets, provider secrets
and connectors, connections, gates, guest stacks, notifications, remote
accesses, deploy tokens, fleet keys, single-use grants, store sources, edge
routes, cohorts, and an instance's settings (its environment).

- **Records.** Removed by another process meanwhile stays removed. Made new
  under the same name by two: the later one whole, never a mixture. A list of
  records with an identity is merged record by record.
- **Lists that are switches** (0.2.116): the rights of a tenant_admin, blocked
  app templates, the rights granted to an app, its links, aliases and disks.
  Each act puts one entry in or takes one out, and both acts count: a right
  withdrawn stays withdrawn when another one is given at the same moment. This
  holds in the registry too. Any other list is one value, and the later one
  stands -- the groups an app is shown to are never the union of two decisions.
- **Unreadable is not empty.** A file that exists and cannot be read MUST NOT
  be saved over: the command ends and says so. A damaged tenant store ends
  every command that reads it.
- **No half files.** Each writer uses a temporary file of its own; the mode of
  a secret is set before the file is in place.
- **Judged and written at once:** a single-use grant is spent once, a tenant
  label is given once, a node has one default tenant.

The identity service keeps users and keys under its own lock from the read to
the write (oaap.core.identity).

#### 2.56.2 Acts that take a while (0.2.116)

- **A person's date is judged when it is acted on.** The daily sweep MUST NOT
  deactivate or delete anybody whose date was moved or cleared after the sweep
  read it; the identity service compares the date under its own lock.
- **One act on a cohort at a time.** Extending, adding, resetting, starting,
  stopping and removing exclude each other and the sweep. A command that finds
  the cohort in use for 30 seconds ends, says so and has changed nothing; the
  sweep leaves that cohort for the next day. The sweep reads the cohort again
  before it stops or deletes anything.
- **A closed exposure stays closed.** The minute's healing of guest stacks
  (oaap.apps.stacks §6) joins the gateway to a network only while the exposure
  is still on record at that moment.

### 2.57 A manifest is weighed before it is built (0.2.115)

A manifest, a course template and a compose file come from others. YAML
lets a few lines refer to each other (`*a`, `<<: [*a, *a]`) until the
document written out has billions of entries: a package of 621 bytes cost
a reader 20 seconds and 290 MB. So whoever reads YAML from outside -- the
node, the marketplace, the package catalog, the store editor, the studio --
first reads the shape only, counts what it would become written out, and
refuses it with a sentence before anything is built: more than 4 MiB of
characters and nodes, more than 100 levels, a reference to itself. Anchors
used as in ordinary compose files stay valid.

## 3. Configuration

- Level-1 port range (default 8100–8199, expert-configurable;
  assignments persisted per instance — RFC-0005).
- App data root on the node (default under the platform data dir).
- Per-app expert option: HTTP fallback instead of platform-CA TLS
  (RFC-0005 resolved question 2).

## 4. Security requirements

- Default deny end to end: no app reachable without gateway
  authentication unless a route is explicitly `public` in its manifest.
- Instance isolation: storage, secrets, and **networks** are per
  instance (RFC-0016); a test instance can never read production data,
  and no app can reach another app or the platform's own services
  except through the gateway or an explicitly declared link (2.11).
- `wrapped` apps with third-party images receive the same enforcement —
  platform security must not depend on app quality (RFC-0002).
- Manifest-declared roles are the only path to route authorization;
  apps cannot widen their own exposure at runtime.
- Deploy tokens are stored only as digests, are bound to exactly one
  test instance, and authorize exactly one action: redeploy that
  instance from its recorded source. They grant no login, no API
  access, and no influence on routes, roles, or configuration.

## 5. Conformance tests (described)

1. **Install happy path**: valid package → instance running, tile in
   portal, reachable through its entry point after login.
2. **Default deny**: unauthenticated request to the instance's entry
   point redirects to login; a user lacking the route's roles is
   rejected; the tile is hidden for them.
3. **Undeclared path**: request outside declared routes is rejected at
   the gateway and never reaches the app.
4. **Header guarantee**: client-sent `X-OAAP-*` headers never reach the
   app; verified identity headers always do (on every listener).
5. **Second instance**: installing a `test` instance yields separate
   storage, separate port, separate `OAAP_APP_SECRET`; writing in test
   never appears in production storage.
6. **Redeploy semantics**: same-version redeploy is rejected for
   production, accepted for test.
7. **Storage writability**: the container's non-root user can write its
   declared mounts immediately after install.
8. **Secret stability**: `OAAP_APP_SECRET` survives restart and
   platform reboot; it appears in no backup of the instance's storage.
9. **Startup grace**: an app whose health endpoint answers only after
   the declared grace period is not killed during it.
10. **Invalid manifest**: schema violations are rejected with a clear
    message; the system is unchanged.
11. **Removal**: removing an instance removes containers, routes, and
    tile; storage is kept or purged as chosen.
12. **Deploy hook happy path**: after a new commit in the recorded
    source, a POST with a valid deploy token redeploys the test
    instance; the new state is served through its entry point and an
    audit entry (time, revision, outcome) exists.
13. **Token required**: a missing or wrong token is rejected without
    any side effect; repeated failures are throttled; the response for
    a wrong token and a nonexistent instance is indistinguishable.
14. **Production protection**: creating a deploy token for a
    production instance is refused; moving a test instance with a
    token to production invalidates the token, and the hook refuses
    afterwards.
15. **Revocation**: a revoked token is refused immediately.
16. **Source pinning**: a deploy request cannot change the source —
    the redeploy uses the recorded package source even if the request
    carries a different one.
17. **Store-install resolution**: a one-click install for an app id
    that no configured store source lists is refused with no side
    effect; for a listed app, the installed source equals what the
    host-side lookup of the configured sources returned — a request
    carrying a divergent source has no influence (2.6).
18. **Visibility group restriction (2.7)**: an instance set to
    `groups: [finanzen]` is unreachable and its tile hidden for a user
    with the right role but not in `finanzen`; a `server_admin` reaches
    and sees it regardless. Setting visibility back to `all` restores
    the previous (role-only) behavior for everyone.
19. **Visibility survives redeploy**: an instance's visibility setting
    is unchanged after a redeploy that keeps the same instance name
    (2.3, 2.7) — a redeploy must not silently reopen it.
20. **Configure a production instance (2.8)**: a `secret: true` key
    left empty at install can be set afterwards on a **production**
    instance without a version bump; the running app receives the new
    value, and its storage and entry point are unchanged.
21. **Declared keys only**: setting an undeclared key or
    `OAAP_APP_SECRET` is refused with no side effect, through the CLI
    and through the portal.
22. **Secrets stay write-only, operator values stay put**: a secret
    value appears in no page, CLI output or log; an empty secret field
    leaves the stored value intact; and a redeploy of the same
    instance keeps every operator-set value instead of restoring the
    manifest default.

23. **Portal-created instance needs the profile (2.6, RFC-0011)**: on a
    node without `dev`, every portal request to create an instance is
    refused — including one that reaches the host side directly, not
    only the hidden button. After `oaap node add-profile dev`, the same
    request creates a **test**-channel instance; the created instance
    can receive a deploy token (2.5) and appears in the audit trail.
    Removing the profile makes the path refuse again, while instances
    already created keep running.
24. **Named sources stay Git and stay remote**: on a `dev` node, a
    create request naming a local directory or a non-Git source is
    refused with no side effect; a request naming a Git URL that no
    store source lists succeeds — the difference to test 17 is exactly
    the profile.

25. **Trust beats order (2.6)**: with an `unverified` source configured
    **first** and claiming an app id that a `platform` source also
    lists, the one-click install installs the platform source's package.
    Disabling the platform source makes the same click resolve to the
    other one — after a confirmation.
26. **A request cannot introduce a source (2.6)**: an install request
    naming a source id that is not configured is refused with no side
    effect, exactly like an app id no source lists.
27. **Confirmation is required and recorded (2.6)**: installing from an
    `unverified` source without a confirmation is refused; with it, the
    install succeeds and the deploy log names the source, its trust
    class, the app, and who confirmed.
28. **A shipped source survives a move (2.9)**: after the shipped URL
    of a source changes, an update carries the node's entry along and
    says so — unless the operator had edited that URL, in which case the
    entry is left alone and the difference is reported. A shipped source
    the operator removed is **not** re-added by the update.
29. **Manifest version tolerance (2.2)**: a manifest with a higher MINOR
    installs, with a note, and a field the node does not know is
    ignored; a foreign MAJOR is refused; a manifest declaring an
    unknown `must_understand` feature is refused with the feature named.

30. **A service gets no tile (2.10)**: an app whose manifest declares
    `class: service` installs, runs and is reachable at its URL, but
    appears on no launchpad — including the `server_admin`'s. An app
    that declares `frontend`, declares an unknown value, or declares
    nothing at all keeps its tile.
31. **The override outranks the class, and it survives (2.10)**:
    `tile on` gives a `service` instance a tile, `tile off` takes one
    away from a `frontend`, and both are still in force after a
    redeploy of the same instance name. Setting `auto` returns to
    whatever the installed manifest says.
32. **A list cannot move a tile (2.10)**: changing `app_class` in a
    store source, disabling that source, or removing it changes nothing
    about the tiles of instances already installed — the decision came
    from the manifest at install time.

33. **App isolation (2.11, RFC-0016)**: after install, an app container
    is on its own network only, not the platform network; it cannot
    resolve or reach the identity/portal services, while the gateway
    can; the app remains reachable through its entry point. A second
    app installed alongside cannot reach the first.
34. **Gateway link survives a recreate (2.11)**: after the gateway
    container is recreated (as every platform update does), the platform
    reconnects it to every instance network, and all apps are reachable
    again — a node that ran the update never stays in the 502 state.
35. **App-to-app link (2.11)**: a declared link `A → B` lets A reach B
    by name on a dedicated network and does not put A on B's own
    network (B's private siblings stay unreachable); the link survives a
    redeploy of either instance; revoking it, or removing either
    instance, tears the dedicated network down.
36. **Multi-container app (2.12)**: an app with two services installs as
    two containers on one instance network; a route declared for each is
    proxied to the right container; the two resolve each other by bare
    service name; removing the instance removes both containers and the
    network. A single-service manifest (no `service` on its routes)
    installs and runs unchanged.
37. **Health through the gateway (2.11)**: the portal's health page
    reports each isolated app's real state, obtained via the gateway's
    internal probe endpoint; an app container cannot reach that endpoint.
37a. **A missing health path (2.11, 0.2.65)**: an app declaring
    `health.path: /healthz` that answers it 404 and its home page 200 is
    *Erreichbar* with the missing path named, makes no attention entry,
    and its install prints the `NOTE`; a home page answering 5xx or not
    at all leaves it unhealthy.
38. **Endpoint grant needs the profile (2.13, RFC-0015)**: granting a
    declared endpoint is refused on a node without the `exposed`
    profile — through the CLI and through the portal's queued path. On
    an `exposed` node the grant assigns a host port and publishes it.
39. **A granted endpoint bypasses the gateway (2.13)**: after a grant,
    the raw port reaches the app directly with no login, while the app's
    HTTP route still requires authentication; the grant survives a
    redeploy; `deny`, or removing the instance, closes the port.
40. **Package download** (2.14, 0.2.21): a `server_admin` downloads a
    retained package and receives byte-identical content (same sha256 as
    the receipt); the tenant's audit log gains one entry naming the
    operator, the instance and the file. A `tenant_admin` is refused on
    their OWN instance, and the refusal names ownership as the reason
    rather than pretending the package is not there. A file name that is
    not in the retained list — including one shaped like a path — is
    refused without touching the filesystem.
41. **Generated config value** (2.8, 0.2.22): a key declaring
    `generate: token` offers production of a value in the portal; the
    produced value matches `[A-Za-z0-9_-]{22,}` and contains no `;`,
    no `=` and no whitespace, so a list-valued key accepts it and the
    env file survives it. Producing a value without saving the form
    changes nothing and writes no audit entry. A key WITHOUT the
    declaration offers no such button. An older node ignores the
    declaration and shows an ordinary field.

42. **A rehearsal refuses outward** (2.15.2, RFC-0030): a rehearsal
    built from a production instance that HAS an own address, an alias,
    a `public` route, an app link and a `secret: true` value with a
    value set carries **none** of the five. Its generated gateway site
    demands a login on the public route as on every other; the stored
    routes still say `public`, because the manifest is not rewritten.
    `oaap app address set`, `alias-add` and `link add` are refused on it
    and name the rehearsal as the reason. Its `OAAP_APP_SECRET` differs
    from the original's.
43. **A rehearsal carries the right data** (2.15.3): after creation the
    production instance's files are found under the **new** instance's
    identity, the source instance's directory is unchanged, and the
    files belong to the same numeric owner they had in the archive. A
    node with no archive refuses and says so; a node with too little
    free space refuses before it copies.
44. **The sweep only touches rehearsals** (2.15.4): an expired rehearsal
    is removed WITH its data. An ordinary instance carrying an `expires`
    field in its record — even one long past — survives every sweep
    untouched. An extension moves the date, increments `extensions`, and
    appends one entry to the tenant's audit log.
45. **Who may rehearse** (2.15.3, D5): the `tenant_admin` of the
    production instance's tenant may create, extend and delete one; a
    `tenant_admin` of another tenant is answered as for an instance that
    does not exist. The portal states, before the copy, how large it
    will be and how much room is left on **this** node.

46. **Launchpad group is a heading, not a filter (2.16)**: two instances
    declaring the same `launchpad.group` appear under one shared section
    heading on the launchpad; an instance with no `group` appears in the
    unlabelled section exactly as it would have before manifest 0.4
    existed. Nothing about role or visibility filtering changes.
47. **`embeddable` is inert (2.16)**: an instance whose manifest sets
    `launchpad.embeddable: true` opens exactly like one that does not —
    same URL, same new tab. The field is accepted and stored, and
    nothing yet reads it.

48. **A limit survives every door** (2.18): with `resources` in the
    registry, the `docker run` of an install, a configuration save, a
    restart and a redeploy each carries `--memory`/`--cpus`/`--pids-limit`,
    before the image name; without the block none of the three appears;
    a record that does not parse builds a container without them; a
    redeploy keeps the block in the new entry.
49. **Setting is safe and recorded** (2.18): values without a unit,
    below `64m`, or out of range are refused and change nothing; given
    fields merge and `--clear` removes; a deployment in flight refuses;
    the audit entry names who, before and after; the portal card and the
    route exist for `server_admin` only.
50. **The sum tells the truth** (2.18): a multi-service instance counts
    per service, an instance without a memory limit is counted apart and
    not as zero, and twelve seats of 3 GB on an 8 GB machine show the
    warning before the twelfth container starts.

51. **A template cannot smuggle a secret or a path** (2.19): a literal
    value in a credential-named field, an absolute or `..` seed path, a
    seed source outside the template, `server_admin` in `roles` and an
    over-long composed name are each refused, all at once.
52. **A seat exists complete before its first start** (2.19): user with
    seat and cohort group, password change and dates; instance visible to
    the seat's group only, with the template's limits in its first record;
    configuration, seeds and material on disk before the container starts;
    a seed does not overwrite a participant's file, `reset` does.
53. **The handout loses no password and leaks none** (2.19): exclusive,
    `0600`, outside the template directory, written before the first user
    and per seat even when that seat's install fails; a second call
    refuses; a half-made cohort is finished and lists only the new seats.

54. **The sweep acts on dates and on nothing else** (2.19): nothing on the
    day `ends` itself, instances stopped the day after and only once, a
    manual `start` not overruled; deactivation and deletion on their dates,
    a reactivated person not switched off again; a deletion waits while the
    seat has an instance and is said once; an identity refusal is named and
    logged once; no instance and no storage is ever removed by a date; the
    timer exists on a fresh install and after an update and catches up a
    missed day.

55. **Extending moves the end and what was computed from it** (2.19): a
    later end only; computed dates move by the same days, a hand-set date
    stays and is named; the "ended" mark is forgotten so the sweep stops the
    cohort at the new end; nothing is started or reactivated; refused when a
    new date would not be in the future; nothing changes under `--dry-run`.

56. **Shared memory is the service's, and it is applied** (2.20): a
    manifest with `shm: 1g` installs and the service record carries `1g`;
    the `docker run` carries `--shm-size 1g` before the image, from every
    door (install, configuration save, restart); a service without `shm`
    gets no flag; `512`, `1k`, `32m` and text are refused at validation;
    a hand-edited record that no longer parses yields a container without
    the flag, not a failed command; `resources` flags are unaffected.

57. **Cohort shared folders** (2.21): a template with a `ro` and an `rw`
    folder and `trainers: 1` yields participant instances with the `ro`
    folder read-only (a write fails) and the `rw` folder writable, a trainer
    instance with both writable; the folders sit outside `tenants/`; a
    configuration save recreates the container with the same mounts;
    `material update` keeps the directory's inode; `reset` leaves the
    folders; `export` carries `shared-content/`; `remove --purge` names and
    deletes them; `create --dry-run` creates no record, user, container or
    handout.
58. **Standby and maintenance** (2.22): an instance in `standby` is created, not
    started, by every door that makes containers (a configuration save does not
    wake it); its sites show the waking page on every route, behind the route's
    own authentication; a `public` route and a GET never wake it; in
    `maintenance` every route asks identity and only `server_admin` and the
    instance's `tenant_admin` pass, an anonymous visitor included in the 503.
59. **A tunnel is the operator's grant, to one container** (2.23): a
    manifest with `tun: true` validates, `tun: "yes"` does not; an install
    without `--confirm-tun` stops before anything is built and builds
    nothing, every non-CLI door included; with it the service record
    carries `tun: true` and the `docker run` carries `--device
    /dev/net/tun --cap-add NET_ADMIN` before the image, from every door
    (install, configuration save, restart); a service without `tun`, a
    second service of the same app and a rehearsal get neither; a redeploy
    of an instance that holds the grant does not ask again; a hand-edited
    record yields no flag. On a real node: inside the container the device
    exists and `ip link add … type dummy` succeeds; in a container without
    `tun` both fail.

## 6. Dependencies

`oaap.core.host`, `oaap.core.gateway`, `oaap.core.identity`,
`oaap.core.portal`

## 7. Maturity

`draft` — first implementation target: run the two real pilot apps
(montage-doku as `native` production+test, BDT as `native` test) through
tests 1–11 on the reference platform. 0.2 target: tests 12–16 with the
pilot CRM's test instance and its AI coding agent as the first real
remote deployer.

## Deutsche Zusammenfassung (2.12, v0.2.94 — Warnung bei `service:` in einer App mit einem Dienst)

Nennt ein Speicher oder Endpunkt in einer App mit nur einem Dienst diesen
Dienst ausdrücklich (`service:`), übergeht der Knoten ihn. Der Speicher wird
dann nicht eingehängt, und die Daten landen im anonymen Volume des Containers
(gemessen mit `portainer` 0.1.0). Die Prüfung warnt jetzt, und beim Hochladen
eines Pakets steht es unter den Hinweisen. Umgedeutet wird bewusst nicht:
Eine so installierte Instanz hat ihre Daten in diesem Volume, und ein leerer
Speicher darüber würde sie verdecken.

## Deutsche Zusammenfassung (2.46, v0.2.93 — der Docker-Socket für einen Container, Manifest 0.26, RFC-0122 §8)

Ein Dienst kann `docker_socket: true` erklären: Sein Container bekommt den
Docker-Socket des Knotens. Wer ihn bedient, ist Root auf dem Knoten. Darum:
nur mit dem Profil `stacks` (ohne Profil abgelehnt, auch bestätigt), nur nach
`--confirm-docker-socket` an der Kommandozeile, nie für eine Probe. Jede Route
einer solchen App schreibt der Knoten in der Manifestprüfung auf
`server_admin` um, auch eine öffentliche. Das Paket nennt
`must_understand: [docker_socket]`, damit ältere Knoten es ablehnen. Das
Profil lässt sich nicht entfernen, solange eine Instanz den Socket hält.
Erster Nutzer: das Paket `portainer`.

## Deutsche Zusammenfassung (2.41, v0.2.79 — eine App bringt Vorlagen für Assistenten mit, Manifest 0.20, RFC-0119 Stufe 1)

Eine App mit MCP-Tür nennt im Manifest `assistant_templates: {path: assistants/}`. Bei
Installation, Update und Übernahme liest der Knoten die JSON-Dateien direkt in diesem Ordner
des geprüften Pakets (kein Link, höchstens 20 Vorlagen zu je 64 KB), prüft jede als Rezept und
nach den Regeln für App-Vorlagen und kopiert die gültigen nach
`tenants/<mandant>/assistant-templates/<instanz-id>/`, mit `templates.json`. Eine ungültige
Vorlage wird nicht übernommen und in der Ausgabe genannt; die Installation scheitert nie daran.
Beim Entfernen der Instanz verschwindet der Ordner, eine Generalprobe kopiert nichts.

## Deutsche Zusammenfassung (2.40, v0.2.76 — geschlossen oder offen)

Jede Instanz erfährt in instance.env `OAAP_EGRESS=closed` oder `open`: ob ihr
Mandant nach außen geschlossen ist (RFC-0068). Geschrieben bei Installation und
bei jedem Neuerzeugen eines Containers, auch beim Schließen und Öffnen. Die
Variable schließt nichts; eine App bietet damit nur nicht an, was dort nicht
gehen kann (recherche lässt `web_fetch` weg).

0.2.98: Jede Instanz erfährt `OAAP_INSTANCE_CHANNEL` (production, test oder rehearsal). Node-RED sperrt damit das Bearbeiten einer Produktionsinstanz, sobald sie einen Stand aus Test bekam (2.48). Flows in Git gehen mit einer Promotion: genau der Commit, den die Testinstanz läuft; bei gleicher Paketversion nur die Flows; zurück mit `oaap app flows release --previous` (2.49, RFC-0146 §13).

## Deutsche Zusammenfassung (2.39, v0.2.72 — Einrichtungstür und KI-Gateway ohne Schlüssel, Manifest 0.18, RFC-0104 Stufe 2)

- **`setup`:** Eine App erklärt eine Einrichtungstür. Die Plattform gibt
  ihr einen Einrichtungsschlüssel (`OAAP_SETUP_KEY`), den nur sie kennt,
  und ruft die Tür beim Mandantenaufbau über den internen Listener des
  Gateways auf (`gateway:8099/s/<instanz>`), aus dem Identity-Container,
  den Schlüssel nur auf der Standardeingabe. Die App legt an, was der
  Aufbau wünscht, und überschreibt nie Handarbeit.
- **`ai_client`/`ai_gateway`:** Der Chat erreicht das KI-Gateway seines
  Mandanten wie das MCP-Gateway: Liste `/platform/ai/gateways`, je
  Gateway eine Tür `/platform/ai/via/<gw>/` → `/v1/`, zwei Nachweise
  (Client-Schluessel des Chats und Zusicherung der Person). Das
  KI-Gateway bekommt nie einen Schlüssel, nur die Person und den Namen
  des Chats, und erlaubt nach seiner Freigabe für diesen Chat.

## Deutsche Zusammenfassung (2.11, v0.2.65 — ein fehlender Health-Pfad)

Eine App, die einen Health-Pfad erklärt, ihn aber nie gebaut hat (404
oder 405), gilt nicht mehr als auffällig, wenn ihre Startseite antwortet.
Dafür bekommt der interne Prüfweg des Gateways je Instanz eine zweite
Route auf die Startseite (`/r/<name>`). Die Instanz heißt dann
„Erreichbar“, und die Gesundheitsseite nennt den fehlenden Pfad. Bei einem
Serverfehler, ohne Antwort oder bei kaputter Startseite bleibt sie
auffällig. Die Installation weist sofort darauf hin. Anlass: eine
KI-gebaute Webseite auf oaapx02 (15.11.2026). Wir können nicht davon
ausgehen, dass fremde Apps unsere Regeln immer einhalten.

## Deutsche Zusammenfassung (2.36, v0.2.69 — eine App bringt ihre Doku mit, Manifest 0.17, RFC-0094 Stufe 1)

Eine App erklärt im Manifest ihre Hilfsprodukte (`docs:`): je einen Ordner
im Paket mit Titel, Sprache, Zielgruppe und einer Zuordnung Ordner →
Dokumenttyp. Bei jeder Installation, jedem Update und jeder Übernahme
kopiert der Knoten genau diese Ordner (nur Markdown und die erklärten
Medien, ohne Links, mit Grenzen) nach `tenants/<mandant>/docs/<instanz-id>/
<version>/` und führt eine `index.json`. Eine Hilfe-Instanz mit
`docs_sources: {read: true}` bekommt diesen Ordner ihres eigenen Mandanten
lesend unter `/oaap/docs` eingehängt. Eine Doku, die eine Grenze verletzt,
fällt weg und wird genannt; die Installation scheitert daran nie. Beim
Entfernen verschwindet die Doku der Instanz.

## Deutsche Zusammenfassung (2.35, v0.2.68 — eine App meldet sich selbst über den Realm an, Manifest 0.16, RFC-0091 Stufe 3)

Eine App, die Git über HTTPS oder andere Nicht-Browser-Clients selbst
prüfen muss, kann `identity: {oidc_client: {redirect_paths: [...],
groups_claim: true}}` erklären. Die Erklärung allein gibt nichts: Den
Client im Realm des Mandanten legt der Betreiber mit `oaap idp app` an,
nie die Installation. Danach bekommt die Instanz `OAAP_OIDC_ISSUER`,
`OAAP_OIDC_CLIENT_ID` und `OAAP_OIDC_CLIENT_SECRET`. Ein Redeploy behält
sie; ohne die Erklärung, beim Abschalten und beim Entfernen verschwinden
sie, und der Client wird deaktiviert. Ohne die drei Variablen arbeitet
die App mit ihren eigenen Konten weiter.

## Deutsche Zusammenfassung (2.34, v0.2.64 — eine App nennt ihre Assets, Manifest 0.15, RFC-0087 §8.2)

Eine App kann eine Tür `assets: {path: /oaap/assets}` erklären. Dort
nennt sie ihre Assets: Modellnamen und Bezugsquellen, je mit Zustand `ok`,
`down` oder `idle`. Ein Modellname sagt, welche Quellen er nutzt; eine
Quelle sagt, über welche Destination sie geht. Gezählt wird nur eine
Destination, die an die Instanz gebunden ist. Der Knoten fragt bei jedem
Statusdokument über den internen Endpunkt `/a/<name>` und liest nur diese
Felder. Adressen, Modellkennungen beim Anbieter, Schlüssel und Personen
verlassen den Knoten nie. Die Flotte ist der erste Leser; ein späterer
Leser für den Zwilling des Mandanten (I-53) darf mehr Felder nehmen, die
dann diese Spezifikation festlegt.

## Deutsche Zusammenfassung (2.33, v0.2.63 — eine Tunnel-App sagt, wie Tunnel und Ziele stehen, Manifest 0.14, RFC-0087 §8.1)

Eine App mit Tunnel kann eine Tür `link_state: {path: /oaap/links}`
erklären (Regel wie bei `mcp:`). Die Plattform trägt sie ins Register und
legt am internen Gesundheitsendpunkt `/l/<name>` an, nur fürs
Plattformnetz. Beim Statusdokument fragt der Knoten dort nach: je Tunnel
und Ziel `ok` oder `down`, nur Namen, nie eine Adresse. Schlafende oder
gewartete Instanzen fragt er nicht (`paused`), keine Antwort heißt
`unknown`. vpn-client 0.2.0 prüft dafür alle 30 s jedes Ziel per
TCP-Verbindung. Ältere Knoten ignorieren das Feld.

## Deutsche Zusammenfassung (2.31, v0.2.52 — woraus ein Neubau baut, und die Zusage des Autors)

Ein Neubau baut nur aus den Bytes, die laufen: aus dem **zurückbehaltenen
Paket** oder aus dem **festgehaltenen Commit** einer Git-Installation. Jede
Installation aus Git hält ab 0.1.229 den Commit fest, den sie ausgecheckt
hat (`source.commit`). Der Neubau holt das Repository und checkt genau
diesen Commit aus; gibt es ihn nicht mehr (umgeschriebene Historie), wird
abgelehnt, nie auf den Zweig ausgewichen. Instanzen aus Git von vor
0.1.229 werden abgelehnt, bis ein Store-Update oder eine Neuinstallation
den Commit festhält. „Neuester Stand des Zweigs“ ist eine
**Aktualisierung**, kein Neubau, und bleibt beim Store-Update (über die
Testinstanz, wo es eine gibt).

**Manifest 0.10:** `care.rebuild: self` sagt zu, dass ein Neubau derselben
Quelle auf frischer Basis nur die Basis ändert (Abhängigkeiten
festgeschrieben, z. B. Lockfile). `release` (und ein fehlendes Feld): nur
eine neue Version heilt. Jedes andere Wort ist ein Manifestfehler.

**Selbstheilung** (der Knoten baut von selbst neu, RFC-0071 Stufe 3) nur,
wenn beides gilt: Bytes zum Bauen da **und** `self` zugesagt. Von Hand
darf ein Mensch auch ohne Zusage neu bauen. Die Karte „Abbild“ und
`oaap node care images` sagen je Instanz, woraus gebaut würde, und
„Selbstheilung: möglich / nicht möglich, weil …“.

## Deutsche Zusammenfassung (2.30, v0.2.51 — der Neubau)

`oaap app rebuild <instanz>` und der Knopf „Neu bauen“ auf der Karte
**Abbild** (Mandanten-Admin der Instanz oder Server-Admin) bauen dasselbe
zurückbehaltene Paket auf einer frisch geholten Basis. Abgelehnt, bevor
sich etwas ändert: geschützte Instanz, Standby, laufender Deploy, oder ein
gebauter Dienst ohne zurückbehaltenes Paket (ein Pfad oder Zweig kann sich
seit der Installation bewegt haben). Ein Fremd-Abbild braucht kein Paket,
sein Neubau ist ein Pull. Erst die Testinstanz derselben App, dann die
produktive. Das laufende Abbild bleibt als **Vorgänger**
(`oaap-prev/<instanz>:prev`, genau einer). Bau gescheitert → nichts
geändert; nichts weitergezogen → nichts neu angelegt; neuer Container
antwortet nicht in 120 s → von selbst zurück auf den Vorgänger, alter
Basis-Record zurück, Protokoll `failed`. `--back` bzw. „Zurück auf das
vorige Abbild“ geht von Hand zurück. Von selbst im Fenster folgt mit
Stufe 3, die Plattform-Abbilder mit Stufe 4.

## Deutsche Zusammenfassung (2.29, v0.2.50 — der Basis-Record)

Ein Abbild, das der Knoten aus einem Paket baut, steht auf der Basis, die
sein Dockerfile nennt — so, wie der Knoten sie einmal geholt hat; der Bau
holt nie nach. Seit 0.2.50 schreibt der Deploy direkt nach dem Bau je
Dienst auf: `FROM`-Referenz der letzten Stufe, den Digest, den der Knoten
dafür hält (also die Basis, die der Bau wirklich nahm), und wann. Ein
Fremd-Abbild ist seine eigene Basis. Vor 0.2.50 gebaut heißt: Basis
unbekannt, nie „frisch“, bis zum nächsten Bau. Daneben liest der Knoten
täglich den Upstream-Digest jeder Referenz und die Debian-Meldungen *im*
Abbild — ohne Netz, read-only, ohne Pull, nie im laufenden Container. Ein
Wort je Instanz: `fresh`, `behind`, `open`, `unknown`, `stale`. Neu bauen
kommt mit RFC-0071 Stufe 2.

## Deutsche Zusammenfassung (2.27, v0.2.48 — kein Link zum offenen KI-Gateway)

Eine geschlossene Instanz darf nicht direkt mit einem offenen KI-Gateway verbunden werden. Über
einen Link hielte die App ihren eigenen Schlüssel, und niemand sähe seine Farbe. Der Weg ist eine
Destination, deren Schlüssel die Plattform hält und liest. Ein zurückgespielter Link bekommt kein
Netz. Die minütliche Prüfung schreibt außerdem den Listener der Destinations neu.

## Deutsche Zusammenfassung (2.27, v0.2.47 — der geschlossene Abfluss)

Jedes Netz einer geschlossenen Instanz ist intern, und eine einzige Regel auf dem Knoten sperrt
die eigene Bridge, die sonst zum Knoten führt. Docker wird gefragt, nicht unser Datensatz: Auf dem
falschen Netz oder ohne Regel startet die Instanz nicht. Jede Minute stoppt eine Prüfung, was
trotzdem falsch läuft, und `oaap status` meldet es. Endpunkte und Tunnel werden abgewiesen.

## German summary / Deutsche Zusammenfassung (2.6/2.7, v0.2.2)

**Portal-Verwaltung jetzt server_admin:** Install-/Instanzverwaltung
und der Store erfordern jetzt `server_admin` statt `admin`
(RFC-0008) — die App-eigene Konfiguration bleibt `admin`/`keyuser`
wie bisher.

**Sichtbarkeit (2.7, RFC-0007):** Jede installierte Instanz kann eine
zusätzliche Gruppen-Einschränkung tragen (`sudo oaap app visibility
<instanz> groups buero,finanzen` bzw. `all` für zurücksetzen) —
neben, nicht anstelle der Rollen aus dem Manifest. Übersteht einen
Redeploy derselben Instanz. `server_admin` sieht immer alles. Im
Portal auf einer neuen Seite „Instanzen" ebenfalls einstellbar.

## Deutsche Zusammenfassung (2.8, v0.2.3)

**Konfigurationswerte lassen sich jetzt nachträglich setzen** — das
fehlte bisher komplett und ist bei der Produktivsetzung von bdt-hub
aufgefallen: Eine App deklariert einen Schlüssel als vertraulich ohne
Vorgabewert, die Instanz startet also mit leerem Wert, und danach gab
es keinen vorgesehenen Weg mehr, ihn zu füllen. Auf dem Produktiv-Kanal
war es sogar ausweglos, weil dort eine Neuinstallation derselben
Version bewusst abgelehnt wird.

Neu:

```sh
sudo oaap app config list <instanz>              # Schlüssel, Geheimnisse maskiert
sudo oaap app config set <instanz> <key> [wert]  # ohne Wert: versteckte Eingabe
sudo oaap app config unset <instanz> <key>       # zurück auf den Manifest-Vorgabewert
```

Im Portal steht dasselbe auf der Objektseite einer Instanz
(„Instanzen" → Instanz auswählen), nur für `server_admin`.

Die Regeln dahinter, in Kurzform:

- Nur **deklarierte** Schlüssel sind änderbar — was die App nicht in
  ihrem Manifest anmeldet, kann auch niemand in ihren Container
  schleusen. `OAAP_APP_SECRET` gehört der Plattform und bleibt außen vor.
- **Geheimnisse werden nie zurückgezeigt** — weder im Portal noch auf
  der Kommandozeile noch im Protokoll. Ein leer gelassenes Feld heißt
  „behalten", nicht „löschen".
- Nach dem Speichern wird der **Container neu erzeugt** (ein bloßer
  Neustart würde die alten Werte behalten — Umgebungsvariablen werden
  beim Start fest eingebrannt). Kurze Nichtverfügbarkeit, aber Daten,
  Adresse und Version bleiben unverändert.
- **Kein Versions-Bump nötig**, auch nicht auf Produktiv: Konfigurieren
  ist kein Deployment. Der Versionszwang schützt den *Code*, nicht die
  Einstellungen.
- Was der Betreiber gesetzt hat, **überlebt jeden Redeploy** —
  Vorgabewerte füllen nur noch leere Schlüssel.
- Protokolliert wird, *wer wann welchen Schlüssel* geändert hat —
  **nie der Wert**.

## Deutsche Zusammenfassung (2.6, v0.2.4)

**Die offene Frage aus 2.6 ist beantwortet.** Bisher galt überall:
Instanzen anlegen geht nur auf der Kommandozeile, weil eine
Test-Instanz eine Entwicklungshandlung ist. Die Begründung war richtig,
die Regel aber global — und auf einer Maschine, die *zum Entwickeln*
dasteht, damit falsch. Deine Idee mit den Knoten-Profilen (RFC-0011)
verortet sie statt sie zu lockern: Auf einem Knoten mit Profil `dev`
darf das Portal Instanzen anlegen, überall sonst bleibt alles wie
gehabt.

Zwei Grenzen bleiben auch dort:

- **Nur Test-Kanal.** Produktiv installiert weiterhin der Store mit
  einem Klick — dort nennt die Anfrage nur eine App-Kennung und der
  Server sucht die Quelle selbst.
- **Nur echte Git-Quellen.** Ein lokaler Pfad wird abgelehnt: „installiere
  aus dem Repository, das ich Dir nenne" ist etwas anderes als „baue
  mir ein Image aus irgendwelchen Dateien auf dieser Maschine".

**Was Du dafür aufgibst, offen gesagt:** Auf einem `dev`-Knoten kann
ein kompromittiertes Portal Code installieren, dem Du nie zugestimmt
hast. Auf der Werkbank ist das ein guter Tausch, auf einer Maschine mit
Kundendaten ein schlechter. Deshalb ist es eine Entscheidung je Knoten.

**Geprüft wird auf dem Server, nicht im Portal.** Der fehlende Knopf
ist nur die Oberfläche; die Entscheidung fällt dort, wo auch der
Installationsvorgang läuft. Sonst wäre das Profil eine Portal-Einstellung.

## Deutsche Zusammenfassung (2.2/2.6/2.9, v0.2.5)

Diese Fassung arbeitet RFC-0012 in die Spezifikation ein. Drei Dinge,
und alle drei waren vorher stillschweigende Fallen.

**Die Manifest-Version wird nicht mehr auf Gleichheit geprüft (2.2).**
Bisher musste im Manifest exakt `0.1` stehen. An dem Tag, an dem wir
`0.2` veröffentlichen, hätten alle Knoten im Feld solche Apps
abgelehnt — nicht „das neue Feld ignoriert", sondern „Manifest
ungültig". Jetzt gilt: Ein Knoten liest jede Version, deren **erste
Ziffer** er kennt, meldet eine neuere zweite Ziffer und ignoriert, was
er nicht kennt. Streng bleibt das **Schema** — dort soll ein Tippfehler
auffallen. Die Ausnahme heißt `must_understand`: Ein Manifest darf
sagen, welche Eigenschaften ein Leser verstanden haben muss; wer eine
davon nicht kennt, lehnt **diese App** mit klarer Meldung ab, statt
etwas halb Verstandenes zu installieren.

**Bei gleicher App-Kennung gewinnt jetzt das Vertrauen, nicht die
Reihenfolge (2.6).** Bisher gewann die zuerst eingetragene Quelle. Das
war ein Übernahmeweg: bekannte Kennung beanspruchen, weiter oben stehen,
Ein-Klick-Installation kassieren. Dazu zwei Ergänzungen: Das Portal
schickt künftig **Quelle und Kennung** — es darf unter den Quellen
wählen, die Du eingetragen hast, aber keine eigene mitbringen —, und
eine installierte Instanz **merkt sich ihre Quelle**, damit sie später
nicht stillschweigend aus einer anderen Liste bedient wird. Aus einer
ungeprüften Quelle zu installieren, kostet eine **Bestätigung**, und die
steht danach im Protokoll: wer hat wann welche Quelle für welche App
akzeptiert.

**Eine Quelle ist ein Objekt und übersteht einen Umzug (2.9).** Sie hat
eine feste Kennung (nie die URL), einen Namen, eine Herkunft im
Klartext, an/aus und eine Vertrauensklasse: „von uns" / „geprüft" /
„muss bestätigt werden". „Von uns" bleibt dem vorbehalten, was die
Installation mitbringt — sonst hieße es auf jedem Knoten etwas anderes.
Mitgelieferte Quellen tragen zusätzlich die ausgelieferte URL; beim
Update gleicht der Knoten ab: unangetastete URL zieht mit, geänderte
bleibt stehen und der Unterschied wird gemeldet, entfernt bleibt
entfernt. **Das musste vor dem Repo-Umzug existieren, nicht danach** —
sonst strandet jeder bestehende Knoten, sichtbar nur an einem leeren
Store. Bestehende Knoten bekommen Kennung und Klasse **einmalig** aus
dem URL-Präfix; eine bei jeder Auflösung neu berechnete Klasse würde
sich beim nächsten Repo-Namen still ändern.

## Deutsche Zusammenfassung (2.2/2.10, v0.2.6)

**Eine App darf jetzt sagen, dass sie keine Oberfläche hat (2.10).** Im
Manifest steht dafür `app.class`: `frontend` — hat eine Bedienoberfläche,
das ist der Normalfall und gilt auch, wenn nichts dasteht — oder
`service` — wird von anderer Software benutzt, nicht von einem Menschen.
Das ist etwas anderes als `app.type` (`native`/`image`/`wrapped`): der
Typ sagt, wie die App **verpackt** ist, die Klasse sagt, was sie **ist**.

**Ein `service` bekommt keine Kachel im Launchpad.** Bisher bekam jede
Instanz eine, auch eine reine Maschinenschnittstelle wie der bdt-hub —
die Kachel führte dann auf eine Seite, die kein Mensch sehen will.

**Die Entscheidung fällt am Manifest, nicht an einer Store-Liste.** Das
ist der wichtige Teil. Die Liste beschreibt eine App; sie darf nicht
bestimmen, was auf einem fremden Launchpad erscheint. Außerdem muss die
Antwort auch dann noch stimmen, wenn die Quelle abgeschaltet, entfernt
oder gerade nicht erreichbar ist — und es muss sie überhaupt geben für
eine App, die direkt aus Git installiert wurde und in keiner Liste
steht. Der Knoten merkt sich die Klasse deshalb bei der Installation.
Die Liste führt `app_class` weiterhin, erzeugt aus demselben
Manifest-Feld, zum Filtern und Beschriften.

**Du behältst das letzte Wort, je Instanz.** `sudo oaap app tile <name>
auto|on|off` — `auto` folgt der App, `on` zeigt die Kachel immer, `off`
nie. Im Portal steht dasselbe auf der Instanzseite. Diese Einstellung
übersteht ein erneutes Deployment, die Klasse selbst nicht: die wird bei
jeder Installation neu aus dem Manifest gelesen, denn sie beschreibt die
App, und die kann sich ändern.

**Eine versteckte Kachel ist keine Zugriffskontrolle.** Sie ist genauso
reine Anzeige wie der Rollen- und Gruppenfilter: Route, Rollen und URL
der Instanz bleiben unverändert, und das Gateway prüft weiter wie
bisher. Wer eine App wirklich vor jemandem verbergen will, nimmt
Sichtbarkeitsgruppen (2.7).

**Warum das kein `must_understand` ist:** Ein älterer Knoten, der das
Feld nicht kennt, zeigt eine Kachel zu viel. Das ist unschön, aber
nichts ist kaputt — die App abzulehnen wäre der größere Schaden. Genau
dafür ist die Versionstoleranz aus 2.2 gebaut, und `app.class` ist ihr
erster echter Anwendungsfall.

## Deutsche Zusammenfassung (2.8, v0.2.7)

**Was `secret: true` verspricht — und was nicht.** Bisher stand das
Versprechen nur zwischen den Zeilen. Jetzt steht es da, denn ein
unausgesprochenes Versprechen über Zugangsdaten ist genau die Sorte,
auf die sich später jemand verlässt.

**Zugesagt ist:** Der Wert erscheint auf keiner Seite, in keiner
CLI-Ausgabe, in keinem Protokoll und in keiner Schnittstelle, die das
Portal anbietet. Er erreicht die App ausschließlich als
Umgebungsvariable. Ein leer abgeschicktes Feld behält den gespeicherten
Wert — versehentlich löschen kann man ein Geheimnis also nicht.

**Nicht zugesagt ist Verschlüsselung.** Der Wert liegt im Klartext in
der Umgebungsdatei der Instanz, lesbar für `root` und sonst niemanden
(Rechte 0600). Root gehört die Plattform ohnehin, es wird also nichts
schwächer — aber „geheim" ist eine Eigenschaft der Oberfläche, keine
kryptografische.

**Und damit ist auch über Backups nichts zugesagt.** Ein Backup enthält
die Konfiguration aller Instanzen und damit alle Geheimnisse. Die
Backup-Schnittstelle sagt das ausdrücklich: Die Datei ist wie ein
Generalschlüssel zu behandeln.

**Es fehlen** Rotation, Ablauf und ein Nachweis der letzten Verwendung;
außerdem steht ein Wert dem ganzen App-Prozess offen, nicht nur dem
Zweck, für den er ausgestellt wurde.

Für den Fall, für den die Konfiguration gebaut wurde — die eigenen
Einstellungen einer App auf einem Einzelknoten —, ist davon nichts ein
Mangel. Zum Mangel wird es, sobald eine App Zugangsdaten für Arbeit
**nach außen** gegen mehrere Ziele braucht: Die Schlüssel sind im
Manifest festgelegt, es gibt also keinen Weg, zur Laufzeit einen
weiteren hinzuzufügen. Der Store Editor ist der erste echte Fall
(RFC-0013 §5) — und die allgemeine Antwort wird bewusst so lange
aufgeschoben, bis dieser Fall gebaut ist, statt sie zu erraten.

## Deutsche Zusammenfassung (App-Isolation und -Links, v0.2.8, RFC-0016)

Jede App-Instanz läuft ab jetzt in **ihrem eigenen Netz**, getrennt von
allen anderen Apps und von den Plattformdiensten (Abschnitt 2.11). Nur
das **Gateway** tritt jedem App-Netz bei — eine App erreicht das Gateway
und ihre eigenen Container, aber weder eine andere App noch Identity
oder Portal. Damit ist die interne API von Identity aus einer App
**strukturell** unerreichbar (die Eskalation aus RFC-0015 A4 ist nicht
mehr nur per Schlüssel abgewiesen, sondern gar nicht mehr erreichbar;
der Schlüssel aus `oaap.core.identity` 4.3 bleibt als zweite Schicht).

Weil ein Plattform-Update das Gateway neu erzeugt und dabei die
manuellen Netz-Verbindungen verliert, verbindet die Plattform das
Gateway nach dem Neustart der Kerndienste **wieder mit jedem App-Netz** —
sonst wären die Apps danach nicht erreichbar (502).

**App-zu-App-Verbindungen** sind der einzige Weg, auf dem eine App eine
andere erreicht, und sie sind eine ausdrückliche Betreiber-Entscheidung,
nie im Manifest: Ein Link `A → B` steht in der Registry (übersteht
Redeploy), wird als **eigenes Netz** umgesetzt, dem beide Primär-Container
beitreten (A wird **nicht** in Bs eigenes Netz gehängt — Bs interne
Container bleiben privat), und ist widerrufbar. Beim Entfernen einer
Instanz werden ihr Netz und alle Links, die sie betrafen, abgeräumt.
Bestehende Apps wandern beim `oaap update` automatisch auf eigene Netze.

## Deutsche Zusammenfassung (Mehr-Container-Apps, v0.2.9, RFC-0016)

Eine App darf jetzt **mehrere Dienste** haben (Abschnitt 2.12). Jeder
Dienst läuft als eigener Container im Instanz-Netz und ist dort unter
seinem **bloßen Dienstnamen** erreichbar — genau so, wie sich die
Container eines fertigen compose-Stacks gegenseitig ansprechen (eine
Oberfläche ruft `db`, eine Brücke ruft `prosody`). **Routen** benennen
ihren Ziel-Dienst (`service:`), **Storage**-Einträge ebenso; bei genau
einem Dienst darf die Angabe fehlen, also bleibt jedes bisherige
Manifest gültig. Der **Primärdienst** (die Route `/`, sonst der erste)
trägt den Healthcheck und den Standard-Eingang. Dienste ohne Route
werden nie veröffentlicht.

Weil isolierte Apps nicht mehr per Containername erreichbar sind, geht
die **Gesundheitsprüfung** des Portals jetzt **über das Gateway** (den
einzigen Kerndienst auf jedem App-Netz): eine interne, nur
plattformintern erreichbare Weiche am Gateway reicht die Prüfung an den
Health-Pfad jeder Instanz weiter. Eine App kommt an diese Weiche nicht
heran.

## Deutsche Zusammenfassung (Artefakt-Deployment, v0.2.12, RFC-0019)

**Was sich umkehrt:** Abschnitt 2.5 sagte bisher, ein Deploy-Request
könne **niemals** ein Paket hochladen. Das fällt — aus einem
Sicherheitsgrund, nicht aus Bequemlichkeit. Wer aus einem **privaten**
Repository deployt, zwingt den Knoten, fremde Zugangsdaten im Klartext
zu speichern (und damit in jedem Backup). Ein Artefakt ist ein **Paket,
kein Zugangsrecht** — der Knoten hütet nichts Fremdes mehr.

**Drei Phasen (neuer Abschnitt 2.14):** Der Client **meldet an** (neue
Version, vollständiges Manifest, Prüfsumme, Größe) → der Knoten prüft
und gibt eine **Einmal-Erlaubnis** zurück (15 Minuten, gebunden an
Instanz, Manifest und Prüfsumme) → das Paket wird **nur** damit
angenommen und vor dem Entpacken erneut geprüft. Das Manifest **im**
Paket muss zeichengleich zum angemeldeten sein; ohne diese Bindung wäre
die Anmeldung bloße Zierde. Ausdrücklich festgehalten: die
Einmal-Erlaubnis ist **kein zweiter Vertrauensfaktor** — sie sorgt für
Ablehnung *vor* der Übertragung und dafür, dass der Upload-Endpunkt
nicht dauerhaft offensteht.

**Die Rahmenregel:** Ein Deploy-Token rollt **innerhalb des bereits
erteilten Rahmens** neu aus; alles, was den Rahmen erweitert, braucht
einen Menschen. **Hart abgelehnt:** geänderte App-Kennung, ungültiges
Manifest, Manifest/Prüfsumme ≠ angemeldet, **unveränderte Version**
(ohne Commit-Hash ist die Version das Einzige, was „was läuft da"
beantwortet). **Abgelehnt bis zur Bestätigung:** neue Routen ohne
Anmeldung, neue deklarierte Ports, neue Storage-Mounts — die
Bestätigung gilt für *genau dieses* Manifest. **Alles andere läuft
durch:** der Normalfall muss reibungslos bleiben. Ablehnungen tragen
immer einen Satz, der sagt, was zu ändern ist — der Empfänger ist meist
eine KI ohne Menschen daneben.

**Aufbewahrung:** Das Paket bleibt mit Prüfsumme und Empfangszeit auf
dem Knoten, samt drei Vorgängern. Dadurch hat ein erneutes Deployment
eine echte Quelle, das laufende Paket ist benennbar, und ein
Rückschritt ist eine normale Installation. Nebenwirkung: das Backup
einer solchen Instanz ist erstmals **vollständig**.

**Entpacken** (die scharfe Kante): keine absoluten Pfade, nichts, was
aus der Paketwurzel herausführt, keine Links oder Spezialdateien;
Grenzen für Anzahl und entpackte Größe, geprüft **während** des
Entpackens statt aus den Angaben des Archivs; frisches Verzeichnis; der
Instanzbaum wird erst ersetzt, wenn alles durch ist.

**Grenzen:** nur Test-Kanal (wie jedes Deploy-Token); Anmelden und
Hochladen sind gedrosselt und verraten nicht, ob es eine Instanz gibt;
Produktivsetzung oder Entfernen macht offene Erlaubnisse ungültig. Die
**erste** Instanz aus einem Paket anzulegen ist kein Token-Fall,
sondern ein Privileg: das Portal bietet es auf einem Knoten mit Profil
`dev` an.

## Deutsche Zusammenfassung (Anlege-Erlaubnis, v0.2.13, RFC-0019)

**Das Loch, das 0.2.12 offen ließ:** Bevor es eine Instanz gibt, gibt
es kein Deploy-Token — die **erste** Fassung konnte deshalb nur ein
Administrator im Portal oder an der Maschine einspielen. Das Studio
kam bis zur Instanz, aber nicht über sie hinweg.

**Die Lösung ist derselbe Handschlag, eine Ebene höher:** Der
`server_admin` stellt im Portal eine **Anlege-Erlaubnis** für *einen*
Instanznamen aus — **einmal verwendbar**, 30 Minuten gültig, nur
Test-Kanal, jederzeit widerrufbar, protokolliert. Sie ersetzt den
Deploy-Token **nur in Phase 1**; Anmelden, Einmal-Erlaubnis und Upload
bleiben unverändert. Damit hält das Studio weiterhin **kein Recht** —
alles Privilegierte gibt der Mensch im Augenblick der Handlung.

**Zwei Feinheiten, die aus dem Bau kommen:** Die Erlaubnis wird
**verbraucht, wenn die Instanz entsteht** — nicht schon beim Anmelden;
sonst kostet ein abgebrochener Upload dem Administrator seine
Erlaubnis. Und beim **ersten** Paket gibt es keinen Rahmen zu
erweitern: Was das Manifest verlangt, *ist* der Rahmen, dem der Mensch
mit der Erlaubnis zugestimmt hat. Ab dem zweiten Paket gilt die
Rahmenregel unverändert.

**Keine Antwort ist keine Ablehnung.** Ein kleiner Knoten kann länger
bauen, als ein Client wartet; der Knoten rollt derweil weiter aus. Ein
Client, der daraus „abgelehnt" macht, sagt etwas Falsches über eine
Instanz, die es hinterher gibt. Richtig ist „Ausgang unklar" plus der
Verweis auf das verbindliche Protokoll des Knotens.

## Deutsche Zusammenfassung (Übernehmen nach Produktiv, v0.2.14, RFC-0020)

**Die Zusage:** Was produktiv geht, ist **genau das, was getestet
wurde** — nicht „dieselbe Version", nicht „ein neuer Bau desselben
Standes", sondern **dieselben Bytes**. Deshalb wird das aufbewahrte
Paket des Teststands ein zweites Mal installiert, statt es erneut
hochzuladen: Zwischen zwei Uploads liegen ein Mensch, ein Dateimanager
und ein Download-Ordner — drei Stellen, an denen aus „die Datei, die
ich getestet habe" still „eine Datei" wird.

**Wer:** ausschließlich `server_admin`, im Portal (oder `oaap app
promote` an der Maschine). **Kein Token, keine verbrauchbare
Erlaubnis** — Produktivsetzung ist genau die Entscheidung, die die
Erlaubnisse aus RFC-0019 bewusst *nicht* enthalten. Produktiv-Instanzen
bekommen weiterhin nie ein Deploy-Token.

**Was geprüft wird — am Wirt, nicht am Knopf:** Quelle ist ein
Teststand mit aufbewahrtem Paket; Ziel ist dieselbe App auf dem
Produktiv-Kanal (bestehend oder neu angelegt); die Version muss
**höher** sein (zurück geht es über den Rückschritt); und der **Rahmen
wird gegen die Produktiv-Instanz** geprüft, nicht gegen den Teststand —
ein Paket kann neben seinem Teststand unauffällig sein und trotzdem
erweitern, was produktiv erlaubt ist. Eine Erweiterung wird nicht
abgelehnt (der Mensch ist ja da), aber **vollständig genannt und
ausdrücklich bestätigt**.

**Was die Produktiv-Instanz behält:** ihre Daten, ihre
Konfigurationswerte (ein Testgeheimnis reist nicht mit), ihre Adressen,
Gruppen, Kachel, Bremse, Ports und Verbindungen. Übernommen wird das
Paket, sonst nichts. Die Herkunft wird festgehalten — „was läuft hier?"
ist danach mit einem Teststand und einer Prüfsumme beantwortbar statt
mit einer Versionshoffnung.

## Deutsche Zusammenfassung (2.8 Ergänzung, v0.2.15)

Listen-Konfigurationswerte können **wachsen**: `sudo oaap app config
set <instanz> <schlüssel> <wert> --append` hängt den neuen Eintrag mit
`;` an den bestehenden Wert an, statt ihn zu ersetzen. Gebraucht wird
das für Schlüssel mit einem Eintrag je Gegenstand (Treiber: FleetViews
Knoten- und Schlüssel-Listen) — eine **geheime** Liste kann der
Betreiber nicht komplett neu eingeben, weil er den gespeicherten Wert
nie zurücklesen kann.

## Deutsche Zusammenfassung (Generalprobe, v0.2.23, RFC-0030)

**Die Generalprobe** ist eine Instanz mit dem **Code der Testinstanz**
und einer **Kopie der Produktivdaten aus dem letzten Archiv**. Sie
beantwortet die eine Frage, die keine Testinstanz beantworten kann:
*Kommt diese Version auf DIESEN Daten hoch?* Zehn selbst angelegte
Zeilen sagen nichts über vierzigtausend gewachsene.

**Kein dritter Kanal.** Sie läuft auf dem Produktiv-Kanal — eingefroren,
kein Deploy-Token — und merkt sich zwei Dinge mehr: woher ihre Daten
kamen und wann sie verschwindet. Ein Kanal regelt *Deployments*, und
dort will eine Generalprobe genau die Produktiv-Antworten; ein dritter
Fall in jeder Kanal-Prüfung käme bei denselben Antworten heraus.

**Vier Verweigerungen, und die sind das eigentliche Produkt** — nicht
die Kopie. Gefährlich ist nicht das Lesen, gefährlich ist das
**Handeln**: die echte Mahnung verschicken, den echten Webhook rufen.

1. **Keine eigene Adresse** und kein Alias. Erreichbar über das Portal
   und den automatischen Namen des Knotens, sonst nirgends.
2. **Keine öffentliche Route.** Jede Route verlangt Anmeldung, auch eine
   im Manifest als `public` erklärte. Erzwungen wird das dort, wo die
   Gateway-Site geschrieben wird — die gespeicherten Routen werden
   **nicht** umgeschrieben, sonst läge eine unwahre Kopie des Manifests
   herum.
3. **Keine App-Verknüpfungen** (RFC-0016). Eine Kopie von A, die noch
   auf das produktive B zeigt, ist keine Kopie, sondern ein zweiter
   Schreiber.
4. **Keine Geheimnisse.** Kein `secret: true`-Wert wird mitkopiert; die
   Felder kommen leer hoch. Eine App, die ohne ihr Geheimnis nicht
   startet, **sagt das laut** — das ist das richtige Ergebnis.

Dazu ein **eigenes `OAAP_APP_SECRET`**. Eine App, die damit gespeicherte
Daten verschlüsselt hätte, findet ihre eigenen Daten unlesbar: Das ist
die Generalprobe bei der Arbeit, nicht ihr Versagen — sie hat ein echtes
Wiederherstellungsproblem gefunden, bevor der Ernstfall es tat.

**Beim Anlegen** wird der Teilbaum *einer* Instanz aus dem Archiv gelöst
und das zurückgehaltene Paket der Testinstanz installiert — dieselben
Bytes, die RFC-0020 übernehmen würde. Ohne Archiv keine Generalprobe,
und das **Alter des Archivs wird genannt**, nicht stillschweigend
hingenommen; der Platz wird **vorher** geprüft und ein Mangel laut
abgelehnt. Anlegen darf `server_admin` und der `tenant_admin` des
Mandanten der Produktiv-Instanz; Anlegen, Verlängern und Löschen stehen
im Mandantenprotokoll.

**Beim Ablauf** wird sie entfernt und ihre Daten gelöscht — 7 Tage
voreingestellt, in 7er-Schritten verlängerbar, jede Verlängerung
gezählt und protokolliert. Der Sweep fasst **nur** Instanzen mit
`rehearsal`-Block an: eine gewöhnliche Instanz, die zufällig ein
`expires` im Datensatz trägt, überlebt ihn. Eine automatische Löschung,
die eine gewöhnliche Instanz erreichen kann, wäre eine Falle mit
Zeitschaltuhr.

**Nicht erneut ausrollbar, und kein „Übernehmen" heraus.** Falsches
Paket heißt löschen und neu bauen. Die getesteten Bytes kommen aus der
Testinstanz; eine Generalprobe ist ein **Urteil, keine Quelle**.

**Und für später:** Eine Generalprobe teilt niemals eine Datenquelle mit
der Produktion. Jede künftige Fähigkeit mit geteilten Daten (Postgres,
digitaler Zwilling) muss beantworten: *Wie mache ich eine isolierte
Kopie von mir?* Wer das nicht kann, dessen Instanz verweigert die Kopie
mit Begründung, statt halb zu kopieren und den Rest auf die Produktion
zeigen zu lassen.

## Deutsche Zusammenfassung (Manifest 0.3, v0.2.24, RFC-0031 Schritt 2)

**Drei neue, freiwillige Abschnitte** im Manifest: `data_model` (welche
Typen ein Paket mitbringt), `contributes` (wohinein es schreibt) und
`consumes` (was es liest) — die Namen waren seit RFC-0012 §8.3
reserviert, spezifiziert sind sie jetzt in `oaap.data.model` 0.1. Diese
Spezifikation hält nur zwei Dinge fest: ein Knoten mit älterem
Referenzstand liest sie **tolerant** und ignoriert sie einfach — die
App läuft identisch, nur ihre Datenmodell-Angaben werden nicht
registriert, kein Stichtag für die Flotte. Und: **eine** Stelle im Code
(`_install_from_dir`) verarbeitet sie, egal ob das Paket lokal, per
Git, als hochgeladenes Archiv oder über den Fernwartungs-Hook
installiert wurde — vier Wege zur Installation, ein Weg zur
Registrierung.

## Deutsche Zusammenfassung (v0.2.25, RFC-0031 Schritt 3)

**Dieselbe eine Stelle, ein Anschluss mehr.** `_install_from_dir`
reicht `contributes`/`consumes` jetzt nicht nur an `oaap.data.model`
weiter, sondern direkt daneben auch an `oaap.data.twin` 0.1: die
Instanz bekommt einen Maschinen-Prinzipal-Schlüssel (RFC-0027), und das
Mandantenschema für den Zwilling wird angelegt, falls es das noch
nicht gibt — kein neues Manifest-Feld, deshalb keine MINOR-Erhöhung.
Ausdrücklich **nicht** für eine Generalprobe: die Schlüssel-Ausgabe
wird übersprungen, und ein aus der Produktion kopierter Schlüssel wird
vor der Installation aus der `instance.env` entfernt — sonst könnte
eine Generalprobe über den Zwilling die **echten** Kundendaten
erreichen, obwohl RFC-0030 genau das verhindern soll. Details stehen
in `oaap.data.twin`s eigener Spezifikation, §2.2.

## Deutsche Zusammenfassung (Manifest 0.4, v0.2.26, RFC-0036 Teil B)

**Zwei neue, freiwillige Felder** unter einem neuen Manifest-Abschnitt
`launchpad` — reine Anzeige-Hinweise des Entwicklers, keine
Zugriffsentscheidung (die bleibt bei 2.7/2.10 und beim Betreiber):

- **`group`** — eine Abschnittsüberschrift, unter der das Portal
  Kacheln mit demselben Label gruppiert zeigt. Kein Umsortieren durch
  den Mandanten in dieser Version — das wäre eine eigene, größere
  Ausbaustufe (Jörgs ursprüngliche Tenant-Design-Editor-Idee), bewusst
  zurückgestellt, bis ein konkreter Bedarf sie verlangt.
- **`embeddable`** — tut heute noch nichts. Jede Kachel öffnet weiterhin
  ihre App als eigene Seite in einem neuen Tab; ein eingebetteter
  Shell-Modus würde die Netz-Trennung aus RFC-0016 aufweichen und ist
  bewusst nicht Teil dieser Version. Der Name ist nur reserviert, damit
  eine spätere Ausbaustufe keinen Bruch am Manifest-Format braucht —
  derselbe Kniff, den RFC-0035 D3 für ein späteres Mandanten-Design
  vorgemacht hat.

Ein Knoten mit älterem Referenzstand ignoriert `launchpad` einfach —
die Kachel erscheint ohne Überschrift, nicht anders als heute.

## Deutsche Zusammenfassung (2.17, v0.2.27 — Neustart und begrenzte Container-Logs)

**Neustart heißt neu erzeugen.** Die Laufzeit muss einen Vorgang
anbieten, der die Container einer Instanz aus ihrer aufgeschriebenen
Gestalt zurückholt — und zwar **genau denselben**, den das Speichern der
Konfiguration schon ausführt, nicht einen leichteren „Prozess neu
anstoßen". Vier Gründe, und der erste ist der wichtigste:

- **Ein Weg.** Installation, Wiederherstellung, Konfiguration und
  Neustart erzeugen denselben Container. Ein zweiter, leichterer Weg
  wäre der, der auseinanderläuft.
- **Er heilt mehr.** Ein Container, der „läuft", aber seine
  Netzverbindung oder seinen veröffentlichten Port verloren hat, kommt
  vollständig zurück.
- **Er ist kein neues Verhalten.** Was eine App außerhalb ihrer
  erklärten Ablage in den Container schreibt, ist heute bei jedem
  Deployment und bei jedem Speichern der Konfiguration weg; Apps dürfen
  sich darauf nicht verlassen.
- Solange ein **Deployment dieser Instanz** in der Schlange steht oder
  läuft, wird er **abgelehnt** statt eingereiht, und er steht im
  Mandantenprotokoll — aus dem Portal wie von der Kommandozeile.

**Container-Logs müssen begrenzt sein.** Beim Schreiben dieses Abschnitts
gefunden: Docker behält Container-Logs **ohne jede Grenze**, solange man
ihm nichts anderes sagt — und kein Knoten der Flotte sagte ihm etwas
anderes. Eine geschwätzige App füllt damit langsam und unsichtbar die
Platte, und ein Diagnose-Fenster, das auf „das Log" zeigt, hätte auf eine
Datei gezeigt, die Gigabytes haben kann. Verbindlich sind jetzt
höchstens etwa 30 MB je Container (3 × 10 MB), gesetzt **je Container**
und nicht global für Docker: Ein Knoten darf Container tragen, die nicht
der Plattform gehören, und für die entscheidet ihr Besitzer. Bestehende
Container bekommen die Grenze beim **nächsten Neu-Erzeugen** — ein
Update darf dafür nicht jede App neu starten.

**An der Maschine braucht es kein Fenster.** `oaap app logs <instanz>`
und `oaap app restart <instanz>` gibt es dort ohne Freischaltung: Wer
an der Maschine steht, hat die Container-Laufzeit ohnehin. Das Fenster
im Portal existiert, weil das Portal das Log jemandem gibt, der die
Maschine **nicht** hat.

## Deutsche Zusammenfassung (2.3/2.16, v0.2.28 — der Kanal gehört der Instanz)

Zwei Betriebsdefekte, beide aus dem echten Betrieb gemeldet, beide von
derselben Sorte: **eine Vorgabe, die für einen neuen Fall gedacht war,
traf einen bestehenden.**

**Der Kanal gehört der Instanz, nicht dem Befehl.** `oaap app install`
hatte die Vorgabe `production`, und die galt auch beim erneuten
Ausrollen. Eine Test-Instanz wurde damit still produktiv — und mit ihr
gingen ihr Deploy-Token und alle offenen Paket-Freigaben. Genauso wie
der **Mandant** einer Instanz schon immer gewinnt, gewinnt jetzt ihr
Kanal: Eine Vorgabe darf nur dort greifen, wo es noch keine Instanz
gibt. Ein Wechsel bleibt in beide Richtungen möglich — er muss nur
ausgesprochen werden, und die Plattform sagt, was er kostet.

**Die Versionsregel fragt jetzt nach dem Ziel.** „Dieselbe Version noch
einmal nach produktiv" bleibt abgelehnt; das schützt die Produktion.
Aber die Regel fragte nach dem Kanal, auf dem die Instanz *stand*, und
sperrte damit ausgerechnet den Befehl, der sie da wieder herausholt.
Aus einem Versehen wurde so eine Einbahnstraße.

**Ein Vermerk über zurückgelassene Daten ist falsch, sobald die Daten
wieder benutzt werden.** Beim Entfernen ohne Löschen merkt sich die
Plattform, was liegenbleibt — damit ein erneutes Ausrollen unter
demselben Namen die Daten wiederfindet. Genau dieses Wiederfinden ließ
den Vermerk aber stehen: Die Liste lud danach weiter zum Löschen ein,
und gelöscht wird nach der **Kennung**, die die neue Instanz sich gerade
zurückgeholt hatte. Zwei Konsequenzen sind jetzt verbindlich: Der
Vermerk verschwindet, sobald eine installierte Instanz dieselbe Kennung
trägt; und der Löschbefehl fragt, **welches Verzeichnis er gleich
löscht**, statt einen Namen mit einem Registrierungsschlüssel zu
vergleichen — auf einem Knoten mit benannten Mandanten sind das zwei
verschiedene Zeichenketten, und die alte Frage ließ eine laufende
Instanz durch.

## Deutsche Zusammenfassung (2.14.2, v0.2.29 — ein Paket aus dem Browser in Produktion)

**Worum es geht:** Eine selbstgebaute App als ZIP-Datei soll direkt in
den Kanal **Produktion** — ohne Store-Liste und ohne Test-Instanz auf
diesem Knoten. Vorbild ist Androids Sideloading, samt seiner
Sicherungen.

**Der Unterschied zur Übernahme, offen gesagt:** Die Übernahme
(RFC-0020) nimmt Bytes, die dieser Knoten schon angenommen hat — sie
*beweist* die Herkunft. Sideloading *behauptet* sie. Was hier an die
Stelle des Beweises tritt, ist ein Mensch, der eine Prüfsumme
vergleicht. Deshalb sagt die Plattform es, wenn dasselbe Paket schon in
einer Test-Instanz dieses Knotens liegt: dann ist die Übernahme der
bessere Weg.

**Erst prüfen, dann installieren, und der zweite Schritt ist ohne den
ersten nicht erreichbar.** Nach dem Hochladen packt der **Knoten** das
Archiv aus (nicht das Portal), prüft das Manifest und antwortet mit App,
Version, Größe, **Prüfsumme**, dem Ziel — neu oder Aktualisierung von
welcher Fassung — und dem **Rahmen**: bei einer Aktualisierung jede
Erweiterung gegenüber dem Ziel, bei einer neuen Instanz der ganze
Rahmen. Vollständig aufgezählt, nie als Anzahl zusammengefasst: eine
ungelesene Bestätigung ist schlimmer als eine Ablehnung. Das geprüfte
Paket liegt höchstens 15 Minuten bereit, und beim Installieren prüft der
Knoten **alles noch einmal** — auch, ob die Datei noch die ist, deren
Prüfsumme bestätigt wurde.

**D3, unser Ersatz für Androids Signaturregel:** Ein Upload darf nur
Instanzen aktualisieren, die schon aus einem Paket stammen. Eine Instanz
aus dem Store oder aus Git wird im Browser nicht umgestellt — sonst böte
die andere Quelle später ein „Update" an, das den hochgeladenen Code
überschreibt, und niemand sähe den Konflikt kommen. Eine Instanz hat
**eine** Antwort auf die Frage, woher ihre Aktualisierungen kommen. Der
Weg bleibt offen, er führt nur über die Maschine.

**Nachvollziehbar:** Die Instanz merkt sich, wer das Paket wann
hochgeladen hat, samt Prüfsumme; der Vorgang steht im Protokoll **des
Mandanten** mit den bestätigten Erweiterungen im Wortlaut; der Rückweg
ist der normale Rückschritt. Nur `server_admin`, niemals ein Token, eine
KI oder ein Zeitplan — in jedem Sideload steckt ein Mensch.

**Nebenbefund, im selben Zug behoben:** Die Kommandozeile prüfte den
Rahmen nur bei Test-Instanzen. Ein ZIP-Update einer **Produktiv**-Instanz
an der Maschine installierte eine Erweiterung, ohne sie zu nennen —
während die Übernahme, der andere Weg nach Produktiv, sie seit je
anzeigt und eine ausdrückliche Bestätigung verlangt. Jetzt gelten für
beide Wege dieselben Regeln.

## Deutsche Zusammenfassung (v0.2.31 — Destinationen, und der Gesundheits-Port wird zur Regel)

**Destinationen (neu 2.8.2, Generalprobe 2.15.2 Punkt 5).** Mit
Manifest 0.5 kann eine App erklären, welche Ziele außerhalb sie
benutzen *kann*, etwa ein ERP (HTTP) oder einen Mailserver (TCP). Die
Erklärung erlaubt nichts. Erst wenn der Betreiber eine Destination des
Mandanten an die Instanz bindet, ändert sich die Umgebung: Bei HTTP
kommt eine Adresse am Gateway hinein, und die Zugangsdaten bleiben bei
der Plattform. Bei TCP werden Adresse und Zugangsdaten übergeben, und
das wird überall so genannt. Bindungen überstehen ein Neu-Ausrollen.
Eine Generalprobe bekommt keine, außer jemand bindet ausdrücklich, und
dann steht es im Prüfprotokoll.

**Gesundheits-Port (2.11).** Hier stand bisher „Apps können diesen
Endpunkt nicht erreichen“. Gemessen am 25.09. auf `oaap-test`: Sie
konnten es. Ein Container im RACI-Netz bekam die Gesundheitsseite von
Vaultwarden. Das Gateway lauscht in jedem Instanznetz, und der Port
unterschied nicht. Jetzt prüft das Gateway die Absenderadresse, und nur
das Plattformnetz bekommt eine Antwort.

## Deutsche Zusammenfassung (2.18, v0.2.32 — Ressourcen-Grenzen je Instanz, RFC-0046 §7)

Eine Instanz kann jetzt Grenzen tragen: Speicher (`3g`), Rechenkerne
(`1.5`) und Prozesse (`512`), je Container. Der Betreiber setzt sie
(`oaap app resources <Instanz> --memory 3g …` oder die Karte auf der
Instanzseite, nur für den `server_admin`) — ein `tenant_admin` nicht,
denn wer durch die Grenze geschützt werden soll, darf sie nicht selbst
aufheben. **Ohne Angabe ändert sich nichts**; eine Plattform-Aktualisierung
erfindet keine Grenzen.

Die Grenze wird dort gelesen, wo Container entstehen, und zwar **aus dem
Register**, nicht aus dem, was der Aufrufer mitgibt. Das ist der Kern:
„Konfiguration speichern“ und „Neustart“ geben dem Bauplan gar keinen
Eintrag mit, und eine Grenze, die von der Tür abhängt, wäre nach dem
ersten Speichern weg. Gegeben werden Felder zusammengeführt (`--cpus 2`
lässt die Speichergrenze stehen); nur `--clear` entfernt. Ein Wert wird
beim Setzen geprüft und beim Bauen noch einmal: ein von Hand kaputt
bearbeitetes Register ergibt einen Container ohne Grenze, nicht einen
fehlgeschlagenen Start.

Eine Grenze gilt nur, wenn der Kernel sie durchsetzt — ein Raspberry Pi
ohne Speicher-cgroup nimmt die Angabe an, warnt einmal und tut nichts.
Diese Warnung zeigt der Befehl an. Auf der Gesundheitsseite steht die
**Summe** aller Speichergrenzen gegen den Arbeitsspeicher (je
Dienst-Container gezählt); übersteigt sie ihn, steht dort eine Warnung —
*bevor* der zwölfte Platz zu 3 GB auf einer 8-GB-Maschine vom Kernel
beendet wird. Instanzen ohne Grenze zählen nicht als null, sondern werden
gesondert genannt. Verweigert wird nichts, weil die Summe hoch ist: sie
ist eine Aussage über die Absicht, keine Reservierung.

## Deutsche Zusammenfassung (2.19, v0.2.33 — die Kohorte, RFC-0046 §2–§4)

`oaap cohort` baut aus **einer Vorlage** (ein Verzeichnis mit
`cohort.yaml`, den Saat-Dateien und dem Kursmaterial) *N* Plätze in einem
Mandanten und räumt sie mit einem Befehl wieder ab: `create`, `add`,
`reset`, `list`, `stop`, `start`, `material update`, `handout`, `export`,
`remove` und `secret`.

Ein **Platz** ist ein Benutzer (`kurs-2026-10-tn-07`, Gruppe
`kurs-2026-10-07` und die Kohortengruppe), dazu je App eine Instanz
(`kurs-2026-10-ide-07`), die **nur die Platzgruppe** sieht. Eine
gemeinsame App (ein Forgejo für den Kurs) gibt es einmal. Keine neue
Besitz-Beziehung: die Gruppe ist der Schlüssel des Platzes.

**Die Vorlage enthält kein Geheimnis:** ein Schlüssel steht als
`{secret: name}`, der Name eines Geheimnisses, das der Mandant einmal
hinterlegt hat (`oaap cohort secret set`). Ein Klartextwert in einem Feld,
das nach Zugangsdaten heißt, wird beim Lesen abgelehnt — ebenso `..` im
Saat-Pfad, eine Quelle außerhalb der Vorlage, die Rolle `server_admin` und
zu lange zusammengesetzte Namen; alle Fehler auf einmal.

**Vor dem ersten Start** liegen Konfiguration, Saat (`destinations.json`,
`SAPUILandscape.xml`, Arbeitsbereich) und Material im Platz, damit die App
sie beim **ersten** Lauf findet; Grenzen (2.18) und Sichtbarkeit stehen
schon im ersten Register-Eintrag. Die Saat überschreibt nie, was der
Teilnehmer geändert hat — nur `reset` ersetzt. Wo etwas hingeschrieben
wird, bleibt es unter dem Speicher der Instanz, auch über einen Link, den
der Teilnehmer dort angelegt hat, kommt keine Saat hinaus.

**Das Handout** entsteht einmal: exklusiv angelegt, `0600`, **nicht im
Vorlagenverzeichnis** (das ist ein Repository), **vor** dem ersten
Benutzer und Zeile für Zeile. Scheitert die Installation eines Platzes,
steht sein Passwort trotzdem drin — es existiert sonst nirgends. Ein
zweiter Aufruf verweigert und nennt `oaap user password`.

**Idempotent:** `create` auf eine halbe Kohorte macht sie fertig — aus der
Vorlage, mit der sie *begonnen* wurde (der Knoten speichert eine Kopie) —
und nennt, was schon da war; auf eine fertige lehnt es ab. Was nichts
kostet, prüft der Befehl zuerst: fehlendes Geheimnis, ein Termin in der
Vergangenheit, ein unbrauchbarer Handout-Pfad stoppen den Lauf, **bevor**
ein Benutzer entsteht.

**Termine sind Daten:** mit `lifetime.ends` bekommt jeder Benutzer
`deactivate_at` und `delete_at`; gehandelt wird darauf erst in Stufe 4,
und **nie** auf eine Instanz (RFC-0030 D4). Löschen nennt, was gelöscht
wird, und verlangt den Namen (oder `--yes`); ohne Terminal verweigert es.

**Grenze dieser Stufe:** die Kommandozeile handelt mit Knotenvollmacht
(wie `user add`); „der Mandant kommt vom Handelnden“ greift in Stufe 2.

## Deutsche Zusammenfassung (2.19, v0.2.34 — der tägliche Lauf der Kohorte)

`oaap cohort sweep` läuft einmal täglich (Zeitgeber `oaap-cohort-sweep`,
04:40, holt einen verpassten Tag nach) und tut genau drei Dinge. **Am Tag
nach `ends`** werden die Instanzen der Kohorte **gestoppt** — einmal
(vermerkt), ohne etwas zu löschen; startet der Ausbilder sie wieder, wird er
nicht überstimmt. Wessen **`deactivate_at`** gekommen ist, wird
**deaktiviert** (das Datum ist damit verbraucht; eine Reaktivierung von
Hand gilt). Wessen **`delete_at`** gekommen ist, wird **gelöscht** — aber
nur, wenn sein Platz **keine Instanz** mehr hat; sonst wartet der Termin,
und das Protokoll sagt es einmal („wartet auf Entfernen“). Verweigert die
Identität die Löschung (`server_admin`, letzter `tenant_admin`, gültiger
API-Schlüssel), steht der Grund einmal im Protokoll und jeden Morgen auf dem
Bildschirm. Jeder Schritt ist ein Protokolleintrag (`cohort.end`,
`cohort.sweep`, Handelnder „cohort sweep“). `--dry-run` zeigt, was geschähe.
**Kein Termin löscht je eine Instanz oder ihren Speicher** (RFC-0030 D4).

## Deutsche Zusammenfassung (2.19, v0.2.35 — `oaap cohort extend`)

`oaap cohort extend <Kohorte> <Datum>` schiebt `lifetime.ends` im
gespeicherten Template **nach hinten** (ein früheres oder gleiches Datum wird
abgelehnt) und zieht die Termine der Teilnehmer mit — aber nur die, die noch
der berechnete Termin sind; ein von Hand gesetztes Datum bleibt, und der
Befehl nennt es. Der Vermerk „beendet“ wird vergessen, damit der tägliche Lauf
die Kohorte am neuen Ende wieder stoppt. Der Befehl **startet nichts und
reaktiviert niemanden** — das bleibt Sache des Ausbilders (er verweist auf
`oaap cohort start`). Liegt ein neuer Termin nicht in der Zukunft, wird
abgelehnt. Protokolleintrag `cohort.extend`; `--dry-run` ändert nichts.

## Deutsche Zusammenfassung (2.20, v0.2.39 — gemeinsamer Speicher je Dienst, Manifest 0.7)

Ein Dienst darf im Manifest erklären, wie groß sein `/dev/shm` sein muss
(`shm: 1g`). Docker gibt jedem Container 64 MB; Chromium und alles darauf
(Browser, VS Code, Electron-Apps wie Claude Desktop) legen dort die Bilder
ihrer Renderer ab und stürzen ab, wenn es voll ist — nach Minuten, nicht
beim Start. Der **Desktop im Browser** (oaap-lab, 14.10.2026) ist die erste
App, die ohne mehr nicht läuft; das Brandeis-Projekt, aus dem er stammt,
setzt 1 GB in der Compose.

**Eigenschaft der App, nicht Grenze des Betreibers:** `resources` (2.18) ist,
was der Knoten einer Instanz *erlaubt*; `shm` ist, was der Dienst *braucht*,
und das weiß sein Autor. Darum steht es im Manifest, wird beim Installieren
im Dienst-Eintrag des Registers vermerkt und von der **einen** Funktion, die
Container baut, bei jeder (Neu-)Erzeugung durch jede Tür als `--shm-size`
mitgegeben — wie Image und Port des Dienstes. Der Betreiber setzt es nicht.

**Werte:** `<n>m` oder `<n>g`, mindestens `64m`; eine nackte Zahl wird bei der
Manifest-Prüfung abgelehnt (Docker läse Bytes). Der gespeicherte Wert wird beim
Bauen **erneut** geprüft; ein handbearbeiteter Eintrag, der nicht mehr lesbar
ist, ergibt einen Container **ohne** das Flag statt eines gescheiterten
`docker run`. `/dev/shm` zählt zur Speichergrenze der Instanz (3g mit 1g shm
lassen den Prozessen 2 GB); die Summe auf der Gesundheitsseite ändert sich
nicht. **Keine Vorgabe:** ohne `shm` ändert sich nichts, auch nicht für
bestehende Instanzen, bis sie aus einem Manifest mit dem Feld neu ausgerollt
werden. Konformitätstest 56.

## Deutsche Zusammenfassung (2.22, v0.2.41 — Standby und Wartungsmodus, RFC-0059 Stufe 1)

Eine Instanz kann **schlafen gelegt** werden (`oaap app standby`): Container
gestoppt, Daten, Netz, Route und Benutzer bleiben. Der Zustand steht am
Instanz-Eintrag, nicht im Container; deshalb legt **jede** Stelle, die
Container erzeugt (Konfiguration speichern, Neustart, Redeploy, Update), eine
schlafende Instanz nur an und startet sie nicht. `oaap app wake` startet sie,
wartet auf die erste HTTP-Antwort und gibt dann die Adresse zurück.

Solange sie schläft, zeigt **jede** Route die Weckseite (503, hinter der
Anmeldung der Route). Wer die Instanz öffnen darf, weckt sie per Klick; eine
öffentliche Route und ein bloßes Abrufen wecken nie. Verloren geht beim
Aufwecken nicht die Datei, sondern das laufende Programm (offene Fenster).

**Wartungsmodus** (`oaap app maintenance ... on|off --message`): die Instanz
läuft weiter, aber nur Server- und Mandanten-Verwalter kommen durch; alle
anderen — auch Anonyme und Maschinen — bekommen 503 mit dem eingestellten Text.
`oaap status` zählt schlafende Instanzen nicht als Ausfall. Nicht in dieser
Stufe: Portal-Knöpfe, automatischer Standby, Aufwecken nach Leerlauf,
`standby_after` in der Kohorten-Vorlage. Konformitätstest 58.

## Deutsche Zusammenfassung (2.21, v0.2.40 — geteilte Ordner und Trainer-Plätze, RFC-0058)

Eine Kohorte kann Ordner haben, die **ihr** gehören und in mehrere Instanzen
eingehängt werden: `shared_storage` mit Name, Mountpunkt, `access: rw|ro` und
optional `source:` (Anfangsinhalt). Dazu `trainers: N` (Plätze `t01` …, höchstens
9). Teilnehmer bekommen jeden Ordner mit dem Zugriff der Vorlage, Trainer immer
lesend und schreibend, sehen alle Plätze der Kohorte und sind keine
Mandanten-Verwalter.

Die Ordner liegen **außerhalb** von `tenants/` (`<data>/cohorts/<tenant>/<kohorte>/shared/`)
und damit in keiner Sicherung; der `export` nimmt den aktuellen Inhalt als
`shared-content/` mit, `remove --purge` nennt sie und löscht sie mit der
Kohorte. Der Mount steht als `shared_mounts` im Instanz-Eintrag, übersteht ein
Neu-Ausrollen und wird an der einen Stelle gebaut, die Container erzeugt. Er
ersetzt einen eigenen Speicher auf demselben Mountpunkt. `material update`
tauscht den **Inhalt**, nie das Verzeichnis (Inode-Falle des Bind-Mounts) —
nicht atomar. Verknüpfungen, die ein Teilnehmer dort anlegt, folgt die Plattform
nie, auch nicht während des Kopierens (0.2.117). Eine Generalprobe bekommt den Mount nie. Konformitätstest 57.

**Außerdem:** `oaap cohort create --dry-run` prüft alles und zeigt Plätze, Apps,
Ordner und Ausgabedatei, legt aber **nichts** an (vorher legte es wirklich an).

## Deutsche Zusammenfassung (2.23, v0.2.42 — Tunnel in einem Container, Manifest 0.8, RFC-0060 Stufe 0)

Ein Dienst darf im Manifest `tun: true` erklären. Sein Container bekommt
dann genau zwei Dinge: das Gerät `/dev/net/tun` und das Recht `NET_ADMIN`
(Routen, Adressen, Paketfilter **im eigenen Netz-Namensraum** ändern) —
kein `--privileged`, kein Host-Netz, nichts am Wirt, und andere Dienste
derselben App bekommen nichts. Gebaut wie `shm` (2.20): bei der
Installation im Dienst-Eintrag vermerkt, von der einen Funktion, die
Container baut, bei jeder (Neu-)Erzeugung durch jede Tür mitgegeben; ein
handbearbeiteter Eintrag ergibt einen Container **ohne** das Recht, nie
einen kaputten `docker run`.

**Die Frage stellt nur der Betreiber** (D2): Eine Installation, die einem
Dienst das Recht zum ersten Mal gäbe, hält an, **bevor etwas gebaut
wird**, und sagt, was die App dann kann — außer mit `oaap app install …
--confirm-tun`. Bestätigen kann nur die Kommandozeile des Knotens, also
ein `server_admin`; Store, Portal, Deploy-Hook, hochgeladenes Paket,
Kohorte und Profil werden beim ersten Mal abgewiesen. Ein Redeploy einer
Instanz, deren Dienst das Recht schon hat, fragt nicht erneut. **Eine
Generalprobe bekommt es nie** (D6) und wird auch nicht gefragt. Ohne Feld
ändert sich nichts. Die Bestätigung im Portal kommt erst mit Stufe 4.

## Deutsche Zusammenfassung (2.4, v0.2.43 — `/auth/` und `/platform/` gehören der Plattform, RFC-0061 §3.0)

Auf jeder Adresse einer Instanz beantwortet das Gateway `/auth/…` und seit
0.1.199 auch `/platform/…` selbst (das Feedback-Script und sein
beglaubigter Weg, siehe `oaap.core.gateway` 0.2.16). Eine App-Route dort
wäre erklärt und nie erreichbar. Deshalb lehnt die Installation ein
Manifest ab, das eine Route `/auth`, `/platform` oder darunter erklärt.
`/authors` oder `/platformx` liegen nicht darunter und bleiben erlaubt.
Keine App im Katalog war betroffen (geprüft am 16.10.).

## Deutsche Zusammenfassung (2.24, v0.2.44 — Vorgänge aus dem Backend einer App, Manifest 0.9, RFC-0061 §3.2)

Eine App darf im Manifest `cases: {submit: true}` erklären. Dann bekommt
ihre Instanz zwei Variablen der Plattform:

- `OAAP_CASES_KEY`: einen Schlüssel ihres Maschinenprinzipals,
- `OAAP_CASES_URL`: die Adresse `/platform/cases/submit` auf ihrem
  **eigenen** Gateway-Port.

Der Schlüssel öffnet genau diese eine Tür dieser einen Instanz, weder
ihre Seiten noch die Tür einer anderen App. Die Herkunft setzt das
Gateway. „Im Namen von“ ist eine Angabe der App und wird auch so
gespeichert.

Wie die anderen Instanzschlüssel wird er einmal ausgestellt, nie für eine
Generalprobe, und beim Entfernen nicht zurückgezogen. Diese Lücke haben
alle drei Schlüssel gemeinsam.

## Deutsche Zusammenfassung (2.25, v0.2.45 — Plattform-Schlüssel folgen der Instanz, RFC-0062)

Die Schlüssel, die die Plattform einer Instanz ausstellt (Zwilling,
Fachrechte, Verwaltung, Vorgänge), gehören dem Prinzipal
`instance:<Name>`. Weil Identity und Zwilling die Instanz an diesem
Namen erkennen, dürfen sie ihre Instanz nicht überleben:

- **Entfernen**, mit und ohne `--purge`: Die Schlüssel werden entzogen,
  Prinzipal und Fachrechte-Eintrag gelöscht. Die aufbewahrte
  `instance.env` verliert die Schlüssel, eine Neuinstallation bekommt
  frische.
- **Umbenennen**: Die Schlüssel werden unter dem neuen Namen neu
  ausgestellt, das Verwaltungsrecht bleibt.
- **Erneuern**: Was in 30 Tagen abläuft oder nicht mehr angenommen
  wird, ersetzt ein Timer um 04:30. Die Instanz wird dafür einmal neu
  erzeugt; eine schlafende nicht, denn das Aufwachen erzeugt sie
  ohnehin neu.
- **Altlasten**: Ein Update-Schritt räumt Schlüssel und Einträge von
  Instanzen ab, die es nicht mehr gibt.

## Deutsche Zusammenfassung (2.26, v0.2.46 — Freigaben von Platten, RFC-0063)

Eine Instanz mit Freigaben (`oaap.data.disks` 0.1) bekommt genau eine
zusätzliche Einhängung: ihren eigenen Freigabe-Ordner, nach
`/oaap/disks`, mit `rslave`. Darin erscheint je Freigabe ein Ordner,
nur lesbar, außer die Freigabe sagt `rw`. Freigaben kommen und gehen,
ohne dass die Instanz neu startet.

- **Was die App nicht sieht:** keine Platte, kein Archiv, nichts sonst
  vom Host.
- **Startregel:** Fehlt eine Pflicht-Freigabe, wird die Instanz nicht
  neu erzeugt. Das wird geprüft, bevor der alte Container entfernt wird.
  `wake` fragt dieselbe Regel.
- **Generalprobe:** bekommt nichts.
- **Redeploy:** behält die Freigaben. Beim Entfernen der Instanz
  verschwindet ihr Freigabe-Ordner.
- **Nach einem Neustart** startet Docker die App, bevor die Platten
  offen sind. Bis dahin sind die Platzhalter leer und schreibgeschützt.

## Deutsche Zusammenfassung (2.32, v0.2.53 — MCP-Quellen, Manifest 0.11, RFC-0073 Stufe 1)

Eine App, die MCP spricht, erklärt **eine** Tür: `mcp: {path: /mcp}`. Der Pfad
muss unter einer ihrer eigenen Routen liegen, deren Rollen ihn schützen. Die
Plattform merkt sich den Pfad und deutet sonst nichts. `openapi:` ist
reserviert und wird abgewiesen (I-39).

Ein Gateway erklärt `mcp_sources: {read: true}` und bekommt einen Schlüssel,
der nur `/platform/mcp/sources` auf **seiner eigenen** Seite öffnet. Dort steht
die Liste der MCP-Apps **seines Mandanten auf diesem Knoten**, ohne
Generalproben und ohne sich selbst, mit Name, App, Version, Kanal, Pfad und
der Adresse am Plattform-Gateway. Die Liste schreibt der Seitengenerator in
die Seite; kommt, geht oder ändert sich eine Quelle, wird die Seite neu
geschrieben. Der Schlüssel folgt der Instanz wie die anderen
Plattform-Schlüssel (2.25).

## Deutsche Zusammenfassung (2.32.1, v0.2.54 — die MCP-Tür für eine Person, RFC-0073 Stufe 2)

Auf der Seite eines Gateways mit `mcp_sources` steht jetzt für **jede Quelle
der Liste** eine Tür `/platform/mcp/to/<quelle>`. Sie verlangt zwei
Nachweise: den Quellen-Schlüssel des Gateways und, in `X-OAAP-Act-Token`, das
Token der angemeldeten Person, vom Gateway eingetauscht gegen eines für den
Plattform-Client des Realms. identity prüft beides und gibt die sechs
Kopfzeilen **der Person** zurück (Zusicherung an die Quelle adressiert). Die
Rollen der Route, die den MCP-Pfad der Quelle trägt, und ihre
Sichtbarkeitsgruppen gelten für die Person bei jedem Aufruf. Schlüssel und
Act-Token kommen nie bei der App an. Ändert die Quelle Rollen oder
Sichtbarkeit, wird die Seite des Gateways neu geschrieben. Die Liste nennt die
Tür im Feld `door`.

## Deutsche Zusammenfassung (2.32.2, v0.2.55 — Anmeldedaten eines Gateways, RFC-0073 Stufe 3)

Hat ein Konnektor die Clients eines Gateways angelegt, bekommt die Instanz fünf
weitere Plattform-Variablen: Issuer, Gateway-Client, dessen Geheimnis,
Anmelde-Client und Plattform-Client des Mandanten (`OAAP_MCP_IDP_*`). Nur auf
Anforderung (`oaap idp mcp` oder Knopf), nie bei der Installation, nie für eine
Generalprobe. Eine Neuinstallation behält sie; ohne `mcp_sources`, beim
Abschalten und beim Entfernen verschwinden sie. Im Register steht `mcp_idp` (ohne
Geheimnis), das Portal liest es. Eine App nimmt die Werte als Vorgabe; was ein
Betreiber selbst gesetzt hat, gewinnt.

## Deutsche Zusammenfassung (2.32.3, v0.2.56 — ein Chat an den Gateways seines Mandanten, Manifest 0.12, RFC-0074 Stufe 1)

Eine App, die als die Person handelt, die mit ihr spricht, erklärt
`mcp_client: {use: true}` (Manifest 0.12). Sie bekommt `OAAP_MCP_CLIENT_KEY`
(beschränkt auf `oaap.mcp.client:<name>`) und `OAAP_MCP_CLIENT_URL`. Auf ihrer
**eigenen** Seite stehen dann die Liste `/platform/mcp/gateways` (die Gateways
ihres Mandanten auf diesem Knoten) und je Gateway eine Tür
`/platform/mcp/via/<gateway>/<sicht>`. An der Tür legt die App ihren Schlüssel
und die Zusicherung der Person vor (unverändert kopiert); Identity prüft beides
und gibt dem Gateway die Kopfzeilen der Person mit einer neuen Zusicherung an
das Gateway. Den Namen des Chats setzt die Tür selbst. Die Tür von 2.32.1
nimmt jetzt auch die Act-Zusicherung weg. Blockformat 7: kommt oder geht ein
Gateway, wird die Seite des Chats neu geschrieben. Keine Generalprobe, nichts
im Wartungsmodus.

## Deutsche Zusammenfassung (0.2.57 — zweite Herkunft für Ansichten, Manifest 0.13)

Eine App mit `ui_sandbox: {path}` bekommt zu jeder automatischen Adresse eine
zweite: `<instanz>--ui.<rest>`. Dort reicht die Plattform nur den genannten Pfad
durch, ohne Anmeldung, ohne Cookie, ohne Identitäts-Kopfzeilen und ohne
`Set-Cookie`; einbetten dürfen die Seite nur die eigenen Adressen der Instanz.
Die App erfährt die Adresse als `OAAP_UI_SANDBOX_ORIGINS`. Die Endung `--ui` ist
für Instanznamen reserviert. Gedacht für den Sandbox-Proxy des Chats (MCP Apps,
RFC-0075).

## Deutsche Zusammenfassung (0.2.58, I-43 — die Rahmenregel auf jedem Weg)

Bisher verglich der Knoten nur ein **ZIP-Paket** mit dem, was eine Instanz
schon darf. Eine Installation aus einem **Verzeichnis** oder von einer
**Git-Adresse** (auch über eine Git-Quelle im Store) erweiterte eine
Produktiv-Instanz ohne ein Wort, zum Beispiel um eine öffentliche Route.
Jetzt gilt überall dieselbe Regel: Bei Produktion wird die Erweiterung
angezeigt und muss bestätigt werden, bei Test wird sie angezeigt. Kommt der
Auftrag aus dem Portal, steht die Erweiterung in der Meldung, die das Portal
zeigt. Eine Ablehnung sagt, was man dort tun kann: eine Test-Instanz
aktualisieren und übernehmen (die Übernahme fragt), oder an der Maschine
mit `--confirm` bestätigen.

## Deutsche Zusammenfassung (0.2.60, RFC-0071 §16 und I-43)

**Bauen mit Korrekturen.** Spielt ein Dockerfile beim Bau die Korrekturen der
Distribution ein (`apt-get upgrade` u. ä.), baut der Knoten es auf jedem Weg ohne
Zwischenspeicher — sonst nähme Docker die Zeile aus einem früheren Bau, und die
Korrekturen kämen nie an. Bringt ein Neubau keine neuen Pakete, bleibt das laufende
Abbild. Das verträgt sich mit `care.rebuild: self`: Debians Pakete sind die Basis.

**Der Haken im Portal (I-43).** Erweitert ein Store-Update eine Produktiv-Instanz,
fragt das Portal mit einem Haken unter der Liste der Erweiterungen. Der Haken trägt
einen Fingerabdruck genau dieser Liste; bringt ein neueres Paket etwas anderes mit,
fragt der Knoten noch einmal. An der Maschine bleibt es bei `--confirm`.

**Nebenbei behoben (beim Messen gefunden).** Seit 0.2.58 prüfte der Verzeichnisweg
den Rahmen innerhalb des ZIP-Schritts ein zweites Mal, ohne die schon gegebene
Bestätigung — eine bestätigte Übernahme nach Produktiv mit Erweiterung scheiterte
dadurch. Jetzt prüft jeder Weg genau einmal.

**Übernahme aus Git (2.14.1).** Eine Test-Instanz aus Git mit festgehaltenem Commit
lässt sich jetzt nach Produktiv übernehmen: Der Knoten holt genau diesen Commit und
installiert ihn produktiv. Bisher ging das nur für hochgeladene Pakete — eine
Store-App mit Test-Instanz ließ sich dadurch gar nicht aktualisieren (vorgaenge).

## Deutsche Zusammenfassung (Nachtrag 0.2.62)

Ein Konfigurationswert darf jetzt `file: true` erklären. Dann ist er eine
Datei, etwa die `.ovpn`-Datei eines VPN. Das Portal bietet dafür einen
Datei-Upload an und speichert den Inhalt als eine base64-Zeile; die App
dekodiert ihn. Und ein Tunnel (`tun`) lässt sich jetzt auch im Store
bestätigen, mit einem Häkchen des Server-Admins, nicht mehr nur an der
Kommandozeile.

**0.2.67 (RFC-0073 §16):** Neben jeder Tür von Verfahren I trägt die Seite
eines Gateways eine Erkundungs-Tür `/platform/mcp/discover/<quelle>`. Caddy
gibt den Inhalt der Anfrage als Kopfzeile an identity, die App bekommt genau
dieselben Bytes. Durch diese Tür gehen nur die Listen, nie ein Aufruf.

## Deutsche Zusammenfassung (Nachtrag 0.2.70)

Jede Instanz bekommt **`OAAP_IDENTITY_HEADERS`**: die Kopfzeilen, die diese
Plattform setzt und überall sonst entfernt. Eine App glaubt einer
Identitäts-Kopfzeile nur, wenn sie dort steht. Eine Plattform vor 0.1.307
hätte `X-OAAP-User-Idp` von einem Client durchgelassen.

## Deutsche Zusammenfassung (Nachtrag 0.2.73)

Docker hat ab Werk Platz für etwa 31 Netze. OAAP legt je Instanz ein
Netz an, dazu je Verknüpfung eins. Auf oaapx01 war am 19.11. bei 33
Netzen Schluss: Die nächste Installation scheiterte. Die Plattform
ändert dafür **nicht** die knotenweite Docker-Einstellung und startet
Docker nicht neu, denn ein Knoten darf fremde Container tragen, und ein
Neustart hält alle Apps an. Stattdessen bekommt jedes neue Instanz- und
Verknüpfungsnetz beim Anlegen ein eigenes kleines Teilnetz: das erste
freie `/26` (62 Adressen) aus `172.16.0.0/16`. „Frei“ heißt: Es
überschneidet sich mit keinem Docker-Netz, keiner Adresse und keiner
Route des Rechners. Das reicht für 1024 Netze. Bestehende Netze bleiben,
wie sie sind.

## Deutsche Zusammenfassung (Nachtrag 0.2.74 — die Einrichtungstür nennt ihre Einträge)

Die Einrichtungstür einer App hat eine Lesefrage: `GET ?kind=…` ohne id
nennt, was die App von dieser Art hat -- Kennung, kurzer Titel, Ampel,
nie ein Zugang, Schlüssel oder eine Adresse. Daraus wählt ein Rezept
(RFC-0109) etwa den Modellnamen, statt ihn eintippen zu lassen.

## Deutsche Zusammenfassung (0.2.75 — ein Store-Update geht nie zurück)

Bietet der Store eine ältere Version an, als eine Instanz schon hat (etwa
eine Test-Instanz, die der Deploy-Hook weitergebracht hat), zeigt die
Store-Seite „neuer als der Store“ statt eines Knopfs „aktualisieren“, und
der Knoten lehnt ein solches Update auf jedem Weg aus dem Store ab, auch
im Testkanal. Zurückgehen bleibt ein bewusster Rückbau.

## Deutsche Zusammenfassung (2.32.6, v0.2.77 — fremder Inhalt, Manifest 0.19, RFC-0116 Stufe 2)

Eine App sagt mit `mcp_content: {untrusted: true}`, dass ihre MCP-Tür
fremden Inhalt liefert, etwa Webseiten. Die Plattform merkt sich das im
Register und nennt es in der Quellenliste als `untrusted_content: true`.
Das MCP-Gateway schlägt daraufhin die Markierung vor, die die Quelle in
rein lesenden Sichten hält; entscheiden tut der Betreiber. Der Eintrag ist
ein eigener Block und kein Schlüssel unter `mcp:`, weil ältere Knoten
unbekannte Schlüssel dort ablehnen, unbekannte Blöcke aber überlesen.

## Deutsche Zusammenfassung (2.39, v0.2.78 — der Rezeptlauf nennt sich, RFC-0117 Stufe 2)

Ein Rezeptlauf schickt der Einrichtungstür zusätzlich `X-OAAP-Setup-Recipe:
<id>@<hauptversion>`. Eine Kopfzeile statt eines Felds, weil eine App eine
unbekannte Kopfzeile überliest, ein unbekanntes Feld aber ablehnen würde.

## Deutsche Zusammenfassung (2.12, v0.2.88 — kein alter Container nach einem Formwechsel)

Bekommt eine App in einer neuen Version einen zweiten Dienst (oder verliert
einen, oder einer heißt anders), heißen ihre Container anders: aus
`oaap-app-<instanz>` wird `oaap-app-<instanz>-web`. Bisher blieb der alte
Container dabei laufen – gemessen am 24.11. mit Forgejo: zwei Forgejo-Prozesse
auf derselben Datenbank. Jetzt entfernt der Knoten vor dem Anlegen der neuen
Container jeden, den das Register kannte und die neue Form nicht mehr nennt.
Die Daten bleiben, wo sie sind; nur der Container geht.

Außerdem baut eine Version mit Build-Metadaten wie `15.0.11+oaap.1` (ein
Paket einer Upstream-Version): Docker erlaubt kein `+` im Tag, das Image heißt
deshalb `…:15.0.11_oaap.1`. Für die Reihenfolge zählt der Teil nach `+` nicht –
`15.0.11+oaap.1` gilt nie als älter als `15.0.11`.

## Deutsche Zusammenfassung (2.32.7, v0.2.87 — Ablagen-Konnektor, Manifest 0.23)

Eine App sagt im Manifest mit `mcp_store: {kind: bookstack}`, dass ihre
MCP-Tür ein Ablagen-Konnektor dieser Art ist. Der Knoten prüft nur die
Form (kleine Buchstaben, 2 bis 24 Zeichen); welche Arten es gibt, weiß das
MCP-Gateway, deshalb braucht eine neue Art kein Plattform-Update. Das
Register merkt die Art, die Quellenliste nennt sie als `store_kind`, und das
Portal bietet an der Instanz „Für den Chat freigeben“ an. Eigener Block wie
`mcp_content`: Knoten vor 0.23 überlesen ihn.

## Deutsche Zusammenfassung (2.32.9, v0.2.104 — Signal „gesichert bis“, Manifest 0.35)

Mit `backup: {covered: data}` bittet eine App um die Zeit ihrer letzten
Sicherung. Die Plattform schreibt sie nach jedem erfolgreichen Archiv in den
genannten Speicher (`oaap.data.backup` 2.10). Knoten vor 0.35 überlesen den
Block; die App muss ihre Daten dann als nicht gesichert behandeln.

## Deutsche Zusammenfassung (2.32.8, v0.2.103 — Werkzeugliste für das Gateway, Manifest 0.34)

Mit `mcp_catalog: {roles: [user]}` öffnet eine App ihre Werkzeugliste für die
Maschinenkennung des MCP-Gateways ihres Mandanten. Die Erkundungs-Tür fragt
dann die Rollen der Route oder diese Rollen; Aufrufe laufen weiter als Person
mit den Rollen der Route. Nur neben einer MCP-Tür, nie `public` oder
`server_admin`; Knoten vor 0.34 überlesen den Block. Anlass: Die
Flottenansicht (Route admin/support) gab dem Gateway 403 (RFC-0073 D15a).

## Deutsche Zusammenfassung (2.8.1, v0.2.90 — `OAAP_INSTANCE_NAMES` immer mit https)

`OAAP_INSTANCE_NAMES` nennt die Adressen einer Instanz jetzt immer mit
`https://`, auch auf einem Knoten hinter einer Kante. Bisher stand dort
`http://`, weil der Knoten selbst unverschlüsselt bedient — Besucher,
Suchmaschinen und Links erreichen die Adresse aber über https, denn die
Kante beendet TLS. Jede App, die ihre Adresse veröffentlicht, musste das
zurückrechnen; der Webseiten-Starter schrieb `http://` in Sitemap und
Canonical-Link (Befund aus I-81). Apps, die die alte Form umrechnen, laufen
unverändert weiter. Laufende Container erfahren es beim nächsten Neustart.

## Deutsche Zusammenfassung (2.44, v0.2.91 — Kurzlinks über die Plattform, Manifest 0.24)

Eine App erklärt `shortlinks: {create: true}` und bekommt einen Schlüssel
für ihre eigene Tür `/platform/shortlinks`. Hinter der Tür spricht das
Gateway selbst mit dem Kurzlinkdienst des Mandanten, als
`platform:shortlinks`, und nennt die App als Quelle. Der Dienst trägt sie
als Besitzer jedes Links ein und zeigt ihr nur ihre eigenen. Eine App
bietet den Dienst mit `provides: [shortlinks]` an; welcher es ist,
bestimmt der Mandant. Ohne Dienst antwortet die Tür 404.

Seit 0.2.119: Was der Dienst antwortet, hat Grenzen (eine Zeit für die ganze
Antwort, Zahlen bis 10^12, 2.000 Kampagnen, 16 Ebenen). Ein Mandant mit einem
fehlerhaften Dienst hält Übersicht, Lagebild und Bericht der anderen nicht auf.

## Deutsche Zusammenfassung (2.45, v0.2.92 — wo man hineinkommt, Manifest 0.25)

Eine App sagt mit `open`, wo man aus dem Portal hineinkommt: eine Liste von
Pfaden mit Rollen. Das Portal nimmt den ersten Eintrag, dessen Rollen
passen; ein Eintrag ohne Rollen gilt für alle. Kachel und Instanzliste
öffnen dort. Anlass: Beim Wegweiser ist `/` die Weiterleitung für die Welt
und zeigt ohne Kurzlink nichts; jetzt landen Verwalter in `/admin`, alle
anderen in `/manage`. Das ist nur Anzeige; das Gateway prüft jede Anfrage
wie bisher nach den Routen.

## Deutsche Zusammenfassung (2.47, v0.2.95 — Rechte je Instanz, Manifest 0.28)

Ein allgemeines Integrationspaket wie Node-RED kann im Manifest nicht
sagen, welche Zwillings-Typen und Ereignisse jede seiner Instanzen braucht.
Mit `instance_rights: {twin: true, events: true}` sagt es: Der Mandant
vergibt sie je Instanz. Die Deklaration allein gibt nichts. Vergeben darf
der Mandanten-Admin im Portal und der Betreiber mit `oaap app rights`.
Arten: einen Typ lesen oder schreiben (schreiben wie ein
Integrations-Client, als Eigentümer der eigenen Objekte), einen eigenen
Ereignistyp unter `app.<app>.<instanz>.` senden und einen Typ empfangen
(fremde Typen brauchen weiter die Freigabe mit `oaap events grant`). Die
Vergaben stehen im Register unter `granted` und überleben jede Installation.
Die erste Vergabe erzeugt den nötigen Schlüssel, und der Container startet
neu. Ein Entzug wirkt sofort. Jede Vergabe steht im Audit-Log, nie in einer
Probe-Instanz.

## Deutsche Zusammenfassung (0.2.96 — Schreib-Vergabe mit Gruppe, D11)

Jörg hat D11 entschieden: Eine Schreib-Vergabe nennt auch die Gruppe, etwa
`oaap app rights inv1-flows grant write StockArticle --group sortiment.article`.
Die Plattform prüft, dass die Gruppe zum Typ gehört, und schreibt sie an die
Bindung der Instanz. Der Zwilling nimmt von dieser Instanz genau diese Gruppe
an. Eine Gruppe gehört weiter dem, der sie angelegt hat: Node-RED legt eigene
Objekte an, überschreibt aber nie die Gruppen des Sortiments.

## Deutsche Zusammenfassung (2.51, v0.2.100 — die eigene API einer App als Angebot, Manifest 0.30)

Eine App kann im Manifest einen Abschnitt `apis` erklären: höchstens vier Einträge mit Name, Titel,
Pfad-Präfix und optional einer OpenAPI-Datei im Paket. Das Präfix muss unter einer Route mit
Anmeldung liegen, nie unter `public` oder `may_be_public`, und zwei Präfixe dürfen sich nicht
überschneiden. Beim Installieren kopiert der Knoten die OpenAPI-Datei für das Portal. Er folgt dabei
keinem Link, und eine ungültige Datei nennt er, statt sie zu kopieren. Die Präfixe sind das, was
der Schlüssel eines Abos erreicht (Identity 2.18). Die MCP-Tür der App kann ein Abo zusätzlich
wählen. `openapi` als oberster Schlüssel bleibt für I-39 reserviert (RFC-0147 §11).

## Deutsche Zusammenfassung (2.52, v0.2.101 — Aufrufe ohne Person, Manifest 0.31)

Ein Dienst kann mit `calls: /<pfad>` einen Pfad freigeben, unter dem andere
Apps desselben Mandanten ihn ohne Person rufen, über eine Destination
`app:<instanz>`. Erlaubt ist ein einfacher Pfad, nie `/` und nie `..`. Die
Plattform merkt sich den Pfad beim Installieren; ältere Knoten übergehen den
Schlüssel. Unter dem Pfad darf nichts liegen, das eine Person braucht.

## Deutsche Zusammenfassung (2.32.10, v0.2.105 — Ansichten für Bildschirme, Manifest 0.36)

Mit `display` sagt eine App, welche Adressen ein Bildschirm ohne Anmeldung zeigen darf und wo eine Person die Ansicht auswählt.
Alles, was die Ansicht lädt, auch Skripte, muss unter ihrer Adresse liegen. Eine App ohne den Block hat keine Ansichten für
Bildschirme. Ältere Knoten übergehen ihn.

## Deutsche Zusammenfassung (2.54, v0.2.106 — MQTT für Apps, Manifest 0.37)

Mit `mqtt: true` bekommt jede Instanz einer App einen eigenen Themenbaum am Broker des Knotens, dazu Schlüssel und Weg in
ihrer Umgebung. Niemand tippt etwas ein, kein Port geht auf. In den Baum einer anderen Instanz desselben Mandanten kommt
eine Instanz nur mit einer Freigabe, ganz oder für einen Teil, lesend oder schreibend. Ändert sich eine Freigabe, startet
die Instanz einmal neu. Der Schlüssel läuft nicht ab und endet mit der Instanz; dabei werden auch die abgelegten Nachrichten
gelöscht. Eine Generalprobe bekommt nichts davon. Fehlt dem Knoten das Profil `broker`, sagt es die Installation.
Dienste im Manifest dürfen nicht mehr wie Dienste der Plattform heißen.

## Deutsche Zusammenfassung (2.55, v0.2.107 — Inhalte und Einrichtung einer App, Manifest 0.38)

Eine App darf Inhalte für andere Apps mitbringen, zum Beispiel einen Flow für Node-RED, und dazu ein Rezept, das alles
einrichtet. Welche Inhaltstypen es gibt, sagt die App, die sie annimmt. Der Knoten kopiert die Dateien je Mandant und prüft
nur Kopf, Größe (höchstens 1 MB) und Geheimnisse; ungültige Dateien fallen weg, mit Grund. Jeder Inhalt gehört beim
Empfänger zu genau der Instanz, aus der er kam. Was ein Mensch geändert hat, wird nie überschrieben: Der Lauf hält an, lässt
es so, oder legt die neue Fassung ausgeschaltet daneben. Wird die App entfernt, bleibt das Eingerichtete stehen.

## Deutsche Zusammenfassung (2.11, 2.14, v0.2.110 — was ein Paket erreichen darf)

- Eine Verbindung zwischen zwei Apps umgeht das Gateway und damit die Anmeldung. Ein Mandanten-Admin darf nur Apps seines
  eigenen Mandanten verbinden. Über die Mandantengrenze darf das nur der Server-Admin. Fremde Apps erscheinen nicht mehr in
  der Auswahl, und ihr Name wird beantwortet wie einer, den es nicht gibt.
- Paketpfad und Bauordner müssen im Paket liegen, auch über Verknüpfungen hinweg.
- Kein Paket darf auf dem Abbild einer installierten App aufbauen, denn darin liegen deren Dateien. Das setzt Docker beim
  Bauen selbst durch; die Prüfung des Textes davor liefert nur die verständliche Meldung.

## Deutsche Zusammenfassung (2.55, v0.2.111 — wie tief ein Inhalt sein darf)

Objekte und Listen eines Inhalts stehen höchstens 50 Ebenen ineinander. Der Knoten prüft das zuerst: Eingerückt geschrieben
wuchs eine kleine, sehr tief verschachtelte Datei sonst auf ein Vielfaches ihrer Größe.

## Deutsche Zusammenfassung (2.55.1, v0.2.112 — zwei Kennungen gehören der Plattform)

Ein eigener Inhalt darf nicht `index` oder `packages` heißen: Unter diesen Namen führt der Knoten seine Listen, und die Datei
hätte eine davon überschrieben. Außerdem hält ein beschädigter Inhalt eines Mandanten die Seite „Einrichten“ der anderen
nicht mehr auf.

## Deutsche Zusammenfassung (2.56, v0.2.113 — gleichzeitige Änderungen)

Mehrere Prozesse ändern das Verzeichnis der Instanzen. Wer speichert, trägt nur
seine eigenen Änderungen in den aktuellen Stand ein; was andere inzwischen
geändert haben, bleibt. Vorher schrieb eine Einspielung nach dem Bau ihre alte
Kopie zurück: Auf dem Testknoten war danach eine Beschränkung auf eine Gruppe
still weg (28.12.2026). Gesperrt wird nur für den kurzen Moment des Speicherns,
niemand wartet auf einen Bau. Ändern zwei denselben Wert, gilt der spätere.
Eine Einstellung holt keine entfernte Instanz zurück, eine Einspielung schon.
Neue Apps reservieren ihren Port vor dem Bau.

## Deutsche Zusammenfassung (2.56.1, v0.2.114 — alle Zustandsdateien des Knotens)

Die Regeln für gleichzeitige Änderungen gelten jetzt für alle Dateien, die
Kommandozeile und Auftragsdienst führen: Mandanten, Ziele samt Zugangsdaten,
Verbindungen, Tore, Gast-Stacks, Benachrichtigungen, Tokens, Einmal-Erlaubnisse
und die Einstellungen einer App. Wer speichert, trägt nur seine eigenen
Änderungen ein. Was ein anderer entfernt hat, bleibt entfernt. Eine unlesbare
Datei gilt nicht als leer: Der Befehl endet mit einer Meldung und schreibt
nichts. Eine Einmal-Erlaubnis wird genau einmal eingelöst, ein Kürzel genau
einmal vergeben.

## Deutsche Zusammenfassung (2.56.1 und 2.56.2, v0.2.116 — Listen, Kursende, Gast-Stacks)

Bei Listen, die wie Schalter wirken (Rechte des Mandanten-Admins, Rechte einer
App, ihre Verbindungen, Zweitnamen und Platten), zählen jetzt beide Änderungen:
Ein entzogenes Recht bleibt entzogen, auch wenn im selben Moment ein anderes
vergeben wird. Eine Gruppenliste bleibt eine einzige Entscheidung, da gilt die
spätere. Der tägliche Lauf sperrt oder löscht niemanden, dessen Termin
inzwischen verschoben wurde. An einem Kurs arbeitet immer nur einer; ein
zweiter Befehl endet nach 30 Sekunden mit einem Hinweis und ändert nichts. Eine
zurückgenommene Freigabe eines Gast-Stacks bleibt zu, auch wenn gerade die
minütliche Heilung läuft.

## Deutsche Zusammenfassung (2.14, v0.2.120 — was ein Paket im Inneren erreicht)

Ein Deploy-Schlüssel darf eine Instanz nur in ihrem bisherigen Rahmen neu
einspielen. Zum Rahmen gehörten bisher Adressen, Rollen der Adressen, Ports und
Speicher, aber nicht die Daten: Ein neues Paket konnte still weitere Objekte
des Zwillings lesen. Jetzt braucht auch das die Zusage eines Menschen, ebenso
neue Ereignisse, neue Plattform-Schlüssel und bei Testinstanzen mehr Rechte für
bestehende Fachrollen. Unveränderte Pakete laufen weiter ohne Rückfrage durch.

## Deutsche Zusammenfassung (0.2.115 — ein Manifest wird gewogen, bevor es gebaut wird)

Wenige Zeilen YAML können sich durch Verweise milliardenfach aufblähen; ein
Paket von 621 Byte kostete 20 Sekunden und 290 MB. Knoten, Marktplatz,
Paketkatalog, Store-Editor und Studio zählen jetzt zuerst, wie groß das
Ausgeschriebene würde, und lehnen Übergroßes mit einem Satz ab. Übliche
Anker in Compose-Dateien bleiben erlaubt (CS 1369).

Ein Containername ersetzt nie den einer anderen App (0.2.118): App-Name und
Dienstname ergeben zusammen den Containernamen, und zwei Paare konnten
denselben ergeben. Der Knoten lehnt das jetzt ab, bevor er baut oder etwas
entfernt. Programme aus einem Image laufen beim Hineinsehen mit Grenzen, und
eine App nennt höchstens 20 Quellen je Modell (CS 1377).

## Deutsche Zusammenfassung (2.25, v0.2.121 — was am Namen einer Instanz hängt)

- Umbenennen (Instanz oder Mandant) nimmt mit: API-Abos, auf die Instanz begrenzte Schlüssel, offene Tickets, Datenrechte,
  Freigaben, Ereignisrechte, Tor-Prozess und Kurzlink-Dienst. Entfernen beendet sie.
- Bevor eine neue Instanz einen Namen bekommt, endet, was dort noch liegt. Geht das nicht, wird nichts installiert.
- Ein Update zählt Überbleibsel nur auf; beendet werden sie mit `oaap app instance-keys clear --name <Name>`.
- Solange eine umbenannte Instanz noch unter dem alten Namen antwortet, ist dieser Name vergeben.

## Deutsche Zusammenfassung (2.25, v0.2.122 — eine neue App ist nicht die Nachfolgerin einer entfernten)

- Liegengebliebene Daten und Einstellungen bekommt nur dieselbe App zurück. Eine andere unter dem alten Namen wird abgelehnt,
  bis ein Administrator die Reste löscht oder ein anderer Name gewählt wird.
- Die Tür der Vorgänge nennt die feste Kennung der Instanz (`X-OAAP-Source-Id`); kein Client kann sie selbst mitschicken.
- Die Quellenliste sagt mit `from_operator`, ob der Betreiber das Paket ausgesucht hat. Die App-Kennung allein beweist nichts.
