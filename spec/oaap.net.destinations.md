# oaap.net.destinations — Reaching Outward Without Holding the Key

- **ID:** `oaap.net.destinations`
- **Version:** 0.17.1 (**a stored mailbox password stays with its mail server** -- another host
  needs it typed again, before the trial login, mailbox section; reference 0.1.550). 0.17 (**another app of the same tenant as target** -- `app:<instance>`, only the
  path its manifest declares (`services.<s>.calls`, manifest 0.31), without a person, without a
  credential, the source set by the gateway -- §2.13, RFC-0146 §15, reference 0.1.508). 0.16 (**a destination from a coupling** -- the node redeems an
  `OAAP-COUPLE1` ticket of another tenant or node itself and keeps the key as
  the destination's bearer secret, never shown; renewed with a ticket of the
  same issuer; a certificate the ticket carries is the only one trusted --
  §2.12, RFC-0136 §15, reference 0.1.503). 0.15 (a pinned server certificate that a CA issued is the trust anchor as a self-signed one is -- the handshake no longer fails with CERTIFICATE_VERIFY_FAILED, and the chain test names the platform's side when it does, 2.9 item 2; found with abap2025 in `bec`, reference 0.1.330). 0.14 (**the chain test** -- `oaap destination check` and the portal's "Kette prüfen" log in to a propagation target as the reserved test user `OAAP_CHECK`, never a person, and say which link of the chain breaks, without showing the answer -- §2.9 item 10, tests 24-27; RFC-0096 stage 1, L23). 0.13 (**principal propagation in the portal** -- added on the page *Destinationen* in two steps, the server certificate read, shown and pinned only when the person confirms what they compared; by `server_admin`, and under 2.7.1 by the `tenant_admin`; the binding on the instance page carries the grant "carries the signed-in person" -- §2.7, §2.7.1, §2.9 item 7, tests 22-23; L22, mandantenlandschaft bec 2026-11-18). 0.12.1 (**the propagation grant survives a redeploy** with its binding -- §2.2, test 7; an update had dropped it, measured on oaapx01 2026-11-18). 0.12 (**a need MAY declare `any: true`** -- the app uses any number of the tenant's `http` destinations, each bound under its own name; the portal offers the binding -- §2.2; an AI gateway's suppliers, RFC-0060 stage 2). 0.11 (a `server_admin` may hand the authoring of destinations to
  the `tenant_admin` of ONE tenant: https targets on public addresses only, and only
  what they made -- §2.7.1, `oaap.core.tenant` 1.7). 0.10 (destinations are added,
  given a secret and removed in the portal as well, by `server_admin` -- §2.7). 0.9
- **Maturity:** draft (0.1 was RFC-0033 stage 1: destinations with
  `direct` targets, bindings as grants, the HTTP proxy and the TCP
  handover, no bindings in a rehearsal. 0.2 adds stage 2's `via`
  targets — HTTP through a tunnel, `oaap.net.connector` 0.1. 0.3 lets
  the portal bind and unbind, for `tenant_admin` as well — §2.7. 0.4
  adds `through` targets — HTTP to a name served by a tunnel app of the
  same tenant, RFC-0060 stage 1, §2.8. 0.5 adds
  `principal_propagation` — the signed-in person carried through to the
  target as a short-lived client certificate, RFC-0066 stage 1, §2.9.
  0.6 adds closed egress: the one way out of a closed instance is a
  destination allowed for its tenant, RFC-0068 stage 2, §2.10. 0.7 reads
  the target before allowing it, and an AI gateway's key must be
  `green`, RFC-0068 stage 3, §2.10.1. 0.8 adds the kind `smtp` -- a
  mailbox; the node's mailbox is written into every realm the node
  provisions, RFC-0072 stage 1, §2.11. 0.9: a tenant's own mailbox, written
  by its `tenant_admin`, with the checks that make that safe, RFC-0072
  stage 2, §2.11)
- **Based on:** RFC-0033 (§1, D1, D5), RFC-0016 (instance networks, the
  shape a binding copies from app-to-app links), RFC-0015 (declaration
  is not publication), RFC-0022 / `oaap.core.tenant` (a destination
  belongs to exactly one tenant), RFC-0030 / `oaap.apps.runtime` 2.15
  (a rehearsal reaches nothing outward)

## 1. Purpose

An app that calls somebody else's system (an ERP, a webhook receiver,
a mail server) today carries that system's credential in its own
environment, in the clear, and in every backup. And the instance
decides for itself where it may call.

A **destination** is a named target that belongs to a tenant. The
operator **binds** an instance to it. For HTTP the app calls a local
address, and the platform adds the authentication and forwards the
call. **The app never holds the credential** (RFC-0033 D1).

What the app knows is a name (`erp`). What the operator maintains is
an object (`meier-erp-prod`, target, credential). The binding joins
the two, and the operator can revoke it.

## 2. Interface

### 2.1 The destination object

A destination belongs to **exactly one tenant** and is unique by name
within it. Fields:

| field | meaning |
| --- | --- |
| `name` | `[a-z0-9][a-z0-9-]{0,38}[a-z0-9]`, unique per tenant |
| `kind` | `http` or `tcp` |
| `target` | `{direct: <address>}`, or `{via: "<tunnel>/<offer>"}` for an HTTP destination reached through a tunnel this node accepts (0.2, `oaap.net.connector` 2.5), or `{through: "<instance>/<name>"}` for an HTTP destination behind a tunnel app of the same tenant (0.4, §2.8) |
| `auth` | `none`, `basic` (user + secret), `bearer` (secret), `header` (header name + secret); for `tcp` only `none` and `basic` |
| `created`, `created_by`, `changed` | who and when, as everywhere |

- **A `direct` HTTP target** is an absolute `http://` or `https://`
  URL with a host, an optional port and an optional base path. It has
  no user info, no query and no fragment. **A `direct` TCP target** is
  `tcp://<host>:<port>`.
- **The target MUST NOT name the platform itself.** The gateway, which
  performs the call, sits on the platform network and on every instance
  network (`oaap.apps.runtime` 2.11). A target that names a container
  or service there would turn the proxy into a way around the gateway's
  own login and around the isolation of other tenants' apps. The
  implementation MUST refuse at least: a host without a dot (container
  and compose service names), the full name of a container on this node
  (`<container>.<network>`), `localhost` and loopback addresses,
  link-local addresses, and any literal address inside a network
  the container runtime currently manages. §4 names what this check
  cannot cover.
- **The secret is not part of the object.** It lives in a store that
  no container mounts (2.5). The object records only *whether* a
  secret is set.
- **Removing a destination that still has bindings is refused**, and
  the refusal names the instances. Removing it would otherwise cut a
  running app off without anybody having decided to cut that app off.

### 2.2 Binding is a grant, declaring is a need

- **Default: no destination.** An instance reaches no destination
  through the platform until an operator binds one.
- A binding joins **one instance** to **one destination of the same
  tenant** under a **need name**, which defaults to the destination's
  name (`--as` chooses another). An instance cannot be bound to a
  destination of another tenant; the refusal is the one
  `oaap.core.tenant` 2.3 prescribes for an object that does not exist.
- Bindings are recorded in the instance's registry record, **survive a
  redeploy** like visibility and address do -- and so does a binding's
  propagation grant (2.9, 0.12.1), for every need still bound; are shown with the
  instance, and are revocable. Binding and unbinding are written to the
  tenant's audit log.
- **The manifest may declare needs** (manifest 0.5, section
  `destinations`):

  ```yaml
  destinations:
    - name: erp
      kind: http
      purpose: "order lookup"
    - name: mail
      kind: tcp
      purpose: "notification e-mail"
      env: { host: SMTP_HOST, port: SMTP_PORT, user: SMTP_USER, password: SMTP_PASSWORD }
  ```

  A declaration grants nothing. It tells the operator what the app can
  use. Install output and the instance view show every declared need
  and whether it is bound.
- **A need MAY declare `any: true`** (0.12, `http` only): the app can
  use **any number** of the tenant's `http` destinations, each bound
  under **its own name** as the need (so the app reads
  `OAAP_DESTINATION_<DESTINATION>_URL`, 2.3, and finds them all by the
  prefix). The declared name names the family, not a variable:

  ```yaml
  destinations:
    - name: supplier
      kind: http
      any: true
      purpose: "suppliers reached through the platform"
  ```

  The portal shows the family as one row with a choice of the tenant's
  unbound `http` destinations; a binding under it counts as declared,
  with the family's purpose. Nothing else changes: the same checks, the
  same audit line, the same grant. `any` on a `tcp` need is invalid. A
  platform before 0.12 ignores the field -- the bindings are then made
  at the command line, as below. First user: the AI gateway (0.5.5),
  whose suppliers may be a machine behind a VPN client (`through`) or
  the gateway of an inner node behind the connector (`via`).
