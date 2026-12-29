# RFC-0156: Help from Many Sources — Visibility per Source, Git Repositories, Writing from Outside, the Site Builder

- **Status:** **Accepted (2026-12-22)** — Jörg took the recommendations D1–D10 (§11: „Wie empfohlen“).
  F1 closed: `help` 0.11.0 (§12.1). Stage 0 measured on `oaap-test` (§12.2); open: a private GitHub
  repository with a token of its own. **Stage 1 built and measured: `help` 0.12.0 (§12.3).** **Stage 2 built
  and measured: `help` 0.13.0 (§12.4).** **Stage 3 built and measured: `help` 0.14.0, `webbau` 0.13.0
  (§12.5); search engine switches brought in step: `help` 0.15.0, `webbau` 0.13.1 (§12.6).**
- **Date:** 2026-12-22
- **Authors:**
  - Jörg: the wish to make help "universell einsatzbar", as seven questions: switch the OAAP
    documentation off; switch the role filter off for it; create and change pages through a REST
    API with a token; serve pages over MCP without a sign-in, configurable; build pages from
    configurable Git repositories; provide pages by upload; integrate the site builder in both
    directions (help pages on the site, site pages in help, e.g. the imprint in a footer).
  - Claude: inventory, design.
- **Depends on:** RFC-0078 (help), RFC-0094 (products, stage 1), RFC-0147 §11 (`apis` and
  subscription keys), `oaap.net.destinations` (`any: true`), `oaap.apps.runtime` 2.52 (`calls`).
- **Relates to:** RFC-0151 (outlets of the site builder), I-84, I-97.
- **Replaces:** RFC-0094 §7 (uploads and an API) and the "editable source list" left
  open by RFC-0078 stage 2. The other open stages of RFC-0094 stay as they are.

## Summary

Today help knows three fixed sources, and one switch opens **everything** to the public. This RFC
makes the **source** the unit of configuration. A tenant's administrator keeps a list of sources;
each has a kind (platform documentation, installed apps, Git repository, written from outside, own
notes), a **reach** (signed in, or public) and a **role filter** (on or off). Every door — page,
API, MCP — asks the same function. Git repositories are fetched as archives through destinations,
as today, but any number of them. Pages can be written through a REST API with a subscription key
that is good for exactly one source, or uploaded as a ZIP; both take the same path. Help gets a
footer with links of its own, and the site builder gets a block that puts a public help article on
the site at publication.

## 1. Facts (read 2026-12-22 in `help` 0.10.0 and `webbau` 0.12.0; nothing measured on a node)

| Wish | Today |
|---|---|
| OAAP documentation off | `HELP_OAAP_DOCS=off` (RFC-0094 §5) |
| Role filter off for it | no; only `/public/` is unfiltered, and there for all sources |
| REST writing with a token | no; `/api/v1` reads, `apis` declares `writes: false` |
| MCP without a sign-in | `/public/mcp` with `HELP_PUBLIC=on` |
| Git repositories | exactly one archive, destination `docs-origin`; its products are always `oaap`/`oaap-cli` |
| Upload | no; a text field on `/admin` for single Markdown notes |
| Site builder | nothing; links by hand are possible |

Further facts that shape the design:

- **F1 — The public path is wider than its name.** `index.visible()` answers `UNFILTERED` with
  every document that is not from a test instance: the platform documentation, but also the
  administrators' texts of every installed app and the tenant's own notes. RFC-0078 D8 was decided
  for a central instance that held public documentation only; app documentation came later
  (RFC-0094).
- **F2 — Images are not shown.** Only `.md` files are read; an image in Markdown is not rendered.
- **F3 — The fetch follows no redirect** (it would lead past the destination).
- **F4 — A subscription key exists.** An app client `api:<instance>.<label>` reaches only the
  prefixes declared in `apis`, has the role `user`, and is made, limited and removed in the portal
  (identity 2.18). It was built after RFC-0094 D8, which planned a scope of its own.
- **F5 — `webbau`** has two legal pages, `impressum` and `datenschutz`, always linked in its
  footer, and publishes finished HTML. Its links accept `https://`.

## 2. The source

```json
{
  "id": "handbuch",
  "title": "Produkthandbuch",
  "kind": "git",
  "enabled": true,
  "reach": "signed-in",
  "role_filter": true,
  "priority": 70,
  "defaults": {"product": "handbuch", "lang": "de", "audience": ["user"]},
  "git": {"destination": "handbuch", "archive_path": "/archive/main.tar.gz", "folder": "docs/",
          "every_hours": 6, "web_template": ""}
}
```

