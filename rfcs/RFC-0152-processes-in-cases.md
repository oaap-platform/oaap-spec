# RFC-0152: Processes in Cases — a Model as Guardrail, a Context That Grows, Roles Resolved by Organisational Unit, Forms Defined by the Process

- **Status:** **Accepted (2026-12-14)**. D1–D12 decided by Jörg one by one, all as
  recommended („Lass uns die Punkte einzeln durchgehen“, §12). Stage 0 measured (§13.1);
  stage 1 built as `vorgaenge` 0.26.0, the form in the chat as 0.27.0, both measured on
  `oaap-test` (§13.2), 2026-12-14. Stage 2 built as `vorgaenge` 0.28.0 with the holders in
  the app instead of the twin (way 1, Jörg 2026-12-14), the leading case D12 measured (§13.3).
  Stage 3 built as `vorgaenge` 0.29.0 and `webbau` 0.11.0 (the block „Prozessformular“),
  the chain from a site to the first step measured on `oaap-test` (§13.4). Stage 4 built as
  `vorgaenge` 0.30.0 (parallel paths, deadlines, boundary and wait timers on a tick,
  resubmission, status notes, the process view with a diagram drawn from BPMNDI, events),
  measured on `oaap-test` with real timers (§13.5) Stage 5 built as `vorgaenge` 0.31.0 (call activity and child cases,
  service tasks through platform destinations, start with timer or gate message), measured
  on `oaap-test` with real timers and a real destination (§13.6); all stages built.
- **Date:** 2026-12-14
- **Authors:**
  - Jörg: the idea I-78, 2026-11-26 (BPMN as the process and decision logic, a lead agent
    that runs the case, a context as JSON that grows with every step, forms with several
    people, resubmission, status updates, richer areas); the order to pull it forward,
    2026-12-14: „Auch bitte nochmal unsere Ideen zu bpmn getriebenen Prozessen und Workflows
    raus, die dann in den Vorgängen bearbeitbar und beobachtbar werden“; the idea I-95, the
    same day: „wie wir zu den Rollen bestimmte Teams und Personen ermitteln, wenn ein Prozess
    lokationsbezogen ist. Beispielsweise die Prüfung eines Angebotes in Abhängigkeit von einer
    Organisationseinheit“; the forms, the same day: „dass wir aus der Webseite heraus ein
    Formular aufrufen können und die Formularfelder im Prozess definiert werden“. The order
    to write this draft: „Ja, schreib die zwei RFC-Entwürfe“.
  - Claude: inventory, design.
- **Depends on:**
  - RFC-0061 and the app `vorgaenge` (0.25.1): cases, entries, queues (Bereiche), members,
    `subkind`/`fields`.
  - RFC-0134 (a lead and its team; tasks and their results; closing and review).
  - RFC-0135 (gates): the typed field list in `gates.py`.
  - RFC-0105 (specialists in cases), RFC-0117 (assistants).
  - RFC-0131 (teams as realm groups `/Teams/<slug>`).
  - RFC-0120 / RFC-0125 (the twin: asset types, hierarchies, relations).
- **Relates to:**
  - RFC-0153 (mail into cases): child cases are defined here (§7) and used there.
  - RFC-0151 and the app `webbau` (forms on a public site).
  - RFC-0146 (Node-RED): later the executor of automatic steps (§6.5).
  - RFC-0127 (events): every step is an event.
  - I-77 (a person responsible for each agent), I-80 (decision models), I-94 (hashtags).

## Summary

A tenant defines a **process** in BPMN: steps, decisions, timers, who does what (lanes =
roles), and which **fields** each step needs. A **case** in `vorgaenge` can run a process in
one fixed version. The platform does not become a full workflow engine. It is a **guardrail**:
it enforces what can be checked (required fields, who may finish a step, deadlines) and leaves
the judgement at a decision to the case's lead — a person or an agent — who writes the reason
into the case.

Three things make it usable in practice:

1. A **context** per case: typed fields that grow step by step, from the same field list the
   gates use. The context is what a form shows, what the lead reads, and what the next process
   receives.
2. **Roles are resolved by organisational unit.** A step says "offer review"; it never names a
   person. The tenant keeps its units as a tree in the twin and says who holds a role for which
   unit. At run time the platform looks in the unit given by the context, then upwards; the
   result and the path go into the case.
3. **Forms come from the process.** The fields of a step are the form for that step — in the
   case page, in the chat, and for a start step also on a public web page made with `webbau`.

Every case with a process can be **watched**: the diagram shows where it stands, a process
view counts the cases per step, overdue ones and those waiting.

## 1. Facts (read 2026-12-14)

- **Cases** (`vorgaenge` 0.25.1, `store.py`): table `cases` with `kind` (`bug`, `question`,
  `idea`, `change`, `internal`), `queue`, `status`, `tech` (JSON). Since RFC-0134 a case may
  carry `subkind` and free `fields` in `tech` (flat keys `a-z0-9_`, JSON values up to four
  levels, ≤ 60 keys, ≤ 40 000 bytes) — **untyped**, no schema, nobody checks which fields a
  given `subkind` must have.
- **Entries** (`entries`) are the history: actor, type, text, `data` (JSON). Tasks to
  specialists and their results are `consults` of kind `task` (RFC-0134).
- **Queues** (Bereiche) have members of kind `handler` or `clearing`, a first responder, a
  light, a review share and a reviewer.
- **The lead's rules** (RFC-0134 §13) are text in the lead's instruction — the informal first
  form of I-78.
- **Typed fields exist once:** `gates.py` (RFC-0135) has a field list with types `text`,
  `number`, `timestamp`, `date`, `yesno`, `choice`, `required`, `max`, description and sample,
  used by the template and by the check — "one list, two readers".
- **Forms on a site:** `webbau` 0.3.0 publishes a contact form without script; `POST
  /_form/send` creates a case of kind "question" through the platform door
  `/platform/cases/submit` (`OAAP_CASES_KEY`), with honeypot, rate limit and an outbox. Its
  fields are fixed (name, mail, phone, message, consent).
- **Organisational units:** none. Neither the reference, the apps nor the twin have a unit, a
  location or a cost centre as a structure. Teams exist as realm groups (RFC-0131); persons
  bound to an instance (RFC-0143) have operating roles, not business roles.
- **Engines and modellers** (from I-78, **not yet checked**): modeller `bpmn-js` (its licence
  asks for a visible bpmn.io logo), engines Flowable (Apache 2.0) and Operaton (a fork of
  Camunda 7); Camunda 8 is no longer open source. Stage 0 checks the licences.

## 2. Words

| Term | Meaning |
|---|---|
| **Process** | a BPMN model with OAAP extensions (§3), owned by a tenant, versioned |
| **Version** | an immutable published state of a process; a case keeps its version to the end |
| **Step** | a BPMN element the guardrail knows: task, decision (exclusive gateway), timer, call (sub-process), start, end |
| **Lane / role** | who does a step, named by role (`offer-review`), never by person |
| **Context** | the typed fields of one case; grows with each step |
| **Form** | the fields a step reads and writes, shown to whoever does the step |
| **Unit** | an organisational unit in the twin: company, location, department … as a tree |
| **Holder** | a person, a team or a specialist that holds a role for a unit |
| **Lead** | the case's responsible party (RFC-0134): decides at decisions without a rule |

## 3. The model

**The format is BPMN 2.0 XML**, the only stored form. The modeller writes it, the guardrail
reads it, the view draws it. OAAP adds attributes in its own namespace
(`xmlns:oaap="urn:oaap:bpmn:1"` — a URN, because the project owns no domain for it):

- on the process: the field list of the context (same types as `gates.py`, §4), as
  `<oaap:field name= type= …/>` elements in `bpmn:extensionElements` (stage 0, F2: the
  JSON attribute `oaap:fields` first proposed also survives, but the modeller writes it
  as `&#34;`-escaped text no one can read);
- on a task: `oaap:role`, `oaap:unitField` (which context field names the unit),
  `oaap:writes` and `oaap:requires` (field names), `oaap:prompt` (what an agent is told),
  `oaap:deadline` (an ISO duration);
- on a decision: `oaap:question` and per outgoing flow `oaap:option`; optionally
  `oaap:rule` (§6.2);
- on a start event: `oaap:public="true"` makes it a start form for a site (§8).

