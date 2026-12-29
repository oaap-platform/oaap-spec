# RFC-0166: Telling Instead of Asking — Rules, Recommendations, and an Assistant That Waits Without Thinking

- **Status:** **Accepted (2026-12-29)** — D1–D10 as recommended (§11). Stages 0 and 1 (CS 1385) stage 2 (CS 1389) and stages 3 and 4 (CS 1391) built and measured on oaap-test (2026-12-29). Facts counted on two nodes (§1).
- **Date:** 2026-12-29
- **Authors:** Jörg (the direction: "Statt Punkt-zu-Punkt und Polling – Echtzeit und Events", a chosen order that makes the
  control room check the material, events "from the roof" that lead to recommendations, cheaper processes without an AI that keeps asking),
  Claude (facts, design)
- **Depends on:** RFC-0127 (event bus), RFC-0162 (MQTT for app instances), RFC-0074 (chat), RFC-0154 (confirmation card),
  RFC-0160 (tiles and forms)
- **Relates to:** RFC-0146 (Node-RED), RFC-0152 (processes), RFC-0153 (inbox), RFC-0155 (AI points), I-104 (workshop hall, first case)

## Summary

Today an assistant learns that something happened by asking. While it waits for a machine it calls a tool, reads the answer, and calls
again, and every round costs a full model turn. Most of what follows is routine: the machine is done, so report the quantity.

This RFC puts three ways of reacting in an order, **cheapest and safest first**:

| | Who decides | Example | Cost per event |
|---|---|---|---|
| **1. Rule** | a person, once, by switching it on | done → report the quantity | no model |
| **2. Recommendation** | a program calculates, a person decides | "The sun is out: starting now saves €45" | no model |
| **3. AI** | a person asks | "What shall we do next?" | a model turn |

**The AI never acts on an event by itself.** If nobody is there, only rules run that somebody switched on.

No new rule engine is proposed. A rule belongs to the app that knows the subject. The bus and MQTT exist already. What the
platform adds is small: the chat waits by program instead of by model (§5), and later it can tell a person that something happened (§6).

## 1. Facts (read and counted 2026-12-29)

Counted in the MCP gateways' own usage tables, view `halle`, sums only, no persons. On `oaap-test` most calls are Claude's measuring runs; in `kix`
they are three accounts trying the hall. So these are shares of a trial, not of a workshop.

| # | Fact | `oaap-test` | `kix` |
|---|---|---|---|
| F1 | Tool calls of the hall | 1,618 | 295 |
| F2 | … of these "wait for the machine" | 471 (29 %) | 84 (28 %) |
| F3 | … of these ran the full 20 s without a result | 77 (16 %) | 14 (17 %) |
| F4 | Routine steps: wait, start, report, bring, fetch | 1,023 (63 %) | 195 (66 %) |
| F5 | "Report the quantity" directly after a wait | 189 of 194 | 53 of 55 |
| F5a | Of all calls: report, bring and fetch together | 329 (20 %) | about 19 % |

| # | Fact | Where |
|---|---|---|
| F6 | One answer with two tool calls took three model turns and about 20,500 input tokens: every turn sends the whole conversation and all tools again. | measured in the chat, CS 1380 |
| F7 | The **browser** drives the loop: each round is a request of its own. With the page closed, nothing goes on, and the server holds no proof of the person's identity. | `chat/page.html` `drive()`, `chat/app.py` `step()` |
| F8 | After six model turns the chat pauses and asks. Waiting counts towards them. | `chat/loop.py` `MAX_MODEL_TURNS` |
| F9 | Inside the hall events exist: the state goes out over MQTT when it changes, and the wait tool itself waits for that message. The asking begins above it, between model and tool. | `halle/halle.py`, `werkzeuge.py` |
| F10 | At difficulty 1 the control room already orders vehicles by itself, for all machines. That is a rule without AI. | `schiedsrichter.js` |
| F11 | The bus runs in `kix` too. Only the cases app publishes there. Delivery into an app took about 2 s (RFC-0127 §1.10). | `oaap events list` |
| F12 | The MCP gateway carries no server-side stream: `resources/subscribe` is refused with -32601. | `mcp-gateway/test_gateway.py` |
| F13 | Node-RED can publish and read events, call a model without a person through a destination, but not MCP tools. | RFC-0146 §12.3, §15 |

