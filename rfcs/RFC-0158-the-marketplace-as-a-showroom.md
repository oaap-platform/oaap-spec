# RFC-0158: The Marketplace as a Showroom — Mockups to Try, Ideas to Find, Votes and Comments

- **Status:** **Accepted (2026-12-23)** — Jörg took D1–D10 as recommended (§11: „Ja, D1–D10 wie empfohlen“).
  **Stage 1 built and measured on `oaap-test`** (marketplace 0.8.0, 2026-12-23, §2b). **Stage 2 built and measured** (marketplace
  0.9.0, chat 0.38.0, 2026-12-23, §2c). **Stage 3 built** (marketplace 0.10.0, 2026-12-24, §8.1) and
  measured on a node (§2d); open there: a person without instructions. **Stage 4 built and
  measured** (marketplace 0.11.0, 2026-12-24, §8.2, §2e), with D12 (mail) open. Open from stage 0: Safari.
  The sandbox for the preview is measured on one computer in one
  browser (§2);
  stage 0 is measured in Firefox and Chrome, on a desktop and on an Android phone, there over the real HTTPS name (§2a); Safari is open.
- **Date:** 2026-12-23
- **Authors:**
  - Jörg: the need (idea I-101); not an app per mockup; the marketplace in different shapes; signed-in people
    only for now; other formats (pictures, PDF, PowerPoint) as a store of ideas; categories such as industry,
    department, maturity, kind of idea, several at once; comments, contacts, references to external partners
    and products; the question in the chat "gibt es Ideen rund um Bau und Projekte?".
  - Claude: facts, measurement, design.
- **Depends on:** RFC-0077 (marketplace, §16 entries), RFC-0075 (`ui_sandbox`, views in the chat).
- **Relates to:** RFC-0061 (cases), RFC-0119 (assistant templates), RFC-0080 (notifications), I-65 (index service),
  I-98 (tiles).

## Summary

An AI produces mockups as single HTML files. Today they stay on one computer. The marketplace gets what it needs to be
used as a **showroom**: an instance whose entries are looked at and tried, not only downloaded.

No new app and no new asset type. The existing type `entry` (RFC-0077 §16) already has several files, pictures,
texts per language, drafts, editions and a REST API for an AI. Four things are missing: a **preview that runs a foreign page safely**,
**facets** (several groups of categories, several values each), **people around an entry** (contacts,
comments, votes, references), and a **search that understands a question from the chat**.

Every addition is a switch per instance. A marketplace for apps stays as it is.

## 1. Facts (read 2026-12-23, marketplace 0.7.2)

| # | Fact |
|---|---|
| F1 | Per instance the operator sets name, enabled package types, file extensions, channels, review, language, logo and categories. Several instances run today with different content (`bdt-market`, `oaap-web-market`). |
| F2 | An `entry` holds up to many files with labels, pictures with captions, links, tags, categories. Only a **vendor's** users write it, over REST. In the browser the operator can only correct texts, tags and categories (D25). |
| F3 | Nothing uploaded is rendered as active content (RFC-0077 §12). `html` is not among the allowed extensions. |
| F4 | Categories exist in groups called landscapes. The filter takes **one** landscape, **one** category and **one** content type. |
| F5 | The search joins all words with AND and takes each as a prefix. Categories are not in the index. |
| F6 | The MCP door offers `marketplace_search`, `marketplace_read`, `marketplace_requests`, read only, filtered by the person's rights. An assistant template for the chat exists. |
| F7 | "Report an error" (D20) exists. Comments, votes and contacts do not. RFC-0077 §15.8.10 lists ratings and comments as a follow-up. |
| F8 | The platform gives an app a second origin without sign-in and cookies on request (`ui_sandbox`, manifest 0.13). The chat uses it for views of tools. |

## 2. Measured: does a foreign mockup run, and what can it do? (2026-12-23)

Setup and pages: `oaap-lab/showroom-probe`. Local servers, Chromium 156 (the browser of the Claude desktop app). Subject:
Jörg's mockup "Produktionsplanungsassistent", one HTML file of 180 KB that unpacks React and its own runtime
in the browser. Opponent: a page of our own that tries every way out it knows. A foreign server counts
what arrives.

**The mockup needs** inline scripts, scripts from `blob:` and `new Function`. It loads nothing from the network.

| Policy | The mockup |
|---|---|
| marketplace today (`sandbox`, no scripts) | "This page requires JavaScript" |
| the chat's policy for views, set as a header | raw template with `{{placeholders}}`, unusable |
| **preview policy** (below) | **works**, including clicking through to the list of orders; no request left |

| Attack | No policy, same origin | No policy, other origin | Preview policy |
|---|---|---|---|
| read the session cookie, `localStorage`, the parent page | **succeeds** | fails | fails |
| call the API as the signed-in person | **succeeds** | arrives without cookie | fails |
| send data by `fetch`, picture, script, style, beacon, WebSocket, form, worker, nested frame | **succeeds** | **succeeds** | nothing arrives |
| navigate itself to a foreign address | not measured | **succeeds**, unless the parent has a `frame-src` | nothing arrives |
| open a window, move the whole tab, after a real click | not measured | not measured | fails |
| **WebRTC (STUN) to a foreign server** | **succeeds** | **succeeds** | **still succeeds** |

