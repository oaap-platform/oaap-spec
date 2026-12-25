# RFC-0142: The Situation On the Go — One Picture per Role, a PWA, and Actions That Cannot Wait

- **Status:** **Accepted (2026-11-28)** — direction decided by Jörg the
  same day, D1–D8 all as recommended („Ja, wie empfohlen“).
  **Stage 0, server half, measured 2026-11-28 (§11)**; **phone half on
  Android measured 2026-11-28 (§12)** with Firefox and Chrome; iOS is
  tested with the real app (Jörg: „wir testen dann die richtige app auf
  dem Iphone … Tun wir erst einmal so, als ob der iphone Test erfolgreich
  war“). **Stage 1 built 2026-11-28 (§13, reference 0.1.413)**, on
  oaap-test; oaapx01 and a week of plausible deviations open.
  **Stage 2, first part, built 2026-12-03 (§14, reference 0.1.416):**
  pairing, device sessions, *Geräte*, several identities on one origin;
  push is the second part. Not yet measured on oaap-test (no LAN).
  **Stage 2, second part, built 2026-12-03 (§15, reference 0.1.417):**
  push beside the mail. Stage 2 is built; both parts wait for the
  measurement on oaap-test.
  **Stage 2b built 2026-12-03 (§16, reference 0.1.418):** other nodes in
  the same app (CORS for the paired origin, no push or passkey from
  them). Waits for the measurement with oaap-test and oaapx01.
  **Stage 3, first part, built 2026-12-03 (§17, reference 0.1.419):**
  the switches on the phone with the second confirmation. Waits for the
  measurement on oaap-test (maintenance on and off, `via: mobile`).
  **Stage 3, second part, built 2026-12-04 (§18, reference 0.1.420):**
  promotion and rollback on the phone, with from → to.
  **Stage 3, third part, built 2026-12-04 (§19, reference 0.1.421):**
  the bound persons see their instances, „Lage gesehen“ (D7), the
  planned reboot one day later. Stage 3 is built; short links on the
  phone for bound persons come with the campaigns (stage 4). Waits for
  the measurement on oaap-test.
  **Stage 4, first part, built 2026-12-04 (§20, reference 0.1.422):**
  the screen *Kampagnen* (RFC-0144 §4), a link paused, resumed or
  retargeted with the fingerprint, bound Verantwortliche make links for
  their instance. The chat's reading tools are the second part.
  **Stage 4, second part, built 2026-12-04 (§21, reference 0.1.423):**
  the picture as the platform's MCP source `lage` (four reading tools,
  the phone's rule) and „Frag den Assistenten“. Stage 4 is built; waits
  for the measurement on oaap-test („Was war heute los?“ answered from
  the picture, §8).
  **Amended 2026-11-28 (§4a):** several identities on one phone
  (Jörg's addition); D9–D12 decided as recommended the same day.
- **Date:** 2026-11-28
- **Authors:** Jörg (the need: „eine mobile Oberfläche … als icon auf dem
  home screen … gemäß seiner Rolle … Auffälligkeiten sehen und darauf
  reagieren“; „Ja PWA“; „Wir sollten nicht davon ausgehen, dass unsere
  Zielgruppe immer am Rechner sitzt“), Claude (design)
- **Depends on:** RFC-0143 (people bound to instances — the third audience),
  RFC-0144 (short links of a tenant — campaigns in the picture), RFC-0080
  (notifications, matters), RFC-0083 (weekly report), RFC-0141 (site check),
  I-81 (page statistics), RFC-0108 (history per instance), RFC-0059
  (maintenance, standby), RFC-0092 (login required), RFC-0136 (coupling by
  QR), I-41 (an assistant has no rights of its own)
- **Changes (when accepted):** `oaap.core.portal` (the PWA under `/m`, a
  page *Geräte*), `oaap.core.identity` (device credentials), 
  `oaap.core.notifications` (a delivery channel *push*), a new capability
  `oaap.core.situation` (the picture), later `oaap.ai.mcp-gateway` (reading
  tools over the picture)

## Summary

The people the platform is for — the owner of a server, a tenant's
administrator, the person who looks after a club's web site — are not at a
desk when something happens. Today they get a mail and have to open a
laptop to understand it and to act.

This RFC adds **one picture of the situation per role** — what is unusual
now, what changed this week, what is open — computed on the node, and a
**progressive web app** (PWA, an installable web page) that shows it on a
phone's home screen. A phone is **paired** with a person's account from the
portal. The app shows only what the person's role lets them see: the node
for a `server_admin`, the tenant for a `tenant_admin`, their instances for a
person bound to instances (RFC-0143). **Notifications arrive as push**
besides mail. A short list of **actions that cannot wait** — maintenance on
and off, require login, restart, back to the previous version, test to
production, shut out AI fetchers, pause a short link, postpone a planned
reboot — can be taken from the phone, each confirmed with the phone's
fingerprint or face. Later the same picture is the AI chat's reading
material: „Was war heute los?“.

The phone gets **no rights of its own**: every action is the request the
portal already sends to the node, and the node judges it again.

## 1. Why one picture, not three screens

The mobile view, the weekly report and the chat need the same facts. Built
three times they will disagree. So the platform gets one module that
answers, for a person and a scope, *what is the situation*:

- **Unusual now** — open matters (RFC-0080), red points of the site check,
  instances down or in maintenance, a disk filling, a planned reboot.
- **Different from usual** — today and this week against the weekly mean of
  the weeks before, for the numbers the node already keeps: page views and
  visits, 404s, search engines, CPU and memory per instance (RFC-0108),
  short-link clicks (RFC-0144). Only deviations a person would act on are
  shown („3× so viele 404 wie üblich“), never a table.
- **What happened** — actions of the week from the audit logs (who put what
  into maintenance, promoted, restarted), backups, updates.
- **What is coming** — a planned reboot, a certificate that ends soon, a
  waiting promotion.

The rule that already makes `site.notfound` quiet is the rule here:
compare with the person's own history, and say nothing when nothing is
unusual.

## 2. The picture — `oaap.core.situation`

- Computed **on the host** by the minute job's slow branch (every 5
  minutes, cheap: it reads files the node writes anyway), written as one
  view per scope: `apps/situation/node.json` and
  `apps/situation/<tenant>.json` (0644 for the portal, like `space.json`).
  No new collection of data — only the joining of what exists.
- **Shape:** `{measured, scope, unusual: [...], deviations: [...],
  happened: [...], coming: [...], instances: {name: {state, lights,
  views_today, views_week, cpu, mem, check, links}}}`. Each entry carries
  `instance` (or none), `level` (red/yellow/info), a German sentence, and a
  link into the portal.
- **Filtered by the reader:** the portal (and later the chat's tool) reads
  the scope's view and keeps only what the person may see: a `tenant_admin`
  the tenant's view, a bound person (RFC-0143) the entries of their
  instances. The filter is one function, used by every surface (the rule
  „zwei Wege, eine Regel“).
- Nothing in the picture is a secret: no content of an app, no addresses,
  no names of visitors. The same sentence-level facts a mail carries.

## 3. The PWA

- **Where:** `/m` on the node's address and on a tenant's place (its own
  domain, RFC-0115), served by the portal: a manifest, a service worker, a
  few kilobytes of HTML/JS of our own, no framework, no external font or
  script. Installable on Android (Chrome) and iOS (Safari, „Zum
  Home-Bildschirm“).
- **Screens:**
  1. **Lage** — the start: unusual entries first, red before yellow, each a
     tap into its instance; „Alles ruhig“ when nothing is.
  2. **Instanzen** — the person's instances with state, a light, today's
     views against usual, CPU/memory; one instance opens its detail: page
     statistics of 7 days, site check, short links, recent actions, and the
     action buttons the person may use.
  3. **Kampagnen** — the person's short links and campaigns (RFC-0144),
     clicks per day as a small chart.
  4. **Woche** — what happened and what was different, the weekly report in
     short.
- **Offline:** the last picture is kept on the phone and shown with its age
  („Stand 14:32“); actions need a connection.
- Light and dark, large touch targets, German.

## 4. Pairing a phone

- In the portal a person opens **Geräte** (their own menu) and „Handy
  koppeln“: the page shows a **QR code and a short code** valid for 10
  minutes. The person opens `/m` on the phone, installs it, opens it from
  the home screen and scans the code (or types it). The phone then creates
  a **device key** — a passkey (WebAuthn) bound to that phone, with
  fingerprint or face to use it — and the node records it under the
  person: `{device, name, created, last_seen, by}`.
- **Why the installed app scans, not the camera:** on iOS an installed web
  app keeps its own storage, separate from Safari; a pairing finished in
  Safari would not reach it (to measure, stage 0).
- The device opens a **session of its own**, short (hours), renewed with the
  device key; the portal's session is not shared. **Geräte** lists every
  paired phone with its last use and a button „Trennen“; a `server_admin`
  may separate any device of the node, a `tenant_admin` those of the
  tenant's people. Losing a phone = one tap in the portal.
- A person leaving the tenant (account disabled) loses every device at
  once.

## 4a. Several identities on one phone (amendment 2026-11-28)

Jörg: „Ich muss auf einem Smartphone mit verschiedenen Identitäten arbeiten
können.“ The cases:

| Case | Example | What it needs |
|---|---|---|
| one account, several roles | `server_admin` who is also a tenant's `tenant_admin` | nothing — the picture already shows what the roles allow |
| several accounts on one node | a personal administrator account and an account in a tenant's realm | several pairings on **one origin** |
| one person on several nodes | oaap-test, oaapx01, oaapx02 | pairings with **other origins** |
| a tenant's own place (D8) | a club's domain | its own installed app, or a pairing with that origin |

**A pairing is one identity.** The app keeps a list of pairings — node,
origin, account, tenant, role scope, device key, a label and a colour
chosen at pairing („Privat“, „bec“, „oaapx01“). „Handy koppeln“ from a
second account **adds** a pairing, never replaces one.

- **Device sessions are bearer tokens, not cookies.** A browser keeps one
  cookie per origin, so one origin could hold one session only. Each
  pairing's session token lives in the app's own storage under the pairing
  and is sent by the app in `Authorization`; `/m/api` ignores the
  gateway's login cookie. Several identities on one origin are then just
  several tokens.
- **One passkey per pairing.** WebAuthn allows several credentials for the
  same site with different user handles; the app asks for exactly the
  pairing's credential (`allowCredentials`), so the phone never offers a
  chooser of accounts and a fingerprint never confirms for the wrong one.
- **Switching.** The top bar shows the active identity — label, colour
  band, role. One tap switches. A view **„Alle“** merges the *Lage* of all
  pairings, each entry marked with its identity, red before yellow;
  instances, detail and actions always belong to one identity.
- **An action names its identity.** The confirmation reads „Als *joerg* ·
  *oaapx01* · server_admin: Wartung an für *shop*?“; the audit records the
  account as today, with `via: mobile` and the device.
- **Other nodes in the same app.** The app on its home origin calls
  `https://<other node>/m/api` with that pairing's token; the other node
  answers CORS only for the origins it has paired (the pairing records the
  home origin). A passkey is bound to its domain (RP ID): a page on one
  node cannot use a passkey of another node's domain. So a foreign
  pairing's device key is a **non-extractable WebCrypto key** (ECDSA
  P-256) made in the app and registered with the foreign node; renewals
  are signed with it, and the second confirmation of an action is the home
  origin's passkey, checked on the phone, before the request is signed.
  WebAuthn's *related origins* (one passkey for several domains through a
  `/.well-known/webauthn` list) would be simpler but is not relied upon —
  to measure.
