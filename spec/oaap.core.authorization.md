# oaap.core.authorization — Business Authorization

- **ID:** `oaap.core.authorization`
- **Version:** 0.6.2 (**a value fixed in a template limits a delegate like one filled in the tenant**, §2.12; reference 0.1.588). 0.6.1 (**a declaration belongs to a tenant and an app**, §2.2: a package installed in one tenant changes no other tenant's roles; a second grant entry without a restriction is never "unchanged"; reference 0.1.584). 0.6 (**teams**, §2.14: identity names the tenant's teams with what
  each team's realm group gives -- `GET /internal/authz/teams` and the verb `teams`
  at the admin door; RFC-0131 §12)
- **Previous versions:** 0.5.3 (the confirmation of §2.10 may also be the tick of a tenant
  build, RFC-0055 §14 item 4), 0.5.2 (the operator's confirmation of §2.10 may also be given in the
  portal's store, by a `server_admin` -- judged by the host from the actor's record), 0.5.1 (a delegate finds one person by exact name, §2.12; the reference
  client keeps no empty answer, §2.4; RFC-0067 D7, D8), 0.5 (**delegation**, §2.12: `may_grant` is enforced at a door
  where the signed assertion proves the person; **agents**, §2.13: a machine principal
  with its own assignments, one act to make one; RFC-0067), 0.4 (setup from the declaration, §2.11: one explicit act
  makes roles, collections, mappings and the realm's groups for every template of
  an app; optional `suggested_group` per template), 0.3 (administration by an app, §2.10: a privileged app of
  the tenant administers roles, collections, assignments and mappings through
  `/authz/admin/*`; `retire`, §2.6; RFC-0045 A7), 0.2 (the provider's groups, §2.9: a tenant maps a
  group of its realm to a role collection, evaluated at every login; RFC-0045
  stage 3), 0.1 (declaration, roles, collections, assignments, `effective`,
  client)
- **Maturity:** draft
- **Based on:** RFC-0067 (working in a context: delegation and agents, 0.5);
  RFC-0045 (business authorization: the app declares, the tenant
  grants, the data holder checks — stages 1, 2 and 3); RFC-0056 §4 (groups of the
  provider as a later source); RFC-0027 (API keys, scopes); RFC-0040 (the person
  behind the name); RFC-0004 (manifest)
- **Runs in:** the identity service (`oaap.core.identity`), decided by Jörg
  2026-10-03: identity knows the user id, the tenant, the keys and the login —
  the provider mapping of stage 3 must run there.
- **Manifest:** adds the optional section `authorization`, manifest minor **0.6**.

## 1. Purpose

Platform roles decide who enters the node, a tenant, a route. This capability
answers a different question — *what may this person do inside an app* — and
never mixes the two layers (RFC-0045 §1): a business grant never confers a
platform role, never opens a route, never crosses the tenant.

It is **optional on both sides**. An app that declares nothing keeps its own
model. A node without grants answers every `effective` call with an empty list,
and a client that cannot get an answer **fails closed**.

## 2. Interface

### 2.1 The manifest section `authorization` (manifest ≥ 0.6)

```yaml
authorization:
  objects:
    - key: team                      # unique in the app
      title: Mannschaft              # the manifest's words (RFC-0014)
      activities: [read, edit_lineup, manage_members]
      fields:
        - key: team
          context: Mannschaft        # a twin object type — reserved for stage 2b (§2.8)
        - key: area
          values: [news, sponsoring] # fixed list of value ids
  role_templates:
    - key: trainer
      title: Trainer/in
      grants:
        - object: team
          activities: [read, edit_lineup]
          team: $context             # filled by the assignment (§2.4)
      may_grant: [co_trainer]        # delegation — reserved (§2.8)
```

Rules, checked at manifest validation (a violation is an error, not a hint):

1. `key`s match `^[a-z][a-z0-9_]{0,31}$`; object keys, activity keys within an
   object, field keys within an object, template keys are unique.
2. A template's grant names an **existing object**, only **declared
   activities** of it, and for a field either a list of declared values, a
   single declared value, `$value` (filled by the tenant's role, only for a field
   with `values`) or `$context` (filled by the assignment, only for a field with
   `context`). A field not named in a grant means *no restriction on that field*.
3. `may_grant` names existing template keys of the same app (enforced since 0.5,
   §2.12).
4. Titles are non-empty text; no other keys are allowed in these objects.
5. A value is stored as its **id**, never its label.
6. (0.4) A template may carry `suggested_group`: a group path (§2.11). It is
   only a suggestion — not part of what the declaration promises, not compared,
   and a violation of its shape is an error like any other.

An app that has the section must declare `oaap_manifest: "0.6"` or newer
(version gating like every other field added after 0.1).

**`administer: true`** (0.3, additive, same manifest minor): the app asks to
**administer** the grants of its own tenant (§2.10). It is a boolean, not part of
the declaration: it is neither registered nor compared, and an app may have it
without declaring any object or template (the admin app declares nothing). It
grants nothing by itself: the key is minted only if the operator confirms at the
install (§2.10).

### 2.2 Registering a package's declaration

At install the declaration of the package is registered with the identity
service under `(tenant id, app id)`, with the package's version. The request
names the tenant; one the node does not know is refused. Registration is
**all-or-nothing** and compares the new declaration with the registered one,
exactly as `oaap.data.model` §2.5 compares type definitions:

| change | kind |
|---|---|
| a new object, activity, field, template, or a new activity/object in a template's grant, a new value in a list | **additive** |
| anything removed: object, activity, field, value, template, grant entry; a field's source changed (`values` ↔ `context`); `key` renamed (= removed + added) | **destructive** |
| title changes only | unchanged (presentation) |

