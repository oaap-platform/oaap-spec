# oaap.apps.stacks — Guest Stacks: Found, Adopted, Exposed

- **ID:** `oaap.apps.stacks`
- **Version:** 0.6.5 (§11: one name, one site, reference 0.1.591). 0.6.4 (§11: an app of OAAP is never NPM, NPM's data read within bounds, reference 0.1.569). 0.6.3 (§5: no exposure in a network that carries another network's full name, reference 0.1.556)
- **Maturity:** draft. 0.6.2 records RFC-0122 §12 line 10 as measured: a
  database stack restored onto a node that never had it starts with its data
  (§13, 2026-12-07). 0.6.1 opens and closes that remote access from the page
  `/stacks` too (oaap-reference 0.1.455, §12 point 9). 0.6 is RFC-0122 stage 5 in
  part (oaap-reference 0.1.452-0.1.454, §12): mode `hook`, a remote access into one
  network of a stack, the reading tool `gast_stacks`; templates are not built
  (RFC-0122 D17). 0.5 is RFC-0122
  stage 4, what is already there
  (oaap-reference 0.1.450/0.1.451, §11): an existing Portainer registered with a
  token, own names of an exposure, Nginx Proxy Manager read and its ports
  taken over with a way back. 0.4 is RFC-0122 stage 3, the eye (oaap-reference
  0.1.447-0.1.449, §10): state and the matter `stack.down`, image age and
  advisories through the images' reading, the stack in the tenant's twin,
  the weekly report. 0.3 is RFC-0122 stage 2, the backup (oaap-reference
  0.1.445/0.1.446, §9): the backup set, modes `stop` and `live`, both archives,
  `oaap stacks restore`. 0.2 completes RFC-0122 stage 1 (oaap-reference
  0.1.442-0.1.444): the package `portainer` with the Docker socket
  (`oaap.apps.runtime` 2.46), the reading adapter `portainer` (§8), and
  adoption and exposure from the page `/stacks` (§7). 0.1 (0.1.440/0.1.441)
  was the profile, discovery, adoption, exposures, healing, tiles and the
  page as a list. The vulnerability scanner of RFC-0122 §7 (D12) is not
  part of 0.4: the advisories are Debian's, read as for an instance.
- **Based on:** RFC-0122 (D1–D16), RFC-0011 (node profiles), RFC-0008
  (`server_admin`), `oaap.core.gateway` (the site body of an instance, the
  gate), `oaap.core.tenant` (one name space per tenant)

## 1. Purpose

A guest stack is a Compose project on a node that OAAP did not create and
does not keep. The operator keeps it (with Portainer or by hand). OAAP puts
its door in front: a name, a certificate and the tenant's sign-in. OAAP
never writes into a stack (D8). Every tile and page of a guest stack says so
with the mark „Gast-Stack — gepflegt vom Betreiber dieses Knotens, nicht von
der Plattform“.

## 2. The profile

1. A node reads nothing about foreign containers without the profile
   `stacks` (set on the machine, `oaap profile add stacks`). Without it,
   `oaap stacks list` lists nothing and the portal page has nothing to show.
2. The profile cannot be removed while a stack is adopted. Removing it
   deletes the portal's view file (`stacks-view.json`).

## 3. Discovery

1. The contract is `docker inspect` of every container (D7). A container is
   OAAP's own, and never listed, when its compose project is `oaap`, or it
   carries the label `oaap.instance` (every app container since 0.1.440),
   or its name is one the registry records. A name prefix alone never makes
   a container OAAP's.
2. Foreign containers are grouped by `com.docker.compose.project`. Per
   service: container (the first by name when scaled), image, state, health,
   networks, socket mount, ports open on all interfaces. Per stack: named
   volumes, bind mounts.
3. A port open on all interfaces is shown as „OFFEN AM GATEWAY VORBEI“.
4. A foreign container without a compose project is listed as a single and
   cannot be adopted in 0.1.
5. Everything a stack reports is foreign text and is shown as text.
6. (0.4) A container removed between listing and inspecting -- a short
   `docker run --rm`, e.g. of the images' reading -- makes `docker inspect`
   exit 1 while it still prints every other container. The printed list
   counts; only output that is no list is no answer. (Measured 2026-12-05
   on oaap-test: before, every guest stack read „nicht mehr da“ while the
   images were read.) Per service also: exit code, restart count, restart
   policy, run time of a finished container, the volumes it mounts.

## 4. Adoption

1. `oaap stacks adopt <project> --tenant <label> [--title] [--description]`
   gives a found stack exactly one tenant (D4). The record is
   `/var/lib/oaap/stacks.json`.
2. `oaap stacks retire <project>` removes every exposure, the gateway leaves
   the stack's networks, and the record goes. The stack keeps running.

## 5. Exposures

1. `oaap stacks expose <project> --name <n> --service <s> --port <p>
   [--access tenant|roles|public] [--roles ...] [--identity]
   [--confirm-public] [--address <full name>]...` (own names: §11.2).
