# RFC-0169: Computer Players in the Workshop Hall — A Team Writes Down Its Strategy, the Hall Plays It

- **Status:** **Accepted (2026-12-29)** — D1–D10 as recommended (Jörg). Stages 0 and 1 (halle 0.32.0, flow 1.14.0, CS 1411) and stage 2 (halle 0.33.0, flow 1.15.0, CS 1414) are built, measured on `oaap-test` and in `kix` since 2026-12-29; Jörg's tests are open. Stage 3 is not built.
- **Date:** 2026-12-29
- **Authors:**
  - Jörg: the idea: computer players that take over after people have set up their machine, as a kind of simulation; training and comparing strategies.
  - Claude: facts, measurement, design, stages.
- **Depends on:** the training mode with numbered lists (halle 0.31.0, CS 1409), RFC-0166 (rules of the hall).
- **Relates to:** I-104 (workshop hall), RFC-0168 (batches).

## Summary

A team fills in a **strategy card**: which order first, which rules, when to wait for cheaper power. A **computer player** then plays exactly that card, with the same
commands and the same rules as people. It can do so in two ways:

| | What happens | What it is for |
|---|---|---|
| **Simulation** | a whole round of 15 minutes in seconds, on several lists | „Would our strategy have been better?“ |
| **Live** | it sits at a free machine and plays along | few people, still a full hall |

No AI model takes part. A computer player is an ordinary program, so it costs nothing, works without the model server, and always does the same with the same card.

## 1. Facts

Read in the code or measured on 2026-12-29 (halle 0.31.0, flow 1.13.0).

- **F1** The referee (`schiedsrichter.js`) takes its time from the message (`msg.jetzt`) if there is one. **The unchanged referee can therefore play a round against an artificial clock.**
- **F2** *Measured* with a throw-away prototype (`oaap-lab/halle/simulation_probe.js`): one round of ten intervals (15 minutes) with six computer players takes **0.6 s** on the
  development machine and **1.6 s** on `oaap-test`. The same list played twice gave the same result to the euro.
- **F3** *Measured*, 20 lists, six cards on the same list, profit after 15 minutes:

  | Card | Mean | Lowest to highest | Rounds won |
  |---|---|---|---|
  | list order, reacts after 10 s, no rules | 3562 € | 2490–4778 € | 0 |
  | list order, 10 s, both rules | 5904 € | 4462–7247 € | 0 |
  | list order, reacts after 1 s, no rules | 7296 € | 6030–8428 € | 15 |
  | highest revenue first, 10 s, both rules | 6604 € | 4827–8749 € | 1 |
  | highest profit per second first, 10 s, both rules | 6784 € | 4790–8638 € | 4 |
  | the same, but starts only in sunshine unless the next interval is no cheaper | 5568 € | 4110–7322 € | 0 |

  Three things follow. **Speed beats cleverness**, so a computer player needs a human reaction time or it wins without teaching anything. **One list proves little**: the ranges overlap widely.
  And **waiting for the sun loses** here, because the machine stands still meanwhile, which a team would hardly guess.
- **F4** The result depends on the step of the clock: with steps of 1 s instead of 0.2 s one of six values changed by 1123 €. A simulation must use the step of the real hall.
- **F5** The distributor already runs one referee per room, each with its own state. A simulation can be one more referee without a room, without MQTT and without a screen.
- **F6** All rooms share one Node-RED process. A simulation in one piece would stop every hall for 1.6 s per round.
- **F7** The demonstration (`vorfuehrung.js`) already sends commands for all teams, but follows a time table. It has no strategy and no result.
- **F8** With the same list number, a list shows its orders, weather and faults in advance to whoever plays it first.

## 2. The strategy card

Few fields, each one a decision people really take:

| Field | Values | Default |
|---|---|---|
| **Which order first?** | in list order, highest revenue, highest profit, highest profit per minute, shortest setup | in list order |
| **Rules** | „Fertig melden“, „Weitermachen“ | none |
| **Wait for cheaper power?** | never, only when cloudy (5 €), whenever the next interval is cheaper | never |
| **Reaction** | calm (15 s), normal (8 s), quick (3 s) | normal |

