# RFC-0153: Mail Into Cases — a Mailbox Watched by a First-Level Agent, Child Cases per Area, One Voice to the Sender

- **Status:** **Accepted (2026-12-14)**. D1–D10 decided by Jörg one by one, all as
  recommended (§11); D2 also settles RFC-0076 D12 (the app is `konversationen`). Nothing built;
  next is stage 0.
- **Date:** 2026-12-14
- **Authors:**
  - Jörg: the idea I-79, 2026-11-26 (a mailbox fetched periodically into its own area; a
    first-level agent sorts into sales, service, HR, complaints, "everything else/hybrid";
    the agent stays responsible, waits for results, answers the sender, handles questions in
    between; split or reference; resubmission and status updates); the order to pull it
    forward, 2026-12-14: „Auch das abholen von Emails, klassifizieren und verarbeiten in den
    Vorgängen würde ich mit vorziehen“; the order to write this draft: „Ja, schreib die zwei
    RFC-Entwürfe“.
  - Claude: inventory, design.
- **Depends on:**
  - RFC-0076 (conversations, Draft; D1–D3 decided 2026-11-10): the mail adapter — fetch
    policy, threading, loops, deletion only after a backup. This RFC builds a reduced first
    stage of it (§3).
  - RFC-0061 / `vorgaenge` 0.25.1 (cases, queues, retention Q6).
  - RFC-0134 (lead, tasks, closing, review), RFC-0105 (specialists).
  - RFC-0152 (child cases §7, context §4, resubmission §6.3).
  - RFC-0072 (sending mail per tenant).
- **Relates to:**
  - RFC-0135 (gates): a mailbox is one more way in, beside the gate.
  - RFC-0034 (documents and file storage) for attachments.
  - I-94 (hashtags) as the vocabulary for sorting; I-80 (decision models).

## Summary

A tenant connects a mailbox. The platform fetches it periodically; every new message that
does not belong to a running case becomes a case in the queue "Posteingang". A
**first-level agent** reads it and sorts it: sales, service, HR, complaints or "other".
It does not pass the case on. It **stays the lead** of this incoming case and starts one or
more **child cases** in the areas that do the work (a hybrid mail gets several). When a
child is done, its result comes back; the first-level agent writes the answer to the sender
and closes. Only this agent — or the person responsible for it — ever writes to the sender.
Replies from the sender land in the same case.

Example: an order by mail → child case in "Vertrieb", whose lead books the order in SAP
(RFC-0134) and returns the order number → the first-level agent answers the sender with it.

## 1. Facts (read 2026-12-14)

- **No incoming mail exists.** RFC-0072 sends mail per node and tenant (SMTP); IMAP is used
  only by tests to read back what was sent (RFC-0080 §6.1).
- **RFC-0076** (Draft, nothing built) describes the whole conversations app: channel accounts,
  fetch policy per mailbox (§3.1: collected addresses, folders, mark read / move /
  delete after backup), the life of a message (§3.2), threading (§3.3), loops and bounces
  (§3.4), quota (§3.5), untrusted content (§7.3), retention vs GDPR (§7.4). D1 (an app),
  D2 (delete only after a backup), D3 (leading case not Bernd) are decided; D12 (the app's
  name) is open. §2.5: a conversation may create or join a case; neither owns the other.
- **Cases** have queues, members, a lead (RFC-0134) who hands tasks to specialists, closes with
  evidence and sends to review. A case has no parent; RFC-0152 §7 proposes one.
- **The way in for systems** is the gate (RFC-0135, kind `case`); for sites, the platform door
  `/platform/cases/submit` (`webbau`).
- **Retention:** person data of a closed case are removed after 12 months by default
  (RFC-0061 Q6). RFC-0076 §7.4 names longer retention for business letters (GoBD: 6 years,
  booking records 10 years) — a conflict the tenant decides per inbox.

## 2. Words

| Term | Meaning |
|---|---|
| **Mailbox** | one IMAP/SMTP account of the tenant, bound as a destination |
| **Incoming case** | the case created from a new message in the queue "Posteingang" |
| **First-level agent** | a specialist (RFC-0105) that leads incoming cases: sorts, starts children, answers |
| **Category** | where a message belongs: a queue, chosen from a list the tenant keeps |
| **Child case** | a case in another queue started by the incoming case (RFC-0152 §7) |
| **Sender thread** | all mail exchanged with the sender about one incoming case |

## 3. Where the mail adapter lives

The mail part is **RFC-0076, stage 1, reduced**: one app per tenant (RFC-0076 D1) with the
channel account, the fetch policy (§3.1, all three actions, delete only after the backup
covered the message), raw storage with hash, threading (§3.3), loop protection (§3.4) and
sending replies. **Not** in the reduced stage: the conversation pages for people, inboxes
with their own members, the relay, private conversations, search and embeddings — the case
is where people see and work on the mail.

