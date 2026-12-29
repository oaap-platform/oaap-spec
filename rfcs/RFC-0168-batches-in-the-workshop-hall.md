# RFC-0168: Batches in the Workshop Hall — Every Report Makes a Batch, and the Batch Can Tell Its Story

- **Status:** **Accepted (2026-12-29)** — D1–D12 as recommended (Jörg), with a longer batch number that names the game (§3.5, D13). Stage 1 is built (halle 0.26.0, CS 1395) and runs on `oaap-test` and in the tenant `kix`; Jörg confirmed it on 2026-12-29. Stage 2 is built (halle 0.27.0, CS 1397), confirmed by Jörg on `oaap-test` and in `kix` since 2026-12-29. Stage 3 is built (halle 0.28.0, CS 1399), measured on `oaap-test` and in `kix` since 2026-12-29. Stage 4 is built as JSON (halle 0.29.0, node-red 0.9.0, CS 1405) and measured on `oaap-test`; in `kix` the apps are installed, passing on is not set up there; the administration shell waits for RFC-0125 stage 3.
- **Date:** 2026-12-29
- **Authors:**
  - Jörg: the idea: every reported quantity makes a new batch; it carries order, production, bill of material, input material, suppliers and use of
    resources; a case as the workflow that documents, secures or passes this on; the batch number as a digital name plate that is scanned, like the digital
    product passport; the digital twin explained with batches instead of serial numbers, as with medicines.
  - Claude: facts, design, stages, the recall as the game's core.
- **Depends on:** RFC-0166 (events of the hall, sample flow), RFC-0031 and RFC-0120 (twin), RFC-0162 (MQTT for app instances).
- **Relates to:** RFC-0125 (AAS, submodels), RFC-0152 (processes), RFC-0167 (assets and labels), RFC-0145 (share with a partner), I-104 (workshop hall).

## Summary

Today a team reports 40 pieces and a number goes up. With this RFC the report leaves something behind: **batch C-26122901-1009-02**, 40 pieces, made from two material
lots of two suppliers, with 21 kWh in cloudy weather. A scan opens its **batch passport**.

Each of three things gets the job it is good at:

| | Answers | Lives |
|---|---|---|
| **Batch** (hall, then twin) | What is it, what is it made of, how was it made? | long, also after the work is done |
| **Case** (`vorgaenge`) | What has to be done with it, who decided? | until it is closed |
| **Label** | How do I get from the thing in my hand to its record? | as long as the paper |

The game's point is the **recall**: a supplier reports a faulty lot. A team that kept batches blocks 40 pieces, a team that did not blocks everything it made. Keeping
batches costs a little each time. That is the decision real factories make.

## 1. Facts

Read in the code and the specifications on 2026-12-29 (`halle` 0.25.0, flow 1.9.0, `oaap.data.twin` 0.38) unless marked as computed.

- **F1** A run makes at most the order's limit (20–50 pieces); an order needs up to four runs. A team may report a run in parts. With the rule „Fertig melden“ the report
  happens without a person (`schiedsrichter.js`, `melden`, `wuerfle`).
- **F2** Material is a **number per machine**: 80 places, a trip brings 40. There are no kinds, no lots, no suppliers. It is used up while the machine runs. At difficulty 0 no
  material exists at all.
- **F3** The energy per piece is known for each of the 16 parts, all values invented. With „Strom und Sonne“ the weather at the start of the run is kept, too.
- **F4** An order can be swapped between teams with its quantity. A run can be stopped early. If the lead releases an order, unreported pieces are lost.
- **F5** A new round empties the hall. The game's state is one file that is written as a whole; finished orders leave the list at 40.
- **F6** *Computed:* with six fast teams a round of 45 minutes can reach several hundred batches. So they must not pile up in that file.
- **F7** The hall publishes three events and holds back everything during a demonstration. An order's number is unique only within room and round
  (`events/order-finished.json`).
- **F8** The sample flow opens one case per finished order and sets `object: {kind: "halle-auftrag", id: …}`. The case app can find cases by object.
- **F9** An app instance may write the types it contributes into the twin, singly or as a batch of up to 500 operations. Relations can carry values, for example a quantity.
  A status can have declared transitions.