A grant entry is compared **whole**: activities and restrictions together. The
same activity on the same object under other restrictions -- fewer, more, or a
second entry beside the first -- is never "unchanged".

An app id says nothing about who built a package. So a declaration counts in
the tenant that installed it and MUST NOT change what a role gives in another
one. The production and the test instance of one tenant share it; what a test
package would add to roles people already hold is therefore part of the
envelope rule (`oaap.apps.runtime` 2.14).

A destructive change is **shown before the install proceeds** and names the
roles (and the number of assignments) of the tenant that would lose
something; the install stops unless the operator confirms. When an app has
registered nothing before, there is nothing to compare. A package **without**
the section on a later version, after it had one, is a destructive change of
everything it had.

State: `authorization.json` in the identity data directory (atomic write, one
lock, like `users.json`). Declarations and grants are keyed by
`(tenant id, app id)` (RFC-0045 A3: a role belongs to the tenant and the app,
not to an instance). Declarations recorded per app id before reference 0.1.584
stay readable: a tenant that has a role or an instance of the app reads its old
one until its next install writes its own.

### 2.3 What the tenant builds

Maintained by `tenant_admin` of the tenant and `server_admin` (never more).
Every change is an entry in the tenant's log (`oaap.core.tenant` 1.7).

- **Role** — a template plus values: `{app, template, name, values: {field:
  [value ids]}}`. A `values:` field not filled stays unrestricted only if the
  template did not mark it `$value`; a `$value` field must be filled.
- **Role collection** — a named bundle of roles across apps of the tenant. Only
  collections are assigned; a single role is a collection of one created
  implicitly.
- **Assignment** — `{collection, subject, context, valid_from, valid_to,
  granted_by}`; `subject` is a **user id** (RFC-0040). `context` maps every
  `$context` field of the bundle's templates to **a twin object id**, checked at
  assignment time to be a non-empty id of the right type shape (the check
  against the tenant's twin is §2.8). `granted_by` is **always the
  authenticated caller**, never taken from the request.

### 2.4 The grants an app asks for — `effective`

```
GET /authz/effective?user=<user id>
Authorization: Bearer <instance key, scope oaap.authz>
```

Answers, for **this app's own objects only**, what the person holds *now*:

```json
{"user": "<id>", "app": "<app id>", "tenant": "<tenant id>",
 "grants": [
   {"object": "team", "activities": ["read", "edit_lineup"],
    "fields": {"team": ["<twin object id>"], "area": ["news"]},
    "valid_to": "2026-12-31"}
 ],
 "fresh_for": 30}
```

- Collections, roles, validity and the context are already **resolved**
  (flattened). The app learns *that* a person holds something, never *why*, and
  never another app's grants.
- A field absent from `fields` means **unrestricted**; an empty list means
  **nothing**.
- The key is minted at install exactly as the twin's key (RFC-0027 D5), with the
  scope `oaap.authz` and the app id in its record. It works only for the instance
  it was minted for and only for the tenant of that instance: a `user` of another
  tenant answers 404, not an empty list.
- `fresh_for` is 30 seconds (RFC-0045 A4): a client may cache an answer for at
  most that long; a revocation is effective within that bound. The reference client
  keeps no **empty** answer: somebody just given their first right may use it at once.
  Somebody who already holds a right can still wait up to that bound for a new one.
- **Not a header.** `X-OAAP-Roles` stays the platform-role list only.

The reference client (`oaap-reference/platform/authz_client.py`, stdlib only)
offers `may(user, "team.edit_lineup", team=<id>)`. It **fails closed**:
unreachable service, unknown object, unparseable answer, an answer for another
app — all return `False`.

### 2.5 The read-only list: "what could be allowed here"

`GET /internal/authz/declarations?tenant=…` (internal key + actor) lists the
registered declarations — objects, activities, fields, templates — for the apps
the tenant has an instance of. It carries no assignment.

### 2.6 Administration API

All under `/internal/authz/…`, guarded by the internal key, with `actor` in the
body (`authority(actor)` decides the tenant, never the request):

| verb | path | |
|---|---|---|
| POST | `/internal/authz/register` | register a package declaration for `tenant` (host only, §2.2) |
| GET | `/internal/authz/declarations` | §2.5 |
| GET/POST | `/internal/authz/roles` | list / create a role |
| GET/POST | `/internal/authz/collections` | list / create (roles by id) |
| POST | `/internal/authz/assignments` | assign a collection to a user, with context and validity |
| DELETE | `/internal/authz/assignments/<id>` | end an assignment (**revoke** — grants are not people, a revoke is allowed; the record stays marked ended, it is not erased) |
| GET | `/internal/authz/assignments?user=…` | list |
| POST | `/internal/authz/roles/<id>/retire`, `/internal/authz/collections/<id>/retire` | **retire** (0.3, below) |

`oaap authz …` (CLI) calls the same functions.

**Retire (0.3).** Nothing here deletes (K3.3), but a typo in a role name would
stay for ever. `retire` marks a role or a collection `retired: {at, by}`; the
record stays. A retired **role** cannot join a new collection; a retired
**collection** cannot be assigned or mapped any more. Neither can be retired
while something still stands on it: a collection with a **live assignment or a
mapping** (`collection_blockers`), a role that is in a collection that is not
retired — the answer names what blocks, so the order is always collection
first, then its roles. Retiring twice changes nothing. A retired thing
keeps its **name taken** (the record stays; a log line that names it must keep
meaning one thing), and the error for a new one of that name says so. Log actions `authz.role-retire`,
`authz.collection-retire`.

### 2.7 First consumer

`partnerverwaltung` declares objects over its own types (`organisation`,
`person`) and templates, as the first consumer (RFC-0045 stage 2).

### 2.8 Reserved — accepted and stored, not built

(`may_grant` delegation left this list in 0.5, §2.12.) `concept:` value sources (semantic types,
own RFC), the check of a context against the twin (kept reserved by RFC-0067 D5: a context
is an opaque, stable id, and the core service does not depend on the optional
store), the default collection for
self-registered people (A6), derivation rules (A1), twin-side enforcement
(§8.3). A manifest that uses a reserved key is **accepted** and the key is kept;
nothing enforces it, and the admin list says so.

### 2.9 The provider's groups (0.2, RFC-0045 §5)

The provider says **who** a person is; OAAP says **what** they may do. A group
of the tenant's realm can stand for a role collection through a **mapping**
the tenant writes (`tenant_admin`, never more than the tenant): `{group,
collection}`. A group nobody mapped grants nothing.

- **By path.** The token carries the group's **path** (`Verein/Hallenwart`,
  leading slash removed) and nothing else — measured 2026-10-03: the product's
  mapper offers no id. A renamed group therefore stops granting at the next
  login (**fails closed**: nothing is given, nothing else is lost).