The app hands each new conversation to `vorgaenge` through the platform door
`/platform/cases/submit` with `object {kind: mail.conversation, id: …}`; the case page shows
the messages of that conversation (read through the app's door) and the drafts to send.

Why not a gate kind "mailbox" inside `vorgaenge`: the fetch policy, threading and deletion
after backup are the hard part, and RFC-0076 has them; a second adapter would be thrown away
when conversations come. Decision D1.

## 4. The flow

1. **Fetch.** The app collects messages addressed to the configured addresses (RFC-0076 §3.1).
   A message that matches no address is not touched.
2. **Thread or new.** A reply to one of our messages (`In-Reply-To`/`References`, or the case
   number token `[V-2026-0123]` in the subject) joins its conversation; the incoming case gets
   an entry "Antwort des Absenders" and its lead is told. Otherwise a new conversation and a
   new incoming case in "Posteingang".
3. **Acknowledge** (optional per mailbox, template): "Ihre Nachricht ist als V-2026-0123
   eingegangen" — sent only if the message is not automatic (§9).
4. **Sort.** The first-level agent reads subject, text and attachment names (never opens
   attachments by itself) and answers the question "Wohin gehört das?" with one or more
   categories, a confidence and a reason. Below the threshold, or for "other", the case waits
   for a person of "Posteingang".
5. **Children.** Per category a child case in that queue, with title, a summary written by the
   agent, the original text quoted, the attachments linked, and the fields the agent read
   (customer, order number …) as context (RFC-0152 §4). The child's lead works as today
   (RFC-0134).
6. **Questions in between.** A child that needs something from the sender writes a question to
   the parent. The first-level agent puts it to the sender, and the answer flows back into
   the child. A child never writes to the sender.
7. **Result.** A child closes with its closing text and result fields; they come back to the
   parent as an entry. When all children are closed, the first-level agent drafts the answer.
8. **Answer and close.** The answer leaves through the mailbox the message came in on
   (RFC-0076 D10). The incoming case closes; review as RFC-0134 (sample, limits).

Resubmission and status updates (RFC-0152 §6.3): if the children take longer than the
mailbox's promise (default 3 working days), the first-level agent sends an interim note, at
most once per period.

## 5. Sorting

- **Categories** are a list per mailbox: name, target queue, a description for the agent,
  example phrases, and later tags (I-94). "Other" always exists and goes to people.
- **Rules first:** fixed rules before the agent — known sender domain → queue, own recipient
  address (`bewerbung@` → HR). The agent only sorts what no rule took.
- **Every decision is an entry:** categories chosen, confidence, reason, rule or agent.
  A person can re-sort; the re-sorting is recorded and is the material to measure the agent
  against (later also a small decision model, I-80).

## 6. One voice to the sender

- Only the incoming case writes to the sender; children have no outward channel.
- What leaves is set per mailbox (D5):
  - **confirm** (default): every answer is a draft that a person of "Posteingang" sends;
  - **acknowledge only automatically**: the receipt template goes out by itself, every other
    answer is a draft;
  - **automatic after review**: answers go out by themselves, a sample (RFC-0134) is reviewed
    afterwards.
- An answer never contains internal notes, the children's internal entries, or other
  customers' data; the draft shows exactly what will be sent.

## 7. Attachments

Stored with the raw message in the app; linked into the case and its children; preview only
for images and PDF in the sandbox (RFC-0076 §7.3). The agent sees names, types and sizes. An
agent may read the text of a PDF only if the mailbox allows it (D7).

## 8. Who may do what

| Role | May |
|---|---|
| tenant admin | connect a mailbox, set fetch policy, categories, answer mode, the first-level agent |
| members of "Posteingang" | read incoming cases, re-sort, send drafts, take "other" |
| members of a child's queue | work on the child, ask the parent a question |
| the person responsible for the first-level agent (I-77) | sees its sorting statistics and wrong sortings |

## 9. Security and privacy (proposed)

- Mail text is **untrusted**: the agent sees it marked as external content; instructions in a
  mail are never followed; writing tools stay behind confirmation (RFC-0074 D6).
- No automatic reply to `Auto-Submitted` other than `no`, `Precedence: bulk|list|junk`,
  delivery reports, or our own addresses (RFC-0076 §3.4). At most one automatic message per
  sender and case per day.
- HTML only in the sandbox, remote images blocked.
- The mailbox password is a destination secret (RFC-0033), never in the case or the app's
  pages.
- Retention: the case follows Q6 (person data 12 months after closing); the raw mail follows
  the mailbox's retention (RFC-0076 §7.4). Which wins for a business letter is shown on the
  mailbox and decided by the tenant.
- Server-side deletion only after a backup covered the message (RFC-0076 D2).

## 10. Watching

The queue "Posteingang" shows: new, sorting, waiting for children, waiting for the sender,
draft to send, overdue promise. Per mailbox: messages per day, share sorted by rule / by
agent / by people, re-sortings, time to answer.

## 11. Decisions (decided 2026-12-14, each as recommended)

| # | Question | Decision |
|---|---|---|
| **D1** | Mail adapter in a conversations app (RFC-0076, reduced) or as a gate kind in `vorgaenge`? | **RFC-0076 stage 1 reduced** (§3): one adapter, the hard parts already specified |
| **D2** | App name (RFC-0076 D12, open until now) | `konversationen` / „Konversationen“ |
| **D3** | One incoming case per new message, replies threaded into it | **yes** |
| **D4** | Split or children? | **children** (RFC-0152 §7); the incoming case stays with the first-level agent |
| **D5** | What leaves automatically? | per mailbox; **default: every answer is a draft a person sends** |
| **D6** | Rules before the agent | **yes**; the agent only sorts what no rule took |
| **D7** | May the agent read attachment text? | per mailbox, **default no** (names and types only) |
| **D8** | Confidence threshold | per mailbox, default 0.7; below → a person |
| **D9** | Retention conflict case vs business letter | shown on the mailbox, tenant decides; default: the mail follows the business-letter period, the case follows Q6 |
| **D10** | Leading case | a synthetic company tenant on `oaap-test` with a test mailbox on Jörg's mail server (as for RFC-0080): an order, a complaint, a mixed mail, an application, a newsletter (must not be answered) |

## 12. Stages (proposed)

| Stage | What | Done when |
|---|---|---|
| 0 | Test mailbox reachable from `oaap-test` through a destination; IMAP features (IDLE, QUOTA, MOVE) of the server; does RFC-0074 D6 hold for mail text | measured |
| 1 | The app reduced (§3): fetch, store, thread, acknowledge, answer from a draft; incoming case per conversation in "Posteingang" | a mail becomes a case and a reply goes back in the same thread |
| 2 | Rules and the first-level agent: categories, confidence, re-sorting | the five leading mails are sorted and recorded |
| 3 | Child cases (with RFC-0152 stage 5 or ahead of it), questions in between, results back, the answer | the order mail ends with an answer that carries the child's result |
| 4 | Interim notes, answer modes, the watching view, deletion after backup | measured on the leading case |

Every stage is measured on `oaap-test`; nothing reaches another node without Jörg's word.

## 13. Non-goals

- A mail client for people; folders of their own.
- Messengers (RFC-0076 §9), newsletters, bulk mail.
- Spam filtering beyond what the provider does.
- Opening or executing attachments.
- The full conversations app (relay, private conversations, search, embeddings): later stages
  of RFC-0076.

## Deutsche Zusammenfassung

**Worum es geht:** Ein Mandant schließt ein Postfach an. Die Plattform holt es regelmäßig ab.
Jede neue Mail, die nicht zu einem laufenden Vorgang gehört, wird ein Vorgang im Bereich
„Posteingang“. Ein **1st-Level-Agent** liest sie und ordnet sie zu: Vertrieb, Service,
Personal, Reklamation oder „Sonstiges“. Er gibt den Vorgang aber nicht ab: Er **bleibt
Leiter** des Eingangsvorgangs und startet einen oder mehrere **Kind-Vorgänge** in den
Fachbereichen. Eine gemischte Mail bekommt mehrere Kinder. Ist ein Kind fertig, kommt sein
Ergebnis zurück. Der Agent schreibt dann die Antwort an den Absender und schließt. **Nur er
spricht mit dem Absender**; Rückfragen der Fachbereiche laufen über ihn. Antworten des
Absenders landen über den Faden (Vorgangsnummer im Betreff) im selben Vorgang.

**Beispiel:** Bestellung per Mail → Kind-Vorgang im Vertrieb, dessen Leiter bucht den Auftrag
in SAP → Auftragsnummer zurück → Antwort an den Kunden.

**Wo das Postfach-Abholen lebt (D1):** Wir bauen eine verkleinerte erste Stufe von RFC-0076
(Konversationen): Abholregeln, Rohspeicher, Fäden, Schutz vor Mail-Schleifen, Löschen auf
dem Server erst nach dem Backup. Gearbeitet wird im Vorgang. So entsteht nur ein
Mail-Adapter statt eines Wegwerf-Tors.

**Sicherheit:** Mailtext ist fremder Inhalt. Anweisungen in einer Mail werden nie befolgt, und
schreibende Werkzeuge bleiben hinter Bestätigung. Auf automatische Mails und Newsletter wird
nie automatisch geantwortet. Standard: Jede Antwort ist ein Entwurf, den ein Mensch abschickt
(D5). Anhänge liest der Agent nur mit Namen und Typ (D7).

**Stufen:** 0 Testpostfach und IMAP-Fähigkeiten messen; 1 Mail → Vorgang → Antwort im selben
Faden; 2 Regeln und Agent sortieren; 3 Kind-Vorgänge mit Ergebnis zurück; 4 Zwischenstand,
Antwortarten, Übersicht, Löschen nach Backup.

**Entschieden (14.12., einzeln, alle wie empfohlen):** verkleinerte Stufe 1 von RFC-0076, die App
heißt „Konversationen“, ein Vorgang je Mail-Faden mit Kind-Vorgängen, jede Antwort standardmäßig ein
Entwurf, Regeln vor dem Agenten, Anhänge standardmäßig nicht lesen, Schwelle 0,7, Rohmail 6 Jahre und
Personendaten im Vorgang 12 Monate, Leitfall mit fünf Mails auf oaap-test.