- An `http` destination MAY be bound under a need the manifest does not
  declare. The app then learns it only from its environment (2.3).
  A `tcp` destination MUST be bound to a **declared** `tcp` need,
  because only the declaration names the fields the app reads.

### 2.3 How the app reaches an HTTP destination — the proxy

For every binding of kind `http`, the runtime sets **one** variable in
the instance's platform-owned environment:

```text
OAAP_DESTINATION_<NEED>_URL=http://oaap-gateway-1:8098/destinations/<need>/
```

`<NEED>` is the need name upper-cased, with `-` written as `_`. The
gateway's name is the reference's; the variable is the contract.

The gateway serves this path on a **dedicated listener that is not
published** on the host. It decides which instance is calling by **the
network the connection arrives from**: the only members of an instance
network are that instance's containers and the gateway itself. Then it:

1. refuses (403, with a sentence) any need the calling instance has not
   bound, and anything that arrives from no instance network;
2. removes every identity header (`oaap.core.gateway`) and every
   forwarding header the platform would otherwise add. The target has
   no use for the node's internal addresses;
3. adds the destination's authentication, **replacing** any
   `Authorization` (or named header) the app sent;
4. forwards to the target, with the part of the path after
   `/destinations/<need>` appended to the target's base path, the query
   unchanged, and the target's own host name as `Host`.

The app sees plain HTTP and no secret. Rules for implementations:

- **Caller identity is the connection's source address, never a
  header.** A header can be typed by the app. The source address of a
  TCP connection on an instance network cannot be made to look like
  another network's: a forged address gets no answer back, so no
  connection is ever established.
- **The listener MUST NOT be published on the host.** Container runtimes
  allocate instance networks from private ranges that include
  `192.168.0.0/16`, and a published port with a preserved client
  address would let a LAN machine whose address falls inside some
  instance's range act as that instance. Measured on `oaap-test`
  2026-09-25: two of fifteen instance networks were already in
  `192.168.0.0/20` and `192.168.16.0/20`.
- **The mapping from network to instance MUST be rewritten whenever an
  instance network is created or removed, and the gateway reloaded.**
  The runtime reuses a freed address range for the next network it
  creates. A stale mapping would hand one instance's bindings to
  whichever instance inherits the range. That fails open, and it
  fails silently.
- **The gateway MUST apply the steps in the order written here**:
  strip, then rewrite the path, then forward. See `oaap.core.gateway`
  0.2.12: Caddy reorders directives inside a plain `handle`, and the
  first live call went to the wrong path.
- **A binding whose destination no longer exists** (a restore, a
  tenant adopted from another node) yields neither a variable nor a
  route, and is shown as missing. An address that only ever leads to
  a refusal is a worse answer than no address.

**A `via` target (0.2).** Steps 1–3 are the same. Step 4 forwards to
the node's connector service instead of the target, which carries the
call into the tunnel (`oaap.net.connector` 2.5): the path after
`/destinations/<need>` goes behind `/via/<tunnel>/<offer>`, and the
gateway adds three headers of its own — a key only it holds, the
calling instance, the destination with its tenant — overwriting
anything the app sent under those names. `Host` is set on the inner
side, to the backend's. **The app's variable and the app's call do not
change**: an app MUST NOT be able to tell a tunnelled destination from a
direct one (RFC-0033 §8).

- `via` is for `kind: http` only in 0.2. A TCP destination through a
  tunnel is refused at creation.
- The tunnel MUST belong to the destination's tenant. Another tenant's
  tunnel is answered as one that does not exist.
- A tunnel that is not connected answers 502 with a sentence; an offer
  the inner side does not offer answers 404 with a sentence.

### 2.4 Non-HTTP — the handover, said out loud

A `tcp` destination cannot pass an HTTP proxy. For a binding of kind
`tcp`, the runtime **hands the values over** through the instance's
environment, into the fields the declared need names: `host` and
`port` from the target, and `user` and `password` from the
authentication.

- **The credential travels into the container.** That is the
  difference from 2.3, and every surface that shows the binding MUST
  say `handover` beside it, so nobody assumes the proxy guarantee
  where it does not hold (RFC-0033 §1.4).
- The handed-over fields are platform-owned for the duration of the
  binding. `app config set` cannot change them, and unbinding removes
  them. A field name that collides with a declared `config` key or a
  platform-owned variable makes the manifest invalid.

### 2.5 Where the secret lives

- The secret is stored on the host, readable by root only, in a
  directory that **no container mounts**. It is not in the registry,
  not in the destination object, and not in any instance's environment
  (except in handover mode, 2.4).
- For HTTP, the only reader is the gateway, and only through the
  configuration the host writes for it. The implementation MUST keep
  that configuration readable by root only.
- Accepted input is limited to what a header can carry without
  interpretation. For `bearer` and `header` the secret is printable
  ASCII without whitespace, quotes, backslashes or braces; `basic` is
  encoded by the platform. A secret outside that set is refused, never
  escaped. An escaping rule that is wrong once turns a password into a
  configuration directive.
- The secret is entered hidden or from standard input, **never as a
  command-line argument**: an argument ends up in the shell history.
- **No encryption at rest in 0.1.** RFC-0033 §1.1 asks for encryption
  with the node key. Two facts decided against it for now: the gateway
  needs the clear value on the same disk anyway, and a key kept beside
  the ciphertext protects nothing. 0.1 therefore follows the posture
  the node already uses for identity-provider secrets
  (`oaap.core.tenant`, RFC-0041 §3): its own root-only directory, and
  no reader beyond the one that needs it.
- **The secret is not in the backup**, like the identity-provider
  secrets are not: a secret in a backup is a secret in every copy of
  it. The destination object is. After a restore the object is back
  without its secret, and the proxy then answers **503 with a
  sentence** instead of calling the target without the credential. A
  `server_admin` sets it again. A handed-over value (2.4) lives in the
  instance's environment and therefore IS in the backup — one more
  reason handover says what it is.

### 2.6 The rehearsal has none

- **Bindings are not carried into a rehearsal** (`oaap.apps.runtime`
  2.15.2). The copied environment is scrubbed of every
  `OAAP_DESTINATION_*` variable and every handed-over field *before*
  any container starts. The install then computes the environment
  again from the rehearsal's own record, which has no bindings.
- An operator MAY bind a destination to a rehearsal, **explicitly**
  (`--rehearsal-exception`). The binding is written to the tenant's
  audit log as a rehearsal exception, like every other deliberate
  deviation from RFC-0030 D3.
- An unbound call from a rehearsal gets the proxy's 403, which says
  that it came from a rehearsal.

### 2.7 Who maintains what (0.1)

- **Destinations and their secrets are maintained by `server_admin`**
  (on the reference: the CLI as root, and since 0.10 the portal page
  *Destinationen*, `oaap.core.portal` 2.17: add with `none`, `basic`,
  `bearer` or `header`, set a secret, remove an unbound one; queued, judged
  again by the host from the actor's own record, the same functions and
  checks as the CLI; the secret travels only in the request file and into the
  secret store; since 0.13 also `principal_propagation`, §2.7.2). A `tenant_admin`
  reads their own tenant's list on that page, without forms. RFC-0033 §1.1 gives this to the
  tenant's `tenant_admin` as well. That part waits until the check in
  2.1 happens at connection time rather than at creation (§4). Before
  then, a target a tenant can write is a way into the node's own
  networks.
- **Bindings are maintained by `server_admin` and by the `tenant_admin`
  of the instance's own tenant** (0.3; RFC-0033 §1.2). The portal binds
  and unbinds; the CLI still can too, and is the only way to bind a
  need the manifest does not declare (`--as`) or a rehearsal
  (`--rehearsal-exception`). Why this may open while authoring targets
  stays with `server_admin`: a binding chooses among objects the tenant
  already has, and those were written by an operator who ran the check
  in 2.1. A `tenant_admin` who can bind cannot make the platform call
  anywhere new.
  - The **host** decides, not the page: the request is re-checked where
    it is executed (role from identity's own store, tenant from the
    instance, kind and need name as on the CLI). A request from another
    tenant's `tenant_admin` is answered as one for an instance that does
    not exist. A request from anybody without a maintainer role is
    refused and written to the tenant's log as `denied`, with the name.
  - **The portal never binds a rehearsal** (2.6). Unbinding one is
    allowed: that only makes it more closed.
  - The portal offers only what the host accepts: declared needs, this
    tenant's destinations of the same kind. A `tcp` need says **handover**
    beside the button (2.4).
  - Binding and unbinding recreate the app's container (the environment
    changes) and stand **once** in the tenant's log, with the person's
    name and role.