- **Push from several identities.** A Web Push subscription belongs to one
  origin and one VAPID key. On the same origin one subscription serves all
  its pairings; the node maps it to them and the message names the
  identity: „[oaapx01 · bec] Instanz ausgefallen: shop“. A foreign node
  cannot send to a subscription made for another node's key: first **no
  push from foreign pairings** — their picture is fetched when the app
  opens, mail stays the reliable channel; later a relay through the home
  node's coupling (RFC-0136).
- **Separating.** Each pairing is listed under *Geräte* of its own node and
  separated there. On the phone, „Abmelden“ per identity removes its token
  and key and tells the node. A lost phone means one tap per node; the
  home node's *Geräte* lists the phone's foreign pairings as a reminder.
- **Identity lock** (optional, per pairing): opening that identity asks
  for the fingerprint or face each time — for a phone that is handed
  around.
- **A tenant's own place** installs as its own app with its own icon (on
  iOS every origin is its own installed app with its own storage) — what a
  club's people do. Someone who looks after several places may pair the
  tenant's origin into their home app instead.

## 5. Push

- A new delivery channel **push** beside mail (`oaap.core.notifications`):
  for the matters and events that already exist, routed as today; a person
  with a paired device may switch push on per type for themselves.
- **Web Push with the node's own VAPID key** (the platform already makes
  such keys, `oaap.apps.runtime` 2.8). The message passes through the
  phone's vendor (Apple, Google), end-to-end encrypted by the Web Push
  standard; still, the **payload is short** (D5): subject only, e.g.
  „[bec] Instanz ausgefallen: shop“, the detail is fetched when the app
  opens.
- A node without an external name, or a phone that has not been seen for
  30 days, gets no push; the mail stays the reliable channel.

## 6. Actions on the phone

Jörg: the people the platform is for are often not at a computer, and
**time-critical actions** belong on the phone. Claude's recommendation —
what cannot wait, can be undone, and already exists as a request the node
judges:

| Action | Why it cannot wait | Who may | Exists as |
|---|---|---|---|
| **Wartung an / aus** (with a sentence for visitors) | a broken release, an embarrassing page | instance admins, bound *Betreuer* | `maintenance` |
| **Anmeldung erzwingen / freigeben** | something is public that should not be | instance admins, bound *Betreuer* | `login-required` |
| **Neu starten** | the app hangs | instance admins, bound *Betreuer* | `restart` |
| **Aufwecken** | a sleeping instance is needed now | instance admins, bound *Betreuer* | `wake` |
| **Zurück zur vorigen Version** | the last update broke it | instance admins, bound *Verantwortliche* | `rollback` / `oaap-prev` (stage 0 confirms the door) |
| **Test → Produktion** | the fix is ready, the event starts tonight | instance admins, bound *Verantwortliche* | `promote` |
| **KI-Abrufer sperren** | a crawler takes the site down | instance admins, bound *Betreuer* | `ai-fetchers` |
| **Seiten-Check: Jetzt prüfen** | did the fix work? | as the check | `site-check` |
| **Kurzlink pausieren / Ziel ändern** | a printed campaign points to a dead page | link owner, bound *Verantwortliche* | RFC-0144 |
| **Geplanten Neustart verschieben** | it would hit the club's live event | `server_admin` | `reboot at … / cancel` |
| **Lage gesehen** | the others need to know someone is on it | anyone who receives it | new: an acknowledgement on a matter, shown to the others, mails nothing |

**Never on the phone** (D6): removing an instance or data, users and roles,
tenants, domains, keys and secrets, the server's package updates, backups
and restores. They are rare, hard to undo, and need a screen.

**How:** each button sends the request the portal sends today, through the
same spool and the same host judgment, with the device's person as actor
and `via: mobile` in the audit. Before it is sent the phone asks for the
fingerprint or face again (a WebAuthn assertion with user verification, not
just the session) — a stolen unlocked phone does not suffice. A promotion
or a rollback shows what it will do (version from → to) and asks once more.

## 7. The chat (last stage)

The picture becomes a reading tool of the MCP gateway: `lage_heute`,
`lage_woche`, `instanz_lage(name)`, `kampagnen(...)`, filtered by the same
function as the PWA for the person who asks. The chat answers „Was war
heute los? Was war anders? Welche Aktion lief diese Woche gut?“ from it.
It **proposes** actions and links to the button; it never triggers one
(I-41). In the PWA a small „Frag den Assistenten“ opens the tenant's chat
with the question prefilled, when the tenant has one.

## 8. Stages

| Stage | Content | Done when |
|---|---|---|
| 0 | Measure: install `/m` (a test manifest + service worker) on Android and iOS behind the gateway's login; whether the installed app keeps its own storage on iOS; WebAuthn in the installed app; **two passkeys of one site in the installed app, one chosen by `allowCredentials`; a CORS call from the installed app to another node** (§4a); a Web Push from oaap-test through Apple and Google; the rollback door; the size and time of computing the picture on oaapx01 | a table in this RFC |
| 1 | The picture (§2) for node and tenants; the PWA read-only (§3, Lage + Instanzen + Woche) for `server_admin` and `tenant_admin`, signed in with the normal login | Jörg sees oaap-test and oaapx01 on his phone; the picture's deviations are plausible for a week |
| 2 | Pairing and device sessions (§4), *Geräte* in the portal; push (§5); **several identities on one origin** (§4a: tokens, one passkey per pairing, switcher, „Alle“) | a phone paired, separated, a matter arrives as push; two accounts of oaap-test on one phone, each action under the right one |
| 2b | **Other nodes in the same app** (§4a: WebCrypto device key, CORS for the paired origin, no push from them) | oaap-test and oaapx01 in one app, „Alle“ shows both |
| 3 | Actions (§6) with the second confirmation, „Lage gesehen“; bound persons (RFC-0143) see their instances | maintenance on and off from the phone on oaap-test, the audit says `via: mobile` |
| 4 | Campaigns in the PWA (RFC-0144); the chat's reading tools (§7) | „Was war heute los?“ answered from the picture |

## 9. Non-goals

- A native app, an app store, an SDK.
- Administration on the phone (§6 „never“).
- New data collection: the picture joins what the node has.
- A second login system: pairing adds a device key to an existing person.

## 10. Decisions

*Decided by Jörg 2026-11-28 (the direction):*

- **P1 — PWA**, not a store app („Ja PWA“).
- **P2 — Time-critical actions belong on the phone**; Claude recommends
  which (§6, D6 below).
- **P3 — People are bound to instances with roles** (RFC-0143) and see
  their instances on the phone.
- **P4 — The short-link service belongs to the tenant and the platform
  knows it** (RFC-0144); campaigns appear in the picture by role.
- The order of §8 („Deine Empfehlungen passen“).

*Decided by Jörg 2026-11-28 („Ja, wie empfohlen“) — D1–D8 all as recommended:*

- **D1 — Where is the picture computed?** Recommended: **on the host, as a
  view file per scope** (§2) — the portal stays a reader, as for `space`
  and `upgrade`. Alternative: the portal computes on each request.
