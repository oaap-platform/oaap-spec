# RFC-0165: A Board at the Machine — the Camera Sees the Label, the Values Appear Beside It

- **Status:** **Accepted (2026-12-28)** — D1–D12 (§12): D6, D8 and D11 changed by Jörg, the others as recommended. D13 and D14 open; they concern
  stage 3 only. Stage 0 measured on Android, **stage 1 built** (§10.1) and accepted by Jörg on tablet and phone (2026-12-28). An iPhone is not measured.
- **Date:** 2026-12-28
- **Authors:**
  - Jörg: the idea (I-108), after the example of 3DQR: codes as anchor points in the real room; WebXR as the basis, nothing
    implemented on the device; Android tablets first, the Meta Quest later. Recording who saw what where, switchable and never
    secret (D6); operating from the picture later, for full screen and headsets (D8); the printed machines of the hall first (D11).
  - Claude: measurement page, facts, design.
- **Depends on:** RFC-0164 (context cards; `bind`), RFC-0160 (tiles and forms), RFC-0154 (confirmation card),
  RFC-0102 stage 1 (codes in the chat).
- **Relates to:** I-104 (workshop hall, first case), RFC-0142 (phone), RFC-0144 (short links), RFC-0031 (twin), RFC-0110 (wiki), I-103.

## Summary

A person holds a tablet towards a machine. The camera sees the label that already hangs there, and a **board** with the
machine's values appears beside it. A tap keeps the board on the screen, so the tablet can be lowered; from there the assistant opens,
already knowing the place.

The label is the one of RFC-0164. The values come from a reading tool of the assistant's view, as the signed-in person, without a
model. The basis needs only a camera and runs in every browser tested. Where the browser offers WebXR, the board can also stay in the
room while the label is out of sight, but **the label is the truth and the room only bridges**.

## 1. Facts

**Measured on real devices** (2026-12-27 and 28, `oaap-lab/xr-probe`; one tablet, one phone S22; details in its README):

- **F1** The tablet and the phone read all five kinds of code, in Chrome and (phone) in Firefox. Reading takes 58 to 112 ms per
  picture (median).
- **F2** The board at the code, with the camera only, ran in every browser tested. Firefox has no WebXR.
- **F3** Chrome gave the page the camera picture inside WebXR on both devices, so the page finds the label itself.
- **F4** In the room, set cleanly: the phone was off by 0.8 cm after 17 m of walking. The tablet was off by 0.8 cm at once and by **35 cm after 15 m**.
  One clean run per device. The cause on the tablet is not known.
- **F5** The probe accepts a position only if seven sightings differ by less than 1 cm. On the tablet that took patience: 64 rejected
  rounds with 105 sightings.
- **F6** Not measured: Safari and iOS, a shop floor with its light, dirt and
  reflections.

**Read** (2026-12-28: `chat` 0.47.x, `mcp-gateway` 0.64.0, `halle` 0.8.0 and later):

- **F7** **The printed labels are much finer than the measured codes.** The probe's codes hold ten characters: 21 modules, so 1.9 mm per module at
  40 mm. A label of the chat holds an address: 33 to 37 modules for the addresses computed. It is printed 34 mm wide with its
  margin, about **0.8 mm per module**. If the distance shrinks with the module, 1.2 m become about half a metre (computed; confirmed by F17).
- **F17** Stage 0, tablet (2026-12-28): today's small label is read reliably up to 52 cm, the same address at 80 mm up to 182 cm, a short address at 80 mm up to
  226 cm. Both large codes in one picture were read, up to 167 cm. The phone (S22, Firefox) gives nearly the same: 60, 187 and 233 cm. An iPhone is open.
- **F8** The hall has a reading tool `an_maschine_ansehen` with state, order, quantities and store of one machine. `bind` already sets the
  machine from the card. It also says whether the person's own team runs this machine.
- **F9** A tile (RFC-0160) stores every press in the conversation. A board that refreshes itself must not do that.
- **F10** The gateway writes one usage row per tool call: time, person, view, tool, assistant. No arguments. A board that reads every five seconds
  would write 720 rows an hour that show **who stood at some machine from when to when**. RFC-0164 §8 rules out such a trace for scans.