- **Read at every login**, first login included. The person's assignments with
  `source: idp` are brought in line with the groups the provider asserts
  *now*: a group newly held gives a new assignment (`granted_by: idp:<group>`,
  `via: <group>`); a group no longer held ends it (`ended_by: login: …`, the
  record stays). The effect is **weaker than a direct assignment** (which counts
  on the next request); the admin page and the CLI say "read again at every
  sign-in". No `groups` claim at all counts as no groups.
- **Only what it made.** A right somebody gave by hand is never touched by a
  login. Removing a mapping ends, at once, the assignments it gave.
- **Never a platform role.** Nothing in this capability can name one; `server_admin`,
  `support` and `tenant_admin` are not reachable from a group — a group called
  `tenant_admin` is a group called that.
- **Not everything can be given by a group:** a collection that needs a
  **context** (a group says "is a trainer", not "of team mB") and a collection
  with a `may_grant` role (a delegation chain must not start in the provider's
  console) cannot be mapped.
- **A failure never blocks the login:** the sync is reported and retried at the
  next login.
- The connector puts a group-membership mapper on the client OAAP makes
  (`oaap.net`/RFC-0056 §5); without it no `groups` reach OAAP.

Routes: `GET/POST /internal/authz/mappings`, `DELETE
/internal/authz/mappings/<id>`; CLI `oaap authz mappings|map-add|map-remove`.
Log actions: `authz.mapping-add`, `authz.mapping-remove`, `authz.idp-sync`.

### 2.10 Administration by an app (0.3, RFC-0045 A7)

Until 0.2 the administration API opened only to the host's internal key, so no
app could build a surface for it. 0.3 adds **one more door**, for an app the
operator made a *tenant administrator's tool*. Same functions behind it, a
different caller.

**The key.** A second key scope, **`oaap.authz.admin`**, minted at the install
of an instance whose manifest has `authorization.administer: true`, and only if
the operator confirms (`--confirm-administer`; without it the install stops and
says what the key can and cannot do). Since 0.5.2 the same confirmation may be
given **in the portal's store** (`oaap.core.portal` §2.6): the refused install
comes back as a question (`needs: confirm_administer`), the store shows what the
key can and can never do, and the install is queued once more with the
confirmation **naming the app**. The host counts it only if the actor is a
**`server_admin` by their own record** -- never by the request -- and only for
exactly that app id; a `tenant_admin`'s confirmation is ignored. An update of an
instance whose door is already open does not ask again, wherever it comes from.
Since 0.5.3 a **tenant build** (RFC-0055 §14 item 4) may confirm too: a step
`app.install` with `confirm_administer` naming the same tick as its `when`.
The tick is given by the `server_admin` starting the build, never written into
the profile in advance, and never taken from a prospect's request. One key per instance, minted once like the
others, bound — by what the host recorded, never by the request — to the **tenant
of that instance**. It is not the key of §2.4 and cannot be used for it; the key
of §2.4 cannot be used here.

**The door.** `/authz/admin/<verb>` on the gateway path `/authz/*`, mirroring
`/internal/authz/<verb>` for `declarations`, `roles`, `collections`,
`assignments`, `mappings`, `teams` (0.6, §2.14) and the two `retire` verbs, and
adding three reads for a surface:

| verb | path | |
|---|---|---|
| GET | `/authz/admin/users` | the people of the tenant: `id`, `username`, display name, `active`; no password, no platform role, no e-mail. `?kind=machine` (0.5): the tenant's agents instead, each marked `kind: machine`; principals the platform made for itself (`instance:`, `remote:`) never appear |
| GET | `/authz/admin/effective?user=…` | per app of the tenant's declarations the resolved grants (as §2.4) **and** the assignments behind them with collection, `source`, `via`, validity, `live`, `orphaned` (§2.12), and the subject's `kind` |
| GET | `/authz/admin/log` | the tenant's log entries whose action starts with `authz.`, newest first |

There is **no** `register`, no `instance` and no way to register a declaration:
those stay the host's.

**Who is acting.** Every call names `on_behalf_of`, the user id the app read from
`X-OAAP-User-Id`. **Identity checks the person itself**: a real, active, human
account whose platform role is `tenant_admin` of the key's tenant, or
`server_admin`. Anything else is **403**, whatever the app's own page said. The
tenant is the key's, always; a `server_admin` is a person here, never a way to
another tenant. Every write is an entry in the tenant's log with **the person**
as the actor (`role` as the platform knows it), plus the instance in the detail;
`granted_by` is the person, never the app.

