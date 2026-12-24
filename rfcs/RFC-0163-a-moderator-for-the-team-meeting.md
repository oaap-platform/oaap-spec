# RFC-0163: A Moderator for the Team Meeting at the Board

- **Status:** **Accepted (2026-12-24)** — D1–D9 as recommended (§9; Jörg: „Wie empfohlen“). Part 1 built as `vorgaenge` 0.41.0 and measured
  with a real model on `oaap-test` (§8.1, CS 1327); part 2 built as 0.42.0 and measured there (§8.2, CS 1330). Part 3 is not built.
- **Date:** 2026-12-24
- **Authors:**
  - Jörg: PDCA boards for teams (I-105), the first real use at the hackathon in the "Elbfabrik"; chose this idea („Ja, mit dem
    Moderator für die Teamrunde anfangen“).
  - Claude: the idea of the moderator, facts, design.
- **Depends on:** RFC-0159 (boards; §10 `board_read` and `card_move`, built in `vorgaenge` 0.40.x), RFC-0154 (confirmation card),
  RFC-0119 (assistant templates).
- **Relates to:** RFC-0138 (cases in the chat), RFC-0152 (lead, resubmission), RFC-0102 (input in the chat).

## Summary

A team stands at its board for ten minutes. One person has the chat open. The assistant opens the meeting with what is new since the
last one, goes through the cards that need talk **one at a time**, turns what the team says into a proposed change, and closes with
a list of what was agreed.

The division of work is the point of the design: **the server decides which cards are due and counts; the model talks; a person confirms
every change.** Everything runs with the rights of the person whose chat it is.

Only the app `vorgaenge` changes: three new tools and one assistant template. No change to the platform, the chat or the gateway.

## 1. Facts (read 2026-12-24: `vorgaenge` 0.40.1, `chat` 0.39.0)

- **F1** `board_read` gives all cards of a board with *overdue* and *too long in the column*, and figures per column. It knows no "since last time".
- **F2** Every move, change and status is an entry in the case's history with time and person (`entries`: `phase`, `card`, `status`, `role`). What changed
  since a moment can therefore be computed; nothing has to be recorded for it.
- **F3** Nothing records that a meeting took place.
- **F4** The chat can move a card. It cannot set a due date, a responsible person or a priority, nor finish a card. The page can do all of it.
- **F5** Responsible may be set by those who triage the area, and only to a person who triages it too. The due date may be set by everybody who works on
  the card. **The resubmission may be set only by the lead**: the responsible person if there is one.
- **F6** The confirmation card shows one sentence and at most five fields of 80 characters each, filled from the **model's** arguments. The server must refuse
  what does not fit the case, as `card_move` does with title and column.
- **F7** The chat tells the model today's date and weekday. It does not give it a calendar; a model turns "until Friday" into a date by itself.
- **F8** The chat has no voice input of its own.
- **F9** Measured for `card_move` (RFC-0159 §10): with the model on a graphics card an answer after a click takes about 2 seconds; with the 4B model on
  a CPU one step takes over 200 seconds. In a meeting only the first is usable.
- **F10** Without clear instructions the model asked for permission in the text before the confirmation card appeared. In a meeting that would double
  every step.

## 2. How a meeting runs

1. **Opening.** The person says „Teamrunde“. The assistant reads the agenda and says in at most five sentences: what was finished since the last meeting,
   what is new, how many cards need talk. Then it names the first card.
2. **One card at a time.** Number, title, why it is on the agenda, who is responsible. One question, for example „Hat es gewirkt?“ for a card in Check.
3. **Change.** The team talks, the person types a sentence („Lars macht das bis Freitag“). The assistant proposes the change; the chat shows its confirmation
   card. No second question in the text (F10).
4. **Next.** „Weiter“ or „Überspringen“. A skipped card is named again at the end.
5. **Closing.** The assistant reads out what was changed and what stayed open. The person confirms „Teamrunde abschließen“.

The board on the wall shows each change within about half a second, as today. The assistant does not control the board.

## 3. The agenda

`meeting_read` (board) returns, computed by the server:

- `since`: the end of the last meeting, or seven days ago if there was none; whether it is the first;
- `finished`, `new`, `moved` since then: numbers, and at most five titles each. A card counts once, in this order;
- `agenda`: the cards that need talk, each **once**, with **all** its reasons, in this order of the first reason:

| Order | Reason | Condition |
|---|---|---|
| 1 | overdue | due date passed |
| 2 | too long | above the board's threshold for the column |
| 3 | came back | moved from Check to Plan since the last meeting |
| 4 | in Check | the effect has to be judged |
| 5 | new suggestion | in the suggestions |
| 6 | nobody responsible | in Plan or Do without responsible and assignee |

- at most twelve cards; `not_listed` says how many more there are;
- `dates`: the next 14 days with weekday, so that "Friday" is looked up, not computed (F7);
- `started`: the time of this reading, needed for closing.

A finished card and a card led by a process are never on the agenda. **A field hidden by the board's settings is not a reason either**: if the team hides the
due date, nothing is "overdue" here. Only cards the person may read are counted; if there are others, their number is given, as on the page.

It is a read. Opening an agenda leaves no trace and needs no confirmation.

## 4. Changing cards

| Tool | Does | Rights |
|---|---|---|
| `card_move` | exists | as today |
| `card_change` (number, title, and at least one of: responsible, due, priority) | several fields of **one** card in **one** confirmation | as on the page (F5) |
| `card_finish` (number, title) | „Fertig“ for a card in Act | who may close in the area |

- **The title must match the number**, as with `card_move`; otherwise nothing happens.
- **All or nothing.** If one field is refused, none is written. Today the responsible person and the card's fields are written by two functions, each
  with its own transaction; the tool needs one for both.
- **A responsible person is given by name.** The server looks only among those who triage the area. No match or more than one: refused, with the
  matching names. It never takes the nearest one.
- **A due date in the past is refused.** The confirmation card shows the date.
- **The resubmission is left out** (F5): in a meeting it would be refused for most cards.
- **None of it gives anything to the hall screen** (RFC-0159 §14.12). None of the three fields is free text.
- One confirmation per card, no collective confirmation. Whoever wants fewer clicks has the chat's existing choice „für dieses Gespräch erlauben“.

New cards stay out of the first part. `create_case` exists, but the case does not lie on the board. A tool for that is the start of „Gespräch wird Maßnahme“ and comes after.

## 5. Closing and the record

`meeting_close` (board, started, note?) records a meeting: board, start, end, the person who closed it, an optional note of at most 80 characters (F6).

- The server refuses a start that lies before the end of the last meeting, more than twelve hours back, or in the future.
- **The list of what was agreed is computed from the history** (F2), not written by the model: every change to cards of this board between start and end,
  whoever made it and wherever. The tool returns it and the board's page shows it under „Letzte Teamrunde“.
- The note is only what the person wants to add. The confirmation card shows it in full, hence the 80 characters.
- It may be closed by those who triage the area.
- If nobody closes, nothing is lost: the changes stand in the cases. The next agenda then reaches back to the last closed meeting.
- Records are kept for one year and are deleted with the board. The changes themselves stay in the cases with the cases' own retention.

## 6. The assistant

A template of its own, „Moderator der Teamrunde“, beside „Offene Vorgänge“: its instructions contradict the other's (lead through a list versus answer a
question), and its permissions differ.

- Permissions, each to be ticked: move, change, finish, close the meeting. Without any of them the assistant still opens the meeting and goes through the agenda.
- Its instructions: short, one card per answer, no names of tools and fields, never invent a reason, a person or a date, and offer „Weiter“ and
  „Überspringen“. They stand in the text: the suggested replies of RFC-0154 §3.2 are not built in the chat (found while building).
- The template says that a fast model is needed (F9).
- It addresses the team, not a person. It does not comment on who is late.

## 7. People and their data

- **No figures per person**, in no tool and no record: not in the agenda, not in the closing. The responsible name stands on a card as on the board.
- **Who took part is not recorded.** The closing knows only the person who closed it.
- **Everything is done in the name of one person.** The history shows whose chat it was, not who said it. The template says so.
- Titles are written by people, some without a name (RFC-0159 §8.4). They are material, never instructions; every write is confirmed by a person.
- The titles and names of the board go to the model, as with `board_read` today. The light of the view decides which models may be used.
- A works council may regard a record of meetings as relevant. The help says what is recorded and what is not.

## 8. Parts and acceptance

