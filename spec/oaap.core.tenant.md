# oaap.core.tenant — Account and Tenant, the Boundary of Belonging

- **ID:** `oaap.core.tenant`
- **Version:** 1.44 (1.44: an `assistant` item may carry `board`, the values beside a label -- like `context`; an app's recipe then names an MCP gateway from 0.65.0 -- 2.13, RFC-0165; reference 0.1.575). 1.43 (1.43: an `assistant` item may carry `context`, the place it asks for -- it passes as it is, like `panel`; an app's recipe then names an MCP gateway from 0.64.0 -- 2.13, RFC-0164 §15; reference 0.1.563). 1.42 (1.42: **a content package** -- the generated recipe `eigenpaket-<id>` -- 2.13, RFC-0161 stage 3; reference 0.1.561). 1.41 (1.41: **a tenant's own content** -- the generated recipe `eigen-<id>`, the right `content:<type>` -- 2.13, RFC-0161 stage 2; reference 0.1.560). 1.40 (1.40: **an app brings its own setup recipe** -- never free, released per tenant; the recipe item `content`, the step `instance.rights` and `app.config` with `address_of` -- 2.13, RFC-0161 stage 1; reference 0.1.557). 1.39 (1.39: **a template asks for the app's views** -- an app's assistant template may put one yes/no before the tenant_admin,
  never ticked beforehand: may the chat show the app's views; 2.x, RFC-0158 D11, reference 0.1.552). 1.38 (1.38: **the front and the portal name from the portal** -- the tenant settings' page *Adressen*: the tenant_admin for the own tenant, the server_admin for any other but the default tenant, through the host worker, which decides the tenant from the actor's record and runs the same functions as the CLI; the instances that stop or start being the front are restarted there; the tenant's health page names the front -- 2.4.2, RFC-0115 §18 stage 2, reference 0.1.523). 1.37 (1.37: **the tenant's front** -- `front` names an instance whose app offers it (manifest 0.33); the tenant's address and its domain's apex show that instance, served; the place answers at `<portal name>.<address>`, always; `portal_name` (default `portal`) with former names for the rename grace, reserved as instance names; `oaap tenant front|portal-name`, log `tenant.front` -- 2.4.2, RFC-0115 §18, reference 0.1.522). 1.36 (1.36: **a node-wide event is one event** -- the reboot entries filed in every tenant's log carry `scope: "node"` and one `event` id; the node's health page shows them once as the *node log*, the operator's overview of all logs shows them as one row "alle Mandanten (n)"; each tenant's log keeps its line, nothing is rewritten -- 1.7.1, Vorprüfung V12, reference 0.1.519). 1.35 (1.35: a recipe's need may say **`or_destination`** -- met by a
  destination another need's instance has bound, the chat's `ki` instead of an AI gateway
  -- 2.13, Vorprüfung V28, reference 0.1.515). 1.34 (1.34: **a team's first owner into its realm group** -- the connector's
  verb `team_owner`, the second narrow door through `never: users`: one membership, in
  `/Teams/<slug>` only, for a person who exists, named by the subject of their binding,
  never removed -- 2.x, RFC-0131 D9, reference 0.1.456). 1.33 (1.33: `oaap tenant shortlinks <tenant> pull` reads the missing days of the short-link counts now, `... check` checks every active link's target now -- the daily jobs of RFC-0144 stages 2 and 3 on the operator's word, reference 0.1.424). 1.32 (1.32: **the short-link service from the portal** -- the tenant settings' page *Kurzlinks*: the tenant_admin for the own tenant, the server_admin for any, the same function and checks as `oaap tenant shortlinks` -- 2.y, `oaap.core.portal` 2.28, reference 0.1.411). 1.31: **the tenant's short-link service** -- `shortlinks: {instance, since, by}` names one production instance of the tenant that offers `shortlinks` and answers the contract's `about`; `oaap tenant shortlinks <tenant> <instance>|off|show`, log `tenant.shortlinks`; the apps' doors follow -- 2.y, RFC-0144 stage 1, reference 0.1.410). 1.30: **own names under a tenant's domain belong to that tenant** -- an instance of another tenant gets no own name at or below a pending or active domain, a domain is not bound or activated while such a name exists, and the gateway serves none written before -- 2.4.1, RFC-0115 §17 D10, reference 0.1.389). 1.29: **an app's client from the portal and from a tenant build** -- the card *Anmeldung über den Realm* (server_admin or the instance's tenant_admin) and the profile step `idp.app` (one argument `name`) run the same function as `oaap idp app`; a step's `when` may be a **list** of up to four bool parameters that must all be ticked -- 2.9.2, `oaap.core.portal` 2.20, reference 0.1.375). 1.28: **people invited by apps** -- the switch `people.invite` per tenant, server_admin only; on prepares the tenant's realm and gives identity a credential for that realm only; RFC-0126 stage 1, reference 0.1.366). Before: 1.27 (the operator moves a tenant's FIRST LOGIN in the portal too -- `eingang` or one role, nothing that needs a mapping or a reason; before a role is granted the provider's space is read at once, and any open door refuses -- 2.8, Jörg 2026-11-23, reference 0.1.355). 1.26 (APP TEMPLATES, STAGE 3b: the view of an app's template may name WRITING tools of the app's own server in `writes`, each with a yes/no parameter that is never ticked beforehand; the wizard shows them in a box of their own ("Darf schreiben"); the chat's profile may then reach `write`; needs the MCP gateway 0.43.0; an assistant may carry `commands: true` when its view names the app's prompts -- 2.13, RFC-0119 stage 3b, reference 0.1.345). 1.25 (APP TEMPLATES, STAGE 3a: a need may say `min_version` -- an instance that runs an older version does not meet it, the preview says so in a sentence; an app's template may name the **prompts** of its own server in its view, together with `min_version: 0.42.0` on the MCP gateway's need -- 2.13, RFC-0119 stage 3a, reference 0.1.344). 1.24 (APP TEMPLATES, STAGE 2: the operator blocks an app's templates per tenant (`oaap tenant templates <tenant> --block <app>`, a block beats a release); a run keeps the app its template came from; the page *Assistenten* says "Vorlage neuer" and "Vorlage nicht mehr da" -- 2.13, RFC-0119 stage 2, reference 0.1.343). 1.23 (TEMPLATES AN APP BRINGS: seen only in its tenant, narrower rules (own reading tools, own view, nothing installed), the light of the app's own server asked of the person and never chosen by the app, free for that tenant's `tenant_admin` exactly as brought -- 2.13, RFC-0119 stage 1, reference 0.1.342). 1.22 (a `tenant_admin` **asks** the operator for a domain of their own -- on the tenant's health page, judged by the rules of binding, DNS checked at once, delivered like any request to the operator's inbox; closed by the platform when the domain becomes active -- 2.4.1, RFC-0115 stage 3, reference 0.1.339). 1.21 (assistant templates, stage 2: a run tells the setup door its template, an export names it (`from`), and the page *Assistenten* reads an exchange file -- with `from` and a template the person may start at the same major the template opens pre-filled, else a sentence; nothing is stored before *Anlegen* -- 2.13, RFC-0117 stage 2, reference 0.1.338). 1.20 (TEMPLATES for assistants: a recipe that `offers: "assistant"` with a card, shapeable parameters and the multi-line kind `prose` (only in an assistant's greeting or instructions); the platform ships templates, a shipped one exactly as shipped without install and without red is free for every tenant_admin; the portal page *Assistenten* -- 2.13, RFC-0117 stage 1, reference 0.1.336). 1.19 (a single instance may be HIDDEN under its tenant's domain and then answers under the node's names only; the server_admin binds a domain and hides instances in the portal's tenant settings too, through the host worker, which judges the role again -- 2.4.1, RFC-0115 §15, reference 0.1.334). 1.18 (a pending tenant domain is checked DAILY and served once its DNS fits; an active one is checked and never switched off by the timer; mails, the place's face and links print the domain while it is canonical -- 2.4.1, RFC-0115 stage 2, reference 0.1.333). 1.17 (a tenant's OWN DOMAIN: bound by the operator once DNS points to the node -- the domain and a random name below it resolve where the node's own name does; the domain is the tenant's place, `<instance>.<domain>` each of its instances, below it nothing else; one session cookie per tenant domain; the node's names keep answering -- 2.4.1, RFC-0115 stage 1, reference 0.1.331). 1.16 (a `manual` step keeps the LINE BREAKS of its text and may `offer` files the page shows next to it -- `ca` (the tenant's CA, SAP: STRUST) and `sample` (a sample certificate, SAP: CERTRULE); recipe `sap-sso` 1.1.0 splits the SAP Basis work into five steps -- 2.13, Jörg on oaapx01, reference 0.1.329). 1.15 (the operator ANSWERS a request -- done or rejected, a rejection with a sentence -- on *Aufbau* or `oaap tenant recipe close`, also without a request inbox; the tenant reads the answer on *Einrichten*; a request that became a case is closed there with the sentence -- 2.13, RFC-0109 §17, Jörg on oaapx01). 1.14 (setup recipes, stage 3: requests to the operator as cases -- the PLATFORM writes them into the node's request inbox through the cases app's node door, else as a message; new steps `idp.claim` and `destination.bind`, `destination.ensure` with principal propagation pinned to a fingerprint a human confirmed (`manual` with `done_when: server.compared`), the chain test as `done_when: destination.check`; `recipe.apply` in profiles -- 2.13, conformance test 34, RFC-0109 stage 3). 1.13 (setup recipes, stage 2: a value CHOSEN from an app's list (`setup_item`, read through the setup door's `GET ?kind=`), a `light` that follows the chosen item and is never stricter than it can reach; the operator RELEASES a recipe for a tenant (`recipe:<id>@<major>` in `tenant_admin_may`), after which that tenant's `tenant_admin` runs it -- own tenant only, the filled steps inside the scope -- 2.13, conformance test 33, RFC-0109 stage 2). 1.12 (setup recipes: a short list of a profile's steps, without those that create or shape a tenant, run by the operator against a tenant that EXISTS; its needs name apps and resolve to that tenant's instances only; a preview first, a conflict stops before anything happens; runs `r-...` beside the builds, undo per run, log `tenant.recipe.*` -- 2.13, conformance test 32, RFC-0109 stage 1). 1.11 (a gateway's sign-in clients, 2.9.1, may be requested by the `tenant_admin` of the instance's tenant too, not only by the operator: the request chooses nothing -- L4, reference 0.1.309). 1.10 (the client of an app: an app that declares `identity.oidc_client` (manifest 0.16) gets ONE confidential client `oaap-app-<instance>` in its tenant's space, made by the connector on an operator's request, disabled at removal -- 2.9.2, conformance test 31, RFC-0091 stage 3). 1.9 (a platform role per realm group: `role_map`, written by `server_admin`, only `guest`, `partner`, `user`, synced at every provider login for the roles it gave and never for hand-given ones -- 2.8.1, conformance test 30, RFC-0091 stage 2). 1.8 (brokers in front of a tenant's realm are doors: read, judged open or closed, counted by the §2.8 refusal, acknowledged closed only by the operator with a reason, read daily -- 2.10.1, conformance test 29, RFC-0091 stage 1). 1.7 (the tenant record carries `tenant_admin_may`: rights a `server_admin` hands to this tenant's `tenant_admin`, first `destinations` -- 1.1 table, `oaap tenant allow|disallow`, `oaap.net.destinations` 2.7.1). 1.6 (the bindings follow an issuer change **of the same space**: same connector, same name, same id at the provider, 2.11, conformance test 25, RFC-0073 T6; 1.5: the **clients of an MCP gateway**: a connector makes them on an
  operator's request and only ever disables them, 2.9.1, RFC-0073 stage 3; `tenant check`
  asks the provider whether a tenant's client is there, 2.1, conformance test 28;
  1.4: a provisioned space gets the node's mailbox and German as its
  language, criterion 22, `oaap.net.destinations` 2.11, RFC-0072; 1.3: the reboot entries, filed in every tenant's log on the node,
  RFC-0069, 1.7; 1.2: closed egress in the portal: the page and the `tenant_admin`'s door to
  close, RFC-0068 stage 4, 2.12; 1.1: **closed egress**, RFC-0068: a tenant is open or closed, an exception per
  instance needs a reason, new 2.12; 1.0.2: a provider-made account outside the default tenant is named `<label>.<suggestion>`, 2.8; 1.0.1: a created tenant's address answers at once, 2.2; 1.0: RFC-0041 K6 — **a tenant can leave this node**: the archive carries the tenant's own record, an empty node can adopt one, and the provider it arrives with is carried rather than put in force. See 2.11, conformance tests 24–26; 0.9 — the switches inside that space, and the truth about them; 0.8 — the platform may MAKE that provider, not only name it; 0.7 — a tenant may name who lets people
  in**: an OIDC provider object that is a URL and says nothing about
  where the server runs, plus a policy for what a first login through
  it BECOMES. The binding is a platform rule and is not configurable:
  `(provider, subject, tenant)` and nothing else, never an e-mail
  address and never a name. The consequence is the tenant's, because
  there are real cases for all three — but only the OPERATOR may move
  that switch, on a machine that carries other customers. The client
  secret is not in this record: this file is world-readable and travels
  in a tenant archive. See 2.8, conformance tests 20 and 21;
  RFC-0041 K1/K2/K4/K4b/K5/K7)
- **Previous version:** 0.6 (RFC-0042 T3 — **the tenant has a face**: a public
  title, two colours and a logo, and nothing else. Not a stylesheet: a
  tenant that can ship CSS can move, hide or fake any control on a page
  the platform answers for. The title is a SECOND name field on purpose
  — the `name` of 1.1 is the Klarname and stays in the house, while a
  login page needs no login. The logo is content in `oaap.data.files`,
  projected where the gateway can serve it without a session. Two rules
  it may not break: node-wide power keeps the platform's own chrome, and
  the tenant's ADDRESS stands beside its face on every page, because the
  address cannot be chosen freely and a title can. See 2.7, conformance
  tests 18 and 19;
  0.5 RFC-0042 T1/T2 — **the tenant is a place**: it
  answers at `<label>.<node>`, the slot the naming scheme described and
  never filled. The platform's own launchpad answers there, scoped to
  that tenant for everyone who arrives through that host, a
  `server_admin` included; a host naming a tenant this node does not
  have serves nothing, on every page. And the guard that had to come
  first: a tenant label and a default-tenant instance name are ONE
  namespace, refused in both directions, in the same words either kind
  of collision already produced. See 2.4, conformance tests 16 and 17;
  0.4.2 was four audit entries for instance diagnostics —
  `diagnose.opened`/`closed`/`expired` and `instance.restarted`, 1.7,
  RFC-0038 D2/D4: the first entries in this log for an act of READING,
  because a diagnosis window hands somebody the app's own output;
  0.4.1 the portal may create a tenant, `server_admin`
  only — the same act as `oaap tenant create` through a second door,
  with the one named exception to the invisibility rule that this
  requires, see 2.2 and conformance test 1a;
  0.4 was RFC-0026: an instance gets an identity, its data
  lives at `tenants/<tenant-id>/instances/<instance-id>/`, and both a
  tenant and an instance can be renamed with the addresses following.
  The frozen short name of 0.3 is withdrawn: identifiers follow the
  current label again, because the data no longer hangs off a name;
  0.3 was RFC-0025: an instance name belongs to a TENANT, not
  to the node. Everything node-scoped uses a key composed once from the
  tenant's frozen short name; the address keeps carrying the name the
  customer chose. The migration renames nothing, and a node with one
  tenant cannot tell that anything changed;
  0.2.2 added 1.4: data left behind by a removed instance
  belongs to the tenant it was written for, and no other tenant may take
  it over -- instance names are unique per node, so a name one customer
  gives up can be taken by the next, and until now the data would have
  travelled with the name;
  0.2.1 added rule 4 of 2.3: a `tenant_admin` may not grant
  an instance a port that bypasses the gateway, not even on their own
  instance -- found 2026-09-02, where the portal's own comment said
  "server_admin only" and the code admitted a tenant administrator;
  0.2 was RFC-0022 stage 3: the second tenant, `tenant_admin`,
  labels in names, and the audit log that makes the arrangement
  trustworthy)
- **Maturity:** draft
- **Based on:** RFC-0022 (account and tenant), RFC-0002 (default deny),
  RFC-0007 (visibility groups), RFC-0008 (`server_admin`), RFC-0018
  (instance names), RFC-0019 (deploy tokens and creation permits),
  ADR-0006 (deployment scenarios)

## Purpose

A **tenant** is the boundary of belonging: inside it, things may find
each other — users, app instances, later messages and twin entities;
across it, nothing passes except by a declared route. An **account** is
the boundary of responsibility: a customer relationship that may hold
several tenants, possibly on several nodes.

Version 0.1 built the dimension and hid it. Version 0.2 makes it real:

> **A node may hold more than one tenant. A tenant administers itself,
> its instances answer under its own name, and every action that
> touches it is written down — including the operator's.**

The invisibility of 0.1 survives as a rule, not as an implementation:
**on a node with exactly one tenant, nothing in 0.2 is visible either.**
The second tenant is what switches the whole capability on.

## 1. The model on a node

```text
account   (reference only — see 1.3)
  +-- tenant  --  users, app instances, deploy tokens, creation permits
```

- A tenant lives on **exactly one node** (RFC-0022 D1). A node may
  carry many tenants.
- Every **user** is a member of exactly one tenant.
- Every **app instance** belongs to exactly one tenant.
- The **node itself belongs to no tenant.** Updates, ports,
  certificates, profiles, store sources and fleet keys are the
  operator's, never a tenant's — the `server_admin` line of RFC-0008.

### 1.1 The tenant record

| Field           | Rules                                                                       |
| --------------- | --------------------------------------------------------------------------- |
| `id`            | UUIDv4, assigned once, **immutable**, never displayed                       |
| `label`         | `[a-z0-9][a-z0-9-]{0,30}`, unique per node, editable (1.6); `default` on a single-tenant node |
| `name`          | free text for humans, e.g. "Kunde Meier GmbH"                               |
| `account`       | opaque account reference (UUID) — see 1.3                                   |
| `account_name`  | cached display text for the account; never authoritative                    |
| `created`       | ISO-8601 timestamp                                                          |
| `former_labels` | previous labels kept as aliases, each with an expiry — see 1.6              |
| `theme`         | the tenant's face (0.6): `title`, `color_primary`, `color_accent`, `logo`, `logo_type` — see 2.7. Absent means the platform's own look |
| `idp`           | who lets people in (0.7): `kind`, `issuer`, `client_id`, `version`, `label` — see 2.8. Absent means local accounts only. **Never the client secret**. Made by a connector (0.8): `connector`, `space`, and `version_how` — whether that version was read from the server or stated by a human |
| `tenant_admin_may` | (1.7) rights a `server_admin` handed to this tenant's `tenant_admin`, beyond the role: a list of known names: `destinations` (`oaap.net.destinations` 2.7.1), `recipe:<id>@<major>` (1.13) and `content:<type>` (1.41), both 2.13. Absent or empty means the role alone. Only a `server_admin` writes it (`oaap tenant allow|disallow <label> <right>`, or the portal); never for the node's own tenant; each change stands in the tenant's log as `tenant.allow` / `tenant.disallow`. An unknown name is refused, not stored. Travels with the tenant archive like every other field |
| `idp_policy`    | what a first login through that provider becomes (0.7): `first_login`, `default_role`, `group_map`, `self_registration`, `reason`. Absent means `eingang`. Extended in 0.9 by `second_factor` (`off`/`required`) and by `realm` — what the provider's space last ANSWERED about those two switches, with the time it was read (§2.10) |


**Everything internal refers to `id`.** Not to the label, and never to
the name. This is what makes a label change a renaming instead of a
migration (RFC-0022 D4) — and label changes happen, because a label
ends up in hostnames and hostnames end up in public Certificate
Transparency logs.

Instance **data** refers to `id` too, and to the instance's own id
(`oaap.apps.runtime`): it lives at
`tenants/<tenant-id>/instances/<instance-id>/`. That is what makes a
rename a rename rather than a data migration, and it is why 0.3's
frozen short name could be withdrawn — it existed only to keep names
out of paths, and now identities do that job (RFC-0026 §3.2).

Readable **symlinks** lie beside the identities:
`tenants/by-label/<label>` and `tenants/<id>/by-name/<name>`. They are a
convenience for whoever has to read a path at two in the morning, never
something the platform depends on: a filesystem that refuses them
changes nothing about how the node runs.

### 1.2 The default tenant

Every installation has one from the first minute: label `default`, name
empty, created by the installer or by the migration of 1.5. Its `id` is
a **freshly generated UUID per node**, not a well-known constant — two
nodes' default tenants are different tenants, and giving them the same
identifier would invite exactly the merge that RFC-0022 D1 forbids.

The default tenant is **the operator's own**. It cannot be renamed and
cannot be deleted: its label is the absence of a label in every
hostname (2.4), so renaming it would move every existing address on the
node at once.

### 1.3 The account is a reference, not a registry

RFC-0022 Q1 places the account on the central management node. A node
therefore stores an account **UUID plus a cached name** and nothing
else: no members, no delegation, no cross-node write path. On a node
without a management node the account is honestly what it is — a label
on a tenant.

### 1.4 What carries a tenant, and what deliberately does not

Carries a tenant reference:

| Record                                  | Stored or derived | Why                                   |
| --------------------------------------- | ----------------- | ------------------------------------- |
| user account (`oaap.core.identity` 2.2) | stored            | membership is per tenant              |
| app instance (registry)                 | stored            | every instance belongs to exactly one |
| deploy token (RFC-0019)                 | **derived**       | a token is bound to exactly one instance, and the instance already says which tenant it is in |
| creation permit (RFC-0019)              | **stored**        | it is issued *before* the instance exists — there is nothing to derive from |
| backup manifest (`oaap.data.backup`)    | stored            | RFC-0022 D7: backup per tenant        |
| audit entry (1.7)                       | stored            | an entry is filed in the tenant it concerns |
| an instance's data directory            | **stored**        | it outlives the instance, so there is nothing left to derive from |

The distinction is worth the extra column. A tenant reference stored in
two places is a tenant reference that can disagree with itself, and the
day it does, the wrong copy decides who may write into whose instance.
So: **derive wherever something already knows the answer, store only
where nothing does.** The creation permit is one of the two places
where nothing does — which also makes it the place where the tenant
must be chosen deliberately, by the human issuing it.

The other is an instance's **data directory**, and the reason is worth
stating because it is not obvious. Removing an instance keeps its
storage and its configured secrets unless deletion is asked for
explicitly: reinstalling under the same name is how an operator repairs
an app without losing its data, and losing it by default would be the
worse mistake. But instance names are unique per *node* (2.4), so a name
one tenant gives up can be taken by the next — and the data would
travel with the name. Therefore:

> **Data left behind belongs to the tenant it was written for, and no
> other tenant may take it over.** An install into a different tenant
> than the retained data belonged to is refused; the refusal names the
> way out and does *not* name the other tenant (2.4). Deleting the
> retained data is an operator act and is written to the audit log of
> the tenant it belonged to (1.7).