**What this key can never do** (checked, not hoped): touch another tenant;
name, give or read a platform role; create, change or delete a user (`never:
users`); register or withdraw a declaration; mint or change a key. A rehearsal (RFC-0030)
instance is never given this key (it would administer the production tenant).

**What the operator must know.** The app is a **privileged door**. Whoever holds
its container holds a tenant administrator's rights over *grants* — not over
platform roles, not over any other tenant. `on_behalf_of` is as strong as the
app's word: identity can verify that the named person **is** an administrator, not
that they sit at the screen now. This is why the key is not minted without a
confirmation, and why the log names the person.

### 2.11 Setting up from the declaration (0.4, RFC-0045 §11.4)

A tenant that installs an app with a declaration makes, for every template, the
same things by hand: a role, a collection that holds it and — if a group of the
realm should give it — a mapping and the group itself. 0.4 adds **one explicit
act** that does it for one app in one tenant: **setup**.

**A suggestion in the manifest (§2.1, rule 6).** A template may carry
`suggested_group`, a group path such as `Verein/Trainer`. It is a **suggestion**:
it is not a promise of the declaration, it is not compared (§2.2), and changing
it is never destructive. The tenant has the last word (below).

**The plan** is a pure function of the stored declaration and the tenant's roles,
collections and mappings; it writes nothing and is what `--dry-run` prints. Per
template, in declaration order:

| the template … | role | collection | mapping and realm group |
|---|---|---|---|
| has a grant with `$value` | **skipped** — the tenant chooses values (`role-add --value`) | — | — |
| has a grant with `$context` | made | made | **not made** — a group says "is a trainer", not "of team mB" (§2.9) |
| has neither, and a group path is known | made | made | made |
| has neither, and no group path is known | made | made | not made; the plan says so |

- **The group path** is, in this order: the one the tenant names for this
  template (`--group-for key=Path`), else `suggested_group`, else none.
- **Names.** The role and the collection take the template's `title`, or the name
  the tenant chooses for this template (`--name-for key=Name`, 1 to 80 characters,
  no blank at either end, no control character). That is the way out of a
  *conflict* below. A role that is *present* already keeps its name; the plan then
  says that the chosen name was not used.
- **Idempotent.** A thing is *present* when a non-retired role of the same app and
  template with no values exists (whatever its name); a non-retired collection
  holds exactly that role; a mapping of that group to that collection exists.
  A present thing is not touched. A name that is **taken by something else** is a
  *conflict*: that template is skipped and says why, the others go on. A retired
  thing is never reused (§2.6).
- **Selection.** `--only key,key` and `--skip key,key` choose templates; an unknown
  key is refused before anything is written.
- **Group path rules.** 1 to 3 segments joined by `/`, each 1–64 characters, no
  leading or trailing blank, no control character.

**Apply** has an order, and the order is the rule:

1. The realm groups first, through the connector verb `groups` (RFC-0056 §6): the
   groups that the plan will map and that are missing. If this step is asked for
   and **fails, nothing is written on the OAAP side.**
2. Then the roles, the collections, the mappings — through the same routes as the
   single commands, so each leaves its usual log entry (`authz.role-create`,
   `authz.collection-create`, `authz.mapping-add`).
3. One summary entry `authz.setup` in the tenant's log: app, counts, conflicts.

A tenant whose provider was **not made by a connector** (or has none), and
`--no-groups`, skip step 1: the mapping is still written, and the answer says that
**the group has to exist in the realm before it gives anything**.

What setup **never** does: run by itself (not at install, not at redeploy, not as a
side effect of anything — the build profile has it only as the explicit step
`authz.setup`, RFC-0055); give or name a platform role; create or change a person
or a membership; delete or change anything that is already present; touch another
tenant.

CLI: `oaap authz setup --tenant <label> --app <app> [--only K,K] [--skip K,K]
[--group-for KEY=PATH]… [--name-for KEY=NAME]… [--no-groups] [--dry-run]`.
Log action: `authz.setup`.

### 2.12 Delegation (0.5, RFC-0067 §3)

A holder of a template with `may_grant` hands on what it lists, through a door of
its own, under `/authz/delegate/`. The instance's ordinary key (§2.4) opens it.

| verb | path | |
|---|---|---|
| GET | `/authz/delegate/grantable` | per granting assignment: its context, its end, the collections this person may hand on and the context fields each needs |
| GET | `/authz/delegate/person?name=` | one exact user name → `{id, name, display_name, kind}` |
| POST | `/authz/delegate/assignments` | `{collection (id), user (id), context, valid_to}` → 201 with the assignment and `end_set_by_holder` |
| DELETE | `/authz/delegate/assignments/<id>` | end an assignment |

**The person is proven, not named.** Every call carries `X-OAAP-Person-Proof`: the
value of `X-OAAP-User-Assertion` (`oaap.core.identity` §2.11) from the person's own
request, copied unchanged. Identity checks signature, expiry, that `aud` is the
calling instance and `ten` its tenant, and that the person exists, is active and is
a human of that tenant. There is no `on_behalf_of`. It is not the original header's
name because the gateway strips every identity header on `/authz/*`, and that stays
true. No assertion key on the node means no delegation (401); the key is made at the
install of an app that declares `may_grant`, also when a new version is the first to
declare it (measured: without it the header is empty and the door shut for everybody).

**The rule.** One live assignment of the person, in this app, must carry all of it:

1. every role of the collection belongs to the calling app, and its template is
   listed by that assignment's `may_grant`;
2. every context value handed on is held by that assignment, field by field;
3. a context-bound holder never hands on a collection without a context, and every
   context field of the collection must be one the holder holds; a holder without
   a context is unrestricted here, like any field absent from a grant;
