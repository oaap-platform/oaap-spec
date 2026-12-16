# RFC-0154: A Confirmation Card and Quick Replies in the Chat

- **Status:** **Accepted (2026-12-16)**. Jörg took the recommendations D1–D8 (§9). Stage 1 built:
  `chat` 0.33.0 (§8.1). Stage 2 built: `chat` 0.34.0, `mcp-gateway` 0.56.0, `vorgaenge` 0.34.0 (§8.2).
- **Date:** 2026-12-15
- **Authors:**
  - Jörg: the findings V27 and V33 of the test round of 2026-12-15
    (`program/vorpruefung-2026-12-15.md`). V27: the confirmation is too technical (JSON);
    wanted is a card in the conversation with one sentence on what happens, the buttons
    „Ausführen“ and „Abbrechen“, the JSON only folded. V33: quick replies under the answer:
    (1) recognised identifiers such as case numbers become clickable, (2) at most three next
    steps suggested by the model as buttons; switchable at the assistant (the default) and in
    the conversation; a click only sends text, writing goes through the card of V27;
    Shift+click puts the text into the input field. „Als RFC zusammen mit V27.“ A tester
    asked for the same.
  - Claude: inventory, design.
- **Depends on:** RFC-0075 (MCP Apps in the chat, D4: the chat asks for consent, never the
  view), RFC-0068 (egress), the chat app `chat` 0.32.1, `mcp-gateway` 0.55.1 (lights, views).
- **Relates to:** RFC-0152 (cases with processes; case keys), RFC-0150 (OData as MCP tools),
  `oaap-design` §6.1 (row action menu), §4 item 6 (help at headings).

## Summary

The chat asks for consent in two places, and both show the call as JSON: the card under the
conversation when the assistant wants to write, and a browser `confirm()` popup when an MCP
App view wants to write. Both become **one card** in the conversation: a sentence built by
the chat from what it knows for certain (the tool's title, the source, the readable
arguments), the buttons „Ausführen“ and „Abbrechen“, the existing „wie oft erlauben“ choice,
and the JSON folded under „Details“. Under an answer the chat can show **quick replies**:
identifiers that a source declares (for example `V-1234` of `vorgaenge`) become chips, and
the model may suggest up to three next steps. A chip only sends text as the person; nothing
writes without the card.

## 1. Facts (read 2026-12-15, chat 0.32.1)

- `app.py` `turn()`: a call with an effect other than `read`, without a grant and without a
  decision, sets `conv["confirm"] = {call, name, effect, arguments, destructive, scopes}`.
- `page.html`: the card (`div.confirm`) says „Der Assistent möchte etwas ändern — als du:“,
  then `<pre>name {JSON}</pre>`, the scope select (0.30.0), the buttons „Ausführen“ and
  „Ablehnen“.
- `page.html` `viewCall()`: a view's write call opens `window.confirm()` with the JSON — the
  popup of V27. It blocks the page and cannot show a scope choice.
- Tools carry `title`, `description` and `annotations` (MCP 2025-11-25); the gateway passes
  them on. There is no field for a sentence that describes one call.
- The model's text is untrusted for consent: what it says it will do need not be what the
  call does.

## 2. The card (V27)

1. **One card, two callers.** The view's popup goes; a view's write call sets the same
   pending confirmation as the assistant's and the card shows it, marked „aus der Ansicht
   <name>“. The view waits for the decision (RFC-0075 D4 unchanged: the chat asks).
2. **The sentence is the chat's, not the model's.** Built from facts: „<Werkzeugtitel> in
   <Quelle> — als du.“ followed by up to five arguments as „Feld: Wert“ lines, the field
   names from the tool's input schema (`title` where given, else the key), long values cut
   with „…“. Destructive tools (`destructiveHint`) get a red line „Lässt sich nicht
   rückgängig machen.“ when the tool says so.
3. **Optional sentence from the source (D2).** A tool may declare
   `annotations["oaap/confirm"]`, a template such as „Vorgang {key} schließen“; the chat
   fills it from the arguments only (no model text) and shows it in place of the title line.
4. **Buttons:** „Ausführen“ (primary) and „Abbrechen“; the scope select stays as it is.
   „Details“ (`<details>`) holds the JSON, unchanged, for those who want it.
5. **What the model says** about its intention stays in its message above the card, never in
   the card.

## 3. Quick replies (V33)

### 3.1 Recognised identifiers

- A source declares patterns in its server metadata (D4): `oaap/identifiers: [{pattern,
  label, prompt}]`, e.g. `{"pattern": "V-\\d{4,}", "label": "Vorgang", "prompt": "Zeig mir
  Vorgang {0}"}`. The gateway passes them in the view's catalogue; the chat compiles them
  with a length limit and a time limit.
