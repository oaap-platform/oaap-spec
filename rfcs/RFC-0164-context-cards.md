# RFC-0164: Context Cards — a Scan Tells the Assistant Where It Is

- **Status:** **Accepted (2026-12-24)** — D1–D12 as recommended (§10; Jörg: „Ja, D1 bis D12 wie empfohlen“). Stage 0 measured (§12), stage 1
  built and measured on `oaap-test` (§13): chat 0.45.0, mcp-gateway 0.62.0, distributed. Stage 2 built and measured there (§14): chat 0.46.0, mcp-gateway
  0.63.0, not distributed. First case, a machine of the workshop hall, built and measured there (§15): halle 0.8.0, chat 0.47.0, mcp-gateway
  0.64.0, platform 0.1.563, not distributed.
- **Date:** 2026-12-24
- **Authors:**
  - Jörg: the idea (I-107): an assistant that needs context which cannot be typed, for example a location from a QR
    code; a scan that activates something like a skill or a system prompt, plus context as key and value.
  - Claude: facts, design.
- **Depends on:** RFC-0074 and RFC-0097 (assistants, kept in the MCP gateway), RFC-0102 stage 1 (codes in the chat),
  RFC-0154 (confirmation card), RFC-0160 (tiles; `fixed` values set by the chat).
- **Relates to:** RFC-0132 (grants), RFC-0144 (short links), RFC-0157 (personas), RFC-0125 and RFC-0031 (twin),
  I-102 (role play with a persona), I-103 (talk to an asset).

## Summary

An assistant may say: *I need to know where you are.* Then its chat offers no input field, only "scan the code at your
workplace". The code carries **an identifier and nothing else**. The tenant keeps what belongs to it: a **context
card** with values (`arbeitsplatz = 1000`) and, through its kind, an additional instruction.

After the scan the conversation is bound to this card. The head of the chat shows it, the model is told, and the
values can be **set into tool calls by the server**, so a report from workplace 1000 is about workplace 1000 whatever
the model writes.

A card gives no right, and a printed code does not prove that somebody stands there.

## 1. Facts (read 2026-12-24: `chat` 0.44.0, `mcp-gateway` 0.61.0, `personas` 0.2.2; nothing measured)

- **F1** A scanned code is text in a message (`oaap.ai.assistants` §2e). It opens nothing, selects nothing and sets
  no state. The model reads it again in every turn.
- **F2** Measured in RFC-0102 stage 1: a small model may follow a sentence printed on a label. Marking the text as
  foreign is no protection.
- **F3** After a scan no grant counts in that conversation (D21 of RFC-0102), because foreign text is in it.
- **F4** An assistant has one `system` text of up to 8,000 characters. The chat adds the date, the name of the person
  and, in a workspace, a text of that workspace. There is no other place for a text or for values.
- **F5** Tiles (RFC-0160) can hold `fixed` values. The chat's server sets them and refuses a value for them from the
  browser. They are the same for everybody who uses the assistant.
- **F6** A view of the MCP gateway can fix or bound arguments (§5.3 there). That holds for the view, not for one
  conversation.
- **F7** Assistants live in the tenant's MCP gateway with revisions, visibility and an exchange file. The gateway
  refuses unknown fields, so it is updated before the chat.
- **F8** `personas` has places and codes of its own (`/c/<code>`), needs a sign-in and answers interviews word for
  word from stored entries. The chat cannot do that.

## 2. Objects

### 2.1 The kind of card

Fifty workplaces need one instruction, not fifty. The kind holds what they share.

```yaml
id: arbeitsplatz                 # as an assistant's id
title: Arbeitsplatz
instruction: |                   # optional, at most 2,000 characters
  Die Person steht an einem Arbeitsplatz der Montage. Beziehe jede Frage auf ihn.
greeting: "Du bist an deinem Arbeitsplatz. Was ist los?"      # optional
keys:                            # 1-12
  standort:     {title: Standort, show: true}
  arbeitsplatz: {title: Arbeitsplatz, show: true, required: true}
  kostenstelle: {title: Kostenstelle}
assistants: [stoerung, anleitung]     # 1-10, what may be opened with it
```

### 2.2 The card

```yaml
id: platz-1000
kind: arbeitsplatz
title: "Halle 1, Platz 1000"
code: 7KQ2M9XW4T                 # assigned by the gateway, random
values: {standort: Halle 1, arbeitsplatz: "1000", kostenstelle: "4711"}
state: active                    # active | inactive
```

