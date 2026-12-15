# RFC-0148: A Movable Origin — Forge Addresses with a Fallback

- **Status:** **Accepted (2026-12-08)** — D1–D5 decided as recommended;
  **D6 decided 2026-12-14: GitHub organisation `oaap-platform`** (§8).
  Stage 0 measured (§9.1). **Stages 1+2 built (reference 0.1.509/0.1.510,
  2026-12-15), measured on oaap-test (§9.2)**; what stage 2 leaves to the
  move release is listed there. **Stage 3 done 2026-12-15:** nine
  repositories transferred to `oaap-platform`, move release 0.1.511/0.1.512
  measured on oaap-test (§9.3).
- **Date:** 2026-12-08
- **Authors:** Jörg (the need, 2026-12-08: „ich würde gern in der nächsten
  Zeit unsere Git Repos aus MDJoerg verlegen … eventuell eine eigene
  Organisation auf GitHub … oder eine Domäne und wir hosten selbst“; „so dass
  wir für die wenigen Installationen eine Zeit parallel fahren könnten oder
  zumindest das erste Update mit alternativen URLs starten können“), Claude
  (inventory, design)
- **Depends on:** `oaap.core.updates` (§2.2 recorded platform source),
  RFC-0012 §4 (shipped sources survive a move, B4), `oaap.data.store`
  (source objects), `oaap.apps.runtime` (instance source records)
- **Amends:** `oaap.core.updates` §2.2 (see D2)

## Summary

All our repositories live under one GitHub account, `MDJoerg`. Jörg wants to
move them — to a GitHub organisation of their own or to a forge we host
ourselves under our own domain; the target is not decided. Whatever the
target, the nodes that run today must not strand: the platform update, the
store lists and a few values stored in instances all carry a fixed
`github.com/MDJoerg/…` address.

This RFC makes the origin **movable before the move**. One shipped file
names the **forges** that carry our repositories, in order; one function
builds every address from it, for GitHub and for Forgejo. The platform
update falls back to another forge when the recorded one does not answer
and re-points itself when its origin moved. Store sources carry more than
one URL. Values that a recipe wrote into an instance are moved by the same
rule RFC-0012 §4 already uses for store sources: *what still equals what we
shipped moves with us; what someone edited stays and is reported.*

The release that ships this must reach every node **while the old address
still works**. After that, the move itself is a content change: a new
primary forge in the shipped file.

## 1. Motivation

- **The target is open, the preparation is not.** A GitHub organisation and
  a self-hosted forge need different things (§5), but both need the same
  ground: addresses taken from one place, a second address that is tried,
  and a way for a node to learn that its origin moved.
- **The update would strand first.** `oaap update` fetches `origin`, the
  remote stored in the node's working copy at clone time. Changing a default
  in the code reaches no existing node, because the code that would read the
  new default only arrives through the old address.
- **Few nodes, but not all in our hand.** Six nodes in the fleet, oaapx02
  updated by Jörg, foreign installations possible later. A move that needs a
  hand on every node is the move we want to avoid.
- **RFC-0012 saw this coming** („the repository is expected to move once
  more“) and solved it for store sources, with one URL each. This RFC extends
  the same rule to everything else that carries our address.

## 2. What exists today (verified in the code, 2026-12-08)

| Place | What carries the address | What happens on a move today |
|---|---|---|
| `platform/update.sh` | `git fetch origin` in the working copy; `OAAP_PLATFORM_REPO` (default `github.com/MDJoerg/oaap-reference`) is read **only to clone** a node that has no working copy | node keeps fetching the old address; changing the default changes nothing |
| `install.sh` | `OAAP_PLATFORM_REPO` default, written to `.env` | new installs only |
| `appctl.py` `SHIPPED_SOURCES` | two store sources with id, one `url`, `url_prefix`, `origin` text | moved by `reconcile_shipped_sources()` at the next update — only if the old URL still answers for that update; no fallback |
| Store lists (`oaap-apps/oaap-store.json`, `oaap-store/oaap-store.json`) | `package.git`, `links[].url`, `publisher` | content; entries point at the old place until edited |
| Instance source records | `{kind: git, url, path, ref}` per instance | a redeploy of a store-installed instance resolves again through the store; an instance installed by `oaap app install <url>` keeps its URL |
| Recipes (`platform/recipes/hilfe-assistent.json`, `oaap-docs/szenarien/…`) | `codeload.github.com/MDJoerg/oaap-docs` as the target of the help instance's destination `docs-origin` | stored target stays; the help library stops refreshing |
| App settings (`help` `HELP_WEB_TEMPLATE`, `studio` contract link) | defaults and examples in `oaap-app.yaml` | default changes with the package; a value already stored in an instance does not |
| `store-editor` (`checker.py`, `editor.py`) | knows only GitHub address forms (`raw.githubusercontent.com`, `api.github.com/repos/…/contents`) | cannot check or edit entries on a Forgejo |
| `oaap-imager` (`build-image.sh`, `install-oaap.sh`, example env) | clone URL, store source | new media only |
| Root `.gitmodules`, `oaap-docs/tools/check-docs.py`, `recherche` user agent, Markdown links | fixed addresses | development side; no node depends on them |

