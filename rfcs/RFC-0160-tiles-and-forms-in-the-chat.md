# RFC-0160: Tiles and Forms in the Chat — an MCP Tool as a Button, a Form or a Sentence

- **Status:** **Accepted (2026-12-24), stages 1 and 2 built, on `oaap-test` (§9a); of stage 3 the choices from a tool built and on `oaap-test` (2026-12-28, chat 0.51.0, mcp-gateway 0.66.0), „Als Formular öffnen“ open** — Jörg took D1–D10 as recommended (§11: „Ja, D1 bis D10 wie empfohlen“).
- **Date:** 2026-12-24
- **Authors:**
  - Jörg: the idea (I-98, 2026-12-17). In a training course, people steered a simulated production dashboard by
    talking to an AI. New: start one step earlier. A tool describes its parameters, so it can be used without an AI,
    as a button or a form. The first case is stage 4 of the workshop hall (I-104).
  - Claude: facts, measurement, design.
- **Depends on:** RFC-0074 and RFC-0097 (assistants and where they live), RFC-0154 (confirmation card), the chat
  grants (`chat` 0.30.0), `oaap.ai.mcp-gateway` (views, effects, argument check).
- **Relates to:** RFC-0075 (MCP Apps), RFC-0117 and RFC-0119 (assistant templates), I-97 (apps as tiles), I-92.

## Summary

An assistant gets a **panel**: tiles beside the conversation. A tile stands for one tool of the assistant's view.
With all values fixed it is a **button**; with open values it is a **form** built from the tool's input schema. Pressing
it calls the tool through the same gateway, as the same person, with the same confirmation as a call by the AI. No
model takes part.

A tile gives no rights and opens no second way in. The view stays the limit.

This is stage 2 of I-98. The launchpad, free boards and live displays are not part of it (§10).

## 1. Facts (read and measured 2026-12-24)

Read in `chat` 0.38.0 and `mcp-gateway` 0.58.3:

- The chat already calls tools without a model in two places: `view_call()` for a click in an MCP App view, and
  `read_call()` for „Hilfe & Wiki“. A write from a view returns 409 with the card of RFC-0154 and runs after the click.
- An assistant lives in the MCP gateway, with revisions. Its fields are checked by `lib/assistants`, copied into both
  apps. An unknown field is refused, so the gateway must be updated before the chat.
- The gateway checks the arguments of every call against the **approved** schema (`argcheck.py`). A form cannot send
  anything the AI could not send.
- The gateway records where a consent came from (`X-OAAP-Consent`: `click`, `grant:<scope>`); it drops other words.
- `for_model()` leaves out calls made by the chat itself (`by: chat`).

Measured on `oaap-test`, tenant `vuebung`: all tool schemas stored in its gateway, 84 different ones.

| Input of the tool | Tools | Tile |
|---|---|---|
| no fields | 18 | button |
| only text, number, yes/no, choice | 60 | form |
| an **optional** field is a list or an object | 3 | form without that field |
| a **required** field is a list or an object | 3 | none, unless the author fixes that field |

So 81 of 84 tools work without any preparation. The sample is one tenant with mostly our own apps; foreign servers may
have deeper schemas.

## 2. The panel

An optional field `panel` of the assistant (D1):

```json
"panel": {
  "groups": [
    { "title": "Unsere Maschine",
      "tiles": [
        { "id": "ruesten", "tool": "maschine_ruesten", "label": "Maschine rüsten", "icon": "tool", "color": "amber",
          "say": "Rüste unsere Maschine für Auftrag {auftrag}." },
        { "id": "starten", "tool": "maschine_starten", "label": "Starten", "icon": "play", "color": "green" },
        { "id": "sperren", "tool": "boden_faerben", "label": "Fläche sperren",
          "fixed": { "farbe": "rot", "muster": "blinken" }, "preset": { "kanten": "außen" } } ] } ],
  "all_tools": true
}
```

- `tool`: a tool name of the assistant's view, as the gateway lists it.
- `fixed`: values the person cannot change. The card and the form show them.
- `preset`: values filled in, which the person can change.
- `say`: the same action as a sentence (§6).
- **Button or form is not a setting.** If every field that can be asked is in `fixed`, or there is none, it is a
  button. Otherwise it is a form.
- `all_tools`: a last group „Alle Werkzeuge“ with one tile for every other tool, made by the chat. An assistant
  without any authored tile can use this alone (D2).
- Icons and colours come from the lists of the personal launchpad (`chat` 0.26.0). A colour never carries meaning
  alone; the label is always there.
