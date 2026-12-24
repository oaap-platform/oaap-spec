# RFC-0159: Boards in Cases — PDCA as the First Board, Live, on a Screen Without a Sign-in

- **Status:** **Accepted (2026-12-24)** — Jörg took D1–D12 as recommended (§13: „Ja, wie empfohlen“).
  **Stage 1 built** (`vorgaenge` 0.38.0, §2c), measured on `oaap-test` in the tenant `vuebung`.
  Stage 0: measured locally (§2a) and on `oaap-test` through gateway and public edge (§2b); a night and the asset types are open.
  **Stage 2: specified (§14), D13–D17 decided 2026-12-24 as recommended; D17 built (reference 0.1.553); part 2a built (reference 0.1.554, §14.11) and measured on `oaap-test`; part 2b built (`vorgaenge` 0.39.0, §14.12) and measured on `oaap-test`.**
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
- **The door is built (2026-12-24, `vorgaenge` 0.40.0 and 0.40.1, CS 1321).** `board_read` gives the cards and fields the board's page gives
  that person, with the figures per column, so a model need not count. `card_move` asks for number, title, `from` and `to`: the
  confirmation card is filled from the model's arguments, so the server refuses when title or column is not the card's; otherwise a person could
  confirm one card and move another. Back from Check to Plan needs the reason, as on the page. Moving in the chat never sets
  *screened* (§14.12): a title gets to the hall only from the board. New cards, *Fertig* and *Ablehnen* stay on the page.
  The template *Offene Vorgänge* 2.1.0 offers moving as a third permission, off unless ticked. The boards in the chat's own area are not built.
- **Measured on `oaap-test`, 2026-12-24**, through the public addresses with a real model (`secure-tools` on the machine with the graphics
  card; `oaap-lab/assistent-probe/messung_tafel.py`, five rounds with the final instructions, all green): the cards in Check named completely; the
  right card moved, with a confirmation card that says so in one sentence; two matching cards or a missing reason lead to a question; a card
  moved meanwhile stays where it is and the chat says so; declined means nothing happens; a title that reads like an order triggers nothing;
  a member without the area sees nothing. An open board showed the move after about half a second, before the chat's answer.
  The first instructions made the model ask for permission in the text before the confirmation card came (three of four times in two rounds) and name
  fields such as `may_move`; template 2.1.1 (0.40.1) corrects both. **Not measured:** creating the assistant through the portal's template, because
  this tenant has no AI gateway of its own; the assistant was made through the chat's interface with the template's text. The node's default
  model (4B on the CPU, over 200 s for one step) is too slow for this.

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
the gateway, so their specification comes first. Stage 2: §14.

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

## 14. Stage 2: the specification (2026-12-24)

**Status: decided 2026-12-24, D13–D17 as recommended (§14.9). Built so far: D17 and part 2a (§14.11).** It makes §8.1 to §8.4 buildable. Where it differs from §8,
§14.10 says so. Read against `oaap.core.identity` 0.6.34, `oaap.core.gateway` 0.2.38, manifest 0.35, reference
0.1.552 and `vorgaenge` 0.38.0.

### 14.1 Three more facts

Local, against the real code of the identity service, like §2. Not measured on a node. All three concern terminals
as they exist today.

- **M8 — Anyone at a terminal can rename it.** `/auth/profile` answers a terminal session, and a new display name is
  stored. Apps show that name beside entries, so a touch screen could sign as a colleague. A password cannot be set there.
- **M9 — A sign-in at a terminal ends the terminal** (F10, now measured). After the person signs out, the screen shows
  the login form and stays there.
- **M10 — A revoked terminal shows the login form** and names no way back.

From reading only: the maintenance page does not reload itself. A screen that reloads during maintenance would stay on it.

### 14.2 Two kinds of terminal

| | **Workplace terminal** (RFC-0028, today) | **Display** (new) |
|---|---|---|
| set up | an administrator signs in at the device | QR code on the screen, a phone confirms |
| reaches | the apps of the tenant its principal may use, or one instance | one path of one instance |
| sign-in at the device | replaces the terminal, as today | refused (D14) |
| for | a workplace with several apps | a screen anyone can touch |

A display is a terminal with a bound. The device is still its key record (RFC-0028 §4.1): revoking, expiry and the
list in the portal are the same.

### 14.3 The app declares what may be a display

