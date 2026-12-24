# RFC-0162: MQTT for App Instances — a Topic Tree of One's Own, Without an Open Port

- **Status:** **Accepted (2026-12-24)** — D1–D9 as recommended (§9). Stage 0 measured (§7.1); stage 1 built in 0.1.555 and measured (§8.1), specified in
  `oaap.apps.runtime` 2.54, `oaap.events.broker` 0.8 and `oaap.core.portal` 2.31.
- **Date:** 2026-12-24
- **Authors:** Jörg (the need: the workshop hall, vehicles, more apps with live data), Claude (facts, design)
- **Depends on:** RFC-0032 and `oaap.events.broker`, RFC-0016 (a network per instance), RFC-0027 (keys),
  RFC-0054 (operator keys), RFC-0127 (events, D11), RFC-0146 §12 (rights per instance)
- **Relates to:** RFC-0068 (closed networks), RFC-0161 D9 (content), I-96 (MQTT as MCP tools), I-104 (workshop hall)

## Summary

Two apps of one tenant can exchange live data over the node's MQTT broker today only if the operator opens the broker's
port to the whole network and types a key into both. This RFC gives an app instance its **own topic tree**, its key and
the way to the broker at install. Another instance gets into that tree by a **grant** in the portal. The twin's topics
stay out of reach.

## 1. Facts (read 2026-12-24)

| # | Fact |
|---|---|
| F1 | No app container is in the broker's network. An app reaches the broker over the node's address on port 8883, and only on a node with the profile `exposed` (measured for I-104, M1). |
| F2 | The profile `exposed` opens 8883 to the node's whole network and lets the operator give other apps ports too. |
| F3 | The only key an app can use is an **operator key** (`oaap key issue --kind operator --grant 'halle/probe/#:readwrite'`). The operator issues it by hand and types it into the app. It expires after at most a year. |
| F4 | Grants of an operator key are free text outside `oaap/`. Nothing ties a tree to a tenant: two tenants can be given the same one. |
| F5 | A tenant key reads `oaap/<tenant>/#` and writes nothing (RFC-0127 D11). RFC-0127 also says that an app must never hold a broker key that reaches the twin's topics. |
| F6 | Every connection and topic is checked live at identity by `mqtt_acl.decide`; answers are remembered for 60 seconds. |
| F7 | The gateway and the broker are both attached to networks by the platform. The gateway already joins every instance network, with a low gateway priority so that published ports keep working, and is put back after it was recreated. |
| F8 | `instance_rights` (manifest 0.28) lets a tenant admin grant one instance twin types and event types. MQTT is not among them. |
| F9 | The broker has no limit on message size or on what a client keeps there. The same broker carries the fleet's own messages. |

## 2. What it is for, and what not

| Use | Way |
|---|---|
| "An order was finished" — something happened, others may care later | an **event** (RFC-0127), through its door |
| "Vehicle 3 is at K7, 82 % battery" — how it is now, several times a second | **MQTT**, this RFC |
| Reading a factory's own broker | a connection to a foreign broker (Node-RED today, I-96 later), not this RFC |

## 3. The tree

```
oaap-app/<tenant-id>/<instance>/…
```

- The **owner** of a tree is the instance whose name it carries. It may read and write everything below it. Names are
  unique on a node, so there is nothing to choose and nothing that can collide.
- `oaap-app` is a root of its own beside `oaap`. Under `oaap/<tenant>/` only the platform writes, and that stays true
  without an exception.
- What is below the instance is the app's own business. The hall uses `…/<room>/befehl|zustand|ergebnis|ereignis`.

## 4. The right

### 4.1 An app that needs it says so

```yaml
mqtt: true               # this app's instances get a tree of their own (hall app)
instance_rights:
  mqtt: true             # an instance may be let into other trees (Node-RED)
```

### 4.2 Into another instance's tree

The tenant admin grants it in the portal, on the card „Rechte je Instanz“ that exists. Or a setup recipe asks for it
(RFC-0161), and the person who runs it sees it in the preview.

