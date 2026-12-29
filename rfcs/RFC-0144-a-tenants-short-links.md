# RFC-0144: A Tenant's Short Links — a Service the Platform Knows, and Campaigns You Can Measure

- **Status:** **Accepted (2026-11-28)** — direction decided by Jörg the
  same day, D1–D8 all as recommended („Ja, wie empfohlen“).
  **Stage 0 measured 2026-11-28 (§9)** — create, click, statistics through
  a platform key; W1–W4 for stage 1.
  **Amended 2026-11-28 (§10, §11):** hierarchical campaigns in the
  provider, shared through the twin (Jörg's addition); campaigns built
  in the Wegweiser 0.7.0 and measured on oaap-test; D9–D12 decided as
  recommended the same day.
  **Stage 1, platform half, built and measured 2026-11-28 (§12)** —
  reference 0.1.410, Wegweiser 0.8.0: the tenant's service, the door, the
  contract; W1–W4 answered.
  **Stage 1 complete 2026-11-28 (§13)** — reference 0.1.411, Wegweiser
  0.8.1: the instance's tab *Kurzlinks* and the tenant settings' page
  *Kurzlinks*, measured on oaap-test.
  **Stage 2, first part, 2026-11-28 (§14)** — reference 0.1.412: the daily
  pull, series per link and campaign, the tab, the tenant page, the weekly
  report; measured on oaap-test; W5 found.
  **W5 closed, 2026-11-28 (§15)** — Wegweiser 0.8.2: automated fetchers are
  no calls; measured on oaap-test.
  **Stage 4, phone half, built 2026-12-04** — reference 0.1.422: the
  screen *Kampagnen*, pause/resume/retarget with the fingerprint, bound
  Verantwortliche make links for their instance (RFC-0142 §20, B29–B33).
  **The chat half built 2026-12-04** — reference 0.1.423 (RFC-0142 §21).
  **Stage 3 built 2026-12-04 (§16)** — reference 0.1.424: `link.surge`,
  `link.dead`, the daily check of the targets; **measured on oaap-test the
  same day** — stage 3's „done when“ holds.
  **Stage 2, follow-through, built 2026-12-04 (§17)** — reference 0.1.425,
  Wegweiser 0.9.0 (contract 0.2): `utm_campaign`/`utm_source`, arrivals
  in the page statistics, the tenant page and the weekly report;
  **measured on oaap-test the same day**, with one finding fixed in
  0.1.426 (the gateway's access log dropped the campaign key).
  **Stage 2 complete, built 2026-12-04 (§18)** — reference 0.1.427: the
  twin mirror (§11) and the campaigns in the picture of the situation;
  **measured on oaap-test the same day** — stage 2's „done when“ holds.
  **Amended 2026-12-12 (§19), contract 0.3:** a label of the creator's
  own (`ref`, with upsert), „valid from“ and a page before the start and
  after the end for redirects — asked for by hbsha (sponsor advertising),
  decided by Jörg the same day; Wegweiser 0.10.0, measured on oaap-test
  through the door; hbvp has its service (`hbvp-kurzlinks` on oaapx01).
- **Date:** 2026-11-28
- **Authors:** Jörg (the need: „apps shortlinks erzeugen können und wir
  dadurch eine messbarkeit und den Erfolg von kampagnen … messen, informiert
  werden und diese informationen … im Verlauf auswerten können“), Claude
  (design)
- **Depends on:** the Wegweiser app (`oaap-apps/apps/wegweiser`, 0.6.2:
  areas, links, QR, REST API `/api/v1` with platform API keys, per-link
  statistics), RFC-0043 (an instance's names), RFC-0027 (API keys), I-81
  (page statistics), RFC-0080 (notifications), RFC-0143 (people bound to
  instances), RFC-0142 (the situation on the go)
- **Changes (when accepted):** `oaap.core.tenant` (the tenant's short-link
  service), `oaap.apps.runtime` (a manifest need `shortlinks` and an offer
  `provides: shortlinks`), a contract `oaap.work.shortlinks`,
  `oaap.core.notifications` (two types), `oaap.core.portal`, the Wegweiser
  app (campaigns, the platform's door), `oaap.data.twin` (platform types
  `Campaign`, `ShortLink`, §11)

## Summary

The page statistics say *that* people come to a site; a short link says
*from where* — the flyer, the Instagram post, the newsletter. The Wegweiser
already makes short links with QR codes and counts their use, but it is an
app like any other: other apps cannot ask it for a link, and nobody sees
its numbers next to the site's.

This RFC makes the Wegweiser **the tenant's short-link service, known to
the platform**. A tenant names one instance as its service. **Apps of the
tenant ask the platform for a short link** (a manifest need) with a
campaign, a channel and a target; the platform creates it in the tenant's
Wegweiser and remembers which instance it belongs to. The clicks per day
come back into the **picture of the situation** (RFC-0142), the weekly
report and the portal — **per link and per campaign, over time** — and the
people who look after the instance (RFC-0143) see them. Two notifications
tell them when a campaign **takes off** or a printed link **points to a dead
page**.

## 1. The tenant's short-link service

- The tenant record carries `shortlinks: {instance, since, by}`: one
  production instance of the tenant that **provides** short links. Set by
  the `tenant_admin` or the `server_admin` in the portal (tenant settings,
  card *Kurzlinks*) or `oaap tenant shortlinks <tenant> <instance>|off`;
  log `tenant.shortlinks`.
- An app **provides** the service by declaring `provides: [shortlinks]` in
  its manifest and answering the contract `oaap.work.shortlinks` (§3) — the
  Wegweiser is the first, not the only one (capability first).
- The platform checks the instance is the tenant's, production, and
  answers the contract's `GET /…/about` before the setting is accepted.

## 2. Apps ask for short links

- An app declares the need `shortlinks` in its manifest. Its instances may
  then call the platform's door (inside the node, authenticated as the
  instance — the credential is measured in stage 0) to **create, list,
  pause, resume and retarget** links. The app never talks to the Wegweiser
  directly and needs no key of its own.
- **Create:** `{target, campaign, channel, title, key?}` → `{url, qr_svg,
  id}`. `target` must be https; a target on one of the tenant's own
  instances is marked as such (follow-through, §4). `channel` from a short
  list (`web`, `social`, `print`, `mail`, `chat`, `other`) so campaigns can
  be compared.
- The platform keeps for each link its **owner instance**, campaign,
  channel, creator and the Wegweiser's id (`apps/shortlinks/<tenant>.json`).
- People create links too: in the portal (an instance's tab *Kurzlinks*,
  for its *Verantwortliche* and the `tenant_admin`) and in the Wegweiser's
  own UI as today. Links made in the Wegweiser's UI appear in the platform's
  view through its listing, without an owner instance.

## 3. The contract `oaap.work.shortlinks`

What a provider answers to the platform (service credential of the
platform, scoped to one area of the provider reserved for it):

| Call | Purpose |
|---|---|
| `GET about` | name, version, the hosts links are made under (RFC-0043) |
| `GET campaigns` | the campaign tree: key, parent key, title, period, archived (§10) |
| `POST campaigns`, `PATCH campaigns/<key>` | create a campaign (under a parent), change, archive |
| `POST links` | create in the platform's area, with campaign (key)/channel/owner as fields |
| `PATCH links/<id>` | pause, resume, new target |
| `GET follow`, `PUT follow` | the hosts follow-through goes to (D5, contract 0.2, §17); the platform's key only |
| `GET owners`, `PUT owners` | which instance stands behind which name today: `{"owners": {name: id}}` (contract 0.4, §20); the platform's key only |
| `GET links?updated_since=` | the area's links |
| `GET links/ref/<ref>`, `PUT links/ref/<ref>`, `DELETE links/ref/<ref>`; `GET links?ref=` | the asking instance's link by its own label; `PUT` creates or changes (contract 0.3, §19) |
| `GET stats?day=` | per link and day, with the link's campaign key: clicks, unique-per-day estimate, referrer host, device class — **counts only**; clicks and visitors without automated fetchers, which count apart as `bots` (W5, §15) |

The Wegweiser 0.7 adds the fields, the platform's area and `stats`; its own
UI, areas and roles stay as they are.

## 4. Measuring a campaign

- **Counts only, no person:** the platform's area keeps per click no
  address and no cookie — the same rule as the page statistics (I-81):
  clicks per day, a per-day estimate of distinct clients under a daily salt,
  referrer host, device class.
- **Over time:** per link and per campaign the daily series for 90 days
  (D4), the first day, the best day, the last 7 days against the 7 before.
- **Follow-through** (D5): when the target is one of the tenant's
  instances, the Wegweiser appends `utm_campaign=<campaign key>` (the
  link's own campaign, the platform rolls arrivals up the tree, §10) and
  `utm_source=<channel>`; the page statistics of that instance count those
  two keys — and only those, the rest of a query string is still dropped —
  as arrivals per campaign. „120 Klicks auf den Flyer-Link, 95 kamen auf der
  Seite an, 30 blieben länger als eine Seite.“
- **Where it shows:** the instance's tab *Kurzlinks* (table and a chart per
  link and campaign), the picture of the situation (deviations: a campaign
  with three times its usual clicks), the phone (RFC-0142, screen
  *Kampagnen*), the weekly report (a section *Kampagnen*: top links,
  campaigns compared by channel), and the chat's reading tools.
- **Who sees:** the `tenant_admin`, the link's creator, and the people bound
  to its owner instance (RFC-0143).

## 5. Being told

Two matters per link, routed like any notification (to *Zuständige der
Instanz* by default, RFC-0143):

- **`link.surge`** — a link's clicks today are at least 50 and at least
  three times its daily mean of the last 14 days: „Die Kampagne hebt ab“.
  Once per link and day, no reminder.
- **`link.dead`** — the target of an active link answers 4xx/5xx or not at
  all on two daily checks in a row (one `HEAD` per active link per day,
  reading only, at most 200 per tenant, the site check's honest
  User-Agent); closes when it answers again. A printed flyer cannot be
  reprinted, but the link can be retargeted — from the phone.

A campaign that goes quiet is a line in the weekly report, not a mail.

## 6. Stages

| Stage | Content | Done when |
|---|---|---|
| 0 | Measure: create, list and read statistics in the Wegweiser with a platform key; the credential an app instance has toward the platform; whether a redirect keeps a referrer; the cost of a daily `stats` pull on oaapx01 | a table in this RFC |
| 1 | `shortlinks` on the tenant, `provides`/need in the manifest, the contract (with campaigns, §10), Wegweiser 0.7 (**campaigns built 2026-11-28**), the platform's door (create, list, pause, retarget), the tab *Kurzlinks* | an app instance on oaap-test creates a link with a QR code, the portal shows it with its owner |
| 2 | Statistics into the platform: series per link and campaign (rolled up the tree), follow-through with the two `utm_` keys, weekly report, picture of the situation; **the campaign tree and its daily counts mirrored into the tenant's twin** (§11) | a link clicked on oaap-test shows its clicks and its arrivals |
| 3 | `link.surge`, `link.dead` | a link to a removed page opens `link.dead` and closes after retargeting |
| 4 | Phone and chat (RFC-0142 stage 4) | — |
| 5 | **The twin as the campaigns' master** for a tenant that plans campaigns in another app (§11, D12) | a campaign created through the twin appears in the Wegweiser's choice; a link assigned there counts in the twin |

## 7. Non-goals

- Tracking people across sites; a cookie; an address kept.
- A marketing suite (A/B tests, attribution models). Clicks, arrivals,
  comparison over time and by channel.
- Short links across tenants or a node-wide service.

## 8. Decisions

*Decided by Jörg 2026-11-28:* the short-link service belongs to the tenant,
and the platform knows it.

*Decided by Jörg 2026-11-28 („Ja, wie empfohlen“) — D1–D8 all as recommended:*

- **D1 — One service per tenant?** Recommended: **exactly one designated
  instance**; other Wegweiser instances keep working as apps.
- **D2 — Bound to the Wegweiser, or a contract?** Recommended: **a
  contract** (`provides: shortlinks`), the Wegweiser its first provider.
- **D3 — Apps through the platform, or directly?** Recommended: **through
  the platform** — no key in the app, the owner instance known, the same
  door for portal, phone and chat.
- **D4 — How long are click series kept?** Recommended: **90 days per day,
  then per week for a year**.
- **D5 — Follow-through with `utm_campaign`/`utm_source`?** Recommended:
  **yes, only to the tenant's own instances**, and the page statistics
  count only these two keys.
- **D6 — Notifications.** Recommended: **`link.surge` and `link.dead`**;
  quiet campaigns only in the weekly report.
- **D7 — Checking targets.** Recommended: **one `HEAD` per active link per
  day**, reading only, two failures in a row before `link.dead`.
- **D8 — Who creates links in the portal?** Recommended: **the
  `tenant_admin` and the instance's *Verantwortliche*** (RFC-0143).

## 9. Stage 0 measured (2026-11-28, reference 0.1.404, Wegweiser 0.6.2)

On oaap-test with a 1-day key of the probe principal `wegweiser-probe`,
limited to the instance `wegweiser`, revoked afterwards:

| Step | Result |
|---|---|
| list areas | 200 in 0.15–0.27 s: five areas, the redirect area `r` at log level `standard` |
| create a link (`POST /api/v1/links`, field `target_url`) | 201 in 0.15 s, id and key |
| click (iPhone UA, Referer instagram) | 301 → 302 → target, 13 + 31 ms |
| link statistics (`/links/<id>/stats?days=1`) | 200 in 0.16 s: 1 click, by day, referrer host `www.instagram.com`, class mobile, Safari, iOS |
| delete link | 200 |

**Findings for stage 1:**

- **W1 — The link the Wegweiser hands out is `http://`** — every click
  costs a redirect to https first (13 ms here, a round trip more on a
  phone). Wegweiser 0.7 hands out https.
- **W2 — Level `standard` keeps the address shortened to /24** (and `full`
  the whole address and User-Agent). §4 wants counts only: the platform's
  area gets a level without any address — referrer host, device class,
  browser, OS, day.
- **W3 — Statistics are per link or per area**, 0.16 s each: for the
  daily pull the contract needs one call for all links of the platform's
  area and a day (`GET stats?day=`), not one per link.
- **W4 — The instance's credential toward the platform** (§2: an app asks
  the platform) is not measured: app instances hold an instance key
  (`oaap app instance-keys`) — whether it can authenticate a call to a
  platform door is stage 1's first question.
- Whether a browser's redirect keeps the referrer for the **target** is not
  measured (a browser, not curl, decides); follow-through uses the `utm_`
  keys (D5) and does not depend on it.

**My mistake while measuring:** the clean-up loop of the first attempt
revoked not only its own key but eight older keys of the probe principal
`wegweiser-probe` (from the probes of 2026-09-24 to 27, last used in
September, one of them for all instances). Harmless — a probe principal on
oaap-test — but not intended; the loop now revokes only the key it issued.

## 10. Campaigns (amendment 2026-11-28)

Jörg: „Wir sollten das Kampagnenthema auch im Wegweiser verankern, damit wir
gruppieren und besser auswerten können. Kampagnen könnten hierarchisch
aufgebaut sein. … Minimal sollte eine Kampagne im Wegweiser erstellt werden
können, damit wir dann die Links zuordnen können.“

A campaign so far was a free text on a link. It becomes an object of the
provider:

- **A tree**, at most four levels („Sommerfest 2027“ → „Plakate“ →
  „Innenstadt“). A campaign has a **key** — lower case, digits, hyphen,
  unique in the instance, made from the title, **fixed after creation**:
  the key is how the platform, the twin and the page statistics
  (`utm_campaign`) find it again. Further: title, optional period
  (`starts_on`, `ends_on`), description, archived.
- **A link belongs to at most one campaign** and carries a **channel**
  (`web`, `social`, `print`, `mail`, `chat`, `other`).
- **Counting rolls up**: a campaign's numbers include every level below —
  calls per day, per channel, per sub-campaign, per link. A call is a use
  that did what the link is for (redirected, pixel loaded, downloaded).
- **Who:** everyone in the instance sees all campaigns and may assign their
  own links; the creator and `admin` change, archive and delete. Delete
  only an empty campaign — otherwise archive (it leaves the choice for new
  links, its numbers stay). Other people's links count in a campaign, but
  their titles and targets stay theirs.

**Built — Wegweiser 0.7.0 (2026-11-28):** table `campaigns`, the columns
`campaign_id`/`channel` added to an existing database on start; REST
`/api/v1/campaigns` (list as a tree with sums over the subtree, create,
read, change, delete, `…/stats`), links take `campaign` (id or key) and
`channel`; the tab *Kampagnen* (tree, form, a campaign's page with calls
per day, channel, sub-campaign and link, „Neuer Link in dieser
Kampagne“); the MCP tool `wegweiser_campaigns` (read only, counts only); 40
new checks, 246 in all, bite on removing the roll-up or the edit rule.
**Measured on oaap-test** through the gateway with a 1-day platform key
(revoked by its id afterwards): a tree of two levels, two links (print in
the sub-campaign, social in the top one), 3 + 1 calls from an iPhone →
the top campaign counts 2 links, 4 calls, `{print: 3, social: 1}`, its
sub-campaign 3; each call 0.15–0.17 s; deleting the non-empty top
campaign refused (409); everything removed again. The instance's eight
existing links kept, the two columns added.

## 11. Sharing campaigns through the twin (amendment 2026-11-28)

Jörg: „Vielleicht sollten wir hier auch unseren Zwilling nutzen, um diese
Daten zu teilen und mit anderen Apps (z. B. Kampagnen) zu teilen?“

Yes — campaigns are data other apps want: an app that plans campaigns
(dates, budget, material), the weekly report, the chat, an outside
marketing tool. The tenant's twin (`oaap.data.twin`, RFC-0120: REST
`/twin/v1`, upsert by key, relations, values with a period, series, MCP) is
where a tenant's data meet.

