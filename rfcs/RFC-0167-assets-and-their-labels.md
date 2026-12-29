# RFC-0167: Assets and Their Labels — One Code per Thing, for the Wall and for the Floor

- **Status:** **Accepted (2026-12-29)** — D1–D12 as recommended (Jörg), D13 added the same day. Stages 1 and 2 built: `assets` 0.6.0, `chat` 0.58.0, `personas` 0.6.0,
  `sprache` 0.1.0, in use at the tenant kix. The speaking persona was tried on a tablet and an S22; the machine card with values and an iPhone are not measured yet; §12 says what changed while building.
- **Date:** 2026-12-29
- **Authors:**
  - Jörg: the wish: print codes with context quickly, for walls and floors, first for the personas and the machines of the workshop hall; as generic as
    possible; an app like `personas`, but for assets; the name plate that is scanned and moved in the room; several scenarios that grow together.
    Earlier ideas: a small web code to cut off, a picture in the middle, a code that opens an address with context (I-111), talking to an asset (I-103).
  - Claude: facts, design, stages.
- **Depends on:** RFC-0164 (context cards), RFC-0157 (personas), RFC-0165 §6 and §7.1 (labels, floor code), I-109 (figure on a code).
- **Relates to:** RFC-0031 and RFC-0125 (twin, `asset_kind`), RFC-0144 (short links), RFC-0110 (wiki), RFC-0142 (phone), I-103, I-104, I-111, I-112.

## Summary

A small app, `assets`, knows **things** (a machine, a persona, a room, an exhibit) and prints **labels** for them. A label carries an address with a random
code and nothing else. The server knows the rest: which thing, wall or floor, how large, which picture is in the middle, and what a scan opens.

The first stage prints and opens. A scan leads to what exists today: the persona's page or the assistant at the machine. Later stages add the room, the
movable name plate, and the twin. Nothing in `personas` or `halle` has to change for the first stage.

## 1. Facts

Read on 2026-12-29 unless marked as measured or computed.

- **F1** Two apps already print codes with context, each in its own way. `personas` has a code per persona and place, `/c/<code>`, with a print page. The chat
  has a code per context card, `/?karte=<code>`, with a small and a large label. Neither prints for the floor, and neither has a picture in the code.
- **F2** The codes of context cards are assigned by the gateway, and the exchange file leaves them out (RFC-0164 §7). The hall offers its machine cards as such
  a file. So **another app cannot learn the address of a machine's label from the hall**; the chat shows it only to those who manage cards.
- **F3** `personas` has a door for tools that lists its codes. It needs a subscription key.
- **F4** The camera page of the chat (RFC-0165) recognises labels of context cards only.
- **F5** *Measured* (S22, paper, one run): a floor code of 165 mm with 29 modules and a 40 mm picture in the middle was read up to 2.33 m. A small web code
  cut off the same sheet opened the page with the phone's camera. A run without the picture on the same day is missing.
- **F6** *Computed:* a picture of 7 of 29 modules cost no range up to 2.5 m. A larger one (11 of 33, highest error correction) was no longer read at 2.5 m.
- **F7** *Measured* (RFC-0165 §7.1): 37 modules on the floor were hardly read from the side, 29 modules were.
- **F8** *Computed:* an ordinary address of a tenant's app with ten random characters needs 33 modules. **Written in capitals it needs 29**, because the code then
  uses its denser alphabet. Host names ignore case; the path must be made to. The encoder does not support this alphabet yet. A long host name (46 characters)
  needs 33 instead of 37.
- **F9** *Measured:* the printed size must be known to place anything in the room; a wrong size reports no error, the object just stands in the wrong place.
- **F10** *Measured:* without a look at the code the figure was off by 5.7 cm and 7° after 7 m and 200 s.
- **F11** The twin has types with relations. `asset_kind` (type or instance) is proposed in RFC-0125 and not built.

## 2. Two objects

**The asset** is the thing. It holds only what a label and its page need:

| Field | Meaning |
|---|---|
| `title` | "Machine 3", "Sascha" |
| `kind` | free list of the tenant: machine, persona, place, exhibit … A kind brings defaults for labels and the shape in the room |
| `picture` | optional: logo, photo, figure |
| `plate` | name plate, up to eight lines of label and value ("Year": "2026") |
| `actions` | 1–5 targets, each with a title and an address (§4) |
| `state` | active or inactive |
| `twin_ref` | empty until stage 4 (§8) |