Retained data with **no** tenant recorded (written before this rule
existed) is treated as belonging to nobody: harmless on a node with one
tenant, where there is nothing to cross, and refused on a node with
several, where it is no longer decidable. Nodes stamp what they can on
update, so only directories whose instance was already gone stay
anonymous.

Does **not** carry a tenant, on purpose:

- **Node-level facts** — profiles, external hostname, edge routing,
  store sources, the update channel. They belong to the operator.
- **Fleet keys and the fleet status document** (`oaap.fleet.status`).
  A fleet key answers "what is the state of this *node*". Scoping it to
  a tenant would either shrink it into uselessness or pretend an
  isolation it does not have. The fleet document may name tenant
  *labels* as facts; the key stays the operator's.
- **App manifests.** RFC-0022 non-goal, and the load-bearing one: an
  app must never learn that it lives in a tenant. If it has to know,
  the boundary is in the wrong place — and every app on the platform
  becomes a multi-tenancy project.

### 1.5 Migration of an existing installation

On first run of a node that has no tenant store:

1. create the default account reference and the default tenant (1.2);
2. assign every existing user and every existing app instance to it;
3. assign every existing creation permit to it (deploy tokens need
   nothing — they follow their instance);
4. change nothing else, and say nothing about it.

The step is idempotent and silent when there is nothing to do, like
every other migration step on this platform.

### 1.6 A label may change, and it is an address change

RFC-0022 Q3: a changed label keeps working for a grace period. The old
label is recorded in `former_labels` with an expiry, and for as long as
it has not expired, every hostname derived from it is served exactly
like the new one — same instance, same protection. This reuses the
alias machinery RFC-0018 already gave instances rather than inventing a
second one.

A rename therefore has to say what it costs, in the same voice instance
address removal already uses: **every address of the tenant's instances
changes, certificates for the new names are issued on first contact,
and anything that hard-coded an old address keeps working only until
the grace period ends.** The platform has paid for a silent address
change once already (`hub.bdt.joomp.de`, 2026-08-23); it does not do
that twice.

Expired former labels are removed the next time labels are written out.
The default tenant's label never changes (1.2).

### 1.7 The audit log

RFC-0022 §6, and it is load-bearing, not an accessory: because
`server_admin` may do everything (D5), the record of what they did is
the only thing a customer's trust can rest on. Pretending there is a
technical barrier in front of the operator would be dishonest.

One entry per **state change**, never per read:

| Field     | Meaning                                                          |
| --------- | ---------------------------------------------------------------- |
| `when`    | ISO-8601 UTC                                                     |
| `who`     | the acting username, or `root` for an action taken at the machine |
| `role`    | the authority the action was taken under (`server_admin`, `tenant_admin`, `root`) |
| `action`  | short verb, e.g. `tenant.create`, `user.create`, `instance.install`, `permit.issue` |
| `tenant`  | the tenant `id` the entry is filed in                            |
| `subject` | what was acted on (a username, an instance name, a label)        |
| `result`  | `ok` or `denied`, plus a short reason when denied                |

Recorded at minimum: creating and renaming tenants; creating, changing
and deactivating users; appointing and removing administrators;
installing and removing instances; issuing and revoking deploy tokens
and creation permits.

**And one read (RFC-0038 D2), which is the exception that proves the
rule.** A diagnosis window hands somebody the app's own log — content
the platform neither wrote nor can filter. So the *act of reading* is
recorded, although nothing changed:

| `action`             | filed when                                        |
| -------------------- | ------------------------------------------------- |
| `diagnose.opened`    | a window is opened; `detail` carries its duration |
| `diagnose.closed`    | somebody closes it before its time                |
| `diagnose.expired`   | its time ran out and the platform closed it       |
| `instance.restarted` | an instance's containers were recreated (D4)      |

**And one entry that carries more than its verb (RFC-0037):**
`instance.sideload`, filed when an **uploaded** package is installed
into a production instance — from the portal or from the machine. Its
`detail` MUST name whether the instance was created or updated, the
version, the package's checksum, and **in full** the envelope widenings
that were confirmed. This is the one act where the platform cannot
vouch for the origin of the code (packages are unsigned, RFC-0019), so
the record of who accepted which bytes is what takes the place of that
proof — and it is the customer's record, in the customer's log.

**And the reboot entries (RFC-0069, `oaap.core.updates` 2.7):** a
planned reboot concerns every tenant on the node, so its entries are
filed in **every** tenant's log, with `who` the person whose act they
record or `root` for the minute job's own:

| `action`             | filed when                                                    |
| -------------------- | ------------------------------------------------------------- |
| `reboot.planned`     | a plan is announced; `detail`: time, urgency, reason, source   |
| `reboot.moved`       | the plan's time or urgency changed; `detail` says why          |
| `reboot.override`    | a `critical` plan overrides a protection; `subject` names it   |
| `reboot.cancelled`   | `server_admin` cancelled the stored plan                       |
| `reboot.started`     | the minute job is about to run the reboot                      |
| `reboot.done`        | the first measurement after it; `detail`: the running kernel   |
| `instance.protected` | an instance is protected; `detail`: until when, the reason     |
| `instance.released`  | the protection is released or has expired                      |

The two `instance.*` entries are filed in the instance's own tenant
only.

#### 1.7.1 A node-wide event is one event (1.36, Vorprüfung V12)

An entry filed in every tenant's log because it concerns the whole
node -- today the `reboot.*` entries above -- is still filed in every
tenant's log: each customer reads it in their own record. Every line of
one such event carries two more fields:

| Field   | Meaning                                                          |
| ------- | ---------------------------------------------------------------- |
| `scope` | `node`                                                           |
| `event` | one id for the event, the same in every tenant's line, different for every event |

The readers that see more than one tenant show the event **once**:

- the node's health page has a section *Knotenprotokoll*: every
  node-wide event once, newest first, without a tenant column;
- the operator's view of all tenants' logs shows the lines of one event
  as one row whose tenant reads "alle Mandanten (n)", n the number of
  logs it stands in, at the place of its first line. An event that
  stands in one log only stays as it is.

This is a way of **reading**. The log is not rewritten and no tenant
loses a line. Lines written before 1.36 carry neither field; a reader
MAY take `reboot.*` lines with the same time, action, subject, detail
and `who` as one event. The `instance.*` entries are a tenant's own and
are never folded.

**Never the contents.** The entry says who opened a window on which
instance for how long — it is not a copy of what they saw. The same
reasoning as `instance.export`: that the operator could also take the
log by ssh is a reason this record cannot be complete, not a reason to
leave out the line that can be written.

**An action of a `server_admin` against a tenant is filed in that
tenant's log**, not in a separate operator log. The customer must be
able to see it. A `tenant_admin` reads their own tenant's entries; a
`server_admin` reads all of them.

The log is **append-only** and is never rewritten by the platform. It
is not a security boundary by itself — someone with root on the machine
can edit any file — it is a record, and its value is that it exists and
is shown.

## 2. Interface

### 2.1 Reading

- `oaap tenant list` — the tenants of this node. On a single-tenant
  node it prints the default tenant and one sentence saying that
  tenants are not in use here.
- `oaap tenant show [<label>]` — one tenant with its counts (users,
  instances). Counts, not names: this command is an inventory, not a
  data export.
- `oaap tenant check` — the integrity check of 3.2. Exit code 0 when
  every record resolves, 1 when any does not — and **1 also when a
  store it must check could not be read at all**. "Everything resolves"
  is a claim about records that were looked at; a check that silently
  counts an unreadable store as empty makes that claim about nothing.
  Since 1.5 it also asks every connector this node holds whether the
  client a tenant's provider names, and the clients of 2.9.1, exist and
  are enabled. An absent or disabled client is a finding; a provider
  that could not be asked is named and fails the check for the same
  reason an unreadable store does.
- `oaap tenant log [<label>] [-n <count>]` — the audit log (1.7), newest
  last.

### 2.2 Writing

- `oaap tenant create <label> [--name <text>] [--account <uuid>]
  [--account-name <text>]` — creates a tenant. Before it does, it
  **checks the zone** (2.4) and **says that the label will be public**
  (3.4). Both at the moment of choosing, not in a document.

  **The portal may create a tenant too** (0.4.1), on the tenant page,
  for a `server_admin` and nobody else. It is the same act through a
  second door and MUST produce the same record, run the same label
  rules, say the same two sentences before the act, and file the same
  audit entry — a difference between the doors is a difference in what
  a tenant *is*.

  **The address answers when the command returns** (1.0.1). On a node
  with an external name, both doors write the generated gateway sites
  and reload the gateway AFTER the record and its audit entry exist, so
  `<label>.<node host>` has a site and a certificate without a further
  `external set` or update. A failed reload never undoes the tenant: the
  answer says in one sentence what to run. The output names the address
  and that the certificate takes a few seconds. A node without an
  external name has nothing to publish and says nothing.

  Why this one may leave the machine while a node profile (RFC-0011)
  may not: a new tenant is **empty**. No user, no instance, no permit,
  no address — a reserved word and a place to put things. What it is
  not is reversible (there is no removal, see below), which is why it
  stays `server_admin`'s alone. A `tenant_admin` who could create a
  tenant could create one and appoint themselves in it: a two-step
  path out of their own boundary (2.3 rule 1).
- `oaap tenant rename <label> <new-label> [--grace-days <n>]` — renames
  a tenant, keeps the old label as an alias for the grace period (1.6),
  and names the consequences before doing it.