| Kind | What |
|---|---|
| `mqtt-read <instance>[/part]` | subscribe below that tree or a part of it |
| `mqtt-write <instance>[/part]` | publish there |

A part keeps roles apart: Node-RED reads `befehl/#` and writes `zustand/#`, `ergebnis/#`, `ereignis/#`; a dashboard only
reads `zustand/#`. Both instances MUST belong to the same tenant. There is no grant across tenants.

### 4.3 What an instance never reaches

The twin's and the platform's trees (`oaap/`, `oaap-node/`, `oaap-via/`, `oaap-fleet/`, `$SYS`), a tree of another
tenant, `#` alone, and an ungranted tree of its own tenant. All of that is decided in `mqtt_acl.decide`, the one place
that decides today, by a third kind of key: `instance`.

## 5. The way

- The platform attaches the **broker to the network of an instance that has the right**, and to no other. Inside it answers
  as `oaap-mqtt`, port 1883. No port is opened on the node, `exposed` is not needed.
- The broker does not route between networks, so two instances see each other only through topics.
- The way is unencrypted, as between gateway and app: the network holds only the instance's own containers and the two platform
  services.
- After every recreation of the broker the links are put back, by the same function for update, minute run and restart. It
  has to know of the gateway's lesson (F7): the priority of a link decides over which network published ports answer.
- An instance with a closed network (RFC-0068) may have it. The broker is no way out: it passes nothing on to the
  internet, and only granted trees inside the tenant.

## 6. The key

- The platform makes it at install, without a person ever seeing it, and passes it to the container:

```
OAAP_MQTT_HOST=oaap-mqtt   OAAP_MQTT_PORT=1883
OAAP_MQTT_USER=…           OAAP_MQTT_PASSWORD=…
OAAP_MQTT_TREE=oaap-app/<tenant-id>/<instance>
```

- It opens the broker and nothing else, no page and no API. It ends with the instance. It has no expiry date, because an
  expiry would stop a hall in the middle of a day; `oaap app mqtt <instance> renew` replaces it.
- A withdrawn grant or key can work up to 60 seconds longer (F6).
- A rehearsal gets no key. On a node without the profile `broker`, an install says what is missing; the app starts and
  says the same.
- **Devices** (a vehicle, a sensor) sit outside. They keep port 8883, TLS and an operator key, whose grant may
  name an instance's tree. The portal page for that is stage 2.

## 7. Limits, and what has to be measured first

An app that floods the broker must not silence the fleet's messages (F9). Stage 0, on `oaap-test`:

| # | Question |
|---|---|
| M1 | Does the broker keep its published port and its fleet connections while it joins and leaves instance networks, also after an update and a reboot? |
| M2 | A size limit per message for all clients (proposal 256 KB): is it kept, and does any platform message exceed it? |
| M3 | One app sends 1,000 messages a second: what happens to the fleet's messages and to identity? |
| M4 | An app that uses a new topic per message, as the hall does for answers (`ergebnis/<id>`): each new topic is a question to identity. How many a second are bearable? |
| M5 | How many kept messages may an instance have, and who counts? Mosquitto has no such limit per client. |

If M3 fails, D6 changes to a broker of its own for apps.

### 7.1 Results (2026-12-24)

M1 on the running broker of `oaap-test`; M2 on a workstation; M3–M5 with a copy of broker and identity on the hardware
of `oaap-test`. Scripts: `oaap-lab/mqtt-fuer-apps`.

