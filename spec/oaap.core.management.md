# oaap.core.management — The Tenant's Own Hand on the Platform, as an API

- **ID:** `oaap.core.management`
- **Version:** 0.1.5
- **Maturity:** draft (0.1.5 makes the MCP face a **source of the tenant's MCP gateway** — the chat reaches it with the person's login, no key — §2.9; 0.1.4 gives the command list ONE set of state codes — §2.9; 0.1.3 adds a tenant owner's **service commands to other nodes**, REST and an MCP face — §2.9, RFC-0089 §12; 0.1.2 adds the **operator routes** for tenant builds — §2.8, RFC-0055 stage 2; 0.1.1 accepts a ZIP that holds the template in ONE
  folder (§2.4), the way an explorer packs a folder; 0.1 is RFC-0046 stage 2: the cohort commands as a
  tenant-scoped JSON API, the job model they need, and the handout as a
  download. Users and single instances follow in later versions under the
  same prefix)
- **Based on:** RFC-0046 (§8, D6), RFC-0027 (API keys; a key is a second
  way to answer `/verify`), RFC-0022 / `oaap.core.tenant` (the tenant is
  the boundary), RFC-0012 (store sources and their trust),
  `oaap.apps.runtime` 2.19 (the cohort and its commands),
  `oaap.core.portal` (the host-side spool the portal already uses)

## 1. Purpose

Everything `oaap cohort` does needs `root` on the node. A trainer at a
customer is a `tenant_admin`, not the node's operator. This capability
gives that person the same operations **in their own tenant and nowhere
else**, as an API that a browser page, a script on a laptop or an app
with a key can call. The CLI stays; the API is its second door, and
**both call one implementation** (RFC-0046 §8).

It says nothing new about *what* a cohort is (`oaap.apps.runtime` 2.19).
It says who may ask, how a long job is carried, what a tenant's trainer
may reference, and how the passwords of a new course reach the trainer
without being kept.

## 2. Interface

### 2.1 Who may call, and where

All calls are under the portal's own host, i.e. the tenant's place
(`oaap.core.tenant`), at `/api/v1/tenant/…`. They sit behind `/verify`
and accept **a session or an API key** (`Authorization: Bearer
oaapk_…`, RFC-0027).

- The caller MUST be a `tenant_admin` (of the tenant in the host and in
  their own record) or a `server_admin`. Anyone else gets `403`.
- **The tenant is the caller's own** — taken from the caller's record,
  never from the request. A body or a query that names a tenant is
  ignored for a `tenant_admin`. A `server_admin` MAY name one with
  `tenant` (a label) in a body.
- A key issued by a `tenant_admin` carries `tenant_admin` for that
  tenant only, expires, and can be revoked; it cannot carry
  `server_admin` (RFC-0027). So a leaked trainer key reaches one
  tenant's cohorts and nothing else.
- **A state-changing call made with a session cookie** (not a key) MUST
  carry the header `X-OAAP-API: 1`. A browser cannot add a custom header
  to a cross-site form post, so a page on another site cannot drive the
  trainer's session. A call with a Bearer key needs no such header: a
  key is not sent by the browser on its own.

Answers are JSON (`application/json`), except the handout download
(2.6). Errors are `{"error": "<one sentence>"}` with `400` (the request
is wrong), `403` (not allowed), `404` (no such object **in this
tenant** — also when it exists in another), `409` (the state forbids
it), `413` (too large).

### 2.2 The cohort

| call | meaning | answer |
| --- | --- | --- |
| `GET /cohorts` | the tenant's cohorts: name, seats, state (`running`, `stopped`, `incomplete`), `ends` | `200`, read now |
| `GET /cohorts/{name}` | one cohort: lifetime, seats with user, instance(s), state, address, waiting/refused notes | `200`, read now |
| `POST /cohorts` | create a cohort from a template (2.4) | `202`, a job (2.3) |
| `POST /cohorts/{name}/stop`, `…/start` | stop or start every instance; nothing is deleted | `202`, a job |
| `POST /cohorts/{name}/extend` `{"ends": "YYYY-MM-DD", "dry_run": false}` | move the end later (2.19 "Moving the end") | `202`, a job |
| `POST /cohorts/{name}/seats` `{"name": "<participant>"}` | add a seat (`name` for a named participant, else the next number) | `202`, a job with a handout |
| `POST /cohorts/{name}/seats/{id}/reset` `{"keep_home": false}` | rebuild one seat from the template | `202`, a job with a handout |
| `DELETE /cohorts/{name}/seats/{id}` `{"purge": true, "confirm": "<name>"}` | remove one seat's instance(s) (and with `purge` their data) | `202`, a job |
| `DELETE /cohorts/{name}` `{"purge": true, "users": true, "confirm": "<name>"}` | remove the cohort | `202`, a job |