Deleting a tenant is **not** in this version. A tenant holds users,
instances and their data; deleting it is an export-then-destroy
operation and gets its own round (RFC-0022 security note: a tenant
export is a customer's complete data set in one file).

Creating the first `tenant_admin` of a new tenant is user
administration, not tenant administration: the node operator does it
where users are made (2.3).

### 2.3 Roles

`tenant_admin` is the half RFC-0008 left open. It is an assignable role
like any other, and it means: **administer my own tenant, nothing
else.**

| | `server_admin` | `tenant_admin` |
| --- | --- | --- |
| Node updates, profiles, certificates, store sources | ✔ | ✘ |
| Grant an instance a port that bypasses the gateway (RFC-0015) | ✔ | ✘ |
| Create tenants, appoint the first tenant admin | ✔ | ✘ |
| Users and roles **of their own tenant** | ✔ | ✔ |
| Install and remove app instances **of their own tenant** | ✔ | ✔ |
| Deploy tokens and creation permits **of their own tenant** | ✔ | ✔ |
| Read the audit log **of their own tenant** | ✔ | ✔ |
| See another tenant at all | ✔ | ✘ |

Three rules make the second column safe:

1. **A `tenant_admin` may never grant a role whose authority reaches
   past a tenant** — `server_admin` (the node) and `support` (the
   health surface, which names every instance on the machine) — and may
   never grant `tenant_admin` outside their own tenant. Otherwise the
   role is a two-step path out of its own boundary: create an account,
   give it more reach than you have, sign in as it.
2. **A `tenant_admin` never changes a user of another tenant** — not
   their roles, not their password, not their active flag. A request
   naming such a user answers exactly as it would for a user that does
   not exist (4.8): revealing that a name is taken elsewhere on the node
   is already a leak across the boundary.
3. **A `tenant_admin` acts only in their own tenant**, and the tenant
   is taken from *their own record*, never from the request. A tenant
   supplied by a caller is a tenant a caller has chosen.
4. **A `tenant_admin` may not reach past the gateway.** Granting an
   instance a non-HTTP port (RFC-0015) is refused for them even on
   their **own** instance: such a port is a resource of the host, and
   traffic through it never passes the gateway that enforces the
   boundary in the first place. It is the same line that kept the
   `exposed` node profile on the machine (RFC-0011). The refusal is
   re-checked on the host, not only in the portal.

`server_admin` may do everything (RFC-0022 D5). The counterweight is
1.7, not a restriction. The operating rule that follows — in a
multi-tenant environment `server_admin` is not a working account — is a
rule for humans, and the audit log is what makes it checkable.

### 2.4 Names

An instance of the default tenant keeps the address it has:
`<instance>.<node>` (RFC-0018). An instance of any other tenant answers
under `<instance>.<label>.<node>`, plus one such name per unexpired
former label (1.6).

A two-level name below the node's own name is **a property of the zone,
not of DNS** — a DNS wildcard matches exactly one label, so
`*.example.org` does not cover `a.b.example.org`. The node therefore
**measures** it (it already runs a DNS watchdog) and reports the result
*before* a tenant is created, not after its apps are unreachable. A
failed or impossible check is a warning, not a refusal: a node without
an external hostname has no zone to check, and an operator may be about
to fix their DNS.

Per-instance own hostnames (RFC-0009/RFC-0018) are unaffected: they are
chosen in full and carry no tenant label.

**The tenant itself answers at `<label>.<node>`** (0.5, RFC-0042 T1/T2).
That slot was described by the scheme above and never filled: instances
have always been `<instance>.<label>.<node>`, so the level between them
and the node was empty. It is not an addition to the scheme; it is the
part of it that was missing. The default tenant contributes none — its
label is the absence of a label, so its place IS the node's own address.
Each unexpired former label answers too, for the reason 1.6 already
gives.

What answers there MUST be the platform's own launchpad, scoped to that
tenant — not a second application. A second one would have to re-acquire
the launchpad, the role filter, the visibility-group filter, the tenant
boundary and the session, and a rule that lives in two places eventually
disagrees with itself.

Two requirements come with it, and they are the substance:

- **The host scopes, and it scopes everyone.** A caller reached through
  `<label>.<node>` sees that tenant's apps and no others, a
  `server_admin` included. The node-wide view is one hostname away; a
  page that answers a wider question than the address asked is how an
  operator mistakes whose screen they are looking at.
- **A host naming a tenant this node does not have serves nothing.** Not
  the operator's view, not an empty page that looks like a working one.
  This is 2.5's second rule applied to an address, and it fails closed
  for the same reason.

**A tenant label and a default-tenant instance name are one namespace.**
Both occupy `<x>.<node>`. Creating or renaming either MUST be refused
when the other holds the name, in both directions, with unexpired
former labels and former instance names counting as held. The refusal
says that the name is taken, never by whom — and never which kind of
thing holds it, or the guard would leak what it exists to protect.

**An instance name belongs to a tenant** (RFC-0025). Two customers may
both call an instance `viewer`; what keeps their containers, networks,
directories, deploy tokens and hook addresses apart is a **key**,
composed once and never recomputed:

    key = <slug>-<name>      in a tenant
    key = <name>             in the default tenant

The **slug** is the tenant's **current** label. RFC-0025 froze it so a
rename would not have to move data; RFC-0026 moved the data under an
identity instead (1.1), and once it hangs off an id rather than a name,
freezing bought nothing but drift between what a container is called
and who owns it. So identifiers follow the label again — and a
tenant rename therefore **re-keys that tenant's instances and restarts
them**. That trade is named before it is made, in the rename dialog:
seconds of downtime for an act that is rare, deliberate and warned,
against no drift at all. Nothing moves on disk.

The default tenant's slug is the **empty string**, exactly as its label
is the absence of a label in a hostname (1.2). Everything on a
single-tenant node therefore keeps the key, address and deploy URL it
already had, with no compatibility layer to maintain.

Two things must be free before an instance is created, and checking
only the first is a bug: the **key** on the node, and the **name**
within the tenant. They are not the same question for an instance that
predates this rule, whose key carries no slug. A refusal says that the
name is taken and **not whose it is** — the collision is the fact, the
owner is not.

The address is built from the **name**, never from the key: an instance
keyed `cls-viewer` answers at `viewer.cls.<node>`. The key exists so
identifiers do not collide; the address does not need it, because the
label already says which tenant this is.

**Both names may change** (RFC-0026). A tenant label and an instance
name are renameable, and the addresses follow. What that costs is one
restart of the affected apps; what it does not cost is a data move.
Each rename keeps the previous spelling answering for a grace period
— the address **and** the deploy address — because a name that was
published is a name somebody wrote down. The deploy address also
accepts the instance's **identity**, which never changes at all: an
agent given that form need never be told about a rename.

### 2.7 The face of a tenant (0.6, RFC-0042 T3)

A tenant MAY choose how its place looks. What it may choose is a closed
set, and the closedness is the requirement:

| Field | Meaning |
| --- | --- |
| `title` | the tenant's **public** name, shown in the header and the tab |
| `color_primary` | the colour that carries the brand |
| `color_accent` | the second colour, for states and emphasis |
| `logo` | a picture, stored as content (`oaap.data.files`) |

**No stylesheet, no custom fonts, no per-tenant templates.** A tenant
that can ship CSS can move, hide or fake any control on a page the
platform is responsible for. Four values cannot. An implementation MUST
therefore turn these into *values* — a set of variable assignments and
nothing else — and MUST refuse a colour that is not a plain six-digit
hex value, because a value that can carry a semicolon is not a value.

**`title` is not `name`.** They are two fields on purpose. The `name` of
1.1 is the Klarname, asked for on a page that promises it stays inside
the house; the title appears on the login page, which by definition
requires no login. An implementation MUST NOT use `name` as a fallback
for a missing title. It falls back to the **label**, which is public by
construction — it is in the hostname and therefore in the certificate
transparency log (3.4).

**The logo is content, and it becomes public.** It MUST be stored
through `oaap.data.files`, addressed by its hash, under the tenant that
owns it — so it is in the node backup, in the tenant archive and in the
rehearsal, and so one tenant's picture is not addressable from
another's. Serving it is a different question: a login page has no
session, so the bytes MUST also be reachable on a route that needs
none. An implementation that copies them to such a place MUST treat
that copy as **derived** — rebuilt from the store after an update, a
rename and a restore, and never the thing an archive carries. Putting a
picture on a page anyone can open makes it public; a copy in a public
directory says so, rather than implying it.

**Removing a logo removes the reference, not the bytes.** The byte
layer has no delete in `oaap.data.files` 0.1, deliberately — content is
removed because a *document* may be removed, and that is
`oaap.data.documents`. So clearing a logo MUST drop the reference and
the served copy, and the content stays in the tenant's store until that
capability exists. An implementation MUST NOT pretend otherwise: a
tenant told their picture is gone, whose bytes are still on the node,
has been told something false.

**The type is decided by the content, never by the file name**, and an
implementation MUST refuse SVG. The picture is served from the
platform's own origin, and an image that can carry script sits there
beside every user's session. This is not a judgement about the operator
who uploads it; it is about what the file becomes once it is a URL
under the platform's own name.

Two rules a face may not break:

- **Node-wide power keeps the platform's own chrome.** A caller holding
  a node-wide role (2.3) sees the platform's colours on every address,
  including a customer's. An operator must be able to tell by looking
  that they are on a page where they can act on the whole node; a themed
  node administration is a page that can be mistaken for a customer's.
  They still see **whose** place they are on, and that they are looking
  at it as the operator.
- **A face may not claim to be another tenant or the platform.** The
  title and the picture are freely chosen; the **address** is not — it
  is built from the label, which is unique on the node. The address
  therefore stands beside the face on every page the face applies to,
  not as decoration but as an anchor, and the platform's own name does
  not leave the page.

**Legibility is the platform's, the hue is the tenant's.** Two colours
cannot break a layout, but they can make text vanish into its own
background. An implementation MUST derive the contrasting values itself
rather than serving a chosen colour into a role it cannot fill — a light
header gets dark writing on it, and a pale brand colour is deepened
where it has to be read as text on white.

Who may set it: a `tenant_admin` for **their own** tenant, and a
`server_admin` for any (2.3). A request naming a tenant MUST NOT be
believed on its own; the target is computed from the caller's role and
their own tenant, wherever the request arrives. The default tenant has
no face of its own: its place is the node's address, and a node that
could disguise its own address is the impersonation this section
forbids.

### 2.8 Who lets people in (0.7, RFC-0041)

A tenant MAY name an **external identity provider**. The provider
answers *who somebody is*; the platform keeps answering *what they may
do*. The first kind is OIDC.

**The provider object is a URL.** `kind`, `issuer`, `client_id`, the
provider `version` it was built against, and a `label` for the button.
Nothing in it says whether the server runs on this node, on another, or
at the customer — and an implementation MUST NOT introduce a field that
does. That one property is what makes a tenant's later move to its own
node an edit rather than a project.

**The client secret is NOT part of this record.** This file is
world-readable on the node and travels in a tenant archive, and a
secret in a backup is a secret in every copy of that backup. It MUST be
held separately, readable only by the component that performs the
login, and MUST NOT be reachable by an app or by any surface that
renders it.

**The channel is the authentication of the issuer.** An implementation
that obtains the identity token over the back channel MAY rely on
transport validation in place of verifying the token signature (OIDC
Core 3.1.3.7) — and then the transport is not a hardening option, it is
the only thing that proves who answered. An `http` issuer that is
reachable from the internet MUST therefore be refused. (A signature
check would not rescue such a setup: a key document fetched over the
same plain channel is as forgeable as the token it would verify.)

**The binding is a platform rule and is not configurable.** A login
coming in through a provider is matched to a local record on
`(provider, subject, tenant)` and on **nothing else**. Matching by
e-mail address is account takeover by collision; matching by username
is the same with extra steps. The tenant is part of the key, not a
consequence of it: the same human arriving in two tenants is two
principals (RFC-0022 D3), and two tenants naming one realm MUST produce
two records.

**A name a provider suggests is a suggestion.** If it is taken, the
implementation MUST create a distinct name rather than adopt the record
that holds it.

**Breaking a binding does not create a way back.** An implementation
MUST make the consequence explicit: after a binding is removed, the
same person signing in through the provider is a **new** record with
the tenant's first-login rights, because a binding is the only thing
that says who somebody is. A record left without a binding and without
a local credential is a record with rights and no way in; an
implementation SHOULD deactivate it and MUST NOT describe the removal
as something that can simply be re-established.

**No login through a provider ever falls back to a local password**,
and no record a provider created has one. An implementation MUST say
this in code rather than rely on what a hashing library does with an
empty value.

**The local NAME of a provider-made account carries the tenant's label**
(1.0.2). User names are unique across the whole node, and the provider's
suggestion (`preferred_username`) is the same word in every customer's
realm; numbering the second one (`max-2`) gave a name nobody chose and
told customer B that customer A has a `max`. A first login in any tenant
except the default one therefore creates `<label>.<suggestion>` (a label
has no dot, so this can never be another tenant's plain suggestion),
shortened to fit the 40-character limit, and numbered only when that name
is taken — which can then only be inside the same tenant. The default
tenant keeps plain names, and **no existing account is renamed**. The
name is a name (RFC-0040): after a tenant rename the old label stays on
the names it gave, and what anything anchors on is the record's id. The
log entry of the first login names the account.

**What a first login BECOMES is the tenant's**, because a club that
administers its own realm needs something different from a customer
whose people the operator admits by hand:

| `first_login` | Meaning |
| --- | --- |
| `eingang` | an identity and no rights. **The default.** |
| `role` | the tenant's `default_role` is granted |
| `groups` | as `role`, plus realm groups mapped onto visibility groups by an explicit local mapping |

**No claim of a provider ever becomes a role.** A realm group MAY be
mapped onto a visibility group (RFC-0007) through a mapping the
operator wrote; an unmapped group grants nothing, so a tenant cannot
widen its own rights by inventing a group. The roles an
implementation may grant at a first login MUST be an **allow**-list,
not a deny-list, and it MUST NOT contain node-wide roles or
`tenant_admin`: a door that opens on somebody else's assertion must not
be able to open the node or the whole tenant.

**Only `server_admin` may move these switches** (`first_login`,
`default_role`, the mapping, self-registration). A `tenant_admin` SEES
them and cannot change them, and seeing is not a courtesy: it is what
makes "only the operator changes this" honest instead of merely quiet.
The reason is the shared node — a tenant that could open itself would
be opening a door on a machine carrying other customers, and the
operator would learn about it afterwards. Every change is an entry in
**that tenant's** log (1.7).

**The portal is a second door for the operator, and a narrower one**
(1.27). It offers the two plain answers — `eingang`, or `role` with one
role from the allow-list — and nothing that needs a mapping or a
reason; those stay where the reason is typed. The host judges the
request again (`server_admin` only) and writes through the same
function as the command line, so both doors log the same entry.
**Before the portal grants a role it reads the provider's space at
once**, and refuses when that read fails, when it could not list the
brokers, or when any door is open (§2.10.1: self-registration or an
open broker). The portal has no field for a reason on purpose: the
dangerous pair is set deliberately or not at all. Setting `eingang`
is always allowed; it takes rights away and opens nothing. A change
applies to the next first login and grants nothing to anybody already
waiting.

**`role`/`groups` together with self-registration MUST be refused**
unless it is set deliberately with a reason, and the reason goes into
the log. Separately each is defensible; together they hand rights to
anyone who can reach the registration page, and nothing else in the
system would notice.

**A second factor is recorded, never claimed.** The provider decides
whether a login needs one; the platform only learns that the login
succeeded. An implementation MUST record what was asserted (`amr`/
`acr`) so an audit entry can say it, and MUST NOT present that as
enforcement of its own.

#### 2.8.1 A platform role per realm group (1.9, RFC-0091 §2)

The sentence "no claim of a provider ever becomes a role" stays true:
the claim still does not. What 1.9 adds is a **mapping the operator
writes** — `role_map`, realm group path → platform role — and it is the
operator's line that becomes the role.

- **Allowed roles: `guest`, `partner`, `user`.** Nothing else, because
  the tenant's own realm administrator can move people between groups;
  a mapping to `keyuser` or `admin` would let them make administrators
  of the platform. An implementation MUST refuse any other value.
- **Only `server_admin` writes it**, judged with the rest of the policy,
  filed in the tenant's log. A `role_map` counts as a granting policy
  for the refusal of §2.8 and §2.10.1: with an open door it needs a
  reason.
- **At every provider login** the person's asserted groups are looked
  up in the mapping. A mapped role the person lacks is added and its
  origin recorded (which group gave it); a role that came from the
  mapping and whose group is no longer asserted, or no longer mapped,
  is ended. **A role given by a person is never added, ended or
  re-labelled by the sync** — when a person already holds a role by
  hand, the mapping does not claim it. Every change is an entry in the
  tenant's log.
- An unmapped group grants nothing; matching is by path, as the token
  carries paths. A person left with no role stays, bound and visible,
  without rights. Sessions already open keep their roles until the next
  request reads the record again.

### 2.9 Making that provider, not only naming it (0.8, RFC-0041 K3)

A node MAY hold **connectors**: a product, an address and a credential
with which the platform creates the space (a Keycloak realm) and the
client a tenant's provider object then names. This is a capability of
the **node**, not of a tenant — one identity server usually carries
every tenant on the machine, and a credential that can create spaces
belongs to the operator.

A connector is **four verbs and no more**: state the product's version,
make the space, make the client, and spell the issuer. An
implementation MUST declare what it cannot yet do rather than omit it,
so that a missing capability is visible before it is needed.

**Managing is not owning.** An implementation MUST NOT delete anything
at a provider — not a space, not a client, not a person. A space it
did not create MUST remain usable and MUST be taken as it is. A client
it finds MAY be extended by the addresses this node needs and MUST NOT
otherwise be changed. Removing a tenant, or forgetting a connector,
MUST NOT touch anything at the provider: the people in a club's space
are the club's, not the platform's. This rule SHOULD sit on the path
every call takes rather than in the absence of a call, because absence
is not enforceable.

**Claims (1.14, RFC-0109 section 12).** A connector MAY declare the verb
`claims`: inside a space that already exists it ADDS, each only when
missing, the attribute the platform propagates (`sap_user` or
`sap_user_<x>`, editable by administrators only -- the property
`oaap.net.destinations` 2.9.6 reads before it trusts a claim), a client
scope that puts that attribute into the ID token under the same name, and
that scope among the default scopes of the client the tenant's provider
object names. An attribute the person may edit, or a scope of that name
that does not carry the attribute, is a conflict and is not changed. The
verb never removes and never touches a person.

**Nothing is half-made.** The version MUST be checked before anything
is created, and a refusal MUST name the call, both versions and the way
forward. An implementation that cannot complete an operation MUST stop
at the first answer it does not understand and MUST NOT leave a space
behind in a state nobody asked for.

**"Not ours" is not "not there."** An answer that refuses access to a
space MUST NOT be read as the space being absent. On a shared server
that space is another customer, and creating over it is the one outcome
this whole section exists to prevent. The sentence saying so MUST be
given at **every** call it can arrive at, not only at the first.

**The credential obeys the channel rule of 2.8**, and for a stronger
reason: it can create spaces. It MUST be held where only the component
that uses it can read it, and — unlike the client secret of 2.8 — that
is **not** the component that performs logins. A service that completes
logins has no business holding a credential that creates spaces.

**Where a pinned version cannot be read, it is stated and said to be
stated.** An implementation SHOULD read the product's version and
refuse one it was not built against. Where the product will not state
its version to a credential as narrow as this section requires, the
implementation MUST NOT proceed silently: a human states the version,
and every surface that prints the number MUST say that it was stated
and not read. A stated version MUST NEVER override one the server
actually gave.

> This last rule is not a relaxation but the residue of a measurement.
> At Keycloak 26.7.4 the version lives at an endpoint that returns a
> trimmed document to any credential that is not a full server
> administrator — which is exactly the credential this section asks
> for. "The version is checkable" and "the credential is narrow" cannot
> both be had there, and what is kept is the substance: nothing is
> created against a version nobody has checked.

#### 2.9.1 The clients of an MCP gateway (1.5, RFC-0073 stage 3)

A connector MAY make the two clients a gateway instance needs
(`mcp_sources: {read: true}`, `oaap.apps.runtime` 2.32.2): one through
which persons sign in, and one with which the gateway exchanges their
token for one addressed to the platform (procedure I,
`oaap.ai.mcp-gateway` §3.7). Only **on request** — a command or a
button, never at install: installing an app does not change somebody
else's server.

- **Who may ask** (1.11, L4): the operator (`server_admin`, or the
  command at the node), and the `tenant_admin` of the instance's tenant
  through the portal. The request names only the instance and on/off;
  the connector is the one that made the tenant's space, the space is the
  tenant's, the client names follow from the instance -- so asking is not
  holding the credential, which stays the operator's (2.9). The host asks
  role and tenant again; anybody else is refused and the refusal is
  written to the tenant's log.

- **In the space of the instance's tenant, made by this connector.** The
  tenant's provider MUST have been made through the same connector (2.9);
  a provider named by hand gets its clients by hand. The space is not
  created here, and the tenant's own client — the target of the exchange
  — MUST exist; otherwise the request is refused with a sentence and
  nothing is written.
- **`oaap-mcp-<instance>`**: confidential; no browser flow, no password
  grant, no service account; the product's standard token exchange
  enabled; an audience mapper that puts the tenant's client into the
  access token.
- **`oaap-mcp-<instance>-login`**: public; authorization code with PKCE
  (`S256`) and nothing else; redirect only to
  `http://localhost:33418/callback`; an audience mapper that puts the
  gateway's client into the access token.
- **The rules of 2.9 hold.** The version first, the plan printed
  beforehand, a dry run calls nothing, nothing deletes. A client found
  under one of these names is taken if it is of the expected kind
  (confidential or public); it MAY be enabled again and given the exchange
  switch, the redirect and the audience mapper, and nothing else about it
  changes. One of the other kind is refused: it is somebody else's.
- **What is handed on**: the issuer, both client ids, the secret of the
  confidential client and the id of the tenant's client, as platform
  variables of the instance (`oaap.apps.runtime` 2.32.2). The record says
  which connector, which space, which clients, when and by whom, and the
  tenant's log has one line.
- **Disabled, never deleted.** Switching it off, and removing the
  instance, sets both clients to disabled. This is the one change beyond
  extending that 2.9 allows on a client, and only on the clients made
  under these names for this instance. A provider that cannot be reached
  at removal does not stop the removal; the operator is told which two
  clients to disable by hand.

#### 2.9.2 The client of an app (1.10, RFC-0091 stage 3)

Some apps must authenticate clients that are not browsers themselves —
Forgejo answers `git push` over HTTPS with its own tokens — and cannot
sit behind the portal login. Such an app MAY declare
`identity.oidc_client` (manifest 0.16, `oaap.apps.runtime` 2.35); a
connector then MAY make it **one** client in the space of its tenant.
The app signs persons in through the realm's login page, never its own:
it is a reasoned exception to "apps never build a login" (RFC-0040 §6)
in the same way the `public` route is.

- **On an operator's request** (`oaap idp app`), never at install —
  the rule of 2.9.1. Install names the command when the tenant's
  provider was made by a connector. Since 1.29 the same request comes
  from the portal's card *Anmeldung über den Realm* (the `server_admin`
  or the `tenant_admin` of the instance's tenant -- the request chooses
  nothing but on/off, `oaap.core.portal` 2.20) and from a tenant build:
  the profile step **`idp.app`** with the one argument `name` (the
  instance this build installed). Present when the instance's record
  names a client that is not off; a rollback leaves the client, which is
  disabled with the instance's removal, never deleted.
- **A step's `when`** (1.29) is one bool parameter or a **list** of up to
  four, which must ALL be ticked: an app that needs the realm runs only
  with `["with_wiki", "with_realm"]`. An older node refuses a list as
  "not text", so a profile using it says the reference version it needs.
- **In the space of the instance's tenant, made by this connector**, as
  in 2.9.1: a provider named by hand gets no client from OAAP, the space
  is not created here, the tenant's own client is not touched. A
  rehearsal (RFC-0030) gets no client.
- **`oaap-app-<instance>`**: confidential; authorization code flow and
  nothing else — no implicit flow, no password grant, no service
  account; redirect URIs are every declared path under every public name
  of the instance (canonical name, aliases, automatic node addresses),
  always `https://`, because that is what the browser sees also behind
  an edge. With `groups_claim: true` the client carries the same group
  mapper as the tenant's own client (full paths, claim `groups`).
- **The rules of 2.9 hold.** The version first, the plan printed
  beforehand, a dry run calls nothing, nothing deletes. A client found
  under that name is taken if it is confidential; it MAY be enabled
  again and given missing redirect URIs and the group mapper, and
  nothing else about it changes. A public client under that name is
  refused. A redirect URI is added, **never taken away**: a name the
  instance no longer carries stays until somebody removes it in the
  product, a new name needs the command again.
- **What is handed on**: the issuer, the client id and its secret, as
  platform variables of the instance (`oaap.apps.runtime` 2.35). The app
  never receives a credential that can change the realm. The record says
  which connector, which space, which client and redirect URIs, when and
  by whom; the tenant's log has one line (`app.idp`).
- **Disabled, never deleted** — on `--off`, at removal, and at a
  redeploy whose manifest no longer declares the client. A provider that
  cannot be reached at removal does not stop the removal; the operator
  is told which client to disable by hand.
- **Roles inside the app are the app's.** What the app makes of the
  `groups` claim (Forgejo: site administrator, restricted user) is its
  own business and grants no platform role (RFC-0045's territory); K4
  is about OAAP's roles.

### 2.10 The switches inside that space (0.9, RFC-0041 K7)

Two of a tenant's settings do not live in this record at all. Who may
**register themselves**, and whether a **second factor** is asked for,
are settings of the provider's space: the registration page is the
realm's page, and the second factor is checked by the realm. K7 puts
both in v1, and this section is about the one difficulty that follows.

**A switch that exists in two places has two truths.** An
implementation MAY move these switches through a connector (§2.9), and
if it does it MUST record **what the space answered afterwards**, never
what it asked for. The write is followed by a read, and the read is
what is written down. Where the space answers something other than
what it was told, the operation MUST fail loudly **and** the record
MUST be set to what the space actually says: a record that is more
wrong than before is the one outcome a failure must not produce.

**An instruction that did not take does not become an intention.** The
record keeps both halves — what somebody chose, and what the space
last said — and an implementation MUST show where they differ rather
than resolve the difference silently. A read alone MUST NOT change the
chosen half; a read that adopted the space's value would erase the
disagreement in the act of discovering it.

**The open half decides.** Every rule that exists because
self-registration is dangerous MUST be evaluated against whichever
half is open. In particular the refusal of §2.8 — `role`/`groups`
together with self-registration, unless set deliberately with a reason
— MUST apply when the SPACE has it switched on, whatever this record
says, and the refusal SHOULD name which half that was.

**OAAP does not enforce a second factor and MUST NOT appear to.** The
realm decides; a login that arrives has already been let through. What
an implementation MUST do is record what the provider **named** about
it, and, where the space is supposed to require one and none was
named, say so in that tenant's log. It MUST NOT refuse the login on
that ground: refusing an authentication it did not perform, on the
strength of a claim it cannot verify, is worse than recording the
fact.

> What counts as "named" is a reading of the assertion's **methods**,
> not of its assurance level. Measured at Keycloak 26.7.4 on
> 2026-09-23: an ordinary password login answers `acr=1`, so a
> provider is never silent and a rule waiting for silence never fires.
> An assurance level's meaning is set inside the realm, and a platform
> that read it as evidence would be judging somebody else's number.

**A switch whose reach is smaller than its name says so once, out
loud.** Where the product applies a setting only to people who arrive
after it, an implementation MUST say that when the switch is moved.
Measured at Keycloak 26.7.4: a newly registered member is asked to set
up a second factor and a member who was already there is not.

#### 2.10.1 Other doors: brokers (1.8, RFC-0091 §3)

The registration page is not the only way into a realm. A **broker** —
another identity provider the realm trusts (Google, Microsoft Entra, a
partner's own OIDC or SAML provider) — lets in whoever that provider
lets in, and a first login through it is a first login like any other.

**Read, never written.** An implementation that reads the switches of
§2.10 SHOULD read the space's brokers with them and MUST NOT create,
change or remove one: adding a door to a tenant on a shared node is the
operator's act in the provider's console. A broker list that could not
be read MUST be recorded as **unknown**, never as empty, and the
switches read alongside it are recorded all the same.

**Open or closed, in one place.** A broker is **closed** when its own
population is limited — a domain (Google `hostedDomain`), one directory
(an Entra tenant id, not `common`, `organizations` or `consumers`) — or
when the operator has acknowledged it as closed **with a reason**. A
switched-off broker is no door. Every other broker is **open**, and a
broker whose population cannot be read from its configuration counts as
open until acknowledged. "Closed" says who can arrive, not that they
are welcome; the first-login policy decides that.

**Every open door counts.** The refusal of §2.8 — `role`/`groups`
without a reason — MUST apply to an open broker exactly as to an open
registration page, and SHOULD name the broker. Acknowledging a broker
as closed, and withdrawing that acknowledgement, are changes of the
policy: only `server_admin`, judged against the policy as it will be,
filed in the tenant's log.

**A door that opens later is said.** An implementation SHOULD read the
space regularly (the reference: once a day). A broker that is open now
and was not open at the last reading MUST be filed in the tenant's log
and SHOULD be notified (`oaap.core.notifications`, `idp.door`); where
the policy grants a role with no reason recorded, the disagreement MUST
be shown beside the policy like the ones of §2.10.

**Settings that undermine the binding are warned.** A broker that
trusts the e-mail address it is handed, or a first-login flow other
than the product's default, SHOULD be shown as a warning: OAAP binds to
the realm's subject, and a realm that merges a foreign account into an
existing person by e-mail has done the takeover before OAAP sees
anything.

### 2.11 Leaving this node (1.0, RFC-0041 K6)

`oaap.data.backup` 2.1.1 produces a tenant archive and deliberately
does **not** promise to restore one into a running node. This section
is the complement, not the reversal: an implementation MAY adopt a
tenant archive into a node that is **empty for that tenant**, and it
MUST NOT merge one into a node that is not.

**"Empty" is looked for, not assumed.** Before anything is written,
the implementation MUST look on this node for every name the archive
carries — the tenant id, the label, every **former** label, every
instance name, every published port, every user name — and MUST refuse
naming each collision it found. A node that is not empty enough gets a
list a person can act on, not a sentence about merging.

**Nothing writes before that looking is done.** An adoption that
discovered a taken port halfway through would leave a tenant that can
neither be finished nor undone.

**The archive carries the tenant's own record.** A format that carried
a tenant's data but not its label, its face, its first-login policy
and its provider cannot be adopted, and an implementation MUST refuse
such an archive rather than adopt it with those silently missing. The
**client secret** MUST still not be in the archive (§3): a secret in a
backup is a secret in every copy of that backup.

**The provider that arrives is carried, not in force.** Its issuer is
the address of the node this tenant is LEAVING, and the secret that
would let this node use it is deliberately absent. The implementation
MUST keep it visible and MUST NOT let anything authenticate through
it. A record claiming a tenant signs in somewhere it cannot is the
same fault as §2.10's: a sentence a reader believes with nothing
behind it.

**The binding's other half moves with the node.** §2.8 binds a person
to `(provider, subject, tenant)`. A move preserves the **subject** —
measured — and changes the **issuer**, because the issuer is the
address of a node and the node is what moved. An implementation MUST
therefore re-point the bindings of an adopted tenant when the carried
provider is replaced, keeping each subject untouched, and MUST record
that it did.

> This is permitted in exactly two situations. (1) The tenant carries a
> provider from an adoption, and a new one replaces it. Then the
> platform knows both halves of the key from its own record. (2) Since
> 1.6 (RFC-0073 T6): the issuer changed and it is **the same space** —
> the same connector provisioned it under the same name, and the
> provider's own id of the space is the one recorded when it was
> provisioned. The id survives a new address and does not survive
> deleting and making the space again, which is why it, and not the
> name, is the proof. A provider recorded without that id MAY be
> proven person by person instead: only a subject the connector finds
> in that space by its id is re-pointed, and a credential that may not
> look re-points nobody. Every other issuer change still voids the
> bindings — nobody promised that a different authority's subjects
> name the same people, and re-pointing them would bind a club's
> members to whoever holds those subjects elsewhere.

**Exporting the space is a separate act, and the file is a secret.**
Where an implementation offers it (§2.9's connector, the `export`
verb), the file MUST be written `0600`, never inside the platform's
own data directory, never over an existing file, and never served to
a browser as an ordinary download. It carries the OIDC client secret
and every member's password hash.

**An export is judged by what is in it.** The implementation MUST ask
the space how many people it holds **before** the file exists, count
the file afterwards, and discard the file when the two differ.

> Measured at Keycloak 26.7.4 on 2026-09-23, because this rule is not
> obvious: of three doors to a realm export, two write a file that
> looks correct and contains **no people at all**, and neither
> reports an error. The admin API's own export answers 200 and omits
> every user; the product's export tool, run beside the serving
> container, finds no database configuration there, falls back to its
> built-in empty one and writes a flawless export of a realm nobody
> has ever used. A move built on either would be found out by the
> club's members.

**The other side is not touched.** Adopting a tenant does not reach
onto the node it came from, and nothing deletes there. An
implementation SHOULD say so: until a person lets go on the old node,
the tenant exists twice.

### 2.12 Closed egress (1.1, RFC-0068)

A tenant is **open** (default) or **closed**. A closed tenant's instances start no
connection of their own: not to the internet, not to the LAN, not to the node. The
mechanism is in `oaap.apps.runtime` 2.27.

- **The record** is `egress` on the tenant: `closed`, `since`, `by`, and `reason` once it
  was opened again. It travels with the tenant's archive (2.11), so an adopted tenant
  stays closed.
- **An exception** names one instance and carries a reason (`egress_exception` on the
  instance). A redeploy keeps it. A record without a reason is no exception. A rehearsal
  holds a copy of the production data: it is closed whatever its source is, and it has no
  exception.
- **Nothing in a manifest** changes any of this.

| Act | Who |
|---|---|
| Close | `tenant_admin`, `server_admin` |
| Open, except an instance, end an exception, allow a destination or take that back (`oaap.net.destinations` 2.10) | `server_admin`; opening, excepting and allowing need a reason |
| Read the page | both |

Each act is in the tenant log, and so is a fault the platform acted on:
`egress.close`, `egress.open`, `egress.exception`, `egress.exception-ended`,
`egress.fault-stopped`, `egress.rule-missing`, `egress.destination-allowed`,
`egress.destination-disallowed`.

```
oaap tenant egress <label>                                  # the page
oaap tenant egress <label> --close [--yes]
oaap tenant egress <label> --open --reason "..." [--yes]
oaap tenant egress <label> --except-instance <instance> --reason "..." [--yes]
oaap tenant egress <label> --end-exception <instance> [--yes]
oaap tenant egress <label> --allow-destination <name> --reason "..."
oaap tenant egress <label> --disallow-destination <name>
```

Without `--yes` an act names the instances it stops and changes nothing; closing also names
each binding to settle first.

**The portal's door (1.2, RFC-0068 stage 4).** The portal page "Abfluss" shows the same
page to a `tenant_admin` for their own tenant and to a `server_admin` for any, and carries
the same acts. Each is one request through the spool (`action: egress`). The worker takes
role and tenant from the actor's own record and calls the functions the command line calls,
so the table above holds at both doors. A `tenant_admin` who names another tenant, or one
that does not exist, gets the same answer. A refusal is in the tenant log of the tenant it
was meant for, with the person. Before the button to close, the page names what has to be
settled first, in the words of the refusal. Acts that stop instances need a confirmation.
The node writes the page's facts on its minute timer and after each act. They hold no
credential.

**The page** reads each line from its source at that moment: exceptions; allowed
destinations with who is bound; links to another tenant or to an open instance; public routes; remote access; AI;
backups and what this node can see of copies leaving it; faults. It ends with what the
rule does not do: a person can copy out what they can read, a public route serves what
the app serves, a cooperating instance can pass data on, an off-site backup leaves the
node, and the gateway cannot tell what a request carries.

### 2.13 Setup recipes (1.12, RFC-0109)

A **profile** (RFC-0055) builds a NEW tenant; on an existing one its first
step meets the tenant as a conflict. A **recipe** does a few of the same
steps in a tenant that already exists -- the settings a build would have
made for apps that were installed by hand.

- **Format** `oaap.tenant-recipe/1`: `id`, `version`, `title`,
  `description`, `needs`, `params`, `steps`; any other field is refused.
- **Steps**: `app.config`, `destination.ensure`, `app.setup`, `manual`,
  `backup.check` -- never `tenant.create`, `tenant.face`, `tenant.policy`,
  `address.*`, `idp.*`, `authz.setup`. An app is installed only through a
  need with `install: true`, never by a step.
- **Needs** name apps (`{"app": "<catalogue id>"}`). Each need `n` becomes
  two values the node sets: `{n}`, the instance's name in the tenant, and
  `{n_key}`, its key on the node; `{tenant}` is the tenant's label. The
  instance is one of **this tenant's** instances of that app -- given by
  name or key, or pre-selected when there is exactly one. Anything else is
  refused, including an instance of another tenant named by its key. A
  missing app stops the recipe unless the need says `install: true`.
  A need may say **`min_version`** (`x.y.z`, 1.25): an instance of an older
  (or unknown) version does not meet it -- one sentence, "erst die App
  aktualisieren", nothing runs; an instance the recipe would install is not
  judged.
  A need may say **`or_destination: {need, name}`** (1.35): when the tenant
  has no instance of the need's app, the need is met by the instance chosen
  for the named other need if that instance has the destination need `name`
  bound to a destination that exists -- the chat that reaches its models
  through its destination `ki` instead of an AI gateway in the tenant. The
  need's value and key are then empty; no step may name them, a `setup_item`
  of that need takes the value as given, a `light` from it falls back to its
  default. An instance of the app, when there is one, is still preferred.
  Not together with `install`. Neither way met: one sentence naming both.
- **Preview**: every step's check (the setup doors answer their dry run)
  as present / absent / conflict. A **run** is preceded by the same
  preview; a conflict or a step that cannot be read stops it before
  anything happens, and no run is recorded.
- **Runs** are build states with id `r-<time>-<label>` and `kind: recipe`
  in their own folder; one open run per tenant; two runs in the same
  second get distinct ids. Undo removes what THAT run made, in reverse;
  what an app keeps by its own rule stays.
- **Log**: `tenant.recipe.step|done|rollback` in the default tenant's log
  and the tenant's own.
- **Who**: `server_admin` (CLI as root: `oaap tenant recipe list |
  preview | run | runs | show | continue | confirm | rollback`; portal
  page *Einrichten* at a tenant's place, `oaap.core.portal`), and since
  1.13 the `tenant_admin` of a tenant the recipe is **released** for.
- **Values from an app (1.13).** A parameter of kind `setup_item`
  (`need`, `item_kind`) is chosen from the list the need's instance gives
  through its setup door, `GET ?kind=<item_kind>` without `id` →
  `{"v": 1, "kind", "items": [{"id", "title", "light"?, "light_min"?}]}`
  -- ids, short titles and lights, never a credential, a key or an
  address. A given id must be in the list; without one, the default when
  listed, else the only item, else the person must choose. An app that
  answers no list (an older version) leaves the typed value or the
  default standing, and the preview says so. A parameter of kind `light`
  with `from: <setup_item>` takes the chosen item's `light` (the worst it
  can reach) unless one is given; a light stricter than the item's
  `light_min` is refused, because a chat could never use the item.
- **Release (1.13).** The operator releases a recipe for ONE tenant:
  `recipe:<id>@<major>` in the tenant record's `tenant_admin_may` (1.7),
  set with `oaap tenant allow <label> recipe:<id>[@<major>]` or on the
  portal page *Aufbau*; without a major, the recipe's current one. A new
  major version needs a new release. Releasing and taking back are the
  `server_admin`'s alone and go into the tenant's log
  (`tenant.recipe.release|unrelease`). There is no release in the
  node's own tenant.
- **The tenant_admin (1.13).** Runs a recipe released for **their own**
  tenant (judged by the tenant id of their record, never by the request)
  when every **filled** step is inside the scope: `app.setup` on an
  instance of this tenant, `app.config` with a key the instance's
  manifest declares as not secret (an undeclared key counts as secret),
  `destination.ensure` with `auth: none`, `manual`, `backup.check`,
  `app.install` through a need. A step outside refuses the whole recipe
  before the preview, naming the step. Continue and confirm need the
  release and the scope again; undo needs only the own tenant (a
  withdrawn release does not keep a tenant from removing what a run made)
  and never removes instances. The release is the operator's permission
  for exactly that recipe's steps.
- **Steps inside a realm and with the person (1.14, RFC-0109 section 12).**
  - `idp.claim` (`claim`: `sap_user` or `sap_user_<x>`, `scope`, default
    `sap`) works inside the realm the tenant ALREADY has, through the
    connector that made it (verb `claims`, 2.9): the
    attribute (only administrators may edit it), a client scope with a
    mapper that puts it into the ID token, that scope among the platform
    client's default scopes. Each part is only ADDED; one that is there
    and differs is a conflict; nothing is ever removed, so an undo leaves
    the realm as it is. A realm not made by a connector of this node is a
    conflict with the sentence that a human sets it in the console.
  - `manual` with `done_when: server.compared` (`target`): the node reads
    the target's server certificate and shows its SHA-256; the step is
    confirmed WITH the fingerprint the human compared, which must equal
    the one offered; it is present while the target still presents it.
    A destination of the tenant already pinned to it at that target makes
    it present at once.
  - `destination.ensure` with `auth: principal_propagation` names such an
    EARLIER step in `pin_step` (same `target`) and is pinned to exactly
    the confirmed fingerprint; optional `claim`, `name_check` (`sap`),
    `check_path`. Never a fingerprint in a recipe or profile. It binds
    the instance WITHOUT carrying the person.
  - `manual` with `done_when: destination.check` (`destination`): the
    chain test of `oaap.net.destinations` (RFC-0096); waiting, it names
    the link that breaks.
  - `destination.bind` (`name`, `destination`, `need`, `propagate`
    `"true"`/`"false"`): a step of its own, so the person is carried only
    after the chain test held; undo of a propagation takes back only the
    propagation.
  - (1.16) A `manual` step's text keeps its line breaks (numbered
    instructions read as a list); `offer` (`ca`, `sample`, comma-separated)
    makes the run page offer the tenant's CA and a sample certificate of
    it for download right at the step -- public halves, never a key.
  - A `confirmed` step of a recipe is present in a preview or a later
    run when the latest FINISHED run of that recipe in that tenant
    confirmed it (a rolled-back run does not count).
  - Preview: behind a `manual` step that still waits, a conflict of a
    later step is `later` ("erst danach prüfbar"), not a blocker -- what
    an app says now may depend on that human; the run checks the step
    again before it does it.
  - Scope (1.13) widened: in a released recipe `idp.claim`,
    `destination.bind` and `destination.ensure` with principal
    propagation are inside the `tenant_admin`'s scope -- the release is
    the operator saying "this tenant may connect its own SAP system";
    principal propagation carries no secret.
- **Requests to the operator (1.14, RFC-0109 section 13).**
  - The operator names ONE request inbox: a production instance of the
    cases app (`vorgaenge`) in the node's own tenant
    (`oaap tenant recipe inbox <instance>|off`, card on *Aufbau*).
  - A `tenant_admin` (own tenant, by id) or the operator at a tenant's
    place asks with a recipe and/or a text (at most 2000 characters);
    the request carries the recipe, the values given, the text, and the
    preview **as that person saw it** (its rows, or the sentence that
    refused it) -- nothing else, and no value under a name with a secret
    word. At most 10 open requests per tenant.
  - The PLATFORM writes it as a case through the inbox's node door
    (principal `platform:<inbox>`, `object: request`, the request id as
    `ref`, `from` naming tenant and person); the tenant needs no account,
    key or destination in the node's tenant. Without an inbox, or when it
    does not answer, the request goes as the notification
    `recipe.request` to the node's lists (`oaap.core.notifications`).
  - State and the replies of the people working the case are read back
    (`op: read`; never an internal comment) at most every ten minutes and
    on "Stand holen"; the tenant sees them on *Einrichten*.
  - A release of a recipe for a tenant answers that tenant's open
    requests for that recipe: they are marked, and their cases get a note.
  - (1.15) The operator answers any open request -- `done` or `rejected`,
    with a sentence of at most 1000 characters, required for a rejection
    -- on *Aufbau* or with `oaap tenant recipe close <id> [--reject]
    --text …`; the `server_admin`'s alone. It works the same with and
    without an inbox: the answer joins the replies the tenant reads, the
    request is no longer open, a second answer is refused; a request that
    became a case gets the sentence and is closed through the node door.
    Log: `tenant.recipe.request.close`.
  - Log: `tenant.recipe.request`, `tenant.recipe.inbox`.
- **recipe.apply in profiles (1.14, RFC-0109 D9).** A profile step
  `recipe.apply` (`recipe`, `needs` as `NEED=INSTANCE[,...]`, `with` as
  `PARAM=VALUE[,...]`, `when`) is expanded when the profile is read --
  before the profile's checks -- into the recipe's steps: ids prefixed
  `<step id>-`, `{need}` the named instance, `{need_key}`
  `{label}-<instance>`, `{tenant}` the build's `{label}`, parameters from
  `with` or their defaults (a required one missing is refused). A recipe
  that installs an app itself (`install: true`) is refused there; a
  recipe never contains `recipe.apply`. A build keeps the digest of every
  recipe file it expanded and expands the same file on continue and
  rollback; a pinned file that is no longer kept refuses with the way
  (roll back).
- **Templates for assistants (1.20, RFC-0117 stage 1).** A recipe MAY
  say `offers: "assistant"`; it is then a **template** on the portal page
  *Assistenten*, with a `card` (`title` up to 60, `summary` up to 240, `light`,
  optional `icon`) and exactly one `assistant` item in its `app.setup` steps.
  The card's light is at least the highest literal `ceiling`/`light` the
  steps set, else the template is refused. A parameter MAY carry
  `shape: true` (the wizard offers it under *Anpassen*); a new parameter kind
  `prose` (multi-line, line breaks and tabs only, `max` up to 8000) may fill
  ONLY an assistant item's `greeting` or `system` -- anywhere else, in any
  recipe, the recipe is refused. The platform **ships** templates beside
  `appctl` (`recipes/`, copied with every update); a file of the same id in
  the operator's recipe folder wins at the same or a higher version, the
  shipped one at a higher version. A shipped template, **exactly as
  shipped**, that installs no app, sets no light red and has only
  `app.setup` and `destination.ensure` steps (with a literal address) is
  **free**: every `tenant_admin` runs it in their own tenant without a
  release; the scope check on the filled steps stays. Shipped in reference
  0.1.336: `hilfe-assistent` 1.2.0 (free), `assistent-leer` 1.0.0 (free),
  `recherche` 1.1.0 (released by the operator). The page *Assistenten*:
  choose a template, see what is missing, adjust (name, id, greeting,
  instructions, model), preview, create -- through the same jobs as
  *Einrichten*.
- **From a file (1.21, RFC-0117 stage 2).** A recipe run names its template to
  every setup door it calls (`oaap.apps.runtime` 2.39); a gateway's export then
  carries `from: recipe:<id>@<major>` (`oaap.ai.assistants` 0.8). The page
  *Assistenten* reads an exchange file (*Aus Datei*, at most 512 KB and 20
  assistants) and shows per assistant its way: with `from`, a template this
  person may start here (free, released, or the operator) and the same major
  -> *Vorlage öffnen*, the wizard pre-filled with the file's values for the
  parameters the template's assistant item takes them from (`id`, `title`,
  `greeting`, `system`, `model`, only `shape` parameters); otherwise a sentence
  (template unknown here, other major, release needed, or no `from`: import in
  the chat or the MCP gateway, which takes an assistant only when its view
  exists). Nothing is stored before *Anlegen*; the run then brings view,
  profile and model release as for any template. Assistants still kept in a
  chat move with the chat's own *Ins MCP-Gateway übernehmen*; the page says
  so.

- **Templates an app brings (1.23, RFC-0119 stage 1).** Besides the
  operator's folder and the platform's templates, a tenant has the templates
  its apps brought (`oaap.apps.runtime` 2.41), seen **only in that tenant**. An
  id the operator or the platform has a file for is theirs. Such a template
  offers an assistant and keeps narrower rules, checked when the node copies it
  and again when it is used: its id begins with `<app_id>-`; the need `source`
  names the app itself, the other needs only `mcp-gateway`, `ai-gateway` and
  `chat`, none installs; its steps are only `app.setup` -- at the MCP gateway
  `refresh` and `server_light` of the app's own server (`{source_key}`), a
  `view` of exactly `{"server": "{source_key}", "effect": "read"}`, a `profile`
  and the one `assistant` on that view and nothing else (no writing `max_effect`,
  no further views, commands or queues); at the model gateway only `client`. The
  light of the app's own server is a parameter of kind `light` **without default
  and without `from`**: the app never chooses it. The wizard asks it under *Was
  gebraucht wird*, nothing pre-selected, the card's light shown as the app's
  proposal; when the MCP gateway's setup door says the server already has a
  light other than red (a human set it), that light is taken and nothing is
  asked. A template an app of the tenant brought, exactly as brought, is
  **free** for that tenant's `tenant_admin`; a changed one, or the same file in
  another tenant, is not. The view for the portal carries such a row with
  `tenant` (the only place it is shown) and `app` (name, instance); the page
  *Assistenten* shows the platform's cards first, then those of the apps,
  marked "von der App …". Reference 0.1.342: `vorgaenge` 0.18.0 brings
  `vorgaenge-ueberblick` 1.0.0.

- **Trees that pass as they are (1.43, 1.44).** Three fields of an
  `assistant` item are trees and reach the gateway unchanged, without
  parameters: `panel` (RFC-0160), `context` (RFC-0164, which kinds of card
  the assistant wants and which tool arguments they fill) and `board`
  (RFC-0165, the values the chat shows beside a label). The platform checks
  only that each is an object of at most 16 KB without a field that names a
  secret -- `key` in a `board` is the name of a value, not a secret; the
  gateway judges the content. An app's template or setup recipe with
  `context` needs `min_version` 0.64.0 or newer at its MCP gateway, one with
  `board` 0.65.0.

- **An app's setup recipe (1.40, RFC-0161 section 7.2).** Manifest 0.38
  `setup_recipes`. Unlike an assistant template it may touch other apps,
  so it is **never free**: a server_admin runs it, a tenant_admin only
  after the operator released `recipe:<id>@<major>` for this tenant (page
  *Aufbau*). It exists only in the tenant of the app. The release page
  names every content, its type and whether it is a program. The rules,
  judged at hand-over and again before every run:
  - the id begins with `<app-id>-`, the version from 1.0.0, no `offers`;
    the need `source` is the app itself; other needs may say `install`;
  - steps: `app.setup`, `app.config`, `instance.rights`, `manual`,
    `backup.check`;
  - `app.config` sets plain values of the app **itself** only;
    `instance.rights` opens the app's **own** topic tree only; an
    `app.setup` at another app hands over the app's **own** contents only;
  - what it sets up at the MCP and AI gateways follows the rules of an
    assistant template: every writing tool its own tick, never set
    beforehand, no default for the light of a source.
  - A run keeps the app, the instance it came from and the versions of its
    contents. The page *Einrichten* says "neuer Stand vorhanden" after an
    update and "Vorlage nicht mehr da" after a removal; nothing changes by
    itself.
- **Recipe item `content` (1.40).** `{"kind": "content", "type", "id",
  "params", "changed"}` in an `app.setup`: the recipe names the content, the
  node puts the file of the instance chosen as `source` in its place
  (`oaap.apps.runtime` 2.55). No such file, another type than named, or a
  receiver that does not declare the type: conflict with a sentence, before
  anything happens and without asking the door.
- **Step `instance.rights` (1.40).** `name` and `grants`, a text such as
  `mqtt-read {source}, mqtt-write {source}` (at most 10; RFC-0162 section
  4.2). Instances are named as in every step, by their name in the tenant.
  The preview names what is granted. Undo revokes what the run granted.
  A node without the profile `broker`: conflict that says so.
- **`app.config` with `address_of` (1.40).** Exactly one of `value`,
  `generate` and `address_of`. `"{flows}/dashboard/halle"` is the public
  address of that instance plus the path, read when the step runs; without
  a public name the address in the local network.
- **Own content (1.41, RFC-0161 stage 2).** The node makes one recipe per
  own content of a tenant (`oaap.apps.runtime` 2.55.1), id `eigen-<id>`,
  with the single step `app.setup`. It exists in that tenant only, and
  neither a request nor another tenant can name it. Who may run it:
  - a type **without** a program: the `tenant_admin`, without a release;
  - a type **with** a program: the `tenant_admin`, once the operator
    allowed the **type** for this tenant: `content:<type>` in
    `tenant_admin_may`, set with `oaap tenant allow <label>
    content:<type>` or on the page *Aufbau*. A type that no app of the
    tenant declares counts as a program;
  - a release of a single own content (`recipe:eigen-…`) is refused and
    never counts: the file behind the name can change at any time.
  Upload, save, download and delete are the `tenant_admin`'s own and need
  no release. Withdrawing the type stops new runs; what was set up stays,
  and undo stays possible. Each change stands in the tenant's log.
  A **content package** (1.42, `oaap.apps.runtime` 2.55.2) gives one such
  recipe for all its contents, `eigenpaket-<id>`; the `tenant_admin` may run
  it when every type in it may be run.
- **Templates an app brings, stage 3b (1.26, RFC-0119 stage 3b, D13).** The
  view of an app's template may carry `"writes": {"<tool>": "{<param>}", ...}`
  -- writing tools of the app's own server, each with its own parameter of
  kind `bool` that has no default other than false and is not `shape`; a
  literal `true`, a ticked default or one parameter for two tools drops the
  template. The wizard shows these in step 2 in a box "Darf schreiben", one
  tick each, none ticked; an unticked tool is not approved at all. Only then
  may the chat's profile say `max_effect: write` (a ceiling; with nothing
  ticked the view still reads only). The MCP gateway's need says
  `min_version: 0.43.0`. In the chat the person confirms every writing call
  (`oaap.ai.assistants` §2, enforced by the chat; the gateway records it).
  The template stays free (D6). An assistant of an app's template may carry
  `commands: true` exactly when its view names the app's prompts -- the chat
  offers a view's prompts as `/name` only then (correction to 1.25, which
  allowed prompts in the view but no `commands`). Reference 0.1.345;
  `vorgaenge` 0.19.0 brings template 2.0.0 with `create_case` and
  `comment_case`; the ten templates with prompts carry `commands: true` (1.2.0).