- **F10** The twin's „affected“ query serves fleet objects only. **The way from a material lot to its batches must be computed by the hall.**
- **F11** Rows in the twin are never deleted by an app, only retired. Erasing is an act of the tenant administrator, object by object, with the title typed in.
- **F12** `asset_kind` (type or instance), structured submodels and the AAS door are decided or planned, **not built** (RFC-0125, stages 2 and 3).
- **F13** The hall can already draw QR codes (`qr.py`). `assets` is meant for things that stay, entered by hand or by table, and is no stock list (RFC-0167).

From outside:

- **F14** The EU's product passport may refer to a **model, a batch or an item**; the act for each product group decides (Regulation (EU) 2024/1781, Article 9). The AAS template for passport
  metadata knows the same three (RFC-0125 §1).
- **F15** For medicines, the pack's code holds product code, **serial number, batch number** and expiry date (Delegated Regulation (EU) 2016/161). So pharma works with both: the batch for making and
  recalling, the serial number for the single pack.
- **F16** Food law asks every business for one step back and one step forward: from whom, to whom (Regulation (EC) 178/2002, Article 18).

## 2. Words

| Word | Meaning |
|---|---|
| **batch** (Charge) | the pieces of one report. Number `C-<game>-<order>-<n>`, for example `C-26122901-1009-02` (§3.5) |
| **material lot** (Materialcharge) | what a supplier made in one go. Number `M-<game>-<n>`, for example `M-26122901-07` |
| **game number** (Spielnummer) | date and running number of a game, for example `26122901` |
| **where from** (Herkunft) | batch → its material lots → suppliers |
| **where used** (Verwendung) | material lot → the batches made from it |
| **run** | one start of the machine. The hall calls it „Vorgang“ |
| **case** | an entry in the app `vorgaenge`. It is called „Vorgang“, too |

The last two share a German word. In everything new, the hall's texts say „Durchlauf“ for a run where both could be meant.

## 3. The batch

### 3.1 When it comes into being

**With the report, and only with it** (F1). What is lost before the report never becomes a batch (F4). A run reported in two parts makes two batches. A swapped order keeps its batches;
each names the team that made it.

### 3.2 What it knows

| Block | Content | Source |
|---|---|---|
| **Identity** | number, part, quantity, time, room, state | report |
| **Order** | order number, planned quantity, which report of how many, rush order or not | hall |
| **Production** | machine, team **number**, start and end, setup time, faults and waits during the run, reported by hand or by rule | hall |
| **Bill of material** | per piece: one blank, 0.05 l of cooling lubricant | fixed list, invented |
| **Input material** | the material lots with the quantity from each, supplier, arrival, trip | §3.3 |
| **Resources** | kWh, weather, share of own solar power, trips, an estimate of CO₂ | hall; factors invented |
| **Cost** | setup, pieces, power | hall; internal view only |

**No names of persons**, neither here nor in an event. A team is a number.

Everything invented is marked **„Spielwert“** on the page. A CO₂ figure without that mark would be believed.

### 3.3 Material gets an origin

The quantity model stays as it is (F2). A piece of material becomes a **parts kit**: one blank and its lubricant. Only its origin is new.

- Three invented suppliers with names nobody can mistake for a real firm („Musterguss“). A supplier's lot covers **120 kits, so three trips**. It therefore usually reaches **several teams**. Without this, a recall would concern only
  one machine and there would be nothing to find out.
- Blank and lubricant come from different suppliers and have lots of their own, with different sizes. So one batch has at least two origins.
- The store is used up in the order of arrival. A batch may contain two lots of blanks, and the passport says how many pieces of each.
- At difficulty 0 there are no trips. The hall then assigns lots by quantity, as if a trip had come.
- A new round starts with full stores. They hold lots of their own, not "unknown".

### 3.4 Its state

```
gefertigt ──▶ freigegeben ──▶ ausgeliefert
    │              │                │
    └──────────────┴──▶ gesperrt ◀──┘
                          │
                          ├──▶ freigegeben   (checked, not affected)
                          └──▶ zurückgerufen
```

**The hall owns the state.** A case can record why and by whom, but the case does not switch anything by itself (§6). In stage 1 every batch is released at once; the
states begin to matter with the recall.

### 3.5 Its number