- A **removal** MUST carry `confirm` equal to the cohort's name; the
  host checks it again (as for an instance removal: a replayed or
  misdirected request cannot take down another object).
- `GET` answers come from the host's own records, read through the same
  worker as the writes (2.3), so a list is never older than the last
  job.
- The cohort commands that need the node's operator stay CLI-only in
  0.1: `sweep` (it is the timer's), `secret` (named secrets are the
  operator's to store, 2.5) and `export` (it writes a file on the node).

### 2.3 Jobs

A create takes minutes (images, containers); a request MUST NOT hold the
connection open for it. A state-changing call therefore answers `202`
with `{"job": "<id>", "status_url": "/api/v1/tenant/jobs/<id>"}`.

`GET /jobs/{id}` answers:

```json
{"id": "…", "op": "create", "status": "queued|running|done",
 "ok": true, "message": "…", "handout": true, "created": "…"}
```

- `status` is `queued` while the request waits, `running` while the host
  works on it, `done` when it has answered; `ok` and `message` are there
  only when `done`. `message` is the host's own sentence (the CLI's last
  line), never a stack trace.
- A job is visible to the `tenant_admin`s of **its tenant** and to
  `server_admin`; to nobody else (`404`).
- The host works one request at a time, in order (the spool of
  `oaap.core.portal`); a create therefore delays the requests behind it.
  This is stated, not hidden: `status: queued` is the honest answer.
- A finished job's record is kept **24 hours**, then removed.

### 2.4 The template, uploaded

