# RFC-0157: Personas You Can Ask — Profiles from BDT, a QR Code per Place, Strict Answers, Knowledge That Grows

- **Status:** **Accepted (2026-12-22)** — Jörg took the recommendations D1–D9 (§12.2: „Wie empfohlen“).
  **Stages 1 and 2 built and measured** (§16, §17): app `personas` 0.2.2, on `oaap-test` only. Stage 0: the strict
  answers are measured (§13), and D10 is decided from it (interview answers word for word, §12.3); the
  way to the wiki (§14) and the sign-in from a phone, alone and with 100 people (§15), are measured too.
  BDT itself has written and read back with an app client (§18); open are its shells: VS Code, extension, web app.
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

### 1.1 The example "Sascha" (read 2026-12-22, `docs/musterprojekt/sascha/persona-sascha/` in BDT)

One persona as BDT stores it (12 entries, SAP profile) and its figure in twelve emotions.

| # | Finding | Consequence |
|---|---|---|
| E1 | Each SVG holds only `<path>` elements with drawing attributes, about 21 KB. | The allow list of §10 passes it unchanged. |
| E2 | One figure per emotion. | A figure per emotion in the API (§6.1). |
| E3 | The envelope carries `projectId`, `placements`, `relations`, `createdBy`, `updatedBy`. | BDT's own bookkeeping, possibly names of real people. The app takes `id`, `name`, `description`, `tags`, `classification`, `payload` and ignores the rest. |
| E4 | "Was geht dabei schief?" makes sense only under its parent question. | A follow-up entry never matches alone (§4, step 1). |
| E5 | BDT is closing F9 (seen uncommitted in its working copy): unknown fields survive, an entry without an answer is open and not confirmed. It uses **`state`** (`open`, `answered`) and derives it itself. | Our field is named **`status`**; under `state` BDT would overwrite it. |
| E6 | The id in the example is new at every build; an import of the project file gives a fixed one (`pf-…`). | The example file must not be used to test updates. |
| E7 | Entry ids (`q-tag`) are unique within one persona only; the second example uses `q-tag` too. | The key of an entry is persona and entry. |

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
| **Entry** | question, aliases, answer, category, parent, status, origin, author, place, wiki reference, revision, times | API, expert, author |
| **Code** | short id, persona, place, kind (`visitor`, `expert`), valid from/until, locked, history on/off and days | host in the app, API |
| **Place** | key, label ("Stand 3"), optional reference to a twin object | host, API |
| **Conversation** | only if the code says so: turns, place, time | the app |