**What follows.**

- **Better waiting alone saves little.** Only one wait in six had to be repeated (F3).
- **Reporting, bringing and fetching by rule save a fifth of all calls** (F5a). Reporting after a finished run needs no thought at all (F5).
- **The large part is the cycle "wait, start, wait"** (F4 minus F5a: 43 %). It only goes away when the next run of the same order also starts by rule. Then
  a team waits once per order instead of once per run, the wait gets longer, and waiting without the model (§5) becomes worth it.
- So the order of building is: rules first, waiting second, messages to absent people last.

## 2. Words

| Word | Meaning |
|---|---|
| **event** | something has happened, once: "run finished, 40 pieces" |
| **state** | how it is now. An event never replaces it: whoever arrives late reads the state |
| **rule** | event → one action from a fixed list, switched on beforehand by a person |
| **recommendation** | event → a calculated sentence with an offer; ends by itself when it no longer holds |
| **asking** | reading a state because one does not know whether it has changed |

## 3. Rules

### 3.1 Where they live

**In the app that owns the subject.** The hall knows when material is short, the cases app knows when a step is overdue. A general platform engine would
have to learn all of that and would be a second place where things happen. For a reaction **across** apps there is Node-RED (RFC-0146) or a process
(RFC-0152), over the bus.

### 3.2 What every rule must have

| # | Requirement |
|---|---|
| R1 | A **name and one sentence** in plain words: when, what, what it costs. |
| R2 | **Off** until a person with the right switches it on. Who and when is recorded. |
| R3 | One action from a **fixed list** of the app. No free text, no script, no rule written by a model. |
| R4 | It can do **no more than the person who switched it on**, and only inside its own app. |
| R5 | The same checks as a command by hand: pause, limits, end of round. A refusal is logged and not repeated in a loop. |
| R6 | **Once per event.** An event delivered twice does nothing the second time. |
| R7 | Every execution is in the app's log, marked as a rule, with its cause. |
| R8 | One switch stops all rules at once. |

### 3.3 The AI and rules

An assistant may **propose** switching a rule on. That is a changing tool like any other, so the confirmation card appears (RFC-0154), and it carries
the sentence of R1. It cannot invent rules.

## 4. Recommendations

- Calculated by a program from the app's own data. The sentence is fixed, only numbers and names from the app's lists are filled in. **No text written by
  a person goes in**, so nobody can slip an instruction to somebody else's AI.
- It names its reason, its number and until when it holds. When it no longer holds, it disappears.
- It **never acts**. Accepting it is a normal command with the normal confirmation.
- The app shows it where people look: on its own display, and as `hinweise` in the answer of its tools. So the assistant learns it on the way, without
  asking for it.

## 5. Waiting without thinking

A tool can say that it waits. The chat then repeats the call **by program** until it has a result, and asks the model only once:

```
model:  auf_maschine_warten  ─▶  chat: call … still busy … call … done  ─▶  model: one turn
```

- The tool declares it: `_meta: {"oaap/wait": {"until": {"weiter_warten": false}, "max_seconds": 300}}`. Only a **reading** tool may.
  (Changed when built: `noch_beschaeftigt` stays true while a person has to act, and is false while the machine waits for a vehicle.)
- The conversation shows a waiting line with the time and **Abbrechen**. Writing a message ends the wait as well.
- Each call runs as the person, with the page open, as today (F7). Nothing new about rights.
- Waiting no longer counts towards the six turns (F8).
- **This is honest asking, not an event.** Between app and gateway a request still stands for up to 20 s. It only no longer costs a model turn. A real stream from
  the server would need the gateway to carry one (F12); with F3 it is not worth it now.

## 6. Telling a person who is away