**The label** is one printed code of an asset. An asset may have several.

| Field | Meaning |
|---|---|
| `code` | ten random characters without look-alikes, assigned by the server |
| `mount` | `wall` or `floor` |
| `size_mm` | printed width of the code without its margin; corrected by hand if the printer scaled |
| `middle` | nothing, the asset's picture, its name plate, or its title |
| `where` | free text: "north side" |
| `state` | active or withdrawn |

**Why two objects:** the size and the place belong to the piece of paper, not to the machine. A machine can carry one label at eye height and one on the floor. A lost
label is withdrawn without touching the other.

The order of things is that of an equipment master: the label is the number on the machine, everything else is in the record and can change without printing again.

## 3. Printing

The aim is **from a list to a stack of paper in one step**: choose assets, choose sheets, print.

| Sheet | Code | Per A4 page |
|---|---|---|
| wall, small | 40 mm | 8 |
| wall, large | 80 mm | 2 |
| floor | 165 mm | 1, with an arrow for the front |

- Each label shows title, `where` and, if wanted, the name plate beside the code. On the floor sheet a strip with a small copy of the code can be cut off, for the wall or a table.
- **One code for both jobs.** The phone's camera opens the page with it; the page finds the same code again on the floor. The separate web code of the probe is no longer needed.
- **The picture in the middle** covers at most 7 of 29 modules or 6 % of the area, so that the range stays (F6). Default: the asset's picture on the floor, nothing on
  the small wall label, where it has not been measured.
- **Capitals** (F8): the address is printed as `HTTPS://<HOST>/E/<CODE>`. That every phone opens it is measured in stage 0; if not, ordinary writing and 33 modules.
- **The size is checked:** every sheet has a line of 100 mm. Whoever measures something else enters it, and the size of the label is corrected.
- Assets come in by hand, as a table (title, kind, address, plate, one line each), or by scanning a label that already hangs somewhere.
- The app prints its own codes only. Rounded or decorated codes are not part of this RFC; they need a measurement of reading *and* position first (I-111).

## 4. What a scan opens

1. `/e/<code>`: sign-in first if needed, then back to the same address. Reading ignores case.
2. **One action: it opens at once. Several: a page of the asset** with picture, name plate and one button each.
3. Unknown, withdrawn and inactive give the same sentence.

**An action is an address inside the tenant.** Allowed are the hosts of the tenant's own apps; an administrator can add others. An address outside the list
cannot be saved. Otherwise a label with our look could lead anywhere.

**The first two cases need no change in the other apps:**

- **Persona:** the address is the one of its code in `personas`. That app keeps deciding about place, time and expert.
- **Machine:** the address is the one of its context card in the chat. The chat opens *At the machine* and the card binds the machine as today.

**Taking them over** (F2, F3): stage 1 reads a pasted table, or the camera reads the labels that exist. For the machines the chat needs one small addition, *copy
addresses* on the page of a card kind, for those who may manage cards. Fetching by an interface comes when a second tenant asks for it.

**Old labels stay valid.** They point to their own apps. **The camera of the chat reads both** (chat 0.56.0, planned for stage 4 at first): when it sees
`/e/<code>` at a name beside its own, the page asks there, with the sign-in of the person, whether the label leads to this chat
(`/e/<code>?ziel=1`). The app a label leads to gets the address; from there on the label counts like one of the chat's own. Another app of the same tenant gets what every
signed-in user sees on the page of the asset: title, kind, name plate, picture and targets (assets 0.3.0). The camera of the chat then shows a board with these
and a button per target, so a persona is no longer "unknown" there (chat 0.57.0). Everybody else, released outside names included, hears the same refusal,
whether the label exists or not.

**A floor label opens the page of the asset**, also with one action, because *Show in the room* is offered there. Where the browser cannot show a
room, the page says so, shows the actions, and on Android offers to open itself in Chrome. (Until 0.2.1 it went on by itself with one action. In the first test on
printed sheets, in Firefox, nobody could tell that there was a room view.)

## 5. In the room (stage 2)

Offered as *Show in the room* where the browser can. The part that sees and places comes from the probe (`oaap-lab/xr-probe`), as one component copied into the app
(RFC-0165 D16). Its rules hold, with three additions from the figure:

- **A floor label is the floor.** The floor the device detects is measured and not used. It lay up to 18.5 cm below the paper.
- The size comes from the label's record, never from an assumption (F9).
- What stands there comes from the kind: a simple built-in shape, or the asset's picture as an upright figure that turns with the person.

The board above it shows title and name plate, and the actions as buttons at the edge of the screen. **Talking stays in the app that can:** a persona's
questions, its confirmed answers and its voice belong to `personas`. That app hands them to this view, so that Sascha speaks in the room (D9, how: §12).

The test pages of the probe stay as they are.

## 6. The name plate, and moving it (stage 3)

- The scan of a wall label brings the name plate into the room as a board at the label. A finger moves it, along the wall or towards the person.
- **Moving is private until somebody saves.** Every viewer may move a board for the moment. *Save the place* is for editors. The place is stored with the label, in
  centimetres from the code. It is the same for everybody and survives a day, because the code is found again.
- An asset may have several boards later: values, a note, a picture. Each has a place of its own.
- **A board the device only remembers is not exact** (F10). It carries the title of its asset and never takes a command (RFC-0165 §7).
- **Reading a real name plate** with the camera, so that its lines fill the record, is a step of its own: here a picture leaves the device for a model. It happens only on a
  tap that says so, the picture is not kept, and a person confirms every line. Nothing of it is measured.

## 7. Security

- **The code is no key** (RFC-0164 §8). A photographed label opens the sign-in, and behind it only what the person may see anyway. What an action shows is decided by the app
  it leads to.
- Every page needs a sign-in. Names and plates of assets are visible to every signed-in user of the tenant; the page for editors says so.
- Looking up codes is limited per person. Scans are counted per label and day, **without the person**. The levels of RFC-0165 §4.2 are not part of this app.
- Titles, plates and pictures are data: escaped on every page, never shown to a model as an instruction. SVG pictures are checked as in `personas`.
- Camera pictures stay on the device, with the one exception of §6.
- **A voice goes to the tenant's own server and no further** (D13): one recording, after consent, on pressing a button. It is turned into text in memory and dropped.
  Neither sound nor text nor person is stored or logged by the recogniser. The visitor sees the text before anything is asked.
- At a machine the title is always shown. The app is information, not a safety device.

## 8. Not a second master record

The risk of this app is a second pile of master data beside the twin. So:

- The fields of §2 are all there are. No values, no history, no relations.
- From stage 4 an asset can point to an object of the twin. **Then the twin leads**: title and plate are read from it and cannot be edited here. The label stays here.
- Relations ("is of type", "stands in", "is looked after by") are read from the twin and never kept here. The name plate of a type can serve all its machines once
  RFC-0125 brings `asset_kind`.
- Talking to an asset (I-103) uses facts from the twin and confirmed knowledge from the wiki. That is an RFC of its own.

## 9. Interfaces

- Roles: `user` scans and looks, `keyuser` and `admin` edit and print.
- Store: a small database of its own, part of the backup like any app. Export and import as a file, codes included, because labels hang on walls: a restored app must know them.
- No model, no gateway and no twin in stage 1.
- MCP tools (list assets, create, make labels) when somebody needs them.

## 10. Stages

| Stage | Content | Touches |
|---|---|---|
| **0** | Measure: does the camera of an S22 and an iPhone open an address in capitals; 29 modules with capitals on the floor; the return to `/e/<code>` after sign-in with a tenant realm; picture in the middle at 40 and 80 mm | `oaap-lab` |
| **1** | Assets, labels, sheets for wall and floor, table import, `/e/<code>` with actions; *copy addresses* in the chat | new `assets`; `chat` (small) |
| **2** | Show in the room: shape or figure on the floor label, title and plate as a board; the chat's camera recognises labels of assets. Second half: a persona speaks there (D9) | `assets`, `chat`; `personas` |
| **3** | Name plate on the wall label, moving and saving; afterwards reading a real plate | `assets` |
| **4** | Twin leads; talking to an asset | `assets`, `chat`, twin; own RFC for the talk |

Each stage is useful without the next. **Stage 1 is done when** six machines and the personas of one workshop tenant are printed from one list for wall and floor, and
each label opens the right page on a phone, signed in as a participant.

## 11. Decisions