- **What goes in:** an object of a platform type **`Campaign`** per campaign
  (key `campaign:<key>`; title, period, archived) with the relation
  **`part_of`** to its parent; an object **`ShortLink`** per link of the
  platform's area (owner instance, channel) with **`belongs_to`** its
  campaign and **`points_to`** the instance when the target is one of the
  tenant's; the **daily counts** (calls, arrivals) as series on the link
  and the campaign. Counts only — no address, no client, as §4.
- **Who writes:** the platform, in its daily pull (stage 2), as the
  client principal of the short-link service, upsert by key — a renamed
  campaign stays the same object because its key is fixed.
- **Who reads:** any app or person of the tenant through the twin's REST
  and MCP doors, with their rights there (RFC-0120). A planning app joins
  its budget to the calls without asking the Wegweiser.
- **The master (D12).** In stage 2 the provider is the master and the twin
  a mirror (one direction). A tenant that plans campaigns in another app
  switches `campaigns.master` to `twin` (stage 5): then campaigns are
  created in the twin, the Wegweiser reads its tree from there (by key)
  and offers it for assignment; creating campaigns in the Wegweiser is
  then off. **Never two masters at once.**

*Amendment 2026-11-28 — decided by Jörg:* campaigns are anchored in the
provider, hierarchical, and can minimally be created there so links can be
assigned (§10, built).