Example: an approval arrives after two hours. The page is closed.

- From the conversation a person asks to be told: „Sag mir Bescheid, wenn der Vorgang entschieden ist.“ The chat remembers event type and subject.
- The event reaches the chat instance over the bus, granted once by the tenant admin (RFC-0127 D4).
- The conversation gets a mark and one fixed line: "V-2026-0051 has a new status." **Nothing more**, because the chat does not know whether the person may still
  see the details. They are read with the person's own rights when the conversation is opened.
- No model runs before the person opens the conversation and continues.
- It ends after the first event, or after 30 days.
- A mail or a push message to the phone is not part of this RFC (RFC-0080).

## 7. The first case: "The hall thinks along"

A new option in the workshop hall. The lead allows it per room; each team switches its own rules on, in the chat or with a tile.

### 7.1 Rules

| Rule | When | What |
|---|---|---|
| **Nachschub** | the team sets up for an order, or a run ends, and the order needs more material than is there | order „Teile bringen“, as soon as a full load fits |
| **Fertig melden** | a run is finished | report the quantity to the order |
| **Abholen** | a full load of finished parts is ready, or the next run would not fit | order „Teile abholen“ |
| **Weitermachen** | a run was reported, the order is not complete, material and space suffice | start the next run of the **same** order |

- This is Jörg's example: choosing the order makes the control room check the material and send a vehicle.
- At difficulty 0 and 1 „Nachschub“ and „Abholen“ have no effect: there are no vehicles, or they come by themselves (F10).
- Clarified while building (2026-12-29): „Nachschub“ normally waits until a full load fits. If the next run cannot start with what is there, it orders anyway;
  otherwise a nearly full store would block the order forever.
- If trips cost money, a rule orders **normal** trips at the normal price, never an express trip.
- **Weitermachen is released separately by the lead** (D6). It only finishes what the team has begun. Which order, when to begin, swapping, rush orders and express
  trips stay with the team, and those are the decisions the game is about. With „Strom und Sonne“ it starts at any price; a team that wants to wait for the sun
  switches it off. That is a decision, too.
- The referee in the flow executes the rule at the change of state itself, without a detour over MQTT, with the same function a command by hand uses.

### 7.2 Recommendations

| Event | Sentence on the display and in the tool's answer |
|---|---|
| The weather changes ("from the roof") | „Jetzt starten spart 45 € Strom gegenüber dem nächsten Abschnitt.“ or „In 40 Sekunden wird der Strom billiger: 45 € weniger.“ |
| A rush order appears | the advice the hall already calculates, with its amounts |
| The round ends soon | „Auftrag 1009 wird bis zum Rundenende nicht mehr fertig.“ |

At most one per machine, the one with the largest amount.

### 7.3 Counting the asking

The display shows two numbers per team: **Nachfragen** (reading calls) and **Regeln** (executed rules). The numbers cost nothing and do not
enter the ranking at first, otherwise nobody dares to ask.

This makes the workshop's point visible: **round 1 without rules, round 2 with the first three, round 3 with „Weitermachen“, then compare** the asking, the profit
and the time.

### 7.4 Not yet

"The right material": the hall knows only quantities, not kinds. Kinds of material would be a second step.

## 8. Outward

The hall publishes a few events on the bus: order chosen, order finished, round ended. Thin, with numbers only. Not every run and not every vehicle:
those are states and stay on MQTT (RFC-0162 §2). A flow in Node-RED or a process can pick them up, for example to open a case for the "ERP".

## 9. Security

- An event is **data, never an instruction**. Its content reaches a model only as the result of a tool.
- No AI without a person. A flow that calls a model without a person (F13) stays what it is: the tenant admin's decision, outside this RFC.
- Rules in a circle: an execution by rule does not trigger the same rule for the same subject again; the app's limits per minute hold for rules too.
- Someone who loses the right to the app loses the rules they switched on, or the app hands them to a team, as the hall does.
- The waiting declaration comes from an app. The chat caps it at five minutes and honours it for reading tools only.