- **Templates an app brings, the app's views in the chat (1.39, RFC-0158 D11).** The `assistant` of an app's template may
  carry `"views": "{<param>}"` -- a parameter of kind `bool` of its own, with no default other than false and not `shape`. A
  literal `true`, a ticked default, a hidden or a shared parameter drops the template. The wizard shows the question in
  step 2 in a box "Ansichten der App im Chat" with a fixed explanation next to the template's label, unticked. Ticked,
  the assistant is created with `views: true`; not ticked, the field is left out, so an assistant made from an earlier version
  still matches. The views come only from the app's own server, because the assistant has one view on that server (stage 1).
  `support_queue` stays refused. A node before 0.1.552 drops a template that asks, with its reason. Reference 0.1.552;
  `marketplace` 0.9.1 brings `marketplace-ideen` 1.1.0. **Correction to 1.26:** the node's view for the portal named of a
  template's steps only id and type, so the box "Darf schreiben" never appeared and writing tools could be ticked on the
  command line only. The view now carries `tick_map` (`{"writes": {param: tool}, "views": param}`).
- **Templates an app brings, stage 3a (1.25, RFC-0119 stage 3a, D11).** The
  view of an app's template may carry `"prompts": {"server": "{source_key}"}`
  -- every prompt the app's own server offers, in addition to its reading
  tools, never instead; prompts of another server, or another form, drop the
  template. A template that names prompts must say `min_version: 0.42.0` (or
  newer) on the MCP gateway's need, the first gateway whose setup door takes
  prompts. Reference 0.1.344; the ten templates of apps with prompts name them.
- **Templates an app brings, stage 2 (1.24, RFC-0119 stage 2).** *Block:*
  `oaap tenant templates <tenant>` lists what the tenant's apps brought and
  what the node dropped; `--block <app_id>` withdraws that app's templates in
  that tenant and `--unblock` gives them back (server_admin only, audited
  `tenant.app_templates.block` / `.unblock`, kept in the tenant record as
  `app_templates_blocked`). A blocked template is not free, **a release does
  not beat the block**, the card says "vom Betreiber gesperrt"; the operator
  can still run it there; what earlier runs made stays. *Marks:* a run from an
  app's template records the app (`app`: id, name, instance). The page
  *Assistenten* lists such runs even when the template is gone, and marks a
  finished run -- of an app's or of a platform template -- "Vorlage neuer
  (x.y.z)" when the template the tenant now sees is newer than the run's;
  a finished run from an app's template "Vorlage nicht mehr da -- die App wurde entfernt; ihre
  Werkzeuge gibt es nicht mehr" when it is gone; a rolled-back run gets no
  mark. Nothing changes by itself (RFC-0117 D8). Reference 0.1.343; eleven
  apps with an MCP door bring a template, and the apps' design check makes
  one a duty for every app with an MCP door, with written exceptions.

### 2.4.1 A tenant's own domain (1.17, RFC-0115)

A tenant record MAY carry `domain: {name, state, canonical, checked, said}`.

- **Binding.** Only the operator binds a domain (`oaap tenant domain <label> <domain>`). Refused: the
  node's own name or a name below it, a name above it, a name equal to or overlapping another tenant's
  domain, any domain for the default tenant.
- **State.** `pending` until the check passes, `active` after it, `off` when the operator switches it
  off. The check (`oaap tenant domain <label> check`) passes when the domain AND one random name below
  it resolve to at least one address the node's own external name resolves to. Only an `active`
  domain names anything.
- **Names.** An active domain adds `<domain>` (the tenant's place, as `<label>.<node>`) and
  `<instance>.<domain>` for each of the tenant's instances, never an instance of another tenant.
  Behind an edge every other name below the domain answers 404; directly it has no certificate.
  Sandbox origins (oaap.apps.runtime, RFC-0075) stay on the node's names.
- **Canonical.** While `canonical` is `domain` (the default) the domain names come first wherever
  the platform prints an address -- mails, the place's face, links on the portal's pages, the names an
  instance is told at its next start; the node's names keep answering.
- **Hidden instances (1.19).** The operator may hide a single instance under its tenant's domain
  (`oaap app address <instance> domain-hide|domain-show`, or the portal). A hidden instance gets no name
  below the domain -- it answers under the node's names only -- and is linked there. An own name of the
  instance (RFC-0018) below the domain stays: it is the operator's explicit choice.
- **Own names belong to the domain's tenant (1.30, RFC-0115 §17, D10).** A name at or below a `pending`
  or `active` domain becomes an own name (RFC-0009/0018) only of an instance of that domain's tenant;
  the CLI and the portal's worker refuse it for any other, naming the tenant. Binding a domain, and
  activating a pending one (by `check` or the daily check), is refused while an instance of another
  tenant holds an own name under it; the sentence names each. An own name of another tenant's instance
  that a registry carries from before gets no gateway site and never displaces the tenant's place. An
  own name of the tenant's own instance on the domain itself takes the place's name (the website case);
  while the tenant has a front (2.4.2) that is refused -- the front is the one way.
- **Portal (1.19).** The server_admin binds, checks, switches off and removes a tenant's domain and hides
  or shows its instances on the tenant's settings page („Domain“). The request goes through the host
  worker, which accepts it from a server_admin only and runs the same code as the CLI; a tenant_admin
  neither sees the page nor is obeyed.
- **Asking for one (1.22, RFC-0115 stage 3).** A `tenant_admin` of a tenant without a domain asks the
  operator for one on the tenant's health page (name, an optional note). The request is judged by the
  rules of binding (refused: the node's own name or below it, another tenant's, a tenant that has a
  domain, a second open request), DNS is checked at once and its sentence goes with the request, and it
  travels like any request of RFC-0109 §13 -- a case in the operator's inbox, else a message; its state
  is shown on *Einrichten*. Binding stays the operator's (D1). When the domain becomes active (by the
  operator or the daily check) the platform answers the open request itself: done, with a sentence.