Manifest 0.36, a block of its own; an older node skips it.

```yaml
display:
  path: /anzeige              # only addresses below it can be given to a display
  choose: /tafeln/bildschirm  # where a signed-in person picks the view
```

- `path` is a prefix as in `apis` (`app_apis.path_error`), never `/`. It and `choose` MUST lie under a route that asks
  for a sign-in with the role `user`.
- An app without the block has no displays. The portal and `/auth/terminal` say so.
- **`/anzeige/<id>` instead of `/tafel/<id>`.** Below `/tafel/<id>` stand the full cards and the forms. With a prefix of
  its own the gateway's check already keeps a display away from them, before the app decides anything. Everything the
  page needs, scripts included, lies below it.

### 14.4 Identity: the session of a display

1. **The key record** of a display has `terminal: true`, an `instance` and exactly one entry in `paths`. Its secret is
   made, hashed and thrown away: nobody ever holds it, so it cannot be presented as a bearer.
2. **The session** names the key under a **new** field, `display_key`, and carries neither `terminal_key` nor `user`. An
   older platform version, after a return to it, would read those two as an unlimited terminal or as a person. A field it
   does not know makes it a browser without a sign-in.
3. **On every `/verify`** (P1, P3), all of these hold, otherwise the call is refused:
   - the key is live: not revoked, not expired, its principal active;
   - `instance` of the call equals the key's, and a call without `instance` is refused;
   - `X-Forwarded-Uri` lies under the key's path, by whole segments, with the rules of 2.18 for `..` and encoded
     characters. No forwarded path: refused.
   Roles, groups, tenant and maintenance follow as for everybody.
4. **Everywhere else a display session is nobody.** `/auth/whoami`, `/auth/profile`, `/auth/password`, `/auth/signins`,
   `/authz/*` answer as without a sign-in. The rule sits where the session is read, not at each page.
5. **Roles (P2).** For displays *and* workplace terminals the session holds the roles that the key **and** the principal
   carry, by the same line as for a key (D15).
6. **Workplace terminals limited to an instance can be enrolled** (M1): the exchange checks the key against its own
   instance, and point 3's instance rule then holds on every request. Without a limit nothing changes.
7. **Machines have no profile** (M8, D17): `/auth/profile` and `/auth/password` refuse a machine principal, of either
   kind of terminal. Built in reference 0.1.553, `oaap.core.identity` 0.6.35.
8. **Refusals a screen can live with:**

   | Case | Navigation | Script |
   |---|---|---|
   | key revoked or expired, principal gone | 303 to `/auth/terminal`, "Dieser Bildschirm wurde abgemeldet" | 401 `display_ended` |
   | another address of the node | 403 page with a link back to its view | 403 |
   | maintenance | the maintenance page, reloading itself every 60 seconds | 503 as today |
   | `/auth/login`, `/auth/oidc/start` | 403 page: "Zum Arbeiten bitte das eigene Gerät benutzen" | 403 |

**The header (P4).** `X-OAAP-Terminal` carries kind and key id, `display:k7f3a91c` or `workplace:k7f3a91c`, and is
**empty** for everybody else. The kind matters: an app restricts a display, not a workplace terminal that uses it today.
It joins the list of identity headers, so it is copied, stripped on public routes and kept out of the access log, and
existing sites are rewritten by the update. Two places spell the list out and need it by hand, the fixed `Caddyfile` and
the connector's service; a test compares all three. A client that sends the header itself can only narrow what it gets.

An instance reached through the connector's exposure names no instance to identity. A display is therefore refused
there, and none can be paired at such an address.

### 14.5 Pairing

```
Screen                       Phone (tenant_admin)               Platform
GET /auth/terminal    ─────────────────────────────────────────▶ pairing, 5 minutes
QR code + 3 digits    ◀─────────────────────────────────────────
                             scans → <instance>/tafeln/bildschirm?c=CODE
                             picks "Übungsteam" → portal
                             types the 3 digits, says where it stands
                             "Koppeln"  ───────────────────────▶ principal, key
asks every 2 s        ◀───────────────────────────────────────── session
opens /anzeige/uebungsteam
```

1. **The screen** opens `/auth/terminal` on the **instance's** address. The gateway tells identity the instance and its
   `choose` path in a header it sets inside that site's `/auth/*` block only and strips elsewhere, like
   `X-OAAP-Site-Tenant`. So the display ends up on the address, and therefore in the cookie scope, it was opened on.