`POST /cohorts` takes the template directory (2.19, `cohort.yaml`,
seeds, material) **as a ZIP**: `Content-Type: application/zip`, the
body is the archive, `cohort.yaml` at its root. (ZIP rather than a Git
address: a trainer's repository is usually private, RFC-0019.)

- **One wrapper folder is tolerated** (0.1.1): when `cohort.yaml` is not
  at the root but is directly inside the **only** top-level folder, that
  folder is taken off on extraction — the way "send folder to ZIP" packs
  (Windows, macOS; `__MACOSX/` beside it is ignored). Exactly one level,
  and a template is never searched for: two folders, or `cohort.yaml`
  two levels down, are refused. Every other rule below applies unchanged,
  to the paths as they are in the archive.

- Extraction MUST refuse: a path outside the target (`..`, absolute,
  drive letters, backslashes), a symbolic or hard link, a device or
  special entry, more than 5 000 entries, more than 512 MiB unpacked or
  more than 256 MiB uploaded (`413`). Nothing is extracted before the
  whole archive has been checked.
- The host MUST check the extracted tree **again** (the spool is data,
  not trust) and then applies every rule of 2.19 to it, with all
  problems reported at once.
- The template's own `tenant:` line is ignored for a `tenant_admin`.
- The uploaded copy is deleted when the job ends, success or not. What
  stays is the host's stored copy (2.19).

### 2.5 What a tenant's trainer may reference

A template names the apps of a seat. For a `tenant_admin` the host MUST
accept only an **app id from a configured store source whose trust is
not `unverified`** (RFC-0012 §3). It MUST refuse a Git address (the
node's operator is the authority for those) and MUST NOT accept a
`confirm_source`. A `server_admin` through the API has the CLI's
freedom.

A secret named in a template (`{secret: …}`) MUST already exist for the
tenant; the API cannot create one in 0.1.

### 2.6 The handout, as one download

Creating a cohort, adding a seat and resetting a seat make passwords the
node does not keep (2.19). The host writes them into the job's handout
file (mode 0600, in the job's own directory) and nowhere else.

`POST /jobs/{id}/handout` with an optional body `{"password": "<text>"}`
returns **a ZIP** (`application/zip`, `Content-Disposition: attachment`)
holding `handout.csv`:

- **with `password`** the ZIP is encrypted (AES-256). The trainer chose
  the password, **at the time of the download**; the service never
  stores it and never writes it to a log. The password MUST be at least
  8 characters (`400` otherwise).
- **without `password`** the ZIP is a plain container and the response
  says so in `X-OAAP-Handout: unencrypted`. That is the trainer's call,
  and the same as the CLI's file.
- **One time.** After a successful download the handout file is
  overwritten with zeros and removed; a second call answers `410`. It is
  removed after 24 hours unclaimed.
- The download is allowed for **the person who started the job** and for
  `server_admin` — not for any other `tenant_admin` of the tenant.
- A job record never contains a password; neither does the audit log.

The plaintext file exists on the node between the end of the job and the
download, readable by the node's operator and the portal. That is the
price of letting the trainer choose the password after the fact; the
24-hour limit and the removal after one download are what bound it.

### 2.7 Audit

Every state-changing call is an entry in the tenant's audit log
(`oaap.core.tenant` 1.7) with the actor — a person or a key's id — and
the operation: `cohort.create`, `cohort.start`, `cohort.stop`,
`cohort.extend`, `cohort.seat-add`, `cohort.seat-reset`,
`cohort.seat-remove`, `cohort.remove`, `cohort.handout`. A refused call
is recorded as `denied` with its reason, like a refused worker action.

### 2.8 Operator routes: tenant builds (RFC-0055)

A second route family, `/api/v1/operator/…`, for what only the node's
operator does. It uses the same job model (2.3) and the same gate machinery,
with stricter doors.

| Call | Does |
| --- | --- |
| `GET /tenant-profiles` | the profiles on the node, with parameters and steps, or the reason a profile was refused |
| `GET /tenant-builds` | the latest builds (id, profile, label, state, created, by) |
| `GET /tenant-builds/<id>` | one build with every step |
| `POST /tenant-builds` `{profile, params}` | start; `202` with a job |
| `POST /tenant-builds/<id>/continue` | go on from where it stopped |
| `POST /tenant-builds/<id>/confirm` `{step}` | confirm a waiting manual step |
| `POST /tenant-builds/<id>/rollback` `{purge_instances}` | undo what the build made |

- **Doors.** Role `server_admin` only, and only at the node's own address (at
  a tenant's place the routes answer `404`). A session needs the header
  `X-OAAP-API: 1` on a change. **A key can never call these routes:** a
  machine principal is never `server_admin` (RFC-0027), so a person signs in.
- **The role is not in the request.** The host reads it from the actor's own
  record; a request that claims one, or names nobody, is refused.
- **`purge_instances` is `true` only for the JSON value `true`.** A text is
  not consent to delete data.
- **Reads come from a view file** the host writes after every step
  (`build-view.json`), so no GET waits behind a build. It holds no secret.
- **A job always gets an answer.** A request the host refuses before it
  reaches its action (nobody signed in behind it) still writes the job's
  result; without it the caller polling the job would be told "no such job"
  for ever (found in 0.1.2; it held for the cohort routes too).

### 2.9 Service commands to other nodes (RFC-0089 §12)

On a fleet hub, a tenant owner whose tenant the hub's operator linked to a
tenant on another node (RFC-0089 §10) sends that node's opened tenant verbs
— the card „Service auf anderen Knoten“ as an API.

| Call | Does |
| --- | --- |
| `GET /fleet-commands` | the caller's links (node, tenant there, the verbs both accepted and opened there, the instances it reported) and the last 30 commands sent for the caller's tenant with their state |
| `POST /fleet-commands` `{node, tenant, verb, instance}` | send; `202` with a job (2.3) whose result names the command (`command`) |
| `POST /mcp` | the same as an MCP face (JSON-RPC, JSON answers, no session): `fleet_service_list` (reads) and `fleet_service_send` (writes, `readOnlyHint: false`) |

- **Doors.** Role `tenant_admin` only — a `server_admin` gets `403` and
  sends from the page „Flotte“ or the CLI. Session or key as in 2.1; the
  MCP face counts as a change (a session needs `X-OAAP-API: 1`).
- **Nothing beyond the card.** `verb` is one of the four tenant verbs;
  `instance` is required for the instance verbs and refused for
  `backup.tenant`; any other field (`scope`, `for`, …) is `400`. The link is
  looked up for the caller's own tenant; the host looks it up again and
  fixes the scope to it.
- **Nothing of others.** No other tenant's link or command, and not the
  caller's own tenant id.
- **A brake.** With 10 of the tenant's commands still waiting for an
  answer, a new one is `429`.
- **State codes.** A command's `state` in the list is one of `waiting`
  (sent, no answer, not expired), `accepted` (the node works on it),
  `done`, `failed`, `refused` (checked by the node and not run, with a
  reason), `ignored`, `no_answer` (nothing came back before expiry — not a
  refusal); `unknown` for anything else. Codes, not words: programs read
  them, and the MCP tool's description says what each means (0.1.4).
- **The MCP send waits** up to 12 seconds for the host's sentence and the
  command's number; then it says the request was handed over.
- **As a source of the MCP gateway (0.1.5).** On a hub, the platform
  names the source `fleet-service` (app `oaap.core.fleet-service`) to
  every MCP gateway of a tenant that has at least one link (RFC-0073 §3.6,
  like `lage`); linking or unlinking rewrites the gateway's site. Its door
  asks identity for the role `tenant_admin` at the gateway's tenant, goes
  to the portal at `/fleet-service/mcp` and SETS `X-OAAP-Fleet-Tenant` to
  that tenant (its discovery door asks `tenant_admin` or `user`: it
  carries the gateway's machine principal, whose role is `user` —
  measured, reference 0.1.534). The portal serves the same two tools as `POST /mcp`, with
  the same rules: the catalogue for whoever the door lets through (also
  the discovery door's machine principal), a tool call only for a person
  who is `tenant_admin` of exactly the door's tenant — anyone else gets a
  sentence, never a job. No key and no `X-OAAP-API` header: the door is
  the gateway's, and the gateway's own rules hold — the two tools reach a
  chat only once its operator approves them into a view, and
  `fleet_service_send` (`readOnlyHint: false`) is confirmed in the chat.
  Without the door's header the path answers `403`.

## 3. Security requirements

- The tenant comes from the caller's record only (2.1); a name that
  exists in another tenant answers `404`, exactly as one that does not
  exist.
- A `tenant_admin` cannot reach the node: no Git address as an app, no
  unverified source, no `server_admin`-only command.
- A job and its handout are not readable across tenants, and the handout
  not by a colleague (2.6).
- A cross-site request cannot use a session (2.1).
- An uploaded archive cannot write outside its directory or smuggle a
  link (2.4).
- No password appears in a job record, a log or the audit log (2.6, 2.7).

## 4. Checks

1. **Scope.** A `tenant_admin` of tenant A calling for tenant B's cohort
   gets `404`; naming `tenant: B` in a body changes nothing; a person
   without the role gets `403`; a key of A cannot reach B.
2. **Door.** A session call without `X-OAAP-API: 1` is refused; a Bearer
   call without it works.
3. **Create from ZIP.** A valid archive makes the cohort and a job that
   ends `done`, `ok`, with `handout: true`; an archive with `../x`, a
   link, an absolute path or too many entries is refused before any
   extraction and nothing is created.
4. **Sources.** A template with a Git address, or with an app of an
   unverified source, is refused for a `tenant_admin` and accepted for a
   `server_admin`.
5. **Jobs.** A job is `queued`, then `running`, then `done`; another
   tenant's job is `404`; a job record is gone after 24 hours.
6. **Handout.** With a password the ZIP is encrypted and opens only with
   it; without one it says `unencrypted`; a second download is `410`;
   a colleague `tenant_admin` is refused; the file is gone afterwards; a
   password under 8 characters is `400`.
7. **Operations.** `stop`/`start`/`extend` act as the CLI does and
   delete nothing; a removal without `confirm` is `400`, with a wrong one
   `409`.
8. **Audit.** Each call, allowed or refused, is one entry with its
   actor; none contains a password.

## 5. Not in 0.1

- Users and single instances as resources of this API (the tenant already
  administers them in the portal).
- Creating a named secret through the API.
- A portal page for cohorts (a later stage of RFC-0046 uses this API).
- Webhooks or server-sent progress; a client polls the job.

## Deutsche Zusammenfassung (v0.1 — die Verwaltungs-API für Kohorten)

Bisher braucht jeder `oaap cohort`-Befehl `root` auf dem Knoten. Diese
Spezifikation gibt dem **`tenant_admin` eines Mandanten** dieselben
Handgriffe **in seinem Mandanten und nirgends sonst**, als JSON-API unter
`/api/v1/tenant/…` am Ort des Mandanten — per Sitzung oder per
API-Schlüssel (RFC-0027). Kommandozeile und API rufen **eine**
Umsetzung auf.

- **Mandant:** immer der aus dem eigenen Benutzersatz des Aufrufers; ein
  Fremdname in der Anfrage zählt nicht, ein Objekt eines anderen Mandanten
  ist `404`. Mit Sitzung (nicht Schlüssel) verlangen ändernde Aufrufe den
  Kopf `X-OAAP-API: 1` (Schutz vor Fremdseiten).
- **Aufträge:** Anlegen dauert Minuten, daher `202` und ein Auftrag
  (`queued`/`running`/`done`), den man abfragt. Der Knoten arbeitet einen
  Auftrag nach dem anderen; das wird offen gesagt. Aufträge bleiben 24 h.
- **Vorlage hochladen:** als ZIP, streng geprüft (kein `..`, keine Links,
  Obergrenzen) — vor dem Entpacken und auf dem Knoten noch einmal.
- **Was ein Ausbilder darf:** nur Apps aus eingerichteten Store-Quellen,
  deren Vertrauen nicht `unverified` ist; keine Git-Adresse, kein
  `confirm_source`. Benannte Geheimnisse legt weiter der Betreiber an.
- **Handout als ZIP:** einmaliger Download, auf Wunsch **mit selbst
  gewähltem Passwort** (AES-256, mindestens 8 Zeichen), das erst beim
  Herunterladen genannt und nie gespeichert wird. Danach wird die Datei
  überschrieben und gelöscht (sonst nach 24 h). Nur wer den Auftrag
  gestartet hat, und `server_admin`, darf es holen. Kein Passwort in
  Auftrag, Protokoll oder Audit.
- **Nicht in 0.1:** Benutzer und Einzelinstanzen als API-Objekte, Geheimnisse
  anlegen, eine Portal-Seite (kommt als nächste Stufe auf dieser API).

## Deutsche Zusammenfassung (v0.1.1 — ein Ordner im ZIP)

Wer unter Windows oder macOS „Ordner als ZIP senden“ wählt, bekommt ein
Archiv, in dem alles in **einem** Ordner liegt. Das nimmt die API jetzt an:
liegt `cohort.yaml` nicht oben, aber direkt in dem einen obersten Ordner,
wird dieser Ordner beim Entpacken abgenommen (`__MACOSX/` daneben wird
übergangen). Genau eine Ebene: zwei Ordner oder `cohort.yaml` zwei Ebenen
tief werden weiter abgelehnt — es wird nie gesucht. Alle anderen Prüfungen
gelten unverändert.

## Deutsche Zusammenfassung (v0.1.2 — Betreiber-Routen für den Mandanten-Aufbau)

Neben den Mandanten-Routen gibt es `/api/v1/operator/…` für das, was nur der
Betreiber tut: Profile und Aufbauten lesen, einen Aufbau starten, fortsetzen,
einen Wartepunkt bestätigen, zurückbauen. Nur `server_admin`, nur an der
Adresse des Knotens selbst, und **nie mit einem Schlüssel** — ein
Maschinenkonto ist nie `server_admin`, es muss ein Mensch angemeldet sein. Die
Rolle steht nicht in der Anfrage, der Host liest sie aus dem Benutzerspeicher.
Die Daten einer Instanz löscht ein Rückbau nur bei dem JSON-Wert `true`. Ein
Fehler dabei gefunden und behoben: eine vom Host vor ihrem Zweig abgelehnte
Anfrage hinterließ keinen Job-Status.

## Deutsche Zusammenfassung (v0.1.5 — die Kommandos im Chat ohne Schlüssel)

Auf einer Zentrale nennt die Plattform jedem MCP-Gateway eines Mandanten
mit mindestens einer Verknüpfung die Quelle `fleet-service`. Dahinter
liegen dieselben zwei Werkzeuge wie unter `/api/v1/tenant/mcp`, aber ohne
Schlüssel: Die Tür des Gateways bringt die angemeldete Person mit. Ein
Aufruf geht nur für den Besitzer (tenant_admin) genau dieses Mandanten
durch, alle anderen sehen nur den Katalog. In den Chat kommen die
Werkzeuge erst, wenn der Betreiber des Gateways sie in eine Sicht freigibt;
Senden wird im Chat bestätigt. Verknüpfen oder Lösen schreibt die Site des
Gateways neu.

## Deutsche Zusammenfassung (v0.1.3 — Service-Kommandos an andere Knoten)

Was die Karte „Service auf anderen Knoten“ kann, geht jetzt auch über die
API: `GET /api/v1/tenant/fleet-commands` zeigt die Verknüpfungen des eigenen
Mandanten mit den dort freigegebenen Kommandos und den letzten Kommandos,
`POST` sendet eines (Mandant sichern, Instanz neu starten, schlafen legen,
wecken). Unter `/api/v1/tenant/mcp` dasselbe als MCP-Tür mit zwei
Werkzeugen, Senden ist schreibend und wird im Chat bestätigt. Nur für
Mandanten-Besitzer, mit Anmeldung oder Schlüssel aus „Zugänge“; keine
fremden Felder, kein Blick auf andere Mandanten, höchstens zehn wartende
Kommandos.