**The subset.** Upload refuses a model with elements outside the subset and names them:
start (none, timer, message from a gate), end, user task, service task, exclusive gateway,
parallel gateway (split and join, stage 4), boundary timer, call activity, lanes. No
compensation, no event sub-processes, no inclusive gateway, no scripts.

**Versions.** "Publish" freezes a version. New cases take the newest; running cases stay on
theirs. Moving a running case to a newer version is not part of this RFC.

## 4. The context

- The process declares its fields; each field has the `gates.py` properties plus `person`
  (holds person data, §11) and `unit` (its value is a unit id, §5).
- The context lives in the case (`tech.context`), replacing the free `fields` for cases with a
  process; `subkind` becomes the process id.
- **One check function** for gate deliveries, forms and context writes (taken out of
  `gates.py`), so a field cannot be checked differently on two ways.
- Every write is an entry (`context` with old and new value), so the history shows who set
  what in which step.
- A step may finish only when its `requires` fields are set; a field outside its `writes` is
  refused for that step (the lead may correct any field, with a reason).

## 5. Units and roles (I-95)

**Units in the twin.** A tenant keeps its organisation as assets of the type `unit` with a
parent relation: company → location → department, as deep as needed, with a short code
(`HH`, `HH-VT`). The twin already has hierarchies and relations; units are one more asset
type, readable by every app.

**Holders.** A relation `holds-role` from a holder to a unit, with the role as an attribute
(RFC-0125 attributes on relations): "team `/Teams/vertrieb-hh` holds `offer-review` for `HH`".
A holder is a person (user id), a team (realm group) or a specialist (agent). The page
"Organisation" (RFC-0131) gets a tab "Rollen" for this.

**Resolution.** For a step with role R and the unit U from the context field `oaap:unitField`:

1. holders of R at U;
2. none → U's parent, and so on up to the root;
3. none → the members of the case's queue (as today);
4. none → the step waits and the lead is told ("niemand hat die Rolle R für U").