2. Identity makes a pairing: a **code** (8 characters, the alphabet of 2.17), three **digits**, a random secret that
   stays in this browser's session. Only hashes are stored, in memory shared by the workers; a restart forgets open
   pairings. The code changes every 5 minutes, and after 30 minutes the page waits for a tap.
3. A browser that holds sign-ins is told so first, and that they end when it is paired.
4. **The phone** scans. The code leads to the app's `choose` page after the ordinary sign-in. It lists the boards whose
   display is switched on (§14.6) and links to the portal. Without a camera the person opens *Zugänge → Bildschirm koppeln*
   in the portal and types the code.
5. **The portal** shows instance, view and address, asks for the three digits, for the place ("Wo steht er?") and for
   how long (1 to 365 days, 365 by default), and says that a display belongs in a room with controlled access (§8.6).
   Only a `tenant_admin` of the instance's tenant or a `server_admin` gets this far (D11). The path must lie under the declared `path`; the portal
   reads that from the instance's record, never from the address.
6. **Identity**, on the portal's internal call and in one step under the user store's lock: checks the actor's rights
   from their own record, the pairing and the digits, makes the principal `display:<instance>.<key id>` (machine, role
   `user`, no groups, display name = the place) and the key. `display:` joins the platform's prefixes: the people's key door
   issues nothing for it. If the instance is limited to visibility groups, the page says so and offers to give the
   display one of them.
7. **The screen** collects: only the browser holding the secret of step 2 gets the session, once.

**Digits are typed, not compared (D13).** Somebody could stick a QR code of their own over the screen, or send one by
mail: the person would then pair a foreign device. Whoever must type what the screen in front of them shows notices
the first, and has to be told the digits for the second. Three wrong attempts end the pairing. What remains is a
person talked into it; that device would see one board in its reduced form until revoked.

**Limits.** `/auth/terminal` is open to anybody who reaches the node: at most 10 open pairings per client address and
200 per node, then 429. An open pairing gives no access.

**Afterwards.** The portal's *Zugänge* shows place, view, last use and end, with *Trennen* and *Verlängern* (D16).
*Trennen* also removes the principal, as for app clients. The page of a display calls `/auth/terminal/state` at least once a day, so its cookie
does not run out before its key; the board asks every 20 s, so that it goes blank after *Trennen* (§14.12). Audit: `display.pair`, `display.refused`, `display.extend`, `display.revoke`, with the place
and the view, never the code.

**What this does not stop:** a person with a keyboard at the device can copy its cookie to another browser. It opens
the same board and nothing else, and ends with the same *Trennen*.

### 14.6 The app: what a display gets

**One gate before everything else.** A request whose `X-OAAP-Terminal` begins with `display:` reaches the display routes and nothing
else: no `/platform/*` door, no `/mcp`, no case. It is checked before the person is read, so a display never appears
among the people of the app.

| Route | Content |
|---|---|
| `GET /anzeige/<id>` | the page, without the platform's frame and menu |
| `GET /anzeige/<id>/karten` | the reduced cards, the number of unscreened suggestions |
| `GET /anzeige/<id>/strom` | the counter only, **no case numbers** |
| `POST /anzeige/<id>/vorschlag` | a suggestion, from this page's origin only |
| `GET /anzeige/<id>/static/…` | script and style |

A signed-in person who may see the board can open the same address: it is the preview, with a bar that says so.

**Switched on per board.** New in the setup: *Bildschirm*: off (default) or on; layout and card size of the display;
names allowed (D8); suggestions accepted. Off means 404 for every display, at once. Switching on shows first how many
cards will become visible, with the preview beside it.

**The reduced card** is built by a function of its own from a list of allowed fields: a key that is not the case
number, title, public text, phase, time in the phase, priority, category, due date, asset, round, done, team; the
person's name only if allowed; the number only if the board shows numbers. A field the board hides is missing here too.
A new field on a case reaches the display only when somebody adds it to that list.

- **Public text**: a new field of the card, at most 500 characters, written on the board. Its input says: "Steht auf dem
  Bildschirm in der Halle. Bitte keine Namen."
- **The title is visible too.** Where a case is put onto a board with a display, the form says so and lets the
  person change the title first.

**Suggestions.**

- Title up to 120, text up to 2,000 characters, category optional. Under the form: "Ohne Namen. Gespeichert werden Text,
  Zeit und dieses Terminal."