| | Question | Recommendation | Alternative and its price |
|---|---|---|---|
| **D1** | Own app, or part of the chat? | **Own app** `assets` | in the chat: fewer apps, but things without an assistant would need one |
| **D2** | One code or two per label? | **One**, it opens the page and carries the room | the cut-off web code: longer paper, two codes to keep together |
| **D3** | Labels as objects of their own? | **Yes**, an asset may have several | one code per asset: simpler, but wall and floor differ in size |
| **D4** | One action: open at once? | **Yes**; several: page of the asset | always the page: calmer, one tap more at every scan |
| **D5** | How do machines and personas come in? | **Table or scan of the old label**, *copy addresses* in the chat | an interface to both apps: comfortable, but coupled from the first day |
| **D6** | Picture in the middle by default? | **On the floor yes, on small wall labels no** | everywhere: not measured on small labels |
| **D7** | Who edits and prints? | **`keyuser` and `admin`** | a list per kind or team: later, if needed |
| **D8** | Who sees an asset? | **Every signed-in user of the tenant** | without sign-in for fairs: a decision of its own with its own limits |
| **D9** | Does Sascha speak in the room (stage 2)? | **Yes, as the second half of stage 2**: `personas` offers its confirmed answers to the signed-in person | only a figure with a button to its page: less work, but loses the interview |
| **D10** | Who saves the place of a board? | **Editors**; everybody moves for the moment | everybody: boards wander |
| **D11** | Asset known to the twin? | **The twin leads**, from stage 4 | the app leads: two truths |
| **D12** | Order after stage 1? | **Room before name plate** | name plate first: new ground, while the room only moves over |
| **D13** | May a visitor ask by voice? | **Yes** (Jörg: allowed, but confirmed): the host switches it on per persona, the visitor consents, then confirms the recognised text; recognised on the tenant's own server by an app of its own | the browser's recogniser: on Android its on-device form seems to be missing, so the voice would go to a foreign service |

## 12. What building changed

- **The strip on the floor sheet has a code of its own** (32 mm, a wall label). §3 said a copy of the floor code. The same code in two sizes would tell the
  room view a wrong size (F9), and the strip is a second piece of paper anyway.
- **No separate measuring sheet for stage 0.** The app prints capitals; `ASSETS_CAPITALS=0` turns to ordinary writing. The first print is the measurement.
- **Capitals matter more than expected.** *Computed* with the decoder of the probe, 165 mm, seen at 50° with noise: from 2.5 m all codes of 29 modules were
  read (4 of 4, with and without a picture), none of 33 (0 of 8) and none of 37 (0 of 4). From 1.5 m all were read. 29 modules hold up to 61 characters: kix fits
  (44), oaap-test does not (67 characters, 33 modules).
- **The picture's window is computed per code size:** 7 modules from 29 to 41, 5 at 25, none from 45, so that every block keeps one spare codeword.
- **Allowed targets:** names beside the app under the tenant's automatic address, asked when saving and again at every scan. In the default tenant
  this includes the front address of other tenants on the node, because both have the same form.
- **The kind decides the shape** (stage 2): *Maschine* stands there as a built-in shape, 50 cm high at first; anything with a picture as an upright figure, a
  persona 1.65 m high; without a picture only the board. A slider changes the height from 30 cm to 2 m. The kind is still free text.
- **The card of a machine shows live values** (`assets` 0.6.0, `chat` 0.58.0). At first the lamps were dark, because `assets` does not know the state of a machine; the
  first test on devices asked for more. Now the page reads the board of the place from the chat, as the person and without a model, when a target of the
  asset opens a card there. State, bar, order and age are on the card, and the matching lamp lights up. An unknown word lights none, and after a failed read
  they go out. `assets` stores nothing of it. Type, year and maintenance are not shown: they belong to the twin (stage 4).
- **The empty margin of a picture is cut off**, so that the feet stand on the paper and the height is the height of the figure.
- **The asking page needs a permission of its own:** `connect-src` of the camera page names the apps beside it, taken from the names the platform gives the app,
  never from the request.
- **Personas are typed in** (title, kind, code id, with the common beginning of the address once): their list of codes shows no addresses.
- **Scanning an old label** into the first target uses the browser's own reader, so the button exists only where there is one (Chrome on Android).

- **A persona speaks in the room** (D9, `personas` 0.3.0, `assets` 0.4.0). The browser fetches, with the person's own sign-in, from the visitor code the asset leads to:
  confirmed answers word for word, the faces, the interview and the defaults (`/c/<code>/raum`). Only apps of the same tenant may read it, and the page's
  `connect-src` names that one app. If it does not answer, the picture stands there without a voice, as before.
