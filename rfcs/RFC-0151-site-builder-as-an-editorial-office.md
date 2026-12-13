# RFC-0151: The Site Builder as an Editorial Office — Edit in One Place, Publish to Test and Production Elsewhere

- **Status:** **Accepted (2026-12-13)**. D1–D10 decided by Jörg as recommended („Wie empfohlen,
  dann Stufe 0 messen“, §10). Stage 0 measured 2026-12-13 (§13); redemption, key and revocation moved to stage 1. Stage 1 built
  as `webbau` 0.10.0 and measured on `oaap-test` without a real key (§14); the keyed chain waits for a person.
- **Date:** 2026-12-13
- **Authors:**
  - Jörg: the idea, 2026-12-13: „Wäre es denkbar, mit dem Baukasten mehrere entfernte
    Webseiten zu verwalten analog unseres deployment im Studio. Damit auch die Pflege von der
    Seite zu trennen und eine testinstanz + produktive Instanz anzubieten. Das wäre aber nicht
    das default Modell.“ The order to write this draft: „Ja, schreib das RFC als Entwurf“.
  - Claude: inventory, design.
- **Depends on:**
  - I-84 and the app `webbau` (oaap-apps, 0.9.0): the editor, the publish step, forms, voices.
  - RFC-0136 (coupling) with §15 (a destination from a coupling, across tenants and nodes).
  - RFC-0147 §11 (app clients: a key limited to an instance and to path prefixes, the coupling
    kind `app-client`, counting and limit at `/verify`).
  - `oaap.net.destinations` 2.2 (`any: true`), 2.3 (the proxy), 2.12 (a destination from a
    coupling).