```
C - 261229 01 - 1009 - 02
    date   game  order  report
```

Jörg's correction: order numbers start again with every new game, and new games are started often. `C-1009-2` would soon exist many times.

- **The game number counts per hall app, not per room.** Order numbers repeat between rooms that play at the same time, too (F7). The first game of a day that
  makes a batch gets 01, in whichever room it runs.
- The hall app gives the number and keeps its counter, also when old games are cleared away. A number is never given twice.
- It is given with the **first batch** of a game. A round that was only rolled and thrown away uses no number.
- The date is the day the game began, in German time. A game over midnight keeps it. From the hundredth game of a day on the running number has three digits; the date always has six,
  so it stays readable without doubt.
- Material lots count within the game: `M-26122901-07`.
- In speech the short form is enough: „Charge 1009-2“ means the current game of the own room.
- Two hall apps in one tenant count separately. In the twin (stage 2) the key therefore also names the instance.

## 4. The batch passport

A page of the hall, and the same content as an answer in the chat: „Woraus besteht Charge 1009-2?“, „Welche Chargen enthalten Material M-07?“

- **Top:** number, part, quantity, state. Below, the blocks of §3.2 as short tables, and the origin as a small tree that can be tapped in both directions.
- **Two views, one switch: „Öffentlich“ and „Intern“.** Public shows part, quantity, date, material, origin, resources. Internal adds team, faults and cost. That shows the idea
  behind the product passport: not everyone sees everything. It is a **demonstration of views**: the public view
  opens for everyone signed in to the hall, the internal one for the people of that room and the lead.
- **How a scan gets there:** the code holds the address of the page with a random identifier, never the batch number itself. Sign-in as everywhere.
- **Without paper:** the hall's display can show the code of a machine's newest batch. A phone reads it from the screen.
- **On paper:** „Etikett drucken“ on the passport, one or several per sheet. The hall prints it itself (F13), because batches come by the minute and `assets` knows things that stay.
  An exhibit for the table, such as a real box with one batch, can be an asset whose target is the passport.

## 5. The recall

The lead's page *Eingreifen* gets **Rückruf auslösen**: a material lot chosen by the hall (one that has reached at least two teams) or by the lead.

1. The display and the assistants report: „Lieferant Musterguss ruft Material M-26122901-07 zurück.“
2. Each team has two minutes to block **its** affected batches: by hand, or through the chat: „Welche unserer Chargen enthalten M-07? Sperr sie.“
3. Then the hall settles: every blocked piece loses its revenue. Every affected piece **not** blocked costs three times as much, because it reached the customer.
4. The display shows per team: affected, blocked, blocked for nothing, missed.

### 5.1 Why some know more than others

If the hall wrote everything down for free, every team would find its batches with one question, and nobody would learn anything. So **each team chooses beforehand how closely it
keeps batches**:

| Keeping batches | Costs | What the team can see in a recall |
|---|---|---|
| **gar nicht** | nothing | only that it used the lot at some time: it has to block everything it made |
| **je Auftrag** | 15 € per order | which orders are affected: it blocks whole orders |
| **je Meldung** | 10 € per report | exactly the affected batches |

- The hall always keeps the full truth internally. The choice only decides **what the team is shown**, so the settlement is fair and the lead can uncover everything afterwards.
- The choice holds for what is made from then on. Nobody can buy the past.
- The amounts are tuned by simulation so that „gar nicht“ wins without a recall and loses with one (§10, stage 3). The first guess was 5 € for both.
- For lessons without a recall there is only „je Meldung“, free of charge. That is stage 1.

Suggested course: **round 1 without batches and with a recall, round 2 with the choice.** The first round hurts, the second is planned.

## 6. The case

**A case only when a person has something to do.** Not one per batch: with F6 that would be hundreds nobody reads.

| Occasion | Case | Steps |
|---|---|---|
| **Recall** | one per affected team | name the batches → block → reason → lead confirms |
| **Sample check** (option) | for every fifth batch of a room | look → release or block |
| **Handing over a batch record** (option) | on request, per order | complete? → lead approves → passed on |

