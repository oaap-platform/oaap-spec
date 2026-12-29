# oaap.work.stores — The Store Contract: a Few Verbs, Answered as the Person

- **ID:** `oaap.work.stores`
- **Version:** 0.4.1 (what makes a shelf an area is not its tag, see `area_fields`; `bookstack` 0.4.1). 0.4 (a setup door may name `area_fields`, further fields it wants about an
  area -- `group` and `owner_idp`; the platform sends exactly those and no others; second
  connector that makes areas: BookStack shelves, `bookstack` 0.3.1, RFC-0131 stage 3,
  reference 0.1.456). 0.3 (`about` may declare `create_area` and `area_word`; creating an area
  is not a tool but the connector's setup door, kind `area`, for the tenant admin --
  RFC-0131, reference `forgejo` 15.0.11+oaap.4). 0.2 (`stores_move` and `stores_remove` defined, declared in `about`;
  second connector Forgejo, reference package `forgejo` 15.0.11+oaap.2 — RFC-0121 §10.5).
  0.1 (RFC-0121 stage 1: the verbs, the levels, what a connector
  declares, identity `assertion`, the profile `oaap.work.stores/1` as fixed MCP
  tool names; first connector BookStack, reference `bookstack` 0.2.0)
- **Status:** draft
- **RFC:** [RFC-0121](../rfcs/RFC-0121-stores-and-workspaces.md) (Accepted 2026-11-23)
- **Maturity:** one connector (BookStack) built and measured on `oaap-test`
  2026-11-23 through the MCP gateway's store door (27/27, `oaap-lab/arbeitsraum-messung`)

## 1. Purpose

People keep their work in other systems: a wiki book, a Git repository, a
project folder. A **connector** makes one kind of such system answer the same
few verbs, so that the MCP gateway's store door (`oaap.work.workspaces`) and,
through it, a chat can read and write there **as the person** — on the system
itself, with the person's rights there. Nothing is copied or synchronised, and
no list of rights is kept above the system.

## 2. Words and levels

| Level | Meaning | BookStack |
|---|---|---|
| store kind | one connector | `bookstack` |
| store system | one installation, registered in the gateway | an instance |
| area (optional) | a grouping of stores | shelf |
| store | what a workspace mounts | book |
| folder | a container in a store | chapter (one level) |
| document | text with a revision | page |

A connector names its product's own words for the levels in `about`. A level
the product lacks is absent.

**Paths.** `/folder/…/document`, `/` as separator; no `..`, no `.`, no hidden
names. The connector maps a path to its product (BookStack: the slugs its
addresses show, at most `/chapter/page`).

## 3. Interface

A connector is an MCP server — normally an MCP source of the platform
(`oaap.apps.runtime` 2.32, procedure I/A) — that offers the verbs as tools with
these **fixed names** (profile `oaap.work.stores/1`):

| Tool | Arguments | Answers |
|---|---|---|
| `stores_about` | — | `kind`, `profile`, `product`, `version`, `levels{area,store,folder,document}`, capabilities (§3.1), `identity` |
| `stores_areas` | — | `areas[{id,title}]` the person may see |
| `stores_stores` | `area?`, `offset?` | `stores[{id,title,description}]`, `total`, `next` — paged, as the person |
| `stores_list` | `store`, `path` | `items[{name,kind: folder|document,title}]` of one folder; never recursive |
| `stores_read` | `store`, `path` | `text`, `format` (`markdown`|`html`), `revision`, `title`, `updated_by`, `updated_at`, `url` |
| `stores_write` | `store`, `path`, `text`, `revision?`, `title?` | `path`, `revision`, `created` — an existing document only with the revision it was read at |
| `stores_folder` | `store`, `path`, `title?` | `path`, `title` |
| `stores_search` | `store`, `query`, `path?` | `hits[{path,title,snippet}]` inside the store or folder, as the person |
| `stores_may` | `store`, `path?` | `read`, `create`, `update`, `remove`: `true`, `false` or `null` (unknown) — answered by the product |
| `stores_entry` | `store` | `path` of the document a reader begins with, or `null` |
| `stores_create_store` | `title`, `area?` | `id`, `title` — only if declared |
| `stores_move` | `store`, `path`, `to`, `title?` | `from`, `path`, `kind` (`document`|`folder`), `files` — only if `move` is declared |
| `stores_remove` | `store`, `path`, `revision`, `title?` | `path`, `removed`, `note` — only if `remove` is declared |

**Move** (0.2) renames a document or a folder inside one store. If `to` is an
existing folder, the source goes into it. It never overwrites: an existing
target is refused. A folder is not moved into itself. A connector whose product
has history moves in **one** change (Forgejo: one commit), so a reader never
sees a copy beside its original. It may refuse a folder larger than it can move
in one change and says so.