- **F11** Looking up a label is limited to 30 per person and minute and counts as a scan. A camera sees the same label many times a second.
- **F12** The chat's decoder (`static/scan/`) returns text only. The corners are in the library's answer; the worker drops them.
- **F13** The hall does not use the twin, and it knows no energy. History and energy (D11) have to be built.
- **F14** The twin keeps a status with its history and declared transitions, and time series. Its MCP source has a tool for a status change by a
  person, and none for series. It has **no command to a machine**: a status change is an event that something else may act on.
- **F15** Every reader of a tenant sees its whole twin. A person's trace does not belong there.
- **F16** The hall takes the room from the signed-in person. One printed set of machines therefore serves every room, and each person sees the
  game of their own room. Somebody who joined no team sees a machine only if there is a single room.

## 2. What a person sees

1. **Open.** *QR-Code erkennen* in the chat (called *An der Maschine ansehen* until 28 December 2026: a label can hang on anything), or the label scanned with the phone's own camera and then *Tafel zeigen*. The sign-in
   is the usual one.
2. **Look.** The camera picture fills the screen. A label of this chat gets a frame and a board beside it: title of the card, values, age of the
   values. Other codes get nothing: no text, no link, no hint.
3. **Hold.** A tap on the board keeps it: it moves to the lower edge, the camera stops, the tablet can be lowered. The values go on
   refreshing. *Wieder ansehen* starts the camera.
4. **Ask.** *Assistent fragen* opens the conversation with this card, or offers the last one there (RFC-0164 §3).

Holding is not an extra. Nobody reads values with both arms raised for a minute, and nobody can type that way.

**Several labels in the picture:** a board only at the largest one; the others get a frame with their title. A tap on a frame changes over.

## 3. The board is part of the assistant

One optional field beside `panel` and `context`:

```json
"board": {
  "tool": "an_maschine_ansehen",
  "fields": [
    {"key": "status", "label": "Zustand"},
    {"key": "auftrag", "label": "Auftrag"},
    {"key": "gemeldet", "label": "Gemeldet", "unit": "Stück"},
    {"key": "hinweis", "label": "Hinweis"}
  ],
  "refresh_s": 5
}
```

- `tool`: a **reading** tool of the assistant's view. Anything else is refused when the assistant is saved, and again at the call.
- Every required argument must come from the card through `bind`. A board never asks.
- `fields`: 1–6, in this order; `key` is a key of the flat answer. A missing key shows "–". No thresholds, no colours, no formulas:
  the app that knows the machine says what its state means.
- `refresh_s`: 2–60, default 5.
- Kind and assistant must name each other, as in RFC-0164 §2.3. If one label opens several assistants with a board, the person picks once.

An unknown field is refused by the gateway, so it is updated before the chat.

## 4. Reading the values

- **As the person, through the same gateway, without a model.** No AI points, and it works when no model answers. Whoever may not see a
  machine in the app does not see it on the board.
- **The page names the card, never the tool or an argument.** The chat's server takes both from the stored assistant and card.
- **One lookup per label.** The page looks a label up once and remembers the answer while it is open. One scan is counted, not one per picture.
- **No conversation arises from looking.** It is created by *Assistent fragen*. Reads of the board are never part of the history.
- **It reads only while somebody looks:** page visible and a board shown. After ten minutes without a touch it stops and says so.
- **Limits as for every call.** The gateway allows 120 calls per person and minute by default; a board uses 12 at five seconds. Ten people at one app
  are 120 a minute there; stage 0 measures whether that is noticeable.
- **Old values look old.** The board always shows the age. If a read fails, the last values turn grey with their time; after 30
  seconds they disappear. A board is **information, no safety device**, and the page says so once.

### 4.1 Reads are counted without a person

A read for a board is counted **per day, view and tool, without the person**, instead of a usage row. The chat marks the call; the
gateway accepts the mark only from a chat of the platform (procedure A) and only for an entry with the effect *read*. For anything else the mark is ignored and
the row is written.

Refused and failed reads keep their row, because somebody must be able to find the fault; at most one per person, tool and
minute.