2. Refused: a service that is not part of the running stack; a service that
   mounts the Docker socket or is Portainer; a service in no network of its
   own (only `bridge`/`host`); `roles` without valid roles (`user`,
   `keyuser`, `admin`, `support`); `public` without `--confirm-public` (D9).
3. The name shares the tenant's name space with its instances: an exposure
   cannot take an instance's name, and an instance cannot take an
   exposure's.
4. The gateway joins the stack's network and routes to the **container
   name in that network** (`<container>.<network>`), never to a name
   another network could also answer to. Refused, and ended by the next
   sweep when it appears later: a network in which a container carries the
   full name of a container elsewhere (`identity.oaap_default`,
   `oaap-app-x.oaap-inst-x`). Ordinary service names such as `portal` or
   `identity` are allowed: nobody asks for them by their short name.
5. The site is written into `guest-stacks.caddy` with the site body of an
   instance (the tenant check, the roles, the host names of the tenant's
   domains). The identity headers `X-OAAP-*` are removed before the stack,
   unless the exposure was made with `--identity`.
6. When the container does not answer, the gateway answers 503 with the
   platform's own text.
7. Every adoption, exposure, removal and retirement is written to the
   tenant's log.

## 6. Healing

The minute sweep (`access sweep`) joins the gateway again to a stack's
network when the stack was redeployed with a new network, and rewrites the
portal's view file. Measured: within one minute, nobody touching OAAP.

## 7. The portal

1. A tile per exposure on the launchpad of the owning tenant, with the
   mark; never on another tenant's launchpad.
2. `/stacks` for the `server_admin` only: found stacks, singles, adopted
   stacks with state (`running` / `partial` / `down` / `gone`) and exposures.
   A tenant admin gets 403.
3. From 0.2 the page adopts a found stack (tenant, title), exposes a service
   of an adopted one (name, service, port, access, roles, identity, the
   second confirmation for `public`), removes an exposure and retires a
   stack (with a tick "wirklich"). The portal hands the request to the host
   as action `stacks`; the host takes the role from the acting person's own
   record, never from the request, and runs the same functions as
   `oaap stacks`, with every check they make.
4. With a connected adapter the page names Portainer's version and, per
   stack, Portainer's id, Git reference and commit, and the number of
   variables.

## 8. The adapter `portainer` (reading)

1. **The package.** `portainer` (Portainer CE, pinned) installs only on a
   node with the profile `stacks` and only with `--confirm-docker-socket`
   (runtime 2.46). Its door is the `server_admin`'s; behind it Portainer
   asks for its own local admin. The first admin is made from the
   instance's generated secret `PORTAINER_ADMIN_PASSWORD` through
   `--admin-password-file` at the first start, so there is no window in
   which someone else could create it (RFC-0122 §1.5 M1). No port is
   published.
2. **Connecting.** `oaap stacks portainer connect <instance>` (root):
   generates the password if it is empty, waits for Portainer, signs in as
   the local admin, turns Portainer's telemetry off, finds the environment
   that is this node's Docker (`unix://`), deletes the token it made
   before (first: a fresh database gives the new token the old number) and
   makes an access token. The token is kept in
   `/var/lib/oaap/data/stacks/portainer.json`, mode 0600, never shown and
   never logged. `status`, `password` (the local admin's, shown to root at
   the machine on purpose, written to the log as shown) and `disconnect`.
3. **Reading.** Every minute with the view: `GET /api/stacks` with the
   token. Per stack of this node's environment: id, name, state, Git (URL,
   reference, path, commit) and the **names** of its variables. A
   variable's value never leaves the adapter. A stack's compose project is
   Portainer's stack name in lower case. Portainer away or refusing is a
   state on the page, not a failure.
4. **The definition.** `oaap stacks definition <project>` prints the
   Compose file Portainer keeps, with the names of the variables.
5. **Adoption** records `adapter: portainer` when Portainer knows the
   stack, else `docker`.
6. **Honest limit.** Portainer's access tokens carry the rights of the user
   who made them; OAAP uses the token for reading only (RFC-0122 §8, until
   stage 5) -- the token itself could write.

## 9. The backup (0.3, RFC-0122 §6)