- A process with steps (RFC-0152) fits better than a free case, because the steps are always the same.
- The hall reports the occasion on the bus; a flow in Node-RED or a process opens the case, as with the finished order today (F8). The case names the batch or lot as its object.
- **Blocking happens in the hall**, through its page or its tool, as the person who is signed in. The case holds the reason and the approval. So there are not two places that
  decide about the same state.
- This is the use for participants that was missing so far: they see **their team's** cases. A case reaches exactly one team through **one area per team** (`halle-team-1` to `-6`); `vorgaenge` needs no change.
- Built as a sample flow with a free case per team. The process with steps is left for when the course needs it.

## 7. The twin

From stage 2 the batches of real rounds are written into the tenant's twin as well.

| Type | Content |
|---|---|
| `HallBatch` | identity, order, production, resources (§3.2); state as declared transitions |
| `HallMaterialLot` | supplier, quantity, arrival |
| `HallPart` | the article: name, bill of material, energy per piece |

Relations: `HallBatch` **hallMadeFrom** `HallMaterialLot`, with the pieces on the relation (F9); `HallBatch` **hallIsOf** `HallPart`.

- **The names carry „Hall“** (changed while building). Type names hold for the whole node, whoever comes first owns them. A game must not take `Batch` away from a real production.
- **Two groups on a batch:** `halle.batch` is what a customer may see, `halle.production` what stays inside (team, times, faults, cost). A partner's share (RFC-0145) can name the first only.
- **The key in the twin is the record's random identifier**, not the number and not the instance (this replaces the last point of §3.5). Two halls never meet, and a renamed
  instance keeps its objects.

- **This explains type and instance.** `HallPart` is what is true for all, `HallBatch` what is true for these 40 pieces. A serial number would be a third level; the help shows it with
  medicines (F15), the game does not need it.
- **The hall leads, the twin receives.** Other apps, a flow or a partner read from the twin, not from the hall. If the twin is unavailable, the game goes on and the hall
  delivers later. The same batch delivered twice stays one object.
- **Not everything goes in.** Demonstrations never, practice rounds only if the lead ticks **„Chargen in den Zwilling“** for the room.
- **Tidying up is a gap** (F11). Retired batches disappear from lists, but the rows stay. For workshops that is bearable at first; a function "erase what this app
  wrote for this room" would be a request to the twin and is not part of this RFC.

## 8. Outward

- **One new event:** `app.halle.batch.recorded.v1` with room, team, order, batch number and quantity. Thin; details are read from the twin. A second one,
  `app.halle.recall.started.v1`, with the lot's number.
- This departs from RFC-0166 §8 ("not every run"). A run is a state, a batch is a result others may need. Both events are off until „Chargen“ is on.
- **Passing on** in stage 4: a sample flow that sends a batch record as JSON to an address the administrator has allowed. Then as an administration shell (AAS), as soon as RFC-0125 stage 3 exists. The
  twin's share with a partner (RFC-0145) can show how a customer sees only the batches delivered to them.

## 9. How it is built

- **The referee stays the only place that decides.** It creates the number and works out the material lots, because only it sees both change in the same step. In its state it
  keeps only the lots in the stores and the batches not yet confirmed (F5, F6).
- **The hall app keeps the record** in its own storage: batches, lots, use, per room and round. It confirms every entry; what is not confirmed is sent again. So
  a restart loses nothing.
- Kept per room: the last five rounds; older ones are removed from the hall's own storage.
- New tools for the assistant: read a batch, where-used of a lot (both reading), block and release (changing, with the confirmation card). Finding affected batches is **a program,
  not the model**: the model asks, the hall calculates.
- **„Chargen“ is an option per room** and part of the game profiles, off by default. Without it nothing changes for anybody, neither on the display nor in the number of tools' answers.

### 9.1 Security

- The random identifier in the code is no key. Without sign-in nothing opens, and a room's rules hold as before.
- Texts in the passport come from fixed lists and numbers. A reason written by a person stays in the case and never reaches another team's assistant.
- Blocking works only for the own team's batches, or for the lead.
- What a team may not see because it keeps no batches must not leak through another door: page, tool, log book, display and event have to give the same answer. **That is the most
  likely mistake of this design** and gets its own test for each door.

## 10. Stages

