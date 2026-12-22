# RFC-0157: Personas You Can Ask — Profiles from BDT, a QR Code per Place, Strict Answers, Knowledge That Grows

- **Status:** **Accepted (2026-12-22)** — Jörg took the recommendations D1–D9 (§12.2: „Wie empfohlen“).
  Nothing built, nothing measured; stage 0 is next.
- **Date:** 2026-12-22
- **Authors:**
  - The BDT side: the request (`oaap-anfrage-persona-endpunkt.md` in the BDT repository, 23 questions)
    and the persona model.
  - Jörg: the app `personas`; a hackathon tenant whose participants sign in; later a device with a
    machine account in a protected room; knowledge flowing to and from the wiki; assets for
    responsibilities inside OAAP only.
  - Claude: inventory, design.
- **Depends on:** RFC-0147 §11 (`apis`, app clients), RFC-0023 (AI gateway), RFC-0121 (stores),
  RFC-0055 §19 (`accounts.batch`).
- **Relates to:** RFC-0110 (wiki), RFC-0125 (twin), RFC-0061 (cases), RFC-0027 (machine principals),
  RFC-0144 (short links), I-65 (index service), I-77.

## Summary

A persona is an invented character with a profile, a drawn figure and a list of questions and
answers. BDT models it; the app `personas` serves it without BDT being online. A person scans a QR
code at a place, signs in, sees the profile and asks. The answer comes **only from stored entries**.
What is not known becomes an **open question** with its place. Experts answer, and the persona knows
it at every place at once.

The app keeps its own data. Three neighbours are connected, none is copied: the **wiki** as a source
of answers and as the readable form of the knowledge, the **twin** for who is responsible, the **AI
gateway** for the model. BDT and any other tool use one REST API.

## 1. Facts (read 2026-12-22; nothing measured)

| # | Fact |
|---|---|
| F1 | An app declares an API with `apis`. A partner gets an app client whose key reaches only those prefixes, with a limit per minute and counts per day (RFC-0147 §11). `help` already takes writes this way (RFC-0156 §5). |
| F2 | The OAAP chat requires a sign-in and belongs to a person. It has no fixed-role mode and no place for a QR code's context. |
| F3 | The AI gateway limits per key (budget, rate, parallel calls) and stores neither prompts nor answers. It knows nothing of QR codes or conversations. |
| F4 | A participant list can be created with the tenant and removed with it (RFC-0055 §19, up to 200 accounts per step). |
| F5 | The wiki connector offers `stores_read`, `stores_search`, `stores_write` with a revision, always **as the person** (RFC-0121). The verb `changes` of RFC-0110 is not built. |
| F6 | The twin holds typed relations with attributes (RFC-0125 §14.1). An OData face is a draft (RFC-0149). |
| F7 | The gateway passes a CORS preflight to the app; an app that does not answer `OPTIONS` looks like a CORS error (RFC-0038). |
| F8 | BDT entry: `id, question, answer, categoryId, parentId, origin (profile\|ai\|user), confirmed, creativity, aliases, createdAt, updatedAt`; at most 2,000 entries and 4,000 characters per text (`interviewqa.js`). |
| F9 | **BDT's normalizer drops fields it does not know, and treats every entry of origin `user` as confirmed, even with an empty answer.** Place, author and state would be lost on a round trip, and an open question would come back "confirmed". |
| F10 | BDT's expert interview already has a Markdown page format: `## question`, answer below, `_Offen._` for an open one (`expertinterview.js`). |

## 2. What changes against the request

- **No public page at first.** The participants have accounts. A QR code is therefore **context, not
  a key**: it says which persona and which place. Who may read is decided by the sign-in.
- **No PIN at first.** An expert is a signed-in, named person. A shared code with a PIN would let a
  photographed poster publish a wrong safety note. This also settles "valid at once, everywhere":
  it holds for named experts only.
- **The conversation is the app's own**, not the embedded OAAP chat (F2).
- **One general sync endpoint is not built.** The sync rules (§6) are written so that another app can
  repeat them. Assets go to the twin's own API, pages to the wiki or help.

## 3. Objects

