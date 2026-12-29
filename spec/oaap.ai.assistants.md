# oaap.ai.assistants — Assistants: a View, a Prompt and a Model Name, Without Rights

- **ID:** `oaap.ai.assistants`
- **Version:** 0.25 (0.25: RFC-0167: a board read from the room view of another app of the tenant, §2k; no change of the format; reference chat 0.58.0, assets 0.6.0; 0.24: RFC-0166 stage 4: telling a person who is away, §2m; no change of the format; reference chat 0.55.0, vorgaenge 0.46.0; 0.23: RFC-0166 stage 2: waiting without the model, §2l; reference mcp-gateway 0.68.0, chat 0.54.0; 0.22: larger panel, 12 groups and 60 tiles, optional group field `closed`, §2d; reference mcp-gateway 0.67.0, chat 0.52.0; 0.21: RFC-0160 stage 3: optional tile field `choices`, options for a form field from a reading tool, §2d; reference mcp-gateway 0.66.0, chat 0.51.0; 0.20: RFC-0165 stage 1: optional field `board`, values beside a label seen by the camera, §2k; reference mcp-gateway 0.65.0, chat 0.50.0. 0.19: RFC-0164 stage 2: `context.bind`, values of the place in tools and tiles, §2j; reference mcp-gateway 0.63.0, chat 0.46.0. 0.18: RFC-0164 stage 1: optional field `context`, context cards, §2i; reference mcp-gateway 0.62.0, chat 0.45.0. 0.17: RFC-0102 stage 5: a person may keep a block of an answer as a file, and „not satisfied“ may carry kept files and the views of the round as data, §2c, §2h; no change of the format; reference chat 0.44.0, vorgaenge 0.44.0. 0.16: RFC-0102 stage 4: „not satisfied“ may carry the attachments of the round, each with its own tick, §2c; no change of the format; reference chat 0.43.0, vorgaenge 0.43.0. 0.15: RFC-0102 stage 3: `inputs.documents` takes effect -- the text of a document in a message, read on the device, how much of it the model gets, §2g; no change of the format; reference chat 0.42.0. 0.14: RFC-0102 stage 2: `inputs.images` and `inputs.photos` take effect -- pictures in a message, where they are kept, what the model gets of them, §2f; after a picture a grant does not count, as after a scan; no change of the format; reference chat 0.41.0, ai-gateway 0.20.9. 0.13: RFC-0102 stage 1: optional field **`inputs`** -- four switches for what a person may put into a message besides text, all off when absent; §2e; additive, the gateway is updated before the chat; reference chat 0.40.0, mcp-gateway 0.60.0. 0.12: RFC-0160: optional field **`panel`** -- tiles that call a tool of the view as a button or a form, without a model; the consent word `form`; §2d, §5; additive, a reader before 0.12 refuses the field, so the gateway is updated before the chat; reference chat 0.39.0, mcp-gateway 0.59.0. 0.11: the id of a deleted assistant stays with whoever could manage it — §2a; 0.10: RFC-0132: a changing call may run under a **grant** -- one tool, in one reach (conversation, assistant, workspace), given in the confirmation, visible at every call, listed, paused or deleted by the person; deleting tools at most for one conversation; the chat sends `X-OAAP-Consent: click | grant:<scope>` with `X-OAAP-Confirmed: yes`, reference chat 0.30.0). 0.9 (RFC-0119 §6: when the gateway names **`tools_gone: all`** for an assistant -- every tool of its view came from an app that was removed -- a chat starts no conversation with it and answers a running one with "Die Werkzeuge dieses Assistenten gibt es nicht mehr", instead of letting the model answer without tools; with `some` the conversation goes on; the chat's card says it, reference chat 0.21.0, `oaap.ai.mcp-gateway` 0.36). 0.8 (RFC-0117 stage 2: an entry of an exchange file MAY carry **`from`** -- `recipe:<id>@<major>`, the template the setup door made it from; a statement for the import, never part of the assistant: a gateway strips it on import and save, §3). 0.7 (RFC-0116 D9: **`view` is optional** -- an assistant without a view talks without tools: the chat asks no MCP gateway, sends the model no tools, and a tool call the model invents reaches no door; `gateway` without `view`, and `views: true` without `view`, are refused with a sentence, §2; additive. 0.6: RFC-0101 stage 3: optional field `support_queue`, the queue of the tenant's `vorgaenge` that a "not satisfied" case of this assistant goes to, §2, §2c; additive. 0.5: RFC-0101 stage 2: a person may rate an answer or a conversation with 0–5 stars; the rating names `assistant@rev` and is kept by the gateway that keeps the assistant, §2b. 0.4: RFC-0097 stage 1: assistants **live in the tenant's MCP gateway**, next to the views they name, with numbered revisions, a state `active | inactive` and the usage row's `assistant@rev`; the chat is the runtime; an assistant from the chat's configuration stays as "managed by configuration", §2a; additive for the format. 0.3: field `views`: the chat shows the views of MCP Apps,
  RFC-0075 D2). 0.2 (RFC-0074 stage 3: visibility and confirmation enforced by the
  chat app `apps/chat` 0.2.0, §2; the confirmation reaches the gateway as
  `X-OAAP-Confirmed`, §5). 0.1 (RFC-0074 stage 1: the format, the rule "no rights", the
  exchange file; how a chat acts as the person is procedure A,
  `oaap.core.identity` 2.13 and `oaap.ai.mcp-gateway` §3.9)
- **Status:** draft
- **RFC:** [RFC-0074](../rfcs/RFC-0074-assistants.md) (Accepted 2026-11-08, D1–D7; D2 superseded by [RFC-0097](../rfcs/RFC-0097-assistants-in-the-mcp-gateway.md))
- **Maturity:** stages 1–3 built and measured on `oaap-test` (2026-11-08): test
  page (24/24), chat app 0.1.0 with a real local model (23/23), chat app 0.2.0
  with assistants, visibility and confirmation at the gateway (26/26), tenant
  assistant and `/commands` end to end (18/18)

## 1. Purpose

A chat app on OAAP talks to a person with the help of a model and the tools
of an MCP gateway. An **assistant** says, for one purpose, which tools
(a view of the tenant's MCP gateway), which instructions (a system prompt and
a greeting) and which model (a name of the AI gateway) the chat uses.

An assistant **has no rights of its own** (RFC-0074 D1). It acts with the
rights of the person speaking to it, never more: what it may do is the
view ∩ that person's rights in the app behind each tool. The platform stores
no assistants (D2); a chat app keeps them in its own data, in this format, so
that a second chat app can import them.

## 2. The assistant

```yaml
id: reklamationen            # [a-z0-9][a-z0-9-]{0,47}, unique per chat instance
title: Reklamationen         # 1–80 characters
greeting: "Ich helfe bei Reklamationen."   # optional, 1–500 characters
system: |                    # 1–8000 characters
  Du bist der Assistent eines kleinen Handwerksbetriebs …
model: standard              # a model NAME of the AI gateway, never a model or an address
view: reklamation            # a view of the tenant's MCP gateway
gateway: vuebung-mcpgw       # optional: the gateway instance; required when the tenant has several
visibility: {scope: context, context: {team: service}}   # private | context | tenant
owner: <person id>           # 1–64 characters
commands: true               # optional, default false: the view's MCP prompts appear as /commands
```

As JSON the same object; YAML is shown for reading.