| Stage | What | Where | Done when |
|---|---|---|---|
| **0** | Measure and clarify: size and time of the state file with a full round; does the update of a productive hall with new twin types need a confirmation; how a case reaches one team; does a phone read the code from the display | `oaap-test` | each has an answer |
| **1** | Batch, material lots, passport with both views, code on the display, label, questions in the chat | hall, flow | a scan shows where a batch comes from; a lot shows all its batches across teams; the quantities add up to the piece over a whole round |
| **2** | Twin and event | hall manifest, twin types | a batch found in the twin has the same origin as in the hall; two deliveries make one object |
| **3** | Choice of keeping batches, recall, settlement, case per team | hall, sample process, help | six teams play both rounds; the settlement agrees with a calculation by hand; no door shows more than was paid for |
| **4** | Passing on, first as JSON, later as AAS; share with a partner | Node-RED sample, RFC-0125 | another system receives a complete batch record |

### What stages 0 and 1 found (2026-12-29)

| Question | Answer |
|---|---|
| Size and time of the state | A simulated round of 30 minutes with six teams on rules made 346 batches. The flow's state stayed at 94 KB, because the batches live in the app's own store and leave the flow once confirmed. |
| Do the quantities add up? | Yes, to the piece: per lot, store + running + batches = delivered, with and without vehicles. |
| Is a batch ever lost? | The flow repeats a batch until the app confirms it, also over a new round and a restart. Up to 400 wait. |
| Does the display's code reach the machine? | Yes, on `oaap-test`, for 45 seconds after a report. Read back from a screen picture, also tilted and blurred. Jörg's test on `oaap-test` passed. |
| Does the assistant understand it? | It names the new number after a report and answers where from and where used with the right numbers. It once added up by itself, wrongly; since then the hall sends the sum. |
| Do new twin types need a confirmation? | No. Asked read-only in `kix` with the platform's own rule: types a package brings itself and nobody registered yet widen nothing. The update of the productive hall then went through without one. |
| How does a case reach exactly one team? | One area per team in `vorgaenge`; its members are the team's people. An unknown area falls back to the inbox. |

Lots are kept as the hall uses them: blanks in 120, lubricant in 200 pieces. With one room only, a person without a team may look at the hall; the passport then shows the public view, in the
chat too.

### What stage 2 found (2026-12-29)

- Four batches of two teams had the same origin in the twin as in the hall, to the piece. Read from a material lot backwards, the twin names all four. Delivered twice, nothing was written.
- The delivery is written into the record in the same step as the batch, then sent and repeated until it arrives. It survives a restart and a deleted room. One refused batch does not hold up the others.
- The flow did not change: a demonstration made no batches before, either.
- Only batches from the tick onwards are sent. Earlier ones stay in the hall.
- The event `app.halle.batch.recorded.v1` is built, `app.halle.recall.started.v1` comes with stage 3.
- **The portal shows an object with raw attribute names and identifiers of its targets**, not with their titles. For explaining the twin that is hard to read. It concerns every type and belongs to
  the portal, not to the hall.

### What stage 3 found (2026-12-29)

- **The amounts.** Three simulated rounds of 15 minutes with six teams. Keeping cost a team about 150 € per order and 285 to 313 € per report. With one recall, all in all: not kept 1719 to 1959 €,
  per order 1234 to 1575 €, per report 856 to 938 €, at an average profit of 7400 to 9200 €.
- **The settlement agrees with a calculation by hand** for all three ways of keeping, also when pieces were blocked for nothing or missed. It counts once, also over a second recall.
- **One function decides who may see a batch**, and every door asks it: answer after a report, list, passport, material, labels, code at the machine, twin, event, log book. With that function switched
  off in a copy, the tests of ten doors failed; so they do check something.
- **What a team keeps per order or not at all gets no event, no code and no twin object.** The passport of the material would otherwise tell what was not paid for.
- **A lead who also plays** sees in the chat only what the team sees, on the lead's page everything. After the round the lead uncovers a game for all teams.
- **Untouched stock is swapped free of charge** when the recall starts. Otherwise a team would go on producing faulty parts it cannot avoid.
- On `oaap-test`, with the real two minutes: both teams settled to the euro, blocked batches turned `recalled` in the twin, and the case reached the team's area about five seconds after the recall.
- **Not measured:** the model's own answers in a recall. The computer that runs it did not answer; the tiles, which need no model, worked all the way.