- Limits: 12 groups, 60 authored tiles, label 40 characters, `say` 200 characters. (Until 2026-12-29: 6 and 24, chosen to keep the
  panel readable. Jörg asked for more; groups can now be folded, and `closed: true` lets one start folded, `oaap.ai.assistants` 0.22.)

The panel is part of the assistant's revision, its exchange file and its templates. Whoever may manage the assistant
may edit it.

**At opening, the chat compares the panel with the view.** A tile whose tool is missing, whose `fixed` names an unknown
field, or whose required field cannot be asked is shown disabled, with the reason. The editor shows the same reasons.

## 3. The form

Fields come from the approved input schema, in its order. The supported types are those the MCP specification allows
for a server's own questions to a person (elicitation, form mode), without its multiple choice:

| Schema | Field |
|---|---|
| `string` | text; over 200 characters allowed: several lines |
| `string` with `enum` | choice |
| `integer`, `number` | number with the schema's limits |
| `boolean` | yes / no / (if optional) not given |

- The label is the field's `title`, otherwise its name; `description` is the help text below.
- Empty optional fields are **not sent**. „Not given“ and „empty“ are different things to a tool.
- An optional list or object is left out and named: „Nur im Gespräch möglich: …“.
- The browser checks required fields and limits for convenience. The gateway decides.

## 4. Consent

The rule of RFC-0074 D6 stays: nothing that is not reading runs without the person's consent. What changes is only
where the click happens (D3).

| | reads | changes something |
|---|---|---|
| **form** | runs on „Ausführen“ | **the form is the card**: it shows the tool's own title, the source, all values and „Ausführen“ |
| **button** | runs at once | opens the card of RFC-0154; with a grant it runs at once |

- A button does not count as consent by itself. Its label was written by the author of the panel and may say something
  else than the tool does. The card says what the tool says. After „für dieses Gespräch erlauben“ the button works
  with one press.
- Grants are the existing ones, per tool. A grant given on the card of the AI also covers the tile, and the other way
  round. The card's text says so.
- A tool marked destructive keeps its limits: the red line, and a grant for this conversation at most. An author cannot
  switch that off.
- **What was shown is what runs.** The chat builds the arguments on the server from the stored panel and the values of
  the open fields. The browser returns a digest of the arguments the card showed. If the panel changed in between, the
  card appears again.
- The gateway learns one new word: `X-OAAP-Consent: form` („Person: Formular“). A gateway that does not know it still
  runs the call and only omits the word.

## 5. In the conversation

A press belongs to a conversation, because light, workspace, grants and history hang there.

- It is stored as a call with `by: person`, and shown as „Du: Maschine rüsten · Auftrag 1000“ with its result.
- **No model turn follows.** A press costs no AI points and works when no model is reachable.
- **The model learns of it with the next message** (D4): as a normal pair of tool call and tool result, introduced by a
  line of the chat saying that the person did this. The result stays in the role „tool“, so a text from an app never
  speaks as the person. Without this the AI would plan with an old state.
- While a round is running or a call waits for consent, tiles are disabled. The existing lock of the conversation
  decides.
- Presses do not count towards the pause after six model turns.

**The result is readable** (D5). Today a tool result is JSON for the model. For a tile the chat shows a flat object as
„Feld: Wert“ and a list of flat objects as a table, at most 50 rows with the number of the rest. Everything else is
shown as text. The original is under „Details“. It is always plain text, never HTML, Markdown or a link. If the
assistant shows MCP App views and the tool has one, the view appears as usual.

## 6. The ladder: button, form, sentence

For training, the way from the button to the sentence is the point (I-98).

- **From the tile to the sentence.** After a press, the chat shows „Als Satz: Rüste unsere Maschine für Auftrag 1000.“
  from `say`, filled with the values of this call. A click puts the text into the input field; it does not send it.
- **From the AI to the tile.** At a call the AI made, „Als Formular öffnen“ opens the same form with the values of that
  call. People see which tool with which values their sentence became, and can change one value and run it themselves.

## 7. Choices from a tool

An order number should be picked, not typed. A tile may name a reading tool of the same view as the source of a field's
choices:

```json
"choices": { "auftrag": { "tool": "auftraege_lesen", "args": { "status": "offen" },
                          "value": "auftrag", "label": "{auftrag} · {material}" } }
```

The chat calls it when the form opens, as the person, with at most 100 entries. If it fails, the field stays a plain
text or number field and says why. A tool that is not reading is refused in the editor and again at the call.

## 8. Security

- **No side entrance:** same view, same person, same light, same argument check, same record in the gateway. A tile for
  a tool outside the view does not work.