- It becomes a case in the board's area, phase *suggestion*, reporter `board:<id>` with the name "Ohne Namen (<place>)".
  The key's id stands in the technical data. Nobody is notified of its progress, because nobody is known.
- **Screened** is a new mark of the card. It is set when somebody who works on the area creates the card, puts it on the board,
  moves it, or presses *Auf die Tafel*. Without it the display counts the card and shows nothing of it. This holds for a
  suggestion of a signed-in person as well.
- At most 10 per display and hour and 30 unscreened per board. Then: "Es liegen schon viele Vorschläge vor. Bitte sprich das Team an."
- After 60 seconds without input the form empties itself, after a warning of 10 seconds. The browser is told to
  remember nothing (`autocomplete="off"`).

**Hall display** (layout `hall`, also for signed-in people): large type, title, category, priority, time in the phase. If
a column has more cards than fit, it turns pages every 15 seconds and shows "2 / 4". A tap stops that for 60
seconds and opens the details, which close again by themselves.

**Running for months.** The sign of life carries the app's version; a page of another version reloads itself. Without
that a screen would run an old script until somebody restarts it. Tabs of signed-in people gain it too.

### 14.7 What changes where

| Document | Change when built |
|---|---|
| `oaap.core.identity` | new section "A display"; 2.3 the header; 2.16 machines have no profile; RFC-0028 terminals: narrowing roles, limit to an instance |
| `oaap.core.gateway` | the header list, the site header inside `/auth/*` |
| `oaap.apps.runtime` | manifest 0.36 `display` |
| `oaap.core.portal` | *Bildschirm koppeln*, *Zugänge* with *Trennen* and *Verlängern*; the page "Dieses Gerät zum Terminal machen" keeps its limit, which then works |
| `vorgaenge` | §14.6, help pages for the team and for whoever hangs the screen |

**Order.** The platform first, then the app. A node with an older platform offers no pairing; the board's setup
then says that displays need a newer platform.

### 14.8 Parts and acceptance

| Part | Content | Done when |
|---|---|---|
| **2a** | platform: §14.3 to §14.5 | the tests below pass on `oaap-test` with a small probe app |
| **2b** | app: §14.6 | the same with `vorgaenge` and the practice team's board |
| **2c** | one night on a real screen | in the morning the board is live, paged on, and shows a change made then |

What has to be shown, each with a counter-test that fails when the rule is taken out:

1. A paired display gets its view. **Every** other address answers without content: the app's other pages, `/platform/feedback`,
   `/platform/cases/*`, `/mcp`, another instance, the portal, `/twin/*`, `/broker/*`, `/m/api`, `/authz/*`. The list is made from the
   generated gateway configuration, not from memory.
2. Paths that try to leave: `/anzeige/a/../../v/1`, `%2e%2e`, `%2f`, `/anzeige/ab` for `/anzeige/a`.
3. With the app's own gate switched off the gateway still holds, and the other way round.
4. A client's `X-OAAP-Terminal` never arrives: on a protected route, a public route and the portal's address.
5. Revoking: the next request is refused; an open stream ends within five minutes and carried nothing but the counter.
6. Pairing: code used twice, expired, wrong digits three times, another tenant's administrator, a member without the
   role, a path outside the declared prefix, a second browser that knows the code but not the secret.
7. The answer for a display contains no field outside the list. The test plants a marker in every other field of the case
   and looks for it in all answers and in the stream.
8. A suggestion's text cannot be read at any display before it is screened, and no answer names a reporter.
9. A session made by this version is nobody to the version before it.
10. Workplace terminals without a limit work as before, except for roles (D15) and the profile page.

### 14.9 Decisions

**Decided 2026-12-24 (Jörg): D13–D17 as recommended („Wie empfohlen“).** The alternatives stay as the record of what was not chosen.

| # | Question | Recommendation | Alternative |
|---|---|---|---|
| **D13** | The three digits | The person types them on the phone. | Both show them and the person compares, as §8.3 says: easier, and easily confirmed without looking. |
| **D14** | Somebody wants to sign in at a display | Refused until stage 3 brings the unlocking. | As today: the sign-in replaces the display, which is dead after the sign-out (M9). |
| **D15** | P2 for terminals that exist already | Yes. The update lists every terminal that loses a role by it. Terminals made in the portal got the principal's roles, so only a principal changed since then is affected. | Only for new ones: two rules for the same thing. |
| **D16** | The end of the validity | *Verlängern* in the portal, up to 365 days from then; the list marks what ends within 30 days. | Pair again at the device once a year. |
| **D17** | M8, the terminal that can be renamed | Fix it now, on its own: a few lines, no dependency on stage 2. | Together with 2a. |