| # | Result |
|---|---|
| M1 | **Holds, with the low gateway priority.** Three networks joined and left ten times: no connection lost, 8883 stayed open. Joined **without** the low priority, Node-RED's connection broke. A restart keeps the networks, a recreation (as in an update) loses them; putting them back worked. A reboot of the machine was not measured. |
| M2 | Without a limit 5 MB pass. `message_size_limit` drops a message **and confirms it to the sender**; `max_packet_size` ends the connection and logs it. So: `max_packet_size 262144`. Largest platform messages: 21 KB (a node's status), 1.4 KB (a twin state). |
| M3 | **Holds.** Up to 5,000 messages a second on fixed topics, and unbraked about 28,000: no fleet message lost, sign-in and identity unaffected. D6 stays: one broker. |
| M4 | A new topic per message: 100 a second pass on `oaap-test` (median 4 ms), while the slower workstation queued for seconds at 100. Hence the rule: **fixed topics**; an answer goes to a topic per receiver, not per request. |
| M5 | 1,000 kept messages on new topics were stored in 1.7 s and read in 1.7 s; in that time fleet messages arrived up to 1.6 s late, none was lost. **Nobody counts in stage 1**; the size limit and the clearing at removal bound the damage. A limit per instance stays open. |

Found on the way: an app container that calls itself `identity` answers for the real service inside every network it
shares with the gateway or the broker, while the real one is being recreated. So service names of the platform are
refused in a manifest, and the broker asks for identity by its full name (`identity.oaap_default`).

Two additions to the design: a part of a tree may hold `+` for a whole level (`halle/+/befehl`), because the hall puts
the room before the kind; and an instance learns its granted filters from `OAAP_MQTT_GRANTS`.

## 8. Stages

| Stage | What | Done when |
|---|---|---|
| **0** | M1–M5 | each has a result |
| **1** | tree, key kind, manifest, network, card in the portal; the hall and Node-RED change over | the hall runs on `oaap-test` **without** `exposed`, no key was typed by anyone, and a third instance of the tenant hears nothing |
| **2** | devices: a page in the portal that issues a key for one tree, with a QR code or a file | a simulated vehicle outside the node reports into the hall |

Conformance baits: subscribe `#`, `oaap-app/#`, `oaap-app/<other tenant>/#`, `oaap-app/<tenant>/+/zustand`; publish on a twin
topic; write with a read grant; use the key at `/verify`; use it after removal of the instance.

### 8.1 Stage 1, results (2026-12-24)

Platform 0.1.555 on `oaap-test`, hall app 0.5.0, Node-RED package 0.6.0. Scripts: `oaap-lab/mqtt-fuer-apps`.

- **Done as the table asks:** with `exposed` off and 8883 closed, two teams finished their orders in the real chat. Nobody
  typed a key. A third instance of the tenant got every bait refused and heard nothing in 10 s.
- **The broker was recreated** (profile removed): it was back in both instance networks at once, both apps were connected
  again after about 5 s.
- **Grant for a part:** only that part was heard, writing was refused; after the withdrawal nothing more.
- **Replaced key:** refused by the broker after 60 s, as documented. The sign-in never took it (403, "for the MQTT broker only").
- **Removal:** the instance's kept messages were gone when an instance of the same name was installed. Renaming moved the tree.
- **Size:** 250 KB pass, 300 KB end the connection.
- **Portal:** granted and withdrawn there, 11 s each, because Node-RED starts anew.
- **Not measured:** a reboot of the machine; whether a rename clears the kept messages of the old tree (unit test only).

## 9. Decisions

**Decided 2026-12-24 (Jörg): D1–D9 as recommended.** The alternatives stay as the record of what was not chosen.

- **D1 — An instance's own tree.** Recommended: **yes, named after the instance**, with a root of its own (`oaap-app`).
  Alternative: freely named shared spaces; then someone must settle who owns "halle".
- **D2 — The way.** Recommended: **the broker joins the instance's network**. Alternatives: over the node's address as
  today (needs `exposed`); through the gateway as WebSocket (needs a person's session today).
- **D3 — Who lets an instance into another's tree?** Recommended: **the tenant admin**, per instance and part.
  Alternative: only the operator.
- **D4 — Does an app get its own tree at install, without a question?** Recommended: **yes**; it reaches nobody else's
  data with it. The install page names it.
- **D5 — Expiry.** Recommended: **none, ends with the instance**, renewable. Alternative: a year, renewed by the node.
- **D6 — One broker or two?** Recommended: **the one that is there**, with limits, if M3 holds. Alternative: a second one
  for apps; safer for the fleet, one more service on every small node.
- **D7 — Across tenants?** Recommended: **no**. Between tenants there are couplings (RFC-0136) and events.
- **D8 — Devices.** Recommended: **stage 2**, over 8883 with TLS and a key for one tree.
- **D9 — Order.** Recommended: **before the hall becomes a store app** (RFC-0161 stage 1), so that it needs no manual step.

## 10. Not in this RFC

Foreign brokers; MQTT as chat tools (I-96); browsers as MQTT clients of an app; bridges between nodes; history of values.

## Deutsche Zusammenfassung

**Worum es geht.** Die Hallen-App und Node-RED tauschen ihre Daten über den MQTT-Broker des Knotens aus. Dafür muss der Betreiber
heute einen Port für das ganze Netz öffnen, von Hand einen Schlüssel ausstellen und ihn in beide Apps eintragen. Das ist
der letzte Handgriff, der eine Installation der Halle aus dem Store verhindert.

**Der Vorschlag:**
- Eine App bekommt bei der Installation einen **eigenen Themenbaum**, ihren Schlüssel und den Weg zum Broker. Niemand tippt etwas ein.
- **Kein Port nach außen.** Die Plattform verbindet den Broker mit dem Netz genau der Apps, die ihn brauchen.
- In den Baum einer anderen App kommt eine Instanz nur mit **Freigabe des Mandanten-Admins**, auf Wunsch nur für einen Teil und
  nur lesend. Das steht auf der vorhandenen Karte „Rechte je Instanz“.
- Zwilling, Plattform, Flotte und andere Mandanten bleiben unerreichbar.

**Abgrenzung.** „Auftrag ist fertig“ ist ein Ereignis und geht weiter über den Ereignisbus. MQTT ist für laufende Zustände,
etwa wo ein Fahrzeug gerade ist. Einen fremden Broker wie den der Elbfabrik betrifft dieser RFC nicht.

**Zuerst messen.** Über denselben Broker laufen auch die Meldungen der Flotte. Eine App, die ihn überlastet, darf sie nicht
aufhalten. Zeigt die Messung ein Problem, bekommen Apps einen eigenen Broker.

**Stufen:**
- **0:** messen.
- **1:** Apps untereinander; die Halle läuft ohne offenen Port.
- **2:** Geräte wie Fahrzeuge und Sensoren, mit einer Seite im Portal.

**Gemessen am 24.12.2026 (Stufe 0).** Ein Broker reicht: Bei 5.000 Nachrichten je Sekunde ging keine Meldung der Flotte
verloren. Er bekommt eine Obergrenze von 256 KB je Nachricht; die größte Nachricht der Plattform hat 21 KB. Teuer sind nur
ständig neue Themen, deshalb die Regel: feste Themen benutzen. Wie viele Nachrichten eine App ablegt, zählt in Stufe 1
niemand. Dabei gefunden: Ein App-Container darf nicht wie ein Dienst der Plattform heißen, sonst könnte er kurzzeitig
für ihn antworten. Das lehnt die Prüfung des Manifests jetzt ab.

**Entschieden am 24.12.2026: D1–D9 wie empfohlen.**
- **D1:** Eigener Baum je Instanz, benannt nach der Instanz. *Ja.*
- **D2:** Der Broker kommt ins Netz der App, statt den Port zu öffnen. *Ja.*
- **D3:** Freigabe für fremde Bäume. *Durch den Mandanten-Admin.*
- **D4:** Den eigenen Baum gibt es bei der Installation ohne Rückfrage. *Ja, die Installationsseite nennt ihn.*
- **D5:** Ablaufdatum des Schlüssels. *Keins; er endet mit der Instanz und lässt sich erneuern.*
- **D6:** Ein Broker für alles oder zwei. *Einer, wenn die Messung es zulässt.*
- **D7:** Über Mandantengrenzen hinweg. *Nein.*
- **D8:** Geräte. *In Stufe 2.*
- **D9:** Reihenfolge. *Bevor die Halle eine Store-App wird.*