A card has a name and belongs to a team and a room. The team fills it in on „Mein Team“ or by a tile in the chat; the assistant may propose a card, the team confirms it.
After an attempt the hall offers **„Aus unserem letzten Versuch“**: the rules that were on, and the measured mean reaction time. The order of choice is asked, not guessed.

**What a computer player knows** is what its team could see: its own open orders, its machine, the weather with its forecast. It does not know coming orders, coming faults or
the end of the forecast. One function decides this for both ways of playing, and it has its own test.

## 3. Simulation

„**Strategie durchrechnen**“ plays the card on ten lists and shows one table: profit from, to and mean, orders finished, setup, power, machine waiting. Two cards stand side by side,
always on **the same ten lists**, with the number of lists on which each one was better. That sentence, „better on 8 of 10“, says more than a mean and needs no statistics.

- **Never the list being played.** While an attempt with list 12 runs, nobody can simulate list 12; otherwise the simulation would be the solution sheet (F8). After the attempt it is allowed, and it is the
  most instructive use: „You made 3200 €. Your own card would have made 5900 €.“
- **In slices.** The hall computes about 40 ms per tick of 200 ms, one simulation at a time, others queue. Ten rounds then take roughly a minute or two on `oaap-test` (*estimated*, to be measured in stage 0).
  Only the asking team's machine is simulated, which should be faster than F2.
- **Marked everywhere** as „Simulation“. It never counts in the ranking and never reaches the log, events, cases or the twin.

## 4. Live

The lead fills a free machine with a **computer player** and chooses one of three ready-made cards (Einsteiger, Solide, Fuchs) or the card of a team.

- It sends the same commands as people, so the referee refuses the same things. Nothing new to secure in the referee.
- Screen, ranking and log show „**Computer**“ next to the team. It is ranked, but the lead can take it out of the ranking.
- As soon as a person joins that team, the computer player stops and the person takes over the machine as it stands.
- Training only at first. Swapping, urgent orders, recall and vehicles need decisions the card does not have.

## 5. What it shows about real factories

A strategy card is what planners call a dispatching rule, and trying it out before touching the machine is what a **simulation with a digital twin** is for. The help says so in two sentences, and says as well what
the game leaves out: here the model is exact, because it is the same referee. In a real factory the model is always a simplification, and its quality decides whether the answer is worth anything.

It also continues the lesson of RFC-0166: event, rule, calculation, and only then AI. A computer player is the calculation.

## 6. How it is built

- **`spieler.js`**: one function without side effects: (what the team sees, card, own memory) → commands. Used by both ways of playing.
- **`simulation.js`**: a referee with its own state and an artificial clock, computing in slices. Random numbers outside the list are drawn from the list number, too, so that every result can be repeated.
- **App**: cards per team, comparison page, tools `strategie_lesen`, `strategie_setzen` (writes) and `strategie_durchrechnen` (reads), tiles in the chat.
- **Limits**: three cards per team, ten lists per run, one run per team at a time, results kept for the round.
- **Security**: a team reads and simulates only its own cards; the lead sees all. Whether another team's card may be copied is not asked in this RFC: it may not.

## 7. Stages

| Stage | What | Done when |
|---|---|---|
| **0** | Measure the slices on `oaap-test`: how long ten lists take, and that a running room keeps its tick | both have a number |
| **1** | Strategy card and simulation, in training only | the simulation gives the same result to the euro as the same card played live by a test with the same list |
| **2** | Computer players at free machines, in training only | one person plays against five; joining takes over cleanly |
| **3** | On demand: tournament of all cards for the end of a workshop; normal games with vehicles and swapping | decided after stage 2 |

After each stage Jörg tests.

### What stages 0 and 1 found (2026-12-29)

- **Equal to the euro.** In the test, six different cards played live and simulated give the same profit, pieces, setup, power and waiting time, on two lists with the round clock and on one without.
  Live means here: the real room code, driven with exact steps of 200 ms. A real room's timer is not that exact; stage 2 measured that case (below).
- **Time.** The first build took more than 50 s for 20 rounds on `oaap-test`. The referee was building pictures, messages and save files that nobody reads in a simulation. Without them **20 rounds take 21 s, 10 rounds
  about half of that**, still equal to the euro. While it calculates, the hall answers another team's commands in 6 ms (median), at most 76 ms; without a simulation in 2 ms.
