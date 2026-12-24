# RFC-0161: Content — Flows, Templates and Other Working Pieces an App or a Tenant Brings Along

- **Status:** **Accepted (2026-12-24)** — D1–D11 as recommended (§12). Stage 1 built and measured on `oaap-test` (2026-12-24, §11.1); stage 2 built and measured the same day (§11.2); stage 3 built and measured the same day (§11.3).
- **Date:** 2026-12-24
- **Authors:**
  - Jörg: the need. Rolling out content through our market; a Node-RED flow could be part of an application, like a
    template for an assistant; perhaps generic, with content types such as `nodered-flow`; a customer's own templates
    allowed too; mind that „Aufbau“ exists already.
  - Claude: facts, measurement, design.
- **Depends on:** RFC-0055 (tenant build, „Aufbau“), RFC-0109 (setup recipes, „Einrichten“), RFC-0104 (setup door),
  RFC-0119 (assistant templates from apps), RFC-0146 (Node-RED).
- **Relates to:** RFC-0117 (its stage 3, own templates, is taken over here), RFC-0077 (marketplace), RFC-0152 (processes),
  RFC-0159 (boards), RFC-0160 (panel), I-63, I-96, I-104.

## Summary

An app often needs more than itself. The workshop hall is an app, **and** a flow in Node-RED, **and** an assistant with
tiles. Today only the assistant can come with the app; the flow is put in by a script.

This RFC adds one word: **content**. A piece of content is a file with a **type**, for example `nodered-flow`. The app
that *uses* a type says so in its manifest and accepts it through its setup door. Content may come from an app package,
from the tenant itself, or from the marketplace.

Nothing new runs it. „Einrichten“ (RFC-0109) already has a preview, a run, a protocol and an undo. A recipe gets one new
item, and an app may bring a recipe.

## 1. Facts (read 2026-12-24)

### 1.1 Three things that look alike today

| In the portal | File | Who runs it | For what | What it can do |
|---|---|---|---|---|
| **Aufbau** (RFC-0055) | profile `oaap.tenant-profile/1` | operator | a **new** tenant | create the tenant, realm, addresses, install apps, accounts, set apps up |
| **Einrichten** (RFC-0109) | recipe `oaap.tenant-recipe/1` | operator, or the tenant_admin when released | an **existing** tenant | install missing apps, set apps up, destinations, steps for a person |
| **Assistenten** (RFC-0117, RFC-0119) | a recipe with `offers: "assistant"` | tenant_admin | one assistant | view, profile, model release, assistant |

All three use the same engine, and a profile can contain a recipe (`recipe.apply`). So the engine is there. What is
missing is the **cargo**.

### 1.2 What is there and what is not

| # | Fact |
|---|---|
| F1 | An app brings assistant templates in its package (`assistant_templates.path`). The node copies them per tenant, checks them, and drops what breaks a rule. They leave with the app. |
| F2 | A template from an app may touch only the app itself, the MCP gateway, the model gateway and the chat. It installs nothing. Templates over several apps come only from the platform (RFC-0119 D15). |
| F3 | A recipe is released by the operator for one tenant and one major version (`recipe:<id>@<major>`). A run then stays inside the tenant. |
| F4 | A recipe or profile file is at most 64 KB. The hall's flow alone has 41 KB. |
| F5 | These have a setup door: AI gateway, MCP gateway, help, BookStack, Node-RED and Forgejo. The cases app has none; a process is uploaded by hand on its page „Prozesse“. |
| F6 | Node-RED's door knows `editors`, `git` and `release`. It takes at most 64 KB per call. It cannot take a flow. |
| F7 | A door remembers what it made, with a digest, and never overwrites or removes what a human changed (RFC-0104). |
| F8 | A Node-RED production instance that received a release is read-only; flows reach it from the test instance through Forgejo (RFC-0146 §13). |
| F9 | The marketplace knows the asset type `oaap-profile`. A person downloads the file and uploads it on the node. Recipes and other content have no type there. |
| F10 | RFC-0117 planned „Als Vorlage speichern“ for a tenant's own assistant templates as stage 3. Not built. |
| F11 | An app reaches the MQTT broker only on a node with the profile `exposed`, with a key the operator issues by hand (measured for I-104). No manifest field asks for it. |