- In the assistant's answer, matches become chips under the message (not inside the text, so
  Markdown and Mermaid stay untouched): „Vorgang V-1234“. At most five per answer, each once.
- A click sends the prompt as the person's next message. Shift+click puts it into the input
  field instead.

### 3.2 Suggested next steps

- The model may end its answer with a block the chat recognises (D5), at most three short
  lines, e.g.

  ````
  ```vorschlaege
  Offene Vorgänge im Bereich zeigen
  Vorgang V-1234 übernehmen
  ```
  ````

  The chat removes the block from the shown text and draws up to three buttons, each at most
  80 characters, plain text only (no links, no Markdown).
- The system prompt of the assistant gets one paragraph describing the block only when the
  switch is on.
- A click sends the text as the person. If the step would write, the model calls the tool and
  the card of §2 asks — a button never writes itself.

### 3.3 Switches

- At the assistant: „Schnellwahl unter Antworten“ (on by default, D6), two parts:
  identifiers and suggestions.
- In the conversation: a switch in the conversation menu (⋯) overrides the assistant for this
  conversation.
- Old answers keep their chips; switching off hides them.

## 4. Who may do what

Nothing new. A chip is text the person could have typed; consent stays per call and per
person; grants (0.30.0) apply as before.

## 5. Security and privacy (proposed)

- The card's sentence never contains model text (§2.2–2.3); template placeholders take
  argument values only, escaped.
- Identifier patterns come from sources the tenant approved in the gateway; a pattern that
  does not compile or exceeds 200 characters is dropped and noted in the gateway's view page.
- Suggested steps are text; they are not links, cannot carry hidden characters (control and
  bidi characters removed) and are cut at 80 characters.
- Nothing of this leaves the chat; egress (RFC-0068) is unchanged.

## 6. Watching

The chat's audit records a decision as today; quick replies are not recorded (they are the
person's next message).

## 7. Compatibility

- Views written for RFC-0075 keep working: they still send `tools/call` and get the result or
  „Von dir abgelehnt.“
- Sources without `oaap/confirm` or `oaap/identifiers` get the generic sentence and no chips.

## 8. Stages (proposed)

| Stage | What | Measured by |
|---|---|---|
| 1 | The card: sentence from title and schema, „Details“, „Abbrechen“; the view's popup replaced by the card | V27 retest in vuebung: case change from the chat and from a view |
| 2 | `oaap/confirm` templates; `vorgaenge` declares them for its writing tools | the card reads „Vorgang V-… schließen“ |
| 3 | Identifiers: gateway passes them, chat draws chips; `vorgaenge` declares `V-\d+` | an answer naming two cases shows two chips |
| 4 | Suggested steps with the switches | three buttons, Shift+click fills the input, switch off hides them |

### 8.1 Stage 1 as built (chat 0.33.0)

- The sentence reads „<title> — als du.“; the title is the tool's `title`, else
  `annotations.title`, else its name. **„in <Quelle>“ is not shown yet:** the gateway does not
  pass the source of a tool. It comes with stage 2, which touches the gateway anyway.
- Fields: the schema's order first, then the remaining arguments; empty values are left out;
  `true`/`false` read „ja“/„nein“; objects as compact JSON; control and bidi characters removed,
  in field names too; at most five, the rest counted („und 2 weitere Angaben“).
- A view's write call shows the same card without the „wie oft erlauben“ choice (a view's call
  goes through `view-call`, which knows no grants); the view waits for the click. Grants for views
  are not part of this RFC.

### 8.2 Stage 2 as built (chat 0.34.0, mcp-gateway 0.56.0, vorgaenge 0.34.0)

- `annotations["oaap/confirm"]` as in §2.3: placeholders `{field}` filled from the call's
  arguments only, each value cleaned and cut as a field value; a value is never filled again.
  If a placeholder's field is missing or empty, the title is used instead. Fields named by the
  sentence are not listed again below it. A template over 200 characters is ignored.
- **Added:** `annotations["oaap/values"]` — words for coded values, `{field: {value: word}}`,
  e.g. `{"kind": {"bug": "Fehler"}}`; used in the sentence and in the field lines. Annotations
  never reach the model (the chat sends only name, description and schema).
- **The source:** the gateway keeps the `serverInfo.title` of a **platform source** (an app of
  the tenant) and passes it as `_meta["oaap/source"]` on each of its tools
  (`oaap.ai.mcp-gateway` 0.48.0); of a foreign server it keeps none, because its name stays
  behind the view. The card's lead reads „Der Assistent möchte in „Vorgänge“ etwas ändern:“.
  Multi-system views do not carry it yet.