4. a value a role fixes (`$value`, or written in the template) is within what the
   holder's roles of this app fix for that field;
5. `valid_to` is not beyond the holder's end; none given while the holder has an
   end means the holder's end, and the answer says so;
6. nobody hands on to themselves;
7. the target is of the tenant; a machine principal never receives a collection
   holding a `may_grant` template (§2.13).

A refusal is 403 and names the reason, an unknown target 404. A chain is as deep as
the declaration lists. A delegate only picks from collections the tenant built.

**Ending.** A delegate may end an assignment whose collection they could hand on in
that assignment's context, whoever granted it (RFC-0067 D4). Not one a provider's
group gave (`source: idp`): the next login would bring it back. An assignment that
is absent and one that is not theirs answer alike.

**Records.** `source: delegated`, `granted_by` and `granted_by_id` the person. An
assignment outlives its grantor (RFC-0045 A2): when the grantor could no longer hand it
on by the rule above, every listing of it says `orphaned: true`. That is computed, not
stored, and it refuses nothing; the assignment stays live until somebody ends it. Log
actions `authz.delegate-assign`,
`authz.delegate-revoke`, the person as actor, the instance in the detail.

**Who to?** The app names the target by user id, and finds that id by asking
`person` with one exact name. This door lists nobody: a directory of a tenant's people
is not something every delegate should read. Part of a name, another spelling, a
locked user, somebody of another tenant and a platform principal (`instance:`,
`remote:`) all answer the same 404. Only somebody who could hand something on in this
app may ask; anybody else gets 403, whichever name they asked for. A delegate can so
test whether a name exists in the tenant, and every question is in the tenant log,
with its outcome: `authz.delegate-lookup`, `ok`, `not_found` or `refused`.

**What it does and does not prove.** An app sees the assertion of everyone who
visits it and could replay one for up to five minutes: it could then do what *that
visitor* can do here, for its own app. That is far less than `on_behalf_of`, and it
is not nothing.

A rehearsal (RFC-0030) has no key of §2.4, so it never reaches this door.

### 2.13 Agents (0.5, RFC-0067 §4)

**An agent is a machine principal with its own assignments.** There is no context on
a key, because an app learns the principal and nothing about the key: a narrowing
field would need a new header, and an app that does not read it would silently
receive the owner's full rights. With an agent principal, an app that knows nothing
of this is already correct.

- The app receives the agent's own name and id; `effective` answers for it as for a
  person; the assertion is empty.
- A machine principal never holds a `may_grant` template, at **any** door: the
  host's, the admin door's, the delegation door's.
- Deleting a user ends their assignments (the record stays).

`oaap authz agent-add <name> --tenant <label> --instance <instance> --collection
<collection> [--context FIELD=ID]… [--days N] [--label TEXT] [--from DATE] [--to DATE]`
makes the principal, its assignment and a key limited to that instance, in that
order, and shows the key once. If the assignment is refused, the principal is removed
again and no secret was printed. Creating a principal or a key stays with
`tenant_admin` and `server_admin` (RFC-0027 D4); a delegate may assign to an existing
agent under §2.12.

### 2.14 Teams (0.6, RFC-0131 §12)

A team of the tenant (RFC-0131, made on the portal page „Organisation“) has the
realm group `/Teams/<slug>`. Mapping a collection to it was possible since 0.2
(§2.9) -- but nothing named the teams, so the path was typed by hand.

`GET /internal/authz/teams` (and `GET /authz/admin/teams` at the door of §2.10)
answers, for the caller's tenant as §2.6 decides it (a `tenant_admin` their own,
a `server_admin` names it):

```json
{"teams": [{"slug": "vertrieb", "title": "Vertrieb", "group": "Teams/vertrieb",
            "group_state": "made", "collections": ["Paket Lesen"]}]}
```

- `group` is in the form a mapping stores (no leading slash), so a team and the
  mapping that gives its right never disagree about the name.
- `group_state` is what the platform recorded when it made the group (`made`,
  `present`, `none`, `failed`).
- `collections` are the names of the tenant's collections that a mapping of the
  tenant gives to that group. A mapping or a collection of another tenant never
  counts, even in a state that should not exist.
- Read only. Identity reads the teams from the tenants file, which it never
  writes. **No members:** the realm keeps them (RFC-0131 D1). Who is in the group
  gets the collection at their next sign-in, as for every mapping (§2.9).

## 3. Configuration

None on the node. The instance receives `OAAP_AUTHZ_URL` and
`OAAP_AUTHZ_KEY` when its manifest has the section (as `OAAP_TWIN_URL` and
`OAAP_PLATFORM_KEY` for the twin); an instance of an app with `administer: true`
receives `OAAP_AUTHZ_ADMIN_KEY` as well.

## 4. Security requirements

1. A business grant never confers or implies a platform role, never opens a
   route, never crosses a tenant.
2. Assignments bind to the **user id**, never a username or e-mail.
3. `granted_by` and the actor's tenant come from the authenticated caller.
4. An app reads only its own objects' grants; the answer names no other app.
5. The reference client fails closed.
6. Every change of a role, collection or assignment is an entry in the tenant's
   log (`authz.role-create`, `authz.collection-create`, `authz.assign`,
   `authz.revoke`, `authz.register`).
7. A destructive change of a declaration is shown before it takes effect.
8. A rehearsal (RFC-0030) reads the production tenant's grants read-only
   (shares the app id) and cannot write any (reserved with the rehearsal's own
   handling; 0.1 refuses a write whose actor is an instance principal).
9. Validity is evaluated by the identity service on every `effective` call;
   no time value in the answer is trusted from the request.