- **Cards and results are private.** They are not in the log, other teams do not see them, the lead sees the results. Commands on cards work in the pause and after the round.
- **A waiting simulation of a list is withdrawn** when the lead starts a new attempt with that list.
- **The own reaction time** is the machine's waiting time divided by the number of starts and reports by hand. The page uses it, with the rules, as the preset for a new card.
- **Added to the card's behaviour:** an order that would not be finished before the round ends is not set up; the player does not wait for cheaper power so long that the order would miss the end.
- **Added to the result:** if two cards are close (less than 8 to 2), the hall says that it is too close to call.

### What stage 2 found (2026-12-29)

- **A real room matches the simulation.** One short order per team, one person against five computer players on `oaap-test`: profit and waiting time of all five were the same as in the simulation (93 €; waiting 1:01,
  0:09 and 0:04 minutes for the three cards). This is one order without a round clock; a full round in a real room was not compared. With the exact steps of the test, six live players match the simulation to the euro
  on two full lists.
- **Taking over.** A computer player leaves when a person joins the team, when the lead assigns a person, or when a person gives the first command. The machine keeps its order, stock and profit.
- **Mixed cards.** With the same card and the same list, two computer players play exactly the same round. The lead therefore gets three ready cards (Einsteiger, Solide, Fuchs) and "gemischt", which deals them in turn.
- **Visible as computer** at the machine, in the ranking, in the log and in the final picture. The lead can take them out of the ranking. A computer never holds the best attempt of a list and creates no cases.
- **The teams see that a computer plays, not with which card.** Only the lead sees the name of the card.
- **Load.** 36 players in six rooms: a tick takes 0.7 ms (median), 99 % under 5.9 ms on the development machine.
- **Old assignments block machines.** A room that was used before still has people in its teams, so no machine is free. The lead's page now has "Alle Zuordnungen lösen".

## 8. Decisions

**Decided 2026-12-29 (Jörg): D1–D10 as recommended.** The alternatives stay as the record of what was not chosen.

| | Question | Recommendation | Alternative and its price |
|---|---|---|---|
| **D1** | Who decides for the computer player? | **A program with a card** | an AI model: closer to a person, but slow, never the same twice, and gone when the model server is off |
| **D2** | What first? | **Simulation, then live** | live first: more to see, but it teaches less |
| **D3** | How many fields has a card? | **Four** | more: finer, but no team fills them in |
| **D4** | How fast does it react? | **Like a person, adjustable from 3 to 15 s** | at once: it always wins (F3) |
| **D5** | On how many lists does it calculate? | **Ten** | one: quicker, but mostly luck |
| **D6** | May the list being played be simulated? | **Only after the attempt** | always: gives the solution away |
| **D7** | What does it know? | **Only what the team sees** | everything: a „best possible“ mark, but unfair as an opponent |
| **D8** | Does it count in the ranking? | **Live yes, marked, can be taken out; simulation never** | never: cleaner, but no opponent |
| **D9** | Where does it calculate? | **In the hall's flow, in slices** | in a container of its own: never disturbs, but a second copy of the rules or a new part to run |
| **D10** | In which games? | **Training only at first** | all: vehicles and swapping need a much larger card |

## 9. Not in this RFC

Learning players, search for the best possible card, AI models as opponents, strategies written as code, results across tenants.

## Deutsche Zusammenfassung

**Worum es geht.** Ein Team füllt eine **Strategiekarte** aus: welchen Auftrag zuerst, welche Regeln, ob es auf billigeren Strom wartet. Ein **Computerspieler** spielt genau diese Karte, mit denselben
Befehlen und Regeln wie Menschen. Es gibt zwei Arten:
- **Simulation:** eine ganze Runde von 15 Minuten in Sekunden, auf mehreren Listen. „Wäre unsere Strategie besser gewesen?“
- **Live:** Er sitzt an einer freien Maschine und spielt mit, wenn nur wenige Menschen da sind.