The price: a board's reads are missing under *Meine Aufrufe*, and an operator cannot say afterwards who read a machine's values on a
board. For a tool where that matters, the operator switches the mark off per view.

This holds at every level of §4.2. Who wants to know who was where gets a record made for that purpose, not a by-product of the usage log.

### 4.2 Sightings: what was seen where, and by whom (D6)

In production and logistics the question is ordinary: *who saw pallet X last, and where?* Demos and courses can use it, too. So a tenant
may record **sightings**. The level belongs to the kind of card:

| Level | Recorded | Answers |
|---|---|---|
| `count` (default) | scans per card and day | how often is it used |
| `object` | what, where, when | where was pallet X seen last |
| `person` | also who | who saw it, and with that where a person was |

**The level `person` is a movement profile of employees.** It is allowed here, and it is never silent:

1. Only the `tenant_admin` sets the level, not the author of an assistant or a card. With it go a **purpose** in one sentence, how many **days**
   it is kept (1–365, no default) and **which group may read** it. Without these three the level cannot be switched on. The change is in the audit log.
2. **Before the camera starts,** the page says what is recorded, for what, how long and who reads it. The person taps *Verstanden*, once per
   person and again after every change. Whoever does not gets no camera page; the label still works in the chat.
3. While it records, the head of the page shows it all the time, for example *Sichtungen mit Namen*.
4. Everybody sees their own sightings, without asking anybody.
5. It counts from the moment it is switched on. Nothing older is filled in.
6. After the days are over the name goes; what, where and when may stay. Switching back to a lower level deletes the names at once.

*Verstanden* is a notice, **not consent** in the sense of data protection: an employee can hardly refuse freely. Whether the purpose is allowed and
whether the works council agreed, the operator has to settle. The page for switching on says so; the platform cannot check it.

**A sighting** is a label that was read steadily, at most once per person, label and five minutes. Pictures are not part of it. It says "seen", not "is there".

**Where?** A machine stands still, so its card is the place. A pallet moves: its label says what, not where. The place then comes from a place card
scanned before, which stays in the head of the page until the next one, or from a place label in the same picture.

**Where it is kept.** `object` sightings go to the twin object, if the card has one. The names never do (F15): they lie beside the cards in the
gateway, and only the named group and the person can read them.

**What is missing for pallets:** they carry the codes of the trade, not our cards. A code has to lead to an object of the twin; that is stage 3 of
RFC-0164. The first use is therefore a machine or a place.

RFC-0164 §8 stays as it is for scans that open a conversation: counted, without a person.

## 5. The camera

- **Pictures stay on the device.** They are neither sent nor stored; no picture and no position in the room reaches the server, at no level of §4.2. A test checks what
  the page sends.
- A page of its own in the chat app (`/ansehen`) with its own rules: camera only here, no foreign content, no frames.
- The camera stops when the board is held, the page is hidden or the person leaves.
- A camera on a shop floor concerns colleagues in the picture and, in Germany, the works council. The help page says what the page does and does not do, in words an operator can pass on.

## 6. The label

- **A large label for looking from a distance**, beside today's small one: code 80 mm wide without margin, one card per A5 half sheet,
  title in large letters. By F7 that is about 2.2 to 2.4 mm per module, coarser than the 40 mm code of the probe.
- The same code as on the small label. Both may hang at the same machine.
- **Shorter addresses help as much as larger paper.** Whether a tenant's short links (RFC-0144) are worth it is a result of stage 0.
- **For the hall** a sheet per machine that looks like the machine on the playing field: symbol, number, colour of the team, code. The chat prints
  it, because only the gateway knows the codes. Symbol and colour come from the chat's existing lists, not from a foreign picture.
- Only §7 needs the printed size in millimetres. It is a value of the kind (`label_mm`), because a printer may scale.

## 7. The room, where the browser can

Offered as *Im Raum zeigen* if the browser supports it. The page never depends on it.

1. **Set** when enough sightings agree (F5). How many and how close is tuned in stage 5; today's rule is too slow on the tablet.
2. **Set again at every look.** While the label is in the picture, its position counts, and the board follows without a tap. The anchor of
   the device only bridges the time without the label.