#### 2.7.1 A tenant that writes its own targets (0.11)

A `server_admin` MAY hand the authoring of destinations to the `tenant_admin`
of one tenant -- a right on the tenant record (`oaap.core.tenant` 1.7,
`tenant_admin_may: ["destinations"]`), switched per tenant, off by default,
never for the node's own tenant. Both answers have a price, and that is why it
is a switch and not a rule: closed, every new target waits for the operator;
open, the tenant chooses places the gateway connects to from inside the node.
With the right, that `tenant_admin`:

- **adds** a destination of kind `http` with a **`direct` `https://`** target
  only -- no `http://`, no `tcp`, no `via`, no `through`, not the name `mail`
  (that is the mailbox, 2.11), authentication `none`, `basic`, `bearer` or
  `header`, and since 0.13 `principal_propagation` (§2.7.2);
- whose host **resolves to public addresses only** at save: global, outside
  every range the container runtime manages. A name that does not resolve is
  refused. The platform check of 2.1 applies as well;
- **sets the secret of, and removes, only the destinations they added.** The
  object records `author: tenant_admin`; one the operator made says "made by the
  operator" on the page and stays the `server_admin`'s;
- binds as before (2.7, unchanged).

**What stays after the check at save** is a name that later turns inward (DNS
rebinding). The gateway reaches an `https` target with TLS and checks the
server's certificate against the target's name (the reference: Caddy's default
for an `https` upstream; a destination MUST NOT switch that off). A service on
the node's own networks has no certificate for a public name, so such a call is
a failed handshake, not a conversation -- the argument of the tenant's mailbox
(2.11), where it was measured. This is the "filtered outbound path" §4 asked
for, in the form a TLS-only target makes possible. **Measured on `oaap-test`
2026-11-09 (reference 0.1.247)**, with targets the operator wrote past the check
-- the picture of a name bent inward later: a name on the node's own Caddy
(`10.10.10.96:443`) was reset in the handshake (502), one on the plain-http portal
timed out, and a public server presenting a certificate for other names was
refused by the gateway itself (`x509: certificate is valid for cloudflare-dns.com,
… not 1.1.1.1.nip.io`, 502); the public control (`https://example.com/`) answered
200.

**Switching it off** takes the right, not what was made with it: the tenant's
destinations stay and work; from then on only the `server_admin` changes them.
Both the switch and every act under it stand in the tenant's log (`tenant.allow`,
`tenant.disallow`, `destination.*` with the person). The host judges every
request again from the actor's own record (2.7): the portal's buttons are not
the boundary.

#### 2.7.2 Principal propagation in the portal (0.13)

The page *Destinationen* adds a `principal_propagation` destination (2.9) with
the same function and checks as `oaap destination add --auth
principal_propagation`. The pin (2.9 item 2) is the one thing a page could make
too easy, so it is two requests:

1. **Read.** The person names the `https` target; the host reads the
   certificate the target presents now, without trusting it, and answers with
   its SHA-256, subject, issuer and end of validity. **Nothing is stored.**
   The read is a connection too: the target passes the same refusals as an
   add (2.1; for a `tenant_admin` 2.7.1) before it is made, so the page is no
   probe of the node's own networks.
2. **Pin.** The page shows those facts and asks the person to compare the
   fingerprint with what the target's administrator sees (SAP: `STRUST`, the
   SSL server PSE's own certificate) and to **tick that they did**. Only then
   does the second request carry the fingerprint; the host reads the
   certificate again and stores the destination only if it is still the one the
   person saw. A target that changed in between is refused, and the person
   starts again.

The claim rules, the name check, the certificate lifetime and the sentence
"checked by hand that only administrators edit the claim" are fields of the
same form, with the CLI's defaults (`sap_user`, `sap`, 10 minutes, empty). The
read of who may edit the claim (2.9 item 6) runs at the pin, as on the CLI;
a sentence written by hand is recorded with the person's name.

**A `tenant_admin` under 2.7.1** may add such a destination as well:
`direct` `https` target on public addresses, as for every target they write.
Why this may open: the certificate is pinned, so a name that later turns inward
meets a handshake that fails against the pin -- a stronger answer than 2.7.1's
name check; the issuing CA is the tenant's own (2.9 item 3), and the target
believes it only after its administrator imported it; the claim check runs
unchanged. What the `tenant_admin` gains is what the realm already gave them:
they maintain `sap_user` for the people of their tenant.

The page lists such a destination with its pinned fingerprint (first 16
characters) and the claim rules, never the certificate itself. Once the tenant
has one, the page hands out what the target's administrator needs -- the
public half of the tenant's CA and a sample certificate of it for a name (one
hour, no key; 2.9 item 3) -- to the `server_admin` and to the tenant's own
`tenant_admin`, with or without the right of 2.7.1: both are public.

### 2.8 Through a tunnel app (0.4, RFC-0060 D4/D5)

A system behind a **foreign VPN server** — a door that is not ours, with
credentials somebody handed us — is reached through an ordinary app that
holds the VPN client in its own container (`oaap.apps.runtime` 2.23,
`tun: true`). What lies behind the tunnel is a destination:

```text
target: {through: "<instance>/<name>"}
CLI:    --target through:<instance>/<name>
```

- `<instance>` is the tenant-local name of an instance **of the
  destination's tenant** whose service record carries `tun: true`;
  `<name>` is a target name that app serves. Anything else is refused
  at creation, and another tenant's instance is answered as one that
  does not exist (`oaap.core.tenant` 2.3). HTTP only, like `via`.
- **The gateway handles the call exactly as for `direct`** (2.3: caller
  by network, identity headers stripped, the destination's credential
  added) and forwards it to the tunnel app's container on that
  instance's own network, which the gateway is a member of (runtime
  2.11), at `/t/<name>/` followed by the rest of the path. The tunnel
  app sets the target's own `Host`. The consumer app's variable and
  call are those of any other destination (RFC-0033 §8).
- **The instance is asked every time the listener is written**, not
  when the destination was made. An instance that is gone, asleep
  (`state: standby`), a rehearsal, or whose record no longer carries
  `tun: true` is answered **502 with a sentence** naming it; the
  gateway never forwards to whatever container carries the name later.
  Putting the instance to sleep and waking it rewrite the listener. A
  tunnel app that is running but whose tunnel is down answers on its
  own (it knows; the platform does not).
- **Removing an instance that `through` destinations point at is
  refused** on the command line and from the portal, and the refusal
  names them — like removing a bound destination (2.1).
- **Where each fact lives** (RFC-0060 D5): the address behind the tunnel
  is the tunnel app's configuration (it can only be reached from inside
  that container, so it is nothing secret); the credential of the far
  side is the destination's secret (2.5). Neither the consumer app nor
  the tunnel app ever holds it.
- Renaming the tunnel instance breaks the destination (the name in the
  target is the old one) and the call gets the 502 sentence; the
  destination is made again under the new name.

### 2.9 The signed-in person, carried through (0.5, RFC-0066 stage 1)

An HTTP destination with `direct` target may authenticate with
**`principal_propagation`**: the platform issues, per call, a
short-lived X.509 client certificate **for the person on whose behalf
the app calls**, and presents it in the TLS handshake with the target.
The pattern is the SAP Cloud Connector's; the target trusts the
tenant's issuing CA and maps the certificate to its own user.

```json
"auth": { "type": "principal_propagation",
          "credential": "x509",
          "user": [ {"rule": "claim", "name": "sap_user"} ],
          "name_check": "sap",
          "lifetime_minutes": 10,
          "server_cert": "-----BEGIN CERTIFICATE-----…",
          "server_sha256": "<hex>" }
```

1. **Only `https` targets, only `direct`** in 0.5. `via` and `through`
   follow (RFC-0066 stage 2).
2. **The server certificate is pinned.** It is fetched when the
   destination is made, shown with its SHA-256, and stored only when
   the operator repeats that fingerprint (`--accept-sha256`). The
   platform then trusts **that certificate and nothing else** for this
   target — no public CA, no host-name match. A weak key (fewer than
   2048 bits RSA) is accepted only for a pinned certificate and is
   shown as a warning; verification is never switched off. (0.15) This
   holds for a certificate a CA **issued** (e.g. SAPNetCA_G2) as for a
   self-signed one: the pinned certificate itself is the trust anchor
   (OpenSSL `PARTIAL_CHAIN`), its issuer is never trusted -- another
   certificate of the same CA fails the handshake.