*Decided by Jörg 2026-11-28 („Wie empfohlen“) — D9–D12 all as recommended:*

- **D9 — Depth and the key.** Recommended: **at most four levels; the key
  fixed after creation** (it is the name the twin and `utm_campaign` use).
- **D10 — `utm_campaign`.** Recommended: **the key of the link's own
  campaign**; the platform rolls arrivals up the tree it knows.
- **D11 — Into the twin?** Recommended: **yes, from stage 2, as a mirror**:
  `Campaign` with `part_of`, `ShortLink` with `belongs_to`/`points_to`,
  daily counts as series.
- **D12 — The master.** Recommended: **the provider first; the twin as the
  master per tenant setting when a planning app arrives (stage 5); never
  both.**

## 12. Stage 1, the platform's half (2026-11-28, reference 0.1.410, Wegweiser 0.8.0)

**Built.**

- **Manifest 0.24** (`oaap.apps.runtime` 2.44): the need
  `shortlinks: {create: true}` and the offer `provides: [shortlinks]`. The
  registry keeps both (`shortlinks_create`, `provides`).
- **The tenant's service** (`oaap.core.tenant` 1.31):
  `oaap tenant shortlinks <tenant> <instance>|off|show`, record
  `shortlinks: {instance, since, by}`, log `tenant.shortlinks`. Accepted
  only for a production instance of the tenant that offers `shortlinks` and
  answers `GET about` with the contract.
- **W4 — the instance's credential.** The construction of the case and
  people keys: `OAAP_SHORTLINKS_KEY`, scope `oaap.shortlinks:<name>`, opens
  exactly the door `/platform/shortlinks` on the instance's own site.
- **The door — a change against §2 and §3.** Behind it the **gateway**
  speaks to the provider directly, as the machine principal
  `platform:shortlinks`, and names the asking instance in the source
  headers. So:
  - the platform holds **no key at the provider** (§3 spoke of a service
    credential);
  - the **owner** is set by the gateway, never by the app's body, and lives
    in the provider (`links.owner`), not in a platform file
    `apps/shortlinks/<tenant>.json` (§2). One place for one fact; the
    portal reads it through the listing;
  - the provider shows an instance **only its own links**; another
    instance's link answers 404, also for pause, retarget and delete.
- **The contract in the Wegweiser 0.8.0** (`oaap.work.shortlinks` 0.1):
  - `GET about` (contract, version, hosts, channels); the platform's first
    call creates **its area** — `k` (short, it is printed on flyers), else
    `oaap-k` — redirects only, open to nobody else;
  - **W2:** a new log level **`anonymous`** for that area: referrer host,
    device class, browser, OS — no address, no User-Agent, no language.
    Distinct visitors per day are estimated through a salt that holds for
    one day and is replaced the next; the mark never leaves the app, not
    even as CSV;
  - **W3:** `GET stats?day=` — one call per day for all links of the area,
    with calls, visitors, referrer hosts, device classes, campaign key,
    channel and owner;
  - `GET links?updated_since=`; `owner` and `updated_at` on links; a create
    by the platform returns the address **and** `qr_svg` in one answer;
  - the platform principal is never `admin` or `keyuser`, whatever its key
    carries; only it may set `owner`.
- **W1** needed no change: since reference 0.1.399 `OAAP_INSTANCE_NAMES`
  says `https`, and the Wegweiser hands out what it is told. Stage 0's
  `http://` came from an instance started before that.

**Tests.**

- `test_shortlinks.py`, 39 checks: the manifest, key and door, which
  provider a site reaches (same tenant, still offering, never for a
  rehearsal), the marker, and every refusal of the setting. Two mutations
  bite (the platform's name at the provider, the `provides` check).
- `test_instance_keys.py` knows the new key.
- The Wegweiser: 285 checks (39 new). Mutations bite: the platform with
  `admin` in its key reaches foreign areas; an address stored on level
  `anonymous`.
- Green: 28 reference files that touch the manifest, the keys or the
  gateway lines.

**Measured on oaap-test** (backed up first, 0.1.410 staged; the Wegweiser's
data archived before the update to 0.8.0). A probe app `slprobe` declares
the need.

| Step | Result |
|---|---|
| install `slprobe` | key and address in its environment |
| the door before a service is named | 404 |
| name `slprobe` (no `provides`) | refused, with the reason |
| `oaap tenant shortlinks default wegweiser` | 3.8 s, area `k` created, links under `https://wegweiser.oaap-test…` |
| `about` through the door | 200 in 0.14 s |
| without a key / with a made-up key | 303 to the login / 401 |
| create (with `owner: wegweiser` in the body) | 201 in 0.14 s, owner **`slprobe`**, https address, `qr_svg` |
| list, QR as SVG | 200, 0.12–0.14 s, only its own link |
| pause, resume with a new target | 200, 200 |
| a foreign area, the instance's hosts | 403, 403 |
| three clicks (2 × iPhone, 1 × Windows, referrer Instagram) | 302 in 7–11 ms |
| `stats` through the door | 3 calls, 2 visitors, `www.instagram.com` 3, mobile 2 / desktop 1, owner and channel |
| the database of area `k` | 3 rows: address, User-Agent, language all empty |
| the existing links | 8 before (4 live), 9 after (5 live) — only the probe's added |
| the key at the Wegweiser's API / at `slprobe`'s own pages | 403 / 403 |
| `off`, then the door | 404; named again: 200 |
| the tenant's log | `tenant.shortlinks` for each change |

My mistake while measuring: the probe followed the redirect of a call
without a key and reported the login page's 200 as the door's answer. curl
showed the 303.

**Left on oaap-test for the portal step:** the Wegweiser 0.8.0, `slprobe`
with its one link, the setting on.

**Still open in stage 1:** the portal — the instance's tab *Kurzlinks* (its
links with owner, create, pause, retarget) and the card in the tenant
settings. Built in §13.

## 13. Stage 1, the portal's half (2026-11-28, reference 0.1.411, Wegweiser 0.8.1)

**What was built** (`oaap.core.portal` 0.3.73 §2.28, `oaap.core.tenant`
1.32):