| Kind | Content | How many | Who writes |
|---|---|---|---|
| `platform` | OAAP documentation, today's `oaap-docs` with the seed | one | the fetch |
| `apps` | documentation of the installed apps (RFC-0094 §3) | one | the node |
| `git` | an archive of a repository | up to 20 | the fetch |
| `written` | pages from the API or an upload | up to 20 | a subscription key, an administrator |
| `notes` | own notes, today's `local` | one | an administrator |

- The list lives in `/data/sources.json` and is edited on the page *Verwaltung → Quellen*, not in
  the instance's configuration: a list does not fit into single values, and changing a source must
  not restart the app (D1).
- An `id` is `[a-z][a-z0-9-]{1,30}`, unique, and never changes; it is part of every link.
- `defaults` apply where a document's front matter is silent. An `audience` that nobody states stays
  the operator roles (RFC-0078 §4): a forgotten field never widens.
- An optional `help.yaml` in the folder carries exactly one `docs:` entry of RFC-0094 §2 (title,
  icon, colour, kinds). Order: front matter, then `help.yaml`, then `defaults`. **Reach and role
  filter are never read from the content**: who writes a page must not decide who may see the source.
- Removing a source removes its pages from the index at once. Its stored files go after a second
  confirmation that names their number.

## 3. Who sees what

Two independent settings, because Jörg's second and fourth wish are two different things:

| | `role_filter: true` | `role_filter: false` |
|---|---|---|
| **`reach: signed-in`** | signed in, and the audience fits (**default**, as today) | everyone who is signed in to this help |
| **`reach: public`** | without a sign-in only documents whose audience names `public`; signed in as above | everyone, without a sign-in |

- A visitor without a sign-in is a person **without roles**. There is no longer a special value for
  "sees everything"; `UNFILTERED` goes.
- Documents of a test instance stay a preview for `admin` and `keyuser`, whatever the source says.
- `HELP_PUBLIC` stays as the main switch of the path `/public/`. Off: `404`, as today. On: only
  sources with `reach: public` answer. Both are needed.
- **One function** `visible(doc, source, roles)` stands behind the page, the API, MCP, the lists,
  the counters, the images, "covered by" and the request tool. A document one may not see is
  answered like one that does not exist.
- The app never sets `reach: public` for `apps` or `notes` by itself. Doing it by hand shows the
  titles of the documents that become public and asks once more (D3).

**Moving from 0.10.0.** With `HELP_PUBLIC=on`, `platform` becomes `public` without a role filter, so
a central help answers as before. `apps` and `notes` become `signed-in`: **they disappear from the
public path**. That is the closing of F1 and the only behaviour that changes; the page *Verwaltung*
and the README say it. With `HELP_PUBLIC=off` nothing changes. `HELP_OAAP_DOCS=off` starts
`platform` as disabled. After the first start the list counts; the old key is ignored and said to be.

## 4. Git repositories

- The manifest gains a destination family `docs-source` (`kind: http`, `any: true`) next to
  `docs-origin`. A source names one bound destination; the **platform holds the token** of a private
  repository, help never sees it.
- Fetching stays an archive (tar.gz) as in RFC-0078 §3.1: no Git client, no history, taken whole or
  refused whole; on a refusal the old state keeps answering and the reason stands at the source.
- `folder` limits the source to a part of the repository. `AGENTS.md`/`CLAUDE.md` stay out.
- Limits: 50 MB and 5,000 entries per source as today, 200 MB for all sources together.
- Fetched every `every_hours` (1–168), by *Jetzt holen*, or by a call from a pipeline (§5).
- **Git is the truth:** a `git` source cannot be written through the API or the page. *Original
  öffnen* leads to the repository.

## 5. Writing from outside

A second offering next to `docs`, under a prefix of its own (the prefixes of one app must not
overlap, runtime 2.51):

```yaml
apis:
  - name: docs
    path: /api/v1
    writes: false
  - name: pflege
    title: Hilfeseiten schreiben
    path: /pflege/v1
    openapi: api/pflege-openapi.json
    writes: true
```