3. **One issuing CA per tenant**, made on demand by the service that
   uses it, kept like a destination secret (0600, mounted into that one
   service, not in the backup — a lost CA is replaced and imported
   again). Its certificate (public) is shown by `oaap destination ca
   --tenant <t>`. Issued certificates carry the subject
   `O=OAAP, OU=<tenant label>, CN=<backend user>` and the person's
   UUID as a SAN URI `urn:oaap:user:<uuid>`; the tenant part is fixed
   by the platform, never taken from the app or the person. The
   target's mapping rule filters on `O` and `OU` — that filter is the
   tenant border inside the target. A target may bind its rule to the
   issuer as well (SAP's `CERTRULE` does, measured 2026-10-27), so the
   rule is made from a certificate of the tenant's own CA: `oaap
   destination ca --tenant <t> --sample <NAME>` prints one, valid one
   hour, without its key.
4. **Proof of the person.** The app copies the header
   `X-OAAP-User-Assertion` (`oaap.core.identity` 2.11) from the request
   it is serving onto its call to the destination. The service checks
   its signature and lifetime, that its **audience is the calling
   instance** — known from the network (2.3), not from the app — and
   that its tenant is the destination's. Anything else is refused
   before a certificate exists. A bare user name from the app is never
   accepted.
5. **The backend user** comes from the assertion's propagated claims
   by the ordered rules in `user`; 0.5 knows the rule `claim`. No
   rule yields a name → **403 with the reason**; never a technical
   credential instead. `name_check: sap` requires `[A-Z0-9_]{1,12}`
   after upper-casing.
6. **A rule `claim` is accepted only when the claim cannot be edited by
   the person.** When the destination is made the platform reads,
   through the tenant's provider connector, who may edit that attribute
   (Keycloak: the user profile's edit permission) and **refuses** the
   rule while a person may edit their own value — otherwise the
   mechanism reduces to "type in who you want to be". What is stored
   is what the provider answered, with the time it was read.
7. **Propagation is its own grant.** A binding reaches a
   `principal_propagation` destination only with `--propagate`
   (`oaap destination bind <instance> <dest> --propagate`), recorded
   and audited separately; a binding without it is answered 403 with
   the reason. **Since 0.13 the portal grants it too**: on the instance page a
   binding of a `principal_propagation` destination shows whether it carries
   the person and offers to grant or withdraw that, by `server_admin` or the
   `tenant_admin` of the instance's tenant (the same people who bind, 2.7);
   the bind form offers the grant when such a destination is among the
   choices. The host judges the role again and writes the same audit line as
   the CLI. On every other destination the assertion header is
   **stripped** like the identity headers — it never leaves the node.
8. **Nothing is kept between calls**: no connection is reused, no
   cookie is stored by the client, `Cookie`/`Authorization` of the app
   and `Set-Cookie` of the target are dropped. A backend's logon ticket
   that came back once must never travel with the next person's call
   (measured on a4h: with a cookie store it did).
9. **Audit:** every issued certificate (time, tenant, destination,
   instance, person UUID, backend user, serial) — never the request or
   its answer. The target's own refusal (a locked or unknown user) is
   passed on as the target's answer; the platform does not guess a
   reason.
10. **The chain test (0.14, RFC-0096 stage 1).** `oaap destination check
    <name> --tenant <t>` and the button "Kette prüfen" on the portal page
    log in to the target **as the reserved test user `OAAP_CHECK`** -- the
    same name on every node, never chosen per destination or per call, never
    a person, and without an assertion. The service that holds the CA issues
    a certificate `O=OAAP, OU=<tenant label>, CN=OAAP_CHECK` with the SAN URI
    `urn:oaap:check` (no person's UUID), valid one minute and kept nowhere;
    it runs in that service through the node's own channel (`docker exec`),
    **not through any route** an instance could reach, so no app can borrow
    the test user. It makes **one GET** to the destination's check path
    (`auth.check_path`; when none is stored, `/sap/bc/ui2/start_up` for
    `name_check: sap`, else none) with no cookie, no reuse, no redirect, and
    reports each link in order, stopping at the first that breaks:
    `reach` (TCP within 15 s), `pin` (the presented certificate is the pinned
    one -- else the new fingerprint is shown and no certificate is issued),
    `ca` (the target accepts the certificate in the handshake), `mapping`
    (the answer is not 401), `user` (2xx, and where the answer is JSON with an
    `id`, that `id` is `OAAP_CHECK`; another user is reported without its
    name). Without a check path the test ends after `mapping`, `user` "not
    checked". The target's answer is read only for that `id` and is **never**
    shown, returned or stored. Every test is audited
    (`destination.propagation.check`: who, serial, each link's state). It may
    be started by `server_admin` and the tenant's `tenant_admin` -- the people
    who see the pin and load the CA (2.7.2); the check path changes with the
    destination (2.7, 2.7.1) and is validated: one path below the target,
    starting with `/`, printable, without `..` or `#`. The command exits 1
    when a link breaks. The target's administrator creates `OAAP_CHECK`
    **without any authorisation**; the rule that maps the tenant's
    certificates by CN maps it without a rule of its own.

### 2.10 A closed instance (0.6, RFC-0068 stage 2)

For an instance that is closed (`oaap.core.tenant` 2.12) a destination is the one way out, and
only one **allowed for its tenant**. An open or excepted instance is not affected.

- **Allowing** is an act of `server_admin` with a reason, recorded on the destination
  (`egress_allowed`) and in the tenant log with target and reason. Only an `http` destination
  that does not go through a tunnel app can be allowed. A value without a reason is no
  allowance.
- **Taking it back** is refused while a closed instance is bound, like removing a bound
  destination (2.2).
- **Three doors ask the same rule:** binding is refused. The listener answers a call under a
  binding that is not allowed with **403 and the sentence**, because a binding can be older
  than the closing, restored or adopted. The handover of a `tcp` destination (2.4) puts nothing
  into the container.
- **`tcp`** cannot be used by a closed instance: the app would connect by itself and has no
  route. **`through`** is a route out by construction (2.8). Both are refused.
- A rehearsal is closed in a closed tenant. Its deliberate exception (2.6) still needs an allowed
  target.

Closing a tenant, and ending an instance's exception, is refused while a binding of the
instance would be refused here; the refusal names each one. Allowing a target says that this
data may go there: the platform cannot tell what a request carries.

#### 2.10.1 Reading the target, and the AI gateway's light (0.7, RFC-0068 stage 3)

- **An allowance carries a reading.** Before it allows, the node asks the target `GET
  /v1/usage`, at the root of its host and under its own path, with the credential the listener
  would send, following no redirect and using no proxy. An answer carrying `ceiling` is an
  OAAP AI gateway (`oaap.ai.gateway` §2, §7). The reading records what came back and when; for
  a gateway also the ceiling and a fingerprint of the key (the first 16 hex characters of its
  SHA-256), never the key.
- **Allowed only:** a target that is not an OAAP AI gateway, or one whose key's ceiling is
  `green`. **Refused:** no answer, a 5xx, a 401 or 403, any other ceiling, and a `via` target,
  which the node cannot read.
- **The three doors of 2.10 also refuse** an allowance without a reading (an allowance made
  before 0.7 has none and has to be given again), a reading that refused, a ceiling other than
  `green`, and a credential whose fingerprint is not the one read.
- **`set-secret` on an allowed destination reads again at once.** A refusal replaces the
  earlier reading.
- **The listener is written again by the minute check** of `oaap.apps.runtime` while a closed
  instance exists, and replaced only when it differs. A listener file is the door of use; one
  written by older code, by hand or by a restore would otherwise hold a binding open.
- **What this cannot see:** the light is the gateway's declaration. An AI that is not an OAAP
  gateway, or one behind something that hides `/v1/usage`, is what its allowance says it is.

### 2.11 A mailbox (0.8, RFC-0072 stage 1)

A destination of kind **`smtp`** is a mailbox to send through.

- **Target.** `smtps://<host>[:<port>]` (TLS from the first byte, default
  465) or `smtp://<host>[:<port>]` (STARTTLS, **required**, default 587).
  There is no unencrypted mailbox: the password would cross the network in
  clear. The target names no user, path, query or fragment; the platform
  check of 2.1 applies to its host.
- **Fields.** `mail.from` (the sender address the server allows),
  `mail.from_name`, `mail.reply_to`; `auth` is `none` or `basic` (user +
  password). The password lives in the secret store of 2.5. Unlike a header
  secret it never reaches the gateway's configuration, so it may hold any
  printable character; control characters are refused. An empty password
  field keeps the stored one only for the same user **and the same mail
  server** (0.17.1); for another host it is asked for again, before the
  trial login, which would already send it.
- **The node's mailbox** is the `smtp` destination named `mail` of the
  default tenant, recorded by a `server_admin` (`oaap mail set`; `show`,
  `test <address>`, `clear`). `test` sends one plain mail from the host and
  prints the server's answers, never the password.
- **Realms.** Every space the node provisions through a connector that
  declares the verb `mail` gets the mailbox written in, with the tenant's
  title as the sender's name, and the space's language set to German with
  English offered (`oaap.core.tenant` criterion 22). `oaap idp mail
  <connector> --tenant <label> | --all` writes it into existing spaces. The
  write is partial (the space's name, the mail block, the language) and is
  read back; the read-back reports the password only as `masked`, `clear`
  or `absent`. A failed write does not undo the provisioning; it is said,
  with the command that writes it again. The password is therefore also
  held by the provider, and travels with an export of the space.
- **A tenant's own mailbox (0.9).** The `smtp` destination `mail` of any other
  tenant is that tenant's mailbox; its realm sends with it instead of the
  node's. It may be written by the tenant's **`tenant_admin`** (portal page
  *Nachrichten*, `oaap.core.portal` 2.15) -- the one exception to 2.7 -- and
  by `server_admin`. Because a tenant chooses where the platform connects, a
  tenant's mailbox MUST pass, at save, at test and at every write into a
  realm: the port is **465 or 587**; the name resolves to **public
  addresses only** (no private, loopback, link-local, multicast or
  container-runtime range). Saving **logs in first** and stores nothing when
  that fails. What remains is a name that turns inward after the check: the
  provider then starts a TLS handshake there, and the provider checks the
  certificate's name (measured for Keycloak 26.7.4: a server named by an
  address its certificate does not carry is refused, `No subject alternative
  names matching`). The sender's name of a tenant's own mailbox is its own;
  the node's mailbox carries the tenant's title. Removing a tenant's mailbox
  puts its realm back on the node's, or empties the realm's mail block.
- **Not to apps.** An `smtp` destination cannot be bound to an instance in
  0.8, and the node's mailbox never will be: an app that spams would burn
  the node's sender for every tenant. A tenant's own mailbox (RFC-0072
  stage 2) and binding it to apps (stage 3) come later. `smtp` is not a kind
  a manifest may declare in 0.8.
- **Egress.** The provider's own instance must reach the mail server; a
  closed default tenant (2.10) names it there.

### 2.12 A destination from a coupling (0.16, RFC-0136 §15)

Another tenant -- on this node or another -- issues a coupling ticket
(RFC-0136) of a kind whose key is a Bearer key: `platform-key`,
`app-client`, `twin-client`. The receiving tenant's administrator (2.7,
2.7.1) hands the ticket to the node (`oaap destination couple`, the page's
card „Destination aus Kopplung“); the node:

1. checks everything that can fail **before** it spends the code: the kind,
   that the redemption address is the issuer's door on the ticket's address,
   the code, the window, the name, the target rules of 2.1 and, for a
   tenant_admin, 2.7.1;
2. posts the code to the issuer's door itself. The answer's key goes into
   the secret store (2.5) and nowhere else -- not into the object, a result,
   a page or a log line;
3. makes an `http` destination: target = the ticket's address (an app
   client's: the app's address) plus an optional path below it, auth
   `bearer`, and an object `coupled` (kind, issuer place, issuer, principal,
   expiry, the addresses the ticket named).

`oaap destination recouple` / „Neu koppeln“ redeems a new ticket of the same
issuer place and kind and changes only the key; target and bindings stay.
A key that ends within 14 days, or has ended, is *coming* in the situation
picture and a line in the weekly report.

A ticket with `ca` and `pin` (an address without a publicly trusted
certificate): the redemption trusts only that certificate and checks the
pin; every call through the destination trusts only that certificate (the
reference: `tls_trust_pool` with the certificate as a file next to the
listener). A renewed certificate breaks the call loudly; a new ticket brings
the new one.

### 2.13 Another app of the same tenant, called without a person (0.17, RFC-0146 §15)

A destination MAY point at another instance of the **same tenant**:
target `app:<instance>`. The instance's app declares the one path it takes
such calls on, `services.<s>.calls` (manifest 0.31, `oaap.apps.runtime`
2.52). Rules:

1. `http` only, auth `none` only: the gateway is the only caller that reaches
   the container, so there is no credential to keep. An instance of another
   tenant is answered as one that is not there.
2. The listener drops every identity header (2.3) and the caller's own
   `Authorization` and `Cookie`, and sets `X-OAAP-Source-Instance`,
   `X-OAAP-Source-App` and `X-OAAP-Source-Tenant` itself. Every instance site
   strips these from a client, so the called app MAY believe them.
3. It strips `/destinations/<need>`, refuses a path with a `..` segment
   (400), prefixes the declared path and passes the call to the container on
   its instance network. The listener's matcher sees the cleaned path: a path
   that would leave `/destinations/<need>` gets the fallback's 403.
4. The target is asked at every write of the listener: an instance that is
   gone, asleep (standby), a rehearsal, or whose record holds no valid `calls`
   gets 502 with a sentence and no forwarding.
5. A closed instance (2.10) is refused an `app` target, and it cannot be
   allowed: the called app's own way out is not visible from the caller.
6. The calling app sees the same `OAAP_DESTINATION_<NEED>_URL` as for
   `direct`.

A `direct` target naming a container stays refused (2.1): `app:` is the one
way to an instance, and only to the path it declared.

## 3. Configuration

None beyond the objects. The listener port (8098 in the reference) is
internal and not an operator setting.

## 4. Security requirements

- **The binding, not the manifest, grants.** Declaring a need reaches
  nothing.
- **A tenant sees and binds only its own destinations.** One tenant
  cannot learn whether another tenant has a destination of a given
  name.
- **No credential in the container for HTTP.** The app never sees a
  destination secret. Handover mode says what it is on every surface.
- **Caller identity by network, on an unpublished listener,** with the
  mapping rewritten on every network change (2.3).
- **A rehearsal has no bindings** unless somebody chose one and the
  tenant's log says so.
- **Whatever joins an instance network acts as that instance.** That
  is the price of identifying the caller by network. Nothing but the
  instance's own containers and the gateway may join one. Any future
  way for a person into an instance network (RFC-0044, draft) MUST
  exclude the gateway's address on that network. Otherwise the person
  would call the instance's destinations with the platform adding the
  credential for them.
- **Known limit of the target check (2.1):** it judges the name and the
  literal address at creation time. A host name that later **resolves**
  to an internal address (DNS rebinding) is not caught. With
  `server_admin` as the only author this is the operator deceiving
  themselves. Before a tenant may author targets, the check MUST move to
  the moment of connection, or the gateway's outbound path MUST be
  filtered. **0.11** lets a tenant author targets only under 2.7.1: `https`
  with the certificate checked against the name, public addresses at save.
  Plain `http` and `tcp` targets stay the operator's for exactly this
  reason.

## 5. Conformance tests (described)

1. An instance with no binding calls `/destinations/x/` → 403 with a
   sentence; the target receives nothing.
2. After `bind`, the instance's container environment carries
   `OAAP_DESTINATION_<NEED>_URL`, and a call through it reaches the
   target with the destination's `Authorization` and the target's own
   `Host`; the `Authorization` the app sent is not the one that
   arrives.
3. A second instance, not bound, calling the first one's path from its
   own network → 403.
4. The listener does not answer on the host's addresses.
5. A binding across tenants is refused as "no such destination".
6. `remove` of a bound destination is refused and names the instances.
7. A redeploy keeps the bindings and their propagation grants (the
   gateway still forwards to connect, no `403`); `unbind` removes the
   variable and the container is recreated without it.
8. A rehearsal of a bound instance comes up without the variable and
   without the handed-over fields, and its call → 403.
9. A `tcp` binding writes the declared fields; binding it to an
   undeclared need is refused.
10. Removing an instance and creating another one that inherits its
    network range does not hand over the first one's bindings.
11. Targets `http://portal:8000/`, `http://localhost/`, and an address
    inside a current instance network are refused.
12. (0.3) A `tenant_admin` binds an instance of their own tenant to a
    destination of that tenant; the log has one `destination.bind` line
    naming them and their role. The same request for another tenant's
    instance is answered "unknown instance" and binds nothing; naming
    another tenant's destination is answered "no such destination".
13. (0.3) A user without `server_admin` or `tenant_admin`, whose request
    reached the queue by any way, binds and unbinds nothing; the log
    holds a `denied` line with their name.
14. (0.3) A request to bind a rehearsal is refused with the sentence
    that says how it is done on the node. Unbinding a rehearsal works.
15. (0.3) The page offers a destination for a need only if the need is
    declared, unbound and the destination has the same kind and the
    same tenant; on a rehearsal it offers no binding at all.