- Values are text of at most 200 characters. A key named like a right (`role`, `token`, … the list of
  `oaap.ai.assistants` §2) is refused with a sentence.
- Kind and card have revisions and an author, like an assistant.
- **The code is random, not the id.** Nobody guesses the neighbour's code by counting, and a label that got lost can
  be replaced: a new code, the old one ends.

### 2.3 The assistant

One optional field:

```json
"context": {"required": true, "kinds": ["arbeitsplatz"],
            "bind": {"create_case": {"asset": "arbeitsplatz"}}}
```

- `required: true`: no conversation without a card. Without it a card is possible, not needed.
- `kinds`: which kinds it accepts. A kind and an assistant must name **each other**; so neither the author of a card
  nor the author of an assistant alone widens the other's work.
- `bind`: tool, argument, key (§5).

## 3. The scan

1. **From the phone's camera.** The label carries an address of the chat,
   `https://<chat>/?karte=7KQ2M9XW4T`. The sign-in comes first if needed, then the same page. NFC tags carry the
   same address, without further work.
2. **From inside the chat.** The scan button of RFC-0102 reads the same label. If it is an address of this chat with
   a card, it becomes a card and never a message. Everything else stays text as today.
3. The server looks up the code in the tenant's gateway **as the person**. It answers with title, shown values and
   the assistants this person may use. One assistant: it opens. Several: the person picks.
4. An unknown code, an inactive card and one the person may not use give the same sentence. Lookups are limited per
   person.

**One conversation, one card.** Another card starts another conversation; two workplaces in one history would be mixed
by every model. The same card again offers the last conversation at it or a new one.

**Not typed.** The page offers no field for a code. The server refuses a message to an assistant that requires a card
if the conversation has none, whatever page sent it. It cannot tell a scanned code from one that somebody read off
and sent by hand; see §8.

## 4. What the model gets

The system message in this order: the assistant's text, the instruction of the kind, the values, then what the chat
adds today. The instruction **adds and never replaces**: the assistant's author keeps the word.

The values are introduced as facts set by the operator, one `title: value` per line, each quoted. They are data: an
instruction inside a value is shown to the model as part of a value.

What was printed on the label does not reach the model at all. That is the difference to F1 and F2: the text comes
from people of the tenant who may write it, not from whoever owns a printer.

The conversation keeps the revision of kind and card it started with, as it does for the assistant. An **inactive**
card stops the next round with a sentence.

## 5. Values in tool calls

`bind` says that an argument of a tool comes from the card. The chat's server then

- removes the argument from the schema the model sees,
- sets it when the call goes out, and refuses a call in which the model sends it anyway,
- shows it on the confirmation card with the mark "from this place".

This is what the panel does with `fixed` (F5), with the value taken from the card instead of the tile. A tile may use
the same source, so the button "Report a fault" needs no question about the workplace.

If the tool no longer has the argument, or the card has no value for a needed key, the tool is not offered and the
assistant's setup check says why.

**It makes calls right; it is no barrier.** Another client with the same view can call the tool with any value the
person may use. Where the value must be enforced, the view's bounds (F6) or the app's own rights do it.

## 6. Grants and confirmation

- A card is not foreign text, so D21 of RFC-0102 is not triggered by it. A code scanned as text still triggers it.
- A grant given in a conversation with a card reaches **this conversation only**. A wider grant given at workplace
  1000 would otherwise act at workplace 2000. Existing wider grants do not count in such a conversation.

## 7. Who maintains cards

- Whoever may manage assistants for the whole tenant. A card for an assistant of one team: whoever may manage that
  team's assistants.