### What stage 4 found (2026-12-29)

- **Another system received complete batch records.** On `oaap-test` four batches of two teams arrived within seconds as `oaap.halle.batch/1`, with the same article, quantity and material lots,
  to the piece, as in the hall. One had blanks from two suppliers.
- **The flow reads the twin, not the hall**, and only the group `halle.batch`. Team, room, order, faults and cost are never asked for, so they cannot leave by mistake.
- **An app cannot choose where data goes.** The platform refuses a destination in an app's own recipe, and that is right. The administration creates the destination and binds it to Node-RED's new
  need `ziel` (package 0.9.0); neither address nor credentials are in the flow.
- **A receiver that is down** was measured with the shipped nodes: refused twice, then 503, then accepted, with the same record. The flow tries for about 30 minutes. Waiting records are lost if Node-RED restarts
  meanwhile; the batch stays in the twin.
- **The sample receiver** takes records only from an app through a destination. A person cannot post one, because the gateway removes the header that names the calling app.
- **A partner's share (RFC-0145) works without new code.** Root is one article, relations `^hallIsOf` and `hallMadeFrom`, groups `halle.part`, `halle.batch`, `halle.lot`. Of 12 batches the partner saw the 2
  of that article, of 10 lots 2, no team and no cost. A foreign batch answers 404, and filtering by team finds nothing. "Only the batches delivered to them" needs a delivery, which the game does not have.
- **Not built: the administration shell (AAS).** It waits for RFC-0125 stage 3. The JSON is the hall's own format.
- **A record is a snapshot.** A later recall is not sent after it; a partner reading through a share sees it.

Each stage is useful without the next. Stage 1 changes nothing in the platform. After each stage Jörg tests before the next one starts.

## 11. Decisions

**Decided 2026-12-29 (Jörg): D1–D12 as recommended, D13 added by Jörg.** The alternatives stay as the record of what was not chosen.

| | Question | Recommendation | Alternative and its price |
|---|---|---|---|
| **D1** | Where does a batch live? | **In the hall, from stage 2 also in the twin**; the case only points to it | in the case: one place less, but the knowledge ends with the closed case |
| **D2** | What makes a batch? | **Every report** | every order: fewer, but a recall would always hit whole orders |
| **D3** | Kinds of material? | **No: one parts kit from two lots** | real kinds per part: closer to life, but new rules for store, trips and swapping |
| **D4** | A lot reaches several teams? | **Yes, three trips per lot** | one lot per trip: simpler, but no shared recall |
| **D5** | Who prints the label? | **The hall itself**; `assets` for exhibits | `assets`: one place for all labels, but it would need an interface and become a stock list |
| **D6** | Passport with a public and an internal view? | **Yes, as a demonstration, always behind the sign-in** | really public without sign-in: a decision of its own with its own limits |
| **D7** | CO₂ figure? | **Yes, marked „Spielwert“** | only kWh: nothing invented, but the example loses its best-known number |
| **D8** | Is keeping batches a choice that costs? | **Yes, from stage 3** | always free: simpler, but the recall teaches nothing |
| **D9** | When is there a case? | **Only when somebody has to act** | one per batch: Jörg's first picture, but hundreds per round |
| **D10** | Which batches go into the twin? | **Only of rooms where the lead ticks it, never demonstrations** | all: more to show, but nobody can clear it out |
| **D11** | Who switches the state? | **The hall**; the case holds reason and approval | the case: closer to a release workflow, but two places decide |
| **D12** | What first? | **Stages 0 and 1, then Jörg's test** | everything up to the recall at once: more to show, later to try |
| **D13** | How is a batch named? | **With date and game number** (Jörg, 2026-12-29) | without: numbers repeat with every new game |

## 12. Not in this RFC

Serial numbers, real supplier or CO₂ data, a legally valid product passport, electronic signatures or a validated batch record in the sense of pharma rules, expiry dates, kinds of
material, mixing or splitting batches after the report, erasing twin data by an app.

## Sources