3. **Honest about it.** Without a look at the label the board fades after some metres of walking and disappears after more. Start values 3 m and
   8 m; they come from two devices and are to be measured.
4. **What the board belongs to comes from the label, never from the position.** With 35 cm of error a board can hang at the neighbour's
   machine. So the title of the machine is always on it, and a board that only the anchor holds never takes a command (§8).

### 7.1 A label on the floor, a 3D object on it (Jörg, 2026-12-28)

Jörg's idea: the label lies on the floor, a 3D object stands on it and one walks around it; a card with the values turns towards the person. This joins stage 5 with the
3D object of stage 6. Tried with a probe (`oaap-lab/xr-probe`, `/pub/boden`, four versions, all runs in its README); sample values, nothing built in the chat.

**Result** (2026-12-29, one run per device, label on paper): the object stood still at 30 cm and at 1.5 m on the tablet and on the S22, all twelve sides were walked, the label was read from eight and nine of
them. After looking away it was set right by 3 to 6 cm. Jörg accepts the result.

**What it took, as rules for stage 5:**

1. **The size of the label must not be an assumption.** The first run used a label that was too small; nothing reported an error, the object jumped and stood in the wrong place. The size belongs to the card (`label_mm`) or into the code.
2. **Coarse modules.** 37 modules were hardly read from the side, 29 modules on 145 to 165 mm were (paper, 35° to 65°: 109 of 153 pictures on the S22, 40 of 82 on the tablet). So a floor label needs a short address (§6).
3. **Only place and direction come from the label.** Upright comes from the device.
4. **A single reading moves nothing.** Three must agree. Below 1.5 cm the object stays, up to 15 cm it glides, beyond that it fades out and appears at the right place.
5. **The floor the device detects is a hint, not a fact.** It wandered by up to 15 cm and once lay above the label. It counts only when it is steady and not above the label; otherwise the object stands at the height of the label.
6. **Without the label the object fades** between 3 and 8 m of walking. The tablet once was off by 49 cm after 4 m (F4: 35 cm after 15 m).
7. **The scale is measured, not corrected.** Both rooms were right within about 3 %; correcting made the object jump.
8. **The person switches** the size of the object and moves the card between *above* (default) and *in front* (Jörg: keep).

**Not measured or not explained:** an iPhone (no WebXR in Safari is assumed, not tested), daylight, several floor labels at once; the drawn ruler read 155 and 158 cm for 150.

**The part that sees and places is meant to be shared.** What stands on the label is a second question: a machine, any other asset, or a figure (I-109). It is therefore built as one component without knowledge of
machines, and an app brings the object and the text of the card.

## 8. Doing something (D8)

Later than the display. The way to call a tool stays the one that exists: the assistant's tiles (RFC-0160), the machine set by `bind`, the
form or the confirmation card as everywhere. A press belongs to a conversation, so the first press creates it.

**First: buttons at the edge.** They stand in a fixed bar beside the camera picture or under the held board, in the same page. The picture may go on.

**Later: from the picture itself,** for full screen and headsets, where there is no edge. The design keeps this open. What must hold then, wherever the
button is drawn:

1. The machine comes from its **label, read just now** (start value: within two seconds) or held by the person. Never from the position
   alone, because by F4 the board can hang at the neighbour's machine.
2. The confirmation names the machine and stands still in the view; a glance or a stray gesture does not trigger it.
3. The app decides, as always, whether the person may.

**Generic operation through the twin.** If a card leads to an object of the twin, the board can offer the status changes its type declares, only those allowed from
the present status, without anybody building tiles for it. By F14 that changes the twin's status, not the machine. To make a machine act, an app or a flow
must answer the event. This belongs to stage 6.

In the hall the app refuses commands at another team's machine (RFC-0164 §15). The board shows that beforehand, from the tool's answer.

## 9. Security

- The board gives no right and proves no presence (RFC-0164 §8). A sighting is a trace, not evidence. A photographed label shows the values to somebody who may see them anyway.
- A code that is no label of this chat is never shown, opened or sent. A printed sentence reaches neither the page nor a model.
- Values are plain text, cleaned of control and direction characters, at most 80 characters each.
- An unknown card, an inactive one and one the person may not use look the same: a frame with "unbekannt", no board.
- The code does not reach an address, a log or the referrer.
- On a shared tablet the board shows the values of whoever is signed in. The name stands in the head of the page.