16. (0.4) `through:<x>/<name>` is refused for an instance without
    `tun: true`, for one that does not exist, for another tenant's
    instance (as "does not exist"), and for `tcp`.
17. (0.4) A bound call to a `through` destination arrives at the tunnel
    app's container as `/t/<name>/<rest>`, with the destination's
    credential and without the caller's identity headers; the consumer's
    variable has the same shape as for `direct`.
18. (0.4) With the tunnel instance asleep, removed, a rehearsal, or its
    record hand-edited to `tun: "yes"`, the call gets 502 with a
    sentence and nothing is forwarded; woken, it forwards again.
19. (0.4) Removing the tunnel instance while a `through` destination
    points at it is refused on the CLI and from the portal and names the
    destination.
20. (0.6) A closed instance has no direct route to the target. Bind a target that is not
    allowed: refused. Allow it with a reason and bind: the call reaches the target, and
    the internet and other LAN hosts stay closed. Take the allowance out by hand: the
    call gets 403 with a sentence. A `tcp` destination can be neither bound nor allowed, and
    its credential is not in the container. Close a tenant with a binding that is not allowed:
    refused, named, nothing changed.

21. (0.11) Without the right, a `tenant_admin`'s add is refused and logged
    `denied`; the switch itself is refused for a `tenant_admin` and for the
    node's own tenant. With it (set by `server_admin`, portal or `oaap tenant
    allow <label> destinations`): an `https` target on a public address is
    added with `author: tenant_admin`; `http://`, `tcp`, `via:`, a name that
    resolves to a private or container-runtime address, one that does not
    resolve and the name `mail` are refused with a
    sentence (principal propagation since 0.13: test 22). The `tenant_admin` sets the secret of and removes their own
    destination, not the operator's; another tenant stays closed; a plain
    user stays out. Switched off: the destination stays, the `tenant_admin`
    can no longer change it.

22. (0.13) The portal's first request for a `principal_propagation`
    destination stores nothing and answers with the fingerprint; the second
    without the ticked comparison, or with a fingerprint the target no longer
    presents, is refused and stores nothing; with both, the destination is
    stored pinned, with the claim rules and the result of the claim check, and
    the tenant log names the person. A `tenant_admin` without the right of
    2.7.1 is refused; with it, a public `https` target is stored with `author:
    tenant_admin`, a private one is refused. A claim the person may edit is
    refused as on the CLI.
23. (0.13) Binding a `principal_propagation` destination from the portal with
    the grant stores it on the instance (`propagate`); withdrawing it removes
    only the grant, not the binding; asking for the grant on any other
    destination is refused. A plain user and another tenant's `tenant_admin`
    are refused.
24. (0.14) Against a TLS target that asks for a client certificate: all links
    hold when it trusts the tenant's CA and answers 200 with `id` =
    `OAAP_CHECK`; the certificate reads `CN=OAAP_CHECK,OU=<tenant>,O=OAAP`,
    SAN `urn:oaap:check`, at most a minute (plus the minute back), issued by
    the tenant's CA; the request is one GET to the check path without a
    cookie.
25. (0.14) Each break stops the test there: target down -> `reach`; another
    certificate than the pin -> `pin`, with the new fingerprint and no
    certificate issued; another tenant's CA trusted -> `ca`; 401 ->
    `mapping`; 403 or another user -> `user`, the other user unnamed; no
    check path -> `user` "not checked".
26. (0.14) The target's answer appears neither in the result, nor in the audit
    line, nor on the page; every test writes one audit line with the serial.
    A destination without propagation is refused.
27. (0.14) The portal's request: the tenant's `tenant_admin` may start it
    without the right of 2.7.1, a plain user and another tenant's
    `tenant_admin` may not; changing the check path of the operator's
    destination is refused to a `tenant_admin`, of their own (2.7.1)
    allowed; a bad path is refused and nothing is tested. The connect
    service has no route for the test.

## 6. Dependencies

`oaap.core.gateway` (the listener), `oaap.apps.runtime` (2.3 platform
environment, 2.11 instance networks, 2.15 rehearsal), `oaap.core.tenant`
(ownership, audit log).

## 7. Maturity