- **A recorded sound belongs to its wording.** Sounds are made beforehand and loaded by a host as a file. A changed answer has no sound until a new one is loaded; until
  then a German voice on the device speaks, never one the browser reports as coming from the network. So the figure never says something outdated.
- **Fixed sentences have a sound too** (`personas` 0.6.0): "I do not know that yet" and the sentence for a missing model. In the test the device's voice broke in there.
  What a model words freely is still spoken by the device.
- **A spoken question** (D13, `assets` 0.5.0, `personas` 0.5.0, new app `sprache` 0.1.0). The browser sends the recording to `personas`
  (`POST /c/<code>/raum/hoeren?ja=1`), which passes it to `sprache` over a destination `app:<instance>`. Text comes back, with up to two confirmed questions that sound
  almost the same (*Did you mean …*), because the recogniser mishears single letters. Only the confirmed text is asked (`/raum/frage`), by the same rules as on the web page.
- **Measured** on oaapx03 with 4 of 6 cores, 18 German questions, two synthetic voices: Whisper *small* 1.9 s per sentence, 2.3 % wrong words (3.9 % with noise), 0.7 GB;
  *large-v3-turbo* 7.4 s, 1.6 %, 1.3 GB. So *small*. Real voices are not measured.
- **Requests from the room are `text/plain`.** A browser's preflight carries no sign-in and would not pass the gateway. In its place `personas` checks the `Origin`, which a
  browser names on every POST.
- **Questions are counted by way** (`personas` 0.4.0): web page, list in the room, spoken; heard in the interview apart. Per entry, day and place, without the person.

## Non-goals

- No maintenance planning, no stock list, no replacement for the twin.
- No own native app, no print service: the browser prints.
- No NFC and no own pattern instead of the code (I-112); an NFC tag can carry the same address at any time.

## Zusammenfassung auf Deutsch

**Worum es geht.** Eine kleine App `assets` kennt **Dinge** (Maschine, Persona, Raum, Exponat) und druckt **Etiketten** dafür, für Wand und Boden. Auf dem Etikett steht nur eine
Adresse mit zufälliger Kennung. Alles Weitere weiß der Server: welches Ding, wie groß gedruckt, welches Bild in der Mitte und was sich beim Scannen öffnet. Darum lässt sich das Ziel
ändern, ohne neu zu drucken. Vergleich aus SAP: Das Etikett ist die Equipmentnummer, der Rest steht im Stammsatz.

**Zwei Objekte (§2).** Das Asset ist das Ding, mit Titel, Art, Bild, Typenschild und bis zu fünf Zielen. Das Etikett ist das Stück Papier, mit Kennung, Wand oder Boden und Größe. Ein
Asset kann mehrere haben; ein verlorenes wird einzeln gesperrt.

**Drucken (§3).** Assets auswählen, Bögen auswählen, drucken: Wand klein (40 mm, acht je Seite), Wand groß (80 mm, zwei je Seite), Boden (165 mm, eines je Seite). **Ein Code genügt:** Die
Handykamera öffnet damit die Seite, die Seite erkennt denselben Code am Boden wieder. Den abgeschnittenen Webseiten-Code der Messseite braucht es dann nicht mehr. Damit der Code grob genug
bleibt, wird die Adresse in Großbuchstaben gedruckt (gerechnet: 29 statt 33 Module). Ob jede Handykamera sie öffnet, misst Stufe 0.

**Scannen (§4).** Hat ein Asset ein Ziel, öffnet es sich sofort, bei mehreren kommt eine Seite mit Knöpfen. Personas und Hallenmaschinen führen dorthin, wo sie heute schon hinführen.
An `personas` und `halle` ändert sich nichts, am Chat eine Kleinigkeit: Die Kennungen der Maschinenkarten kennt nur das MCP-Gateway, darum bekommt der Chat den Knopf „Adressen kopieren“.
Alte Etiketten bleiben gültig. Die Kamera des Chats erkennt beide: Sieht sie ein Etikett aus Assets, fragt sie dort, ob es zu diesem Chat führt. Dann erfährt sie die Adresse und zeigt die Werte. Führt es woandershin (Sascha), zeigt sie Bild, Typenschild und die Ziele als Knöpfe. Ein Browser ohne Raumansicht sagt das am Bodenetikett und bietet Chrome an.