- Regulation (EU) 2024/1781 (ecodesign, product passport): <https://eur-lex.europa.eu/eli/reg/2024/1781/oj>. Read through secondary sources only; the exact wording of Article 9 is to be checked before the help quotes it.
- Delegated Regulation (EU) 2016/161 (medicines, safety features): <https://eur-lex.europa.eu/eli/reg_del/2016/161/oj>
- Regulation (EC) No 178/2002, Article 18 (food, traceability): <https://www.legislation.gov.uk/eur/2002/178/article/18>

## Deutsche Zusammenfassung

**Worum es geht.** Heute meldet ein Team 40 Stück, und eine Zahl steigt. Künftig bleibt etwas zurück: die **Charge C-26122901-1009-02**, 40 Stück, aus zwei Materialchargen von zwei
Lieferanten, mit 21 kWh bei Wolken gefertigt. Ein Scan öffnet ihren **Chargenpass**.

**Drei Dinge, drei Aufgaben:**
- **Charge** (Halle, später auch Zwilling): was sie ist, woraus sie besteht, wie sie entstand. Sie bleibt.
- **Vorgang:** was mit ihr zu tun ist und wer entschieden hat. Er endet.
- **Etikett:** der Weg vom Gegenstand zur Auskunft.

**Die Charge (§3).** Sie entsteht mit jeder Rückmeldung. Sie kennt Auftrag, Maschine, Teamnummer, Zeiten, Stückliste, Materialchargen mit Lieferant, Strom, Wetter und eine CO₂-Schätzung.
Namen von Personen stehen nirgends. Alles Erfundene trägt den Hinweis „Spielwert“. Das Material bleibt eine Menge wie heute und bekommt nur eine Herkunft: Eine Lieferantencharge reicht für drei
Fahrten und landet deshalb meist bei mehreren Teams.

**Die Nummer (§3.5, Jörgs Vorgabe).** `C-26122901-1009-02`: Datum, laufendes Spiel des Tages, Auftrag, Rückmeldung. Die Spielnummer zählt über alle Räume der Hallen-App, weil sich Auftragsnummern
auch zwischen gleichzeitig spielenden Räumen wiederholen. Vergeben wird sie mit der ersten Charge eines Spiels und nie ein zweites Mal. Beim Sprechen genügt „Charge 1009-2“.

**Der Chargenpass (§4).** Eine Seite der Halle und dieselbe Auskunft im Chat, in beide Richtungen: „Woraus besteht diese Charge?“ und „Wo steckt dieses Material?“ (in SAP der
Chargenverwendungsnachweis). Ein Schalter zeigt „Öffentlich“ oder „Intern“, wie beim Produktpass nicht jeder alles sieht. Der Code steht auf der Hallenanzeige und lässt sich mit dem Handy
vom Bildschirm scannen, Drucken geht auch.

**Der Rückruf (§5).** Ein Lieferant ruft Material zurück. Jedes Team hat zwei Minuten, seine betroffenen Chargen zu sperren. Damit das eine echte Entscheidung wird, wählt jedes Team vorher, wie genau
es Chargen führt: gar nicht (kostet nichts, im Rückruf muss alles gesperrt werden), je Auftrag oder je Meldung (kostet jedes Mal etwas, dafür wird nur das Betroffene gesperrt). Würde die Halle
alles kostenlos mitschreiben, fände jedes Team seine Chargen mit einer Frage, und niemand lernte etwas dabei.

**Der Vorgang (§6).** Nur, wenn jemand etwas tun muss, zum Beispiel einer je betroffenem Team beim Rückruf. Nicht je Charge, das wären Hunderte in einer Runde. Gesperrt wird in der Halle,
der Vorgang hält Begründung und Freigabe fest.

**Der Zwilling (§7).** Ab Stufe 2 stehen Chargen, Materialchargen und Teile auch im Zwilling. Das Teil ist der Typ, die Charge die Ausprägung; so wird der Unterschied greifbar. Geschrieben wird nur,
wenn die Leitung es für den Raum ankreuzt, denn eine App kann im Zwilling nichts wieder löschen.

**Stufen (§10):** 0 messen und klären, 1 Charge, Chargenpass, Code und Fragen im Chat, 2 Zwilling und Ereignis, 3 Wahl der Chargenführung, Rückruf und Vorgang je Team, 4 Weitergabe an andere
Systeme, erst als JSON, später als Verwaltungsschale. Nach jeder Stufe testet Jörg. „Chargen“ ist eine Option je Raum und zunächst aus.