| Call | Effect |
|---|---|
| `GET /pflege/v1/source` | the one source this key may write, its limits and state |
| `GET /pflege/v1/pages` | paths with digests |
| `GET` / `PUT` / `DELETE /pflege/v1/pages/<path>` | one Markdown page or image |
| `PUT /pflege/v1/package` | a ZIP that **replaces** the whole source |
| `POST /pflege/v1/fetch` | for a `git` source: fetch now |

- **The key reaches the app (F6, §12.2).** On an ordinary route the gateway passes `Authorization` on.
  Help reads the principal from `X-OAAP-User` only, and never logs, stores or forwards that header.
- **One key, one source (D5).** The administrator issues a subscription in the portal and enters its
  name at the source. The app admits only `X-OAAP-User = api:…` whose name stands at a source; a
  person with the role `user` gets `403`, and so does a key that stands nowhere. No new kind of key,
  no secret in help; revoking and limiting happen in the portal.
- **A key cannot widen anything:** no reach, no role filter, no priority, no other source. The
  `audience` in a page's front matter does count; where the source is public, the page is public
  according to §3. The administrator decides that when making the source public.
- `PUT` with `If-Match: <digest>` refuses with `412` if someone else changed the page meanwhile.
  Without the header the last write wins. `If-None-Match: *` only creates.
- `PUT …/package?dry=true` checks and lists what would be added, changed and removed.
- **Upload in the browser:** the same function with a file field. A preview shows added, changed and
  removed pages before anything counts.
- A package is taken whole or refused whole. Refused: `..`, absolute paths, links, file types outside
  the list, encrypted entries, more than 50 MB unpacked, more than 5,000 entries. The unpacked size
  is counted while unpacking, never taken from the ZIP's own table.
- The last ten states of a written source are kept; *Zurück zu diesem Stand* in the administration.
- Every write is logged with time, source, principal, paths and count, never the text.

Writing through MCP tools (an assistant that writes help pages) is **not** part of this RFC. The
function would be the same; it needs the confirmation card (RFC-0154) and a decision of its own.

## 6. Images

- PNG, JPEG, WebP and SVG, recognised by content, at most 5 MB each, from all kinds of source.
- Address `/media/<source>/<path>`. An image has no audience of its own: it is served **if the asking
  person may see a document that refers to it**, else `404`.
- SVG only as `<img>`; opened directly it is answered with `Content-Security-Policy: sandbox;
  default-src 'none'; style-src 'unsafe-inline'`.
- Images from foreign addresses are not loaded (no trace of the reader outside); a link stands there.
- For search and AI the alternative text counts.
- The node already hands over the declared media types of the apps (RFC-0094 §2); stage 0 checks it.

### 6.1 Videos after a click (2026-12-29, `help` 0.17.0)

- `![Title](YouTube address)` **alone in a paragraph** becomes an area "Video abspielen". Inside a sentence, a list or a
  table it stays a link. In any other reader the same Markdown still shows a link or a missing image, never less.
- **Nothing foreign is loaded before the click**, not even a preview picture. The area says that playing connects the browser to
  YouTube (Google) and offers a link instead.
- Only YouTube, only its address without cookies (`https://www.youtube-nocookie.com/embed/<id>`). The document supplies eleven checked
  characters, the help's own script builds the address. The frame is sandboxed.
- `Content-Security-Policy` gains `frame-src https://www.youtube-nocookie.com` **only on a page that has such an area**. Every other
  page stays as strict as before.
- YouTube refuses to play without a referrer, so it learns the **host name** of the help (`strict-origin`), not the page.
- Who may write a document may embed a video in it; there is no switch. A public help names YouTube in its privacy notice.
- Not in the chat and not in the site builder: there a video stays a link.

## 7. Footer and appearance

- The administrator keeps up to eight links (label, `https://` address or a page of this help). They
  stand on every page, also under `/public/`.
- If a source is public and no link is named *Impressum* and *Datenschutz*, the administration shows
  a yellow note. Help does not refuse: whether an imprint is required is a question for the operator.
- Name (`HELP_TITLE`), logo and one accent colour for the public pages. Signed in, the platform's
  frame stays (RFC-0118).
- Public pages carry `noindex` until the administrator ticks *Für Suchmaschinen freigeben*; then they
  get a canonical address and a sitemap of the public documents only.

## 8. The site builder

### 8.1 Site pages in help: link, do not copy (D8)