Container images are not affected: we build on the node; no image of ours is
pulled from `ghcr.io`.

## 3. Terms

- **Forge** — a place that hosts our repositories: a `kind` (`github` or
  `forgejo`), a `base` (`https://github.com/MDJoerg`,
  `https://git.example.org/oaap`) and an `id`.
- **Origin set** — the ordered list of forges for this platform version.
  Exactly one has the role `primary`; others are `mirror` (carries the same
  repositories now) or `previous` (carried them before; may still answer).
- **Move** — a release whose origin set has a new `primary`. The old primary
  becomes `previous`.

## 4. Proposal

### 4.1 One place for the address

The platform ships `platform/origin.json`:

```json
{
  "format": "oaap.origin/0.1",
  "forges": [
    {"id": "gh-mdjoerg", "kind": "github",  "base": "https://github.com/MDJoerg", "role": "primary"},
    {"id": "fj-oaap",    "kind": "forgejo", "base": "https://git.example.org/oaap", "role": "mirror"}
  ]
}
```

One function builds every address from a forge, a repository name, a ref and
a path:

| What | `github` | `forgejo` |
|---|---|---|
| repository (clone) | `{base}/{repo}` | `{base}/{repo}` |
| raw file | `https://raw.githubusercontent.com/{owner}/{repo}/{ref}/{path}` | `{base}/{repo}/raw/branch/{ref}/{path}` (a commit: `raw/commit/{sha}/…`) |
| archive | `https://codeload.github.com/{owner}/{repo}/tar.gz/{ref}`, top folder `{repo}-{ref}/` | `{base}/{repo}/archive/{ref}.tar.gz`, top folder `{repo}/` |
| browse | `{base}/{repo}/blob/{ref}/{path}` | `{base}/{repo}/src/branch/{ref}/{path}` |
| file with token | `api.github.com/repos/{owner}/{repo}/contents/{path}?ref=` (`Accept: application/vnd.github.raw`) | `{host}/api/v1/repos/{owner}/{repo}/raw/{path}?ref=` (`Authorization: token …`) |

Every place in §2 that writes or reads one of our addresses takes it from
here: `update.sh`, `install.sh`, `SHIPPED_SOURCES`, the recipes (a
placeholder `{origin:oaap-docs:archive}` instead of a fixed URL), the
store-editor, the imager. An operator may override the set on one node with
`OAAP_ORIGIN=<path or inline list>` in `.env`; an override wins and is never
moved by an update.

### 4.2 The platform update: fallback and re-pointing

- **Fallback.** `update.sh` fetches `origin` as today. If that fails, it
  tries the other forges of the origin set in order, each as a remote named
  `oaap-<forge id>`. A forge that answers is used for this run **only under
  the rule that already holds**: fast-forward from the installed revision,
  nothing else. The transcript says which forge delivered and why.
- **Re-pointing.** After a successful run, a migration step compares the
  `origin` URL with the origin set the *new* version ships:
  - `origin` equals a forge marked `previous`, and the `primary` answers and
    contains the installed revision → `git remote set-url origin <primary>`,
    `OAAP_PLATFORM_REPO` follows, the transcript says so.
  - `origin` is in no forge of the set → the operator chose it; left alone,
    reported once per update.
- **Why this does not break `oaap.core.updates` §2.2.** §2.2 forbids taking
  a different source *as a parameter*. Here the recorded source itself, in
  code delivered through it, announces where it moved; a source the operator
  set stays untouched. §2.2 gets one sentence for this (D2).

