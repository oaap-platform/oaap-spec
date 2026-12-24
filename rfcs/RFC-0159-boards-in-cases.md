# RFC-0159: Boards in Cases — PDCA as the First Board, Live, on a Screen Without a Sign-in

- **Status:** **Accepted (2026-12-24)** — Jörg took D1–D12 as recommended (§13: „Ja, wie empfohlen“).
  **Stage 1 built** (`vorgaenge` 0.38.0, §2c), measured on `oaap-test` in the tenant `vuebung`.
  Stage 0: measured locally (§2a) and on `oaap-test` through gateway and public edge (§2b); a night and the asset types are open.
- **Date:** 2026-12-24
- **Authors:**
  - Jörg: the need (idea I-105). PDCA is one concrete presentation of cases, for a team or a location, with
    hierarchies and assets; a view for a terminal at a workplace without a sign-in, reached by QR code or link;
    changing only after a temporary sign-in; anonymous suggestions; a digital notice board that shows changes in
    real time; several layouts; attractive, configurable cards with priority, category, time in the phase,
    resubmission, responsibility and details.
  - Claude: facts, measurement, design.
- **Depends on:** RFC-0061 and RFC-0103 (cases), RFC-0152 §5 (organisational units), RFC-0028 (terminals).
- **Relates to:** RFC-0138 (cases in the chat), RFC-0136 (one-time codes), RFC-0137 (several sign-ins),
  RFC-0102 (attachments, Draft), RFC-0031 and RFC-0125 (twin), RFC-0118 (one face), I-98 (tiles and surfaces),
  I-103 (talking to an asset).

## Summary

A **board** is a view on cases: it belongs to a unit (a team or a location), has columns, a layout and a card
design. **PDCA is the first template**, not a feature of its own. Its columns are *suggestions*, *Plan*, *Do*,
*Check*, *Act*.

A case gets the few things a board needs: a unit, a phase, the time it entered the phase, a priority, a category, a
due date and an asset. It stays the same case, with the same history, rights and doors.

A board is **live**: a change made anywhere appears without reloading, and a board that lost its connection says so.

The same board runs on a **terminal** without a sign-in. The terminal is authenticated, the person in front of it is
not. It may do two things: show the board, and take in a suggestion. To change a card, a person unlocks the
terminal for a few minutes.

## 1. Facts (read 2026-12-24: `vorgaenge` 0.37.2, platform 0.1.552)

| # | Fact |
|---|---|
| F1 | A case has kind, status, area (`queue`), responsible, assignee, resubmission date and note, and a parent. It has **no unit, phase, priority, category or due date of its own**. Deadlines exist only for the steps of a process. |
| F2 | A case refers to one object (`object_kind`, `object_id`). The field says where the case came from and is already used by child cases and apps. It is not free for an asset. |
| F3 | Organisational units live in the twin (type `Organisationseinheit`, owned by `vorgaenge`) with a code and the relation "is part of". Only processes use them, to resolve a role upwards. The app reads them with a cache of 30 seconds. |
| F4 | The app has no live update: no open stream, no polling. The game service of `oaap-games` already sends server-sent events with a counter. |
| F5 | The app's server uses one thread per connection. |
| F6 | A reporter always sees their own cases (`listing(reporter=…)`, `/platform/feedback/mine`). |
| F7 | `answered` closes by itself after 14 days without an answer (`VORGAENGE_ACCEPT_DAYS`). |
| F8 | Cases have no attachments. RFC-0102 is a Draft. |
| F9 | Terminals exist (RFC-0028 §4.2): an administrator signs in at the device and turns the browser into a terminal. Operator presence (§4.4) and step-up (§4.6) are **not built**. |
| F10 | An ordinary sign-in at a terminal **replaces** the terminal's session. Afterwards the device is no terminal any more. |
| F11 | An app cannot tell a terminal from another machine principal: no header says so. |

## 2. Measured: how far does a terminal reach today?

Local, against the real code of the identity service (`/auth/terminal`, `/verify`), with the helpers of
`test/test_api_keys.py`. Not measured on a node. The principal holds `user` and `keyuser`, the key only `user`.

| Terminal key | Enrolment | `/verify` for the chosen instance | `/verify` for another instance |
|---|---|---|---|
| limited to one instance | **403** | – | – |
| not limited | 200 | 204 | **204** |