## 10. Stages

| Stage | What | Where |
|---|---|---|
| **0** | Measure: small and large label with real addresses, reading distance on tablet and phone; two labels in one picture; one iPhone; ten people looking at one hall | `oaap-lab` |
| **1** | **Display only.** Board at the code, hold, ask; `board` in the assistant; reads counted without a person; large label and the printed machines of the hall, live state of the running game, `refresh_s` 2 | `chat`, `mcp-gateway`, `halle` |
| **2** | **More about the machine:** the hall writes its machines into the twin, state with history and a simulated energy use, marked as simulated; the board gets a second page for it | `halle`, twin, `chat` |
| **3** | Sightings (§4.2), first with the machines and places of the hall | `mcp-gateway`, `chat` |
| **4** | Buttons at the edge | `chat` |
| **5** | The board in the room, set again at every look; a label on the floor with a 3D object on it (§7.1) | `chat` |
| **6** | Later, each with its own decision: operating from the picture, Meta Quest, status changes through the twin, pallets with the codes of the trade, wiki page and 3D object | – |

Stage 1 is useful alone. Stages 2 to 5 do not depend on each other except where named; their order is Jörg's. Stage 5 does not start before stage 1 was used at a machine.

**Tests every stage carries:** the page sends no picture; a foreign code causes no request; a tool that is not reading is refused as a board; a tool or
argument sent by the page is refused; the mark of §4.1 on a writing call still writes a row; an inactive card ends the board at
the next read; one label in the picture for a minute counts one scan; a failed read turns the values grey. **With stage 3:** at `count` and `object` no table and no log names a
person with a card; at `person` nothing is recorded before *Verstanden*; somebody outside the named group reads no name; names are gone after the
days and at once after switching back.

### 10.1 Stage 1 as built (2026-12-28, CS 1359)

chat 0.50.0, mcp-gateway 0.65.0, halle 0.11.0, platform 0.1.575. The contract is `oaap.ai.assistants` §2k and `oaap.ai.mcp-gateway` §9.0. What differs from the
text above:

- **§4.1, a marked call of a tool that writes is refused**, with a row, instead of executed without the mark. A board never has a reason to write, and
  a call that is executed although its mark is wrong would hide the mistake.
- **§4.1, reads are counted per day, access profile, view and tool.** The profile belongs to an app, not to a person. Without it a board would read past the
  profile's budget.
- **A platform change was needed after all:** a recipe hands `board` to the assistant only from 0.1.575 on (`oaap.core.tenant` 1.44).
- **The code never stands in an address.** Between the chat and the camera page it travels in the tab's session storage.
- **The colours of the six machines** are chosen from the chat's list. The playing field has no team colours to take over.
- **A recipe never changes an assistant that exists.** An installation set up before takes its run back and sets up again; cards and codes stay.
- **There is no form for `board` yet.** It comes with an app's recipe; changing the assistant in the chat keeps it.

## 11. Changes to specifications (with the stage that needs them)

- `oaap.ai.assistants`: field `board`, tests.
- `oaap.ai.mcp-gateway`: §9 count without a person for board reads, the switch per view; §3.9f level and sightings (stage 3), `label_mm` (stage 5).
- `oaap.apps.runtime`: nothing expected. Stage 0 confirms that the gateway lets the page use the camera.

## 12. Decisions (taken 2026-12-28)

Jörg: D6, D8 and D11 as below, „Sonst wie empfohlen“.