### 4.3 Store sources with more than one URL

- A shipped source gets `urls` (ordered) instead of `url`; the first is the
  one we mean, the others answer during a move. `url_prefix` gives way to the
  origin set.
- On the node the entry keeps `url` (the one in use) and `shipped_urls`.
  Reading a list tries `url`, then the other `shipped_urls`; a fallback is
  noted on the store page for the source („gelesen von …“).
- `reconcile_shipped_sources()` keeps its rule with one change: the stored
  `url` counts as *ours* if it is in **any** `shipped_urls` this node has
  seen, not only the last one. That closes the gap of a node that skipped a
  release.
- Trust is bound to the id, not to the URL (RFC-0012 §2) — a list read from a
  mirror is still the platform list.

### 4.4 Values stored in instances

Each release may carry a short list of **moved defaults**:

```json
[{"package": "help", "destination": "docs-origin",
  "was": "https://codeload.github.com/MDJoerg/oaap-docs", "now": "{origin:oaap-docs:archive}"},
 {"package": "help", "key": "HELP_WEB_TEMPLATE",
  "was": "https://github.com/MDJoerg/oaap-docs/blob/main/{path}", "now": "{origin:oaap-docs:browse}"}]
```

An entry names either a setting (`key`) or the target of a destination
(`destination`). Some values only move as a pair: the help app splits its
archive into the destination target (`https://codeload.github.com/MDJoerg/oaap-docs`)
and `HELP_ARCHIVE_PATH` (`/tar.gz/refs/heads/main`); on Forgejo they become
`{base}/oaap-docs` and `/archive/main.tar.gz` (§9.1, F3). Entries for one
instance are applied together or not at all. A migration step at update applies it to every instance of
the package whose stored value **equals `was` exactly**; anything else is left alone and
listed in the transcript. Instance source records `{kind: git, url}` follow
the same rule for URLs that start with a `previous` forge's base and name
one of our repositories.

### 4.5 Store lists and `package.git`

The lists are content: at the move their entries are rewritten to the new
primary (one script, checked by `check-store.py`). During a parallel phase
both forges carry the same repositories, so an old `package.git` keeps
working until the list is updated. Links into `oaap-spec` follow the same
script.

### 4.6 Outside the node

`.gitmodules`, `check-docs.py` (`OWN_LINK` built from the origin set), the
`recherche` user agent and the Markdown links are changed at the move by the
same script. They need no parallel phase.

## 5. How a move then runs

**A — GitHub organisation.** GitHub's „Transfer repository“ keeps the old
addresses redirecting (git, raw, codeload) as long as no new repository with
the old name is created under `MDJoerg`. Order: transfer → release with
`primary` = organisation, `previous` = `MDJoerg` → nodes re-point at their
next update → content script. The redirect carries nodes that are late; we
do not rely on it beyond that.

**B — own domain with Forgejo.** No redirect. Order: Forgejo pulls every
repository as a **mirror** of GitHub → release with `primary` = GitHub,
`mirror` = Forgejo (parallel phase; both answer) → once every node runs that
release: release with `primary` = Forgejo, `previous` = GitHub, mirror
direction reversed (Forgejo is now written to, GitHub pulls or stands
still) → content script → GitHub repositories archived, reachable for a
while → `previous` removed in a later release.

**Gate in both cases.** The release that brings §4.2/§4.3 must run on every
node before the old address may stop answering. The fleet overview of the
central node shows the version per node; the move waits for „all nodes at or
above X“. oaapx02 needs Jörg's update.

## 6. Stages

- **Stage 0 — measure** (§9): address forms and token access on a Forgejo
  mirror (candidate: projects.joomp.de), GitHub redirects after a transfer
  with a throwaway repository.
- **Stage 1 — the platform:** `origin.json`, the address function,
  fallback and re-pointing in `update.sh`, `install.sh` from the origin set.
  Shipped with `MDJoerg` as the only forge — nothing changes visibly.
- **Stage 2 — what nodes read:** store sources with `urls`, moved defaults
  for instances, recipes with the placeholder, store-editor for both kinds,
  imager.
- **Stage 3 — the move itself**, when Jörg has decided the target: second
  forge in the set, then §5.

