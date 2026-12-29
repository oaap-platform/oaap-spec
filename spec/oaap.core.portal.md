# oaap.core.portal — Web Portal

- **ID:** `oaap.core.portal`
- **Version:** 0.3.106 (**the site check reads the ports of a web site only**; reference 0.1.590). 0.3.105 (**„Teilnehmer anlegen“ asks whether the initial password stays**, only with an end of the accounts; RFC-0055 §19.15; reference 0.1.571). 0.3.104 (**the phone runs nothing another node answers**, 2.29; reference 0.1.569). 0.3.103 (**MQTT on the card „Rechte je Instanz“**, 2.31; RFC-0162 §4; reference 0.1.555). 0.3.102 (**„Bildschirm koppeln“** and the list of screens under *Zugänge*, 2.35; RFC-0159 §14.5; reference 0.1.554). 0.3.101 (**a bulk run can be narrowed at the machine** to apps or one tenant, 2.7; reference 0.1.546). 0.3.100 (**a page of another origin changes nothing**: one rule in front of every writing request, 2.34; reference 0.1.540). 0.3.99 (**an app's own API**: „Schnittstellen“ lists the instances that declare `apis`, `GET /interfaces/app/<instance>` manages their app clients (make, limit, key by coupling `app-client` or shown at once, remove) with usage, `…/<api>/openapi` renders the package's description with the instance's address; 2.33, RFC-0147 §11; reference 0.1.500). 0.3.98 (**a gate described as OpenAPI** -- `GET /interfaces/gate/<name>/openapi` renders the OpenAPI 3.1 of a gate of the tenant, generated from its field list (the list the gate checks a delivery against), with a download `.../openapi.json`; „Schnittstellen“ and *Tore* link to it; a gate of another tenant or an unknown name is 404; 2.32, `oaap.core.identity` 0.6.29, RFC-0147 §2; reference 0.1.498). 0.3.97 (**the page „Schnittstellen“** at `/interfaces` -- every offering of the tenant in one list with its faces, subscriptions, usage and state: the twin (REST, MCP, events; clients, keys, shares; calls of 30 days), the gates (address, valid accesses, last use, light), the views of the tenant's MCP gateways with the keys that open them (read by a host job `interfaces-gateways` through each gateway's setup door into `interfaces.json`, never a key) and the routes without login (from the package, or opened, while in effect); the twin's OpenAPI as a readable page per client at `/interfaces/twin/openapi`, served by the portal, no script; each offering links to the page that manages it; 2.32, RFC-0147 stage 3; reference 0.1.497). 0.3.96 (**a client's key by coupling and its limit on the page *Integration*** -- each client row offers „Koppeln“ (default: a ticket of kind `twin-client`, redeemable within a chosen window, the key born at redemption, scoped `oaap.twin`; the ticket page shows the line, the file, the browser link and the redemption by POST, and names REST, OpenAPI and MCP) and „Schlüssel sofort zeigen“ (the key once, as before); a column „Grenze“ shows the client's calls per minute and sets them (host job `twin-client-rate`, 1..6000, default 120) and how often a call met the limit in 30 days; the page „Kopplungen“ lists the kind as „Client des Zwillings“ with „Zurückziehen“; identity's browser page of a `twin-client` ticket shows the key once with the twin's REST, OpenAPI and MCP addresses; RFC-0147 stage 2, D7, D8; reference 0.1.496). 0.3.95 (**usage and connection on the page *Integration*** -- each client shows its calls of the last 30 days (REST, MCP, refused) and its last refusal in words, from the twin's `/internal/twin/usage`; a section „So verbindet sich ein Client“ gives the door's address, its OpenAPI, a curl line and the MCP entries for Claude Code (command and `.mcp.json`) and VS Code (`.vscode/mcp.json`), the key only as the variable `OAAP_TWIN_KEY` or a prompt, never its value; `oaap.data.twin` 0.28 §2.36/§2.37, RFC-0147 stage 1; reference 0.1.495). 0.3.94 (**rights per instance** -- the tab *Netz* of an instance whose package lets the tenant grant rights per instance (manifest 0.28 `instance_rights`) has the card „Rechte je Instanz“: every grant as a row (read or write a twin type, publish or subscribe an event type) with „Entziehen“, and a form per kind the package allows, a write with its group (D11); every act a spool request `rights` the host judges again with the function of `oaap app rights`; 2.31, `oaap.apps.runtime` 2.47, RFC-0146 §12.1; reference 0.1.488). 0.3.93 (**a share handed to the partner** -- on the page *Integration* each share has „Kopplung erzeugen“ (with the window): a ticket of kind `twin-share`, shown once, that says what is shared and carries no browser link; the new section „Eingehende Freigaben“ takes such a ticket (a name for it here and the ticket), redeems it at the provider and hands the key to the tenant's twin, never shown; it lists each incoming share with the provider, state („läuft“, „Klingel an“, „vom Anbieter abgelehnt“ with „erneut lesen“), objects, objects that left, last read; „Kopplungen“ lists the kind as „Freigabe für einen Partner“; `oaap.data.twin` 0.18 §2.30, RFC-0145 stage 2; reference 0.1.464-0.1.467). 0.3.92 (**shares for partners** -- the page *Integration* has a section „Freigaben für Partner“: each share with its root (linked), relations, types, groups, the number of objects in it now and when it was last checked, and a form (name, root, relations, types, groups) that makes the share as a job, the key then issued as for every client; `oaap.data.twin` 0.17 §2.29, RFC-0145 stage 1; reference 0.1.461). 0.3.91 (**the twin's tree opens on demand** -- the page *Baum* of an object shows everything down to the depth, below it „aufklappen (n)“ per node (the node's id added to `?expand=`, at most 50) and „zuklappen“, the number of objects on the page and a sentence when the twin stopped at 2 000; no script, `oaap.data.twin` 0.16.7 §2.10, RFC-0123 D26; reference 0.1.460). 0.3.90 (**a platform key as a coupling** -- „Schlüssel ausstellen“ has „Kopplung erzeugen“ (default, with the window) and „Schlüssel sofort zeigen“; the ticket page for a platform key; „Kopplungen“ lists both kinds and withdraws a platform-key ticket itself; 2.21, RFC-0136 §13; reference 0.1.459). 0.3.89 (**rights of a team** -- the page „Organisation“ shows per team, in a
  column „Rechte“, the collections its realm group gives (asked of identity as the person,
  `oaap.core.authorization` 0.6 §2.14), and links „Paket zuordnen“ to the tenant's admin app
  (an instance with the admin door open) with the team's group filled in; 2.30, RFC-0131 §12;
  reference 0.1.457). 0.3.88 (**„Organisation“, stage 3** -- the realm-group cell says whether the
  team's first owner was put into the group („Owner darin“ / „Owner nicht darin“ with the
  reason), the wiki takes part as a store system that makes areas (shelves), 2.30,
  RFC-0131 §11; reference 0.1.456). 0.3.87 (**page „Organisation“** -- `/tenant/org` for the tenant_admin (and the server_admin per tenant): the company and its teams as rows with owner, realm group `/Teams/<slug>` and per store system whose setup door knows `area` whether the organisation exists, with „In <system> anlegen“; „Neues Team“ (title, slug, owner); „Neu lesen“; every act a spool request `tenant-org` the host judges again, 2.30, RFC-0131 §4; reference 0.1.430). 0.3.86 (**arrivals from a campaign** -- the tab „Seitenstatistik“ lists *Über Kampagnen angekommen*: page views that came with `utm_campaign` per campaign, and the visits among them with more than one page; the tenant page *Kurzlinks* adds the columns *angekommen* and *geblieben* (7 and 90 days) to its campaigns, only when there are arrivals; never in an instance's own campaign rows, 2.23/2.28, RFC-0144 §17; reference 0.1.425). 0.3.85 (**the chat reads the picture** -- the platform names the source `lage` to every MCP gateway of a tenant, served by the portal at `/situation/mcp`: four reading tools (`lage_heute`, `lage_woche`, `instanz_lage`, `kampagnen`) answering what the phone shows the same person, with where the button is and never an action; „Frag den Assistenten“ on the phone opens the tenant's chat with a started question; 2.29, RFC-0142 §21; reference 0.1.423). 0.3.84 (**campaigns on the phone** -- the screen *Kurzlink* becomes *Kampagnen*: what the links and campaigns a person may read did (today, the last 7 days against the 7 before, the best day, 14 days as bars; `GET /m/api/kampagnen`, counts only); a link paused, resumed or retargeted with the fingerprint (`shortlink-pause`, `shortlink-resume`, `shortlink-retarget`, only a link the instance owns, as the phone saw it); a bound Verantwortliche makes links for their own instance; 2.29, RFC-0142 §20; reference 0.1.422). 0.3.83 (**the bound persons, „Lage gesehen“ and the planned reboot on the phone** -- a person bound to instances (RFC-0143) pairs a phone and reads the picture of those instances only, with the buttons of their role; an open matter carries who has seen it and a button „Gesehen“ (`POST /m/api/gesehen`, no fingerprint, mails nothing); the `server_admin` moves a planned reboot by one day with the fingerprint (`reboot-postpone`, the node's new door `care-reboot`); 2.29, RFC-0142 §19; reference 0.1.421). 0.3.82 (**versions on the phone** -- the card *Aktionen* adds „Test → Produktion“ (from the test instance a production instance was promoted from, never a new or another target), „Zurück auf <version>“ (the newest retained package that does not run) and „Zurück auf das vorige Abbild“ (right after a rebuild), each with from → to on the button and in the fingerprint's question; the versions are fields of the confirmed action and the portal sends only while they are still true; a widening of the envelope is never confirmed on the phone, 2.29, RFC-0142 §6 stage 3 second part, reference 0.1.420). 0.3.81 (**actions on the phone** -- a card *Aktionen* on an instance of the app: Wartung an/aus, Neu starten, Anmeldung erzwingen/freigeben, Aufwecken, KI-Abrufer, Seiten-Check jetzt; each confirmed with the fingerprint (two taps), sent by `POST /m/api/aktion` only when the digest identity confirmed matches the request, the same spool action as the portal's button with `via: mobile`, 2.29, RFC-0142 §6 stage 3, `oaap.core.identity` 2.17, reference 0.1.419). 0.3.80 (**another node in the same app** -- „Anderen Knoten koppeln“ on *Konten* (address or the QR link, and a code from that node's portal), each identity calls its own node, „Alle“ merges them, no push or fingerprint for a foreign identity; *Geräte* shows „in der App von …“ and „auch gekoppelt mit …“; `/m/api` answers CORS for a paired app, 2.29, RFC-0142 §4a stage 2b, `oaap.core.identity` 2.17, reference 0.1.418). 0.3.79 (**push in the phone app** -- „Push einschalten“ and the choice of types per identity on *Konten*, the service worker shows the subject line, a tap opens the identity it was for, 2.29, RFC-0142 §5, reference 0.1.417). 0.3.78 (**paired phones** -- the app keeps several identities (one per pairing, device token in `Authorization`, device key in IndexedDB), a switcher and „Alle“, a passkey per identity; the shell opens without a login cookie; the page **Geräte** pairs a phone by code and QR and separates it, 2.29, RFC-0142 stage 2, `oaap.core.identity` 2.17, reference 0.1.416). 0.3.77 (**the phone makes short links** -- a tenant_admin creates a link at the tenant's short-link service from `/m/`, shares it from the phone; **tile and instance list open where the app says** (manifest 0.25 `open`), 2.29, reference 0.1.415). 0.3.76 (**the phone: where am I** -- the node's alias in the app's name, header and icon colour for the node's operators, the tenant for a tenant_admin; instances grouped by tenant, folding; the store one tap away, 2.29; reference 0.1.414). 0.3.75 (**the phone** -- a progressive web app under `/m/` for the `server_admin` and a `tenant_admin`, signed in with the normal login: screens *Lage*, *Instanzen*, *Woche* and an instance's detail, read from `oaap.core.situation`; installable (manifest behind the login with `crossorigin="use-credentials"`), the last picture kept on the phone for offline opening, 2.29, RFC-0142 stage 1; reference 0.1.413). 0.3.74 (**short links over time** -- the tab „Kurzlinks“ shows per link the last 7 days against the 7 before and the last 30 days as a small chart (inline SVG, no script), with its best day, and below the instance's campaigns counted from its own links only; the tenant page adds the same columns and all campaigns, rolled up the tree, with 7 days, the week before, 90 days and the best day; from the node's daily pull, 2.28, RFC-0144 stage 2). 0.3.73 (**short links** -- the instance page gets the tab **„Kurzlinks“** (the instance's links at the tenant's service with target, channel and today's counts, a QR code as SVG, *Pausieren*/*Fortsetzen*, *Neues Ziel*, *Kurzlink anlegen*, *Neu lesen*; a Verantwortliche writes, every bound person reads again), and the tenant settings the page **„Kurzlinks“** (the service, a choice of offering production instances or none, the asking apps, all links with their instance), 2.28, RFC-0144 stage 1, `oaap.core.tenant` 1.32; reference 0.1.411). 0.3.72 (the tab „Seitenstatistik“ gets the card **„Seiten-Check“** -- switch, weekday, last run, four lights (Sicherheit, Auffindbarkeit, Tempo, Recht), red points alone and yellow ones folded, „neu“ and „behoben“ against the run before, the last 12 runs as a small chart, „Jetzt prüfen“ at most once an hour, 2.27, RFC-0141 stages 1-3, `oaap.core.notifications` 0.18; the page **„Platz“** says how many images without an instance still wait for the 7-day grace and from which day they are class C, 2.22; reference 0.1.404). 0.3.71 (the page statistics count **visits** -- a browser's views with pauses of at most 30 minutes, recognised by a hash under a daily salt kept in memory, only numbers per day stored -- and **check search engines by reverse DNS**, a fake one counted as „angebliche Suchmaschine“, 2.26; reference 0.1.399). 0.3.70 (the tab „Seitenstatistik“ gets the card **„Hinweise zur Webseite“** -- notifications `site.google` and `site.notfound` per instance, switched on by its administrators -- and two more series per day, search engines and 404, 2.25, `oaap.core.notifications` 0.17; reference 0.1.398). 0.3.69 (the tab „Seitenstatistik“ gets the card **„KI-Abrufer“** -- zulassen / Training sperren / alle KI-Abrufer sperren, with who set it, since when and why, and the names shut out; the table of automata gets the column **„abgewiesen“**, 2.24, `oaap.core.gateway` 0.2.27; reference 0.1.397). 0.3.68 (**page statistics** -- the instance page gets the tab „Seitenstatistik“: page views per day, pages, referring hosts, device classes, 404s and search engines / AI fetchers with their last visit, counted from the gateway's access log without cookie or script, 2.23, I-81 ideas 2+3; the **instance list sorts** by any column, the choice kept with the filter, 2.6; the card „In den Katalog übernehmen“ **links to the catalog** and, after a hand-over, to the package's page for releasing it, 2.23; reference 0.1.396). 0.3.67 (**page „Platz“** -- for the `server_admin` at the node's address: the disk, the last run, per class what can go, „Jetzt freigeben“ (A-C) and each foreign image with a button of its own, 2.22, `oaap.core.updates` 2.10, RFC-0128 stage 2; the coupling page shows the **browser link as a QR code**, 2.21, RFC-0136 F6; reference 0.1.387). 0.3.66 (**couplings** -- on a gate „Kopplung erzeugen“ is the default and „Schlüssel sofort zeigen“ the second button; the coupling page shows the ticket line, a download, the browser link for a person and the POST for a program, once; an open ticket stands at its gate as „wartet auf Einlösung“ with „Zurückziehen“; a page **Kopplungen** lists open, redeemed and ended tickets of the tenant, 2.21; RFC-0136 stage 1, reference 0.1.386). 0.3.65 (**„Tore“ grows** -- a field editor per gate, German sentences for every answer, per gate the counts of today and 14 days and the last delivery, ping and refusal, and a light that also says refusals and an unusually quiet gate, 2.21; RFC-0135 stage 2b, reference 0.1.385). 0.3.64 (**page „Tore“** -- the tenant's gates, accesses and processes with a light per gate; tenant_admin and server_admin set up a gate, issue an access (the key made in the portal and shown once with the SM59 parameters, only its hash to the host), revoke, remove; every change a request `gate-admin` the host judges again, 2.21; RFC-0135 stage 2, reference 0.1.384). 0.3.63 (RFC-0133 D4: on the start form a **tick whose app no store source of the node lists** is greyed with the sentence "<app> steht in keiner Paketquelle dieses Knotens"; without a readable catalogue nothing is greyed and the host decides; the upload accepts such an app when its step has a `when`, the host refuses a set tick before the first step, 2.11). 0.3.62 (the instance page makes an app **easy to connect**: the card **Anmeldung über den Realm** for an app with `identity.oidc_client` -- state, client, redirects, and the button that does what `oaap idp app` does; on the card MCP of a store connector (manifest 0.23 `mcp_store`) the section **Für den Chat** with "Für den Chat freigeben" -- the tenant's MCP gateway records the app as a store and opens the store door for its access profiles; both for the server_admin and the instance's tenant_admin, judged again by the host, 2.20). 0.3.61 (the instance page shows a **restart history** -- every recreation by the platform with cause and person, and starts from outside it (crash, node, external) found by the minute timer; the tab Konfiguration offers **download and upload of a JSON file** without secrets, an upload filling the form without saving, and a **parameter search** that jumps to the field, 2.19). 0.3.60 (the **instance list remembers its filter** for the way back, like the store: every way back from an instance page and every redirect after an action goes to `/instances?back=1`, 2.6). 0.3.59 (on *Aufbau* each open request has an answer field with "Erledigt" and "Ablehnen" -- a rejection only with a sentence -- a request `close` the host judges again, `oaap.core.tenant` 1.15). 0.3.58 (RFC-0109 stage 3: on **Einrichten** the card "Anfragen an den Betreiber" -- the tenant's requests with state and the operator's replies, "Stand holen", the form "Beim Betreiber anfragen" (a recipe of the node, also an unreleased one, and/or a text), and the same from a preview that stops; a waiting `server.compared` step shows the fingerprint and pins only with a ticked comparison, carrying the fingerprint the node offered; the verdict "erst danach prüfbar"; on **Aufbau** the request inbox and the open requests of all tenants, and the same pinning on a build's page; on an instance's page **"Einrichten…"** with the recipes that need its app, prefilling the instance; a finished build links to the tenant's *Einrichten*). 0.3.57 (RFC-0109 stage 2: the page **Einrichten** in a tenant's context -- its `tenant_admin`, or the operator at the tenant's place -- with the recipes released for the tenant, "Was fehlt noch?" (the preview, with the apps' lists to choose from), "Einrichten" only on a ready preview and with exactly its values, the tenant's runs with "Rückgängig"; on **Aufbau** the recipes with "Freigegeben für" and a release per tenant; every button a request `tenant-recipe` the host judges again). 0.3.56 (RFC-0108: the tenant health page takes CPU, memory and data size from the **history per instance**, shows 24-hour sparklines per row, opens an instance's charts („Verlauf“, the RFC-0051 window buttons) and the tenant's total above; the instance page shows the same charts on the tab „Diagnose“; the node health page gets the card **„Was kostet am meisten“** -- top 10 by mean CPU, mean memory and data growth over the chosen window, 2.5). 0.3.55 (the health page in a **tenant's context** -- at a tenant's address for everyone, and for a `tenant_admin` everywhere -- is that tenant's: its instances only, with state, data size, the last hour's traffic, CPU and memory where measured, restarts, the tenant's data size as a daily curve with its change over 7 and 30 days, and its last backup; node-wide values stay at the node's address, 2.5; a `server_admin` **switches tenants** in the header and returns to the node's address from there, 2.18; the instance list's **name opens the instance's own site** in a new window, „Bearbeiten“ the object page, and the address on the instance page opens a new window too, 2.4; the launchpad's **tiles are of equal height** -- three lines of description, „mehr“ unfolds it, 2.2). 0.3.54 (the button „Anmeldung einrichten“ on the card MCP is shown to everybody who administers the instance -- the `tenant_admin` of its tenant too, not only the `server_admin`; the request chooses nothing, 2.16, `oaap.core.tenant` 1.11, L4). 0.3.53 (the card **MCP** stands **first** on the overview tab, before what the app brings -- it was overlooked at the bottom, 2.16, L7). 0.3.52 (a tile leads a caller whom the instance's root route would refuse to the first route their roles reach -- the MCP gateway's `/me` for a person, RFC-0095 D10; display only, 2.2). 0.3.51 (the instance page offers a binding for a destination need with `any: true` -- one row, a choice of the tenant's unbound http destinations, bound under the destination's own name (`oaap.net.destinations` 0.12); the pages *Destinationen* and *Nachrichten* follow the **place** for a `server_admin` without `?tenant=` (the tenant of the address, not the node's); the card *Tunnel* warns when a target is a host NAME (the client routes IP addresses only, RFC-0060 2.3) and gives a real example; its link to *Destinationen* carries the tenant; **the page *Connector*** sets up keys, connectors and offers on either side for a `server_admin`, the key shown once, and the destination form suggests `via:` targets -- `oaap.net.connector` 0.4 §2.9). 0.3.50 (RFC-0060 stage 4, **the tunnel in the portal**: the store asks a `server_admin` to confirm an app that declares `tun` -- a card with one tick naming the app, carried with name and tenant; a `tenant_admin` is told the operator confirms; a config key with `file: true` gets a **file upload**; an instance that holds a tunnel shows the card **Tunnel** -- standing or not, its targets as `through:<instance>/<target>`; the destination form **suggests** the tunnel targets of the tenant). 0.3.49 (the store's install form takes a **name** for the first instance too (empty = the app id; the name is in the address), and a `server_admin` on a multi-tenant node **chooses the tenant** -- preset to the tenant of the address, else `default`; a `tenant_admin` is told their own; the host judges the choice again like a creation permit's -- and the instance list shows **installs under way** with their state and age, reloading every 15 s -- found while Jörg built `ais` on oaap-demo: three instances landed unannounced in the signed-in user's tenant, and a long install was invisible once the page was left). 0.3.48 (for `server_admin` and `support`, the header shows the node's **name in the fleet** left of the user menu, and the page title reads `<view> | <name> | OAAP` -- a tenant's people see neither, the name is internal, RFC-0082; page titles are separated by `|`). 0.3.47 (the health page's card **Geheimnisdateien**: findings of the daily self-check, refused requests of 24 h per instance -- `oaap.core.gateway` 0.2.22, RFC-0084). 0.3.46 (the tab **Berichte** on *Nachrichten* and the routing column **nur im Bericht** -- `oaap.core.notifications` 2.9, RFC-0083; *Gebremste Anfragen* says how many addresses in how many minutes; the jump marks drop a heading's trailing parenthesis and wrap onto a second row from 900 px instead of scrolling -- 2.7). 0.3.45 (the health page's node table names the node **in the fleet** -- alias, place, tags -- and the `server_admin` changes them there, a spool request `node-identity`, `oaap.core.host` 2.6, RFC-0082 stage 1). 0.3.44 (a page **Sicherung** per tenant, `/tenant/backup`: the tenant's class and last run; its `tenant_admin` sets hour and count of an own archive, the `server_admin` class, reason and ceiling -- linked from *Mandant* and from each row of *Mandanten* -- `oaap.data.backup` 2.7, RFC-0081 stage 2). 0.3.43 (the health page's card *Sicherung* shows the node's **backup class** and whether test instances are left out; the instance page says "nicht im Backup (Test-Instanz)" -- `oaap.data.backup` 2.6, RFC-0081). 0.3.42 (the page *Nachrichten* gets **tabs** -- Postausgang, Verteiler, Benachrichtigungen, Protokoll and, at the node, Mandanten -- and the stage-2 types `instance.down` and `login.locked` appear in its routing -- 2.15, `oaap.core.notifications` 0.2). 0.3.41 (the page *Nachrichten* gets the sections **Verteiler** and **Benachrichtigungen** -- recipient lists with To/Cc/Bcc and a probe, the routing table, the delivery log -- 2.15, RFC-0080, `oaap.core.notifications` 0.1). 0.3.40 (**bulk runs** in the store: "Alle aktualisieren", "Alle getesteten übernehmen", "Alle neu bauen" -- plan first, a protocol, stop at the first failure -- 2.6.1; the store list **remembers its filter** for the way back, the card "Nach Produktiv übernehmen" also for a Git test instance with its commit -- 2.6). 0.3.39 (the store asks before an update **widens a production instance**, one tick under the reported lines -- 2.6, I-43; the card "Abbild" names the open packages for a `server_admin` and answers "will a rebuild help" in plain words -- 2.14, RFC-0071 §16). 0.3.38 (the build pages show a profile's **version**, its **history** with a download per kept file, and the version and digest a build ran -- 2.11, RFC-0079; the button "Erzeugen" also produces a `vapid` key -- `oaap.apps.runtime` 2.8). 0.3.37 (the page *Destinationen* carries the `server_admin`'s switch
  that hands authoring to one tenant's `tenant_admin`, and that tenant_admin's form -- 2.17).
  0.3.36 (page *Destinationen*, 2.17). 0.3.35
- **Maturity:** draft (0.3.35 adds the card **MCP** to the instance page: source and readers, a gateway's sources and its sign-in, and the `server_admin`'s button that has a connector make the gateway's clients -- §2.16, RFC-0073 stage 3; 0.3.34 lets the start form of a build **choose apps** from the store's catalogue, one tick box per app, for a parameter of kind `apps` -- §2.11, RFC-0055 §15; 0.3.33 moves administration out of the header into a **side bar in groups** and gives long pages without tabs **jump marks** -- §2.7, design guidelines 0.2 §5 and 6.2.3; 0.3.32 adds the page **Nachrichten** -- "Postausgang": which mailbox a tenant's realm sends with, the tenant's own mailbox for its `tenant_admin`, the node's for `server_admin` -- §2.15, RFC-0072 stage 2, `oaap.net.destinations` 0.9; 0.3.31 lets the start form of a build install an app that administers its tenant's grants by one tick, which is the operator's confirmation -- §2.11, RFC-0055 §14 item 4; 0.3.30 lets a `server_admin` confirm an app that administers its tenant's grants in the store -- §2.6, `oaap.core.authorization` 0.5.2 §2.10; the card "Abbild" says whether a rebuild can be expected to help -- §2.14; 0.3.29 adds **care at a glance** to the store and the instance list -- an update in the catalogue and open advisories of the image reading, as a filter, a hint line and a badge, plus filters on the instance list -- §2.14; 0.3.28 adds the card **Neustart-Schutz** to the instance page — §2.13, RFC-0069 stage 5, `oaap.core.updates` 0.7 §2.7.2; 0.3.27 adds the node page **Datenträger** — §2.12, specified in `oaap.data.disks` 0.2 §2.6, RFC-0063 stage 2; 0.3.26 adds **profile upload, download and delete** and tick boxes for `bool` parameters on the build pages — §2.11, RFC-0055 §14; 0.3.25 adds **invitations and requests** — the prospect's public form and the operator's list, §2.10, RFC-0055 stage 4; 0.3.24 adds the **tenant build pages** — a wizard over the operator API, §2.9, RFC-0055 stage 3; 0.3.23 shows the **Cohorts menu entry to every
  administrator**, not only where a cohort exists, and puts a **step-by-step
  guide and a downloadable example template** on the create page — §2.8;
  0.3.22 adds **Add a seat** to the cohorts page, with
  the new participant's one-time handout — §2.8, RFC-0046 stage 3, sixth
  form; 0.3.21 adds **Remove a seat** to the cohorts page —
  §2.8, RFC-0046 stage 3, fifth form; 0.3.20 adds **Remove a cohort** to the cohorts page —
  §2.8, RFC-0046 stage 3, fourth form; 0.3.19 adds **Create** (template ZIP, then the
  one-time handout) and **Reset a seat** to the cohorts page — §2.8,
  RFC-0046 stage 3, third form; 0.3.18 gives the cohorts page **Stop, Start and Extend**
  buttons — §2.8, RFC-0046 stage 3, second form; 0.3.17 adds a **read-only cohorts page** — §2.8,
  RFC-0046 stage 3, the first form on top of `oaap.core.management` 0.1;
  0.3.16 adds **instance diagnostics** to the object
  page — RFC-0038: container state always visible with a restart-loop
  finding above the tabs, an explicitly opened and audited **diagnosis
  window** of 15/30/60 minutes carrying the app's log and the gateway's
  view of requests to this instance, and a **restart** that recreates the
  containers; §2.4, test 23. Written after an operator chasing a CORS
  error had nothing in the portal but "up or down";
  0.3.15 makes the instance **configuration** card
  say at the save button that saving restarts the app, gives each value
  its own block, lets Enter save instead of generating a value, and has
  the outcome distinguish "restarted" from "no change" — §2.4, test 22,
  after an operator could not tell a hint from the next field's label and
  did not know a save restarts; 0.3.14 adds the **event relay** row to the health
  page, §2.5 — whether the digital twin's outbox is being published
  (`oaap.data.twin` 0.3, RFC-0032 §1.5); 0.3.13 groups launchpad tiles under a section
  heading when their manifest declares `launchpad.group`
  (`oaap.apps.runtime` 2.16, RFC-0036 D2) and adds a `Profil` header
  link next to `Passwort`, to the new self-service display-name page
  (`oaap.core.identity` 2.4, RFC-0036 D3); 0.3.12 opens the store catalogue to a
  `tenant_admin` — RFC-0022 §4 gives them "install and remove app
  instances of their tenant", and a catalogue they cannot open makes
  that right unusable, while the SOURCE list stays the node operator's;
  and it requires the generated instance address to carry the tenant
  label, after a portal that left it out linked tiles to a host that
  answers nowhere;
  0.3.11 makes the published-names watchdog
  resolve dual-stack (IPv4 **and** IPv6): a name that resolves only over
  IPv6 — a Fritzbox rebind-protected CNAME seen from inside the LAN is
  the real case — no longer reads as a false "does not resolve" or
  "points elsewhere"; RFC-0009 follow-up;
  0.3.10 adds the direct-port reachability watchdog
  to the health page — the sibling of the published-names watchdog,
  RFC-0015 decision Q4: a self-test that confirms a granted port answers
  at the node's public address, TCP by connecting and UDP by STUN, and
  reports "not confirmed from here" rather than a false "broken";
  0.3.9 makes the launchpad follow the app class —
  a background service gets no tile, and a node where that hides
  something says so rather than showing an empty page; 0.3.8 adds the
  deploy worker to the health page,
  after a real node accepted portal actions and silently processed
  none of them; 0.3.7 specified the Store as a catalogue with an object
  page and added source management, per RFC-0012 §6/§7 — the last step
  of `portal-statt-cli.md`)
- **Based on:** RFC-0001, RFC-0002, RFC-0003, RFC-0005, RFC-0007,
  RFC-0008, RFC-0009, RFC-0010, RFC-0011, RFC-0012, RFC-0022, RFC-0036,
  RFC-0038

## 1. Purpose

The portal is the web UI where **everything** on the platform is
administered — there is no other administration surface for end users
(technicians and service partners additionally have the node CLI, see
`oaap.core.host` 2.3). It serves the first-run wizard during bootstrap
and afterwards provides the launchpad, user management, instance
visibility, and platform health, scoped by the standard roles
(RFC-0002) and, for the launchpad, visibility groups (RFC-0007).

The reference UI follows the OAAP design guidelines
(`oaap-design/docs/design-guidelines.md`): brand colors and hexagon
mark, German as the reference UI language, floorplans (list report /
object page / dialog page), no external resources at runtime
(offline-first).

## 2. Interface

### 2.1 First-run wizard

Reachable only while no user exists, protected by the one-time setup
token (`oaap.core.host` 2.2); creates the first admin via identity's
bootstrap operation and is permanently disabled afterwards.

The wizard MAY additionally ask **what the node is for** and record the
node's profiles (`oaap.core.host` 2.5, RFC-0011). This is the only
place where the portal writes a profile, and the write MUST be
authorised by the same setup token and refused once the first admin
exists — the privileged side, not the portal, checks both. A profile
the wizard cannot apply MUST NOT be silently dropped: the wizard says
so and does not create the admin, so the operator can simply send the
form again.

### 2.2 Launchpad

- Installed app instances appear as tiles with name, description,
  version, and channel badge; the tile links to the instance's
  platform-generated URL. (0.3.52) If the root route does not admit the
  caller's roles, the tile opens the first non-public route, in manifest
  order, that does -- an app with an `admin` root and a page for persons
  (the MCP gateway's `/me`, RFC-0095 D10) shows no tile that answers 403.
  Display only; the gateway checks every request. Apps open through the gateway, never
  embedded — decided formally as RFC-0036 D1: an embedded shell mode
  would need to weaken RFC-0016's per-app network isolation, and stays
  a non-goal until a concrete need outweighs that. `oaap.apps.runtime`
  2.16's `embeddable` manifest hint reserves the name for that future
  version; it is read by nothing today.
- **Tiles are grouped under a section heading (RFC-0036 D2, 0.3.13)**
  when their instance's manifest declares `launchpad.group`
  (`oaap.apps.runtime` 2.16) — a developer's suggestion, not an
  operator or tenant setting; two instances with the same label share
  one heading. An instance with no group appears in the pre-existing,
  unlabelled section, exactly as every tile did before this field
  existed. There is no reordering, renaming or tenant-side layout
  editing in this version — see the Nachtrag below for why that is
  deliberately deferred rather than half-built here.
- **Tile targets depend on where the caller is, not on which name they
  used.** LAN listener ports (RFC-0005 level 1) are reachable only from
  inside; from outside just the platform's HTTP(S) ports are forwarded.
  The portal therefore offers port URLs only when the request host is
  itself a LAN address (an IP literal or a single-label/`.local`-style
  name) and public URLs otherwise — an instance's own hostname
  (RFC-0009) when it has one, else its subdomain of the node. Deciding
  this by "does the host equal the node's external name" is wrong: a
  platform can be entered under any public name that resolves to it,
  and every such visitor would get LAN links that are dead from
  outside.
- Tiles are **role- and group-filtered** (RFC-0007): a user sees an
  instance only if (a) their roles intersect the instance's route
  roles, AND (b) — when the instance carries a visibility restriction
  (`oaap.apps.runtime` 2.7) — their groups intersect it, unless they
  hold `server_admin` (RFC-0008), which bypasses the group check only.
  There is **no role bypass** any more: the filter mirrors the
  gateway's `/verify` exactly (`oaap.core.identity` 2.3), which has
  never had one — a stray "admin sees every tile" UX-only exception
  predating RFC-0008 was removed as part of this version, since it
  could show a tile that then 403'd on click. The filter itself
  remains UX only — the gateway enforces both checks on every request
  regardless of what the portal shows.
- **Not every instance has a tile.** An app whose manifest declares
  itself a background `service` gets none by default, and an operator
  can force a tile on or off per instance
  (`oaap.apps.runtime` 2.10). Where this leads to instances the caller
  would otherwise see, a `server_admin` MUST be told that they exist
  and where to change it — an empty launchpad on a node full of
  running apps is otherwise indistinguishable from a broken one.
- The caller's groups are **not** a header (no `X-OAAP-Groups` exists,
  RFC-0007) — the portal looks them up from identity by the verified
  username, same trust boundary as roles.
- Data source is the platform's instance registry, maintained by the
  app runtime (`oaap.apps.runtime`); the portal reads it, it never
  writes it.
- Later stages (backlog, RFC-0005/portal outline): tile images,
  tenant-configurable grouping/reordering (RFC-0036 D2, deferred —
  the launchpad.group label above is developer-only, not operator- or
  tenant-editable), operator-configurable appearance, multiple designs
  per user/group.

### 2.3 User management

`server_admin`-only UI (RFC-0008 — this operates on the server itself)
over the operations of `oaap.core.identity` 2.4/2.6 (list, create,
update, set password; deactivate instead of delete; groups field
alongside roles; last-server_admin protection surfaces as an error
message). Layout follows the floorplans: a read-only list report
navigating to one object page per user; create is its own object
page; saves use Post/Redirect/Get. Granting `server_admin` to someone
is not separately gated — it is enforced structurally, since only an
existing `server_admin` can reach this UI at all (RFC-0008 decision:
only server_admin grants server_admin).

### 2.4 Instance visibility (RFC-0007)

`server_admin`-only UI over `oaap.apps.runtime` 2.7's `visibility`
field: a list report of installed instances (name, app, channel,
current visibility) navigating to an object page per instance (radio
"all" / "groups" + a free-text group field). Since the portal's
registry mount is read-only, saves are queued to the same host-side
worker that already applies one-click store installs (2.6) — the
portal never writes the registry or gateway config directly.

The same object page also carries the instance's **configuration**
(`oaap.apps.runtime` 2.8): one field per key the app's manifest
declares, `secret: true` entries masked — shown as "set" or "not set",
never prefilled with the stored value, and an empty submission keeps
what is stored. Saving goes through the same worker (it has to
recreate the container) and reports the outcome on the page. Also
`server_admin` only: these values steer the platform's own instance
and routinely contain credentials.

How the card presents this (0.3.15):

- Each key is **one visually grouped unit** in the order label, key and
  hints, field. A hint MUST NOT stand between one field and the next
  key's label, where it reads as that label's heading.
- That saving a **changed** value **restarts the app** (the container is
  recreated and the app is briefly unreachable) MUST be stated **at the
  save button**, and the button's own text SHOULD name the restart. A
  general sentence elsewhere on the card is not enough.
- The outcome message MUST distinguish *saved, the app was restarted*
  from *no change, the app kept running* — the worker already knows
  which one happened.
- Pressing **Enter** in a field saves. It MUST NOT trigger a secondary
  action of the card, such as generating a value (`oaap.apps.runtime`
  2.8).
- The values shown MUST be the ones the instance actually runs with. The
  portal has no access to the tenant tree (RFC-0026), so the host
  provides them as a **view** holding the values of non-secret keys and,
  for every key, only whether it is set — never a secret value. When the
  portal cannot obtain that view for an instance, the card MUST say so
  and MUST NOT offer saving: an unknown value rendered as an empty field
  is written back as empty.
- Saving MUST send **only the keys whose submitted value differs from the
  value shown**. A key the operator did not touch is never written, so a
  wrong or stale view can cost a wrong display, never a stored value.
  (Found 2026-09-15: from RFC-0026 until 0.1.100 the reference read a
  path that no longer existed, showed every non-secret value empty, and
  each save emptied every value the operator had not retyped.)

The object page also answers **what is happening to this instance right
now** (RFC-0038), in three steps of rising sensitivity. The order is the
design, not a layout: state is a fact about a container, a log is
whatever the app chose to print.

**State, always visible (D1).** Per service container of the instance
(RFC-0016): running or not, **since when**, the **restart count**, and
when it is not running the **last exit code** and whether the kernel
killed it for memory. Where the manifest declares a health check, its
current verdict. These facts need no activation and produce no audit
entry.

- The portal MUST NOT talk to the container runtime. The host writes
  these facts as a **view** beside the registry, the same arrangement as
  the configuration view above, and refreshes it on a timer as well as
  after every worker action — container state changes without anybody
  saving anything.
- A **missing view is not "not running"**. The page MUST say the state is
  unknown. (The configuration card learned this the expensive way in
  0.3.15.)
- A restart count above zero on a container that started within the last
  ten minutes MUST be reported as a finding in words — *"3 Neustarts,
  zuletzt vor 2 Minuten — die App startet vermutlich immer wieder neu"* —
  **above the tabs**, with a pointer to the diagnosis window. A container
  in a restart loop must not be hidden in a tab nobody opens.

**A diagnosis window (D2).** Opened explicitly, per instance, for **15,
30 or 60 minutes** (default 30), by `server_admin` or the `tenant_admin`
of that instance — the same right as every other card on this page. It
can be closed early. It **cannot be extended**; opening it again is a new
act. While it is open the page shows, both read-only and refreshed by a
button (no JavaScript):

1. the **last lines** of every service container's log, oldest first, one
   section per service, produced by the host on request as a snapshot;
2. the **gateway's view** of requests to this instance (D3).

- Above both, the page MUST state that logs can contain confidential data
  the app itself writes, and that the window should be opened only for
  troubleshooting.
- **Opened, closed early and expired** go into the tenant audit log
  (`oaap.core.tenant` 1.7) with who and for how long — **never** the
  contents.
- When the window closes, everything it collected MUST be **deleted**.
  Keeping it past the window would turn a time-boxed read into a store
  nobody agreed to.
- A window whose time is up MUST read as closed **immediately**, before
  any sweep has run. The time limit is the promise; a page that shows an
  expired window as open breaks it.
- Without an open window the section MUST explain what it would show and
  why it is closed by default, rather than being absent.

**The gateway's view (D3).** Per request: time, method, path **without
query string**, status, duration, **whether a credential was present
(yes/no, never its value)**, the caller's `Origin`, and which side
answered — the app, a refusal by `/verify`, a redirect to login, a
throttle, or a preflight handed straight to the app. Of headers, only the
CORS ones in and out. See `oaap.core.gateway` for what MUST NOT be
written at all.

- The page MAY add **one** line of interpretation where the pattern is
  unambiguous (a preflight that was redirected to login or refused by the
  app; a cross-origin call that arrived without a credential; a response
  the gateway passed but that carries no `Access-Control-Allow-Origin`;
  `*` together with credentials). One line, and only where there is no
  second reading: a page that starts guessing sends somebody in the next
  wrong direction, which is the whole reason this exists.
- The reader MUST be an **allow-list** of fields. The gateway's filter
  removes what must not be written; the portal additionally admits only
  the fields it knows, so a field a future gateway version starts logging
  reaches no page even though nobody thought to remove it.

**Restart (D4).** A button that **recreates** the instance's containers —
the operation a configuration save already performs, not `docker
restart`. Same right as the window. It MUST name its consequence at the
button (*the app is unreachable for a few seconds; data, address, version
and configuration stay*), MUST be **refused while a deployment of this
instance is queued or running** (RFC-0024) and say so rather than queue
behind it, and MUST produce an audit entry.

- The button does **not** belong in the page's last, dangerous section.
  That section carries only irreversible operations, each confirmed by
  typing the instance's current name (§2.4, design guidelines 6.2.2); a
  restart changes nothing that survives it. It belongs with the
  diagnosis, where the person looking for a fault already is.

The object page carries the remaining per-instance operations as
further cards, so an operator never has to reach for the CLI to put an
app into service:

- **Own public hostname** (`oaap.apps.runtime` / RFC-0009), with the
  automatic node address shown alongside so the difference is visible.
  That automatic address is the name the **gateway** serves the
  instance under, tenant label included: `<instance>.<node>` in the
  default tenant, `<instance>.<label>.<node>` in every other one
  (`oaap.core.tenant` 2.4). The portal MUST compute it that way
  everywhere it prints or links it — the object page, the launchpad
  tile, the deploy log. A portal that leaves the label out names a host
  that resolves into the node's catch-all and answers for nothing,
  which is worse than naming no address at all. An instance whose
  tenant this node does not have therefore gets **no** automatic
  address, the same fail-closed answer the gateway gives.
- **Public-route throttling** (RFC-0010) — shown **only** when the app
  actually declares a `public` route, because on every other instance
  the setting would have no effect and would only mislead. The card
  states plainly that it is a volume brake and not a credential
  control.
- **Deploy token** (`oaap.apps.runtime` 2.5) — shown only for test
  instances, since production instances never carry one. The page
  reports whether a token exists and when it was issued, never its
  value.

Two rules for the token, both security-relevant:

1. The **portal generates** the token and hands the host side only its
   digest. The readable value therefore never reaches the filesystem —
   not the queue, not the token store. This grants the portal no new
   power: a deploy token authorizes exactly the redeploy the portal can
   already trigger.
2. The token is rendered **in the response to the creating request**,
   deliberately not via Post/Redirect/Get. A redirect would have to
   carry the value in a URL, and the gateway logs full request URIs
   including their query string.

**Creating an instance** appears in the list report **only on a node
whose profile allows it** (`oaap.core.host` 2.5, `oaap.apps.runtime`
2.6): a dialog page choosing either an app from the configured store
sources or a Git URL that no list carries yet, plus an optional
instance name. The page states why it exists — the node's profile — so
the difference between two nodes is never a mystery. A hidden button is
not the protection: the privileged side refuses the same request on a
node without the profile.

Finally, **removing an instance** — the only destructive control in the
portal. It therefore differs from every other card:

- the operator must **type the instance name** to confirm, so no single
  click can destroy anything;
- keeping the storage is the **preselected** option, deleting it is a
  separate, explicit choice;
- the host side re-checks the typed name against the instance it is
  about to remove, so a misdirected or replayed request cannot take
  down a different app than the one on screen;
- afterwards the caller lands on the list, since the page they came
  from no longer exists.

### 2.5 Health

- **In a tenant's context the page is that tenant's** (0.3.55). At the
  address of a tenant (`<label>.<node>`) it is that tenant's page for
  everyone who may see health there: the `server_admin` and `support` of
  the node, and the tenant's own `tenant_admin` (a `tenant_admin` of
  another tenant: 403). A `tenant_admin` sees their own tenant's page at
  the node's address too. The page shows ONLY the tenant's instances --
  no other tenant's instance, not their names, not their count -- and:
  per instance state, data size of the production instance's directory,
  requests, mean duration, 5xx and bytes out of the last hour over the
  public addresses, CPU and memory **now** where the instance is among
  the node's busiest containers, restarts and out-of-memory; for the
  tenant its data size as a daily curve (the weekly report's ledger,
  last 90 measured days) with the change over 7 and 30 days, and its last
  backup. What the node does not measure is said, never shown as 0: a
  per-instance history of CPU or memory, requests via the LAN. Node-wide
  values (the machine's CPU, memory, disk, the care band's details) are
  NOT on this page -- RFC-0051 keeps node metrics apart from tenant data;
  a `server_admin` finds a link back to the node's health page.
- **History per instance** (0.3.56, RFC-0108): CPU, memory and data size
  come from the instance's last minute; each row carries 24-hour
  sparklines; „Verlauf“ opens that instance's charts with the window
  buttons (4 h, 24 h, 1 week, 1 month), and the tenant's total (CPU,
  memory, requests) stands above the table. An instance of another
  tenant named in the request opens nothing. The instance page shows the
  same charts on its tab „Diagnose“ for whoever administers it.
- **„Was kostet am meisten“** (0.3.56, RFC-0108 §5): on the node's own
  page, top 10 instances by mean CPU, mean memory and data growth over
  the window chosen above, each with its tenant.
- At the node's own address: visible for roles `server_admin` and `support` (the service provider
  who looks after this node) — moved from `admin` in v0.3.0 (RFC-0008:
  this is server-internal information, not app-facing), and from
  `partner` to `support` in RFC-0039, which took this node-wide read
  out of a role RFC-0002 had published as app-facing.
- **Name im Verbund** (0.3.45, `oaap.core.host` 2.6): the node's alias
  (or "der Rechnername — kein eigener Alias gesetzt"), place and tags as the
  first row; for `server_admin` a folded form below the table sets them
  (empty = hostname / nothing), through the spool, judged again on the host.
- **Node values**: platform version, the node's **profiles**
  (`oaap.core.host` 2.5 — a node that behaves differently from its
  neighbour must say so, including where to change it), uptime, CPU
  load, memory, free disk of the platform data filesystem (with a
  warning threshold matching the installer's minimum free space).
- **Core services**: liveness of identity and portal plus a
  **full-chain check** through the gateway (gateway → identity),
  so a broken proxy path is visible even when every container runs.
- **Deploy worker**: whether anything is actually processing the write
  queue. Every change the portal makes to the node — install, remove,
  visibility, configuration, deploy tokens, store sources — is queued
  for a host-side worker, so a worker that has stopped turns the whole
  portal into a surface that accepts instructions and carries out none
  of them. The page MUST report this, and it MUST do so from the
  **symptom** (requests waiting far longer than any of them takes),
  not from the health of one particular mechanism: the implementation
  runs in a container and cannot ask the host's service manager, and a
  symptom-based check catches a stopped worker, a host without a
  service manager, and a worker that dies on every request alike. An
  alarm MUST name a way back.
- **Event relay** (0.3.14, `oaap.data.twin` 0.3 §2.13, RFC-0032 §1.5):
  on a node carrying `store`, whether the digital twin's outbox is
  being published. Judged from the symptom again — events waiting, and
  how long ago the relay last reported, measured by the database's
  clock — never from the relay container's state. A node without
  `broker` whose events wait MUST say that nobody collects them, that
  nothing is lost, and how to add the profile. A relay silent for
  several of its heartbeats while events wait, or reporting an error,
  is an alarm that names a way back. Shown on the health page only; the
  fleet status document (`oaap.fleet.status`) is unchanged.
- **App instances**: per instance, the manifest's health endpoint is
  checked over the internal network (`oaap.apps.runtime` provides
  service port and health path in the registry). Instances registered
  before that data existed show "unknown" with a remediation hint.
- **Published names** (RFC-0009 decision 2): for every name this node
  hands out — its external hostname and every instance's own hostname —
  whether that name still resolves to this node's public address. A
  name pointing elsewhere is the DuckDNS failure mode: the node is off
  the internet and nothing says so. Rules, because this is the one
  place the platform talks to a third party:
  - It runs **only when the node actually publishes a name**. A
    LAN-only platform makes no outside request at all, and the
    installer's offline promise stands.
  - The page MUST name **which** outside service was asked and what it
    answered. A silent call to a third party would be telemetry by
    another name.
  - The result MAY be cached; the page states when it was last checked.
  - **Behind an edge node** (RFC-0006) the published names resolve to
    the *edge's* public address, which this node cannot determine. The
    implementation MUST then report only whether the names resolve at
    all, and say why it can say no more — a guess would be worse than
    an honest "unknown".
  - **Dual-stack resolution.** A name is resolved over IPv4 **and**
    IPv6. It counts as "does not resolve" only when neither an A nor a
    AAAA record answers. A name that resolves only over IPv6 — a
    rebind-protected CNAME seen from inside the LAN is the real case —
    MUST NOT read as unresolved, and MUST NOT be flagged "points
    elsewhere" against the IPv4 public address; with nothing comparable
    it reads as an honest "not comparable". (The public address is
    discovered as IPv4 today; a v6-only name cannot be compared against
    it, and saying so beats a false alarm.)
- **Direct ports** (RFC-0015 decision Q4): for every granted direct
  endpoint (`oaap app endpoint allow`), whether the published port is
  actually reachable at this node's public address. A forgotten router
  forward is otherwise indistinguishable from a broken app. This is the
  sibling of *Published names* and shares its mechanism — one asks
  whether the name still points here, this whether the port still
  reaches here — and its third-party rules apply unchanged (runs only
  when a port is granted, names the outside service used for the public
  address, MAY be cached, states when last checked, reports "unknown"
  behind an edge). Two limits are stated on the page rather than hidden:
  - **Stage 1 is a self-test from the node.** A router that does not
    hairpin (loop a connection to its own public address back inside)
    makes a working forward look unreachable from here, so a failed
    probe MUST be reported as a grey "not confirmed from here", never a
    red "broken". Only a **success** is asserted, because a success
    cannot be faked. The stage-2 reflector (an outside vantage) removes
    this caveat and is a later stage.
  - **UDP** cannot be confirmed by a bare datagram. The check sends a
    STUN binding request (RFC 5389), which every WebRTC media server
    answers by standard — a real proof for the very endpoints UDP
    carries; its absence is the same grey "not confirmed".
- **Braked requests** (RFC-0010 decision 2): per instance with a
  `public` route, how often the volume brake rejected a request in the
  last 24 hours. Without this a `429` leaves nothing but a line in an
  access log nobody reads. The count MUST be complete across all worker
  processes of the throttling service — a number that silently omits
  what another worker holds is worse than none. The page repeats that
  this is a volume brake, not access control.
- Whole-landscape health (controller + workers, RFC-0003) is a later
  stage of this section; node-local values come first.

### 2.6 Store (RFC-0012 §6/§7)

Two rights, deliberately separated:

- the **catalogue and its object page, and installing from them**,
  are open to `server_admin` **and** `tenant_admin`. RFC-0022 §4
  gives a tenant administrator "install and remove app instances of
  their tenant"; a catalogue they may not open makes that right
  unusable. The install lands in **their** tenant, because the host
  derives the acting tenant from the caller's own record
  (`oaap.core.tenant` 2.3 rule 3) and never from the request.
- the **source list** stays with the node operator: `server_admin`
  only. Where packages may come from is a node decision, and a
  tenant that could add a source could install anything.

Everything a `tenant_admin` reads here is read through the boundary:
an app installed in another tenant MUST NOT read as "installed", and
a running install of another tenant's instance MUST NOT be reported.
A name already taken elsewhere on the node is still refused as
**taken** (`oaap.core.tenant` 2.4), not as "unknown" -- the collision
is the fact, the owner is not.

Three floorplans: the catalogue, an object page per app, and the
sources.

**Catalogue (list report).** All enabled sources are shown as **one**
catalogue, with the source and its trust class on **every** entry — not
one block per source. The reason is the resolution rule: when two lists
carry the same app id, only one of them can be installed
(`oaap.apps.runtime` 2.6), so showing both would offer a choice the host
would then overrule. The runners-up are named on the object page
instead.

- **Filters:** categories, application class, audience, maturity,
  status, trust class, source, licence, installed or not, fit with
  the node's profiles, and **care** (§2.14: an update for one of the
  caller's instances, open advisories on one of them, or either). **Search** additionally covers tags, name,
  summary and description.
- **Three defaults, each reversible with one click.** Apps whose
  `profiles` do not match this node are **filtered, not hidden**; so are
  `archived` entries. `audience: expert` is **not** filtered — it is
  shown, marked, and costs a confirmation at install. Hiding it would
  turn a hint into a gate through the back door.
- **An unknown vocabulary value MUST NOT be dropped or refused.** It is
  shown verbatim and sorted under "Sonstiges", or every extension of the
  vocabulary would strand exactly the nodes that have not updated yet.
- **Icons and screenshots are loaded only from the list's own
  location.** An entry naming an absolute URL has that image dropped,
  not rendered: otherwise every node opening this page would contact
  hosts nobody chose and announce its existence and address for the sake
  of a thumbnail (RFC-0012 §1.1).

**Object page per app.** Icon, summary, long description, screenshots,
version with release date, links, licence, roles, categories, tags — and
the facts an operator needs before installing: which source it comes
from and in which class, which other lists also carry it, and whether
the package is pinned. The install button lives here; a `new` badge is
**computed** from the release date and never stored.

**An app that administers grants** (`authorization.administer: true`,
`oaap.core.authorization` §2.10). Its first install is refused by the host until
the operator confirms. The store turns that refusal into a question on the object
page: what the key can do (for ONE tenant, in the name of the tenant administrator
using it: roles, collections, assignments, mappings) and what it can never do
(platform roles, users, declarations, another tenant). A `server_admin` gets a
required tick box and the same install once more, the confirmation naming the
app; a `tenant_admin` gets the sentence that the node's operator confirms this.
The portal sends the confirmation only for a `server_admin`, and the host counts
it only for one by their own record.

**An update that widens a production instance** (`oaap.apps.runtime` 2.14,
I-43, 0.3.39). The host refuses it until confirmed and answers with the
widenings and their fingerprint. The store turns that into a question on the
object page: the instance, every widening as a line, a required tick box
whose value is the fingerprint, and the other way (update a test instance,
look, promote). Whoever may update the instance may confirm — as with
promotion. The host counts the tick only if the fingerprint matches what the
package it installs widens.

#### 2.6.1 Bulk runs (0.3.40)

Three links on the store page, for whoever may use the store: **Alle
aktualisieren** (every visible instance the store has a newer version for),
**Alle getesteten übernehmen** (every production instance whose test
instance runs a higher version and can be promoted, 2.14.1 of
`oaap.apps.runtime`), **Alle neu bauen** (every instance whose card "Abbild"
says a rebuild helps). Each opens a **plan made by the node** — the steps,
test instances first, and in words what is left out and why. Nothing runs
until the person presses the start button. A production instance with a
test instance is never part of the update run: it follows by the promotion
run, a separate button, so a person looks at the test instance in between
(RFC-0050).

The run is a detached process on the node. Every step is an ordinary request
through the same worker in the starting person's name — the same rules as a
click (tenant boundary, test first, the tenant's log). The run stops at the
first step that is refused or fails and says which and why; a widening of a
production instance or an app that administers rights is never confirmed by
a run — it stops and points to the store, one by one. One run at a time per
node; a run can be told to stop after the current step. The protocol page
refreshes itself while the run goes; the list "Läufe" keeps the last thirty.
A `tenant_admin` plans only their tenant and sees only their own runs. The
same at the machine: `oaap app bulk plan|start <update|promote|rebuild>`,
`oaap app bulk stop <id>`, `oaap app bulk list`. There `plan` and `start`
also take `--app <id>` (repeatable) and `--tenant <label>` (0.3.101,
reference 0.1.546): the run then covers only these instances. Narrowing
never widens what the acting role sees, keeps the way over the test
instance, and an unknown app or tenant is refused rather than read as
"nothing to do".

**The way back keeps the filter** (0.3.40). The store list remembers its
filter in a cookie of the browser (path `/store`, a week); every way back
from an app page goes to `/store?back=1`, which restores it. "alle zeigen"
(a plain `/store`) clears it.

The **instance list** does the same (0.3.60; Jörg, 23.11.: a tenant chosen
as filter was gone after editing an instance). Cookie path `/instances`,
fields search, state, channel, tenant and care only; every way back from
an instance page and every redirect to the list after an action -- with
`msg` or `err`, which come along -- goes to `/instances?back=1`. The menu
entry and "Zurücksetzen" (a plain `/instances`) clear it.

**Sources (list report).** `server_admin` only -- see above. They add,
rename, enable,
disables, removes a source and sets its trust class. Two rules:
`platform` is not settable by an operator, and raising a source to
`verified` MUST say what it costs — apps from it then install without a
confirmation and outrank unverified sources. Every change goes through
the privileged host side, which re-checks all of it: the portal's
registry mount is read-only, and the spool is data, not trust.

Managing sources MAY live in the portal — unlike setting a node profile,
which stayed on the machine (RFC-0011) — because adding a source is
visible, reversible, and by itself installs nothing. It grants the
portal no reach the `server_admin` did not grant.

### 2.7 Reserved navigation

`Einstellungen` (settings), `Store` (app store), `Studio` are reserved
navigation points (design guidelines section 5); implementations MUST
NOT use these routes for other purposes.

**Layout (0.3.33).** The header carries the mark (or the tenant's title
and address) and the **user menu** only -- name, roles, profile,
password, sign out. Since 0.3.48 a `server_admin` or `support` also sees
the node's name in the fleet (RFC-0082: the alias, else the host name)
right-aligned, left of the user menu, and in the page title
(`<view> | <name> | OAAP`); nobody else sees it. Administration is a **side bar on the left**, in the
groups of design guidelines §5; a group with no visible entry is left
out, and a caller who would see one entry only (`Apps`) gets **no** side
bar. Which entry a caller sees is unchanged: the same roles as before
decide, and the filter stays UX only (§4). A page without tabs with four
or more card headings gets a sticky row of **jump marks**, built from
the rendered page (a section the caller does not see has no mark); a
warning card gets none, and a page with tabs keeps its tabs as its one
sticky bar (guidelines 6.2.3). A mark is the heading without a trailing
parenthesis ("Gebremste Anfragen", not "... (24 Stunden)"; the target id
keeps the full heading). From 900 px width the row wraps onto a second line
instead of scrolling; a phone keeps one swipeable row (0.3.46). Header, user menu and side bar work
without JavaScript.

### 2.8 Cohorts (RFC-0046)

`GET /kohorten` lists the cohorts of one tenant, `GET /kohorten/<name>`
shows one: state, the three dates (`ends`, users deactivated, users
deleted — each as the exact date and the days to it), and every seat with
its user, its instances, their state and address, and a note where a seat
waits or was refused.

- **Reading comes from a file.** The page reads the file the management
  API's GET calls read (`cohort-view.json`, written by the host).
- **Eight actions, no more.** The cohort's page offers **Stop** (or
  **Start** when it is stopped), **Extend until <date>**, **Add a seat**,
  **Remove the cohort**, and per seat **Reset** and **Remove the seat**; the list offers **Create a cohort**. Each is a form posting
  to the portal (`/kohorten/<name>/<stop|start|extend>`,
  `/kohorten/<name>/seats/<id>/reset`, `/kohorten-anlegen`). A form does
  what the API does: it hands the same request to the host-side worker
  through the same spool (`management_api.enqueue`, `start_create`) and the
  host re-checks every rule; the page decides only who may ask. Nothing
  the API offers for cohorts is left out of the page except a named secret
  and a source of one's own, which stay the operator's.
- **The create page teaches.** It carries the steps (get the example,
  unpack, edit, pack, upload, fetch the handout), a table of what a
  template may say, and a link to the **example template**
  (`GET /kohorten-beispiel.zip`): three seats, one Code-Server app per
  seat, a seed file, a material folder, every line of `cohort.yaml`
  explained. The example is **built by the portal** with `ends` four
  weeks from today, so it is never out of step with what the node
  accepts or in the past; it is tested against the portal's archive check
  and the host's own template check. It holds no secret.
- **Create** takes a template as a **ZIP** (`cohort.yaml` at its root),
  checked and unpacked by exactly the code the API uses (no `..`, links,
  encrypted entries, more than 5000 entries, 512 MiB unpacked, 256 MiB
  upload). Without a Git address and without a named secret: a trainer
  names apps of trusted sources only. A refused archive is told on the
  form and nothing is spooled.
- **Reset** asks for a ticked confirmation and offers "keep files" ticked
  by default; without it everything the participant put in the instances
  is deleted, and the page says so in the same place.
- **Remove** asks for the cohort's **name typed out** (the API's own
  `confirm`; a wrong name spools nothing) and offers two ticks, both
  **off** by default: *delete the instances' storage* (without it the
  storage stays, and deleting it later is the node operator's) and
  *delete the users* (without it they stay and their dates still apply).
  The page says what each tick does before the click. The answer comes
  back on the list, in the host's words, with no link to the cohort that
  is gone; a refusal (e.g. a user the identity service will not delete)
  is shown as an error.
- **Remove a seat** is the same removal for one seat, in that seat's row
  (folded away until opened): the same two ticks, both off, and the word
  to type is `<cohort>-<seat>` — the CLI's own — so that the habit of
  typing the cohort's name does not remove a seat. The host is given the
  cohort's name as the API's check wants it. The answer is a sentence
  (`seat 02 of cohort 'x' removed`); **a user the identity service would
  not delete is added to that sentence**, never hidden behind a closing
  line that says "done" (this holds for removing a cohort as well).
- **Add a seat** takes an optional participant name (at most 80
  characters; without one the next number is used) and creates one user
  and the template's instances for that seat. The answer names the seat
  (`seat berta added to cohort 'x'`). The seat's **handout** — one row —
  is offered on the cohort's page exactly as a create's is, to the person
  who started the job, once.
- **The handout** of a finished create is offered to **the person who
  started it** (or a `server_admin`) on that job's page, once, with an
  optional password of at least eight characters (AES-256 ZIP; without it
  the ZIP is plain and the response carries `X-OAAP-Handout: unencrypted`).
  It is the API's handout, claimed by the same atomic rename, shredded
  after the read and noted in the audit log; a second call finds nothing.
  A password that is too short is refused **before** the handout is taken.
- **The answer is shown.** The page redirects to
  `/kohorten/<name>?job=<id>` and shows the job: waiting, running (the
  page reloads itself every three seconds), then the host's own message —
  a refusal (e.g. an earlier end date) is shown as an error, in the host's
  words. A job of another tenant never shows its result.
- **Doors.** Same as the API: `tenant_admin` sees and acts in their own
  tenant, `server_admin` in the tenant the host names (or their own); an
  address naming another tenant is `403` for a `tenant_admin`, a cohort
  of another tenant is not found, anyone else `403`. A `POST` whose
  `Origin` names another host, or that a browser marks `Sec-Fetch-Site:
  cross-site`, is `403`; a date that is not `YYYY-MM-DD`
  never reaches the spool.
- **A missing view is an empty list, not an error.** The menu entry
  `Kohorten` shows for everyone who may use the page — **not only where a
  cohort exists** (0.3.23): the first one is made from this very page, and
  an entry that appeared after it would hide the way to it. A caller
  without the role, or a `tenant_admin` without a tenant, does not see it.
- A mixed instance state (`running,exited`) is never shown as healthy.

### 2.9 Tenant builds — the wizard (RFC-0055 stage 3)

Pages for the operator over the same core the API and `oaap tenant build`
use. The pages **read** the view file the host writes (`build-view.json`)
and **write nothing themselves**: every action is the request the API
queues (`management.enqueue`, action `tenant-build`), re-checked by the host.

- **Who, and where.** `server_admin` only, and only at the **node's own
  address**. Anyone else gets `403`; at a tenant's place the pages answer
  `404`. The menu entry `Aufbau` shows under exactly those conditions and
  nowhere else.
- **List `/aufbau`** (list report): the builds (state badge, tenant label,
  profile, who and when) and the profiles, each with `Aufbau starten`. A
  profile the host refused shows its reason instead of the button.
- **Start `/aufbau/neu?profil=<id>`**: a form made from the **profile's
  parameters**, by kind — `label` (with the sentence that the label is
  PUBLIC and appears in certificate logs), `text`, `color` (a colour field
  and an explicit "no colour"), `word`/`connector`. Beneath it the **steps
  in plain words**, each manual step marked as one a person does. A value
  the page cannot judge is judged by the host again; a refusal comes back
  in the host's words.
- **Object page `/aufbau/<id>`** (object page): a head (state, label,
  profile, progress `n of m`), the steps with state and sentence, and
  **decisions that wait above everything else**: a waiting `manual` step
  shows its text with `Weiter prüfen` and, only where its `done_when` is
  `confirmed`, `Bestätigt`; a failed build shows the failing step with
  `Fortsetzen`. The consequential action sits **last**: `Zurückbauen`
  asks for the **tenant label to be typed** and offers `Daten der Instanzen
  mitlöschen` as a separate, unticked choice that says what it deletes.
- **Jobs.** A request redirects to the list with `?job=<id>`; the page shows
  the job (waiting, running, done, the host's message) and reloads itself
  every three seconds until it is done. A job of another actor never shows
  its result. A build that is `running` reloads the object page the same way.
- **Doors.** A `POST` whose `Origin` names another host or that a browser
  marks cross-site is `403`; a build id that is no build id, or one the view
  does not know, is `404`; `Zurückbauen` without the typed label never
  reaches the spool; `purge_instances` is sent only when its box is ticked.
- A missing view is an empty list. No JavaScript is needed (the colour
  field and the auto-reload are conveniences).

### 2.10 Invitations and requests — the prospect's form (RFC-0055 stage 4)

A prospect builds nothing. They receive an **invitation link** and fill in a
form; what comes out is a **request** that a signed-in `server_admin` approves
or rejects. Only the approval starts a build, with the **approver's own
role** (the operator API takes no key, RFC-0055 §11.1). The portal **writes
nothing itself**: invitation, approval, rejection and revocation are requests
in the spool (action `tenant-request`); the prospect's submission is one
(`tenant-request-submit`). The host judges every one again.

**The public page `/anfrage?t=<link>`** — the one route of the portal that
answers without a session besides the setup, the deploy hook and the fleet
status. The gateway sends it through without identity headers, like those.

- **The link is the only proof.** It is a random token of at least 32
  characters; the host stores **only its SHA-256**, never the link, and no
  file on the node (store, spool, view) contains it. The link is shown **once**,
  in the response that creates it, which is not cached. It is a **query**
  value, not a path: the gateway's access log strips the query of every
  request, so the link is not left in it.
- **One profile, one use, one expiry.** An invitation names the profile; the
  form is made from **that** profile's parameters and nothing in the request
  can pick another one. It is valid for 1–60 days (default 14), can be used
  **once**, and can be revoked. A link that is unknown, malformed, used,
  revoked or expired gets **the same answer** (`404`, one sentence that says
  nothing about which); so does any link at a **tenant's place**: the page
  exists at the node's own address only.
- **The form** asks for every parameter of the profile (the label with the
  sentence that it is public), plus **one e-mail address** to answer to — the
  only personal datum, stored with the request and removed as below. The page
  has no menu and shows no identity; it is `no-store`, `noindex`, and sends no
  referrer.
- **Doors against abuse.** A required field missing, a label in the wrong
  form, an address that is none, a body over 8 KB (`413`) or another origin
  (`403`) never reach the spool. A link that was just sent is not sent again
  within 15 minutes (the host spends it with the first request anyway);
  more than **ten submissions per minute and portal process** are answered
  `429` (the portal runs several processes; the host's single use, not this
  brake, is what keeps a link single-use). The answer to a sent form says that a person will check it and reply;
  it cannot say more, because the host decides later (a label that became
  taken meanwhile is audited and answered by the operator, not by the page).
- **Retention.** A rejected request loses its address at once. An approved one
  keeps it (the person who sets up the first administrator needs it) and, like
  every decided request, disappears after 30 days; an invitation that is not
  open disappears 7 days after it closed.

**The operator's pages** (`server_admin` at the node's own address, `403` for
anyone else, `404` at a tenant's place — the rule of 2.9; no menu entry of
their own: they hang off `Aufbau`):

- **`/aufbau/anfragen`** (list report): requests with their entries and
  address, `Freigeben und aufbauen`, `Ablehnen` (with an optional reason);
  the form **Neue Einladung** (profile, a note for oneself, days); the
  invitations with their state and `Widerrufen`. Buttons exist only for what
  is open; the host refuses the rest again. The list page of builds links
  here with the number of open requests.
- **Approve** starts the build with the approver's role; if the host refuses
  (the label is taken meanwhile, the profile is gone) the request **stays
  pending** and the banner says why. The address is **not** a parameter of the
  build and is never written into its state.

A missing view is an empty list. No JavaScript is needed.

### 2.11 Profiles in and out (RFC-0055 §14)

The build pages (2.9) take profiles in and give them out. As everywhere in
2.9, the pages **write nothing themselves**: an upload or a delete is a request
in the spool (action `tenant-profile`, ops `put` and `delete`), `server_admin`
only, which the host judges again from the actor's own record.

- **Download.** `/aufbau/vorlage.json` hands out a commented template profile;
  `/aufbau/profile/<id>.json` hands out a profile as the node holds it (the
  view file carries the whole document). Both are attachments, `no-store`. An id
  that is no id, an unknown profile and one the host refused answer `404`.
- **Upload.** A multipart form with one file. The page checks only what it can
  without the node — a file was sent, at most 64 KB, UTF-8, valid JSON — and
  puts the **text** in the request. **The host judges the whole profile before one
  byte is written:** the format and every rule of `oaap.tenant-profile/1`, and,
  because the file came through a web page, three more: an `app.install` step
  names an app of the catalogue (`app`) and **never** a `source`, `path` or
  `ref`; each named app is listed in a configured store source -- **except
  under a tick** (a step with `when`, RFC-0133 §4): such an app may be one this
  node does not list, the start form greys its tick and the host refuses the
  tick when set, before the first step; and if no source can be read the
  upload is refused rather than stored unchecked. A
  file with the id of an existing profile replaces it; builds already started
  keep the file they began with (they pinned its digest).
- **Delete.** Only a profile the view lists, and not while an unfinished build
  uses it. Every put and delete is audited (`tenant.profile.put|delete`).
- **Tick boxes.** A parameter of kind `bool` is a checked-by-default box on the
  start form and on the prospect's form (2.10); an unticked box is sent as an
  explicit `false`. The step list names the tick a step depends on (`when`).
- **A tick that confirms** (`confirm_administer`, RFC-0055 §14 item 4). On the
  start form the box says, beside it, that ticking it is the operator's
  confirmation, and what the app's key can and can never do (the same words as
  the store's question, 2.6); the step list marks the step "verwaltet Rechte".
  The prospect's form (2.10) does **not** show such a box and always sends
  `false`; the host sets it to `false` again.
- **A choice of apps** (kind `apps`, RFC-0055 §15, 0.3.34). The start form shows
  one tick box per app, all under the parameter's name, with the app's name,
  id and short text from the store's catalogue: with `choices` exactly those
  (an id no catalogue lists is marked "nicht im Katalog"), without `choices`
  the catalogue of this node minus archived apps and apps for a node profile
  this node lacks. The profile's default is ticked; after a refused POST the
  ticks stay. No tick is sent as an explicit empty choice. A catalogue that
  cannot be read leaves the list empty with a hint, never a broken page. The
  step list names a step over the choice "Je gewählte App eine Instanz
  installieren (Test|Produktiv)". The prospect's form (2.10) shows a choice
  only when the profile gives `choices`, and only those ids, without fetching
  the catalogue; otherwise the field is not on the form and not sent. The host
  judges the choice again (every id in a store source) before the first step.
- Doors as in 2.9: `403` for anyone but the operator, `404` at a tenant's
  place, `403` for a foreign origin, nothing in the spool for a request the
  page can already refuse.

### 2.12 Datenträger (RFC-0063 stage 2)

`/datentraeger` is the node page for disks, sources and grants. It is
specified in `oaap.data.disks` 0.2 §2.6.

- **Doors** as in 2.9: `server_admin` at the node's own address, the
  menu entry under the same conditions.
- **Writes:** none of its own. One request per button, action `disk`,
  judged again by the host.
- **Reads:** only the host's `disk-view.json`, never `disks.json`, and it
  shows no file name.
- **Jobs** are shown as in 2.9.
- **The instance page** gets a read-only card "Datenträger" in its
  "Verwaltung" tab when the instance has grants.

### 2.13 Neustart-Schutz on the instance page (RFC-0069 stage 5)

The instance page's "Diagnose" tab carries a card **"Neustart-Schutz"**,
specified in `oaap.core.updates` 0.7 §2.7.2.

- **Doors:** a `tenant_admin` of the instance's tenant and
  `server_admin`, the same guard as the page itself (2.4: another
  tenant's instance is one that does not exist).
- **Writes:** none of its own. One request per button, action `care`,
  ops `protect` (reason, optional end) and `release`; judged again by
  the host from the actor's record. The page waits for the node's
  answer and shows it on the same page; it queues nothing without a
  reason, and an end that is not a day is refused before the spool.
- **Reads:** only the node's care file (`host-care.json`): the plan in
  words, this instance's protection (end and reason), whether a
  `critical` plan overrides it. Never who set it.
- **Offers what the worker accepts:** unprotected — protect; protected —
  extend (reason again) and release. The band of 2.7.5 on the tenant's
  place points here instead of only at the command line.

### 2.14 Care at a glance: store and instance list (RFC-0050, RFC-0071)

Two questions an operator asks of a whole list, not of one page: **is a
newer version in the catalogue**, and **does the node's image reading
(RFC-0071 §3) report open advisories**. The store and the instance list
answer both with ONE rule, so they never disagree.

- **Update.** The catalogue version of the instance's app, if it is
  newer than the installed one. Dotted numbers compare as numbers; an
  OLDER catalogue entry (a test instance ahead of the list) is no
  update. Anything else (a pre-release, a word) falls back to "differs",
  the rule of the object page. The catalogue entry is the one the host
  would install (2.6 resolution).
- **Advisories.** The sum of `open` over the instance's services in the
  care file's `images` block. A moved base without advisories is said
  quietly ("Basis weitergezogen") and is not a reason for attention.
- **Through the boundary.** Both lists count only the caller's visible
  instances; a `tenant_admin` learns nothing of another tenant's
  updates or advisories.
- **Store.** A hint line with links to the filtered list, a filter
  **Pflege** (update / advisories / either) and two badges per card
  ("Update für n Instanzen", "n Sicherheitsmeldungen"). A care filter
  overrides the two defaults of 2.6: an app with an open advisory MUST
  NOT disappear because it is archived or wants another profile.
- **Instance list.** A column **Pflege** -- the update badge links the
  store's object page, the advisory badge the instance's card "Abbild"
  -- a hint line, and filters: search (instance and app name), status,
  channel, tenant (multi-tenant `server_admin`) and **Pflege**. A filter
  that keeps nothing says so and offers the reset.
- **Will a rebuild help?** "May the node rebuild" is not "will it help". The
  card "Abbild" says, for open advisories, whether the base moved upstream (a
  rebuild fetches it), equals upstream (only a build that upgrades packages helps,
  otherwise a new app version), or the node does not know (a pinned or unreadable
  base). One function for the card and `oaap node care images`.
- **Reads, writes.** Reads the catalogue (cached for a minute for the
  instance list; any store read refreshes it) and the care file. Writes
  nothing; healing stays where it is -- the store update (RFC-0050) and
  the rebuild on the instance page (RFC-0071).
- **Which packages, and "Nein."** (0.3.39, RFC-0071 §16). For a `server_admin` the
  card lists the open packages: package, DSA, date, the version in the image and the
  version the distribution fixed it in (a `tenant_admin` sees count and date only).
  When the build upgrades OS packages (`oaap.apps.runtime` 2.31.1) the answer is
  "likely" with that reason; when it does not and the base equals upstream, the
  answer begins with "Nein." and says why and what heals (a republished base image,
  or an app version that upgrades).

### 2.15 Nachrichten (0.3.32, RFC-0072 stage 2)

A menu entry **Nachrichten** for `server_admin` and `tenant_admin`. One page per
tenant: a `tenant_admin` sees their own, a label naming another tenant is
answered `404`; a `server_admin` without a label is at the node and may name any
tenant (`?tenant=<label>`). Since 0.3.42 the page has **tabs** (`?tab=`, as the
instance page): **Postausgang**, **Verteiler**, **Benachrichtigungen**,
**Protokoll**, and at the node **Mandanten**; an unknown tab word shows the
first, and every form returns to its own tab. A warning that the mandatory list
reaches nobody stands **above** the tabs, so no tab hides it. Incoming mail and
messengers come as further tabs, each specified first, and nothing is shown for
them before.

**Postausgang.**
- *Which mailbox the tenant's realm sends with:* its own (address, sender, login,
  "password set"), or the node's -- of which a `tenant_admin` sees **only the
  sender**, never server or login -- or none ("sends no mail"). A tenant without
  a realm of its own reads that the mailbox takes effect once it has one.
- *A form* for the tenant's own mailbox (the node's at the node): address
  (`smtps://` or `smtp://`), sender, sender's name, reply-to, login, password.
  The password field is empty; a stored password shows as "set -- leave empty =
  unchanged", and is never shown again. **Save** is one request (action `mail`,
  op `set`); the host logs in at the server first and stores nothing if that
  fails, then writes the mailbox into the realm(s) that send with it, and the
  page shows the host's sentence. **Test mail** (op `test`) sends one mail to a
  typed address through this mailbox. **Remove** (op `remove`, with a required
  tick) puts the realm back on the node's mailbox, or empties its mail block;
  removing the node's leaves the realms as they are.
- *At the node,* tab **Mandanten**: one row per tenant -- realm yes/no, which
  mailbox it sends with, and its lists as names and entry counts.
- **The host decides** (`oaap.net.destinations` 2.11): role and tenant from the
  actor's own record, only a `server_admin` names a tenant, only a
  `server_admin` touches the node's mailbox, and a tenant's mailbox passes the
  checks of 2.11 (ports, public addresses) at save, test and every realm write.
  The request file is written `0600`; the worker moves the password into the
  secret store and the request goes with its claim. No sentence and no log line
  carries the password.

**Verteiler** (0.3.41, RFC-0080, `oaap.core.notifications` 2.1).
- The scope's lists, the mandatory one first and marked, each with its entries
  ("An vorstand@…; Cc Mandanten-Admins; Bcc …"), its subject prefix, a button
  **Probe senden** (op `test`: one mail to exactly this list, marked as a probe)
  and, except for the mandatory list, **Entfernen** with a required tick.
- A form: name (an existing name replaces that list), To, Cc, Bcc (addresses
  separated by comma or line break; the word *Mandanten-Admins* -- at the node
  *Server-Admins* -- stands for the role), subject prefix. One request, action
  `notify`, op `list-set`.
- At the node the tenants' lists appear in the tab **Mandanten**, as **names and
  entry counts only**, with a link to the tenant's page.

**Benachrichtigungen** (0.3.41, `oaap.core.notifications` 2.3, 2.4).
- A table: one row per category, one column per list (a tick each), a subject
  field. Below, folded open when one is set, a row per type with its category
  and the catalogue's subject as placeholder. At the node, tenant-scoped types
  say "von den Mandanten -- nur mit eigenem Haken". The types not built yet are
  named in one line.
- **Zuordnung speichern** sends only the rows that changed (op `route-set`); the
  host checks every row again.
- Tab **Protokoll** -- **Zuletzt verschickt:** the last 30 lines of the delivery log -- time, type
  (with begins/reminder/resolved), lists, the counts To / Cc / Bcc, result and
  the server's answer. No address.
- The host decides as for the mailbox: role and tenant from the actor's record,
  only a `server_admin` names a tenant, the node's lists are the
  `server_admin`'s.

### 2.16 MCP on the instance page (0.3.35, RFC-0073 stage 3)

A card **MCP** on the overview tab of an instance that has anything to do
with MCP, for everybody who may see the instance page -- (0.3.53, L7) as the
**first** card of the tab, with the anchor `#mcp`, so a link from the app
(`OAAP_PORTAL_URL` + `?tab=ueberblick#mcp`) lands on it.

- **A source** (the manifest declares `mcp: {path}`): the path, and which
  gateway instances of the same tenant on this node read it — or "noch kein
  Gateway liest diese Quelle". A rehearsal says it is no source
  (`oaap.apps.runtime` 2.32).
- **A gateway** (`mcp_sources: {read: true}`): its sources, each with its
  path and whether the door for a person stands (2.32.1), and the
  **sign-in**: issuer, the two clients, when and by whom they were made, or
  "nicht eingerichtet", or "abgeschaltet" with the date (`mcp_idp`,
  `oaap.apps.runtime` 2.32.2). Never the secret.
- **The button** "Anmeldung einrichten" (and "abschalten" once it is set
  up) is shown to whoever administers the instance -- the `server_admin`,
  and (0.3.54, L4) the `tenant_admin` of the instance's tenant -- and only
  when the tenant's provider was made by a connector of this node. The
  request chooses nothing: the connector, the space and the two client
  names follow from the tenant and the instance (`oaap.core.tenant`
  2.9.1), and the connector's credential never leaves the node. It is one
  request (action `mcp_idp`, op `on` or `off`), queued like every write;
  the host asks role and tenant again, runs the same function as `oaap idp
  mcp`, with its checks, and the page shows the host's sentence. A request
  from anybody else -- another tenant's `tenant_admin` included -- is
  refused there and logged.

### 2.18 Tenant switch in the header (0.3.55)

On a node with more than one tenant and an external name, a
`server_admin` finds a menu left of the user menu: the node's own address
first ("Knoten"), then every tenant's place `https://<label>.<node>/`, the
current one ticked and named on the button. The default tenant's place is
the node's address and is not listed twice. The menu only links -- every
page at the target judges the caller again. Nobody else sees it.

### 2.17 Destinationen (0.3.36, `oaap.net.destinations` 0.10)

A page for the destinations of one tenant. A `tenant_admin` sees their own
tenant's list -- name, kind, target, kind of authentication, what each is
bound to -- without forms, and a sentence that the node's operator adds them.
A `server_admin` (with `?tenant=` for another tenant, like *Nachrichten*)
additionally adds one (`none`, `basic`, `bearer`, `header`), sets its secret,
and removes an unbound one. Every button is one request through the spool
(action `destination-admin`); the host takes the role from the actor's own
record and refuses everybody but `server_admin`, writing the refusal to the
tenant's log. No secret is ever shown. The instance page's destination card
names this page as where new destinations come from.

**0.3.37 (`oaap.net.destinations` 2.7.1, `oaap.core.tenant` 1.7).** On the page of
another tenant, a `server_admin` sees a card *Einstellung des Mandanten*: whether
its `tenant_admin` may add destinations, with one button that switches it (op
`allow`, the host refuses it to anybody but `server_admin`) and the price in
plain words. A `tenant_admin` whose tenant has the right gets the form to add
one -- kind fixed to `http`, target `https://` only -- and the buttons for the
secret and for removing **only on the rows they added**; a row the operator
made says so. Without the right the page stays as in 0.3.36. The route lets a
`tenant_admin` through only with the right and never for `allow`; the host
judges both again.

### 2.19 Restarts and the configuration file on the instance page (0.3.61)

Asked by Jörg on 2026-11-24 after an instance had restarted and nobody could say why or when. He decided:
- the file is JSON;
- an upload fills the form first;
- the search covers the instance;
- restarts from outside the platform count too.

**Restart history.** Every door that recreates an instance's containers goes through the host's one function for that. That function appends one line to the instance's restart journal, `apps/restarts/<instance>.jsonl` beside the registry.

Each line records:
- the time;
- the cause, as a word from a fixed list:
  - `manual`;
  - `config`;
  - `deploy`;
  - `install`;
  - `update` (a platform update or migration);
  - `rebuild`;
  - `wake`;
  - `key` (instance key renewed);
  - `setting` (network, address, name, login, destination, endpoint, resources);
  - `rename`;
  - `restore` (from a backup);
  - `backup` (a backup stopped and started the containers);
- a short detail;
- who: the signed-in person behind a spool request, the deploy hook, or `root`/the `sudo` user at the command line.

The minute timer that writes the state view compares each container's start time with the last one it saw. A journal line explains only the first start after it, up to ten minutes later. A start that no line explains becomes a line of its own:
- `crash` if Docker's restart count rose; the line carries the exit code and whether memory ran out;
- `node` if the host booted after the last start it saw;
- `external` otherwise (`docker restart`, the Docker service).

The first time the timer sees a container it records nothing. The journal keeps its last 200 lines. It holds no value of the app.

The tab **Diagnose** shows the journal as a table under *Zustand*, newest first: Zeit (UTC), Ursache, Dienst, Wer, Hinweis. A crash loop counts on one line ("n-mal bis"). The **Überblick** says when the app last started and why.

**Configuration file.** On the tab **Konfiguration**, *Herunterladen* returns a JSON file, `<instance>-config.json`, with these fields:
- `schema`;
- `instance`;
- `app_id`;
- `version`;
- `exported`;
- `values`: every declared value that is not secret and not a file;
- `omitted`: the keys left out, each with the reason `secret` or `file`.

**A secret value never enters the file**, set or not. The portal does not even have it (2.4.3).

*Hochladen* takes such a file, or any JSON object with `values`, and puts its values **into the form without saving**. The page then:
- marks each field whose value differs from what is stored;
- says how many fields changed;
- lists the keys of the file that this app does not declare, which are ignored.

Saving is the ordinary *Speichern*, with the ordinary restart. A secret absent from the file stays as it is. A secret present in the file is put into its field, write-only as always. A file over 256 KiB, not JSON, or without an object `values` is refused, and the page stays as it was.

**Search.** A field *Parameter suchen* on the tab Konfiguration searches the declared values: the key, the label, and the value where it is not secret. It is a GET with `q`, because the page carries no JavaScript. The results are links that jump to the field (`#cfg-<KEY>`). The field reached that way is highlighted (`:target`). A search with no match says so.

### 2.20 Connecting an app: sign-in and the chat (0.3.62)

Two buttons on the instance page, for the `server_admin` and the
`tenant_admin` of the instance's tenant (whoever administers the
instance). Each request carries nothing but the instance and on/off;
the host worker asks role and tenant again and runs the same function
as the command line -- the button is not the boundary.

- **Card "Anmeldung über den Realm"** -- for an instance whose record
  declares `identity.oidc_client` (runtime 2.35), not for a rehearsal.
  It shows the state (not set up, on with client, realm, issuer and
  redirect URIs, who and when; off) and never a secret. The button
  "Anmeldung über den Realm verbinden" (on: "Erneut einrichten",
  "Abschalten") is request `app_idp` with `op` `on`/`off`, the function
  of `oaap idp app` (`oaap.core.tenant` 2.9.2). Without a realm made by
  a connector there is no button, but a sentence saying why.
- **Section "Für den Chat"** on the card MCP -- for an MCP source whose
  record names a store kind (`mcp_store`, runtime 2.32.7). The button
  "Für den Chat freigeben" is request `chat_store` (`op` `on` only). The
  host finds the ONE MCP gateway of the same tenant that reads the
  sources and has a setup door, lists its access profiles, and posts
  through that door, first as a check (`dry`), then for real:
  `refresh` of the source, `server_light` yellow (dropped when a human
  set the light -- it stays theirs), and `store` with the instance's name,
  its kind, the source as server, light yellow and `doors` = all access
  profiles (`oaap.ai.mcp-gateway` §3.9e). A conflict or refusal in the
  check changes nothing and is said; a gateway without profiles is told
  to connect the chat first. The record keeps `chat_store` (gateway,
  store, kind, profiles, who, when), the card shows it, and the tenant
  log gets `chat.store`. Several gateways, none, or one without a setup
  door: no button, a sentence.

### 2.21 Gates: the way in for other systems (0.3.64, RFC-0135 stage 2)

The page **„Tore“** (`/tore`, group *Kommunikation*, for `tenant_admin` and
`server_admin`; a `server_admin` names a tenant with `?tenant=`) is where the
people who set up an interface do it -- they have no command line (Jörg
2026-11-26). It reads `gates.json`, the registry and the keys identity lets
the caller see, and shows:

- **per gate**: address (the tenant's place + `/gate/<name>`), the user name
  for SM59, the process and whether its `vorgaenge` instance is there (the
  production instance of the same tenant, or the named one; never a
  rehearsal), the fields, the last use of any access, and a **light**
  (RFC-0135 §7): red when the target is gone or no access is valid, yellow
  when a key runs out within 14 days, green otherwise;
- **per access**: label, principal, key id, expiry, last use; revoked and
  expired accesses stay listed;
- **the processes** with queue, kind, target and the gates that feed them.

Forms: process (create or change: name, queue, kind, instance, label), gate
(create or change: name, process, user -- a change keeps the gate's fields),
access (label, days), revoke, remove (with a tick). Each is one request
`gate-admin` through the spool; the host judges role and tenant again from
the actor's record (`appctl.gate_job`) and runs the same function as `oaap
gate`, so both doors say and do the same; a refusal is written to the
tenant's log.

**An access's key is made by the portal** and shown exactly once, rendered
directly (no redirect, in no URL), with the SM59 parameters (host, 443 with
SSL, path prefix, Basic with the gate's user and the key as password). The
host and identity receive only `generate_password_hash(secret)`
(`oaap.core.identity` 0.6.17), as with the creation grant; the readable key
is in no request, result, log or key file.

Not in this stage: editing a gate's fields on the page (the CLI's
`--fields`), the twin asset per gate, the events `oaap.gate.delivered` /
`oaap.gate.refused` and the counts the light's "usual rhythm" needs (stage
2b).

**0.3.65 (RFC-0135 stage 2b).** A **field editor** per gate (name, type,
length, required, where it goes, choices, description, sample; blank rows
to add, a tick to remove) -- request `gate-admin` op `fields`, judged on the
host by the same rule as `--fields`, keeping process and user. Every answer
of the page is **German**: one table on the host turns each refusal of the
command line into the page's sentence; a sentence it does not know is shown
as „Der Knoten lehnt ab: …“. Per gate the page shows **today** and **14
days** (accepted, refused by reason, pings) and the **last** delivery, ping
and refusal, read from the node's `gate-stats.json` (counted from the
gateway's access log every minute, RFC-0135 D10). The **light** is also
yellow on refusals today and when a gate used on at least three days is
quiet for longer than three times its usual gap; green „in Gebrauch“ once
it delivers.

**0.3.66 (RFC-0136 stage 1).** Issuing an access has two buttons: **„Kopplung
erzeugen“** (the form's default) with the window (15 minutes, 1 hour, 1 day,
7 days) and **„Schlüssel sofort zeigen“** (0.3.64's way). For a coupling the
portal makes the redemption code and the browser link, sends the host only
their SHA-256 (request `gate-admin` op `couple`) and renders, directly and
once, the ticket `OAAP-COUPLE1.…` (a read-only field), the same as a JSON
download, the browser link for a person and the `curl` POST for a program --
with `--pinnedpubkey` and a note for Node-RED and STRUST when the ticket
carries `pin` and `ca`. An open ticket stands at its gate as „wartet auf
Einlösung“ with „Zurückziehen“ (op `withdraw`). The page **Kopplungen**
(`/kopplungen`, navigation „Kommunikation“, `is_user_admin`) lists the
tenant's tickets from identity: open (withdraw), redeemed (when, from which
address, by code or link, which key), expired or withdrawn (30 days). No page
shows a code after the ticket page, and none a key.

**0.3.90 (RFC-0136 stage 2).** The page **„Schlüssel ausstellen“** gets the
same two buttons: **„Kopplung erzeugen“** (the first button, so Enter takes
it; with the window) and **„Schlüssel sofort zeigen“** (the old way). For a
coupling the portal makes code and link, sends identity only their SHA-256
(`POST /internal/couplings`), asks the place's certificate (`pin` and `ca`
only when it is not publicly trusted, `coupling.probe_trust`) and renders
once the ticket page of a platform key: line, file, browser link with QR
code, `curl` POST, and the use `Authorization: Bearer`. A refusal returns to
the form with identity's sentence. **Kopplungen** shows both kinds (column
„Für“: the gate, or the principal a platform key acts as); an open
platform-key ticket is withdrawn on that page (`POST /kopplungen/withdraw`,
to identity), a gate's still through „Tore“; a redeemed platform key links
to `/keys/<id>`. The page **Zugänge** links „Kopplungen“.

**0.3.67 (RFC-0136 F6).** The ticket page shows the **browser link as a QR
code** beside it (an SVG made in the portal, no library from outside) with the
sentence that scanning redeems nothing -- the code holds only the link, which
opens the page with the button. The whole ticket (about 940 characters, 2 KB
with `ca`) is not offered as a QR code: too dense to scan, and beyond what the
encoder takes.

### 2.22 Platz: freeing disk space (0.3.67, RFC-0128 stage 2)

A page **Platz** (`/platz`, navigation „Betrieb“, beside *Datenträger*) for
the `server_admin` at the node's own address -- 403 for everyone else, 404 at a
tenant's place, the same door as *Aufbau*. It reads the plan the host writes
(`apps/space.json`, `oaap.core.updates` 2.10), never Docker: the disk (used,
free, total), the last run (when, cause, the sentence), per class A-D count and
size ("bis …": shared layers are counted more than once), the images of B and C
with their reason, and the foreign images (class D) with size, build date, a
note when an image is the base of a build, and a button „Entfernen“ each that
asks once more. „Jetzt freigeben (A–C)“ and „Neu messen“ are requests `space`
(op `run`, `measure`); „Entfernen“ is op `rmi` with the image -- only an image
the page lists. The host judges again from the actor's own record and from its
plan of now: an image a container uses, one an instance needs or one the
platform built is refused with the reason. The answer stands at the top of the
page (the job banner of *Aufbau*).

**Waiting for the grace (0.3.72).** Under the table the page says how many
images without an instance are still inside the grace of 7 days (kept now,
class C once it ends), how large at most, and from which day the first of
them is class C -- the host's plan carries them as `waiting: {count, bytes,
from}`, and `oaap node care space` prints the same line. Found on oaap-test
2026-11-28: 118 old images showed as „C 0“ because the tool had first seen
them two days before, and nothing said they were coming.

### 2.23 Page statistics, a sorted instance list, the jump to the catalog (0.3.68)

**Page statistics (I-81 ideas 2 and 3).** The instance page has a tab
**Seitenstatistik**. Its numbers come from the gateway's external access log,
which the minutely sampler reads anyway (`oaap.ops.metrics`, RFC-0051 stage 3);
nothing is put into the site, no cookie, no script.

- A **page view** is a `GET` answered 2xx (or 304 for a document) with a
  `text/html` response, not under `/platform/`, from a User-Agent that is not
  a known automaton. Images, scripts, POSTs, login redirects are not views.
- Per instance and UTC day the node keeps: views, views per hour, views per
  path (**the query string is dropped** -- it may carry a token), views per
  referring host (the instance's own names and aliases excluded), device class
  (desktop / mobil / tablet, coarse from the User-Agent), `GET` 404s per path,
  and every request of a named automaton -- search engines (Googlebot, Bingbot,
  …), AI fetchers (GPTBot, ClaudeBot, PerplexityBot, …), others -- plus when
  each was last seen. Lists per day are bounded (100 entries, the rest
  „(weitere)“); 90 days are kept.
- **Not kept:** an IP address, a user, a cookie, the User-Agent, a query
  string. Therefore the page speaks of *Aufrufe*, never of visitors.
- A host two instances claim counts for neither. An automaton is what its
  User-Agent says it is; checking the big ones by reverse DNS is a later stage.
- Only the instance's **external** addresses count (own name, alias, automatic
  address), not the LAN port. The file lies beside the instance's history
  (RFC-0108, tenant data) and goes away with the instance.
- The tab shows 7, 30 or 90 days: tiles (views, mean per day, 404s, requests
  of search engines and of AI fetchers), a bar per day, and tables of pages,
  referrers, devices, automata with their last visit, and 404s.

**Sorted instance list.** Every column of the instance list that says one
thing (Instanz, Status, App, Mandant, Kanal, Pflege) sorts on a click on its
header; a second click on the active column reverses it. Without a choice the
list is sorted by the **name as shown** (without the tenant prefix), ties by
tenant -- before, the order of the registry keys made a multi-tenant list look
unsorted. A reversed column keeps its ties in ascending name order. *Pflege*
sorts security notices before updates before a moved base. The choice is part
of the remembered filter (2.6) and survives „Filtern“.

**From the instance to the catalog.** The card „In den Katalog übernehmen“
(RFC-0050 §9) links to the catalog instance's own site, searching it for the
app; after a successful hand-over the page comes back with `put=<source>`
and shows **„Jetzt im Katalog freigeben“**, a link to exactly that version's
page in the catalog, where release and „Sichtbar für“ are decided. The link
appears only when the catalog instance is on this node and has an address;
releasing stays a person's decision in the catalog.

### 2.24 The switch „KI-Abrufer“ (0.3.69)

On the tab **Seitenstatistik** a card **KI-Abrufer** shows the instance's
level (`oaap.core.gateway` 0.2.27) -- *zulassen*, *Training sperren*, *alle
KI-Abrufer sperren* --, who set it, since when and why, and, while it is on,
the names the gateway refuses. Three radio buttons with one sentence each and
a reason field change it; the request `ai-fetchers` goes through the spool
and the host judges it like `login-required` (the instance's administrators:
`server_admin`, and the `tenant_admin` of its tenant). The card says plainly
that a robots.txt is a request, that the 403 also holds for fetchers that do
not read it, and that a fetcher with a false name is not caught. The table
„Suchmaschinen und KI“ gets the column **abgewiesen** -- the requests of each
automaton the gateway answered 403 -- so the page shows whether the switch
works.

### 2.25 „Hinweise zur Webseite“ and two more series (0.3.70)

**The switch (I-81 idea 5).** On the tab **Seitenstatistik** a card **Hinweise
zur Webseite** shows whether the instance's people hear about its web site --
on or off, who switched it on and since when -- and says in two bullets what
is mailed (`oaap.core.notifications` 0.17: `site.google`, `site.notfound`),
that each matter is mailed when it begins and when it ends, never as a daily
reminder, and that a routing line may send it to the weekly report only. One
button turns it on or off; the request `site-watch` goes through the spool and
the host judges it like `ai-fetchers` (the instance's administrators). For a
test instance or a rehearsal the card says that it sends `noindex` and that
nothing is mailed until it is a production instance. The switch lives on the
instance record (`site_watch: {on, since, by}`), an update of the app keeps
it, the tenant's log says `instance.site-watch`; CLI `oaap app site-watch
<instance> on|off`.

**Two more series.** Under the bars of page views per day the card
„Seitenstatistik“ shows two smaller rows of bars for the same days: requests
of search engines and answers 404 (all requesters), each with its maximum.

**Counting.** The page statistics (2.23) count per day also `nfp` -- the 404
answers to requests that are not a known automaton -- and per instance
`nfp_from`, the first day counted that way; a day before it says "not
counted", a day after it without `nfp` says "none".

### 2.26 Visits and checked search engines (0.3.71)

**Visits** (I-81, Jörg 2026-11-27: "Tagessalz, 30 Min"). The page
statistics (2.23) follow visits: the views of one browser while no more
than 30 minutes lie between them. "One browser" is a hash of a salt, the
instance, the visitor's address (behind an edge the one the edge passed on,
`client_ip`) and the User-Agent. The salt is random and new every UTC day,
so no visitor can be followed from one day into the next; it and the open
visits live in the node's memory (`/run`), never on the disk, and a reboot
forgets them. A visit open at midnight ends there. Only numbers per day
reach `site.json`, on the day the visit began: `vis` (visits), `multi`
(more than one page), `dur` (their seconds from the first to the last page)
and `vpg` (pages); `vis_from` says since when. The card „Seitenstatistik“
shows four more tiles -- visits, the share with more than one page, the
mean duration of those, pages per visit. The page says what a visit is,
that the time on the last page is not seen, and that several people behind
one connection with the same browser count as one.

**Checked search engines** (I-81 idea 3). A request whose User-Agent names
Googlebot, Google's inspection tool, Bingbot, Applebot, YandexBot or
Baiduspider is checked by reverse DNS: the name of its address must end in
the engine's published domain (`googlebot.com`/`google.com`,
`search.msn.com`, `applebot.apple.com`, `yandex.ru|net|com`,
`baidu.com|jp`; not `googleusercontent.com`) and that name must point back
at the address. One that fails counts as **„angebliche Suchmaschine“**
(an automaton, kind *other*) and per claimed name under `fake` -- never as
the engine, so a fake Googlebot does not keep `site.google`
(`oaap.core.notifications` 2.2.2) quiet; a confirmed one counts under
`checked`. The verdict per address is kept for the UTC day in memory, under
the day's salt, never the address; at most 16 new addresses are looked up a
minute, together at most 4 s. A request not looked up (beyond the budget,
DNS unable to say) counts as what it claims. The table „Suchmaschinen und
KI“ gets the column „nicht echt“. AI fetchers are not checked.

### 2.27 „Seiten-Check“ (0.3.72)

**The card (RFC-0141).** On the tab **Seitenstatistik**, under „Hinweise zur
Webseite“, a card **Seiten-Check** shows the switch -- on or off, who, since
when, the instance's weekday -- and says in one paragraph what the node reads
(the start page as a browser reads it, its own scripts, styles and images,
`robots.txt`, the sitemap, up to ten more pages from the sitemap and the start
page's links) and what it never does (no attempt, no secret path, no text of
the page kept). It MUST read ports 80 and 443 only: the page decides what is
read and the node asks from inside, so the site's name with any other port is
another place, reported like another name and never read. Only a production
instance is checked; for a test instance
the card says so and offers no switch.

**The result.** The last run: when, by whom (Wochenlauf, Knopf, CLI), the
name checked, requests, seconds, kilobytes. **Four lights** -- Sicherheit,
Auffindbarkeit, Tempo, Recht; a run of stage 1 has no Recht and shows „beim
nächsten Lauf“, a start page that is not a page (an error) shows Recht grey.
A run that could not reach the site is grey everywhere with one sentence
that the way from the node to its public name is closed. Under the lights,
from the second run on, the **last 12 runs as bars** (red below, yellow
above, a grey run as a short grey bar), each with its date as a tooltip.
Then the points: red ones each on its own line, three or more yellow ones of
one area and one fixer folded into one line with their count; each point
*gefunden -- warum -- was tun*, the fixer as a tag („Plattform“ links to the
tab with the switch, „Seite“ is the author's), and **„neu“** where it was not
there, or not red, in the run before. Below, **„Seit dem letzten Lauf
behoben“** lists what the run before found and this one did not. The line
„Recht: Hinweise, keine Rechtsberatung.“ stands with the points.

**Buttons.** „Jetzt prüfen“ (at most once an hour; the remaining minutes
say when again) and „Seiten-Check einschalten/ausschalten“. Both are a spool
request `site-check` the host judges like `site-watch` (the instance's
administrators: `server_admin`, and the `tenant_admin` of its tenant). The
card says that a mail comes only when „Hinweise zur Webseite“ is on too, and
only for a new red point (`oaap.core.notifications` 0.18: `site.check`),
and that the check counts as the automaton „Seiten-Check (OAAP)“, never as a
visit.

**The switch** lives on the instance record (`site_check: {on, since, by}`),
an update of the app keeps it, the tenant's log says `instance.site-check`;
CLI `oaap app site-check <instance> [on|off|run|show]`.

### 2.28 „Kurzlinks“ (0.3.73, RFC-0144 stage 1)

- **Where the facts come from.** The portal reaches no provider. The node
  writes a view per tenant that named a short-link service (the service,
  whether it is usable, its area and hosts, the links of the platform's
  area with owner, channel, title, campaign and today's calls and visitors
  -- counts only, never a PIN or a creator's id) every minute and after
  every change; the pages read it and say when it was read.
- **The instance's tab „Kurzlinks“**, on the administrators' page and on a
  bound person's page, after „Seitenstatistik“: the links whose owner is
  this instance. Per link a QR code (SVG, made from the view's address, only
  for a link of this instance), and for those who may write *Pausieren* /
  *Fortsetzen* and *Neues Ziel*; below *Kurzlink anlegen* (target preset to
  the instance's address, https only; title; channel from the contract's
  list) and *Neu lesen*. Without a service the tab names the tenant
  settings; a rehearsal makes no links; there is no delete.
- **Who.** The instance's administrators; a binding as *Verantwortlich*
  writes (`shortlinks`), every binding reads again (`shortlinks:read`)
  -- `oaap.apps.runtime` people rules, one file for host and portal. Each
  button is a spool request `shortlinks`; the host judges it again and
  writes the change with the instance as the source, so the provider sets
  the owner and refuses another instance's link.
- **The tenant settings' page „Kurzlinks“** (`/tenant/shortlinks`; the
  tenant_admin for the own tenant, the server_admin for any, linked from
  *Mandant* and each row of *Mandanten*): the service with since and by and
  whether it is usable now, the tenant's production instances that offer
  `shortlinks` to choose from (or none), the apps that ask, and all links
  over the platform with their instance. A request `tenant-shortlinks`; the
  host takes role and tenant from the actor's record and checks the
  service's contract before it accepts (`oaap.core.tenant` 2.y).
- **Over time (0.3.74, RFC-0144 stage 2).** The node pulls each tenant's
  counts once a day (`oaap.core.tenant`, the short-link service) and puts
  into the view per link its history up to yesterday: the last 7 days, the 7
  before, the best day and the last 30 days; per campaign the same rolled up
  the tree, for the whole tenant and per owner instance. The tab adds the
  columns *7 Tage* (with *Vorwoche*) and *Verlauf* (a bar per day, inline
  SVG, the highest bar full height, an empty day faint; no script) and a
  table *Kampagnen dieser Instanz* -- counted from the instance's own links
  only, so a tab never shows what another instance's links did. The tenant
  page adds the two columns and a card *Kampagnen* (all links over the
  platform; 7 days, the week before, 90 days, best day, chart). Both say up
  to which day, and that the provider counts by UTC day; before the first
  pull only today's numbers show.
- **Arrivals** (0.3.86, RFC-0144 §17). The tenant page's card *Kampagnen*
  adds *angekommen* and *geblieben* (7 days / 90 days, rolled up the tree)
  once any campaign has arrivals: page views at the tenant's instances that
  came with the campaign's `utm_campaign`, and the visits that began so and
  had more than one page. An instance's tab does not show them -- an
  arrival carries the campaign, not the link or its owner. The tab
  *Seitenstatistik* of the instance that was reached lists them for itself
  under *Über Kampagnen angekommen*, with the campaigns' titles from the
  tenant's view.

### 2.29 The phone: `/m/` (0.3.75, RFC-0142 stage 1)

A progressive web app (PWA) of the portal's own: one page of HTML and
JavaScript, a manifest, a service worker and two icons, no framework, no
external font or script.

- **Paths:** `/m/` the page (`/m` redirects there — a service worker's scope
  is a prefix, and `/m` would also govern `/meine-instanzen`),
  `/m/manifest.webmanifest`, `/m/sw.js`, `/m/icon-192.png`,
  `/m/icon-512.png`, `/m/api/lage`. Every path is behind the gateway's
  login like every portal page; page, manifest, worker and the answer of
  the API are sent with `Cache-Control: no-store`.
- **Installable:** the manifest (`id` and `scope` `/m/`, `display:
  standalone`, `start_url` `/m/?src=app`) is linked with
  `crossorigin="use-credentials"` — measured in RFC-0142 §12 to install
  behind the login. At a tenant's place the app is named after the tenant
  („Lage · Verein“), at the node's address „OAAP Lage“.
- **`GET /m/api/lage`:** `{ok, view, note, who: {user, role, scope}}` with
  the view `oaap.core.situation` §3 chooses for the caller; `view` is
  `null` with a `note` before the first run; a caller the rule refuses
  gets 403 `{ok: false, error}` with a German sentence.
- **Screens:** *Lage* — unusual first (red before yellow), then
  different from usual, then coming; „Alles ruhig“ when there is nothing.
  *Instanzen* — light, state, today's views against usual, CPU; on the
  node's view of a multi-tenant node the tenant's label. *Woche* —
  deviations and the week's actions. An instance opens its **detail**:
  state, views today and in 7 days against usual, CPU and memory, the
  views of 7 days as bars, the last site check with its lights, its
  entries of the picture and of the week, and a link into the portal.
- **Offline:** the page keeps the last answer in the phone's storage and
  shows it with „Stand HH:MM (offline)“; the worker keeps the shell
  (page, manifest, icons) and never the API. A session that ended shows
  „Anmeldung abgelaufen“ with a link to sign in again.
- **Where am I** (0.3.76; Jörg: „man erkennt am Home Icon und innerhalb der
  App nicht, wo man gerade ist“): at the node's address the app of the
  `server_admin` (and `support`) is named after the node's alias
  (RFC-0082) — „Lage · oaapx01“, under the icon „oaapx01“ — like the
  portal's header, for the node's operators only; a `tenant_admin` there
  gets their tenant's name. The header says node, scope and time („oaapx01 ·
  ganzer Knoten · Stand 09:00“). Header, theme and icon take one of eight
  colours chosen from the alias (the tenant for a tenant_admin), so two
  nodes on one phone differ at a glance; no name is in the icon.
- **Grouped by tenant** (0.3.76): when the view holds more than one tenant,
  *Instanzen* shows one folding group per tenant (worst light first, with
  the count of instances and of red and yellow ones); the phone remembers
  which groups are open.
- **The store one tap away** (0.3.76): *Lage* and *Instanzen* end with
  links to `/store?care=update`, `/store?care=security` and the runs
  (`/store/laeufe`).
- **Kurzlink** (0.3.77; Jörg: „social media posts oft direkt auf dem
  Smartphone entstehen … Als erste Stufe … das erzeugen von links dem
  tenant_admin zu erlauben“): in a tenant's view whose tenant names a
  short-link service (RFC-0144 §1) the app shows a fourth screen. Target
  (`https://`), title and channel (default *Soziale Medien*) go as
  `POST /m/api/kurzlink` (JSON, same origin only) to the spool action
  `shortlinks`/`create` with the service instance as the source -- the
  same action and rule as the tab *Kurzlinks* of an instance; the host
  judges again. The answer carries the link and its QR code; the phone
  offers *Teilen* (the system share sheet) and *Kopieren*. The node's view
  makes no link (a link belongs to a tenant: 409 with a sentence).
  `GET /m/api/lage` says in `shortlinks` `{ok, why, channels, service}`
  whether the screen is offered.
- **Where the portal opens an app** (0.3.77): the launchpad tile and the
  instance list open the path the manifest names for the caller
  (`oaap.apps.runtime` 2.45, `open`), else the tile rule as before.
- **Paired phones** (0.3.78, RFC-0142 stage 2, `oaap.core.identity`
  2.17): the app keeps a list of **identities**, one per pairing, each
  with its device token and a non-extractable device key in IndexedDB that
  renews the token silently. Calls to `/m/api` carry the token in
  `Authorization` (`credentials: omit`), never a cookie, so several
  accounts of one node live side by side. The top bar names the active
  identity (a colour band per identity, the place's colour behind it);
  the screen *Konten* switches, offers **„Alle“** (the *Lage* of every
  identity merged, red first, each entry tagged with its identity; a tap
  opens the instance under that identity), „Fingerabdruck hinterlegen“
  (a passkey, fetched before the tap) and „Abmelden“ per identity, and
  the pairing form (the code from the portal, prefilled from `/m/?pair=…`,
  and a name for the phone). Without a pairing the app works as before
  with the browser's login.
- **The shell without a login cookie** (0.3.78): the gateway serves `/m/`,
  the manifest, the worker and the icons without asking identity when the
  request carries no session cookie (an installed app on iOS has its own
  storage; a paired app proves itself with its token). That shell names
  only the place (a tenant's place: the tenant; the node's address:
  „OAAP Lage“); the node's alias and colour arrive with `/m/api/lage`
  (`who.node`, `who.colour`, `who.tenant_label`). `/m/api/*` is asked of
  identity with `device=1`.
- **Geräte** (0.3.78): a page under *Menschen & Zugänge* (for
  `server_admin` and `tenant_admin`). „Handy koppeln“ asks identity for
  a code for the signed-in person at this host and shows it as text and
  as a QR code of `https://<host>/m/?pair=<code>`, with the four steps
  (no-store). The list -- what identity lets the person see: the node,
  the tenant's people, one's own -- names the phone, the person, the
  address, paired, last seen, passkey yes/no, and „Trennen“ (same origin
  only), which ends the session at once.
- **Push** (0.3.79, RFC-0142 §5, `oaap.core.notifications` 2.10): on
  the screen *Konten* each identity has „Push einschalten“ -- the
  permission is asked inside the tap, the app subscribes with the node's
  key and hands the subscription to that identity's pairing; once on, a
  list of the person's types („Welche Meldungen“) by category. The
  service worker shows a push (title only, its tag replaces an older one
  of the same matter); a tap opens `/m/?id=<device>`, the app switches to
  that identity. A subscription the browser renewed is handed silently
  to every identity with push on when the app opens. The page *Geräte*
  has a column *Push* and a fifth step.
- **Another node in the same app** (0.3.80, RFC-0142 §4a, stage 2b): on
  *Konten*, „Anderen Knoten koppeln“ takes that node's address -- or the
  link of its QR code, which carries the code -- and a code from its
  portal. The identity keeps the node's address (`base`) and every call
  of it (the picture, renewal, short links, „Abmelden“, „Im Portal
  öffnen“) goes there, with its token and without cookies; „Alle“ merges
  it like any identity. A foreign identity has no „Fingerabdruck
  hinterlegen“ and no „Push einschalten“ (the app says the mail stays).
  The app reports its foreign pairings to its own node. `/m/api` answers
  `Access-Control-Allow-Origin` for the origin the gateway copied from
  identity (`X-OAAP-Device-Origin`) and nothing else; a short link may be
  made from that origin. *Geräte* shows under a device „in der App von
  <home>“ or „auch gekoppelt mit <nodes>“, and how to pair this node into
  another node's app.
- **Actions** (0.3.81, RFC-0142 §6, stage 3, first part): an instance
  of the app has a card *Aktionen* -- Wartung an/aus (with a sentence for
  visitors), Neu starten, Anmeldung erzwingen/freigeben, Aufwecken (when
  it sleeps), „Alle KI-Abrufer sperren“ / „KI-Abrufer zulassen“,
  „Seiten-Check jetzt prüfen“. The first tap asks identity for the
  question (`/auth/device/confirm`), the second answers it with the
  fingerprint and sends `POST /m/api/aktion {instance, action, params}`
  with the answer. The portal cleans the request with the same catalogue
  (`mobile_actions`), computes its digest and compares it with
  `X-OAAP-Device-Confirmed`; a missing or different one is 403 and
  nothing is sent. Then `require_instance_may` and exactly the spool
  action of the portal's button, plus `via: mobile`; the node judges as
  always and writes `via: mobile` into each audit line of that request.
  The phone waits 30 s, then hears „läuft noch“. Only from the node's own
  app (same origin): a foreign identity, a browser login without a
  pairing and an identity without a passkey see why instead of buttons.
  `/m/api/lage` carries the switches' state now (`switches`, from the
  registry -- the picture is up to five minutes old).
- **Versions** (0.3.82, RFC-0142 §6, stage 3, second part): the card
  *Aktionen* offers a version action only where a way exists (RFC-0142
  F1), each with from → to on the button and again in the passkey's
  question (`mobile_actions.title`). **Test → Produktion** on a
  production instance whose `promoted_from` test instance (same, known
  tenant; tested bytes provable as for the portal's card) runs another
  version: `{from, version, now}`; sent as the portal's `promote` with
  the target named the way its tenant reads it and `confirmed: false` --
  a widening of what production may reach is refused by the node and
  the phone says to confirm it in the portal. The phone never creates a
  production instance or chooses another target. **Zurück auf
  <version>** on an instance that keeps retained packages: the newest
  one that does not run (as `oaap app artifact rollback` without a
  name), `{artifact, version, now}`, sent as `rollback`. **Zurück auf
  das vorige Abbild** right after a rebuild that kept its predecessor
  (state `done`), sent as `rebuild` `op: back`, administrators only.
  The versions are fields of the confirmed action: the portal compares
  them with the registry before sending, and a version that moved since
  is 409 „Inzwischen hat sich etwas geändert“, nothing sent. The
  permission check (`require_instance_may` with `promote`, `rollback`,
  `rebuild`) comes before that comparison, so a stranger learns no
  version. `/m/api/lage` carries `promote`, `back` and `image_back` per
  instance in `switches`.
- **Bound persons** (0.3.83, RFC-0142 §19, stage 3, third part): a
  person who administers nothing but is bound to instances (RFC-0143)
  gets *Geräte* in the menu and „Handy koppeln“, and `/m/api/lage`
  answers them: their tenant's view (on a node without one, the node's),
  cut down to the instances whose binding works (`bindings.working`) by
  `situation.only` -- their instances and the entries about them, the
  planned reboot (it stops theirs too), nothing about another instance,
  nothing of the node's own, no list of tenants. `situation.pick_for`
  is the one rule; on another tenant's place nothing. The role in the
  top bar reads „zuständig“. `switches` carries `may` per instance (the
  binding's actions, `bindings.ACTIONS`): the app shows only those
  buttons, an observer reads; administrators get no `may` and every
  button. Their short links: since 0.3.84 (*Kampagnen*, below).
- **„Lage gesehen“** (0.3.83, RFC-0142 D7): an open matter in the
  picture carries its key (`matter`) and who has seen this opening of it
  (`seen`, names and times, newest first). Whoever has not gets a
  button „Gesehen“: `POST /m/api/gesehen {tenant, matter}`, only from
  the node's own app, only for a matter that stands in the person's
  picture (else 404) -- the spool action `matter-seen` with `via:
  mobile`; the node judges again (`situation.may_ack`) and rewrites the
  picture at once. No fingerprint: it mails nothing, closes nothing,
  changes nothing at an instance.
- **Planned reboot one day later** (0.3.83, RFC-0142 §6): for the
  `server_admin` `/m/api/lage` carries `node_switches.reboot {at, to}`
  while a reboot is planned (state `planned` or `overdue`); the Lage
  screen shows „Neustart um einen Tag verschieben (at → to)“. The
  action `reboot-postpone` is the node's, not an instance's (its digest
  names no instance); confirmed with the fingerprint, the portal
  compares `at` and `to` with the care measurement (`to` =
  `host_care.postpone_to`) and sends `care-reboot` `op: postpone` with
  both and `via: mobile` (`oaap.core.updates` 2.7.1). A plan that moved
  is 409, a tenant_admin or a bound person 403.
- **Campaigns** (0.3.84, RFC-0142 §20, stage 4, first part; RFC-0144
  §4 „the phone, screen *Kampagnen*“): the screen *Kurzlink* becomes
  *Kampagnen* and shows when there is something to read (`shortlinks.read`)
  or a link can be made (`shortlinks.ok`). Making a link is a button on
  it. `GET /m/api/kampagnen` -- fetched when the screen opens, not with
  every minute's picture -- answers from the node's short-link view
  (`shortlinks-view.json`, nothing new is collected): `groups` with
  `campaigns` (rolled up, with depth) and `links` (address, target,
  title, channel, campaign, owner, paused, today, last 7 days, the 7
  before, total, best day, 14 days of calls, `may`), and `through`.
  The tenant's administrators read the whole tenant in one group; a
  bound person (any role) reads the links their instances own and the
  campaigns of those links, one group per instance; the node's view has
  none (short links are per tenant). Archived campaigns without calls
  are left out.
- **A link paused, resumed or retargeted from the phone** (0.3.84): the
  actions `shortlink-pause {link, url}`, `shortlink-resume {link, url}`
  and `shortlink-retarget {link, url, from, to}` (`to` https), confirmed
  with the fingerprint like every action; the instance is the link's
  owner. The portal sends the spool action `shortlinks` (op `pause`,
  `resume`, `retarget`) with `via: mobile` only while the link is that
  instance's and its address -- and for a retarget its target -- are
  still what the phone showed (else 409). Who: the tenant's
  administrators and a bound Verantwortliche of the owner (the
  permission `shortlinks`); a link without an owner (made in the
  provider's own UI) or of a rehearsal is not changed on the phone.
- **A bound Verantwortliche makes links** (0.3.84): `shortlinks.instances`
  lists their instances (not a rehearsal) whose tenant has a service;
  `POST /m/api/kurzlink` takes `instance` and makes the link with that
  instance as its source -- its owner (RFC-0144 §2). Any other instance
  is 403. An administrator's link still has the service as its source.
- **The chat reads the picture** (0.3.85, RFC-0142 §7 and §21, stage 4,
  second part): the platform names the source `lage` (app
  `oaap.core.situation`, channel `platform`) to every MCP gateway of a
  tenant, as it names the twin -- not an instance, so it declares no
  `mcp:`; an instance of the tenant called `lage` with a door keeps the
  name. Its door on the gateway's site asks identity with the roles
  `admin, keyuser, server_admin, tenant_admin, user`, the gateway's
  tenant and the gateway's scope, goes to `portal:8000/situation/mcp`
  and SETS `X-OAAP-Lage-Tenant` to the gateway's tenant; the portal
  answers that path only with this header naming a tenant of the node
  (else 403). The discovery door gets the catalogue; a tool answers only
  a person. Four tools, all `readOnlyHint: true`:
  `lage_heute` (unusual, today's deviations, coming, what happened
  today, per instance light, state and calls today against the usual),
  `lage_woche` (the week's deviations, what happened in 7 days, per
  instance calls of the week against a usual week and the days),
  `instanz_lage {name}` (one instance: state, site check, CPU in %,
  memory in MB, its entries) and `kampagnen {suche}` (campaigns and
  links with today, the last 7 days, the 7 before, total, best day and
  dated days; at most 30 campaigns and 40 links per answer, narrowed by a
  word). Who reads what is the phone's rule, through the same functions
  (`situation.pick_for`/`only`, the campaigns of `/m/api/kampagnen`):
  the tenant's administrators their tenant, a bound person their
  instances, anyone else nothing; the door's tenant only narrows -- a
  `server_admin` reads that tenant's picture, never the node's, a
  `tenant_admin` at another tenant's door nothing. An instance the
  person does not see is refused with the same sentence as one that
  does not exist. Every result names `wo` -- the portal's page or the
  phone -- and that the assistant triggers no action; the phone's
  switches (`may`, link ids) are not in it.
- **Another node's answer is foreign content** (0.3.104): the app shows what
  a paired node answers as text, its QR code as a picture (`<img>`, which runs
  no script) and never as HTML, and links to its chat only as `https` (or the
  page's own scheme). `/m/` carries a Content-Security-Policy that lets
  exactly the page's own script run, by its hash. Until then that node's
  operator could run code with every account of the phone.
- **„Frag den Assistenten“** (0.3.85): `/m/api/lage` names the tenant's
  chat in `who.chat` -- the chat instance (`app_id: chat`) of the
  scope's tenant (on a node with one tenant the node's view is that
  tenant's), never a rehearsal, production before test; '' without one
  and in a multi-tenant node's own view. The screens Lage, Woche, an
  instance and *Kampagnen* end with a card that opens
  `<chat>/?frage=<a started question>&kontext=lage` -- the chat's draft
  of a new conversation, never sent by itself. Not in „Alle“. The chat
  decides who may use it; the tenant's administrator approves the source
  `lage` in the gateway and puts it into an assistant's view.

### 2.30 „Organisation“ (0.3.87, RFC-0131 stage 1)

`/tenant/org`, linked from *Mandant* and each row of *Mandanten*. Rows: the
company (name = tenant label) and each team (`<label>-<slug>`), with title,
first owner, the realm group (made / present / not made with the reason) and
one column per store system of the tenant whose setup door lists the kind
`area` (production, no rehearsal): „da“ with the owners the product names,
„nicht lesbar“, or a button „In <system> anlegen“ (the company asks the owner
there). „Neues Team“ makes the team and its realm group, no area yet. The
page reads `org-view.json`, which the node writes after a change and on „Neu
lesen“. No members are shown or kept. A plain user gets 403.

Since 0.3.88 (RFC-0131 D9): „Neues Team“ also puts the team's first owner,
once, into the realm group -- the cell under the group says „Owner darin“, or
„Owner nicht darin“ with the reason as its title (no binding at the tenant's
provider, a person of another tenant, the realm refused). Further members are
kept in the realm by the tenant admin. The wiki (`bookstack` 0.3.1) is a column
like Forgejo: „In wiki anlegen“ makes a shelf.

Since 0.3.89 (RFC-0131 §12): a column **„Rechte“** per team -- the names of the
collections the team's realm group gives (`oaap.core.authorization` §2.14, asked of
identity on behalf of the person on the page; „keine“; „nicht lesbar“ when identity
does not answer). Below them „Paket zuordnen“ links to each production instance of
the tenant whose admin door is open (`authorization.administer`), at
`<address>mappings/new?group=Teams/<slug>`; the node writes those instances into
`org-view.json` (`rights_apps`, name and an https address only). Without such an
app the page says so. The page gives no right itself.

### 2.31 „Rechte je Instanz“ (0.3.94, RFC-0146 §12.1)

A general integration package (Node-RED) does not know which twin types and
event types an instance needs; the tenant grants them per instance
(`oaap.apps.runtime` 2.47). The instance page shows on the tab *Netz*, below
*Destinationen*, the card **„Rechte je Instanz“** when the instance's record
lets the tenant grant a kind (`instance_rights`) or still carries grants:

- every grant as a row -- „Zwilling lesen“, „Zwilling schreiben“, „Ereignis
  senden“ (with its title and „nur Adressierte“ for the audience
  `addressed`), „Ereignis empfangen“ (with its reason) -- each with
  „Entziehen“; a grant whose kind the installed version no longer allows says
  „wirkt nicht“;
- a form per kind the package allows: *Zwilling* (type, read or write, and for
  a write the *Gruppe* -- the group types of the offered object types listed,
  `oaap.apps.runtime` 0.2.96; the write row names its group or says that
  without one only objects with a group active in the tenant can be made; the
  object types of the tenant are offered when the person on the page belongs
  to the instance's tenant, otherwise the key is typed), *Ereignis senden*
  (the type prefilled with the instance's own namespace
  `app.<app>.<instance>.`, a title and the audience), *Ereignis empfangen*
  (type and reason);
- since 0.3.103 (`oaap.apps.runtime` 2.54) **MQTT**: the instance's own topic tree, when its package asks for one; the grants
  into other trees as rows („MQTT lesen“, „MQTT schreiben“) and, when the package allows them, a form with the other
  instance (those of the same tenant with a tree are offered), a part of its tree and read or write. The card also
  shows for a package that only has a tree of its own. On a node without the profile `broker` it says so. *Zugänge*
  lists an instance's broker key for the operator as „App“, without an expiry date;
- for a rehearsal no form, and the sentence that it gets no rights.

Every act is a spool request `rights` (`op` grant or revoke, `kind`, `what`,
`title`, `why`, `audience`, and `group` for a write). The host judges it again: the `server_admin` or
the `tenant_admin` of the instance's tenant, never a person merely bound to
the instance -- a grant widens what the instance reaches in the whole tenant.
It runs the function `oaap app rights` runs, so every check of that command
applies (the manifest allows the kind, a registered type, the own namespace,
title and reason) and its sentence comes back to the page. The host writes
`instance.rights` to the tenant log, with the person and the role; a refusal
for the role as `denied`. The first grant issues the instance's key and
recreates its container, so the portal waits up to two minutes.

### 2.32 „Schnittstellen“ (0.3.97, RFC-0147 §7)

What a tenant offers outward, in one list (`GET /interfaces`, tenant_admin of the tenant or
server_admin at the tenant's place, as *Integration*). English paths, German words (RFC-0147
§9.1, D1). The page changes nothing; each offering links to the page that manages it.

- **Zwilling** -- the faces REST (address, link to the readable description), MCP (address) and
  events (webhooks, stopped ones, receivers); the subscriptions (clients, writing ones, events
  only, valid keys, live shares for partners); the usage of 30 days (calls, MCP calls, refused,
  at the limit) from `/internal/twin/usage`. Link: *Integration*.
- **Tore** -- per gate the address, valid accesses (of all), waiting couplings, last use and
  the light with its sentence (`gates_view`, RFC-0135 §7). Link: *Tore*.
- **MCP-Gateway** -- per gateway of the tenant (an instance with `mcp_sources` and a setup door,
  no rehearsal) its views with the keys that open them: label, owner, calls of 30 days. The
  portal cannot call a setup door; „Gateways jetzt lesen“ queues the host job
  `interfaces-gateways` (role judged again from the actor's record), which reads `GET
  ?kind=view` of each gateway (`oaap.ai.mcp-gateway` 0.47.0) and keeps a snapshot per tenant in
  `interfaces.json` beside the registry (ids, titles, labels, owners, counts; mode 0644). A
  gateway the snapshot does not know says „noch nicht gelesen“, one that did not answer says
  why, one before 0.47.0 says it names no keys yet.
- **Ohne Anmeldung** -- the routes of the tenant's instances the platform passes without its
  login: public by the package („vom Paket“ -- the app checks who comes itself, as an MCP
  gateway its keys or Forgejo its sign-in, or answers everyone, as short links), or a `may_be_public` route opened for the instance while that
  is in effect (not under „Anmeldung auf allen Routen“ or maintenance, still allowed and
  present; „geöffnet von … am …“, RFC-0146 §14). Nothing of a rehearsal or another tenant.
- **Beschreibung der Tür** (`GET /interfaces/twin/openapi[?client=<label>]`) -- the twin's
  OpenAPI from `/internal/twin/openapi` (`oaap.data.twin` 0.30 §2.39) rendered by the portal:
  per operation method, path, summary, parameters (where, type, required) and the fields of a
  JSON body; with a client also its types with read/write and a download
  (`/interfaces/twin/openapi.json?client=`). No script, no CDN; „Ausprobieren“ is later.
- **Beschreibung eines Tors** (0.3.98, `GET /interfaces/gate/<name>/openapi`) -- the gate's
  OpenAPI 3.1, generated by the portal from the gate's record in `gates.json` with the same
  module identity uses (`gate_openapi`, reference): ping, delivery (a JSON or form body whose
  schema is the field list -- each field with its type, length, pattern or choices, the required
  ones exactly as listed, nothing else; an example the gate's own check accepts), reading by
  `ref`, templates; Basic with the gate's user or Bearer; `servers` the tenant's place;
  `info.version` changes with the field list. Rendered like the twin's description, with a
  download (`.../openapi.json`). Only a gate of this tenant; otherwise 404. *Tore* and the gate
  row here link to it.

The pages *Zugänge* and *Integration* link here.

### 2.33 An app's own API on „Schnittstellen“ (0.3.99, RFC-0147 §11)

- „Schnittstellen“ gets a card **Apps**: one row per instance of the tenant
  that declares `apis` (`oaap.apps.runtime` 2.51), never a rehearsal -- its
  prefixes, its MCP door, its app clients and keys, and the calls over 30 days
  (passed, refused, limited) as identity counts them.
- `GET /interfaces/app/<instance>`: the faces with the instance's address, the
  app clients with what they reach, their keys, usage per API, the last
  refusal in words and the limit; forms to make an app client (a name and the
  APIs it reaches, the MCP door only if ticked), to set its limit, to remove
  it, and to hand over a key -- by coupling `app-client` (the default, a
  ticket naming every address) or „Schlüssel sofort zeigen“. Ready
  configuration for a partner: a `curl` line and the MCP entry, the key only
  as `$OAAP_APP_KEY`.
- `GET /interfaces/app/<instance>/<api>/openapi` renders the description the
  package brought (copied by the node), with `servers` set to the instance's
  address plus the prefix; `…/openapi.json` downloads it.
- Every page asks the tenant scope like the rest of „Schnittstellen“; an
  instance of another tenant, a rehearsal or an instance without `apis` is
  404; every form checks the origin.

### 2.34 A page of another origin changes nothing (0.3.100)

Every app of a node lives under the portal's own domain. For a browser that
is the same *site*, so a form sent by an app's page carries the person's
login. The portal MUST therefore judge every writing request (anything but
`GET`, `HEAD`, `OPTIONS`) before any route does, and answer 403 when

- `Origin` is present and names another host (`null` included), or
- `Sec-Fetch-Site` is present and is neither `same-origin` nor `none`.

A request with neither header is not from a page and passes to the route's
own checks. Three calls may name another origin: one with a bearer key, the
phone app of a paired node on `/m/api/*` (2.29), and the waking page of a
sleeping instance, which the gateway's key proves (RFC-0059). The rule stands
in one place, so that a route added later has it.

### 2.35 „Bildschirm koppeln“ (0.3.102, RFC-0159 §14.5)

- **`/bildschirme`** explains the way and takes the code from the screen for somebody without a camera. It leads to the
  `choose` page at the address the portal knows, never one the screen named.
- **`/instances/<name>/bildschirm?pfad=&titel=&c=`** is where the app leads: instance, view and address, then the code, the
  three digits, „Wo steht er?“, 1 to 365 days, and a group if the instance is limited to groups. It MUST check the view against
  the `display` of the instance's record. It warns of digits told by phone or message, and that a screen belongs where only people
  come who may see the view.
- **„Zugänge“** lists the screens on their own: place, app, view, end, last use, a mark for the last 30 days, „Verlängern“ (365 days
  from now) and „Trennen“. A separated one leaves the list; the audit log keeps it.
- All of it for `tenant_admin` and `server_admin`; identity decides again from the actor's own record.
- „Dieses Gerät zum Terminal machen“ with a limit to one app leads on to that app, since the portal is shut to it.

## 3. Configuration

None beyond the platform version passed at start. Appearance
configuration is a later stage (2.2).

## 4. Security requirements

1. The portal never authenticates users itself; it trusts the
   gateway's verified identity headers (RFC-0002, deployment-contract
   guarantee 1).
2. Every management surface re-checks the required role server-side —
   the navigation filter is UX only. `server_admin` for instance
   visibility and store **sources**; `server_admin` or `tenant_admin`
   for user management, the instance list and the store **catalogue**
   (2.6, RFC-0022 §4); `server_admin`/`support` for health, and a
   tenant's `tenant_admin` for that tenant's health (2.5). A new
   route under an already-guarded area MUST call the same guard: the
   failure mode this is written against is a route added later and
   left open.
3. The portal talks to identity's internal API only over the internal
   container network; that API is never exposed through the gateway.
4. Health checks run from the portal over the internal network and
   never expose internal addresses to the browser beyond status text.
5. The portal's `/apps-registry` mount is **read-only** — instance
   visibility changes (2.4) and store installs (`oaap.apps.runtime`
   2.6) are only ever queued to the host-side worker, never applied
   in-process, so a compromised portal container cannot itself rewrite
   the registry or gateway configuration.
6. A **public** route (setup, deploy hook, fleet status, and since 0.3.25
   `/anfrage`) is a route without a session: its proof is something the
   route itself checks, and **what it can cause is bounded by that proof**.
   `/anfrage` can cause one request waiting for a human, nothing else.

## 5. Conformance tests (described)

1. **Wizard lifecycle**: wizard works exactly once (see
   `oaap.core.host` tests 2–4).
2. **Role- and group-filtered launchpad**: a user whose roles do not
   intersect an instance's route roles does not see its tile; a user
   whose roles match but whose groups do not intersect a set
   visibility restriction also does not see it; a `server_admin` sees
   all tiles regardless of visibility (but still only tiles their role
   matches — RFC-0008 gives no role bypass); the gateway still blocks
   direct access regardless of tiles.
3. **Tile targets**: each tile links to the instance's generated URL
   and the app opens through the gateway (login enforced); (0.3.52) a
   caller the root route refuses is linked to the first route their
   roles reach, never to a public one.
4. **User management floorplans**: the user list is read-only with
   navigation to an object page; create/update/set-password work and
   respond with Post/Redirect/Get; identity errors (e.g.
   last-server_admin protection) surface as messages.
5. **User management authorization**: without the `server_admin` role,
   the user-management routes return 403 and the navigation hides the
   entry — holding only `admin` is not sufficient.
6. **Health authorization**: the node's health is reachable for
   `server_admin` and `support`, 403 for everyone else (including a user
   holding only `admin`, and a user holding only `partner`). A tenant's
   health (2.5) is reachable for those two and the tenant's own
   `tenant_admin`; it lists none of another tenant's instances.
7. **Health signal**: stopping an app container (or a core service)
   changes its health row on the next page load; the full-chain
   gateway check fails when the gateway cannot reach identity.
8. **Node values**: the health page shows version, uptime, load,
   memory, and disk of the platform data filesystem.
9. **Offline**: all portal pages render without any request leaving
   the platform (no external fonts, scripts, images).
10. **Instance visibility floorplans**: the instances list is
    read-only with navigation to an object page; setting a group
    restriction and setting it back to "all" both take effect (tile
    and gateway) without requiring `oaap update`.
11. **Instance visibility authorization**: without `server_admin` or
    `tenant_admin`, `/instances` routes return 403 and the navigation
    hides the entry; a `tenant_admin` reaches the list and sees only
    their own tenant's instances, and an instance of another tenant
    answers 404 rather than 403 (`oaap.core.tenant` 2.3 rule 2).
12. **Create is profile-bound**: on a node without the `dev` profile,
    the create entry point is absent AND the route returns 403; after
    the profile is set on the machine, the page appears and creates a
    test instance; the health page shows the profile in both states.
13. **Wizard profile question**: ticking the node-profile box records
    the profile, and the same request without a valid setup token
    records nothing; after the first admin exists, a repeated request
    changes no profile.
14. **Published names**: a node with no published name shows no such
    section and makes **no outside request**; with a published name,
    a name resolving to this node's public address reads "points
    here", one resolving elsewhere is flagged, and one that does not
    resolve is flagged differently; behind an edge node the section
    reports resolution only and states why.
15. **Direct ports**: a node with no granted endpoint shows no such
    section and makes **no outside request**; with a granted endpoint,
    a forwarded and hairpinning port reads "reachable", while a port
    published on the host but not forwarded reads "not confirmed from
    here" — never "broken" (no false red, and above all no false green
    for a published-but-not-forwarded port); a granted UDP endpoint is
    probed by STUN; behind an edge node the section reports "not
    checkable" and states why.
16. **Braked requests**: after the brake has rejected N requests for an
    instance, the health page reports exactly N — including requests
    braked by a different worker process of the throttling service; an
    instance without a `public` route never appears.
17. **Deploy worker visible**: with the queue empty the health page
    reports the worker as healthy; with the worker stopped and a
    request queued long enough, the page reports an alarm that names a
    way back — and it does so **without** asking the host's service
    manager. Then: a burst of portal actions in immediate succession
    (as fast as a user can click) leaves every one of them applied and
    the worker still running.
18. **Tiles follow the app class**: an instance of a `service` app
    appears on no launchpad, including the `server_admin`'s, while the
    instance page still lists it and states why; switching that
    instance's tile to `on` makes it appear and back to `auto` makes it
    disappear again, without `oaap update`. On a node where this hides
    something, the launchpad tells a `server_admin` how many and where
    to look.
19. **The generated address carries the tenant label**: on a node with
    a second tenant, that tenant's instance is shown and linked as
    `<instance>.<label>.<node>` on the object page, on the launchpad
    tile and in the deploy log, and the name matches the site the
    gateway actually wrote — compare the two, do not assert a
    string. An instance of the default tenant keeps `<instance>.<node>`.
    An instance naming a tenant the node does not have gets no
    automatic address at all.
20. **Store authorization**: a `tenant_admin` reaches the catalogue and
    an app's object page and can install from them, and the new
    instance lands in their tenant; the sources page and every source
    change answers 403 for them and the button is not rendered; an app
    installed in another tenant does not read as "installed"; and
    installing under a name that tenant does not hold is refused as
    **taken**, without naming the tenant that holds it.
21. **Launchpad grouping is display only (RFC-0036 D2)**: two visible
    instances whose manifests declare the same `launchpad.group` render
    under one shared heading; an instance with no group renders in the
    unlabelled section, byte-for-byte where it would have rendered
    before this field existed; role and group filtering (test 2) are
    unchanged by grouping — a tile a caller may not see is absent from
    every section, not just its own.
22. **The configuration card says what saving does (0.3.15)**: with
    three declared keys (a generatable secret, a multiline secret, a
    plain value), each renders in its own block with label, key/hints and
    field in that order and nothing of another key inside; the sentence
    that saving restarts the app stands directly above the save button;
    the first submit button of the form is a plain save, never *generate*;
    saving a changed value reports a restart, saving an unchanged one
    reports *no change* and the container's start time is unchanged.
    **And the values are the real ones:** on a node whose instance data
    lives in the tenant tree, the card shows each non-secret value exactly
    as stored and each set secret as *set*; changing one field and saving
    changes that key alone — every other key, including the ones shown,
    keeps its stored value byte for byte. With the host's view removed,
    the card says the values are unknown and offers no save, and a save
    request sent anyway is refused without writing.
24. **Neustart-Schutz (0.3.28, RFC-0069 stage 5)**: the card renders
    for an unprotected instance a protect form with a required reason
    and a date bounded by today and today + 30, no release; for a
    protected one its end and reason, extend and release; for an
    overridden one the sentence that it does not hold; the page's door
    queues `care`/`protect` with reason and end and nothing else, no
    role and no tenant, and queues nothing without a reason, on an end
    that is not a day, on an unknown op or on a foreign origin
    (`test_care_portal.py`).
23. **Instance diagnostics (RFC-0038, 0.3.16)**: with the host's state
    view present, the object page names each service's state and start
    time and needs no activation for it; with the view removed it says
    the state is **unknown** and never "not running". A container with
    three restarts that started two minutes ago produces the
    restart-loop finding **above the tabs**; the same count on a
    container that started hours ago produces none. Opening a window
    with a duration that was not offered is refused **by the host**, not
    only by the form. While no window is open, the instance's generated
    gateway sites contain **no** per-instance log and a snapshot request
    is refused. With a window open, a request through the gateway
    carrying a query string, an `Authorization` header, a `Cookie` and an
    `Origin` appears in the view with the path **without** its query, the
    credential as a yes, the origin, and neither secret's value anywhere
    in the file; the instance's log appears as lines. Closing the window
    removes the log from the gateway sites, reloads the gateway, deletes
    both the collected requests and the snapshot, and writes
    `diagnose.closed`; an expired window reads as closed on the page at
    once and is closed at the gateway by the sweep, with
    `diagnose.expired`. A restart changes the container's start time,
    leaves data, address, version and configuration untouched, writes
    `instance.restarted`, and is refused with a message while a
    deployment of that instance is in flight. The restart button is not
    in the page's last section, which continues to hold exactly the
    operations confirmed by typing the instance name.

## 6. Dependencies

`oaap.core.gateway`, `oaap.core.identity`; reads the instance registry
of `oaap.apps.runtime`.

## 7. Maturity

`draft` — v0.2 specifies launchpad, user management, and health as
implemented by the reference (2026-08-04); v0.3.0 moves
platform-level management from `admin` to `server_admin` and adds
instance visibility (2.4), per RFC-0007/RFC-0008 (2026-08-07). Open:
appearance configuration, landscape health, settings/studio areas.

## German summary / Deutsche Zusammenfassung (v0.3.0)

**server_admin statt admin:** Benutzerverwaltung, Store und (neu)
Instanzen-Sichtbarkeit erfordern jetzt `server_admin` statt `admin`
(RFC-0008) — reine App-Rolle `admin` reicht dafür nicht mehr.
Gesundheit ebenso (`server_admin`/`support` — bis RFC-0039 stand dort
`partner`).

**Neue Seite „Instanzen" (2.4, RFC-0007):** Listenbericht aller
installierten Instanzen mit Objektseite je Instanz — „Alle sichtbar"
oder „Nur für Gruppen: ...". Da die Registry im Portal-Container
nur lesbar eingebunden ist, läuft das Speichern wie die
Ein-Klick-Installation über den Host-Worker, nie direkt.

**Launchpad:** zeigt Kacheln jetzt zusätzlich gruppengefiltert;
`server_admin` sieht immer alles, `admin` hat dabei **keinen**
Sonderstatus mehr (die alte, nur im Portal wirksame
„admin sieht alles"-Ausnahme entfiel — sie konnte eine Kachel zeigen,
die beim Klick trotzdem 403 lieferte).

## Deutsche Zusammenfassung (v0.3.1)

**Konfiguration auf der Instanz-Objektseite (2.4):** Dieselbe Seite
zeigt jetzt zusätzlich die Konfigurationswerte, die die App in ihrem
Manifest anmeldet. Vertrauliche Werte werden nie zurückgezeigt — das
Feld meldet nur „gesetzt" oder „noch nicht gesetzt", und wer es leer
lässt, behält den gespeicherten Wert. Gespeichert wird über denselben
Host-Worker wie die Sichtbarkeit, weil dafür der App-Container neu
erzeugt werden muss. Nur für `server_admin`.

**Kachel-Ziele (2.2), Fehlerbehebung:** Das Portal entschied bisher
anhand von „ist der aufgerufene Name genau der externe Knotenname?",
ob eine Kachel auf die öffentliche Adresse oder auf den LAN-Port
zeigt. Wer die Plattform unter irgendeinem anderen öffentlichen Namen
betrat (eigene Instanz-Adresse nach RFC-0009, ein CNAME des
Betreibers), bekam LAN-Port-Adressen — von außen tot, weil nur 80/443
weitergeleitet werden. Jetzt wird die umgekehrte Frage gestellt: Sieht
der Name nach einer LAN-Adresse aus (IP oder einteiliger Name)? Nur
dann Port-Adressen, sonst öffentliche — bevorzugt die eigene Adresse
der Instanz.

## Deutsche Zusammenfassung (v0.3.3)

**Die Instanz-Objektseite ist jetzt der Ort, an dem eine App in Betrieb
genommen und wieder abgeräumt wird** — ohne Kommandozeile: eigene öffentliche Adresse,
Drosselung öffentlicher Routen (nur sichtbar, wenn die App überhaupt
eine öffentliche Route hat) und **Deploy-Token** für Test-Instanzen.

Zwei Regeln beim Token sind wichtig: Das Portal **erzeugt** das Token
selbst und gibt der Serverseite nur dessen Prüfsumme — der lesbare Wert
landet damit nirgends auf der Platte. Und er wird **direkt in der
Antwort** angezeigt, bewusst nicht über eine Weiterleitung: Die müsste
den Wert in eine Adresse schreiben, und das Gateway protokolliert
Adressen vollständig.

**Entfernen** ist der einzige zerstörerische Handgriff und deshalb
anders gebaut: Der Instanzname muss **eingetippt** werden, „Daten
behalten" ist vorausgewählt, und die Serverseite prüft den eingetippten
Namen ein zweites Mal gegen die Instanz, die sie gerade abräumen soll.

## Deutsche Zusammenfassung (v0.3.5)

**Anlegen im Portal — aber nur dort, wo es hingehört.** Auf einem
Knoten mit Profil `dev` (RFC-0011) steht in der Instanzen-Liste jetzt
„Test-Instanz anlegen": entweder eine App aus den eingerichteten
Store-Quellen oder ein Git-Repository, das noch in keiner Liste steht.
Auf jedem anderen Knoten fehlt der Knopf — und die Adresse antwortet
dort auch dann mit einer Absage, wenn man sie direkt aufruft. Der
fehlende Knopf ist nie der Schutz, sondern nur die Höflichkeit.

**Die Gesundheitsseite nennt das Profil.** Damit erklärt sich ein
Knoten selbst, statt sich still anders zu verhalten als seine
Nachbarmaschine — inklusive Hinweis, wo man es ändert.

**Der Einrichtungsassistent fragt einmal, wofür der Knoten da ist.**
Das ist die einzige Stelle, an der das Portal ein Profil schreibt;
autorisiert durch das Setup-Token, und danach nie wieder. Kann der
Assistent das Profil nicht setzen, legt er auch keinen Administrator an
und sagt es — halb eingerichtet wäre schlimmer als noch einmal
abschicken.

## Deutsche Zusammenfassung (v0.3.6)

Zwei neue Abschnitte auf der Gesundheitsseite, beide aus Deinen
Abnahmen vom 8.8.

**„Veröffentlichte Namen" (RFC-0009).** Für jeden Namen, den dieser
Knoten nach außen gibt — seinen eigenen und den jeder Instanz mit
eigener Adresse — steht dort, ob er noch hierher zeigt. Das ist der
DuckDNS-Fall: Der Knoten war tagelang nicht erreichbar und nichts hat
es gesagt.

Der Preis ist benannt statt versteckt: Um zu vergleichen, muss der
Knoten **eine fremde Stelle nach seiner eigenen öffentlichen Adresse
fragen**. Deshalb drei Regeln — es passiert **nur, wenn der Knoten
überhaupt einen Namen veröffentlicht** (ein reiner LAN-Knoten fragt
niemanden), die Seite **nennt den Dienst**, den sie gefragt hat, und
sie sagt, wann zuletzt geprüft wurde. Hinter einem Edge-Knoten zeigen
die Namen auf dessen öffentliche Adresse, die von hier aus nicht
feststellbar ist; dann steht dort nur, ob die Namen auflösen — und
warum nicht mehr gesagt werden kann.

*Nachtrag 0.3.11:* Der Wächter fragt jetzt **IPv4 und IPv6**. „Löst
nicht auf" gilt nur noch, wenn weder ein A- noch ein AAAA-Eintrag
antwortet. Ein Name, der von innen nur IPv6 liefert — genau Dein
`bdt-hub-test.joomp.de` hinter dem Fritzbox-Rebind-Schutz — wird nicht
länger fälschlich als „löst nicht auf" oder gar „zeigt woanders hin"
angezeigt, sondern ehrlich als „Nur IPv6 (nicht vergleichbar)", weil
die öffentliche Adresse heute als IPv4 ermittelt wird.

**„Direkte Ports" (RFC-0015).** Der Zwilling der „Veröffentlichten
Namen" und teilt sich mit ihnen die Mechanik: Der Namens-Wächter fragt
„zeigt der Name noch hierher?", dieser fragt „erreicht der Port noch
hierher?". Für jede freigegebene Direkt-Port-Freigabe steht dort, ob
der Port an der öffentlichen Adresse dieses Knotens tatsächlich
antwortet — sonst ist eine vergessene Router-Freigabe von einer kaputten
App nicht zu unterscheiden. Dieselben Fremdstellen-Regeln gelten (nur
bei freigegebenem Port, nennt den Dienst für die öffentliche Adresse,
darf gecacht werden, hinter einem Edge „nicht prüfbar"). Zwei Grenzen
stehen offen auf der Seite: **Stufe 1 ist ein Selbsttest vom Knoten** —
ein Router ohne Hairpin lässt eine funktionierende Freigabe von hier aus
stumm erscheinen, deshalb ist ein Fehlschlag nie ein rotes „kaputt",
sondern ein graues „von hier nicht bestätigt"; nur ein **Erfolg** wird
behauptet, weil er nicht zu fälschen ist. Der Reflektor von außen
(Stufe 2) nimmt diese Grenze weg. **UDP** lässt sich mit einem bloßen
Paket nicht bestätigen; geprüft wird per STUN-Anfrage, die jeder
WebRTC-Medienserver beantwortet — echter Beweis für genau die Endpunkte,
die UDP trägt.

**„Gebremste Anfragen" (RFC-0010).** Je Instanz mit öffentlicher Route:
wie oft die Mengenbremse in den letzten 24 Stunden abgewiesen hat.
Sonst hinterlässt ein 429 nur eine Zeile in einem Log, das niemand
liest. Die Zahl **muss über alle Worker-Prozesse vollständig sein** —
eine, die stillschweigend unterschlägt, was ein anderer Worker gezählt
hat, ist schlimmer als gar keine. Die Warnschwelle bleibt wie
entschieden zurückgestellt, bis der Zähler Erfahrungswerte liefert.
**Seit 0.3.46 (RFC-0083 Stufe 1)** steht daneben **wer und wann**: wie viele
Adressen (gezählt über einen verschlüsselten 8-Zeichen-Fingerabdruck, höchstens
50 je Stunde — „50+“; eine Adresse wird nie gespeichert) und in wie vielen
Minuten, mit der Spitze. „2312 · 1 Adresse · in 1 Minute“ heißt Scanner, nicht
Überlast.

## Deutsche Zusammenfassung (2.6 Store, v0.3.7)

Der Store ist jetzt ein **Katalog über alle Quellen** statt einer
Aneinanderreihung von Listen — mit Quelle und Vertrauensklasse an
**jedem** Eintrag. Der Grund ist nicht Geschmack: Führen zwei Listen
dieselbe App-Kennung, kann ohnehin nur eine installiert werden. Beide
nebeneinander zu zeigen, böte eine Wahl an, die der Server hinterher
überstimmt. Stattdessen steht auf der Objektseite, welche anderen Listen
dieselbe App führen.

**Gefiltert wird** nach Kategorie, Art, Zielgruppe, Reifegrad, Status,
Vertrauen, Quelle, Lizenz, installiert und Knoten-Profil; **gesucht**
zusätzlich über Hashtags und Texte. Drei Voreinstellungen, jede mit
einem Klick umkehrbar: Apps, die ein Profil erwarten, das dieser Knoten
nicht hat, sind **ausgefiltert, nicht versteckt**; archivierte ebenso;
**„nur für Experten" wird NICHT ausgefiltert** — es wird gekennzeichnet
und kostet eine Bestätigung. Es zu verstecken hieße, aus einem Hinweis
durch die Hintertür eine Sperre zu machen.

Zwei Dinge, die leicht übersehen werden und deshalb normativ sind: Ein
**unbekannter Vokabular-Wert** darf nicht verschwinden und erst recht
nicht zur Ablehnung führen — er wird unverändert gezeigt und unter
„Sonstiges" einsortiert, sonst strandet jede Erweiterung genau die
Knoten, die noch nicht aktualisiert sind. Und **Bilder werden nur aus
der Liste selbst geladen**: Ein Eintrag mit fremder Bild-URL verliert
das Bild, statt dass jeder Knoten beim Öffnen der Store-Seite Server
kontaktiert, die niemand ausgewählt hat.

Die **Objektseite** ist der Grund, warum das Listenformat überhaupt
Darstellungsfelder trägt — ohne sie wären sie Dekoration. Sie zeigt
Symbol, Kurz- und Langtext, Bilder, Version mit Release-Datum, Links,
Lizenz, Rollen, Kategorien, Hashtags und die Fakten vor der
Installation: aus welcher Quelle, in welcher Klasse, welche anderen
Listen dieselbe App führen, und ob das Paket festgelegt ist. Das
„neu"-Abzeichen wird aus dem Release-Datum **berechnet**, nie
gespeichert.

**Quellenverwaltung im Portal** (damit ist Schritt 4 aus
`portal-statt-cli.md` erledigt): hinzufügen, umbenennen, an- und
ausschalten, entfernen, Vertrauensklasse setzen. „Von uns" bleibt dem
vorbehalten, was die Installation mitbringt; eine Quelle auf „geprüft"
zu heben, sagt ausdrücklich, was das kostet — von dort wird künftig
**ohne Bestätigung** installiert. Jede Änderung geht über die
privilegierte Server-Seite, die alles noch einmal prüft: Das Portal hat
die Registry nur lesend eingehängt, und der Spool ist Daten, kein
Vertrauen. Dass die Quellenverwaltung überhaupt ins Portal darf —
anders als das Knoten-Profil, das auf der Maschine blieb — liegt daran,
dass eine Quelle hinzuzufügen sichtbar und umkehrbar ist und für sich
genommen nichts installiert.

**Nachtrag 0.3.8 — der Deploy-Worker gehört auf die Gesundheitsseite.**
Bei der Abnahme auf `oaap-test` (2026-08-09) hat eine schnelle Folge von
Portal-Aktionen den Warteschlangen-Wächter des Wirts stillgelegt. Der
Knoten sah danach in jeder Ansicht gesund aus, nahm weiter Anweisungen
entgegen — und führte keine davon aus. Genau das darf nicht unsichtbar
sein: Jede Änderung, die das Portal am Knoten vornimmt, läuft über diese
Warteschlange. Die Seite meldet den Zustand deshalb **am Symptom**
(Anfragen, die länger warten, als irgendeine von ihnen dauert) statt am
Zustand eines bestimmten Mechanismus — der Portal-Container kann den
Dienstverwalter des Wirts ohnehin nicht fragen, und die Symptom-Prüfung
erwischt auch einen Wirt ohne Dienstverwalter oder einen Worker, der bei
jeder Anfrage abstürzt. Eine Meldung nennt immer einen Weg zurück.

## Nachtrag 0.3.9 — nicht jede Instanz gehört aufs Launchpad

Bisher bekam jede installierte Instanz eine Kachel. Bei einer App ohne
Bedienoberfläche — einer reinen Maschinenschnittstelle wie dem bdt-hub
oder Ollama — führt diese Kachel auf eine Seite, die kein Mensch sehen
will. Künftig entscheidet die **Anwendungsklasse** aus dem App-Manifest
(`oaap.apps.runtime` 2.10): `service` heißt keine Kachel, `frontend`
oder gar keine Angabe heißt Kachel wie bisher. Wer es anders will,
stellt es je Instanz um.

**Der Teil, der leicht übersehen wird:** Ein Launchpad, das nichts
zeigt, sieht aus wie ein kaputtes Launchpad. Auf einem Knoten, der nur
Hintergrunddienste betreibt, wäre die Seite künftig leer, und niemand
könnte sehen, ob die Apps fehlen oder nur die Kacheln. Deshalb sagt das
Portal einem `server_admin` an dieser Stelle, wie viele Instanzen keine
Kachel haben und wo er das ändert. Für alle anderen bleibt die Seite
still — sie sollen nichts vermissen, was sie ohnehin nicht bedienen.

**Verstecken ist keine Zugriffskontrolle**, hier so wenig wie beim
Rollen- und Gruppenfilter: Die Instanz behält Route, Rollen und URL,
und das Gateway prüft weiter. Wer eine App wirklich vor jemandem
verbergen will, nimmt Sichtbarkeitsgruppen (RFC-0007).

## Nachtrag 0.3.12 — der Store für den Mandanten, und der Name, der wirklich antwortet

Zwei Dinge, die beide erst mit dem zweiten Mandanten sichtbar wurden.

**Der Store war für den Kunden zu.** RFC-0022 §4 gibt einem
`tenant_admin` ausdrücklich das Recht, Instanzen seines Mandanten zu
installieren und zu entfernen. Der Katalog verlangte aber `server_admin`
— der Kunde bekam 403 und sah keine einzige App, die er hätte
installieren können. Das Recht stand auf dem Papier und war nicht
ausübbar. Katalog, App-Seite und Installieren sind jetzt für beide
offen; installiert wird immer im **eigenen** Mandanten, weil der Knoten
den handelnden Mandanten aus dem Benutzerdatensatz ableitet und nie aus
der Anfrage.

**Die Quellenliste bleibt beim Betreiber.** Woher Pakete kommen dürfen,
ist eine Entscheidung über den Knoten, nicht über einen Mandanten. Wer
eine Quelle eintragen könnte, könnte alles installieren. Zwei Rechte,
zwei Wächter — und die Prüfung achtet darauf, dass keine neu ergänzte
Route zwischen ihnen durchfällt.

**Der zweite Punkt ist eine falsche Adresse gewesen.** Das Gateway
veröffentlicht die Instanz eines Mandanten unter
`<instanz>.<kürzel>.<knoten>`. Das Portal rechnete an drei Stellen
weiter `<instanz>.<knoten>` — die Launchpad-Kachel verlinkte damit auf
einen Namen, der auf den Auffang-Eintrag des Knotens zeigt, und die
Objektseite zeigte eine Adresse zum Abschreiben, die nirgends antwortet.
Auffällig ist daran nicht die Formel, sondern dass es **drei Kopien**
davon gab: Die Regel liegt jetzt an einer Stelle, und die Prüfung
vergleicht sie mit dem Namen, den `appctl` tatsächlich in die
Gateway-Datei schreibt. Zwei Rechenwege, eine Antwort — weichen sie
voneinander ab, ist genau dieser Fehler wieder da.

**Eine Instanz, deren Mandant auf diesem Knoten unbekannt ist, bekommt
gar keine automatische Adresse.** Das ist dieselbe Richtung, in die das
Gateway ausfällt: lieber kein Name als die App eines Kunden unter dem
Namen des Betreibers.

## Nachtrag 0.3.13 — Teil B des Design-Kontrakts: Gruppierung ja, Einbetten und Mandanten-Editor bewusst noch nicht

RFC-0035 (Teil A, Farben/Typografie) ließ Navigation, Sichtbarkeit je
Gruppe und Erweiterungen für Teil B offen. Sichtbarkeit je Gruppe war
bei genauerem Hinsehen längst gelöst (RFC-0007, 2.4) — RFC-0036 musste
davon nur noch die tatsächlich offenen Stücke entscheiden: wie eine
Kachel sich öffnet, wie Kacheln gruppiert werden, was ein Nutzer an
sich selbst ändern darf, und wie weit ein App-übergreifendes
Erweiterungskonzept jetzt schon gehen soll.

**Einbetten bleibt Nicht-Ziel, aber der Name ist reserviert.** Jede
Kachel öffnet weiterhin als eigene Seite in einem neuen Tab — ein
eingebettetes Launchpad (echtes Fiori-Muster) würde RFC-0016s
Netz-Trennung aufweichen, ohne dass ein konkreter Bedarf das heute
verlangt. Damit eine spätere Ausbaustufe keinen Bruch am Manifest
braucht, reserviert `launchpad.embeddable` (`oaap.apps.runtime` 2.16)
schon jetzt den Namen — liest niemand, tut nichts.

**Gruppierung ist die einzige Erweiterung, die jetzt schon etwas tut.**
`launchpad.group` im Manifest ist ein Entwickler-Vorschlag für eine
Abschnittsüberschrift, keine Mandanten- oder Betreiber-Entscheidung —
Jörgs größere Idee eines Tenant-Design-Editors (Kacheln selbst
umsortieren, umbenennen, per Drag&Drop zuordnen) bleibt bewusst
zurückgestellt, aus demselben Grund, den RFC-0035 D3 für ein
Mandanten-Farbschema schon einmal gab: erst der schmale, sofort
nützliche Schritt, der später erweitert werden kann, ohne etwas
wegzuwerfen.

**Self-Service wächst um genau ein Feld.** Ein Nutzer kann jetzt auch
seinen Anzeigenamen selbst ändern (`/auth/profile`,
`oaap.core.identity` 2.4) — das einzige Feld am eigenen Datensatz ohne
Sicherheitsrelevanz. Rollen, Gruppen, Mandant, Benutzername und
Aktiv-Status bleiben unverändert Admin-Sache.

**Das Erweiterungskonzept bleibt Richtung, nicht Code.** Wie eine App
dem Portal künftig etwas anbieten könnte (z. B. ein leichter Link statt
einer vollen Kachel) ist in RFC-0036 selbst nur benannt, nicht
gebaut — dieselbe Zurückhaltung wie beim Einbetten, aus demselben
Grund: kein konkreter Anwendungsfall verlangt es noch.

## Deutsche Zusammenfassung (Nachtrag 0.3.14 — das Ereignis-Relais)

RFC-0032 hat entschieden: Holt niemand die Ereignisse des Zwillings ab,
**wächst der Ausgang, nichts geht verloren — und das Portal sagt es.**
Auf einem Knoten mit Profil `store` steht deshalb unter „Kernservices"
eine neue Zeile **Ereignis-Relais**.

Geurteilt wird wie beim Deploy-Worker **am Symptom**: Wie viele
Ereignisse warten, und wie lange hat sich das Relais nicht gemeldet?
Das Alter misst die Datenbank, nicht das Portal — eine abweichende Uhr
kann ein lebendes Relais nicht tot aussehen lassen.

- **Kein Profil `broker`, Ereignisse warten:** Warnung — niemand holt
  sie ab, verloren geht nichts, und wie man das Profil setzt.
- **Relais meldet sich mehrere Minuten nicht, Ereignisse warten:**
  „Steht", mit dem Befehl für die Logs und dem Weg zurück.
- **Relais meldet einen Fehler, Ereignisse warten:** „Steht", mit dem
  Fehlertext.
- **Sonst:** „Arbeitet" (mit Anzahl) oder „Gesund".

Die Zeile steht nur auf der Gesundheitsseite; das Flotten-Statusdokument
bleibt unverändert.

## Deutsche Zusammenfassung (Nachtrag 0.3.15 — die Konfigurationskarte sagt, was Speichern tut)

Anlass war Jörgs Befund vom 15.09. bei einer Fehlersuche: Auf der
Konfigurationsseite kam man durcheinander, und dass Speichern die App
neu startet, war nicht klar. Beides lag an der Anordnung:

- Die Erklärzeile eines Werts (technischer Name, „vertraulich") stand
  **unter** seinem Feld und damit direkt über dem Namen des nächsten.
  Sie las sich wie dessen Überschrift.
- Der Neustart stand als grauer Satz unter allen Feldern.

**Jetzt verbindlich (§2.4):**

- **Ein Block je Wert** in der Reihenfolge Name, Erklärung, Feld.
- Der **Neustart-Hinweis steht am Speichern-Knopf**, und der Knopf heißt
  „Speichern und App neu starten". Nur ein geänderter Wert startet neu.
- Die **Rückmeldung** unterscheidet „gespeichert, App neu gestartet" von
  „keine Änderung, App läuft unverändert weiter".
- **Enter speichert.** Vorher löste Enter den ersten Knopf im Formular
  aus, und das konnte „Wert erzeugen" sein.

**Und ein ernster Fund dabei, jetzt ebenfalls verbindlich:** Seit dem
Umzug der Instanzdaten in den Mandantenbaum (RFC-0026) las die
Referenz die Werte an einem Ort, den es nicht mehr gab. Die Karte zeigte
jeden nicht-vertraulichen Wert **leer**, und jedes Speichern schrieb die
leeren Felder zurück. Jeder Wert, den man nicht neu eintippte, war danach
gelöscht. Auf oaapx01 ist das am 15.09. an einer Kunden-Testinstanz
passiert, am 05. und 09.09. an `aipc-test`.

- Die Karte zeigt die **echten** Werte. Der Knoten liefert sie dem Portal
  als Ansicht: nicht-vertrauliche Werte und bei jedem Schlüssel nur, **ob**
  er gesetzt ist, nie ein Geheimnis.
- Fehlt diese Ansicht, **sagt die Karte das und bietet kein Speichern
  an**.
- Speichern schickt **nur die Felder, die sich gegenüber der Anzeige
  geändert haben**. Eine falsche Anzeige kann damit nie wieder einen Wert
  löschen, den niemand angefasst hat.

Neuer Konformitätstest 22 prüft das alles.

## Deutsche Zusammenfassung (Nachtrag 0.3.16 — Instanz-Diagnose)

Anlass war derselbe Tag wie bei 0.3.15: Jörg suchte einen CORS-Fehler und
hatte im Portal nichts als „läuft" oder „läuft nicht". Warum eine App
abstürzt, stand in `docker logs` auf der Maschine; ob die Anfrage des
Browsers überhaupt ankam, stand nirgends. RFC-0038 beantwortet das in
drei Stufen, und **die Reihenfolge nach Empfindlichkeit ist die ganze
Gestaltung** — ein Zustand ist eine Tatsache über einen Container, ein
Log ist alles, was die App zu schreiben beschlossen hat.

**Zustand, immer sichtbar (D1).** Je Container: läuft oder nicht, seit
wann, wie oft neu gestartet, letzter Exit-Code, wegen Speichermangel
beendet, und die Selbstauskunft eines erklärten Gesundheitschecks. Keine
Freischaltung, kein Protokolleintrag. Drei Dinge sind verbindlich:

- Das Portal spricht **nicht** mit der Container-Laufzeit. Der Knoten
  schreibt die Tatsachen als Ansicht daneben — dasselbe Muster wie bei
  der Konfigurationskarte — und erneuert sie über einen Timer, nicht nur
  beim Speichern: Container-Zustand ändert sich von selbst.
- **Fehlt diese Ansicht, heißt es „unbekannt" — nie „läuft nicht".**
- Ein Neustartzähler über null an einem Container, der vor weniger als
  zehn Minuten gestartet ist, ist der Befund „die App startet vermutlich
  immer wieder neu" — als Satz, **über den Reitern**, mit Verweis auf das
  Diagnose-Fenster. Ein Container in der Schleife darf nicht in einem
  Reiter liegen, den niemand öffnet.

**Das Diagnose-Fenster (D2).** Ausdrücklich geöffnet, je Instanz, für
**15, 30 oder 60 Minuten** (Vorgabe 30), durch `server_admin` oder den
`tenant_admin` dieser Instanz. Vorzeitig schließbar, **nicht
verlängerbar** — erneutes Öffnen ist ein neuer Vorgang. Solange es offen
ist, zeigt die Seite die letzten Log-Zeilen jedes Containers und die
Sicht des Gateways. Dazu gehört: der Warnsatz über beidem („Logs können
vertrauliche Daten enthalten, die die App selbst schreibt"), Öffnen,
Schließen und Ablaufen im **Mandantenprotokoll** — die Inhalte nie —, und
beim Schließen wird **gelöscht**, was gesammelt wurde. Ein abgelaufenes
Fenster gilt **sofort** als zu, auch bevor der Sweep gelaufen ist: Die
Zeitgrenze ist die Zusage.

**Die Gateway-Sicht (D3).** Je Anfrage: Zeit, Methode, Pfad **ohne
Query**, Status, Dauer, **ob** ein Nachweis dabei war (ja/nein, nie sein
Wert), die Herkunft und wer geantwortet hat — App, Rollenprüfung,
Anmeldeumleitung, Bremse oder eine durchgereichte Vorab-Anfrage. Von den
Kopfzeilen nur die CORS-Kopfzeilen hin und zurück; was gar nicht
geschrieben werden darf, steht in `oaap.core.gateway`. Die Seite darf
**eine** Zeile Deutung hinzufügen, wo das Muster eindeutig ist — und nur
dort: Eine Seite, die zu raten anfängt, schickt jemanden in die nächste
falsche Richtung, und genau davon handelt dieses RFC. Der Leser im Portal
ist außerdem eine **Erlaubnisliste**: Das Gateway löscht, was nicht
geschrieben werden darf, und das Portal lässt zusätzlich nur zu, was es
kennt — zwei Schichten mit umgekehrter Logik.

**Neustart (D4).** Ein Knopf, der die Container **neu erzeugt** — genau
der Vorgang, den das Speichern der Konfiguration ohnehin ausführt, nicht
`docker restart`. Mit der Folge am Knopf („einige Sekunden nicht
erreichbar; Daten, Adresse, Version und Konfiguration bleiben"),
abgelehnt solange ein Deployment dieser Instanz läuft, und mit
Protokolleintrag.

**Eine bewusste Abweichung von der Skizze in RFC-0038:** Der Knopf steht
**nicht** im letzten Reiter („Verwaltung"), sondern bei der Diagnose. Im
letzten Reiter liegt ausschließlich Unwiderrufliches, jedes mit dem
heutigen Namen der Instanz zu bestätigen (Design-Guidelines 6.2.2, von
einem Konformitätstest festgehalten). Ein Neustart lässt nichts zurück,
was er nicht wiederherstellt — und er gehört dorthin, wo der steht, der
gerade einen Fehler sucht.

Neuer Konformitätstest 23 prüft all das, einschließlich der beiden
Verwechslungen, die es nicht geben darf: „unbekannt" gegen „läuft nicht",
und „abgelaufen" gegen „noch offen".

## Deutsche Zusammenfassung (Nachtrag 0.3.17 — die Kohorten-Seite)

Das Portal hat jetzt eine **Seite für Kohorten**, vorerst nur zum
Ansehen. `Kohorten` im Menü (nur wenn es welche gibt) führt zu einer
Liste mit Zustand, Plätzen und Enddatum; ein Klick zeigt die Termine
(Ende, Benutzer deaktiviert, Benutzer gelöscht — jeweils mit Datum und
Tagen bis dahin) und jeden Platz mit Benutzer, Instanzen, Zustand und
Adresse. Ein Platz, der wartet oder abgelehnt wurde, fällt mit einem
Satz auf.

Die Seite **ändert nichts**: sie liest dieselbe Datei wie die
Verwaltungs-API und sagt, dass man über die API oder `oaap cohort`
verlängert, anhält oder entfernt. Das Handout steht nie hier. Wer sie
sehen darf, ist wie bei der API: der `tenant_admin` im eigenen Mandanten,
der `server_admin` am Mandantenort; eine fremde Kohorte ist 404. Fehlt die
Datei, ist die Liste leer statt kaputt.

## Deutsche Zusammenfassung (Nachtrag 0.3.18 — Schaltflächen auf der Kohorten-Seite)

Die Seite einer Kohorte hat jetzt **Anhalten** (bei einer angehaltenen
Kohorte **Starten**) und **Verlängern bis <Datum>**. Die Schaltflächen
tun dasselbe wie die API: sie geben den Auftrag über denselben Spool an
den Knoten, der jede Regel noch einmal prüft; die Seite entscheidet nur,
wer fragen darf. Anlegen, Entfernen, Platz zurücksetzen und das Handout
bleiben bei der API und `oaap cohort`.

Nach dem Klick zeigt die Seite den Auftrag: wartet, läuft (sie lädt sich
alle drei Sekunden neu), dann die Meldung des Knotens — eine Ablehnung,
etwa ein früheres Enddatum, steht als Fehler da, in den Worten des
Knotens. Ein Auftrag eines anderen Mandanten zeigt sein Ergebnis nie.
Ein `POST` von einer fremden Herkunft wird abgewiesen, ein Datum, das
keins ist, kommt gar nicht erst in den Spool.

## Deutsche Zusammenfassung (Nachtrag 0.3.19 — Anlegen und Zurücksetzen auf der Kohorten-Seite)

Auf der Liste gibt es **Kohorte anlegen**: eine Vorlage als ZIP hochladen,
die Seite zeigt den Auftrag (wartet, läuft, fertig). Ist er fertig, gibt es
**einmalig** die Zugangsdaten als ZIP — für den, der den Auftrag gestartet
hat — mit einem Passwort Deiner Wahl (mindestens acht Zeichen, sonst ein
offenes ZIP, das als solches gekennzeichnet ist). Auf der Seite der Kohorte
hat jeder Platz **Zurücksetzen**: mit Bestätigung, und „Dateien behalten“
ist vorgewählt; ohne es gehen die Dateien des Teilnehmers verloren, und die
Seite sagt das dort.

Alles läuft über dieselbe Prüfung wie die API (gemeinsamer Code, derselbe
Spool, der Knoten prüft jede Regel erneut). Ein zu kurzes Passwort wird
abgewiesen, **bevor** das Handout verbraucht wird; eine fremde Seite, die
einen Aufruf einschleusen will (`Origin`/`Sec-Fetch-Site`), bekommt 403.
Entfernen bleibt bei der API und `oaap cohort`.

## Deutsche Zusammenfassung (Nachtrag 0.3.20 — Kohorte entfernen auf der Seite)

Auf der Seite einer Kohorte gibt es jetzt **Kohorte entfernen**. Man tippt
zur Bestätigung den **Namen der Kohorte** ein (so wie die API es verlangt;
ein falscher Name löst nichts aus) und hat zwei Haken, beide **aus**:
„Speicher der Instanzen mit löschen“ (ohne Haken bleibt er liegen, und ihn
später zu löschen kann nur der Betreiber des Knotens) und „Benutzer mit
löschen“ (ohne Haken bleiben sie, ihre Termine gelten weiter). Die Seite
sagt vor dem Klick, was jeder Haken tut.

Der Auftrag läuft auf dem Knoten; die Liste zeigt die Meldung des Knotens
(ohne Link zu der entfernten Kohorte), eine Ablehnung steht als Fehler da.
Einen einzelnen Platz zu entfernen bleibt bei der API und `oaap cohort`.

## Deutsche Zusammenfassung (Nachtrag 0.3.21 — einen Platz entfernen auf der Seite)

In der Zeile jedes Platzes gibt es **Platz entfernen** (zugeklappt, bis
man es öffnet). Dieselben zwei Haken wie bei der Kohorte, beide aus
(Speicher mitlöschen, Benutzer mitlöschen). Zur Bestätigung tippt man
`<Kohorte>-<Platz>` ein, also **nicht** den Namen der Kohorte — so entfernt
niemand aus Gewohnheit einen Platz. Die Meldung ist ein Satz; **wenn
Identity einen Benutzer nicht löschen wollte, steht das in der Meldung**
und verschwindet nicht hinter einem „fertig“. Das gilt jetzt auch beim
Entfernen einer ganzen Kohorte. Plätze hinzufügen bleibt bei der API und
`oaap cohort`.

## Deutsche Zusammenfassung (Nachtrag 0.3.22 — einen Platz hinzufügen auf der Seite)

Auf der Seite der Kohorte gibt es **Platz hinzufügen**: ein Feld für den
Namen des Teilnehmers (frei lassen, dann wird die nächste Nummer genommen)
und ein Knopf. Der Knoten legt einen Benutzer und die Instanzen aus der
Vorlage an; die Meldung nennt den neuen Platz. Die **Zugangsdaten dieses
einen Teilnehmers** gibt es einmalig auf derselben Seite, wie beim
Anlegen der Kohorte — für den, der den Auftrag gestartet hat, mit
Passwort Deiner Wahl oder als offenes ZIP, das als solches gekennzeichnet
ist.

Damit ist alles, was die Verwaltungs-API für Kohorten kann, auch auf der
Seite — bis auf benannte Geheimnisse und eigene Quellen, die dem
Betreiber vorbehalten bleiben.

## Deutsche Zusammenfassung (Nachtrag 0.3.23 — Menüpunkt, Anleitung, Beispiel)

Zwei Dinge fielen vor dem ersten Test von Hand auf. Erstens: der
Menüpunkt „Kohorten“ erschien erst, **wenn es schon eine Kohorte gab** —
die erste hätte man nur über die Adresse gefunden. Jetzt sieht ihn jeder
Verwalter (`tenant_admin` mit Mandant, `server_admin`), jeder andere nicht.
Zweitens: die Vorlage (`cohort.yaml`) musste man sich irgendwoher
beschaffen. Jetzt steht auf der Seite „Kohorte anlegen“ eine Anleitung in
sechs Schritten, eine Tabelle dessen, was in der Vorlage stehen darf, und
ein Knopf, der eine **fertige Beispiel-ZIP** lädt (drei Plätze, eine
Code-Server-Instanz je Platz, Willkommensdatei, Kursunterlagen; jede Zeile
erklärt). Das Beispiel erzeugt das Portal selbst, mit dem Ende vier Wochen
voraus, damit es nie veraltet oder vergangen ist.

## Deutsche Zusammenfassung (Nachtrag 0.3.24 — der Aufbau-Assistent im Portal)

Für den Betreiber (`server_admin`, am Knoten selbst, nicht am Ort eines
Mandanten) gibt es drei Seiten unter dem Menüpunkt **Aufbau**: eine Liste der
Aufbauten und der Profile, ein Formular, das aus den **Parametern des
Profils** entsteht (mit dem Hinweis, dass das Kürzel öffentlich ist, und mit
den Schritten in Klartext, Menschenschritte gekennzeichnet), und eine
Objektseite je Aufbau. Was auf einen Menschen wartet (ein Wartepunkt, ein
fehlgeschlagener Schritt), steht **über allem**; das Folgenschwere
(**Zurückbauen**, mit dem getippten Kürzel und dem getrennten, nicht
vorgehakten Wunsch, die Daten der Instanzen mitzulöschen) steht **ganz
unten**. Die Seiten lesen nur die Sicht-Datei des Knotens und schreiben
nichts selbst: jede Schaltfläche stellt dieselbe Anfrage wie die API, und der
Knoten prüft sie noch einmal.

## Deutsche Zusammenfassung (Nachtrag 0.3.27 — die Seite „Datenträger“)

Für den Betreiber (`server_admin`, am Knoten selbst) gibt es den
Menüpunkt **Datenträger**. Was die Seite zeigt und was sie darf, steht in
`oaap.data.disks` 0.2 §2.6.

- Sie liest nur eine Ansicht des Knotens. Dort stehen keine Pfade und
  keine Dateinamen.
- Jede Schaltfläche stellt einen Auftrag, den der Knoten noch einmal
  prüft.
- Die Instanzseite zeigt ihre Freigaben lesend im Reiter „Verwaltung“.

## Deutsche Zusammenfassung (Nachtrag 0.3.28 — die Karte „Neustart-Schutz“)

Die Instanzseite trägt im Reiter „Diagnose“ die Karte **Neustart-Schutz**
(RFC-0069 Stufe 5, `oaap.core.updates` 0.7 §2.7.2). Der Mandanten-Admin
der Instanz und der Server-Admin schützen hier eine Instanz gegen einen
geplanten Neustart, der warten kann — mit Begründung und Ende —,
verlängern den Schutz und heben ihn auf.

- Sie liest nur die Pflegedatei des Knotens: den Plan in Worten, Ende
  und Begründung des Schutzes, und ob ein dringender Neustart ihn
  überstimmt. Wer ihn gesetzt hat, steht im Protokoll des Mandanten.
- Jede Schaltfläche stellt einen Auftrag (`care`), den der Knoten noch
  einmal prüft — mit Rolle und Mandant aus dem Datensatz des Handelnden.
  Ohne Begründung geht nichts in den Spool.
- Das Band am Mandantenort verweist jetzt hierher, nicht nur auf die
  Befehlszeile.

## Deutsche Zusammenfassung (Nachtrag 0.3.29 — Pflege auf einen Blick)

Anlass: Jörg beim Aktualisieren von oaapx01 — im Store fehlte ein Filter
„Updates verfügbar / Sicherheitsmeldungen“, in der Instanzliste ein
Hinweis darauf und überhaupt ein Filter (§2.14).

- **Eine Regel für Store und Instanzliste.** „Update“ heißt: der Store
  führt eine **neuere** Version der App (Zahlen werden als Zahlen
  verglichen; ist der Katalog älter, ist es kein Update).
  „Sicherheitsmeldungen“ sind die offenen Meldungen der Abbild-Lesung
  (RFC-0071). „Basis weitergezogen“ ohne Meldungen wird leise genannt.
- **Store:** Hinweiszeile mit Kurzlinks, Filter **Pflege** und je Karte
  „Update für n Instanzen“ / „n Sicherheitsmeldungen“. Ein Pflegefilter
  zeigt auch archivierte Apps und solche für ein anderes Profil.
- **Instanzliste:** Spalte **Pflege** (Update → Store-Seite der App,
  Meldungen → Karte „Abbild“), Hinweiszeile, Filter Suche, Status, Kanal,
  Mandant und Pflege.
- Gezählt wird nur, was der Aufrufer sieht — ein Mandanten-Admin erfährt
  nichts über fremde Instanzen. Die Seiten schreiben nichts; geheilt wird
  wie bisher per Store-Update oder Neubau.

## Deutsche Zusammenfassung (Nachtrag 0.3.30 — Rechte-Apps im Store, „Hilft ein Neubau?“)

- **Rechte-Apps im Store (§2.6):** Eine App mit `authorization.administer: true`
  (z. B. „Rollen & Rechte“) fragt beim ersten Installieren nach der Zusage. Der
  Store zeigt dann, was ihr Schlüssel kann und was nie, und — nur dem Server-Admin
  — ein Pflicht-Häkchen mit demselben Auftrag noch einmal. Der Mandanten-Admin
  liest, dass der Server-Admin das bestätigt.
- **„Hilft ein Neubau?“ (§2.14):** Die Karte „Abbild“ sagt bei offenen Meldungen,
  ob die Basis upstream weitergezogen ist (Neubau hilft voraussichtlich), gleich
  upstream ist (hilft nur, wenn die App beim Bau Pakete aktualisiert, sonst neue
  Version) oder ob der Knoten es nicht weiß (festgenagelte Basis). Anlass:
  code-server auf oaapx01 — „Selbstheilung möglich“ stimmte, geholfen hätte es nicht.

## Deutsche Zusammenfassung (Nachtrag 0.3.31 — Rechte-App im Aufbau)

Im Formular „Aufbau starten“ kann ein Haken eine Rechte-App wie „Rollen &
Rechte“ mitinstallieren. Neben dem Haken steht, dass er die Zusage des
Server-Admins ist und was der Schlüssel der App kann und nie kann; die
Schritt-Liste markiert den Schritt mit „verwaltet Rechte“. Das
Antragsformular für Interessenten zeigt diesen Haken nicht.

## Deutsche Zusammenfassung (Nachtrag 0.3.32 — Nachrichten)

Neuer Menüpunkt **„Nachrichten“** für Server- und Mandanten-Admins. Abschnitt
**„Postausgang“**: womit der Realm des Mandanten verschickt (eigenes Postfach,
das des Knotens -- davon sieht der Mandanten-Admin nur den Absender -- oder
keines), ein Formular für das eigene Postfach (Speichern prüft zuerst die
Anmeldung am Server, dann wird es gespeichert und in den Realm geschrieben;
Testmail; Entfernen fällt auf das Knotenpostfach zurück). Am Knoten pflegt der
Server-Admin das Knotenpostfach und sieht, welcher Mandant womit verschickt.
Das Passwort wird einmal eingegeben und nie wieder angezeigt. Posteingang und
Messenger kommen später als weitere Abschnitte.

## Deutsche Zusammenfassung (Nachtrag 0.3.34 — Apps beim Aufbau auswählen)

Hat ein Profil einen Parameter der Art `apps`, zeigt das Startformular des
Aufbaus je App des Store-Katalogs einen Haken (Name, ID, Kurztext) — oder nur die
Apps, die das Profil unter `choices` anbietet. Der Standard des Profils ist
angehakt; kein Haken heißt ausdrücklich „keine App“. Im Antragsformular für
Interessenten gibt es die Auswahl nur mit `choices`. Der Knoten prüft die Auswahl
vor dem ersten Schritt noch einmal (RFC-0055 §15).

## Deutsche Zusammenfassung (Nachtrag 0.3.33 — Seitenleiste und Sprungmarken)

Die Kopfzeile trägt nur noch Marke bzw. Mandant und das **Benutzermenü**
(Profil, Passwort, Abmelden). Die Verwaltung steht in einer **Seitenleiste
links**, in Gruppen (Betrieb, Menschen & Zugänge, Katalog & Daten,
Kommunikation); leere Gruppen fehlen, und wer nur „Apps“ sieht, bekommt keine
Seitenleiste. Wer was sieht, ändert sich nicht. Lange Seiten ohne Reiter
(ab vier Abschnitten) bekommen eine fixierte Leiste **Sprungmarken** aus den
Kartenüberschriften; Seiten mit Reitern behalten ihre Reiter. Alles ohne
JavaScript bedienbar; nur das Mitleuchten der aktuellen Marke braucht ein
kleines Skript. Einzelheiten: Design-Leitlinien 0.2, §5 und 6.2.3.

## Deutsche Zusammenfassung (0.3.37 — Destinationen: der Schalter am Mandanten)

Auf der Seite *Destinationen* eines Mandanten sieht der Server-Admin die Karte
„Einstellung des Mandanten“: ob dessen Mandanten-Admin Destinationen selbst
anlegen darf, mit einem Knopf zum Umschalten und dem Preis in klaren Worten.
Hat der Mandant die Erlaubnis, bekommt sein Mandanten-Admin das Formular zum
Anlegen (nur `https`) und die Knöpfe zum Ändern und Entfernen, aber nur an
seinen eigenen Zeilen. Der Knoten prüft beides noch einmal.

## Deutsche Zusammenfassung (0.3.35 — MCP auf der Instanzseite, RFC-0073 Stufe 3)

Die Instanzseite bekommt eine Karte **MCP**. Bei einer Quelle stehen dort der Pfad
und welche Gateways des Mandanten sie lesen. Bei einem Gateway stehen seine Quellen
(mit Tür für Personen ja/nein) und der Stand der Anmeldung: Issuer, die beiden
Clients, wann und von wem angelegt — oder „nicht eingerichtet“ bzw. „abgeschaltet“.
Nur ein `server_admin` sieht den Knopf „Anmeldung einrichten“ bzw. „abschalten“, und
nur, wenn der Realm des Mandanten über einen Konnektor dieses Knotens entstand. Der
Host prüft dieselben Dinge wie `oaap idp mcp`.

## Deutsche Zusammenfassung (0.3.39 — Haken bei Rahmenerweiterung, Pakete auf der Karte „Abbild“)

- **Store (§2.6, I-43):** Erweitert ein Update eine Produktiv-Instanz, baut der Knoten
  nichts und die Store-Seite fragt: Instanz, jede Erweiterung als Zeile, ein Pflicht-Haken.
  Der Haken gilt nur für genau diese Liste (Fingerabdruck); wer die Instanz aktualisieren
  darf, darf bestätigen — wie bei der Übernahme.
- **Karte „Abbild“ (§2.14, RFC-0071 §16):** Der Server-Admin sieht die betroffenen Pakete
  mit DSA, Datum und beiden Versionen. „Hilft ein Neubau?“ antwortet klar: ja, weil die App
  beim Bau Korrekturen einspielt — oder „Nein.“ mit Grund und dem, was hilft.

## Deutsche Zusammenfassung (0.3.40 — Läufe, Übernahme aus Git, Filter)

- **Läufe (§2.6.1):** Im Store „Alle aktualisieren“, „Alle getesteten übernehmen“, „Alle neu
  bauen“. Erst zeigt der Knoten den Plan (Test-Instanzen zuerst, was fehlt und warum), dann
  startet ein eigener Knopf. Jeder Schritt ist ein normaler Auftrag im Namen der Person; der
  Lauf hält beim ersten Fehler an und bestätigt nie eine Rahmenerweiterung oder eine
  Rechte-App. Produktiv-Instanzen mit Test-Instanz folgen erst über „Alle getesteten
  übernehmen“ — dazwischen schaut ein Mensch. Protokollseite und Liste „Läufe“.
- **Übernahme aus Git:** Die Karte „Nach Produktiv übernehmen“ gibt es auch für eine
  Test-Instanz aus Git mit festgehaltenem Commit.
- **Filter:** „Zurück zum Store“ stellt den letzten Filter wieder her.

## Deutsche Zusammenfassung (Nachtrag 0.3.48)

Serververwalter und Support sehen den **Namen im Verbund** des Knotens
oben rechts neben dem Benutzermenü und im Seitentitel: „Apps | oaapi01 |
OAAP“. Benutzer eines Mandanten sehen ihn nicht, weil der Name intern ist.
Seitentitel werden mit „|“ getrennt statt mit dem langen Strich.

## Deutsche Zusammenfassung (Nachtrag 0.3.49)

Beim Installieren aus dem Store gibst du jetzt auch der **ersten** Instanz einen
eigenen Namen (leer = Name der App), etwa `mg` statt `ai-gateway`. Der
Serververwalter **wählt den Mandanten**: vorbelegt ist der Mandant der Adresse,
an der Knotenadresse `default`. Ein Mandanten-Admin sieht, in welchen Mandanten
installiert wird. Der Rechner prüft die Wahl noch einmal. Die Instanzliste zeigt
**laufende Installationen** und lädt sich dabei alle 15 Sekunden neu. Anlass
war Jörgs Aufbau von `ais`: Drei Instanzen landeten unbemerkt in `oaap-ops`, und
eine lange Installation war nicht mehr zu sehen, sobald man die Seite verließ.

## Deutsche Zusammenfassung (Nachtrag 0.3.50)

Der VPN-Client lässt sich jetzt ganz im Portal einrichten: Der Store fragt
den Server-Admin mit einem Häkchen nach dem Tunnel. Die `.ovpn`-Datei lädt
man auf der Instanzseite hoch. Die Karte „Tunnel“ zeigt, ob er steht, und
nennt die Ziele als `through:<instanz>/<ziel>`. Das Formular für
Destinationen schlägt diese Ziele vor.

## Deutsche Zusammenfassung (Nachtrag 0.3.51)

Eine App, die beliebig viele Destinationen nimmt, bekommt auf der Instanzseite eine
Auswahl zum Zuordnen. Die Seiten *Destinationen* und *Nachrichten* richten sich für
den Server-Admin nach der Adresse, an der er ist, also `ais` unter
`ais.<knoten>`. Die Tunnelkarte warnt, wenn ein Ziel ein Rechnername statt einer
IP-Adresse ist, und zeigt ein echtes Beispiel. Neu ist die Seite *Connector*:
Zugangsschlüssel, Connectoren und Angebote lassen sich dort einrichten.

## Deutsche Zusammenfassung (Nachtrag 0.3.52)

Eine Kachel führt nicht mehr in ein 403. Lässt die Hauptroute einer Instanz
die Rolle des Aufrufers nicht zu, öffnet die Kachel die erste Route, die sie
zulässt (nie eine öffentliche). Beim MCP-Gateway ist das `/me`, die Seite
„Meine Werkzeuge“ für die Person (RFC-0095 D10). Das betrifft nur die
Anzeige, das Gateway prüft jede Anfrage weiterhin selbst.

## Deutsche Zusammenfassung (0.3.54 — „Anmeldung einrichten“ auch für tenant_admin, L4)

Den Knopf „Anmeldung einrichten“ (und „abschalten“) auf der Karte MCP sieht
jetzt jeder, der die Instanz verwaltet: der `server_admin` und der
`tenant_admin` ihres Mandanten. Der Auftrag wählt nichts — Konnektor, Realm
und die beiden Client-Namen ergeben sich aus Mandant und Instanz, das
Geheimnis des Konnektors verlässt den Knoten nie. Der Host prüft Rolle und
Mandant noch einmal; ein `tenant_admin` eines anderen Mandanten wird
abgewiesen und protokolliert.

## Deutsche Zusammenfassung (0.3.55 — Gesundheit je Mandant, Mandantenwechsler, Links, Kacheln)

- **Gesundheit im Kontext eines Mandanten** zeigt nur diesen Mandanten. Das gilt an
  seiner Adresse für jeden, auch für den Server-Admin, und für den Mandanten-Admin
  überall. Die Seite zeigt nur seine Instanzen, mit Zustand, Datengröße, Verkehr der
  letzten Stunde, CPU und Speicher, wo gemessen, und Neustarts. Dazu kommen die
  Datengröße des Mandanten als Tageskurve mit der Veränderung über 7 und 30 Tage
  und seine letzte Sicherung. Knotenwerte bleiben an der Adresse des Knotens. Was
  der Knoten nicht misst, steht als „nicht gemessen“ da.
- **Mandantenwechsler:** Der Server-Admin wechselt in der Kopfzeile zu jedem
  Mandanten und zurück zur Adresse des Knotens.
- **Instanzliste:** Der Name öffnet die Seite der Instanz in einem neuen Fenster,
  „Bearbeiten“ führt zur Objektseite. Auch die Adresse auf der Instanzseite öffnet
  ein neues Fenster.
- **Kacheln:** Alle sind gleich hoch. Die Beschreibung steht in drei Zeilen,
  „mehr“ klappt sie auf, der Mauszeiger zeigt sie ganz.

## Deutsche Zusammenfassung (0.3.56 — Verlauf je Instanz, RFC-0108)

Die Gesundheit des Mandanten nimmt CPU, Speicher und Datengröße aus dem
Verlauf je Instanz und zeigt je Zeile Minikurven über 24 Stunden.
„Verlauf“ öffnet die Diagramme der Instanz mit den bekannten
Fensterknöpfen, oben steht die Summe des Mandanten. Die Instanzseite zeigt
dieselben Diagramme im Reiter „Diagnose“. Auf der Knotenseite nennt die
Karte „Was kostet am meisten“ die zehn teuersten Instanzen nach CPU,
Speicher und Datenwachstum.

### Einrichten (0.3.57, RFC-0109 stage 2)

Pages for setup recipes (`oaap.core.tenant` 2.13) in a tenant that
exists. They **read** `recipe-view.json` (written by the host: recipes,
their releases, the tenants, the latest runs) and **write nothing
themselves**: every button queues a request with action `tenant-recipe`
(`preview`, `run`, `continue`, `confirm`, `rollback`, `release`,
`unrelease`); the host judges it again with the role and tenant of the
actor's own record.

- **Who, and where.** The `tenant_admin` of a tenant, for **their own**
  tenant (from their record), never at another tenant's place (`403`);
  the `server_admin` at a tenant's place, for that tenant. At the node's
  own address the operator gets `404` with the hint to choose a tenant in
  the header's menu; anyone else `403`. The side-bar entry `Einrichten`
  (group "Betrieb", after "Instanzen") shows under exactly those
  conditions.
- **List `/einrichten`**: the recipes -- for a `tenant_admin` only those
  released for their tenant (else the sentence that the operator releases
  them), for the operator every recipe with a note where it is not
  released -- each with "Was fehlt noch?"; and the tenant's runs (state,
  who, when).
- **Recipe `/einrichten/rezept/<id>`**: a form from the recipe's needs
  (empty = the tenant's only instance of the app) and parameters by kind
  (a `setup_item` as a selection from the app's list once a preview has
  read it, a `light` as a selection with the suggested light). "Was fehlt
  noch?" queues a preview; its result shows the rows (*vorhanden*, *wird
  angelegt*, *Konflikt*) and what is still to choose. **"Einrichten"**
  appears only when the preview is ready -- no choice open, no conflict,
  something to do -- and carries exactly the preview's values as hidden
  fields; the host takes the preview again before the run. A field the
  recipe does not know is never sent.
- **Run `/einrichten/lauf/<id>`**: the run's steps; a waiting step with
  "Weiter prüfen" / "Bestätigt"; "Rückgängig" only with a ticked
  confirmation. A run of another tenant is not found.
- **Aufbau** (operator, node address): a card "Rezepte" with version,
  "Freigegeben für" and, per recipe, a tenant selection with
  "Freigeben" / "Zurücknehmen" -- a request `release`/`unrelease`. A
  tenant the view does not list is refused on the page.

### Einrichten, stage 3 (0.3.58, RFC-0109 sections 7, 12, 13)

- **Requests.** `/einrichten` carries the card "Anfragen an den
  Betreiber": the tenant's requests (what, state, case number, the
  replies the host read back -- never an internal comment), "Stand holen"
  (request `requests`) and the form "Beim Betreiber anfragen": a recipe
  of the node -- ids and titles only, also one not released, which is
  what a request is for -- and/or a text of at most 2000 characters; a
  request `request` with the tenant's own label. A preview that stops
  offers the same form with its values (fields `v_<name>`). Another
  tenant's request is not shown.
- **Pinning.** A waiting step with `done_when: server.compared` shows the
  SHA-256 the node read and a tick "verglichen, stimmt überein"; without
  the tick nothing is queued; with it, `confirm` carries the fingerprint
  **the node offered** (never one typed on the page), which the host
  compares again. The same on a build's page (*Aufbau*).
- **Preview.** A row may say "erst danach prüfbar" (`later`): a step
  behind one that waits for a human; it does not stop the run.
- **Aufbau.** A card "Anfragen der Mandanten" with the request inbox (a
  selection of the production cases instances of the node's own tenant,
  or none -- request `inbox`) and the open requests of all tenants. A
  finished build links to `https://<label>.<node>/einrichten`.
  (0.3.59) Each open request has a field "Antwort an den Mandanten" and
  the buttons "Erledigt" / "Ablehnen": a request `close` with the
  request's id, the verdict and the sentence; a rejection without a
  sentence and a request that is not open are refused on the page.
- **Instance page.** For whoever may use *Einrichten* in the instance's
  tenant, the overview tab starts with "Einrichten…": the recipes that
  need the instance's app, each linking to the recipe's form with the
  instance prefilled (`?<need>=<name>`; only the recipe's needs are
  taken, and only without a preview).

## Deutsche Zusammenfassung (0.3.57 — die Seite „Einrichten“, RFC-0109 Stufe 2)

Neue Seite **Einrichten** in der Mandantensicht (nach „Instanzen“), für
den tenant_admin im eigenen Mandanten und für den Betreiber am Ort eines
Mandanten. Sie zeigt die freigegebenen Rezepte mit „Was fehlt noch?“ (die
Vorschau, sie ändert nichts; Modellname und Ampel als Auswahl aus der
App), „Einrichten“ erst bei bereiter Vorschau und mit genau ihren Werten,
und die Läufe des Mandanten mit „Rückgängig“. Auf **Aufbau** sieht der
Betreiber die Rezepte und gibt sie je Mandant frei. Jede Schaltfläche ist
ein Auftrag, den der Knoten noch einmal prüft.

## Deutsche Zusammenfassung (0.3.58 — Einrichten, Stufe 3)

Auf **Einrichten** steht die Karte „Anfragen an den Betreiber“: die
eigenen Anfragen mit Stand und den Antworten des Betreibers, „Stand
holen“ und „Beim Betreiber anfragen“ (ein Rezept des Knotens, auch ein
nicht freigegebenes, und/oder ein Text) – auch direkt aus einer
angehaltenen Vorschau. Ein Schritt, der den Fingerabdruck eines
Zertifikats vergleicht, zeigt ihn und pinnt erst mit dem Haken
„stimmt überein“; mitgeschickt wird der Wert, den der Knoten anbot. Auf
**Aufbau** wählt der Betreiber den Posteingang und sieht die offenen
Anfragen aller Mandanten. Auf der Seite einer Instanz führt
**„Einrichten…“** zu den Rezepten, die ihre App brauchen; ein fertiger
Aufbau verweist auf „Einrichten“ im Mandanten.

## Deutsche Zusammenfassung (0.3.59 — Anfragen auf Aufbau beantworten)

Jede offene Anfrage auf „Aufbau“ hat ein Antwortfeld mit „Erledigt“ und
„Ablehnen“ (Ablehnen nur mit Satz). Die Antwort sieht der Mandant auf
„Einrichten“.

## Deutsche Zusammenfassung (0.3.60 — Instanzliste behält den Filter)

Wie der Store merkt sich die Instanzliste ihren Filter (Suche, Status,
Kanal, Mandant, Pflege) in einem Cookie des Browsers. „← Zurück zur Liste“
und jede Rückmeldung nach einer Aktion stellen ihn wieder her; das Menü
„Instanzen“ und „Zurücksetzen“ leeren ihn.

## Deutsche Zusammenfassung (0.3.61 — Neustart-Verlauf, Konfigurationsdatei, Suche)

Jeder Neustart einer Instanz durch die Plattform wird mit Ursache und Person
aufgeschrieben (manuell, Konfiguration, Deployment, Installation, Update,
Neubau, Aufwecken, Schlüssel, Einstellung, Umbenennung). Der Minutentakt
erkennt zusätzlich Starts von außen: Absturz mit Neustart durch Docker,
Neustart des Knotens oder `docker restart`. Der Reiter Diagnose zeigt den
Verlauf, der Überblick den letzten Start. Im Reiter Konfiguration lädt man
die Werte als JSON herunter, ohne Geheimnisse. Hochladen setzt die Werte nur
ins Formular, gespeichert wird erst mit „Speichern“. Eine Suche springt zum
Parameter.

## Deutsche Zusammenfassung (2.20, v0.3.62 — eine App anschließen)

Auf der Seite einer Instanz gibt es zwei neue Knöpfe für Betreiber und
Verwaltung des Mandanten; der Host prüft Rolle und Mandant noch einmal und
ruft dieselbe Funktion wie die Kommandozeile:

- **Karte „Anmeldung über den Realm“** für Apps, die Personen selbst
  anmelden (z. B. Wiki, Forgejo): Stand, Client, Rücksprungadressen, nie
  ein Geheimnis; „Anmeldung über den Realm verbinden“ tut, was
  `oaap idp app` tut, dazu „Erneut einrichten“ und „Abschalten“.
- **Abschnitt „Für den Chat“** auf der Karte MCP einer App mit
  Ablagen-Konnektor: „Für den Chat freigeben“ lässt das MCP-Gateway des
  Mandanten die Quelle einlesen, gibt ihr Ampel gelb (nur von rot aus),
  trägt sie als Ablagesystem ein und schaltet die Ablagetür für alle
  Zugangsprofile ein, nie für Schlüssel. Erst Prüfung, dann Lauf; ein
  Konflikt ändert nichts.

## Deutsche Zusammenfassung (2.21, v0.3.64 — die Seite „Tore“, RFC-0135 Stufe 2)

Neue Seite **„Tore“** unter *Kommunikation*, für Mandanten- und Server-Admins:
die Tore des Mandanten mit Adresse, SM59-Benutzer, Prozess und Ziel (die
Vorgänge-Instanz), Feldern, letzter Nutzung und einer **Ampel** (rot ohne Ziel
oder ohne gültigen Zugang, gelb wenn ein Schlüssel in 14 Tagen abläuft, sonst
grün); die Zugänge je Tor; die Prozesse. Anlegen und Ändern von Prozess und
Tor, Zugang ausstellen, entziehen, Tor entfernen -- jede Änderung ein Auftrag,
den der Knoten aus dem Datensatz des Handelnden neu prüft und mit derselben
Funktion wie `oaap gate` ausführt. Den **Schlüssel macht das Portal** und zeigt
ihn genau einmal mit den SM59-Angaben; Knoten und identity bekommen nur den
Hash. Noch nicht: Felder auf der Seite bearbeiten, Zwilling, Ereignisse
(Stufe 2b).

## Deutsche Zusammenfassung (2.21, v0.3.65 — „Tore“ wächst, RFC-0135 Stufe 2b)

Die Seite „Tore“ bekommt einen **Feld-Editor** je Tor; der Knoten prüft die
Liste mit derselben Regel wie die Kommandozeile. Alle Rückmeldungen sind
jetzt **deutsch**. Je Tor stehen die Zahlen von **heute** und **14 Tagen**
(angenommen, abgelehnt nach Grund, Pings) und das **Zuletzt** (Annahme, Ping,
Ablehnung mit Grund), gezählt aus dem Zugriffsprotokoll des Gateways. Die
**Ampel** wird auch gelb bei Ablehnungen heute und wenn ein regelmäßig
benutztes Tor ungewohnt still ist.

## Deutsche Zusammenfassung (2.21, v0.3.66 — Kopplungen, RFC-0136 Stufe 1)

Ein Zugang hat jetzt zwei Knöpfe: **„Kopplung erzeugen“** (Standard, mit dem
Fenster, in dem eingelöst werden kann) und **„Schlüssel sofort zeigen“** (der
bisherige Weg). Für eine Kopplung macht das Portal Code und Link, schickt dem
Knoten nur deren Hashes und zeigt einmal das Ticket: als Zeile, als Datei, als
Link für einen Menschen und als `curl`-Aufruf für ein Programm. Eine offene
Kopplung steht beim Tor als „wartet auf Einlösung“ und lässt sich
zurückziehen. Die neue Seite **Kopplungen** listet offene, eingelöste und
beendete Kopplungen des Mandanten.

## Deutsche Zusammenfassung (2.21/2.22, v0.3.67 — Seite „Platz“, QR-Code der Kopplung)

Neue Seite **Platz** für den Server-Admin an der Adresse des Knotens: Platte,
letzter Lauf, je Klasse, was frei werden kann, „Jetzt freigeben (A–C)“, und die
fremden Images einzeln mit „Entfernen“ (mit Rückfrage). Jeder Knopf ist ein
Auftrag an den Knoten, der noch einmal selbst urteilt – ein Image in Benutzung
oder eines, das eine Instanz braucht, lehnt er ab. Auf der Ticketseite einer
Kopplung steht der **Browser-Link jetzt auch als QR-Code**; Scannen löst nichts
ein, erst der Knopf auf der geöffneten Seite.

## Deutsche Zusammenfassung (2.23, v0.3.68 — Seitenstatistik, sortierte Instanzliste, Sprung in den Katalog)

**Seitenstatistik:** Die Instanzseite hat den Reiter „Seitenstatistik“. Gezählt wird aus dem
Zugriffsprotokoll des Gateways, ohne Cookie und ohne Skript. Ein Aufruf ist eine erfolgreich
ausgelieferte HTML-Seite für einen Browser. Je Tag: Aufrufe (auch je Stunde), Seiten (ohne den
Suchteil der Adresse), fremde Herkunft, Geräteklasse, 404 je Pfad, Suchmaschinen und KI-Abrufer
mit „zuletzt gesehen“. Keine IP, kein Benutzer, kein User-Agent wird abgelegt, darum heißt es
„Aufrufe“, nicht „Besucher“. 90 Tage, nur die Adressen von außen, die Datei liegt beim Verlauf
der Instanz. Bots werden an ihrer eigenen Kennung erkannt, also ungeprüft.

**Sortierte Instanzliste:** Ein Klick auf eine Spalte sortiert, ein zweiter dreht die Richtung.
Ohne Wahl gilt der angezeigte Name, bei Gleichstand der Mandant. Die Wahl wird wie der Filter
gemerkt.

**Sprung in den Katalog:** Die Karte „In den Katalog übernehmen“ verlinkt den Katalog (Suche nach
der App). Nach dem Übernehmen erscheint „Jetzt im Katalog freigeben“, ein Link direkt auf die
Seite genau dieser Version. Freigeben bleibt eine Entscheidung im Katalog.

## Deutsche Zusammenfassung (2.24, v0.3.69 — Schalter „KI-Abrufer“)

Im Reiter „Seitenstatistik“ steht die Karte „KI-Abrufer“ mit drei Stufen:
zulassen, Training sperren, alle KI-Abrufer sperren. Sie zeigt, wer die Stufe
wann und warum gesetzt hat und welche Kennungen gerade abgewiesen werden.
Ändern dürfen die Verwalter der Instanz, der Knoten prüft noch einmal. Die
Tabelle „Suchmaschinen und KI“ hat die neue Spalte „abgewiesen“. Daran sieht
man, ob die Sperre wirkt.

## Deutsche Zusammenfassung (2.25, v0.3.70 — „Hinweise zur Webseite“, zwei weitere Zeitreihen)

Im Reiter „Seitenstatistik“ gibt es die Karte „Hinweise zur Webseite“. Ist sie
eingeschaltet, schickt die Plattform über die Verteiler des Mandanten eine Mail,
wenn Google 14 Tage nicht da war oder die 404-Fehler von Besuchern steigen —
je eine Mail bei Beginn und bei Ende, keine tägliche Erinnerung (Verteiler
können sie auch nur in den Wochenbericht legen). Schalten dürfen die Verwalter
der Instanz; der Schalter steht am Instanz-Satz und übersteht ein Update.
Test-Instanzen werden nicht gemeldet (sie senden noindex). Unter den
Seitenaufrufen je Tag stehen jetzt zwei kleine Balkenreihen: Anfragen von
Suchmaschinen und 404 je Tag. Gezählt werden dafür zusätzlich die 404 von
Besuchern (ohne Automaten).

## Deutsche Zusammenfassung (2.26, v0.3.71 — Besuche und geprüfte Suchmaschinen)

Die Seitenstatistik zählt jetzt auch **Besuche**: die Aufrufe eines Browsers
mit höchstens 30 Minuten Pause. Wiedererkannt wird er an einem Prüfwert aus
Adresse und Browserkennung mit einem Zufallssalz, das jeden Tag neu ist und
nur im Arbeitsspeicher des Knotens liegt — niemand lässt sich über Tage
verfolgen, abgelegt werden nur Zahlen je Tag. Neue Kacheln: Besuche, Anteil
mit mehr als einer Seite, mittlere Dauer (erste bis letzte Seite),
Seiten je Besuch. **Suchmaschinen** (Google, Bing, Apple, Yandex, Baidu)
werden per Rückwärts- und Vorwärts-DNS geprüft; wer sich nur als eine
ausgibt, zählt als „angebliche Suchmaschine“ und hält die Lage
`site.google` nicht ruhig. Höchstens 16 neue Abfragen je Minute.

## Deutsche Zusammenfassung (2.27, v0.3.72 — Seiten-Check)

Der Reiter „Seitenstatistik“ bekommt die Karte **„Seiten-Check“**: Schalter
(wer, seit wann, Wochentag), der letzte Lauf mit **vier Ampeln** (Sicherheit,
Auffindbarkeit, Tempo, Recht), ab dem zweiten Lauf ein kleiner **Verlauf**
der letzten 12 Läufe als Balken, dann die Punkte: rote einzeln, ab drei
gelben einer Art zusammengefaltet, jeder mit *gefunden — warum — was tun* und
wer es behebt. Was gegenüber dem Lauf davor neu ist, trägt **„neu“**; was
verschwunden ist, steht unter **„Seit dem letzten Lauf behoben“**. Recht nur
als Hinweis, keine Rechtsberatung. Knöpfe „Jetzt prüfen“ (höchstens
stündlich) und Ein/Aus. Eine Mail gibt es nur mit eingeschalteten „Hinweisen
zur Webseite“ und nur bei neuem Rot. Die Seite **„Platz“** sagt außerdem,
wie viele Images ohne Instanz noch auf die 7-Tage-Frist warten und ab wann sie
in Klasse C fallen.

## Deutsche Zusammenfassung (2.28, v0.3.73 — Kurzlinks)

Jede Instanz hat den Reiter „Kurzlinks“: ihre Links beim Kurzlinkdienst des
Mandanten, mit Ziel, Kanal, den Zahlen von heute und einem QR-Code zum
Drucken. Verantwortliche und die Verwaltung legen an, pausieren und setzen
ein neues Ziel; alle Gebundenen können neu lesen. Gelöscht wird nicht. In
den Mandanten-Einstellungen wählt der tenant_admin (oder der server_admin)
den Dienst und sieht alle Links mit ihrer Instanz. Das Portal liest nur eine
Sicht des Knotens; jede Änderung geht über den Spool, und der Knoten prüft
noch einmal.

## Deutsche Zusammenfassung (2.29, v0.3.75 — das Handy)

Unter `/m/` liefert das Portal eine installierbare Web-App (PWA) für den
server_admin und den tenant_admin. Angemeldet wird mit dem normalen Login.
Die App hat drei Bildschirme: **Lage** (zuerst das Auffällige, „Alles
ruhig“, wenn nichts ist), **Instanzen** (Ampel, Zustand, Aufrufe heute
gegen üblich, CPU) und **Woche** (was anders war, was passiert ist). Ein
Tipp auf eine Instanz zeigt ihre Einzelheiten. Gelesen wird das Lagebild
des Knotens (`oaap.core.situation`), gefiltert nach der Rolle. Ohne Netz
zeigt die App die letzte Lage mit ihrer Uhrzeit. Am Ort eines Mandanten
heißt die App nach dem Mandanten. Ändern kann man damit noch nichts.

## Deutsche Zusammenfassung (2.29, v0.3.76 — wo bin ich)

Die Handy-App zeigt, wo man ist. Am Knoten heißt sie für den server_admin
nach dem Alias des Knotens („Lage · oaapx01“, unter dem Symbol „oaapx01“).
Ein tenant_admin sieht dort den Namen seines Mandanten, nie den des Knotens.
Kopfzeile und Symbol bekommen eine Farbe aus dem Alias, so unterscheiden
sich zwei Knoten auf einem Handy auf einen Blick. Bei mehreren Mandanten
sind die Instanzen nach Mandant gruppiert und aufklappbar, die schlechteste
Ampel oben; das Handy merkt sich, was offen ist. Lage und Instanzen enden
mit Links in den Store: Apps mit Update, offene Sicherheitsmeldungen, Läufe.

## Deutsche Zusammenfassung (2.29, v0.3.77 — Kurzlink vom Handy)

Der tenant_admin legt in der Handy-App einen Kurzlink an: Ziel, Titel und
Kanal eingeben, „Kurzlink anlegen“, dann Link und QR-Code mit „Teilen“ ins
Teilen-Menü des Handys geben oder kopieren. Der Link entsteht beim
Kurzlinkdienst des Mandanten, auf demselben Weg und mit derselben Regel
wie im Reiter Kurzlinks einer Instanz; der Knoten prüft erneut. In der
Sicht des ganzen Knotens gibt es keinen Kurzlink, denn ein Link gehört zu
einem Mandanten. Außerdem öffnen Kachel und Instanzliste eine App dort, wo
ihr Manifest es sagt (`open`); der Wegweiser öffnet für Verwalter `/admin`.


## Deutsche Zusammenfassung (v0.3.78 — gekoppelte Handys, RFC-0142 Stufe 2)

Die Handy-App führt jetzt **Konten**: je Kopplung ein Token und ein
Geräteschlüssel, der im Handy bleibt und das Token still erneuert.
Anfragen tragen das Token im Kopf `Authorization`, nie als Cookie. So
leben mehrere Konten eines Knotens nebeneinander. Oben steht, welches
Konto gerade gilt, mit einem Farbstreifen je Konto. Der Bildschirm
*Konten* schaltet um, bietet **„Alle“** (die Lage aller Konten zusammen,
jede Zeile mit ihrem Konto markiert), „Fingerabdruck hinterlegen“,
„Abmelden“ und das Koppeln mit dem Code aus dem Portal.

Ohne Login-Cookie liefert der Gateway die Hülle der App (Seite, Manifest,
Worker, Symbole) ohne Anmeldung aus. Darin steht nichts Persönliches;
Alias und Farbe des Knotens kommen mit der Lage. `/m/api` fragt identity
mit `device=1`.

Neue Seite **Geräte** unter *Menschen & Zugänge*: „Handy koppeln“ zeigt
Code und QR-Code (10 Minuten, einmal, nur diese Adresse). Die Liste zeigt
die Handys, die man sehen darf, mit „Trennen“, das sofort wirkt.


## Deutsche Zusammenfassung (v0.3.79 — Push in der Handy-App)

Unter *Konten* hat jedes Konto „Push einschalten“. Die Erlaubnis fragt das
Handy im Tipp; danach wählt man unter „Welche Meldungen“ die Arten. Ein Push
zeigt nur die Betreffzeile. Ein Tipp darauf öffnet die App mit genau dem
Konto, für das er war. Erneuert der Browser sein Abo, gibt die App es beim
nächsten Öffnen still weiter. Die Seite *Geräte* zeigt, bei welchem Handy
Push an ist.


## Deutsche Zusammenfassung (v0.3.80 — andere Knoten in derselben App)

Unter *Konten* gibt es „Anderen Knoten koppeln“. Man gibt die Adresse des
anderen Knotens (oder den Link seines QR-Codes) und einen Code aus dessen
Portal ein. Danach erscheint jener Knoten als eigenes Konto, auch unter
„Alle“. Jeder Abruf geht an seinen Knoten, mit dem eigenen Token. Ein
fremdes Konto hat keinen Fingerabdruck-Knopf und keinen Push; von dort
kommt weiter die Mail. Die Seite *Geräte* zeigt „in der App von …“ bzw.
„auch gekoppelt mit …“ und erklärt, wie man diesen Knoten in die App eines
anderen holt.


## Deutsche Zusammenfassung (v0.3.81 — Aktionen am Handy)

In der App hat jede Instanz eine Karte **Aktionen**: Wartung an/aus (mit
einem Satz für Besucher), Neu starten, Anmeldung erzwingen/freigeben,
Aufwecken, KI-Abrufer sperren/zulassen, Seiten-Check jetzt. Der erste Tipp
holt die Frage bei identity, der zweite bestätigt mit dem Fingerabdruck und
sendet. Das Portal schickt nur, wenn das von identity bestätigte Digest zum
Auftrag passt — derselbe Spool-Auftrag wie der Knopf im Portal, mit
`via: mobile` im Audit. Fremde Konten, eine Browser-Anmeldung ohne Kopplung
und Konten ohne Fingerabdruck sehen den Grund statt der Knöpfe.

## Deutsche Zusammenfassung (v0.3.85 — der Chat liest die Lage)

Die Lage wird eine **Quelle der Plattform für den Chat**: Jedes MCP-Gateway
eines Mandanten bekommt die Quelle `lage` genannt, wie den Zwilling. Das
Portal beantwortet sie mit vier Werkzeugen, die nur lesen: `lage_heute`,
`lage_woche`, `instanz_lage` und `kampagnen`. Was sie antworten, ist genau das,
was dieselbe Person am Handy sieht (dieselben Funktionen): Verwalter ihren
Mandanten, Zuständige ihre Instanzen, sonst niemand etwas. Jede Antwort nennt,
wo der Knopf ist (Portal oder Handy); der Assistent löst nie eine Aktion aus.
Am Handy öffnet **„Frag den Assistenten“** den Chat des Mandanten mit einer
angefangenen Frage, die nur ein Entwurf ist. Die Quelle gibt der Verwalter im
Gateway frei und nimmt sie in die Sicht eines Assistenten auf.

## Deutsche Zusammenfassung (v0.3.84 — Kampagnen am Handy)

Aus dem Bildschirm *Kurzlink* wird *Kampagnen*: Er zeigt, was die Kurzlinks
und Kampagnen taten, die man lesen darf -- heute, die letzten 7 Tage gegen
die 7 davor, den besten Tag, 14 Tage als Balken. Nur Zahlen, aus dem, was
der Knoten ohnehin liest. Verwalter sehen ihren ganzen Mandanten, Zuständige
die Links ihrer Instanzen (eine Gruppe je Instanz). **Pausieren, Fortsetzen,
Umleiten** gehen mit Fingerabdruck, nur für einen Link der Instanz und nur so,
wie das Handy ihn sah. **Verantwortliche legen Kurzlinks an** -- für ihre
eigene Instanz, die dann Besitzerin des Links ist.

## Deutsche Zusammenfassung (v0.3.83 — Zuständige, „Lage gesehen“, Neustart verschieben)

**Gebundene Personen am Handy:** Wer nichts verwaltet, aber an Instanzen
gebunden ist (RFC-0143), findet *Geräte* im Menü, koppelt sein Handy und
sieht die Lage genau dieser Instanzen -- mit den Knöpfen seiner Rolle;
Beobachter lesen nur. Eine Regel an einer Stelle (`situation.pick_for`,
`situation.only`, `bindings.working`).

**„Lage gesehen“:** Eine offene Meldung zeigt, wer sie gesehen hat, und
einen Knopf „Gesehen“. Ohne Fingerabdruck -- es mailt nichts, schließt
nichts. Der Knoten prüft, ob die Person die Meldung erhält, und rechnet
die Lage sofort neu.

**Neustart verschieben:** Der server_admin schiebt einen geplanten
Neustart am Handy um einen Tag, mit Fingerabdruck und von → nach. Hat
sich der Plan inzwischen bewegt, geschieht nichts.

## Deutsche Zusammenfassung (v0.3.82 — Versionen am Handy)

Die Karte **Aktionen** bekommt drei Knöpfe, jeweils nur dort, wo es einen
Weg gibt: **Test → Produktion** (aus der Test-Instanz, aus der die
Produktion stammt — nie eine neue oder eine andere), **Zurück auf
<Version>** (das neueste behaltene Paket, das nicht läuft) und **Zurück auf
das vorige Abbild** (gleich nach einem Neubau). Knopf und Frage des
Fingerabdrucks zeigen von → nach. Die Versionen gehören zur bestätigten
Aktion: Hat sich seitdem etwas bewegt, schickt das Portal nichts. Eine
Erweiterung der Hülle wird am Handy nie bestätigt — dafür schickt die App
ins Portal.

## Deutsche Zusammenfassung (v0.3.86 — Ankünfte aus Kampagnen)

Die Seitenstatistik einer Instanz zeigt „Über Kampagnen angekommen“: wie
viele Seitenaufrufe über einen Kurzlink einer Kampagne kamen (der
Kurzlinkdienst hängt `utm_campaign` an) und wie viele dieser Besuche mehr als
eine Seite hatten. Die Mandantenseite „Kurzlinks“ zeigt in der Kampagnentabelle
die Spalten „angekommen“ und „geblieben“ (7 und 90 Tage), sobald es Ankünfte
gibt. Der Reiter „Kurzlinks“ einer Instanz zeigt sie nicht, denn eine Ankunft
gehört zur Kampagne, nicht zu einem einzelnen Link.

## Deutsche Zusammenfassung (v0.3.87 — Organisation)

Neue Seite **„Organisation“** (`/tenant/org`) für den Mandanten-Admin: das
Unternehmen und seine Teams mit Owner, Realm-Gruppe `/Teams/<kurzname>` und je
Ablagesystem (Forgejo ab +oaap.4), ob die Organisation dort existiert, mit
Knopf zum Anlegen. Jede Aktion geht als Auftrag `tenant-org` an den Knoten,
der sie erneut prüft. Mitglieder führt die Organisation selbst.

## Deutsche Zusammenfassung (v0.3.88 — Organisation, Stufe 3)

„Neues Team“ nimmt jetzt den ersten Owner einmal in die Realm-Gruppe
`/Teams/<kurzname>` auf (Entscheidung D9). Unter der Gruppe steht „Owner darin“,
sonst „Owner nicht darin“ mit dem Grund. Weitere Mitglieder pflegt der
Mandanten-Admin im Realm. Das Wiki ist eine weitere Spalte: „In wiki anlegen“
legt ein Regal an, das nur die Gruppe des Teams sieht.

## Deutsche Zusammenfassung (2.21, v0.3.90 — Plattformschlüssel als Kopplung, RFC-0136 Stufe 2)

„Schlüssel ausstellen“ hat jetzt dieselben zwei Knöpfe wie die Tore:
**„Kopplung erzeugen“** (Standard, mit dem Fenster) und **„Schlüssel sofort
zeigen“** (wie bisher). Die Kopplung zeigt einmal das Ticket: Zeile, Datei,
Link mit QR-Code und `curl`-Aufruf. Der Schlüssel entsteht erst beim
Einlösen und gilt dann als `Authorization: Bearer`. Die Seite
**Kopplungen** zeigt beide Arten. Ein offenes Ticket für einen
Plattformschlüssel lässt sich dort direkt zurückziehen. Die Seite
„Zugänge“ verlinkt die Kopplungen.

## Deutsche Zusammenfassung (0.3.91 — der Baum im Zwilling klappt auf)

Die Seite *Baum* eines Objekts zeigt bis zur gewählten Tiefe alles. Darunter
steht an jedem Knoten „aufklappen (n)“, das öffnet eine Ebene mehr, und
„zuklappen“ schließt sie wieder. Die Seite nennt die Zahl der Objekte. Hört
der Zwilling bei 2 000 Objekten auf, steht ein Satz dazu.

## Deutsche Zusammenfassung (0.3.93 — Freigabe an den Partner übergeben; RFC-0145 Stufe 2)

Auf der Seite *Integration* hat jede Freigabe den Knopf „Kopplung erzeugen“.
Das Ticket zeigt dem Partner, was er bekommt, und hat keinen Browser-Link.
Der neue Abschnitt „Eingehende Freigaben“ nimmt ein solches Ticket an. Das
Portal löst beim Anbieter ein und gibt den Schlüssel an den eigenen Zwilling,
ohne ihn zu zeigen. Danach steht dort jede eingehende Freigabe mit Zustand,
Zahl der Objekte, ausgetretenen Objekten und dem letzten Lesen. Lehnt der
Anbieter ab, steht das dort mit dem Knopf „erneut lesen“.

## Deutsche Zusammenfassung (0.3.94 — Rechte je Instanz; RFC-0146 Stufe 2)

Ein Paket wie Node-RED weiß nicht, welche Daten eine Instanz braucht. Darum
vergibt der Mandant die Rechte je Instanz, und jetzt auch im Portal: Im Reiter
*Netz* steht unter *Destinationen* die Karte „Rechte je Instanz“. Sie zeigt
jedes Recht als Zeile mit „Entziehen“ und hat je erlaubter Art ein Formular:
Zwilling lesen oder schreiben, Ereignis senden (nur unter dem Namen der
Instanz), Ereignis empfangen. Vergeben darf der Server-Admin oder der
Mandanten-Admin, nicht eine an die Instanz gebundene Person. Der Knoten prüft
wie bei `oaap app rights` und schreibt jede Änderung ins Protokoll des
Mandanten.

## Deutsche Zusammenfassung (0.3.99 — die eigene API einer App; RFC-0147 §11)

„Schnittstellen“ hat eine neue Karte **Apps**: eine Zeile je Instanz, die `apis` erklärt, mit
Präfixen, MCP-Tür, Abos, Schlüsseln und Nutzung. Die Seite `/interfaces/app/<instanz>` zeigt
Eingänge, Abos, Nutzung, die letzte Abweisung und die Grenze. Dort legt man ein Abo an (Name und
welche APIs, MCP nur angekreuzt), setzt seine Grenze, entfernt es und übergibt den Schlüssel, per
Kopplung oder sofort angezeigt. Dazu gibt es eine fertige Einrichtung mit `$OAAP_APP_KEY`. Die
OpenAPI aus dem Paket steht als lesbare Seite bereit, mit der Adresse der Instanz als `servers`,
und zum Herunterladen. Eine fremde Instanz gibt 404.

## Deutsche Zusammenfassung (0.3.98 — die Beschreibung eines Tors; RFC-0147 §2)

Jedes Tor hat jetzt eine OpenAPI-Beschreibung, die aus seiner Feldliste entsteht. Das ist
dieselbe Liste, gegen die das Tor jede Lieferung prüft, also können Beschreibung und Prüfung nicht
auseinanderlaufen. Das Portal zeigt sie unter `/interfaces/gate/<name>/openapi` als lesbare Seite
und bietet sie zum Herunterladen an. Die Seiten „Schnittstellen“ und „Tore“ verweisen darauf. Ändert
sich die Feldliste, ändert sich die Version der Beschreibung. Ein Tor eines anderen Mandanten gibt
es hier nicht (404).

## Deutsche Zusammenfassung (0.3.97 — die Seite „Schnittstellen“; RFC-0147 Stufe 3)

Unter `/interfaces` steht alles, was ein Mandant nach außen anbietet, auf einer Seite:

- **Zwilling:** Eingänge REST, MCP und Ereignisse, die Abos (Clients, Schlüssel, Freigaben) und
  die Nutzung der letzten 30 Tage.
- **Tore:** Adresse, gültige Zugänge, letzte Nutzung und Ampel.
- **MCP-Gateway:** die Sichten jedes Gateways mit den Schlüsseln, die sie öffnen (Kennung,
  Besitzer, Aufrufe). Das Portal kann die Einrichtungstür nicht selbst fragen. Der Knopf
  „Gateways jetzt lesen“ startet deshalb einen Auftrag im Host, der einen Stand ablegt.
- **Ohne Anmeldung:** die Routen, die jedem antworten, vom Paket oder geöffnet.

Dazu kommt die OpenAPI-Beschreibung des Zwillings als lesbare Seite, wahlweise so, wie ein
bestimmter Client sie sieht. Das Portal rendert sie selbst, ohne Skript und ohne CDN. Die Seite
ändert nichts; jedes Angebot verweist auf die Seite, auf der man es verwaltet.

## Deutsche Zusammenfassung (0.3.96 — Kopplung und Grenze je Client; RFC-0147 Stufe 2)

Jeder Client hat auf der Seite *Integration* zwei Wege für seinen Schlüssel. **Koppeln** ist der
Standard: Es entsteht ein Ticket oder ein Link, und der Schlüssel entsteht erst beim Einlösen. Die
Ticketseite nennt die Adressen für REST, OpenAPI und MCP. **Schlüssel sofort zeigen** gibt es
weiterhin. Neu ist die Spalte **Grenze**: Dort steht, wie viele Aufrufe pro Minute erlaubt sind
(Standard 120), und wie oft ein Aufruf in 30 Tagen an die Grenze kam. Die Seite *Kopplungen*
nennt die neue Art „Client des Zwillings“.

## Deutsche Zusammenfassung (0.3.95 — Nutzung und Verbindung auf der Seite Integration; RFC-0147 Stufe 1)

Jeder Client zeigt seine Aufrufe der letzten 30 Tage (REST, MCP, abgewiesen) und die letzte
Abweisung in Worten. Der Abschnitt „So verbindet sich ein Client“ nennt die Adresse der Tür,
die OpenAPI-Beschreibung, eine curl-Zeile und die MCP-Einträge für Claude Code und VS Code. Der
Schlüssel steht darin nur als Variable `OAAP_TWIN_KEY` oder wird abgefragt, nie im Klartext.

## Deutsche Zusammenfassung (2.34, v0.3.100 — eine fremde Seite ändert nichts)

Alle Apps eines Knotens liegen unter der Adresse des Portals. Schickte eine App-Seite heimlich ein
Formular ans Portal, ging die Anmeldung der Person mit. Das Portal prüft jetzt vor jeder schreibenden
Anfrage, von welcher Seite sie kommt, und lehnt fremde mit 403 ab. Skripte sind nicht betroffen. Drei
Ausnahmen: Aufrufe mit Schlüssel, die Handy-App eines gekoppelten Knotens und die Weckseite einer
schlafenden Instanz.

## Deutsche Zusammenfassung (2.35, v0.3.102 — Bildschirm koppeln)

Unter „Zugänge“ gibt es den Knopf „Bildschirm koppeln“ und eine eigene Liste der Bildschirme mit Ort, Ansicht und Ende. Dort
lassen sie sich verlängern und trennen, ohne hinzugehen. Beim Koppeln tippt der Administrator die drei Ziffern ab, die der
Bildschirm vor ihm zeigt, und trägt ein, wo er steht.