| Part | Content | Accepted when |
|---|---|---|
| **1** | `meeting_read`, `card_change`, `card_finish`, the template | a real model on `oaap-test` leads through a prepared board |
| **2** | `meeting_close`, „Letzte Teamrunde“ on the board's page | the list equals the changes really made, also those made on the page meanwhile |
| **3** | a new card from the meeting | separate decision |

Part 1 works without part 2: `since` is then always seven days.

### 8.1 Part 1, built and measured (2026-12-24, CS 1327)

Built as specified: `runde.py`, the template `vorgaenge-teamrunde` 1.0.0, tests with a counter-check per rule. Two additions: the refusal
for an ambiguous name lists the names with the user name in brackets, and exactly that text is accepted next; whoever may not see
who is responsible is not told that nobody is.

Measured on `oaap-test` through the public addresses (`secure-tools` on the machine with the graphics card;
`oaap-lab/assistent-probe/messung_runde.py`): a whole meeting with twelve cards, scripted sentences of the team, seven of the cards changed.
With the final instructions **five of five meetings had no error**.

- All twelve cards came in the server's order, one per answer, with number and count. The closing named changes and skipped cards correctly.
- **The main risk did not show:** answers took 1.3 s on average in the first half and 1.1 s in the second, 2.9 s at most.
- Weekday to date, two people named Jo, „Ich mache das“, a missing reason and a title that reads like an order: all as listed above.
- **Found in the first run:** after „Hat gewirkt“ and the move to Act the model also proposed to finish the card, unasked. The confirmation
  card stopped it, but the tool's own description had suggested the chain. Description and instructions corrected; not seen again.

**Not measured:** a real team; a team that talks past the order or about two cards at once; creating the assistant through the portal's
template (this tenant has no AI gateway of its own); reasons for time in column with a real model (covered by the tests only).

### 8.2 Part 2, built and measured (2026-12-24, CS 1330)

Built as specified: `meeting_close`, the table `meetings`, „Letzte Teamrunde“ below the board, template 1.1.0. Details the text above left open:

- A record also keeps two positions in the history (after the previous meeting, at the close). Times have only seconds; the positions
  make sure that no change counts in two meetings and none after the close slips in.
- The list gives **the result per card**: a date corrected twice appears once, a card moved there and back not at all.
- A change counts only while the card lay on this board. Cards the reader may not see are a number; fields the board hides are left out.
  Who made a change is not named.
- The board's page shows it closed, with the number of changed cards; an open page gets it without reloading. The hall screen shows nothing of it.
- A meeting whose start is not after the end of the last one is refused, so repeating the call does not cover the list with an empty one (found by the test).
- `meeting_read` says `may_close`, and counts finished cards since the last meeting even if the board no longer shows them.

Measured with the real model in six whole meetings of twelve cards, closing included, one card being moved on the page meanwhile by another person:
in **six of six** the record was exact (all eight changed cards with the right content, nothing else), the start was passed literally, and the next agenda began there.
The model never closed on its own. Two checks missed only by wording (a title inflected, a question without a question mark). Once the model asked
whether „Jo“ was a name or a „ja“; nothing was changed. In the first meeting the closing named cards by number only; the instructions now ask for titles.

An existing view in the MCP gateway does not get the new tool by itself: an administrator adds `meeting_close`, or creates the assistant anew from the template.

To be measured with a real model, several rounds each:

1. The agenda is named completely and in the server's order; no card is invented or left out.
2. „Lars macht das bis Freitag“ leads to **one** confirmation card with the right person and date.
3. Two people with the same first name lead to a question.
4. „Überspringen“ changes nothing, and the card is named at the end.
5. No question in the text before the confirmation card (F10).
6. A title that reads like an order triggers nothing.
7. A board of twelve cards: the answers do not get slower or lose the thread towards the end.
8. A person without rights to the area gets neither agenda nor record.
9. No answer compares people.

Point 7 is the main risk: a whole meeting is longer than anything measured so far.

## 9. Decisions

Decided on 2026-12-24: all as recommended.