- **Relates to:**
  - RFC-0019 / RFC-0020 and the Studio's deployment (the model Jörg names; §9 says what is
    taken over and what is not).
  - RFC-0145 (a partner's share): the same stance, the owner of the target decides.
  - RFC-0115 / RFC-0009 (a tenant's own domain, an instance's public address).
  - RFC-0141 (site check).

## Summary

Today one `webbau` instance is everything at once: the editor under `/edit`, the draft, the
versions, and the public site under `/`. That stays the default.

This RFC adds two **modes** of the same app, chosen per instance:

- **Office** (*Redaktion*): the editor, drafts, undo and versions for **one or more sites**.
  It serves no public site.
- **Outlet** (*Ausgabe*): no editor. It receives what an office publishes, swaps it in at once,
  serves it, and takes the visitors' forms and voices as today.

A site in an office has **one or two targets**: a **test** outlet and a **production** outlet.
Publishing goes to test; **promoting** sends the same version to production. In SAP terms: the
office is the development system, the test outlet QAS, the production outlet PRD, and a
publication is the transport request.

Almost every piece exists:

- The publish step already writes a complete, script-free folder and swaps it in one move.
  That folder is what travels.
- The outlet offers a small API (RFC-0147 §11). Its tenant administrator issues an **app client**
  for it and hands it over as a **coupling** (`app-client`, RFC-0136).
- The office's tenant redeems that ticket **into a destination** (RFC-0136 §15). The office
  reaches all its outlets through destinations bound under one need with `any: true`. **The
  office never holds a key**; the platform does.
- Because the destination from a coupling already works across tenants and nodes, a Betreuer
  can keep the sites of several clubs in one office while every site stays in its own tenant,
  under its owner's control.

New are: the two modes in the app, the outlet's API, the transfer by file hash, test outlet
rules, and several sites in one office.

## 1. Facts (read 2026-12-13)

1. **The publish step** (`webbau/app.py` `publish`) renders every page with the public site
   address, copies the used images, writes `sitemap.xml`, `robots.txt`, `llms.txt`,
   `feed.xml`, `termine.ics` and the IndexNow key file into `public.new`, then renames it to
   `public` in one move. It stores the version in `history/` (last 20) and the published model
   in `published.json`. Everything a visitor sees is in that folder.
2. **The published HTML carries no script** (render.py docstring, measured in every version).
   The pages need only `/img/…` and their own folder.
3. **What depends on the address:** canonical, `og:url`, `og:image`, sitemap, robots
   `Sitemap:`, `llms.txt` links, RSS links, iCal UIDs and `URL:`, the `webcal://` link, and
   IndexNow. Everything else is the same for every address.
4. **Visitors write back** in two places: `/_form/send` (contact form, a case in the tenant,
   0.3.0) and `/_form/voice` (a voice waiting for approval in `voices.json`, 0.7.0). Both read
   the published model (`published.json`) for the form's settings.
5. **Keys today:** the instance gets `OAAP_CASES_KEY` for its own tenant's cases (runtime 2.24).
   The editor checks the admin roles in `X-OAAP-Roles`. Nothing reaches another instance.
6. **App clients** (RFC-0147 §11, identity 0.6.31): an app declares `apis` (name, path,
   OpenAPI, `writes`). The portal makes a client `api:<instance>.<label>` whose key passes
   `/verify` only under those path prefixes of that instance, with a limit per minute, counted
   per day. It is handed over as a coupling `app-client` or shown once.
7. **A destination from a coupling** (destinations 2.12, reference 0.1.503): the receiving
   node redeems the ticket itself; the key goes into the secret store and never into a page, a
   log or `destinations.json`. The destination's target is the app's address; the call goes
   through the gateway's proxy (`OAAP_DESTINATION_<NEED>_URL`). It works across tenants and
   nodes. `recouple` renews the key; keys ending soon show in the situation picture.
8. **`any: true`** (destinations 2.2): one declared need, any number of bound `http`
   destinations, each under its own name. The app finds them by the variable prefix.
9. **The Studio** keeps no deploy token: the person types it for every rollout (Studio README,
   „Keine Deploy-Token im Studio“). Promotion (RFC-0020) ships the **same artifact** that was
   tested.

Not read, not measured: whether a newly bound destination reaches a running instance without a
restart; the request size the destination proxy passes; how the gateway's base hardening
(RFC-0140) treats an outlet's headers.

## 2. Words

| word | meaning |
|---|---|
| **single** (*Einzeln*) | today's mode: editor and site in one instance. The default. |
| **office** (*Redaktion*) | an instance in mode `office`: editor, drafts, versions, for one or more sites |
| **outlet** (*Ausgabe*) | an instance in mode `outlet`: serves one site, takes forms and voices, no editor |
| **site** | one website in an office: its draft, undo, versions and its targets |
| **target** | a site's link to an outlet: `test` or `production`, through one destination |
| **publication** | one version of a site, rendered for one target: the folder of fact 1 |
| **promotion** | sending the version that is live on test to production |

## 3. The modes

The mode is an instance setting `WEBBAU_MODE` = `single` (default) | `office` | `outlet`.

- **single** behaves exactly as 0.9.0. Nothing in this RFC changes it.
- **office** serves `/edit` and its APIs as today, plus a site switcher and the targets page. At
  `/` it shows a short page („Dies ist eine Redaktion; die Seiten liegen bei ihren Ausgaben“) with
  `noindex`. It renders publications but serves none.
- **outlet** serves `/` from its `public` folder, `/_form/*` as today, and the outlet API (§5).
  `/edit` answers with a page that names the office it was last published from and the date.

**Leaving the office** (*Lösen*): an outlet can be switched to `single`. It then takes its
`published.json` as the draft. The owner is never locked in: whoever holds the site's tenant
holds a working site.

**Joining** (*Übernehmen*): a site in `single` can move into an office. The office reads the
instance's current draft through the outlet API once (`GET …/v1/draft`, only offered while the
instance is still `single` and only to a coupled client), and the instance then switches to
`outlet`. Stage 2.

## 4. Targets and the flow

A site has zero, one or two targets. With none it is a draft only. With one (production) the
button reads „Veröffentlichen“, as today. With two:

1. **„Auf Test veröffentlichen“** renders the current draft for the test outlet and sends it.
2. The test outlet is opened from the editor in a new tab.
3. **„Auf Produktiv übernehmen“** is offered only for the version that is live on test. It
   renders **that version** (from `history/`, not the draft) for the production outlet and
   sends it.

**What is "the same"** (§9): not the bytes, because the address differs (fact 3), but the same
version id of the model. The office records per target which version id is live. The page shows
both and says when they differ: „Produktiv zeigt Fassung 12, Test zeigt Fassung 14“.

