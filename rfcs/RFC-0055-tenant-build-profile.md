# RFC-0055: The Tenant Build Profile — Setting Up a Tenant From One Description

- **Status:** **Accepted (2026-10-03)** — Jörg decided the four open questions
  of idea I-33 one by one (§9). **Stages 1–4 built (2026-10-03, §10–§13); profile upload and
  app choice §14; choosing apps at the start §15 (2026-11-07); configuration values in a build §16 (2026-11-11); names an operator sets (`distinct`) and `--purge-accounts` §18 (2026-11-20).** **§19 participant accounts in a build and accounts in bulk: Accepted (2026-12-19, Jörg: „Wie empfohlen“ for T1–T8); stage 1 built (reference 0.1.524, CS 1210) and measured on `oaap-test`; stage 2 (portal, T3, T5, T7) built (reference 0.1.525, CS 1217) and measured on `oaap-test`; stage 3 (accounts in bulk, §19.6) built (reference 0.1.526, CS 1218) and measured on `oaap-test`. All stages of §19 built.**
- **Date:** 2026-10-03
- **Authors:** Jörg (the wish: build tenants from portal or app), Claude
  (survey of today's steps, write-up)
- **Depends on:** RFC-0022 (tenant as boundary), RFC-0041 (identity provider
  per tenant, connector contract), RFC-0042 (tenant as a place), RFC-0027
  (machine principals and API keys), RFC-0046 (management API and job
  pattern)
- **Extends:** `oaap.core.tenant` (a build is a sequence of the verbs the
  tenant capability already has), `oaap.core.management` (an operator-only
  route family beside the tenant-scoped one)
- **Related, not decided here:** I-28 (narrow realm-administrator account,
  decided in the rights session), RFC-0050 (package catalog), RFC-0049
  (updates for many tenants), idea I-33 stage 2 (the prospect's form)
- **Driver:** The first customer tenant (`sgl` on `oaapx02`) was built by
  hand in about twenty CLI steps (FAQ F1–F29). The operator wants to start
  the same build from the portal, and later from a request form. The four
  platform defects that blocked this (I-8, I-9, I-12, I-16) are fixed.

## Summary

A **profile** is a versioned JSON file on the node. It names *parameters*
(label, customer name, …) and an ordered list of *steps*. Every step type is
**exactly one existing verb** with a check that says "already in place".
A **build** is one run of a profile with concrete parameters. Its state is a
file; an interrupted build is **continued**, not repeated or thrown away.
One core serves the CLI (`oaap tenant build …`), a portal action and an
operator API; the three never differ.

Two things a build deliberately does **not** do: it never creates a person in
the customer's realm (connector contract: `users` is in `never`), and it never
removes a realm or a person when it rolls back. The first administrator is a
named **waiting step** that a human confirms.

## 1. What a profile contains

```json
{
  "profile": "oaap.tenant-profile/1",
  "id": "verein-standard",
  "title": "Club with own login",
  "params": {
    "label":  {"kind": "label", "required": true},
    "title":  {"kind": "text",  "required": true, "max": 80},
    "idp":    {"kind": "connector", "default": "auth"},
    "color_primary": {"kind": "color", "default": null}
  },
  "steps": [
    {"id": "tenant",   "type": "tenant.create",  "label": "{label}", "title": "{title}"},
    {"id": "address",  "type": "address.ensure"},
    {"id": "reachable","type": "address.wait",   "timeout": 120},
    {"id": "realm",    "type": "idp.provision",  "connector": "{idp}",
                        "idp_label": "Mit dem Vereinskonto anmelden"},
    {"id": "policy",   "type": "tenant.policy",  "first_login": "role",
                        "default_role": "user", "self_registration": "off"},
    {"id": "face",     "type": "tenant.face",    "color_primary": "{color_primary}"},
    {"id": "web-test", "type": "app.install",    "source": "…", "channel": "test",
                        "name": "webseite"},
    {"id": "admin",    "type": "manual",
                        "text": "Create the first administrator in the realm …",
                        "done_when": "user.exists"},
    {"id": "backup",   "type": "backup.check"}
  ]
}
```

- **Closed vocabulary.** The step types are a fixed list (§2). A profile
  cannot name a shell command, a path to execute or a verb outside the list.
  A profile with an unknown step type is refused whole, before anything runs.
- **Templates are values, not code.** `{name}` is replaced by the parameter
  of that name, after the parameter was validated by its kind (`label` uses
  the tenant label rules, `color` is `#rrggbb`, and so on). Nothing is
  interpreted as a command; a step is called with an argument **list**.
- **Where profiles live:** `/var/lib/oaap/profiles/*.json`, owned by root,
  not writable through the portal or the API (stage 1). A profile arriving
  as a catalog package (RFC-0050) is possible later with the same format;
  the `profile` field is the format version.
- Each profile has a **digest** (SHA-256 of the file); a build records it.

## 2. The step types

Each type has a **do** (the verb that already exists), a **check** (reads
the node and says whether the step's result is already there), and a
**undo** (only where one exists and is safe, §5).

| Type | Do | Check ("already in place") | Undo |
| --- | --- | --- | --- |
| `tenant.create` | `tenant create` (I-8: includes the gateway sites) | a tenant with this label exists **and was made by this build** (created after the build started, or listed in its `made`); a tenant of that label that is not its own is **refused**, never adopted. The *start* already refuses a taken label | `tenant remove` (empty only) |
| `address.ensure` | the generated sites contain the tenant name | the same read | none |
| `address.wait` | probe `https://<label>.<node>/` until 200/302/303 | the same probe | none |
| `idp.provision` | `idp provision <connector> --tenant <label>` | provider object set on the tenant and the realm answers | `tenant idp --clear-idp` — **the realm stays** (§5) |
| `tenant.policy` | `tenant policy` | the same read equals the wish | none: it goes with the tenant |
| `tenant.face` | `tenant face` | stored values equal the wish | none: it goes with the tenant |
| `app.install` | `app install <source> --tenant <label> --channel … --name …` | an instance of that name exists in the tenant with the package's version | `app remove` (without `--purge`) |
| `authz.setup` | `oaap authz setup --app <app>` (`oaap.core.authorization` 0.4 §2.11): role, collection, mapping and realm group per template; params `app`, optional `only`, `skip`, `groups` (key → path), `names` (key → name) | the plan for that app has nothing left to do | none (nothing deletes) |
| `app.config` (§16) | `app config set <instance> <key> <value>` (the same function) | the instance's value of that key equals the wish | none: it goes with the instance |
| `destination.ensure` (RFC-0104 D1) | create an http destination of the tenant (the function behind `destination add`, without a secret) and bind it to an instance (`destination bind`); params `name`, `instance`, `target`, `auth` (`none`, `basic`, `bearer`, `header`), optional `user`, `header`, `need` | the destination exists as wished and is bound to the instance under `need`; one of that name that differs, or a need bound elsewhere, is a conflict | unbind; remove the destination only if this build made it |
| `manual` | none — a human does it | `done_when` (a read; see below) | none |
| `backup.check` | none | the tenant is in the node archive | none |

`manual.done_when` is one of a short list of **reads**, never an action:
`user.exists` (some account of this tenant exists), `role.tenant_admin`
(an account of this tenant holds `tenant_admin`), `confirmed` (a human said
so with `oaap tenant build confirm`). The build **waits** (state `waiting`)
until the read is true or a human confirms. The first administrator is the
known `manual` step (see the open point in §7). Since RFC-0104 also `destination.secret` with `destination` and
`instance`: the destination has its secret (never the value).

## 3. The build and its state

A build has an id (`b-<time>-<label>`). Its state is one file,
`data/tenant-builds/<id>.json`, mode 0600:

```
{ "id": …, "profile": "verein-standard", "digest": "…",
  "params": { … no secrets … }, "by": "<actor>", "created": "<utc>",
  "state": "running|waiting|failed|done|rolled-back",
  "steps": [ {"id": "tenant", "state": "pending|running|done|failed|waiting|skipped",
              "note": "one sentence", "started": …, "finished": …,
              "made": ["tenant:<id>"]} ] }
```

- **Steps run in order, one at a time.** A step is `done` only when its
  **check** says so after the **do**: success of the verb is not the
  evidence, the read is (a verb that returned 0 and left nothing is a
  `failed` step).
- **`made`** lists what *this build* created in that step. Rollback (§5)
  touches only what is listed there.
- **Parameters and profile are pinned.** A continue with different
  parameters, or after the profile file changed (digest differs), is
  refused with the difference named; the operator starts a new build.
- **One build per label at a time** (a lock file); a second one for the same
  label is refused while the first is not `done`/`rolled-back`.
- A step that fails leaves state `failed` with its message; the operator
  fixes the cause and **continues** — the finished steps are re-checked
  (cheap), not repeated. A finished step whose result is **no longer on the
  node** stops the build there (somebody may have removed it on purpose; a
  second create is not what was asked).
- **A build killed inside a step** (SIGKILL, power) is continued like any
  other: the step is still `running`, its check finds the result already
  there, and the driver then **claims** what is provably the build's own into
  `made` (the verb did its work and the `made` line was not yet written —
  found by killing a build on a real node). A lock file with the process id
  keeps two drivers apart; a lock of a dead process is taken over at once.
- **A secret never enters the state file**: parameters of kind `secret` do
  not exist in this version. Generated secrets stay where their verb puts
  them (`0600`, as today).

## 4. One core, three doors

The core is a module in `appctl` (`tenant_build_*`). The doors only decide
who may ask and hand the request over:

- **CLI**: `oaap tenant build start <profile> --param k=v … [--dry-run]`,
  `build show [<id>] [--json]`, `build continue <id>`, `build confirm <id>
  <step>`, `build rollback <id> [--yes]`, `build profiles`. `--dry-run`
  prints the steps and what each check reads, changes nothing.
- **Portal action** `tenant-build` (spool, like `tenant-face`): `server_admin`
  only, re-checked on the host (the spool is data, not trust).
- **Operator API** (`oaap.core.management`, route family
  `/api/v1/operator/tenant-builds`): `POST` start, `GET` list/show, `POST
  …/continue`, `…/confirm`, `…/rollback`. Gate: role `server_admin`, bearer
  key or session with `X-OAAP-API: 1` (as the tenant routes). The answer is a
  job id and the state document of §3; the job runs on the host in the
  background, the state file is the truth.

A test must reach **all three doors** with the same refusals (a bait for
each rule: wrong role, bad label, unknown step type, changed digest, second
build for the same label). A rule tested at one door is not tested.

## 5. Failure, continue, rollback (Jörg's decision c)

- **Continue is the default.** A failed or interrupted build is resumed.
- **`rollback` is explicit** (`--yes` after the consequences are printed) and
  undoes only entries in `made`, **in reverse order**, each through the
  safe verb:
  - an instance → `app remove` **without** `--purge` (its data is retained
    as today and named);
  - a tenant → `tenant remove`, which refuses a tenant that holds anything
    (users, data, provider, …) and says what holds it; then rollback stops
    there and says so;
  - the provider object is cleared from the tenant; **the realm and every
    person in it stay** (RFC-0041: deleting a tenant must never delete a
    club's identities). Rollback says it left the realm.
- An undo of something **already gone** counts as done.
- An instance's data is **kept** unless the operator says, in words, that
  it may go too: `--purge-instances` (on `rollback` and on a `continue` of an
  unfinished rollback). Without it the data a removed instance left behind
  keeps the tenant from being removed, and rollback stops there and says why
  (measured, §10).
- The same for the tenant's **local accounts** (2026-11-20, §18): they are
  kept unless the operator says they may go: `--purge-accounts` (the
  tick on the build page, `purge_accounts: true` in the API). Without it a
  rollback of a build that made the tenant is refused **before it starts**
  when the tenant has accounts, and names them.
- A rollback that cannot finish leaves state `failed` with the remaining
  `made` entries, so it can be continued.
- Nothing is ever removed that this build did not create, even if the label
  matches: a tenant that existed before the build is never in `made`.

## 6. Protocol and visibility

- Every build step writes an audit entry (`tenant.build.step`,
  `tenant.build.rollback`, …) in the **node's default tenant log** and, once
  the tenant exists, in the **new tenant's own log**.
- The portal shows the build as a list of steps with their states (stage 2,
  the wizard); until then `build show`.
- No new personal data is collected. The operator's parameters are the
  label and the customer's name, as `tenant create` already takes.

## 7. What is left open on purpose

- **The first administrator.** Today a human creates the account in the
  realm (the connector contract has `users` under `never`), then the
  operator grants `tenant_admin` in the portal. This RFC keeps that as a
  `manual` step. The rights session decides whether OAAP may create a
  **narrow realm-administrator role** at provisioning (I-28 part 2); if so,
  it becomes a field of `idp.provision`, not a new step type.
- **A tenant with content** (archive and grace period, I-27 part 2): not a
  rollback target here.
- **The wizard** (portal pages) and **the prospect's form** (an add-on app
  that creates a request an operator approves): later stages on this core.
- **Profiles as catalog packages** and **profile changes by tenants**: no.

## 8. Staging

1. **This RFC and the core**: profile loader and validator, state file,
   lock, the steps `tenant.create`, `address.ensure`, `address.wait`,
   `idp.provision`, `tenant.policy`, `tenant.face`, `app.install`, `manual`,
   `backup.check`; CLI; tests including baits and interruption in the middle.
   **Measured** on a fresh tenant `vtest` on `oaap-test`.
2. **Operator API and portal action** on the same core; measured at the
   running portal.
3. **The wizard** (pages) over the API.
4. **The prospect's form** as an add-on app (approval stays a human's).

## 9. Decided (Jörg, 2026-10-03)

| | Question | Decision |
| --- | --- | --- |
| (a) | Where does the wizard run | **In the portal**, on **one core shared by CLI and portal** (a portal action, `server_admin` only); the prospect's form later calls the same door with an operator key |
| (b) | Where does a profile live | **A file on the node**, versioned format, cut so it can later be a catalog package |
| (c) | Abort or error | **Continue is the default**; rollback only on request, only what this build made, never the realm, never a tenant that holds anything |
| (d) | Machine-readable / API now (I-3) | **Yes: an internal operator API now**, `--json` on the CLI, on the same core |

## 10. Stage 1: built and measured (2026-10-03)

Reference: `services/tenant_build.py` (pure) and the glue in `appctl.py`
(`oaap tenant build profiles | start | show | continue | confirm | rollback`,
`--dry-run`, `--json`, `--param k=v`, `--step`, `--purge-instances`).

**Measured on `oaap-test`** (profile with tenant, address, policy, face, an
app from the website starter, a manual step, backup check; tenant `vtest`
and probes): start up to the waiting step; continue (waits); confirm (done);
rollback without `--yes` (says what it would do); rollback with `--yes`
(app removed **without** purge, tenant refused because the removed
instance's data holds it — the rule works, and it is why
`--purge-instances` exists); rollback with `--purge-instances` (everything
gone, node clean); **a build killed with SIGKILL in the middle** left
`running`, was continued without doing anything twice. Two defects were found
only by measuring and are fixed: a killed build locked itself for an hour (the
lock now holds the process id), and an undo of something already gone failed
(now done).

**Not measured:** `idp.provision`, `address.ensure` and `address.wait` against
a real address (oaap-test has no external name, so both report "nothing to
publish/probe"); the realm; the Operator API and the portal action (stage 2,
where the rule "a test must reach all three doors" starts to apply — today
there is one door).

## 11. Stage 2: operator API and portal action (2026-10-03)

**Portal action:** the worker action `tenant-build` (`start`, `continue`,
`confirm`, `rollback`). Who may ask comes from the **actor's own record** in
the user store, never from the request; a request that claims a role, names
nobody, or names a person who is not a server_admin is refused by the host.
**Operator API** (`oaap.core.management`, beside the tenant routes):
`GET /api/v1/operator/tenant-profiles`, `GET …/tenant-builds`, `GET
…/tenant-builds/<id>`, `POST …/tenant-builds {profile, params}`, `POST
…/tenant-builds/<id>/continue|confirm|rollback`. Gate: `server_admin` only,
and only at the node's own address (at a tenant's place the routes answer
404); a session needs `X-OAAP-API: 1`, a key does not. Answers to GET come
from a **view file the host writes** after every step
(`apps/build-view.json`), so no call waits behind a build; a POST answers
`202` with a job whose status is the usual `/api/v1/tenant/jobs/<id>` (it
names the build). `purge_instances` is true only for the literal JSON
`true`: a string is not consent to delete data.

**One defect found while testing the doors, and fixed in the cohort routes
too:** a request the worker refuses before its branch (nobody signed in
behind it) wrote only the classic results file, so its job was neither
queued, running nor done and the caller polling it was told "no such job"
for ever. `job_result_fill` now gives every management job an answer.

**Measured:** `test_tenant_build_doors.py` — the same baits (bad label,
unknown step type, bad colour, changed digest, second build for a label)
at the CLI, the worker action and the API, a forged role, an actor who does
not exist, a plain member, and a whole build through the API with the view
following it. On `oaap-test` the worker action ran against the **real
spool and user store** (the path unit stopped for the minutes it took, then
started again): start, a second start refused, confirm, two rollbacks with
purge, a request naming nobody refused, the view file 0644 and following each
step.

**Measured on the running portal** (`oaap-test` updated to 0.1.183 with
`oaap update`, 8/8 core services, 16/16 apps): the portal container carries
the new routes; at the gateway an anonymous call is a `303` to the login (as
for every other route); inside the portal container an anonymous call is a
`403` from the gate, not a `404`, so the routes are registered and refuse.

**Not measured:** an **authenticated** call through the running portal. It
needs a signed-in human `server_admin`, and entering a password is not
something the measuring session may do; Jörg tries it (§11.1). The realm and a
real address are not measured either (as in stage 1).

### 11.1 Finding: the operator API is for humans, not for keys

RFC-0027 **refuses `server_admin` for a machine principal** (`oaap machine
add` says so). The operator routes need `server_admin`, so **a key can never
call them**; only a signed-in person (session with `X-OAAP-API: 1`) can. That
is consistent with "approval stays a human's" and it corrects decision (a):
the prospect's form (stage 4) **cannot** drive the build with an operator key.
It must instead write a **request** that a person approves in the portal
(which then starts the build with the person's own authority). Stage 4 is
designed with that in mind; no change to stages 1-3.

## 12. Stage 3: the wizard (2026-10-03)

Three portal pages for the operator, specified in `oaap.core.portal` 0.3.24
§2.9: **Aufbau** (list of builds and profiles), **Aufbau starten** (a form
made from the profile's parameters, the steps in plain words, the public-label
notice) and an **object page per build** (decisions that wait above
everything, the consequential `Zurückbauen` last, with the tenant label typed
and the data of the instances only on an unticked box). The pages read the
view the host writes and **write nothing themselves**; every button queues the
request the operator API queues, and the host re-checks it. A page is
therefore not a second, weaker door: it is the same door with a form in front.

What a page needs that the engine did not yet keep: a **manual step's text
and its `done_when` are now stored in the state** (pinned with the build), so a
waiting step is a complete question on the page without reading a profile file
that may have changed since — and `Bestätigt` is offered only where
`done_when` is `confirmed`.

**Measured:** `test_tenant_build_page.py` — the pure rules, who and where
(403 for a tenant administrator and a member, 404 at a tenant's place, the
menu entry exactly there), the form from the parameters, every refusal that
must never reach the spool (a missing required field, a foreign origin, a
`Zurückbauen` without the typed label, a confirmation of a step that does not
wait or that a reading decides), the request each button queues, the job
banner (waiting, running, done, refused in the host's words). **Not
measured:** the pages in a browser against the running portal (they need a
signed-in `server_admin`; Jörg looks), and the container image was not rebuilt
for this stage when this was written.

A defect this stage would have shipped: the portal image copies its Python
files **by name** (`Dockerfile`, CURRENT_STATE 132) — a new module left out of
that list is a container in a restart loop. `build_view.py` is in the list.

## 13. Stage 4: the prospect's form (2026-10-03)

Decided by the product owner on 2026-10-03, three questions:

| | Decision |
|---|---|
| Who may fill it in | **Only with an invitation link** the operator issues (one use, an expiry, one profile). Not public to the world: no spam, no strangers' data, almost no surface. |
| Where a request waits | **In the portal**, under `Aufbau` — a file on the node, a list next to the builds. Not an add-on app: an app could not start the build, and the approval would run in the portal anyway. |
| What the prospect may state | **The profile's parameters and one e-mail address.** Nothing else. |

The finding of §11.1 fixes the shape: **the form cannot drive a build**, so it
writes a **request**, and a signed-in `server_admin` approves it; the build
then runs with that person's authority, exactly like `Aufbau starten`.

**Parts.** `services/tenant_request.py` (pure: invitations and requests as
files in `data/tenant-requests/`, mode 0600, one file each), the worker
actions `tenant-request` (invite, revoke, approve, reject — needs
`server_admin`, derived from the actor's own record) and
`tenant-request-submit` (the prospect: **names nobody**, carries the link as its
only proof, checked on the host against the stored hash; it is therefore listed
in `SPOOL_ACTIONS_WITHOUT_ACTOR`, next to the other requests that bring their own
proof), the view
`request-view.json`, the public route `/anfrage` through the gateway (the
base Caddyfile **and** the generated external sites — the `/platform/*`
mistake of CURRENT_STATE 132 is the reason both are named), and the operator's
pages. Specified in `oaap.core.portal` 0.3.25 §2.10.

**Rules the tests hold.**

1. The link is **never stored**, only its SHA-256; a scan of the whole data
   directory after an invitation finds it nowhere (spool included).
2. The submission is **re-judged on the host**: the profile comes from the
   invitation, the parameters through the same engine as a build
   (`param_values`: unknown parameter, bad label, taken label, label held by an
   open build or another waiting request), the address by its own rule. A
   refusal leaves the link **unspent**.
3. Approval is **`server_admin` only**, derived from the actor's record; a
   tenant administrator, a member, nobody, and a user who does not exist get
   nothing built and the request stays pending. A second approval and a
   rejection of an approved request are refused.
4. The address is **not a build parameter** and is not in the build's state.
5. Rejection removes the address at once; decided requests expire after 30
   days.

**Measured:** `test_tenant_request.py` (the core and the real worker — the
real tenant store, spool and user store in a throwaway directory; baits at the
door; one request goes through to a **real tenant created by the approval**)
and `test_tenant_request_page.py` (the public page: identical answers for dead,
short and invented links, `404` at a tenant's place, the form from the link's
profile, every bait of the submission, the brake at ten per minute; the
operator's pages: `403`/`404`, the link shown once and nowhere else, each
button's request and every one that must not be sent). Two mutations were run
against the tests and both were caught: the portal accepting any well-formed
link, and the host accepting a used or revoked one. One defect the tests
found: a validity of `0` days silently became the default of 14.

**Not measured:** the pages in a browser against a running portal; the route
through the **real gateway** on a node (the Caddyfile and the generated sites
carry it and `test_user_identity.py` counts it — nine public routes now — but
no request has gone through a running Caddy); the container image was not
rebuilt for this stage when this was written. **Limits, stated:** the prospect
gets no automatic reply by e-mail (OAAP sends none), and a refusal that only
the host can judge (a label taken meanwhile) is audited and shown to the
operator, not to the prospect; the brake of ten submissions per minute is per
portal process (four), not per portal. **Changed while building:** the link
first sat in the URL path (`/anfrage/<link>`); the gateway's access log strips
the query of every request but keeps a path, so the link is now the query value
`/anfrage?t=<link>` and stays out of that log.

## 14. Profiles that steer apps, and come in through the portal (2026-10-03)

Requested by the product owner: a profile should control which apps a tenant
gets, and the portal should offer upload, download and a template.

**The profile language grows by three things, and by nothing that runs code.**

1. A parameter of kind **`bool`** (`true`/`false`, `yes`/`no`, `1`/`0`, `on`/`off`;
   anything else is a refusal, not a quiet "no"). Absent means the profile's
   default, or false.
2. A step key **`when`** naming a `bool` parameter. A step whose parameter is
   not `true` is **skipped**: decided before the step is even rendered, so a
   value only that step needs cannot fail the build, and a skipped step is
   neither run, nor checked, nor rolled back. The plan leaves it out.
3. `app.install` takes **`app`** — an id in a configured store source —
   **or** `source`, exactly one. `app` is resolved on the host the way the
   store's one-click install resolves it (`_store_lookup`, highest trust class
   first) and installed with the source recorded. **A source that needs a human's
   confirmation (`unverified`) is never served from a profile:** nobody is
   there to confirm, and the confirmation is the one thing that source asks
   for. The step fails with that reason.
4. **(2026-11-06)** `app.install` may carry **`confirm_administer`** for an app
   that administers its tenant's grants (`oaap.core.authorization` §2.10). Its
   value is `"{p}"` naming **the same `bool` parameter as the step's `when`**;
   anything else -- a literal `"true"`, another parameter, no `when` -- refuses
   the whole profile. So **one tick both installs the app and is the operator's
   confirmation**, given at the start of each build; a profile can never
   confirm in advance. The host counts it only for the `server_admin` (or root)
   driving the build, judged from the actor's own record. A prospect's request
   (stage 4) never carries it: the public form does not show the box and the
   host sets it to `false` whatever arrives; the operator installs such an app
   later from the store, where it asks. Without the tick the step is skipped,
   like any `when`.
5. **(2026-11-06)** A step **`idp.admin_group`** (no arguments) prepares, in the
   tenant's realm, the group the club's own administrator belongs in (RFC-0056,
   `oaap idp admin-group`): a group, never a person. Its check reads the realm
   (the group with all its roles); it undoes nothing, like `idp.provision` --
   the realm and what is in it stay.

**Upload.** Decided: an uploaded profile may name **only catalogue apps** (the
product owner accepted my restriction). A path typed into a web page is not an
entry a `server_admin` chose to trust; a catalogue entry is. So the host
refuses an uploaded profile that has `source`, `path` or `ref` on an
`app.install`, or an `app` that no configured source lists, or any `app` at all
when no source can be read (an unchecked upload is not stored). A profile put on
the node by hand keeps all its freedom — that is the operator at a shell. The
file travels as text in a request, is judged whole by the host
(`tenant_profile_job`) and written atomically; the same id replaces; delete is
refused under an unfinished build. Download reads the view, which now carries the
whole document. Specified in `oaap.core.portal` 0.3.26 §2.11.

**Measured:** `test_tenant_profile.py` — the new language, the catalogue
install with a faked catalogue and installer (the arguments the installer
receives; unverified source refused; unknown app refused), the worker door
(four kinds of non-operator; eleven malformed or forbidden files, none of which
writes anything; replacement; deletion under an open build), and two **real
builds**, one with the tick and one without. `test_tenant_profile_page.py` — the
template, both downloads, `403`/`404` at every new door, every upload the page
must not queue, the tick box on both forms. Five mutations against the tests
(upload rules removed, unverified allowed, `when` ignored, template open to
anyone, upload unchecked) were all caught. **Not measured:** an upload and a
build with a real catalogue app on a node, the pages in a browser, and the
container image was not rebuilt for this stage when this was written.

## 15. Choosing apps at the start (2026-11-07)

Requested by the product owner: one profile for many customers, where the
operator ticks **which apps** a tenant gets when starting the build, instead of
one `bool` and one step per app written into the file in advance.

**The language grows by one parameter kind and one placeholder, and by nothing
that runs code.**

1. A parameter of kind **`apps`**: the chosen app ids, written as a list or a
   comma-separated text; order is kept, repeats are dropped, empty is no app
   (an explicit empty choice is **not** the default). Optional keys:
   `choices` (a non-empty list of ids; then only these may be chosen), `max`
   (1 to 30, default 12), `default` (a list inside `choices`, if given),
   `required` (at least one app).
2. An `app.install` whose `app` is **exactly** `"{p}"` with `p` of kind `apps`
   is a step **over the choice**. Before anything runs it becomes **one step per
   chosen app**, in the order chosen, with the id `<step>-<app>`, `app` set to
   the id, and **`{app}`** replaced by that id in its other texts. Its `name`
   must contain `{app}` (every app gets its own instance; the tenant label is
   put in front by the install verb as always). Test and production are two
   such steps over the same choice (`channel: test` with `name: "{app}-test"`,
   optionally behind a `when`, and `channel: production` with `name: "{app}"`).
3. Refused whole, before anything runs: a parameter named `app`; `{p}` of kind
   `apps` anywhere but as the whole `app` of an `app.install`; `{app}` outside
   a step over a choice; a step over a choice without `{app}` in its `name`;
   `confirm_administer` on a step over a choice (an app that administers its
   tenant's grants keeps its own step and its own tick, §14 item 4); bad
   `choices`, `max` or `default`; and at the start, an expanded id that
   collides with another step's id.
4. **The spreading is pure and repeatable.** A build keeps its values, so
   continue and rollback spread the profile the same way and find the same
   steps; each instance is its own step with its own `made` line, so a failure
   at the second app stops there, continue does only what is missing, and a
   rollback removes the instances one by one, in reverse. The profile file
   itself never changes.
5. **The host checks the choice before the first step.** Every chosen id must
   be listed in a configured store source (`_catalogue_app_ids`, the same
   reading as the upload check); an unknown id, or no readable source at all,
   refuses the start, and no tenant is made. What can still stop a step later
   is what stops any `app.install`: an unverified source (§14 item 3), or an app
   that administers its tenant's grants (it needs the tick of its own step).
6. **The prospect's form (stage 4)** offers a choice only from `choices`. A
   parameter of kind `apps` without `choices` is not on the public form, and
   the host drops whatever arrives for it, so the profile's default applies: the
   whole catalogue is the operator's choice, not a stranger's.
7. **The portal's start form** shows one tick box per app: with `choices`
   exactly those (an id no catalogue lists is marked); without, the store's
   catalogue of this node minus archived apps and apps for a node profile this
   node lacks. The step list says "one instance per chosen app (test /
   production)". `oaap.core.portal` 0.3.34 §2.11. The CLI needs nothing new:
   `--param apps=n8n,forgejo`.

An example profile `kunde-standard` (customer with own realm, store apps as
test and production, optional rights app) lives beside `handballverein` in
`oaap-docs/szenarien/profile/`.

**Measured:** `test_tenant_build_apps.py` (the kind and every refusal with a
bait, values, the spreading, a real run with a fault at the second app,
continue, rollback; the host door with the real `appctl`: unknown app and
unreadable catalogue refused before any tenant exists, a known app runs, a
`tenant_admin` cannot start; the prospect cannot choose without `choices` and
not outside them; the form helpers). Five deliberate faults against it were all
caught. `test_tenant_build_page.py` renders the start form with the boxes and
checks what a POST queues.

## 16. Configuration values in a build (2026-11-11, I-42, reference 0.1.250)

Found building `svl` on `oaapx02` (2026-11-09): a build installed an app with
its manifest's defaults only, and somebody then had to open the instance's
configuration (operating mode `club`, a contact address, an operator name).

- New step type **`app.config`**: `name` (the instance, as in its
  `app.install`), `key`, `value` -- one key per step, `value` fixed or a
  parameter. It runs the function `oaap app config set` runs, so the value
  lands exactly as it would at the machine (the container is recreated, as
  there). Check: the instance's value equals the wish; a key the app does
  not declare is a **conflict**, not a guess; no instance yet is a failure
  that points at the `app.install`.
- **The value never appears** in a step's note, the tenant's audit trail
  or the deploy log -- it may be a secret. The note names the key.
- `"{p}"` alone with no value drops `value`, and the step then has nothing
  to do (an optional field left empty).
- Not part of this: a value the node **generates** (a VAPID key pair for
  push, I-42 (2)/(3)). Whether the node or the app makes it is open and is
  settled with the app's author first.

## 17. Versions and generated values (2026-11-11, RFC-0079, reference 0.1.251)

Specified in RFC-0079; in short, for the profile language:

- An optional top-level **`version`** (`x.y.z[-pre]`). The format string
  stays `oaap.tenant-profile/1`; an older node ignores the field.
- The node keeps every file it took under its digest
  (`profiles/.history/<id>/`). An upload under a held id is judged by
  version: higher replaces, the same bytes change nothing, the same
  version with other bytes, a lower version and an unversioned file over
  a versioned one are refused. Delete removes the history too, never while
  a build of the profile is open.
- A build records `version` beside `digest`, and **continue loads the
  profile by digest from the history** -- the refusal "the profile file
  changed" remains only for a build whose file was never kept.
- `app.config` takes exactly one of `value` and **`generate: true`**
  (literal true; the kind comes from the app's manifest only,
  `oaap.apps.runtime` 2.8). It produces a value only into an empty key and
  never replaces one.

## 18. Names an operator sets, and accounts that go with the tenant (2026-11-20, reference 0.1.318)

Found with `kit1` on oaapx01 (RFC-0104, 2026-11-19).

- **`distinct` on a parameter.** A parameter of kind `word` or `text` may
  name a group: `"distinct": "<group>"`. All parameters of one group must
  have different values; two that came out the same are a problem before
  the start, naming both. Made for instance names an operator may change
  in the form: the profile `ki-arbeitsplatz` 2.2.0 has `name_help`,
  `name_tools`, `name_models`, `name_chat`, `name_cases` (kind `word`,
  default the old names, group `instanz`), and every step and setup item
  derives from them (`{name_help}`, `{label}-{name_help}`), so a changed
  name reaches every reference without a second place to edit.
- **`--purge-accounts`.** The first administrator a build waits for is a
  local account of the tenant, and an account holds the tenant: the
  rollback of kit1 stopped at the tenant, and the account could not be
  deleted because it was the last `tenant_admin`. With the operator's
  word the tenant step now deletes every local account of the tenant
  first (identity `_delete_tenant_accounts`): only a `server_admin` may,
  never an account holding `server_admin`, never one with a working API
  key -- all or nothing, one refusal deletes nobody -- and never the
  default tenant (an empty reference would mean it). The last-tenant_admin
  rule does not apply: the tenant goes, nobody is left to manage. Realm
  persons are not local accounts and stay. Each deleted account writes
  `user.delete` with "Rückbau des Mandanten" into the tenant log. The
  preview (`rollback` without `--yes`) names the accounts.

## 19. Participant accounts in a build, and accounts handled in bulk (Accepted 2026-12-19, CS 1209)

**Status of this section: Accepted (2026-12-19).** Jörg took T1–T8 as
recommended ("Wie empfohlen", §19.8). **Stage 1 built** (reference 0.1.524,
CS 1210, §19.9) and measured on `oaap-test` (§19.10); **stage 2** (reference
0.1.525, CS 1217, §19.11/§19.12) and **stage 3** (reference 0.1.526, CS 1218,
§19.13/§19.14) too.

### 19.1 Why

Jörg (2026-12-19) runs trainings and wants **one tenant per training**:
built from a profile before the course, torn down after it. Building and
tearing down exist (§1–§18). What is missing is the reason a training
tenant exists at all: **the participants' accounts.** Today a profile never
creates a person (§1, "the first administrator is a waiting step"), so an
operator creates trainee01 … trainee12 one by one in the portal and writes
the initial passwords down by hand.

Jörg also wants to **delete OAAP users** easily and thought that was not
possible. Measured in the code (2026-12-19): deleting **one** user exists
since identity 0.6.0 (RFC-0046) — portal, *Benutzer* → a user → *Benutzer
löschen*, and `oaap user delete <name>`. It is refused, each time with its
reason, for the own account, a `server_admin`, the **last `tenant_admin`**
of a tenant and a user with a **working API key** — the likely cause of the
impression. Locking one user exists as the *active* tick on the user page.
What does **not** exist is acting on **many** users at once (lock, unlock,
delete), outside a rollback that removes the whole tenant (§18).

The cohort (RFC-0046/0058) already has every piece the accounts need:
`identity_user_create` with `must_change_password`, `generate_password`, the
one-time handout (`cohort.Handout`, written before the first account
exists, flushed row by row) and its download as a ZIP that may be AES-256
encrypted (`management_api.handout_zip`, `claim_handout`). It cannot serve a
training tenant as it is: it requires at least one app per seat and makes an
instance **per seat**. This section reuses the pieces, not the cohort.

### 19.2 A new step type `accounts.batch`

```json
{"id": "teilnehmer", "type": "accounts.batch",
 "prefix": "{prefix}", "from": "{from}", "to": "{to}",
 "roles": "user", "groups": "",
 "display_name": "Teilnehmer {nn}",
 "deactivate_after": "{deactivate_after}", "delete_after": "{delete_after}"}
```

- **Names.** `prefix` + the number, zero-padded to the width of `to`
  (`trainee` with 1…12 → `trainee01` … `trainee12`; with 1…120 →
  `trainee001` …). `from`/`to` are whole numbers, `from ≤ to`, at most
  **200** accounts per step (the cohort's `MAX_SEATS` order of magnitude).
  `{nn}` in `display_name` is the number as written in the name.
- **Roles and groups.** `roles` is a comma list of tenant roles; `server_admin`
  and `tenant_admin` are refused (a participant never administers the
  tenant). `groups` is a comma list of OAAP groups. Business grants
  (`oaap.core.authorization`) stay with `authz.setup` and the tenant's
  own administrator — not this step.
- **Always** `must_change_password: true` (since 0.1.571 the default, see
  §19.15). Not a parameter: a password
  someone else chose is a password someone else knows (RFC-0046 D2).
- **Every account belongs to the tenant this build made** (the
  `tenant.create` step before it). A profile without that step, or with
  `accounts.batch` before it, is refused when it is read.
- **Check ("already in place"):** every name of the range exists in this
  tenant. **Made:** each account this step created goes into `made` one by
  one, as it is created — an interrupted step knows exactly whose password
  the handout holds.

**T1 — names across the node.** User names are unique on the **node**, not
per tenant. Two trainings at the same time cannot both have `trainee01`.
Option a: the profile default is `{label}-tn` (`kurs1-tn01`), the operator
may change it in the form. Option b: plain `trainee01`, and a second
training picks another prefix. Either way the **start** refuses when any
name of the range exists anywhere on the node, naming the first ones —
never an existing account adopted, never a second account with a suffix.
*Recommendation: a — the label in the name, so a name says which training
it belongs to.*

**T2 — a range, not a count.** `from`/`to` rather than `count`, so a later
build or an `accounts.batch` run on its own (T7) can add `trainee13` …
`trainee15` for latecomers without touching the first twelve.
*Recommendation: from/to.*

### 19.3 The handout

- Exactly the cohort's rule: **the node keeps only hashes**; the passwords
  exist once, in the handout, and **never in the build's state file**
  (§3: "a secret never enters the state file" stays true).
- The handout file is opened (`O_EXCL`, `0600`) **before** the first
  account is created; one row per account (`username`, `display_name`,
  `password`), flushed at once.
- **CLI:** `oaap tenant build start … --handout-file <path>` (default
  `<build-id>-handout.csv` in the working directory, refused inside the
  profile directory, as the cohort refuses its template directory).
- **Portal:** the build page offers **"Teilnehmerliste holen"** once the step
  is done: one download, a ZIP; a password field beside it (at least 8
  characters) makes it AES-256. The file is shredded after the one fetch
  (`claim_handout`); a second click says it was fetched, when and by whom.
  Only the person who started the build, or a `server_admin`, fetches it.
- **Continue after an interruption:** accounts made before the interruption
  keep their row in the handout written so far; a continue writes a
  **second** handout with the rest only, and the page says there are two.

**T3 — two files.** Jörg asked for "a download with all accounts and their
passwords, and a separate file with the password". Read as: the ZIP holds
the list, and the ZIP's password is the separate secret, chosen at the
download and kept apart. Option: in addition one printable page per
participant (name, initial password, address of the tenant) as a PDF in the
same ZIP, for handing out on paper. *Recommendation: the ZIP with the CSV
now; the per-person page as stage 2 if Jörg wants paper slips.*

### 19.4 Lifetime

- `deactivate_after` / `delete_after` (optional, e.g. `14d`, `8w`), counted
  from the **build's start**, set as the identity dates `deactivate_at` /
  `delete_at` with `schedule_reason` "Aufbau <build-id>". The daily sweep
  that carries them out already exists and acts on **every** user with a
  date, not only cohort seats (`identity_users_due`, today inside
  `oaap-cohort-sweep`).

**T4 — counted from what.** From the start of the build (simple, known at
once) or from a course end the form asks for (`ends`, as the cohort does).
*Recommendation: a parameter `ends` (date) with the default "start + 7
days", and both offsets counted from it — the trainer thinks in course
dates.*

### 19.5 Rollback

- Accounts this step made are in `made` and are **deleted on rollback**,
  in reverse order, through `_delete_user`, **without** `--purge-accounts`:
  they are the build's own, exactly like an instance it installed.
  `--purge-accounts` keeps its meaning for the accounts the build did
  **not** make (the first administrator a human created, §18).
- An account that has a working API key, or that somebody promoted to
  `tenant_admin`/`server_admin` meanwhile, is **named and kept**; the
  rollback stops there and says so (the same rule as today).

**T5 — keep the tenant, remove the participants.** After the course a
trainer may want the tenant (material, results) for a while, but nobody
signing in. Option: on the build page **"Teilnehmer sperren"** /
**"Teilnehmer entsperren"** / **"Teilnehmer löschen"** for exactly the
accounts in this step's `made` — without a rollback. *Recommendation: yes;
it is the bulk action of 19.6 with the build's list as the selection.*

### 19.6 Accounts in bulk (Jörg's second wish)

A selection of users, then one action for all of them:

- **Portal, *Benutzer*:** a tick per row and a tick "all shown" (the list
  already filters by tenant, text, state, role and kind, `user_filter`).
  Three buttons: **Sperren**, **Entsperren**, **Löschen**. Before it acts the
  page lists who is affected; *Löschen* asks the operator to type the
  **number** of accounts. Afterwards one line per account: done, or refused
  with the reason.
- **CLI:** `oaap user lock|unlock|delete --tenant <t> [--prefix <p>]
  [--search <s>] [--role <r>]`; without `--yes` it only prints who would be
  affected.
- **Same rules as for one user**, checked per account in identity, never in
  the portal: not the own account, never a `server_admin`, never the last
  `tenant_admin` of a tenant that goes on, never a user with a working API
  key; a `tenant_admin` acts only inside their own tenant, a `server_admin`
  anywhere. Each account writes its own audit line
  (`user.delete` / `user.lock` / `user.unlock`, detail "gesammelt, n von m").

**T6 — all or nothing, or each on its own.** The tenant rollback (§18) is
all or nothing: one refusal deletes nobody. For a selection in the user
list that is unhelpful (one trainee with an API key blocks the whole
class). *Recommendation: each on its own, with the per-account result
shown; the preview already names who will be refused and why.*

**T7 — accounts without a build.** The same `accounts.batch` (names, roles,
dates, handout) as a portal action and `oaap user add-batch` for a tenant
that already exists — latecomers, or a training in a long-lived tenant.
*Recommendation: yes, stage 2; it is the same function, one more door.*

**T8 — realm tenants.** A tenant with its own realm (`idp.provision`) keeps
its persons in the realm, and OAAP never creates, changes or removes a
person there (connector contract, `users` in `never`). `accounts.batch` is
therefore **refused** in a profile that also provisions a realm, and the
build page says why. Training tenants sign in with OAAP accounts.
*Recommendation: keep it so; a training profile has no realm step.*

### 19.7 Stages

1. `accounts.batch` in the core and the CLI, handout file, `made`,
   rollback deletes them; a profile `schulung` 1.0.0 in
   `oaap-docs/szenarien/profile/` (tenant, face, address, policy, the
   course apps chosen at the start, participant accounts, backup check — no
   realm, no waiting step for an administrator: the operator is
   `server_admin`).
2. Portal: the handout download on the build page (ZIP, optional
   password), the three buttons of T5; T7 if decided.
3. The bulk actions of 19.6 in the portal user list and the CLI.

**Tests (bait tests at every door):** a range that collides with an existing
name refuses the start and creates nobody; `tenant_admin`/`server_admin` in
`roles` refused; a password never appears in the state file, the audit log,
a note or a job status; the handout is fetched once; an interrupted step
continued creates no account twice and loses no password; rollback deletes
the build's accounts and keeps one somebody promoted; the bulk delete
refuses the last `tenant_admin`, an account with an API key and the own
account, each named, and deletes the rest (T6); a `tenant_admin` cannot
select accounts of another tenant (the bait is a name from the other
tenant in the request).

### 19.8 Decided (Jörg, 2026-12-19: "Wie empfohlen")

- **T1** names carry the label: the profile default prefix is `{label}-tn`
  (`kurs1-tn01`), changeable in the form; a range that touches any existing
  name on the node refuses the start.
- **T2** a range `from`/`to`, not a count.
- **T3** the ZIP with the CSV in stage 1; a printable page per participant
  in stage 2.
- **T4** a parameter `ends` (default start + 7 days); `deactivate_after`
  and `delete_after` count from it.
- **T5** "Teilnehmer sperren / entsperren / löschen" on the build page,
  for the accounts in the step's `made`, without a rollback.
- **T6** bulk actions act on each account on its own and report each one.
- **T7** `accounts.batch` also for an existing tenant (portal action and
  `oaap user add-batch`), stage 2.
- **T8** `accounts.batch` is refused in a profile that provisions a realm.

### 19.9 Stage 1 as built (reference 0.1.524, CS 1210)

- **Core (`tenant_build.py`):** step type `accounts.batch`; parameter kinds
  `number` (whole number, optional `min`/`max`) and `date` (YYYY-MM-DD); a
  text default may name `{label}` (T1, `"{label}-tn"`); `{nn}` in the
  step's `display_name` is the number, never a parameter. The profile check
  refuses the step before `tenant.create`, in any profile with an
  `idp.provision` step (also one behind a tick, T8), and literal refused
  roles. `batch_spec` turns the rendered arguments into names (width of
  `to`, **at least two digits**: `trainee01`, not `trainee1`), roles,
  groups and offsets; `batch_dates` computes `ends` (default start + 7
  days) and the two dates, refusing a date not after today and a deletion
  not after the deactivation. `support` is refused besides
  `tenant_admin`/`server_admin`: it reads the node's health page, which no
  participant should.
- **Start (appctl, one door for CLI, portal and API):** every
  `accounts.batch` of the plan is judged before anything runs, also in a
  dry run: sound range and dates, roles identity knows, **no name of the
  range anywhere on the node** (T1), and somewhere for the passwords. The
  portal and the API have no participant list before stage 2, so a start
  there of a profile with this step is refused with a sentence that names
  the command line.
- **Driver:** the check is PRESENT only when every name exists in this
  tenant **and** is in the step's `made`; an account in another tenant is a
  conflict. `do` opens the handout (`cohort.Handout`, `O_EXCL`, 0600, now
  with its own columns `username, display_name, password, address`) before
  the first account, creates each with `must_change_password: true`, the
  dates and `schedule_reason: "Aufbau <build-id>"`, writes the row, then
  `account:<name>` into `made` and saves (the engine hands drivers
  `ctx["save"]` for this). An account of the range that exists in the
  tenant this build made but is not in `made` (the process ended between
  create and `made`) gets a **new** password into the current handout; one
  from elsewhere is never adopted. The handout path is kept in the step
  (`handouts`, a path, never a secret).
- **CLI:** `oaap tenant build start|continue|confirm … [--handout-file
  <path>]`; default `<build-id>-handout.csv` in the working directory, a
  continue writes `-handout-2.csv`; never over an existing file, never into
  the profile or build folders. The build print lists the handout files.
- **Rollback:** `account:` entries are undone first (reverse order)
  through identity's delete; an account somebody made
  `tenant_admin`/`server_admin` is named and kept, an identity refusal
  (working API key) stops the rollback with identity's reason. The
  rollback's refusal "the tenant holds accounts" and the CLI preview leave
  out the build's own participants, so `--purge-accounts` is not needed for
  them.
- **Profile** `oaap-docs/szenarien/profile/schulung.json` 1.0.0: tenant,
  face, address, policy (no self-registration), the course apps chosen at
  the start, participants (`{label}-tn`, 1 to 12, role `user`, locked 1 day
  and deleted 14 days after `ends`), backup check. No realm, no waiting
  step. Teardown: `oaap tenant build rollback <id> --purge-instances --yes`.
- **Tests:** `test/test_tenant_build_accounts.py` (65 checks, bait tests at
  the start, in the driver and in the rollback; section G from the
  measurement, §19.10).

### 19.10 Measured on `oaap-test` (2026-12-19, CS 1210)

- **Build:** `oaap tenant build start schulung --param label=sk1210
  --param title=… --param apps=wegweiser --param to=3` -> DONE in about one
  minute: tenant, face, address, policy, instance `sk1210-wegweiser`,
  `sk1210-tn01` to `-tn03` (role `user`, must change password, locked
  2026-12-27, deleted 2027-01-09, reason "Aufbau <id>"), backup check. The
  handout was written to the working directory as `<id>-handout.csv`, mode
  0600, owned by the operator, columns username, display name, password,
  address. None of the passwords appears in the build state, the data
  folder or the platform logs (searched for each one).
- **Baits on the node (all as `--dry-run`, nothing made):** a range that
  overlaps existing accounts (names them), `tenant_admin`, `support`, an
  unknown role, a handout over an existing file, a handout in the profile
  folder, a course end in the past, deletion before locking, 300 accounts.
- **Rollback** `--purge-instances --yes` after one participant had been
  deleted by hand: ROLLED-BACK; accounts, instance, container and tenant
  gone (165 -> 162 accounts on the node). A second build without apps and
  with two participants, rolled back the same way, after the fixes below.
- **Findings, fixed in 0.1.524 before the push:** (1) the rollback preview
  ignored `--purge-instances`/`--purge-accounts` and advised the flag that
  had been given (old since 0.1.x, but the profile recommends exactly that
  command); it now says the data / the other accounts are deleted. (2)
  After a rollback the build print still said "hand them out"; now: the
  passwords open nothing, delete the file. (3) The refusal for `support`
  spoke of "the tenant's administrator"; now it names roles that
  administer the tenant or see the whole node.
- **Not measured:** a login with a start password (Claude does not enter
  passwords), the "promoted account stays" rule (the CLI cannot change
  roles; covered by the test), the continue path with `-handout-2.csv`,
  the portal's refusal of a build with participants.

### 19.11 Stage 2 as built (reference 0.1.525, CS 1217)

- **The list of a portal build:** a build started, continued or confirmed
  from the portal (spool action `tenant-build`) writes its participant list
  into its own job folder (`jobs/<job>/handout.csv`, 0600) -- the place the
  cohort lists already use, shredded after 24 hours if nobody fetches it.
  The refusal of stage 1 is gone; the job's result says whether a list was
  written. The step keeps the path in `handouts` as before.
- **Fetching it (portal, build page, card "Teilnehmer"):** "Teilnehmerliste
  holen" with an optional ZIP password (at least 8 characters; empty =
  unencrypted, the response is then marked `X-OAAP-Handout: unencrypted`).
  The same one-time claim as a cohort list (`claim_handout`: atomic rename,
  ZIP, shred). The fetch is noted beside the job (`fetched.json`: who,
  when, encrypted -- never a password) and in the audit log
  (`tenant.build.handout`, `user.add-batch.handout`). The page then says
  "geholt am … von …". A list written by the command line is named with its
  path and is never fetchable in the portal.
- **T3:** the ZIP carries `zettel.html` beside the CSV: one printable page
  per participant (address, user name, start password, a page break
  between them; all fields escaped). Only lists with the build's columns
  get it; a cohort list stays as it was.
- **T5 (build page, same card):** "Teilnehmer sperren", "Teilnehmer
  entsperren", "Teilnehmer löschen" for the accounts in the step's `made`.
  Deleting needs the number of accounts typed in. Core
  `tenant_build_participants(build, lock|unlock|delete)`, `server_admin`
  only; the spool op `participants` of action `tenant-build`; CLI `oaap
  tenant build participants <id> --do lock|unlock|delete [--yes]` (without
  `--yes` a preview). Lock/unlock keeps the dates. No rollback, the tenant
  stays.
- **T6:** each account on its own: one already gone counts as done; one
  somebody made `tenant_admin`/`server_admin` is kept and named; identity's
  refusal (a working API key) keeps that account with identity's reason.
  The result is a line "n von m Teilnehmerkonten gelöscht" and one line per
  account not done; one audit line `tenant.build.participants` (`partial`
  when not all).
- **T7:** `user_add_batch(tenant, …)` for an existing tenant, with the
  checks of the step (range, roles, dates, no name of the range anywhere on
  the node, the list opened before the first account; stops at the first
  failure and keeps what it made in the list). Prefix default `<label>-tn`;
  reason "Teilnehmer <date> (<who>)". Doors: portal Benutzer ->
  "Teilnehmer anlegen" (`/users/participants`, spool action `user-batch`;
  a `server_admin` must choose the tenant -- nothing is preselected and an
  empty choice is refused, never silently the node's tenant; a
  `tenant_admin` always acts in their own, whatever the form names; only
  the requester or a `server_admin` fetches the list) and CLI `oaap user
  add-batch --tenant … [--prefix --from --to --roles --groups
  --display-name --ends --deactivate-after --delete-after --handout-file]`
  (default file `<label>-teilnehmer-<date>.csv` in the working directory).
- **T8:** refused for a tenant whose sign-in is a realm (connector set).
- **Tests:** `test/test_tenant_build_participants.py` (54 checks, one skipped without pyzipper: core,
  add-batch with baits, the ZIP and its pages, the pages with baits --
  foreign origin, a job id of another build, a wrong count, an unknown
  verb, a `tenant_admin` naming another tenant, somebody else fetching the
  list).

### 19.12 Measured on `oaap-test` (2026-12-19, CS 1217)

- **Through the real spool (as the portal asks):** build `schulung` with
  two participants -> done in 11 s, list in the job folder (0600, four
  columns), no password in build state, views, audit log or logs;
  participants locked and unlocked (dates kept); `user-batch` added
  `s1217-nach03`/`-04` with list; a range whose names exist refused, nobody
  made.
- **CLI:** `participants --do delete` without `--yes` previews; `user
  add-batch` writes the list owned by the operator (0600); refused for
  `vuebung` (realm, T8).
- **In the portal (Jörg signed in as `oaap-admin`, Claude clicked):** the
  card shows the list as ready; fetched with a password -> AES ZIP (method
  99) with `handout.csv` and `zettel.html`; a second fetch gets nothing; the
  job folder holds no list afterwards; the audit log notes the fetch,
  encrypted. "Teilnehmer sperren" -> "2 von 2 Teilnehmerkonten gesperrt";
  delete with a wrong count -> refused, nothing deleted; with the count ->
  "2 von 2 … gelöscht". "Teilnehmer anlegen" for `s1217` -> two accounts,
  list fetched unencrypted (marked), second fetch nothing.
- **Findings, fixed before the commit:** (1) "1 Teilnehmerkonten … bis …"
  for a single account. (2) The tenant field preselected the first tenant
  and an empty choice fell back to the node's tenant -- now nothing is
  preselected and an empty choice is refused. (3) "geholt am" showed the
  raw ISO time; now `YYYY-MM-DD HH:MM UTC`. (4) The fetch marker was first
  named `handout.fetched.json`; an existing test requires that no file
  named `handout*` remains after a fetch -- renamed to `fetched.json`.
- **Not measured:** a login with a start password, a promoted account kept
  (covered by the test), a `tenant_admin` using "Teilnehmer anlegen" in
  the browser (covered by the test).

### 19.13 Stage 3 as built (reference 0.1.526, CS 1218)

- **The rules live in identity** (`POST /internal/users/bulk {actor, do,
  usernames, dry}` -> one row per name `{user, ok, note}`). The portal and
  the CLI only carry the selection. Per account, in this order: a name the
  actor may not see -> "Benutzer nicht gefunden." (the same answer as for
  one user, so a `tenant_admin` cannot probe another tenant); the own
  account and any `server_admin` are never part of a selection, whatever
  their state; an account already in the wanted state is "war schon …"
  (ok, nothing written); for lock and delete the last tenant_admin of the
  tenant stays (lock: the last *active* one), counted after the accounts of
  the same selection already done -- of two tenant_admins in one selection
  the second stays; delete refuses a working API key (identity's existing
  rule). Lock/unlock change only `active` and keep the dates. Each account
  acted on writes its own audit line `user.lock` / `user.unlock` /
  `user.delete`, detail "gesammelt, n von m" (n = position in the
  selection). At most 500 names; duplicates once.
- **T6:** each account on its own; one refusal stops nobody else.
- **Portal, Benutzer:** a tick per row, "alle gezeigten (n)" (the rows of
  the page shown -- the filter of I-55 and its page), buttons *Sperren*,
  *Entsperren*, *Löschen*. Every button first shows a preview (identity
  with `dry`): per account what would happen or why not. *Löschen* asks
  for the number of accounts that would go; the count is checked against
  a fresh preview, so a list that changed in between is shown again, not
  deleted. Afterwards a head line "n von m Benutzern …" and one row per
  account. Same-origin check on both posts.
- **CLI:** `oaap user lock|unlock|delete --tenant <t> [--prefix <p>]
  [--search <s>] [--role <r>] [--state <s>] [--kind <k>] [--yes]`. A
  selection always names one tenant; without `--yes` a preview, with it
  the action and exit code 1 when not all were done. `oaap user delete
  <name>` (one user, asks for the name) is unchanged; `lock`/`unlock` with
  a single name is refused with a pointer.
- **Tests:** `test/test_users_bulk.py` (45 checks: the CLI selection and its
  refusals; identity's rules with the baits -- own account, server_admin,
  two tenant_admins, a key holder, a name of another tenant asked by a
  `tenant_admin`, a plain user, unknown verb, empty/oversized selection;
  the pages -- preview first, wrong count deletes nothing, foreign origin,
  the portal names no target role itself).

### 19.14 Measured on `oaap-test` (2026-12-19, CS 1218)

- **CLI:** `lock --tenant s1217 --prefix s1217-nach` previewed two, with
  `--yes` locked both (dates kept), `unlock --yes` unlocked both; four
  audit lines "gesammelt, 1/2 von 2". Without `--tenant` and with a single
  name: refused. `lock --tenant default --role server_admin` (preview):
  the own account and the server_admin `klicktest` named and refused.
- **Portal (Jörg signed in as `oaap-admin`, Claude clicked):** two ticked
  -> *Sperren* -> preview "2 von 2 … würden gesperrt" -> "2 von 2 Benutzern
  gesperrt". "alle gezeigten (5)" -> *Löschen* -> preview of five; count 3
  typed -> 400 "Zur Bestätigung genau 5 eintippen — nichts wurde
  gelöscht.", nothing deleted. Three ticked, count 3 -> "3 von 3 Benutzern
  gelöscht"; audit `user.delete` with id. No traceback in identity or
  portal.
- **Finding, fixed before the commit:** an already locked `server_admin`
  was answered "war schon gesperrt" and counted among those that "would be
  locked" -- the check for an unchanged state came before the rule. Now the
  own account and a `server_admin` are refused first, whatever their state
  (test added, measured again).
- **Not measured:** a `tenant_admin` using the buttons in the browser and a
  key holder in a real selection (both covered by the test).

### 19.15 Initial passwords that stay (decided by Jörg 2026-12-28, reference 0.1.571, CS 1356)

Jörg, after signing in as participants of a training: the forced change at
the first sign-in costs a class time and gains it little, and a password in
short blocks is pleasant to type. This changes one line of §19.2 ("Always
`must_change_password: true`. Not a parameter"):

- `accounts.batch` takes **`keep_password`** (`true`/`false`, default
  `false`). Default and existing profiles behave as before: the person
  chooses an own password at the first sign-in.
- With `true` the password of the list stays valid. RFC-0046 D2 still holds
  -- someone else knows it, and whoever has the list can sign in as every
  participant. So the accounts **must end**: without `deactivate_after` or
  `delete_after` the step is refused before the first account exists.
- The list gets a column `password_stays` (`yes`) only then; the printed
  page says the password is valid until the end of the course instead of
  promising a change. The audit line of `user.add-batch` names it.
- **Form of a password:** three blocks of four, `abcd-efgh-jkmn`, lower case
  and digits without `0 1 i l o` (31 characters, about 59 bits), for every
  participant account, whether it stays or not. Other generated passwords
  are unchanged.
- **Doors:** portal *Teilnehmer anlegen* ("Passwort beim ersten Anmelden:
  ändern / bleibt"), `oaap user add-batch --keep-password`, and the tick
  "Passwort bleibt" of the profile `schulung` 1.1.0 (refused as an unknown
  key by a node before 0.1.571).
- T8 is unchanged: OAAP creates nobody in a realm.

## Zusammenfassung für Jörg (Deutsch)

**Was das ist:** Ein **Profil** ist eine kleine Datei auf dem Knoten. Sie sagt,
was ein neuer Mandant bekommt: Mandant mit Adresse, Anmeldedienst (Realm),
Richtlinie für neue Mitglieder, Gesicht (Titel, Farben), Anwendungen aus
Paketen, einen Wartepunkt für den ersten Verwalter und eine Prüfung der
Sicherung. Ein **Aufbau** ist ein Lauf dieses Profils mit konkreten Werten
(Kürzel, Klarname …). Jeder Schritt ist genau **ein bestehender Befehl** plus
eine **Prüfung**, die sagt „schon erledigt?". Der Zustand steht in einer
Datei; ein unterbrochener Aufbau wird **fortgesetzt**, nichts wird doppelt
gemacht.

**Wichtig:**
- Das Profil kann keine eigenen Befehle enthalten, nur eine feste Liste von
  Schritt-Arten. Werte werden vorher geprüft (Kürzel-Regeln, Farben).
- Ein Schritt gilt erst als erledigt, wenn die **Prüfung** es bestätigt — nicht,
  weil der Befehl „0" zurückgab.
- **OAAP legt nie eine Person im Realm des Kunden an.** Der erste Verwalter
  bleibt ein Wartepunkt, den ein Mensch erledigt. Ob OAAP später ein schmales
  Verwalterkonto anlegen darf, entscheidet die Rollen-Session (I-28), dann wird
  es ein Feld bei `idp.provision`.
- **Rückbau nur auf Wunsch**, nur was dieser Aufbau selbst angelegt hat, der
  Realm und seine Personen bleiben immer stehen, ein Mandant mit Inhalt wird
  nie automatisch entfernt.
- Ein Kern, drei Türen: Kommandozeile (`oaap tenant build …`), Portal-Aktion
  (nur `server_admin`) und Betreiber-API. Der Test muss alle drei Türen mit
  Ködern treffen.

**Gebaut wird in Stufen:** 1. Kern + Kommandozeile, gemessen an `vtest` auf
`oaap-test`; 2. API und Portal-Aktion; 3. Wizard; 4. Interessentenformular.

**CI/CD kurz erklärt:** Ein „Köder-Test" ist ein Test, der absichtlich
versucht, die Regel zu verletzen (falsche Rolle, falsches Kürzel …) und nur
besteht, wenn die Regel wirklich ablehnt. So merken wir, wenn eine Regel an
einer der Türen gar nicht greift.

**Stufe 1 gebaut und gemessen (03.10.):** `oaap tenant build …` läuft an
`oaap-test` mit Profil, Warteschritt, Fortsetzen, Bestätigen und Rückbau.
Gemessen auch: ein mit SIGKILL mitten im Schritt beendeter Aufbau lässt sich
fortsetzen, ohne etwas doppelt zu tun. Beim Messen gefunden und behoben: ein
beendeter Aufbau sperrte sich eine Stunde lang selbst (die Sperre trägt jetzt
die Prozessnummer), und ein Rückbau von etwas, das schon weg ist, schlug fehl
(gilt jetzt als erledigt). Die Daten einer entfernten Instanz bleiben beim
Rückbau erhalten, außer man sagt ausdrücklich `--purge-instances`; sonst
verhindern sie das Entfernen des Mandanten, und der Rückbau sagt, warum.
**Nicht gemessen:** Realm-Einrichtung und echte Adresse (oaap-test hat keinen
Außennamen), API und Portal-Aktion (Stufe 2).

**Stufe 2 gebaut (03.10.):** Portal-Aktion (Spool-Aktion `tenant-build`) und
Betreiber-API (`/api/v1/operator/tenant-builds …`) auf demselben Kern. Wer
fragen darf, entscheidet der Host aus dem Benutzerspeicher, nicht die
Anfrage; die API gibt es nur für `server_admin` und nur an der Adresse des
Knotens selbst. Gefunden und behoben: eine vom Worker abgelehnte Anfrage
ohne angemeldeten Benutzer hinterließ keinen Job-Status, der Aufrufer
bekam für immer „no such job“ (galt auch für die Kohorten-Routen).
Gemessen: dieselben Köder an CLI, Aktion und API im Test; am echten Spool
von `oaap-test` die Aktion. **Nicht gemessen:** die API am laufenden Portal
(Portal-Image nicht neu gebaut).

**Stufe 3 gebaut (03.10.):** Aufbau-Assistent im Portal, drei Seiten
(Liste, Formular, Objektseite), nur für den Betreiber am Knoten selbst. Das
Formular entsteht aus den Parametern des Profils, die Schritte stehen in
Klartext, Menschenschritte sind gekennzeichnet; was wartet, steht über
allem, das Zurückbauen ganz unten (Kürzel eintippen, Daten der Instanzen nur
mit eigenem Haken). Die Seiten schreiben nichts selbst, jede Schaltfläche
stellt dieselbe Anfrage wie die API. Der Text eines Menschenschritts und sein
`done_when` stehen jetzt im Zustand des Aufbaus. **Nicht gemessen:** die Seiten
im Browser am laufenden Portal.

**Stufe 4 gebaut (03.10.):** das Interessentenformular. Entscheidungen von
Jörg: ein Interessent kommt **nur mit Einladungslink** (einmal benutzbar, mit
Ablauf, an ein Profil gebunden) — nicht offen im Netz; der Antrag liegt **im
Portal** unter „Aufbau“, nicht in einer Zusatz-App; gefragt werden **nur die
Parameter des Profils plus eine E-Mail-Adresse**. Das Formular baut nichts: es
erzeugt einen Antrag, und erst die Freigabe durch einen angemeldeten
`server_admin` startet den Aufbau — mit dessen Rolle. Der Link wird nie
gespeichert, nur sein Prüfwert; abgelehnte Anträge verlieren die Adresse sofort,
entschiedene verschwinden nach 30 Tagen. **Nicht gemessen:** die Seiten im
Browser und der Weg durch das echte Gateway auf einem Knoten.

**Profile steuern Apps (03.10., §14):** ein Parameter der Art `bool` wird zum
Haken, ein Schritt mit `"when"` läuft nur bei gesetztem Haken, und `app.install`
nennt eine **App des Katalogs** statt eines Pfads. Profile lassen sich im Portal
hochladen, herunterladen und löschen, mit einer Vorlage als Anfang. Auf Jörgs
Entscheidung darf ein **hochgeladenes** Profil nur Apps des Katalogs nennen, nie
einen Pfad; der Knoten prüft die ganze Datei, bevor er sie ablegt. Eine
Katalogquelle, die eine Bestätigung verlangt, bedient ein Profil nie.
**Nicht gemessen:** der Weg mit einer echten Katalog-App an einem Knoten.

**Rechte-Apps im Aufbau (06.11., §14 Punkt 4):** Auf Jörgs Wunsch kann der
Server-Admin „Rollen & Rechte“ beim Aufbau eines Mandanten per Haken
mitinstallieren. Im Profil steht dafür `"confirm_administer": "{p}"` mit
**demselben** Haken wie `when` -- ein Haken installiert und ist zugleich die
Zusage. Ein festes `"true"` lehnt der Knoten ab: ein Profil sagt nie im Voraus
zu. Im Antragsformular für Interessenten erscheint der Haken nicht, und der
Knoten setzt ihn dort immer auf „nein“. **Gemessen auf oaap-test:** Aufbau mit
Haken über den Spool -> Mandant und Instanz in 7 s, Tür offen; ohne Haken
übersprungen; beide zurückgebaut.

**Apps beim Start auswählen (07.11., §15):** Ein Parameter der Art `apps` wird
im Startformular zu einer Liste mit Haken, einer je App des Store-Katalogs (oder
nur die Apps, die das Profil unter `choices` anbietet). Ein `app.install` mit
`"app": "{apps}"` wird vor dem Lauf in **einen Schritt je gewählter App**
aufgeteilt; `{app}` steht darin für die jeweilige App, z. B. `"name":
"{app}-test"` mit `channel: test` und `"name": "{app}"` für Produktiv. So reicht
**ein** Profil für viele Kunden. Der Knoten prüft vor dem ersten Schritt, dass
jede gewählte App in einer Katalogquelle steht; sonst entsteht gar nichts.
Fortsetzen und Rückbau arbeiten je Instanz. Rechte-Apps bleiben ein eigener
Schritt mit eigenem Haken. Ein Interessent wählt nur aus `choices`, nie aus dem
ganzen Katalog. Neue Beispielvorlage: `kunde-standard`.

**Nachtrag 11.11. (§16, I-42):** Ein Profil kann jetzt auch Konfigurationswerte
setzen: der Schritt `app.config` (Instanz, Schlüssel, Wert, fest oder als
Parameter), nach dem `app.install`. Er nimmt denselben Weg wie
`oaap app config set`. Der Wert steht nie in einem Hinweis oder Protokoll.
Erzeugte Werte (VAPID) sind noch nicht dabei: Ob der Knoten oder die App sie
erzeugt, klären wir zuerst mit dem App-Autor.

### Nachtrag §18 (Deutsch, 2026-11-20)

- **Wählbare Instanznamen:** Ein Parameter kann `"distinct": "<gruppe>"`
  tragen. Alle Parameter derselben Gruppe müssen verschiedene Werte haben,
  sonst lehnt der Start ab. Das Profil `ki-arbeitsplatz` 2.2.0 schlägt die
  bisherigen Namen vor (`hilfe`, `werkzeuge` …), man kann sie im Formular
  vor dem Start ändern (z. B. `help`). Alle Bezüge leiten sich daraus ab.
- **Rückbau mit Konten:** `--purge-accounts` (bzw. der Haken auf der Seite)
  löscht vor dem Mandanten alle lokalen Konten darin, auch den letzten
  tenant_admin. Nie einen server_admin, nie ein Konto mit gültigem
  API-Schlüssel, nie den Standard-Mandanten; alles oder nichts. Personen im
  Realm bleiben. Ohne Haken lehnt der Rückbau gleich zu Beginn ab und nennt
  die Konten, statt auf halbem Weg stehen zu bleiben.


**§19 Entwurf (19.12., CS 1209): Teilnehmerkonten im Aufbau, Benutzer gesammelt sperren und löschen.**
Entschieden am 19.12. (Jörg: „Wie empfohlen“): T1–T8 wie empfohlen (§19.8).
**Stufe 1 gebaut (0.1.524, CS 1210, §19.9) und auf oaap-test gemessen
(§19.10):** Schritt `accounts.batch`, Teilnehmerliste als CSV-Datei (nur
Kommandozeile), Rückbau löscht die Teilnehmer ohne `--purge-accounts`,
Profil `schulung` 1.0.0. Zusätzlich zu `tenant_admin`/`server_admin` wird
auch `support` als Teilnehmerrolle abgelehnt (sieht die Knotenübersicht).
Im Portal wird ein Aufbau mit Teilnehmern bis Stufe 2 mit einem Satz
abgelehnt. Messung: Aufbau mit Wegweiser und 3 Teilnehmern in etwa einer
Minute, Liste mit Rechten 0600, kein Passwort im Zustand oder in Logs, neun
Köder abgelehnt, Rückbau räumt alles ab. Drei kleine Befunde gleich
behoben: die Rückbau-Vorschau beachtet jetzt `--purge-instances` und
`--purge-accounts`, nach dem Rückbau heißt es „Liste löschen“ statt
„austeilen“, und der Ablehnungssatz zu `support` passt. Nicht gemessen:
Anmeldung mit Startpasswort, befördertes Konto, Fortsetzen mit zweiter
Liste, Portal-Ablehnung.

**Stufe 2 gebaut (0.1.525, CS 1217, §19.11) und auf oaap-test gemessen
(§19.12):** Ein Aufbau aus dem Portal legt die Teilnehmerliste in seinen
Auftragsordner. Auf der Aufbau-Seite gibt es die Karte „Teilnehmer“:
**Teilnehmerliste holen** (einmal, als ZIP, wahlweise mit Passwort; im ZIP
die CSV und `zettel.html` mit einer Druckseite je Teilnehmer, T3), danach
„geholt am … von …“; dazu **Teilnehmer sperren / entsperren / löschen**
(T5, Löschen nur mit eingetippter Zahl), jedes Konto für sich mit Ergebnis
je Konto (T6). Unter *Benutzer* → **Teilnehmer anlegen** für einen
bestehenden Mandanten (T7), auch für dessen `tenant_admin` (immer im
eigenen Mandanten); auf der Kommandozeile `oaap user add-batch` und `oaap
tenant build participants <id> --do …`. In Mandanten mit eigenem Realm
abgelehnt (T8). Gemessen im Browser (du angemeldet als oaap-admin):
Liste mit Passwort geholt (AES), zweites Holen leer, Sperren und Löschen
per Knopf, Teilnehmer anlegen. Vier kleine Befunde gleich behoben
(Einzahl „1 Teilnehmerkonto“, Mandant nicht mehr vorausgewählt, Uhrzeit
lesbar, Vermerkdatei umbenannt). Offen bleibt Stufe 3: gesammelte Aktionen
in der Benutzerliste.

**Stufe 3 gebaut (0.1.526, CS 1218, §19.13) und auf oaap-test gemessen
(§19.14):** Unter *Benutzer* hat jede Zeile ein Häkchen, dazu „alle
gezeigten“ und die Knöpfe **Sperren**, **Entsperren**, **Löschen**. Jeder
Knopf zeigt erst eine Vorschau: je Konto, was geschieht oder warum nicht.
Löschen braucht die eingetippte Zahl. Danach eine Zeile je Konto. Auf der
Kommandozeile `oaap user lock|unlock|delete --tenant … [--prefix …]`, ohne
`--yes` nur Vorschau. Die Regeln prüft der Anmeldedienst (identity) je
Konto, nicht das Portal: nie das eigene Konto, nie ein server_admin, nie
der letzte tenant_admin, Löschen nicht bei gültigem API-Schlüssel, ein
tenant_admin erreicht nur seinen Mandanten. Je Konto eine Zeile im
Protokoll („gesammelt, n von m“). Ein Befund beim Messen gleich behoben:
ein schon gesperrter server_admin galt als „war schon gesperrt“ statt als
abgelehnt. Damit sind alle drei Stufen von §19 gebaut.

- **Wozu:** Je Schulung ein eigener Mandant, per Rezept auf- und abgebaut.
  Aufbau und Abriss gibt es; es fehlen die Teilnehmerkonten.
- **Neuer Schritt `accounts.batch`:** Vorsilbe und Bereich von bis
  (`trainee` 1–12 → `trainee01` … `trainee12`), Rollen, OAAP-Gruppen,
  Anzeigename „Teilnehmer {nn}“. Jedes Konto hat ein eigenes Startpasswort
  und muss es beim ersten Anmelden ändern (immer, nicht abschaltbar).
  Verwalterrollen sind ausgeschlossen. Die Bausteine kommen aus der Kohorte.
- **Teilnehmerliste:** einmal, als ZIP mit einer CSV; mit einem Passwort, das
  du beim Holen eingibst, ist sie AES-256-verschlüsselt. Der Knoten behält nur
  Hashes, im Zustand des Aufbaus steht nie ein Passwort.
- **Lebenszeit:** optional sperren bzw. löschen nach z. B. 14 Tagen; der
  tägliche Lauf dafür existiert schon und gilt für alle Benutzer.
- **Abriss:** Die Konten dieses Schritts gehören dem Aufbau und gehen beim
  Rückbau mit, ohne zusätzlichen Haken.
- **Dein zweiter Wunsch, OAAP-Benutzer löschen:** Einzeln geht es schon
  (Portal *Benutzer* → Benutzer → *Benutzer löschen*, `oaap user delete`).
  Verweigert wird es beim eigenen Konto, bei `server_admin`, beim **letzten
  `tenant_admin`** eines Mandanten und solange ein **gültiger API-Schlüssel**
  da ist – vermutlich daher der Eindruck. Neu: in der Benutzerliste mehrere
  ankreuzen und dann **Sperren**, **Entsperren** oder **Löschen**, mit Vorschau,
  wer betroffen ist und wer warum nicht; dazu `oaap user lock|unlock|delete`
  mit Filtern.
- **Offene Fragen:**
  - **T1** Namen sind auf dem ganzen Knoten eindeutig: Vorsilbe mit Kürzel
    (`kurs1-tn01`, empfohlen) oder schlicht `trainee01`.
  - **T2** Bereich von bis statt Anzahl (empfohlen, für Nachzügler).
  - **T3** zusätzlich eine druckbare Seite je Teilnehmer (Stufe 2).
  - **T4** Sperr- und Löschfristen ab einem Kursende, das das Formular abfragt
    (empfohlen).
  - **T5** Teilnehmer sperren/löschen auf der Aufbau-Seite, ohne den Mandanten
    abzureißen (empfohlen).
  - **T6** gesammeltes Löschen je Konto einzeln statt „alle oder keiner“
    (empfohlen).
  - **T7** dieselben Konten auch für einen bestehenden Mandanten, ohne Aufbau
    (Stufe 2).
  - **T8** kein `accounts.batch` in Mandanten mit eigenem Realm (empfohlen;
    Schulungsmandanten melden sich über OAAP an).
- **Stufen:** 1 Schritt + Kommandozeile + Profil `schulung`; 2 Portal
  (Liste holen, Teilnehmer-Knöpfe); 3 gesammelte Aktionen in der Benutzerliste.

### Nachtrag §19.15 (Deutsch, 2026-12-28)

Beim Anlegen von Teilnehmern ist jetzt wählbar, ob das Passwort beim ersten Anmelden geändert
werden muss (Vorgabe) oder bleibt. „Bleibt“ geht nur, wenn die Konten eine Sperr- oder Löschfrist
haben: Wer die Liste hat, kann sich sonst unbegrenzt als jede dieser Personen anmelden. Alle
Teilnehmer-Passwörter haben die Form `abcd-efgh-jkmn`, ohne leicht zu verwechselnde Zeichen.