Stages 1 and 2 can be built and rolled out now; they are the preparation
Jörg asked for.

## 7. What this RFC does not do

- It does not choose the target or the name (D6).
- It does not move foreign repositories that our lists name (BDT, partner
  apps); their owners move them.
- It does not add signatures. A mirror is trusted like the primary because
  the node learned it from code it already runs; signed tags are a later
  question (D5).

## 8. Decisions (decided 2026-12-08, Jörg: „Ja, wie empfohlen“)

D1–D5 are decided as recommended, each as option (a). D6 stays open: it is
the target of the move, decided when stage 3 comes. The one-sentence
amendment of `oaap.core.updates` §2.2 (D2) is written with stage 1.


- **D1 — Where the origin set lives.** (a) a file shipped with the platform,
  operator override in `.env`; (b) only in `.env`. *Recommended: (a)* — a
  move must reach nodes without a hand on each.
- **D2 — May an update re-point its own origin?** (a) yes, only from a
  `previous` forge of our set, operator choices untouched, `oaap.core.updates`
  §2.2 amended by one sentence; (b) no, report only. *Recommended: (a)* —
  otherwise every node needs a hand at the move.
- **D3 — Automatic fallback when `origin` does not answer.** (a) yes,
  fast-forward only, said in the transcript; (b) only with
  `oaap update --from <forge id>`. *Recommended: (a).*
- **D4 — Values stored in instances.** (a) rewrite where the value equals the
  old default exactly, report the rest; (b) report only. *Recommended: (a)* —
  same rule as RFC-0012 §4.
- **D5 — Trust in a mirror.** (a) like the primary for now, signatures later;
  (b) signed tags required before a mirror may deliver. *Recommended: (a)* —
  the mirror is named by the code itself; (b) belongs to a release-signing
  RFC of its own.
- **D6 — Target and name.** GitHub organisation or own domain, and which
  name. Jörg's; not needed for stages 0–2. **Decided 2026-12-14 (Jörg):
  the GitHub organisation `oaap-platform`, path A of §5, all submodule
  repositories; the root repository stays private under `MDJoerg`.**

## 9. Measurement

- **Stage 0:** on a Forgejo, a pull mirror of `oaap-store`: clone, raw file,
  archive and file-with-token by the forms of §4.1; a throwaway GitHub
  repository transferred to a test organisation: `git fetch`, raw and
  codeload on the old address after the transfer.
- **Stage 1** on `oaap-test`: origin set with a second forge that does not
  answer → update as today; first forge blocked (hosts entry) → update from
  the mirror, transcript says so; `origin` set to a `previous` forge →
  re-pointed; `origin` set by hand to a foreign URL → left alone, reported.
- **Stage 2** on `oaap-test`: store list read from the second URL; help
  instance with the old archive URL moved, one with an edited URL left alone.

### 9.1 Stage 0 measured (2026-12-08)

On `oaap-test` (0.1.494): a throwaway instance `fjorigin` of the store package
`forgejo` 15.0.11+oaap.5 (channel test, reading without sign-in switched on
as a public forge would have it), a measuring user `oaapmess` with a token
(`OAAP_TEST_FJORIGIN_TOKEN` in `test/.env`), and a **pull mirror** of
`github.com/MDJoerg/oaap-store` (interval 10 minutes). Measured through the
instance's LAN port of the gateway (`:8166`) and against GitHub.

| What | Result |
|---|---|
| Clone, `ls-remote`, with and without `.git` | ok; mirror head = GitHub head (`41268eb`) |
| `raw/branch/main/oaap-store.json` | 200, valid list (8 apps); sub-path ok |
| `raw/main/…` (short form) | 303 to `raw/branch/main/…` — use the full form |
| `raw/commit/<sha>/…` | 200 |
| `archive/main.tar.gz` | 200, top folder `oaap-store/` (GitHub: `oaap-store-main/`) |
| `src/branch/main/…` | 200 (view); `blob/main/…` (GitHub form) 404 |
| API raw, anonymous / with token / wrong token | 200 / 200 / **401** |
| Push to the mirror | refused: „mirror repository is read-only“ (403) |
| Old address after a transfer inside Forgejo (`mess` → `neu`) | raw 301 to the new place; git follows with a warning; a clone keeps the **old** URL as `origin` |
| GitHub: raw, codeload, `github.com/…/archive/main.tar.gz`, API raw | 200 each; `codeload` without ref 404 |