## 10. Stages

| Stage | What | Where | Done when |
|---|---|---|---|
| **0** | Count: the same order once by hand in the chat and once with rules, on `oaap-test`: model turns, tool calls, tokens, time. Can the gateway pass `_meta` unchanged? Do choices in a form count as asking? | measurement | each has a number |
| **1** | Rules, recommendations and the counter in the hall | hall app and flow only | two teams play the three rounds; per finished order the calls fall by a fifth with three rules and by half with four |
| **2** | Waiting by program | chat, assistants spec, MCP gateway if needed | a wait of three minutes costs one model turn and ends when the person writes |
| **3** | The hall publishes on the bus, a sample flow reacts | hall, content for Node-RED | a finished order opens a case, nobody asked for it |
| **4** | Telling a person who is away | chat as subscriber | a case is decided while the page is closed, the conversation shows it, no model ran |

Stage 1 changes nothing in the platform and can be tried in `kix` by itself.

## 11. Decisions

**Decided 2026-12-29 (Jörg): D1–D10 as recommended.** The alternatives stay as the record of what was not chosen.

- **D1 — The order rule, recommendation, AI.** Recommended: **yes, as the guideline for all apps**. Alternative: only for the hall.
- **D2 — Does the AI act on an event when nobody is there?** Recommended: **never**. Alternative: later, for single tools released beforehand; then rights without a
  person, cost and liability have to be settled first.
- **D3 — Where do rules live?** Recommended: **in the app that owns the subject**; across apps Node-RED or a process. Alternative: a rule service of the platform; one place for all,
  but a large new thing without a case that needs it.
- **D4 — Free rules in plain language?** Recommended: **no, a fixed list per app**; the AI may propose one. Alternative: the AI writes rules, a person approves them.
- **D5 — Who switches rules on in the hall?** Recommended: **each team for its own machine, once the lead allows it for the room**. Alternative: only the lead.
- **D6 — A rule that starts the next run?** Recommended: **yes, for the same order only, released separately by the lead**. It removes the largest part of the routine.
  Alternative: no; the team has more to do, but most of the asking stays.
- **D7 — What does asking cost?** Recommended: **nothing, only shown**. Alternative: a small amount per question once everybody knows the game.
- **D8 — Waiting: the chat repeats, or a real stream?** Recommended: **the chat repeats**. Alternative: the gateway learns `resources/subscribe`; cleaner, but large, for one
  wait in six.
- **D9 — Telling absent people: in this RFC as the last stage?** Recommended: **yes, only with a mark in the chat**. Alternative: an RFC of its own, with mail and push.
- **D10 — Order.** Recommended: **stages 0 and 1 first**, then Jörg's test, then the rest. Alternative: stage 2 first; it helps every assistant, but saves less in the hall.

## 12. Not in this RFC

A rule engine, complex event processing, kinds of material, push messages to the phone, events between tenants, the factory's own broker (I-96), changes to
the twin's events.

## Deutsche Zusammenfassung

**Worum es geht.** Heute erfährt der Assistent durch Nachfragen, dass etwas passiert ist. Jede Runde kostet einen vollen Durchgang des KI-Modells. Das meiste
danach ist Routine: Die Maschine ist fertig, also Menge melden. Der Entwurf ordnet drei Arten zu reagieren, die günstigste zuerst:

1. **Regel:** Ein Mensch schaltet sie einmal ein, danach läuft sie ohne KI. „Vorgang fertig → Menge melden.“
2. **Empfehlung:** Ein Programm rechnet, ein Mensch entscheidet. „Jetzt starten spart 45 €.“
3. **KI:** nur, wenn jemand sie fragt.

**Die KI handelt nie von selbst auf ein Ereignis hin.** Ist niemand da, laufen nur eingeschaltete Regeln.