**Remove** (0.2) deletes **one document** with the revision it was read at; a
stale or missing revision is refused and names the current one. `remove` in
`about` says how far it goes: `documents` (folders are refused) or `true`. A
connector says in `note` whether the product keeps the document in its history.

`history` stays a reserved name.

**Read** may add two fields (clarified 2026-12-22, BookStack 0.4.0): `converted: true` when the
product holds another format and the connector translated it to Markdown without loss, and
`only_read` with a sentence when it cannot and the document stays `html`. A write to such a
document is refused with the same reason. A connector never drops formatting silently.

A refusal is a tool result with `isError: true` and one sentence in German for
the person — never a stack trace, never an address or credential.

**`never: decide`.** A connector never returns who may read what for someone
else to enforce. Whoever needs that answer asks `stores_may`, as the person.

### 3.1 What a connector declares in `about`

`revisions` (bool), `history` (bool), `folders` (`none`|`one`|`any`), `move`,
`create_store`, `propose` (bools), `remove` (`false`|`documents`|`true`), `binary` (`none`|`listed`),
`sections` (bool: the product edits sections itself), `may` (`full`|`read`:
how much of `stores_may` the product can answer before a write), `origin`
(`author`|`trailer`|`summary`: what the product keeps of a write's origin),
`identity` (§3.2). The store door offers only what is declared; nothing is
emulated silently.

Since 0.3: `create_area` (bool) and `area_word` (the product's word, e.g.
„Organisation“). An area is created only through the connector's setup door
(`oaap.apps.runtime`, RFC-0104), kind `area` with `id`, `title?`, `owner` (the
login of a person who has signed in to the product), `visibility?`
(`private` default); an existing area is `present` and never changed; the
door removes none. The platform checks the tenant's name rule before (RFC-0131
D5).

Since 0.4: the door's answer to a GET without a kind may carry `area_fields`, a
list of further fields it needs about an area. Two are defined: `group` (a
team's realm group, `/Teams/<slug>`; never for the company) and `owner_idp`
(`"<issuer> <sub>"` of the owner's binding at the tenant's provider, for a
product that knows its people only by subject -- never matched by name,
RFC-0041 K4). The platform sends a field only when the door names it, and a
door that names none gets the five fields above (Forgejo refuses unknown
fields). Where `owner_idp` is wanted and the owner has no binding, the
platform refuses before calling the door. BookStack (`bookstack` 0.3.1): an
area is a shelf tagged `oaap-area=<name>`; with `group` only the role of that
group (made like „Editor“ when missing) sees and changes it, everyone else
nothing (rights hang on roles in BookStack, ownership alone grants none --
measured 2026-12-05); a book made into such a shelf through
`stores_create_store` gets the shelf's rights (BookStack does not inherit them
from the shelf), or is removed again. Whoever may create shelves can set the
tag, so the tag proves nothing (0.4.1): `present` is the shelf the door made
(it keeps the number) or one whose owner and rights are exactly those asked
for; any other tagged shelf is `conflict` and named, and is not listed as an
area.

These fields stand at the top level of the answer (Forgejo). A connector may
also put them into an object `capabilities` (BDT-TEAM 0.903); the gateway
reads both since mcp-gateway 0.49.1, and a field at the top level wins
(clarified 2026-11-25). `stores_create_store` answers the new store's `id`;
`store` is read as the same.

### 3.2 As the person

| Identity | Meaning | 0.1 |
|---|---|---|
| `assertion` | the platform names the person (`X-OAAP-User`, `X-OAAP-User-Idp` = `<issuer> <sub>`); the connector maps it to the product's account | yes |
| `personal` | the person stored a credential once (procedure U) | reserved |

There is **no** shared technical user for content. A call without a person is
refused. BookStack: the account whose `external_auth_id` equals `sub`, created
by BookStack at the person's first sign-in through the realm; the issuer must
be the wiki's; the connector mints a short-lived token for that account
(RFC-0110 §3.1 `act_as`) and calls BookStack's API with it.

## 4. Configuration

None of its own. The connector learns the issuer it accepts from the instance
(`OAAP_OIDC_ISSUER`, RFC-0091). The tenant admin registers the store system in
the MCP gateway (`oaap.work.workspaces` §2).

## 5. Security requirements

1. **The product decides.** Every answer and every write is the product's,
   made with the person's own account.
2. **No call without a person** (§3.2); no technical user for content.
3. A connector keeps any credential it uses for the person in memory only and
   removes what it created at start.
4. Paths are checked before they reach the product (§2).
5. A refusal never names an address, a credential or another person's data.

## 6. Conformance

1. Without `X-OAAP-User-Idp` (or with another issuer) every verb is refused and
   the product is not called.
2. Two persons with different rights get different `stores`, `list`, `read`
   and `search` answers.