- **M1 — A terminal limited to one instance cannot be enrolled.** The portal offers the limit ("Auf eine Instanz
  begrenzen"). The exchange checks the key without naming an instance, and a limited key refuses there, as it should.
- **M2 — An unlimited terminal opens every app of its tenant** that its principal's roles and groups allow.
- **M3 — The key's roles do not narrow a terminal session.** The app received `user,keyuser`, although the key
  carried only `user`. The same key presented directly gives `user`.

None of the three crosses the tenant boundary. For a screen anyone can touch they are too wide. Stage 2 depends on
closing them (§8.1).

## 2a. Stage 0, local part: the live board (2026-12-24)

Probe: `oaap-lab/tafel-probe`, an app with the same server as `vorgaenge`, a page and a measuring script. One Windows
computer, **no gateway, no TLS, no node**. The page ran in the browser of the Claude desktop app.

| Question | Result |
|---|---|
| Time from the change to the message | 200 open boards: half within 32 ms, all within 90 ms; none of 6,000 deliveries missing |
| Page shows a change | 32 ms in the browser, one run |
| Streams ending on schedule every 2 seconds during 160 changes | 20 boards, nothing lost, no full reload needed |
| Restart of the app with 50 open boards | all back after 0.5 s, each noticed the restart |
| Boards beyond the limit | refused with 503; the app keeps answering |
| Terminal revoked while its stream is open | still gets the number of a changed card, no content; not let in again after the stream ends; the page empties itself |
| Outage of the app | the board shows "Keine Verbindung – Stand von 06:15" and returns by itself |

What the design had not said:

- **M4 — Six open boards freeze the app in one browser.** Over HTTP/1.1 a browser opens at most six connections per
  address. With six streams an ordinary request got no answer. A page therefore **closes its stream while its tab is
  hidden** and loads the board again when it is shown. HTTP/2 lifts the limit; an address without TLS on the LAN stays on HTTP/1.1.
- **M5 — The sign of life must be an event.** A comment line keeps the connection open, but the page's script never sees it.
- **M6 — The server's queue for new connections is 5 by default.** After a restart 50 boards needed 1 to 2 seconds
  and several attempts, with 128 half a second and none. Boards also spread their reconnecting at random.
- **M7 — The counter needs an identity.** If it starts again after a restart, a board would think it is up to date.
  In `vorgaenge` it is stored with the board, so this concerns a restored backup.

## 2b. Stage 0 on the node: gateway and public edge (2026-12-24)

The same probe as an instance of tenant `vuebung` on `oaap-test`, 50 boards from one computer, signed in as a test
person (public address) or with an API key (LAN port). The computer stands in the same LAN as the nodes, so the public
way ran over the public address and the edge `oaap-demo`, but not over a foreign network.

| Question | Result |
|---|---|
| Public address, 50 boards, 30 changes | half within 97 ms, all within 155 ms; none of 1,500 deliveries missing |
| LAN port, 50 boards, 30 changes | half within 153 ms, all within 192 ms; none of 1,500 missing. Not comparable with the first line: other sign-in |
| Without a sign-in | `/karten` and `/strom` both redirected to the sign-in |
| Compression offered as by a browser | the gateway leaves the stream uncompressed and passes each event on at once |
| Restart of the app, 50 boards | all back within 3.7 s after the command, no failed attempt, each noticed the restart |
| 330 s with 50 boards | scheduled end after 300 s, nothing lost, no failed attempt |
| Gateway loads a new configuration three times meanwhile (an app installed and removed) | no stream was cut |
| Memory of the app with 50 boards | 26 MB |

The public address speaks HTTP/2, so the limit of six (M4) concerns the LAN port only. The rule for hidden tabs stays.

**Not measured:** a real browser through the gateway, more than 50 boards on the node, a night, a mobile network.

## 2c. Stage 1 as built (2026-12-24, `vorgaenge` 0.38.0)

- **Where:** `tafel.py` (data, rules, waking the streams), `tafel_web.py` (pages, JSON, stream), `static/tafel.js`.
  No change to the platform and no new route in the manifest.
- **The counter is written by SQLite triggers.** A change counts however it arrives: from the board, the case page, the
  chat, a process or another app. No code path has to remember it.
- **More precise than §4.1:** a card that goes straight from Suggestions or Plan to Check or Act also becomes
  `in_progress`. Otherwise finished work would still be called `new`.
- **Moving compares with what the person saw.** If the card has moved in the meantime, the move is refused.
- **A column hidden by the board's settings does not leave the server.**
- **Measured locally, two sessions through the app:** another person's change was reported and loaded within 75 to 224 ms
  (20 changes). A stopped server was shown on the page after 3.7 s with the time of the last state.
- **First team:** a practice team in the tenant `vuebung` on `oaap-test`. **First real use:** the "Entdecker" at the
  hackathon in the "Elbfabrik", on a tenant of their own on `oaapx03`, which Jörg sets up.
- **Measured on `oaap-test`, public address, two people signed in through Keycloak:** ten changes, each reported and loaded
  within 178 to 220 ms. No content in the stream; without a sign-in only the sign-in page. Script:
  `oaap-lab/tafel-probe/stufe1.py`.
- **Open:** two real computers with real browsers; the cut connection was seen locally only.

## 3. The board

| Field | Meaning |
|---|---|
| title, id | `/tafel/<id>` |
| unit | a unit of the twin, or none: the board then stands alone |
| area | the area (`queue`) new cards belong to. Its members are the board's team. |
| template | columns with key, title and warning threshold. First template: `pdca`. |
| categories | name, colour from the palette, symbol |
| layout, card design | §6 |
| terminal | what the terminal may show and take in, §8 |

- **A board gives no right to read a case.** A signed-in person sees the cards they may read (`can_see`).
  The terminal sees its own reduced form (§8.2).
- **A case is on a board only when somebody put it there.** No filter pulls cases in. Otherwise a complaint about
  a person would appear on the shop floor because it was filed in the wrong area.
- Boards are created and set up by those who manage areas today (`tenant_admin`, `admin`). Members of the area work on them.

## 4. What a case gets

| Field | Notes |
|---|---|
| `board`, `phase` | one board at a time; phase is a column key |
| `phase_since` | set only when the phase changes. **Time in the phase** counts from here, in calendar days. |
| `round` | starts at 1 |
| `unit` | id in the twin |
| `priority` | `high`, `normal`, `low` |
| `category` | from the board's list |
| `due` | a day |
| `asset` | id in the twin and its title at that time, separate from F2's object |

Responsible, assignee and resubmission stay as they are. Each change is an entry in the case's history, like a
status change today. These fields belong to every case, not only to PDCA.

### 4.1 Phase is not status

"Answered" does not mean "the effect was checked". Phase therefore stands **beside** the status, with few fixed links:

| Move | Effect on the status |
|---|---|
| suggestion → Plan | `new` becomes `triage` |
| → Do | becomes `in_progress`, if it was `new` or `triage` |
| → Check, → Act | none. **Never `answered`**: F7 would close the card on its own. |
| Check → Plan | none; `round` goes up by one and a reason is required |
| "Done" in Act | `closed` |
| suggestion declined | `rejected`, with a reason as today |

A closed or rejected card stays visible for 14 days and then leaves the board. The case stays.

A case that follows a process (RFC-0152) can be shown on a board, but its phase cannot be moved there: the
process says what comes next. Mapping steps to columns is a later question.

## 5. Units and hierarchy

- **One tree for teams and locations.** The unit type gets an attribute *kind*: location, area, team, workplace.
- A board shows the cards of its own unit.
- A board of an upper unit shows in addition, per lower unit, **figures**: open per phase, overdue, above the threshold.
  A figure opens the lower board if the person may read it.
- **Raising a card** makes it appear on the board of the next upper unit that has one, marked with its
  origin and a reason. It stays one case and keeps its own board. The upper level sends it back with an answer.
- **Without a twin** (a node without the `store` profile, or the twin not reachable) boards work without hierarchy
  and assets. A failed read never removes cards from a board.

## 6. Layouts and cards

| Layout | For |
|---|---|
| **Columns** | daily work |
| **Four fields** | the classic PDCA picture, suggestions as a strip above |
| **By responsibility** | the team meeting: a row per person or team |
| **Hall display** | large type, few fields, turns pages by itself; readable from some metres away |

- **Card designs:** compact, standard, large; with a photo once RFC-0102 is built.
- **Each field is set per board** to *on the card*, *in the details* or *hidden*: category, priority, time in the
  phase, due date, resubmission, responsibility, asset, round, unit, number.
- The settings belong to the **board**, so everybody in front of it sees the same. A signed-in person may switch the
  layout for themselves.
- **Colours come from the platform's palette**, light and dark. No free CSS: it would break contrast and be a
  way in for foreign content.
- Meaning is never in colour alone; a word or symbol stands beside it.
- Moving works with buttons as well as by dragging, so it works by keyboard and with gloves.
- The setup page shows a live preview.

## 7. Live

1. Every change to a card or a board raises a counter of that board, in the same transaction as the change. All
   ways in (page, chat, MCP, processes, retention) pass the same function.
2. `GET /tafel/<id>/strom` is a stream of server-sent events. An event carries **only the counter and the numbers of
   the changed cards**, never content.
3. The page then loads those cards by the ordinary way, with the ordinary checks.
4. A changed card is highlighted briefly, without motion if the device asks for less motion.
5. A sign of life every 20 seconds, as an event (M5). If it is missing, or two attempts to reconnect fail, the board shows **"Stand von 10:42"** clearly and reconnects.
   After reconnecting it loads the whole board.
6. The server ends each stream after five minutes; the browser reconnects.
7. A hidden tab holds no stream (M4).

Points 2 and 6 belong together. The gateway asks identity when a stream **opens**, not while it runs. A
revoked terminal could keep its stream. It learns card numbers for at most five minutes and no content.

Streams are limited per instance (F5). Above the limit a board asks every 15 seconds instead.

Time in the phase changes without an event. The page computes it from `phase_since`.

## 8. The terminal

### 8.1 What the platform must do first

- **P1** A terminal limited to an instance can be enrolled, and the limit holds **on every request** of its session (M1, M2).
- **P2** The key's roles narrow the session, as they do for the key itself (M3).
- **P3** A terminal can be limited to path prefixes of its instance, here `/tafel/<id>`. RFC-0147 has this for subscription keys.
- **P4** The app is told: a header `X-OAAP-Terminal` with the key's id, always set and overwritten by the gateway (F11).

The app checks as well: a request with this header reaches the board's terminal routes and nothing else, no list,
no case page, no MCP door. `is_partner()` does the same for partners today.

### 8.2 What a terminal may see

The server builds a **form of its own from a list of allowed fields**. Nothing is sent and then hidden by the page.

- title, phase, time in the phase, priority, category, due date, asset, round;
- a **public text** of the card, written by the team for the board. Not the case's description;
- instead of a person's name the **team**. A board may allow names (D8);
- **never**: comments, internal entries, reporter, files, technical data, the number of a case not on this board.

### 8.3 Pairing by QR code

A QR code must not be the key: a photo of it would open the board at home. So the direction is reversed:

1. The screen opens the address for new displays. It shows a QR code and a short number. Both are valid for five minutes, once.
2. An authorised person scans it with their own phone, where they are signed in, compares the number and
   chooses the board.
3. The screen becomes a terminal for exactly this board.

Nobody types an administrator's password on the shop floor. Revoking works as today, per device in the portal.
The existing way (signing in at the device) stays.

A **second, permanent QR code** on the board leads a person to the same board on their own phone. It is an address,
not a key: the ordinary sign-in follows.

### 8.4 Suggestions without a name

- A form with a title, a text and an optional category. After sending: "Danke. Das Team sieht sich den Vorschlag an."
- **The screen says what anonymous means:** "Ohne Namen. Gespeichert werden Text, Zeit und dieses Terminal."
- The reporter is the board, not the terminal's principal. By F6 a terminal as reporter could list the full text of
  every suggestion.
- **Before screening** the board shows only "1 neuer Vorschlag", because names or insults may be in it. A member
  screens it: put on the board, or decline with a reason.
- Limits: length, number per terminal and hour, number of unscreened suggestions. No links are made clickable.
- An operator present by badge (RFC-0028 §4.4) is **not** recorded with a suggestion.

Anonymity here is that the platform records no name. It does not protect against somebody who saw the person at the
screen or recognises the wording. It is no channel for whistleblowers, and the help says so.

### 8.5 Changing for a few minutes

A person unlocks the terminal; the terminal's own session stays underneath (F10).

- **With the phone (first):** "Bearbeiten" shows a one-time QR code; the person confirms on their own phone. No
  password on a shared device, nothing left behind.
- **With name and password at the terminal (second):** the sign-in provider keeps a session of its own in
  that browser. It must be ended on locking, and the next person must be asked again. Otherwise the next person is
  the previous one.
- The app receives the **person** with their own rights, plus P4's header. The terminal's limit to this board still holds.
- The bar shows the name and the time left. It locks after 2 minutes without input, after 10 at the latest, or by a button.
  Unsaved input is dropped.
- A badge or PIN does not unlock. RFC-0028's rule stays: the badge opens nothing.

### 8.6 Protected rooms

A terminal is meant for a room with controlled access. The pairing page says so. The platform cannot check it.

## 9. Assets

- A card points to one object in the twin, for example a machine. A board can preselect it: the terminal at press 2
  suggests press 2.
- Later the asset's page (I-103) lists its open cards.
- **Open:** the twin lets an app read only object types it contributes to or consumes, and those are declared in the
  manifest. A tenant's machine types are not known there. Stage 0 clarifies how the tenant allows a type.
  Until then a card carries the asset as text.

## 10. In the chat

- The area "Vorgänge" (RFC-0138) gets the boards of the person. The chat keeps no rules of its own: the same door,
  the same functions, the same stream.
- The MCP door gets `board_read` and `card_move`, the latter with the confirmation card (RFC-0154), so that "Was hängt
  bei uns in Check?" can be answered.

## 11. People and their data

- A name with a time in the phase on a wall can be read as monitoring of performance. The default is therefore the
  team (D8). There are no rankings and no figures per person. A company may have to involve its works council;
  the help mentions it and gives no legal advice.
- Retention stays (RFC-0061 Q6): after 12 months the reporter's data go. The public text is written for the board
  and should name nobody; the input field says so.

## 12. Stages

| Stage | Content | Done when |
|---|---|---|
| **0** | Measure: a stream through the gateway and the public edge (buffering, 50 open boards, reconnecting after a restart); a terminal's browser over a night; reading a tenant's asset type (§9) | results in this RFC |
| **1** | Case fields, boards, PDCA template, columns and four fields, cards, live, for signed-in people | a change on one computer appears on a second within 2 seconds; a cut connection is visible |
| **2** | P1–P4, pairing by QR code, terminal form, hall display, suggestions | a terminal reaches its board and no other address; the full text of a suggestion cannot be read there |
| **3** | Unlocking: with the phone, then with a password | after locking, the next person is nobody; the terminal is still a terminal |
| **4** | By responsibility, hierarchy and raising, chat, MCP, asset | a raised card is one case on two boards |

Stage 1 is useful on its own and needs no change to the platform. Stages 2 and 3 change `oaap.core.identity` and
the gateway, so their specification comes first.

### 12.1 Not part of this RFC

- Working without a connection; the board shows its last state and says so.
- Operator presence by badge or PIN.
- Free arrangement of tiles on a surface (I-98). A board could become a tile there.
- Several boards per case at the same level.
- Locking down the device itself (kiosk mode of the browser).

## 13. Decisions

**Decided 2026-12-24 (Jörg): D1–D12 as recommended.** The column "Alternative" stays as the record of what was not chosen.

| # | Question | Recommendation | Alternative |
|---|---|---|---|
| **D1** | Where does it live? | In `vorgaenge`, as a view. | An app of its own: a second place for rights and history. |
| **D2** | PDCA fixed, or boards with templates? | Boards; PDCA is the first and for now only template. | PDCA only: less work, rebuilt for the next presentation. |
| **D3** | Phase beside the status? | Yes, §4.1. | Derive it from the status: Check has no counterpart. |
| **D4** | One tree or two? | One tree of units with a kind. | Teams and locations apart: a card needs two assignments. |
| **D5** | What comes onto a board? | Only what somebody puts there. | Everything in the area: convenient, risky on a wall. |
| **D6** | Priority | Three fixed levels for all cases. | Free per board: not comparable upwards. |
| **D7** | A suggestion before screening | Only a counter. | Visible at once: livelier, but unchecked. |
| **D8** | Names on the terminal | Team by default; names can be allowed per board. | Names always. |
| **D9** | Anonymous | No name, terminal known, said on the screen. | Not even the terminal: abuse cannot be stopped at its source. |
| **D10** | How a screen becomes a terminal | The screen shows the code, a phone confirms. | A link that opens the board: a photo is enough. |
| **D11** | Who may pair | `tenant_admin`, as with terminals today. | Also members of the area: easier, but they then hand out access. |
| **D12** | Unlocking | Phone first, password second. | Password only: works without a phone, leaves more behind. |

**First team (Jörg, 2026-12-24):** a practice team in `vuebung`; then the "Entdecker" at the hackathon in the "Elbfabrik" (§2c).

## Deutsche Zusammenfassung

Eine **Tafel** ist eine Sicht auf Vorgänge. Sie gehört zu einer Einheit (Team oder Ort) und hat Spalten, ein Layout
und ein Kartendesign. **PDCA ist die erste Vorlage**, mit den Spalten Vorschläge, Plan, Do, Check, Act.

**Am Vorgang neu:** Tafel, Phase, Zeitpunkt des Eintritts in die Phase, Runde, Einheit, Priorität, Kategorie, Termin
und Asset. Die Phase steht neben dem Status. Scheitert Check, geht die Karte mit Begründung nach Plan zurück und die
Runde zählt hoch. Auf eine Tafel kommt nur, was jemand bewusst darauf legt.

**Echtzeit:** Jede Änderung erscheint ohne Neuladen. Über die offene Verbindung gehen nur Kartennummern, die Inhalte
lädt die Seite mit den normalen Prüfungen. Reißt die Verbindung ab, steht deutlich „Stand von 10:42“ auf der Tafel.

**Layouts:** Spalten, Vier Felder, Nach Zuständigen, Hallenanzeige. Für jedes Feld legt die Tafel fest, ob es auf der
Karte, in den Details oder gar nicht erscheint.

**Terminal ohne Anmeldung:** Das Gerät ist ausgewiesen, der Mensch davor nicht. Es zeigt die Tafel in einer reduzierten
Form und nimmt Vorschläge ohne Namen an, sonst nichts. Der Bildschirm zeigt zum Einrichten einen QR-Code, ein
Berechtigter bestätigt am eigenen Handy. Ein Foto des Codes nützt später niemandem. Zum Ändern entsperrt
eine Person das Terminal für höchstens zehn Minuten, am besten ebenfalls mit dem Handy.

**Gemessen (lokal, am echten Code des Anmeldedienstes):** Ein auf eine Instanz begrenztes Terminal lässt sich heute
nicht einrichten (403), obwohl das Portal die Begrenzung anbietet. Ein unbegrenztes kommt in jede App seines
Mandanten, die Rollen und Gruppen zulassen, und die engeren Rollen des Schlüssels wirken nicht. Die Mandantengrenze
ist nicht betroffen. Das muss vor Stufe 2 behoben sein.

**Stufe 0, lokal gemessen:** Bei 200 offenen Tafeln war jede Änderung in höchstens 90 ms überall. Neustart, Ausfall und
Sperre verhalten sich wie entworfen. Neu gelernt: Sechs offene Tafeln in einem Browser legen die App dort lahm,
deshalb hält ein verdeckter Reiter keine Verbindung.

**Stufe 0 auf `oaap-test`:** Mit 50 Tafeln über die öffentliche Adresse kam jede Änderung in höchstens 155 ms an. Neustart,
planmäßiges Stromende und Neuladen des Gateways kosteten keine Meldung. Eine ganze Nacht und die Asset-Typen fehlen noch.

**Stufen:** 0 messen, 1 Tafel für Angemeldete mit Echtzeit, 2 Terminal und Vorschläge, 3 Entsperren, 4 Ebenen, Chat und
Assets. Stufe 1 braucht keine Änderung an der Plattform.

**Stufe 1 gebaut (Vorgänge 0.38.0):** Tafeln mit Spalten und Vier Feldern, einstellbare Karten, Ziehen und Knöpfe, Echtzeit.
Auf `oaap-test` lag jede Änderung einer anderen Person über die öffentliche Adresse nach höchstens 220 ms vor. Ein
Abriss stand lokal nach 3,7 s auf der Tafel. Zwei echte Rechner nebeneinander stehen noch aus.

**Entschieden (24.12.2026):** D1–D12 wie empfohlen. Erstes Team: ein Übungsteam in `vuebung`, danach die „Entdecker“ beim
Hackathon in der „Elbfabrik“ in einem eigenen Mandanten auf `oaapx03`, den Jörg aufbaut. Fotos auf Karten hängen an RFC-0102, das noch
Entwurf ist.