- The server takes only values of open fields. A value sent for a fixed or unknown field is an error, not ignored.
- Labels, `say` and tool texts are cleaned of control and direction characters, as in RFC-0154.
- A result can contain text written by other people. It is shown as text, and reaches the model as a tool result like
  today. A tile adds no new way for it, but also no protection: a source that carries foreign text must handle that
  itself, as the hall does with speech bubbles.
- The panel may be read by everyone who may use the assistant. It must not contain secrets; the editor says so at
  `fixed`.

## 9. Stages

| Stage | What | Done when |
|---|---|---|
| 1 | Forms and buttons from „Alle Werkzeuge“; consent, history, readable result. Panel field in the spec, in both copies of `lib/assistants` and in the gateway | the 84 schemas give the tiles of §1; hall tools run without a model; a press without consent is refused |
| 2 | Authored tiles with an editor in the assistant; „Als Satz“ | two people in two teams finish an order in the hall by tiles only, then the same by one sentence |
| 3 | Choices from a tool; „Als Formular öffnen“ at calls of the AI | an order is picked from the list; an AI call can be repeated with one changed value |

The workshop needs stages 1 and 2.

**To be measured in stage 1:** whether every model in use accepts the pair of §5 directly followed by a person's
message. Some providers are strict about the order of roles. If one refuses it, the chat hands the presses to that model
as one summary marked as data.

**For the hall:** its tool fields have descriptions but no `title`, so a form would show `ab_kg`. The hall app adds
titles. That changes the approved texts, and the view `halle` has to confirm them once.

### 9a. Built and measured (stages 1 and 2, 2026-12-24)

`chat` 0.39.0 and `mcp-gateway` 0.59.0, on `oaap-test` only. Tests: chat 371, gateway 609, the page in Edge 25 checks.

- **All 84 schemas** give the tiles of §1: 18 buttons, 59 forms, 3 forms with a field left out, 4 disabled. The fourth is
  a tool meant only for the view of an app; §1 had counted it as a form. So 80 of 84 work.
- **The hall:** two people in two teams each finished an order by tiles only, in 37 and 49 seconds, with 14 and 18 presses,
  one card and no model turn. Then each finished a second order by one sentence in the same conversation; the AI named
  the order the person had done before. Run twice, four of four.
- **The pair of §5** is accepted by both model names the tenant has (`halle`, `standard`), and both answered from the result of
  the press. Other providers are not measured; the fallback as one summary is therefore not built. A line in the role
  „user“, marked as a note of the chat, stands before each pair, so the roles stay in the usual order.
- **Records:** the gateway shows „Person: Formular“, „Person: Klick“ and „Person: Freigabe (Gespräch)“.

**Different from the text above:**
- An object with simple values and lists of flat objects gives fields **and** tables (§5), because most of our tools
  answer like that.
- The digest covers the tile as it was shown (tool, texts, effect, fixed values), not the arguments. For a button both are
  the same; for a form the values come with the submission itself.
- Only the last twelve results of presses reach the model in full; older ones are left out, their calls stay.
- A deleting tool in a form shows the red line; there is no grant in a form, since it is submitted each time.

**Open:** Jörg's acceptance in the hall.

**Corrected with chat 0.39.1 (2026-12-24, CS 1322):** the form shows fixed values in full. It cut them after 80 characters and sent them whole, so
the consent of §4 could cover something nobody saw, for example a fourth recipient. Control and direction characters appear as their code.

## 10. Not in this RFC

- The launchpad with app and link tiles, free boards with a background, live displays and use without a conversation
  (I-98 stages 1, 3 and 4). `tool`, `fixed`, `preset` and `say` are named so that a later tile format can take them over.
- A role that may press tiles but not talk to the AI (a tablet at a machine).
- Tiles that run several tools in a row. For chains there is the AI, and processes (RFC-0152).
- Personal tiles („Als Kachel merken“).

## 11. Decisions (taken 2026-12-24, as recommended)

- **D1 — Where the panel lives.** Recommended: **in the assistant**, with its revisions, rights and templates.
  Alternative: an app of its own for surfaces (I-98); more freedom, but a new store, new rights and a longer way to the
  workshop.
- **D2 — „Alle Werkzeuge“ without authoring.** Recommended: **yes**, switchable per assistant; off for existing and new
  assistants. For a course on MCP it is the first thing to show.
- **D3 — The form counts as consent, a button does not.** Recommended: **yes**. Alternative: a button runs at once; one
  click less, but then the label of the author is all a person sees before something changes.
- **D4 — The AI learns what the person pressed.** Recommended: **yes**. Alternative: hide it, as with filing; then the AI
  works with an old state.
- **D5 — Results as fields or a table, JSON under „Details“.** Recommended: **yes**.
- **D6 — Lists and objects in forms.** Recommended: **not supported**, named in the form. Alternative: a JSON field,
  which few people can fill in.