3. `stores_write` on an existing document without a revision, or with an old
   one, is refused and names the current revision.
4. A path with `..`, a hidden name or more levels than declared is refused.
5. A product's refusal (no right) comes back as a sentence, not as "not found",
   when the product says so (BookStack: a role without "access system API").
6. (0.2) `stores_move` onto an existing path is refused and changes nothing; a
   person with read access only is refused by the product.
7. (0.2) `stores_remove` without a revision, with an old one, or on a folder
   (with `remove: documents`) is refused and the product is not changed.

## 7. Dependencies

`oaap.apps.runtime` (MCP door, procedure I), `oaap.core.identity` 2.12
(`X-OAAP-User-Idp`), `oaap.ai.mcp-gateway` (the caller), RFC-0110 (the wiki's
adapter answers this contract, D9).

## 8. Maturity

0.1: BookStack connector in the package `bookstack` 0.2.0, measured
2026-11-23. Forgejo connector in `forgejo` 15.0.11+oaap.1 (2026-11-24), with
move and remove in 15.0.11+oaap.2 (2026-11-25, RFC-0121 §10.5). PCH, BDT and a
system outside the tenant (`personal`) follow (RFC-0121 §10).

## Deutsche Zusammenfassung

**Wozu.** Ein Konnektor macht ein System, in dem Menschen ihre Arbeit ablegen
(Wiki, Git, Projektordner), über wenige feste Verben ansprechbar: was gibt es,
lesen, schreiben, Ordner anlegen, suchen, „was darf ich hier“, Einstieg. Jeder
Aufruf läuft **als die Person** direkt am System; das System entscheidet allein.
Nichts wird kopiert, nirgends liegt eine Rechteliste.

**Ebenen.** Ablagetyp → Ablagesystem → Bereich (optional) → Ablage → Ordner →
Dokument. BookStack: Regal, Buch, Kapitel (eine Ebene), Seite. Pfade sind
`/kapitel/seite`.

**Schnittstelle.** MCP-Werkzeuge mit festen Namen `stores_about`,
`stores_stores`, `stores_list`, `stores_read`, `stores_write`, `stores_folder`,
`stores_search`, `stores_may`, `stores_entry`, `stores_create_store`; seit 0.2
`stores_move` (verschieben/umbenennen, überschreibt nie, bei Forgejo ein Commit)
und `stores_remove` (eine Datei mit der gelesenen Revision, keine Ordner). Ein
Schreiben auf ein bestehendes Dokument nennt die gelesene Revision. Was ein
Konnektor kann, sagt er in `about`; das Gateway bietet nur das an. Die Angaben stehen oben in der Antwort oder in einem Objekt `capabilities`; das Gateway liest beides (seit 0.49.1).

**Als die Person.** 0.1 kennt nur `assertion`: Die Plattform nennt die Person
mit ihrer Realm-Kennung; der BookStack-Konnektor findet daran das Konto und
arbeitet mit einem kurzen Token dieses Kontos. Ohne Person kein Aufruf, kein
technischer Benutzer für Inhalte.

**Reife.** Ein Konnektor (BookStack, Paket 0.2.0), am 23.11.2026 auf oaap-test
durch die Ablagetür des Gateways gemessen (27/27).

**Nachtrag 0.3 (05.12.2026, RFC-0131):** `about` kann `create_area` und
`area_word` nennen. Einen Bereich (bei Forgejo eine Organisation) legt nur der
Mandanten-Admin über die Einrichtungstür des Konnektors an (Art `area`), nicht
ein Werkzeug im Gespräch.

**Nachtrag 0.4.1 (29.12.2026):** Das Schlagwort allein macht ein Regal nicht zum
Bereich; es kann jeder setzen, der Regale anlegen darf. Es zählt das Regal, das
die Einrichtung angelegt hat, oder eines mit genau passendem Besitzer und
passenden Rechten. Sonst meldet die Tür einen Konflikt.

**Nachtrag 0.4 (05.12.2026, RFC-0131 Stufe 3):** Eine Einrichtungstür kann in
`area_fields` nennen, was sie über einen Bereich zusätzlich braucht: `group`
(die Realm-Gruppe des Teams) und `owner_idp` (die Anmeldung des Owners am
Realm, `"<issuer> <sub>"`). Die Plattform schickt genau diese Felder und nur an
diese Tür; Forgejo bekommt weiter die fünf. Zweites System mit Bereichen: das
Wiki (BookStack 0.3.1), ein Bereich ist ein Regal. Mit Gruppe sieht und ändert
es nur die Rolle dieser Gruppe; ein Buch, das „Neu…“ in ein solches Regal
legt, bekommt dieselben Rechte, sonst wird es wieder entfernt -- BookStack
vererbt die Rechte eines Regals nicht an seine Bücher (gemessen).