| # | Question | Decision | Alternative |
|---|---|---|---|
| **D1** | What is the basis? | **The board at the code**, camera only; the room comes on top | WebXR as the basis: no Firefox, and not reliable on the measured tablet |
| **D2** | Where does the view live? | **A page of its own in the chat app**: same sign-in, cards, tiles, confirmation | in the hall: only for the hall; an app of its own: cards, rights and consent a second time |
| **D3** | Which label? | **The one of RFC-0164**, one code for chat, tablet and later the headset | a code of its own for the camera view |
| **D4** | Where do the values come from? | **One reading tool of the assistant's view**, polled | a stream over MQTT to the browser: faster, but a new way past the gateway |
| **D5** | Who defines the board? | **Whoever may manage the assistant**, as a field of it | each app draws its own board (MCP Apps): freer, but foreign HTML over the camera picture |
| **D6** | Record who looked? | **Configurable, never secret** (Jörg): counted by default; a tenant may record what was seen where, and by whom (§4.2) | Claude's recommendation: only count |
| **D7** | Camera pictures? | **Stay on the device**, no photo function | a photo for a fault report: useful, but a matter of its own (RFC-0102) |
| **D8** | Commands? | **Display first, then buttons at the edge of the same page; operating from the picture stays open** for full screen and headsets (Jörg), under the conditions of §8 | Claude's recommendation: only from the held board |
| **D9** | How does the board in the room deal with errors? | **Set again at every look, fade without one** | leave it where it was |
| **D10** | A second, large label? | **Yes**, 80 mm, same code | only shorter addresses |
| **D11** | First case? | **The hall scenario for the Elbfabrik** (Jörg): the machines of the playing field printed with a code, the live state of the running game; display only; later history and energy through the twin | a real machine through the twin |
| **D12** | Build iOS now? | **No promise.** Same page, measured in stage 0, limits written in the help | only Android |

**Open, needed before stage 3:**

| # | Question | Recommended | Alternative |
|---|---|---|---|
| **D13** | Who switches names on, and how? | **`tenant_admin`, with purpose, days and readers; notice before the camera; own entries visible** (§4.2) | the operator of the node has to release it per tenant first: a second pair of eyes, one more step |
| **D14** | Is a sighting recorded by itself or by a tap? | **By itself for places and machines, by a tap *Hier gesehen* for things that move** | always by itself: complete, but every passing glance is a record |

**Decided for stage 5 (Jörg, 2026-12-29, both as recommended):**

| # | Question | Decision | Alternative |
|---|---|---|---|
| **D15** | Where does the 3D object come from? | **From the kind of card**: a small set of simple built-in shapes first, later a model file per kind or asset | only model files: every asset needs one before anything is seen |
| **D16** | One component for several apps? | **Yes**, one source, copied into each app that uses it, as the decoder is today | build it into the chat only; the figure of I-109 would need a second one |

## Non-goals

- An Android app or anything else to install.
- Working without a network.
- A safety display, a replacement for signals at the machine.
- Recognising a machine without a code, or people at all. Following a device by radio or GPS.
- Boards for people who are not signed in. Terminals without a sign-in are a matter of RFC-0159.

## Zusammenfassung auf Deutsch

**Worum es geht.** Jemand hält ein Tablet auf eine Maschine. Die Kamera sieht das Etikett, das dort hängt, und daneben erscheint eine **Tafel**
mit den Werten der Maschine. Ein Tipp hält die Tafel fest, das Tablet kann herunter. Von dort öffnet sich der Assistent, der den Ort
schon kennt.

**Die Grundlage ist die Tafel am Code (D1).** Sie braucht nur die Kamera und lief in allen getesteten Browsern. Die Tafel im Raum kommt dazu, wo der
Browser sie kann. Am Tablet lag sie nach 15 m Gehen 35 cm daneben. Darum gilt: **Der Code ist die Wahrheit, der Raum überbrückt nur** (D9).

**Kein zweites System.** Das Etikett ist das der Kontextkarten (RFC-0164). Die Ansicht ist eine eigene Seite im Chat (D2), die Werte liest ein
Werkzeug des Assistenten als die angemeldete Person, ohne KI und ohne KI-Punkte (D4). Wer eine Maschine nicht sehen darf, sieht sie auch hier nicht.

**Erster Fall ist die Elbfabrik (D11).** Die Maschinen des Spielfelds werden als Blätter mit Symbol, Nummer, Teamfarbe und Code gedruckt. Die Tafel
zeigt live den Stand des laufenden Spiels, zunächst nur als Anzeige. Ein Satz Blätter reicht für alle Räume, denn die App kennt den Raum der Person. Historie und
Energieverbrauch folgen in Stufe 2: Die Halle nutzt den Zwilling heute noch nicht und kennt keine Energie, beides muss gebaut werden. Der Verbrauch
ist simuliert und wird so gekennzeichnet.