- **D7 — Who edits the panel.** Recommended: **whoever may manage the assistant**; no new right.
- **D8 — Where the panel appears.** Recommended: **beside the conversation**, on a phone as a sheet from below; shown
  first in an empty conversation.
- **D9 — Choices from a tool in stage 3.** Recommended: **yes**, after the workshop needs are met. Alternative: already in
  stage 2; more comfortable in the hall, but the workshop start moves.
- **D10 — Build stage 1 and stage 2 in one go, measured on `oaap-test`, with one acceptance by Jörg in the hall.**
  Recommended: **yes**. No rollout to other nodes without his word.

## Deutsche Zusammenfassung

**Worum es geht.** Ein MCP-Werkzeug beschreibt seine Felder selbst. Darum kann der Chat es auch ohne KI anbieten, als
Knopf oder als Formular. Ein Assistent bekommt dafür ein **Bedienfeld** mit Kacheln neben dem Gespräch. Das ist Stufe 2
der Idee I-98 und Stufe 4 der Workshop-Halle.

**Gemessen:** Im Gateway des Übungsmandanten liegen 84 verschiedene Werkzeuge. 81 davon gehen ohne Vorbereitung als Knopf
oder Formular. Drei brauchen eine Liste oder ein Objekt als Pflichtfeld und gehen nur, wenn der Ersteller diesen Wert
fest vorgibt.

**So funktioniert es:**
- **Kachel:** Sie nennt ein Werkzeug, eine Beschriftung und feste oder vorbelegte Werte. Ist nichts mehr auszufüllen, ist
  sie ein Knopf, sonst ein Formular.
- **Rechte:** Eine Kachel gibt keine. Der Aufruf geht durch dasselbe Gateway, als dieselbe Person, mit derselben Prüfung.
- **Zustimmung:** Beim Formular ist „Ausführen“ die Zustimmung, denn dort stehen alle Werte. Ein Knopf, der etwas ändert,
  zeigt zuerst die bekannte Bestätigungskarte. Nach „für dieses Gespräch erlauben“ genügt ein Druck.
- **Gespräch:** Der Druck steht im Verlauf („Du: Maschine rüsten“). Es folgt kein Modellzug, er kostet also keine
  KI-Punkte. Mit der nächsten Nachricht erfährt die KI davon.
- **Ergebnis:** lesbar als Felder oder Tabelle, das JSON zugeklappt unter „Details“.
- **Lernleiter:** Nach dem Druck zeigt der Chat dieselbe Aktion als Satz. Umgekehrt lässt sich ein Aufruf der KI als
  ausgefülltes Formular öffnen.

**Stufen:**
1. Knöpfe und Formulare automatisch aus allen Werkzeugen;
2. eigene Kacheln mit Editor, dazu „Als Satz“;
3. Auswahllisten aus einem Werkzeug (etwa offene Aufträge) und „Als Formular öffnen“.

Der Workshop braucht 1 und 2.

**Stand:** Stufen 1 und 2 sind gebaut (Chat 0.39.0, MCP-Gateway 0.59.0) und auf `oaap-test` gemessen. Zwei Personen in zwei
Teams erledigten je einen Auftrag nur mit Kacheln und danach je einen mit einem Satz. Von den 84 Werkzeugen gehen 80; eines
ist nur für eine App-Ansicht gedacht. Offen ist Jörgs Abnahme.

**Nicht enthalten:** Launchpad mit Apps und Links, freie Bretter, Live-Anzeigen, Bedienen ohne Gespräch, eigene Kacheln je
Person.

**Entschieden (24.12., D1–D10 wie empfohlen):**
- **D1:** Das Bedienfeld liegt am Assistenten, nicht in einer eigenen App.
- **D2:** „Alle Werkzeuge“ gibt es ohne Pflegeaufwand, je Assistent einschaltbar, anfangs aus.
- **D3:** Das Formular gilt als Zustimmung, der Knopf allein nicht.
- **D4:** Die KI erfährt, was die Person gedrückt hat.
- **D5:** Ergebnisse als Felder oder Tabelle.
- **D6:** Listen und Objekte gehen im Formular nicht; das Formular sagt es.
- **D7:** Wer den Assistenten pflegt, pflegt auch die Kacheln.
- **D8:** Das Bedienfeld steht neben dem Gespräch, am Telefon klappt es von unten auf.
- **D9:** Auswahllisten kommen erst in Stufe 3.
- **D10:** Stufen 1 und 2 in einem Zug bauen, auf `oaap-test` messen, eine Abnahme durch Jörg in der Halle.