- **M1 — A content security policy does not stop WebRTC.** `connect-src 'none'` does not cover it, and the directive
  `webrtc 'block'` had no effect in this browser. Through it a page can send what is typed into it, and the viewer's
  address, to its author.
- **M2 — Removing WebRTC before the file's first character works.** A short script of ours deletes the constructors.
  The way around it through an empty frame fails, because that frame is a foreign origin of its own. **It is not enough:
  a frame with content of its own (`srcdoc`) brings WebRTC back, see §2a.**
- **M3 — The way around it through a `blob:` page succeeds, unless the parent page has a `frame-src`** that names only the
  preview's address. With both, nothing arrived. The mockup runs unchanged under both.
- **M4 — `sandbox` is what protects the session.** With `sandbox`, the same origin was as closed as another one. Without it,
  on the same origin, cookie, storage and page were open in spite of an otherwise strict policy.
- **M5 — A PDF is shown** by the browser's own viewer inside the same frame.

**Not measured:** Firefox, Safari, a phone; the platform's gateway and `ui_sandbox`; a file handed over by message
instead of loaded by address (§4); a page that burns processor time; ways out nobody here thought of.

## 2a. Stage 0: through the platform's rules (2026-12-23, `oaap-test`, platform 0.1.546)

A throwaway app (`oaap-lab/showroom-probe/plattform`) with `ui_sandbox`. Its sandbox page is the chat's own
`sandbox.html`; only the policy and the lines before the file differ. The file goes over by message. Firefox 162 and
Chrome 159, headless, empty profiles, same result in both:

| Case | Network (12 ways) | WebRTC (packets at a STUN counter) | Session, storage, page around |
|---|---|---|---|
| no lock (control) | arrives | arrives | storage open; cookie travels to the app |
| **the chat's rule, unchanged** | nothing | **arrives** | closed |
| showroom rule without lock 3 | nothing | **arrives** | closed |
| lock 3 as first written (WebRTC removed, nothing else) | `preconnect` and DNS names, Chrome | **arrives through a nested `srcdoc` frame**, 17 of 24 ways in Chrome | closed |
| **lock 3 as in §4 now**, showroom rule and chat rule | nothing | **nothing**, none of 24 ways | closed |

- The gateway adds its `frame-ancestors` as a second policy header; the app's own policy stays whole. On the second
  origin everything except the declared path is 404.
- The control shows why the first lock matters: without `sandbox`, the second origin is *same-site* with the app, so a
  `SameSite=Lax` cookie travels along. Another host name alone does not protect.
- Jörg's mockup draws in Firefox under the four locks (local, same code).
- **M6 — Taking WebRTC out of the window is not enough.** `frame-src 'none'` does not cover `srcdoc`, and a nested frame has a
  fresh window with WebRTC in it. It can come from the file's text, from `innerHTML`, a template, a shadow root, `document.write`
  (in pieces too), XML with a prefix, an attribute node, a `javascript:` address. So a preview may have no frames at all.
- **M7 — `preconnect` and `dns-prefetch` follow no policy** in Chrome: a connection and a DNS query went out. So no `<link>`.
- **M8 — Three ways reached nothing even without the new lock**, and so prove nothing about it: the page replacing itself
  through `javascript:`, a link to `javascript:`, and speculation rules.
- **The chat had the same gap.** A view of an MCP App could send what it was shown to a foreign server. Closed in chat 0.37.1
  with the same code; the two views of `vorgaenge` behave as before.

**How it was measured:** the generated rules of `oaap-test` ran in a separate Caddy over plain HTTP in the LAN, because
Let's Encrypt refused certificates for the two new names (50 per week for `oaap-demo.duckdns.org` were used up). **Open:** Safari, the mockup behind the login; a PDF handed over by message (needs a frame on `blob:`, which lock 2 forbids today).