- **The node reads, the portal shows.** The portal sits on no app network
  and never reaches a provider. The node writes `shortlinks-view.json` (0600,
  per tenant that named a service: whether it is usable, the provider, its
  area and hosts, and the links of the platform's area with owner, channel,
  title, campaign and today's calls and visitors) every minute and after
  every change. Only listed fields: no PIN, no creator id. A node where no
  tenant named a service writes nothing.
- **The node calls the provider from the host,** straight to its container
  on its app network (like the self-check, RFC-0084), every method. A write
  names the instance whose tab it came from in the source headers, exactly
  as the gateway does behind the app's own door: the provider sets the
  owner and refuses another instance's link with 404. So one rule decides
  ownership, whether the app or a person makes the link.
- **The instance's tab *Kurzlinks*** (both instance pages, after
  *Seitenstatistik*): the instance's links with target, channel, today's
  counts, a QR code as SVG for print (made by the portal from the view's
  address, only for an own link), *Pausieren*/*Fortsetzen*, *Neues Ziel*,
  *Kurzlink anlegen* (the target preset to the instance's address) and
  *Neu lesen*. Without a service it names the way to the tenant settings; a
  rehearsal makes no links. No delete: a printed link is paused, not taken
  away.
- **Who (D8):** administrators; of the bound people a *Verantwortliche*
  writes (`shortlinks`), every bound person reads again
  (`shortlinks:read`). One spool action `shortlinks`, judged like every
  instance action (`bindings.py`, `may()`); each change in the tenant's log
  as `instance.shortlinks` with person and role.
- **The tenant settings' page *Kurzlinks*** (`/tenant/shortlinks`, the
  tenant_admin for the own tenant, the server_admin for any): the service
  with since/by and whether it is usable, a choice of the tenant's
  production instances that offer `shortlinks` or none, the apps that ask,
  and all links over the platform with their instance. A spool action
  `tenant-shortlinks` runs the same function as `oaap tenant shortlinks`,
  the role and tenant taken from the actor's record.
- **Wegweiser 0.8.1:** a `PATCH` without `title` or `note` left both empty
  — pausing from the portal took a link's title away (found while
  measuring: the probe's link of §12 had lost its title through its
  retarget). Now only fields that are sent change; the form still empties a
  field that is sent empty.

**Tests.** `test_shortlinks_portal.py`, 65 checks: who may, the node's
call (source, body, every refusal, no delete, the log), the view (fields,
counts, an unusable service, 0600), the worker's two actions, the portal
(tab on both pages, forms per role, QR only for an own link, the requests
it queues, the tenant page). Mutations bite (create without the source; a
Betreuer allowed to write). The Wegweiser: 288 checks (3 new, they fail on
0.8.0). Green: 29 reference files that render the instance pages or touch
the spool, bindings and tenants.

**Measured on oaap-test** (backed up first; the Wegweiser's data archived
before 0.8.1):

| Step | Result |
|---|---|
| the view | written by the minute job; 0.09 s per write |
| the tab, as server_admin | the probe's link with target, channel *Druck*, 3 calls / 2 visitors today, all forms |
| create (form with `owner=wegweiser`) | owner **`slprobe`**, title and channel kept |
| pause, call the link | 404; resume: 302 to the target |
| pause: the title | stays (it did not on 0.8.0) |
| an `http://` target | refused with the reason |
| the probe's link from the page of `wegweiser` | refused: no such link of this instance; QR there 404 |
| a request through the portal | 1–2 s (the spool's polling) |
| a person without a right | 403, tab and tenant page |
| a Betreuer / a Verantwortliche (bound for the test, then unbound) | tab with both links; *Neu lesen* only / also create, pause, new target |
| the tenant page | service, choice, the asking app, both links with instance |
| *keiner*, then `wegweiser` | the door 404, then 200; `slprobe` as service refused (no `provides`) |
| the tenant's log | `instance.shortlinks` per change, `tenant.shortlinks` per setting |

**My mistake while measuring:** busybox `wget` POSTs again after a 303.
The first run therefore showed 405 for every button (the action had
happened, the view said so) and looped on the tenant page — eight
`tenant.shortlinks` lines on oaap-test for one setting. Measured again
with a client that does not follow redirects.

**Left on oaap-test:** the Wegweiser 0.8.1, `slprobe` with its two links,
the setting on.

**Next:** stage 2 — the daily pull into the picture of the situation and
the weekly report (§4), the notifications `link.surge`/`link.dead` (§5).

## 14. Stage 2, first part: the counts over time (2026-11-28, reference 0.1.412)

Stage 2 (§6) has five pieces. This part builds three — the daily pull with
its series (rolled up the tree), the tab and the tenant page, the weekly
report. Still open in stage 2: **the follow-through** with the two `utm_`
keys (the Wegweiser appends them, the page statistics count them), **the
twin's mirror** (§11), and **the picture of the situation** — RFC-0142's
picture is not built yet (its stage 1); the counts wait for it in the store.

**What was built** (`oaap.core.portal` 0.3.74 §2.28, `oaap.core.notifications`
0.19 §2.9):

- **The daily pull.** Once a UTC day (the provider counts by UTC day), after
  00:20 UTC, the minute job asks each tenant's service for the days it does
  not have: `GET stats?day=` per day (W3), the campaign tree, the links'
  titles. The first pull reaches **14 days** back, so stage 3's 14-day mean
  has its baseline at once; a failed day ends the run and is tried again
  after 30 minutes, never more often. `oaap tenant shortlinks <tenant> pull`
  does it now.
- **The store** `apps/shortlinks/<tenant>.json` (0600, directory 0700): per
  day and link calls, the visitor estimate, campaign key, channel, owner, at
  most 8 referrer hosts and device classes — the fields are listed, nothing
  else the provider might send is kept (§4, counts only). **D4:** 90 days per
  day, then per week (links and campaigns rolled up) for a year.
- **The series** (`services/shortlinks_stats.py`, pure functions): per link
  and campaign the first day, the best day, the last 7 against the 7 before,
  90 days in all, 30 for the chart. A campaign counts every level below it
  (§10); **per owner instance** the same from its own links only — an
  instance's tab never shows another instance's numbers.
- **The portal:** columns *7 Tage* (*Vorwoche*) and *Verlauf* (inline SVG,
  no script), *Kampagnen dieser Instanz*; on the tenant page all campaigns
  with best day. Both name the day the numbers reach.
- **The weekly report:** a section *Kampagnen* (calls against the week
  before, top 5 links, campaigns by channel, *ruhig geworden*) and a line in
  the summary. Read from the store when the report is written — not from
  the ledger, whose local midnight comes before the provider's UTC midnight.

**Tests.** `test_shortlinks_stats.py`, 57 checks: which days are missing,
counts only (a provider's address field is not kept), the roll-up (three
levels, an unknown key, a loop), the series, days into weeks, the week's part
(quiet, archived is not quiet), the report's section, the pull (backfill,
nothing twice, a failing day resumed, no service, 0600), the minute's timing
and retry, the view, the tenant's report, the portal (chart, columns,
campaigns of an instance from its own links only, tenant page). Mutations
bite: no roll-up; an address kept. Green in the Linux runner with
`test_shortlinks_portal.py`, `test_shortlinks.py`, `test_weekly_report.py`,
`test_link_reports_portal.py`, `test_care_portal.py`.

**Measured on oaap-test** (backed up first, 0.1.412 staged):

| Step | Result |
|---|---|
| the minute job after staging | pulled 14 days (11-14 … 11-27) by itself, a minute later; no error in the journal |
| store | 0600 in a 0700 directory; only the listed fields |
| a tree at the Wegweiser (`sonde-fest` → `sonde-druck`), the probe's two links assigned through the platform with `slprobe` as source | 201, 201; 200, 200 |
| 5 clicks (3 + 2, iPhone and Windows, referrers Instagram, example.org, Facebook) | 302 each |
| a pull with tomorrow as now (today as yesterday) | 1 day in **0.08 s**; the links 6 and 4 calls (with the clicks of §13), referrer hosts and device classes |
| roll-up | `sonde-fest` 10 = its own 4 + `sonde-druck` 6; per owner `slprobe` the same |
| the view | 0.08 s; both links with history |
| the tab / the tenant page (GET through the gateway) | 7 days, the week before, chart (120 bars), the instance's campaigns indented, „bis 28.11.“ / card *Kampagnen* |
| the weekly report into a temporary directory | *Kampagnen*: top links, the tree by channel (Druck 6, Soziale Medien 4), the summary line „Kurzlinks: 10 Aufrufe (Vorwoche 0)“ |
| afterwards | today taken out of the store again (the real pull tomorrow fetches the whole day) |

**W5 — the provider counts automated fetchers as calls.** The probe's link
showed 3 of its 4 calls from the device class `bot` (the stage-1 probes
used Python and wget). A messenger's link preview is such a fetcher: a
social link would count its previews as people. The page statistics keep
people and automats apart (I-81); the contract's `stats` should too —
calls and visitors without `bot`, the automats as their own number. That is
a change in the Wegweiser (0.8.2), not in the platform.

**Left on oaap-test:** 0.1.412, the Wegweiser 0.8.1 with the campaigns
`sonde-fest`/`sonde-druck`, `slprobe`'s two links assigned, the store of 14
days.

**Next:** W5 in the Wegweiser; then the rest of stage 2 (follow-through, the
twin) or stage 3 (`link.surge`, `link.dead`).

## 15. W5 closed: automated fetchers are no calls (2026-11-28, Wegweiser 0.8.2)

A call is a person. The Wegweiser classifies every access by its user agent
(`desktop`, `mobile`, `bot`, `unknown`; `bot` includes link previews such as
WhatsApp's, crawlers, `curl`, `wget`, `python-requests`). Since 0.8.2:

- `GET stats?day=` counts `calls` and `visitors` **without** the class
  `bot`; a successful access by an automated fetcher counts in a new field
  `bots`. `by_class` still shows every class, `all` every access.
- The campaign numbers (`/campaigns`, `/campaigns/{id}/stats`: *calls* in
  the window, per channel, per link) leave `bot` out the same way. The
  link's *hits in total* (`hit_count`) stays the count of every access.
- The platform needs no change: its daily pull, the tab's numbers for today
  and the weekly report all read `calls`/`visitors` from `stats?day=`; the
  new field is not stored (§4, the listed fields only).

**Tests.** `test_wegweiser.py` 292 checks, 4 new: two automated fetchers
after three people leave calls 3 and visitors 2, `bots` 2, `by_class` still
shows them, the campaign's calls unchanged (per campaign and per link and
channel). Mutation (count `bot` as a call again) fails 2 of them.

**Measured on oaap-test** (data backed up to
`~/wegweiser-data-vor-0.8.2.tgz`, 0.8.2 installed):

| Step | Result |
|---|---|
| the finding's link (`RXCBKr`, stage 1's probes) today | calls **2** (before 4), `bots` 2, visitors 1; a third fetcher hit the link while paused and never counted |
| the other probe link, a WhatsApp preview and an iPhone click | 302, 302; calls 6 → 7, `bots` 0 → 1, visitors 4 → 4 (the same phone had clicked today already) |
| the store | no stored day had calls yet (all probe clicks were today), so nothing to pull again; tomorrow's pull fetches today with the new counting |

## 16. Stage 3: being told (2026-12-04, reference 0.1.424)

**What was built** (`oaap.core.notifications` 0.21, `oaap.core.tenant` 1.33):

- **Two types** in the catalogue, both operations and tenant, both among the
  types the people bound to an instance hear (RFC-0143 §5): **`link.surge`**,
  an event, and **`link.dead`**, a matter without reminder. The mail points
  to the instance's tab *Kurzlinks*.
- **Which instance.** The link's owner, while it is an instance of the
  tenant. A link made in the provider's own UI has no owner — its matters
  go to the short-link service itself, so its Verantwortliche hear them.
- **`link.surge`** is judged every minute from the node's short-link view
  (today's calls, the provider's UTC day — people only since W5) against the
  14 days before today in the daily pull's store; a day not kept counts 0.
  ≥ 50 and ≥ 3 × the mean, once per link and day (the marks live in
  `apps/shortlinks/<tenant>.watch.json`, 0600), never for a paused link.
- **The daily check** (D7): after 01:00 UTC the minute job starts one unit
  per tenant (`oaap tenant shortlinks <tenant> check`, also by hand), once
  per UTC day, again after two hours when it did not finish. It reads the
  active links from the view — at most 200, the oldest first, the rest
  counted and named — and asks each target once: `HEAD`, a `GET` of at most
  1 KiB where `HEAD` is refused (405/501), no redirect followed, IPv4, the
  site check's User-Agent, 0.2 s apart, 10 s each. **Only public addresses
  are asked** (0.1.564, CS 1345): the address the connection goes to is judged
  itself; a private one, one of the container runtime, or the node's own at
  a port other than 443 is not asked, counted as such, and the link is neither
  alive nor dead. **2xx and 3xx are alive**
  (a redirect to a sign-in is a page that exists); 4xx, 5xx and no answer
  are not.
- **The record per link:** target, day, answer, failures in a row, since
  when. A second check on the same day does not count twice; a new target
  starts afresh; an answer resets. **`link.dead` opens after two failed days
  for the target the link points to now.**
- **Closing.** A retarget or resume (tab, phone, app door through the
  portal's job) checks the new target at once — when it answers, the matter
  closes in the next minute with *Behoben*, and the form says „the target
  answers“. Pausing or removing the link closes it **without** a mail
  (nothing was fixed). While the tenant's service does not answer, an open
  `link.dead` stays as it is — a provider down for a minute neither fixes nor
  breaks a printed link.
- Only counts and the answer's status are kept; the check reads no page and
  keeps no content.

**Tests.** `test_shortlinks_watch.py`: the rules (mean, the bar at 50/3×,
once a day, a paused link; the record over days, a same-day check, a new
target, an answer; at most 200, https, the oldest first; the condition for
the current target), the catalogue, the bound people, the page; the node
(surge to the owner, without owner to the service; the check starts after
01:00 UTC once and after two hours again; HEAD and GET); the matter (open
after two days, no reminder, kept while the service is silent, closed with
*Behoben* after a retarget, without after a pause). Eight mutations each turn
it red. Green in the Linux runner with the 28 files that touch the
catalogue, the bound people, the short links, the phone and the situation.

**Measured on oaap-test** (2026-12-04, backed up first, 0.1.423 → 0.1.424,
10/10 core services):

| Step | Result |
|---|---|
| the first minute after the update | the minute job started the daily check for both tenants with a service, one unit each, 1 s each |
| what it found | `slprobe`'s two probe links from stage 1 point to `example.org` pages that answer **404** — failure day 1, a real finding; the link of `vuebung-go` to the node's own name answers **303** (sign-in), alive |
| the check's day set back by one, `oaap tenant shortlinks default check` | 2 targets in 1.1 s, „dead (two days in a row): BYcTeH, RXCBKr“ |
| the next minute | two matters `link.dead/<id>` on `slprobe`, two mails to *Serverbesitzer* („accepted for 1“) |
| retarget RXCBKr to `https://example.org/` (the worker's function) | 0.19 s, „-- the target answers“; **one** *Behoben* mail 70 s later |
| pause BYcTeH | 0.11 s; the matter gone **without** a mail |
| 52 calls with an iPhone User-Agent on RXCBKr (mean of the 14 days before: 0) | 52 × 302; the view counts 52 calls, 1 visitor; **`link.surge`** mailed 51 s later, the mark `told` set |
| two more minutes | still one `link.surge`; no error in the journal |

- **The bound person's mail is not measured:** nobody is bound to `slprobe`
  on oaap-test, and a test binding would mail a real address. The path is
  RFC-0143's (`_notify_bound`), measured there with `instance.down`; a real
  mail to a real person stays open as in RFC-0143.
- **IPv4 was right:** a `curl` on the node without `-4` reached the router's
  self-signed certificate over IPv6 (M2) and counted nothing; the check asks
  over IPv4 and got its answers.
- **Left on oaap-test:** RXCBKr points to `https://example.org/` with 52
  probe calls today, BYcTeH paused — so the probe links no longer open
  `link.dead` every day.

## 17. Stage 2, follow-through (2026-12-04, reference 0.1.425, Wegweiser 0.9.0)

D5 built: a campaign's visitors are counted again where they arrive.

- **Which hosts.** The provider cannot know which hosts are the tenant's
  own. The node tells it: `PUT follow {"hosts": [...]}` with the names
  (RFC-0043) and automatic hosts of the tenant's instances, without
  rehearsals, sorted, at most 500. It does so on every view build (each
  minute), but writes only when the list changed (`GET follow` first). A
  provider that answers 404 speaks contract 0.1: the view says
  `follow: unsupported` and nothing else changes. `follow` is open to the
  platform's key without a source app only (403 otherwise) -- an app
  asking for links cannot widen where `utm_` keys go.
- **Which links.** Only links in the platform's area, with a campaign,
  whose target is `https` on one of those hosts and does not carry its own
  `utm_campaign`. The Wegweiser appends `utm_campaign=<the link's own
  campaign key>` (D10) and, when the link has a channel,
  `utm_source=<channel>`, both straight and after a correct PIN. Links in
  other areas and links to foreign hosts go out unchanged -- a foreign
  site does not learn the tenant's campaign keys.
- **Counting.** The page statistics (I-81) read `utm_campaign` from the
  request line of a page view: lowercase `a-z0-9-`, at most 64, at most 50
  campaigns per day and instance (more fall under `(weitere)`). Per day `arr`
  (page views that arrived) and `arrm` (visits that began with the
  campaign and had more than one page; the visit carries the campaign of
  its first page). No address, no path beyond what I-81 already keeps.
- **Rolled up.** The node's daily pull (§14) reads each instance's day and
  keeps `arrivals[day][campaign] = [views, stayed]` beside the clicks; the
  trim folds them into the weeks like the clicks. The summary adds
  `arrived`/`stayed` (7 and 90 days) per campaign, rolled up the tree. An
  owner's rows (an instance's tab) never show arrivals: an arrival carries
  the campaign, not the link nor who made it.
- **Shown.** Portal 0.3.86: tenant page *Kurzlinks*, columns *angekommen*
  and *geblieben*; the instance's *Seitenstatistik*, *Über Kampagnen
  angekommen*. Weekly report (notifications 0.22): one sentence, two
  columns, a few words in the summary line; top campaigns summed so a
  sub-campaign is not counted twice.
- **Tests.** `test_shortlinks_follow.py` (statistics, store, node,
  portal) and the Wegweiser's section 0.9 (308 green); twelve mutations
  all caught.

**Measured on oaap-test, 2026-12-04** (reference 0.1.425, then 0.1.426;
Wegweiser 0.9.0 on the tenant's service, `vuebung-go` of the other tenant
still 0.8.3):

| # | What | Result |
|---|---|---|
| F1 | the node tells the hosts | first minute `follow: set`, 28 automatic hosts of the tenant; the other tenant's 0.8.3 provider `unsupported`, nothing else changed |
| F2 | link with campaign `sonde-druck`, channel `print`, to an own instance | `302`, `Location: …/?utm_campaign=sonde-druck&utm_source=print` |
| F3 | the same campaign, target `https://example.org/` | `302`, `Location: https://example.org/` -- unchanged |
| F4 | arrival counted (0.1.425) | **no**: views went up by two, `arr` stayed empty -- **finding M1** |
| F5 | arrival counted (0.1.426), extra `&token=geheim` on the address | log line `/?utm_campaign=sonde-druck` (token, `utm_source` gone), next minute `arr {sonde-druck: 1}` |
| F6 | the visit with a second page ends (30 min idle) | `arrm {sonde-druck: 1}` |
| F7 | the node's roll-up of that day (what the night's pull keeps) | `{sonde-druck: [1, 1]}`; the summary gives `sonde-druck` and its parent `sonde-fest` 1 arrived / 1 stayed (7 and 90 days); the owner `slprobe`'s rows carry no arrival fields |

- **M1 — the access log dropped the campaign key.** Since 0.1.103 the
  gateway's access log filter removes the whole query string, before the
  page statistics read the line; the tests had fed log lines with a query
  string. Fixed in 0.1.426 (`oaap.core.gateway` 0.2.31): the filter keeps
  exactly one `utm_campaign=<key>` of the provider's form and drops every
  other parameter as before; the update rewrites the sites of 0.1.103 to
  0.1.425 (one reload), the one-time scrubber follows the same rule.
  The pattern carries no `{n,m}` -- braces in a Caddyfile token belong to
  placeholders; the length is enforced where the key is read. Caddy
  2.11.4 took it (10/10 core services, every logging site rewritten).
- **Not measured here:** the night's pull itself (it takes yesterday,
  after 00:20 UTC -- the roll-up was run on a copy) and the portal pages
  in a browser.
- **Left on oaap-test:** link `A3k8dY` → market-test, `Y4NawF` →
  `https://example.org/`, both in `sonde-druck`, owner `slprobe`.

## 18. Stage 2, the rest: the twin's mirror and the picture (2026-12-04, reference 0.1.427)

**Built and measured on oaap-test** (below). With it every piece of
stage 2 (§6) is built.

**The twin's mirror (§11, D11)** — `oaap.data.twin` 0.16.6:

- **When:** after a daily pull that brought days, in the minute job; a
  failed mirror again after 30 minutes, never more often.
  `oaap tenant shortlinks <tenant> twin` writes the last 30 days now;
  `… show` says how far the mirror reached and why not.
- **How:** as the asset reader (RFC-0088): the host makes the plan from
  the store (`shortlinks_stats.mirror_plan`, pure), `shortlinks_run.py` in
  the twin's container writes it with the tenant's credentials. The types
  are registered and activated per tenant once per model version
  (`oaap-shortlinks` 0.1.0), with the time series.
- **What:** origin `platform:shortlinks`. `Campaign` per campaign, source
  key `campaign:<key>` — a renamed campaign stays the same object (the
  rename is kept as the twin's own rename is), attributes key, state
  (active, archived, removed), start, end, depth; relation
  `shortlinksPartOf` to its parent. `ShortLink` per link the provider
  listed at the last pull, source key `link:<id>`, attributes key, state
  (active, paused, removed), owner instance, channel; relation
  `shortlinksBelongsTo` to its campaign. Attribute and relation keys carry
  the prefix `shortlinks`, because they are node-wide — §11's `part_of`
  and `belongs_to` are these two.
- **The counts** as series, one point per UTC day at 00:00, policy `long`:
  `calls` on a link and on a campaign (rolled up the tree, §10),
  `arrived` and `stayed` on a campaign (an arrival carries the campaign,
  not the link). Days without a call are written as 0. The series keep a
  day raw for 31 days, so the first mirror reaches **30 days** back, not
  the store's 90; later runs write the days after the last one written.
- **Gone:** a campaign no longer in the tree, a link no longer listed:
  state `removed`, its relation closed; history stays.
- **Counts only:** no target, no referrer, no device class, no address.
- **Not built: `points_to`** (§11: the link to the instance it points
  to). The tenant's twin holds no object per instance to point at; the
  link carries its owner instance by name. It comes with such an object.

**The picture of the situation (§4)** — `oaap.core.situation` 0.2:

- **Deviation** `campaign.up`: a campaign whose last pulled day had at
  least 50 calls and three times its daily mean of the 14 days before
  (link.surge's measure, on the day the pull completed); of a campaign and
  its parent only the topmost. „Kampagne „Sommerfest“: am 4.12. 12× so
  viele Aufrufe wie üblich (120 statt etwa 10)“. Silent with a store older
  than the day before yesterday.
- **Numbers** `campaigns`: per tenant the top-level campaigns of the last
  7 full days — calls, the week before, arrived, stayed, at most five rows
  and the totals. The phone's tab *Woche* shows them as a card, the chat's
  `lage_woche` as `kampagnen_7_tage`. A bound person's cut carries
  neither: they are the tenant's numbers.

**Tests.** `test_campaign_mirror.py`, 59 checks: the picture (the rule, the
topmost only, „angelaufen“, under 50 or only 2.5× nothing, an old store
silent, five rows, tenants apart, the bound cut, the node's input, the
tool, the phone's card), the plan (30 days, then only new ones, roll-up,
only listed links, parents first, counts only), the data model (valid
semantic IDs, the node's own check), the writer against a writer without
a database (objects by source key, relations, series with zeros, gone as
removed), the node (the plan into the container, `twin_through` only on
success, the error kept, no store no call, the minute's timing). Four
mutations bite (the topmost rule, the bound cut, removed, the roll-up in
the plan). Green in the Linux runner with `test_situation.py`,
`test_shortlinks_stats.py`, `test_lage_mcp.py`, `test_mobile_part3.py`,
`test_mobile_part4.py`, `test_shortlinks.py`, `test_shortlinks_portal.py`.

**Measured on oaap-test, 2026-12-04** (backed up, `oaap update` 0.1.426 →
0.1.427, core services 10/10):

| # | What | Result |
|---|---|---|
| Z1 | the mirror by itself | the minute after the update: `twin_through` 2026-12-03, no error -- nobody ran it by hand |
| Z2 | the types | `Campaign` and `ShortLink` registered and activated for the tenant |
| Z3 | objects and relations | `campaign:sonde-fest`, `campaign:sonde-druck` `shortlinksPartOf` `sonde-fest`; two links (owner `slprobe`, print and social) `shortlinksBelongsTo` their campaigns; key, state, depth, channel as in the provider |
| Z4 | the series | 8 series (`calls` per link and campaign, `arrived`/`stayed` per campaign), policy `long`, one point per day 11-14 … 12-03 (20 days, all the store holds); links 7 and 2 calls, `sonde-druck` 7, `sonde-fest` 9 = its own 2 + 7 -- the same as the store |
| Z5 | `twin` by hand afterwards | 1.0 s, 0 rows and 0 points: nothing written twice |
| L1 | the picture | the tenant's view and the node's: `sonde-fest` 9 calls in 7 days (week before 0), through 12-03; no `campaign.up` (rightly: under 50); every other tenant's view without campaigns |
| L2 | the portal's image | `campNums` in the phone page, `lage_woche` answers `kampagnen_7_tage` from the real view |

- The two links made on 12-04 (`A3k8dY`, `Y4NawF`, §17) are not in the
  twin yet: the store's link list is from the pull of 12-04 00:20 UTC,
  before they existed. The night's pull lists them, and with day 12-04
  the arrival of §17 (1 arrived, 1 stayed).
- **Not measured here:** the twin's REST door with a client (no key made
  for it -- the door reads the same tables), the phone's tab in a browser
  (it needs a person's sign-in), a live `campaign.up` (the test covers
  it), the night's run itself.

## 19. Labels, „valid from“, a page before and after (amendment 2026-12-12, contract 0.3, Wegweiser 0.10.0)

**Why.** hbsha (letter of 2026-12-12) wants sponsor advertising with a
running time: one link per sponsor and channel, made by its board when an
advert is released, counted for the sponsor. Three things were missing:
a start date for redirects (`valid_from` was silently dropped), a way to
find a link again by the app's own key without keeping our id, and a page
of the tenant's choosing once the advert is over (a 404 on a printed QR
code is a bad last word). Jörg decided the same day („5 und 6 sind
genehmigt“).

**What the contract adds (0.3).**

- **`ref`** on a link: 1–100 characters `A-Z a-z 0-9 : . _ -`, unique per
  creator among the living links — per **instance** when the platform asks
  through the door (`owner`), per person otherwise. A taken label answers
  `409` with `error.code = ref_taken` and the link that holds it.
  `GET links?ref=`, `GET/PUT/DELETE links/ref/<ref>`; `PUT` creates (`201`,
  with the QR code for the platform) or changes (`200`), so an app can
  write „this advert, now so“ without remembering anything. A deleted link
  frees its label. Another instance's label is invisible (404).
- **`valid_from`** for redirects (downloads had it). It must lie before
  `expires_at`.
- **`fallback_url`** for redirects: where the link leads **before the start
  and after the end** (`302`, `http(s)` only); empty keeps the neutral 404.
  A link switched off always shows the neutral page — switching off is
  „gone“, not „over“. Calls before the start count as `not_yet`, after the
  end as `expired`; neither is a call in `stats`.
- `about` says `contract_version: 0.3`. The platform checks only the
  contract's name, so a provider on 0.2 stays usable; an app that needs
  0.3 reads the version from `about`.

**Measured on oaap-test** (Wegweiser 0.10.0, data archived first, through
`slprobe`'s door):

| Step | Result |
|---|---|
| `about` | 200, contract 0.3, 151 ms |
| `PUT links/ref/sponsor:1:display` (new, start in 2 days, end in 30, page) | 201 in 185 ms, owner `slprobe`, QR code |
| the same `PUT` with a new title | 200, same id |
| `POST` with the same label | 409 `ref_taken`, the existing id |
| `?ref=`, `GET links/ref/…` | 1 link; start and page as set |
| click before the start | 302 to the page, 23 ms; stored `not_yet` |
| start cleared, click | 302 to the target |
| end in the past, click | 302 to the page; stored `expired` |
| switched off, click | 404 |
| the stored rows | no address, no User-Agent, no language (level `anonymous`) |

**hbvp's service.** `hbvp-kurzlinks` (Wegweiser 0.10.0, production) on
oaapx01, named with `oaap tenant shortlinks hbvp hbvp-kurzlinks`; area `k`,
links under `https://kurzlinks.hbvp.oaap.joomp.de`. A domain of the
tenant's own is an alias of that instance, set when hbvp has one.

**Tests.** The Wegweiser: 335 checks (27 new) — label per instance and per
person, 409 with the holder, upsert both ways, a third instance sees
nothing, the page before and after, switched off stays 404, `not_yet` and
`expired` not counted as calls, `javascript:` refused.

## 20. A link belongs to the instance, not to its name (amendment 2026-12-29, contract 0.4, Wegweiser 0.10.6, reference 0.1.587)

The owner of a link was the **name** of the instance that made it. A name is
given again after a removal, so the next app under it saw the links of the
one before and could point them elsewhere; and a renamed app lost its own.

- The door names the instance's id (`X-OAAP-Source-Id`) beside its name. The
  service keeps it with every new link; the id decides from then on.
- `PUT owners` tells the service which id each name of the tenant has today.
  It binds the older links, which carry only a name, once. The platform asks
  with `GET owners` and writes only on a change; a service on 0.3 or older
  answers 404 and is left alone.
- An older link whose app was removed **before** that first `PUT` cannot be
  told apart: it goes to the instance that has the name at that moment.

## Deutsche Zusammenfassung

**Worum es geht:** Die Seitenstatistik zeigt, *dass* Besucher kommen, ein
Kurzlink zeigt, *woher*: Flyer, Instagram, Newsletter. Der Wegweiser kann
Kurzlinks mit QR-Code und zählt sie, ist aber eine App wie jede andere.
Andere Apps können ihn nicht nutzen, und seine Zahlen stehen nirgends neben
denen der Seite.

**Vorschlag:**
- **Der Wegweiser wird der Kurzlinkdienst des Mandanten**, und die Plattform
  kennt ihn: Der Mandant benennt genau eine Instanz. Sie bietet einen
  Vertrag `oaap.work.shortlinks` an; der Wegweiser ist der erste Anbieter.
- **Apps fordern Kurzlinks über die Plattform an** (Bedarf im Manifest), mit
  Ziel, Kampagne und Kanal; zurück kommen Adresse und QR-Code. Die Plattform
  merkt sich, zu welcher Instanz der Link gehört. Auch im Portal lassen sich
  Links anlegen, pausieren und umleiten.
- **Messen ohne Person:** Klicks je Tag, ohne Adresse und ohne Cookie.
  Verlauf je Link und je Kampagne. Zeigt ein Link auf eine eigene Instanz,
  hängt der Wegweiser `utm_campaign`/`utm_source` an, und die
  Seitenstatistik zählt, wie viele angekommen sind.
- **Sichtbar** im Reiter „Kurzlinks“ der Instanz, im Lagebild, auf dem Handy
  (Kampagnen), im Wochenbericht und für den Chat — für den Mandanten-Admin,
  den Ersteller und die Zuständigen der Instanz (RFC-0143).
- **Informiert werden:** `link.surge` (eine Kampagne hebt ab) und
  `link.dead` (ein Link zeigt zweimal hintereinander auf eine tote Seite;
  einmal täglich nur lesend geprüft). Umleiten geht auch vom Handy.

**Stufen:** 0 messen, 1 Kurzlinkdienst des Mandanten und Anlegen über die
Plattform, 2 Zahlen und Ankünfte in die Plattform, 3 Meldungen, 4 Handy und
Chat.

**Entschieden (Jörg, 28.11.):** Der Wegweiser gehört in den Mandanten, die
Plattform kennt ihn. **Entschieden (Jörg, 28.11., „Ja, wie empfohlen“): D1–D8 wie empfohlen:** genau ein Dienst je
Mandant; ein Vertrag statt fester Bindung an den Wegweiser; Apps über die
Plattform; 90 Tage täglich, dann wöchentlich ein Jahr; utm-Weitergabe nur zu
eigenen Instanzen; zwei Meldungen; ein Ziel-Check pro Tag; anlegen dürfen
Mandanten-Admin und Verantwortliche.

Stufe 0 gemessen (28.11., oaap-test, Wegweiser 0.6.2): Anlegen über einen
Plattform-Schlüssel 0,15 s, Klick mit Herkunft Instagram gezählt, Statistik
je Tag mit Herkunft, Gerät, Browser. Befunde: (W1) der Wegweiser gibt
`http://`-Links aus — jeder Klick kostet eine Umleitung mehr; (W2) die
Stufe `standard` speichert die gekürzte Adresse — der Bereich der Plattform
braucht eine Stufe ganz ohne Adresse; (W3) Statistik nur je Link oder
Bereich — der Vertrag braucht einen Abruf für alle Links eines Tages; (W4)
mit welchem Ausweis eine App die Plattform ruft, klärt Stufe 1. Mein
Versehen: Beim ersten Versuch widerrief die Aufräumschleife auch acht alte
Schlüssel des Probe-Kontos `wegweiser-probe` (zuletzt im September benutzt)
— harmlos, aber nicht gewollt.

**Ergänzung (28.11.): Kampagnen im Wegweiser, geteilt über den Zwilling**
(Jörg: Kampagnen im Wegweiser verankern, hierarchisch, minimal dort
anlegbar; Daten über den Zwilling mit anderen Apps teilen). **Kampagnen**
bilden einen Baum mit höchstens vier Ebenen. Der Kurzname entsteht aus dem
Titel und bleibt danach fest, denn unter ihm finden Plattform, Zwilling und
Seitenstatistik die Kampagne wieder. Ein Link gehört zu höchstens einer
Kampagne und trägt einen Kanal (Webseite, Soziale Medien, Druck, E-Mail,
Messenger, Sonstiges). Gezählt wird über alle Ebenen darunter: je Tag, je
Kanal, je Unterkampagne. Alle sehen alle Kampagnen und ordnen ihre Links zu;
ändern dürfen Ersteller und admin. Löschen geht nur leer, sonst archivieren.
**Gebaut: Wegweiser 0.7.0**, auf oaap-test gemessen (zwei Ebenen, zwei Links,
4 Aufrufe richtig nach Kanal und Unterkampagne gezählt, danach aufgeräumt).
**Zwilling:** Ab Stufe 2 spiegelt die Plattform den Baum (`Campaign` mit
`part_of`), die Links (`ShortLink` mit `belongs_to`/`points_to`) und die
Tageszahlen in den Zwilling des Mandanten. Andere Apps lesen dort mit ihren
Rechten. Plant ein Mandant seine Kampagnen in einer eigenen App, wird der
Zwilling der Herr der Kampagnen (Stufe 5) und der Wegweiser liest von dort;
nie zwei Herren zugleich. **Entschieden (Jörg, 28.11., „Wie empfohlen“):** vier Ebenen und fester
Kurzname (D9); `utm_campaign` = Kurzname der eigenen Kampagne (D10);
Zwilling ab Stufe 2 als Spiegel (D11); erst der Wegweiser, später auf Wunsch
der Zwilling als Herr (D12).

**Stufe 1, Plattformhälfte (28.11., Referenz 0.1.410, Wegweiser 0.8.0):**

- Eine App erklärt `shortlinks: {create: true}` und bekommt einen Schlüssel
  für ihre eigene Tür `/platform/shortlinks` (W4).
- Hinter der Tür spricht das **Gateway** selbst mit dem Wegweiser, als
  `platform:shortlinks`, und nennt die App als Quelle. Die Plattform braucht
  deshalb keinen eigenen Schlüssel beim Wegweiser.
- Den **Besitzer** setzt das Gateway, nicht die App. Er steht im Wegweiser,
  nicht in einer Plattformdatei. Jede App sieht und ändert nur ihre eigenen
  Links.
- Der Mandant benennt seinen Dienst mit `oaap tenant shortlinks`. Vorher
  prüft die Plattform: eigener Mandant, Produktivkanal,
  `provides: [shortlinks]`, und `about` antwortet mit dem Vertrag.
- Der **Wegweiser 0.8.0** legt beim ersten Ruf der Plattform deren Area `k`
  an. Sie speichert auf der neuen Stufe „anonymous“: Herkunft und Gerät,
  aber keine Adresse (W2). Besucher je Tag werden über einen Tages-Salz
  geschätzt. `stats?day=` liefert alle Links eines Tages in einem Ruf (W3).
- W1 war schon erledigt: Seit 0.1.399 bekommen Apps ihre Namen mit https.

Auf oaap-test gemessen mit der Sonde `slprobe`:

- Die Sonde legte einen Link an (0,14 s). Er gehörte `slprobe`, obwohl sie
  „wegweiser“ als Besitzer mitschickte. QR-Code, Pause und Umleiten gingen.
- Drei Klicks ergaben 3 Aufrufe und 2 Besucher, Instagram als Herkunft. In
  der Datenbank steht keine Adresse.
- Ohne Dienst antwortet die Tür 404, ein fremder Bereich gibt 403.

**Stufe 1, Portalhälfte (28.11., Referenz 0.1.411, Wegweiser 0.8.1):**

- Jede Instanz hat einen Reiter **„Kurzlinks“**: ihre Links mit Ziel, Kanal
  und den Zahlen von heute, QR-Code zum Drucken, Pausieren, neues Ziel,
  neuer Link. Schreiben dürfen die Verwaltung und Verantwortliche, lesen
  alle Gebundenen. Löschen gibt es nicht; ein gedruckter Link wird pausiert.
- In den Mandanten-Einstellungen gibt es die Seite **„Kurzlinks“**: welcher
  Dienst es ist, die Auswahl, die Apps, die Links anfordern, und alle Links
  mit ihrer Instanz.
- Das Portal erreicht den Dienst nie selbst. Der Knoten liest jede Minute
  und nach jeder Änderung und schreibt eine Sicht. Ändern geht über den
  Spool. Dabei nennt der Knoten die Instanz als Quelle wie das Gateway, und
  der Dienst setzt den Besitzer.
- Beim Messen gefunden: Der Wegweiser hat bei einem PATCH ohne Titel den
  Titel gelöscht. Das ist in 0.8.1 behoben.
- Auf oaap-test gemessen: Pausiert antwortet der Link mit 404, danach
  wieder mit 302. Ein fremder Link wird abgelehnt, ein Betreuer sieht nur
  „Neu lesen“. Mein Messfehler: busybox-wget schickt nach einem 303 noch
  einmal POST, daher acht Protokollzeilen auf oaap-test.

**Stufe 2, erster Teil (0.1.412, §14):**
- Der Knoten holt die Zahlen einmal am Tag ab (nach 00:20 UTC, beim ersten
  Mal 14 Tage zurück) und hält sie je Mandant: 90 Tage je Tag, dann ein Jahr
  je Woche, nur Zahlen.
- Der Reiter zeigt je Link 7 Tage gegen die Vorwoche und einen Verlauf über
  30 Tage, dazu die Kampagnen der Instanz, nur aus ihren eigenen Links. Die
  Mandantenseite zeigt alle Kampagnen.
- Der Wochenbericht bekommt einen Abschnitt „Kampagnen“ mit den stärksten
  Links, den Kanälen und „ruhig geworden“.
- Auf oaap-test gemessen: ein Abruf 0,08 s.
- Befund W5: Der Wegweiser zählt Automaten als Aufrufe, auch die
  Link-Vorschau eines Messengers.
- Offen in Stufe 2: der Rücklauf über `utm_`, der Spiegel im Zwilling und
  das Lagebild (es wartet auf RFC-0142 Stufe 1).

**W5 behoben (Wegweiser 0.8.2, §15):** Ein Aufruf ist ein Mensch. Automaten
und Link-Vorschauen (WhatsApp & Co.) zählen nicht mehr als Aufrufe oder
Besucher, weder je Tag noch bei den Kampagnen; sie stehen als eigene Zahl
`bots` daneben. Die Plattform braucht keine Änderung. Auf oaap-test gemessen:
Der Link aus dem Befund zeigt 2 statt 4 Aufrufe.

**Als Nächstes:** der Rest von Stufe 2 (Rücklauf, Zwilling) oder Stufe 3
(`link.surge`, `link.dead`).

**Stufe 4, Handy-Hälfte gebaut (04.12., Referenz 0.1.422, RFC-0142 §20):** Am
Handy gibt es den Bildschirm *Kampagnen* mit den Zahlen je Link und Kampagne.
Pausieren, Fortsetzen und Umleiten gehen mit Fingerabdruck, und Verantwortliche
legen Links für ihre eigene Instanz an. Offen sind die Chat-Hälfte, der Rest von
Stufe 2 und Stufe 3.

**Stufe 3 gebaut (04.12., Referenz 0.1.424, §16), noch nicht auf oaap-test
gemessen:**

- **„Kurzlink hebt ab“** (`link.surge`): Ein Link hat heute mindestens 50
  Aufrufe von Menschen und mindestens dreimal so viele wie im Mittel der 14
  Tage davor. Einmal je Link und Tag, nie für einen pausierten Link.
- **„Kurzlink führt ins Leere“** (`link.dead`): Der Knoten prüft jeden Tag
  nach 01:00 UTC jedes aktive Ziel einmal (höchstens 200 je Mandant, mit der
  Kennung des Seiten-Checks). Antwortet es zwei Tage hintereinander mit 4xx,
  5xx oder gar nicht, geht die Meldung auf. Eine Weiterleitung (3xx) gilt als
  lebendig.
- Nach dem Umleiten oder Fortsetzen prüft der Knoten das neue Ziel sofort;
  antwortet es, endet die Meldung eine Minute später mit „Behoben“.
  Pausieren beendet sie ohne Mail. Antwortet der Kurzlinkdienst gerade
  nicht, bleibt sie offen.
- Beide Meldungen gehen an die Zuständigen der Instanz, der der Link gehört.
  Hat der Link keinen Besitzer (im Wegweiser selbst angelegt), gehen sie an
  die Zuständigen des Kurzlinkdienstes.
- `sudo oaap tenant shortlinks <mandant> check` prüft sofort von Hand.

**Als Nächstes:** auf oaap-test messen (ein Link auf eine entfernte Seite, zwei
Prüfungen, Mail an eine Zuständige, Umleiten am Handy); danach der Rest von
Stufe 2 (Rücklauf über `utm_`, Spiegel im Zwilling, Zahlen im Lagebild).

**Gemessen auf oaap-test (04.12., 0.1.424):** Die erste Prüfung lief eine
Minute nach dem Update von selbst und fand einen echten Befund: Die beiden
alten Sondenlinks von `slprobe` zeigen auf Seiten, die 404 antworten. Mit
einem zurückgestellten Prüftag öffneten sich zwei Meldungen „führt ins
Leere“, die Mails gingen raus. Umleiten schloss eine davon nach 70 s mit
„Behoben“, Pausieren die andere ohne Mail. 52 Aufrufe mit iPhone-Kennung
lösten nach 51 s „hebt ab“ aus, genau einmal. Nicht gemessen ist die Mail an
eine gebundene Person, weil an `slprobe` niemand gebunden ist.

### Nachtrag §17 — Rücklauf (2026-12-04)

Gebaut, auf oaap-test noch nicht gemessen (Referenz 0.1.425, Wegweiser
0.9.0, Vertrag 0.2). Der Knoten teilt dem Kurzlinkdienst jede Minute mit,
welche Namen zum Mandanten gehören (`PUT follow`, nur bei Änderung, nur mit
dem Plattformschlüssel). Der Wegweiser hängt `utm_campaign` (Kurzname der
eigenen Kampagne) und, falls gesetzt, `utm_source` (Kanal) an, aber nur bei
Links der Plattform mit Kampagne, die per https auf eigene Instanzen zeigen.
Fremde Seiten erfahren nichts. Die Seitenstatistik zählt je Kampagne die
angekommenen Aufrufe und die Besuche mit mehr als einer Seite. Der tägliche
Abruf rollt das im Kampagnenbaum hoch. Sichtbar ist es auf der
Mandantenseite, in der Seitenstatistik der Instanz und im Wochenbericht,
nie in den Zeilen einer Instanz. Offen in Stufe 2 bleiben der Spiegel im
Zwilling und die Zahlen im Lagebild.

### Nachtrag §17 — Messung (2026-12-04)

Auf oaap-test gemessen. Der Wegweiser hängt bei eigenen Zielen
`utm_campaign` und `utm_source` an, fremde Ziele bleiben unverändert. Die
erste Messung fand einen Fehler: Das Zugriffsprotokoll des Gateways
schneidet seit 0.1.103 den ganzen Query-Teil ab, also auch den
Kampagnen-Kurznamen, und die Seitenstatistik sah nie eine Ankunft. Seit
0.1.426 bleibt genau `utm_campaign=<Kurzname>` stehen, alles andere fällt
weiter weg (Gateway-Spec 0.2.31). Danach zählte die Seitenstatistik die
Ankunft und, nach dem Ende des Besuchs mit zwei Seiten, auch „geblieben“.
Der Knoten rollt das zur übergeordneten Kampagne hoch und zeigt es nicht
in den Zeilen des Besitzers. Der nächtliche Abruf selbst und die
Portalseiten im Browser sind noch nicht gesehen.

### Nachtrag §18 — Zwilling und Lagebild (2026-12-04)

Damit ist Stufe 2 vollständig gebaut (0.1.427), auf oaap-test noch nicht
gemessen. Nach jedem täglichen Abruf spiegelt der Knoten Kampagnen und
Kurzlinks in den Zwilling des Mandanten: `Campaign` mit „Teil von“,
`ShortLink` mit „gehört zu“, Tageszahlen als Reihen (Aufrufe, bei
Kampagnen hochgerollt; angekommen, geblieben). Der erste Lauf reicht 30
Tage zurück, weil die Reihen einen Tag 31 Tage roh halten. Verschwundenes
wird `removed`. `points_to` (Link → Instanz) fehlt noch: Im Zwilling gibt
es kein Objekt je Instanz. Im Lagebild stehen die Kampagnen der letzten 7
Tage und eine Abweichung, wenn eine Kampagne am letzten Tag mindestens 50
Aufrufe und das Dreifache ihres Mittels hatte. Befehl: `oaap tenant
shortlinks <mandant> twin`.

### Nachtrag §18 — Messung (2026-12-04)

Auf oaap-test gemessen (0.1.427). Der Spiegel lief eine Minute nach dem
Update von selbst: zwei Kampagnen mit „Teil von“, zwei Links mit „gehört
zu“, acht Tagesreihen über 20 Tage, Zahlen gleich dem Speicher
(`sonde-fest` 9 = eigene 2 + `sonde-druck` 7). Ein zweiter Lauf schrieb
nichts doppelt. Das Lagebild zeigt `sonde-fest` mit 9 Aufrufen in 7 Tagen,
keine Abweichung (unter 50). Die zwei Links vom 4.12. kommen mit dem
nächtlichen Abruf. Nicht gemessen: die REST-Tür mit einem Schlüssel, der
Handy-Reiter im Browser, eine echte Abweichung.

### Nachtrag §19 — Etikett, gültig ab, Seite davor und danach (2026-12-12)

Für die Sponsorenwerbung des Handballportals: Vertrag 0.3 im Wegweiser
0.10.0. Ein Link trägt ein eigenes **Etikett** (`ref`, z. B.
`sponsor:17:display`), eindeutig je App bzw. Person; doppelt gibt `409`.
`PUT links/ref/<ref>` legt an oder ändert, die App muss sich keine Id
merken. Weiterleitungen kennen **gültig ab** und eine **Seite vor Beginn und
nach Ablauf** (302 dorthin statt 404); abgeschaltet bleibt 404. Auf
oaap-test über die Tür von `slprobe` gemessen, alle Schritte wie erwartet,
keine Adresse gespeichert. hbvp hat seinen Kurzlinkdienst:
`hbvp-kurzlinks` auf oaapx01 (`https://kurzlinks.hbvp.oaap.joomp.de`).

### Nachtrag — nur öffentliche Ziele werden geprüft (2026-12-25)

Die tägliche Prüfung und die Prüfung nach dem Umleiten fragen nur noch öffentliche Adressen (Referenz 0.1.564, CS 1345).
Vorher konnte ein Verantwortlicher über das Ziel eines Kurzlinks erfragen, was im Netz hinter dem Knoten antwortet. Ein Link
auf eine interne Adresse funktioniert weiter; die Plattform sagt nur nicht mehr, ob das Ziel lebt.

### Nachtrag §20 — ein Link gehört der Instanz, nicht ihrem Namen (2026-12-29)

Wurde eine App entfernt und eine andere bekam denselben Namen, sah die neue die Kurzlinks der alten und konnte sie umleiten.
Jetzt zählt die feste Kennung der Instanz (Vertrag 0.4, Wegweiser 0.10.6, Referenz 0.1.587). Eine umbenannte App behält ihre
Links. Ältere Links ordnet die Plattform einmal zu; war die App vorher schon entfernt, gehen sie an die, die den Namen dann trägt.