| Field | Rule |
|---|---|
| `id` | `^[a-z0-9][a-z0-9-]{0,47}$`, unique within one chat instance |
| `title`, `greeting`, `system`, `owner` | non-empty strings of at most 80 / 500 / 8000 / 64 characters; `greeting` optional |
| `model` | `^[a-z0-9][a-z0-9._:-]{0,63}$` — a name the tenant's AI gateway maps (`oaap.ai.gateway`, RFC-0064 stage 2). The tenant decides what `standard` means; the default rule is **local first** (D3) |
| `view` | optional (0.7), `^[a-z0-9][a-z0-9-]{0,47}$`, the name of a view (`oaap.ai.mcp-gateway` §5). Absent: the assistant has no tools, no commands and no views of MCP Apps |
| `gateway` | optional, an instance name; without it the chat uses its tenant's only gateway and refuses when there are several. Only with `view` (0.7): `gateway` without `view` is refused — who names a gateway believes the assistant has tools there |
| `visibility` | `{scope: private}`, `{scope: tenant}`, or `{scope: context, context: {<type>: <id>}}` with exactly one context (`<type>` `^[a-z][a-z0-9_]{0,31}$`, `<id>` 1–64 characters) |
| `commands` | `true` or `false` |
| `views` | `true` or `false` (0.3): the chat shows views of MCP Apps for this assistant's tools (RFC-0075 D2); default `false` |
| `support_queue` | optional (0.6): the id of a queue of the tenant's `vorgaenge` (`^[a-z0-9][a-z0-9-]{0,39}$`) for "not satisfied" cases of this assistant (RFC-0101 D6); absent or unknown there = the tenant's default queue |
| `panel` | optional (0.12), only with `view`: tiles beside the conversation, §2d |
| `context` | optional (0.18): `{required, kinds}`, §2i; `bind` (0.19), §2j |
| `board` | optional (0.20), only with `view` and `context.bind` for its tool: values beside a label seen by the camera, §2k |
| `inputs` | optional (0.13): `{codes, images, photos, documents}`, each `true` or `false`; absent = `false`, §2e |

- **No rights (D1).** A field that looks like a right — `key`, `api_key`,
  `token`, `secret`, `password`, `roles`, `role`, `on_behalf_of`,
  `principal`, `scopes`, `scope`, `grants` — is **refused with a sentence**,
  not ignored: who writes it believes it works.
- **Unknown fields are refused** in 0.1.
- **Without a view (0.7, RFC-0116 D9).** An assistant without `view` talks
  without tools — the literal "assistant without MCP" (writing help,
  explanations). The chat asks no MCP gateway for it, sends the model no
  tools, and a tool call the model invents anyway is answered "this tool does
  not exist in this view" without reaching any door. Its setup report checks
  only the model; its light is the model's. `views: true` without `view` is
  refused like `gateway` without `view`.
- **Visibility (D4)** is read by the chat app against
  `oaap.core.authorization`: *private* — only the owner; *context* —
  everyone with an assignment in that context, created by a key user of it;
  *tenant* — everyone of the tenant, created by a `tenant_admin`. A chat app
  declares the authorization object (the reference chat: `assistant` with
  activities `use` and `manage` and the context field `team`, so a context
  is `{team: <id>}`) and checks visibility **at every round**, not only when
  a conversation starts: a revoked assignment stops the next round. When the
  person's assignments cannot be read, no context assistant is visible
  (fail closed). Visibility orders; it does not protect data — what an
  assistant can do stays bounded by view and the speaker's rights (D1).
- **Writing tools (D6)** run only after the person confirmed the call in the
  chat, every time, with tool and arguments shown. Only the gateway's effect
  class (`oaap.ai.mcp-gateway` §5.2, `_meta` `oaap/effect`) makes a tool
  `read`; a tool without it counts as writing.
- **Commands.** With `commands: true` the chat offers the view's MCP prompts
  as `/name …`; the prompt's text becomes the person's message. Prompts are
  read through the same door and the same person as tools.

## 2a. Where assistants live (0.4, RFC-0097 stage 1)

An assistant's definition lives in the tenant's **MCP gateway**
(`oaap.ai.mcp-gateway` §3.9b), not in a chat. The gateway keeps the record
of §2 and adds what only it assigns:

- `rev` — the revision, an integer the gateway assigns on every save
  (n+1), never the writer; every revision stays readable until it is
  compacted;
- `state` — `active` (offered), `inactive` (shown to whoever manages it,
  not offered in a chat), `deleted` (gone for everybody; the revisions
  stay under the retention rule, and so does the id: only somebody who
  could manage the deleted assistant may save one under it again (0.11),
  because revisions and ratings hang on the id);
- retention (D6): every revision a usage row still names, plus the last
  20; older ones are **compacted** — number, time and author stay, the
  text goes.

Visibility (§2, `private` / `context` / `tenant`) is enforced by the
gateway with the same rule the chat used, now in a shared reading
(`oaap-apps/lib/assistants`), and with the gateway's own declaration of
the authorization object `assistant` (RFC-0045). A chat:

- reads the assistants a person may use from the gateway, as that person;
- sends `X-OAAP-Assistant: <id>@<rev>` with every call, so the usage row
  names the revision that spoke;
- moves its old file into the gateway once, by a `tenant_admin`, owners
  kept, the file renamed, not deleted; until then nothing changes;
- never falls back to its file once its assistants live in the gateway;
- keeps an assistant from its configuration (`CHAT_ASSISTANT`) as
  "managed by configuration", without revisions (D7);
- may be limited by the tenant to a list of assistants (D9).

The exchange file (§3) stays the same; `rev`, `state` and `manage` are
never part of it.

## 2b. Ratings (0.5, RFC-0101 stage 2)

- A person may give **0–5 stars** to an answer (the model's final text of
  a round) and to a whole conversation; 0 means "useless", not "no
  rating". The last rating counts; it can be withdrawn.
- Only answers of an assistant **with a revision** can be rated (RFC-0101
  D8): a rating names `assistant@rev`. An assistant managed by
  configuration (§2a) has none, so it is not rated.
- The rating carries the circumstances of the answer as they were then
  (model alias, the conversation's light, view, per tool call name,
  effect class and outcome), **never** arguments, results or names.
  Question and answer travel only with the person's tick.
- It is kept where the assistant lives, by the MCP gateway
  (`oaap.ai.mcp-gateway` §3.9c). The chat keeps the stars in the person's
  own history, so that the person sees what they gave.

## 2c. "Not satisfied" (0.6, RFC-0101 stage 3)

