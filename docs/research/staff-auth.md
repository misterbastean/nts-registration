# Staff sign-in options for a Bun/Hono app

**Ticket:** [#5 — Staff sign-in options for a Bun/Hono app](https://github.com/misterbastean/nts-registration/issues/5)
**Date:** 2026-12-06
**Stack:** Bun + Hono + React/Vite + Drizzle + Postgres in a single container, mirroring the sibling
`quick-concessions` repo.

Everything below is checked against primary sources: vendor documentation, the library's own docs, and
the NIST authenticator guidelines. Sources are numbered in [Sources](#sources) and cited inline as `[S1]`.

---

## What the decision actually has to satisfy

From the map ([#3](https://github.com/misterbastean/nts-registration/issues/3)) and `GLOSSARY.md`:

- **3–10 Staff**, in two kinds: **admin** and **coordinator**.
- **Staff accounts are a staff-editable surface.** An admin adds and removes coordinators from the UI,
  not from a deploy. This is the constraint that most of the hosted-provider options struggle with.
- **Nobody else signs in.** Guests, Volunteers and Agency coordinators have no account; the public
  registration forms are unauthenticated by design.

Restating the two load-bearing constraints, since they decide the whole comparison:

1. **One source of truth for "who is Staff".** If accounts live in a third-party dashboard *and* a role
   lives in our Postgres, adding a coordinator becomes a two-place operation and removing one becomes a
   thing you can half-do.
2. **Sign-in must not depend on anything the Event also depends on.** Every new runtime dependency
   (an identity SaaS, an email provider) is another thing that can be down during the week registration
   is open, and another credential in the church's hands.

Out of scope here: abuse protection on the public forms (that is a "Not yet specified" line on the map,
not a Staff problem).

---

## Prior art: `quick-concessions` already ships most of option 1

The stack being mirrored has a working password sign-in. This is not a greenfield build — it is a port
plus one durability fix:

| Sibling file | What it does | Port as-is? |
| --- | --- | --- |
| `src/utils/password.ts` | argon2id hash/verify via `Bun.password` [S18] | Yes, minus the `USE_HASHING=false` escape hatch |
| `src/middleware/auth.ts` | `getCookie(c, 'sessionId')` → session lookup → `requireRole(minimumRole)` [S18] | Yes; roles become `admin`/`coordinator` |
| `src/utils/sessionManager.ts` | In-memory `Map` session store, with `deleteAllForUser()` for bulk revocation [S18] | **No** — move to Postgres |
| `src/utils/rateLimiter.ts` | Hand-rolled fixed-window limiter, 5/hour on password reset [S18] | Yes, retarget at sign-in attempts |
| `src/utils/mailer.ts` | `Mailer` interface with `ResendMailer` / `ConsoleMailer` / `TestMailer` [S18] | Yes — and it is what makes option 2 cheap |

Two things in that repo should **not** be carried over:

- `USE_HASHING=false` silently stores and compares plaintext passwords [S18]. It is a dev convenience
  with a production-shaped footgun; the new repo should not have the flag at all.
- The in-memory session store means **every container restart signs every Staff member out** — its own
  comment says "Allows for future implementation with database storage" [S18]. During Event week, with
  deploys and a `docker compose restart`, that is a real annoyance for 3–10 people and a total
  non-starter if the container ever runs more than one replica.

That prior art is the single biggest input to the cost column below: option 1 is not "build auth", it is
"write two tables and a login route".

---

## Option 1 — Cookie sessions with passwords hashed in Postgres

`Bun.password.hash()` defaults to argon2id and encodes the result in PHC format
(`$argon2id$v=19$m=65536,t=2,p=1$…`); `Bun.password.verify()` reads the algorithm out of the stored hash,
so a future move to bcrypt or a higher cost factor is a rehash-on-next-login, not a migration [S2].
Hono's cookie helper sets `httpOnly`, `secure`, `sameSite`, `maxAge`, `expires` and the `__Host-` /
`__Secure-` prefixes, and **throws** when a prefix is used incorrectly — for example `__Host-` without
`secure`, or with a `path` other than `/`, or a `maxAge` above 400 days [S1]. Hono's `csrf()` middleware
rejects unsafe methods carrying form content types unless `Origin` or `Sec-Fetch-Site` says same-origin,
which is exactly the check a cookie-session app needs on its login POST [S3].

### What the app must store

```sql
staff    (id, email UNIQUE, name, role,            -- 'admin' | 'coordinator'
          password_hash, password_changed_at,
          disabled_at, created_at)
session  (id, token_hash UNIQUE, staff_id REFERENCES staff,
          created_at, last_seen_at, expires_at, revoked_at)
```

- Store `password_hash` as the PHC string argon2id produces [S2] — never the password.
- Store a **hash of the session token**, not the token. A database dump should not yield live sessions.
- NIST 800-63B-4 requires the salt to be ≥32 bits, the hash to come from an approved password hashing
  scheme, a stored reference to the scheme and cost factor, and — recommended — a second keyed hash with
  a key held separately from the hashes. argon2id's PHC string carries algorithm, params and salt, which
  satisfies the first three out of the box [S2][S4].
- Optional `login_attempt` rows (email, at) if you want the throttle to survive a restart. The sibling's
  in-memory limiter does not, and says so [S18].

Session lifecycle rules that are *requirements*, not preferences, per NIST §5.1.1: the session secret is
minted in direct response to an authentication event, comes from an approved random generator, is at
least 64 bits, is invalidated on logout, and times out — for AAL1 the recommended overall timeout is 30
days [S4]. A v4 UUID (`crypto.randomUUID()`, as the sibling uses [S18]) clears the 64-bit floor
comfortably.

### What the operator must run

Postgres and the app. Nothing else. One bootstrap concern needs a decision: the **first admin** cannot
be created through the UI, because creating accounts requires being an admin. That is a seed script or a
required `ADMIN_EMAIL`/`ADMIN_PASSWORD` env var on first boot, and it needs a password-reset escape hatch
(a CLI script that writes a new `password_hash`) for the case where the only admin forgets theirs.

### Revoking a coordinator when they leave

`UPDATE staff SET disabled_at = now()` plus `DELETE FROM session WHERE staff_id = …` (or a
`session_epoch` integer on the Staff row that the middleware compares against). It takes effect on the
next request, from the admin screen, with no deploy and no third party involved. This is the cleanest
revocation story of the four options.

### When email deliverability is poor

It does not degrade. Nothing in sign-in touches email. Password reset does — if you build self-service
reset — but the fallback is an admin pressing "reset password" in the UI, which is an in-person
conversation that this population of users has anyway.

### Implementation cost for a ~2-week build

**About half a day to a day**, because most of it exists in the sibling repo [S18]. The four Drizzle
tables/columns (two tables), the login and logout routes, the `requireAuth`/`requireAdmin` middleware,
the throttle — all ported. The admin "Staff accounts" screen is required by
[#12](https://github.com/misterbastean/nts-registration/issues/12) regardless of which option wins, so
it is not a cost of this decision.

Residual cost is the part the sibling got wrong: moving sessions into Postgres, and not shipping the
`USE_HASHING` flag.

### Known weakness

Passwords are not phishing-resistant [S4], and church Staff will reuse a password from somewhere else.
The mitigations are cheap and are *requirements* under NIST: a blocklist check against known-compromised
passwords at set-time, a 15-character minimum for a single-factor password, no composition rules, no
forced rotation, and server-side rate limiting of failed attempts [S4]. The sibling repo implements none
of the blocklist/length rules today [S18], so this is net-new work either way — maybe a couple of hours.

---

## Option 2 — Magic link or email OTP

### What the app must store

```sql
staff       (id, email UNIQUE, name, role, disabled_at, created_at)   -- no password_hash
login_token (id, token_hash UNIQUE, staff_id, expires_at, consumed_at,
             requested_ip, requested_at)
```

Plus a mailer and a template. The token is a bearer credential in an inbox: single-use, short-lived,
hashed at rest, and deleted on use — SimpleWebAuthn's own guidance for the analogous WebAuthn challenge
is explicit that you must delete it even when verification fails, "to prevent replay attacks" [S7].

### What the operator must run

Postgres, the app, **and a transactional email path the church controls**:

- A sending domain you own, verified with the provider. Resend requires you to add and verify at least
  one domain before it will send anything, and recommends a dedicated subdomain so transactional mail
  keeps its own reputation separate from anything else the church sends [S5].
- SPF or DKIM on that domain. Gmail has required SPF *or* DKIM from all senders since 1 February 2024,
  and SPF + DKIM + DMARC from bulk senders; unauthenticated mail "might be marked as spam or rejected"
  [S6].
- Somebody to watch the provider's dashboard for bounces when 10 Staff all try to sign in on a Sunday
  morning.

The `Mailer` abstraction in the sibling repo already wraps Resend with `Console` and `Test` variants
[S18], so the code side is genuinely small. The operational side is not.

### Revoking a coordinator

Same as option 1 (`disabled_at` + delete sessions + delete outstanding tokens). Clean. The catch is that
"revoked" and "cannot get in" differ: a Staff member who still holds an unexpired link is fine, but a
Staff member whose *only* way in is email is only as revocable as their inbox access — which, for a
church role account, is sometimes shared.

### When email deliverability is poor

This is the option's failure mode, and it is total: **poor deliverability means Staff cannot sign in at
all**, including the admin who needs to fix capacity during registration. There is no second path unless
you also built option 1 as a fallback — at which point you have built option 1 plus option 2.

NIST is not neutral here: "Email **SHALL NOT** be used for out-of-band authentication because it may be
vulnerable to: access using only a password; interception in transit or at intermediate mail servers;
rerouting attacks, such as those caused by DNS spoofing" [S4]. That prohibition is about email as an
*out-of-band authenticator* (i.e. as a second factor), and NIST carves out that confirmation codes sent
to validate an address "are not authentication processes" [S4] — so this is not a rule that forbids a
magic-link login at AAL1. It is, however, a clear statement from the standards body that email is a weak
channel to hang authentication on, and it caps what you can ever claim about the design afterwards.

### Implementation cost for a ~2-week build

**Roughly 1.5 days net-new** on top of the shared scaffolding: token table, token mint/consume, expiry,
rate limiting on *both* request and consume, the email template, and the support burden of "I didn't get
the email". If it is the *only* factor, add the cost of a fallback, because you will need one.

---

## Option 3 — Passkeys / WebAuthn as the only factor

### What the app must store

A credentials table shaped as SimpleWebAuthn documents it [S9]:

```sql
passkey (id TEXT UNIQUE,                 -- base64url credential id, indexed
         staff_id REFERENCES staff,
         public_key BYTEA,               -- raw bytes
         counter BIGINT,                 -- signature counter
         transports TEXT,                -- csv: internal|hybrid|usb|nfc|ble
         device_type TEXT,               -- 'singleDevice' | 'multiDevice'
         backed_up BOOLEAN,
         webauthn_user_id TEXT)          -- opaque, avoids leaking staff ids to authenticators
```

Plus somewhere to keep the challenge between options-generation and verification, and — because a
ceremony is not a session — the same session table as option 1.

The ceremony itself is four library calls: `generateRegistrationOptions()` →
`verifyRegistrationResponse()`, then `generateAuthenticationOptions()` → `verifyAuthenticationResponse()`,
with `expectedOrigin` and `expectedRPID` both pinned [S7][S8]. Passkey-shaped settings are
`residentKey: 'required'` and `userVerification: 'preferred'` on registration [S7], and
`allowCredentials: []` on authentication to get usernameless sign-in from a browser autofill list [S7].

### What the operator must run

Postgres, the app, and **a stable domain over HTTPS**, because `rpID` and `origin` are bound into every
credential: change the portal's hostname and every passkey stops working [S8]. This intersects with
[#10](https://github.com/misterbastean/nts-registration/issues/10) (hosting target and domain): the
domain becomes load-bearing for authentication in a way it is not for options 1 and 2.

`rpID = 'localhost'` and `http://localhost:PORT` are explicitly valid for development [S8], so local dev
and Playwright e2e are fine.

### Revoking a coordinator

Delete their `passkey` rows and set `disabled_at`. Immediate and total — and this is the option that is
*most* immune to credential-sharing, because there is no password to hand over.

The reverse operation is the problem. **Adding a Staff member requires a registration ceremony on a
device that supports passkeys**, and replacing a lost phone requires another one. There is no
"admin sets a temporary password and emails it". A staff member who loses their phone at 7pm the night
before the Event is locked out until someone with admin rights is physically with them.

Minimum platform versions for synced passkeys are Apple iOS 16 / macOS 13 (Safari only) and Android 9+
[S7]; FIDO2 security keys are unaffected. A church laptop running an older macOS, or a shared Windows
machine with Windows Hello never configured, is exactly the population where this gets awkward — and
`browserSupportsPasskeys()` exists precisely because support is not universal [S7].

### When email deliverability is poor

Sign-in does not care — no email involved. Recovery does. With no password and no email, the only
recovery path is admin-mediated re-enrollment, and if the admin is the person who lost their device you
have a physical-world problem. SimpleWebAuthn's own docs reach for a different answer: registration
should be bootstrapped by verifying "ownership of a unique point of contact", and a magic link to an
email address "is a particularly simple solution" that performs double duty as an account-recovery path
in case of device loss [S7].

### Implementation cost for a ~2-week build

**2–3 days**: two ceremonies, challenge storage with single-use semantics, the credential table, the
usernameless sign-in UX, and a recovery flow that a non-technical admin can drive. Plus ongoing support
cost that does not show up in the estimate — every new Staff member and every new phone is a ceremony.
The library is good and the server code is short; the cost is in the recovery and support surface, not
in the cryptography.

**As the only factor, this is the wrong answer for this population.** As an *additional* factor on top of
option 1, it is cheap later: the same four calls, plus a `passkey` table, plus an "add a passkey" button
in the staff account screen.

---

## Option 4 — Hosted identity provider (Clerk / Auth0 / WorkOS)

All three now sell the same shape: hosted sign-in UI (or a component library), your choice of email
code, email link, password, social, passkeys, MFA; users live in their system; you get a session token
and verify it per request.

At 3–10 Staff, **price is not the differentiator** — all three are free at this size:

| Provider | Free tier at our size | First paid step | Notes for 3–10 Staff |
| --- | --- | --- | --- |
| **Clerk** | Hobby, $0, 50,000 monthly retained users per app | Pro, $25/mo ($20/mo billed annually) | Passkeys and MFA are **Pro-only**; Hobby has a **fixed 7-day session lifetime** and keeps "Secured by Clerk" branding [S10] |
| **Auth0** | Free, $0, up to 25,000 MAU, passkeys included | Essentials, $35/mo | Email workflow (templates/customisation) is **not** in Free; the built-in email sender is not for production [S10b][S14] |
| **WorkOS (AuthKit)** | $0, up to 1,000,000 monthly active users | $2,500/mo per additional 1M users | **Custom domain is $99/mo** — without it Staff sign in on a WorkOS-hosted domain [S15] |

(The three "dashboard seats" limits — 3 on Clerk Hobby, 3 on Pro, 10 on Business [S10] — are seats in
*Clerk's own dashboard*, not your end users. Ten church Staff cost $0.)

Integration cost is low and Clerk now has a first-party Hono server SDK, `@clerk/hono`, exposing
`clerkMiddleware()` and `getAuth(c)` [S11]. Auth0 and WorkOS are the same shape with different SDKs.

### What the app must store

A `staff` table — `(id, idp_user_id UNIQUE, email, name, role, disabled_at)` — and nothing else. No
password hash, no session table, no reset tokens.

**This is the important nuance: the provider does not remove the staff table.** The glossary's
admin/coordinator split, and the map's "what happens to records they created", are ours. The IdP stores
*who can authenticate*; we still store *what they are allowed to do*. What you actually save is the
credential machinery — hashing, sessions, reset tokens, throttle.

### What the operator must run

A third-party SaaS account plus:

- API keys in the container's environment (`CLERK_SECRET_KEY` / `CLERK_PUBLISHABLE_KEY` for Clerk
  [S11]) — secrets that must be rotated by someone, and an account whose owner may be a volunteer.
- Clerk's or Auth0's JavaScript on the sign-in page, from their CDN.
- DNS work if you want a custom domain: $99/mo at WorkOS [S15], included on Clerk Hobby [S10], one custom
  domain on Auth0 Free with credit-card verification [S10b].
- An external SMTP provider anyway, if any flow sends email. Auth0's built-in email provider "does not
  support production use": it caps at 10 emails per minute, forces `no-reply@auth0user.net` as the From
  address, and blocks custom templates [S14]. WorkOS similarly wants a custom email provider for
  branded mail [S16].

### Revoking a coordinator

Delete or ban the user in the provider's dashboard or API. Clerk has this as a first-class product
surface — "Invite-only" access mode, where users are added by invitation or manual creation and the
public sign-up form is hidden [S12]; WorkOS documents the same pattern with sign-ups disabled per
environment and invitations issued from the dashboard or API [S17].

The failure mode is **two places to revoke**. The IdP user must be removed *and* our `staff` row must be
disabled, or the two disagree: an ex-coordinator can still authenticate (IdP not updated) or a current
one is invisible to the app (row not updated). Live sync means a webhook endpoint — `verifyWebhook()` in
`@clerk/hono` [S11] — which is another moving part to own, test, and monitor. And if the app mints its
own session cookie after verifying the IdP token, revocation is only as fast as your own session table,
unless you validate the token on every request.

### When email deliverability is poor

Depends on the flow chosen inside the provider: password sign-in is unaffected; email-link sign-in
inherits exactly option 2's failure mode. But now the operator has *less* visibility, because the bounces
land in a vendor's dashboard rather than in your own mailer logs.

### Implementation cost for a ~2-week build

**Half a day to a day** for the integration itself, plus real but uncounted work: reconciling IdP users
into the `staff` table (webhook or a JIT-on-first-login path), deciding what happens when a coordinator
is deleted in the IdP but not in the app, and wiring environment keys into the container and the e2e
setup.

It is roughly the same integration cost as option 1 and strictly more moving parts. What it buys is: you
never write password storage, and you get passkeys/MFA as a checkbox instead of a project.

---

## Comparison

| | 1. Cookie session + argon2id | 2. Magic link / email OTP | 3. Passkeys only | 4. Hosted IdP |
| --- | --- | --- | --- | --- |
| **App stores** | `staff` + `session` + password hash | `staff` + `login_token` | `staff` + `passkey` + challenge store + `session` | `staff` (with `idp_user_id`) |
| **Operator runs** | Postgres only | Postgres + verified sending domain (SPF/DKIM, ideally DMARC) | Postgres + a fixed HTTPS domain (rpID is baked into credentials) | Postgres + SaaS account + API keys + DNS + SMTP for email flows |
| **Revoke a coordinator** | disable + delete sessions; instant, in-DB | same, plus kill outstanding tokens | delete passkeys; instant for them, cost is the re-enrollment | revoke in IdP *and* in `staff` — two places, or they diverge |
| **Poor email** | unaffected | **locked out entirely** | unaffected (recovery is not) | depends which flow; visibility is worse |
| **New coordinator** | admin types a password in the UI | admin invites by email | **needs a device ceremony** | invite by email; role set in our UI |
| **Cost, 3–10 Staff** | $0 | $0 + email provider (Resend free tier) | $0 | $0 (Clerk Hobby / Auth0 Free / AuthKit free); $99/mo for a WorkOS custom domain [S10][S10b][S15] |
| **Build cost** | ~½–1 day (mostly a port) | ~1.5 days | ~2–3 days + support | ~½–1 day + reconciliation |
| **New failure mode** | password reuse / phishing | email delivery | device loss | vendor outage, key custody, split identity |

---

## Recommendation

**Option 1: cookie sessions, argon2id via `Bun.password`, session rows in Postgres, Hono's cookie helper
and `csrf()` middleware.**

Why this one:

1. **It is the only option whose cost is mostly already paid.** `password.ts`, `auth.ts` and
   `rateLimiter.ts` exist in the sibling repo and port directly [S18]. The remaining work — two Drizzle
   tables, two routes, a middleware — is smaller than any other option's *integration* cost, and much of
   it is not attributable to this decision at all because the admin "Staff accounts" screen is required
   by [#12](https://github.com/misterbastean/nts-registration/issues/12) either way.
2. **It has no runtime dependency beyond Postgres.** No email deliverability, no third-party uptime, no
   CDN on the login page, no second dashboard. For a portal that opens for a few weeks a year and is run
   by a church, that is the property that matters most.
3. **Revocation is a database write, in the admin UI the map already requires.** One place, immediate,
   auditable — and it answers the "what happens to records they created" question cleanly, because the
   `staff` row survives while the credential is disabled.
4. **It leaves the door open.** Passkeys are a later, additive change: same four SimpleWebAuthn calls,
   one more table, an "add a passkey" button. Every Staff member who sets one up stops needing a
   password, and the password remains as the recovery path. That is strictly better than passkeys-only,
   and it is the escape hatch if the church later wants phishing-resistant sign-in.

The implementation notes that make it *correct* rather than merely cheap:

- Minimum 15 characters for a single-factor password, no composition rules, no forced rotation, a
  blocklist check at set-time, and rate-limited failed attempts — all NIST requirements [S4], none of
  which the sibling repo does today [S18].
- Cookie: `httpOnly`, `secure`, `sameSite: 'Lax'`, `path: '/'`, and the `__Host-` prefix. The helper
  enforces the prefix rules for you and throws on misuse [S1].
- Store a hash of the session token, rotate it on login, and expire the session server-side (30 days
  is the AAL1 recommendation [S4]) rather than trusting `maxAge`.
- Mount `csrf()` on the sign-in POST [S3].
- No `USE_HASHING` flag [S18].

## What would make this wrong

- **The church already gives Staff Google Workspace or Microsoft 365 accounts.** Then delegated sign-in
  is right: revocation follows the directory the church's IT already maintains, and nobody has to learn
  a new password. That points at OIDC/SSO — which is option 4's territory, or a plain OIDC client
  against the church's tenant, and it makes the "two places to revoke" objection disappear because the
  directory *is* the authority.
- **The church's safeguarding or insurance policy requires MFA (or phishing-resistant MFA) for admin
  access.** Passwords alone then fail review. The cheap answer is still option 1 *plus* passkeys as a
  second factor, not passkeys-only; the buy-vs-build answer is option 4.
- **The admin cannot be trusted with account management.** The map makes staff accounts a UI surface,
  which assumes an admin who can add and remove coordinators and reset a password. If in practice the
  developer ends up holding that role, a hosted provider's dashboard is a better mallet than a Postgres
  console — and option 4 becomes the safer operational choice even at higher coupling.
- **Staff count grows past a handful, or a second church/tenant appears.** Every cost argument above
  assumes 3–10 people and one Event. At 50+ users with per-tenant roles, the credential machinery stops
  being a morning's work and the hosted providers start earning their fee.
- **Self-service password reset turns out to be a hard requirement.** If "I forgot my password" must be
  resolvable without another Staff member, you need email anyway — and at that point the honest version
  of this decision is "option 1 for sign-in, email for reset", using the `Mailer` that already exists
  [S18], with the email path explicitly *not* on the critical sign-in path.

## Left for #12 (admin surfaces, staff permissions, and sign-in)

- Bootstrap of the first admin: seed script vs. env var vs. one-shot CLI.
- Whether password reset is admin-mediated (recommended) or self-service by email.
- Whether the staff account screen offers "add a passkey" in the first build or later.
- Session timeout: 30 days overall is the NIST AAL1 recommendation [S4]; shorter is friendlier to a
  church that shares laptops.

---

## Sources

| # | Source | Used for |
| --- | --- | --- |
| S1 | Hono, *Cookie Helper* — <https://hono.dev/docs/helpers/cookie> | `setCookie` options, `__Host-`/`__Secure-` enforcement and thrown errors, 400-day `maxAge` limit |
| S2 | Bun, *Hashing* — <https://bun.com/docs/api/hashing> | `Bun.password.hash` default argon2id, PHC encoding, params, `verify` auto-detecting the algorithm |
| S3 | Hono, *CSRF Protection* — <https://hono.dev/docs/middleware/builtin/csrf> | Origin + Sec-Fetch-Site checks, which requests are validated; also the index of Hono's built-in middleware (no rate limiter among them) |
| S4 | NIST SP 800-63B-4, *Digital Identity Guidelines: Authentication and Lifecycle Management* (Aug 2025) — <https://pages.nist.gov/800-63-4/sp800-63b/> | 15-char single-factor minimum, blocklist, no composition/rotation rules, rate limiting, salt ≥32 bits, session-secret rules and AAL1 30-day timeout (§5.1.1), the "Email SHALL NOT be used for out-of-band authentication" prohibition (§3.1.3) |
| S5 | Resend, *Verified Domains* — <https://resend.com/docs/dashboard/domains/introduction> | Domain must be added and verified before sending; recommendation to send from a subdomain |
| S6 | Google, *Email sender guidelines* — <https://support.google.com/a/answer/81126> | SPF or DKIM required of all senders since 1 Feb 2024; SPF + DKIM + DMARC for bulk senders; unauthenticated mail may be rejected or marked spam |
| S7 | SimpleWebAuthn, *Passkeys* — <https://simplewebauthn.dev/docs/advanced/passkeys> | `residentKey: 'required'`, `userVerification: 'preferred'`, `allowCredentials: []`, `browserSupportsPasskeys`, device minimums (iOS 16 / macOS 13 Safari-only / Android 9+), challenge must be deleted to prevent replay, magic link as the bootstrap-and-recovery point of contact |
| S8 | SimpleWebAuthn, *@simplewebauthn/server* — <https://simplewebauthn.dev/docs/packages/server> | The four ceremony calls, `expectedOrigin`/`expectedRPID`, rpID/origin constants, `localhost` valid for dev, post-registration and post-authentication responsibilities |
| S9 | SimpleWebAuthn, *@simplewebauthn/server* — Passkey type — same page as S8 | Credential table shape: `id` TEXT indexed, `publicKey` BYTEA, `counter` BIGINT, `transports`, `deviceType`, `backedUp`, `webauthnUserID` |
| S10 | Clerk, *Pricing* — <https://clerk.com/pricing> | Hobby $0 / 50k MRU / 3 dashboard seats / fixed 7-day session / branding retained; Pro $25/mo ($20 annual) with passkeys and MFA; Business $250–300/mo |
| S10b | Auth0, *Pricing* — <https://auth0.com/pricing> | Free up to 25,000 MAU with passkeys included; Essentials $35/mo; Professional $240/mo; Email Workflow not included on Free; 1 custom domain with credit-card verification |
| S11 | Clerk, `@clerk/hono` (npm) — <https://www.npmjs.com/package/@clerk/hono> | First-party Hono server SDK: `clerkMiddleware()`, `getAuth(c)`, `verifyWebhook()` |
| S12 | Clerk, *Restricting access* — <https://clerk.com/docs/guides/secure/restricting-access> | Invite-only access mode, manual user creation, allowlist/blocklist as paid production features |
| S13 | WorkOS, *Pricing* — <https://workos.com/pricing> | AuthKit free to 1M MAU, $2,500/mo per additional 1M, custom domain $99/mo |
| S14 | Auth0, *SMTP Email Provider Overview* — <https://auth0.com/docs/customize/email/smtp-email-providers> | Built-in email provider "does not support production use": 10/minute, fixed `no-reply@auth0user.net` From, no custom templates |
| S15 | WorkOS, *Pricing* — same page as S13 | Custom domain priced at $99/mo for AuthKit, Admin Portal and email sender address |
| S16 | WorkOS, *Magic Auth* — <https://workos.com/docs/authkit/magic-auth> | Six-digit one-time code, 10-minute expiry, AuthKit-hosted UI, custom email provider optional |
| S17 | WorkOS, *Invite-only signup* — <https://workos.com/docs/authkit/invite-only-signup> | Disabling sign-up per environment; invitations from dashboard or API |
| S18 | `misterbastean/quick-concessions` — `src/utils/password.ts`, `src/middleware/auth.ts`, `src/utils/sessionManager.ts`, `src/utils/rateLimiter.ts`, `src/utils/mailer.ts` | Prior art: argon2id hashing, cookie + role middleware, in-memory session store with `deleteAllForUser`, fixed-window limiter, `Mailer`/Resend abstraction |

All sources retrieved 2026-12-06.