Several holders form a **pool**: each sees the step, the first who takes it does it. The case
writes the result **and the path** ("`offer-review` für HH-VT: nicht besetzt → HH: Team
vertrieb-hh"), so every assignment can be explained afterwards.

**Not in the first step:** further criteria (amount, product line), substitutes and absence.
For criteria a decision table (DMN, BPMN's sister standard) is the natural next form (§15).

## 6. Running a case

### 6.1 Steps

- **User task:** resolved to holders (§5); shown in their work list with its form; finishing
  checks `requires`.
- **Agent task:** a user task whose holder is a specialist: the lead hands it over as a task
  (RFC-0134), with `oaap:prompt` and the context fields the step may read; the result writes
  the step's fields.
- **Timer:** start timer, boundary timer on a task (deadline → escalation to the lead or a
  role), intermediate timer (wait).

### 6.2 Decisions

An exclusive gateway is a **question with options** (I-80 idea 1). It is answered:

1. by a **rule** if the model has one: comparisons on context fields only (`amount > 5000`,
   `country = "DE"`, `and`/`or`), no code, no function calls;
2. otherwise by the **lead**, who chooses an option and writes the reason. The lead may be a
   person or an agent; an agent's answer carries its confidence, below a threshold it goes to
   the person responsible for the agent (I-77).

The choice, who made it and why are an entry.

### 6.3 Resubmission and status updates

Per case: "Wiedervorlage am …" (the case comes back to the lead's list on that day) and, per
process, an optional periodic status note to the reporter while the case is open (text from
the lead or a template).

### 6.4 What the guardrail does not do

It does not decide on behalf of the lead where the model has no rule, and it does not run
code. A step without holder waits visibly instead of going "somewhere".

### 6.5 Service tasks (later)

A service task calls a Node-RED flow (RFC-0146) or an app's door with the context fields it
names; the answer writes fields. Stage 5.

## 7. Calls and child cases

A **call activity** starts a **child case** in another queue with its own process (or none),
handing over the named context fields. The parent waits at that step; when the child closes,
its closing text and its result fields come back as an entry, and the parent goes on.

- Table `cases` gets `parent` (case id); the case page shows parent and children.
- Only the parent's lead talks to the outside (the reporter, the sender of a mail —
  RFC-0153). People working on a child ask through the parent.
- A parent may start several children (parallel split, stage 4).

RFC-0153 uses the same child cases without a process model: the first-level agent starts
children directly.

## 8. Forms

**In the case.** A step's fields are its form, built from the field list: text, number, date,
yes/no, choice; required marked; the help text is the field's description. The same form is
offered in the chat (the case's MCP door gets `step_form` and `step_complete`).

**On a site.** A start event with `oaap:public="true"` and its fields is a **start form**.
`webbau` gets a building block "Prozessformular": the editor chooses one of the tenant's
public start forms (the list comes through the platform door), the page renders its fields
without script, as the contact form does today. Submitting goes to
`/platform/cases/submit` with `process` and `fields`; the case starts with the context filled
and the first step resolved. Honeypot, rate limit, outbox and consent stay as in `webbau`
0.3.0.

- The site never sees the model, only the field list of the start form, fetched at publish
  time. A field list changed later is a new version; the published form keeps the version it
  was built from, and a submit against an old version is still accepted for 30 days (the
  site may not have been republished).
- Public start forms take only the field types above; no file uploads in this RFC.
- "Several people fill one form" is the normal case: the start form fills some fields, the
  next user task (another role) fills more, and so on; each sees what the earlier steps
  wrote and may read.

## 9. Watching

- **The case** shows the diagram read-only with the current step(s) marked and the history
  per step.
- **The process view** per process and version: number of cases per step, overdue, waiting
  for a holder, resubmission today; a click lists the cases.
- **The work list** gets the perspectives from I-78: mine, my team, per process, per step,
  "waiting for …".
- **Events** (RFC-0127): `step.started`, `step.completed`, `decision.taken`,
  `role.unresolved`, each with case, process, version, step.

## 10. Who may do what

| Role | May |
|---|---|
| tenant admin | create units, name holders, publish processes |
| process owner (named per process) | edit and publish this process, see all its cases |
| holder of a role | do steps assigned to the role, read the fields the step may read |
| lead of a case | decide without a rule, correct fields with a reason, resubmit |
| anyone on a site | submit a public start form |

## 11. Security and privacy (proposed)

- No expression evaluates code; rules are parsed into comparisons only.
- Uploading a model refuses unknown elements and any `script`.
- Fields marked `person` fall under the case's retention (RFC-0061 Q6) and are removed with
  the person data; the context keeps the other fields.
- Text from a public form is untrusted; an agent reading it sees it marked as external
  content, and writing tools stay behind confirmation (RFC-0074 D6).
- A role assignment is explained by its path; no step is assigned silently.

## 12. Decisions (decided 2026-12-14, each as recommended)

| # | Question | Decision |
|---|---|---|
| **D1** | Guardrail in `vorgaenge` or an external engine (Flowable, Operaton)? | **Guardrail in `vorgaenge`**: a small subset, the lead decides where the model has no rule; an engine would own the state that the case already owns |
| **D2** | Stored format: BPMN XML only, or our own YAML with BPMN as import? | **BPMN XML only** with `oaap:` attributes — one format, three readers (modeller, guardrail, view) |
| **D3** | Modeller: `bpmn-js` in the app? | **yes, if the licence check (stage 0) allows it** in a tenant's portal; otherwise upload only plus our own read-only view |
| **D4** | Context types | **the `gates.py` field list**, plus `person` and `unit`; one check function for gate, form and step |
| **D5** | Where do units and role holders live? | **in the twin** (asset type `unit`, relation `holds-role`); the resolution in `vorgaenge` |
| **D6** | Resolution order | unit → upwards → queue members → wait and tell the lead; pool when several holders |
| **D7** | Decisions | rule on context fields if given, otherwise the lead with a reason; agents with a confidence threshold |
| **D8** | Child cases | a `parent` column; only the parent's lead talks outward; used by RFC-0153 too |
| **D9** | Public start forms | a `webbau` block; fields fetched at publish; old versions accepted 30 days; no uploads |
| **D10** | Versioning | published versions immutable; a case stays on its version; no migration |
| **D11** | Rights | tenant admin for units and holders; a process owner per process |
| **D12** | First leading case | an offer review per location in a synthetic tenant on `oaap-test`: start form on a `webbau` site, unit from the form (location), review by the location's team, approval above an amount by the parent unit |

## 13. Stages (proposed)

| Stage | What | Done when |
|---|---|---|
| 0 | Licences of `bpmn-js`, Flowable, Operaton; parse a model in the subset; a model with a lane, a gateway and a timer from the modeller round-trips with `oaap:` attributes | measured, licence facts with sources |
| 1 | Process upload and versions, context with the field list, user tasks with forms in the case, exclusive gateway (rule or lead), roles resolved by queue only | a process runs end to end on `oaap-test` |
| 2 | Units and holders in the twin, the tab "Rollen", resolution with path | the leading case D12 resolves per location |
| 3 | Public start form in `webbau` | a site form starts the process with context |
| 4 | Timers, resubmission, status notes, parallel split/join, the process view and diagram with markers, events | the process view shows the leading case |
| 5 | Call activity and child cases (with RFC-0153), service tasks to Node-RED | a child case returns its result |

Every stage is measured on `oaap-test`; nothing reaches another node without Jörg's word.

### 13.1 Stage 0 — measured 2026-12-14

Throwaway probe in `oaap-lab/bpmn-probe` (local, no node touched): a model
`angebotspruefung.bpmn` with two lanes (`sales`, `offer-review`), a user task with
`role/writes/requires/prompt/deadline`, an exclusive gateway with `question`, `rule` and an
`option` on each way out, a task with `unitField`, a non-interrupting boundary timer (P2D),
a public start and the field list in both forms; a reader `subset.py` (Python, stdlib)
that reduces a model to what the guardrail keeps and compares two models.

**Licences** (read from the packages and the repositories on 2026-12-14):

| Part | Version | Licence | Source | Meaning for OAAP |
|---|---|---|---|---|
| `bpmn-js` (modeller, viewer) | 18.33.1 | MIT text plus one clause: the bpmn.io watermark in the rendered diagram must stay, fully visible, not covered | `node_modules/bpmn-js/LICENSE`; github.com/bpmn-io/bpmn-js | usable; the editor and the process view keep the small bpmn.io logo |
| its 20 dependencies (`diagram-js`, `bpmn-moddle`, `moddle-xml`, `preact` …) | — | MIT 17, ISC 1, Apache-2.0 1 | `package.json` of each | usable |
| Flowable engine | 8.0.0 (2026-02-27) | Apache-2.0 | github.com/flowable/flowable-engine `LICENSE` | usable, not needed (D1: own guardrail) |
| Operaton (Camunda 7 fork) | 2.2.2 (2026-11-20) | Apache-2.0 | github.com/operaton/operaton `LICENSE` | usable, not needed |
| Camunda 8 | — | parts Apache-2.0, parts Camunda License 1.0 (`licenses/` in github.com/camunda/camunda) | | not for OAAP |

Size: the modeller bundle is 572 KB (162 KB gzip), the navigated viewer 195 KB (55 KB gzip).

**Round trip:**

| # | Measured | Result |
|---|---|---|
| M1 | the reader takes the model | accepted: 9 steps, 7 flows, 2 lanes, rule parsed into `[betrag > 5000] and [einheit != ""]` |
| M2 | through `bpmn-moddle` (the layer bpmn-js imports and saves with) **without an OAAP descriptor** | 0 warnings; summary identical: all 17 elements, every `oaap:` attribute, both field forms |
| M3 | in the real modeller (`bpmn-js` in a browser): import, move the reviewing task, rename the gateway, append a task into the sales lane, set `oaap:deadline` the way a properties panel does (`modeling.updateProperties`), `saveXML` | 0 import warnings; the summary differs in exactly the four edits; nothing else lost |
| M4 | refusals | inclusive gateway, script task, rule with a call (`len(kunde)`), unknown field in `writes`, deadline `2 Tage`, a way out of a decision without `oaap:option`, a DOCTYPE — each refused with the element named |
| M5 | the model edited in M3 | refused: `erfassen` has two ways out without a gateway, the new task leads nowhere |

**Findings:**

- **F1** — no OAAP descriptor for `bpmn-moddle` is needed to keep our attributes; one is
  needed only for a properties panel with typed OAAP fields (stage 1 can show them as plain
  text inputs).
- **F2** — the field list as JSON in an attribute survives but is unreadable in the file;
  §3 now names the `<oaap:field>` elements.
- **F3** — the modeller lets a person draw what the guardrail cannot follow (a split without
  a gateway, a dead end). The upload check has to look at the graph, not only at the element
  names: flows between known steps, one way out of a task, a way out of everything but an
  end, an option on each way out of a decision, every step reachable from a start.
  `subset.py` `structure()` is the model for it.
- **F4** — the modeller gives new elements ids like `Activity_1mybh6u`; the case and its
  entries refer to steps by id, so ids are frozen with the version (already so by §3).
- **F5** — a lane carries `oaap:role` and so can a task; proposed for stage 1: the task's role,
  falls back to its lane's, so a person drawing lanes needs no attribute per task.
- **F6** — the reader refuses any DOCTYPE before parsing (no entities from uploads).

Stage 0 is done; stage 1 can start.

### 13.2 Stage 1 — built and measured 2026-12-14

Built in `vorgaenge` 0.26.0 (order: „Ja, mach mit Stufe 1 weiter“): `prozess.py` (reader,
rule, walk through the model; stdlib), table `processes` (key, version, XML, the read model,
SHA-256), `tech.process` and `tech.context` in a case, the page **Prozesse** (list, upload,
a process with its fields, steps and versions, download of each version), the choice of a
process under **Neuer Vorgang**, and in the case's overview the current step, its form and
the context. Values are checked by `gates.validate` (D4). Test: `test_prozess.py`, 69 checks;
the 12 earlier test files of the app unchanged green (589 checks).

What the stage does, as decided or as stage 1 needed to settle:

- **Upload** = check and freeze the next version (D10). The same file again is no new
  version. Only `tenant_admin`/`admin`. Refused with every reason, the graph included (F3).
- **What runs later is refused now:** parallel gateway, call activity, service task, a start
  with timer or message. A case could otherwise wait at a step nobody executes. Boundary
  timers and `oaap:deadline` are accepted and shown; they act from stage 4.
- **Rule and options:** a decision with `oaap:rule` has exactly the ways out `ja` and `nein`
  (true → `ja`); the upload checks it. `and` binds tighter than `or`; two numbers compare
  as numbers, everything else as text; an empty field is the empty text. A sequence flow
  with a `conditionExpression` is refused (the rule belongs to the decision).
- **Roles by queue only:** any role resolves to the handlers of the case's queue and the
  person assigned to it. The role is the task's, else its lane's (F5, adopted).
- **The lead** (decisions without a rule, correcting a field with a reason): the case's
  responsible person if one is set, otherwise the handlers of the queue; the tenant admin
  always.
- **Status:** completing or deciding the first step moves a new case to „in Arbeit“; the end
  of the process closes the case (`by: process` in the entry).
- **History:** every step (started, completed, ended), every decision (rule or lead, with the
  reason) and every field change (old → new) is an entry, internal: the reporter sees the
  case and its status, not the process card.

**Measured on `oaap-test`** in the synthetic tenant `vuebung` (`vuebung-vorgaenge`, test
channel, installed 0.26.0), as a marked measuring person inside the container (the gateway's
headers set by the script), cases V-2026-0032..0034 left closed:

| # | Measured | Result |
|---|---|---|
| M1 | the stage-0 model written by `bpmn-moddle` uploaded | version 1 |
| M2 | the model edited in the real modeller (stage 0, M3) uploaded | refused: `erfassen` two ways out without a gateway, the new task leads nowhere |
| M3–M4 | a model with a decision for the lead; the page Prozesse | both listed |
| M5 | complete the first task without a required field | 400, what was typed kept |
| M6–M8 | amount 8000 → rule `ja` → review → end | case closed |
| M9 | amount 900 → rule `nein` → end at once | case closed |
| M10–M12 | the lead sends the case back with a reason; amount 100 → end | back at the first task, then closed |
| M13 | the case's history | rule decision, lead decision with reason, field change 9000 → 100 |

The gateway's block of the instance has no body limit on the app's own route (the platform
routes keep theirs), so an upload up to the app's 1 MB passes; read from the block, not
uploaded through a browser.

**Findings:**

- **S1-F1** — refusing a required field must not roll back what was typed: the first build
  raised inside the transaction and lost the saved values; the test found it, the refusal
  now comes after the commit.
- **S1-F2** — a case with a process kept the status „neu“ while people worked on it; now the
  first completed step sets „in Arbeit“.

**The form in the chat (§8), `vorgaenge` 0.27.0, 2026-12-14** (order: „Erst pushen, dann
das Formular im Chat bauen“). The case's MCP door has two more tools:

- `step_form` (read): the current step with its fields (type, required, help text, the value
  so far), for a decision its question and options, the context, the steps done, and whether
  this person may act. It carries the view `ui://vorgaenge/step`, a form that submits through
  `step_complete` (the chat asks for consent before each write). Only for the handlers: the
  reporter as such gets a refusal, as the page shows the reporter no process card.
- `step_complete` (write): for a task `values` (field → value; a JSON number or `true`/`false`
  is taken as the form takes it) and `complete` (default true, false only saves); for a
  decision of the lead `option` and `reason`. Same rights and same check as the page, the
  same refusals („inzwischen weiter“, a missing required field keeps what was typed).
- **Only the named fields are written** (`partial` in the store): a yes/no field the person
  did not mention stays open, where the page's empty checkbox counts as „nein“. Otherwise a
  chat that names only the amount would answer „urgent: no“ for the person.
- `get_case` tells the handlers that a process runs, at which step, and that `step_form`
  has the form.

Test: `test_prozess.py` 87 checks (18 new for the chat); `test_mcp.py` counts nine tools; the
other files of the app unchanged green. Measured on `oaap-test` in `vuebung-vorgaenge`
(0.27.0, test channel) at the MCP door inside the container: the door reports 0.27.0 and
lists both tools and the view (N1–N2); a case with `messung-angebot` from the first step to
the end through `step_complete` only, a missing required field named and what was typed kept
(N3–N9); a case with `messung-leitung` through the lead's decision in the chat, refused without
a reason, the reason internal in the history (N10–N13). Cases V-2026-0035..0038 left closed.
The tenant's MCP gateway read both tools into its catalogue by itself; the view `vg` that the
chat uses offered them only once approved there (a choice per view): on Jörg's word
(„Ja“) both were added with the gateway's `view add`, which took the view along by itself;
`vg` lists `step_form` (read), `step_complete` (write) and `ui://vorgaenge/step`, all active.

**Open in stage 1:** a test by Jörg in the browser and in the chat.

### 13.3 Stage 2 — built and measured 2026-12-14

**A gap found before building:** §5 names teams (realm groups) as holders and a tab on the
portal page "Organisation". Apps cannot learn who is in a team: the gateway removes the
groups header (`NOT_PLATFORM_HEADERS` in `appctl.py`, deployment contract), and no door
lists a team's members. Two ways were put to Jörg; he chose **way 1** („Ja, Weg 1“): stage 2
entirely in `vorgaenge`, without touching the platform.

What way 1 changes against §5 and D5:

- **Units in the twin, as decided.** `vorgaenge` owns the object type `Organisationseinheit`
  (attribute `Kuerzel`, relation `teilVonEinheit` to the unit above, group
  `vorgaenge.einheit`) through its manifest (`data_model`, `contributes … role: owner`); the
  node issues the instance its twin key at install. Any app can read the type with
  `consumes`.
- **Holders in the app, not in the twin.** A holder is a person (who has opened the app) or a
  queue of `vorgaenge` (its handlers stand for the team). Neither is an object in the twin, so
  a `holds-role` relation would have no source; the table `role_holders` (unit id, role, kind,
  ref) sits in the app's store. Realm teams as holders, the relation in the twin and the tab in
  the portal follow once apps can read teams.
- **The page "Rollen"** is in `vorgaenge` (`/rollen`): the unit tree with its holders, a form
  for a new unit (written to the twin) and one for a holder. Seen by whoever sees the
  processes; changed only by `tenant_admin`/`admin` (§10).

What the stage does:

- **When it resolves.** A task with a role *and* `oaap:unitField` resolves when the case
  reaches it, in the order of §5 (D6): the unit from the field, then upwards to the root,
  then the case's queue if it has handlers, otherwise the step waits, shown in red. A task
  without `oaap:unitField` keeps the stage-1 rule.
- **The path** is written into the case (`tech.process.assign`) and into the history entry of
  the step, e.g. „angebotspruefung für HH-VT: HH-VT: nicht besetzt → HH: Bereich Messung
  Vertrieb HH“; the case page and `step_form` (`step.assignment`) show it.
- **Who may act.** Resolved to a unit: the holders (a person, or anyone who may work in the
  holding queue), the person the case is assigned to, and the tenant admin; no longer every
  handler of the case's queue. Resolved to the queue or to no one: the stage-1 rule.
- **Who may read.** A holding queue becomes an observer of the case, a holding person a
  participant (`involved`, role `holder`); both find the case in their lists. This reuses
  the existing read rules instead of a second one.
- **A pool** is every holder at the unit where the search stops; the first who completes the
  step does it (the store's lock, as in stage 1).
- **A snapshot, not a live lookup.** The resolution is kept with the step, so the rights do
  not change while someone works and no permission check calls the twin. After a change of
  units or holders the lead presses „Zuordnung neu prüfen“ (an entry with the new path);
  correcting the unit field of the current step resolves again by itself.
- **A field of type `unit`** holds the unit's code; the form offers the codes as a choice
  (page and chat), and an unknown code is refused. When the twin cannot be read, the field is
  text as in stage 1 and the role falls back to the queue, the path naming the reason
  („Einheiten nicht lesbar (…)“). The units are cached for 30 seconds.
- **Twin reads** go through `twin.py`, the same client file as in `raci` and the other apps
  with a twin.

Test: `test_einheiten.py`, 46 checks (resolution alone, the page, the leading case, nobody
holding the role, a new resolution by the lead and after correcting the field, the chat,
the twin unreadable, no twin at all); the 13 other test files of the app unchanged green
(676 checks); `check-store`, `check-design` OK.

**Measured on `oaap-test`** in `vuebung` (`vuebung-vorgaenge` 0.28.0, test channel; the
install issued the instance its twin key), as the marked measuring persons `messung-claude`
(tenant admin), `messung-pruefer-hh`, `messung-pruefer-m`, `messung-freigabe`, inside the
container. The leading case D12 with the model `messung-standort` (record, review by the
location's role, rule `betrag > 5000`, release by the role `freigabe`):

| # | Measured | Result |
|---|---|---|
| M1–M2 | the door; the page Rollen | 0.28.0; the twin readable |
| M3 | four units written to the twin through the page: VU › HH › HH-VT, VU › M | read back with code and parent |
| M4 | holders: `angebotspruefung` at HH = queue `messung-hh`, at M = a person; `freigabe` at VU = a person | shown at their units |
| M5–M6 | the model published; the first form | the location is a choice of the units |
| M7 | the location `XX` | refused: the unit does not exist |
| M8 | HH-VT, 8000 → review | „HH-VT: nicht besetzt → HH: Bereich Messung Vertrieb HH“ |
| M9–M10 | the reviewer of M; the handler of `messung-hh` | refused; sees the case with the form |
| M11 | review done → rule `ja` → release | „HH-VT: nicht besetzt → HH: nicht besetzt → VU: Messung Freigabe“ |
| M12–M13 | the reviewer of HH; the releasing person in the chat (`step_complete`) | refused; released, the case closed |
| M14–M15 | M, 900 → review by the person at M; rule `nein` | she may act; the process ended |

Cases V-2026-0039 and V-2026-0040 left closed; the four units and the queue `messung-hh` stay
in `vuebung` for Jörg's test.

**Open in stage 2:** a test by Jörg; realm teams as holders and the tab in the portal, once
apps can read teams (a platform change, not yet asked for).

### 13.4 Stage 3 — built and measured 2026-12-14

Built in `vorgaenge` 0.29.0 and `webbau` 0.11.0 (order: „baue stufe 3“).

What stage 3 had to settle, as decided while building:

- **Which fields a start form has.** §3 and §8 said „a start event with `oaap:public` and
  its fields“ without naming them. A start now takes `oaap:writes` and `oaap:requires`
  like a task (unknown names refused at upload; a required field the start does not write
  refused). A public start without `oaap:writes` is accepted and offers no form; the
  process page says so. The stage-0 model stays valid.
- **No new platform door.** `/platform/cases/submit` already passes only the key of the
  instance and attests where it came from; `vorgaenge` answers the GET with `forms`
  (per process the newest version whose start has a form: key, version, name, the field
  list with label, type, help text, required, max and choices — never the model, steps or
  roles) and takes a POST with `process`, `version` and `fields`. A field of type `unit`
  gets the unit codes as its choices, read from the twin at that moment (without the twin:
  a text field).
- **Start.** The case is created with the process at that version; the form's values are
  checked by the same function as a step (D4: types, unit codes, unknown fields, required
  fields) and written as one context entry „Startformular der Webseite“; the rules after the
  start run at once and the first task resolves its role (§5). Reporter: the site's
  instance (`app:<instance>`), attested by the gateway, as for the contact form.
- **Versions (D9).** The newest version always; an older one for 30 days after the next
  was published; then 400 „veraltet“.
- **`webbau`.** A block `process` (field `process` = key, `queue` as for the contact form).
  The editor offers the public start forms and shows their fields. Publishing freezes the
  field list into the published block (`form`: key, version, name, fields); when the cases
  cannot be reached the earlier list stays, when the process offers no form any more the
  list goes and the block is not shown. The site renders a form without script to
  `/_form/prozess`, inputs by type (text, a longer text as a text area, number, date,
  yes/no and choice/unit as a select), help text and required marks. Honeypot, rate limit,
  consent, outbox and a test outlet that sends nothing are those of the contact form.
- **Nothing is lost.** When `vorgaenge` refuses the start (an old version, a unit since
  removed), `webbau` sends a fallback: a case without process (kind question) with every
  value in its text and the reason it has no process. In the outbox the fallback travels
  with the case (`_fallback`) and is removed before sending.
- **Traffic lights.** No process chosen or a process without start form: red; a newer
  version than the one published: yellow („bitte neu veröffentlichen“).
- **Office and outlets (RFC-0151).** The office freezes the field list from its own
  tenant's `vorgaenge`; an outlet sends to the `vorgaenge` of its tenant. Outlets in
  another tenant need the same process there, otherwise the fallback applies.

Tests: `vorgaenge/test_startformular.py` 30 checks (the model, the door's list, the leading
case through the door, refusals, versions, the process page); `webbau/test_prozessformular.py`
28 checks (model, editor, freezing, the form, accepting, refusals, fallback, outbox, new
version, cases unreachable at publishing, a process no longer public); every other test file
of both apps unchanged green (`vorgaenge` 14 files, `webbau` 419 + 64); `check-store`,
`check-design` OK.

**Measured on `oaap-test`** in `vuebung`: `vuebung-vorgaenge` 0.29.0 and the site
`vuebung-vuebung-web` 0.11.0, both test channel. **The site was not republished:** it holds
Jörg's draft. Instead the measurement ran inside the `webbau` container with the
instance's own key and code (`forms.Cases`, `freeze_forms`, `render`, `check_process`,
`case_of_process`) against the real door through the gateway, the page rendered in memory
only. Process `messung-webanfrage`: a public start with name, e-mail, budget, location
(unit), then the review by the location's role, rule `betrag > 5000`, release.

| # | Measured | Result |
|---|---|---|
| W1–W3 | door, publishing the model, the process page | 0.29.0; version 1; „Startformular für Webseiten: ja“ |
| W4–W6 | `webbau` reads the forms through the gateway | the four fields; location with the twin's codes VU, HH, HH-VT, M; `messung-standort` (no public start) not offered |
| W7 | frozen and rendered | version 1, a form without script to `/_form/prozess`, HH-VT a choice |
| W8 | sent: HH-VT, 12000 | accepted, nothing in the outbox |
| W9–W10 | a wrong version; the unit `XX` | 400 each, with the reason |
| W11 | refused → fallback | a case without process created |
| W12–W13 | the case in `vorgaenge` | context from the form, attested `app:vuebung-vuebung-web` / `webbau`; at „Anfrage prüfen“: „HH-VT: nicht besetzt → HH: Bereich Messung Vertrieb HH“ |
| W14–W15 | the HH reviewer; the release in the chat | sees the case with the form; 12000 > 5000 → release at VU, done, case closed |
| W16–W17 | the fallback case | a question with all values; closed |

Cases V-2026-0041 (process) and V-2026-0042 (fallback) left closed; the process
`messung-webanfrage` stays in `vuebung`.

**Open in stage 3:** the visitor's path through the published site (`/_form/prozess` over
HTTP) on `oaap-test` — it needs the site republished, which waits for Jörg's word because of
his draft; a test by Jörg; answering the visitor from the case (as for the contact form, by
the e-mail field today).

### 13.5 Stage 4 — built and measured 2026-12-14

Built in `vorgaenge` 0.30.0 (order: „baue stufe 4“).

What stage 4 had to settle, as decided while building:

- **Several steps at once.** A case keeps `tech.process.active` (per waiting step: since,
  its assignment, its deadline and boundary timers) and `joins` (per parallel gateway the
  flows that have arrived). `at`, `since` and `assign` still name the first active step, so
  pages, tests and the door from 0.26–0.29 read one step as before; a case started before
  0.30.0 gets its one step on first read. A step completes only while it is active („inzwischen
  weiter“ otherwise).
- **Parallel gateway.** It fires when a token has arrived over every incoming flow, then
  opens all its outgoing flows; its outgoing flows carry no `oaap:option` (refused at upload).
  A merge without a gateway is a task with several incoming flows. The process ends when no
  step is active any more; an end reached while others are open ends only that path. A join
  still waiting when the last step ends is named in the history (the guardrail cannot see a
  join inside an exclusive branch at upload).
- **The tick.** A thread of the app looks every minute (`process_tick`); each case in its own
  transaction. `oaap:deadline` at a task: once overdue, one internal entry, the event
  `stepoverdue`, red in the case and counted in the view; the step stays. A boundary timer:
  interrupting removes the task and follows its flow (an escalation in the leading case);
  non-interrupting opens its flow as another path and fires once. An intermediate timer
  event (`intermediateCatchEvent` with a timer) waits. Deadlines are fixed when a step
  starts; steps begun before 0.30.0 have none.
- **Not yet:** a start with timer or message — a case needs a reporter and a queue, the
  starter of a timed process has to be named first; stage 5 with the call activity.
- **Resubmission (§6.3)** for every case, not only those with a process: the lead sets a day
  and a note; on that day the tick writes „Wiedervorlage fällig“ once (internal), the list
  has the view „Wiedervorlage fällig“ with a quick link and a badge, and the process view
  lists them.
- **Status notes (§6.3).** `oaap:statusEvery` (an ISO duration, at least `PT1H`) and
  `oaap:statusText` on the process; `{schritt}` becomes the names of the active steps. The
  lead may set the text per case. A note is a public comment by „Statusnotiz“, so the
  reporter reads it in the case. No note to an app as reporter (`app:<instance>`, e.g. a
  site's start form): nobody would read it; answering a visitor stays open (§13.4).
- **The diagram (§9, D3).** Our own read-only view, as D3 allows: the server draws SVG from
  the model's BPMNDI shapes and edges (`prozess.diagram`, `prozess.svg`), no script, no
  `bpmn-js` in the page, so no watermark question and no CSP change. In the case: the active
  steps marked, the completed ones pale, an overdue one red. A model without BPMNDI (written
  by hand) has no picture; the table says the same.
- **The process view (§9)** on the page of a process, per version (`?v=`): the diagram with
  the number of open cases per step as a badge, linked; a table per step with open, overdue
  and without holder; a click lists the cases at that step — only those the person may
  read, the others counted („weitere in Bereichen, die du nicht siehst“); the resubmissions
  due. Seen by whoever sees the processes (§10 unchanged).
- **Events (§9, RFC-0127).** `app.vorgaenge.process.stepstarted|stepcompleted|decisiontaken|
  roleunresolved|stepoverdue|processended.v1`, audience `tenant`, one schema
  (`events/process-step.json`: case, process, version, step, name; option and by for a
  decision, role when unresolved). Written into the existing event outbox in the same
  transaction, sent by the existing loop; only with `OAAP_EVENTS_KEY`, as before.
- **Chat.** `step_form` names `open_steps` when several are active and takes `step` to pick
  one; `step_complete` checks the rights of the step it names.

Test: `test_stufe4.py`, 68 checks (reader, paths, diagram, a parallel case through page and
chat, deadline, both boundary timers, waiting, status notes, resubmission, process view with
hidden cases, events against the manifest and its schema, a case from 0.29); `test_prozess.py`
updated where stage 4 changed the expectation (a parallel gateway runs, a start timer is
stage 5); the 15 other test files of the app unchanged green; the manifest's `events` block
checked with the platform's own `bus_model.declaration` and one event with `check_publish`
(202); `check-store`, `check-design` OK.

**Measured on `oaap-test`** in `vuebung` (`vuebung-vorgaenge` 0.30.0, test channel), as the
marked measuring person `messung-claude` inside the container, **with the app's own tick on
real time** (deadlines of one and two minutes). Model `messung-auftrag`: record (customer,
amount, location), split into legal (deadline PT1M, interrupting boundary PT2M → escalation
→ legal again) and technical (non-interrupting boundary PT1M → reminder → own end), join,
wait PT1M, rule `betrag > 5000`, release by the role `freigabe` for the location; status
note every hour; BPMNDI written for the diagram.

| # | Measured | Result |
|---|---|---|
| S1–S2 | door; the model published | 0.30.0; version 1 |
| S3–S4 | case V-2026-0043, record HH-VT 12000 | in progress, active `recht` and `technik`, deadline and boundary timers set |
| S5 | the case page | two forms, the diagram with both steps marked and „erfassen“ done |
| S6 | the process view | diagram with the count and its link, „1 offene Vorgänge“ |
| S7 | after one minute (tick) | „Frist überschritten: Rechtlich prüfen“; the technical boundary fired: „läuft weiter“, `erinnern` opened |
| S8 | after two minutes (tick) | „Rechtlich prüfen“ interrupted, `eskalieren` open |
| S9–S10 | page; the view's click on the escalation | overdue red, boundary „abgelaufen“, the form of the escalation; the case listed |
| S11–S12 | chat `step_form`, `step=technik`, `step_complete` | three open steps named, the technical form, done; the join holds `f6` |
| S13–S15 | escalation, legal, reminder done | legal again with a new deadline; joined; the reminder's path ended alone |
| S16 | after the wait (tick) | „Wartezeit vorbei“, rule `ja`, release: „HH-VT: nicht besetzt → HH: nicht besetzt → VU: Messung Freigabe“ |
| S17 | the process view | the leading case at „Freigeben“ |
| S18 | the tick for this case one hour later | status note „Stand Ihres Auftrags: Freigeben“, public |
| S19 | resubmission today | due after the next tick (60 s), in the list view with badge, removed again |
| S20 | release | case closed, process at „fertig“ |
| S21 | event outbox of the case | 17 events, all accepted by the bus (202): stepstarted 8, stepcompleted 6, stepoverdue 1, decisiontaken 1, processended 1 |
| S22 | `oaap app events list` | the six types listed `[tenant]` beside the addressed status type |
| S23 | the app's log | only the five tick lines, no error |

S18 ran the tick for this one case with the time one hour ahead (a second process on the same
store, nothing else touched); every other timer ran on the app's own tick. No other case of
`vuebung` had an open process. Case V-2026-0043 left closed; the process `messung-auftrag`
stays for Jörg's test.

**Open in stage 4:** a test by Jörg; a start with timer or message (stage 5).

### 13.6 Stage 5 — built and measured 2026-12-14

Built in `vorgaenge` 0.31.0 (order: „weiter mit Stufe 5“). With it every element of the subset
in §3 runs; the upload refuses no element of the subset any more.

What stage 5 had to settle, as decided while building:

- **Call activity → child case (§7, D8).** `calledElement` names the child's process (empty: a
  child without process), `oaap:queue` its queue (empty: the parent's), `oaap:title` its
  subject, `oaap:passes` the parent's fields handed over (into the child's context where the
  child's process has a field of that name, and always as lines in the child's text),
  `oaap:returns` the fields that come back (only with a process). The table `cases` has
  `parent`. The child's reporter is `case:<number>` (no person, so no status notes and no
  acceptance), the parent's queue observes the child, the child's page says „Teil von
  Vorgang …; nach außen spricht nur dessen Leitung“. At most five levels; a model calling
  itself is refused at the sixth with the whole step rolled back.
- **Return.** A child **answered** closes itself (mark `returned`, „an den übergeordneten
  Vorgang zurückgegeben“): it has no reporter who could accept the answer. Answered, closed
  or rejected, its closing text and the `returns` fields come back as an internal entry
  („Kind-Vorgang V-… abgeschlossen: …“), the fields as a context entry „Ergebnis von V-…“,
  the event `stepcompleted` names `child`, and the parent goes on. A child that ends at once
  (a process without a task) returns inside the same transaction. A parent that ends first
  writes a note into its open children; their later end changes nothing.
- **Service task (§6.5)** through a **platform destination**, not an address in the model:
  `oaap:destination` (a destination name), `oaap:path`, `oaap:reads`, `oaap:writes`. The
  manifest declares `destinations: dienst, kind http, any: true`, so a tenant binds any number,
  each under its own name; the app reads `OAAP_DESTINATION_<NAME>_URL` and never sees the
  credential. The tick calls outside the lock (POST JSON `case, process, version, step, name,
  fields`; 20 s; answer at most 64 KB, `{"fields": {...}, "text": "..."}`); the answer must set
  every `writes` field, checked like a form. A failure retries after 1, 5 and 30 minutes, then
  the step is „gescheitert“ (event `stepfailed`, the seventh process type) and the lead decides:
  retry, or go on without the service with a reason. An unbound destination is a failure with
  one sentence, no address.
- **Start with a timer.** `timeCycle` as `R/<duration>` or `R/<start UTC>/<duration>`, at least
  `PT1H`; `timeDate` once. Table `process_starts` (key, version, next); publishing plans the
  newest version, a newer version without timer stops it, a single date in the past is not
  planned. The tick starts at most one case per process and tick; missed runs are skipped,
  not caught up. The case goes to `oaap:queue`, reported by „Zeitgeber“ (`app:vorgaenge`).
- **Start with a message** = a delivery through a gate (RFC-0135): if the gate's process name
  is the key of a process whose start has a `messageEventDefinition`, the delivery starts it,
  the gate's fields named in the start's `oaap:writes` go into the context (checked again;
  a missing `requires` field refuses the delivery with 422). A gate without such a process
  creates a case without process, as before.
- **Node-RED (finding F1 of stage 5).** A flow's HTTP-in sits behind the gateway route `/`
  of the instance, which needs a signed-in person (RFC-0146 D10); a service call has none. So a
  Node-RED flow is not yet reachable as a destination target; it needs a route of the instance
  for calls without a person (a machine key the platform adds), RFC-0146 follow-up. The
  service task itself is target-neutral and was measured with a throwaway target behind a real
  destination. **Solved the same day** in RFC-0146 §15: manifest 0.31 `calls`, the destination
  target `app:<instance>`, `node-red` 0.5.0 with `/dienst`; case V-2026-0051 took its price from a
  Node-RED flow on `oaap-test`.

Test: `test_stufe5.py`, 79 checks (reader with every refusal, diagram marks, the parent with a
child with process, a service and a child without process through page, chat and tick; the
service failing, retried, refused answers, skipped; unbound destination; a child ending at
once; recursion limit; a parent rejected before its child; timer start planned, fired once,
missed runs skipped, stopped by a new version; gate start with and without process);
`test_prozess.py` and `test_stufe4.py` updated where the start timer changed (now
`timeCycle`/`timeDate`); the 15 other test files unchanged green; the manifest checked with the
platform's `validate_manifest`, `normalized_dest_needs` (`dienst`, any) and
`bus_model.declaration` (eight event types); `check-store`, `check-design` OK.

**Measured on `oaap-test`** in `vuebung` (`vuebung-vorgaenge` 0.31.0, test channel), as the
marked measuring persons `messung-claude` and `messung-pruefer-hh` inside the container,
**with the app's own tick on real time**. A throwaway destination `preise` (bearer, the secret
only on the platform) pointed to a small target on the host that checked the bearer and
answered like a flow (price = 10 % of the amount); afterwards unbound, removed, the target
stopped and deleted.

| # | Measured | Result |
|---|---|---|
| T1–T2 | door; models `messung-pruefung` (child) and `messung-bestellung` (parent, with BPMNDI) | 0.31.0; published |
| T3 | case V-2026-0044, record 8000 | at „Prüfen lassen“; child V-2026-0045 in `messung-hh`, parent set, reporter `case:V-2026-0044`, process at „pruefen“, context kunde/betrag, observed by `eingang` |
| T4 | both pages | parent: „Wartet auf den Kind-Vorgang“ with link, call marked in the diagram; child: „Teil von Vorgang“, the form for the reviewer HH |
| T5 | chat `step_form` | kind `call`, the child named, `may_act` false |
| T6 | reviewer HH completes the child | child closed; `ergebnis`, `geprueft` in the parent's context; entry „Kind-Vorgang V-2026-0045 abgeschlossen“; parent at „Preis holen“ |
| T7 | the tick | called after 55 s through the destination; `preis` = 800.0; „Preis holen abgeschlossen: Preisliste“; second child V-2026-0046 without process |
| T8 | the target's log | path `/preis`, bearer correct (added by the platform), only `betrag` sent, no `X-OAAP-*` header |
| T9 | the second child answered | closed itself (`returned`); parent with „Liefertermin KW 3 bestätigt.“, process ended, case closed |
| T10 | events | `stepcompleted` with `child` for both calls |
| U1–U2 | four more models | timer start planned for a date 150 s ahead, shown on the process page |
| U3–U5 | service with the target failing once | „Versuch 1 gescheitert (HTTP 503)“, retried by the tick after 60 s, done, case closed |
| U6 | service with the unbound destination `fehlt` | „nicht zugeordnet“, both ways of the lead on the page; skipped with reason, closed |
| U7 | the timer start | after 120 s case V-2026-0049 in `messung-hh`, reported by „Zeitgeber“; plan removed (once); completed |
| U8–U9 | a gate delivery (gate headers inside the container) | process `messung-meldung` started, `system` in the context; without `system`: 422 „System fehlt“ |
| — | event outbox; `oaap app events list`; log | 24 events since stage 4, all sent; seven process types `[tenant]`; only tick lines, no error |

Cases V-2026-0044..0050 left closed; the processes `messung-bestellung`, `messung-pruefung`,
`messung-dienst`, `messung-dienst-fehlt`, `messung-zeitgeber`, `messung-meldung` stay.

**Open in stage 5:** a test by Jörg; a
gate delivery through a real gate (only the headers were set inside the container; the gate's
path itself is unchanged since RFC-0135); RFC-0153 using child cases.

## 14. Non-goals

- A complete BPMN engine; compensation, event sub-processes, inclusive gateways, scripts.
- Moving running cases to a new version.
- File uploads in public forms.
- Substitutes, absence, and criteria beyond the unit (§15).
- Modelling in the chat (an assistant may draft a model later; publishing stays a person's act).

## 15. Later

- Decision tables (DMN) for roles by unit × amount × product line, and for rules at gateways.
- Hashtags (I-94) on processes and steps, to find the right specialist.
- A small decision model for gateways (I-80) once real decisions are recorded.
- The process as an asset type in the twin, a case as its instance (I-78).

## Deutsche Zusammenfassung

**Worum es geht:** Ein Mandant beschreibt einen Prozess in BPMN, also Schritte,
Entscheidungen, Fristen und Rollen (Lanes), dazu je Schritt die Felder. Ein Vorgang läuft
dann nach diesem Prozess in einer festen Version. Die Plattform wird **keine volle
Workflow-Engine**, sondern eine **Leitplanke**: Sie setzt durch, was prüfbar ist
(Pflichtfelder, wer einen Schritt abschließen darf, Fristen). Wo das Modell keine Regel hat,
entscheidet der Leiter des Vorgangs, Mensch oder Agent, und schreibt die Begründung hinein.

**Drei Bausteine:**

1. **Kontext je Vorgang:** getypte Felder, die von Schritt zu Schritt wachsen. Die Typen kommen
   aus derselben Feldliste wie bei den Toren, und eine Prüffunktion gilt für Tor, Formular und
   Schritt.
2. **Rollen nach Organisationseinheit (I-95):** Ein Schritt nennt nur die Rolle, etwa
   „Angebotsprüfung“. Die Einheiten liegen als Baum im Zwilling (Firma → Standort → Abteilung),
   dazu, wer welche Rolle für welche Einheit hat (Person, Team oder Spezialist). Zur Laufzeit
   sucht die Plattform in der Einheit aus dem Kontext, sonst darüber, sonst bei den Mitgliedern
   des Bereichs. Ergebnis und Suchweg stehen im Vorgang. Das entspricht der
   Zuständigkeitsermittlung im SAP Business Workflow.
3. **Formulare aus dem Prozess:** Die Felder eines Schritts sind sein Formular, im Vorgang und
   im Chat. Ein Startschritt mit `oaap:public` wird zum **Startformular für die Webseite**: Im
   Webbaukasten wählt man ihn als Baustein „Prozessformular“. Das Absenden startet den Vorgang
   mit gefülltem Kontext. Weitere Schritte füllen weitere Felder, so entstehen Formulare mit
   mehreren Bearbeitern.

**Beobachten:** Der Vorgang zeigt das Diagramm mit dem aktuellen Schritt. Eine Prozessansicht
zählt die Vorgänge je Schritt, überfällige, wartende und die Wiedervorlagen von heute.
Jeder Schritt ist ein Ereignis.

**Kind-Vorgänge:** Ein Aufruf startet einen Kind-Vorgang in einem anderen Bereich, das Ergebnis
kommt zurück. Nur der Leiter des Eltern-Vorgangs spricht nach außen. Das nutzt auch RFC-0153
(Postfach).

**Entscheidungen (14.12., einzeln, alle wie empfohlen):** D1 Leitplanke in `vorgaenge` statt fremder Engine; D2 nur
BPMN-XML mit `oaap:`-Attributen; D3 Modellierer `bpmn-js`, wenn die Lizenz passt; D4 Typen aus
der Torliste; D5 Einheiten und Rollen im Zwilling; D6 Suchreihenfolge Einheit → darüber →
Bereich → warten; D7 Regel oder Leiter mit Begründung; D8 Kind-Vorgänge; D9 Startformular im
Webbaukasten ohne Datei-Upload; D10 Versionen unveränderlich; D11 Rechte; D12 Leitfall
Angebotsprüfung je Standort, synthetisch auf oaap-test.

**Stufen:** 0 Lizenzen und Teilmenge messen; 1 Prozess, Kontext, Formulare im Vorgang; 2
Einheiten und Rollen; 3 Startformular auf der Webseite; 4 Fristen, Wiedervorlage,
Prozessansicht; 5 Kind-Vorgänge und Node-RED.

**Stufe 0 gemessen (14.12., §13.1):** bpmn-js ist MIT mit einer Pflicht: das kleine
bpmn.io-Logo bleibt im Diagramm sichtbar. Flowable und Operaton sind Apache-2.0, Camunda 8
teils nicht frei. Ein Testmodell (Angebotsprüfung mit zwei Bahnen, Entscheidung mit Regel,
Fristzeitgeber) geht durch bpmn-moddle und durch den echten Modellierer im Browser, ohne dass
eine `oaap:`-Angabe verloren geht; im Modellierer geänderte Dinge kommen genau so an. Befunde:
die Feldliste als `<oaap:field>`-Elemente statt als JSON-Attribut (F2); der Hochlade-Check muss
den Graphen prüfen, weil der Modellierer auch Sackgassen und Verzweigungen ohne Gateway
zulässt (F3); Rolle der Aufgabe, sonst der Bahn (F5, Vorschlag). Stufe 1 kann beginnen.

**Stufe 1 gebaut und gemessen (14.12., §13.2):** `vorgaenge` 0.26.0. Auf der Seite
„Prozesse“ lädt der Mandanten-Administrator ein BPMN-Modell hoch; es wird geprüft und als
unveränderliche Version abgelegt. Unter „Neuer Vorgang“ wählt man einen Prozess, und der
Vorgang zeigt im Überblick den Schritt, sein Formular (Pflichtfelder mit Stern) und den
Kontext. Eine Entscheidung mit Regel trifft sich selbst (wahr = Ausgang „ja“), eine ohne
Regel trifft die Leitung mit Begründung; am Ende schließt sich der Vorgang. Rollen gelten in
Stufe 1 für alle Bearbeitenden des Bereichs. Was erst später läuft (paralleles Gateway,
Aufruf, Service-Aufgabe), lehnt das Hochladen vorerst ab, damit kein Vorgang hängen bleibt.
Auf oaap-test im Mandanten vuebung liefen drei Vorgänge Ende zu Ende (13 Messpunkte
grün); das im Modellierer verbastelte Modell wird mit denselben zwei Gründen abgelehnt wie
in Stufe 0.

**Formular im Chat (14.12., `vorgaenge` 0.27.0):** Die MCP-Tür hat `step_form` (Schritt,
Felder mit Typ, Pflicht, Hilfetext und bisherigem Wert, bei einer Entscheidung Frage und
Optionen, dazu der Kontext, mit einer Formular-Ansicht im Chat) und `step_complete`
(abschließen oder nur speichern; bei einer Entscheidung Option und Begründung). Rechte und
Prüfung wie im Vorgang. Geschrieben werden nur die genannten Felder: Ein Ja/Nein-Feld, das
die Person nicht erwähnt, bleibt offen und gilt nicht als „nein“. Auf oaap-test liefen zwei
Vorgänge nur über die Chat-Tür bis zum Ende, einer davon mit Entscheidung der Leitung (13
Messpunkte grün). Damit es im Chat erscheint, nimmt der Mandanten-Administrator die zwei
Werkzeuge und die Ansicht in die Sicht `vg` des MCP-Gateways auf; in vuebung ist das
geschehen (Jörg: „Ja“). Offen: Jörgs Test in Browser und Chat.

**Stufe 2 gebaut und gemessen (14.12., §13.3):** `vorgaenge` 0.28.0, nach Weg 1 (Jörg:
„Ja, Weg 1“). Apps erfahren nicht, wer in welchem Team ist; deshalb bleibt Stufe 2 ganz in
der App. Die Einheiten liegen wie beschlossen im Zwilling (Typ „Organisationseinheit“ mit
Kürzel und „ist Teil von“), angelegt auf der neuen Seite „Rollen“ in `vorgaenge`. Wer eine
Rolle für eine Einheit hält, steht in der App: eine Person oder ein Bereich, dessen
Zuständige für das Team stehen. Erreicht ein Vorgang eine Aufgabe mit `oaap:unitField`, sucht
er die Halter an der Einheit, dann darüber, dann im Bereich des Vorgangs, sonst wartet der
Schritt. Der Weg steht am Schritt und im Verlauf, die Halter sehen den Vorgang und nur sie
erledigen ihn. Auf oaap-test lief der Leitfall D12 mit 15 Messpunkten grün: Prüfen für HH-VT
landet beim Bereich von HH, die Freigabe über 5000 bei der Person an der obersten Einheit,
München bei der Person an M. Offen: Jörgs Test; Realm-Teams als Halter und der Reiter im
Portal kommen, wenn Apps Teams lesen können.

**Stufe 3 gebaut und gemessen (14.12., §13.4):** `vorgaenge` 0.29.0 und `webbau` 0.11.0 (Jörg:
„baue stufe 3“). Ein Start im Modell mit `oaap:public="true"` und `oaap:writes` (Pflicht in
`oaap:requires`) ist ein Startformular für Webseiten. Keine neue Plattform-Tür: die
vorhandene Tür der Vorgänge nennt webbau die Formulare (nur Felder, nie das Modell; Standort
als Auswahl der Einheiten) und startet den Prozess mit den Formularwerten; Regeln laufen
sofort, der erste Schritt findet seine Halter. Im Webbaukasten gibt es den Baustein
„Prozessformular“; beim Veröffentlichen friert die Seite die Felder ein, ältere Versionen
nehmen die Vorgänge noch 30 Tage an. Lehnt der Prozess ein Formular ab, kommt es als Vorgang
ohne Prozess an – verloren geht nichts. Gemessen auf oaap-test (W1–W17 grün) aus dem
webbau-Container heraus mit dem echten Schlüssel durchs Gateway bis zum geschlossenen
Vorgang. Deine Seite `vuebung-web` habe ich **nicht** neu veröffentlicht, weil dein Entwurf
darin liegt. Offen: der Weg eines Besuchers über die veröffentlichte Seite (braucht
Veröffentlichen, auf dein Wort) und dein Test.

**Stufe 4 gebaut und gemessen (14.12., §13.5):** `vorgaenge` 0.30.0 (Jörg: „baue stufe 4“).
Ein Vorgang kann jetzt an **mehreren Schritten zugleich** stehen: ein paralleles Gateway teilt,
ein zweites führt zusammen, sobald jeder Weg angekommen ist. Ein **Takt** in der App (jede
Minute) lässt Zeit wirken: eine Frist (`oaap:deadline`) wird einmal als überschritten gemeldet,
der Schritt bleibt; ein Grenzereignis bricht die Aufgabe ab (z. B. Eskalation) oder öffnet,
nicht unterbrechend, einen Weg dazu; ein Zwischenereignis wartet. Die Leitung setzt eine
**Wiedervorlage** (für jeden Vorgang; die Liste hat „Wiedervorlage fällig“). Mit
`oaap:statusEvery` bekommt die meldende Person regelmäßig eine **Statusnotiz**, `{schritt}`
wird der jetzige Schritt. Die Seite eines Prozesses hat die **Prozessansicht**: der Ablauf als
Bild – vom Server aus den Diagramm-Angaben des Modellierers gezeichnet, ohne Skript und ohne
bpmn-js –, je Schritt die Zahl offener, überfälliger und unbesetzter Vorgänge, ein Klick listet
sie (nur die, die man sehen darf). Der Vorgang zeigt dasselbe Bild mit seinen Schritten
markiert. Jeder Schritt meldet sich als **Ereignis** an den Mandanten. Gemessen auf oaap-test
mit echten Fristen von ein und zwei Minuten (S1–S23 grün), der Leitfall V-2026-0043 lief von
der Erfassung über beide Wege, Eskalation, Warten und Regel bis zur Freigabe am Standort VU;
der Bus hat alle 17 Ereignisse angenommen. Offen: dein Test.

**Stufe 5 gebaut und gemessen (vorgaenge 0.31.0).** Damit läuft die ganze Teilmenge. Ein **Aufruf** legt einen **Kind-Vorgang** in einem anderen Bereich an, mit eigenem Prozess oder ohne, und gibt ihm Felder mit; der Eltern-Vorgang wartet. Ist das Kind beantwortet (es schließt sich dann selbst) oder geschlossen, kommen sein Abschlusstext und die vereinbarten Felder zurück, und es geht weiter. Nach außen spricht nur die Leitung der Eltern; höchstens fünf Ebenen. Eine **Service-Aufgabe** ruft einen Dienst über eine **Destination** der Plattform (die App sieht nie einen Schlüssel); der Takt ruft, wiederholt nach 1, 5 und 30 Minuten, danach entscheidet die Leitung: erneut versuchen oder mit Grund ohne den Dienst weiter. Ein Prozess startet auch **per Zeitgeber** (täglich o. ä., höchstens stündlich) oder **durch ein Tor** (eine Lieferung startet den Prozess gleichen Namens, die Felder stehen im Kontext). Gemessen auf oaap-test mit dem echten Takt (T1–T10, U1–U9 grün): Bestellung V-2026-0044 mit Prüfung als Kind V-2026-0045 beim Prüfer HH, Preis über eine echte Destination vom Wegwerf-Ziel (Schlüssel nur bei der Plattform), zweites Kind ohne Prozess beantwortet, Vorgang zu; ein Dienst mit Fehlversuch und Wiederholung, einer ohne Destination übersprungen, ein Start vom Zeitgeber, ein Start durch ein Tor; alle 24 Ereignisse gesendet. Befund F1: Ein Node-RED-Flow ist noch kein Ziel für Dienste, weil seine HTTP-Eingänge eine angemeldete Person verlangen. Noch am selben Tag gelöst (RFC-0146 §15): Ziel `app:<instanz>`, Node-RED ruft man unter `/dienst`; V-2026-0051 holte den Preis aus einem Flow. Offen: dein Test.