**Sichtungen (D6, Jörg).** „Wer hat Palette X wo zuletzt gesehen?“ soll beantwortbar sein. Je Kartenart gibt es drei Stufen: nur zählen (Vorgabe), **was wo
wann** gesehen wurde, oder auch **von wem**. Die dritte Stufe ist ein Bewegungsprofil und nie heimlich:

- Der Mandanten-Admin schaltet sie ein und muss Zweck, Aufbewahrung in Tagen und die lesende Gruppe angeben.
- Vor dem Start der Kamera steht, was erfasst wird. Ohne „Verstanden“ keine Kameraseite. Im Kopf der Seite bleibt es sichtbar.
- Jeder sieht die eigenen Einträge. Nach Ablauf verschwinden die Namen.
- „Verstanden“ ist ein Hinweis, keine Einwilligung. Ob der Zweck erlaubt ist und der Betriebsrat zugestimmt hat, klärt der Betreiber.

Bei Paletten fehlt noch etwas: Das Etikett sagt, was es ist, nicht wo. Der Ort kommt aus einem Ortsetikett, das vorher oder im selben Bild gelesen wird.
Außerdem tragen Paletten Handelscodes, die erst zu einem Objekt im Zwilling führen müssen.

**Bedienen (D8, Jörg).** Zuerst nur Anzeige, danach Knöpfe am Rand derselben Seite, neben dem Kamerabild oder unter der festgehaltenen Tafel. Bedienen aus dem Bild
heraus bleibt für Vollbild und Brille offen, unter einer Bedingung: Welche Maschine gemeint ist, sagt das gerade gelesene Etikett, nie allein die Position. Über
den Zwilling geht das generisch mit den Statuswechseln, die ein Typ erlaubt. Er ändert damit den Status im Zwilling; damit eine echte Maschine reagiert, muss
eine App oder ein Flow auf das Ereignis antworten.

**Etiketten (D10).** Unsere Etiketten sind viel feiner als die gemessenen Codes, das Tablet liest sie nur bis 52 cm. Darum gibt es
ein großes mit 80 mm, das bis 182 cm gelesen wird (gemessen am 28.12., das Telefon liegt gleichauf).

**Code am Boden mit 3D-Maschine (§7.1, Jörgs Idee vom 28.12.):** Mit einer Messseite in vier Fassungen ausprobiert. Mit Papier stand die Maschine am 29.12. auf Tablet und S22 ruhig, klein und groß. Dafür braucht es
einen groben Code mit bekannter Größe, mehrere übereinstimmende Blicke vor jedem Nachrücken und Vorsicht mit dem Boden, den das Gerät erkennt. Größe und Kartenplatz bleiben umschaltbar. Erkennen und Hinstellen wird
ein gemeinsamer Baustein; was darauf steht, bringt die App mit: Maschine, anderes Asset oder Figur (I-109). Im Chat ist davon noch nichts gebaut.

**Kamera (D7):** Die Bilder bleiben auf dem Gerät, es gibt keine Fotofunktion.

**Stufen:** 0 Messen, 1 Anzeige in der Halle, 2 Historie und Energie über den Zwilling, 3 Sichtungen, 4 Knöpfe am Rand, 5 Tafel im Raum, 6 später:
Bedienen aus dem Bild, Meta Quest, Paletten, Wiki und 3D.

**Stufe 1 ist gebaut (28.12.)**, nur auf dem Testknoten. Anders als oben: Ein schreibendes Werkzeug wird als Tafel abgelehnt statt ohne Marke ausgeführt. Gezählt wird
auch je Zugangsprofil, sonst läse eine Tafel an dessen Budget vorbei. Die Plattform musste mit: Erst ab 0.1.575 reicht ein Rezept die Tafel weiter.

**Entschieden (Jörg, 28.12.):** D6, D8 und D11 wie oben, die übrigen wie empfohlen. **Offen vor Stufe 3:** D13 (wer Namen einschaltet) und D14 (Sichtung von selbst
oder per Tipp).