**Gezählt (29.12., nur Summen):** Rund zwei Drittel aller Aufrufe in der Halle sind Routine: warten, starten, melden, bringen, abholen. Von 194 Mengenmeldungen
kamen 189 direkt nach dem Warten. Nur jedes sechste Warten musste wiederholt werden. Melden, Bringen und Abholen per Regel sparen etwa ein Fünftel der Aufrufe. Der große Teil verschwindet erst, wenn auch der
nächste Vorgang desselben Auftrags von selbst startet. Besseres Warten allein bringt wenig. Auf oaap-test
stammen die Zahlen meist aus Messläufen von Claude, in `kix` aus Proben mit drei Konten.

**In der Halle („Die Halle denkt mit“):**
- Drei Regeln je Team: **Nachschub** (Auftrag gerüstet → Material prüfen, Fahrzeug bestellen), **Fertig melden**, **Abholen**.
- Eine vierte, **Weitermachen**, gibt die Leitung getrennt frei. Sie startet nur den nächsten Vorgang desselben Auftrags. Auftrag wählen, Zeitpunkt, Tauschen und
  Eilaufträge bleiben beim Team.
- Empfehlungen vom Dach (Strompreis), bei Eilaufträgen und kurz vor Rundenende.
- Die Anzeige zählt je Team Nachfragen und ausgeführte Regeln. Runde 1 ohne Regeln, Runde 2 mit dreien, Runde 3 mit
  „Weitermachen“, dann vergleichen.

**Im Chat:**
- Der Chat wartet selbst und fragt das Modell erst, wenn etwas fertig ist.
- Später: Ist die Seite zu, bekommt das Gespräch eine Markierung, sobald das erwartete Ereignis da ist. Einzelheiten liest erst die Person mit ihren eigenen Rechten.

**Keine neue Regelmaschine.** Regeln gehören in die App, die sich mit der Sache auskennt. Zwischen Apps vermitteln Node-RED oder ein Prozess über den vorhandenen
Ereignisdienst.

**Stufen:** 0 messen, 1 Regeln, Empfehlungen und Zähler in der Halle, 2 Warten im Chat, 3 Ereignisse der Halle nach außen, 4 Bescheid geben, wenn niemand da ist.

**Entschieden am 29.12.2026 (Jörg): D1–D10 wie empfohlen (kursiv).**
- **D1:** Reihenfolge Regel, Empfehlung, KI. *Als Leitlinie für alle Apps.*
- **D2:** Darf die KI handeln, wenn niemand da ist? *Nie.*
- **D3:** Wo wohnen Regeln? *In der App, die sich auskennt.*
- **D4:** Frei formulierte Regeln? *Nein, eine feste Liste; die KI darf eine vorschlagen.*
- **D5:** Wer schaltet in der Halle ein? *Jedes Team für sich, wenn die Leitung es im Raum erlaubt.*
- **D6:** Regel, die den nächsten Vorgang startet? *Ja, nur für denselben Auftrag und von der Leitung getrennt freigegeben.*
- **D7:** Was kostet Nachfragen? *Nichts, es wird nur angezeigt.*
- **D8:** Wie wartet der Chat? *Er wiederholt den Aufruf ohne KI; ein echter Datenstrom lohnt noch nicht.*
- **D9:** Abwesenden Bescheid geben? *Ja, als letzte Stufe, nur als Markierung im Chat.*
- **D10:** Reihenfolge. *Erst messen und die Halle, dann dein Test, dann der Rest.*

## Appendix: measured (2026-12-29, CS 1385)

Two people, one order each, real chat, trips on demand with a price. Mean of the finished runs; five without rules, four each with rules.

| | Without rules | Three rules | Four rules |
|---|---|---|---|
| Calls per order | 19.2 | 14.0 (−27 %) | 9.0 (−53 %) |
| of these, reading | 9.4 | 10.0 (+6 %) | 7.0 (−26 %) |
| Input tokens | 129,965 | 101,428 (−22 %) | 63,872 (−51 %) |
| Seconds | 112 | 90 (−20 %) | 97 (−13 %) |

- The goals of stage 1 (−20 % with three rules, −50 % with four) are met. With three rules the savings come from commands, **not** from asking less: the
  assistant still waits by asking. That part is left to stage 2.
