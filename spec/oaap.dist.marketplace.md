# oaap.dist.marketplace — Digital Assets with Channels, Visibility and Entitlements

- **ID:** `oaap.dist.marketplace`
- **Version:** 0.7 (RFC-0161 stage 3: the asset type `oaap-content`, §6b); 0.6 (RFC-0077 §17.5: the operator's limit for reading raw text from other sites, §6d); 0.5 (RFC-0077 §17:
  quality gate, readable formats, error reports, §6d); 0.4 (RFC-0077 §16: vendors, entries with drafts and editions, the public
  read API, the switch for public pages, §6c); 0.3 (RFC-0077 §15.8/§15.9: landscapes and categories, the
  asset type `oaap-profile`, texts per language, the secret gate, review with
  four eyes, share link, partner light, the catalog's follow list, §6b);
  0.2: the store front -- search and facets after the access rule, images,
  Markdown, access requests; 0.1: model, the access rule, publishing API, feed,
  the catalog's mirror mode
- **Maturity:** draft
- **Reference:** `oaap-apps/apps/marketplace` 0.7.2,
  `oaap-apps/apps/package-catalog` 0.3.0
- **RFC:** RFC-0077 (Accepted 2026-11-11)

## 1. Purpose

A marketplace distributes **digital assets** to people and machines. An OAAP
app package is one asset type (`oaap-app`); others exist beside it (`file`).
Nodes take OAAP packages through their **package catalog**, which follows the
marketplace's feed — the node itself does not change.

## 2. Model

- An **asset** has an id (`[a-z0-9][a-z0-9-]{1,38}[a-z0-9]`), a type, title,
  summary, description, a **visibility** and a set of **free channels**.
- A **release** (asset × version, `x.y.z[-pre]`) is **immutable**. The same
  version with the same primary file is idempotent (`200`); with a different
  file it MUST be refused (`409`). A version MUST NOT be reused, not even
  after a yank.
- **Files** are stored by their SHA-256; the hash is the key.
- **Channels** are global names (default `stable`, `beta`). A channel is a set
  of **placements** (release × channel), never a copy. The channel's
  **current release** is the highest non-yanked version placed in it
  (numeric ordering: `1.2.10` after `1.2.9`, `1.0.0` after `1.0.0-rc1`).
- **Yank** = recall with a **required reason**, kept in the event log. A
  yanked release MUST NOT be placed into a channel again.

## 3. Seeing is not obtaining — the access rule

For one principal (a person or machine as the platform names it) and one
asset there are three states. **Groups have no source today:** the platform
sets no `X-OAAP-Groups` (`oaap.core.identity` 2.6) and the gateway strips a
client-sent one (reference 0.1.296). A grant or visibility entry of kind
`group` is stored but matches nobody until the platform names groups
(marketplace 0.3.1; until then the app believed a client-sent header —
measured 2026-11-17, without effect on any live node).

| State | Listed, searchable, detail | Download, feed |
|---|---|---|
| hidden | no — `404`, never `403` | no |
| visible, locked | yes | no |
| obtainable | yes | yes, on the channels it covers |

- **Visibility** per asset: `anyone` | `signed-in` | a list of principals
  (users, groups). A principal with an entitlement for the asset also sees it.
- **Obtainable** on channel *c*: visible **and** (*c* is a free channel of the
  asset **or** the principal holds a non-expired **entitlement** covering *c*).
- A new asset starts **visible, locked** (`anyone`, no free channel).
- Operators (`admin`, `server_admin`) see and obtain everything.
- The rule MUST live in **one function** that every read path calls — list,
  search, detail, download, feed, public API, statistics. Filtering MUST
  happen **before** counting: a hidden asset changes no number.
- On a **public** route the platform sends no identity; the implementation
  MUST NOT read identity headers there either.

## 4. Publishing

All under `/api/v1/` (session or platform API key; RFC-0027):

| Method and path | Does |
|---|---|
| `POST /api/v1/releases` | multipart `file`, `type` (default `oaap-app`), `channels`, `notes`; for `file` also `asset`, `version` |
| `POST /api/v1/assets/{id}/releases/{v}/channels/{ch}` | place |
| `DELETE /api/v1/assets/{id}/releases/{v}/channels/{ch}` | remove a placement |
| `POST /api/v1/assets/{id}/releases/{v}/yank` | `{"reason": …}` required |
| `PUT /api/v1/assets/{id}` | title, summary, description; visibility and free channels by an operator only |

- For `oaap-app` the asset id and version come from `oaap-app.yaml` inside the
  ZIP. The ZIP MUST be inspected without unpacking or running anything; an
  archive with absolute paths, `..`, links, no manifest or an invalid version
  MUST be refused with a sentence, storing nothing.
- **Who may publish:** a publisher right (user or group × asset pattern such
  as `hbvp` or `oaap-*` × channels), granted by an operator.
- A client `tools/publish.py` takes the key from a file or `OAAP_KEY`, never
  from the command line.

## 5. The feed

`GET /feed/v1/oaap-apps?channel=<ch>` (a signed-in caller, usually a machine
user with an API key):

```json
{"schema": "oaap.marketplace.feed/0.1", "name": "…", "channel": "stable",
 "generated_at": "…",
 "apps": [{"id": "…", "name": "…", "version": "…", "released": "YYYY-MM-DD",
           "summary": "…", "description": "…",
           "package": {"url": "files/<sha256>", "sha256": "…", "size": 0}}],
 "withdrawn": [{"id": "…", "version": "…", "reason": "…"}]}
```

- One entry per OAAP app **obtainable** by the caller on that channel: its
  current release. `package.url` is relative to the feed and MUST be
  `files/<sha256>`.
- `withdrawn` lists yanked releases that were placed in that channel.
- `GET /feed/v1/files/<sha256>` serves the file under the same rule.
- An `ETag` over the feed; `If-None-Match` answers `304`.
- The marketplace records per recipient and channel the last poll and what it
  offered — "offered and fetched", never "installed".

## 6. The package catalog's mirror mode

- The catalog declares a destination need `upstream` (kind `http`). The
  operator binds it with **bearer** authentication = the machine key; the key
  lives in the destination, never in the catalog's configuration or storage.
- Each poll fetches the feed through the destination and **follows no
  redirect**. For every version the catalog does not hold it downloads
  `files/<sha256>` through the destination, checks **size and SHA-256 against
  the feed** and **id and version against the manifest inside**, and only
  then takes it in with the catalog's own rules (never overwrite).
- `CATALOG_UPSTREAM_RELEASE`: `auto` releases on arrival (default), `hold`
  leaves it to the operator.
- A version in `withdrawn` that is released locally is **unreleased** with
  `auto`, the reason in the catalog's audit log; it is never deleted, and
  instances that run it are not touched. With `hold` it is only marked.
- Without a bound destination the catalog behaves exactly as before.

## 6a. The store front (0.2)

- **Search** covers id, title, summary, description and tags (full text,
  diacritics folded, prefix per word; a substring search where the database
  has no full-text index). **Facets:** type, category, tag, channel. A
  facet's counts take every OTHER chosen facet into account, and every count
  is made **after** the access rule (§3) -- a hidden asset changes no number.
- **Asset fields:** tags and categories (lowercase slugs), links (http(s)
  only), licence, publisher, an icon and up to 8 screenshots.
- **Description and release notes are Markdown.** Everything is escaped
  first; then a few forms get their tags. Raw HTML appears as text; a link
  that is not http(s), a fragment or a relative link becomes text.
- **Images:** PNG, JPEG, WebP only, recognised by their first bytes, at most
  5 MB; never SVG (except pictures of an entry, §6d). An image is served with its fixed type, `nosniff`,
  `Content-Security-Policy: default-src 'none'; sandbox`, and only to a
  principal who may see an asset that carries it (`404` otherwise). A file
  no release and no image refers to any more is deleted.
- **Access requests:** a signed-in principal may ask for an asset it sees
  but cannot obtain, naming a channel and a note. One open request per
  principal and asset; asking again amends it. An operator grants (this
  creates the entitlement, noting the request) or rejects -- a rejection
  MUST carry an answer, which the principal sees on the detail page.
- Writing metadata and images: the asset's publishers and operators;
  visibility and free channels: operators only.

## 6b. Setup templates, languages, the gate, review, sharing (0.3)

- **Landscapes and categories.** A landscape (`oaap` fixed, others configured)
  groups categories; a category of the landscape `default` is cross-cutting.
  An asset is in any number of each. Both are facets, and so is the derived
  **content** (OAAP app, setup template, and for `file` the kind of its file).
  Assigning an unknown landscape or category is refused (`400`).
- **`oaap-profile`** (setup template): one JSON file `oaap.tenant-profile/1`,
  at most 256 KB; asset id and release version come from the profile's `id` and
  `version` (required here). The node checks the profile again on upload.
- **Texts per language:** `{lang: {title, summary, description}}`, release
  notes as `notes_i18n`. English is the base. A reader gets the asked language,
  else `en`, else the first one present, with a hint when it fell back.
- **The gate:** every check-in and every listing change is scanned BEFORE it is
  stored -- secret file names in packages (RFC-0084 categories `env`, `vcs`,
  `keys`, `cloud`), secret patterns in every text, and in profiles a parameter
  of kind `secret` or a literal value for a secret-looking key. A finding is
  `422` naming place and rule and MUST NOT contain the value; the event log
  records place and rule only. Image metadata (EXIF, XMP, IPTC, PNG text, WebP
  EXIF/XMP) is removed before storing; the SHA-256 is that of the cleaned image.
- **Review** (`MARKET_REVIEW=on`): a new release counts -- channel, feed,
  download, public page -- only once approved. Reviewers are principals the
  operator names; a reviewer MUST NOT decide a case it authored. Verdicts
  `approve`, `reject`, `escalate`; an escalated case, or one open longer than
  `MARKET_REVIEW_ESCALATE_HOURS`, is decided by an operator (recorded as such,
  also for the operator's own case). A listing change by a non-operator is
  visible at once and opens a case afterwards. API: `GET /api/v1/reviews`,
  `GET /api/v1/reviews/{id}` (with the case's files and images),
  `POST /api/v1/reviews/{id}`. The marketplace calls no model itself.
- **Sharing:** the canonical link `<origin>/assets/<id>` (origin from
  `MARKET_PUBLIC_URL` or the request) and a QR code of it. The feed carries
  `origin`. The **package catalog** (0.3) takes a pasted link, compares its
  host with the `origin` the bound marketplace states through the destination,
  never requests the pasted address, and puts the id on its follow list;
  `CATALOG_UPSTREAM_SCOPE=followed` mirrors only that list.
- **Partner light:** a principal who may publish into an asset may answer its
  access requests (an answer may carry a link, shown to the requester only)
  and grant or revoke entitlements for it, in the channels it may publish
  into. Visibility stays the operator's.

**Content packages (0.7, RFC-0161 stage 3).** Asset type `oaap-content`: a ZIP as `oaap.apps.runtime` 2.55.2 describes it. Id,
version, title and summary come from `oaap-content.json`. The marketplace checks the form of the package and of each content,
and the secret gate reads every file. It names the contents with their types on the page and does not judge a body; the node
checks again on upload. A type the marketplace does not know is no reason to refuse.

## 7. Security

- Nothing uploaded is executed or unpacked to disk.
- Downloads: `Content-Disposition: attachment`, `application/octet-stream`
  unless the type is on a short safe list, `X-Content-Type-Options: nosniff`.
- Cross-site POSTs are refused (`Origin` / `Sec-Fetch-Site`).
- No IP address is stored.

## 8. Conformance tests (described)

N1–N10 of RFC-0077 §15.8.11, measured on `oaap-test` on 2026-11-12
(RFC-0077 §15.9). M1–M12 of RFC-0077 §15.4, measured on `oaap-test` on 2026-11-11 (RFC-0077
§15.6): check-in, idempotence and `409`, refusals, publisher rights, the three
states, entitlement × channel, mirror → store → install, update, yank →
unrelease with the instance untouched, a large package through the
destination proxy, `hold`, hidden assets.

## 6c. Vendors, entries, public reading (0.4)

- A **vendor** has an id, a profile and members. A user MUST belong to at most one vendor and MUST only
  reach that vendor's entries; others answer `404`.
- An **entry** (asset type `entry`) has a draft and editions. A draft, including its pictures and files,
  MUST NOT be reachable by anyone but its vendor and the operator.
- An **edition** freezes texts, pictures, files and links. Its version MUST be higher than every earlier
  one and MUST NOT be reused. Publishing an unchanged draft MUST NOT create an edition.
- Unless the operator lets the vendor publish, an edition and a change of the profile wait for the
  **operator**. The vendor MUST be able to read the decision and its reason.
- Input over a limit MUST be refused with the field and the limit, never cut.
- The public read API MUST show only editions in force, page its results and state the total. It MUST stay
  reachable when the operator switches the public pages off.

## 6d. Quality gate, formats, reports (0.5)

- **Quality gate.** An edition of a vendor that may publish takes effect at once only without findings. With
  findings it waits for the operator, and the answer MUST name them (`problems`). Findings: a language
  without title, summary or description; no category; a picture named in a text and missing in the entry; a
  picture on another server; no picture, if the operator requires one.
- An operator approving by hand MAY approve in spite of findings. The administration MUST show how many
  editions wait, and MUST offer the decision on the entry itself.
- **Publishing again** what waits unchanged MUST apply the rights of now, not those of the first attempt.
- **Formats.** Markdown, YAML, JSON, SVG and text files of an entry are readable rendered and raw. YAML, JSON,
  SVG and the UTF-8 encoding MUST be checked at the upload. Raw text is served as `text/plain`; rendered HTML
  is escaped and served under a sandbox policy.
- **Raw text for other sites (0.6).** Raw text of a public file MUST be readable from any site, up to a limit the
  **operator** sets for the whole marketplace; a vendor MUST NOT be able to change it. The limit MUST be
  separate from the size up to which the pages show a file. Above it the raw address MUST be missing in the
  read API and MUST answer `413`; the download stays.
- **SVG** is accepted for entries only, and only passive: no script, no event attribute, no `foreignObject`, no
  DOCTYPE, no address outside the file. It is shown as an image only.
- **Pictures in a text** are pictures of the same entry, by name. Nothing is loaded from another server.
- **Reports.** A signed-in reader MAY report an error on an asset it sees. Reports without a sign-in are off
  unless the operator allows them, and then limited per asset and per day; no address is stored. The vendor reads and
  answers reports on its own entries only and MUST NOT learn who reported.
- **Storage** per vendor is limited; an upload beyond it is refused (`413`) and stores nothing.
- An earlier approved edition is publicly readable until it is withdrawn.

## Deutsche Zusammenfassung

**0.6 (Abruf durch andere Web-Apps):** Der Betreiber stellt für den ganzen Marktplatz ein, bis zu welcher Größe andere
Web-Apps eine Textdatei abrufen dürfen (Vorgabe in der App: 20 MB). Die Ansicht auf der Seite hat ihre eigene
Grenze. Darüber fehlt die Adresse, der Abruf antwortet `413`, der Download geht weiter.

**0.5 (Qualitätsprüfung, Formate, Meldungen):** Darf ein Urheber selbst veröffentlichen, gilt eine Fassung nur ohne
Befund sofort; sonst wartet sie, und die Antwort nennt die Befunde. Markdown, YAML, JSON, SVG und Text sind
dargestellt und roh lesbar und werden beim Hochladen geprüft. SVG nur ohne aktive Inhalte. Leser melden Fehler,
ohne Anmeldung nur, wenn der Betreiber es erlaubt; der Urheber beantwortet sie, ohne den Namen zu sehen.

**0.7 (Inhaltspakete):** Neuer Typ `oaap-content`: ein ZIP mit Flows, Prozessen und Vorlagen ohne eigene App. Kennung und
Texte kommen aus dem Paket, die Seite nennt die Inhalte. Eingerichtet wird im Portal des Mandanten, nach einer Vorschau.

**0.4 (Einträge von Urhebern):** Ein Urheber pflegt nur seine Einträge. Entwürfe sind nirgends öffentlich,
Fassungen unveränderlich. Ohne eigenes Recht zum Veröffentlichen wartet alles auf den Betreiber. Die
Lese-API bleibt erreichbar, wenn die öffentlichen Seiten abgeschaltet sind.


**0.3 (MVP Aufbau-Vorlagen):** Landschaften (`oaap` fest) und Kategorien
(auch übergreifend über `default`) sind Facetten, dazu der Inhaltstyp. Neuer
Typ `oaap-profile` für Aufbau-Vorlagen. Texte gibt es je Sprache, Englisch ist
die Basis. Eine Sperre prüft vor jedem Speichern auf Geheimnisse und antwortet
mit Ort und Regel, nie mit dem Wert; Bild-Metadaten werden entfernt. Mit
Review zählt ein Release erst nach der Freigabe durch einen zweiten
Prinzipal; Eskalationen entscheidet der Betreiber. Teilen über einen Link und
einen QR-Code. Der Paketkatalog nimmt den Link und folgt genau dieser App,
ohne den Link selbst aufzurufen. Anbieter beantworten Anfragen und vergeben
Berechtigungen für ihre eigenen Assets.

**0.2 (Schaufenster):** Suche über Name, Beschreibung und Schlagworte, auch
ohne Umlaute; Facetten zählen erst nach der Sichtbarkeitsregel. Beschreibung
und Notizen sind Markdown, aber nie aktives HTML. Bilder nur PNG/JPEG/WebP
nach Inhalt, kein SVG, und nur so sichtbar wie ihr Asset. Wer etwas sieht,
aber nicht bekommt, kann eine Freischaltung anfragen. Der Betreiber schaltet
frei, das erzeugt die Berechtigung, oder lehnt mit einer Antwort ab.

**0.1:**

Ein **Marketplace** verteilt digitale Assets. OAAP-Pakete sind ein Typ
davon. Releases sind unveränderlich und liegen unter ihrem SHA-256.
Kanäle (`stable`, `beta`) zeigen auf Releases. Ein Rückruf braucht einen
Grund. Für jede Person oder Maschine ist ein Asset *verborgen* (404),
*sichtbar, gesperrt* oder *beziehbar*. Die Regel steht in **einer**
Funktion, und gefiltert wird vor dem Zählen. Eingecheckt wird per API mit
einem Plattform-Schlüssel, nur mit einem Recht zum Veröffentlichen. Der
**Paketkatalog** eines Knotens folgt dem Feed über eine Destination mit
Bearer-Schlüssel. Er prüft Größe, Prüfsumme, Id und Version, bevor er etwas
aufnimmt, und gibt es frei (`auto`) oder wartet (`hold`). Zurückgerufenes
nimmt er aus der Freigabe, nie aus dem Speicher. Der Knoten selbst ändert
sich nicht.