Findings:

- **F1 — names beginning with `oaap` are caught by the gateway.** The
  package routes `/oaap` (its setup door) and the gateway turns a route
  path into the Caddy matcher `/oaap*`, a plain prefix. So `/oaap/oaap-store`
  *and* `/oaap-project/oaap-store` end on the platform's admin sign-in; only
  `/api/…` came through. On an OAAP-hosted forge no owner may begin with
  `oaap` — unless the matcher gets a boundary (`/oaap` and `/oaap/*`). That is
  a general bug of the route generator (`appctl.py`, matcher
  `f" {r['path']}*"`: every app with a route `/x` also catches `/xyz`),
  fixed in stage 1, and it bears on D6: an organisation
  called `oaap` on our own Forgejo needs that fix first.
  **Closed ahead of stage 1** (09.12., reference 0.1.502, `oaap.core.gateway`
  0.2.33): a route matches by whole segments, `path /x*` plus
  `not path_regexp ^/x[^/]`, so the order of the routes is unchanged.
- **F2 — address forms** as in §4.1; the full raw form `raw/branch/{ref}` is
  the one to build (the short form redirects).
- **F3 — the archive's top folder differs** (`{repo}/` against
  `{repo}-{ref}/`). The help app drops the first level whatever its name
  (`sources.py`), so nothing breaks; but its archive is two values (§4.4).
  GitHub also serves `github.com/{owner}/{repo}/archive/{ref}.tar.gz` — one
  form for both kinds — but only through a redirect to `codeload`, a second
  host a destination would have to allow; the function keeps `codeload` for
  GitHub.
- **F4 — a wrong token is refused, not ignored** (401). A stale token sent to
  a public mirror breaks a read that would work anonymously: the store-editor
  and the fallback read without a token unless the source is marked private.
- **F5 — a mirror is read-only** and lags by up to its interval. The update
  fallback may therefore see an *older* head than the one installed; stage 1
  must treat „mirror head is an ancestor of the installed revision“ as
  „nothing new“, never as a step back (`git merge-base --is-ancestor`).
- **F6 — Forgejo redirects after a transfer**, like GitHub: a later
  reorganisation on our own forge is cushioned, but `origin` stays old — the
  re-pointing of §4.2 is needed there too.

**GitHub transfer (measured 2026-12-08).** Jörg created the organisation
`oaap-platform` (MDJoerg owner; `oaap` is taken by an unrelated organisation
since 2020). A throwaway repository `MDJoerg/oaap-umzug-probe` was created,
transferred with the API (`POST /repos/…/transfer`), and the **old**
addresses measured:

| Old address after the transfer | Result |
|---|---|
| `git ls-remote`, clone, `fetch` of an existing clone | ok; `origin` stays the old URL |
| `git push` to the old URL | accepted, with „This repository moved. Please use the new location“ |
| `raw.githubusercontent.com/MDJoerg/…` (also sub-paths) | 200 directly, no redirect visible |
| `codeload.github.com/MDJoerg/…/tar.gz/main` | 200, top folder `oaap-umzug-probe-main/` |
| `github.com/MDJoerg/…/archive/main.tar.gz`, API contents raw | 200 |
| `github.com/MDJoerg/…/blob/…` (view) | 301 to the new owner |

- **F7 — the old raw and codeload addresses lag by up to five minutes.**
  After a push through the old URL, the old `raw`/`codeload` addresses still
  served the previous content for at least 30 s while the new ones were
  current (`Cache-Control: max-age=300`, `X-Cache: HIT`); after 5½ minutes
  both were equal. That is the CDN cache, not a frozen copy — but a node
  reading the store list or the help archive through the old address right
  after a release may see the release before. Harmless for lists and docs; the
  platform update reads by git, which was current at once.
- **Consequence for path A (§5):** the GitHub redirect carries git, push,
  raw, codeload and the API; nodes keep working on the old address. The
  re-pointing of §4.2 is still what makes them leave it — a redirect lasts
  only as long as nobody creates a repository with the old name under
  `MDJoerg`.

Jörg deleted the probe repository afterwards (2026-12-08).