- One of six orders without rules was not finished: the model gave an empty answer. It is not in the means. A few runs only, no statistics.
- The MCP gateway does not pass on tool `_meta` such as `oaap/wait`. Stage 2 therefore needs a change in the gateway.
- Opening a choice list in a tile counts as one question, measured.

**Deutsche Zusammenfassung:** Stufe 0 und 1 sind auf oaap-test gebaut und gemessen. Je Auftrag sinken die Aufrufe mit drei Regeln um 27 %, mit vier um 53 %.
Mit drei Regeln fragt die KI aber nicht seltener nach, weil sie weiter durch Nachfragen wartet. Das löst erst Stufe 2, und die braucht eine Änderung am MCP-Gateway.

## Appendix: stage 2 measured (2026-12-29, CS 1389)

Real chat in a browser, model of the tenant, two people at once; the vehicles stood still so that the wait was long enough
(`oaap-lab/halle/messung-chat/warten.py`). chat 0.54.0, mcp-gateway 0.68.0, halle 0.24.0.

- **One wait of 240 seconds, no model turn** during it, one result in the conversation, input usable all the time.
- **Writing** ends the wait; the model's answer was there after about 1 second. **Abbrechen** took 0.3 seconds and no model turn.
- After a reload of the page the wait can be continued. A tile waits without any model turn.
- With all four rules a whole order ran in a single wait (59 seconds).
- The sentence in the assistant's instruction that asked for another wait while a delivery was open cost one needless turn; it is replaced.

**Deutsche Zusammenfassung:** Stufe 2 ist gebaut und gemessen. Vier Minuten Warten kosten keinen Modellzug, vorher war es alle 20 Sekunden einer. Schreiben und
**Abbrechen** wirken sofort. Mit allen vier Regeln läuft ein ganzer Auftrag in einem einzigen Warten.

## Appendix: stages 3 and 4 measured (2026-12-29, CS 1391)

Real chat, real event bus, model of the tenant (`oaap-lab/halle/messung-chat/bescheid.py`). halle 0.25.0, chat 0.55.0, vorgaenge 0.46.0.

- **Stage 3:** a person finished an order in the chat; the sample flow in Node-RED opened **one** case about 2 seconds after the answer, and still only one later.
  The hall publishes three types: order chosen, order finished, round ended. The flow needs two permissions from the administrator: the right to receive and the grant.
- **Stage 4:** a case waited for a decision of its lead. The person asked in the chat to be told. No page was open when the lead decided. After 2.5 seconds
  the conversation carried the mark and the fixed line; messages and token count were unchanged, so no model ran. With the page open the line
  appears by itself (13 seconds, the page looks every 15).
- **Changed when built:** the case app had no event a third app may read for every change (`case.statuschanged` is addressed to the reporting app only). It now also publishes
  `app.vorgaenge.case.progressed.v1` for the tenant: number, kind of change, new status, never a title, a text or a person.
- **The notice comes with the next change of the case**, not only with a decision. The chat does not choose.
- **Found while measuring:** the model never sees the notice and took its old request for still open. The tool description now names the cases still waited for.
- **Limit:** a person can only be told about a case whose number a tool returned in this conversation. A tool that repeats its input without an error would get
  past that check. The notice says only that there is something new, and only the number the person wrote.

**Deutsche Zusammenfassung:** Stufe 3 und 4 sind gebaut und auf oaap-test gemessen. Ein fertiger Auftrag eröffnet über einen Beispiel-Flow in Node-RED genau einen Vorgang. Wer im
Chat um Bescheid bittet, findet 2,5 Sekunden nach der Entscheidung eine Markierung und einen festen Satz im Gespräch, auch wenn keine Seite offen war und ohne dass die KI lief. Der
Bescheid kommt beim nächsten neuen Stand, nicht nur bei einer Entscheidung. Dafür meldet die App Vorgänge jeden neuen Stand an den Mandanten: nur Nummer, Anlass und Status.