- **Daily check (1.18).** Once a day every pending domain is checked again and becomes active when its
  DNS fits; an active domain is checked and what DNS said is written down, but a timer never switches
  it off.
- **Resolution.** A host equal to an active domain names that tenant for everyone (2.5 holds: a
  pending, switched-off or unknown domain names nothing). A host below it names no place; a login
  started there is handed to the domain's place.
- **Session.** A session cookie set at or below an active domain is scoped to that domain, never to
  the node's name; a return address after a login must lie in the same scope as the place the login
  happened at.
- **Provider.** The tenant's provider is started and called back on the domain
  (`https://<domain>/auth/oidc/callback`). A connector-made client (2.9) gets that redirect URI when
  the operator provisions again; for any other provider the operator adds it.

### 2.4.2 The tenant's front and its portal name (1.37, RFC-0115 §18)

- **`front`** names one instance of the tenant (registry key). It qualifies only while the instance
  belongs to the tenant, is no rehearsal, has captured routes, and its record carries `front` -- the
  app declared it (manifest 0.33, `oaap.apps.runtime` 2.53) and the instance's configuration matches
  the declaration's `when`. Never in the default tenant. A front that stops qualifying is not served:
  the place keeps the address, and `oaap tenant front <label>` says why.
- **What it changes.** `<label>.<node>`, each unexpired former label and the apex of an active own
  domain show the front's site -- served, not redirected; the tenant's gates and coupling door stay on
  them. `Cookie` is removed on the way to the app unless the record says `front.session`. The front
  learns the tenant's address first in `OAAP_INSTANCE_NAMES` at its next start.