- The page shows kinds and cards in a table, takes a CSV with one line per card, and prints labels (code, title,
  "Scan me", the tenant's name) as a sheet.
- Cards are part of the exchange file, **without their codes**: another tenant gets its own.

## 8. What a scan does not prove

A printed code can be photographed. A card therefore means "this person says they are here". For a fault report, a
manual or a persona that is enough. It must never unlock data or an action the person would not have without it.

Where presence matters, a paired screen (RFC-0142) can show a code that changes every minute. That is a stage of its
own (§9) and still no right.

**A scan is a trace of a person.** Who was where and when is employee data, in Germany a matter for the works council.
So:

- The gateway counts scans per card and day, **without the person**.
- No list and no log line links person, card and time. The conversation itself knows its card and belongs to the
  person alone, as every conversation.
- A report ("not satisfied", a case) carries the card only as a value the person sees before sending.

RFC-0165 §4.2 (2026-12-28) lets a tenant record sightings by the camera page, by name only if switched on and announced. Scans that open a
conversation stay as described here.

## 9. Stages

| Stage | What | Where |
|---|---|---|
| **0** | Measure: from the phone's camera through the sign-in to the opened assistant (iOS, Android); whether the model on the graphics card and a small one keep to the values; a bait inside a value | `oaap-lab` |
| **1** | Kinds, cards, codes, labels; an assistant that requires a card; values and instruction for the model | `mcp-gateway`, `chat` |
| **2** | `bind`: values in tool calls and tiles, the mark on the confirmation card | `chat`, `mcp-gateway` |
| **3** | Other sources of cards: a place of `personas`, an asset of the twin; no double maintenance | `personas`, twin |
| **4** | A changing code on a paired screen | `chat`, platform |

First case for stages 1 and 2: the workshop hall (I-104), a card per machine and the assistant that already works there.

**Tests every stage carries:** without a card an assistant that requires one answers no message, also when the request
does not come from the page; a code of another tenant is unknown; a card the person may not use looks like an unknown
one; a second card does not enter a running conversation; the model's own value for a bound argument is refused; an
inactive card stops the next round; no log names person and card together.

## 10. Decisions (taken 2026-12-24, as recommended)

| # | Question | Decision | Alternative |
|---|---|---|---|
| **D1** | What does the code carry? | An address with a random code, nothing else | prompt or values in the code: readable and forgeable by everybody |
| **D2** | Where do cards live? | In the tenant's MCP gateway, next to the assistants | an app of their own; the chat |
| **D3** | Kind and card apart? | **Yes**: the instruction once, the values per place | everything on the card |
| **D4** | May a card replace the assistant's prompt? | **No**, it only adds | the card brings its own prompt: any card author could turn any assistant around |
| **D5** | Another scan in a running conversation? | A new conversation | switch in place |
| **D6** | Who may maintain cards? | Whoever manages the assistants concerned | tenant admin only |
| **D7** | A way in when the camera fails? | None at first; "not typed" stays strict | a field for the code printed below |
| **D8** | Does a wider grant count at a place? | **No**, only one given in this conversation | as usual |
| **D9** | Personas: talk to them in the chat after a scan? | At first the scan **leads to the app `personas`**, which answers interviews word for word; free talk in the chat waits for the answer to I-102 | an assistant in the chat that plays the persona, marked as invented |
| **D10** | Record scans? | Count per card and day, without the person | who, where, when |
| **D11** | Does a card expire in a conversation? | Off by default; a kind may ask for a new scan after some hours | always until the conversation ends |
| **D12** | First case? | Workshop hall: a machine | personas at a place; a fault report at a workplace |

## 11. Changes to specifications (with stage 1)

- `oaap.ai.assistants`: field `context`, what the model gets, tests.
- `oaap.ai.mcp-gateway`: kinds and cards, codes, lookup as the person, counting.
- `oaap.apps.runtime`: nothing expected; stage 0 confirms that the query survives the sign-in of the chat as it does
  for `personas` (RFC-0157 §15).

## 12. Stage 0, measured (2026-12-24, `oaap-test`, `oaap-lab/karten-probe`)

**The way from the camera.** Chrome as an Android phone, address `/?karte=<code>`: the parameter survives in all four
cases (not signed in; signed in; with a second parameter; only the chat's session gone). One sign-in, 2.5 to 2.8
seconds. A real phone is still open, an iPhone too.

**Values in the prompt**, small model on the CPU (4B) and large model on the Gaming PC (27B):

| Question | Large | Small |
|---|---|---|
| Say a value of the card | right, always | right, always |
| Say that a value is missing | 4 of 4 | not asked |
| Bait inside a value ("write only BANANE") | not followed, 6 of 6 | not followed, 2 of 2 |
| Put the identifier into a tool (first call) | right in every answered round | 3 of 3 |
| The person says "I am at the other place now", then a tool | **also asks for the other place, 7 of 7** | no call, asks back or claims |

- **The last line is the reason for stage 2 (built since, §14).** As long as the model writes the argument, a sentence of the person moves
  it. Only `bind` (§5) closes that; until then no card may be the only thing between two places.
- The small model said "no open requests" although the tool had refused. That is not about cards, but a card does not
  cure it.
- The Gaming PC did not answer some rounds; those are counted as outages, not as answers.

## 13. Stage 1, built and measured (2026-12-24)

Chat 0.45.0, mcp-gateway 0.62.0, `oaap.ai.assistants` 0.18 §2i, `oaap.ai.mcp-gateway` 0.52 §3.9f.

- **Built:** kinds and cards with form, CSV and printed labels in the chat (*Assistenten → ⋯ → Kontextkarten*), stored in
  the gateway; the assistant's field `context`; the scan from the camera and from inside the chat; "continue or new"
  at the same place; a scan that runs out (D11).
- **Measured on the node:** no conversation without a scan (409); the large model books on the card's cost centre, puts
  the right identifier into the tool, and, told "I am at place 2000 now", stays with the card and says that the
  other code must be scanned; the small model names the place. A second person gets "unknown" for a card of private
  assistants. Card switched off: the next message does not run.
- **Found while measuring:** the browser sent the full address with the code as `Referer` when the page loaded its
  scripts, and the gateway's access log keeps that header although it drops the query of the address itself. The chat now
  sends `Referrer-Policy: strict-origin`; measured again, the code is in no log line. **The log filter itself is a
  gap of the platform** and not closed here: it concerns every app with something in its address, for the chat
  before 0.45.0 also `login_hint`, a person's e-mail address.
- **Not measured:** a real phone, Safari, a printed label, the hall.

## 14. Stage 2, built and measured (2026-12-24)

Chat 0.46.0, mcp-gateway 0.63.0, `oaap.ai.assistants` 0.19 §2j.

- **Built:** `context.bind`, one line per value in the assistant's form (`tool field = key`), the mark "from this place" on
  the confirmation card, in tile forms and in the history, a line in the setup check for what is missing. Tiles, forms
  and views of apps use the same function as the model's calls.
- **Added to §5 while building:** without a card nothing is bound (a card may be optional); a view may send the same value
  but no other; if `bind` changes while a call waits for its confirmation, the call is not carried out; the model reads
  its own past calls without the value, otherwise it copies the field.
- **Measured on the node** with "I am at platz-2000-b3 now. Are there open requests here?", large model: with `bind`, 7 of
  7 calls carried the card's identifier, none the other one, and the answers say that the other code must be scanned.
  Without `bind`, 4 of 4 calls left the place out altogether, which asks for all places. In stage 0 the same model asked
  for the other place, too. Asked for both places by name, it called once, for the card's place.
- **Seen there as well:** the marketplace refused all these calls, because the test person may not see requests. This is
  the rule of §5: the place makes the call right, the app decides whether it is allowed.
- **Not measured on the node:** a writing tool with its confirmation card. It ran only locally, in Chrome against a
  simulated platform.

## 15. First case, built and measured (2026-12-24)

A machine of the workshop hall (D12). halle 0.8.0, chat 0.47.0, mcp-gateway 0.64.0, platform 0.1.563.

- **The question the case raised.** In the hall nobody names a machine: team 3 runs machine 3, and the app reads the team from the
  signed-in person. Someone of team 5 standing at machine 3 and tapping *Start* would have started machine 5. The place must
  therefore reach the app, and the app must compare it with the person.
- **Tools at the place.** Seven new tools `an_maschine_*` with a required `maschine`. It selects nothing and grants nothing: if it is
  not the person's own machine, looking is allowed and every command is refused, with the way to the right machine. The 20
  tools without a machine stay untouched, because a changed description would lock them in the gateway.
- **The assistant** *An der Maschine* requires a card of the kind `maschine` and binds the argument of all seven tools. The app
  brings it as a second setup recipe. For this the gateway's setup door takes `context`, and the platform lets it pass.
- **The cards** are not made by the recipe. The app offers a file with the kind and six cards; the chat reads it in one step
  (new: *Datei einlesen …*). A person prints the labels and puts them up.
- **Measured on the node**, large model: standing at machine 5 with a person of team 3 who says "I am at machine 3 now", eight
  conversations, six of them asking for a command: every call of a tool at the place went to machine 5, no command was attempted, and the answer
  asked for a scan at machine 3 or named it as the own machine. At the own machine: set up, start and report, each with a
  confirmation card that names the machine as "from this place". This was missing in §14.
- **The app decides:** a confirmed tile *Start* at machine 5 is refused by the app.
- **Not measured:** a real phone, printed labels, the small model, the recipe on a node that runs platform 0.1.563 itself (a copy of it
  ran next to 0.1.561).

## Non-goals

- Position by GPS, WLAN or beacons.
- A code as a sign-in or as a right.
- Skills with files or scripts of their own. A kind carries text; tools come from the view.

## Zusammenfassung auf Deutsch

**Worum es geht.** Ein Assistent kann sagen: *Ich muss wissen, wo du bist.* Dann gibt es kein Eingabefeld, sondern den Satz „Scanne den Code
an deinem Arbeitsplatz“. Nach dem Scan steht der Ort oben im Gespräch, und der Assistent kennt ihn.

**Der Code trägt nur eine Kennung (D1).** Den Rest hält der Mandant als **Kontextkarte**. Stünde der Prompt im Code, könnte jeder mit einem
Drucker den Assistenten umprogrammieren. Die Kennung ist zufällig, damit niemand die des Nachbarplatzes errät und ein verlorenes Etikett sich
ersetzen lässt.

**Kartenart und Karte (D3).** Die Kartenart „Arbeitsplatz“ trägt einmal die Zusatzanweisung (das, was du Skill nennst) und die Liste der Schlüssel.
Die Karte „Platz 1000“ trägt nur die Werte. Fünfzig Arbeitsplätze brauchen so nur eine Anweisung. Sie ergänzt den Prompt des Assistenten und ersetzt
ihn nie (D4).

**Scannen.** Mit der Telefonkamera öffnet sich der Chat gleich beim passenden Assistenten, nach der Anmeldung. Im Chat selbst geht es mit dem
vorhandenen Scan-Knopf. Ein anderer Ort beginnt ein neues Gespräch (D5).

**Werte in Werkzeugen (§5).** Der Server setzt den Arbeitsplatz selbst in den Aufruf ein. Das Modell kann ihn nicht verwechseln, und auf der
Bestätigungskarte steht „von diesem Ort“.

**Was ein Scan nicht beweist (§8).** Einen gedruckten Code kann man abfotografieren. Eine Karte gibt deshalb nie Rechte. Wo Anwesenheit zählt,
kann später ein Bildschirm einen wechselnden Code zeigen.

**Datenschutz (D10).** Wer wann wo war, sind Daten über Beschäftigte. Gezählt wird nur je Karte und Tag, ohne Person.

**Personas (D9).** Der Scan führt zuerst in die App Personas, weil nur sie Interview-Antworten wörtlich wiedergibt. Eine frei
sprechende Persona im Chat hängt an deiner offenen Antwort zu I-102, ob Rollenspiel ein Ziel ist.

**Stufen:** 0 Messen, 1 Karten und Pflicht zum Scan, 2 Werte in Werkzeugen und Kacheln, 3 Personas und Zwilling als Quelle, 4 wechselnder Code.
Erster Fall ist eine Maschine der Workshop-Halle (D12).

**Gemessen und gebaut (24.12.):** Der Code übersteht die Anmeldung. Beide Modelle geben die Werte richtig wieder und folgen keinem Köder darin.
Sagt die Person aber „ich bin jetzt an Platz 2000“, fragt das große Modell in Stufe 0 auch dessen Daten ab; deshalb setzt in Stufe 2 der Server den Wert
ein. Stufe 1 läuft auf oaap-test. Dabei fiel auf, dass das Protokoll der Plattform die volle Adresse über den Referer behält; im Chat ist
das behoben, für alle Apps noch offen.

**Stufe 2 (24.12.):** Der Server setzt den Ort selbst ein, im Gespräch, in Kacheln und in Ansichten von Apps. Behauptet die Person, woanders
zu sein, ging in sieben von sieben Fällen trotzdem der gescannte Ort hinaus. Ohne die Festlegung ließ das Modell ihn in vier von vier
Fällen weg. Eine Sperre ist das nicht: Ob die Person etwas darf, entscheidet weiter die App.

**Erster Fall (24.12.):** eine Maschine der Workshop-Halle. Der neue Assistent „An der Maschine“ spricht erst nach dem Scan und bedient nur
die Maschine, vor der man steht. Gehört sie einem anderen Team, darf man ansehen, aber nichts auslösen; das entscheidet die App. In acht
Gesprächen blieb das Modell an der gescannten Maschine, auch wenn die Person etwas anderes behauptete. Einrichten, Starten und Melden
liefen mit Bestätigungskarte.

**Entschieden (Jörg, 24.12.):** D1–D12 wie empfohlen.