An imprint must exist once. Help links to it. To spare typing, `webbau` offers a small reading door
with public facts only: name, logo, colours, and the pages of the menu and the footer with their
addresses. The administrator binds the site as a destination, presses *Von der Webseite
übernehmen* and picks links and appearance. It is a copy of the **addresses**, renewed by a press;
a link that no longer answers is marked in the administration.

### 8.2 Help articles on the site: a block "Hilfeartikel"

- In the editor: choose the bound help, search, choose an article or one section of it, or a list of
  articles of a product.
- Only documents that help answers **without a sign-in** (§3). The editor asks the public door and
  nothing else, so an internal text cannot reach the site by mistake.
- The text is fetched **at publication** and becomes part of the finished page: the site stays static
  and stands when help does not. Images are copied along. `webbau` renders the Markdown with its own
  escaping; HTML from help is not taken over.
- If help does not answer at publication, the last fetched text stays and the light turns yellow. If
  the article is gone or no longer public, the light turns red and publication asks: leave the block
  out, or cancel. An article that is no longer public is never published again from the copy.
- The light also shows "Artikel wurde seit der Veröffentlichung geändert". Publishing stays a
  person's step.
- With an editorial office (RFC-0151) the office fetches; the outlets receive finished pages.

### 8.3 The way between the two

Within a tenant: a destination `app:<instance>` with `calls` (runtime 2.52), without a person and
without a key. Help declares `calls: /public/api/v1`, `webbau` the path of its reading door. Between
tenants or nodes: an ordinary `https` destination to the same public doors.

## 9. Security

- **The public path is the sharp edge.** It answers only what was opened twice (§3). Tests put one
  bait document per kind and per setting behind every door, including lists, counters, images,
  suggestions and error texts.
- **Foreign content reaches an AI.** Texts from Git and from keys are data. Each hit carries its
  source and `trust` (`platform`, `app`, `tenant`); `written` and `git` are `tenant`. No source can
  shadow a platform text without the administrator raising its priority, and a shadowed original
  stays readable and marked (RFC-0078 §3).
- Markdown stays escaped first; raw HTML appears as text. Interactive HTML remains RFC-0094 stage 4.
- The throttle for clients without a sign-in (RFC-0010) and the limit per subscription (identity
  2.18) apply.
- Backup: `/data` holds the written sources; fetched ones can be fetched again.

## 10. Stages

| Stage | Content | Release |
|---|---|---|
| **0 — measure** | M1 a private repository as an archive through a destination, on GitHub and Forgejo (F3: redirects). M2 `calls` on a path that lies under a `public` route. M3 two `apis` entries of one app and a key for only one of them. M4 images of the installed apps arrive in help. | none |
| **1 — sources** | §2, §3 with the closing of F1, §4, §6, §7 footer | `help` |
| **2 — writing** | §5, upload, last ten states | `help` |
| **3 — site builder** | §8, the appearance of §7 | `help`, `webbau` |

If M1 fails on GitHub for private repositories, public ones work as today, and private ones go
through Forgejo or are pushed by a pipeline (§5). If M2 fails, help gets a second path for `calls`
that answers through the same function.

**F1 can go first.** The closing of the public path is small and stands on its own; it can be
released before stage 1 if a help with `HELP_PUBLIC=on` runs in a tenant with apps.

## 11. Decisions (all taken as recommended, Jörg, 2026-12-22)

- **D1 — The source list on help's administration page, not in the instance's configuration?**
  *Recommendation: yes.* The tenant's administrator keeps it without the operator.
- **D2 — Reach and role filter as two settings?** *Recommendation: yes.* "Without a role filter" and
  "without a sign-in" are different wishes.
- **D3 — May app documentation and own notes be made public at all?** *Recommendation: yes*, off by
  default, with a second confirmation that lists the titles. A public product help needs it.
- **D4 — Close F1 even though a public help then shows less than today?** *Recommendation: yes*, as
  soon as possible, with a sentence in the administration.
- **D5 — Writing with the platform's subscription key, one key for one source?** *Recommendation:
  yes.* It replaces the scope of RFC-0094 D8 and invents no second kind of key.
- **D6 — Git as an archive, no Git client?** *Recommendation: yes.* Help needs the state, not the
  history; older versions remain RFC-0094 §6.
- **D7 — A Git source is read-only in help?** *Recommendation: yes.* Otherwise two places would claim
  to be the truth.
- **D8 — Imprint and other site pages: link, not copy?** *Recommendation: link.*
- **D9 — Help articles on the site fixed at publication?** *Recommendation: yes*, with a light when
  the article has changed since. The alternative, loading them live, makes the site depend on help.