`fjorigin` stays on `oaap-test` for the measurements of stage 1 (fallback
and re-pointing need a mirror); the empty organisations `oaap`,
`oaap-project`, `mess` and the mirror under `neu` are measuring leftovers,
removed with the instance.

### 9.2 Stages 1+2 built and measured (2026-12-15)

Built in reference 0.1.509 (fix 0.1.510):

- `platform/origin.json` — `MDJoerg` primary, `oaap-platform` with a fifth
  role **`next`**: the announced target of a move that may not answer yet.
  It is tried in the fallback, never re-pointed to. With path A the
  organisation carries nothing before the transfer, so neither `mirror`
  nor `previous` fits.
- `services/origin.py` — address forms of §4.1 for both kinds; `urls`,
  `repoint`; `OAAP_ORIGIN` override.
- `update.sh` — fallback (§4.2, D3), clone included; reads the
  **installed** `origin.json`, so the fallback works from the update after
  the one that brought it.
- `migrate.sh` — re-pointing (§4.2, D2). Lives in the NEW code, so the
  release that names `MDJoerg` as `previous` re-points on its own update.
- `install.sh` — default address from `origin.json`.
- Store sources (§4.3) — `SHIPPED_SOURCES` from `origin.json` (`urls`,
  `url_prefixes`), `shipped_urls` kept on the node as history, a shipped
  source read from its other addresses when its own fails; an operator's
  address gets no fallback.
- `oaap.core.updates` 0.18 — the sentence of D2.
- `test/test_origin.py`.

**Left to the move release (stage 3), on purpose:** moved defaults in
instances (§4.4: the help archive `docs-origin`, `HELP_WEB_TEMPLATE`), the
recipe placeholder, the store lists' `package.git` (§4.5) and the
development side (§4.6). Path A keeps the old GitHub addresses
redirecting, and every step of these runs in `migrate.sh` or is content —
so the release that makes `oaap-platform` primary carries them and applies
them on its own update. The store-editor's Forgejo forms and the imager
are not needed for path A.

Measured on oaap-test:

| What | Result |
|---|---|
| update 0.1.508 → 0.1.509 | 10/10 core services; store sources got `shipped_urls` (both forges), nothing else moved |
| `origin` set to a non-existent GitHub address, `oaap update --check` | **0.1.509: nothing found** — the fallback left out the address of `.env` (= the primary) instead of the one that failed (**F8**, fixed in 0.1.510) |
| same with 0.1.510 | „delivered by https://github.com/MDJoerg/oaap-reference“, recorded source unchanged |
| re-pointing with that foreign `origin` | „not one of our addresses -- left alone“ |
| re-pointing from a `previous` forge, a primary without the revision, a primary that does not answer | in `test_origin.py` against local repositories (git `insteadOf`); on a node at the move release |

### 9.3 Stage 3: the move (2026-12-15)

The fleet was on 0.1.510 first (oaapx02 by Jörg). Then path A:

- **Transferred** with the GitHub API (`POST /repos/MDJoerg/<repo>/transfer`),
  oaap-lab first as a probe, then the other eight: oaap-apps, -design,
  -docs, -examples, -imager, -lab, -reference, -spec, -store. Visibility
  kept (design, examples, lab private). `oaap-root` and the repositories
  outside the project (oaap-hbsha, oaap-campus, oaap-starter) stay at
  MDJoerg.
- **Old addresses measured right after**, from oaap-test: `git ls-remote`
  of reference and store, raw (apps and store list), codeload (docs) and
  the API all answer; `oaap update` against the old `origin`: „Already up
  to date“.
- **Move release 0.1.511:** `origin.json` primary `oaap-platform`,
  `MDJoerg` previous (also the built-in fallback); defaults in install.sh,
  update.sh and the help recipe. New `appctl migrate-origin`, run by
  `migrate.sh` before `migrate-networks`: a destination target and an
  instance's package source (`source.url`) at a previous forge follow to
  the primary if the repository answers there (`origin.follow`); a
  repository that stayed behind keeps its address. The gateway listener
  is rewritten in the same update, no instance is rebuilt.
- **0.1.512:** the store sources' label „Herkunft: MDJoerg / …“ follows
  too (F9, seen on oaap-test with 0.1.511).