10. (0.3) The admin key exists only for an instance whose manifest asks for it
    **and** whose install the operator confirmed; it opens only `/authz/admin/*`,
    and no other key opens that.
11. (0.3) The tenant of an admin call is the key's, never the request's; the
    person (`on_behalf_of`) is verified by identity as `tenant_admin` of that
    tenant or `server_admin`, on every call.
12. (0.3) Through this door nothing can name, give or read a platform role,
    touch a user, register a declaration, or cross a tenant.
13. (0.3) Nothing is deleted: `retire` keeps the record, and refuses while
    something live stands on it.
14. (0.4) Setup runs only when asked for: never at install or redeploy, never as a
    side effect.
15. (0.4) Setup makes roles, collections, mappings and realm groups and nothing
    else: no platform role, no person, no membership, no deletion, and nothing
    that is already present is changed.
16. (0.4) The realm step comes first; when it fails, nothing is written on the
    OAAP side.
17. (0.5) The delegation door accepts only a valid assertion for the calling
    instance; nothing the app states can name the acting person.
18. (0.5) A person never hands on a context, a value or a validity beyond their own,
    a collection of another app, or anything to themselves; a context-bound holder
    never hands on a context-free collection. (0.6.2) A value the template itself
    fixes is such a limit too; only roles of the calling app count, and a holder
    limited in a field never hands on a role without that limit.
19. (0.5) A machine principal never delegates and never holds `may_grant`, at any
    door.
20. (0.5) A delegate cannot create roles, collections, mappings, principals or keys,
    and nothing at this door can name a platform role.

## 5. Conformance tests (described)

1. Manifest: each rule of §2.1 has a rejecting example; a valid one passes; the
   section needs manifest ≥ 0.6.
2. Compare: additive/destructive/unchanged per §2.2; an install with a
   destructive change is refused without confirmation and names the roles.
3. Roles, collections, assignments: only `tenant_admin`/`server_admin` of the
   tenant; another tenant's ids are refused; `granted_by` ignores the request.
4. `effective`: resolved grants for this app only; expired and not-yet-valid
   assignments are absent; revoked absent; another tenant's user is 404.
5. Key: a key of instance A cannot ask for app B; a key without the scope
   cannot reach `/authz/*`.
6. The client fails closed on every listed failure.
7. Platform roles are unchanged by any grant.
8. (0.3) Admin door: a call without the key is 401; the key of §2.4 is 403; a
   normal `user` as `on_behalf_of` is 403 and writes nothing; a person of another
   tenant is 403; a `server_admin` still acts only in the key's tenant; no
   `on_behalf_of` is 400; a write names the person in the log.
9. (0.3) Install: an app with `administer: true` is refused without
   `--confirm-administer`, builds nothing, and says what the key can do; with it
   the key is minted once and a redeploy does not rotate it.
10. (0.3) Retire: refuses a collection with a live assignment or a mapping, and a
    role in an unretired collection; naming the blockers; a retired thing stays
    readable and cannot be used again.
11. (0.4) Setup plan: a template with `$value` is skipped, one with `$context` gets
    role and collection but no mapping, one without gets all; a second run
    reports everything *present* and writes nothing; a taken name is a conflict
    that skips only its template; an unknown `--only` key writes nothing; a
    `--name-for` name makes role and collection and resolves such a conflict, a
    present role is never renamed, a bad or unknown `--name-for` writes nothing.
12. (0.4) Setup apply: the realm groups exist afterwards (read back), the mappings
    resolve, a person in such a group at the next login gets the collection; a
    failing realm step leaves the OAAP side as it was.
13. (0.4) `suggested_group`: a malformed path is rejected by the manifest check; a
    changed suggestion compares as `unchanged`.

14. (0.5) Delegation door: no key 401; a key of another scope 403; no, expired,
    tampered, foreign-key, other-instance or other-tenant proof 401; `on_behalf_of`
    without proof 401; a blocked person 403; nothing written by any of these.
15. (0.5) The rule: every line of §2.12 has a refused example that writes nothing,
    including the context-free collection and a value the holder lacks; `grantable`
    agrees with the door; a chain ends where the declaration ends.
16. (0.5) Ending: in the own context also someone else's; outside it, an unlisted
    template, and a provider's assignment 403.
17. (0.5) Agents: a `may_grant` collection is refused at the delegation door **and**
    at the host's; a plain one is accepted; `effective` shows only its context; a
    person's API key yields an empty assertion (`oaap.core.identity` §2.11); a deleted
    user's assignments are ended.
18. (0.5.1) `person`: an exact name answers id, name, display name and kind, nothing
    else; each case of §2.12 answers the same 404; somebody who hands nothing on gets
    the same 403 for a known and an unknown name; each question is in the log.
19. (0.5.1) Reference client: an empty answer is not kept, a non-empty one still is.

## 6. Dependencies

`oaap.core.identity` (users, keys, tenant log), `oaap.apps.runtime` (manifest,
install), `oaap.core.tenant`.

## 7. Maturity

Draft. Stages 1 and 2 of RFC-0045 (declaration; roles, collections, assignments,
`effective`, client; first consumer `partnerverwaltung`), stage 3 (provider groups, 0.2),
the administration door and `retire` (0.3, RFC-0045 A7), setup from the
declaration (0.4), delegation and agents (0.5, RFC-0067). Nothing of §2.8.

## Deutsche Zusammenfassung (0.6.1: Erklärung je Mandant)