1. **The backup set.** `oaap stacks backup <project>` shows, per adopted
   stack, the volumes and bind paths Docker reports, ticked or not; with
   `--volume <v>` (repeated), `--path <p>` (repeated), `--mode stop|live`
   or `--none` it sets them (`server_admin`, also from the page). Only
   what the stack itself mounts can be ticked. A path is refused when it
   is `/`, the Docker socket, `/etc`, `/var/lib/docker`, the platform's
   data directory, `/proc`, `/sys`, `/dev`, `/boot`, `/usr`, `/bin`,
   `/sbin`, `/lib`, `/run`, `/var/run`, below one of them, **or above
   one of them** (`/var` holds Docker's data). The record keeps what was
   on offer (`seen`); a volume or path that appears later is **reported,
   not ticked** ("neues Volume, nicht in der Sicherung", D11), a ticked
   one that is gone is reported too. Default mode `stop` (D10). Tenant
   audit `stack.backup-set`.
2. **In the archive.** The node archive carries the adopted stacks of
   every tenant it carries; a tenant archive carries that tenant's. Under
   `tenants/<tenant-id>/stacks/<project>/`:
   - `stack.json`: project, tenant, title, adapter, mode, the volumes and
     paths it holds (a path by its number, `paths/<n>`, with the host path
     it came from), what was ticked and is missing, image and **digest
     per service**, where the definition came from — and **no value of a
     variable**;
   - `definition/`: the Compose file and the variables **with their
     values** (`stack.env`), from the Portainer adapter, else the files
     Docker names (`config_files`, the working directory's `.env`), 0600
     like `instance.env` (RFC-0122 §6.2). Without either, `stack.json`
     says why;
   - `volumes/<name>/`, `paths/<n>/`: written into the archive straight
     from Docker's volume directory and the host path (GNU tar
     `--transform` on members named `./<host path>`, so a stack binding
     `/data` never moves the platform's own `data/`). No copy in between,
     so no second disk's worth of room; the room check of the node archive
     counts the stacks' bytes.

   The archive's manifest lists the stacks (`stacks`: tenant, mode,
   volumes, paths, missing, definition source). A ticked volume that
   Docker no longer has is listed as missing and said — it does not fail
   the archive; a failing copy does, as for platform data. A stack whose
   containers are gone (Portainer's stop removes them) still has its
   ticked volumes copied as they lie.
3. **Mode `stop`.** Exactly the stack's **running** containers stop for
   the copy, dependents first (`com.docker.compose.depends_on`), and
   exactly those start again in order — in the `finally` of the copy, so
   also when it fails (RFC-0122 §12.8). The stacks are written into the
   archive's tar **first, on their own**, and the platform's members are
   appended to the same file afterwards (`tar -r`): a stack stands still
   for its own copy, never for the node's (0.1.446; measured 2026-12-05
   on oaap-test: 97 s inside the node archive's window before, 1 s after).
   That time does not count as the apps' downtime. A container that is not running
   afterwards is printed and written to the owning tenant's audit log
   (`stack.backup`, result `failed`, `NOT BACK: …`); every stop and start
   is logged there with its time and duration (§10.6). Mode `live` copies
   while the stack runs.
4. **Unpacking an archive leaves stacks in it.** The installer's restore
   and `oaap tenant adopt` unpack with `--anchored
   --no-wildcards-match-slash --exclude=tenants/*/stacks`: a stack's
   volumes are not platform data. The installer says that the archive
   carries guest stacks and how to bring one back.
5. **Restore.** `sudo oaap stacks restore <project>` lists the archives
   (node and tenant, newest first); `--from <archive>` shows the plan;
   `--yes` does it. Refused while a container of the project runs, when a
   volume exists with data, when a path exists (a file, or a directory
   that is not empty), when the archive's path is a refused place, and
   when the disk lacks the bytes plus 1 GiB. Nothing is ever overwritten.
   It creates each volume (`docker volume create`, local) and unpacks
   into it with owner and mode of the original root, puts the paths back,
   and writes the definition to `/var/lib/oaap/data/stacks/restore/<project>/`
   (0700, files 0600). **Deploying is the admin's act** (D14): the command
   says to create the stack in Portainer from that definition under the
   same name — Compose takes the volumes made beforehand (RFC-0122 §1.5
   M10) — and to adopt it again where the node does not know it. Tenant
   audit `stack.restored`.

## 10. The eye (0.4, RFC-0122 §7)

Only an **adopted** stack is watched; a found one gets nothing (RFC-0122
§10.4). The eye never starts, stops, pulls or rebuilds anything.

1. **Trouble.** Every minute, in the notifications' step, the node reads
   Docker's report of the adopted stacks. A service is in trouble when
   - it does not run (`exited`, `created`, `dead`, `paused`), except a
     **finished job**: exit code 0 under a restart policy `no` or
     `on-failure`, after a run shorter than 10 minutes (Docker's
     `StartedAt` to `FinishedAt`; an unknown run time is trouble). A
     service without a policy that ran for hours and ended with 0 -- at a
     reboot, after `docker stop` -- is down, not finished;
   - it restarts in a loop: Docker says `restarting`, or its restart
     count grew by 3 or more within 15 minutes (a recreated container
     starts at 0; a fall is no growth);
   - it calls itself unhealthy (`Health.Status` = `unhealthy`).
   An adopted stack without any container is in trouble (`gone`). When
   Docker gives no answer at all, there is no reading: what was open stays
   open, nothing opens, nothing closes.
2. **The matter `stack.down`** (`oaap.core.notifications` 0.23): health,
   node scope (the `server_admin` keeps the stack, RFC-0122 D13), one per
   stack, key `stack.down/<project>`, `kurz` = the project. It opens when
   a service's trouble has held for **3 minutes** (a redeploy recreates
   the containers in seconds); the time runs on when the word changes
   (`down` → `restarting`) and starts from zero when the service is fine.
   The text names the stack, its tenant, each service with its word and
   a non-zero exit code, and the mark. It closes when no service is in
   trouble; a stack no longer adopted gets no closing mail.
3. **The backup's own stop is no outage.** Mode `stop` (§9) sets a hold
   on the stack (`stacks-hold.json`) before it stops containers and
   lifts it after the start; while it holds, the stack has no trouble and
   its time starts again afterwards. A hold older than 2 hours is a
   crashed copy and counts no more.
4. **Age and advisories.** The images of the adopted stacks join the
   images' reading (`oaap.core.updates` 2.9, `images.py`, once a day per
   distinct reference; `oaap node care images --read` at once). A guest
   image is foreign: it is its own base, its local digest is compared
   with upstream's directly ("neuer Stand verfügbar"). The advisories
   inside are Debian's (RFC-0070), read with no network, read-only, the
   image's own user; an image without dpkg (Alpine) is "nicht lesbar",
   never 0. The reading's summary carries them as a block `stacks` per
   project -- never as an instance: no `advisory.image`, no "Neu bauen".