- **D2 — Pairing.** Recommended: **QR + short code from the portal,
  scanned in the installed app, passkey on the phone** (§4). Alternative:
  the normal login inside the app, then „remember this device“ — simpler,
  but a login on a small screen with the realm's full flow.
- **D3 — Session length on the phone.** Recommended: **8 hours, renewed
  silently with the device key; actions always confirmed again**.
- **D4 — Push for whom?** Recommended: **each person switches it on for
  themselves per type**; the tenant's routing decides what exists, the
  person what reaches their phone.
- **D5 — What does a push say?** Recommended: **the subject line only**
  (tenant, type, instance) — the vendor's service sees no detail.
  Alternative: no content at all („Neue Meldung“).
- **D6 — The actions.** Recommended: **the table of §6, and „never“ as
  listed.**
- **D7 — „Lage gesehen“.** Recommended: **yes** — an acknowledgement on an
  open matter, visible to everyone who received it, mailing nothing; it
  does not close the matter.
- **D8 — The PWA also at a tenant's own domain?** Recommended: **yes**
  (`/m` at the tenant's place), so a club's people install „their“ app,
  not the node's.

*Amendment 2026-11-28 — several identities on one phone (§4a). Decided by
Jörg 2026-11-28 („Wie empfohlen“) — D9–D12 all as recommended:*

- **D9 — One app with several identities, or one app per identity?**
  Recommended: **one app with a switcher and „Alle“**; a tenant's own place
  may still be its own app.
- **D10 — Other nodes in the same app?** Recommended: **yes, as foreign
  pairings** (WebCrypto device key, CORS only for the paired origin), as
  stage 2b after several identities on one origin are measured.
  Alternative: one installed app per node.
- **D11 — Push from other nodes?** Recommended: **none at first** (fetched
  on opening, mail stays); a relay through the coupling later.
- **D12 — Identity lock.** Recommended: **optional per pairing, off by
  default** — actions are confirmed with the fingerprint anyway.

## 11. Stage 0, the server's half (2026-11-28, reference 0.1.405)

**The cost of the picture.** The files a run would read (per-instance
metrics, page statistics, site checks, the node's `apps/*.json`): oaap-test
134 files, 0.7 MB, read in 0.02 s; oaapx01 163 files, 1.0 MB, 0.01 s. Every
five minutes is no load — D1 holds.

**F1 — „Zurück zur vorigen Version“ exists for few instances.** The
request `rollback` reinstalls a *retained package* — only instances that
came as an artifact keep them. Production instances with an older
retained package: oaapx01 **7 of 50** (the other 42 came from Git or the
store), oaap-test 2 of 37. For a Git or store instance the previous image
is kept (`oaap-prev/<instance>:prev`, RFC-0128), but no request goes back
to it. The phone shows the button only where a way back exists; a way back
for Git and store instances (the previous version from the store, or the
kept image) is a gap of its own, to be closed before stage 3.

**The worker judges the role now** (RFC-0143 §9, F1, fixed in 0.1.405):
the actions of §6 are requests the worker itself refuses to anyone who is
not an administrator of the instance — the precondition for sending them
from a phone.

**Not measured — needs a phone (Jörg):** installing `/m` on iOS and
Android behind the gateway's login; whether the installed app on iOS keeps
its own storage (pairing inside the app, §4); a passkey created in the
installed app; a Web Push from oaap-test arriving through Apple and
Google. Stage 0 finishes with these; a test page on oaap-test is the next
step.

## 12. Stage 0, the phone's half on Android (2026-11-28)

**The instrument.** `oaap-lab/m-probe`: one page behind the platform's
login, installable, five measurements with a button each; every result
goes to the server. On oaap-test as `mprobe`
(`https://mprobe.oaap-test.oaap-demo.duckdns.org/`, through the edge) and a
partner `mprobe2` under another name for the CORS call. The push key is
generated by the platform (`generate: vapid`) — its first real user.

**Measured by Jörg: Firefox 160 on Android 16** (17:06–17:15 UTC):

| Question | Result |
|---|---|
| install behind the login (manifest with `crossorigin="use-credentials"`) | **yes** — manifest, icons and service worker were fetched *with* the session; the app starts standalone from its `start_url`. Variant B (manifest outside the login) not needed |
| the installed app's storage | **shared** with the browser, both directions, several times |
| two passkeys of one site, one chosen by `allowCredentials` | **yes** — A created in the browser, B in the app (platform authenticator); "only B" → B, "only A" → A, free → a choice |
| Web Push with the app open | **arrives** — Mozilla's push service, 201 in 340–350 ms |
| Web Push with app and tab swiped away (sent from the node) | **arrives** — Mozilla 201 in 310 ms, the notification appeared (Jörg) |
| `fetch` with `Authorization` to another origin (CORS) | **yes** — preflight and call through the gateway's public route, 200; 617 ms in the browser (first call), 33 ms in the app |

**Then with Chrome 158 on Android** (17:21–17:23 UTC):

| Question | Result |
|---|---|
| install | **yes** — Chrome offered it (`beforeinstallprompt`), dialog accepted, `appinstalled` |
| storage | **shared** with the browser |
| passkey | A created in the browser (platform authenticator); the choice by `allowCredentials` was measured with Firefox only — on Android both use the system's credential manager |
| Web Push through **Google FCM**, app closed | **arrives** — FCM 201 in 159 ms; the service worker's report reached the server ("no window open"), the tap opened the installed app (`src=push`) |

**F1 — roles are compared literally.** The first attempt as `oaap-admin`
got "Forbidden: missing role": the route said `[user]`, the account has
`admin, keyuser, server_admin`, and identity knows no ranking. The route of
`/m` (stage 1) names the administrators' roles explicitly.

**F2 — a woken service worker may not reach the server.** With the app
closed, Firefox showed the notification, but the service worker's report
of it never reached the server (Chrome's did). Proof of a push is what the person sees; "Lage
gesehen" (D7) is reported when the app opens, not from the push handler.

**On Android, §4 holds without the iOS question**: the installed app shares
the browser's storage, so pairing in the browser or in the app is the
same. Several identities on one origin (§4a) work at the passkey level:
`allowCredentials` chose the right one every time.

**Still open:** everything on iOS (no device); a partner on a really
different node (the partner here is another name on the same node — for
the browser the same thing).

**Stage 0 is done for Android.** The way for stage 1 (picture and PWA,
reading only) is clear; iOS is measured when a device is at hand.

## 13. Stage 1: the picture and the phone, reading only (2026-11-28, reference 0.1.413)

Jörg: „Starte Stufe 1 — wir testen dann die richtige app auf dem Iphone.“
Stage 1 assumes the iOS questions of §4 go well; if they do not, Jörg
reports it.

**Built:**

- **The picture** — the capability `oaap.core.situation` 0.1
  (`platform/services/situation.py`, pure): every five minutes from the
  minute job's `metrics sample`, never during the backup; one file per
  scope under `apps/situation/` (0644); `oaap metrics situation` writes it
  at once. Unusual, deviations, happened, coming, instances as in §2; the
  thresholds and their reasons in the capability.
- **Who reads what** — `situation.pick`, one function: `server_admin` the
  node (at a tenant's place that tenant), `tenant_admin` their tenant
  (another tenant's place: refused), anyone else refused.
- **The phone** — `oaap.core.portal` 0.3.75, 2.29: `/m/` with *Lage*,
  *Instanzen*, *Woche* and an instance's detail; installable, offline
  with the last picture and its age; named after the tenant at its place
  (D8).
- **F1 of §12 at the portal** — no gateway route of its own: the
  portal's catch-all already sends every signed-in person to the portal,
  and the portal asks for `server_admin` *or* `tenant_admin` itself
  (any of, not a literal list). `oaap-admin` (`admin, keyuser,
  server_admin`) gets the node.
- `test_situation.py`: 55 checks (the picture, the scopes, `pick`, the
  writing on the node, the routes); it bites without the comparison with
  the own history and without the role rule.

**Measured on oaap-test** (16 tenants, 54 instances):

| | |
|---|---|
| one run (`oaap metrics situation`, Python's start included) | 1.2 s |
| node view | 39 KB on disk, 32 KB through the API, 3 KB gzipped |
| tenant views | 16 files, 0.2–23 KB |
| `/m/`, manifest, worker, icons, API (inside the gateway) | 0.10–0.28 s each; page 11 KB |
| without a session, through the edge | 303 to the login with `next=/m/` |
| a caller with only `user` | 403 with the sentence |
| the node's view | 9 unusual (open matters: server updates, image corrections, one red site-check point), 0 deviations, 0 coming, 35 actions of the week; lights 46 green, 4 yellow, 4 grey |

**F1 — a summary matter is no instance.** `advisory.image` is opened per
tenant with `instanz: "10 Instanzen"`; the first run printed „10
Instanzen: Sicherheitskorrekturen …“ as if it were one. A matter names an
instance in the picture only when the node has one by that name;
otherwise the sentence leads („Sicherheitskorrekturen … offen: 10
Instanzen“).

**F2 — a switch needs its direction.** „Wartung umgeschaltet“ four times
says nothing; the audit's `detail` (`on`/`off`) gives „Wartung an“ and
„Wartung aus“.

**Open for stage 1's „done when“:** Jörg sees oaap-test on his phone
(Android and iPhone) and oaapx01 — that needs the fleet update with his
word; the deviations are plausible for a week.

## 14. Stage 2, first part: pairing, device sessions, several identities (2026-12-03, reference 0.1.416)

Jörg: „Weiter mit RFC-0142 Stufe 2“. Stage 2 comes in two parts: this one
(pairing, *Geräte*, several identities on one origin), then push (§5).

**Built:**

- **Identity** (`oaap.core.identity` 0.6.21, 2.17; `services/devices.py`,
  pure): a pairing code from the portal (8 characters, 10 minutes, once,
  bound to the host); `POST /auth/device/pair` with the public half of a
  device key the app made; a device token `oaapd_…` for 8 hours; silent
  renewal with the device key's signature; a passkey registration; the
  list and „Trennen“ per actor; audit `device.pair`, `device.passkey`,
  `device.revoke`. The device token is a third method of
  `resolve_principal` and counts **only** at `/verify?device=1`.
- **Gateway** (`appctl.mobile_routes`, and the base Caddyfile's `:80`):
  `/m/api/*` asks identity with `device=1`; the shell (`/m/`, manifest,
  worker, icons) without a session cookie is a public route with the
  identity headers stripped.
- **Portal** (`oaap.core.portal` 0.3.78): the page **Geräte**
  (*Menschen & Zugänge*): „Handy koppeln“ shows the code and a QR code of
  `https://<host>/m/?pair=<code>`; the list with „Trennen“. The app keeps
  **identities** (token in `Authorization`, key in IndexedDB), the screen
  **Konten** with the switcher, **„Alle“**, „Fingerabdruck hinterlegen“
  and „Abmelden“; without a pairing it works as in stage 1.
- `test_devices.py`: 95 checks (codes, tokens, renewal, passkey, the doors
  of identity, two accounts on one phone, separating, deactivated and
  moved people, both gateway doors, the portal's page and the app); it
  bites without the `device=1` rule (four checks red).

**Decisions made while building** (within D2, D3, D12):

- **B1 — Two keys, two jobs.** The silent renewal of D3 cannot be a
  passkey: a WebAuthn assertion shows the phone's sheet each time, and
  D12 says opening asks nothing by default. So the renewal uses a
  **WebCrypto device key** (P-256, not extractable, in IndexedDB) -- the
  key §4a already plans for foreign nodes, here for every pairing. The
  **passkey** is registered at pairing (a button, so the tap is the
  gesture Safari wants) and kept for the second confirmation of actions
  (stage 3) and the identity lock.
- **B2 — The token reaches `/m/api` only, and carries `server_admin`.**
  Unlike an API key (RFC-0027 D2): it lasts 8 hours, is renewed only
  with the phone's key, and identity refuses it on every other route --
  the `device=1` in the gateway's `uri` is written by appctl, never by a
  client.
- **B3 — The shell is public without a cookie, normal with one.** A paired
  app on iOS has no cookie of the browser; the shell carries nothing
  personal. With a cookie (a signed-in browser, Android's shared storage)
  the shell takes the normal way, so the operator's app keeps the node's
  name from stage 1. The node's alias and colour also come with the
  picture (`who`), for the paired app.
- **B4 — Pairing is for those who see a picture** (`server_admin`,
  `tenant_admin`, as `situation.pick`); bound persons follow with stage 3.
  Identity itself pairs any human account; the portal decides who gets
  the button.
- **B5 — Scanning:** the QR code carries `/m/?pair=<code>`; the phone's
  camera opens it, the form is prefilled. On iOS the camera opens Safari,
  not the installed app -- there the code is typed (8 characters, no
  confusable ones). No scanner inside the app (BarcodeDetector is missing
  on Firefox and iOS).

**Open for stage 2's „done when“:** measure on oaap-test (pair a phone,
two accounts, „Alle“, separate in the portal) -- the PC had no way into
the LAN on 2026-12-03; then push (§5) as the second part.

## 15. Stage 2, second part: push (2026-12-03, reference 0.1.417)

Jörg: „Mach weiter mit dem Push-Teil“. §5 built, within D4, D5, D11.

**Built:**

- **The channel** (`oaap.core.notifications` 0.20, 2.10): in the minute
  job, beside the mail of each notification, once. Who: the
  administrators of every scope whose routing sends the type now; when:
  opening, event, reminder (not a closing, not a test); what: the type's
  subject line with its symbol.
- **identity** (`oaap.core.identity` 0.6.22): the node's VAPID key (made
  by identity, kept in its data), `/auth/device/push` (key, the person's
  types, on/off per pairing), `/internal/devices/push` (send). The
  person's choice is one per person (D4); switched on, the critical and
  health types are chosen.
- **`services/webpush.py`**: RFC 8291 encryption and RFC 8292 VAPID with
  `cryptography` only -- no `pywebpush`; the RFC's test vector comes out
  byte for byte. Known push services only.
- **The app** (`oaap.core.portal` 0.3.79): „Push einschalten“ and
  „Welche Meldungen“ per identity on *Konten*; the service worker shows
  the push, a tap opens the identity it was for.
- `test_push.py`: 92 checks; it bites without the list of push services
  (six checks red) and without the „once“ (one red).

**Decisions made while building:**

- **B6 — identity sends, not the host.** The host decides who a message
  is for (routing and roles live there); identity knows the phones and
  has `cryptography` -- the host's Python has no crypto library and gets
  none for this. The hand-over is one call per minute and only when some
  phone has push on.
- **B7 — Known push services only.** The endpoint comes from a phone; a
  node that posts wherever a paired person points it would be a door
  into its own network. The list: Google FCM, Mozilla, Apple, Microsoft
  WNS (all measured or documented browsers).
- **B8 — The choice is per person, the subscription per phone.** D4 says
  „for themselves“; a person with two phones chooses once. Several
  identities on one phone share one subscription (§4a), so one matter is
  one push even when both accounts receive it; the push names both
  pairings and the tap opens the first.
- **B9 — Push never retried, never instead of the mail.** A push service
  that is down loses that push; the mail stays the reliable channel (§5).
  A closing is mail only -- the phone shows the calm picture when opened.

**Open for stage 2's „done when“:** measure on oaap-test with Jörg's phone
(pair, switch push on, a matter arrives as push, the tap opens the right
identity; two accounts, one push) -- together with §14's measurement.

## 16. Stage 2b: other nodes in the same app (2026-12-03, reference 0.1.418)

Jörg: „Weiter mit RFC-0142 Stufe 2b“. §4a's foreign pairings, within D10
and D11.

**Built:**

- **identity** (`oaap.core.identity` 0.6.23): a pairing request whose
  `Origin` is another https host records it as the pairing's `home`;
  such a pairing gets no passkey challenge and its push is refused (D11).
  `/verify?device=1` names the home in `X-OAAP-Device-Origin`;
  `/auth/device/preflight` answers a browser's preflight for an origin
  some live pairing names; `/auth/device/*` answer CORS for any https
  origin, never with credentials; `/auth/device/foreign` keeps the home
  app's list of pairings elsewhere.
- **Gateway** (`appctl.mobile_routes`, the base Caddyfile's `:80`): the
  `/m/api` door strikes a client's `X-OAAP-Device-Origin`, sends OPTIONS
  to identity's preflight, and copies identity's header to the portal.
- **Portal** (`oaap.core.portal` 0.3.80): `/m/api` answers CORS for the
  copied origin only; a short link may come from it. The app: „Anderen
  Knoten koppeln“ (address or QR link, code), every call of an identity
  at its own node, no push or fingerprint for a foreign one, the report
  of foreign pairings home. *Geräte*: „in der App von …“, „auch gekoppelt
  mit …“, and how to pair into another node's app.
- `test_foreign_node.py`: 61 checks; it bites without the strike of the
  header at the gateway, without the preflight's pairing check and
  without D11's refusal (six checks red).

**Decisions made while building:**

- **B10 — The phone's own doors answer any https origin.** `/auth/device/*`
  want a code, a signature or a token and never read a cookie; CORS
  there without `Allow-Credentials` opens nothing a script on another
  site could use, and the app can read why a renewal failed. `/m/api`
  keeps §4a's rule: the paired origins only.
- **B11 — identity names the origin, the gateway carries it, the portal
  answers.** The origin is a property of the pairing, which only identity
  knows; the portal never learns the token. One header, struck before
  and copied at one door -- the pattern of the identity headers, for a
  header that reaches the portal only.
- **B12 — No scanner for the other node either.** Its QR code opens its
  own `/m/` in the browser (that would install its app instead); in the
  home app the person types the address, or pastes the QR link, and the
  code. The same 8 characters as at home.
- **B13 — The reminder is reported by the phone.** The home node cannot
  see the phone's other pairings; the app reports them (host and account,
  nothing else) when it pairs, logs out and opens. A list to read, not a
  door.

**Open for stage 2b's „done when“:** oaap-test and oaapx01 in one app on
Jörg's phone, „Alle“ shows both -- after stage 2's measurement on
oaap-test; oaapx01 only on Jörg's word (rollout).

## 17. Stage 3, first part: actions with the second confirmation (2026-12-03, reference 0.1.419)

Jörg: „Weiter mit RFC-0142 Stufe 3“. Stage 3 comes in two parts, like
stage 2: this one is the confirmation and the switches that cannot wait
and can be undone; the second brings promotion and rollback (with
from → to, and the gap of F1), „Lage gesehen“ (D7), postponing a planned
reboot, short links and the bound persons (RFC-0143).

**Built:**

- **`mobile_actions`** (shared by identity and the portal): the phone's
  catalogue -- maintenance, login-required, restart, wake, ai-fetchers,
  the site check's „run now“ -- with each action's fields, the cleaning,
  the digest over instance, action and cleaned fields, and the titles.
  Nothing of D6 is in it.
- **identity** (`oaap.core.identity` 0.6.24): `/auth/device/confirm`
  asks the pairing's passkey a question bound to one digest (two
  minutes, one try); `/verify?device=1` checks the answer from
  `X-OAAP-Device-Proof` (user verification required, signature, counter)
  and names the digest in `X-OAAP-Device-Confirmed`; a bad answer stops
  the call and is audited.
- **Gateway**: the `/m/api` door strikes a client's
  `X-OAAP-Device-Confirmed` and copies identity's, like the origin of
  stage 2b (`DEVICE_DOOR_HEADERS`); a site of 0.1.418 counts as stale
  and is rewritten by the update.
- **Portal** (`oaap.core.portal` 0.3.81): `POST /m/api/aktion` sends the
  spool action of the portal's button, with `via: mobile`, only when the
  confirmed digest matches what arrived; `/m/api/lage` carries the
  switches' state now. The app: a card *Aktionen* per instance, two
  taps, the visitors' sentence for maintenance.
- **Node**: the worker sets `via: mobile` for one request that names a
  person and came from the phone; `audit_tenant` adds it to each line of
  that request.
- `test_mobile_actions.py`: 77 checks, among them a real worker run
  (maintenance on from the phone → the audit line says `via: mobile`).
  It bites without the check of user verification, without spending the
  question, without the portal's digest comparison, without the strike
  at the gateway and without the audit's `via` (26 checks red).

**Decisions made while building:**

- **B14 — Stage 3 in two parts.** The first part is what „done when“
  asks for (maintenance from the phone, `via: mobile`) and everything
  that already exists as a switch with the same shape; promotion and
  rollback need a „from → to“ screen and F1's way back first, „Lage
  gesehen“ is new data, the bound persons need a picture of their own.
- **B15 — identity checks the passkey, the portal compares a digest.**
  B11's pattern again: the passkey lives with identity, the portal never
  sees it; one header, struck before and copied at one door. The digest
  binds the confirmation to instance, action and every field -- a
  different sentence for visitors does not match.
- **B16 — Two taps.** Safari wants `credentials.get()` right inside the
  gesture; the question is fetched by the first tap (it names the action,
  „Wartung an — shop“), the second answers it. That is also the „asks
  once more“ of §6.
- **B17 — Actions only from the node's own app.** A passkey belongs to
  one address: a pairing from another node's app has none here, and
  `/m/api/aktion` takes the same origin only. The phone shows where the
  action can be done instead.
- **B18 — `via: mobile` is a label, not authority.** The portal writes
  it into the request, the worker accepts it only beside a person, and
  the judgment (roles, bindings, tenant) is the same for every way in.

**Open for stage 3's „done when“:** maintenance on and off from Jörg's
phone on oaap-test, the audit says `via: mobile` -- after stage 2's
measurement (pairing, passkey) on oaap-test.

## 18. Stage 3, second part: versions with from → to (2026-12-04, reference 0.1.420)

Jörg: „Weiter mit RFC-0142 Stufe 3 Teil 2“. This part is the two version
actions of §6 -- both exist as spool requests the node judges, both need
the „from → to“ of §6. The rest of the second part moves into a third
(B19).

**Built:**

- **`mobile_actions`** (`oaap.core.identity` 0.6.25): `promote {from,
  version, now}`, `rollback {artifact, version, now}`, `rebuild-back`.
  The title is the from → to: „Test → Produktion: 1.3 statt 1.2 (aus
  shop-test)“, „Zurück auf 1.1 statt 1.2“ -- the passkey's question
  shows it, and the digest binds it.
- **Portal** (`oaap.core.portal` 0.3.82): the card *Aktionen* shows
  „Test → Produktion (1.2 → 1.3)“ on a production instance whose test
  instance (`promoted_from`, the same known tenant, tested bytes) runs
  another version; „Zurück auf 1.1“ where a retained package that does
  not run exists (the newest -- the command line's choice without a
  name); „Zurück auf das vorige Abbild“ right after a rebuild. Before
  sending, the portal compares the confirmed versions with the registry;
  a version that moved is 409, nothing sent. Promotion goes as the
  portal's `promote` (target by its tenant-local name) with `confirmed:
  false`.
- **Node**: unchanged -- `via: mobile` is generic since §17, so the
  promotion, the rollback and the rebuild's way back carry it in their
  audit lines.
- `test_mobile_actions.py`: 107 checks, among them a real worker run of
  the way back to the previous image from the phone (`instance.rebuild`
  with `via: mobile`). Six mutations make 14 checks red (the version
  comparison, the unknown-tenant guard, the envelope tick, the newest
  package only, the rebuild's state, the permission before the
  comparison).

**Decisions made while building:**

- **B19 — A third part.** „Lage gesehen“ is new data (an acknowledgement
  per matter, kept and shown), postponing a reboot needs a door at the
  node first (today only `oaap node care reboot at … | cancel` at the
  command line), the bound persons need their own picture, and short
  links on the phone belong with the campaigns (stage 4). This part is
  what exists as a request already.
- **B20 — The phone promotes only along an existing line.** Into the
  production instance the test instance was promoted into -- for
  administrators too, not only for bound persons (RFC-0143 §13). A new
  production instance or another target is the portal's form, at a
  screen.
- **B21 — The versions are fields of the confirmation.** What the phone
  showed (from, to) is hashed with the action; the portal sends only
  while it is still true. A deployment of the test instance between the
  two taps cannot ship a version nobody saw. (Between the portal's
  comparison and the node's run there is the spool's moment; the node
  promotes what the test instance runs then.)
- **B22 — A widening of the envelope is never confirmed on the phone.**
  The tick of the portal's form stays at the screen; the node refuses
  such a promotion, and the phone says so.
- **B23 — The way back is the newest package that does not run.** An
  older one is chosen at the portal's list. A Git or store instance has
  no retained package; its only way back is the image a rebuild kept.
  **F1 stays partly open:** an update from the store or from Git keeps
  no predecessor yet, so after such an update the phone has no way back
  to offer.

**Open for stage 3's „done when“:** unchanged -- maintenance on and off
from Jörg's phone on oaap-test, after stage 2's measurement.

## 19. Stage 3, third part: bound persons, „Lage gesehen“, the reboot (2026-12-04, reference 0.1.421)

Jörg: „mach weiter“ (after pushing the second part). What B19 left: the
bound persons' picture, „Lage gesehen“ (D7), postponing a planned reboot
-- which needed a door at the node first. Short links on the phone stay
with the campaigns (stage 4, B19).

**Built:**

- **Bound persons** (`oaap.core.portal` 0.3.83): `situation.pick_for`
  answers a person who administers nothing but is bound to instances
  (`bindings.working`: bound, active, the instance's tenant -- the same
  judgment as every door) with their tenant's view, cut down by
  `situation.only` to those instances; on a node without a tenant view,
  the node's, cut down the same way. Their instances and the entries
  about them; the planned reboot stays (no instance, no tenant: it stops
  theirs too); nothing about another instance, nothing of the node's
  own, no list of tenants. `switches` carries `may` per instance
  (`bindings.ACTIONS` of the binding): the app shows only those
  buttons, an observer reads. They get *Geräte* in the menu and pair a
  phone (B4 closed). The role in the top bar: „zuständig“.
- **„Lage gesehen“** (D7): a matter in the picture carries its key and
  who has seen this opening (`seen`). The app shows the names and a
  button „Gesehen“; `POST /m/api/gesehen` checks that the matter stands
  in the person's picture and queues `matter-seen` with `via: mobile`.
  The node asks `situation.may_ack` (whoever the picture shows it to),
  writes `data/notify/seen.json` (root, 0600), files `matter.seen` in
  the tenant's log and rewrites the picture at once. It mails nothing
  and closes nothing.
- **The planned reboot one day later** (`oaap.core.updates` 0.16): a new
  spool door `care-reboot` `op: postpone {at, to}`, the server_admin's.
  The node moves the stored plan to the same hour of its own clock one
  day later (`host_care.postpone_plan`) as a hand-made plan and
  announces `reboot.moved` like the command line. On the phone the Lage
  screen shows „Neustart um einen Tag verschieben (at → to)“ for the
  server_admin, confirmed with the fingerprint like every action.
- **`mobile_actions`** (`oaap.core.identity` 0.6.26): `reboot-postpone
  {at, to}`, an action of the node -- its digest names no instance
  (`instance_of`, for identity and portal alike).
- `test_mobile_part3.py`: 88 checks, among them real worker runs of
  `matter-seen` (permitted and refused, closed matter, `via: mobile`)
  and `care-reboot` (refused for a tenant_admin, for a plan that moved,
  for another target; done for the server_admin). Seven mutations make
  14 checks red (the filter of `only`, the tenant in `may_ack`, the
  opening in `seen_of`, the foreign place in `pick_for`, the plan's
  comparison at the node, the role at the portal's node action, the
  `may` list). `test_mobile_actions.py`, `test_devices.py` and
  `test_nav_view.py` follow the new menu flag and button gate.

**Decisions made while building:**

- **B24 — A bound person reads a cut-down view, never a new one.** The
  host computes no view per person: the portal cuts the tenant's view
  with one function. The planned reboot stays in it; the node's own
  matters do not.
- **B25 — „Gesehen“ asks for no fingerprint.** It mails nothing, closes
  nothing, changes nothing at an instance -- the second confirmation is
  for acts. Whoever the picture shows a matter to may mark it, an
  observer too: D7 says „anyone who receives it“.
- **B26 — The acknowledgement has its own file and belongs to one
  opening.** The minute job rewrites the matters' state; a file only the
  worker writes cannot lose an acknowledgement to that race. A matter
  that closed and opened again starts with nobody; a closed matter's
  names leave the file on the next write. At most 20 names.
- **B27 — Postponing is one day, as a hand-made plan.** The same hour
  on the node's clock (across the switch night too); urgency, reason
  and the announcement time stay, so no shorter lead comes through a
  side door. A computed plan would come back at its own time the next
  minute, so the moved one is kept as hand-made. Making or cancelling a
  plan stays at the command line.
- **B28 — An action of the node in the phone's catalogue.** Its digest
  names the instance "" -- whatever the phone sent -- so a
  confirmation cannot be replayed onto an instance and back.

**Open:** push for bound persons (`devices.push_choices` offers push to
administrators; the binding's mails stay theirs); „Gesehen“ from a
foreign pairing (its node's own app). Stage 3's „done when“ unchanged --
maintenance on and off from Jörg's phone on oaap-test, after stage 2's
measurement.

## 20. Stage 4, first part: campaigns on the phone (2026-12-04, reference 0.1.422)

Jörg: „mach weiter“. Stage 4 (§8) has two halves: the campaigns in the
PWA (RFC-0144 §4) and the chat's reading tools (§7). This part builds
the first, with what stage 3 left for it (B19: short links on the phone
for bound persons).

**What was built:**

- **The screen *Kampagnen*** replaces *Kurzlink*: what the links and
  campaigns a person may read did -- today, the last 7 days against the
  7 before, the best day, 14 days as bars, per campaign (rolled up the
  tree, indented by depth) and per link (address, target, channel,
  campaign, paused). `GET /m/api/kampagnen`, from the node's short-link
  view: nothing is collected that the portal's tab does not show already.
  The tenant's administrators read their tenant in one group; a bound
  person -- any role, an observer too -- the links their instances own
  and the campaigns of those links, one group per instance.
- **Pause, resume, retarget** as actions with the fingerprint
  (`shortlink-pause`, `shortlink-resume`, `shortlink-retarget`): the
  instance is the link's owner, the address (and for a retarget the old
  and the new target) are fields of the confirmed action, and the portal
  sends the spool action `shortlinks` only while they are still true.
  The tenant's administrators and a bound Verantwortliche of the owner
  may; the node judges again.
- **A bound Verantwortliche makes links** for one of their instances,
  chosen on the phone; the link belongs to that instance. An
  administrator's link still comes from the service itself.

**Tests:** `test_mobile_part4.py`, 59 checks (the catalogue's three
actions and their refusals; who reads which group and may change which
link; pause, resume and retarget through `/m/api/aktion` with every
refusal -- an old target, another address, another instance's link, a
caretaker, an observer, an unbound person, a digest of another target;
making a link for the own instance and never for another, a rehearsal,
another tenant or the service). Ten mutations make each at least one
check red (the owner, the old target and the address at the portal; the
role and the rehearsal for `may` and for making; the instance when
making; the administrators' owner rule; the bound person's filter; the
https rule of the catalogue). `test_mobile_part3.py`,
`test_mobile_actions.py`, `test_devices.py`, `test_push.py`,
`test_shortlinks_portal.py`, `test_nav_view.py` green unchanged.

**Decisions made while building:**

- **B29 — One screen, *Kampagnen*; making a link is a button on it.**
  The phone's bar keeps four entries. The screen shows when there is
  something to read or a link can be made.
- **B30 — Fetched when the screen opens, not with the minute's picture.**
  A tenant may have 500 links with their series; the picture stays small.
  The phone shows 14 days, the portal's tab 30.
- **B31 — Who reads follows the instance, not the creator.** RFC-0144 §4
  names the link's creator as a reader too; the provider's creator name
  is no person of the platform, so the creator reads through their
  binding or role. The node's view shows no campaigns: short links are
  per tenant.
- **B32 — A link is changed on the phone only through its owner.** A
  link made in the provider's own UI has no owner instance and is
  changed there; a rehearsal's link is never changed from the phone.
  The node's door would refuse both anyway; the phone does not offer
  them.
- **B33 — A bound Verantwortliche's link belongs to their instance.**
  RFC-0144 §2: the owner instance is what the follow-through and the
  rights are measured by. The service as source stays for
  administrators, who may make links for the whole tenant.

**Open:** the chat's reading tools and „Frag den Assistenten“ (§7,
stage 4's second half); campaign deviations in the picture and the
two notifications wait for RFC-0144 stage 3 (`link.surge`, `link.dead`).
The measurement on oaap-test with Jörg's phone covers stages 2 to 4.

## 21. Stage 4, second part: the chat reads the picture (2026-12-04, reference 0.1.423)

Jörg: „mach weiter“. The second half of stage 4 (§7, §8): the chat's
reading tools and „Frag den Assistenten“.

**What was built:**

- **The source `lage`.** The platform names it to every MCP gateway of a
  tenant, as it names the twin (oaap.data.twin §2.16): app
  `oaap.core.situation`, channel `platform`, the door on the gateway's
  site is its address (no agent key), the discovery door beside it. The
  door asks identity with the gateway's tenant and scope and the roles
  `admin, keyuser, server_admin, tenant_admin, user`, goes to the portal
  (`/situation/mcp`) and SETS `X-OAAP-Lage-Tenant`. An instance called
  `lage` with a door keeps the name; a rehearsal gateway has no sources.
- **Four reading tools** (portal `lage_door.py`, pure): `lage_heute`,
  `lage_woche`, `instanz_lage(name)`, `kampagnen(suche)` -- the names of
  §7, all `readOnlyHint: true`, fixed descriptions. A result is the
  picture of the person who asks, in German words (`auffaellig`,
  `anders_als_ueblich`, `steht_an`, `heute_passiert`, per instance
  `ampel`, `zustand`, calls against the usual), every entry with `wo`:
  the portal's page at this place, or the phone. The instructions and
  every result say that the assistant proposes and the person acts.
- **The phone's rule, through the phone's functions.** The portal reads
  with `_mobile_reader_view` (situation.pick_for and situation.only) and
  `_mobile_campaigns` -- one rule, two surfaces. The gateway's tenant is
  the place and only narrows.
- **„Frag den Assistenten“.** `/m/api/lage` names the tenant's chat
  (`who.chat`); Lage, Woche, an instance and *Kampagnen* end with a card
  that opens the chat with a started question (`?frage=…&kontext=lage`,
  the chat's draft since RFC-0118 P5) -- no change to the chat app.

**Tests:** `test_lage_mcp.py`, 84 checks (the source on the gateway's
site, its door and the header it sets, the name kept by an instance,
rehearsal, port and tenant id; the catalogue, the person rule, the four
tools and their refusals; the portal's door header, who reads what --
a tenant_admin at their own and at another tenant's door, a server_admin
at a tenant's door, a bound person and a foreign instance, an unbound
person -- and the chat on the phone). Twelve mutations make each at
least one check red (the person rule; today's filters; the door's place;
`only` for bound persons; the campaigns per person; the door header;
the chat's rehearsal and production rules; the header the door sets;
the source named; the name kept). `test_mcp_sources.py` and
`test_twin_mcp.py` now leave the platform's own sources out of their
lists (one new check: `lage` is named last); the MCP, mobile, push,
devices and situation tests green.

**Decisions made while building:**

- **B34 — The picture is a platform source served by the portal, named
  to every gateway of a tenant.** Like the twin, but without the profile
  `store`: every node has a portal and a picture. Not a tool inside the
  gateway that reads the view files: that would be a second rule for who
  reads what.
- **B35 — The door's tenant is a place, and a place only narrows.** At a
  tenant's door a `server_admin` reads that tenant's picture, never the
  node's (a chat is a tenant's); a `tenant_admin` at another tenant's door
  reads nothing. A header sent by a client cannot widen anything: the
  portal applies the phone's rule to the person either way.
- **B36 — Results name places, never actions.** `wo` is an address the
  person opens; the phone's switches and link ids stay out. A changed
  description would lock a tool in the gateway, so what changes is in
  the result.
- **B37 — The chat names roles, never persons** (changed 2026-12-15,
  Jörg: „Nur Rollen“). An entry carries `wer_rolle` (the role from the
  audit line, `root` as „Plattform“) in place of the name, and „Lage
  gesehen“ only as a count (`gesehen`). „Wer hat heute neu gestartet?“ is
  answered with the role; the person looks the name up on the phone or
  in the portal. A name never reaches a model, whatever the tenant's
  egress rule (RFC-0068) would allow. Open: whether the phone gets the
  same rule. Reference 0.1.514.
- **B38 — „Frag den Assistenten“ names the chat whenever the tenant has
  one.** Production first, never a rehearsal. The question is a draft.
  Whether the assistant reaches `lage` is the tenant administrator's
  approval in the gateway; the platform approves nothing for them.

**Open:** the measurement on oaap-test -- the gateway lists `lage`, its
tools approved and in an assistant's view, „Was war heute los?“ answered
from the picture (§8, stage 4 done); with stages 2 and 3 on Jörg's phone.
Campaign deviations and their notifications wait for RFC-0144 stage 3.

## Deutsche Zusammenfassung

**Worum es geht:** Wer für einen Server, einen Mandanten oder eine Webseite
zuständig ist, sitzt nicht immer am Rechner. Er soll Auffälliges sofort auf
dem Handy sehen und zeitkritisch reagieren können.

**Vorschlag:**
- **Ein Lagebild je Rolle**, auf dem Knoten berechnet: was jetzt auffällig
  ist (offene Lagen, rote Punkte, ausgefallene Instanzen), was anders ist
  als sonst (Zugriffe, 404, Auslastung, Kurzlink-Klicks gegen das
  Wochenmittel), was passiert ist (Aktionen der Woche) und was kommt
  (geplanter Neustart, Zertifikat). Dasselbe Lagebild speist die mobile
  Oberfläche, den Wochenbericht und später den Chat.
- **Eine PWA** unter `/m`, als Symbol auf dem Startbildschirm, Bildschirme
  Lage, Instanzen, Kampagnen, Woche. Sie zeigt nur, was die Rolle sehen
  darf: server_admin den Knoten, tenant_admin den Mandanten, gebundene
  Personen ihre Instanzen (RFC-0143).
- **Koppeln** im Portal per QR-Code; das Handy bekommt einen Passkey.
  Unter „Geräte“ lässt sich jedes Handy einzeln trennen.
- **Push** zusätzlich zur Mail, nur mit der Betreffzeile.
- **Zeitkritische Aktionen**, jede mit Fingerabdruck oder Face-ID bestätigt:
  Wartung an/aus, Anmeldung erzwingen, Neustart, Aufwecken, zurück zur
  vorigen Version, Test → Produktion, KI-Abrufer sperren, Jetzt prüfen,
  Kurzlink pausieren oder umleiten, geplanten Neustart verschieben, „Lage
  gesehen“. **Nie vom Handy:** Löschen, Benutzer und Rollen, Mandanten,
  Domains, Schlüssel, Server-Updates, Sicherungen.
- Das Handy bekommt **keine eigenen Rechte**: Jede Aktion ist der Auftrag,
  den das Portal heute schon schickt, und der Knoten prüft ihn erneut.
- **Chat** zuletzt: lesende Werkzeuge über das Lagebild; der Chat schlägt
  vor, der Mensch löst aus.

**Stufen:** 0 messen (PWA auf Android/iOS hinter der Anmeldung, Passkey,
Push über Apple/Google, Rückweg-Tür), 1 Lagebild und PWA nur lesend für
server_admin und tenant_admin, 2 Koppeln und Push, 3 Aktionen und
gebundene Personen, 4 Kampagnen und Chat.

**Entschieden (Jörg, 28.11.):** PWA; zeitkritische Aktionen aufs Handy;
Personen an Instanzen mit Rollen; Wegweiser im Mandanten, die Plattform
kennt ihn; Reihenfolge wie empfohlen. **Entschieden (Jörg, 28.11., „Ja, wie empfohlen“): D1–D8 wie empfohlen:**
Lagebild auf dem Host, Koppeln per QR + Passkey, 8 Stunden Sitzung, Push je
Person einschaltbar, Push nur mit Betreff, die Aktionsliste, „Lage gesehen“
ja, PWA auch an der Domain des Mandanten.

Stufe 0, Serverhälfte (28.11.): Das Lagebild liest je Lauf etwa 1 MB aus
rund 150 Dateien in 0,02 s — alle fünf Minuten keine Last. **Befund:**
„Zurück zur vorigen Version“ gibt es nur für Instanzen, die als Paket kamen
(oaapx01: 7 von 50 Produktivinstanzen); für Git- und Store-Instanzen liegt
zwar das vorige Abbild bereit, aber kein Auftrag führt dorthin — eine Lücke,
die vor Stufe 3 zu schließen ist. Der Worker prüft die Rolle jetzt selbst
(RFC-0143 F1).

**Stufe 0, Handy-Hälfte auf Android (28.11., §12):** Jörg hat mit Firefox
auf Android die Testseite `m-probe` auf oaap-test durchgemessen. Die Seite
lässt sich **hinter der Anmeldung installieren**; App und Browser **teilen
den Speicher**; **zwei Passkeys** einer Seite, der richtige per
`allowCredentials` gewählt; **Push kommt an**, auch bei geschlossener App;
der Aufruf an einen anderen Ursprung mit Token klappt. Befunde: Rollen
werden wörtlich verglichen — `/m` muss die Verwalterrollen nennen (F1); ein
im Hintergrund geweckter Service Worker erreicht den Server nicht sicher,
„Lage gesehen“ also erst beim Öffnen melden (F2, nur Firefox). Danach mit
**Chrome**: Installation über den Installieren-Dialog, Speicher geteilt,
**Push über Google** in 0,16 s angenommen und bei geschlossener App
angekommen. **Stufe 0 ist für Android fertig. Offen:** alles auf dem
iPhone (kein Gerät).

**Stufe 1 gebaut (28.11., §13, Referenz 0.1.413):** Jörg: „Starte Stufe 1
– wir testen dann die richtige App auf dem iPhone.“ Der Knoten berechnet
das **Lagebild** alle fünf Minuten (neue Fähigkeit `oaap.core.situation`),
eine Datei je Bereich unter `apps/situation/`. Das Portal zeigt es unter
**`/m/`** als installierbare App mit den Bildschirmen Lage, Instanzen und
Woche, nur lesend. Der server_admin sieht den Knoten, ein tenant_admin
seinen Mandanten, sonst niemand. Auf oaap-test gemessen: ein Lauf 1,2 s,
jede Seite rund 0,1 s, die Lage gepackt 3 KB. Befunde: Sammelmeldungen
(„10 Instanzen“) sind keine Instanz (F1). Wartung braucht die Richtung an
oder aus (F2). **Offen:** Jörg schaut auf dem Handy (Android und iPhone)
auf oaap-test; oaapx01 braucht das Flotten-Update mit Jörgs Wort; eine
Woche lang prüfen, ob die Abweichungen stimmen.

**Ergänzung (28.11.): mehrere Identitäten auf einem Handy** (Jörg: „Ich muss
auf einem Smartphone mit verschiedenen Identitäten arbeiten können“). Eine
**Kopplung ist eine Identität**; die App hält mehrere davon mit Bezeichnung
und Farbe. Ein zweites Konto koppeln fügt hinzu, ersetzt nichts. Damit
mehrere Konten auf demselben Knoten gehen, sind die Sitzungen der App
**Tokens statt Cookies**, und **jede Kopplung hat ihren eigenen Passkey**:
Der Fingerabdruck bestätigt immer für das gewählte Konto. Oben steht die
aktive Identität, ein Tipp wechselt; die Ansicht **„Alle“** zeigt die Lage
aller Identitäten zusammen, jeder Eintrag mit seiner Identität. Jede Aktion
nennt, als wer sie ausgelöst wird. **Andere Knoten in derselben App** gehen
als fremde Kopplung: ein Passkey gilt nur für seine Domain, darum bekommt
eine fremde Kopplung einen eigenen Geräteschlüssel; der Knoten erlaubt den
Zugriff nur von der gekoppelten App. Push zunächst nur vom eigenen Knoten,
die anderen werden beim Öffnen geholt, die Mail bleibt. Trennen je Identität
am Handy oder unter „Geräte“ des Knotens; optional fragt eine Identität bei
jedem Öffnen nach dem Fingerabdruck. Stufe 2 bekommt mehrere Identitäten auf
einem Knoten, Stufe 2b andere Knoten. **Entschieden (Jörg, 28.11., „Wie empfohlen“):** eine App mit
Wechsler und „Alle“ (D9); andere Knoten als fremde Kopplung (D10); Push von
ihnen erst später (D11); Identitäts-Sperre optional, Vorgabe aus (D12).


**Stufe 2, erster Teil gebaut (03.12., §14, Referenz 0.1.416):** Jörg:
„Weiter mit RFC-0142 Stufe 2“. Im Portal gibt es die Seite **Geräte**:
„Handy koppeln“ zeigt einen Code und einen QR-Code (10 Minuten, einmal,
nur für diese Adresse). Die App löst ihn ein und erzeugt dabei einen
**Geräteschlüssel**, der das Handy nie verlässt. Damit verlängert sie ihre
Sitzung (8 Stunden) still, ohne Fingerabdruck. Den **Passkey** hinterlegt
man mit einem Knopf; gebraucht wird er erst für die Aktionen in Stufe 3.
Das Token der App gilt **nur** für `/m/api`, sonst nirgends, trägt aber
die vollen Rollen. Die App führt **mehrere Konten** nebeneinander, mit
Umschalter, Farbstreifen und der Ansicht **„Alle“**. „Abmelden“ am Handy
oder „Trennen“ im Portal wirkt sofort. Ohne Login-Cookie liefert der
Gateway die Hülle der App ohne Anmeldung aus; darin steht nichts
Persönliches. Fünf Entscheidungen beim Bauen (B1–B5): zwei Schlüssel für
zwei Aufgaben; das Token nur für `/m/api`; die Hülle ohne Cookie
öffentlich; koppeln darf, wer eine Lage sieht; der QR-Code füllt das
Formular, auf dem iPhone wird der Code getippt. 95 Prüfungen.
**Offen:** Messung auf oaap-test (der PC kam am 03.12. nicht ins LAN),
dann Push als zweiter Teil.


**Stufe 2, zweiter Teil gebaut (03.12., §15, Referenz 0.1.417):** Jörg:
„Mach weiter mit dem Push-Teil“. Meldungen kommen jetzt zusätzlich zur Mail
als **Push** aufs gekoppelte Handy, nur die Betreffzeile. Unter *Konten*
schaltet man Push je Konto ein und wählt die Meldungsarten (Vorgabe:
kritisch und Gesundheit). Der Server entscheidet, für wen eine Meldung ist;
identity kennt die Handys, hält den Push-Schlüssel des Knotens und
verschickt. Angenommen werden nur bekannte Push-Dienste. Ein Push geht
einmal je Meldung, nie statt der Mail, nicht beim „Behoben“. Zwei Konten
auf einem Handy bekommen einen Push, nicht zwei. Vier Entscheidungen beim
Bauen (B6–B9). 92 Prüfungen, der Testvektor von RFC 8291 stimmt Byte für
Byte. **Offen:** die Messung auf oaap-test mit Jörgs Handy, zusammen mit
der von Teil 1.


**Stufe 2b gebaut (03.12., §16, Referenz 0.1.418):** Jörg: „Weiter mit
RFC-0142 Stufe 2b“. Die App eines Knotens koppelt sich jetzt auch mit
**anderen Knoten**: unter *Konten* „Anderen Knoten koppeln“, mit Adresse
(oder dem Link des QR-Codes) und einem Code aus dessen Portal. Jener Knoten
erlaubt dann genau der Herkunft dieser App, seine Lage zu lesen (CORS). Den
Preflight beantwortet identity, die Herkunft nennt `/verify`, das Gateway
reicht sie nur an der Tür `/m/api` weiter. Fremde Konten bekommen keinen
Passkey und keinen Push; von dort bleibt die Mail. *Geräte* zeigt „in der
App von …“ und „auch gekoppelt mit …“. Vier Entscheidungen beim Bauen
(B10–B13). 61 Prüfungen, die beißen. **Offen:** oaap-test und oaapx01 in
einer App auf Jörgs Handy, nach der Messung von Stufe 2; oaapx01 nur auf
Jörgs Wort.


**Stufe 3, erster Teil gebaut (03.12., §17, Referenz 0.1.419):** Jörg:
„Weiter mit RFC-0142 Stufe 3“. In der App hat jede Instanz eine Karte
**Aktionen**: Wartung an/aus, Neu starten, Anmeldung erzwingen/freigeben,
Aufwecken, KI-Abrufer, Seiten-Check jetzt. Jede Aktion fragt den
**Fingerabdruck** noch einmal, und zwar für genau diese Aktion: identity
prüft die Antwort und nennt das bestätigte Digest, das Portal schickt nur,
wenn es zum Auftrag passt. Es ist derselbe Spool-Auftrag wie der Knopf im
Portal; das Audit sagt `via: mobile`. Fünf Entscheidungen beim Bauen
(B14–B18). 77 Prüfungen, darunter ein echter Lauf des Knotens. **Offen:**
Wartung an und aus von Jörgs Handy auf oaap-test, nach der Messung von
Stufe 2. Der zweite Teil (Test → Produktion, Rollback, „Lage gesehen“,
Neustart verschieben, Kurzlinks, gebundene Personen) folgt.

**Stufe 3, zweiter Teil gebaut (04.12., §18, Referenz 0.1.420):** Jörg:
„Weiter mit RFC-0142 Stufe 3 Teil 2“. Am Handy gibt es jetzt **Test →
Produktion** (nur in die Produktion, aus deren Test-Instanz sie stammt),
**Zurück auf die vorige Version** (das neueste behaltene Paket) und
**Zurück auf das vorige Abbild** (gleich nach einem Neubau). Knopf und Frage
des Fingerabdrucks zeigen von → nach. Die Versionen gehören zur Bestätigung:
Hat sich inzwischen etwas bewegt, wird nichts geschickt. Eine Erweiterung
der Hülle bestätigt man nur im Portal. Fünf Entscheidungen (B19–B23).
**Offen bleibt F1 zum Teil:** Nach einem Update aus dem Store oder aus Git
gibt es noch keinen Weg zurück. „Lage gesehen“, Neustart verschieben (dafür
fehlt noch eine Tür am Knoten), gebundene Personen und Kurzlinks kommen in
einem dritten Teil.

**Stufe 3, dritter Teil gebaut (04.12., §19, Referenz 0.1.421):** Jörg:
„mach weiter“. **Gebundene Personen** koppeln ihr Handy und sehen die Lage
genau ihrer Instanzen, mit den Knöpfen ihrer Rolle; Beobachter lesen nur.
**„Lage gesehen“:** Eine offene Meldung zeigt, wer sie gesehen hat, und einen
Knopf „Gesehen“ -- ohne Fingerabdruck, sie mailt nichts und schließt nichts;
der Knoten prüft, wer die Meldung erhält. **Neustart verschieben:** Der
server_admin schiebt einen geplanten Neustart um einen Tag, mit Fingerabdruck
und von → nach; dafür gibt es jetzt eine Tür am Knoten. Fünf Entscheidungen
(B24–B28). 88 Prüfungen, sieben Mutationen machen 14 rot. Stufe 3 ist damit
gebaut. **Offen:** Push für Gebundene, Kurzlinks am Handy (mit Stufe 4), die
Messung auf oaap-test.

**Stufe 4, erster Teil gebaut (04.12., §20, Referenz 0.1.422):** Jörg:
„mach weiter“. Aus dem Bildschirm *Kurzlink* wird **Kampagnen**: Er zeigt,
was Kurzlinks und Kampagnen taten -- heute, 7 Tage gegen die 7 davor, den
besten Tag, 14 Tage als Balken. Verwalter sehen ihren Mandanten, Zuständige
die Links ihrer Instanzen, auch Beobachter. **Pausieren, Fortsetzen,
Umleiten** mit Fingerabdruck, nur für einen Link der Instanz und nur so, wie
das Handy ihn sah. **Verantwortliche legen Kurzlinks an**, für ihre eigene
Instanz. Fünf Entscheidungen (B29–B33). 59 Prüfungen, zehn Mutationen machen
jede mindestens eine rot. **Offen:** die Lesewerkzeuge des Chats (zweiter
Teil), Ausreißer und Meldungen der Kampagnen (RFC-0144 Stufe 3), die Messung.

**Stufe 4, zweiter Teil gebaut (04.12., §21, Referenz 0.1.423):** Jörg: „mach
weiter“. Die Lage wird eine **Quelle der Plattform für den Chat** (`lage`):
Jedes MCP-Gateway eines Mandanten bekommt sie genannt, wie den Zwilling. Vier
Werkzeuge lesen nur -- `lage_heute`, `lage_woche`, `instanz_lage`, `kampagnen`
-- und antworten, was dieselbe Person am Handy sieht (dieselben Funktionen).
Jede Antwort nennt, wo der Knopf ist; der Assistent schlägt vor, die Person
handelt. Am Handy öffnet **„Frag den Assistenten“** den Chat des Mandanten mit
einer angefangenen Frage. Fünf Entscheidungen (B34–B38); zu B37: Namen (wer
neu gestartet hat, wer gesehen hat) stehen wie am Handy in der Antwort -- ob sie
zu einem Modell außer Haus dürfen, regelt der Abfluss des Mandanten. 84
Prüfungen, zwölf Mutationen machen jede mindestens eine rot. Stufe 4 ist
gebaut. **Offen:** die Messung auf oaap-test (Quelle im Gateway freigeben, in
die Sicht eines Assistenten, „Was war heute los?“ fragen), dazu die Stufen 2
und 3 mit Jörgs Handy.

**B37 geändert (15.12., Befund V22, Referenz 0.1.514):** Jörg: „Nur Rollen“.
Die Lese-Werkzeuge des Chats nennen keine Namen mehr. Statt der Person steht
die Rolle (`wer_rolle`, `root` als „Plattform“). Bei „Lage gesehen“ steht nur
noch die Zahl (`gesehen`). Den Namen sieht die Person am Handy oder im Portal.
Offen bleibt, ob das Handy dieselbe Regel bekommt.

**Nachgeschärft (25.12., CS 1345, Referenz 0.1.564):** Die Registrierung des Fingerabdrucks trägt die Unterschrift des
Geräteschlüssels, und ein vorhandener wird nie ersetzt -- sonst hätte ein entwendetes Token sich die zweite Bestätigung
selbst gemacht. Ein zurückgesetztes Passwort trennt die Handys der Person; beim eigenen Wechsel fragt die Seite danach
(`oaap.core.identity` 0.6.39).