Was ein Paket an Fachrollen erklärt, gilt jetzt nur in dem Mandanten, der es
installiert hat. Vorher gab es je App-Kennung eine Erklärung für den ganzen
Knoten: Wer in einem Mandanten ein Paket mit derselben Kennung einspielte,
änderte damit die Rollen aller anderen. Außerdem zählt ein zweiter Eintrag für
dasselbe Objekt ohne Einschränkung nicht mehr als „unverändert“. Alte
Erklärungen gelten weiter, bis ein Mandant die App das nächste Mal einspielt.

## Deutsche Zusammenfassung (0.6: Teams)

Jedes Team des Mandanten (RFC-0131, Seite „Organisation“) hat im Realm die Gruppe
`/Teams/<kurzname>`. Ein Berechtigungspaket daran zu hängen ging schon seit 0.2,
nur kannte niemand die Teams. Jetzt nennt Identity sie: `GET
/internal/authz/teams` und an der Verwaltungs-Tür `teams`. Die Antwort enthält
je Team Kurzname, Titel, Gruppe (in der Form, wie eine Abbildung sie speichert),
den Zustand der Gruppe und die Pakete, die sie gibt. Nur lesen, nur der eigene
Mandant, keine Mitglieder. Die Mitglieder führt der Realm. Wer in der Gruppe ist,
bekommt das Paket bei seiner nächsten Anmeldung.

## Deutsche Zusammenfassung (0.5: Weitergabe und Agenten)

**Weitergabe.** `may_grant` wird jetzt durchgesetzt: Wer eine Vorlage mit `may_grant`
hält, gibt weiter, was dort steht, über die Tür `/authz/delegate/`. Die App schickt
die signierte Zusicherung der Person mit (`X-OAAP-Person-Proof`, unverändert aus der
Anfrage der Person), und Identity prüft sie. Einen frei benannten `on_behalf_of` gibt
es hier nicht. Die Regel: nur diese App, nur gelistete Vorlagen, nur eigene Kontexte
und Werte, nicht über das eigene Ende hinaus, nicht an sich selbst. Wer an einen
Kontext gebunden ist, gibt nichts Kontextfreies weiter. Beenden darf eine Person auch
Fremdes im eigenen Kontext, nur nicht, was eine Gruppe vergeben hat, weil der nächste
Login es zurückbrächte. Die Tür listet keine Personen: Das Ziel nennt die App per
Benutzer-ID und findet sie seit 0.5.1 über genau einen exakten Namen. Wer nichts
weitergibt, darf nicht fragen, und jede Frage steht im Protokoll. Offen gesagt: Eine
kompromittierte App könnte die Zusicherung eines
Besuchers fünf Minuten lang wiederverwenden.

**Agenten.** Ein Agent ist ein eigener Maschinen-Benutzer mit eigenen Zuordnungen.
Einen Schlüssel mit Kontext gibt es nicht, denn eine App, die dessen Kopfzeile nicht
liest, bekäme still die vollen Rechte der Person. Eine Maschine hält an keiner Tür ein
`may_grant`. `oaap authz agent-add` macht Benutzer, Zuordnung und einen auf die
Instanz begrenzten Schlüssel in einem Schritt. Wird ein Benutzer gelöscht, enden seine
Zuordnungen.

## Deutsche Zusammenfassung (0.4: Einrichten aus den Vorlagen)

Für jede Vorlage einer App musste ein Mandant bisher dreimal von Hand ran: Rolle,
Sammlung, Abbildung — und die Gruppe im Anmeldedienst legte niemand an. 0.4 fügt
**einen ausdrücklichen Schritt** hinzu: `oaap authz setup`. Er macht je Vorlage
die Rolle, die Sammlung, die Abbildung Gruppe → Sammlung **und die Gruppe im
Realm**. Der Gruppenpfad kommt aus einem **Vorschlag im Manifest**
(`suggested_group`, kein Teil dessen, was die Erklärung verspricht) oder wird vom
Mandanten genannt; der Mandant hat das letzte Wort und kann Vorlagen abwählen.
Vorlagen mit Werten werden übersprungen, Vorlagen mit Kontext bekommen Rolle und
Sammlung, aber keine Gruppe (eine Gruppe sagt „ist Trainer“, nicht „von welcher
Mannschaft“). Der Schritt ist **wiederholbar** (Vorhandenes wird nicht angefasst),
hat einen **Probelauf** und läuft **nie von selbst** — nicht bei der Installation.
Reihenfolge: erst die Gruppen im Realm; scheitert das, bleibt die OAAP-Seite
unverändert. Er legt keine Person an, vergibt keine Plattformrolle, löscht nichts.

## Deutsche Zusammenfassung (0.3: Verwaltung durch eine App)

Bisher öffnete die Verwaltungs-API nur dem Host-Schlüssel — keine App konnte
eine Oberfläche dafür bauen. 0.3 fügt **eine weitere Tür** hinzu, für eine App,
die der Betreiber zum Werkzeug des Mandanten-Admins gemacht hat. Im Manifest:
`authorization.administer: true` (ohne eigene Deklaration möglich). Der
**Schlüssel** hat den eigenen Bereich `oaap.authz.admin`, wird nur ausgestellt,
wenn der Betreiber bei der Installation **bestätigt** (`--confirm-administer`),
und gehört fest zum Mandanten der Instanz. Die **Tür** `/authz/admin/…` spiegelt
die interne API (Rollen, Sammlungen, Zuweisungen, Abbildungen, Deklarationen
lesen) und liefert drei Lesezugriffe für eine Oberfläche (Benutzer des Mandanten,
wirksame Rechte mit Herkunft, Protokoll). **Wer handelt:** jeder Aufruf nennt
`on_behalf_of` (die Benutzer-ID aus `X-OAAP-User-Id`) — **Identity prüft die
Person selbst**: `tenant_admin` des Schlüssel-Mandanten oder `server_admin`,
sonst 403, egal was die App-Seite meinte. Das Protokoll nennt die Person, nicht
die App. **Nie möglich:** anderer Mandant, Plattformrolle vergeben oder lesen,
Benutzer anlegen/ändern/löschen, Deklaration registrieren, Schlüssel ausstellen;
eine Probe-Instanz bekommt den Schlüssel nie. **Offen gesagt:** die App ist eine privilegierte Tür; wer
ihren Container hat, hat die Rechte eines Mandanten-Admins über **Rechte**
(nicht über Plattformrollen, nicht über andere Mandanten), und `on_behalf_of` ist
so stark wie das Wort der App — Identity prüft, ob die Person Admin **ist**,
nicht, ob sie gerade vor dem Bildschirm sitzt. Dazu **`retire`**: nichts wird
gelöscht, aber eine Rolle oder Sammlung lässt sich ausblenden — nur, wenn nichts
Lebendiges mehr darauf steht (erst die Sammlung, dann ihre Rollen).