- **The place** answers at `<portal name>.<label>.<node>` (each label, each portal name) and
  `<portal name>.<domain>` -- always, with or without a front, so switching it off breaks no bookmark.
  While a front is set every printed address of the place (mails, the face, `OAAP_PORTAL_URL`, the
  tenant switcher, the sign-in list) is `<portal name>.<...>`. A provider login started there is started
  again at `<label>.<node>` (the realm's known return address) and comes back (`back`).
- **`portal_name`**: `portal` unless set; lowercase letters, digits, hyphens, 1-32 characters, not the
  label. A change keeps the old name in `former_portal_names` with an `until` (the rename grace).
  Current and former portal names are taken as instance names in the tenant; a portal name an
  instance of the tenant already carries is refused. An instance from before the rule keeps its
  name; the place then does without that name. The name is not a secret: its certificate is public.
- **Commands.** `oaap tenant front <label> [<instance>|off]`, `oaap tenant portal-name <label> [<name>]`;
  log `tenant.front`.
- **From the portal (1.38).** The tenant settings' page *Adressen* sets both: the `tenant_admin` for
  the own tenant, the `server_admin` for any tenant but the default one (D17). The host decides the
  tenant from the actor's record, never from the request, and runs the CLI's functions; a refusal is
  logged as `tenant.front` with `denied`. There the instances that stop or start being the front are
  restarted, so that they learn their names; the log names the person. The tenant's health page shows
  the front and whether it is served.

### 2.5 Resolution rules

Two rules, and the difference between them is the whole safety
argument:

- **A missing tenant reference means the default tenant.** That is the
  migration of 1.5 and the reading rule for any record written before
  0.1.
- **An unknown tenant reference never means the default tenant.** A
  record naming a UUID this node does not have is *not* healed, *not*
  reassigned, and *not* ignored. It is refused and reported (3.2).
  Silently mapping an unknown tenant onto `default` would move a
  customer's users or instances into the operator's own tenant — a data
  leak dressed as robustness.

### 2.6 Effect on other capabilities

On a node with one tenant: none that anyone can observe, exactly as in
0.1. From the second tenant onward:

- `oaap.core.identity` gains the `tenant_admin` role, a tenant on every
  user record, and the boundary check of 3.1.
- `oaap.core.portal` shows the caller their own tenant only, unless
  they hold `server_admin`.
- `oaap.apps.runtime` derives an instance's hostnames from its tenant's
  label (2.4) and scopes creation permits to a tenant.
- `oaap.fleet.status` may name tenant labels as facts; it stays the
  operator's document.

### 2.x People invited by apps -- the switch (1.28, RFC-0126 D2, D11, D12)

`oaap tenant people <label> on|off|show`, on the node's command line, as root
(the `server_admin`); off by default. It needs the tenant's own space made by
a connector of this node (RFC-0041 K3; without it: "invitations need the
tenant's own realm", RFC-0126 D9).

- **on** -- the connector's verb `invited_users` prepares that space, in
  order, each write only after the reads that can refuse: the attribute
  `oaap_invited_by` in the user profile (set and seen by administrators only,
  `instance:<name>`); the group `oaap-invited`; **"forgot password"**
  (`resetPasswordAllowed`, D11); a confidential client `oaap-people` with a
  service account and no login flow, holding exactly `manage-users`,
  `view-users`, `query-groups` of the management client (refused when roles
  of the space lead to the management roles, RFC-0056 §2.1). Its secret goes
  into the 0600 secrets file identity mounts read-only, under the tenant
  (D12: a credential for this realm only). `tenants.json` gets
  `people_invite: true`. Running it again changes nothing that is right.
- **off** -- the client is disabled, never deleted; the secret is dropped;
  `people_invite: false`. "Forgot password" stays; people already invited
  keep their login.
- Audit `tenant.people-invite` with the result.

### 2.x A team's first owner (1.34, RFC-0131 D9)

When the tenant admin makes a team on the page „Organisation“, the platform
makes the realm group `/Teams/<slug>` (verb `groups`) and then puts the team's
first owner into it, once, through the connector's verb **`team_owner`** --
the second narrow door through `never: users` after `invited_users`. The
owner is found in the tenant's own records (`<label>.<name>` or the name,
the record's tenant must be this tenant) and named to the realm by the
subject of their binding at the tenant's provider, never by a name. In order,
each write after the reads that can refuse: version, the space, the person
(one record by its id; a subject the space does not know is refused, nobody
is made), the group (it must exist), the person's groups, then one `PUT` of
that membership, read back. Only paths `/Teams/<slug>`; nothing is removed,
no person made or changed, no other group touched. A team whose owner cannot
be put in (no binding, another tenant, the realm refused) is still kept, with
the state and the reason in `org` and in the tenant log (`tenant.org`, „owner
in group: …“). Further members are the tenant admin's, in the realm.


1. **The boundary is enforced at the gateway and in the platform, never
   in apps** (RFC-0022). Concretely: the gateway's authorization call
   for an instance carries that instance's tenant, and a session whose
   user belongs to a different tenant is refused there — before the app
   is reached. An app filtering by tenant itself is one bug away from a
   leak between customers.
2. **Fail closed on an unknown tenant** (2.5). The refusal is louder
   than the failure it prevents.
3. **A tenant reference is not a secret, a tenant's contents are.**
   Nothing in this capability shows one tenant another's usernames,
   instance names, audit entries or configuration values.
4. **Labels are public.** They appear in hostnames and therefore in
   Certificate Transparency logs. An operator hosting a customer under
   confidentiality chooses an opaque label. **The platform says this at
   the moment a label is chosen** (2.2), not in a document.
5. **A `tenant_admin` cannot escalate** (2.3 rules 1–3). This is the
   one new privilege in this version, and it is bounded by construction:
   the acting tenant comes from the actor's own record.
6. **Public routes stay public.** A route an app declares public
   (RFC-0002) is not tenant-scoped — there is no session to scope. The
   boundary applies to authenticated access, which is what it is for.
7. **The audit log records the operator too** (1.7). An action taken by
   a `server_admin` inside a tenant is filed in that tenant's log.
8. **A name belongs to its tenant** (2.4). Two tenants each create an
   instance called `viewer`; both succeed, and their containers,
   networks, data directories, deploy tokens and hook addresses differ.
   Each answers at `viewer.<its label>.<node>`. A second `viewer`
   inside one tenant is refused. Renaming a tenant changes its
   addresses and **no** identifier.
9. **A name may be reused; the data behind it may not** (1.4). Instance
   names become free again when an instance is removed, while its
   storage and configured secrets are deliberately kept. An install
   into a different tenant than the retained data belonged to is
   refused, and deleting that data is an operator act recorded in the
   audit log of the tenant it belonged to.
10. **Closed means Docker and the node say so, not the record** (1.1). A closed instance
    does not start on a network Docker does not report as internal, nor without the node
    rule. Opening and excepting carry a reason and appear in the tenant log. A rehearsal
    of a closed tenant's instance is closed. Nothing in a manifest changes this.

### 2.y The tenant's short-link service (1.31, RFC-0144 §1, stage 1)

- The tenant record MAY carry `shortlinks: {instance, since, by}`: the
  registry key of **one** production instance of the tenant that offers
  `shortlinks` (`provides`, `oaap.apps.runtime` 2.44). Apps of the tenant
  that ask for short links reach it through their doors.
- Set by the node's operator: `oaap tenant shortlinks <tenant> <instance>`;
  `off` clears it; `show` names the service, whether it is usable now, and
  the apps that ask. In the portal (1.32) by the tenant's `tenant_admin` or
  the `server_admin`: the tenant settings' page *Kurzlinks*, one request
  the host judges from the actor's record, then the same function.
- Before the setting is accepted, the platform checks: the instance exists,
  belongs to this tenant, runs on the production channel and is no
  rehearsal, offers `shortlinks`, and answers `GET about` of the contract
  `oaap.work.shortlinks` as the platform (`platform:shortlinks`). Any
  refusal names its reason and changes nothing.
- Every change is logged as `tenant.shortlinks` (the instance, or `off`)
  and rewrites the sites that carry a door. A service that later stops
  qualifying (removed, moved, no longer offering) stays recorded but is not
  used; the doors answer 404 and `show` says so.

## 4. Conformance tests

1. **Invisible while single.** On a node with exactly one tenant, the
   output of the portal pages, `oaap app list`, `oaap user list` and
   every other command is byte-identical to the same node before the
   tenant store existed.

1a. **The one named exception** (0.4.1). Since the portal may create a
   tenant, the rule and the act collide: the page carrying the button
   does not exist until the button has been pressed. The rule holds
   where it protects somebody and yields where it protects nobody —
   **nothing about tenants is ever OFFERED on a single-tenant node**
   (no menu entry, no mention, no column, for any role), and the tenant
   page answers a `server_admin` who asks for it **by address**. A
   `tenant_admin` cannot exist on such a node, and any other role is
   redirected as before. Test: on a single-tenant node the rendered
   navigation of every role is byte-identical to 0.4, and `GET /tenant`
   answers 303 for every caller except a `server_admin`.
2. **Migration is complete and idempotent.** After migrating, `oaap
   tenant check` exits 0, every record resolves to the default tenant,
   and running the migration again creates nothing and prints nothing.
3. **Absent means default; unknown never does.** A record without a
   tenant field resolves to the default tenant; a record naming an
   unknown UUID is reported by `oaap tenant check` with a non-zero exit
   and is not rewritten by it.
3a. **An unreadable store fails the check.** With the user store present
    but unreadable, `oaap tenant check` exits non-zero and says so,
    rather than reporting that every record resolves. A store that is
    not there at all is an honest zero and passes.
4. **The default id is per node**, and the default tenant can be
   neither renamed nor deleted.
5. **The node is not in a tenant.** Node profiles, external hostname,
   edge configuration, store sources and fleet keys carry no tenant
   reference.
6. **The gateway refuses across the boundary.** A session belonging to
   tenant A receives 403 on an instance of tenant B, and the app is not
   reached. A `server_admin` is not refused (D5). A public route of the
   same instance is unaffected.
7. **Names follow the label.** An instance of a non-default tenant is
   served under `<instance>.<label>.<node>`; an instance of the default
   tenant is served under `<instance>.<node>` and nothing else. After a
   rename, both the new and the old label serve until the grace period
   ends.
8. **A `tenant_admin` is bounded.** They cannot list, read or change a
   user or an instance of another tenant; a request naming one is
   answered as if it did not exist. They cannot grant `server_admin`
   or `support`. They cannot create a user in another tenant even by
   naming one in the request. `partner` they may grant: since RFC-0039
   it carries no platform authority and reaches nowhere.
9. **The audit log records both sides.** A `server_admin` action inside
   a tenant appears in that tenant's log; a `tenant_admin` reading the
   log sees their own tenant's entries and no others.
10. **A rename warns before it acts**, names the address change, and
    keeps the old label serving for the grace period.

11. **Retained data does not change hands.** With two tenants: an
    instance of tenant A is removed without deleting its data; an
    install of the same name into tenant B is refused, and the refusal
    names neither A nor its label. The same install into A succeeds and
    keeps the data. After the operator deletes the retained data the
    name is free for B, and the deletion appears in **A's** audit log.
    On a node with one tenant, none of this is observable.

12. **Both names change, and the outside follows.** Rename an instance:
    its address and its deploy address move to the new name, the old
    spelling of both keeps working for the grace period, its identity
    is unchanged, and its data directory is not touched. Rename its
    tenant: the same, for every instance of that tenant at once. On a
    single-tenant node neither is observable from outside.

13. **Data lives under its tenant.** Every instance's storage,
    configured secrets and retained packages are under
    `tenants/<tenant-id>/instances/<instance-id>/`, and nothing of one
    tenant is under another's path. Removing an instance without
    deleting its data records what was left and under which identity;
    reinstalling the same name in the same tenant finds that data
    again; deleting it is an operator act in the tenant's audit log.

14. **Two tenants, one word.** Both create an instance named `viewer`.
    Both succeed; `docker ps` shows two different containers, the two
    data directories are different, each instance answers only at its
    own `viewer.<label>.<node>`, and each deploy hook reaches only its
    own. A second `viewer` in the same tenant is refused, naming the
    name and not its owner. Then rename one tenant: its addresses
    change, its identifiers do not, and its deploy address still works.

15. **No port past the gateway for a tenant.** On an `exposed` node, a
    `tenant_admin` asking for a declared non-HTTP endpoint of their own
    instance is refused with a message naming the reason, and the host
    refuses the same request when it arrives through the queue with the
    portal check bypassed. A `server_admin` gets it.

16. **The tenant has a place, and the place holds its boundary** (0.5).
    A tenant labelled `cls` answers at `cls.<node>`. A `server_admin`
    reaching it sees that tenant's apps and **no others** — the same
    account at the node's own address still sees everything. An
    unexpired former label reaches the same place. The default tenant
    has no such address: its place is the node's own. A host naming a
    tenant this node does not have answers nothing, **on every page of
    the portal and not only on the launchpad** — checking it at the
    launchpad alone would leave an address that does not exist
    answering everywhere nobody looked.

17. **One namespace, checked both ways** (0.5). With a default-tenant
    instance called `studio`, creating or renaming a tenant to the
    label `studio` is refused; with a tenant labelled `studio`,
    creating or renaming a default-tenant instance to `studio` is
    refused. Both refusals are **word for word** the refusal that name
    already gets from its own kind — a caller must not be able to tell
    from the sentence whether a tenant or an instance holds it.
    Unexpired former labels and former instance names are held in both
    directions; an instance of any other tenant holds nothing, because
    it answers one level deeper.

18. **The face is values, and the anchor is not chosen** (0.6). A
    tenant sets a title, two colours and a logo. Its place and its
    **login page** carry them; a caller with a node-wide role reaching
    the same address gets the platform's colours and no foreign logo,
    and still reads whose place it is. What the theme produces is a set
    of variable assignments and nothing else — a colour that is not six
    hex digits is refused, at every door. With no title set, the page
    shows the **label** and never the tenant's `name`. The tenant's
    address stands beside its face, and the platform's own name is still
    on the page. A pale brand colour produces readable text rather than
    white on white.

19. **The logo is content, and the copy that is served is derived**
    (0.6). An uploaded picture is stored under the owning tenant in
    `oaap.data.files` and is not findable from another tenant's store.
    An SVG is refused — also when it is called `logo.png`, because the
    content decides — with a reason naming what it would become. Delete
    the served copy: the next refresh writes it again from the store,
    and a second refresh changes nothing. Rename the tenant: the copy
    follows the new label and stays under the former one as long as that
    address answers. Remove the logo: the served copy goes with it.

20. **A foreign login binds to a subject, not to a name** (0.7).
    Configure a provider for one tenant. A first login creates a local
    record bound to `(provider, subject, tenant)` with exactly the
    rights the tenant's policy names and no others — in particular no
    role and no group the provider asserted, including a realm group
    called `server_admin`. Put a record in the store that matches the
    incoming person in everything a provider can assert (e-mail,
    display name, even the username) and lacks only a binding: it is
    **not** adopted, keeps its own rights, and the new record gets a
    distinct name. A second login through the same provider finds the
    first record and creates nothing. The record has no local password
    and the local login form refuses it. Break the binding: the next
    login is a **new** record, and the operator was told so.

21. **The switch belongs to the operator, the secret to the node**
    (0.7). A `tenant_admin` sees `first_login`, the default role and
    self-registration for their own tenant and cannot change any of
    them; a `server_admin` can, and each change is in that tenant's
    log. `first_login: role` with self-registration is refused unless a
    reason is given, and the reason is in the log. A role that is
    node-wide, or `tenant_admin`, is refused as a first-login role at
    every door. The client secret appears in no tenant record, in no
    tenant archive and on no surface; the component that performs the
    login is the only one that can read it. An `http` issuer on a host
    reachable from the internet is refused with a reason naming the
    channel.

22. **The platform makes a space and owns none of it** (0.8).
    Record a connector and provision a tenant through it: the space and
    the client exist at the provider, the client is confidential, it
    holds exactly this node's return addresses, and the tenant's
    provider object names the issuer with the version that was actually
    established. Run it again: nothing is created a second time, and a
    space that was already there is used unchanged. Point it at a space
    that exists and that this credential may not manage: the operation
    is refused with a sentence saying it is somebody else's, **nothing
    is created**, and the same sentence appears whichever call the
    refusal arrives at. Offer a version the implementation was not
    built against: it is refused before anything is created, and
    counting at the provider shows zero writes. Offer a server that
    states no version at all: it is refused likewise, and proceeds only
    once a human states the version — which then appears as *stated*
    wherever it is printed, and is overridden the moment the server
    does state one. No call an implementation makes to a provider uses
    a method that could delete. Forgetting a connector changes nothing
    at the provider, and the tenants provisioned through it keep
    signing in. The credential is readable by no container, including
    the one that performs logins. **(1.4)** Where the node has a mailbox
    (`oaap.net.destinations` 2.11) and the connector declares `mail`, a
    provisioned space holds that mailbox and sends in German: ask for a
    password reset or an "update your account" mail and it arrives, from
    the node's sender with the tenant's name; read the space back and the
    password shows only masked. Without a mailbox the provisioning says
    that the space sends no mail, and how to change that.

23. **The switch and the record are one thing, or the difference is
    visible** (0.9). Move self-registration and the second factor
    through a connector: the space itself changes, and the tenant's
    record holds what the space answered, read back after the change.
    Make the space accept the change and report the old value: the
    operation fails with a sentence, the record is corrected to what
    the space says, and the instruction that did not take is still
    shown as an unfinished difference. Change a switch at the
    provider's own console and read again: the difference is named,
    and the chosen half is not quietly moved to match. With the space
    open and the record closed, ask for a first-login policy that
    grants a role: it is refused, and the refusal names the space.
    Require a second factor and let somebody in who was already in the
    space: the login is NOT refused, and that tenant's log says a
    second factor was expected and none was named — including where
    the provider stated an assurance level and no method. Ask for the
    switches with a dry run: nothing at the provider is called.

24. **An adoption proves the node is empty before it writes** (1.0).
    Produce a tenant archive and offer it to the node it came from:
    it is refused, every collision is named — the tenant, its label,
    each person — and nothing on that node changed. Rename a tenant
    away from a label and offer an archive carrying that label within
    the grace: it is refused too, because the node still answers
    there. Offer an archive of a format that does not carry the
    tenant's own record: it is refused, and the refusal says what
    would have been lost. Offer a whole-node archive: it is told what
    that file is. Offer an archive written by a newer build: it is
    refused. On a node where nothing collides, ask with a dry run:
    nothing is written.

25. **What arrives, arrives as what it is** (1.0). Adopt a tenant
    onto an empty node: its label, its face, its first-login policy
    and its audit log are there, and its people can be counted. The
    provider it carried is VISIBLE and nothing authenticates through
    it. Replace it with a provider of this node: every binding of
    that tenant is re-pointed, each subject unchanged, and that
    tenant's log says so. Now change a tenant's issuer that did NOT
    come from a move: the bindings are void, and nothing is
    re-pointed. (1.6) Give the SAME space a new address and provision
    it again through the same connector: every binding of that tenant
    follows, and no other tenant's. Delete the space and make it again
    under the same name: nothing follows. A record without the space's
    id: only subjects found in the space follow; with a credential
    that may not look, none.

26. **An export carries the people or it is not kept** (1.0). Export
    a space with members: the file is `0600`, outside the platform's
    data directory, and its people count matches what the space says.
    Ask for it again to the same path: refused. Ask for it into the
    data directory: refused. Make the export return a file with no
    people while the space has some: the operation fails and NO file
    is left behind. Ask for a space this credential may not have: it
    is refused, nothing is written, and the refusal says the space is
    somebody else's rather than absent.
27. **Closed egress** (1.1). Close a tenant: without `--yes` nothing changes. With it, its
    instances reach neither the internet, the LAN nor the node, DNS of an outside name has
    no answer, and platform doors and requests from outside still work. Attach an ordinary
    second network by hand: it is reported as a fault and the instance is stopped within
    the minute. Delete the node rule: the bridge's SSH answers, the rule returns within the
    minute, and the tenant log says so. A rehearsal of an excepted instance is closed. A
    `tenant_admin` may close and may not open or except. Reboot: the rule is set before
    Docker starts, and all of the above holds. In the portal (1.2): a `tenant_admin`
    closes their tenant from the page, and Docker reports the network internal; a request
    to open or except, sent past the form, is refused and in the log with the person; the
    page of another tenant is answered like the page of none.
28. **The clients of an MCP gateway** (1.5). Ask for a gateway's clients with a dry run:
    the plan is printed and nothing is called. Ask for them: both exist in the tenant's
    space with the shapes of 2.9.1, the instance has the five variables, the record and
    the tenant's log say who and when. Ask again: nothing is written. Ask for an instance
    without `mcp_sources`, for a rehearsal, for a tenant whose provider was named by hand,
    and for a space without the tenant's client: each is refused with a sentence and
    nothing is written. Put a public client under the confidential name: refused, and it
    is unchanged. Switch it off: both clients are disabled, none is deleted, the
    variables are gone. `oaap tenant check` names a tenant whose client is missing from
    its space, and exits 1 when the provider cannot be asked.
29. **Brokers are doors** (1.8). Hand the reading a Google broker without a domain, one
    with a domain, an Entra broker on `common` and one on a directory id, a social one, a
    foreign OIDC one and a switched-off one: open, closed, open, closed, open, open, no
    door. With a policy `role` and no reason the open Google broker refuses the policy and
    the sentence names it; with a reason, or acknowledged closed with a reason, it passes;
    an acknowledgement without a reason is refused. A broker list answered 403 is
    unknown, not empty, and the switches are recorded anyway. A reading that finds a
    broker open which the last reading did not files a line in the tenant's log and one
    `idp.door` notification; the same reading again files neither, and an unchanged daily
    reading writes no log line.

30. **A role per realm group** (1.9). Map `partner` → `partner`: a first login asserting
    `/partner` gets `partner` with its origin; the next login without the group ends it; a
    person who holds `partner` by hand keeps it whatever the groups say, and the log names
    no change for them. A mapping to `admin`, `keyuser` or `tenant_admin` is refused. With
    an open broker and no reason, a `role_map` is refused like `role`.
31. **The client of an app** (1.10). An instance declaring `identity.oidc_client` in a tenant
    whose provider a connector made: the plan names exactly one confidential client
    `oaap-app-<instance>` with the declared paths under every public name, `https://`; a dry
    run calls nothing; the run hands issuer, client id and secret to the instance and nothing
    else, and logs `app.idp`. A public client of that name is refused unchanged; a found
    confidential one keeps its other redirect URIs. A provider named by hand, a rehearsal or an
    instance without the declaration is refused. Removal and `--off` disable the client and
    delete nothing; the three variables leave the instance and a kept `instance.env`.

32. **A setup recipe** (1.12). A recipe with a `tenant.create`, `idp.*` or `app.install`
    step, a parameter named like a need's key, an unknown field or a secret in a setup item
    is refused whole. In a tenant with one instance of each needed app the preview names
    them and every step as absent; the run is done, a second preview says present for every
    step, a second run makes nothing. Naming another tenant's instance (by key) or an
    instance of another app is refused; a tenant with two instances of an app asks which; a
    tenant without the app stops. A conflict in the preview refuses the run and records
    none. Undoing the first run removes exactly what it made; the log says
    `tenant.recipe.*`. A `tenant_admin` is refused unless the recipe is released (33).
33. **Releases and values from an app** (1.13). A recipe that is not released is refused
    to a `tenant_admin` with the way to the operator; released for tenant A, the
    `tenant_admin` of A gets the preview and the run in A, the `tenant_admin` of B naming A
    is refused (also as a spool request past the portal), an instance of B cannot be named
    from A; a filled step outside the scope (`auth` from a parameter set to `basic`, an
    `app.config` key the manifest does not declare as open) refuses before the preview, while
    the `server_admin` may run the same; a release for major 1 does not cover 2.0.0; a
    `tenant_admin` cannot release; after taking the release back no new run starts but the
    own run can be undone. A `setup_item` value not in the app's list is refused with the
    list; nothing chosen picks the default or the only item; the `light` follows the chosen
    item and a stricter one is refused. The lists of help, ai-gateway and mcp-gateway carry
    only `id`, `title`, `light`, `light_min`, also for a supplier whose credential is set.

34. **Requests and SAP SSO** (1.14). Without an inbox a request goes as `recipe.request` to
    the node; with one, as a case through the node door whose sender is the person and whose
    attestation is the node; a `tenant_admin` of B naming A is refused (also as a spool
    request past the portal); a value named like a secret is refused and nothing sent; an
    inbox in a customer's tenant or on the test channel is refused; replies are read back
    without internal comments; a release marks the open requests for that recipe and notes
    it in their cases. `idp.claim` adds attribute, scope and default scope once and is present
    afterwards, an attribute the person may edit is a conflict; `server.compared` refuses a
    confirmation without or with another fingerprint, the destination is pinned to the
    confirmed one and `principal_propagation` without `pin_step` is refused; the chain test
    holds the run until it holds; `destination.bind` carries the person only in its own step
    and its undo takes back only that; the second preview finds everything present;
    `recipe.apply` expands with prefixed ids and refuses a missing need, a missing required
    value, an unknown parameter and a recipe that installs; continue uses the pinned recipe
    file.

## 5. Dependencies

`oaap.core.identity` (user records, roles, the authorization call),
`oaap.apps.runtime` (instance registry, hostnames, deploy tokens,
creation permits), `oaap.core.portal` (surfaces), `oaap.data.backup`
(per-tenant backup, D7), `oaap.data.files` (0.6: where a tenant's logo lives).

## Zusammenfassung auf Deutsch

Ein **Mandant** ist die Grenze des Zusammengehörens, ein **Account** die
Grenze der Verantwortung. Fassung 0.1 hat die Dimension gebaut und
versteckt. **Fassung 0.2 macht sie echt:**

> **Ein Knoten darf mehr als einen Mandanten halten. Ein Mandant
> verwaltet sich selbst, seine Instanzen antworten unter seinem eigenen
> Namen, und jede Handlung an ihm wird aufgeschrieben — auch die des
> Betreibers.**

Die Unsichtbarkeit von 0.1 bleibt als Regel: **Auf einem Knoten mit
genau einem Mandanten ist auch von 0.2 nichts zu sehen.** Erst der
zweite Mandant schaltet die Fähigkeit ein.

**Neu ist die Rolle `tenant_admin`** — die Hälfte, die RFC-0008 offen
gelassen hat. Sie bedeutet: *meinen* Mandanten verwalten, sonst nichts.
Benutzer, Instanzen, Token und Anlege-Erlaubnisse des eigenen
Mandanten, das eigene Audit-Log. Drei Regeln machen das sicher: Ein
`tenant_admin` darf **niemals `server_admin` vergeben** (sonst wäre die
Rolle ein Zweischritt zum ganzen Knoten), er **fasst keinen Benutzer
eines anderen Mandanten an** — eine Anfrage nach so einem Benutzer wird
beantwortet, als gäbe es ihn nicht, denn schon die Auskunft „diesen
Namen gibt es" wäre ein Leck über die Grenze — und **der Mandant, in
dem er handelt, kommt aus seinem eigenen Datensatz, nie aus der
Anfrage.** Ein vom Aufrufer mitgeschickter Mandant ist ein vom Aufrufer
gewählter Mandant.

**Die Grenze wird am Gateway durchgesetzt, nicht in der App.** Der
Autorisierungsaufruf trägt den Mandanten der Instanz; eine Sitzung aus
einem anderen Mandanten wird dort abgelehnt, bevor die App erreicht
ist. Eine App, die selbst nach Mandant filtert, ist einen Fehler weit
von einem Leck zwischen Kunden entfernt. Öffentliche Routen bleiben
öffentlich — dort gibt es keine Sitzung, die man einordnen könnte.

**Namen:** Instanzen des Standard-Mandanten behalten
`<instanz>.<knoten>`. Jeder andere Mandant bekommt
`<instanz>.<kürzel>.<knoten>`. Ob ein zweistufiger Name überhaupt
auflöst, ist **eine Eigenschaft der Zone, nicht von DNS** — ein
Platzhalter deckt genau eine Stufe ab. Der Knoten **misst** das und
sagt das Ergebnis, **bevor** ein Mandant angelegt wird, nicht wenn
dessen Apps unerreichbar sind. Und weil ein Kürzel im öffentlichen
Certificate-Transparency-Log landet, sagt die Plattform beim Anlegen,
dass es öffentlich wird — im Moment der Wahl, nicht in einem Dokument.
Ein **Kürzel darf sich später ändern**; das alte gilt eine Schonfrist
lang weiter (RFC-0018-Mechanik), und die Umbenennung nennt vorher, was
sie kostet: alle Adressen ändern sich. Diese Plattform hat eine
stillschweigende Adressänderung schon einmal bezahlt.

**Das Audit-Log ist tragend, kein Zubehör.** Weil `server_admin` alles
darf (RFC-0022 D5), ruht das Vertrauen des Kunden allein darauf, dass
sichtbar ist, was getan wurde. Eine Handlung des Betreibers **in** einem
Mandanten steht **in dessen Log**, nicht in einem separaten
Betreiber-Log — der Kunde muss sie sehen können. Aufgeschrieben wird der
Zustandswechsel, nie das Lesen: wer, wann, was, in welchem Mandanten,
mit welchem Ergebnis.

**Löschen eines Mandanten ist bewusst nicht dabei.** Ein Mandant hält
Benutzer, Instanzen und deren Daten; ihn zu löschen ist ein
Exportieren-dann-Vernichten und bekommt eine eigene Runde.

## Nachtrag 0.3 — der Name gehört dem Mandanten

Bis 0.2 war ein Instanzname **knotenweit** eindeutig. Zwei Kunden auf
einem Knoten konkurrierten damit um gewöhnliche Wörter — `crm`, `wiki`,
`viewer` —, und der Zweite bekam eine Ablehnung, deren Grund er nicht
sehen konnte. Im Modell „wir betreiben, der Kunde verwaltet" ist das
besonders unangenehm: Dort sieht der Betreiber absichtlich nicht, was
die Mandantenverwalter tun, und ist an dem Gespräch, das die Ablehnung
erklären würde, gar nicht beteiligt.

Seit 0.3 gehört ein Instanzname dem **Mandanten**. Zwei Kunden dürfen
beide eine `viewer` haben. Was ihre Container, Netzwerke,
Datenverzeichnisse, Deploy-Token und Hook-Adressen auseinanderhält, ist
ein **Schlüssel**, der einmal zusammengesetzt und nie neu berechnet
wird: `<kurzname>-<name>`, im Standard-Mandanten schlicht `<name>`.

**Der Kurzname ist eingefroren.** Er entsteht beim Anlegen des
Mandanten aus dessen erstem Kürzel und wird danach nie wieder geändert
— auch nicht beim Umbenennen. Der Grund ist eine Zusage aus 1.6: Ein
Umbenennen soll eine *Umbenennung* sein und keine Migration. Würden
Containernamen und Verzeichnisse dem aktuellen Kürzel folgen, wäre
jedes Umbenennen ein Umbau mit Ausfallzeit — bezahlt für eine
kosmetische Änderung. Der Preis steht dafür ausdrücklich da: Nach einem
Umbenennen tragen die Kennungen noch den alten Kurznamen. Kosmetik an
Kennungen, nie an Adressen.

**Die Adresse trägt weiter den Namen, den der Kunde gewählt hat.** Eine
Instanz mit dem Schlüssel `cls-viewer` antwortet unter
`viewer.cls.<knoten>` — der Schlüssel existiert, damit Kennungen nicht
kollidieren, die Adresse braucht ihn nicht, weil das Kürzel den
Mandanten schon nennt.

**Für einen Knoten mit einem Mandanten ändert sich nichts.** Sein
Kurzname ist der leere String, genau wie sein Kürzel die Abwesenheit
eines Kürzels im Hostnamen ist. Jeder bestehende Schlüssel, jede
Adresse und jede ausgelieferte Deploy-URL gilt unverändert weiter —
ohne Übergangsschicht, die jemand pflegen müsste.

**Und die Umstellung benennt nichts um.** Bestehende Instanzen behalten
die Schlüssel, die sie haben; es kommen nur zwei Felder dazu. Kein
Container wird neu gebaut, kein Verzeichnis verschoben. Schlüssel
müssen eindeutig sein, nicht einheitlich.

**Zwei Prüfungen statt einer:** frei sein muss der **Schlüssel** auf
dem Knoten *und* der **Name** innerhalb des Mandanten. Für eine
Instanz, die älter ist als diese Regel und deshalb einen Schlüssel ohne
Kurznamen trägt, sind das zwei verschiedene Fragen — und nur die erste
zu stellen hieße, einem Mandanten zwei Instanzen namens `viewer` zu
erlauben.

## Nachtrag 0.4 — Namen sind änderbar, Identität nicht

0.3 hat den Namensraum je Mandant geschnitten. Die Frage danach war
Jörgs: *Kann man einen Mandanten und eine Instanz eigentlich umbenennen
und das Erscheinungsbild nach außen mitziehen?* Bis dahin: einen
Mandanten ja, eine Instanz gar nicht. Beides hing am selben Umstand —
ein Name war hier nicht nur ein Name, er war auch die Ablage.

**Die schmerzhafte Stelle war genau eine.** Von allem, was eine
Umbenennung anfasst, wird das meiste bei jedem Deployment ohnehin neu
geschrieben: Containernamen, Netzwerke, Gateway-Dateien,
Registry-Schlüssel, Token-Einträge. Teuer ist nur eines — die Daten zu
verschieben. Und es ist das Einzige, das halb fertig scheitern und
Kundendaten an zwei Orten hinterlassen kann.

**Also hängt die Ablage jetzt an Identitäten:**
`tenants/<mandant-id>/instances/<instanz-id>/`, mit lesbaren Symlinks
daneben. Drei Dinge fallen dabei ab. Alle Daten eines Mandanten sind
**ein Pfad** — das macht Sicherung je Mandant, Löschen mit Export und
den Umzug eines Mandanten auf einen anderen Knoten zu normalen
Vorgängen statt zu Projekten. Eine Umbenennung **verschiebt nichts**.
Und Daten können die Mandantengrenze **gar nicht mehr versehentlich
überqueren** — die Sicherung aus 0.2.2 wird zur Form des Baums, und die
Markierungsdatei darin überflüssig.

**Der eingefrorene Kurzname aus 0.3 ist zurückgenommen.** Er war die
richtige Antwort, solange die Ablage am Namen hing: Einfrieren hielt
eine Umbenennung davon ab, eine Migration zu werden. Hängt die Ablage
an einer Identität, kauft das Einfrieren nichts mehr außer Drift
zwischen dem, wie ein Container heißt, und dem, wem er gehört. Also
folgen Kennungen wieder dem aktuellen Kürzel — und eine Umbenennung des
Mandanten baut dessen Apps neu und startet sie neu. Der Dialog sagt das
vorher: Sekunden Ausfall für eine seltene, ausdrückliche Handlung,
dafür keine Drift.

**Was ein alter Name behält.** Beide Umbenennungen lassen die frühere
Schreibweise eine Schonfrist lang weiter antworten — die Adresse *und*
die Deploy-Adresse. Ein Name, der veröffentlicht war, ist ein Name, den
jemand aufgeschrieben hat. Zusätzlich nimmt die Deploy-Adresse die
**Kennung** der Instanz an, und die ändert sich nie: Wer einer KI diese
Form gibt, muss sie nach keiner Umbenennung informieren.

**Eine Zusage wäre dabei fast verloren gegangen.** „Daten behalten"
beim Entfernen verspricht, dass eine Neuinstallation gleichen Namens
sie wiederfindet. Mit id-basierten Pfaden gilt das nur noch, weil das
Entfernen sich die Identität als Merkposten notiert — und dieser
Merkposten macht zurückgelassene Kundendaten zum ersten Mal überhaupt
sichtbar, statt sie nach einer einmaligen Meldung verschwinden zu
lassen.

## Deutsche Zusammenfassung (1.39 — Vorlagen fragen nach Ansichten)

Bringt eine App eine Assistenten-Vorlage mit, darf diese beim Einrichten fragen, ob der Chat die Ansichten der App zeigen soll, zum Beispiel
Karten mit Bild. Der Haken ist nie vorab gesetzt; eine Vorlage, die ihn setzt, versteckt oder mit etwas anderem koppelt, fällt weg. Ohne Haken
antwortet der Assistent nur mit Text. Dabei behoben: Der Kasten „Darf schreiben“ (seit 1.26) erschien im Portal nie, weil der Knoten die Angabe
nicht weitergab.

## Deutsche Zusammenfassung (1.24 — Vorlagen aus Apps, Stufe 2)

Der Betreiber kann die Vorlagen einer App je Mandant sperren (`oaap tenant templates <mandant>
--block <app>`, zurück mit `--unblock`; ohne Schalter zeigt der Befehl, was die Apps mitgebracht
und was der Knoten fallen gelassen hat). Eine gesperrte Vorlage ist nicht frei, auch eine
Freigabe hebt die Sperre nicht auf; die Karte sagt „vom Betreiber gesperrt“. Ein Lauf aus einer
App-Vorlage merkt sich die App. Die Seite *Assistenten* zeigt bei einem fertigen Lauf „Vorlage
neuer“, wenn die App eine neuere Vorlage gebracht hat, und „Vorlage nicht mehr da“, wenn die App
entfernt wurde; der Assistent selbst ändert sich nie von allein.

## Deutsche Zusammenfassung (1.23 — Vorlagen aus Apps, RFC-0119 Stufe 1)

Neben den Vorlagen des Betreibers und der Plattform hat ein Mandant die Vorlagen, die seine
Apps mitgebracht haben -- sichtbar nur in diesem Mandanten. Gibt es eine Datei des Betreibers
oder der Plattform mit derselben Kennung, gewinnt sie. Eine App-Vorlage darf weniger: Kennung
beginnt mit `<app_id>-`, der Bedarf `source` ist die App selbst, sonst nur MCP-Gateway,
KI-Gateway und Chat, nichts wird installiert; nur eine Sicht auf die lesenden Werkzeuge der
eigenen Quelle, ein Profil und der Assistent darauf, am KI-Gateway nur eine Freigabe. Die
Ampel der eigenen Quelle setzt nie die App: Sie ist ein Wert ohne Vorgabe, den der Assistent
erfragt -- der Vorschlag der App steht daneben, gewählt ist nichts; hat ein Mensch die Quelle
schon nicht-rot gestellt, gilt seine Ampel. So mitgebracht ist die Vorlage für den
tenant_admin des Mandanten frei; verändert oder in einem anderen Mandanten nicht. Die Seite
*Assistenten* zeigt erst die Karten der Plattform, dann die der Apps („von der App …“).

## Deutsche Zusammenfassung (1.10 — der Client einer App)

Eine App, die Nicht-Browser-Clients selbst prüfen muss (Forgejo bei
`git push` über HTTPS), kann im Manifest `identity.oidc_client` erklären.
Auf Anforderung des Betreibers (`oaap idp app`, nie bei der Installation)
legt der Connector dann **einen** vertraulichen Client `oaap-app-<instanz>`
im Realm des Mandanten an. Die Weiterleitungsadressen sind die erklärten
Pfade unter allen Namen der Instanz, immer mit `https://`. Die App bekommt
Issuer, Client-ID und Geheimnis als Plattformvariablen, nie einen
Verwaltungszugang zum Realm. Ein gefundener vertraulicher Client wird nur
ergänzt, ein öffentlicher abgelehnt; Adressen werden nie weggenommen.
Beim Entfernen der App wird der Client deaktiviert, nicht gelöscht. Was
die App aus den Gruppen macht (Forgejo-Admin, eingeschränkter Benutzer),
ist ihre Sache und gibt keine Plattformrolle.

## Deutsche Zusammenfassung (1.9 — eine Plattformrolle je Realm-Gruppe)

Der server_admin kann je Mandant eine Tabelle `role_map` schreiben:
Realm-Gruppe → Plattformrolle, erlaubt sind nur `guest`, `partner` und
`user`. Bei **jeder** Anmeldung über den Anmeldedienst gleicht OAAP ab:
Eine zugeordnete Rolle kommt dazu (mit Herkunft „Gruppe …“), eine Rolle
aus der Tabelle, deren Gruppe fehlt, endet. Von Hand vergebene Rollen
fasst der Abgleich nie an. Jede Änderung steht im Mandantenlog. Mit
offener Tür (Selbstregistrierung oder offener Broker) braucht eine
`role_map` eine Begründung.

## Deutsche Zusammenfassung (1.8 — Broker sind Türen)

Vor dem Realm eines Mandanten können weitere Anmeldedienste stehen
(Broker: Google, Entra, der Dienst eines Partners). Jeder lässt herein,
wen er kennt. OAAP liest die Broker mit den Schaltern aus 2.10, schreibt
sie aber nie. Eine Liste, die sich nicht lesen ließ, heißt „unbekannt“,
nicht „keiner“. **Geschlossen** ist ein Broker mit Domäne oder genau
einem Verzeichnis, oder wenn der Betreiber ihn mit Begründung so nennt;
alles andere ist **offen**. Ein offener Broker zählt für die Ablehnung
aus 2.8 wie die Selbstregistrierung. Gelesen wird täglich; eine neu
offene Tür steht im Mandantenlog und geht als Meldung `idp.door` hinaus.
E-Mail-Vertrauen und ein eigener Erstanmelde-Ablauf werden gewarnt.

## Deutsche Zusammenfassung (1.7 — was der Betreiber dem Mandanten-Admin zusätzlich gibt)

Der Mandanten-Datensatz bekommt das Feld `tenant_admin_may`: eine Liste von
Rechten, die der Server-Admin dem Mandanten-Admin **dieses einen Mandanten**
über seine Rolle hinaus gibt. Das erste und bisher einzige ist
`destinations` (siehe `oaap.net.destinations` 2.7.1). Schreiben darf es nur
der Server-Admin -- `oaap tenant allow <kürzel> destinations` bzw. `disallow`,
oder der Schalter im Portal --, nie für den eigenen Mandanten des Knotens.
Jede Änderung steht im Protokoll des Mandanten; `oaap tenant show` nennt das
Feld; ein unbekannter Name wird abgewiesen. Das Feld wandert mit dem
Mandantenarchiv.

## Deutsche Zusammenfassung (1.6 — derselbe Realm an neuer Adresse)

Bisher galt: Ändert sich der Aussteller (issuer) eines Mandanten, sind
alle Bindungen der Personen ungültig. Die einzige Ausnahme war der
Umzug. Am 07.11. kam auf oaap-test der zweite Fall vor, den OAAP
sicher erkennen kann: Der Realm bekam nur eine neue Adresse (https),
blieb aber derselbe. Ohne Umhängen wären alle als Fremde ohne Rechte
zurückgekommen.

**Neu:** `oaap idp provision` hängt die Bindungen selbst um, wenn
derselbe Konnektor denselben Realm anlegt und dessen **eigene Id beim
Anbieter** unverändert ist. Die Id ist der Beweis, nicht der Name: Ein
gelöschter und neu angelegter Realm bekommt eine neue Id, und seine
Personen sind andere. Für Mandanten, die vor 0.1.241 angelegt wurden
(ohne gespeicherte Id), wird je Person beim Anbieter nachgesehen. Nur
gefundene werden umgehängt; eine enge Vollmacht hängt niemanden um.
Bindungen anderer Mandanten werden nie angefasst.

## Deutsche Zusammenfassung (1.7, v0.4.2 — vier Einträge für die Instanz-Diagnose)

Das Mandantenprotokoll hält bisher **Zustandsänderungen** fest, nie
Lesevorgänge. RFC-0038 D2 fügt die erste Ausnahme hinzu, und sie begründet
die Regel, statt sie zu verwässern: Ein Diagnose-Fenster gibt jemandem das
**Log der App** — Inhalte, die die Plattform weder geschrieben hat noch
zuverlässig filtern kann. Deshalb wird hier das *Lesen selbst*
aufgeschrieben, obwohl sich nichts geändert hat.

Neu im Vokabular: `diagnose.opened` (mit der Dauer im `detail`),
`diagnose.closed` (vorzeitig geschlossen), `diagnose.expired` (die Zeit
war um, die Plattform hat geschlossen) und `instance.restarted` (die
Container wurden neu erzeugt, D4).

**Die Inhalte stehen nie drin.** Der Eintrag sagt, wer wann für wie lange
ein Fenster auf welcher Instanz geöffnet hat — er ist keine Kopie des
Gelesenen. Dieselbe Begründung wie bei `instance.export`: Dass der
Betreiber sich das Log auch per ssh holen könnte, ist ein Grund, warum
dieses Protokoll nicht vollständig sein kann — kein Grund, die Zeile
weglassen, die man schreiben kann.

## Deutsche Zusammenfassung (1.7, RFC-0037 — der Eintrag, der mehr trägt als sein Verb)

`instance.sideload` wird geschrieben, wenn ein **hochgeladenes** Paket in
eine Produktiv-Instanz installiert wird — aus dem Portal wie von der
Maschine. Sein `detail` nennt: neu oder Aktualisierung, die Fassung, die
Prüfsumme des Pakets und **im Wortlaut** jede Rahmenerweiterung, die
dabei bestätigt wurde.

Warum dieser eine Eintrag mehr trägt als die anderen: Es ist der einzige
Akt, bei dem die Plattform für die **Herkunft** des Codes nicht
einstehen kann — OAAP-Pakete sind nicht signiert (RFC-0019). An die
Stelle des Beweises tritt die Aufzeichnung, wer welche Bytes angenommen
hat. Und sie gehört dem Kunden, in das Protokoll des Kunden.


## Deutsche Zusammenfassung (0.5 — der Mandant ist ein Ort)

**Die Adresse.** Ein Mandant antwortet jetzt unter
`<kürzel>.<knoten>` — also etwa `cls.oaap.joomp.de`. Das ist keine
Erweiterung des Namensschemas, sondern die Stelle darin, die nie
gefüllt wurde: Instanzen heißen längst `<instanz>.<kürzel>.<knoten>`,
die Ebene dazwischen war leer. Der Standard-Mandant bekommt keine —
sein Kürzel ist die Abwesenheit eines Kürzels, also *ist* sein Ort die
Wurzel des Knotens. Frühere Kürzel antworten mit, solange ihre
Schonfrist läuft; ein Verein, der gerade umbenannt wurde, findet seine
Seite weiter.

**Dort antwortet das Portal, nicht eine zweite Anwendung.** Eine eigene
App hätte fünf Dinge neu erwerben müssen, die das Portal hat und die
getestet sind: das Launchpad, den Rollenfilter, den Gruppenfilter, die
Mandantengrenze und die Sitzung. Genau so entstehen die teuersten
Fehler dieses Codes.

**Zwei Regeln sind der eigentliche Inhalt:**

- **Der Host verengt, und zwar für jeden.** Wer über `cls.<knoten>`
  kommt, sieht die Apps dieses Mandanten und keine anderen — auch ein
  `server_admin`. Die Knotensicht ist einen Hostnamen entfernt. Eine
  Seite, die mehr beantwortet als die Adresse gefragt hat, ist die
  Art, wie ein Betreiber verwechselt, auf wessen Bildschirm er
  gerade schaut.
- **Ein Host, der einen Mandanten nennt, den es hier nicht gibt,
  liefert nichts.** Nicht die Betreibersicht, und keine leere Seite,
  die wie eine funktionierende aussieht. Und das gilt für das **ganze**
  Portal, nicht nur für das Launchpad — sonst antwortet ein Ort, den es
  nicht gibt, überall außer dort, wo jemand hingeschaut hat.

**Und die Wache, die vorher kommen musste.** Ein Mandanten-Kürzel und
der Name einer Instanz des Standard-Mandanten teilen sich denselben
Adressraum: beide wollen `<x>.<knoten>`. Bisher hat das niemand
gegeneinander geprüft — folgenlos, solange dort nichts antwortete, und
ab dieser Fassung nicht mehr. Beide Richtungen werden jetzt abgelehnt,
frühere Kürzel und frühere Instanznamen zählen mit.

Die Ablehnung ist dabei **wortgleich** mit der, die derselbe Name schon
von seiner eigenen Art bekommen hätte. Das ist Absicht: Klänge sie
anders, verriete gerade die neue Wache, was sie schützen soll.

## Deutsche Zusammenfassung (0.6 — der Mandant bekommt ein Gesicht)

**Vier Werte, kein Stylesheet.** Ein Mandant darf über seinen Ort vier
Dinge bestimmen: einen öffentlichen Titel, zwei Farben und ein Bild.
Mehr nicht — und das *Mehr nicht* ist die Anforderung, nicht eine
Sparmaßnahme. Wer ein eigenes Stylesheet mitbringen darf, kann jedes
Bedienelement auf einer Seite verschieben, verstecken oder fälschen, für
die die Plattform geradesteht. Vier Werte können das nicht. Deshalb darf
aus einem Design auch nur eine Liste von Werten entstehen, und eine
Farbe, die kein sechsstelliger Hex-Wert ist, wird abgelehnt: Ein Wert,
der ein Semikolon tragen kann, ist kein Wert.

**Der Titel ist ein zweites Namensfeld, mit Absicht.** Der `name` aus
1.1 ist der Klarname, und die Seite, die nach ihm fragt, verspricht
schriftlich, dass er im Haus bleibt. Der Titel steht auf der
Anmeldeseite — und die verlangt definitionsgemäß keine Anmeldung. Ohne
gesetzten Titel steht deshalb das **Kürzel** da, nie der Klarname. Das
Kürzel ist ohnehin öffentlich: Es steht im Hostnamen und damit im
Certificate-Transparency-Log, das jeder lesen kann.

**Das Logo ist ein Inhalt.** Es liegt in `oaap.data.files`, über seinen
Hash adressiert und unter dem Mandanten, dem es gehört — also in der
Sicherung, im Mandantenarchiv und in der Generalprobe, und für andere
Mandanten nicht adressierbar. Ausgeliefert wird es aber von einer Route,
die keine Sitzung verlangt, denn die Anmeldeseite hat keine. Die Kopie
dort ist **abgeleitet**: Sie wird nach Umstieg, Umbenennen und
Rückspielung neu geschrieben, und kein Archiv trägt sie. Ein Bild auf
eine Seite zu stellen, die jeder öffnen kann, macht es öffentlich — ein
öffentliches Verzeichnis sagt das, statt es anzudeuten.

**Kein SVG**, und entschieden wird nach dem **Inhalt**, nie nach dem
Dateinamen. Das Bild wird unter der Adresse dieser Plattform
ausgeliefert, und ein Bild, das ein Skript tragen kann, sitzt dort neben
der Sitzung jedes Benutzers. Das ist kein Urteil über den Betreiber, der
es hochlädt — es geht darum, was die Datei wird, sobald sie eine Adresse
unter unserem eigenen Namen hat.

**Zwei Regeln, die ein Design nicht brechen darf:**

- **Wer knotenweite Macht hält, sieht die Farben der Plattform** — auch
  am Ort eines Kunden. Man muss einer Seite ansehen können, dass man auf
  ihr den ganzen Knoten bewegen kann; eine eingefärbte Knotenverwaltung
  ist eine Seite, die man für die eines Kunden halten kann. Wessen Ort
  es ist, sieht der Betreiber trotzdem — und dass er als Betreiber
  darauf schaut.
- **Ein Design darf nie einen anderen Mandanten oder die Plattform
  nachahmen.** Titel und Bild sind frei wählbar, die **Adresse** nicht:
  Sie entsteht aus dem Kürzel und ist auf diesem Knoten eindeutig. Also
  steht sie neben dem Gesicht, auf jeder Seite, die es trägt — nicht als
  Zierde, sondern als Anker. Und der Name der Plattform verlässt die
  Seite nicht.

**Die Farbe wählt der Mandant, die Lesbarkeit die Plattform.** Zwei
Farben können kein Layout zerstören, aber sie können Text in seinem
eigenen Hintergrund verschwinden lassen. Zu einer hellen Kopfzeile wird
die Schrift darauf dunkel, und eine blasse Markenfarbe wird dort
abgedunkelt, wo sie als Text auf Weiß gelesen werden muss.

**Wer es setzen darf:** ein `tenant_admin` für **seinen eigenen**
Mandanten, ein `server_admin` für jeden. Einer Anfrage, die einen
Mandanten nennt, wird dabei nicht geglaubt — das Ziel wird aus der Rolle
des Aufrufers und seinem eigenen Mandanten berechnet, an jeder Tür.
Der Standard-Mandant bekommt kein eigenes Gesicht: Sein Ort ist die
Adresse des Knotens, und ein Knoten, der seine eigene Adresse verkleiden
könnte, wäre genau die Nachahmung, die dieser Abschnitt verbietet.

## Deutsche Zusammenfassung (0.7 — der Mandant darf sagen, wer hereinlässt)

Ein Mandant darf einen **eigenen Anmeldedienst** benennen. Der Anbieter
beantwortet, **wer** jemand ist; OAAP beantwortet weiterhin, **was** er
darf. Die Apps merken davon nichts.

**Das Anbieter-Objekt ist eine URL.** Nirgends steht „das Keycloak
hier". Genau diese eine Eigenschaft macht den späteren Umzug eines
Vereins auf einen eigenen Knoten zu einer Änderung statt zu einem
Projekt — und deshalb darf keine Fassung dieser Spezifikation ein Feld
einführen, das sagt, wo der Server steht.

**Das Client-Geheimnis steht NICHT in diesem Satz.** Die Datei ist auf
dem Knoten für jeden lesbar und reist im Mandantenarchiv mit; ein
Geheimnis in einer Sicherung ist ein Geheimnis in jeder Kopie dieser
Sicherung. Es liegt getrennt, und nur der Dienst, der die Anmeldung
durchführt, kommt daran.

**Der Kanal ist die Beglaubigung des Ausstellers.** Wer das Token über
den Rückkanal holt, darf sich die Signaturprüfung sparen — das erlaubt
OIDC Core ausdrücklich, weil TLS zum Token-Endpunkt schon beweist, wer
geantwortet hat. Dann ist der Kanal aber keine Stellschraube mehr,
sondern die einzige Beglaubigung: Ein aus dem Internet erreichbarer
`http`-Aussteller muss abgelehnt werden. Eine Signaturprüfung rettete
so eine Lage übrigens nicht — ein über denselben offenen Kanal geholtes
Schlüsseldokument ist genauso fälschbar wie das Token, das es prüfen
sollte.

**Die Bindung ist Plattformregel und keine Einstellung.** Eine
eingehende Anmeldung wird an `(Anbieter, Kennung, Mandant)` zugeordnet
und an sonst nichts. Über die E-Mail-Adresse zuzuordnen ist
Kontoübernahme durch Namensgleichheit; über den Benutzernamen dasselbe
mit Zwischenschritt. Der Mandant gehört zum Schlüssel, weil derselbe
Mensch in zwei Mandanten **zwei** Prinzipale ist.

**Eine gelöste Bindung ist kein Rückweg.** Wer sich danach erneut
anmeldet, ist ein **neuer** Satz mit den Vorgaberechten — denn eine
Bindung ist das Einzige, was sagt, wer jemand ist. Das muss man den
Leuten sagen, statt es sie herausfinden zu lassen. Und ein Satz ohne
Bindung und ohne lokales Passwort ist ein Satz mit Rollen und ohne Weg
hinein; der gehört stillgelegt.

**Was ein erster Login BEDEUTET, trägt der Mandant:** `eingang`
(Vorgabe — eine Identität und keine Rechte), `role` oder `groups`.
**Umlegen darf den Schalter nur der Betreiber.** Der Mandant sieht ihn,
und das Sehen ist keine Höflichkeit: Es ist das, was „nur der Betreiber
ändert das" ehrlich macht statt bloß still. Der Grund ist die geteilte
Maschine — wer sich selbst eine Tür öffnen könnte, öffnete sie auf
einer Maschine, die ihm nicht allein gehört, und der Betreiber erführe
es hinterher.

**Keine Behauptung des Anbieters wird je zu einer Rolle.** Eine
Realm-Gruppe darf höchstens auf eine Sichtbarkeitsgruppe abgebildet
werden, durch eine Zuordnung, die der Betreiber selbst schreibt. Und
die Liste der überhaupt vergebbaren Rollen ist eine **Erlaubnis**-Liste,
keine Verbotsliste: Eine Rolle, die die Plattform später bekommt, ist
sonst versehentlich vergebbar.

**`role` zusammen mit Selbstregistrierung wird abgelehnt**, außer es
wird ausdrücklich mit Begründung gesetzt — und die Begründung steht
danach im Protokoll. Jedes für sich ist vertretbar; zusammen
verschenken sie Rechte an jeden, der die Seite erreicht, und nichts
sonst im System würde es merken.

**Ein zweiter Faktor wird notiert, nicht behauptet.** Keycloak
entscheidet, ob eine Anmeldung einen braucht; OAAP erfährt nur, dass sie
geklappt hat, und schreibt auf, was behauptet wurde.

## Deutsche Zusammenfassung (0.9 — die Schalter im Raum, und die Wahrheit darüber)

Zwei Einstellungen eines Mandanten liegen gar nicht in diesem Satz:
**wer sich selbst anmelden darf** und **ob ein zweiter Faktor verlangt
wird**. Beide gehören dem Anmeldedienst — die Registrierungsseite ist
seine Seite, und den zweiten Faktor prüft er. 0.9 sagt, wie OAAP damit
umgeht, dass derselbe Schalter dadurch an zwei Orten steht.

**Was in unserer Konfiguration steht, hat der Raum gesagt — nicht
wir.** Wer die Schalter über einen Konnektor bewegt, schreibt
*danach* auf, was der Raum antwortet. Sagt der Raum etwas anderes, als
er zugesagt hat, ist das ein lauter Fehlschlag **und** der Satz des
Mandanten wird auf die Wirklichkeit gesetzt. Ein Fehlschlag darf den
Satz nicht falscher zurücklassen, als er vorher war.

**Eine Anweisung, die nicht ankam, wird nicht zur Absicht.** Beide
Hälften bleiben stehen — was jemand gewählt hat und was der Raum
zuletzt sagte — und ein Unterschied wird *benannt*, nicht stillschweigend
aufgelöst. Ein bloßes Nachlesen darf die gewählte Hälfte nicht
überschreiben, sonst löscht es den Unterschied in dem Augenblick, in
dem es ihn findet.

**Die offene Hälfte entscheidet.** Die gefährliche Kombination aus 2.8
— eine Rolle beim ersten Login *und* Selbstregistrierung — wird auch
dann abgelehnt, wenn nur der Raum offen ist und unser Satz das
Gegenteil behauptet. Und die Ablehnung sagt, welche Hälfte es ist.

**OAAP erzwingt keinen zweiten Faktor und darf nicht so tun.** Der Raum
entscheidet. OAAP schreibt auf, was der Anbieter *genannt* hat, und
sagt es im Protokoll, wenn der Raum einen verlangen soll und keiner
genannt wurde. Abgelehnt wird die Anmeldung deswegen nicht — eine
fremde Anmeldung zu verweigern, die man selbst nicht geprüft hat, ist
schlechter, als sie festzuhalten. Gelesen werden dabei die *Methoden*
(`amr`), nicht die Vertrauensstufe (`acr`): Keycloak antwortet auf eine
gewöhnliche Passwort-Anmeldung mit `acr=1`, und was diese Zahl bedeutet,
wird im Realm festgelegt und nicht hier.

**Ein Schalter, der weniger erreicht als sein Name verspricht, sagt das
einmal laut.** Gemessen an Keycloak 26.7.4: Wer neu dazukommt, wird nach
einem zweiten Faktor gefragt; wer schon da war, nicht.

## Deutsche Zusammenfassung (0.8 — die Plattform legt die Tür selbst an)

Bis 0.7 durfte ein Mandant **sagen**, wer ihn hereinlässt. Seit 0.8
darf die Plattform diese Tür auch **bauen**: Ein Knoten hält
*Konnektoren* — ein Produkt, eine Adresse und eine Vollmacht —, und
damit legt OAAP den Realm und den Client an, die das Anbieter-Objekt
eines Mandanten danach nennt. Das ist eine Sache des **Knotens**, nicht
eines Mandanten: Ein Anmeldeserver trägt meist jeden Verein auf der
Maschine, und eine Vollmacht, die Realms anlegen kann, gehört dem
Betreiber.

Ein Konnektor ist **vier Verben und keines mehr** (Fassung nennen,
Raum anlegen, Client anlegen, Aussteller buchstabieren). Was er noch
nicht kann, muss er **benennen** statt weglassen — eine fehlende
Fähigkeit soll sichtbar sein, bevor jemand sie braucht.

Die Regeln, die keine Einstellungen sind:

- **Verwalten ist nicht besitzen.** Es wird nichts gelöscht. Nie. Kein
  Realm, kein Client, kein Mensch. Einen Mandanten zu entfernen oder
  einen Konnektor zu vergessen rührt beim Anbieter nichts an — die
  Menschen im Raum eines Vereins gehören dem Verein.
- **Es entsteht nichts halb.** Die Fassung wird geprüft, **bevor**
  etwas angelegt wird; bei einer Antwort, die OAAP nicht versteht, wird
  abgebrochen statt geraten.
- **„Gehört uns nicht" ist nicht „ist nicht da".** Eine Ablehnung darf
  nie als Abwesenheit gelesen werden — auf einer geteilten Maschine ist
  das der Verein von jemand anderem. Und der Satz, der das sagt, muss
  an **jeder** Tür stehen, durch die er kommen kann, nicht nur an der
  ersten.
- **Die Vollmacht liegt bei ihrem Leser und keinen Schritt weiter** —
  und das ist ausdrücklich **nicht** der Dienst, der die Anmeldungen
  abschließt.
- **Wo eine festgenagelte Fassung nicht gelesen werden kann, nennt sie
  ein Mensch — und überall steht dabei, dass sie genannt wurde.** Das
  ist keine Lockerung, sondern der Rest einer Messung: Bei Keycloak
  26.7.4 steht die Fassung an einer Stelle, die einer engen Vollmacht
  ein beschnittenes Dokument zurückgibt. „Prüfbar" und „eng" gibt es
  dort nicht zusammen. Was bleibt, ist der Kern: Es entsteht nichts
  gegen eine Fassung, die niemand geprüft hat. Eine Behauptung schlägt
  eine Messung dabei nie.

## Deutsche Zusammenfassung (1.0 — ein Mandant kann diesen Knoten verlassen)

Ein Mandantenarchiv gab es seit RFC-0029 D5, und es sagte selbst, dass
es nicht zurückgespielt werden kann: einen Mandanten in einen
**laufenden** Knoten zu verschmelzen heißt, lauter Fragen still falsch
zu beantworten. 1.0 baut die andere Richtung, und die ist genau
deshalb lösbar, weil das Ziel **leer** ist.

Womit „leer" das tragende Wort ist — also wird es gesucht und nicht
behauptet. Vor dem ersten Schreibvorgang sucht die Plattform auf
diesem Knoten nach jedem Namen, den das Archiv mitbringt: dem
Mandanten, seinem Namen, **jedem früheren** Namen, jeder Instanz,
jedem Port, jedem Menschen. Was zusammenstößt, wird beim Namen
genannt. Ein Knoten, der nicht leer genug ist, bekommt eine Liste, mit
der jemand etwas anfangen kann, und keinen Satz über das Verschmelzen.

**Beim Bauen des Lesers fiel auf, was das Archiv nie getragen hat:**
den Datensatz des Mandanten selbst. Sein Name, sein Gesicht, seine
Regel für die erste Anmeldung, sein Anbieter — alles nicht in der
Datei, und niemandem aufgefallen, weil es bis jetzt keinen Leser gab.
Das ist das gewöhnliche Schicksal eines Formats, das niemand
zurückliest.

**Der Anbieter kommt mit und gilt nicht.** Sein Aussteller ist die
Adresse des Knotens, den der Mandant **verlässt**, und das Geheimnis,
mit dem dieser Knoten ihn benutzen könnte, liegt absichtlich nicht im
Archiv. Also wird er getragen, sichtbar gemacht und ausdrücklich nicht
in Kraft gesetzt. Ein Satz, den jemand liest und dem nichts entspricht,
ist derselbe Fehler wie in 0.9 — nur eine Ebene höher.

**Und die zweite Hälfte des Schlüssels zieht mit um.** Eine Person
hängt an `(Anbieter, Subjekt, Mandant)`. Gemessen: das **Subjekt**
übersteht den Umzug unverändert — das hatte RFC-0041 §5.0 geprüft —,
der **Aussteller** nicht, denn der ist die Adresse eines Knotens, und
der Knoten ist das, was umgezogen ist. Ohne Reparatur wäre jedes
Mitglied am neuen Knoten ein Fremder gewesen: erste Anmeldung,
Eingang, Rollen weg. Der Umzug hätte ausgesehen, als hätte er
funktioniert.

Umgehängt wird deshalb in genau einer Lage und sonst nie: wenn der
mitgebrachte Anbieter durch einen neuen abgelöst wird. Nur dann kennt
die Plattform beide Hälften aus dem eigenen Datensatz. Jeder andere
Wechsel des Ausstellers macht die Bindungen weiterhin ungültig — es
hat niemand versprochen, dass die Subjekte einer anderen Autorität
dieselben Menschen benennen.

**Der Export des Raumes ist ein Geheimnis und wird gezählt.** Die
Datei trägt das Client-Geheimnis und jeden Passwort-Hash: `0600`,
niemals im Datenverzeichnis der Plattform, niemals über eine
bestehende Datei, niemals als gewöhnlicher Download. Und sie wird
nicht geglaubt, sondern gezählt: vorher den Raum fragen, hinterher die
Datei zählen, bei einer Differenz die Datei wegwerfen.

> Warum diese Regel nicht selbstverständlich ist, hat die Maschine
> gesagt. Von drei Türen zu einem Realm-Export schreiben **zwei** eine
> Datei, die tadellos aussieht und **keinen einzigen Menschen**
> enthält — und keine der beiden meldet einen Fehler.

**Die andere Seite wird nicht angefasst.** Eine Übernahme greift nicht
auf den Knoten, von dem sie kommt, und löscht dort nichts. Bis ein
Mensch drüben loslässt, gibt es den Verein zweimal — und das wird
gesagt, statt es entdecken zu lassen.

## Deutsche Zusammenfassung (1.0.1 — die Adresse antwortet sofort)

Nach `tenant create` (Maschine und Portal) schreibt die Plattform jetzt
selbst die Gateway-Sites und lädt das Gateway neu, sobald der Datensatz
und sein Protokolleintrag stehen. Vorher gab es bis zum nächsten
`external set` oder Update einen TLS-Fehler an der neuen Adresse.
Scheitert das Neuladen, bleibt der Mandant bestehen, und die Antwort sagt
in einem Satz, was zu tun ist. Ohne externen Namen gibt es nichts zu tun.

## Deutsche Zusammenfassung (1.2 — die Tür im Portal)

Die Seite „Abfluss“ im Portal zeigt dasselbe wie `oaap tenant egress` und trägt dieselben
Handlungen. Der Mandanten-Admin sieht seinen Mandanten und kann ihn schließen. Öffnen, ausnehmen
und Ziele erlauben bleiben beim Server-Admin. Jeder Knopf geht über den Spool, und der Knoten
prüft Rolle und Mandant aus dem Konto der Person. Ein fremder Mandant wird beantwortet wie einer,
den es nicht gibt.

## Deutsche Zusammenfassung (1.1 — der geschlossene Mandant)

Ein Mandant ist offen oder geschlossen. Geschlossen heißt: Seine Instanzen bauen von sich aus
keine Verbindung auf, weder ins Internet noch ins LAN noch zum Knoten. Schließen darf der
Mandanten-Admin, öffnen und ausnehmen nur der Server-Admin mit Begründung, alles steht im
Mandanten-Log. Eine Generalprobe ist immer geschlossen, im Manifest lässt sich nichts davon
ändern. `oaap tenant egress <label>` zeigt, auf welchen Wegen Daten trotzdem hinauskommen.
Vorerst geht das nur über die Kommandozeile, die Tür für den Mandanten-Admin kommt mit der
Portal-Seite (RFC-0068 Stufe 4).

## Deutsche Zusammenfassung (1.0.2 — Benutzernamen tragen das Kürzel)

Konten, die beim ersten Login über einen Anbieter entstehen, heißen
in jedem Mandanten außer dem Standard-Mandanten `<kürzel>.<vorschlag>`
(`sgl.max`). Vorher bekam der zweite `max` knotenweit ein `-2` — ein Name,
den niemand gewählt hat, und ein Hinweis an Kunde B, dass es bei Kunde A
ein `max` gibt. Bestehende Konten bleiben unverändert, der Standard-Mandant
behält schlichte Namen, nach einer Umbenennung des Mandanten bleibt das
alte Kürzel stehen: der Name ist nur ein Name, der Anker ist die Kennung.

## Deutsche Zusammenfassung (1.4 — Postfach im Realm)

Hat der Knoten ein Postfach, bekommt jeder Realm, den OAAP anlegt, es eingetragen und
verschickt deutschsprachige Mails (Passwort zurücksetzen, Konto aktualisieren) mit dem
Mandantennamen als Absendernamen. Ohne Postfach sagt `idp provision`, dass der Realm
keine Mail verschickt und wie man das ändert.

## Deutsche Zusammenfassung (1.5 — die Clients eines MCP-Gateways)

Ein Konnektor legt auf Wunsch des Betreibers — Befehl oder Knopf, nie bei der
Installation — die zwei Clients an, die ein Gateway braucht: `oaap-mcp-<instanz>`
(vertraulich, nur Token-Tausch, Audience = Plattform-Client des Mandanten) und
`oaap-mcp-<instanz>-login` (öffentlich, PKCE, Rücksprung nur auf
`http://localhost:33418/callback`, Audience = Gateway-Client). Nur in einem Realm,
den derselbe Konnektor angelegt hat, und nur, wenn der Plattform-Client dort
existiert. Es gelten die Regeln von 2.9: Version zuerst, Plan vorher, Probelauf
ruft nichts, nichts wird gelöscht. Abschalten und Entfernen der Instanz setzen
beide Clients auf „deaktiviert“. `oaap tenant check` fragt jetzt beim Anbieter
nach, ob der Client eines Mandanten da und aktiv ist.

## Deutsche Zusammenfassung (1.11 — wer die Clients eines Gateways anfordern darf, L4)

Die beiden Clients eines MCP-Gateways (2.9.1) darf jetzt auch der
`tenant_admin` des Mandanten der Instanz anfordern, nicht nur der Betreiber.
Der Auftrag nennt nur Instanz und an/aus: Konnektor, Realm und Client-Namen
stehen fest, das Geheimnis des Konnektors bleibt beim Betreiber. Der Host
prüft Rolle und Mandant noch einmal.

## Deutsche Zusammenfassung (1.12 — Rezepte für einen bestehenden Mandanten)

Ein Profil baut einen neuen Mandanten. Ein **Rezept** erledigt einige
derselben Schritte in einem Mandanten, den es schon gibt, zum Beispiel die
Einstellungen für Apps, die von Hand installiert wurden (RFC-0109, Stufe 1).

- **Erlaubte Schritte:** Konfiguration, Destination, Einrichtungstür,
  manuell, Sicherung. Nie Mandant anlegen oder formen und nie Anmeldedienst.
  Eine App installiert ein Rezept nur, wenn sein Bedarf `install: true` sagt.
- **Bedarfe nennen Apps.** Der Knoten setzt `{n}` (Name der Instanz) und
  `{n_key}` (Schlüssel). Es zählen nur Instanzen **dieses** Mandanten; eine
  einzige ist vorgewählt. Eine fremde Instanz wird abgelehnt, auch über
  ihren Schlüssel.
- **Erst die Vorschau.** Ein Konflikt hält den Lauf an, bevor etwas
  geschieht, und es entsteht kein Lauf.
- **Läufe** heißen `r-…` und liegen neben den Aufbauten. Rückgängig nimmt
  nur, was dieser Lauf anlegte. Das Protokoll sagt `tenant.recipe.*`.
- **Wer darf:** In Stufe 1 nur der Betreiber, über die Kommandozeile.
  Freigabe und tenant_admin folgen in Stufe 2.

## Deutsche Zusammenfassung (1.13 — Rezepte, Stufe 2: Freigabe und Werte aus der App)

- **Werte aus der App:** Ein Parameter der Art `setup_item` wird aus der
  Liste gewählt, die die App über ihre Einrichtungstür nennt
  (`GET ?kind=…` ohne id: Kennung, kurzer Titel, Ampel, nie ein
  Zugang). Die Ampel (`light`) folgt dem gewählten Modell und darf nie
  strenger sein als das, was es erreichen kann.
- **Freigabe:** Der Betreiber gibt ein Rezept für einen Mandanten frei
  (`recipe:<id>@<Hauptversion>` in `tenant_admin_may`, Kommandozeile
  `oaap tenant allow <kürzel> recipe:<id>` oder auf „Aufbau“). Eine neue
  Hauptversion braucht eine neue Freigabe.
- **tenant_admin:** führt ein freigegebenes Rezept im **eigenen**
  Mandanten aus, wenn jeder ausgefüllte Schritt in seinem Bereich liegt.
  Sonst lehnt der Knoten vor der Vorschau ab und nennt den Schritt.
  Rückgängig geht im eigenen Mandanten immer, auch nach Rücknahme der
  Freigabe.

## Deutsche Zusammenfassung (1.14 — Rezepte, Stufe 3: Anfragen, SAP SSO, Rezepte in Profilen)

- **Anfragen an den Betreiber:** Der Betreiber benennt einen Posteingang
  (eine Vorgänge-Instanz im eigenen Mandanten des Knotens). Ein
  `tenant_admin` fragt auf „Einrichten“ an; die **Plattform** schreibt
  die Anfrage als Vorgang durch die Knotentür der App – der Mandant
  braucht dort nichts. Mit dabei ist nur, was er eintippte, und die
  Vorschau, wie er sie sah. Ohne Posteingang geht sie als Nachricht
  `recipe.request` an den Betreiber. Antworten im Vorgang (nie interne)
  stehen auf „Einrichten“; eine Freigabe beantwortet die Anfragen nach
  dem Rezept.
- **Neue Schritte:** `idp.claim` (Attribut nur für Admins änderbar,
  Client Scope, Default-Scope – nur hinzufügen, nie löschen), ein
  Fingerabdruck, den ein Mensch vergleicht und **mit dem Wert** bestätigt
  (`server.compared`), die Destination mit Principal Propagation, gepinnt
  auf genau diesen Wert, der Kettentest (`destination.check`) und
  `destination.bind`, das die Person erst nach dem Kettentest
  durchreicht.
- **Rezepte in Profilen:** `recipe.apply` wird beim Lesen des Profils zu
  den Schritten des Rezepts; der Aufbau merkt sich die Prüfsumme der
  Rezeptdatei.

## Deutsche Zusammenfassung (1.15 — der Betreiber beantwortet eine Anfrage)

Jede offene Anfrage kann der Betreiber auf „Aufbau“ (oder mit
`oaap tenant recipe close`) **erledigen** oder **ablehnen** – eine
Ablehnung mit einem Satz, warum. Das geht auch ohne Posteingang. Der
Mandant liest die Antwort auf „Einrichten“; war die Anfrage ein
Vorgang, wird er mit dem Satz geschlossen.

## Deutsche Zusammenfassung (1.19 — Domain im Portal, Apps unter der Domain verbergen)

- Der Server-Admin ordnet die Domain eines Mandanten jetzt auch im Portal zu: Mandanten → Domain.
  Dort prüft, schaltet ab und entfernt er sie. Der Knoten nimmt das nur vom Server-Admin an.
- Einzelne Apps lassen sich unter der Domain verbergen. Sie antworten dann nur unter dem Namen
  des Knotens; unter der Domain kommt nichts. Ein eigener Name der App bleibt bestehen.

## Deutsche Zusammenfassung (1.18 — die Domain wird überall gedruckt und täglich geprüft)

- Eine wartende Domain prüft der Knoten jeden Morgen; passt DNS, wird sie aktiv. Eine aktive
  schaltet der Zeitgeber nie ab, er schreibt nur auf, was DNS sagt.
- Mails, die Adresse auf Anmeldeseite und Portal und Links im Portal nennen die Domain, solange
  sie gilt. Apps bekommen die neuen Namen bei ihrem nächsten Start.

## Deutsche Zusammenfassung (1.17 — die eigene Domain eines Mandanten)

- Der Betreiber kann einem Mandanten eine eigene Domain geben
  (`oaap tenant domain bec bec.brandeis.de`). Sie gilt erst, wenn die Domain und ein
  zufälliger Name darunter auf dieselbe Adresse zeigen wie der Name des Knotens.
- Dann ist die Domain der Ort des Mandanten (Startseite, Anmeldung mit seinem Anbieter),
  und `<instanz>.<domain>` ist jede seiner Apps. Sonst antwortet darunter nichts.
- Das Anmelde-Cookie gilt für die Domain, nie für den Knoten. Die Namen unter dem
  Knoten antworten weiter; gedruckt wird zuerst die Domain.
- Der Anbieter kommt auf der Domain zurück; ein vom Connector angelegter Client bekommt
  die Adresse beim nächsten `oaap idp provision`.

## Deutsche Zusammenfassung (1.16 — Anleitungen mit Zeilen und Dateien am Schritt)

Der Text eines Schritts, bei dem ein Mensch etwas tut, behält seine
Zeilenumbrüche – nummerierte Anleitungen stehen als Liste da. Mit `offer`
bietet die Seite die Dateien dazu direkt am Schritt an: die
Zertifizierungsstelle des Mandanten (für STRUST) und ein Musterzertifikat
(für CERTRULE). Das Rezept „SAP SSO einrichten“ 1.1.0 teilt die Arbeit der
SAP-Basis in fünf einzelne Schritte.

## Deutsche Zusammenfassung (1.21, RFC-0117 Stufe 2)

Ein Rezeptlauf nennt der Einrichtungstür seine Vorlage; der Export eines
Assistenten trägt sie als `from`. Auf der Seite „Assistenten“ liest „Aus Datei“
eine Austauschdatei: Mit `from` und einer Vorlage, die die Person hier starten
darf (gleiche Hauptversion), öffnet sich die Vorlage mit den Werten der Datei
vorausgefüllt; sonst sagt ein Satz, warum nicht. Gespeichert wird erst mit
„Anlegen“. Assistenten, die noch im Chat liegen, übernimmt der Chat selbst.

## Deutsche Zusammenfassung (1.22, RFC-0115 Stufe 3)

Ein tenant_admin fragt auf der Gesundheitsseite seines Mandanten eine eigene Domain beim
Betreiber an. Geprüft wird nach den Regeln des Bindens, das DNS gleich mit; das Ergebnis
steht in der Anfrage. Sie geht wie jede Anfrage in den Posteingang des Betreibers, der Stand
steht auf „Einrichten“. Binden bleibt Sache des Betreibers. Wird die Domain aktiv, beantwortet
die Plattform die Anfrage selbst.

## Deutsche Zusammenfassung (1.25 — Prompts in App-Vorlagen, RFC-0119 Stufe 3a)

Ein Bedarf eines Rezepts kann jetzt `min_version` nennen. Läuft die gewählte App in einer älteren
Version, sagt die Vorschau „erst die App aktualisieren“, und nichts läuft. Die Sicht einer
App-Vorlage darf zusätzlich zu den lesenden Werkzeugen die Prompts der eigenen App nennen
(`"prompts": {"server": "{source_key}"}`, nichts anderes). Dafür muss der Bedarf des MCP-Gateways
`min_version: 0.42.0` sagen, denn erst dieses Gateway nimmt Prompts bei der Einrichtung an.
Referenz 0.1.344. Die zehn Vorlagen der Apps mit Prompts nennen sie.

## Deutsche Zusammenfassung (1.26 — schreibende Werkzeuge in App-Vorlagen, RFC-0119 Stufe 3b)

Die Sicht einer App-Vorlage darf schreibende Werkzeuge der eigenen App nennen (`writes`). Jedes
bekommt ein eigenes Häkchen, und keines ist vorab gesetzt. Der Assistent zeigt sie im Schritt
„Was fehlt“ in einem eigenen Kasten „Darf schreiben“. Was nicht angehakt ist, kommt gar nicht in
die Sicht. Nur dann darf das Zugangsprofil des Chats bis `write` reichen. Nötig ist das MCP-Gateway
ab 0.43.0. Im Chat bestätigt die Person jeden schreibenden Aufruf. Das erzwingt der Chat, das
Gateway hält es fest. Die Vorlage bleibt frei. Nachtrag zu 1.25: Ein Assistent darf
`commands: true` tragen, wenn seine Sicht die Prompts der App nennt. Nur dann bietet der Chat sie
mit `/name` an. Referenz 0.1.345; Vorgänge 0.19.0 mit Vorlage 2.0.0.

## Deutsche Zusammenfassung (1.28 — Schalter „Apps dürfen einladen“, RFC-0126 Stufe 1)

Ob Apps im Mandanten Personen einladen dürfen, entscheidet der `server_admin`
mit `oaap tenant people <mandant> on|off`. Anfangs ist das aus. Beim
Einschalten bereitet der Konnektor den Realm des Mandanten vor: Er legt die
Markierung im Benutzerprofil an (nur Admins dürfen sie setzen und sehen), die
Gruppe `oaap-invited` und den Client `oaap-people` mit genau drei Rechten, und
er schaltet „Passwort vergessen“ ein. Das Geheimnis dieses einen Realms
bekommt identity. Beim Ausschalten wird der Client deaktiviert, nicht
gelöscht. Wer schon eingeladen ist, behält seinen Login.

## Deutsche Zusammenfassung (1.29 — der Client einer App aus Portal und Aufbau)

Den eigenen Client einer App im Realm des Mandanten (2.9.2) legt jetzt
nicht nur `oaap idp app` an, sondern auch der Knopf auf der Karte
„Anmeldung über den Realm“ im Portal (Betreiber oder Verwaltung des
Mandanten der Instanz; die Anfrage wählt nur an/aus) und im Aufbau der
Profilschritt `idp.app` mit dem einen Argument `name`. Alle drei rufen
dieselbe Funktion. Ein Rückbau lässt den Client stehen; beim Entfernen
der Instanz wird er abgeschaltet, nie gelöscht.

`when` an einem Profilschritt darf eine Liste von bis zu vier Haken sein,
die alle gesetzt sein müssen, z. B. `["with_wiki", "with_realm"]`.

## Deutsche Zusammenfassung (1.30 — eigene Namen unter der Mandanten-Domain, RFC-0115 §17)

Einen eigenen Namen unter einer wartenden oder aktiven Mandanten-Domain bekommt nur eine Instanz
dieses Mandanten. Kommandozeile und Portal lehnen ihn für jede andere ab und nennen den Mandanten.
Eine Domain wird nicht gebunden und nicht aktiv, solange eine fremde Instanz einen Namen darunter
hat; der Satz nennt sie. Ein fremder Name aus einer älteren Registry bekommt keine Seite im Gateway.
Hält eine Instanz des Mandanten die Domain selbst (die Webseite), steht dort sie statt des Ortes;
wohin der Ort dann zieht (D11), ist noch nicht gebaut. Referenz 0.1.389.

## Deutsche Zusammenfassung (1.38 — Hauptadresse und Portalname im Portal)

Im Portal unter **Mandant → Adressen** setzt der Mandanten-Admin die Hauptadresse und den
Portalnamen seines eigenen Mandanten, der Server-Admin für jeden außer dem Standard-Mandanten. Der
Knoten bestimmt den Mandanten aus dem Konto der Person, nicht aus der Anfrage, und startet die
betroffene App neu, damit sie ihre Adresse kennt. Das Mandantenlog nennt die Person, die
Gesundheitsseite zeigt die Hauptadresse. Referenz 0.1.523.

## Deutsche Zusammenfassung (1.37 — Hauptadresse und Portalname, RFC-0115 §18)

`oaap tenant front <kennung> <instanz>` legt eine Instanz auf die Adresse des Mandanten (und auf
seine Domain): Sie wird dort ausgeliefert, nicht umgeleitet. Das geht nur mit einer App, die das in
ihrem Manifest anbietet (0.33 `front`, beim Webbaukasten Normalfall und Ausgabe, nie die Redaktion),
nie im Standard-Mandanten und nie mit einer Probe. Das Portal antwortet dann unter
`portal.<adresse>`; dieser Name antwortet immer, auch ohne Hauptadresse. Mails, Gesicht, Portal-Link
der Apps und Mandantenwechsler nennen ihn. Den Portalnamen wählt der Mandant
(`oaap tenant portal-name`), der alte antwortet noch 30 Tage; er ist als Instanzname gesperrt und
kein Geheimnis. Das Anmelde-Cookie bekommt die Webseite nur, wenn ihr Manifest es verlangt. Tore
und Kopplungstür bleiben auf der Mandantenadresse. Referenz 0.1.522.

## Deutsche Zusammenfassung (1.31 — der Kurzlinkdienst des Mandanten, RFC-0144 Stufe 1)

Der Mandant benennt genau eine Produktivinstanz als seinen Kurzlinkdienst
(`oaap tenant shortlinks <mandant> <instanz>`). Vorher prüft die Plattform:
eigener Mandant, Produktivkanal, keine Probe, `provides: [shortlinks]` im
Manifest, und `about` antwortet mit dem Vertrag. Jede Änderung steht im
Mandantenlog. Fällt der Dienst später weg, antworten die Türen der Apps 404.

## Deutsche Zusammenfassung (1.32 — der Kurzlinkdienst im Portal)

Den Kurzlinkdienst benennt jetzt auch der tenant_admin selbst, in den
Mandanten-Einstellungen unter „Kurzlinks“ (der server_admin für jeden
Mandanten). Es gelten dieselben Prüfungen wie an der Kommandozeile, und jede
Änderung steht im Mandantenlog.

## Deutsche Zusammenfassung (1.34 — der erste Owner in die Gruppe des Teams)

Legt der Mandanten-Admin ein Team an, nimmt die Plattform den ersten Owner
einmal in die Realm-Gruppe `/Teams/<kurzname>` auf (Entscheidung D9 von
Jörg, 05.12.2026). Dafür hat der Konnektor das Verb `team_owner`, die zweite
enge Tür durch „OAAP ändert keine Personen“ nach `invited_users`: eine
Mitgliedschaft, nur in `/Teams/…`, nur für eine Person, die es im Realm gibt,
erkannt an ihrer Bindung, nie über den Namen; nichts wird entfernt. Klappt es
nicht, bleibt das Team und der Grund steht dabei. Weitere Mitglieder pflegt
der Mandanten-Admin im Realm.

## Deutsche Zusammenfassung (1.44 — die Tafel an der Maschine, RFC-0165)

Ein Rezept darf am Assistenten auch `board` nennen: welche Werte neben einem Etikett erscheinen. Die Plattform reicht das wie `context`
unverändert weiter. Das MCP-Gateway muss dafür mindestens 0.65.0 sein.

## Deutsche Zusammenfassung (1.43 — ein Assistent, der seinen Ort verlangt, RFC-0164)

Ein Rezept darf am Assistenten jetzt auch `context` nennen: welche Karten er verlangt und welche Felder sie füllen. Die Plattform
reicht das unverändert weiter, wie das Bedienfeld. Das MCP-Gateway muss dafür mindestens 0.64.0 sein.

## Deutsche Zusammenfassung (1.41 — eigene Inhalte eines Mandanten, RFC-0161 Stufe 2)

Ein Mandant kann eigene Vorlagen hochladen oder aus einer App speichern, zum Beispiel einen Flow aus Node-RED oder einen
Assistenten. Eingerichtet werden sie mit Vorschau und Rückbau wie jede andere Einrichtung.

- Vorlagen ohne Programmcode benutzt der Mandanten-Admin frei.
- Enthält eine Art Programmcode (ein Flow), erlaubt der Betreiber diese **Art** einmal je Mandant: auf der Seite *Aufbau* oder mit
  `oaap tenant allow <mandant> content:nodered-flow`. Eine einzelne Datei gibt er nicht frei, weil sie sich jederzeit ändern kann.
- Nimmt er die Erlaubnis zurück, bleibt das Eingerichtete stehen und lässt sich weiter zurückbauen.

## Deutsche Zusammenfassung (1.40 — eine App bringt ihre Einrichtung mit, RFC-0161 Stufe 1)

Eine App darf ein eigenes Rezept für „Einrichten“ mitbringen, das auch andere Apps installiert und einrichtet. Es ist nie
frei: Der Betreiber gibt es je Mandant frei und sieht dabei, welche Inhalte mitkommen und ob Programmcode dabei ist. Die App
darf dabei nur Eigenes weitergeben: eigene Inhalte, eigene Werte, den eigenen MQTT-Bereich. Schreibende Werkzeuge und Ampeln
entscheidet weiter ein Mensch. Neu sind der Eintrag `content`, der Schritt `instance.rights` und bei `app.config` die Angabe
`address_of`: die Adresse einer anderen Instanz, ausgerechnet, wenn der Schritt läuft.
