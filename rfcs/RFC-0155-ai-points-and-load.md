# RFC-0155: AI Points and Load — Making Model Use Visible Next to the Light, Through the Whole Gateway Chain

- **Status:** **Accepted (2026-12-19)**. D1–D10 decided as recommended (Jörg: „Wie empfohlen“,
  CS 1212). **Stage 1 built** (CS 1213): spec `oaap.ai.gateway` 0.11.0 §5.2, reference
  `ai-gateway` 0.20.0, tested locally, not yet on a node. **Stage 2 built** (CS 1214): reference
  `chat` 0.36.0 (points under the answer, conversation sum, model list, „Mein Verbrauch“, saving
  hint; the load hint waits for stage 4), tested locally, not yet on a node. Stages 3–5 open.
- **Date:** 2026-12-19
- **Authors:**
  - Jörg: the requirement (conversation of 2026-12-19, idea I-99). Users already handle the
    traffic-light colours more consciously; now they should also become aware of what their use of
    a model weighs. They can be expected to pick a simple model for some tasks and watch their
    token use. The AI gateway should give each model not real costs but **a unit of conversion**.
    There will always be a mix of bought and self-hosted models. For self-hosted AI servers the
    charge should be **dynamic and transparent**, so that some use moves to times when the servers
    are idle. Chained AI gateways should tell each other about cost and load. „Wir brauchen auf
    jeden Fall mehr Transparenz.“
  - Claude: inventory, design.
- **Depends on:** `oaap.ai.gateway` 0.10.0 (§4 suppliers and chains, §5 metering — "each gateway
  keeps its own books", "volume, never money", §7 the light), RFC-0064 (volume and context; the
  snapshot rule), RFC-0100 (coupling chained gateways), RFC-0101 (the light of a conversation,
  `X-OAAP-Light`), RFC-0104 (the grant for a chat — the person never recorded), RFC-0106 (model
  properties `tools`, `vision`, `context`, `output`), reference `ai-gateway` 0.19.0, `chat` 0.35.0.
- **Changes two earlier statements on purpose** (§2): RFC-0064 / spec §5 "volume, never money" and
  the spec's non-goal "no cost reconciliation across layers".

## Summary

The gateway today tells a user **what may happen to their data** (the light) but nothing about
**what their use weighs**. This RFC adds a second axis: **points**. A supplier carries a rate in
points per 1,000 input and per 1,000 output tokens, set by the operator and deliberately not a
currency. Every call records the points of the target that actually answered, at the rate valid
when the call began. For self-hosted suppliers the rate can carry a **load factor**: first from a
published plan of time windows (cheaper at night), later from the load the gateway itself
measures. `/v1/models` names points and load per model name, every answer names the points it
cost, and a calling gateway takes both over from the gateway it calls and adds its own share —
points add up along a chain, load is the highest on the way, just as the light never gets greener.
The books stay separate. The chat shows points next to the colour when a model is chosen, under
each answer and per conversation, keeps a "Mein Verbrauch" page that only the person sees, and
suggests a lighter model with the same or a stricter light — it never switches on its own.

## 1. Facts (read 2026-12-19)