## 2. Measured: can Node-RED take a flow as one piece?

Local Node-RED with the dashboard package, the real flow of the workshop hall, 2026-12-24
(`oaap-lab/inhaltspakete/flow-reiter.js`). Node-RED's own interface has calls for one tab (`/flow`).

| Question | Result |
|---|---|
| Create the hall's flow as one tab beside a tab a person made | yes; the person's tab is unchanged; all 6 configuration nodes (broker, TLS, dashboard) are kept **at the tab** |
| Read it back and compare with the package | equal, so „unchanged since setup“ can be told |
| A person renames a node | recognised as changed |
| Replace it, delete it | both work; after deleting, only the person's tab is left |
| The same flow twice | refused with the same node ids („duplicate id“); works when the ids get a prefix per use |
| A value set at the tab arrives in the broker's user name | yes, so a flow can be shipped with open values |

Not measured: what the dashboard shows when two copies use the same page; subflows (Node-RED's call refuses them); all
of this inside our package `node-red` with a signed-in person.

**Conclusion:** one content item of the type `nodered-flow` is **one tab** with its configuration nodes.

## 3. Words

- **Content** („Inhalt“): one file with a type, an id, a version and a body.
- **Content type** („Inhaltstyp“): what the body is and who can use it, for example `nodered-flow`.
- **Receiver**: the app that accepts a type and turns it into something that runs.
- **Origin**: where content came from: the platform, an app, the tenant itself, the marketplace.
- **Content package** („Inhaltspaket“): a ZIP with contents and, if needed, a recipe that sets them up together. Needed only
  when there is no app to carry them.

## 4. A content file

```json
{
  "content": "oaap.content/1",
  "type": "nodered-flow",
  "id": "halle-boden",
  "version": "1.0.0",
  "title": "Workshop-Halle: Boden, Maschinen, Aufträge",
  "summary": "Zeigt die Halle als Dashboard und entscheidet, ob ein Befehl gilt.",
  "params": {
    "LAUF": {"kind": "word", "label": "Name des Laufs", "default": "probe"}
  },
  "body": {"nodes": [], "configs": []}
}
```

- One file, UTF-8, at most **1 MB**. `body` is JSON, or text for types that are text (a BPMN model).
- The content is **data for the node**: it reads the header, stores the file and never runs or interprets the body.
- `params` uses the kinds a recipe already knows. The receiver decides how a value enters the body; for a flow it is a
  value of the tab.
- **No secrets.** A content that needs one names it (`"secrets": ["Kennwort für …"]`), and the run stops at a step for a
  person. The checks of the marketplace against secrets run on every upload.
- An id from an app starts with the app's id and a dash (as RFC-0119 D7). A tenant's own ids and those of other origins
  are kept apart by origin, so no one can shadow another's content.

## 5. Content types

### 5.1 The receiver declares

```yaml
# manifest of node-red
content_types:
  - type: nodered-flow
    title: "Node-RED-Flow"
    runs_code: true        # its content is a program, not only data
```

The app must have a setup door. A call to it names the content's type, id, version, digest, values and body. The answers
of RFC-0104 stay (`present`, `made`, `would_make`, `conflict`, `refused`); new is `outdated` (§8). For contents the size
limit of a door rises to the 1 MB of §4.

**Only the receiver knows its type.** It checks the body, and its dry run says in plain sentences what the content will
do. For a flow, from what the package can already read: how many function nodes, whether files are read or written, and
which addresses outside it speaks to.

### 5.2 First types

| Type | Receiver | Runs code | Stage |
|---|---|---|---|
| `nodered-flow` | node-red | yes | 1 |
| `assistant-template` | MCP gateway | no | exists (RFC-0119); from stage 2 also as a tenant's own |
| `case-process` (BPMN) | vorgaenge | no | 3, as proof that a second, different type needs no change in the platform |
| board templates (RFC-0159), page templates (webbau), example data | their apps | no | later, each on its own |

The names in this table are fixed in the spec. A type of any other app begins with that app's id, so two apps never
mean different things by one word.

### 5.3 `runs_code`

A flow with a function node is a program inside the tenant's Node-RED. It can read what that instance may read and
send it to where that instance may send. So the type is marked, and §7 asks for more before it is used.

## 6. Where content comes from

| Origin | How it arrives | Leaves |
|---|---|---|
| **An app** | folder in the package, `content: {path: content/}`; copied per tenant at install and update, like templates | with the app; what was set up from it stays |
| **The tenant** | upload on „Einrichten“, or „Als Vorlage speichern“ in the receiving app | when the tenant deletes it |
| **The marketplace** | asset type `oaap-content`: a content package | when the tenant deletes it |
| **The platform** | shipped with the node, like today's templates | with an update |

„Als Vorlage speichern“ asks the receiver for the piece as content. Node-RED leaves credentials out of an export by
itself; the check against secrets runs on the rest, because a person may have typed a password into a function node.

## 7. Setting it up, and who may

### 7.1 One new item in a recipe

```json
{"id": "boden", "type": "app.setup", "name": "{flows}",
 "items": [{"kind": "content", "type": "nodered-flow", "id": "halle-boden", "params": {"LAUF": "{lauf}"}}]}
```

The recipe **names** the content, it does not contain it (F4). The node takes the file of the same origin as the recipe
and passes it to the door. A single content without a recipe is set up the same way; the page builds the one step.

### 7.2 An app may bring a recipe

This is what makes the hall one installation. An app gets the right to ship a **setup recipe** beside its assistant
templates, and that recipe may touch other apps: install Node-RED if it is missing, bring its flow, create the assistant.
This opens RFC-0119 D15, with a condition: such a recipe is **never free**. The operator releases it for a tenant, with
the release that exists today (F3), after seeing the steps and the receiver's sentences.

### 7.3 Who may do what

| | Data types | Types with `runs_code` |
|---|---|---|
| From an app's recipe | operator released the recipe | the same release covers it; the release page names the flow and what it does |
| The tenant's own | tenant_admin | tenant_admin, once the operator allowed this type for the tenant (`content:nodered-flow`) |
| From the marketplace | as the tenant's own, after an upload | as the tenant's own |

What always stays with a person at the place: the model, the data-protection light of a source, writing tools one by one,
passwords, and what a node opens to the network.

## 8. Updates and undo

- **Nothing changes by itself.** A newer version of the app shows „neuer Stand vorhanden“ at what was set up from it.
- **Untouched since setup:** the door answers `outdated`; a run replaces it, and keeps the old one for the undo.
- **Changed by a person:** `conflict`. The person chooses: keep theirs, or put the new one beside it. Overwriting is not
  offered; whoever wants it deletes their version first.
- **Undo** removes what the run made if nobody changed it, as every door does today.
- **The app is removed:** the flow stays and says that its template is gone. A running hall must not vanish because an app
  was exchanged.

## 9. Node-RED in particular

- One content = one tab. The door gives every use its own node ids and remembers which tab came from which content.
- Subflows and additional node packages are refused in stage 1. A content may name the node types it needs; if one is
  missing, the preview says which.
- A production instance with a release refuses content (F8). Content goes into the test instance or into one that has no
  test partner. On a test instance, a person commits the new flow before it can be promoted, as with any change.
- **The broker (F11) is not solved here.** A flow or an app needs a key for its own topics, without opening a port of the
  node. That concerns the hall, I-96 and every flow with MQTT, and touches the rule that no app may hold a key reaching
  the twin's topics (RFC-0127). It gets an RFC of its own: RFC-0162. Until then the hall's recipe stops at a step for the operator.

## 10. The workshop hall as first case

| Part | Today | With this RFC |
|---|---|---|
| Hall app | `oaap-lab`, by script | store package in `oaap-apps` |
| Flow with floor, machines, orders | script on the node | content `halle-boden` in the same package |
| Assistant, view, tiles | script, `assistent.json` | the app's recipe |
| Address between app and flow | typed twice | one value of the recipe; the hall's rooms are made in the app, not here |
| Model, light, writing tools | script | asked in the run |
| Broker key and port | by hand | by hand, until the RFC of §9 |

An app that carries its own content needs **no content package**. The package is for content without an app: a training, a
set of processes, flows of a customer.

## 11. Stages

| Stage | What | Done when |
|---|---|---|
| **1** | content file, `content_types`, `content.path`, recipe item `content`, an app's own recipe with release, Node-RED takes `nodered-flow`; the hall moves to `oaap-apps` | the hall is set up in an empty tenant on `oaap-test` from the store and „Einrichten“, with nothing typed in a console except the broker step; a second run says „vorhanden“; undo leaves a person's tab alone |
| **2** | the tenant's own content: upload, „Als Vorlage speichern“, use, delete; also for assistants (RFC-0117 stage 3) | a flow saved in one tenant runs in a second one; a password in a function node is refused with its place |
| **3** | marketplace type `oaap-content`; second type `case-process` with a setup door in the cases app | a content package from the market brings a process and a flow; the platform code knows neither type by name |

Conformance baits for stage 1: an app's content with a foreign id; a recipe of an app without a release; a content whose
type no app in the tenant accepts; a changed tab under an update; a body over 1 MB; a field that holds a secret.

### 11.1 Stage 1 as built (2026-12-24)

Normative text: `oaap.apps.runtime` 2.55 and `oaap.core.tenant` 2.13 (1.40). What the design left open, and what the first
case showed:

- **One use = content + instance it came from** (`halle-boden@<instance id>`). Two halls in a tenant bring the same recipe;
  each gets a flow of its own.
- **The broker step is gone.** RFC-0162 stage 1 came first, so the recipe grants Node-RED the hall's topic tree
  (`instance.rights`) and nobody types a key.
- **The address between app and flow** is not a value of the recipe but computed (`address_of`): at the time the recipe is
  filled in, Node-RED may not exist yet.
- **Three answers to a changed piece** instead of two: `stop`, `keep`, `beside`.
- **Measured, the open question of §2:** Node-RED's dashboard accepts **one** `ui-base` per instance. With a second one it
  shows no page at all, not even that of a person who was there first („We currently do not support multiple ui-base nodes“).
  So the door uses the base that is there; if there is none it makes one for all tabs and removes it once no page uses it.
  A second content with the same page path is refused: it needs an instance of its own.

**Measured on `oaap-test` (2026-12-24)**, an empty tenant, only through the pages of the portal, packages from a store source of
the node (the public store does not carry them yet):

- App installed, recipe released, „Einrichten“: Node-RED, MCP gateway and chat installed, flow, rights, address and assistant
  set up, about two and a half minutes, nothing typed on the console. The hall answered (codes, a new round, the demonstration).
- Second run: everything „vorhanden“, three seconds. A tab of a person next to it changes nothing.
- A new version replaces the untouched tab; the changed one stops the run beforehand; `keep` and `beside` do what they say.
- Rolled back: the changed tab stays. An instance the run had installed itself is removed, its data stays; the next run brought
  both the person's tab and the changed one back. The page had promised „Instanzen werden nie gelöscht“; it now says what
  happens, and a step that left something says so.
- Baits: foreign content id, over 1 MB, a secret: the app is installed, the content is refused with the reason. Without release
  the tenant_admin does not see the recipe and cannot run it. A type nobody receives: only in the test, not on the node.
- Found on the way: „Beim Betreiber anfragen“ listed recipes that apps of **other** tenants had brought. Now only one's own.
- After the push, with reference 0.1.557: the same from the **public store** in the emptied tenant, everything set up, the hall
  answered.
- Not measured: a conversation with a model in the new tenant (it had none).

### 11.2 Stage 2 as built (2026-12-24)

Normative text: `oaap.apps.runtime` 2.55.1 and `oaap.core.tenant` 2.13 (1.41). What the design left open:

- **No new page** (D3): „Eigene Inhalte“ stands on „Einrichten“, „Eigene Vorlagen“ on „Assistenten“, the operator's permission on „Aufbau“.
- **The node makes the recipe** for a single content, so preview, run, update and undo are the ones that exist.
- **The operator allows the type, never one file** (D6). A release for one file would hold for whatever it says tomorrow.
- **A topic is not copied but asked.** A flow that listens to an app of the first tenant carries that tenant's id in its topics.
  Saving turns it into a value: which app of *this* tenant?
- **An assistant carries neither lights nor writing tools.** Only one made from a template can be saved; the template brings view and tools.
- **An assistant from an app's setup** (the hall) points to that setup: it needs more than a template says.

**Measured on `oaap-test` (2026-12-24)**, two tenants, only through the pages of the portal; the tabs were put into Node-RED by
script, and the operator granted MQTT on the console:

- A tab with a function, an editor group, a wire junction, a broker for all tabs and a value of its own, and the hall's own flow:
  saved in the first tenant, downloaded, uploaded in the second, set up. Both run there; the first answered with its value and
  counted the states of **that** tenant's hall, the hall showed its line as connected.
- Second preview „vorhanden“. A changed tab saved again became 1.0.1; the second tenant saw „neuer Stand vorhanden“ and replaced it.
  Deleting the file left the flow running; undo removed it.
- A password in a function node: refused with the node's name and the field, when saving and when uploading.
- Baits: without the permission no run; the tenant_admin cannot give it to themselves; without the MQTT grant refused; the same
  version with another content, over 1 MB, an id with a path, no JSON: all refused. Content of another tenant is not there.
- An assistant made from „Leer“: saved, uploaded in the second tenant; „Vorlage öffnen“ shows title, greeting, instruction and model filled in.
- **Found by measuring:** a missing MQTT grant came up only in the run and left a failed run behind; now the preview stops.
  The instance's name had to be typed with the tenant in front; the short name is enough now.
- Not measured: a move between two nodes; setting up the assistant in the second tenant (it had no gateway).

### 11.3 Stage 3 as built (2026-12-24)

Normative text: `oaap.apps.runtime` 2.55.2, `oaap.core.tenant` 2.13 (1.42), `oaap.dist.marketplace` 0.7. What the design left open:

- **A package brings no recipe** (§7.3 said „if needed“). A recipe can touch other apps, and this one would come from a
  stranger, by upload. The node makes it from the contents: one need per app, one step per content, equal values asked once.
- **Its contents are the tenant's own contents**, grouped. All rules of stage 2 hold; the group comes, changes and leaves as a whole.
- **Names of types are data** (`content-types.json`), not code. Only the assistant template stays known, because a page opens it.
- **A process has versions that never change.** A new state becomes the next version, running cases stay on theirs. Undo
  withdraws a version no case uses, otherwise it stays and the run says so.
- **A value stays text.** `${NAME}` in a model is escaped for XML; a value cannot add a step.

**Measured on `oaap-test` (2026-12-24)**, one tenant, through the pages:

- Package with a flow and a process checked in to the marketplace, downloaded as tenant_admin, byte for byte the same, uploaded,
  preview, set up in five seconds. The flow answered with its value; the process stood there, a value with `&` and `<` intact.
- Without the operator's permission for flows the whole package could not be set up.
- 1.1.0: „neuer Stand vorhanden“, both replaced, undo brought both back to 1.0.0. With a case on the process, undo removed the
  flow, kept the process and named the reason.
- Baits: a package with a recipe is refused by the marketplace and by the node; a content of a package cannot be deleted alone.
- **Found by measuring:** the marketplace told people to paste the link into a package catalog, which does not take this type.
  The page now says what to do.
- Only in tests: archive bombs, links, paths, a version published by a person, a process started by a timer.
- Not measured: a second node; a package that calls a destination.

## 12. Decisions

**Decided 2026-12-24 (Jörg): D1–D11 as recommended („Ja, angenommen“).** The alternatives stay as the record of what was not chosen.

- **D1 — May content be part of an app?** Recommended: **yes**, a folder in the package, on the road of the assistant
  templates. Alternative: only separate packages; then an app and its flow can drift apart.
- **D2 — Generic with types, or only Node-RED flows?** Recommended: **generic**, the receiving app declares its types, and
  only it understands them. Alternative: build the flow alone; faster, but the next kind starts again from nothing.
- **D3 — A new page and engine for content?** Recommended: **no**; „Einrichten“ runs it, and „Aufbau“ gets it through
  `recipe.apply`. Alternative: a page „Inhalte“; clearer at first sight, but a fourth thing that looks like the other three.
- **D4 — May an app's recipe touch other apps?** Recommended: **yes, only after the operator's release per tenant**.
  Alternative: as today only the platform; then every hall needs a platform update.
- **D5 — A tenant's own content.** Recommended: **yes**, stage 2, by upload and „Als Vorlage speichern“.
- **D6 — Own content that is a program.** Recommended: **the operator allows the type once per tenant**; then the
  tenant_admin decides alone. Alternatives: free, since whoever edits flows can type the same by hand; or each file is
  released by the operator.
- **D7 — A newer version meets a changed one.** Recommended: **never overwrite**; keep, or put the new one beside it.
- **D8 — The unit in Node-RED.** Recommended: **one tab** (measured, §2). Alternative: the whole flow file; then a content
  would replace everything else in the instance.
- **D9 — The broker key.** Recommended: **an RFC of its own**, soon, because the hall stays half manual without it.
  Alternative: solve it here; this RFC becomes larger and waits for a network question.
- **D10 — Removal of the app.** Recommended: **what was set up stays**, marked. Alternative: it goes with the app.
- **D11 — Order.** Recommended: **stage 1 with the hall**, measured on `oaap-test` and accepted by Jörg; then 2 and 3.
  Alternative: the marketplace first; but then we distribute something that cannot be set up yet.

## 13. Not in this RFC

Selling or licensing content; signatures of foreign authors; automatic updates; content that changes the platform
itself; games of `oaap-games`; additional Node-RED node packages.

## Deutsche Zusammenfassung

**Worum es geht.** Eine App braucht oft mehr als sich selbst. Die Workshop-Halle besteht aus einer App, einem Flow in
Node-RED und einem Assistenten mit Kacheln. Mitbringen kann eine App heute nur den Assistenten.

**Antwort auf deine Frage: Ja, ein Flow kann Teil der Anwendung sein,** so wie heute eine Vorlage für Assistenten. Der
Entwurf macht daraus ein allgemeines Prinzip: **Inhalt** mit einem **Inhaltstyp**, zum Beispiel `nodered-flow`. Welche
Typen es gibt, sagt die App, die sie benutzt: Node-RED nimmt Flows, die Vorgänge später Prozesse. Die Plattform
transportiert nur und muss den Typ nicht verstehen.

**Verhältnis zum Aufbau.** Es gibt schon drei ähnliche Dinge, alle auf derselben Maschine:
- **Aufbau:** Der Betreiber legt einen neuen Mandanten an.
- **Einrichten:** Ein bestehender Mandant wird ergänzt, mit Vorschau und Rückbau.
- **Assistenten:** Vorlagen für einen Assistenten.

Ein viertes kommt nicht dazu. „Einrichten“ lernt, Inhalte mitzunehmen, und der Aufbau kann es damit auch.

**Woher Inhalte kommen:**
- **aus einer App:** Sie liegen im Paket und kommen mit Installation und Update.
- **vom Kunden selbst:** hochladen oder „Als Vorlage speichern“.
- **aus dem Marktplatz:** als Inhaltspaket. Das braucht es nur, wenn keine App den Inhalt trägt, etwa bei einer Schulung.

**Wer darf was:**
- Bringt eine App eine Einrichtung mit, die auch andere Apps anfasst, gibt der Betreiber sie je Mandant frei.
- Eigene Vorlagen ohne Programmcode nutzt der Mandanten-Admin frei.
- Ein Flow ist ein Programm. Eigene Flows darf er nutzen, sobald der Betreiber diesen Typ einmal für den Mandanten erlaubt.
- Modell, Ampel, schreibende Werkzeuge und Kennwörter entscheidet immer ein Mensch vor Ort.

**Updates:** Nichts ändert sich von selbst. Unveränderte Inhalte lassen sich ersetzen. Was jemand angepasst hat, wird nie
überschrieben; das Neue kommt auf Wunsch daneben.

**Gemessen (lokal, mit dem echten Hallen-Flow):** Node-RED nimmt ihn als einen Reiter auf, ohne die Arbeit eines Menschen
daneben zu ändern. Es erkennt spätere Änderungen und kann ihn ersetzen und löschen. Nicht gemessen ist, was das Dashboard
bei zwei Kopien derselben Seite zeigt.

**Bleibt offen:** Der Zugang zum MQTT-Broker ist weiter Handarbeit des Betreibers. Dafür gibt es RFC-0162 (angenommen am selben Tag).

**Stufen:**
1. Flow und Einrichtung kommen mit der App; die Halle zieht nach `oaap-apps` und ist der erste Fall.
2. Eigene Vorlagen des Mandanten, auch für Assistenten. **Gebaut und gemessen am 24.12.2026.**
3. Inhaltspakete im Marktplatz und Prozesse als zweiter Typ. **Gebaut und gemessen am 24.12.2026.** Ein Paket bringt keine
   eigene Einrichtung mit, der Knoten macht sie selbst: Eine fremde Einrichtung könnte sonst andere Apps ändern.

**Stufe 2 in Kürze.** Unter „Einrichten“ gibt es jetzt „Eigene Inhalte“: eine Datei hochladen oder einen Reiter aus Node-RED
oder einen Assistenten als Vorlage speichern, in einem anderen Mandanten wieder hochladen und dort einrichten. Ein gespeicherter
Hallen-Flow lief so in einem zweiten Mandanten und sprach mit dessen Halle. Steht ein Kennwort in einem Funktionsknoten, wird
nichts gespeichert, und die Meldung nennt die Stelle. Flows erlaubt der Betreiber einmal je Mandant. Schreibrechte und Ampeln
stehen nie in einer Vorlage. Nicht gemessen ist der Weg zwischen zwei Servern.

**Entschieden am 24.12.2026: D1–D11 wie empfohlen.**
- **D1:** Inhalte dürfen Teil einer App sein. *Ja.*
- **D2:** Allgemein mit Typen statt nur für Node-RED. *Allgemein.*
- **D3:** Keine neue Seite; „Einrichten“ führt es aus. *Keine neue Seite.*
- **D4:** Die Einrichtung einer App darf andere Apps anfassen. *Ja, nur nach Freigabe des Betreibers je Mandant.*
- **D5:** Eigene Vorlagen des Mandanten. *Ja, in Stufe 2.*
- **D6:** Eigene Flows. *Der Betreiber erlaubt den Typ einmal je Mandant.*
- **D7:** Neue Version trifft auf Geändertes. *Nie überschreiben.*
- **D8:** Ein Inhalt ist ein Reiter in Node-RED. *Ja.*
- **D9:** Broker-Zugang. *Eigener RFC, bald.*
- **D10:** App entfernt. *Eingerichtetes bleibt und wird markiert.*
- **D11:** Reihenfolge. *Zuerst Stufe 1 mit der Halle.*