### 14.10 Differences from §8

- P3 names `/tafel/<id>`; it becomes `/anzeige/<id>` (§14.3).
- §8.3 lets the person compare the number; here they type it (D13).
- §7.2 sends the numbers of the changed cards; a display gets the counter only, and the case number is not on its cards by default.
- P4's header carried the key's id only; it now names the kind too (§14.4).
- §8.4 has only suggestions from the terminal screened; here the mark belongs to every suggestion.

### 14.11 Part 2a as built (2026-12-24, reference 0.1.554)

Identity 2.19, gateway 0.2.39, runtime 2.32.10, portal 2.35. Tested locally (`test/test_displays.py`, the central rules with
counter-tests).

**Measured on `oaap-test`, 2026-12-24**, through the public address with a probe app (`oaap-lab/anzeige-probe`): pairing by app and
portal, wrong digits, a second browser, a member without the role; 17 addresses of the app, detours included, closed; 491 paths from the
generated gateway files on four addresses gave the screen nothing an unknown visitor does not get; forged headers do not arrive;
after *Trennen* the next request got 401; a real browser went through the whole circle; removing the instance ended its
screen; workplace terminals as decided (D15, M1). Of §14.8, points 1, 2, 4, 5, 6 and 10 are met. Point 6's expired code and foreign
administrator and point 9 were tested locally only; 3, 7 and 8 belong to 2b.

Settled while building:

- **Removing or renaming an instance ends its displays** and the terminals limited to it. §14 did not say it; without it the next
  instance under the same name would have been open to them. After a rename the screen is paired again.
- The key store had no lock; it has one now (identity 2.19).
- `/auth/logout`, `/auth/oidc/callback` and `POST /auth/terminal` are shut for a display too, not only the two of §14.4.
- `choose` must not lie below `path`.
- Without fetch metadata (http in a LAN) a request that accepts HTML is a navigation.
- The daily call renews the cookie, so *Verlängern* reaches the screen. A screen switched off for longer than its cookie lives is
  paired again.

### 14.12 Part 2b as built (2026-12-24, `vorgaenge` 0.39.0)

Module `anzeige.py`, page `static/anzeige.js`; manifest 0.36 with `display`. Tested locally: `test_anzeige.py` plus 20
counter-tests that take one rule out each, and a real browser with sample data (hall display in landscape and portrait, form, paging,
switching off, a cut connection, a new app version).

**Measured on `oaap-test`, 2026-12-24**, through the public address with the practice team's board (`oaap-lab/anzeige-probe/vorgaenge.py`):
paired by app and portal. 28 other addresses of the app and 982 calls over the gateway's paths gave the screen nothing more than a
stranger gets. The gateway refuses before the app is asked, and the app alone, called past the gateway, answers 404 on 18 GET and 8 POST
paths (point 3). A change was on the screen after at most 272 ms. No marker, case number or name in cards, page or stream (7); a
suggestion showed as a number until screened, and its text never (8). After *Trennen* the next call got 401 within 75 ms; the stream it still held
ended after 297 s and carried only the counter (5). **Seen there:** the cards already loaded stay on the glass until that stream ends, unless
something changes on the board; the portal's message ("zeigt ab sofort nichts mehr") promises more than that.
**Closed with 0.39.1:** the page asks `/auth/terminal/state` every 20 s; on 401 it empties itself, closes an open form and opens the pairing
page. Measured there with a paired browser: blank 12.5 s (form open) and 2.1 s after *Trennen*; the acceptance script above is all green again. The most is
20 s plus one call. If the node cannot be reached, the cards stay, marked "Keine Verbindung", until it answers.
A real browser was paired as well and showed the board live. Of §14.8 only points 6 (expired code, foreign administrator) and 9 rest on
local tests.

Settled while building:

- **The header counts only from the platform.** If `OAAP_IDENTITY_HEADERS` does not name `X-OAAP-Terminal`, a call with `display:` reaches
  nothing, not even a board.