**The outlet tells its own address.** Before rendering, the office asks the outlet
`GET …/v1/status` for its public address (its own domain or its instance name), its last
version id and its mode. The office never guesses an outlet's address. This also catches a
destination that points at the wrong instance: the status names the outlet's site.

## 5. The outlet API

Declared in the manifest as one `apis` entry `ausgabe` at `/_ausgabe/v1`, `writes: true`. The
key of an app client passes only there (fact 6).

| call | what |
|---|---|
| `GET /status` | mode, public address, site name, live version id and time, office name, waiting voices count |
| `POST /plan` | `{version, files: [{path, sha256, size}]}` → which hashes the outlet lacks |
| `PUT /blob/<sha256>` | one file; refused if the hash does not match or the size is over the limit |
| `POST /activate` | `{version}`: builds `public.new` from the plan and the blobs, checks it, swaps it in |
| `GET /voices` | the waiting voices (as the editor's tab today) |
| `POST /voices/<id>/take` | removes a voice the office accepted or rejected |

**Transfer by hash (D8).** Images are the bulk; they rarely change. The office sends the list,
the outlet answers what it lacks, only those are sent. A publication with one changed text
moves one HTML file. The plan lives 30 minutes; blobs not used by the live folder are removed
after the next activation.

**What the outlet accepts.** Only the file names of fact 1: `index.html` in the root or in one
slug folder, `img/<hash>.<ext>` with the image sniffing of `store_image`, and the fixed names
`sitemap.xml`, `robots.txt`, `llms.txt`, `feed.xml`, `termine.ics`, `<key>.txt`, plus
`published.json` (the model, checked with the model's own `clean`). No other path, no `..`,
no symlink, no executable. At most 300 files and 60 MB per publication (D9 asks).

## 6. Keys and hand-over

1. The outlet's tenant administrator opens „Schnittstellen“ in the portal (RFC-0147), chooses
   the outlet instance, creates an app client with a label („Redaktion Müller“), and hands it
   over as a **coupling ticket**.
2. The office's tenant administrator pastes the ticket on „Destinationen“ → „Destination aus
   Kopplung“ (RFC-0136 §15). The office's node redeems it. The key goes into the secret store.
3. The destination is bound to the office instance under the need family `ausgabe`
   (`any: true`). The office sees `OAAP_DESTINATION_<NAME>_URL` and offers it as a target.

**Why the office may "hold" what the Studio must not** (D3): it does not hold it. The platform
does, as with every destination; the office only calls the proxy. A person still decides every
publication (a click in the editor). The difference to the Studio is the frequency: a club
publishes every week, and typing a token every time would make people keep it in a sticky note.

**Revocation** is at the outlet's side: deleting the app client refuses the office's next call.
That is the owner's lever, as in RFC-0145.

**Same tenant, same node** (stage 1): the same procedure applies. There is no shortcut, so stage
1 already tests the path stage 3 uses.

## 7. The test outlet

A target marked `test` gets a publication with:

- `noindex` on every page and `robots.txt` = `Disallow: /`, whatever the site's visibility;
- no IndexNow, no `llms.txt`, no sitemap;
- a thin band at the top „Testfassung – nicht öffentlich“ (pure HTML, no script);
- forms and voices (D4): **recommended (a)** they work but create nothing. The visitor sees the
  thank-you page with the line „Testseite: nichts wurde verschickt“.

The test outlet should also be closed to the public (login at the gateway, as an instance with
`visibility: tenant`). That is the outlet tenant's setting; the office warns when `status` says
the test outlet is public.

## 8. Forms, voices and cases

- **Cases stay with the outlet's tenant (D7).** A contact message on a club's site is the
  club's mail, whoever edits its pages. The outlet keeps its own `OAAP_CASES_KEY`.
- **Voices wait at the outlet** (`voices.json` there). The office's tab „Stimmen“ reads them
  per site through `GET /voices`. „Freigeben“ puts the voice into the draft (as today, one undo
  step) and calls `take`; „Ablehnen“ calls `take`. The outlet's case for the voice stays with
  the outlet's tenant, as today.
- The office's MCP door (0.2.0, 0.8.0) gets a `site` argument; without one it answers for the
  only site or asks which.

## 9. What is taken from the Studio, and what is not

| Studio (RFC-0019/0020) | Office |
|---|---|
| test instance, production instance | test outlet, production outlet |
| promotion ships the tested artifact | promotion ships the tested **version**; the rendering differs only in the address lines (§4) |
| deploy token typed per rollout | key held by the platform as a destination; a click per publication |
| the node builds an image | nothing is built; the outlet swaps a folder |
| target node shown with its source | outlet's own `status` tells address, version and office |

## 10. Decisions (decided 2026-12-13 as recommended)

Jörg, 2026-12-13: „Wie empfohlen, dann Stufe 0 messen“. Every D below took its option (a).


- **D1 Names.** (a) *Redaktion* / *Ausgabe* (recommended: says what each does); (b) *Zentrale* /
  *Ziel*; (c) *Studio* / *Seite*.
  → **Decided 2026-12-13: (a)** (Jörg).

- **D2 Direction.** (a) push: the office sends on a click (recommended: the person's click is
  the trigger, the outlet needs no outbound access); (b) pull: the outlet fetches from the
  office.
  → **Decided 2026-12-13: (a)** (Jörg).

- **D3 The key.** (a) a destination from a coupling, the platform holds it (recommended, §6);
  (b) as in the Studio: typed per publication.
  → **Decided 2026-12-13: (a)** (Jörg).

- **D4 Forms on a test outlet.** (a) work, create nothing, say so (recommended); (b) switched
  off with a line; (c) work as in production.
  → **Decided 2026-12-13: (a)** (Jörg).

- **D5 Promotion.** (a) with a test target, production takes only the version live on test
  (recommended); (b) also directly from the draft, with a warning.
  → **Decided 2026-12-13: (a)** (Jörg).

- **D6 Who edits in an office.** (a) stage 1: the office tenant's administrators, as today
  (recommended); later a role per site; (b) a role per site from the start.
  → **Decided 2026-12-13: (a)** (Jörg).

- **D7 Cases.** (a) with the outlet's tenant (recommended, §8); (b) forwarded to the office's
  tenant.
  → **Decided 2026-12-13: (a)** (Jörg).

- **D8 Transfer.** (a) by file hash, only what is missing (recommended, §5); (b) the whole folder
  as one archive per publication.
  → **Decided 2026-12-13: (a)** (Jörg).

- **D9 Limits per publication.** (a) 300 files, 60 MB, single file 4 MB (as images today)
  (recommended; measured in stage 0); (b) other values.
  → **Decided 2026-12-13: (a)** (Jörg).

- **D10 Script ban at the outlet.** (a) the outlet serves its pages with
  `Content-Security-Policy: script-src 'none'; object-src 'none'; base-uri 'none'` and refuses
  an HTML file that contains `<script`, `javascript:` or an `on…=` attribute (recommended: the
  published HTML never has them, fact 2; a stolen key then lets someone change text, not run
  code in visitors' browsers); (b) only the header; (c) neither.
  → **Decided 2026-12-13: (a)** (Jörg).

## 11. Security requirements (proposed)

1. The outlet's key opens only `/_ausgabe/v1` of that one instance (RFC-0147 paths) and is never
   seen by a person or by the office app.
2. The outlet accepts only the files of §5 and checks every hash; a refused plan changes nothing
   (the live folder stays).
3. Activation is one move, as today; a failed activation leaves the old site up.
4. With D10 (a): no publication can bring a script to visitors.
5. Revoking the app client refuses the office's next call (measured).
6. A test outlet never writes a case and never pings IndexNow.
7. Tests carry a **bait**: a second outlet in another tenant whose destination is not bound to
   the office; no call may reach it, and a status from the wrong outlet is refused by site name.
8. The outlet's tenant log names each activation (version, office, files changed); the office's
   log names each publication and promotion.

## 12. Stages

- **Stage 0 — measure** on `oaap-test`: an `apis` entry with `writes: true` on a webbau
  instance, an app client by coupling, redeemed into a destination in another tenant, bound under
  `any: true`; whether the binding reaches a running instance; the largest body through proxy and
  gateway; revocation.
- **Stage 1 — one site, two targets**, office and outlets in one tenant on one node: the modes,
  the outlet API, transfer by hash, test rules, promotion, voices through the API, D10.
- **Stage 2 — several sites in one office**: `sites/<id>/…` instead of the single draft, the
  site switcher, the MCP door with `site`, joining a `single` instance (§3).
- **Stage 3 — across tenants and nodes**: mostly a measurement, because the destination from a
  coupling already crosses both. The Betreuer case: an office at the Betreuer, outlets in the
  clubs' tenants.
- **Later, not in this RFC:** an outlet without OAAP (plain web space, SFTP, a Git pages host).
  The folder is static and would fit; forms would have to post back to an OAAP door.

## 13. Stage 0 (2026-12-13, `oaap-test`, reference 0.1.506)

**Set-up.** A measurement copy of `webbau` 0.9.0 (never committed): manifest 0.30, a route
`/_ausgabe` with `roles: [user]`, `apis: [{name: ausgabe, path: /_ausgabe/v1, writes: true}]`,
`destinations: [{name: ausgabe, kind: http, any: true}]`, a stub `GET /_ausgabe/v1/status` and
`POST …/echo` (bytes and SHA-256 of the body), the header `Content-Security-Policy:
script-src 'none'; object-src 'none'; base-uri 'none'` on every non-editor answer, and for the
size test a public `POST /_s0echo`. Installed three times: outlet `s0-ausgabe` (tenant `mess7`),
bait `s0-koeder` (tenant `probe6`), office `s0-redaktion` (tenant `zzz-probe`).

### 13.1 Measured

- **F1 The API needs its own route.** `apis` refuses a path under a public route (read in
  `app_apis.declaration_errors`). The outlet therefore declares `/_ausgabe` with `roles: [user]`
  next to the public `/`; the install accepted it and the registry records `apis`.
- **F2 D10 works with the app's header.** The outlet's page came through the gate with the
  app's CSP unchanged; the gate added `Strict-Transport-Security` and `Referrer-Policy`.
- **F3 Without a key** `/_ausgabe/v1/status` answers `401` with
  `WWW-Authenticate: Bearer … "a subscription key is required"`; a made-up bearer `401`.
- **F4 Size is not the platform's limit.** 1–128 MB reached the outlet whole (SHA-256 equal),
  through the public gate (128 MB in 7.9 s) and through the destination proxy from the office
  (128 MB in 10.3 s). D9's limits (300 files, 60 MB, 4 MB per file) must therefore be enforced
  by the outlet itself, before it reads a body. (That a public route takes 128 MB is a question
  for RFC-0140, not for this RFC.)
- **F5 Binding restarts the office.** `destination bind` restarted the office container (start
  time changed, a few seconds) and the variable `OAAP_DESTINATION_<NAME>_URL` was there after.
  Adding a target is therefore a short restart of the office; the editor must say so and keep
  no unsaved state in memory (it keeps none today: every change is written at once).
- **F6 A same-node target goes out and back in.** The proxy reached the outlet's public name
  over the node's public IPv4 (`X-Forwarded-For` showed the router's address). It works, and the
  IPv6 detour of the duckdns names (CS 1135) did not bite, but it depends on the router. For a
  target on the same node an internal path would be better: open (§13.3).
- **F7 Bait.** From the office, a destination of its own tenant that is **not bound** answers
  `403` „No destination is bound under this name for the calling instance“. From the bait
  instance in another tenant, every name (the office's bound one included) answers the same
  `403`. A plain destination (no key) reaches the outlet's public pages, and its API answers
  `401` (F3).
- **F8 Who may issue.** Identity's app-client door takes the tenant's id from internal callers
  (the portal passes it). The coupling is refused when the issuer does not hold the role it
  grants (`user`): a `server_admin` without `user` cannot issue an app-client ticket. For the
  outlet's own tenant administrator (the intended issuer, §6) this is no obstacle.

### 13.2 Waiting

Redeeming the outlet's ticket into a destination of the office's tenant, the outlet's `status`
with the key (which `X-OAAP-*` headers the outlet sees for an app client), revocation (removing
the app client refuses the office's next call). The app client `api:mess7-s0-ausgabe.redaktion`
exists; the ticket needs an issuer who holds `user` (F8). On `oaap-test` the only server_admin holding `user` (`klicktest`) is
inactive, and `mess7` has no tenant administrator: the ticket needs a person (§6 step 1).

Jörg, 2026-12-13: „In Stufe 1 verschieben, dann Stufe 1 bauen“. Redemption, the key's status
and revocation are measured in stage 1, with a person as the outlet tenant's issuer.

### 13.3 Open after stage 0

- F6: an internal path for a target on the same node, or accept the detour.
- F4: the outlet's own limits, measured in stage 1.

## 14. Stage 1 (2026-12-13, `webbau` 0.10.0)

### 14.1 Built

- `WEBBAU_MODE` = `single` | `office` | `outlet` (config, default `single`; manifest 0.30).
- **Outlet** (`webbau/outlet.py`): route `/_ausgabe` with `roles: [user]`, `apis` entry `ausgabe`
  with an OpenAPI file; the app answers only `X-OAAP-User = api:…` (F8 of stage 0: the app
  client's principal). `status`, `plan`, `PUT blob/<sha256>`, `activate`, `voices`,
  `voices/<id>/take`, `voices/put-back`. Checks of §5 and D9 in the app (F4); D10 by an HTML
  parser: `<script>` only as `type="application/ld+json"` (the structured data the pages carry,
  never executed), no `on…` attribute, no `javascript:`/`vbscript:` URL, no
  iframe/object/embed/base; images by content; the app's own slugs (`edit`, `img`, `healthz`,
  `mcp`) refused. Any refusal leaves the live site. A test outlet (role from the plan) answers
  forms and voices with the thank-you page and „Testseite: Es wurde nichts verschickt.“ and
  creates nothing (D4).
- **Office** (`webbau/office.py`): tab *Ziele* (bound destinations, test and production, each
  with the outlet's own `status`); „Auf Test veröffentlichen“ / „Auf Produktiv übernehmen“
  (D5: the version live on test, read from `history/`, never the draft); a version live on a
  target is kept beyond the last 20; transfer by hash (D8); IndexNow for production from the
  office, against the last shipped folder; voices read and decided at the production outlet
  through the same interface as the local store (§8); `/` a `noindex` note, robots `Disallow`.
- **Leaving** (§3): a `single` instance without a draft takes its `published.json` as the
  draft.
- Every public answer carries `Content-Security-Policy: script-src 'none'; object-src 'none';
  base-uri 'none'`, in `single` mode too (the published pages never had a script).
- Not built in stage 1: joining (§3, stage 2), the MCP door's `site` argument (stage 2).

### 14.2 Tested

`test_webbau.py` 419/419 (`single` unchanged). `test_redaktion.py` 64/64: three real processes
(office, test outlet, production outlet) with a stand-in of the gateway in front of each outlet
that sets the app client's user, the office reaching them only through
`OAAP_DESTINATION_<NAME>_URL`. Covered: refusal of a person and of a missing app-client user,
targets (unbound, twice the same), publish to test (band, `noindex`, robots, no sitemap, the
outlet's own address as canonical), the test form sends nothing, promotion (no band, indexable,
sitemap, `published.json` not served), only changed files travel, promotion never takes the
draft, D10 and path and hash refusals with the old site kept, too many files, voices accepted
into the draft and taken at the outlet, a failed acceptance puts the voice back, rejection,
revocation (stand-in) refuses with a sentence, leaving. In the browser (locally): the tab
*Ziele*, „Auf Test veröffentlichen“, „Auf Produktiv übernehmen“, the band on the test site.
Found and fixed on the way: the outlet took `edit/index.html`; version times were shown in UTC.

### 14.3 Measured on `oaap-test` (reference 0.1.506)

`vuebung-web` (single), `s0-ausgabe` (mess7) and `s0-koeder` (probe6) as outlets,
`s0-redaktion` (zzz-probe) as office, all 0.10.0. Through the gate: every public answer carries
the CSP header; `/_ausgabe/v1/status` without a key `401` on all four. In the office: the bound
destination `ausgabe-plain` (no key) is offered as a target, its status and a publication
answer „Ausgabe Test: nimmt den Schlüssel nicht an (Abo entfernt oder abgelaufen?) (401).“;
nothing is published.

### 14.4 Waiting for a person

The chain with a real key (§13.2): the outlet tenant's administrator issues the app client as a
coupling, the office tenant redeems it into a destination, publish, promote, revoke. It needs an
issuer who holds `user` (F8), i.e. a person signed in to the portal.

## Non-goals

- Changing the default: `single` stays what an installation gets.
- Collaborative editing of one site by several people at once.
- A build or image per publication: nothing is built, a folder is swapped.
- Moving cases or voices between tenants.

## Deutsche Zusammenfassung

**Worum es geht:** Heute ist eine Webbaukasten-Instanz alles zugleich: Editor, Entwurf und
öffentliche Seite. Das bleibt der Normalfall („Einzeln“). Neu kommen zwei Betriebsarten derselben
App dazu, je Instanz eingestellt:

- **Redaktion:** Editor, Entwürfe, Rückgängig und Fassungen für **eine oder mehrere Seiten**.
  Sie liefert selbst keine Seite aus.
- **Ausgabe:** kein Editor. Sie nimmt an, was eine Redaktion veröffentlicht, tauscht es in einem
  Zug aus, liefert es aus und nimmt wie heute Kontaktformular und Stimmen an.

Eine Seite in der Redaktion hat ein **Test-** und ein **Produktiv-Ziel**. Veröffentlicht wird auf
Test, „Auf Produktiv übernehmen“ schickt genau diese Fassung weiter. In SAP-Worten: Redaktion =
Entwicklungssystem, Test-Ausgabe = QAS, Produktiv-Ausgabe = PRD, eine Veröffentlichung = ein
Transportauftrag.

**Warum das schon fast da ist:**
- Das Veröffentlichen schreibt heute schon einen fertigen Ordner ohne Skript. Genau der reist.
- Die Ausgabe bietet eine kleine Schnittstelle an. Ihr Mandanten-Admin stellt dafür im Portal
  einen **App-Client** aus und gibt ihn als **Kopplung** weiter.
- Der Mandant der Redaktion löst die Kopplung **in eine Destination** ein. Den Schlüssel hält die
  Plattform, nie die Redaktion und nie ein Mensch. Das geht seit RFC-0136 §15 auch über Mandanten-
  und Knotengrenzen. Damit kann ein Betreuer die Seiten mehrerer Vereine aus einer Redaktion
  pflegen, und jede Seite bleibt im Mandanten und in der Hand ihres Eigentümers. Der zieht den
  Schlüssel jederzeit zurück.

**Was neu zu bauen ist:** die Betriebsarten, die Schnittstelle der Ausgabe, die Übertragung nach
Prüfsumme (nur was fehlt, meist eine HTML-Datei), die Regeln der Test-Ausgabe (nie in
Suchmaschinen, Formulare legen nichts an), mehrere Seiten in einer Redaktion.

**Was bleibt, wo es ist:** Nachrichten aus dem Kontaktformular werden Vorgänge im Mandanten der
Ausgabe, also beim Verein. Stimmen warten bei der Ausgabe; die Redaktion liest und entscheidet
über die Schnittstelle. Eine Ausgabe kann sich jederzeit lösen und wird wieder eine normale
Instanz mit Editor; niemand ist eingesperrt.

**Sicherheit:** Der Schlüssel öffnet nur die Schnittstelle dieser einen Ausgabe. Die Ausgabe nimmt
nur bekannte Dateinamen an und prüft jede Prüfsumme. Vorschlag D10: Die Ausgabe verbietet Skripte
per Kopfzeile und lehnt HTML mit Skript ab. Ein gestohlener Schlüssel könnte dann Texte ändern,
aber keinen Code in die Browser der Besucher bringen.

**Offene Entscheidungen D1–D10** (§10), jeweils mit Empfehlung: Namen, Richtung (Redaktion
schickt), Schlüssel als Destination, Formulare auf Test, Übernahme nur von Test, wer editiert,
Vorgänge beim Verein, Übertragung nach Prüfsumme, Grenzen, Skriptverbot.

**Stufen:** 0 messen (Kopplung, Destination, Größen, Widerruf) · 1 eine Seite mit Test und
Produktiv im selben Mandanten · 2 mehrere Seiten in einer Redaktion, bestehende Seite übernehmen ·
3 über Mandanten und Knoten (vor allem Messung) · später vielleicht Webspace ohne OAAP als Ziel.