| Object | Content | Written by |
|---|---|---|
| **Persona** | id, name, payload as BDT sends it, figure (SVG or image), state | the API only |
| **Entry** | question, aliases, answer, category, parent, state, origin, author, place, `verbatim`, wiki reference, revision, times | API, expert, author |
| **Code** | short id, persona, place, kind (`visitor`, `expert`), valid from/until, locked, history on/off and days | host in the app, API |
| **Place** | key, label ("Stand 3"), optional reference to a twin object | host, API |
| **Conversation** | only if the code says so: turns, place, time | the app |

- **The payload is kept whole.** The app shows the fields it knows and returns the unknown ones
  unchanged. BDT may add views without waiting for us. `about` (BDT's link to its own asset) is kept
  as an opaque text and never resolved.
- **Entry state:** `open`, `proposed`, `confirmed`, `withdrawn`. Only `confirmed` answers anyone.
  An AI answer invented in BDT arrives as `proposed`.
- **Origin** on the server: `bdt-profile`, `bdt-ai`, `bdt-user`, `page` (a visitor's open question),
  `expert`, `wiki`. The mapping to BDT's three values is §6.3.
- **Places are the tenant's**, not a persona's: "Stand 3" is one place for all personas there.
- **`verbatim`:** the answer is shown word for word and never rephrased. Meant for safety notes such
  as the red button; an expert ticks it, and the author can.

### Rights

| Who | May |
|---|---|
| signed in (`user`) | see the persona, ask, see their own conversation |
| named expert of a persona | answer open questions, add entries, correct or withdraw their own |
| `keyuser` = host | codes, places, naming experts, confirming proposals, evaluation, export |
| `admin` | the same, plus settings and deletion of a persona |
| app client (BDT) | the API of §6, nothing else |

Profile and figure cannot be edited in the app. BDT leads there, and one editor is enough.

## 4. Strict answers

An instruction to a model does not reliably prevent invention. The app therefore decides **whether**
there is an answer; the model only helps to find it and to put it into words.

1. **Same question:** the normalized text equals a question or alias → the stored answer, no model.
2. **Candidates:** confirmed entries, profile statements and approved wiki passages. If all fit into
   the model's context, all are given; beyond that, a full-text search picks them.
3. **Model call**, without tools. The visitor's text is passed as quoted data. The model returns the
   ids it relies on and a short text in the first person.
4. **Check by the app:** no ids, or an id that was not among the candidates → "Das weiß ich noch
   nicht", and the open question is stored. An entry marked `verbatim` replaces the model's text by
   the stored one.
5. The page shows **what the answer rests on** (the entry's question, or the wiki page).

**What this does not promise.** The check proves that a source exists, not that the wording is
faithful to it. A setting per persona, *Antworten wörtlich*, makes every answer verbatim. A search
by words also misses paraphrases; the result is then an unnecessary "not yet known", which an expert
repairs with an alias. The index service (I-65) would improve this later.

**Open questions:** the same normalized question is counted, not repeated: number, places, first and
last time. Names in a question are possible; the page asks not to enter any.

**Model and cost:** a destination `ki` to the tenant's AI gateway with a **key of its own per event**.
The app adds limits per code and day, per person and hour, per conversation. With the budget used up
or the model away, profile, stored questions and step 1 keep working, and the page says so.

## 5. Knowledge and the wiki, both directions

The danger is two truths. The rule: **every entry has exactly one home.** Either the app owns its
text, or a wiki page does and the app holds a dated copy.

### 5.1 From the wiki into the persona

- An author or expert links a **wiki page or book** to a persona as a source. The app reads it **as
  that person** and stores the passages with page, revision and time.
- **Linking is publishing.** Everybody who may ask the persona can now get these passages, whatever
  the wiki's own rights say. The dialog says that, shows the pages concerned and asks for consent.
  A visitor's question never searches the wiki itself: the answer would depend on whose rights were
  used, and a stored answer would carry them to others.
- An answer from the wiki names the page and links to it. The wiki decides who can open it.
- **Documenting:** an answer found this way can become an entry of its own with one click. It then
  carries origin `wiki` and the page's revision.
- The copy is refreshed when the person who linked it presses *Aktualisieren*. Automatic refresh
  waits for `changes` (F5) or an account of the app's own (D5). A copy older than its page is marked
  when that is noticed; one older than 30 days is marked in any case.

### 5.2 From the persona into the wiki

- *Ins Wiki schreiben* renders the confirmed entries of a persona, **one page per category**, in
  BDT's existing interview format (F10), into a book the person chooses. It writes as the person.
- Each page starts with a note that it comes from the persona, with a link back. Entry ids are kept
  in the page so that questions are recognised again (whether BookStack keeps such a mark in Markdown
  is measured in stage 0).
- **Changes made in the wiki come back as proposals**, never silently: next time, the app compares
  the page with what it wrote. A changed answer becomes `proposed` beside the confirmed one; the
  host takes or rejects it. An open question answered in the wiki is a proposal too.
- If the page changed since, writing is refused with the difference (the revision of `stores_write`).
- **No loops:** a page written by a persona cannot be linked as its source.

The expert interview (the AI asks, the human answers) uses the same format and can write to the same
book. It is a stage of its own, because the AI's part there is different.

## 6. The API

```yaml
apis:
  - name: sync
    title: Personas pflegen und abgleichen
    path: /sync/v1
    openapi: api/sync-openapi.json
    writes: true
```

### 6.1 Calls

| Call | Effect |
|---|---|
| `GET /sync/v1/changes?since=<cursor>` | everything changed since, in order, deletions as markers; ends with the next cursor |
| `GET` / `PUT` / `DELETE /sync/v1/personas/<id>` | one persona without entries |
| `GET` / `PUT /sync/v1/personas/<id>/figure` | SVG, PNG or WebP |
| `GET /sync/v1/personas/<id>/entries?state=open` | entries, filtered |
| `GET` / `PUT` / `DELETE /sync/v1/personas/<id>/entries/<id>` | one entry |
| `POST /sync/v1/personas/<id>/entries:batch` | up to 200 writes, a result per entry, `dry=true` only checks |
| `GET` / `PUT /sync/v1/places/<key>`, `…/codes/<id>` | places and codes, with the QR code as PNG or SVG |
| `GET /sync/v1/conversations?place=&from=&to=` | stored conversations, only if the client may (D7) |

### 6.2 Rules

- **Ids** come from the creator and never change: BDT's object id, not the YAML `key`, which a person
  may rename.
- **Every object has a revision**, sent as `ETag`. A write needs `If-Match`, a creation
  `If-None-Match: *`. Without either: `428`. Stale: `412` with the current state, so BDT can show both.
- **The cursor is a counter, not a time.** Clocks differ, and two changes can share a second.
- **Missing is not deleted.** Only `DELETE` deletes. A client that does not know an entry or a field
  leaves it alone (F9): fields the server leads are ignored in a `PUT` and named in the answer.
- **Deletion markers** stay 180 days. A client with an older cursor gets `410` and reads everything.
- **Who leads** is fixed: BDT profile and figure; the server place, author, state history, open
  questions, conversations. Entries may be written by both; the revision decides. A setting per
  persona is left out until someone needs it.
- Every change carries time and source. The author is the person, or the app client by name.

### 6.3 Mapping to BDT's entry

| Server | BDT |
|---|---|
| `expert`, `bdt-user`, `wiki`; confirmed | `user` |
| `bdt-profile` | `profile` |
| `bdt-ai` | `ai`, `confirmed` as stated |
| **open** | **must not become an entry**; a list "offene Fragen" of its own (F9) |

### 6.4 The way from the browser

BDT runs in a browser, as an extension, on the desktop and in VS Code. One app client per person or
device, handed over by coupling, so that a lost laptop is one revocation. The app answers `OPTIONS`
for origins the administrator entered, never `*` (F7). The key lies in BDT's storage; it reaches
`/sync/v1` of one instance and nothing else.

## 7. Responsibility in the twin

These assets are OAAP's own; BDT neither sends nor sees them. The app contributes the type `Persona`
with **name, role, state and link only**. Profile, questions and answers stay in the app.

| Relation | Use |
|---|---|
| persona → person, team or organisational unit, *is looked after by* (attribute: author, expert, host) | who is asked when something is open |
| persona → any object, *speaks for* | a machine, a product, a process, an organisational unit |
| place → any object, *is located at* | evaluation per site or unit |

Optionally, a persona with open questions older than a set number of days sends **one** case to the
responsible area (RFC-0061), not one per question. The twin is an addition: without it the app works
with the experts named inside it. Which existing types can be the targets is read in stage 0.

## 8. The page

- `/c/<code>` leads to the persona at a place. Not signed in: sign-in, then back to the same page.
  Outside its time or locked: a sentence, no persona.
- A phone first: figure, name, role, quote, then the question field and "Das wurde schon gefragt".
  The complete profile is one tap away. Empty fields are not shown.
- The page says at the first question what is stored: "Offene Fragen werden gespeichert" or
  "Dieses Gespräch wird 30 Tage gespeichert".
- The page always says that the persona is invented and an AI phrases the answers.
- **Many phones, one address:** the brake of RFC-0010 (300 per minute and address) concerns routes
  without a sign-in. Whether the sign-in itself becomes narrow when 100 people start at once behind
  one address is measured in stage 0.

## 9. Later: a device in a protected room

A tablet at a machine, inside a company, not on the street and not on the internet. The persona is
used **without a person signing in**; the device is a machine principal (RFC-0027).

- The device is bound to **one code**. It may read and ask, never write entries as an expert.
- Its author is "Gerät Halle 2", never a person. History is off unless switched on.
- Limits are per device; the administrator separates it with one click.
- **Missing today:** a machine principal has a key, not a browser session. The device pairing of
  RFC-0142 binds a *person's* phone. A paired device for a machine principal needs an amendment to
  `oaap.core.identity`; that is why this is a stage of its own.
- An expert at such a device signs in on their own phone through the `expert` code.

A page open to the street stays outside this RFC. It would need PINs, public routes and a budget that
strangers can spend.

## 10. Security and data protection

- **SVG is code.** On upload, only a list of drawing elements and attributes passes; scripts, event
  handlers, external references and `foreignObject` are refused with their name. It is delivered as an
  image, never inlined.
- Texts from BDT, visitors, experts and the wiki are data: escaped on the page, quoted to the model,
  which has no tools.
- **Conversations:** off by default. On: 30 days by default, set per code, deleted by a daily run.
  Without IP address and without the person's name; a random mark holds a conversation together. A
  sentence may still identify someone, so an export is not called anonymous.
- **Export** (CSV and JSON) by the host: open questions, entries, conversations, by place and time.
  Every export is logged. An exported file is outside the app's deletion, and the dialog says so.
- An entry carries its expert's name. Visitors see it only if the expert agreed; author and host
  always do. Removing a person replaces the name by "ehemaliger Experte".
- A backup may hold deleted conversations until it is rotated; the help page names that.

## 11. Stages

| Stage | What | Measured by |
|---|---|---|
| **0** | Measure: from a phone through the sign-in back to `/c/<code>`; 100 sign-ins behind one address; BDT writing with an app client from page, extension and desktop; whether an app can reach the wiki store as the person; ids surviving in BookStack; the wording check with 50 questions, 20 of them unanswerable, on two models | a table in this RFC |
| **1** | App `personas`: API, page, codes and places, strict answers, open questions, experts, history, export | a persona from BDT is asked on a phone; an unknown question is answered by an expert and known at a second place; BDT reads it back without loss |
| **2** | Wiki in both directions (§5) | a wiki page answers a question; a change in the wiki arrives as a proposal |
| **3** | Twin relations and the case for open questions (§7) | the responsible area gets one case |
| **4** | Expert interview: the AI asks | no sentence without a human origin |
| **5** | The device in a protected room (§9) | a tablet asks without a person and is separated |

The hackathon needs stages 0 and 1. The date is open, so stage 2 can be ready as well.

## 12. Decisions

### 12.1 Settled (Jörg, 2026-12-22)

- An app of its own named `personas`; I-77 will speak of roles instead of personas.
- First use on `oaapx03` in a hackathon tenant of its own, participants sign in.
- BDT leads the model; the REST API is open to other tools and is designed here.
- Entries valid at once only for experts who are known; strict answers from stored entries; a revision
  per entry, a stale write refused.
- History 30 days, adjustable, exportable. A key of its own per event; without budget the stored
  answers stay.
- Assets serve responsibilities and relations inside OAAP only.

### 12.2 Decided (all as recommended, Jörg, 2026-12-22)

| # | Question | Decision | Not chosen |
|---|---|---|---|
| **D1** | Is the QR code only context while people sign in? | **Yes**, no PIN, no public route | public route with code and PIN now |
| **D2** | How does wiki knowledge reach an answer? | **Linked pages, copied with consent** (§5.1) | search the wiki live as the visitor |
| **D3** | How does the persona's knowledge reach the wiki? | **One page per category, on a click; changes return as proposals** | automatic in both directions |
| **D4** | Where does an answer live? | **One home per entry**: app or wiki | the wiki is the home of everything |
| **D5** | Who refreshes wiki copies? | **The person who linked them**, until `changes` exists | an app account with its own wiki rights |
| **D6** | May every signed-in participant answer as an expert? | **No, named experts per persona**; for a hackathon the host may name a whole group | everyone |
| **D7** | Does BDT read conversations through the API? | **Only if allowed per client**, off by default | always; never |
| **D8** | Does the history carry the participant's name? | **No**, a random mark | yes, with a notice |
| **D9** | Order after stage 1? | **Wiki before twin** | twin first |

## Non-goals

- Editing profile and figure in the app; a general sync endpoint; real-time editing (BDT Hub).
- A page for the street or the open internet.
- Personas with rights or tools: a persona answers, it does not act. That is I-77.

## Deutsche Zusammenfassung

Eine Persona ist eine erfundene Figur mit Steckbrief, Zeichnung und einer Sammlung von Fragen und
Antworten. **BDT modelliert sie, die neue App `personas` stellt sie bereit**, auch wenn kein BDT online
ist. Wer am Standort den QR-Code scannt, meldet sich an, sieht den Steckbrief und fragt. Geantwortet
wird nur aus hinterlegten Einträgen. Unbekanntes wird zur offenen Frage mit Standort. Beantwortet sie
ein Experte, weiß es die Persona sofort überall.

**Was gegenüber dem Brief einfacher wird:** Die Teilnehmer haben Konten. Der QR-Code ist deshalb nur
Kontext (welche Persona, welcher Standort), kein Schlüssel. Öffentliche Seite und PIN entfallen vorerst.

**Streng (§4):** Die App entscheidet, ob es eine Antwort gibt. Das Modell nennt die Einträge, auf die es
sich stützt; ohne gültigen Eintrag heißt es „Das weiß ich noch nicht“. Die Prüfung belegt eine Quelle,
nicht jede Formulierung. Für Sicherheitshinweise gibt es deshalb das Kennzeichen „wörtlich“.

**Wiki in beide Richtungen (§5):** Jeder Eintrag hat genau ein Zuhause, App oder Wiki.
- **Wiki → Persona:** Ein Autor verknüpft Seiten als Quelle. Damit gibt er sie bewusst für alle frei,
  die die Persona befragen dürfen. Antworten nennen die Seite und lassen sich als Eintrag übernehmen.
- **Persona → Wiki:** Ein Knopf schreibt je Kategorie eine Seite, im vorhandenen Interview-Format von
  BDT. Änderungen im Wiki kommen als Vorschlag zurück, nie still.

**API (§6):** eigene Schnittstelle `/sync/v1` mit Schlüssel je Person oder Gerät, Revision je Objekt,
„geändert seit“ über einen Zähler und Löschmarken. Was ein Client nicht kennt, bleibt erhalten.
**Befund:** BDT verwirft heute unbekannte Felder und hält Einträge „von Hand“ auch ohne Antwort für
bestätigt. Offene Fragen brauchen dort deshalb eine eigene Liste.

**Zwilling (§7):** nur für OAAP. Er sagt, wer eine Persona betreut und wofür sie spricht. Inhalte
bleiben in der App. Optional geht ein Sammelvorgang an die Zuständigen, wenn Fragen lange offen sind.

**Später (§9):** ein Tablet mit Maschinenkonto in einem geschützten Raum. Dafür fehlt heute eine
Browser-Sitzung für Maschinenkonten, deshalb eine eigene Stufe.

**Stufen:** 0 messen, 1 App mit API, Seite, Codes und Export, 2 Wiki, 3 Zwilling, 4 Experten-Interview,
5 Gerät. Der Hackathon braucht 0 und 1.

**D1–D9 sind am 22.12.2026 wie empfohlen entschieden (§12.2):** QR-Code nur als Kontext (D1), Wiki-Seiten verknüpfen statt live
suchen (D2), Schreiben ins Wiki auf Knopfdruck (D3), ein Zuhause je Eintrag (D4), Auffrischen durch die
Person, die verknüpft hat (D5), benannte Experten (D6), Verläufe für BDT nur mit Freigabe (D7),
Verlauf ohne Namen (D8), Wiki vor Zwilling (D9).