5. **The twin.** The tenant reader (`assets` model 0.3.0, RFC-0088) writes
   each adopted stack into the twin of **its own tenant**, as the node's
   entry `stack:<project>`: the `stack` (state, light, title), each
   `container` (service, state; relations `inStack`, `runs`, `mounts`),
   each `image` (digest, `newer`) and each `volume` (`inBackup`). An
   image reference's `/` becomes U+2215 in the name (the twin's source
   key uses `/`); a pinned digest is cut from the name. No count of
   advisories goes into the tenant's twin (D13). Only where the tenant's
   asset universe is on (RFC-0088 D2); a retired stack is `removed`.
6. **The weekly report** (`oaap.core.notifications` 2.9) gets a section
   *Gast-Stacks* with the mark: the node's report lists every adopted
   stack with tenant, state and troubles, the images with a newer
   upstream and the advisories open inside; a tenant's report lists its
   own stacks with state only (D13). Names are written as text.
7. **The page and the tile.** `/stacks` shows per adopted stack the
   troubles and per service the image, "neuer Stand verfügbar" and the
   open advisories. The tenant's tile says "gestört" while a service of
   a running stack is in trouble -- never the advisories.

## 11. What is already there (0.5, RFC-0122 §8, stage 4)

1. **An existing Portainer.** `oaap stacks portainer register <url>` (root)
   makes OAAP a reader of a Portainer it did not bring. The access token
   is one the admin made in Portainer; it is read from standard input
   (hidden at a terminal), never from the command line, and kept in the
   same file as the package's (0600). OAAP never asks for a Portainer
   password. Refused: plain `http` to any host but this machine itself
   (127.0.0.1, `localhost`, `::1`) -- the token would cross the network
   in the open; a token Portainer refuses; a Portainer none of whose
   environments is this node's Docker. The environment is found by
   Docker's own daemon id (`/api/endpoints/<id>/docker/info` against
   `docker info`), or named with `--endpoint <id>` when the token may not
   read it. An `https` address whose certificate no CA vouches for (the
   self-signed certificate Portainer makes for itself) is **pinned**: its
   SHA-256 is recorded at registration and every later call refuses any
   other certificate. Only `GET` requests are made; nothing is written into
   Portainer. One adapter at a time: registering replaces a connected
   package and the other way round. The view and the page name the
   address.
2. **Own names of an exposure.** `oaap stacks expose ... --address <name>`
   (repeatable) gives an exposure full host names of its own besides
   `<name>.<tenant place>` -- the names a reverse proxy served before.
   Refused exactly where an instance's own name (RFC-0009) is refused:
   a name at or below the node's external name, a name at or below
   another tenant's own domain (pending or active), a name under an edge
   route, a name an instance or another exposure holds. An instance
   cannot take an exposure's own name either (one rule, both doors).
   Since 0.6.5 "holds" covers the automatic names too: `<instance>.<own
   domain>`, the domain itself, a portal name, and the names an exposure
   gets from its `--name`; an instance cannot be created under or renamed
   to a name whose address an exposure holds. A name held twice from
   before (the domain came later) keeps the platform's site, and the
   exposure's is left out -- two sites for one name make the gateway
   refuse its whole configuration. The
   gateway answers under each name with the exposure's site body; behind
   an edge, the edge needs a route for it, as for an instance.
3. **Reading Nginx Proxy Manager.** A container whose image is
   `*nginx-proxy-manager*` is NPM, **unless OAAP made it** (§3): a tenant
   names its own app, and what is NPM is read by root and stopped by the
   switch. OAAP reads its proxy hosts from NPM's
   own data in the container's `/data` mount -- never through NPM's login:
   the SQLite database `database.sqlite` (copied with its `-wal`/`-shm`
   files, the copy opened read-only), or, when there is none (a MySQL
   installation), the files NPM writes, `nginx/proxy_host/<id>.conf`.
   Deleted hosts are dropped; a disabled one is shown as such. **The data is
   foreign:** only regular files are read, no symlink is followed below the
   mount, a pipe does not hold the reader; the database is read up to 64 MB,
   2 000 rows and five seconds and only from a *table* `proxy_host`, a file of
   nginx up to 256 KB. A broken row is left out, not the list. A name is shown
   with letters, digits and `*.-_:[]`, anything else as `?`.