**Größtes Risiko:** Wer keine Chargen führt, darf das Fehlende auch über keinen anderen Weg erfahren, weder über Seite, Chat, Logbuch, Anzeige noch Ereignis. Dafür gibt es je Weg einen eigenen Test.

**Stand 29.12.2026:** Stufe 1 ist gebaut (Halle 0.26.0) und läuft auf `oaap-test` und in `kix`: 346 Chargen in einer simulierten halben Stunde, die Mengen gehen auf das Stück auf. Jörgs Test ist bestanden. Zwei Fragen aus Stufe 0 blieben: Bestätigung bei neuen Zwillingstypen (nein, nicht nötig) und wie ein Vorgang genau ein Team erreicht (ein Bereich je Team).

**Stufe 2** (Halle 0.27.0) ist gebaut, auf `oaap-test` von Jörg bestätigt und in `kix`: Kreuzt die Leitung im Raum „Chargen in den Zwilling“ an, kommt jede neue Charge mit Artikel und Materialchargen in den
Zwilling. Die Herkunft ist dort dieselbe, doppelt geliefert bleibt es ein Objekt. Die Typen heißen „Hall…“, damit ein Spiel echten Apps keinen Namen wegnimmt.

**Stufe 3** (Halle 0.28.0) ist gebaut, auf `oaap-test` gemessen und in `kix`. Jedes Team wählt, wie genau es Chargen führt: gar nicht (0 €), je Auftrag (15 €) oder je Meldung (10 €). Die Beträge sind
mit simulierten Runden abgestimmt: Ohne Rückruf gewinnt „gar nicht“, mit einem verliert es deutlich. Nach zwei Minuten rechnet die Halle ab; Betroffenes, das nicht gesperrt ist, kostet das Dreifache.
Eine einzige Stelle entscheidet, was ein Team sehen darf, und jeder Weg dorthin hat seinen Test. Je betroffenem Team entsteht auf Wunsch ein Vorgang in dessen eigenem Bereich. Offen: die Antworten der KI im
Rückruf, weil der Modellrechner nicht erreichbar war.

**Entschieden am 29.12.2026 (§11), wie empfohlen:**

| | Frage | Entscheidung |
|---|---|---|
| D1 | Wo lebt die Charge? | in der Halle, ab Stufe 2 auch im Zwilling; der Vorgang verweist nur |
| D2 | Was erzeugt eine Charge? | jede Rückmeldung |
| D3 | Materialarten einführen? | nein, ein Teilesatz aus zwei Materialchargen |
| D4 | Eine Materialcharge bei mehreren Teams? | ja, drei Fahrten je Charge |
| D5 | Wer druckt das Etikett? | die Halle; Assets nur für Ausstellungsstücke |
| D6 | Öffentliche und interne Sicht? | ja, zur Anschauung, immer mit Anmeldung |
| D7 | CO₂-Wert zeigen? | ja, als „Spielwert“ gekennzeichnet |
| D8 | Kostet Chargenführung etwas? | ja, ab Stufe 3 und nach Wahl des Teams |
| D9 | Wann entsteht ein Vorgang? | nur, wenn jemand handeln muss |
| D10 | Was kommt in den Zwilling? | nur Räume, für die die Leitung es ankreuzt, nie Vorführungen |
| D11 | Wer ändert den Zustand einer Charge? | die Halle; der Vorgang hält Begründung und Freigabe |
| D12 | Womit anfangen? | Stufen 0 und 1, dann Jörgs Test |
| D13 | Wie heißt eine Charge? | mit Datum und Spielnummer (Jörg) |

**Stufe 4** (Halle 0.29.0, Node-RED 0.9.0) ist als JSON gebaut und auf `oaap-test` gemessen: Ein Flow liest den öffentlichen Teil jeder Charge aus dem Zwilling und schickt ihn an ein Ziel, das nur die
Verwaltung festlegt. Ein Beispiel-Empfänger spielt den Kunden. Auch die Freigabe für Partner geht ohne neuen Code: Ein Kunde sieht nur die Chargen seines Artikels. Offen ist die Verwaltungsschale (AAS),
weil der Zwilling sie noch nicht ausgibt.