- **Usage records** (`ai-gateway` `store.py`, table `usage`): time, key, alias, supplier actually
  used, model, `in_tokens`, `out_tokens` (nullable — "where a supplier reports none, the record says
  so"), latency, outcome, bytes, the copy of the key's context. No weight of any kind.
- **Suppliers** (table `suppliers`): name, url, light, sealed credential. **Aliases**: name and
  ordered targets (failover inside a declared group, spec §3).
- **`/v1/models`** already carries extensions per alias: `oaap_light`, `oaap_light_meaning`,
  `oaap_data_rule` and, since 0.8.0, the four properties of RFC-0106 — each the weakest of the
  alias's targets.
- **`/v1/usage`** answers a key's own totals (calls, tokens, bytes, `budget_tokens`, ceiling) and
  its recent calls with their light. The chat already reads it (`ki_ceiling`).
- **`/report/v1/usage`** groups by account, project, cost centre, application, owner, key, model,
  supplier, outcome, day, month — one query function behind every view (spec §5.1).
- **Budgets** are a lifetime token total per key (`budget_tokens`, RFC-0064 D8); monthly budgets
  were left out.
- **Concurrency:** since 0.16.0 the gateway counts running requests per key in memory
  (`parallel.py`), written for exactly the case "twenty trainees keep a local source full".
- **The chat** calls the gateway with the chat's own key or through the grant of RFC-0104, where
  the gateway **never records the person**. Only the chat knows who asked.
- **Chain:** a calling gateway sees the called one as a supplier. The light of a chain is the
  worst on the way (spec §7, RFC-0100). Cost is explicitly not reconciled across layers (spec
  non-goals).

## 2. What changes in earlier statements

1. **"Volume, never money" (RFC-0064, spec §5)** stays true for money: no currency, no price, no
   invoice exists anywhere in OAAP. What is added is a **declared weight** — a third unit next to
   tokens and bytes, set by the operator, which an external report may or may not translate into
   money. In 2026-10 Jörg struck a price list; a points rate is not one, but it is close enough
   that it needs his explicit word (D1).
2. **"No cost reconciliation across layers"** stays true for the books: each gateway still counts
   only the keys it issued, and two layers need not agree to the token. What is added is that a
   called gateway **states** its rate, its load and the points of each answer, and the calling
   gateway may **take that statement over** (§6). That is passing on a declaration, like the light,
   not reconciling two ledgers.

## 3. Points

- **Where the rate lives:** on the **supplier** (each target), not on the alias — an alias may fail
  over between targets of different weight, and a call must carry the weight of the target that
  answered. Two numbers: `points_in` and `points_out` per 1,000 tokens, decimals allowed, 0 allowed
  (a free source still shows "0 Punkte", which is information too).
- **The alias** shows a range in `/v1/models`: `oaap_points_in` / `oaap_points_out` = the heaviest
  target (what a call can cost at most, the same reading as the light), plus `oaap_points_in_min` /
  `oaap_points_out_min` = the lightest.
- **Per call:** `points = in_tokens/1000 × points_in × factor + out_tokens/1000 × points_out ×
  factor`, stored on the usage record **with the rate and factor used** — the snapshot rule of
  RFC-0064 applied to the rate. Changing a rate never rewrites past calls.
- **Without token counts:** no points, never an estimate. The record shows "ohne Punkte" and the
  report counts `calls_without_points`, as it already counts `calls_without_token_counts` (D4).
- **Not settable by a caller:** a request header or body field claiming points is ignored. Points
  come only from the gateway's own rate or from the declaration of a gateway it calls (§6).
- **Never touches the light:** the ceiling of a key, `X-OAAP-Light` and the light of an alias are
  computed exactly as before. A light model is not more permitted because it is cheap.

## 4. Load and the dynamic factor

- **Factor:** the rate of a supplier may be multiplied by a load factor, bounded to 0.5–2.0 (D5).
  A supplier without a plan has factor 1.
- **Stage 4a — a plan of time windows:** the operator declares windows per supplier, for example
  "Mo–Fr 08–18 × 1.5, daily 20–06 × 0.5". Predictable: a user can see now what the evening costs
  and plan for it. The factor of a call is the one valid **when the call began**.
- **Load shown, not yet priced:** the gateway reports the load it sees per supplier as `low`,
  `medium` or `high` — running requests to that supplier against a capacity the operator declares
  (the number of parallel slots of a local server). It knows its running requests already; it does
  not need GPU metrics.
- **Stage 4b — live factor (optional):** the measured load sets the factor within the bounds,
  smoothed over minutes so it does not flicker. Only after the plan has been used for a while and
  only on Jörg's word (D5).
- **`/v1/models`** carries `oaap_load` (`low|medium|high|unknown`), `oaap_points_factor` (now) and
  `oaap_load_next` (the next planned change: time and factor). `GET /v1/oaap/load` gives the plan
  of the next 24 hours per alias, for callers that schedule themselves (§8).

## 5. Answers carry their points

- A non-streamed answer gets `usage.oaap_points` next to the supplier's `usage` fields.
- A streamed answer gets it in the final usage chunk where the supplier sends one; where it sends
  none, no points (§3, without token counts).
- Every answer, streamed or not, carries the response headers `X-OAAP-Points-Rate` (`in`, `out`,
  `factor` — known when the call begins, so a streaming client can count along) and, for a
  non-streamed answer, `X-OAAP-Points`.
- `/v1/usage` adds `points` (total), `points_this_month` and per recent call `points`.
  `/report/v1/usage` adds the columns `points` and `calls_without_points`; rate and factor stay on
  the record, not as new dimensions.

## 6. The chain

- **Taking over:** a supplier that is another OAAP gateway (RFC-0100) has a rate source:
  `upstream` (default: take `oaap_points_*`, `oaap_load` and the factor from the called gateway's
  `/v1/models`, refreshed every few minutes and on each answer) or `own` (the operator sets a fixed
  rate and ignores the upstream's).
- **Own share:** the calling gateway may add a surcharge to an upstream rate — a factor
  (for example × 1.1 for its own operation) or nothing. Per call it records the upstream's
  `usage.oaap_points` plus its own share and hands the sum down. **Points add up along the chain.**
- **Load:** the load of a chained alias is the highest on the way; the factor applied is the
  upstream's (it is in its points) times the caller's own, if it has one.
- **Sanity:** an upstream statement that is negative, missing or beyond a cap the caller declares
  (default: 100 × the heaviest own rate) is not taken over; the call is recorded "ohne Punkte" and
  the operator sees why. A gateway never trusts a number it cannot bound.
- **Books stay separate** (spec §5): the caller's record is the caller's truth; the upstream's
  record of the same call is the upstream's. Nobody sums them.

## 7. The chat

- **Choosing a model:** the model list shows per model the light, the points (`in`/`out` or one
  number for the typical answer, D2) and a load mark; the assistant's settings show the same.
- **Under an answer:** "≈ 34 Punkte", folded with tokens in and out and the factor. Per
  conversation a running sum at the header.
- **"Mein Verbrauch":** a page per person: points per day and month, per assistant and per model.
  Kept by the chat in its own store, from the answers it received — the gateway does not know the
  person (RFC-0104) and keeps not knowing it. Only the person sees it (§9).
- **Saving hint:** when a model with the **same or a stricter light** exists that has the
  properties the assistant needs (RFC-0106: tools, vision, context) and costs markedly fewer
  points, the chat says so once per conversation, with one click to switch. Derived from data, not
  from a model's opinion. The chat **never switches by itself** (D10).
- **Load hint:** when the chosen model is `high` or the plan says a cheaper window starts within
  the next hours, the chat says so — no nagging, at most once per conversation.

## 8. Moving work to quiet times (stage 5, outline)

The gateway cannot hold an HTTP request for hours. Moving work is therefore the caller's job, with
the gateway telling it when: `GET /v1/oaap/load` (§4). Callers that can wait — Node-RED flows,
batch steps in cases, a scheduled report — read it and schedule themselves. A key may carry a
**monthly budget in points** (D9) so that an assistant or a flow lives within a limit. A chat
button "in ruhiger Zeit erledigen", which turns a request into a job whose result arrives later,
is its own RFC.

## 9. Security and privacy

- **No person in the gateway.** Nothing in this RFC records a person at the gateway; the grant of
  RFC-0104 stays as it is.
- **Personal consumption only for the person.** The chat's "Mein Verbrauch" is readable by the
  person alone. Operators and tenant admins see points as they see volume today: per key, cost
  centre, project, application, assistant, model — never a list per person. Reason: a per-person
  view of AI use is a tool for monitoring performance and behaviour, which in Germany is subject to
  co-determination (works council). OAAP should not offer it by default (D8).
- **No prompt, no completion** anywhere, unchanged (spec §6).
- **Points are not a permission.** A budget in points limits use like the token budget does; it
  never opens a model the light forbids.

## 10. Decisions (decided 2026-12-19, all as recommended)

| # | Question | Decision |
| --- | --- | --- |
| D1 | Add a declared weight to "volume, never money"? | Yes — points, no currency anywhere in OAAP; an external report may translate |
| D2 | Name of the unit and how the chat shows it | „Punkte“ (UI: „KI-Punkte“ where ambiguous); the chat shows one number per typical answer (500 in, 500 out) in the list, `in`/`out` folded |
| D3 | Where the rate lives | Per supplier (target), two numbers per 1,000 tokens; the alias shows heaviest and lightest |
| D4 | Calls without token counts | No points, never estimated; counted as `calls_without_points` |
| D5 | Dynamic factor | Plan of time windows first (stage 4a), bounded 0.5–2.0; measured load shown only; live factor (4b) later on Jörg's word |
| D6 | Who sets rates | Each gateway's operator for its own suppliers; upstream rates taken over by default, overridable; no central fleet price list (a profile may ship rates later) |
| D7 | The chain | Points add up (upstream + own surcharge), load is the highest on the way, books stay separate; an unbounded upstream number is not taken over |
| D8 | Who sees personal consumption | Only the person, in the chat; operators see aggregates, never per person |
| D9 | Budgets in points | Yes, monthly per key, in stage 5; the lifetime token budget stays |
| D10 | Chat and cheaper models | Suggest (same or stricter light, needed properties), never switch automatically |

## 11. Stages

1. **Points in the gateway:** rate per supplier in the app (and setup door), points on the usage
   record with rate snapshot, `/v1/models`, answer fields and headers, `/v1/usage`,
   `/report/v1/usage`, charts in the gateway. Spec `oaap.ai.gateway` 0.11.0, additive.
2. **Points in the chat:** model list, under the answer, per conversation, "Mein Verbrauch",
   saving hint.
3. **The chain:** rate source `upstream`/`own`, surcharge, taking over the points of each answer,
   the sanity cap.
4. **Load:** (4a) plan of time windows and measured load shown; (4b) live factor, optional.
5. **Budgets and moving work:** monthly points budget per key, `GET /v1/oaap/load` for callers;
   the chat's "later" is its own RFC.

## 12. Tests and baits (for each stage)

- Changing a rate leaves past records unchanged (snapshot).
- Failover to a heavier target records the heavier points, and the alias shows the heavier as its
  maximum.
- A client sending `usage.oaap_points` or an `X-OAAP-Points` header changes nothing.
- A supplier without token counts yields "ohne Punkte", never a guess.
- Ceiling, `X-OAAP-Light` and the alias light are identical before and after the stage (the
  existing light tests run unchanged).
- Chain: upstream says −5, nothing, or 10,000 × the cap → not taken over, record "ohne Punkte",
  reason visible to the operator.
- No person appears in any gateway table or log; "Mein Verbrauch" of person A is not readable by
  person B or by a tenant admin.
- Plan window boundary: a call starting at 17:59 carries the day factor even if it ends at 18:01.

## 13. Non-goals

- Money, currencies, prices, invoices inside OAAP.
- Reconciling the books of two layers.
- Switching a model automatically for cost.
- A ranking or comparison of persons by consumption.
- Holding requests in the gateway until a cheaper time.

## Deutsche Zusammenfassung

Die Ampel sagt heute, **was mit den Daten geschehen darf**. Neu kommt eine zweite Achse dazu: **was
eine Nutzung wiegt**, in **Punkten**. Jede Bezugsquelle bekommt einen Satz in Punkten je 1.000 Token
Eingabe und Ausgabe. Den setzt der Betreiber, und er ist bewusst keine Währung. Jeder Aufruf speichert
die Punkte des Ziels, das wirklich geantwortet hat, mit dem Satz, der beim Start galt. Spätere
Änderungen schreiben die Vergangenheit also nicht um. Ohne Tokenangabe gibt es keine Punkte und keine
Schätzung. Punkte ändern nie eine Farbe.

Bei eigenen Servern kann ein **Lastfaktor** dazukommen, begrenzt auf 0,5 bis 2. Zuerst kommt er aus
einem festen Plan mit Zeitfenstern, zum Beispiel nachts zum halben Satz. Das ist planbar. Die
gemessene Auslastung, also laufende Anfragen gegen die angegebene Kapazität, wird zunächst nur
angezeigt. Einen Live-Faktor gibt es später und nur auf dein Wort.

`/v1/models` nennt je Modellname Punkte, Last und den nächsten Wechsel, und jede Antwort nennt ihre
Punkte. In der **Kette** übernimmt das aufrufende Gateway beides und schlägt seinen Anteil auf. Punkte
summieren sich, die Last ist die höchste auf dem Weg, so wie die Ampel nie grüner wird. Unplausible
Zahlen von oben werden nicht übernommen. Die Bücher bleiben getrennt.

Der **Chat** zeigt Punkte neben der Farbe: bei der Modellwahl, unter jeder Antwort und je Gespräch.
Dazu gibt es eine Seite „Mein Verbrauch“, die nur die Person selbst sieht. Das Gateway kennt die
Person weiterhin nicht. Betreiber sehen nur Summen je Schlüssel, Kostenstelle oder Assistent, nie eine
Liste je Person, auch wegen Leistungskontrolle und Betriebsrat. Der Chat **schlägt** ein leichteres
Modell vor, das gleiche oder strengere Farbe und die nötigen Eigenschaften hat. Er schaltet aber nie
selbst um.

**Arbeit in ruhige Zeiten schieben** ist Sache des Aufrufers, etwa eines Node-RED-Flows. Das Gateway
sagt ihm über `GET /v1/oaap/load`, wann es günstig ist. Monatsbudgets in Punkten kommen in Stufe 5.

Zwei frühere Sätze werden **bewusst gelockert** (D1, von Jörg am 19.12. so entschieden):

- RFC-0064 „zählt Verbrauch, bewertet ihn nie“: Es bleibt kein Geld, aber ein erklärtes Gewicht.
- „Kein Kostenabgleich zwischen den Stufen“: Die Bücher werden weiter nicht abgeglichen, nur die
  Erklärung wird weitergereicht.

Stufen: (1) Punkte im Gateway, (2) im Chat, (3) Kette, (4) Last mit Plan, danach optional live,
(5) Budgets und Verschieben. D1–D10 sind am 19.12. wie empfohlen entschieden (CS 1212); gebaut
war zunächst nichts. **Stufe 1 ist gebaut** (CS 1213): Spec 0.11.0 §5.2, ai-gateway 0.20.0, lokal
getestet, noch auf keinem Knoten. **Stufe 2 ist gebaut** (CS 1214): chat 0.36.0 mit Punkten unter der
Antwort, Summe je Gespräch, Punkten in der Modellauswahl, „Mein Verbrauch“ und Spar-Hinweis; der
Lasthinweis folgt mit Stufe 4. Lokal getestet, noch auf keinem Knoten.