- Content: store lists (`package.git`, publisher), app READMEs and
  defaults, docs, imager and `.gitmodules` name `oaap-platform`. Accepted
  RFC texts keep their old links (history; the redirect carries them).

| What (oaap-test, 0.1.510 → 0.1.511 → 0.1.512) | Result |
|---|---|
| platform source | „Platform source moved: …/MDJoerg/oaap-reference -> …/oaap-platform/oaap-reference“, `.env` likewise; next `oaap update`: „Already up to date“ from the new address |
| store sources | both moved to `oaap-platform`, label follows with 0.1.512 |
| package sources | 38 instances moved, local packages untouched |
| destinations | 2 × `docs-origin` moved, gateway listener 0 × MDJoerg; the help app fetches its archive through it: 200, 157 kB |
| core services | 10/10 after each step |

**F9** -- the store source's „Herkunft“ is a stored label, not derived:
moving the URL left it at `MDJoerg / …`. Fixed in 0.1.512 for labels we
wrote; a label the operator wrote stays.

## Deutsche Zusammenfassung

**Worum es geht.** Unsere Repos sollen aus `MDJoerg` umziehen, entweder in
eine eigene GitHub-Organisation oder auf ein selbst gehostetes Forgejo unter
eigener Domäne. Das Ziel steht noch nicht fest. Die laufenden Knoten dürfen
dabei nicht hängen bleiben. Heute steht `github.com/MDJoerg/…` fest im
Plattform-Update, in den Store-Quellen, in den Store-Listen und in ein paar
Werten, die Rezepte in Instanzen geschrieben haben.

**Was heute passieren würde** (im Code nachgesehen): `oaap update` holt von
der Remote-Adresse, die beim Klonen in der Arbeitskopie gespeichert wurde
(`origin`). Ein neuer Standardwert im Code kommt nie an, weil der neue Code
nur über die alte Adresse kommt. Die Store-Quellen ziehen schon heute mit
(RFC-0012 §4), aber nur mit einer URL und nur, solange die alte noch
antwortet. Bei Hilfe-Assistent und Studio bleiben gespeicherte Adressen
stehen. Der Store-Editor kennt nur die Adressformen von GitHub.

**Der Vorschlag.**
- **Eine Datei** `origin.json` in der Plattform nennt die Forges (GitHub oder
  Forgejo) in Reihenfolge: eine Hauptadresse, dazu Spiegel oder frühere
  Adressen. Eine Funktion baut daraus alle Adressen (Klonen, Rohdatei,
  Archiv, Ansicht) für beide Arten.
- **Das Update weicht aus:** Antwortet `origin` nicht, versucht es die
  anderen Forges, nur als Vorspulen ab der installierten Version. Liegt
  `origin` auf einer früheren Adresse unserer Liste, stellt das Update selbst
  um. Hat jemand die Adresse von Hand gesetzt, bleibt sie und wird gemeldet.
- **Store-Quellen bekommen mehrere URLs**, gelesen wird die erste, die
  antwortet.
- **Gespeicherte Werte in Instanzen** werden nur umgeschrieben, wenn sie noch
  genau dem alten Standard entsprechen. Das ist dieselbe Regel wie bei den
  Store-Quellen.

**Ablauf beim Umzug.** *GitHub-Organisation:* übertragen (GitHub leitet die
alten Adressen weiter), dann ein Release mit der neuen Hauptadresse.
*Eigenes Forgejo:* zuerst spiegeln, dann ein Release mit beiden Adressen
(Parallelbetrieb), dann ein Release mit Forgejo als Hauptadresse, zuletzt
GitHub archivieren. **In beiden Fällen gilt:** Das Release mit diesem
Mechanismus muss auf allen Knoten laufen, bevor die alte Adresse wegfällt.
oaapx02 braucht dein Update.

**Stufen.** 0 Messung (Forgejo-Spiegel, GitHub-Weiterleitung). 1 Plattform
(`origin.json`, Ausweichen und Umstellen im Update). 2 alles, was Knoten
lesen (Store-Quellen, Instanzwerte, Rezepte, Store-Editor, Imager). 3 der
Umzug selbst, sobald du das Ziel entschieden hast. **Stufen 1 und 2 können
jetzt gebaut werden.** Sie sind die Vorbereitung, um die du gebeten hast.