Draft. Built in the reference 0.1.128 and measured end to end on
`oaap-test` 2026-09-25: a bound app's call arrived at an echo server
with the platform's credential, the target's own `Host`, path and
query intact, and without the `Authorization`, `X-OAAP-User` and
`X-Forwarded-For` the app had sent; another app's network on the same
path got 403; the container environment held the address and never
the secret; unbinding took the variable out of the running container.
0.2 (`via`) was built in the reference 0.1.129 and measured the same
way through a tunnel between `oaap-test` and `oaap-demo`
(`oaap.net.connector` §7): the app's variable and call were the same as
for a direct destination (RFC-0033 §8).
0.3 (portal binding) was built in the reference 0.1.132. Tested with
the real spool worker and forged requests (roles, tenants, kinds,
rehearsal) and against the real page template, then measured on
`oaap-test` 2026-09-26 through the real portal container and the real
worker, on the test instance `wegweiser`: a `server_admin` request bound
a LAN echo server in about four seconds; the running container then held
`OAAP_DESTINATION_ECHO_URL`, a call from inside it reached the target
with the target's own `Host`, and the tenant's log held one
`destination.bind` line naming the person and the role
`server_admin`. The instance page then offered "Lösen" and named the
destination. A `tenant_admin` of another tenant got 404 "instance not
found" and the binding stood; a plain user got 403 and it stood; the
`server_admin`'s unbind took the variable out of the running container
and wrote one `destination.unbind` line. **Not measured:** a
`tenant_admin` binding an instance of their OWN tenant on a node (no
instance of a non-default tenant existed there — that path is covered
by the worker test only), and a real browser session (the requests
carried the gateway's identity headers directly to the portal).
0.4 (`through`) was built in the reference 0.1.198 with tests 16–19
against faked Docker; see RFC-0060 §6 for the measurement on a node.

## Deutsche Zusammenfassung

**Was das ist.** Stufe 1 von RFC-0033. Eine **Destination** ist ein
benanntes Ziel eines Mandanten, etwa das ERP eines Kunden oder ein
Webhook-Empfänger. Der Betreiber **bindet** eine Instanz daran. Für
HTTP ruft die App eine lokale Adresse
(`OAAP_DESTINATION_ERP_URL=http://oaap-gateway-1:8098/destinations/erp/`).
Das Gateway ergänzt die Anmeldung und leitet weiter. **Die App sieht
das Geheimnis nie.** In SAP-Begriffen ist das die Destination aus dem
BTP Destination Service, nur dass die App sie nicht nachschlägt: Die
Plattform führt den Aufruf selbst aus.

**Woran das Gateway den Aufrufer erkennt.** Am Netz, aus dem die
Verbindung kommt. In jedem Instanznetz sitzen nur die Container dieser
Instanz und das Gateway. Eine Kopfzeile könnte die App frei eintippen,
die Absenderadresse einer TCP-Verbindung nicht. Gemessen auf
`oaap-test` am 25.09.: Aus dem Wegweiser-Netz passt die Anfrage, aus
dem RACI-Netz nicht, ein gefälschtes `X-Forwarded-For` ändert nichts.
Zwei Regeln sichern das ab:
- Der Port wird **nicht nach außen veröffentlicht**. Docker vergibt
  Instanznetze inzwischen auch aus `192.168.x.x`, und ein LAN-Rechner
  mit passender Adresse könnte sich sonst als Instanz ausgeben.
- Die Zuordnung Netz → Instanz wird **bei jedem Anlegen und Entfernen
  eines Netzes neu geschrieben**. Docker vergibt einen freigewordenen
  Adressbereich wieder, und eine veraltete Zuordnung würde die
  Bindungen der alten Instanz an die neue vererben.

**Nicht-HTTP (SMTP, Postgres …): Übergabe.** Die Werte kommen über die
Instanzumgebung in die Felder, die das Manifest nennt. Dabei wandert
das Geheimnis in den Container. Überall, wo die Bindung angezeigt
wird, steht deshalb „Übergabe“.

**Generalprobe.** Bindungen werden nicht mitkopiert. Die kopierte
Umgebung wird vor dem Start bereinigt. Wer trotzdem bindet, tut das
ausdrücklich, und es steht im Prüfprotokoll des Mandanten.

**Drei bewusste Abweichungen vom RFC**, jeweils mit Grund:
1. **Keine Verschlüsselung der Geheimnisse im Ruhezustand.** Das
   Gateway braucht den Klartext ohnehin auf derselben Platte, und ein
   Schlüssel direkt neben dem Chiffrat schützt nichts. Stattdessen gilt
   dieselbe Haltung wie bei den Geheimnissen der Identitätsanbieter:
   ein eigenes Verzeichnis nur für root, das kein Container einbindet.
2. **Pflege nur durch `server_admin`, noch nicht durch
   `tenant_admin`.** Ein Ziel, das ein Mandant selbst eintragen darf,
   wäre ohne eine Prüfung zum Zeitpunkt der Verbindung ein Weg in die
   internen Netze des Knotens (etwa über `http://portal:8000/`). Die
   Prüfung beim Anlegen fängt Namen und Adressen ab, aber keinen
   DNS-Namen, der später auf eine interne Adresse zeigt.
3. ~~**Das Portal zeigt an, ändert aber noch nichts.**~~ Erledigt in
   0.3, siehe unten.

**Neu in 0.2: `via`-Ziele.** Eine HTTP-Destination kann über einen
Tunnel laufen (`--target via:<tunnel>/<angebot>`, siehe
`oaap.net.connector`). Für die App ändert sich nichts: gleiche
Variable, gleicher Aufruf. Das Gateway reicht den Aufruf an den
Verbindungsdienst weiter statt an das Ziel. Nur HTTP, und nur über
einen Tunnel des eigenen Mandanten.

**Neu in 0.3: Binden im Portal.** Ein `server_admin` und der
`tenant_admin` **des eigenen Mandanten** ordnen im Portal einem
erklärten Bedarf eine Destination zu und lösen sie wieder. Der
`tenant_admin` darf das, weil er nur unter Objekten wählt, die der
Betreiber angelegt und geprüft hat. Ein Ziel selbst anlegen darf er
weiterhin nicht. Wichtig sind vier Dinge:
- **Der Knoten entscheidet, nicht die Seite.** Rolle, Mandant, Art und
  Name werden dort noch einmal geprüft, wo die Anfrage ausgeführt wird.
  Wer nichts verwalten darf, bindet nichts, und der Versuch steht mit
  seinem Namen im Protokoll des Mandanten.
- **Eine Generalprobe bindet das Portal nie.** Das bleibt eine bewusste
  Handlung am Knoten (`--rehearsal-exception`). Lösen geht.
- **Bei Übergabe (tcp) steht das Wort neben dem Knopf**, weil die
  Zugangsdaten danach im Container liegen.
- **Ein Bedarf, den das Manifest nicht nennt,** und das Anlegen neuer
  Destinationen bleiben an der Kommandozeile.

## Deutsche Zusammenfassung (0.7 — Ziel lesen, KI nur grün, RFC-0068 Stufe 3)

Bevor der Server-Admin ein Ziel für einen geschlossenen Mandanten erlaubt, fragt der Knoten das Ziel
mit dem Schlüssel der Destination. Ist es ein OAAP-KI-Gateway, nennt es die Obergrenze des
Schlüssels, und nur **grün** wird erlaubt. Ein Ziel, das nicht antwortet oder den Schlüssel
abweist, wird nicht erlaubt, ebenso ein Ziel hinter einem Connector-Tunnel. Erlaubnisse aus 0.6
wurden nie gelesen und müssen einmal neu erteilt werden. Ein neuer Schlüssel wird sofort neu
gelesen. Die minütliche Prüfung schreibt den Listener neu, damit keine alte Datei eine Bindung
offen hält.

## Deutsche Zusammenfassung (0.6 — die geschlossene Instanz, RFC-0068 Stufe 2)

Für eine geschlossene Instanz ist eine Destination der einzige Weg hinaus, und zwar nur eine,
die der Server-Admin für den Mandanten mit Begründung erlaubt hat. Das Binden wird abgewiesen, das
Gateway lehnt auch alte Bindungen im Moment des Aufrufs ab, und eine TCP-Übergabe legt nichts in
den Container. TCP und `through` gehen auf einer geschlossenen Instanz gar nicht. Wer ein Ziel
erlaubt, sagt damit: Diese Daten dürfen dorthin, denn was eine Anfrage trägt, sieht die Plattform
nicht.

## Deutsche Zusammenfassung (0.4 — `through`, RFC-0060 Stufe 1)

Neue Zielart `through:<instanz>/<name>`: Ein System hinter einem
**fremden VPN** wird über eine gewöhnliche App erreicht, die den
VPN-Client in ihrem eigenen Container hält (`tun: true`,
Laufzeit 2.23). Die Instanz muss zum **selben Mandanten** gehören und
einen Dienst mit `tun: true` haben, sonst wird das Anlegen abgelehnt —
eine fremde Instanz gilt als nicht vorhanden. Nur HTTP.

Das Gateway behandelt den Aufruf **genau wie bei `direct`** (Aufrufer am
Netz erkannt, Identitäts-Kopfzeilen entfernt, Schlüssel der Destination
ergänzt) und reicht ihn an den Tunnel-Container unter `/t/<name>/`
weiter. Die Verbraucher-App merkt keinen Unterschied. **Bei jedem
Schreiben des Gateway-Listeners wird die Instanz neu gefragt:** fehlt
sie, schläft sie, ist sie eine Generalprobe oder trägt ihr Eintrag kein
wörtliches `tun: true`, antwortet das Gateway **502 mit einem Satz** —
nie mit einem anderen Container, der später so heißt. Schlafenlegen und
Wecken schreiben den Listener neu. **Entfernen** der Tunnel-Instanz wird
an Kommandozeile und Portal abgelehnt, solange eine `through`-Destination
auf sie zeigt. **Adresse in der App, Schlüssel in der Plattform** (D5):
weder die Verbraucher- noch die Tunnel-App sieht den fremden Schlüssel.
Ein Umbenennen der Tunnel-Instanz bricht die Destination (502 mit Satz);
sie wird unter dem neuen Namen neu angelegt.

## Deutsche Zusammenfassung (0.5 — Principal Propagation, RFC-0066 Stufe 1)

Eine HTTP-Destination mit direktem `https`-Ziel kann sich mit
**`principal_propagation`** ausweisen: Die Plattform stellt je Aufruf
ein **kurzlebiges Client-Zertifikat für die angemeldete Person** aus und
zeigt es dem Ziel beim TLS-Aufbau — das Muster des SAP Cloud
Connectors. Das **Serverzertifikat des Ziels wird gepinnt** (beim
Anlegen geholt, mit SHA-256 angezeigt, erst mit `--accept-sha256`
gespeichert; danach gilt nur dieses Zertifikat, Prüfung nie
abgeschaltet). Je Mandant gibt es **eine Zertifizierungsstelle**; ihre
Zertifikate tragen `O=OAAP, OU=<Mandant>, CN=<Backend-Benutzer>` — der
Mandant kommt von der Plattform, nie von App oder Person, und der
Inhaberfilter im Ziel ist damit die Mandantengrenze. Die App reicht die
**Zusicherung** `X-OAAP-User-Assertion` weiter; geprüft werden
Unterschrift, Laufzeit, **Adressat = aufrufende Instanz** (aus dem
Netz) und Mandant. Den Backend-Benutzer liefert eine Regel `claim`
(z. B. `sap_user`) — aber nur, wenn die Person das Attribut **nicht
selbst ändern** kann; das liest die Plattform beim Anlegen über den
Konnektor nach. Kein Name → 403 mit Grund, nie ein technischer
Benutzer. Propagation ist eine **eigene Freigabe** je Bindung
(`--propagate`); an jede andere Destination geht die Zusicherung nicht
hinaus. Jedes ausgestellte Zertifikat steht im Prüfprotokoll, nie die
Anfrage.

## Deutsche Zusammenfassung (0.8 — Postfach, RFC-0072 Stufe 1)

Neue Ziel-Art **`smtp`**: ein Postfach zum Versenden. `smtps://host:465` (TLS von
Anfang an) oder `smtp://host:587` (STARTTLS, Pflicht) -- unverschlüsselt gibt es nicht.
Dazu Absender, Anzeigename, Reply-To; das Passwort im Geheimnisspeicher. **Das
Postfach des Knotens** ist das `smtp`-Ziel `mail` des Standardmandanten (`oaap mail
set|show|test|clear`, nur `server_admin`). **Jeder Realm**, den der Knoten anlegt,
bekommt es eingetragen, mit dem Mandantennamen als Absendernamen und Deutsch als
Sprache; bestehende mit `oaap idp mail … --tenant` bzw. `--all`. Nachgelesen wird das
Passwort nur als „verdeckt / im Klartext / fehlt“. Apps bekommen das Knotenpostfach
nie; das Postfach je Mandant und Apps kommen in Stufe 2 und 3.

## Deutsche Zusammenfassung (0.9 — Postfach je Mandant)

Ein Mandant kann ein **eigenes Postfach** haben; sein Realm verschickt dann damit.
Eintragen darf es sein **Mandanten-Admin** (Portal „Nachrichten“) -- die eine
Ausnahme von 2.7 -- mit Prüfungen bei jedem Speichern, Testen und Eintragen: nur
Port 465 oder 587, der Name zeigt nur auf öffentliche Adressen, Speichern
meldet sich erst an. Was bleibt, fängt das Zertifikat ab: Keycloak prüft den
Namen (gemessen). Entfernen fällt auf das Knotenpostfach zurück.

## Deutsche Zusammenfassung (0.11 — ein Mandant legt eigene Ziele an)

Der Server-Admin kann **je Mandant** einschalten, dass dessen Mandanten-Admin
Destinationen selbst anlegt (Jörgs Entscheidung vom 09.11.: eine Einstellung am
Mandanten, weil beide Richtungen Vor- und Nachteile haben). Aus ist die
Vorgabe, und für den eigenen Mandanten des Knotens gibt es den Schalter nicht.

Mit der Erlaubnis legt der Mandanten-Admin nur **`https`-Ziele** an, deren
Name beim Speichern **nur auf öffentliche Adressen** zeigt -- kein `http`,
kein `tcp`, kein Tunnel, keine internen Adressen, nicht der Name `mail`.
Ändern und entfernen darf er nur, was er selbst angelegt hat (`author:
tenant_admin`); was der Betreiber angelegt hat, bleibt dessen Sache.

Was nach der Prüfung beim Speichern bleibt, ist ein Name, der später nach
innen zeigt. Dann scheitert die Verbindung an der Zertifikatsprüfung des
Gateways: Ein Dienst im Knoten hat kein Zertifikat für einen öffentlichen
Namen. Das ist dasselbe Argument wie beim Postfach je Mandant. Nimmt der
Server-Admin die Erlaubnis zurück, bleiben die Destinationen und
funktionieren; ändern kann sie dann nur noch er.

## Deutsche Zusammenfassung (0.10 — Destinationen im Portal)

Der Server-Admin legt Destinationen jetzt auch im Portal an (Seite
„Destinationen“), setzt ihr Geheimnis und entfernt eine ungebundene — über den
Spool, vom Host erneut geprüft, mit denselben Funktionen und Prüfungen wie
`oaap destination`. Das Geheimnis steht nur in der Auftragsdatei und dann im
Geheimnisspeicher, nie auf einer Seite, im Ergebnis oder im Protokoll. Ein
Mandanten-Admin sieht die Liste seines Mandanten (was es gibt, woran es hängt),
ohne Formulare. Personen durchreichen bleibt an der Kommandozeile. Dass ein
Mandanten-Admin selbst Ziele schreibt, wartet weiter auf die Prüfung beim
Verbinden.

## Deutsche Zusammenfassung (Nachtrag 0.12)

Eine App darf jetzt erklären, dass sie **beliebig viele** http-Destinationen
nutzen kann (`any: true`). Jede wird unter ihrem eigenen Namen gebunden, und die
App findet sie alle über `OAAP_DESTINATION_*_URL`. Das Portal bietet auf der
Instanzseite eine Auswahl an, die Kommandozeile ist dafür nicht mehr nötig.
Erster Nutzer ist das KI-Gateway: Seine Bezugsquellen können jetzt Destinationen
sein, etwa der Gaming-PC hinter dem VPN-Client oder später das Gateway von
oaapi01 hinter dem Connector. Die Anmeldung ergänzt die Plattform.

**0.12.1:** Die Freigabe „trägt die Person“ (`--propagate`) an einer Bindung
übersteht jetzt ein Update der App, so wie die Bindung selbst. Vorher fiel sie
beim Update weg, und das MCP-Gateway in bec bekam 403 (gemessen auf oaapx01 am
18.11.).

## Deutsche Zusammenfassung (Nachtrag 0.14 — Kettentest, RFC-0096 Stufe 1, L23)

Ob die Kette einer Destination „Person durchreichen“ hält, prüft jetzt
`oaap destination check <name> --tenant <t>` oder der Knopf **„Kette prüfen“**
auf der Seite Destinationen. Der Test meldet sich am Ziel als der reservierte
Prüfbenutzer **`OAAP_CHECK`** an -- nie als eine Person, ohne Zusicherung --
mit einem Zertifikat der CA des Mandanten (SAN `urn:oaap:check`, eine Minute
gültig), macht einen GET auf den Prüfpfad (SAP: `/sap/bc/ui2/start_up`) und
meldet je Glied, ob es hält: erreichbar, Serverzertifikat = Pin, CA vertraut,
Zuordnung (kein 401), Benutzer. Die Antwort des Ziels wird nie gezeigt oder
gespeichert. Der Test läuft in connect per `docker exec`, nicht über eine
Route -- keine App kann den Prüfbenutzer ausleihen. Starten dürfen
server_admin und der tenant_admin des Mandanten; den Prüfpfad ändert, wer die
Destination ändern darf. Jeder Test steht im Protokoll. Im Ziel wird
`OAAP_CHECK` **ohne jede Berechtigung** angelegt.

## Deutsche Zusammenfassung (Nachtrag 0.13 — Person durchreichen im Portal, L22)

Eine Destination mit **Principal Propagation** (die angemeldete Person kommt als
kurzlebiges Zertifikat beim Ziel an, etwa in SAP) lässt sich jetzt auch im Portal
anlegen, nicht nur an der Kommandozeile. Das Pinnen des Serverzertifikats bleibt
ein bewusster Schritt: Zuerst liest die Plattform das Zertifikat und zeigt
Fingerabdruck, Inhaber, Aussteller und Ablauf -- gespeichert wird nichts. Erst
wenn die Person ankreuzt, dass sie den Fingerabdruck mit dem Administrator des
Ziels verglichen hat (SAP: STRUST), wird angelegt; die Plattform liest das
Zertifikat dabei noch einmal und lehnt ab, wenn es sich geändert hat.

Auch die **Verwaltung des Mandanten** darf das, wenn der Server-Admin ihr das
Anlegen von Destinationen erlaubt hat (2.7.1). Das ist vertretbar, weil das
Zertifikat gepinnt ist, die Zertifizierungsstelle dem Mandanten gehört und das
Ziel ihr erst vertraut, wenn dessen Administrator sie importiert.

Auf der Instanzseite zeigt die Zuordnung einer solchen Destination, ob sie die
Person trägt, und bietet an, das zu erlauben oder zurückzunehmen -- bisher ging
das nur mit `oaap destination bind … --propagate`.

## Deutsche Zusammenfassung (0.15 — gepinnte Zertifikate, die eine CA ausgestellt hat)

Ein Serverzertifikat, das eine CA ausgestellt hat (z. B. SAPNetCA_G2),
wird gepinnt wie ein selbstsigniertes: Genau dieses Zertifikat ist der
Anker, sein Aussteller nie. Bisher scheiterte der Verbindungsaufbau mit
einem solchen Server, und der Kettentest meldete das fälschlich als
fehlendes Vertrauen beim Ziel.

## Deutsche Zusammenfassung (0.16 — Destination aus Kopplung, RFC-0136 §15)

Ein anderer Mandant, auf demselben oder einem anderen Knoten, schickt ein
Kopplungs-Ticket. Der Knoten löst es selbst ein und legt daraus eine
Destination mit Bearer-Schlüssel an.

- Den Schlüssel sieht niemand.
- Bevor der Code verbraucht wird, prüft der Knoten alles, was scheitern kann.
- „Neu koppeln“ tauscht mit einem Ticket desselben Ausstellers nur den
  Schlüssel; die Zuordnungen bleiben.
- Lagebild und Wochenbericht warnen 14 Tage vor dem Ablauf.
- Trägt das Ticket ein Zertifikat, vertraut die Plattform nur diesem.

## Deutsche Zusammenfassung (0.17 — eine andere App des Mandanten als Ziel, RFC-0146 §15)

Eine Destination kann auf eine andere Instanz desselben Mandanten zeigen:
Ziel `app:<instanz>`. Erreichbar ist nur der Pfad, den deren Manifest mit
`calls` freigibt (Node-RED: `/dienst`).

- Es geht keine Person mit, auch kein Schlüssel des Aufrufers.
- Das Gateway setzt selbst, wer ruft (`X-OAAP-Source-Instance`, `-App`,
  `-Tenant`); darauf kann sich die gerufene App verlassen.
- Pfade mit `..` werden abgelehnt.
- Fehlt die Instanz, schläft sie oder ist sie eine Generalprobe, kommt 502
  mit einem Satz.
- Eine geschlossene Instanz ruft keine andere App.