Eine KI ist nicht beteiligt. Das kostet nichts, geht auch ohne Modellrechner und liefert mit derselben Karte immer dasselbe.

**Gemessen (§1).** Der vorhandene Schiedsrichter kann ohne Änderung im Zeitraffer spielen: eine Runde in 0,6 Sekunden am Entwicklungsrechner, 1,6 Sekunden auf `oaap-test`. Zwanzig Listen mit sechs
Strategien zeigen dreierlei:
- **Tempo schlägt Klugheit.** Wer nach einer statt nach zehn Sekunden reagiert, verdient etwa das Doppelte. Der Computer braucht deshalb eine menschliche Reaktionszeit.
- **Eine Liste beweist wenig.** Die Ergebnisse streuen stark, darum rechnet die Simulation immer zehn.
- **Auf Sonne warten lohnt hier nicht**, weil die Maschine so lange steht.

**Die Karte (§2).** Vier Felder: Reihenfolge, Regeln, Warten auf Strom, Reaktion. Der Computerspieler weiß nur, was sein Team sehen könnte.

**Die Simulation (§3).** Zwei Karten stehen nebeneinander, auf denselben zehn Listen: „besser auf 8 von 10“. Die gerade gespielte Liste ist gesperrt, sonst wäre die Simulation der Lösungszettel. Nach dem Versuch
ist sie erlaubt. Gerechnet wird in kleinen Portionen, damit keine Halle stockt.

**Live (§4).** Die Leitung setzt einen Computerspieler an eine freie Maschine. Er ist überall als „Computer“ gekennzeichnet. Tritt ein Mensch dem Team bei, übernimmt er die Maschine.

**Bezug zur echten Fabrik (§5).** Die Karte entspricht einer Prioritätsregel in der Planung, das Durchrechnen einer Simulation mit dem digitalen Zwilling. Im Spiel stimmt das Modell genau, in der Wirklichkeit ist es immer
eine Vereinfachung.

**Stufen (§7).** 0 Portionen messen, 1 Karte und Simulation, 2 Computerspieler live, 3 auf Wunsch Turnier und normale Spiele. Zunächst nur im Training.

**Stand 29.12.2026:** Stufen 0 bis 2 sind gebaut (Halle 0.33.0), auf `oaap-test` gemessen und in `kix`. Jörgs Tests sind offen. Simulation und Spiel stimmen im Test auf den Euro überein. Zwanzig Runden dauern dort
21 Sekunden, die Halle antwortet nebenbei weiter in Millisekunden. Liegen zwei Karten nah beieinander, sagt die Halle, dass es zu knapp ist.

**Stufe 2, live:** Die Leitung setzt Computer an alle freien Maschinen, mit den fertigen Karten Einsteiger, Solide, Fuchs oder gemischt. Ein Mensch übernimmt die Maschine beim Beitritt, beim Zuordnen oder mit dem
ersten Befehl, samt Auftrag, Lager und Gewinn. In einem echten Raum auf `oaap-test` stimmten Gewinn und Wartezeit von fünf Computerspielern mit der Simulation überein, gemessen mit einem kurzen Auftrag je Team, nicht mit
einer ganzen Runde. Neu ist auch „Alle Zuordnungen lösen“, weil Personen vom letzten Mal sonst alle Maschinen belegen.

**Entschieden am 29.12.2026 (§8), wie empfohlen:**

| | Frage | Entscheidung |
|---|---|---|
| D1 | Wer entscheidet für den Computerspieler? | ein Programm mit Karte, keine KI |
| D2 | Was zuerst? | Simulation, dann live |
| D3 | Wie viele Felder hat die Karte? | vier |
| D4 | Wie schnell reagiert er? | wie ein Mensch, 3 bis 15 Sekunden |
| D5 | Auf wie vielen Listen wird gerechnet? | zehn |
| D6 | Darf die gespielte Liste simuliert werden? | erst nach dem Versuch |
| D7 | Was weiß er? | nur, was das Team sieht |
| D8 | Zählt er in der Rangliste? | live ja, gekennzeichnet und abwählbar; Simulation nie |
| D9 | Wo wird gerechnet? | im Flow der Halle, in Portionen |
| D10 | In welchen Spielen? | zunächst nur im Training |