4. **Where a host leads.** Its target in Docker's words: a container name;
   an address in a Docker network; this machine (`127.0.0.1`,
   `host.docker.internal`, the node's LAN address) plus a port a
   container publishes -- then the port inside the container; a service
   name only when exactly one container of that name shares a network
   with NPM (RFC-0122 §1.5 M6). NPM itself, OAAP's own containers and a
   single container are never a target. Anything else (another machine,
   a name in the LAN) is **not taken**, and the page says so.
5. **Proposals.** One per host: `übernommen` (every name of the host is an
   own name of an exposure of that stack), `bereit` (with the exact
   `oaap stacks expose` line), `Stack erst übernehmen` (with the `adopt`
   line), `nicht übernehmbar`, `in NPM aus`. The line is copied into a root
   shell: it names only full host names, and every word is quoted; a name that
   is none (a wildcard) is in the notes. Notes: an NPM access list is
   not carried over (the tenant's login is put in front instead), own
   nginx lines are not carried over, an `https` target is spoken to in
   `http` by the gateway. `oaap stacks npm show` and the page `/stacks`
   show them; the admin makes each exposure.
6. **The switch.** `oaap stacks npm switch [--leave <ids>]` (root) moves
   ports 80 and 443 from NPM to the gateway in one step. Refused: no NPM;
   the gateway holds both already; another container or a process
   outside Docker holds 80 or 443; a host that is `bereit`, `Stack erst
   übernehmen` or `nicht übernehmbar` and not named in `--leave` -- what
   is left behind answers nowhere afterwards, so it is decided, not found
   out. The way back is recorded first (`apps/stacks-npm-switch.json`:
   the gateway's ports, each NPM container's restart policy and whether
   it ran). Then NPM's restart policy is set to `no` (a policy `always`
   would bring NPM back onto the ports at Docker's next start) and NPM is
   stopped; the gateway is published on 80/443 and recreated alone; the
   switch waits until **Caddy** answers on port 80. If it does not, the
   way back runs by itself and the switch is refused with what happened.
   The time without an answer on port 80 is counted from NPM's stop.
7. **The way back.** `oaap stacks npm back` (root): the gateway on its
   recorded ports, NPM's restart policy as it was, the containers that
   ran started again, and a check that NPM answers on port 80.
8. **The ports.** `OAAP_HTTPS_PORT` (install and `.env`, default 443) is
   the gateway's TLS port beside `OAAP_HTTP_PORT`, so OAAP can be
   installed beside an NPM that holds 80/443. 443 is written as no line:
   a node that never moved stays as it was. An update keeps the line.
9. **The two exceptions.** The switch and the way back are, with the
   backup's stop and start (§9), the only changes OAAP makes to a
   foreign container (RFC-0122 §10.6); each is the admin's explicit act
   and is written to the default tenant's log (`stack.npm-switch`), with
   what was left behind. The registration is written as
   `stack.adapter`.
10. **Honest limits.** Certificates: NPM's are not taken over; the gateway
    requests its own on the first request (behind an edge: the edge's).
    NPM's access lists, redirection hosts, streams and 404 hosts are not
    read. A stack redeployed in Portainer later may bring NPM back if its
    Compose file says so; OAAP does not watch for that.

## 12. Later, built (0.6, RFC-0122 §9, stage 5)

1. **Mode `hook`.** `oaap stacks backup <project> --mode hook
   --hook-service <service> --hook '<command>'` (root, or the page). The
   command is one line of at most 400 characters, split as a shell would
   split it and never given to one: whoever wants a pipe writes
   `sh -c '...'` and sees that they did. The service is one of the stack's
   own. A hook already declared is kept when neither is named again;
   another mode drops it. Written to the tenant's log with the command.
2. **The hook in the copy.** Before the copy, the command runs with
   `docker exec -i` in the first RUNNING container of that service (by
   name), at most 900 s. Its standard output becomes
   `tenants/<tenant>/stacks/<project>/hook/<service>.out` (0600); the
   stack is not stopped, its ticked volumes are copied as they lie (as in
   `live`). A command that ends with another exit code, runs out of time,
   or finds no running container leaves no file (a half dump is no dump)
   and a note in the archive's report; the command's own error text is
   never shown or logged -- it is foreign content and may carry secrets.
   Each run is written as `stack.hook` (command, container, start,
   seconds, bytes or the exit code). `stack.json` and the manifest say
   whether the hook succeeded.
3. **The hook in a restore.** `oaap stacks restore` puts a successful
   hook's output beside the definition (`<dest>/hook/<service>.out`,
   0600) and names it; playing it back once the stack runs is the
   admin's act, like deploying (D14). A failed hook brings nothing back.
4. **The second exception.** Running the declared command is, with the
   stop and start of `stop` (§9) and the switch of NPM (§11), one of the
   only things OAAP does to a guest stack (RFC-0122 §10.6), each declared
   by the admin and logged with times.
5. **A remote access into a stack's network.** `oaap stacks access
   <project> open --shape forward --service <s> --port <p>` or
   `--shape wireguard --endpoint <address> [--service <s>]` (root),
   `list`, `close --id <id>`. The access is RFC-0044's, with the key
   `stack.<project>` as its subject (instance names carry no dot): same
   durations, same record, same holder's key at the connect service, same
   fence. It reaches exactly ONE network: the service's own, or without a
   service the stack's only network; Docker's shared networks never.
   The record carries the network; the connect service leaves a network
   only when no open forward needs it any more.
6. **WireGuard into a stack.** A peer reaches the whole network, so it is
   refused while a container that is neither the stack's own nor the
   gateway or the connect service is attached to it -- running or
   stopped (an NPM joined to the network, say). A stopped one counts:
   `docker network inspect` lists running containers only, so the check
   reads every container's networks (RFC-0122 §1.7 M19). Without the gateway on that network (a stack without an
   exposure) the fence has no rule for it; the other rules, and the rule
   that keeps the peer off the host, are unchanged.
7. **Retiring closes.** A stack no longer adopted keeps no access into its
   network: `retire` closes them.
8. **The reading tool.** The MCP source `lage` (0.2) has a fifth tool,
   `gast_stacks`, read-only: the adopted stacks of the door's tenant from
   the stacks view the page reads. The `server_admin` reads state,
   troubles, exposures with addresses, images (newer upstream, open
   fixes) and the backup; a `tenant_admin` state, troubles and exposures
   -- never the open fixes (D13); nobody else, and no bound person. The
   answer carries the mark and says that names, titles, images and
   trouble texts are foreign content (RFC-0122 §10.8). Measured through a
   real MCP gateway, the way a chat calls it (RFC-0122 §1.7 M24). A chat
   carries only persons of its own tenant (RFC-0074), so through a chat a
   `server_admin` reads images and the backup only where they are a person
   of that tenant; elsewhere the page `/stacks` shows them.
9. **From the page (0.6.1).** On `/stacks` each adopted stack lists its
   open accesses with a close button and opens a port forward to one of its
   services -- the `server_admin` only, the same `access_open` with every
   check it makes. The page opens a forward and nothing else: the host
   ignores any shape the request names, so WireGuard stays at the machine
   (`oaap.net.remote-access` §9, the peer's file is shown once and does not
   belong in a browser). Closing from the page closes an access of THAT
   stack only. Measured on oaap-test (RFC-0122 §1.7 M23).
10. **Not built.** Templates in Portainer's format (RFC-0122 §9): a
   template of type stack points at a Git repository; where OAAP publishes
   its Compose files is RFC-0122 D17, open. A `hook` that runs longer
   than 900 s is cut off at the client; whether the process inside the
   container ends with it is Docker's matter and not measured.

## 13. Conformance

Covered (test `test_guest_stacks`, 0.1, `test_guest_stacks_portainer`,
0.2, and `test_guest_stacks_backup`, 0.3, each line with a bait):
RFC-0122 §12 lines 1 (no foreign container and no socket without the
profile), 2 (no route before adoption), 3 (list and tile; the archive
carries only the stacks of its tenants), 4, 5 (the gate of a `roles`
exposure), 6, 7 (only ticked volumes; a new volume is reported, not
ticked), 8 (the stopped containers start in the `finally`), 9 (variables
in `definition/` only, never in `stack.json` or the manifest; image and
digest per service), 11 (refused places, and their ancestors), 12, 13;
the socket grant (only true, only with the profile, only confirmed, never
a rehearsal, the `server_admin` door); the adapter (names of variables
only, the order of the tokens on connect). Line 10 (a database stack
restored onto a node that never had it starts with its data) is a
measurement on a node, not a test -- **measured 2026-12-07 (0.6.2):** the
stack part of oaap-test's nightly archive (`gastdb`, Postgres with 5000
rows, a bind path, the hook's dump) onto oaap-demo (0.1.484), which never
had the stack: `oaap stacks restore` 2.7 s (volume 41 MB, path, definition,
dump), the stack started from the restored definition under its own name
in 7 s with its images pulled, 5000 of 5000 rows, the file of the path
served, the dump beside it (`COPY public.t`). The archive carried only
the stack's members (the full one is 3.9 GB, the node is on WLAN); the
code path is the same. Everything removed afterwards. 0.4 (`test_guest_stacks_eye`): §10
points 1–7 -- trouble and the finished job, the restart loop, the grace,
the hold, the matter's text and its missing close for a retired stack,
only adopted stacks read, the guest images' own block, the twin's kinds,
relations and the absent advisory count, the two reports. 0.5
(`test_guest_stacks_npm`): §11 -- NPM read from its database copy and its
files, the targets (an ambiguous service name is no target), the
proposals and their lines, every refusal of the switch, the order
"restart policy no, then stop", the way back by itself and by hand, the
own names refused in both directions, `http` only to this machine, the
environment by Docker's id, the token in no output. 0.6
(`test_guest_stacks_stage5`): §12 -- the hook's checks, kept and dropped,
run without a shell in the running container, the file at 0600, no file
and no error text on failure, timeout, no container; the restore only
with a successful hook; one network per access, the key, the fence
without a gateway, the forward's record and the connect service's leave,
WireGuard refused with a foreign container, retire closes; the tool's
roles (D13) and its read-only annotations.

## Deutsche Zusammenfassung

**0.6.2:** Rücksicherung auf einer fremden Maschine gemessen. Der Stack
`gastdb` aus der Nachtsicherung von oaap-test wurde auf oaap-demo
zurückgeholt, das ihn nie hatte. Die Rücksicherung dauerte 2,7 s, der
Start 7 s. Danach waren 5000 von 5000 Zeilen da, die Datei aus dem Pfad
und der Dump lagen daneben. Danach wurde alles entfernt.


**Was gebaut ist (oaap-reference 0.1.440/0.1.441, RFC-0122 Stufe 1).** Mit
dem Profil `stacks` listet ein Knoten fremde Compose-Projekte. Eigene
Container erkennt OAAP am Projekt `oaap`, am Label `oaap.instance` und an
den Namen aus der Registry, nie am Namenspräfix. Der server_admin
**übernimmt** einen Stack für genau einen Mandanten und **gibt Dienste
frei**: Zugang `tenant` (Standard), `roles` oder `public` (nur mit
`--confirm-public`). Das Gateway tritt dem Netz des Stacks bei und leitet an
den Containernamen. Identitätsköpfe werden entfernt, außer mit
`--identity`. Fällt der Container aus, kommt 503 mit Plattformtext. Wird
der Stack mit neuem Netz neu ausgerollt, heilt der Minutenlauf das. Der
Mandant sieht eine Kachel mit dem Hinweis „Gast-Stack — gepflegt vom
Betreiber“; der server_admin sieht die Seite `/stacks`.

**Seit 0.2 (0.1.442–0.1.444) auch gebaut:** das Paket `portainer`
(Portainer CE 2.45.4) mit dem Docker-Socket — nur mit Profil `stacks`, nur
nach `--confirm-docker-socket` an der Kommandozeile, die Tür nur für den
server_admin. `oaap stacks portainer connect <instanz>` macht OAAP zum Leser:
Kennwort des lokalen Admins aus dem Geheimnis der Instanz, Telemetrie aus,
ein Zugangs-Token nur für root. Die Seite zeigt je Stack, was Portainer weiß
(Nummer, Git, Commit, Namen der Variablen — nie Werte). Übernehmen,
Freigeben, Entfernen und Nicht-mehr-Übernehmen gehen jetzt auch auf der
Seite `/stacks`.

**Seit 0.3 (0.1.445) auch gebaut: die Sicherung (Stufe 2).** Der
server_admin kreuzt je übernommenem Stack Volumes und eingebundene Pfade an
(`oaap stacks backup <projekt> --volume … --path … --mode stop|live`, oder
auf der Seite). Verboten sind `/`, `/etc`, Dockers Verzeichnis, der Socket,
OAAPs Datenverzeichnis und jeder Pfad, der sie enthält (etwa `/var`). Ein
später aufgetauchtes Volume wird gemeldet, nicht von selbst angekreuzt.
Knoten- und Mandantenarchiv tragen den Stack unter
`tenants/<mandant>/stacks/<projekt>/`: angekreuzte Volumes und Pfade, die
Definition immer (Compose-Datei und Variablen mit Werten, nur in einer
Datei mit 0600, nie im Manifest), Bild und Digest je Dienst. Im Modus
`stop` hält OAAP genau die laufenden Container an, abhängige zuerst, und
startet genau diese wieder — auch wenn die Kopie scheitert; wer nicht
wiederkommt, steht im Protokoll des Mandanten. Das Auspacken eines Archivs
(Installer, `tenant adopt`) lässt die Stacks liegen. `sudo oaap stacks
restore <projekt> --from <archiv> --yes` holt Volumes und Pfade zurück,
überschreibt nie etwas und legt die Definition daneben; neu ausrollen ist
der Schritt des Betreibers in Portainer.

**Seit 0.4 (0.1.447–0.1.449) auch gebaut: die Beobachtung (Stufe 3, §10).**
Nur übernommene Stacks. Ein Dienst ist gestört, wenn er nicht läuft, immer
wieder neu startet (Docker sagt es, oder 3 Neustarts in 15 Minuten) oder
sich per Health-Check krank meldet; ein Auftrag, der nach kurzem Lauf
(unter 10 Minuten) mit 0 endet, ist keine Störung. Hält eine Störung 3
Minuten, meldet der Knoten `stack.down` an den server_admin, eine Meldung
je Stack; während die eigene Sicherung den Stack angehalten hat, schweigt
sie. Die Abbilder der Stacks laufen in der täglichen Abbild-Lesung mit:
„neuer Stand verfügbar“ und offene Debian-Korrekturen (Alpine: nicht
lesbar). Der Zwilling des Mandanten bekommt Stack, Container, Abbilder und
Volumes mit ihren Beziehungen, aber keine Korrekturzahl. Der Wochenbericht
hat einen Abschnitt Gast-Stacks (Knoten: alles; Mandant: nur Zustand). Die
Kachel sagt „gestört“. Seit 0.1.449 leert ein Container, der zwischen
Auflisten und Abfragen verschwindet, die Liste nicht mehr (vorher stand
während der Abbild-Lesung jeder Stack als „nicht mehr da“); antwortet
Docker gar nicht, bleiben offene Meldungen, wie sie sind.

**Seit 0.5 (0.1.450/0.1.451) auch gebaut: was schon da ist (Stufe 4, §11).**
Ein **vorhandenes Portainer** meldet `sudo oaap stacks portainer register
<adresse>` an. Das Token legt der Admin in Portainer an; OAAP liest es von
der Eingabe, nie aus der Befehlszeile, und fragt nie nach einem Kennwort.
`http` geht nur zu diesem Rechner selbst. Bei `https` mit selbst
ausgestelltem Zertifikat hält OAAP das Zertifikat fest und lehnt später
jedes andere ab. Die Umgebung dieses Knotens erkennt OAAP an Dockers eigener
Kennung. OAAP liest nur. Eine Freigabe bekommt **eigene Namen** (`--address`),
mit denselben Sperren wie der eigene Name einer Instanz, in beide
Richtungen. **Nginx Proxy Manager** liest OAAP aus dessen eigenen Daten
(Kopie der SQLite-Datenbank, sonst seine nginx-Dateien), nie über seine
Anmeldung. Je Eintrag gibt es einen Vorschlag mit dem fertigen Befehl. Ein
Ziel auf einem anderen Rechner wird ehrlich als „nicht übernehmbar“
gemeldet. `sudo oaap stacks npm switch` wechselt die Ports 80/443 in einem
Schritt. Der Wechsel beginnt nur, wenn allein NPM die Ports hält und jeder
Eintrag übernommen oder mit `--leave` bewusst zurückgelassen ist. Zuerst wird
der Weg zurück aufgezeichnet. Dann bekommt NPM die Neustart-Regel `no` und
wird angehalten, und das Gateway kommt auf 80/443. Antwortet es nicht,
läuft der Weg zurück von selbst. `sudo oaap stacks npm back` ist der Weg
zurück von Hand. `OAAP_HTTPS_PORT` erlaubt die Installation neben NPM.

**Seit 0.6 (0.1.452–0.1.454) auch gebaut: Stufe 5 zum Teil (§12).** **Modus `hook`:**
`sudo oaap stacks backup <projekt> --mode hook --hook-service db --hook
'pg_dump -U app app'` (oder auf der Seite). Vor der Kopie läuft der Befehl im
laufenden Container des Dienstes, ohne Shell. Seine Ausgabe kommt als
`hook/<dienst>.out` (0600) ins Archiv. Der Stack läuft dabei weiter. Scheitert
der Befehl, bleibt keine halbe Datei, und sein Fehlertext erscheint nirgends.
Jeder Lauf steht als `stack.hook` im Protokoll. Die Rücksicherung legt die
Ausgabe neben die Definition, einspielen tut sie der Betreiber.
**Private Netze:** `sudo oaap stacks access <projekt> open` öffnet einen
Fernzugang (RFC-0044) in genau ein Netz des Stacks, als Port-Weiterleitung oder
WireGuard. WireGuard wird abgelehnt, solange ein fremder Container im Netz
hängt. Wird der Stack abgegeben, schließen seine Zugänge. **Chat:** Die Quelle
`lage` hat das lesende Werkzeug `gast_stacks`. Der server_admin sieht
Abbilder und Sicherung, der tenant_admin Zustand und Freigaben, sonst niemand.
Durch ein echtes MCP-Gateway auf dem Weg des Chats gemessen (M24). Ein Chat
trägt nur Personen seines eigenen Mandanten; ein server_admin ohne diesen
Mandanten liest Abbilder und Sicherung darum auf der Seite `/stacks`.
**Seit 0.6.1 (0.1.455)** öffnet und schließt die Seite `/stacks` diesen
Fernzugang auch: Jeder übernommene Stack zeigt seine offenen Zugänge mit
„Schließen“ und öffnet eine Port-Weiterleitung zu einem seiner Dienste. Das
darf nur der server_admin. Die Seite öffnet nur Weiterleitungen; WireGuard
bleibt an der Maschine, weil die Datei für den Partner genau einmal gezeigt
wird und nicht in einen Browser gehört. Schließen geht nur für Zugänge dieses
Stacks.
**Offen:** Vorlagen (D17: wo die Compose-Dateien veröffentlicht werden), ein
Scanner mit Schweregraden (D12), Anmeldung in Portainer über den
Anmeldedienst.