- From any answer (and from the conversation's menu) a person may hand
  the answer to the support. The chat pre-fills question and answer; the
  person edits both and writes what they expected (required).
- The case is of kind `question`, subkind `chat-answer`, object
  `{kind: conversation, id}`, and goes to `support_queue` (§2) or the
  default queue. It carries the circumstances as for a rating (§2b) and,
  per tool call, name, effect class and outcome; **arguments and results
  only for the cards the person ticks** (RFC-0101 D10).
- "The documentation is missing something" adds the help pages the answer
  linked and a help tool of the round delivered.
- **Attachments (0.16, RFC-0102 §7).** The dialog lists the pictures and
  documents the person sent with the question of this round, each with name,
  size, a preview and its own tick, **off by default**.
  - The case names the ticked ones (`attachments`: name, type, size, hash)
    and says how many were withheld, never which.
  - The bytes follow in a second step: per attachment the case app answers
    with a token (once, 15 minutes, this person, this case). The browser
    fetches the bytes from the chat as the person and brings them to
    `/platform/feedback/attachments/<token>` on the chat's own origin. Other
    bytes than the announced ones are refused.
  - Of a document the text travels (§2g), named as such.
  - The case app says with `attachments: true` in
    `/platform/feedback/session` that it takes them; otherwise the dialog
    says that they stay in the chat.
  - What does not arrive stays visible in the case as announced. The case
    itself stands.
  - **(0.17)** The dialog also lists the files the person kept from this answer
    (§2h; `origin: ai`, `by: assistant@rev`) and the views of the round as data
    (`application/vnd.oaap.view+json`: tool, URI of the view, result). The
    arguments of the call have a tick of their own, off by default. The HTML of
    the view does not travel, and the case app does not render it.
- The case enters only through the attested feedback route of the chat's
  own origin; the chat holds no key for cases. It keeps the case number in
  the person's history and reads its status as the person.

## 2d. The panel (0.12, RFC-0160)

```json
{"groups": [{"title": "Unsere Maschine", "tiles": [
   {"id": "ruesten", "tool": "maschine_ruesten", "label": "Rüsten", "icon": "tool", "color": "amber",
    "fixed": {}, "preset": {}, "say": "Rüste unsere Maschine für Auftrag {auftrag}."}]}],
 "all_tools": false}
```

| Field | Rule |
|---|---|
| `groups` | at most 12; `title` 1–40 characters; at most 60 tiles together (0.22; before: 6 and 24) |
| group `closed` | optional (0.22), `true`: the group starts folded; default `false`. No restriction, see below |
| `all_tools` | `true`: the chat adds one tile for every other tool of the view; default `false` |
| tile `id`, `tool`, `label` | required: `id` as in §2, unique in the panel; a tool name of the view; 1–40 characters |
| `icon`, `color` | optional, from the lists `PANEL_ICONS`, `PANEL_COLORS` of the reference reading |
| `fixed` | optional `{field: value}`: the person cannot change it; readable by everyone who may use the assistant |
| `preset` | optional `{field: text, number or boolean}`: filled in, can be changed; never the same field as in `fixed` |
| `say` | optional, 1–200 characters: the action as a sentence, `{field}` takes the value |
| `choices` | optional (0.21) `{field: {tool, value, args, label}}`, at most 10 fields, never a field in `fixed`; see below |

- A tile whose askable fields are all in `fixed`, or that has none, is a **button**; otherwise it is a **form**. The chat
  decides this from the tool as the gateway lists it now. A tile that cannot work is shown disabled with the reason.
- **Calls.** The chat builds the arguments itself from the stored tile and the values of open fields; a value for any other
  field is an error. The browser returns a digest of what it showed; if it no longer matches, nothing runs.
- **Consent.** A submitted form is the consent for its call. A button of a tool that is not reading shows the confirmation
  (RFC-0154) first, or runs under a grant (RFC-0132). The limits of a deleting tool stay.
- **Folding (0.22).** Every group can be folded and unfolded by the person; the title and the number of tiles stay visible.
  `closed` is only the start. What the person chose is kept in the browser per assistant and is not part of the assistant.
  The group „Alle Werkzeuge“ starts folded if there are other groups. A folded tile is not disabled, only out of sight.
- **Choices (0.21).** `tool` is a tool of the same view, `args` its arguments, `value` the key of a row that fills the field,
  `label` a text with `{key}`. The chat calls the tool as the person when the form opens, not when the panel is drawn; no
  model takes part and nothing enters the conversation. It takes the one list of objects whose rows have `value`, at most
  100 options. **A tool the gateway does not call reading is never called**, whatever the source says about it. If the call
  fails, the field is the ordinary one and says why. Choices help and do not restrict: any value the tool's schema allows
  can still be entered. Since the form is the consent, an option always shows the value it stands for.
- **The conversation.** A press is stored as a call `by: person`, starts no model turn, and reaches the model with the
  person's next message as call and result, introduced by a line of the chat.

## 2e. What may go into a message (0.13, RFC-0102)

```json
"inputs": { "codes": true, "images": false, "photos": false, "documents": false }
```

- `codes`: a QR code or barcode read on the person's device. `images`,
  `photos`, `documents`: attachments (RFC-0102 stages 2 and 3). A reader that
  does not offer a kind yet ignores its switch.
- Only an explicit `true` allows. An absent field or key means no.
- **A switch allows, it grants nothing.** The tenant may switch a kind off for
  the whole chat (the app's setting `CHAT_INPUTS`); for attachments the model
  must be able to use the kind, and the conversation's light applies as to
  text.
- The chat's server checks the switch of the revision in force with every
  message, not only the page.
- **A code is text.** Its picture stays on the device. The message carries
  `{format, text}`, at most five codes of at most 1,000 characters, without
  control and direction characters. The chat hands it to the model marked as
  the content of a code, each on one quoted line. No link in it is opened
  by itself. Since a person can type any text, this switch is a convenience,
  not a barrier.
- **The mark is no protection.** A small model may still follow a sentence
  printed on a label (measured). What protects is what protects against any
  foreign text: the model acts with the person's rights only, and a tool that
  changes something asks first (§5).
- **After a scan a grant does not count.** While a conversation carries a
  code, every call of the model that changes something asks, also when a grant
  (RFC-0132) covers the tool, and the card offers no new grant. This lasts for
  the whole conversation, because the model reads the code again with every
  message. A tile the person presses is their own act and keeps its rules
  (§2d).

## 2f. Pictures (0.14, RFC-0102 stage 2)

- **Two switches, one kind of data.** `images` offers choosing, pasting and
  dropping a picture, `photos` the camera of the device. The upload names which
  of the two it was, and the server checks that switch. It cannot see whether a
  picture really came from the camera: the difference is a convenience, that a
  picture is allowed at all is enforced.
- **Nothing leaves the device before the person sends.** The page prepares the
  picture: at most 2,048 pixels on the longer side, drawn anew, so location and
  other metadata are gone. An SVG, a GIF or whatever else the browser can show
  is sent as the drawn picture, never as the file. The original is not kept.
- **The server trusts none of it.** It accepts PNG, JPEG and WebP by their
  bytes, reads the structure to its end, drops every part that is not picture
  data (metadata, comments, anything after the end), and refuses the rest with a
  sentence: animated, above 2,048 pixels, above 1.25 MB, not what it claims.
- **At most four pictures per message.** The record at the message is `{id,
  name, kind, type, size, width, height, light}`; `id` is `sha256:<hex>` of the
  stored bytes, `name` is shown and never decides anything.
- **Scope is the person and the conversation.** Another person gets `404`. The
  response carries `Content-Security-Policy: sandbox` and `nosniff`. Pictures go
  with their conversation; what no message names is swept at the next upload
  and at the start of the app. A person has 200 MB (setting `CHAT_FILES_MB`).
- **Only a model that sees.** The AI gateway must say `oaap_vision: true` for
  the name; unknown means no. The page says so at the button, before a picture
  is chosen, and names a model that would do within the conversation's light.
  The server asks again with every message and never sends a picture elsewhere.
- **What the model gets:** the pictures of the last two messages that carry
  any. Older ones, and all of them once the switch is off or the model does not
  see, become a line with the name. The pictures are marked as something the
  person sent, not as an instruction.
- **After a picture a grant does not count,** for the reason and as long as
  after a scan (§2e): a picture can contain sentences too.

## 2g. Documents (0.15, RFC-0102 stage 3)

- **Text travels, the file does not.** Plain text, Markdown, CSV, JSON and PDF.
  The page reads the file on the device and sends only the text, and only when
  the person sends. The file itself is not uploaded and not kept.
- **A PDF is read in a worker of its own** whose response forbids every
  connection. The chat's server never opens a PDF. No script in a PDF runs.
  Each page is introduced by a line `[Seite n]`. Refused with a sentence: a PDF
  without text (scanned), one with a password, a file above 10 MB, a file that is
  not text.
- **The person can read exactly what the model gets,** before sending and later
  in the history.
- **How much.** At most 40,000 characters per message, all documents together,
  and at most five documents. If the AI gateway names the model's context
  (`oaap_context`, in tokens), the limit is at most 1.5 characters per token of
  it, which leaves about half for the conversation. What does not fit is cut
  at the end; the page says how much is kept **before** sending, and the model is
  told that it reads an excerpt.
- **The server trusts none of it.** It takes UTF-8 text, drops control and
  direction characters, counts itself, checks the switch and the limit of the
  model at every message, and refuses before anything is sent. File type, page
  count and original length are what the page says; they are shown and decide
  nothing.
- The record at the message is `{id, name, type, chars, total, pages, light}`;
  `id` is `sha256:<hex>` of the stored text. Scope, `404` for others, cleanup and
  the person's 200 MB are those of §2f.
- **What the model gets:** the documents of the last two messages that carry
  any, together at most twice the limit of a message, or once if the context is
  known and small. Older ones become a line with the name; the person can take
  one along again without uploading it. Each text stands between two marks that
  contain its own hash, so that a text cannot end itself early, and is marked as
  something the person sent, not as an instruction.
- **After a document a grant does not count,** as after a scan and a picture.

## 2h. Keeping a part of an answer (0.17, RFC-0102 stage 5)

- A person may keep a **code block, a diagram, an SVG or a table** of a final
  answer as a file. It is named at the message it came from. The person can
  view, download and remove it.
- **Only the person** does this. No tool and no answer creates a file, and the
  model is not told.
- The browser names the message and the number of the block. The server reads
  the content from the answer it holds.
- A table becomes CSV with semicolons; a cell that a spreadsheet would compute
  becomes text. Diagrams and SVG are kept as Markdown with their code block, so
  an SVG never becomes a file that carries script.
- Kept files share the space of the person's pictures and documents (§2f, §2g)
  and go with the conversation; at most 40 per conversation.

## 2i. A place set by a scan (0.18, RFC-0164 stage 1)

```json
"context": {"required": true, "kinds": ["arbeitsplatz"]}
```

- `kinds`: 1 to 10 ids of kinds of context card (`oaap.ai.mcp-gateway` §3.9f)
  this assistant accepts. `required` (default `false`): it does not talk
  without a card. A kind that does not exist yet is no error; the setup check
  names it.
- A card opens an assistant only if the assistant names the card's kind **and**
  the kind names the assistant.
- **One conversation, one card.** The card is set when the conversation is
  created, from its code, by the chat's server. It is never changed; another
  card starts another conversation. The conversation keeps the text of kind and
  card it started with.
- **Before every round, tile, command and view call** the chat's server asks the
  gateway whether the card still counts for this person and this assistant.
  Inactive, deleted, expired or a gateway that does not answer: the round does
  not run, with a sentence. An assistant that requires a card and a
  conversation without one: the same. The server decides, not the page.
- **What the model gets**, in this order: the assistant's `system`, the kind's
  instruction, the card's title and values, then what the chat adds. The
  instruction adds and never replaces. Values are introduced as statements of
  the operator, one per line, quoted; the text says that they hold for the
  whole conversation, also when the person names another place. What was printed
  on the label does not reach the model.
- A label of this chat scanned inside the chat becomes a card, never a message;
  the server refuses it as the content of a code (§2e). A card is not foreign
  text: the rule "after a scan a grant does not count" is not triggered by it.
- **In a conversation with a card only a grant given in this conversation
  counts**, and only such a grant is offered (RFC-0164 D8).
- The page shows the card's title and the values marked `show`. A value without
  this mark is not displayed, but **not secret**: the model knows it and may
  say it.
- The page takes the code out of its address and does not pass that address on
  (`Referrer-Policy: strict-origin`): otherwise it reaches the access log as the
  referrer of the page's scripts.
- **No right, no proof.** A printed code can be photographed. A card never
  unlocks anything. Without `bind` (§2j) a value reaches a tool only through
  the model, which may use another one (measured, RFC-0164 §12).

## 2j. Values of the place in tools (0.19, RFC-0164 stage 2)

```json
"context": {"required": true, "kinds": ["arbeitsplatz"],
            "bind": {"create_case": {"asset": "arbeitsplatz"}}}
```

- `bind`: `{tool: {argument: key}}`, 1 to 20 tools with 1 to 10 arguments each;
  the key is one of the card (`oaap.ai.mcp-gateway` §3.9f). It needs `view`. A
  tile of the panel (§2d) that fixes or presets a bound argument is refused when
  the assistant is saved.
- **In a conversation with a card** the chat's server
  - removes the argument from the schema the model sees and says in the tool's
    description that the chat sets it;
  - sets it when the call goes out, converted to the type of the schema;
  - **refuses** a call of the model that carries the argument, also with the
    right value; nothing reaches the gateway;
  - does not offer the tool at all if it does not know the argument, if the card
    has no value for the key, or if the value does not fit the type. A tile says
    why; so does the setup check.
- **Tiles and forms** of such a tool do not ask for the argument. They show it,
  marked as coming from the place. It is part of the digest of what the person
  saw.
- **A view of an app** may leave the argument out, or send the same value. Another
  value is refused.
- The confirmation card always shows bound values, marked "from this place", even
  if other arguments are cut off. The history and "not satisfied" show them too.
- **Without a card**, where the assistant does not require one, nothing is bound:
  the tool works as without `bind`. Who wants no other place requires the card.
- If `bind` changed while a call waited for its confirmation, the call is not
  carried out; the model may ask again.
- **It makes calls right, it is no barrier.** Another client with the same view can
  call the tool with any value the person may use. Where a value must be enforced,
  the bounds of the view or the rights of the app do it.

## 2k. A board at the place (0.20, RFC-0165 stage 1)

```json
"board": {
  "tool": "an_maschine_ansehen",
  "fields": [{"key": "zustand", "label": "Zustand"},
             {"key": "gemeldet", "label": "Gemeldet", "unit": "Stück"}],
  "refresh_s": 5
}
```

The person holds a camera at the label of a context card; the chat shows values of
the place beside the label, without a model and without a conversation.

- `tool`: a **reading** tool of the view with an entry in `context.bind`. When the
  assistant is saved, the gateway refuses a tool that is not in the view, that does not
  read, or whose required arguments do not all come from the card. The chat checks
  the same before it reads. **A board never asks.**
- `fields`: 1 to 6, shown in this order. `key` `^[A-Za-z_][A-Za-z0-9_]{0,63}$`, each
  once, names a key of the flat answer; `label` 1–40 characters, `unit` optional,
  1–12. A missing key, an empty value or a nested object shows "–". There are no
  thresholds, colours or formulas: the app that knows the machine says what
  its state means.
- `refresh_s`: 2 to 60, default 5.
- Kind and assistant name each other (§2i). If a label opens several assistants
  with a board, the person picks.
- **The page names the code and the assistant, never a tool or an argument.** The
  chat's server takes both from the stored assistant and card. What a page sends
  besides is ignored.
- **Reads are made as the person**, through the same view. Before every read the
  chat asks the gateway whether this code still counts for this person and
  this assistant (`oaap.ai.mcp-gateway` §3.9f); if not, the board ends.
- **Values are plain text**: no control or direction characters, at most 80
  characters, never markup.
- **One lookup per label.** A label is looked up once while the page is open, and
  that counts one scan, however often the picture shows it. *Assistent fragen* does
  not count a second one. No conversation arises from looking.
- **It reads only while somebody looks:** page visible and a board shown. After ten
  minutes without a touch it stops the camera and the reading, and says so.
- **Old values look old.** The age is always shown. After a failed read the last values
  are grey, after 30 seconds they are gone. A board is information, no safety
  device, and the page says so.
- **The camera page** is a page of its own (`ansehen`) with its own rules: scripts,
  worker and requests of this origin only, no foreign content, no frames.
  **Pictures stay on the device;** no picture and no position reaches the server.
  The camera runs after a tap and stops when the board is held, the page is
  hidden or left. The code appears in no address.
- **What the camera sees:** a label of this kind that is unknown, inactive or not for
  this person has the same frame "unbekannt". Any other code is ignored: nothing is
  shown, opened or sent. With several labels the board stands at the largest;
  the others show their title, and a tap changes over.
- Reads of a board are counted without the person (`oaap.ai.mcp-gateway` §9).
- **Read from the room view of another app** (0.25, RFC-0167 §5). `GET /api/board/at/<code>` answers an app of the same tenant with the board of that
  code: `assistant`, `title`, `refresh_s`, `values`. The same rules hold: read as the person, plain text, the code checked before every read. The `Origin`
  must be a name beside the chat's own; to any other page the answer sounds like an unknown code and is not readable. Without `?a=<assistant>` the
  first assistant with a board answers. No scan is counted, because the app that opened the label counted it. The room view reads only while the room is open.
- **A view may colour a state it knows.** The format still carries no colours. The room view takes the field labelled *Zustand* or *Status* and knows a few
  words (production green, set-up and waiting amber, fault red). A word it does not know has no colour and lights no lamp; after a failed read the lamps go out.

## 2l. Waiting without the model (0.23, RFC-0166 stage 2)

A reading tool may declare that it waits (`_meta["oaap/wait"]`, `oaap.ai.mcp-gateway` §5.2). A chat that knows the field
repeats the call by program and asks the model once, with the last answer. Nothing is stored in the assistant.

- **When it ends:** all fields in `until` have the declared value and type; or the answer is an error, no object, or lacks
  one of the fields; or `max_seconds` is over, never more than five minutes. In that last case the chat adds a note that the
  thing is not ready and that the model should ask the person.
- **Only `read`.** The chat checks the class itself and never repeats another tool, whatever is declared.
- **As the person, with the page open.** Each call is made in a request of the person's page. If the page is closed, nothing runs; the
  conversation then offers *Weiter warten* and *Abbrechen*.
- **The person comes first.** A line shows what is waited for and how long, with *Abbrechen*. The input stays usable; a new message ends the
  wait. Both take effect at once, also while a call is on its way, and a late answer is dropped. After *Abbrechen* the model is not asked.
- **In the conversation** stands one call with one result and the time waited, not the repetitions.
- **Steps:** a model turn whose calls only waited does not count towards the steps after one message, at most ten times.
- **A tile** with such a tool waits the same way, and no model takes part at all.
- An older chat ignores the field; the model then asks again as before.

## 2m. Telling a person who is away (0.24, RFC-0166 stage 4)

A person may ask in a conversation to be told when a case moves on. The chat then waits for an **event**, not for a tool, so the page may be closed.

- The chat offers the model a tool of its own, `bescheid_geben {vorgang}`. It is no tool of the view: it reaches no gateway, needs no confirmation,
  and reads nothing. It is offered only in a conversation with tools, once a case number was mentioned, and never in place of a tool of the view with that name.
- The chat accepts a case number only when **a tool result of this conversation** contained it, or the person filed the case from here. A number that only the person
  or the model wrote is refused. The check is on the text of the results: a tool that repeats its input without an error would pass.
- It keeps person, conversation, case and time. At most 10 open per conversation and 50 per person.
- The events come over `oaap.events.bus` (`subscribes: app.vorgaenge.case.progressed.v1`), granted once by the tenant. The chat MUST verify the signature,
  take each event id once, ignore events from before the request, and read the feed for what the push missed.
- On the event the conversation gets **one fixed sentence** with the case number and a mark in the list. Nothing else from the event is stored or shown: the
  chat does not know whether the person may still see the case. The details are read with the person's own rights, when they ask.
- The description of the tool names the cases still waited for. Otherwise the model, which never sees the sentence, takes an old request for open and does
  not ask again (measured).
- The sentence is not a message. It MUST NOT reach a model, and it does not disturb an open confirmation or wait. **No model runs.**
- It ends with the first event, after 30 days, when the person ends it, or with the conversation. The mark goes when the person opens the conversation.
- The chat cannot see whether the tenant granted the event. Until one has ever arrived it MUST say so in the tool's answer.
- No mail and no push message (RFC-0080).

## 3. The exchange file

```json
{"v": 1, "assistants": [ { … }, { … } ]}
```

Each entry must be valid by §2, and no `id` may occur twice. A chat app
imports such a file only as a whole: one invalid entry refuses the file,
with the sentences naming the entry by index.

**`from` (0.8, RFC-0117 stage 2).** An entry MAY carry
`"from": "recipe:<id>@<major>"` -- the template (`oaap.core.tenant` 2.13) the
setup door created the assistant from. It is written by an export, read by the
portal's import ("Aus Datei"), which reopens that template pre-filled, and is
**never part of the assistant**: a gateway strips it on import and on save, it
gives no right and changes no behaviour. Any other value is refused with a
sentence.

## 4. How a chat acts as the person

Not part of the format, specified where it happens:

- the manifest field `mcp_client: {use: true}` and the doors on the chat's own
  site — `oaap.apps.runtime` 2.32.3;
- the check at the door, procedure A — `oaap.core.identity` 2.13;
- the gateway side, the way `platform` and profiles `@<chat>` —
  `oaap.ai.mcp-gateway` §3.9.

**The browser drives the loop (D7).** Every round — a model turn, a tool call,
its result — is one request from the browser to the chat, so every round
carries a fresh assertion of the person (five minutes). A round longer than
that fails with a sentence; the chat never retries under an old assertion and
never keeps one beyond the request that brought it.

## 5. Security requirements

1. An assistant carries no credential and no right; a chat app refuses one
   that tries (§2).
2. The assistant's id reaches the gateway only as information
   (`X-OAAP-Assistant`) and is recorded there; no decision depends on it.
3. A chat app keeps no assertion of a person beyond the request that brought
   it, and has no fallback to its own principal: without an assertion, no
   tool call.
4. A confirmed call carries `X-OAAP-Confirmed: yes` to the gateway, which
   records it (RFC-0074 §5.6). It is the chat's statement, recorded for
   review — never a permission. (0.10) With it goes `X-OAAP-Consent`:
   `click`, or `grant:<conversation|assistant|workspace>` when a grant of the
   person covered the call (RFC-0132): one tool per grant, a deleting tool
   (`destructiveHint`) at most for one conversation, visible at every call it
   covers and revocable by the person. (0.12) `form`: the person filled in and
   submitted a form of the panel (§2d).

## 6. Conformance tests

1. The example of §2 is valid; without `greeting`/`commands` too.
2. Each field of the "rights" list is refused with the sentence of D1; an
   unknown field is refused.
3. Each required field missing is refused (`view` is no longer required, 0.7).
4. `model` as an address (`http://…`), with a space, empty or capitalised is
   refused.
5. Every malformed `visibility` (unknown scope, context missing, empty, two
   contexts, extra fields on `tenant`) is refused; `private` and `tenant` pass.
6. An exchange file with a duplicate `id` or without `v` is refused.
8. (0.7) An assistant without `view` is stored; a conversation with it reaches
   the model without tools, and an invented tool call reaches no door (bait:
   the gateway's door records nothing); with `gateway` but without `view` it
   is refused with a sentence.

7. (0.4) A save in the gateway creates revision n+1 and revision n stays
   readable; `rev` sent by the writer is refused; a person without the
   grant neither sees nor saves (bait: a private assistant of a second
   person never appears, also not by id); a field like `token` is refused;
   a revision a usage row names survives compaction.

9. (0.12) A panel is saved with the revision; an unknown field, a doubled
   tile id, a 61st tile, a 13th group, a field both fixed and preset, and a panel without
   `view` are refused. In the chat: a button of a writing tool reaches the
   door only after the confirmation; a value for a fixed field, a digest of an
   older panel and an unknown tile run nothing (bait: the door records no
   call); no press starts a model turn.

10. (0.13) `inputs` is saved with the revision; an unknown kind and a value
   that is not `true` or `false` are refused. In the chat: a message with a
   code reaches an assistant with `codes: true`; without the switch, or with
   the kind switched off for the tenant, it is refused and nothing is stored
   (bait: a direct request without the page); a code of 1,001 characters is
   refused; direction and control characters do not reach the model. With a
   grant for the tool, a changing call in a conversation with a code still
   asks (bait: the door records no call before the click); in another
   conversation it runs under the grant.
11. (0.14) Pictures. Without the switch an upload and a message naming a
   picture uploaded earlier are refused. An HTML file named `bild.png`, a PNG
   header followed by HTML, an SVG, an animated picture and one above 2,048
   pixels are refused; a picture above the size limit is refused with its body
   unread. A JPEG with a location and a PNG with a text chunk, sent past the
   page, are stored without them. Another person gets `404` for the picture's
   address, also after uploading the same bytes. With a model whose
   `oaap_vision` is not `true` the message is refused before any call of the
   model, and nothing is stored in the history. Pictures of the last two
   messages that carry any reach the model, older ones as a line. With a grant
   for the tool, a changing call after a picture still asks. Deleting the
   conversation deletes its pictures.
12. (0.15) Documents. Without the switch an upload and a message naming a
   text uploaded earlier are refused. Bytes that are not UTF-8, an empty text and
   one above 40,000 characters are refused; a body above the limit is refused
   unread. Control and direction characters are gone from the stored text.
   Another person gets `404`, and a document's id opens no picture. With a model
   whose context is small, a message above its limit is refused before any call
   of the model, and nothing is stored in the history. Texts of the last two
   messages that carry any reach the model between marks with their hash, older
   ones as a line, a cut one with the number of characters. With a grant for the
   tool, a changing call after a document still asks. In the page: a scanned PDF,
   one with a password and a damaged one are refused with a sentence; the
   response of the PDF worker forbids connections; nothing is uploaded before
   sending.
13. (0.16) Attachments of a case. Without a tick the case names no attachment and
   only the number withheld. With one tick exactly that one arrives, with the
   same hash. Other bytes with its token are refused, the token of another person
   gives `403`, a second use and one after 15 minutes `410`. An internal
   attachment is `404` for the reporter. HTML is stored as text and only
   downloaded. After the retention period the reporter's attachments are gone,
   hash, type and size stay.
14. (0.17) A block of an answer. The kept file equals the block in the answer the
   server holds, whatever the browser sends besides its number; server and page
   count the same blocks. A cell that starts with `=` is text. An SVG is never
   delivered as an image. The next model turn does not contain the file. A view
   in a case shows markup of its data as text; its arguments are missing without
   their tick.

15. (0.18) A place. An assistant with `required` answers no message, no tile and
   no command without a card, also when the request does not come from the page.
   A kind that names the assistant without being named by it opens nothing, and
   the other way round. A second card does not enter a conversation. After the
   card becomes inactive the next round does not run. The instruction stands
   after the assistant's text, a line break or a quotation mark in a value does
   not leave its line. A wider grant does not count and is not offered.
16. (0.19) A bound value. The model does not see the argument; a call that carries
   it reaches no door, also with the right value; the call goes out with the
   card's value, for the model, a button, a form and a view. A tool without the
   argument, or a card without the key, is not offered. The confirmation card
   names the value although six other arguments stand before it. Without a card
   the argument is open.
17. (0.20) A board. A tool that does not read, is not in the view or is not bound is
   refused when the assistant is saved. A tool or an argument in the page's request
   changes nothing. After the card becomes inactive, or gets a new code, the next read
   ends the board. A label in the picture for a minute counts one scan. A failed
   read turns the values grey. A foreign code causes no request. No request of the
   page carries a picture.

18. (0.23) Waiting. A wait of three minutes causes no model turn; the next one gets one result. A tool the gateway calls writing is
   never repeated, also when it declares `oaap/wait`. A message or *Abbrechen* during a running call takes effect before that call returns, and
   its answer does not enter the conversation. An error, a text or a missing field ends the wait. After an abort no call is left
   without a result. Another person cannot continue or end the wait.
19. (0.24) Telling. A case moves on while the page is closed: the conversation has the mark and one sentence, and no model turn happened. An unsigned event,
    one from before the request, another case or another type change nothing. A number no tool has shown is refused. One person never sees or ends the request of another.

The reference reading is `oaap-apps/lib/assistants` (copies in `apps/chat`
and `apps/mcp-gateway`), tested in both apps.

## 7. Dependencies

`oaap.ai.mcp-gateway` (views), `oaap.ai.gateway` (model names),
`oaap.core.authorization` (visibility by context), `oaap.core.identity`
(the assertion, procedure A).

## Deutsche Zusammenfassung

Ein **Assistent** ist eine Sicht des MCP-Gateways, ein Systemprompt mit
Begrüßung, ein Modellname des KI-Gateways und eine Sichtbarkeit — **ohne
eigene Rechte**. Er handelt mit den Rechten der Person, die mit ihm spricht.
Felder, die nach einem Recht aussehen (`key`, `token`, `roles`,
`on_behalf_of` …), werden mit einem Satz abgelehnt, unbekannte Felder auch.
`model` ist ein Name (z. B. `standard`), den der Mandant im KI-Gateway
zuordnet, nie eine Adresse. Die Plattform speichert keine Assistenten; ein
Chat hält sie in seinen Daten und tauscht sie als Datei
`{"v": 1, "assistants": [...]}` aus. Wie der Chat als die Person handelt
(Verfahren A), steht in Identity 2.13, Runtime 2.32.3 und MCP-Gateway §3.9.
Der Browser treibt die Schleife: jede Runde eine Anfrage, also eine frische
Zusicherung. Sichtbarkeit durchsetzen und Bestätigung schreibender Tools
kommen in Stufe 3.

## Deutsche Zusammenfassung (0.2, RFC-0074 Stufe 3)

Der Chat setzt die Sichtbarkeit jetzt durch: privat nur die Eigentümerin, Team
alle mit `assistant.use` in diesem Team (pflegen mit `assistant.manage`),
Mandant alle (pflegen nur `tenant_admin`). Geprüft wird bei jeder Runde; ein
entzogenes Recht hält die nächste Runde an, und sind die Berechtigungen nicht
lesbar, sieht niemand einen Team-Assistenten. Schreibende Werkzeuge laufen nur
nach Zustimmung; der Chat meldet sie dem Gateway mit `X-OAAP-Confirmed: yes`,
das Gateway schreibt es in die Messzeile. Mit `commands: true` werden die
Prompts der Sicht zu `/Befehlen`.

## Deutsche Zusammenfassung (0.7, RFC-0116 D9)

`view` ist freiwillig. Ein Assistent ohne Sicht spricht ohne Werkzeuge: der Chat
fragt kein MCP-Gateway, schickt dem Modell keine Werkzeuge, und ein erfundener
Werkzeugaufruf erreicht keine Tür. `gateway` ohne `view` (und `views: true`
ohne `view`) wird mit einem Satz abgelehnt.

## Deutsche Zusammenfassung (0.6, RFC-0101 Stufe 3)

Neues, freiwilliges Feld `support_queue`: der Bereich der App Vorgänge,
in den „Nicht zufrieden“ zu diesem Assistenten geht (sonst der Eingang).
„Nicht zufrieden“ (§2c): Die Person bearbeitet Frage und Antwort, schreibt
ihre Erwartung und kann „in der Doku fehlt etwas“ ankreuzen. Daraus wird
ein Vorgang `question`/`chat-answer` mit den Umständen. Argumente und
Ergebnisse von Werkzeugen gehen nur für angekreuzte Karten mit. Der Weg
ist nur die bezeugte Feedback-Route.

## Deutsche Zusammenfassung (0.5, RFC-0101 Stufe 2)

Antworten und ganze Gespräche bekommen 0 bis 5 Sterne (0 heißt
„unbrauchbar“). Bewertbar ist nur, was ein Assistent mit Revision gesagt
hat; die Bewertung nennt `assistant@rev` und die Umstände von damals, nie
Argumente, Ergebnisse oder Namen. Frage und Antwort reisen nur mit Haken.
Gespeichert wird im MCP-Gateway, neben den Revisionen; der Chat behält die
Sterne im Verlauf der Person.

## Deutsche Zusammenfassung (0.4, RFC-0097 Stufe 1)

Ein Assistent liegt jetzt im **MCP-Gateway** des Mandanten, neben den
Sichten, die er nennt, nicht mehr in der Datei eines Chats. Jedes Speichern
ergibt eine neue Revision. Die Nummer vergibt das Gateway, alte Revisionen
bleiben lesbar. Verdichtet wird erst, was keine Messzeile mehr nennt und
nicht zu den letzten 20 gehört. Dann bleiben Nummer, Zeit und wer, der Text
geht. Zustände sind aktiv, inaktiv (nicht angeboten) und gelöscht. Die
Sichtbarkeit prüft das Gateway mit derselben Regel wie bisher der Chat
(gemeinsames Modul) und mit einem eigenen Rechteobjekt `assistant`. Der
Chat liest die Assistenten als die Person und meldet `id@rev` an jeder Tür.
Seine alte Datei übernimmt ein tenant_admin einmal; die Besitzer bleiben,
die Datei wird umbenannt. Danach fällt der Chat nie mehr still auf sie
zurück. `CHAT_ASSISTANT` bleibt als Rückfall erhalten, und ein Chat kann
auf eine Liste von Assistenten beschränkt werden.

## Deutsche Zusammenfassung (0.8, RFC-0117 Stufe 2)

Eine Austauschdatei darf je Assistent `from: recipe:<vorlage>@<hauptversion>`
tragen: die Vorlage, aus der die Einrichtung ihn gemacht hat. Der Export
schreibt es, der Import im Portal („Aus Datei“) öffnet damit die Vorlage
vorausgefüllt. Zum Assistenten selbst gehört es nie; das Gateway streift es
beim Import und Speichern ab.

## Deutsche Zusammenfassung (0.9, RFC-0119 §6)

Meldet das Gateway für einen Assistenten `tools_gone: all` (alle Werkzeuge seiner Sicht kamen
von einer entfernten App), beginnt der Chat kein Gespräch mehr mit ihm und antwortet in einem
laufenden mit „Die Werkzeuge dieses Assistenten gibt es nicht mehr“, statt das Modell ohne
Werkzeuge antworten zu lassen. Bei `some` geht das Gespräch weiter. Die Karte im Chat sagt es.

## Deutsche Zusammenfassung (0.10, RFC-0132)

Ein ändernder Aufruf darf unter einer **Freigabe** laufen: ein Werkzeug, in
diesem Gespräch, für diesen Assistenten oder in diesem Arbeitsraum, erteilt im
Bestätigungsdialog. Sie ist an jedem Aufruf zu sehen und in der Liste zu
pausieren oder zu löschen. Löschende Werkzeuge gelten höchstens für ein
Gespräch. Der Chat schickt dem Gateway `X-OAAP-Consent: click | grant:<Reichweite>`.

## Deutsche Zusammenfassung (0.11, CS 1285)

Die Kennung eines gelöschten Assistenten bleibt vergeben. Nur wer ihn
pflegen durfte, legt unter ihr wieder einen an. An der Kennung hängen
Revisionen und Bewertungen, eine fremde Person läse sie sonst mit.

## Deutsche Zusammenfassung (0.12, RFC-0160)

Neues, freiwilliges Feld `panel`: das Bedienfeld. Eine Kachel ruft ein Werkzeug
der Sicht ohne Modell auf. Sind alle Felder fest, ist sie ein Knopf, sonst ein
Formular. Rechte gibt sie keine. Ein abgeschicktes Formular ist die Zustimmung
(`X-OAAP-Consent: form`), ein ändernder Knopf zeigt erst die Karte. Läuft etwas
anderes, als zu sehen war, läuft nichts. Zuerst das MCP-Gateway aktualisieren
(ab 0.59.0), dann den Chat (ab 0.39.0).

## Deutsche Zusammenfassung (0.13, RFC-0102)

Neues, freiwilliges Feld `inputs`: vier Schalter dafür, was die Person außer
Text in eine Nachricht legen darf: Codes, Bilder, Fotos, Dokumente. Fehlt ein
Schalter, heißt das nein. Er erlaubt nur; Mandant, Modell und Ampel gelten
weiter. Einen Code liest das Gerät, ins Gespräch geht nur sein Text, für das
Modell als Daten gekennzeichnet. In einem Gespräch mit Code gelten Freigaben
nicht für Aufrufe der KI: Was etwas ändert, fragt jedes Mal. Zuerst das MCP-Gateway aktualisieren
(ab 0.60.0), dann den Chat (ab 0.40.0).

## Deutsche Zusammenfassung (0.14, RFC-0102 Stufe 2)

Die Schalter Bilder und Fotos wirken. Ein Bild bleibt auf dem Gerät, bis die
Person sendet; vorher wird es verkleinert und neu gezeichnet, ohne Standort.
Der Server prüft es noch einmal am Inhalt und entfernt, was nicht zum Bild
gehört. Sehen kann es nur die Person selbst, und mit dem Gespräch verschwindet
es. Ans Modell geht es nur, wenn das KI-Gateway „versteht Bilder“ sagt, und nur
aus den letzten zwei Nachrichten mit Bildern. Nach einem Bild fragt der Chat wie
nach einem Scan vor jeder Änderung, auch bei einer Freigabe. Ob ein Bild wirklich
aus der Kamera kommt, kann der Server nicht erkennen.

## Deutsche Zusammenfassung (0.15, RFC-0102 Stufe 3)

Der Schalter Dokumente wirkt: PDF, Text, Markdown, CSV und JSON. Die Datei liest
der Browser der Person, und zwar in einem abgeschotteten Teil, der keine
Verbindung öffnen darf. Hochgeladen wird erst beim Senden, und nur der Text; die
Datei selbst bleibt auf dem Gerät. Die Person kann vorher und nachher genau den
Text ansehen, den das Modell liest. Eine Nachricht trägt höchstens 40.000 Zeichen,
bei einem kleinen Modell weniger; was nicht passt, wird am Ende abgeschnitten, und
das steht vor dem Senden da. Mit gehen die Dokumente der letzten zwei Nachrichten,
die welche haben. Nach einem Dokument fragt der Chat vor jeder Änderung.

## Deutsche Zusammenfassung (0.18, RFC-0164 Stufe 1)

Ein Assistent kann verlangen, dass die Person erst den Code an ihrem Platz scannt
(`context`, §2i). Der Server prüft das vor jeder Runde, nicht nur die Seite. Das
Gespräch gehört dann zu genau einer Kontextkarte; ein anderer Ort beginnt ein neues.
Das Modell bekommt nach dem Prompt des Assistenten die Zusatzanweisung der Kartenart
und die Werte der Karte, nie den Text vom Etikett. Breite Freigaben gelten dort nicht.
Eine Karte gibt keine Rechte und beweist keine Anwesenheit.

## Deutsche Zusammenfassung (0.17, RFC-0102 Stufe 5)

Eine Tabelle, einen Codeblock oder ein Diagramm einer Antwort kann die Person als
Datei speichern, ansehen, herunterladen und entfernen (§2h). Der Assistent kann
das nicht und erfährt nichts davon. „Nicht zufrieden“ bietet diese Dateien und die
Ansichten der Runde an, je mit eigenem Haken. Von einer Ansicht gehen nur die Daten
mit; die Argumente des Aufrufs haben einen eigenen Haken.

## Deutsche Zusammenfassung (0.16, RFC-0102 Stufe 4)

„Nicht zufrieden“ zeigt die Bilder und Dokumente, die mit der Frage gingen. Jede
hat einen eigenen Haken, der zunächst aus ist. Ohne Haken geht nichts mit; der
Vorgang sagt nur, wie viele fehlen. Mit Haken bringt der Browser der Person die
Datei selbst in den Vorgang, mit einem Schlüssel, der einmal, 15 Minuten und nur
für sie gilt. Von einem Dokument geht der Text mit.

## Deutsche Zusammenfassung (0.19, RFC-0164 Stufe 2)

`context.bind` sagt, welches Feld eines Werkzeugs aus der Kontextkarte kommt. In
einem Gespräch mit Ort sieht das Modell dieses Feld nicht mehr; der Server des
Chats setzt es ein. Schickt das Modell es trotzdem mit, läuft der Aufruf nicht.
Kacheln fragen nicht danach. Bestätigungskarte, Verlauf und „Nicht zufrieden“
zeigen den Wert mit dem Zusatz „von diesem Ort“. Kennt das Werkzeug das Feld nicht
oder fehlt der Karte der Wert, wird das Werkzeug nicht angeboten. Das macht Aufrufe
richtig, ist aber keine Sperre: Dafür sind die Grenzen der Sicht und die Rechte der
App da.

## Deutsche Zusammenfassung (0.20, RFC-0165 Stufe 1)

`board` beschreibt eine **Tafel**: ein lesendes Werkzeug und bis zu sechs Werte daraus. Auf der Seite „QR-Code erkennen“ hält man die
Kamera auf ein Etikett, und die Werte stehen daneben, ohne KI und ohne Gespräch. Die Seite nennt dem Server nur den Code und den Assistenten;
Werkzeug und Ort kommen aus dem, was gespeichert ist. Gelesen wird als die Person und nur, solange jemand hinschaut. Bilder verlassen das Gerät nicht.
Alte Werte werden grau und verschwinden nach 30 Sekunden. Eine Tafel informiert, sie ist keine Sicherheitseinrichtung.

## Deutsche Zusammenfassung (0.25, Tafel im Raum)

Eine App desselben Mandanten darf die Tafel eines Ortes für ihre Raumansicht lesen (`GET /api/board/at/<code>`), mit den Rechten der Person und ohne KI.
Fremde Seiten erfahren nichts. Farben und Lampen leitet die Raumansicht aus wenigen bekannten Wörtern ab; ein unbekanntes Wort bekommt keine Farbe.

## Deutsche Zusammenfassung (0.22, größeres Bedienfeld)

Ein Bedienfeld fasst jetzt **60 Kacheln in 12 Gruppen** (vorher 24 in 6). Jede Gruppe lässt sich ein- und ausklappen; Titel und Zahl der Kacheln
bleiben sichtbar. `closed` legt fest, ob eine Gruppe anfangs zu ist. Was die Person danach wählt, merkt sich ihr Browser je Assistent; es
gehört nicht zum Assistenten. Die Gruppe „Alle Werkzeuge“ ist anfangs zu, wenn es andere Gruppen gibt.

## Deutsche Zusammenfassung (0.23, RFC-0166 Stufe 2)

Wartet ein lesendes Werkzeug, etwa auf eine Maschine, dann fragt der **Chat** selbst nach und nicht mehr die KI. Die KI bekommt nur das Ergebnis.
Im Gespräch steht eine Zeile mit der Zeit und **Abbrechen**; schreiben geht jederzeit und beendet das Warten. Nach fünf Minuten ist Schluss, dann soll die KI
die Person fragen. Es läuft nur bei offener Seite und immer als die Person. Auch eine Kachel kann so warten, dann ganz ohne KI.

## Deutsche Zusammenfassung (0.24, RFC-0166 Stufe 4)

„Sag mir Bescheid, wenn der Vorgang weitergeht.“ Der Chat merkt sich die Nummer und wartet auf das **Ereignis**; die Seite darf zu sein. Dann bekommt das
Gespräch die Markierung **Neu** und einen festen Satz: „V-2026-0051 hat einen neuen Stand.“ Einzelheiten stehen dort nicht, weil der Chat nicht weiß, ob die Person sie
noch sehen darf. Es läuft keine KI, und der Satz geht nie an die KI. Beobachten lässt sich nur, was ein Werkzeug in diesem Gespräch schon gezeigt hat. Nach dem ersten
Bescheid oder nach 30 Tagen ist Schluss. Der Mandant gibt das Ereignis einmal frei. Keine Mail, keine Nachricht aufs Telefon.