- **A case that goes to another area loses *screened*.** A database trigger does it, whatever the way. Nobody in the new area has read the title for the hall.
- **Only who may triage the area screens.** An assignee from elsewhere can move the card, the screen still only counts it.
- **Free text from somebody else takes *screened* away** (0.40.2, CS 1322). When an assignee without the area changes title, public text or
  asset, the card leaves the screen until it is screened again. Before, their text stood on the screen at once.
- ***Auf die Tafel* applies to the title and text the person read.** If somebody changed them meanwhile, the click is refused.
- **The title is part of the card's form**; a change stands in the history. When a case is put onto the board, the new title is written
  in the same transaction, so a screen never sees the old one.
- **The id of a deleted board never comes back**, or its screen would show the next board of that name.
- The number is on the screen only when the board shows it *on the card*, not when it stands in the details (the default).
- Rejected cards are not shown.
- The preview gives no right to read: cards a person may not read are missing there, and a number says so. It takes no suggestions.
- Nobody can be asked: the status *Rückfrage an die Meldende* is not offered for a suggestion without a name.
- Cards from 0.38: what was beyond *suggestions* counts as screened, suggestions do not.
- For signed-in people the details do not close by themselves, because they are a form; paging waits while they are open.
- An area with an AI first responder gets suggestions without a name too, like every other case. The limits above bound that.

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

**Stufe 2, Spezifikation (§14):** Neben dem heutigen Terminal gibt es eine **Anzeige**: ein Bildschirm, der genau
eine Adresse einer App erreicht. Das prüft das Gateway bei jedem Aufruf, und die App prüft es noch einmal selbst.

- **Koppeln:** Der Bildschirm öffnet `/auth/terminal` auf der Adresse der App und zeigt QR-Code und drei Ziffern. Der
  Mandanten-Administrator scannt, wählt die Tafel und **tippt die Ziffern ab**. So koppelt er kein fremdes Gerät. Trennen
  und Verlängern geht im Portal, ohne hinzugehen.
- **Was die Anzeige bekommt:** nur Felder aus einer festen Liste, dazu einen öffentlichen Text je Karte. Keine Vorgangsnummer,
  kein Name, sofern die Tafel ihn nicht erlaubt. Je Tafel ist der Bildschirm zuerst aus.
- **Vorschläge ohne Namen** sieht der Bildschirm nur als Zahl, bis das Team sie gesichtet hat.
- **Neu gefunden (lokal gemessen):** Wer vor einem heutigen Terminal steht, kann dessen Anzeigenamen ändern. Eine Anmeldung am
  Terminal beendet es, und nach dem Abmelden bleibt die Anmeldeseite stehen.
- **Entschieden (D13–D17, 24.12.2026, wie empfohlen):** Ziffern abtippen; Anmelden an der Anzeige bis Stufe 3 gesperrt; engere Rollen auch für vorhandene
  Terminals; Verlängern im Portal; die Lücke mit dem
  Anzeigenamen sofort schließen (gebaut in 0.1.553).

**Stufe 2b gebaut (Vorgänge 0.39.0) und auf `oaap-test` gemessen:** Je Tafel lässt sich ein Bildschirm einschalten. Er zeigt eine gekürzte
Tafel in großer Schrift, blättert von selbst und nimmt auf Wunsch Vorschläge ohne Namen an. Ungesichtete zählt er nur. Geht ein Vorgang in
einen anderen Bereich, verschwindet er vom Bildschirm, bis ihn dort jemand freigibt. Zu jeder der 20 wichtigsten Regeln gibt es eine
Gegenprobe. Auf `oaap-test` erreichte der gekoppelte Bildschirm nur seine Tafel; eine Änderung stand dort nach höchstens
272 ms. Offen ist Stufe 2c, eine Nacht am echten Bildschirm.
Seit 0.39.1 fragt der Bildschirm alle 20 Sekunden, ob er noch gekoppelt ist, und wird nach dem Trennen leer (gemessen: 12,5 und 2,1 Sekunden).

**Entschieden (24.12.2026):** D1–D12 wie empfohlen. Erstes Team: ein Übungsteam in `vuebung`, danach die „Entdecker“ beim
Hackathon in der „Elbfabrik“ in einem eigenen Mandanten auf `oaapx03`, den Jörg aufbaut. Fotos auf Karten hängen an RFC-0102, das noch
Entwurf ist.