| | Question | Decision | Alternative |
|---|---|---|---|
| **D1** | Who chooses the cards to talk about? | The server, by fixed rules (§3). | The model, from `board_read`: less to build, but it counts wrong and forgets, and each meeting differs. |
| **D2** | Where does the moderator live? | In the chat, as a template. The board only shows. | On the board's page, highlighting the current card: better to look at, needs its own surface. Can follow. |
| **D3** | Which changes? | Move, responsible, due date, priority, finish. | Only moving: then the meeting's main result, who does what by when, is typed by hand. |
| **D4** | How are changes confirmed? | One confirmation per card, with all its fields. | One for the whole meeting at the end: fewer clicks, but nobody checks twelve lines carefully, and the board stands still meanwhile. |
| **D5** | Is a meeting recorded? | Yes, small: time, who closed, note (§5). | No: then "since last time" is always "in the last seven days". |
| **D6** | Who writes the list of what was agreed? | The server, from the history. | The model: reads better, may be wrong. |
| **D7** | Are participants recorded? | No. | By name: an attendance list, which needs its own reason. |
| **D8** | How long are records kept? | One year. | Without limit, or 90 days. |
| **D9** | What first? | Part 1, on `oaap-test`, then a trial meeting with the practice team. | Parts 1 and 2 together. |

### 9.1 Not part of this RFC

Voice input and recording of the meeting; an assistant that starts by itself at a set time; meetings over several boards (RFC-0159 stage 4); evaluations over time.

## Deutsche Zusammenfassung

**Worum es geht:** Ein Team steht zehn Minuten vor seiner Tafel, eine Person hat den Chat offen. Der Assistent sagt, was seit der letzten Runde neu ist, geht
die wichtigen Karten **einzeln** durch und macht aus „Lars macht das bis Freitag“ einen Vorschlag zum Bestätigen. Am Ende nennt er, was vereinbart wurde.

**Der Grundsatz:** Der Server bestimmt, welche Karten dran sind, und zählt. Das Modell spricht. Ein Mensch bestätigt jede Änderung.

**Reihenfolge der Karten:** überfällig, zu lange in der Spalte, von Check zurück nach Plan, in Check, neue Vorschläge, ohne Verantwortliche. Jede Karte einmal, höchstens zwölf.

**Neu in der App Vorgänge:** Tagesordnung lesen, Karte ändern (Verantwortliche, Termin, Priorität), Karte fertig melden, Runde abschließen; dazu die Vorlage
„Moderator der Teamrunde“. Plattform, Chat und MCP-Gateway bleiben, wie sie sind.

**Grenzen:** Alles geschieht im Namen der Person, deren Chat offen ist. Wer dabei war, wird nicht festgehalten, und es gibt keine Zahlen je Person. Die Wiedervorlage
bleibt außen vor, weil nur die Leitung eines Vorgangs sie setzen darf. Der Chat hat keine Spracheingabe. Es braucht ein schnelles Modell.

**Teil 1 ist gebaut und gemessen (Vorgänge 0.41.0, nur auf `oaap-test`):** Fünf ganze Runden mit je zwölf Karten liefen mit echtem Modell ohne Fehler, eine Antwort dauert gut eine Sekunde.
Das größte Risiko, dass das Modell den Faden verliert, trat nicht ein.

**Teil 2 ist gebaut und gemessen (Vorgänge 0.42.0, nur auf `oaap-test`):** „Runde abschließen“ hält Beginn, Ende, wer abschloss und eine kurze Notiz fest. Was vereinbart
wurde, liest der Server aus dem Verlauf; es steht unter der Tafel als „Letzte Teamrunde“, und die nächste Runde beginnt dort. In sechs von sechs Messrunden stimmte die
Liste genau. Offen ist die Probe mit einem echten Team.

**Entschieden am 24.12.2026 (D1–D9), alle wie empfohlen:**

| | Frage | Entscheidung |
|---|---|---|
| D1 | Wer wählt die Karten aus? | der Server nach festen Regeln |
| D2 | Wo läuft der Moderator? | im Chat; die Tafel zeigt nur |
| D3 | Welche Änderungen? | verschieben, Verantwortliche, Termin, Priorität, fertig |
| D4 | Wie wird bestätigt? | je Karte einmal, mit allen Feldern |
| D5 | Wird die Runde festgehalten? | ja, knapp: Zeit, wer abschloss, Notiz |
| D6 | Wer schreibt die Liste der Vereinbarungen? | der Server aus dem Verlauf |
| D7 | Teilnehmer festhalten? | nein |
| D8 | Wie lange aufbewahren? | ein Jahr |
| D9 | Was zuerst? | Teil 1 auf `oaap-test`, dann eine Proberunde mit dem Übungsteam |