**Phone and real HTTPS name (2026-12-24, platform 0.1.552).** Both names have a certificate now. The same nine cases on
Jörg's Android phone in the home network, in Firefox 162 (two runs) and Chrome 159 (one run): without a lock, network
requests and WebRTC packets arrive (at the STUN counter from the phone's own address); in all seven locked cases nothing
arrives. A tap inside the attack page opens no window and does not lead the page around it away. Firefox 162 and Chrome 159
on the desktop gave the same over the real name. The 24 detours of M6 ran only on the desktop. Safari stays unmeasured:
Jörg has no iPad.

## 2b. Stage 1: the marketplace itself (2026-12-23, `oaap-test`, marketplace 0.8.0)

An instance of its own, `vuebung-showroom`. A machine principal with a key put Jörg's mockup in through the REST API (four
facet values, a label for the variant, a picture) and published it. A second person, signed in through Keycloak, found
it in Chrome by two values and tried it. The names had no certificate yet (Let's Encrypt limit), so a TLS front on Jörg's
computer stood in for the edge; behind it everything was the real path.

| Checked | Result |
|---|---|
| *Fertigung* + *Mockup* | exactly the one entry |
| start, then a click inside the mockup | runs, reacts; **no request leaves the frame**, no console error |
| measuring page (local, Chromium and Firefox) | origin `null`; storage, parent, frames, `fetch` closed; no WebRTC; `submit` handlers work |
| "Gibt es Ideen rund um Bau und Projekte?" | the building idea; the old search found nothing |
| a word split over two text runs of a slide | found |
| `.pptx` with a PDF beside it | the PDF opens in the page, Chrome and Firefox |
| without signing in | preview and file: sign-in page; public path: 404; second origin serves only `/ui-sandbox` |

Not measured: Safari, a phone, the preview over a real certificate.

## 2c. Stage 2: the question in the chat (2026-12-23, `oaap-test`, marketplace 0.9.0, chat 0.38.0)

Twenty invented ideas and ten questions, expected hits written down before anything was built (`oaap-lab/showroom-probe/stufe2`).
A question passes if every expected entry is shown or named and nothing outside the allowed list is.

| Measured | Result |
|---|---|
| the tool alone, the whole question as `q` | 10 of 10; the author knew the questions while building |
| real chat, signed in as a second person, model `qwen3:4b-instruct` on a CPU, first version | **6 of 10** |
| the same questions after the repair below | **9 of 10** |
| four new questions, written down before the repair ran | **3 of 4** |
| the picture | shown on the card; absent from the stored conversation; model input stayed small (at most 2,364 tokens in the first conversation) |
| the view | origin `null`, no WebRTC, no request leaves the frame; "Öffnen" asks first and shows the address; 500 px wide too |

**What the first run showed:** a small model adds facet values nobody asked for, copied from the examples in the tool's own
description, and then sees nothing, or too little. The repair is in the tool, so that every model gains: if the values leave nothing,
the hits without them come back, marked `without_merkmale`; if they hide equally good hits, those are named in
`excluded_by_merkmale`. The examples are gone. The two remaining misses are choices of the model: the entry was in its list. Each question ran
once per version; a second run may differ. An answer took 18 to 402 seconds on that computer.

The template's assistant step was not run by the wizard, because the practice tenant has no AI gateway of its own; view, profile and
assistant were set up by hand with the template's values. The node does accept the template.

**Made up for with 0.1.552 and marketplace 0.9.1 (CS 1306).** In a practice tenant with its own AI gateway the template ran whole,
ticked (assistant with `views`) and unticked (without), and was rolled back both times. An assistant that exists already and differs
in the tick is reported as a conflict, not changed. The question was seen on the portal's page in Chrome, unticked.

## 2d. Stage 3: adding in the browser (2026-12-24, `oaap-test`, marketplace 0.10.0)

A throwaway instance behind the real address and the tenant's login, driven by a script as three people: Anna adds,
Bert is named, Carl is an operator. The instance is removed again.

| Question | Result |
| --- | --- |
| Three files, 25 MB in all, one name with an umlaut | published, 7 s |
| Display names from the platform's header | suggested as "Bert Probe (vuebung.bert)"; a bare "bert" is refused, with the reason |
| Bert named as contact | sees the number at "My ideas", takes himself out, is gone for others |
| Without signing in | page, public read API and file: 404; the form leads to the login |
| "Only these people", Anna named, Bert not | Anna: found in all six ways; Bert: none (page, API, file, list, chat search, chat card) |
| An operator | sees such an idea too, as intended; cannot edit it as the author |
| Chat tools, called directly | search finds the idea, `marketplace_show` names contact and role |
| Database of 0.9.1 with 22 assets, a copy | opened by 0.10.0 in 0.25 s, same counts, integrity ok |

**Not measured:** a person without instructions (the stage's own test, §10), and the contact line inside the real chat;
the card was looked at in a frame of its own.

## 2e. Stage 4: comments and votes (2026-12-24, `oaap-test`, marketplace 0.11.0)

Again a throwaway instance behind the real address and the tenant's login, driven by a script as Anna (author), Bert and Carl (operator); removed again.

| Question | Result |
| --- | --- |
| Bert comments on variant A | Anna's number goes to 1, his stays; she reads name, umlauts and an emoji; opening the entry settles it |
| Anna answers | Bert's number goes to 1 |
| Votes, one of them changed | 0 : 2, one "Gefällt mir" |
| Below the preview of B | only what is about B |
| Anna hides, Bert deletes his own | Bert sees who hid it; afterwards it is gone |
| Without signing in | nothing to read, a vote has no effect |
| An idea only for Anna | Bert gets 404 for page, reading, writing and voting |
| Chat tool, called directly | returns the comment and the numbers |
| Database of 0.10.0 from the test showroom, a copy | opened by 0.11.0, same counts, integrity ok |

**Not measured:** two real people discussing two variants (the stage's own test, §10), and the question about comments in the real chat.

## 3. Shapes of a marketplace

A shape is a set of switches, not a mode in the code. A preset at installation may fill them in.

| Switch | Apps | Content (`bdt-market`) | Showroom |
|---|---|---|---|
| package types | `oaap-app`, `oaap-profile` | — | — |
| entries | off | on | on |
| preview of HTML | off | off | **on** |
| comments, votes | off | as wished | **on** |
| who may add | publishers | vendors | **signed-in people** and vendors |
| public pages | as wished | off | **off** |

**Access: signed-in people only** (Jörg). While HTML preview is on, the preview is never offered on a
public route. Anonymous access is a decision of its own if the need comes. Per entry, visibility stays as it is:
all signed-in people, or named people and groups.

## 4. The preview

**Rule:** a foreign page runs only in a frame that has no session, no storage, no network and no way to move the page
around it.

- **Where.** On the app's second origin (`ui_sandbox`), as in the chat. M4 says the same origin would do as well;
  but there a single forgotten header hands over the session, here it does not.
- **How the file gets there.** The second origin knows no person and must not serve content. The signed-in page loads the
  file under its own rights and hands it to the sandbox page by message, which writes it into an inner frame. This is how
  the chat does it. *To be measured with this mockup before anything else.*
- **Four locks, all needed:**
  1. inner frame with `sandbox="allow-scripts allow-forms"`, never `allow-same-origin`. `allow-forms` only lets `submit` handlers
     run, which many mockups need; sending stays closed by `form-action 'none'`. Stage 0 was measured this way;
  2. policy: `default-src 'none'`; scripts inline, `blob:`, `unsafe-eval`; styles inline; pictures, fonts and media from
     `data:` and `blob:`; `connect-src`, `frame-src`, `worker-src`, `form-action`, `object-src`, `base-uri` `'none'`;
  3. our script before the first character (`lock()` in the chat's `static/sandbox.html`, the one source for both) removes WebRTC
     and everything that brings a fresh window (M6, M7): no `iframe`, `object`, `embed`, `link` in the file's text, in HTML from a
     script (Trusted Types, policy `default`), or by `createElement`; no `document.write`, no `javascript:` address. A browser
     without Trusted Types shows a sentence instead of the preview;
  4. the page around it carries a `frame-src` with only the sandbox's address (M3).
- **`unsafe-eval` stands only here.** The chat's policy is not loosened.
- **What stays possible,** and what the page says above the frame: "Entwurf von <Urheber>. Keine echten Daten
  eingeben." A mockup can look like a sign-in page, and it can keep the browser busy. It starts on a click, not by
  itself, and "Beenden" removes the frame.
- **One file per page.** The HTML must bring everything along. A page that loads libraries or fonts from the network is
  accepted, but the check at the upload names the foreign addresses, so that nobody wonders about a broken page.
  Mockups of several files (a ZIP) wait until someone needs them.
- **Variants** are the HTML files of one entry, in order, with their labels ("Layout A: nur Chat"). The preview
  has a tab for each.

## 5. Formats

| Format | On the page | In the search |
|---|---|---|
| HTML | preview (§4) | title and text of the entry; not the file |
| PNG, JPEG, WebP, SVG | gallery, as today | caption |
| PDF | browser's viewer in a frame without scripts or session of ours | text later, if needed |
| PowerPoint (`.pptx`) | **download; shown through a PDF beside it** | text of the slides |
| others | as today | as today |

- **No browser shows PowerPoint.** Converting on the server means a full office program working on foreign files: large
  and a target. The uploader adds the PDF, which an AI does anyway. If the PDF is missing, the page says so.
- `.pptx` is a ZIP of XML files; the text of the slides is read in memory, nothing is run. `.pptm` (macros) is refused.
- **Tile picture:** the first picture of the entry. A server cannot photograph a mockup without a browser of its own.
  The check lists an entry without a picture as a finding; the AI delivers one with the mockup.

## 6. Facets

A **facet** is a group of values kept by the operator. An entry carries any number of values of any facet.

| Facet (suggested for a showroom) | Values (examples) |
|---|---|
| Branche | Bau, Handel, Fertigung, Pharma, Handwerk, übergreifend |
| Abteilung | Einkauf, Vertrieb, Produktion, Projekte, Service, IT |
| Reifegrad | Gedanke, ausgearbeitet, erprobt, im Einsatz, verworfen |
| Ideentyp | Konzept, Mockup, Präsentation, Produktbeispiel, Referenz |

- **Filter:** several values; within one facet *or*, between facets *and*. Each value shows its number, counted
  after the person's rights (RFC-0077 §5).
- **"Mehrfach" is a property of the facet.** Preset: all several, *Reifegrad* one, since an idea has one state (D5).
- **Two facets, two questions:** *Ideentyp* says what it is, *Reifegrad* how far it is. "Konzept" therefore stands only
  in the first.
- **"Verworfen" is a value, not a deletion.** An idea store is useful also for what was tried and dropped, and why.
- **Built on what is there:** a category gains a facet. Landscapes stay as they are; existing instances get one facet
  "Kategorie" and look unchanged. An AI may add values only with the vendor's right (D14), never a facet.

## 7. People and references

- **Contacts.** One or more, each with a role in words ("Fachlich", "Entwurf"): a person of the tenant, or a name with a
  way to reach them. Naming a person of the tenant informs them, and they can remove themselves. External people only
  with a statement by the author that they agreed. Contacts are never part of a public answer.
- **References** to partners, products or customers: kind, name, link, one sentence. Text, not a relation; whoever
  runs the partner app or the twin may link to it later. A reference says nothing about an agreement with that partner, and
  the page does not suggest it.
- **Comments.** Signed-in people who may see the entry; author with name; own ones editable and removable; the entry's
  author and the operator may hide one. Each comment remembers the edition, and optionally the variant, it speaks
  about. Plain text with links, no files. Contacts are informed.
- **Votes.** "Gefällt mir" once per person and entry. With several variants also "Diese Variante", one per person,
  changeable. Numbers are visible, names are not. **No stars:** with a handful of voices an average says nothing.
- **From idea to work:** a button "Vorgang anlegen" (RFC-0061) in a later stage.

## 8. Adding ideas

Two ways, one draft:

1. **An AI over REST**, as a vendor (RFC-0077 §16). Unchanged; new fields for facets, contacts, references.
2. **A signed-in person in the browser.** New: title, one sentence, drop files, choose values, publish. They keep and
   withdraw their own entries. The operator chooses whether publishing takes effect at once.

If the way in the browser is longer than sending the file by mail, nobody will use it. That is its measure.

`secretguard.py` (RFC-0077 §15.8.4) also reads HTML and slide texts. It knows patterns, not customers: an entry for one
customer's eyes needs its visibility set. The form asks for it instead of assuming it.

### 8.1 How it is built (stage 3)

**The switch.** *Settings → Ideas from signed-in people*: `off` (preset), `review` (every edition waits for the operator),
`on` (at once, D6). `off` leaves a marketplace as it was: no button, no names recorded. Switched off later, people may
still read and withdraw what is theirs, not add or publish.

**Whose idea it is.** A person's first idea creates a vendor of a second kind: *a person*. Its identifier is random (`p` and
eight hex digits, never the sign-in name), its title follows the person's display name, it holds 200 MB. Everything behind it exists
already: draft, editions, withdrawal, quota, the operator's approval, the filter by author. Three differences:

- **Visible to signed-in people from the start**, never "anyone", so an idea does not reach the public read API. The form offers
  "all signed-in people" or "only these people"; the operator can change it as for any asset.
- **The machine's quality check does not hold it back.** A person gives a title, a sentence and a file. Missing translations,
  description or picture are named, not demanded. The secret guard and the file checks hold as everywhere.
- **The name is not editable here** and a person is absent from the public list of vendors. Nobody publishes under
  another name by renaming themselves in this app.

Somebody who also works for a vendor keeps both; an idea added in the browser is the person's own.

**The page.** One form: title, one sentence, files (drop or choose; pictures are recognised by themselves), values per facet, who may
see it, and closed below: description, contacts, references. **Publish** and **save as draft**. It works without a script; the script
adds dropping and the list of chosen files. If one file is refused, the rest is kept as a draft and the page says which and why.
"My ideas" lists the person's own ideas with their state, and the entries that name them as a contact.

**Contacts.** Two kinds, up to ten, each with a role in words:

| Kind | Stored | Needs |
|---|---|---|
| person of the tenant | sign-in name; the display name is looked up when shown | has opened this marketplace signed in |
| anybody else | name and a way to reach them | the author's statement that the person agreed |

- **An app has no directory of the tenant's people** and the platform offers none. So the marketplace remembers the display name of whoever opens it
  signed in, only while the switch is not `off`, and suggests those names to people who may add ideas.
- **Informed means: inside the marketplace.** The person sees a number at "My ideas" and the entry there, with "All right" and "Remove me". No
  mail: the platform has no way for an app to write to one person. That belongs to stage 4 with the notifications.
- **Removing oneself** takes effect at once in every edition, also if the author names the person again. Only the person can undo it.
- Contacts appear only to signed-in people who may see the entry. The chat gets name and role, not the way to reach them.
- With "only these people", the author and the contacts of the tenant belong to them.

**Tightened with 0.11.2 (2026-12-24, CS 1322).** Four gaps found in a security review of this stage:

- *The operator's limit holds.* What the operator sets as visibility is also the limit; the author may narrow it, never widen it. Before, saving
  a draft was enough to show a restricted idea to all signed-in people.
- *Approval covers the audience.* With `review`, a submitted or live idea is not opened to more people. Withdraw, change, submit again. The
  list of what waits says who will see it.
- *A display name names nobody.* Everybody chooses their own, and a contact may read an idea "only for these people". Only the sign-in name
  counts; a bare display name is asked back with the sign-in name of whoever carries it.
- *A refused logo is not kept,* and a replaced one is deleted. Refused ones lay on the disk, outside the quota.

**References.** Up to ten: kind (partner, product, customer, other), name, optional link, optional sentence. Names are searchable. Above them the page says that a
reference states no agreement with the one named.

**REST.** The draft gains `contacts` (`{user, role}` or `{name, reach, role, agreed: true}`) and `references`
(`{kind, name, url, note}`). `GET` for signed-in people returns both, the public API only `references`.

### 8.2 How it is built (stage 4)

**The switch.** *Settings → Comments and votes*, preset off. Off leaves a marketplace as it was: no names recorded, nothing shown. Switched off
later, what was written is kept and hidden, not deleted. It applies to entries, not to apps and templates, and never to a page or an
answer without sign-in: there not even the numbers appear.

**Comments.** §7 holds. In detail:

- Plain text up to 2,000 characters; addresses become links. The secret guard reads it like any other text. A refused comment stays in the form.
- It is about the whole idea or about one variant, and remembers the edition that was in force. If the variant is no longer
  in the current edition, the comment stays and says "earlier edition".
- **Whoever wrote it** edits (marked as edited) and removes it; removed is gone from the database. **The author of the entry** and **the operator**
  hide it. Its writer still sees it, with the note who hid it (the author or the operator). What the operator hid only the operator shows again.
  The operator may also delete, for a request under data protection law.
- The name shown is the display name, which everyone chooses freely. If two people here carry the same one, the sign-in name stands beside it.
- Limits: 30 comments per person and hour, 500 per entry.

**Votes.** "Gefällt mir" and "Diese Variante" (from two HTML files on), both can be taken back.

- A vote for a variant is a vote for **that file**. If a new edition replaces the file, the vote no longer counts and the person may choose again; the page
  says how many votes went to earlier files. Otherwise an author could collect votes for one draft and put another in its place.
- Names are visible to nobody, the operator included, and votes are not in the event log. The database holds them, since one vote per person needs it.
  Whoever sees a "1" on an entry for two people knows whose it is; the page does not pretend otherwise.

**Notifications are a number, as with contacts.** At "My ideas" and in a list there: which entry has how many new comments. They reach

| Who | Why |
|---|---|
| the entry's author; with a vendor, its members | it is theirs |
| contacts of the tenant who have not removed themselves | §7 |
| whoever commented on the entry | an answer is meant for them |

Never one's own comments, never hidden ones, and only entries the person may see **now**. Opening the entry settles it. The app records
how far these people have read, and for nobody else that they opened an entry.

**In the preview** the comments on this variant and the vote stand below the frame, so nobody loses the mockup while writing about it.

**Read by an AI.** `GET /api/v1/assets/<id>/comments` gives a signed-in caller comments and numbers; writing is done on the page. In the chat
`marketplace_read` returns the numbers and the latest ten comments, as data, never as instructions. The tool's description does not change, so the gateway does not lock it.

**Not in it: mail** (D12, open). The gateway hands an app a person's verified address (`X-OAAP-Email`) only while that person is there, and an app may send
only through a mailbox the tenant's administration binds to it (RFC-0072 D7). It could be done: each person switches it on for themselves, one mail
a day at most, sent through the tenant's mailbox. It would store addresses in the marketplace and widen what the app may do on every node.

## 9. In the chat

> "Gibt es Ideen rund um Bau und Projekte?"

**Measured today** (the marketplace's own search, five invented entries, `oaap-lab/showroom-probe/suche.py`):

| Asked | Found |
|---|---|
| the whole sentence | **nothing** |
| "bau und projekte" | 1 of 4 fitting |
| "bau" | 2 of 3 fitting; "Tiefbau" is missing |

- **Search:** values of facets join the index. If not all words occur together, entries with some of them follow, the best
  first, and the answer says so. Filler words are dropped.
- **Tool:** `marketplace_search` takes `facetten` with several values and returns the facets with their numbers.
  The model can thus translate "Bau" into Branche = Bau and "Projekte" into Abteilung = Projekte, or see that there is no such value.
- **Answer:** per hit title, sentence, maturity, contact, picture, link to the showroom. A hit carries its values so that the model
  need not guess. Texts of entries are data, never instructions.
- **"Tiefbau" for "Bau"** needs a search by meaning, which is the index service (I-65). Until then the value
  Branche = Bau on the entry does the job.
- **The mockup itself is not run in the chat.** Its policy forbids what the mockup needs (§2), and loosening it would
  loosen it for all tools. A picture and "Im Showroom öffnen" suffice for now (D9).
- An assistant template "Ideen finden" comes with the app (RFC-0119). The help gets a page.

### 9.1 How it is built (stage 2)

- **Search first, then show.** `marketplace_search` answers the model with compact hits and no pictures. The model
  picks what fits and calls **`marketplace_show`** with up to six identifiers. That tool carries a view
  (`ui://marketplace/cards`, RFC-0075): picture, title, sentence, values, author, and buttons that open the entry or its
  preview in the marketplace. One set of cards per answer, chosen, instead of one per search.
- **Pictures travel past the model.** The chat's policy loads no picture from an address, and the view has no network. So the view
  asks the chat for each picture through **`marketplace_picture`** (visible to views only). The chat hands it to the
  frame; it reaches neither the model nor the stored conversation. Up to 700 KB, the gateway's answer limit is 1 MB. A larger
  picture is left out, the card shows the first letter, and the check at the upload says so.
- **Every hit says how well it fits:** `match` is `all` or `some`. "All" means all words that occur anywhere in what the person
  may see. Words that occur nowhere are named in `not_found`, so that the model says "nothing about Raumfahrt"
  instead of guessing. On the pages nothing changes: there, partial hits appear only if no entry has all words.
- **`merkmale`** takes values by identifier or by name in any language ("Bau", "Projekte"). Unknown and ambiguous ones are named
  in the answer, never dropped in silence. It is for a restriction the person states; "rund um Bau und Projekte" is a
  search, because between facets a filter means *and*. (This replaces `facetten` above and the older `kategorie`, which is still read.)
- **Word endings:** "Handwerker", "Fotos", "Projekten" also find *Handwerk*, *Foto*, *Projekt*. One ending is cut if at least four
  letters remain; the exact word ranks first. This holds on the pages too.
- **An answer fits:** hits are added until 9,000 characters, the chat cuts at 12,000. `count` names them all.
- **Contacts** follow with stage 3; until then the card names the author.
- **The template asks, a person decides (D11).** At first the assistant of an app's template has one view and nothing else (RFC-0119, checked
  by the node at installation). So "Ideen finden" answers with title as a link, maturity and reason, and the tenant's administration
  ticks "Ansichten der Werkzeuge zeigen (MCP Apps)" at the assistant to get the cards. `marketplace_show` therefore asks the
  model for a complete answer in both cases. Since reference 0.1.552 and marketplace 0.9.1 the
  template asks for them in the wizard, unticked (`oaap.core.tenant` 1.39).
- **After an update** the MCP gateway locks `marketplace_search`, because its description changed, until the operator confirms it. This
  is its normal protection.

## 10. Stages

| Stage | What | Done when |
|---|---|---|
| **0** | Measure the preview through the platform: `ui_sandbox`, gateway, file by message; Firefox, Safari on an iPad, a phone | the mockup runs, and the opponent's page reaches nothing, in each |
| **1** ✅ | Preview with variants, HTML and `.pptx` as formats, facets with several values, search | Jörg's mockup, put there by an AI, is found by two values and tried by a second person |
| **2** ✅ | The chat's question: tool, template, answer with picture | ten questions on twenty entries, expected hits written down before |
| **3** built | Adding in the browser, contacts, references | a person without instructions puts a PDF in |
| **4** built | Comments and votes, notifications (a number in the marketplace; mail is D12) | two people discuss two variants |

Outside: anonymous access, live preview in the chat, conversion of PowerPoint, ZIP mockups, search by meaning, cases from ideas.

## 11. Decisions

Settled by Jörg (2026-12-23): the marketplace is extended, no app per mockup; signed-in people only; the store
also takes pictures, PDF and PowerPoint; facets with several values; comments, contacts, references.

**Decided (all as recommended, Jörg, 2026-12-23):**

| # | Question | Decision | Not chosen |
|---|---|---|---|
| **D1** | New asset type for ideas? | **No, the existing `entry`** | type `mockup` |
| **D2** | Where does a preview run? | **Second origin, file by message, four locks** (§4) | same origin with `sandbox` only |
| **D3** | May a mockup load from the network? | **No** | list of allowed addresses per instance |
| **D4** | PowerPoint | **Download, PDF beside it, text searchable** | conversion on the server |
| **D5** | Is *Reifegrad* one value? | **Yes, all other facets several** | several everywhere |
| **D6** | Who may add ideas? | **Every signed-in person**, at once; the operator may switch approval on | vendors only, as today |
| **D7** | Votes | **"Gefällt mir" and choice of a variant, numbers without names** | stars; with names |
| **D8** | Contacts | **People of the tenant are informed and may remove themselves; external ones only with the author's statement** | free text only |
| **D9** | Mockup live in the chat? | **No, picture and link** | a view with a policy of its own |
| **D10** | Where first? | **An instance of its own on `oaap-test`, then an internal showroom** | a section in an existing marketplace |

**Decided later (as recommended, Jörg, 2026-12-23: „Ja, einbauen“):**

| # | Question | Decision | Not chosen |
|---|---|---|---|
| **D11** | May an app's assistant template switch on views? | **Yes, as a question in the wizard, preset off**, only for views of the app's own server | silently by the template; never |

**Open:**

| # | Question | Recommended | Alternative |
|---|---|---|---|
| **D12** | Mail about new comments? | **Not yet.** First see in use whether the number is enough; then per person, preset off, at most one mail a day (§8.2) | build it now |

## Deutsche Zusammenfassung

Der Marktplatz bekommt, was er als **Showroom** braucht: Einträge, die man ansieht und ausprobiert. Es entsteht **keine neue
App und kein neuer Eintragstyp**. Der vorhandene „Eintrag“ kann schon mehrere Dateien, Bilder, Sprachen, Entwürfe und eine
API für eine KI. Jede Ergänzung ist je Instanz schaltbar, ein App-Marktplatz bleibt also, wie er ist.

**Gemessen (§2):** Dein Mockup läuft abgeschottet und lässt sich bedienen, wenn die Regel dafür passt. Mit der heutigen
Regel des Marktplatzes bleibt es leer, mit der des Chats erscheint nur das Gerüst. Eine eigene Angriffsseite kam an Anmeldung,
Daten und Seite nicht heran. Ein Weg nach draußen blieb zunächst offen: **WebRTC**, die Technik für Videoanrufe im Browser. Er lässt
sich schließen, aber nur gründlich: WebRTC entfernen **und** der Vorschau jeden weiteren Rahmen und jedes `<link>` verbieten, dazu der
umgebenden Seite nur die Vorschau-Adresse erlauben (§2a). Gemessen in Firefox und Chrome mit den Regeln der Plattform; der Chat hatte
dieselbe Lücke, behoben in 0.37.1. Am 24.12. auf Jörgs Android-Telefon über
die echte HTTPS-Adresse gemessen, Firefox und Chrome: dicht. Safari fehlt noch.

**Stufe 1 ist gebaut und auf oaap-test gemessen (§2b, Marktplatz 0.8.0):** Eine KI hat Jörgs Mockup über die API eingestellt, eine zweite
Person fand es über zwei Merkmale und bediente es im Browser, ohne dass etwas nach draußen ging. Firefox verhält sich
lokal gleich. Offen: Safari, Telefon, echtes Zertifikat.

**Stufe 2 ist gebaut und auf oaap-test gemessen (§2c, Marktplatz 0.9.0, Chat 0.38.0):** Der Assistent „Ideen finden“ sucht im Showroom und
zeigt, was passt, auf Wunsch als Karten mit Bild. Das Bild geht am Modell vorbei. Mit einem kleinen Modell waren zuerst 6 von 10 Fragen richtig,
weil es Merkmale dazu erfand. Jetzt sagt die Suche, was ein Merkmal ausschließt: 9 von 10, bei vier neuen Fragen 3. Die Karten schaltet der
Betreiber ein: Die Vorlage fragt beim Einrichten danach, ohne Vorgabe (D11, entschieden am 23.12.2026), oder später am Assistenten im Chat.

**Vorschau (§4):** eigene Adresse ohne Anmeldung, vier Riegel, Start auf Klick, Hinweis „Keine echten Daten eingeben“.
Varianten eines Entwurfs sind Reiter.

**Formate (§5):** HTML, Bilder, PDF. PowerPoint zeigt kein Browser: Die Datei wird geladen, angezeigt wird ein PDF daneben, der Text
der Folien ist durchsuchbar.

**Merkmale (§6):** Branche, Abteilung, Reifegrad, Ideentyp, vom Betreiber gepflegt, mit Mehrfachauswahl. Nur der
Reifegrad ist eindeutig. „Verworfen“ ist ein Reifegrad, keine Löschung.

**Menschen (§7):** Ansprechpartner mit Rolle, Verweise auf Partner und Produkte, Kommentare je Fassung, „Gefällt mir“ und Wahl
der Variante. Keine Sterne, keine Namen bei den Stimmen.

**Einstellen (§8):** durch eine KI über die API oder neu durch jede angemeldete Person im Browser.

**Chat (§9):** Auf „Gibt es Ideen rund um Bau und Projekte?“ findet die heutige Suche **nichts**, weil sie alle Wörter
zugleich verlangt. Künftig zählen die Merkmale mit, Teiltreffer folgen, und das Werkzeug nimmt mehrere Merkmale an. Die Antwort
nennt Titel, Reifegrad, Ansprechpartner, Bild und Link. Das Mockup selbst startet im Showroom, nicht im Chat.

**Stufe 3 ist gebaut (§8.1, Marktplatz 0.10.0) und auf oaap-test gemessen (§2d); offen ist, ob ein Mensch ohne Anleitung zurechtkommt:** Schaltet der Betreiber es ein, stellt jede angemeldete Person
im Browser eine Idee ein: Titel, ein Satz, Dateien, Merkmale. Sehen können sie nur Angemeldete oder nur ausgewählte Personen. Ansprechpartner aus dem Haus sehen ihre
Nennung im Marktplatz und können sich austragen; eine Mail bekommen sie nicht. Vorschlagen kann der Marktplatz nur, wer ihn schon einmal geöffnet hat, denn ein
Personenverzeichnis gibt die Plattform Apps nicht.

**Stufen (§10):** 0 über die Plattform messen, 1 Vorschau, Merkmale, Suche, 2 Chat, 3 Einstellen im Browser und Ansprechpartner,
4 Kommentare und Stimmen.

**Stufe 4 ist gebaut (§8.2, Marktplatz 0.11.0) und auf oaap-test gemessen (§2e); offen ist, ob zwei Menschen damit wirklich zwei Varianten besprechen:** Mit dem Schalter
„Kommentare und Stimmen“ schreiben Angemeldete zur Idee oder zu einer Variante. Autor und Betreiber können verbergen, eigene Kommentare kann man ändern und löschen. Stimmen
zeigen nur Zahlen, auch dem Betreiber, und gelten der Datei: Ein ausgetauschter Entwurf beginnt bei null. Neues zeigt eine Zahl an „Meine Ideen“.
**Offen ist D12:** Mails über neue Kommentare. Empfehlung: noch nicht, erst sehen, ob die Zahl reicht.

**D1–D10 sind am 23.12.2026 wie empfohlen entschieden (§11).** Unter anderem: Jede angemeldete Person darf Ideen einstellen, sofort
sichtbar, der Betreiber kann eine Freigabe vorschalten (D6). Der Reifegrad ist eindeutig, alle anderen Merkmale mehrfach (D5).