**Im Raum (§5, Stufe 2).** Ein Bodenetikett öffnet die Seite des Assets mit „Im Raum ansehen“. Die Maschine erscheint als einfache Form. Ihre Karte zeigt die aktuellen Werte aus der
Tafel des Chats, und die passende Lampe leuchtet; ohne Verbindung sind die Lampen aus. Sascha steht als Aufsteller da und spricht seine bestätigten Antworten wörtlich, auf Wunsch als Interview mit einer zweiten Stimme. Fragen wählt man aus der Liste oder spricht sie: Der Gastgeber schaltet das je Persona ein, der Besucher stimmt zu und bestätigt den erkannten Text. Die Aufnahme geht nur an die App Spracherkennung auf dem eigenen Server und wird nicht gespeichert (D13). Gezählt wird je Frage und Weg, ohne Person. Zu jedem Text gibt es einen fertigen Ton; nach einer Änderung spricht die Stimme des Geräts, bis ein neuer geladen ist. Die erprobten Teile der Messseite ziehen um, die Testseiten bleiben stehen. Beim Bodenetikett gilt der Code als Boden.

**Typenschild (§6, Stufe 3).** Der Scan holt es als Tafel in den Raum, man schiebt es mit dem Finger. Jeder darf für den Augenblick verschieben, speichern dürfen nur Bearbeiter. Ein echtes
Typenschild mit der Kamera auszulesen, kommt danach. Nur dabei verlässt ein Bild das Gerät, nach einem eigenen Tipp, und ein Mensch bestätigt jede Zeile.

**Sicherheit (§7).** Der Code ist kein Schlüssel. Ohne Anmeldung öffnet sich nichts, und was jemand sieht, entscheidet die Zielanwendung. Ziele dürfen nur auf Apps des eigenen Mandanten zeigen.
Scans werden ohne Person gezählt.

**Kein zweiter Stammdatentopf (§8).** Die App hält keine Werte, keine Historie, keine Beziehungen. Ab Stufe 4 kann ein Asset auf ein Objekt im Zwilling zeigen, dann führt der Zwilling.

**Stufen (§10):** 0 Messen (Großbuchstaben an S22 und iPhone, Rücksprung nach der Anmeldung, Bild auf kleinen Etiketten), 1 Drucken und Öffnen, 2 Raum, 3 Typenschild und Verschieben,
4 Zwilling und Gespräch mit dem Asset (eigener RFC).

**Stand (§12):** Angenommen am 29.12.2026, alles wie empfohlen. Die Stufen 1 und 2 laufen in kix. Beim Bauen geändert: Der Abschnitt am Bodenblatt hat eine eigene Kennung, weil er anders
groß ist. Ein eigenes Messblatt entfällt, der erste Ausdruck ist die Messung. Gerechnet liest der Decoder einen Bodencode mit 29 Modulen aus 2,5 m immer, mit 33 nie; kix hat 29,
oaap-test wegen der langen Adresse 33.

**Entschieden (§11):**

| | Frage | Empfehlung |
|---|---|---|
| D1 | Eigene App oder Teil des Chats? | eigene App `assets` |
| D2 | Ein Code oder zwei je Etikett? | einer |
| D3 | Mehrere Etiketten je Asset? | ja |
| D4 | Nur ein Ziel: sofort öffnen? | ja, bei mehreren eine Seite |
| D5 | Wie kommen Maschinen und Personas hinein? | Tabelle oder altes Etikett scannen |
| D6 | Bild in der Mitte als Vorgabe? | am Boden ja, auf kleinen Wandetiketten nein |
| D7 | Wer bearbeitet und druckt? | Keyuser und Administratoren |
| D8 | Wer sieht ein Asset? | jeder angemeldete Nutzer des Mandanten |
| D9 | Spricht Sascha auch dort im Raum? | ja, als zweite Hälfte von Stufe 2 |
| D10 | Wer speichert den Platz einer Tafel? | nur Bearbeiter, verschieben darf jeder |
| D11 | Asset steht auch im Zwilling? | dann führt der Zwilling |
| D12 | Was nach Stufe 1? | erst der Raum, dann das Typenschild |
| D13 | Darf ein Besucher mündlich fragen? | ja, nach Zustimmung und mit Bestätigung des Textes, auf dem eigenen Server |