## Deutsche Zusammenfassung (0.2: Gruppen des Anbieters)

Ein Mandant kann eine **Gruppe seines Realms** einer **Rollensammlung**
zuordnen (`oaap authz map-add`). Der Anbieter sagt, wer jemand ist; OAAP sagt,
was er darf. **Nach Pfad:** das Token trägt nur den Pfad der Gruppe
(`Verein/Hallenwart`), keine ID — eine umbenannte Gruppe gibt deshalb nichts
mehr (sicher: es wird nichts vergeben). **Bei jeder Anmeldung** gelesen, auch
beim ersten: Wer in der Gruppe ist, bekommt die Zuordnung, wer sie verlässt,
verliert sie beim nächsten Login (die Zeile bleibt als beendet stehen). Von
Hand gegebene Rechte fasst ein Login nie an; eine entfernte Abbildung beendet
sofort, was sie gegeben hat. **Nie** eine Plattformrolle. Nicht abbildbar sind
Sammlungen, die einen **Kontext** brauchen oder `may_grant` enthalten. Ein
Fehler beim Abgleich sperrt die Anmeldung nicht aus. Der Konnektor setzt dafür
einen Gruppen-Mapper am Client (ohne ihn kommen keine `groups` an).

## Deutsche Zusammenfassung (0.1)

Die Fähigkeit `oaap.core.authorization` beantwortet, was jemand **in** einer App
darf — getrennt von den Plattformrollen, die nur den Zutritt regeln. Sie läuft im
**Identity-Dienst** (Jörgs Entscheidung: dort sind Benutzer-ID, Mandant,
Schlüssel und Anmeldung). Eine App **erklärt** im Manifest (neu: Abschnitt
`authorization`, Manifest 0.6) Objekte mit Aktivitäten und Feldern sowie
Rollenvorlagen. Beim Install wird die Erklärung registriert und mit der alten
verglichen; Hinzufügen ist unkritisch, **Entfernen wird vor dem Install gezeigt**
und nennt die betroffenen Rollen. Der **Mandant vergibt**: Rolle (Vorlage +
Werte), Rollensammlung, Zuordnung an eine Benutzer-ID mit Kontext und Gültigkeit,
`granted_by` immer aus dem angemeldeten Aufrufer. **Wer die Daten hält, prüft:**
die App fragt mit ihrem eigenen Schlüssel (Bereich `oaap.authz`)
`GET /authz/effective?user=…` und bekommt nur die Rechte **für ihre eigenen
Objekte**, schon aufgelöst und höchstens 30 Sekunden gültig. Ein
Referenz-Client prüft mit `may(...)` und **verweigert im Zweifel**. Nicht in 0.1,
nur angenommen und gespeichert: Weitergabe (`may_grant`), Gruppen-Abbildung (als
Nächstes), semantische Typen, Prüfung des Kontextes am Zwilling. Erster
Abnehmer ist die `partnerverwaltung`.

## Deutsche Zusammenfassung (0.5.2: Zusage auch im Portal)

Jörg, 06.11.: Eine App, die Rechte verwaltet (`authorization.administer: true`,
z. B. „Rollen & Rechte“), ließ sich bisher nur auf der Maschine mit
`--confirm-administer` installieren — dabei gehört sie zur Grundeinrichtung eines
Mandanten. Jetzt geht die Zusage auch **im Store des Portals**:

- Die erste Installation ohne Zusage wird abgelehnt wie bisher; das Portal macht
  daraus eine **Frage**: es zeigt, was der Schlüssel kann und was nie, und
  bietet denselben Auftrag noch einmal mit einem Pflicht-Häkchen.
- Die Zusage zählt nur, wenn der Handelnde laut **seinem eigenen Datensatz**
  `server_admin` ist, und nur für **genau diese App**. Die Zusage eines
  Mandanten-Admins wird ignoriert; er sieht den Satz „Das bestätigt der
  Server-Admin“.
- Ein Update einer Instanz, deren Tür schon offen ist, fragt nicht noch einmal
  (wie bisher).

## Deutsche Zusammenfassung (0.5.3: Zusage im Aufbau)

Auch der Aufbau eines Mandanten kann die Zusage geben: Ein Haken im Formular
„Aufbau starten“ installiert die Rechte-App und ist zugleich die Zusage des
Server-Admins. Ein Profil kann nicht im Voraus zusagen, und der Antrag eines
Interessenten gibt sie nie.

## Deutsche Zusammenfassung (0.6.2: feste Werte beim Weitergeben)

Steht ein Wert fest in der Vorlage (etwa Bereich „News“), begrenzt er beim Weitergeben genauso wie ein Wert, den der
Mandant eingetragen hat. Rollen anderer Apps zählen dabei nicht mit.