**Stufe 0 gemessen (08.12., §9.1):** Wegwerf-Forgejo `fjorigin` auf
oaap-test mit Pull-Spiegel von `oaap-store`. Alle Adressformen stimmen.
Befunde: **F1** Das Gateway macht aus der Route `/oaap` den Vergleich `/oaap*`
(reiner Textanfang). Jeder Besitzername, der mit `oaap` beginnt, landet auf
der Plattform-Anmeldung. Das ist ein allgemeiner Fehler der Routen, wird in
Stufe 1 behoben und ist wichtig für D6. *(Am 09.12. vorgezogen und behoben, Referenz 0.1.502: Routen gelten für ganze Pfadsegmente.)* **F3** Das Archiv der Hilfe besteht
aus zwei Werten, die nur zusammen umziehen. **F4** Ein falsches Token wird
abgewiesen statt ignoriert. **F5** Der Spiegel hinkt bis zu seinem Intervall
hinterher, ein älterer Stand darf nie als Rückschritt gelten. **F6** Auch
Forgejo leitet nach einem Umzug weiter. **GitHub-Übertragung gemessen**
(neue Organisation `oaap-platform`): Unter der alten Adresse funktionieren
danach Git, Push, raw, codeload und die API. **F7:** raw und codeload unter der
alten Adresse hinken bis zu 5 Minuten hinterher (CDN-Zwischenspeicher), das
Git-Update ist sofort aktuell.

**Entscheidungen (08.12., Jörg: „Ja, wie empfohlen“):** D1–D5 wie empfohlen, D6 bleibt offen bis Stufe 3. Die Empfehlungen im Einzelnen: D1 Liste als
mitgelieferte Datei mit Knoten-Override (empfohlen); D2 Update darf seinen
Ursprung selbst umstellen, nur von einer früheren Adresse unserer Liste
(empfohlen, kleine Änderung an `oaap.core.updates` §2.2); D3 automatisches
Ausweichen (empfohlen); D4 Instanzwerte umschreiben, wenn sie genau dem
alten Standard entsprechen (empfohlen); D5 Spiegel vorerst so vertrauen wie
der Hauptadresse, Signaturen später (empfohlen); D6 Ziel und Name: deine
Entscheidung, für Stufen 0–2 nicht nötig.

**D6 entschieden (14.12., Jörg):** GitHub-Organisation `oaap-platform`, alle
Submodule ziehen um, das Root-Repo bleibt privat bei `MDJoerg`.

**Stufen 1+2 gebaut (15.12., Referenz 0.1.509/0.1.510, §9.2).** `origin.json`
nennt `MDJoerg` als Hauptadresse und `oaap-platform` mit der neuen Rolle
`next` (angekündigtes Ziel, darf noch nicht antworten). Das Update weicht
auf die anderen Adressen aus, das Umstellen steht in `migrate.sh`. Die
Store-Quellen kennen beide Adressen. Auf oaap-test gemessen: Das Ausweichen
fand in 0.1.509 nichts (**F8**: es ließ die falsche Adresse aus), in 0.1.510
liefert es. Eine von Hand gesetzte Adresse bleibt stehen. Instanzwerte der
Hilfe, Rezept und Store-Listen kommen erst mit dem Umzugs-Release: GitHub
leitet die alten Adressen weiter, und diese Schritte laufen ohnehin im neuen
Code.

**Stufe 3, der Umzug (15.12.).** Die Flotte war vorher auf 0.1.510. Dann
wurden die neun Repos per GitHub-API nach `oaap-platform` übertragen, zuerst
oaap-lab zur Probe; `oaap-root` und die Repos außerhalb des Projekts bleiben
bei MDJoerg. Alle alten Adressen (git, raw, codeload, API) leiten weiter.
Das Umzugs-Release 0.1.511 macht `oaap-platform` zur Hauptadresse und
`MDJoerg` zur früheren. Beim Update ziehen die Plattform-Quelle, die
Store-Quellen, die Paketquellen der installierten Apps und die
Destinations des Hilfe-Assistenten mit, ohne dass eine Instanz neu gebaut
wird. Auf oaap-test gemessen: 38 Paketquellen und 2 Destinations umgestellt,
der Hilfe-Assistent holt sein Archiv über die neue Adresse. 0.1.512 zieht
zusätzlich die Anzeige „Herkunft“ der Store-Quellen nach (Befund F9).