- **D10 — Public pages hidden from search engines until released?** *Recommendation: yes.*

## 12. Built and measured (2026-12-22, `oaap-test`)

### 12.1 F1 closed: `help` 0.11.0

The public path reads an index of its own (`/data/public.db`) that holds only the platform
documentation; every door, counter, path and suggestion works on it, so none can name what is not in
it. Three side doors closed with it: `/p/<source>/<path>` told by `303` that a hidden document
exists, the suggestion of `help_request_guide` could name one, and `/public/api/v1/status` listed the
state of apps and notes. A note that shadows a platform text counts for signed-in people; the public
sees the original. Links in public answers now lead to `/public/…`, before they led to the sign-in.

Tests: `test_public.py` (46, a bait word per source behind every door), the four others green.
Measured on the instance `help` (public, 16 apps with documentation in its tenant):

| | 0.10.0 | 0.11.0 |
|---|---|---|
| documents answered without a sign-in | 194: 135 platform, 59 of apps | 135, platform only |
| app documents reachable by their address (92, two doors each) | 118 answers `200` | 0 |
| signed in | 135 + 92 | 135 + 92 |

### 12.2 Stage 0

Two instances of the throwaway app `oaap-lab/hilfe-probe` in `vuebung`, removed afterwards.

- **M1, private repositories: Forgejo works, GitHub half.** Forgejo 15 gives the archive of a private
  repository through a destination with `bearer`, on both addresses, without a redirect; without the
  token `404`. GitHub: `api.github.com/…/tarball` answers `302` to `codeload.github.com`, which help
  refuses (F3); `codeload` without a token is `404`. Whether `codeload` takes a bearer token is
  **not measured**: it needs a read-only token made for this.
- **M2, `calls` under a `public` route: works.** `calls: /public/api/v1` answers another app of the
  tenant; forged identity and source headers, `Authorization` and `Cookie` do not arrive, the source
  headers are the gateway's. Leaving the prefix is `403`. From outside the public path carries no
  forged headers either.
- **M3, a key for one of two offerings: works.** The reading key gets `403` under `/pflege/v1`, the
  writing key `403` under `/api/v1`; no key `401`; another instance `403`; after removal `401`. The
  app sees `api:<instance>.<label>` with the role `user`.
- **F6 (found by M3):** the subscription key itself arrives in the app in `Authorization`. The spec
  does not promise otherwise, and the key opens nothing but this app's own prefixes, but an app has
  no use for it. Whether the gateway should remove it is a question for the platform, not for this
  RFC (gateway, identity).
- **M4, images: they arrive.** PNG and SVG lie byte-identical and read-only in help's documentation
  directory; undeclared HTML and GIF do not. No package of `oaap-apps` brings an image yet.

### 12.3 Stage 1: `help` 0.12.0

Built: §2, §3, §4, §6 and the footer links of §7. The visitor without a sign-in is a person without
roles; `UNFILTERED` is gone. The public path keeps its own index, so `reach` is decided when the index
is built and `visible()` decides the rest behind every door.

Where the build differs from the text above, or fills a gap:

- **A fixed source follows the configuration until someone saves it** on the page (instead of "after
  the first start the list counts"). A tenant built from a profile gets its configuration at about
  the same time as its first start; a race there would have frozen the wrong value.
- **An unreadable `sources.json` makes nothing public.** The first save after it writes the safe
  state down and keeps the damaged file beside it.
- **A new source always starts signed in.** Making it public asks with the titles, for every kind of
  source, also when only the role filter goes off; the confirmation is good for exactly that list.
- **A new Git source has priority 40**, below the platform's 50, so it shadows nothing by itself.
- **`product` in `help.yaml` does not count.** If an installed app brings the same product, the app
  keeps the name and the source is shown as `<product>-<id>`.
- **An app's image must lie in the app's own folder**: otherwise one app could release the picture of
  another by referring to it.
- An archive also has a limit unpacked (500 MB, counted while reading). An unusable image is left out
  and counted at the source; it does not refuse the archive.
- Removing a Git source asks once and also deletes its fetched state, which can be fetched again.
- `covered_by` of the request tool names only what the asking person may see.
- **Not in stage 1:** `noindex`, sitemap, logo and colour (§7, D10) go to stage 3. `noindex` without
  its switch would take a public help out of the search engines with no way back.

**A visible consequence of §3:** where the platform documentation is public without a role filter,
signed-in people now see all of it as well. Before, they saw less than a visitor did.

Tests: `test_sources.py` (110: four settings behind 17 doors, images, fetch refusals, inputs,
footer, damage), the five others green, 380 in all. Measured on `oaap-test`, instance `help`, with a
private Forgejo repository behind a bearer destination (removed afterwards):

| setting | `user` | without a sign-in |
|---|---|---|
| signed in, filter on | own page and its image; internal page and image `404` | all `404` |
| signed in, filter off | all | all `404` |
| public, filter off, after the question with both titles | all | all, page and image through the gateway |

The fourth setting (public, filter on) and app images are covered by the tests, not measured on the
node. No token appeared in the app's log.

### 12.4 Stage 2: `help` 0.13.0

Built: §5 as written, except for the MCP tools it excludes. A source of the kind `written` keeps its
states in `/data/written/<id>/` (contents once, by digest; a state is a list of path and digest).

Where the build fills a gap:

- **Pages one subscription writes within ten minutes are one state.** Otherwise a pipeline with fifty
  pages would push every older state out of the ten.
- Up to ten written sources; the kept states of one source together at most 200 MB, older ones give
  way first, the current one never.
- `PUT …/package?strip=true` leaves out the top folder when everything lies in one.
- The index follows a write **within seconds, in the background**, so that fifty writes do not wait
  fifty times. The answer to the write itself does not wait for it.
- Preview and confirmation are bound to the state shown and the package shown; if a pipeline wrote in
  between, the confirmation is refused (`409`).
- *Zurück zu diesem Stand* makes the old content a **new** state, so going back can be undone as well.
- **Removing a written source is final** and says so: unlike a Git source it exists nowhere else.
- At a Git source the subscription named there may only call `source` and `fetch`; pages answer `409`.
- A refusal is sent before the body is read, and the rest of the body is then discarded within
  limits. Closing at once would break the connection, and the caller would never see the reason.

Tests: `test_written.py` (160, among them 19 refused paths and 21 refused packages), all seven files
540. Measured on `oaap-test`, instance `vuebung-help`, with real subscription keys through the gateway
(removed afterwards):

| case | answer |
|---|---|
| key not entered at any source / key for `docs` only | `403` from help / `403` from the platform |
| no key; `X-OAAP-User` forged with no key / with another key | `401`; `401` / `403` |
| page created, wrong `If-Match`, `If-None-Match: *` on an existing one | `201`, `412`, `412`; readable after about 1 s |
| package of 40 MB / of 60 MB | `200` in 0.3 s / `413` |
| back to state 1, delete, revoke the key | content back; `200`; `401` |

The key was neither in the app's log nor in `/data`. From outside, the public address answers `401`
without a key. Upload with preview was tried in a real browser against a local instance.

### 12.5 Stage 3: `help` 0.14.0 and `webbau` 0.13.0

Built: the appearance and search engine parts of §7, and §8 as written.

Where the build fills a gap:

- **Accent colour:** one colour is chosen; help shifts it per background (light, dark) until text in it
  reaches a contrast of 4.5:1. Logo: PNG, JPEG or WebP up to 512 KB, no SVG.
- **Search engines:** without an own `https` name everything stays `noindex` even after the tick,
  because there is no canonical address to give. Search results stay `noindex` always. Help
  serves no `robots.txt`; that file belongs to the platform.
- **The reading door** is `/_seite/v1/info` and `/logo`, declared as `calls`. It answers from the
  *published* site only: name, colours, logo, and the pages of menu and footer. An editorial office
  answers `404`, a test outlet says that it is one.
- *Von der Webseite übernehmen* takes only what is ticked, and only addresses under the site's own
  `https` address. Help looks once an hour whether they still exist and marks those that do not.
- **Two kinds of "no" from help:** `404`/`410` means *not public any more*. Everything else (`5xx`,
  `403`, a redirect, no connection) means *not reachable*, and the last fetched text stays.
- **A withdrawn article is remembered.** Otherwise an older version of the site, brought back while
  help is down, would publish the text again. The memory ends when help answers with the article.
- The consent to leave a block out names exactly the blocks the question named. The assistant in the
  chat cannot give it; it gets a sentence that points to the editor.
- *Auf Produktiv übernehmen* sends a finished version and fetches nothing. It is refused if an article
  in that version has been withdrawn since.
- **A withdrawn article leaves the site at the next publication, not by itself** (publishing stays a
  person's step). Whoever has to take a text down at once must publish the site as well.
- Images in SVG are not copied; the light says so. Up to 30 images of 4 MB and 200,000 characters per
  article; longer ones by section.
- Relative links between help pages lead to help's public pages; links that lead nowhere stay text.
- The block uses the same destination family as the outlets of an editorial office. `webbau` asks
  `/status` to tell a help from an outlet.

Tests: `test_look.py` (54) in `help`, `test_hilfeartikel.py` (81) in `webbau`, the latter with an
editorial office and two outlets as real processes; all files of both apps green. The dialogs were
tried in a real browser with both apps running locally.

Measured on `oaap-test`, tenant `vuebung`, with two instances made for it (removed afterwards) and
destinations `app:<instance>` in both directions, through the gateway:

| case | result |
|---|---|
| choose, publish | article on the page, image copied to the site, link to the FAQ leads to help's public page |
| article changed | yellow, "seit der Veröffentlichung geändert"; new text only after publishing |
| help stopped | gateway `502` → yellow; publishing works, the last text stays |
| article deleted; source set back to *signed in* | red; `409` with the question; left out only after consent |
| article public again | published again |
| take over from the site | imprint and privacy page in the footer, with the site's addresses |
| through `app:` with forged roles: internal document, `/admin`, `/edit` | `404`, `403`, `404`/`403` |
| released for search engines | `noindex` gone from the article, canonical address, sitemap; search results still `noindex` |
| accent `#ffcc00` | `#8c7000` on light, `#ffcc00` on dark |

Finding, not changed: help's own reading page shows a nested list flat; `webbau` shows it nested.

### 12.6 In step with the search engine switches that already exist: `help` 0.15.0, `webbau` 0.13.1

Jörg pointed out that instances and the site builder already had switches for search engines; §12.5 had
not been compared with them. Now help has a card *Gefunden werden* with the words of the site
builder's tab *Sichtbarkeit*:

- `/robots.txt` and `/llms.txt` at the root, as routes without a sign-in; `404` while `HELP_PUBLIC` is
  off. This replaces "help serves no `robots.txt`" in §12.5: before, the address led to the sign-in page.
  `robots.txt` names the sitemap and **never shuts search engines out**, because an engine that may not
  fetch a page does not see its `noindex`.
- The choice for AI services (yes, answers only, no) with the lists of the site builder (a test
  compares them); `/llms.txt` once released, unless the choice is *no*.
- Confirmation codes for Google and Bing on the public pages. The property to register is the address
  with `/public/`, since the page before it is behind the sign-in.

**The instance's switches go first:** a test or rehearsal instance stays out of search engines whatever
help says, and help now says so (`OAAP_INSTANCE_CHANNEL`). When the operator shuts AI fetchers out, the
platform answers `/robots.txt` itself, without the sitemap.

`docs/<id>` says `findable`; the site builder's light then names a **whole** article that search engines
find in help as well (one text, two addresses). It blocks nothing.

Not taken over: IndexNow, share image. The two new public routes widen the envelope (RFC-0037), so
every production instance asks for a confirmation at the update.

Measured on `oaap-test` with an instance of its own through the gateway: production (`robots.txt` with
sitemap, `llms.txt`, canonical, code in the head), AI fetchers shut out (platform's `robots.txt`, GPTBot
`403`), test channel (`noindex` from the platform and from help, no sitemap, no `llms.txt`).

## Non-goals

- Editing help pages with an editor in the browser beyond today's text field.
- Writing through MCP (§5), older versions, translations, interactive HTML (RFC-0094).
- Help as a tenant's front (RFC-0115 §18).

## Deutsche Zusammenfassung

- **Kern:** Die Hilfe bekommt eine Liste von **Quellen**, die der Administrator des Mandanten auf der
  Verwaltungsseite pflegt: OAAP-Doku, Hilfen der Apps, beliebige Git-Repos, von außen geschriebene
  Seiten, eigene Notizen.
- **Zwei Schalter je Quelle:** *Reichweite* (angemeldet oder öffentlich) und *Rollenfilter* (an oder
  aus). „Ohne Rollenfilter“ und „ohne Anmeldung“ sind zwei verschiedene Wünsche.
- **Lücke wird geschlossen:** Heute zeigt `HELP_PUBLIC=on` ohne Anmeldung auch Admin-Texte der Apps
  und eigene Notizen. Künftig antwortet öffentlich nur, was ausdrücklich öffentlich gesetzt ist.
- **Git:** beliebig viele Repos, je eines über eine Destination. Das Token eines privaten Repos hält
  die Plattform. Geholt wird der Stand als Archiv; geändert wird nur im Git.
- **Schreiben von außen:** REST mit einem Abo-Schlüssel aus dem Portal, der genau eine Quelle
  beschreiben darf; ZIP-Upload im Browser über denselben Weg, mit Vorschau. Die letzten zehn Stände
  bleiben.
- **Bilder** aus allen Quellen; ein Bild sieht nur, wer ein Dokument dazu sehen darf.
- **Webbaukasten:** Fußzeile der Hilfe verlinkt Impressum und Datenschutz der Webseite, statt sie zu
  kopieren. Umgekehrt ein Baustein „Hilfeartikel“, der beim Veröffentlichen den Text holt, nur aus
  öffentlichen Artikeln.
- **Stufen:** 0 messen, 1 Quellen mit Git, Bildern und Fußzeile, 2 Schreiben, 3 Webbaukasten. Das
  Schließen der Lücke kann vorgezogen werden.
- **Entschieden (22.12., Jörg):** D1–D10 wie empfohlen (§11).
- **Lücke geschlossen (22.12.):** `help` 0.11.0 hat für den öffentlichen Pfad einen eigenen Index nur mit
  der Plattform-Doku. Auf oaap-test antworteten vorher 59 App-Dokumente ohne Anmeldung, jetzt keines.
- **Stufe 0 gemessen:** private Forgejo-Repos, Aufruf durch eine andere App, ein Schlüssel für nur eine
  Schnittstelle und Bilder der Apps funktionieren. Offen ist ein privates GitHub-Repo; dafür fehlt ein
  eigenes Lese-Token. Befund F6: Der Abo-Schlüssel kommt im Klartext bei der App an.
- **Stufe 1 gebaut (22.12., `help` 0.12.0):** Quellenliste auf der Verwaltungsseite, bis zu 20 Git-Repos,
  Bilder, Links in der Fußzeile. Vor dem Öffentlichstellen zeigt die Hilfe die Titel und fragt nach.
  Eine feste Quelle folgt der Konfiguration, bis sie auf der Seite gespeichert wird. Neu: Ist die
  OAAP-Doku öffentlich, sehen auch Angemeldete sie ganz. Aussehen und `noindex` kommen mit Stufe 3.
- **Stufe 2 gebaut (22.12., `help` 0.13.0):** Geschriebene Quellen, per REST mit Abo-Schlüssel oder als
  ZIP im Browser mit Vorschau. Ein Abo schreibt in genau eine Quelle. Die letzten zehn Stände lassen
  sich zurückholen. Entfernen einer solchen Quelle ist endgültig, denn es gibt sie nur dort.
- **Stufe 3 gebaut (22.12., `help` 0.14.0, `webbau` 0.13.0):** Logo, Akzentfarbe und Freigabe für
  Suchmaschinen in der Hilfe; Impressum, Datenschutz, Logo und Farbe von der Webseite übernehmen;
  Baustein „Hilfeartikel“ im Webbaukasten. Ein zurückgezogener Artikel verschwindet beim nächsten
  Veröffentlichen von der Webseite, nicht von selbst; das Veröffentlichen fragt dann nach.
- **Angeglichen (22.12., `help` 0.15.0, `webbau` 0.13.1):** Karte „Gefunden werden“ mit denselben Wörtern wie
  die „Sichtbarkeit“ des Webbaukastens: robots.txt mit Sitemap, KI-Wahl, llms.txt, Bestätigungscodes. Die
  Schalter der Instanz im Portal gehen vor. Der Webbaukasten nennt Artikel, die doppelt gefunden werden.
- **Videos nach Klick (29.12., `help` 0.17.0, §6.1):** Steht `![Titel](YouTube-Adresse)` allein in einem Absatz, zeigt die
  Hilfe eine Fläche „Video abspielen“. Vor dem Klick erfährt YouTube nichts, danach die IP-Adresse und den Rechnernamen der
  Hilfe, nicht die Seite. Nur YouTube, nur ohne Cookies, und nur Seiten mit Video dürfen es einbetten.