- `vorgaenge` declares „Vorgang „{title}“ melden“, „Vorgang {number} kommentieren“, „Einen
  Schritt in Vorgang {number} erledigen“, the words of the kinds (from its own `KIND_LABEL`)
  and `serverInfo.title` „Vorgänge“. Changing tool annotations changes the approved text: a
  view in the gateway must confirm it again.

## 9. Decisions (taken 2026-12-16)

- **D1 — One card for assistant and view.** Recommended: **yes**; the popup goes.
- **D2 — A sentence template from the source (`oaap/confirm`).** Recommended: **yes**, filled
  only from arguments.
- **D3 — The model's own sentence in the card.** Recommended: **no**; it stays in the message
  above.
- **D4 — Identifiers declared by the source.** Recommended: **yes**, in the server metadata
  passed by the gateway. Alternative: a fixed list in the chat (faster, but every app would
  need a chat release).
- **D5 — Suggestions as a fenced block `vorschlaege`.** Recommended: **yes**. Alternative: a
  tool `vorschlagen` the model calls (cleaner, but one more round per answer and not every
  model calls tools reliably).
- **D6 — Default on.** Recommended: **on** for both parts at new assistants; existing
  assistants off until their administrator switches it on.
- **D7 — Shift+click fills the input.** Recommended: **yes**; on touch devices a long press.
- **D8 — Button word „Abbrechen“ instead of „Ablehnen“.** Recommended: **yes**, as V27 asks;
  the record keeps „von dir abgelehnt“.

## 10. Non-goals

- No automatic execution of a suggested step.
- No quick replies in the phone's „Frag den Assistenten“ (RFC-0142) in this RFC.
- No change of grants (0.30.0).

## Deutsche Zusammenfassung

Grundlage sind die Befunde V27 und V33 aus der Testrunde vom 15.12.

**Bestätigungskarte (V27).** Der Chat fragt heute an zwei Stellen nach Zustimmung, und
beide Male zeigt er JSON:
- die Karte unter dem Gespräch, wenn der Assistent schreiben will;
- ein Browser-Popup, wenn eine Ansicht (MCP App) schreiben will.

Beides wird **eine Karte im Gespräch**. Sie zeigt einen Satz, den der Chat aus sicheren
Angaben baut: Werkzeugtitel, Quelle und die wichtigsten Felder. Das Modell schreibt an diesem
Satz nicht mit. Eine Quelle kann eine Satzvorlage mitgeben, etwa „Vorgang {key} schließen“.
Darunter stehen die Knöpfe „Ausführen“ und „Abbrechen“ und die bekannte Auswahl „wie oft
erlauben“. Das JSON liegt zugeklappt unter „Details“.

**Schnellwahl (V33).** Unter einer Antwort erscheinen zwei Arten von Knöpfen:
- **Kennungen**, die eine Quelle anmeldet, zum Beispiel V-Nummern aus `vorgaenge`. Ein Klick
  sendet „Zeig mir Vorgang V-…“.
- **Höchstens drei nächste Schritte**, die das Modell in einem eigenen Block vorschlägt.

Ein Klick sendet nur Text, so als hättest du ihn getippt. Schreiben geht weiter nur über die
Karte. Umschalt+Klick legt den Text ins Eingabefeld. Die Schnellwahl lässt sich am
Assistenten abschalten (Vorgabe) und im Gespräch.

**Stufen:**
1. die Karte;
2. Satzvorlagen der Quellen;
3. Kennungen;
4. Vorschläge mit Schaltern.

**Stufe 1 gebaut (Chat 0.33.0).** Abweichung: Die Quelle („in <Quelle>“) steht noch nicht im Satz,
weil das Gateway sie dem Chat nicht mitgibt; das kommt mit Stufe 2. Die Karte einer Ansicht hat
keine Auswahl „wie oft erlauben“, denn Aufrufe aus Ansichten kennen keine Freigaben.

**Stufe 2 gebaut (Chat 0.34.0, MCP-Gateway 0.56.0, Vorgänge 0.34.0).** Eine Quelle gibt den Satz
vor („Vorgang „{title}“ melden“); der Chat füllt ihn nur aus den Argumenten, sonst gilt der Titel.
Neu dazu: Wörter für Kennwerte (`oaap/values`, etwa „Fehler“ statt `bug`). Den Namen der Quelle
reicht das Gateway nur für Apps des Mandanten weiter, nie für fremde Server; die Karte sagt dann
„möchte in „Vorgänge“ etwas ändern“.

**D1–D8 entschieden (16.12.):** Jörg hat die Empfehlungen angenommen:
- eine Karte für beide Wege;
- kein Modelltext in der Karte;
- Kennungen meldet die Quelle an;
- Vorschläge als Block `vorschlaege`;
- bei neuen Assistenten an, bei bestehenden aus;
- „Abbrechen“ statt „Ablehnen“.