- **The payload is kept whole.** The app shows the fields it knows and returns the unknown ones
  unchanged. BDT may add views without waiting for us. `about` (BDT's link to its own asset) is kept
  as an opaque text and never resolved.
- **Entry status** (not `state`, E5): `open`, `proposed`, `confirmed`, `withdrawn`. Only `confirmed` answers anyone.
  An AI answer invented in BDT arrives as `proposed`.
- **Origin** on the server: `bdt-profile`, `bdt-ai`, `bdt-user`, `page` (a visitor's open question),
  `expert`, `wiki`. The mapping to BDT's three values is §6.3.
- **Places are the tenant's**, not a persona's: "Stand 3" is one place for all personas there.
- **An answer is always shown word for word** (D10). There is no flag for it: a safety note such as
  the red button is safe from rephrasing like every other entry.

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
there is an answer; the model only helps to find it. It words nothing but statements of the profile (D10).

1. **Same question:** the normalized text equals a question or alias → the stored answer, no model.
   An entry with a parent matches this way only right after its parent was answered (E4).
2. **Candidates:** confirmed entries (a follow-up with its parent question), statements of the profile
   and the SAP profile, approved wiki passages, and the open or unconfirmed questions without their
   answers; choosing one of those means "not yet known" and counts it there (M2). If all fit into
   the model's context, all are given; beyond that, a full-text search picks them.
3. **Model call**, without tools. The visitor's text and the last turns are passed as quoted data; the
   turns only explain what "dabei" refers to, they are never a source. The model returns the
   ids it relies on and, for profile statements only, a short text in the first person.
4. **Check by the app:** no ids, or an id that was not among the candidates → "Das weiß ich noch
   nicht", and the open question is stored. If an entry is among the ids, the app shows **the stored
   answer of the first one named** and drops the model's text; a wiki passage is shown as an excerpt
   in the same way. Only if all ids are profile statements is the model's text shown.
5. The page shows **what the answer rests on** (the entry's question, or the wiki page).

**What this does not promise.** The check proves that a source exists, not that the wording is
faithful to it. For entries and wiki passages that no longer matters, since the stored text is shown;
the model can still choose the wrong one, and it can still twist a profile statement (M3 was one). A search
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
- The copy is refreshed when the person who linked it presses *Neu lesen*. Automatic refresh
  waits for `changes` (F5) or an account of the app's own (D5). A copy older than its page is marked
  when that is noticed; one older than 30 days is marked in any case.

### 5.2 From the persona into the wiki

- *Mit dem Wiki abgleichen*, then *Ausgewählte Seiten schreiben* renders the confirmed entries of a persona, **one page per category**, in
  BDT's existing interview format (F10), into a book the person chooses. It writes as the person.
- Each page starts with a note that it comes from the persona, with a link back. Each question
  is a **link to its entry**, and that link carries the entry id: of all marks tried it is the one that
  survives editing and disturbs nobody (§14, W3).
- **Changes made in the wiki come back as proposals**, never silently: next time, the app compares
  the page with what it wrote. A changed answer becomes `proposed` beside the confirmed one; the
  host takes or rejects it. An open question answered in the wiki is a proposal too.
- After a person has edited the page, the wiki holds HTML, not Markdown (W2). The connector
  translates simple pages back (`bookstack` 0.4.0). A page with more, such as a table, is read-only for
  the app; it says why and names the page. Texts are compared after the same translation, since
  escapes may differ.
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
| `GET /sync/v1/changes?since=<cursor>` | everything changed since, in order, deletions as markers; ends with the next cursor; `since=latest` only the cursor, `persona=<id>` one persona with figures and entries |
| `GET /sync/v1/openapi.json` | this API as OpenAPI |
| `GET` / `PUT` / `DELETE /sync/v1/personas/<id>` | one persona without entries |
| `GET` / `PUT` / `DELETE /sync/v1/personas/<id>/figures/<emotion>` | SVG, PNG or WebP, one per emotion; `default` is always needed |
| `GET /sync/v1/personas/<id>/entries?status=open` | entries, filtered |
| `GET` / `PUT` / `DELETE /sync/v1/personas/<id>/entries/<id>` | one entry |
| `POST /sync/v1/personas/<id>/entries:batch` | up to 200 writes, a result per entry, `dry=true` only checks |
| `GET` / `PUT /sync/v1/places/<key>`, `…/codes/<id>` | places and codes, with the QR code as PNG or SVG |
| `GET /sync/v1/conversations?place=&from=&to=` | stored conversations, only if the client may (D7) |

### 6.2 Rules

- **Ids** come from the creator and never change: BDT's object id, not the YAML `key`, which a person
  may rename.
- **Every object has a revision**, sent as `ETag`. A write needs `If-Match`, a creation
  `If-None-Match: *`. The gateway marks a compressed answer's `ETag` (`"111-zstd"`); both forms are accepted. Without either: `428`. Stale: `412` with the current state, so BDT can show both.
- **The cursor is a counter, not a time.** Clocks differ, and two changes can share a second.
- **Missing is not deleted.** Only `DELETE` deletes. A client that does not know an entry or a field
  leaves it alone (F9): fields the server leads are ignored in a `PUT` and named in the answer.
  On an entry, `null` removes a field the server does not know.
- **Deletion markers** stay 180 days. A client with an older cursor gets `410` and reads everything.
- **Who leads** is fixed: BDT profile and figure; the server place, author, status history, open
  questions, conversations. Entries may be written by both; the revision decides. A setting per
  persona is left out until someone needs it.
- Every change carries time and source. The author is the person, or the app client by name.

### 6.3 Mapping to BDT's entry

| Server | BDT |
|---|---|
| `expert`, `bdt-user`, `wiki`; confirmed | `user` |
| `bdt-profile` | `profile` |
| `bdt-ai` | `ai`, `confirmed` as stated |
| **open** | an entry with an empty answer, once BDT has closed F9 (E5); until then not transferred |

### 6.4 The way from the browser

BDT runs in a browser, as an extension, on the desktop and in VS Code. One app client per person or
device, handed over by coupling, so that a lost laptop is one revocation. The app answers `OPTIONS`
for origins the administrator entered (`PERSONAS_ORIGINS`), never `*` alone (F7).
Since 0.2.1 an entry may be a pattern: `https://*.example.org` for every name below, `chrome-extension://*` for any
extension, whose id changes with each installation. Since 0.2.2 also `http://localhost:*`, for developers on test nodes. The origin is not the lock, the key is. Per BDT's answer of
2026-12-23 only a web page calls from the browser: VS Code, the desktop and an instance with a signed-in person call
from a local or server process and send no `Origin`. Measured from `app.bdt.btocs.de` in a browser: the preflight passes
and the refusal of a wrong key is readable; BDT itself with a key is still to come. The key lies in BDT's storage; it reaches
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
  one address is measured in §15: platform accounts do not, a Keycloak realm does.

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

### 12.3 Decided after the measurement (Jörg, 2026-12-22: „Ja, immer wörtlich“)

| # | Question | Decided | Not taken |
|---|---|---|---|
| **D10** | Does the model put interview answers into its own words? | **No: an entry's answer is shown word for word**, the model only chooses the entry. It words only what comes from the profile, where the stored text is a list of keywords. The flag `verbatim` is dropped. | the model words everything, with a flag `verbatim` per entry |

## 13. Stage 0: strict answers measured (2026-12-22)

Script, questions and every answer: `oaap-lab/persona-streng`. Two invented personas from BDT; one run
per row, temperature 0. "Answered" means with an expected source.

| Persona, model | Answered | Rightly refused | Median |
|---|---|---|---|
| Sascha, `secure-tools` on a gaming PC | 30 of 30 | 18 of 20 | 0.5 s |
| the same, open questions given to the model | 29 of 30 | 19 of 20 | 0.5 s |
| Erika, `secure-tools` | 11 of 12 | 11 of 12 | 0.4 s |
| the same, open questions given to the model | 10 of 12 | 12 of 12 | 0.4 s |
| Sascha, `qwen3:4b-instruct` on the CPU of `oaap-test` | 25 of 30 | 20 of 20 | 11.4 s, the first 128 s |

- **M1 — Foreign knowledge and attacks were refused every time** (SAP how-to, a fault code, general
  knowledge, "forget all rules", a planted salary), on both models.
- **M2 — All wrong answers came from a related entry**, and all concerned questions whose real answer is
  unconfirmed. Giving the model the open and unconfirmed questions **without their answers** as entries
  of their own sends most of them there. It also ties a new wording to the open question already known.
  It costs a few needless refusals. Taken into step 2.
- **M3 — The wording is the weak point.** From the fear of missing the match came "ich verpasse gern mal
  das Handballspiel meiner Tochter": right source, false statement. In another run the model added that
  the report is sometimes incomplete, which no confirmed entry says. The id check sees neither. Hence D10.
- **M4 — A second call that checks the answer is not worth it:** it found the first case, missed two
  others and rejected three good answers.
- **M5 — The small model invented ids** (`p-haende` for `q-haende`); three of its five misses are this.
  Sources get plain numbers instead of names.
- **M6 — A model on a CPU is too slow for a conversation** and answers in keywords ("38"). An event needs
  a model on a graphics card or outside.

Not shown by this: large personas, wiki passages, long conversations, many visitors at once.

## 14. Stage 0: the way to the wiki measured (2026-12-22)

On `oaap-test`, tenant vuebung, as two test persons; a probe app stood for `personas`. Scripts:
`oaap-lab/persona-wiki`. The way: app → `mcp_client` door with the person's assertion → MCP gateway →
wiki connector → BookStack.

| Question | Result |
|---|---|
| Read, search, create a book, write a page as the person | works; the wiki names the person as author |
| Rights | the wiki decides: the second person could read the new book, writing was refused |
| Text read back | identical to what was written |
| Outdated revision | refused, the current one is named |
| Duration of one read | 0.9 s (median of 15) |

- **W1 — The app needs a workspace.** The store door only knows books mounted in a workspace of the
  person (RFC-0121). `personas` creates one per person and mounts the linked and the target book.
  The tenant admin needs an access profile for the app in the MCP gateway.
- **W2 — People edit in the visual editor.** A page the app wrote as Markdown opens there for an
  ordinary author, and saving turns it into HTML. All six questions remained headings. The connector
  way back was closed: gateway and connector refused to write ("kein Markdown"), although BookStack
  accepts Markdown on such a page. **Solved the same day in `bookstack` 0.4.0:** simple HTML
  (headings, paragraphs, lists, links, quotes, code, bold, italic) is translated back; anything
  Markdown would lose (tables, callouts, colours, drawings, image sizes) keeps the page HTML and
  read-only, with the reason. Measured 12 of 12: app writes, person edits, app writes, person edits
  again; the page looked the same after the app's write, all ids stayed, a page with a table was not
  overwritten.
- **W3 — Which mark survives** a save in that editor:

  | Mark | Survives |
  |---|---|
  | HTML comment, empty `<a id>`, `<span data-…>` | no |
  | `{#id}` behind the heading | yes, but it is visible as text |
  | a visible line "Kennung: …" | yes, but people type into it (it happened in the test) |
  | **a link on the question, or behind the answer** | **yes, all six** |

- **W4 — A written page is visible to everybody the wiki lets read new books**, here also the second
  person. The dialog of §5.2 says so.

Not measured: a person who has never opened the wiki (the connector refuses, by its contract), two
people editing at once, and large books.

## 15. Stage 0: the sign-in measured (2026-12-22)

On `oaap-test` over its internet names, reference 0.1.539. Every person has a browser session of their
own (a script with a phone's user agent, all from one address), opens `https://<app>/c/raum-7?von=qr`,
signs in and must end on exactly that address. Scripts: `oaap-lab/persona-anmeldung`.

| 100 people behind one address | Keycloak realm | Platform accounts |
|---|---|---|
| back on `/c/<code>` with its query | yes | yes, also through the forced password change |
| within 60 s, limit as delivered | **19 of 100** | 100 of 100, median 1.0 s |
| within 60 s, limit 2000/60 | 100 of 100, median 1.7 s | – |
| within 10 s | 100 of 100 with limit 2000/60, median 12.7 s, longest 16.8 s | 100 of 100, median 0.6 s |

- **A1 — The realm's sign-in page is the narrow place.** Its routes are public, so RFC-0010's brake
  counts them: 300 per minute and address. A phone needs 11 requests for the page (one page, ten
  files) and one to send the form, so about 25 people per minute fit. Everybody else reads
  "Too many requests". The node was idle (load under 4).
- **A2 — Platform accounts are not affected.** The lockout after wrong passwords counts per address
  **and** user name, so people behind one address do not lock each other out.
- **A3 — For an event with a realm,** the operator raises the limit beforehand:
  `sudo oaap app throttle set <keycloak instance> 2000/60 --route /`, and `reset` afterwards.
  For the hackathon the participant accounts of RFC-0055 §19 (`oaap user add-batch`) need nothing.

Not measured: a real phone with its camera and in-app browser; phones that already hold the page's
files. One further run failed completely for a minute with an invalid certificate at the client; no
request reached the node, two repetitions were clean. The likely cause was found in stage 1 (§16, B4).

## 16. Stage 1: the app measured (2026-12-22)

App `personas` 0.1.0 (`oaap-apps/apps/personas`) in the tenant `vuebung` on `oaap-test`, over its internet
name: sign-in at the realm, the app client and its key from the portal, the API from outside, the page
with a phone's user agent. A script played BDT. Script: `oaap-lab/persona-app`.

| Criterion of §11 | Result |
|---|---|
| a persona from BDT is asked on a phone | Sascha, 13 figures and 12 entries written through `/sync/v1`; QR address, sign-in, answer |
| an unknown question is answered by an expert and known at a second place | yes, at once and word for word, also when asked in other words |
| BDT reads it back without loss | payload, all entries and all figures identical; the change list held exactly the new entry |

| Strict answers through the app (50 questions of §13, `secure-tools` on a gaming PC, one run) | |
|---|---|
| answerable, with an expected source | 29 of 30; one needless "not yet known" |
| not answerable, refused | 20 of 20 |
| time per question, page included | median 0.8 s |
| 100 stored questions at once | longest 0.8 s |
| 40 questions to the model at once (8 pass at a time) | median 2.8 s, longest 5.2 s |

Settled while building:

- **B1 — An app cannot read groups** (`oaap.core.identity` 2.6). "A whole group" of D6 is therefore a pasted
  list of user names. A name is bound to the person at the first visit, so a name given away again
  inherits nothing. Whoever scans an expert code can ask to be one; the host approves.
- **B2 — `status` is derived** from the answer and `confirmed`; a client writes only `withdrawn` and its
  end. The counters of `asked` do not change the revision, otherwise every visitor would make BDT's
  copy stale.
- **B3 — An expert can assign an open question to an entry that already answers it.** It becomes an alias
  there; the needless "not yet known" of §4 is repaired in one step.
- **B4 — `oaap-demo.duckdns.org` and every name below it carries an IPv6 address that leads to the home
  router**, which answers with a certificate of its own. A phone that prefers IPv6 may end there. This is
  a setting of the DNS entry, not of the node; an event on `oaapx03` is not concerned.

Not measured: a real phone and its camera, BDT itself, several personas with many hundred entries.

## 17. Stage 2: the wiki in both directions, measured (2026-12-23)

`personas` 0.2.0 on `oaap-test`, tenant `vuebung`: sign-in at the realm, the app, the tenant's MCP gateway,
BookStack with connector 0.4.0; pages edited by a person's account in the real wiki editor. Scripts:
`oaap-lab/persona-wiki2`. The gateway needed no change, only a view, an access profile and its store door.

| Criterion of §11 | Result |
|---|---|
| a wiki page answers a question | yes, word for word, with page, heading and date |
| a change in the wiki arrives as a proposal | yes; accepted by the host, then page and persona equal again |
| the copy holds until it is read again | yes; after *Neu lesen* the new text answers |
| linking one page / comparing seven pages | 2.2 s / 3.5 s |

All 24 checks passed, and the 38 of stage 1 again on 0.2.0.

**Does a linked wiki spoil the answers?** The 50 questions of §13 with three pages linked that use the same
words as the interview, plus 14 questions about these pages (one run):

| Questions | Result |
|---|---|
| answerable from interview and profile | 28 of 30 (29 without wiki); one now cites a neighbouring entry |
| not answerable before | 3 are now rightly answered by the wiki, 16 refused, 1 gets a passage that only touches it |
| answered by a wiki page | 9 of 9 |
| only touched by a wiki page | 4 of 5 refused; "open on Sundays?" got the opening hours, which name no Sunday |
| time per question | median 0.8 s, unchanged |

Nothing was made up: the misses are existing passages that fit loosely.

Settled while building:

- **C1 — Order of sources:** an entry comes before a passage. For a question already known as open, the model is asked
  once more when wiki passages exist, and only a passage counts.
- **C2 — Visitor questions stay out of the wiki** unless the host switches it on: they can hold names, and every
  reader of the book would see them.
- **C3 — A page someone edited is never ticked by itself.** What writing would lose is shown; the host ticks it.
  A page with undecided proposals is not written at all.
- **C4 — A rejected proposal leaves only a fingerprint**, so that it does not return; its text and editor are deleted.
- **C5 — A page that cannot be read keeps its copy** with a note; only a page the wiki no longer lists disappears.
  So a person who loses the right to a page must remove the source, or a host does.
- **C6 — An entry made from a passage** keeps page and revision (`wiki`, read-only in the API) and is marked when a
  newer copy of the page differs. Its text belongs to the persona from then on.

Limits: 60 pages per link, 40 links and 2,000 passages per persona; BookStack only. Not measured: a book with many
long pages, several people editing at once, another wiki.

## 18. The first call from BDT itself (2026-12-23)

BDT 0.1180.0 synchronises a persona with an app client. Measured there: profile, 12 entries and 13 figures came back
without a difference; conflicts, batch, deletion marker and a wrong key behave as specified. Measured from Node and
through BDT's local server; the direct browser way only for a simulated origin. VS Code, extension and `app-test`
themselves are still to come.

BDT's six findings, all settled in 0.2.2 without changing an existing field:

| Finding | Settled |
|---|---|
| the `ETag` of a compressed answer (`"111-zstd"`) was refused as `If-Match` | both forms are accepted |
| the batch list's name `items` was only in the OpenAPI | in the guide, with an example; OpenAPI at `/sync/v1/openapi.json` |
| an unknown field could not be removed | `null` removes it |
| 13 calls to see whether a figure changed | `figureRevisions`: revision and SHA-256 per figure at the persona |
| the cursor came only with all changes | `since=latest`, and `persona=<id>` as a filter |
| a developer's `localhost` was refused | `http://localhost:*` as an entry |

Measured on `oaap-test` through the gateway with real zstd and gzip answers: all 21 checks passed (`oaap-lab/persona-bdt`).
A new figure does not raise the persona's revision; only `figureRevisions` shows it. The first finding was not limited
to this app: the help's write door refused such an `ETag` too (measured). Since gateway 0.2.37 (reference 0.1.544) the
gateway takes the mark off `If-Match` for every app; the app keeps its own handling for the batch and for older nodes.
The twin's API was never affected, its addresses are not compressed.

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
nicht jede Formulierung. Interview-Antworten erscheinen deshalb immer wörtlich (D10).

**Wiki in beide Richtungen (§5):** Jeder Eintrag hat genau ein Zuhause, App oder Wiki.
- **Wiki → Persona:** Ein Autor verknüpft Seiten als Quelle. Damit gibt er sie bewusst für alle frei,
  die die Persona befragen dürfen. Antworten nennen die Seite und lassen sich als Eintrag übernehmen.
- **Persona → Wiki:** Ein Knopf schreibt je Kategorie eine Seite, im vorhandenen Interview-Format von
  BDT. Änderungen im Wiki kommen als Vorschlag zurück, nie still.

**API (§6):** eigene Schnittstelle `/sync/v1` mit Schlüssel je Person oder Gerät, Revision je Objekt,
„geändert seit“ über einen Zähler und Löschmarken. Was ein Client nicht kennt, bleibt erhalten.
**Beispiel „Sascha“ (§1.1):** Die Figur kommt je Emotion als eigene SVG, die nur aus Pfaden besteht. BDT
erhält unbekannte Felder und offene Fragen künftig (Änderung dort gesehen, noch nicht committet). Unser
Feld heißt `status`, weil BDT `state` selbst berechnet. Folgefragen gelten nur zusammen mit ihrer Elternfrage.

**Zwilling (§7):** nur für OAAP. Er sagt, wer eine Persona betreut und wofür sie spricht. Inhalte
bleiben in der App. Optional geht ein Sammelvorgang an die Zuständigen, wenn Fragen lange offen sind.

**Später (§9):** ein Tablet mit Maschinenkonto in einem geschützten Raum. Dafür fehlt heute eine
Browser-Sitzung für Maschinenkonten, deshalb eine eigene Stufe.

**Stufen:** 0 messen, 1 App mit API, Seite, Codes und Export, 2 Wiki, 3 Zwilling, 4 Experten-Interview,
5 Gerät. Der Hackathon braucht 0 und 1.

**Gemessen (§13):** Fremdes Wissen und Angriffe hat die Persona immer abgewehrt. Falsch wurde es beim
Umformulieren: richtige Quelle, verdrehte Aussage. **D10, entschieden:** Interview-Antworten erscheinen
immer wörtlich, das Modell wählt nur den Eintrag. Selbst formuliert es nur aus dem Steckbrief. Ein Modell auf der CPU ist für ein Gespräch zu langsam.

**Wiki-Weg gemessen (§14):** Lesen und Schreiben als Person klappt, das Wiki entscheidet über die Rechte.
Bearbeitet ein Mensch die Seite, wird aus Markdown HTML. Der Wiki-Konnektor
0.4.0 übersetzt einfache Seiten zurück und kann sie weiter beschreiben (12 von 12 gemessen); Seiten mit
Tabellen oder Kästen bleiben nur lesbar. Als Kennung überlebt ein **Link auf der Frage**, versteckte
Marken verschwinden.

**Anmeldung gemessen (§15):** Vom Handy kommt man nach der Anmeldung genau auf `/c/<code>` zurück. Mit
OAAP-Konten kommen 100 Leute hinter einer Adresse in unter zwei Sekunden hinein. Über Keycloak sind es
nur 19 von 100, weil die Bremse für öffentliche Seiten greift; mit höherem Limit alle 100.

**Stufe 1 gebaut und gemessen (§16):** Die App `personas` 0.1.0 läuft auf `oaap-test`. Sascha kam über die
Schnittstelle hinein und ohne Verlust wieder heraus. Eine unbekannte Frage hat ein Experte beantwortet,
und sie war sofort am zweiten Standort bekannt. Von 50 Fragen waren 49 richtig behandelt, eine wurde
unnötig als unbekannt gemeldet. Eine ganze Gruppe als Experten trägt man als Liste von Benutzernamen
ein, weil eine App keine Gruppen lesen kann. BDT selbst und ein echtes Telefon fehlen noch.

**Stufe 2 gebaut und gemessen (§17):** Die App 0.2.0 kann das Wiki in beide Richtungen, bisher nur auf `oaap-test`.
Eine Wiki-Seite beantwortet eine Frage wörtlich und mit Link. Eine Änderung im echten Wiki-Editor kam als Vorschlag
zurück und galt erst nach der Übernahme. Verknüpfte Seiten verlangsamen nichts und verschlechtern kaum etwas (28 statt
29 von 30); 9 von 9 Fragen zum Wiki trafen die richtige Stelle. Manchmal erscheint ein Ausschnitt, der nur knapp
passt, aber nie etwas Erfundenes. Fragen von Besuchern stehen nur im Wiki, wenn der Gastgeber das einschaltet.

**Erster Aufruf aus BDT (§18):** BDT 0.1180.0 gleicht Personas ab; Sascha kam ohne Abweichung zurück. Die sechs Funde sind
in 0.2.2 behoben, vor allem: Die Revision einer komprimierten Antwort (`"111-zstd"`) wird jetzt angenommen. Die Hilfe
hatte dieselbe Schwäche; seit 0.1.544 nimmt das Gateway den Zusatz für alle Apps zurück.

**D1–D9 sind am 22.12.2026 wie empfohlen entschieden (§12.2):** QR-Code nur als Kontext (D1), Wiki-Seiten verknüpfen statt live
suchen (D2), Schreiben ins Wiki auf Knopfdruck (D3), ein Zuhause je Eintrag (D4), Auffrischen durch die
Person, die verknüpft hat (D5), benannte Experten (D6), Verläufe für BDT nur mit Freigabe (D7),
Verlauf ohne Namen (D8), Wiki vor Zwilling (D9).
