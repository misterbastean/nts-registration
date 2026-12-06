# Re-signing the media release without an account

Research note for the wayfinder ticket: *a Guest's media release is signed at registration and the
acceptance is never editable afterwards — how does a person later sign only the media release, with no
public account?*

Every external claim cites the source that owns it, numbered `[S1]`–`[S19]` against the
[source list](#source-list). Claims about our own two repos cite the file that makes them true.

**Coverage caveat up front:** there is no vendor to research here. The legal half of this question is
US e-signature law, which is published in full and is cited directly; the security half is OWASP and
NIST guidance, also published. What is *not* published is what this particular church's counsel will
accept, or which state's version of the Uniform Electronic Transactions Act applies — those are
[gaps](#gaps), not something to infer. The accessibility half is WCAG 2.2, cited by success criterion.
The rest of the note is design reasoning against the sibling `quick-concessions` stack and is labelled
as such where it appears.

---

## 1. What the decision actually has to satisfy

From `GLOSSARY.md` and the media-release context:

- **No public accounts.** Guests, parents/guardians, and Agency coordinators have no account; only
  Staff do. So "log in and sign it later" is off the table before the comparison starts.
- **The media release is one consent document per Guest.** Not a form, not a questionnaire — a single
  consent with a signer.
- **The acceptance is never editable afterwards.** Fixing or re-signing means *adding* a record, never
  mutating one. That is the constraint that decides the data model in §5.
- **The wording changes year to year**, so an acceptance must record which wording was accepted.
- **The population includes screen-reader and large-text users**, so the signing page is a first-class
  accessibility surface, not a nice-to-have.

What the person must be able to do: open something, read the release, type their name, say how they
are related to the Guest, and accept — without re-entering the application.

With no account, the only thing that can authorise that action is **something the person holds**.
OWASP's canonical treatment of exactly this shape is the reset-token section of the Forgot Password
Cheat Sheet: tokens must be "randomly generated using a cryptographically safe algorithm", "linked to
an individual user in the database", "invalidated after they have been used", "stored securely", and
must "expire after an appropriate period" [S1]. NIST calls the same construct a *look-up secret* and
makes two of those rules mandatory: "A secret from a look-up secret authenticator SHALL be used
successfully only once", and "Verifiers SHALL store look-up secrets in a form that is resistant to
offline attacks… in a hashed form using an approved hashing function" [S3].

Those five properties — random, DB-linked, single-use, hashed at rest, expiring — are the requirement
set for §3, §4 and §6.

## 2. The pattern already shipped in the sibling repo

This is not a greenfield design. `quick-concessions` already implements a single-use, expiring,
hashed-at-rest, URL-token flow for password reset, and it is close enough to port:

| Sibling file | What it already does | Port for the media release? |
| --- | --- | --- |
| `src/routes/auth.ts` | 32 random bytes from `crypto.getRandomValues`, hex-encoded; SHA-256 hash stored in `passwordResetTokenHash`; one-hour expiry; consumed inside a single `UPDATE … WHERE tokenHash = ? AND expiresAt > now() … RETURNING` so the second attempt matches zero rows | **Yes** — this is the whole mechanism |
| `src/db/schema.ts` | `passwordResetTokenHash` + `passwordResetExpiresAt` columns, with the pair nulled after use | **Yes**, but as their own table (§8), because a Guest can have several over a season |
| `src/routes/client.ts` | `Referrer-Policy: no-referrer` on the `/reset-password` shell | **Yes**, on the signing page |
| `src/utils/config.ts` | `getAppBaseUrl()` builds email links from `APP_BASE_URL` and "is intentionally never derived from the request's `Host` header, which is attacker-controllable" | **Yes** — and it matches OWASP's "Don't rely on the Host header while creating the reset URLs to avoid Host Header Injection" [S1] |
| `src/utils/rateLimiter.ts` | In-process fixed-window limiter, with an honest comment that state is lost on restart | **Conditionally** — see §6.4 |
| `src/utils/mailer.ts` | `Mailer` interface with `ResendMailer` / `ConsoleMailer` / `TestMailer` | **No**, not on the critical path — see §4 |

Two things in that flow are reset-specific and must **not** be copied: an `hour` is the right lifetime
for a password reset and probably the wrong one for a release a coordinator has to physically hand
over (§6.2), and `Referrer-Policy` alone does not protect a capability URL — the spec that defines
`no-referrer` says so in the same breath as recommending it: "there are other ways for capability URLs
to leak, and controlling the referrer is not enough to control all those potential leaks" [S10].

## 3. Signed link or stored token

Two implementations of the same idea.

**HMAC-signed URL.** The link carries its payload — `guestId`, `versionId`, `exp` — plus an
HMAC over them, keyed by a server secret. Hono can mint this with `sign()` / `verify()` from
`hono/jwt`, which is HS256 by default and validates `exp`, `nbf`, `iat`, `iss` and `aud` on
verification [S13]. Verification needs no database read of a token table.

**Random token stored in the database.** 32 random bytes, base64url-encoded, the SHA-256 of which is
a unique column. The payload lives in the row, not the URL.

| | HMAC-signed URL | Random token in Postgres |
| --- | --- | --- |
| **What the DB holds** | nothing extra *for the token* | one `text` column + unique index |
| **Expiry** | in the payload; `exp` is checked for you [S13] | a `timestamptz` column compared in `WHERE` |
| **Revocation** | **not possible** without a denylist — and OWASP's own note is that "if your application implements such a deny list, user sessions won't be completely stateless anymore which might defeat the benefits" [S2] | `UPDATE … SET revoked_at = now()` |
| **Single use** | **not possible** without a DB write or denylist [S2] | same `UPDATE … RETURNING` the sibling already uses |
| **What leaks to the holder** | the payload, unless encrypted — a base64 JWT body is readable, so the Guest id and version id are visible to anyone with the link | nothing beyond the token itself |
| **New secret to own** | yes: one signing key, present in every container's environment, whose rotation silently kills every live link | **none** |
| **Cost** | a signed-URL helper + key handling | one column, one index, one `SELECT` you already need |

The cost column is the decisive one, and it is decisive *because of this feature's own semantics*.
Recording the acceptance requires a database write no matter which scheme signs the link. Rendering
the form requires loading the Guest's name and the exact wording of the version being accepted —
another read that happens either way. So the token table adds one column and one index to a table that
already has to exist, while the HMAC scheme adds a second source of truth (a secret) plus a denylist
table to recover the two properties the law and NIST require: revocation and single use [S1][S3].

There is a stack-specific version of the same point. `quick-concessions` has exactly one secret in its
environment today (`RESEND_API_KEY`) and the sibling auth research already flagged key custody as a
risk of the hosted-IdP option. A media-release signing key would be a second secret whose loss is
silent — every outstanding link 500s or, worse, verifies under a stale key if the old one is kept
around "just in case".

**Verdict: random token in Postgres.** HMAC buys statelessness on a route that cannot be stateless,
because the route exists to write a row.

The one thing HMAC would genuinely buy is *no lookup before rendering*. But an attacker guessing a
256-bit token is not the threat model; an attacker who has the link is, and no signature scheme helps
with that (§6.1).

## 4. Who generates the link

| Option | What it needs to work | Verdict |
| --- | --- | --- |
| **Staff, on demand, per Guest** | a button on the Guest record and somewhere to put the link | **Recommended** |
| Staff, bulk for an Event | same, plus a list and a print/copy affordance | Worth having, bounded |
| Automatic on a trigger | a reliable address for every Guest *and* a delivery channel | Rejected for this stack |

**Why not a trigger.** A trigger needs a destination. The portal has no public accounts, so "the
Guest" is not an addressable thing — the Guest's email may be absent, may be a parent's, or may be an
Agency coordinator's shared inbox. `quick-concessions`' only delivery channel is `ResendMailer` behind
a `Mailer` interface (`src/utils/mailer.ts`), and the sibling auth research already concluded that
email deliverability is the failure mode that "means Staff cannot sign in at all" for the analogous
case. Automating delivery over the weaker of two channels, to an address we may not hold, produces
links that exist and are never received.

The second reason is auditability. An on-demand link has a person behind it: `issued_by_staff_id` and
`issued_at` are meaningful, and "who handed this to whom" is answerable. A trigger has no such answer,
and the acceptance is the church's evidence if the release is ever disputed.

The third reason is version selection. The wording changes year to year, and *which* version a person
is being asked to sign is an editorial decision, not a scheduled one. Staff choosing the version at
issue time means the acceptance records what a human intended.

**Delivery is the Staff member's job, not the system's.** The button's job is to produce three things:
the URL as selectable text, a "copy" action, and a printable slip (large print, plus the URL spelled
out). Whether it goes by hand, by text, or by the church's email client is a Staff decision on the day
— and it is the decision that makes §7 possible, because a Staff member who hands over a slip can also
sit with the person while they sign.

**Bulk issue is worth having but bounded.** The case it serves is "a new version was published for
this Event and forty Guests who already registered now need to sign it." Issue for a filtered set,
revoke any outstanding unused links for those Guests, and produce a printable batch. It is the same
code path as single issue, called in a loop, with one shared `issued_by_staff_id`.

## 5. What the re-signature must preserve

The US federal baseline a lawyer will reach for is the Electronic Signatures in Global and National
Commerce Act. Its definition of an electronic signature is the one that shapes the schema:

> "an electronic sound, symbol, or process, **attached to or logically associated with a contract or
> other record** and executed or adopted by a person with the intent to sign the record" [S4]

The association is doing the legal work. A typed name with no answer to *associated with which
record?* is a name, not a signature. So the fields below are not bookkeeping; each one is a limb of
that definition or of the retention rule that follows it.

| Must preserve | How | Why |
| --- | --- | --- |
| **Document version** | `media_release_version_id` FK on the acceptance, to an immutable version row that stores the exact body text and a content hash | "which wording did they accept" is the question a dispute turns on, and the wording changes yearly. Storing a hash lets you prove the body was not edited afterwards, which is what E-SIGN's retention rule asks for: the record must "accurately reflect the information set forth in the contract or other record" [S5] |
| **Signer name** | free text typed at signing, trimmed, stored **as typed** — prefilled from the Guest record where one is known, never silently overwritten by it | The form asks for the signer, and for a Guest under 18 the signer is the guardian, not the Guest. E-SIGN's §7006(1) treats "the legal representative of such an individual" as the consumer, so the guardian's name is the operative one [S4]. TFF's template has separate lines for "Signature of Participant" and "Signature of Parent/Caretaker/Guardian (if under 18)" [S19] |
| **Signer relationship** | an enum on the acceptance: `Self` / `Parent or Guardian` / `Agency guardianship`, chosen by the signer on the page | Three values, matching `GLOSSARY.md`'s Care agency / Agency coordinator model. TFF's template already encodes the under-18 split [S19], and its "I am of full age and have the right to contract in my own name" line is a self-attestation our enum operationalises [S19] |
| **Timestamp** | `accepted_at timestamptz default now()` — server and database time, never a client-supplied value | The instant, not a wall-clock string. Storing `timestamptz` also makes the record survive a change of server timezone |
| **Durable link to the Guest** | `guest_id` FK with `on delete restrict` | The consent is the church's evidence; it must not disappear because a Guest record was tidied up. E-SIGN's retention rule wants the record to "remain accessible to all persons who are entitled to access" [S5] |

Three additions worth making because they cost nothing:

- **`event_id`** on the acceptance. Events are annual and read-only once past; an acceptance without
  an Event is ambiguous the moment a second Event exists.
- **`purpose`** (`media release`) even while there is only one. The glossary's model has other
  consents coming (TFF distributes a separate waiver and release of liability alongside this one —
  see `docs/research/tff-registration-requirements.md` §4), and a
  token table keyed only on `guest_id` will need this column the day the second purpose arrives.
- **`body_sha256`** on the version row, and `accepted_body_sha256` copied onto the acceptance. If
  someone edits a version's text in place — easy to do by accident in an admin screen — the copy on
  the acceptance still proves what was shown.

**The acceptance row is append-only.** Because "the acceptance is never editable afterwards", a
re-signature is a new row, and "what is the Guest's current release?" is the latest row for that
`(guest, event, purpose)`. The original registration-time acceptance, if there was one, stays exactly
where it was. This is the same shape `quick-concessions` uses for `transactionItems`, which "retain
snapshots even after a catalog item is deleted" (`src/db/schema.ts`).

## 6. Failure modes

### 6.1 The link is forwarded

The link *is* the capability; anyone holding it can use it [S10]. This cannot be prevented, only
bounded. What bounds it:

1. **The page says whose release it is.** The Guest's name and the Event are rendered in the heading.
   A stranger who opens a forwarded link sees a name that is not theirs.
2. **The signer self-identifies.** Name plus relationship are typed at signing and recorded. A
   forwarded link produces a *signed record naming the wrong signer* — a visible, attributable
   failure rather than a silent one.
3. **One live link per Guest per purpose.** Issuing a new link revokes outstanding unused ones (§6.2),
   so a link that has been sitting in a screenshare dies as soon as Staff reissue.
4. **Staff see the signature before it matters.** A coordinator reviewing the Guest record sees the
   signer name and relationship and can act on a mismatch.

Residual risk: a family member signing on behalf of a guardian without authority. No link design
solves that; the schema makes it *detectable*, which is what the church actually needs.

### 6.2 The link expired

Expiry is an absolute `expires_at` fixed at issue. No sliding window — a sliding window means a link
someone keeps alive by revisiting is live indefinitely.

Recommended default: **14 days**, with the hard cap at the Event's end date. Short enough that a
screenshotted link decays, long enough that a coordinator can hand it over at a Sunday service two
weeks later. OWASP requires the token "expire after an appropriate period" without naming one [S1];
this is a policy choice, so put it in one constant and one admin field rather than sprinkling it.

Handling: the expired page must not be a dead end. It names the church, says the link has expired, and
gives the phone number to ask Staff for a new one. That instruction is also what makes the expiry
accessible — see §7.5.

**Issuing a new link revokes the old one**, in the same transaction:

```sql
UPDATE media_release_link
   SET revoked_at = now()
 WHERE guest_id = $1 AND purpose = 'media release'
   AND consumed_at IS NULL AND revoked_at IS NULL;
```

### 6.3 The signer is no longer authorised

Two shapes:

- **The Guest turned 18** between registration and signing, so the guardian line no longer applies —
  or the reverse: a 17-year-old tries to sign as `Self`. Enforce at signing time against the Guest's
  date of birth: `Self` is not offered when the Guest is under 18, and the page explains why. TFF's
  template draws the line exactly there [S19].
- **The Agency coordinator has changed**, or the Guest moved agencies. The link is still valid because
  it is bound to the Guest, not to a person. That is correct: whoever now holds guardianship should
  sign. The relationship field plus Staff review is the control.

There is no way to verify authority on the page, and attempting to would mean asking for identifying
details we cannot check. The honest control is: record what the signer claimed, and have a human look
at it.

### 6.4 The link is used twice

Two distinct meanings, and they need different answers.

**Double submit / accidental back-button POST.** Prevented by consuming inside one statement, exactly
as the sibling's reset flow does:

```sql
UPDATE media_release_link
   SET consumed_at = now()
 WHERE token_hash = $1
   AND consumed_at IS NULL
   AND revoked_at IS NULL
   AND expires_at > now()
RETURNING id, guest_id, media_release_version_id;
```

`RETURNING` yields the rows "actually updated", and `count` is 0 when nothing matched
[S14]. Zero rows means expired, revoked, already used, or never existed, and the page should say
**which** — but only by looking again, read-only, after the consume failed:

- the `token_hash` matches no row at all → "this link is not valid", full stop;
- the row exists but is expired / revoked / consumed → a specific message, including the date it was
  signed if it was signed, and the phone number to call.

That second lookup is safe because a 256-bit token cannot be guessed; there is no enumeration
dimension to leak. The sibling's uniform "Invalid or expired token" response exists because a reset
token is tied to an account and probing it could confirm an address exists — that concern does not
apply here, and the wrong error message costs a screen-reader user a phone call they did not need.

**An automated agent consumes the link before the human does.** This is the failure mode most likely
to actually bite, because it is invisible. Microsoft's Safe Links documentation describes wrapping and
scanning every URL in inbound mail before delivery, and then: "URLs that don't have a valid reputation
are detonated asynchronously in the background" [S16]. A background detonator issues a real GET
against the link. If that GET consumes the token, the human who clicks second gets "this link has
already been used."

The structural answer is **separate the read from the write**:

- `GET /media-release/:token` renders the form. It reads the link row, checks expiry/revocation/
  consumption, and does **not** write anything.
- `POST /media-release/:token/accept` consumes the token and writes the acceptance.

This is the same shape as the sibling's reset flow, which is split into a `GET`-rendered page
(`ResetPasswordPage.tsx` reads `token` and `uid` from the query string) and a `POST …/confirm` that
does the work. GET being non-consuming also makes the link work for a person who opens it, reads it,
and comes back an hour later — which matters for the population in §7.

Rate-limit token *guessing* on both routes, per OWASP's URL-token guidance [S1]. The sibling's
in-process limiter is adequate at one replica; a Postgres-backed counter is the honest choice if the
container ever runs more than one, because the in-memory map's own comment says state "is lost on
restart" (`src/utils/rateLimiter.ts`).

### 6.5 Smaller ones worth a decision

| Failure | Handling |
| --- | --- |
| **Guest deleted while a link is live** | `on delete restrict` on the acceptance; the link row cascades. Staff must resolve outstanding consents before deleting a Guest — or the Guest is archived, not deleted. |
| **Version superseded while a link is live** | The link is bound to a version at issue time. If a newer version is published, outstanding links for the old one are revoked and reissued (§4, bulk). An acceptance for a superseded version is still valid history; it is just not the current one. |
| **Token appears in a URL that gets logged** | Do not log the token. `quick-concessions` has no access log today; if one is added, redact the path segment the way the sibling's cookie handling already avoids logging secrets. |
| **Shared browser / kiosk** | The signing page sets `Cache-Control: no-store` and carries no session cookie, so nothing persists after the tab closes. Note that `no-store` is explicitly "not a reliable or sufficient mechanism for ensuring privacy" on its own [S11] — it is a mitigation, not a control. |
| **Staff leaves with the link in their sent items** | Staff can revoke from the Guest record; the link row keeps `revoked_at` and `issued_by_staff_id` so "who issued this" survives. |

## 7. The signing page, for a screen-reader and large-text population

### 7.1 It is a legal commitment, so WCAG requires a confirmation step

A media release is a legal commitment in WCAG's sense — its glossary gives "a contract of any type" as
the example [S6]. Success Criterion 3.3.4 (Level AA) therefore applies: for pages that cause legal
commitments, at least one of *Reversible*, *Checked*, or *Confirmed* must be true [S6], and the
sufficient techniques include "providing the ability for the user to review and correct answers before
submitting" [S7].

The right choice is **Confirmed**, and it costs one screen: after the form, show a review step with
the release title and version, the signer name, the relationship, and the Guest's name, then a final
"Sign the release" button. The submission is not reversible, so Reversible is out. Checked alone is
weaker than it looks: it catches a malformed name, not a signer who picked the wrong relationship.

### 7.2 Every field is labelled, and the relationship is a group

- Real `<label for>` on the name field. "Labels or instructions are provided when content requires
  user input" (SC 3.3.2, Level A) [S6].
- The relationship choice is **one group with one visible name**, not three loose radio buttons. The
  APG radio pattern requires the group itself to carry a label, and any additional explanation to be
  referenced from the group with `aria-describedby` [S18]. With native `<input type="radio">`, that is
  `<fieldset>` + `<legend>`; with ARIA it is `role="radiogroup"` plus `aria-labelledby`.
- The name field carries `autocomplete="name"`, which is one of the spec's autofill field names for
  contact information [S17]; SC 1.3.5 Identify Input Purpose requires the purpose of such a field to
  be "programmatically determined" [S6].

Prefill the signer name from the Guest record where the relationship implies whose name it is, but
do **not** treat that as a compliance obligation. SC 3.3.7 Redundant Entry looks like it applies — the
same name was entered at registration — and it does not: the criterion "does not add a requirement to
store information between sessions" and is "not applicable when a user returns after closing a session
or navigating away" [S9]. Opening a link is exactly that return. Prefilling is still worth doing,
because it removes typing for a motor-impaired signer; it just is not the reason, and it must remain
editable, because the signer may not be the person who registered.

### 7.3 Errors are text, described, and not the only signal

SC 3.3.1 (Level A) requires the item in error to be "identified and … described to the user in text";
SC 3.3.3 (Level AA) requires a correction suggestion where one is known [S6]. Practically: a message
above the form, `role="alert"` so it's announced, wired to the offending field with `aria-describedby`,
and focus moved to the first error. Never colour alone, never a red border with no words.

### 7.4 Size, zoom, reflow

- **SC 2.5.8 Target Size (Minimum)**, Level AA: pointer targets at least 24×24 CSS pixels [S6]. This
  bites on radio buttons and on the submit button.
- **SC 1.4.4 Resize Text**, Level AA: text resizable to 200% "without loss of content or
  functionality" [S6].
- **SC 1.4.10 Reflow**, Level AA: no two-dimensional scrolling at a width equivalent to 320 CSS
  pixels [S6]. A two-column "name | relationship" layout is the usual way this fails.

The release body itself needs to be real text at a comfortable measure — not a PDF viewer, not an
image of a form.

### 7.5 The expiry is a time limit, and there is exactly one right answer to it

WCAG's Timing Adjustable guidance defines a time limit to include "the expiration of a window of
opportunity for a user to react to a request for input", and says a limit included "in order to address
security concerns" counts as set by the content [S8]. So a 14-day expiry *is* in scope, and the
exemption it leans on is this one: "Content that operates on a timer does not need to be time
adjustable if there is an alternative that does not rely on a timer" [S8].

That alternative is Staff. A person whose link expired asks a Staff member for a new one — no timer,
no account, no self-service. This is the strongest accessibility argument for §4's "Staff on demand"
choice, and it makes the expired page's *content* load-bearing: it must say, in plain language, that
the link has expired and who to contact, with a phone number.

Two corollaries:

- **Do not put a countdown on the page.** A visible "expires in 12 minutes" is a time limit of exactly
  the kind SC 2.2.1 was written about, and it is unnecessary — the token is already bounded by
  `expires_at`.
- **Do not add an inactivity timeout to the form.** Same reason. Nothing about this flow needs one.

### 7.6 Delivery has to be accessible too

A 43-character base64url URL read aloud is unusable. So the Staff-facing affordance is not just "copy
link":

- printable slip, large print, with the URL spelled out on its own line in a monospace face, and
- a QR code beside it for people who find scanning easier than typing — while keeping the printed URL
  as the fallback, because not everyone has a camera.

Showing a QR code is a convenience, not the delivery mechanism.

## 8. Shape of the implementation

Drizzle tables, in the spirit of `quick-concessions`' `src/db/schema.ts`:

```ts
mediaReleaseVersion  (id, eventId → event, bodyText, bodySha256, publishedAt, retiredAt)
mediaReleaseAcceptance (
  id, guestId → guest (on delete restrict), eventId → event,
  mediaReleaseVersionId → version, acceptedBodySha256,
  signerName, signerRelationship,      -- 'self' | 'parent_or_guardian' | 'agency_guardianship'
  acceptedAt timestamptz default now(),
  linkId → mediaReleaseLink            -- which link produced it
)
mediaReleaseLink (
  id, guestId → guest (on delete cascade), purpose,
  mediaReleaseVersionId → version,
  tokenHash text unique,               -- sha256 of the token; never the token
  issuedAt, issuedByStaffId → staff,
  expiresAt, revokedAt, consumedAt
)
```

- **One live link per Guest per purpose**, as a partial unique index — Postgres documents `WHERE` with
  `UNIQUE` as the way to "enforce uniqueness over a subset of a table" [S15]:
  `create unique index … on media_release_link (guest_id, purpose) where consumed_at is null and revoked_at is null`.
- **Token**: 32 bytes from `crypto.getRandomValues`, base64url — 256 bits, well past NIST's 112-bit
  floor for look-up secrets [S3], and the same generation call the sibling already uses.
- **Hash at rest**: SHA-256, as the sibling does. A fast hash is correct here precisely because the
  input is already high-entropy; argon2 would be unsalted-by-lookup and unusable as an index key.
  NIST requires an "approved hashing function" and offline-attack resistance, both satisfied [S3].
- **Routes**, mirroring the sibling's split between `/api/v1` routers and the SPA shell:
  - `GET /media-release/:token` — page, read-only, `Referrer-Policy: no-referrer`, `Cache-Control: no-store`
  - `POST /api/v1/media-release/:token/accept` — validates, consumes, inserts acceptance, returns
    the destination for a status message
  - Staff-side: `POST /api/v1/guests/:id/media-release-link` (issue), `DELETE …/media-release-link`
    (revoke), both behind `requireAuth` / `requireManager` as the sibling's middleware defines them
    (`src/middleware/auth.ts`).
- **The client never sends a Guest id.** The server derives Guest, Event and version from the token
  row. Anything else is an IDOR by construction.
- **Headers**: `secureHeaders()` already defaults `referrerPolicy` to `no-referrer` [S12], so if the new
  app mounts it globally there is nothing to do. The sibling does not use the middleware — it sets
  `Referrer-Policy: no-referrer` on the `/reset-password` response itself in `src/routes/client.ts`.
  Pick one and be explicit, because the middleware sets its headers *after* the handler and replaces
  any the handler set unless `overwrite: false` [S12] — so a page-level value silently loses to a
  global one, which is the kind of thing that is discovered during an incident rather than a review.
  Add `Cache-Control: no-store` on the same response [S11].
- **e2e**: Playwright can navigate straight to the URL, which is how the sibling already exercises its
  reset flow (`playwright.config.ts` boots the real Bun server against a disposable database). The
  tests that matter are the ones in §6: expired, revoked, consumed, double-POST, and
  "GET does not consume".

## 9. Recommendation

**Staff-issued, single-use, expiring random tokens stored in Postgres; a two-step page with a
confirmation screen; GET renders, POST consumes.**

Why this one, in order of weight:

1. **It reuses the mechanism the sibling repo already got right.** `src/routes/auth.ts` is a working
   single-use, hashed-at-rest, expiring URL-token flow with the consume step expressed as one
   `UPDATE … RETURNING`. The differences are a table instead of two columns, a longer expiry, and a
   form instead of a password field.
2. **HMAC is the wrong trade here.** It buys stateless verification on a route whose entire job is to
   write a row, and it costs a second environment secret plus a denylist table to recover revocation
   and single use — at which point it is a stored-token scheme with extra steps [S2].
3. **Staff issue it because a trigger has nobody to deliver to.** With no public accounts there is no
   addressable recipient, and the only mail path in the sibling is the one whose deliverability the
   auth research already flagged. Staff issuing a link also makes `issued_by_staff_id` meaningful,
   which is the audit trail a consent record needs.
4. **The record shape follows from the law, not from taste.** E-SIGN's definition turns on the
   signature being "logically associated with" the record [S4], so the version FK *is* the mechanism.
   Append-only acceptances with a copied body hash satisfy the retention rule [S5] and the
   "never editable afterwards" rule at the same time.
5. **The accessibility requirements happen to point at the same design.** The confirmation step that
   SC 3.3.4 asks for [S6][S7] is also the step that makes a mis-clicked relationship visible; and
   Staff reissue is simultaneously the non-timer alternative that keeps a 14-day expiry acceptable
   under SC 2.2.1 [S8].

## 10. What would make this wrong

- **The church insists the release be emailed to the family.** Then the delivery path is email, the
  link-scanner failure in §6.4 becomes the default experience, and GET-must-not-consume stops being a
  nicety. The design survives, but the "Staff hand it over" accessibility story in §7.5 loses its
  alternative — and SC 2.2.1 becomes a harder question.
- **The church wants self-service ("I lost my link, send it again").** There is no account to
  authenticate that request against, so it becomes "email us" — at which point the real requirement is
  a Staff inbox and a lookup by name, not a feature.
- **Counsel requires a wet signature, or an e-signature vendor's audit certificate.** Then no
  in-house link design qualifies, and this note's security half is moot. Ask before building.
- **A second consent document arrives** (TFF's bundle includes a liability waiver). The `purpose`
  column already anticipates it, but the page becomes a document list, and §7.1's confirmation step
  has to show all of them at once rather than one.
- **The Event goes multi-tenant.** Every table above is single-church. A second church means scoping
  every token, and the token table stops being a footnote.
- **Staff count grows enough that issuing 200 links by hand is the bottleneck.** That is the bulk
  path in §4, not a redesign.

## Gaps

1. **Which jurisdiction's e-signature law governs.** E-SIGN applies to transactions "in or affecting
   interstate or foreign commerce" [S5]; whether a church's media release is such a transaction, and
   whether the state has adopted UETA, is a legal question. This note assumes neither.
2. **What the church's insurer or counsel requires of a consent record.** Nothing public speaks to
   this. It may demand a wet signature, a vendor certificate, or a specific retention period.
3. **Retention period for acceptances.** E-SIGN says a record must remain accessible "for the period
   required by such statute, regulation, or rule of law" [S5] and names no number. Unknown here.
4. **Whether the church holds an email or mobile number per Guest, and how reliable it is.** This
   decides whether §4's rejection of triggers is right or merely cautious.
5. **The real expiry window.** 14 days is a recommendation, not a finding. It depends on how far ahead
   of the Event coordinators actually work.
6. **`GLOSSARY.md` has no term for the media release, the acceptance, or the document version.** All
   three are now load-bearing nouns in the schema, so the glossary is behind the domain. Flagged for
   `/domain-modeling` per `docs/agents/domain.md`, not invented here.

## Source list

| # | Source | Used for |
| --- | --- | --- |
| S1 | OWASP, *Forgot Password Cheat Sheet* — <https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html> | Token properties (CSPRNG, long enough, DB-linked, single-use, stored securely, expiring); URL-token guidance: `no-referrer`, rate-limit token guessing, HTTPS, do not build the URL from the `Host` header; the caveat that JWTs "can introduce additional vulnerability" |
| S2 | OWASP, *JSON Web Token Cheat Sheet* — <https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_Cheat_Sheet.html> | JWT revocation needs a Token Status List or a denylist keyed on `jti`/`iss`; a denylist means the session "won't be completely stateless anymore which might defeat the benefits" |
| S3 | NIST SP 800-63B-4, *Digital Identity Guidelines: Authentication and Authenticator Management* (July 2025), §3.1.2 — <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-63b-4.pdf> | Look-up secrets: "SHALL be used successfully only once"; "SHALL store look-up secrets in a form that is resistant to offline attacks… hashed form using an approved hashing function"; length floor and the 112-bit security-strength reference |
| S4 | 15 U.S.C. §7006 — <https://www.law.cornell.edu/uscode/text/15/7006> | §7006(5) definition of "electronic signature" ("attached to or logically associated with a contract or other record… with the intent to sign"); §7006(1) consumer includes "the legal representative of such an individual" |
| S5 | 15 U.S.C. §7001 — <https://www.law.cornell.edu/uscode/text/15/7001> | §7001(a)(2) effect not denied solely because an e-signature was used; §7001(c) consumer consent and disclosure; §7001(d)(1) retention: the record must "accurately reflect" the information and "remain accessible… in a form that is capable of being accurately reproduced"; §7001(e) effect may be denied if not retainable/reproducible |
| S6 | W3C, *Web Content Accessibility Guidelines (WCAG) 2.2* — <https://www.w3.org/TR/WCAG22/> | SC 3.3.4 (Level AA) legal commitments; understanding-glossary "legal commitments" example "a contract of any type"; SC 3.3.7; SC 3.3.1; SC 3.3.3; SC 3.3.2; SC 1.3.5; SC 2.5.8; SC 1.4.4; SC 1.4.10 |
| S7 | W3C WAI, *Understanding SC 3.3.4: Error Prevention (Legal, Financial, Data)* — <https://www.w3.org/WAI/WCAG22/Understanding/error-prevention-legal-financial-data.html> | The Reversible / Checked / Confirmed triad; sufficient technique G98 (review and correct before submitting) and G155 (checkbox plus submit) |
| S8 | W3C WAI, *Understanding SC 2.2.1: Timing Adjustable* — <https://www.w3.org/WAI/WCAG22/Understanding/timing-adjustable.html> | "Any process that happens without user initiation after a set time… is a time limit", including "the expiration of a window of opportunity"; security-motivated limits count as set by the content; "Content that operates on a timer does not need to be time adjustable if there is an alternative that does not rely on a timer" |
| S9 | W3C WAI, *Understanding SC 3.3.7: Redundant Entry* — <https://www.w3.org/WAI/WCAG22/Understanding/redundant-entry.html> | What 3.3.7 does and does not require, and that it "does not add a requirement to store information between sessions" — i.e. it does not compel prefilling the signer name across a fresh link visit |
| S10 | W3C, *Referrer Policy* (Candidate Recommendation) — <https://www.w3.org/TR/referrer-policy/> | §1.2 Security: capability URLs, and "there are other ways for capability URLs to leak, and controlling the referrer is not enough to control all those potential leaks"; §3.1 `no-referrer` omits the header entirely; §4.1.1 usage |
| S11 | RFC 9111, *HTTP Caching*, §5.2.2.5 — <https://www.rfc-editor.org/rfc/rfc9111.html#name-no-store> | `no-store` semantics, and that it "is not a reliable or sufficient mechanism for ensuring privacy" |
| S12 | Hono, *Secure Headers Middleware* — <https://hono.dev/docs/middleware/builtin/secure-headers> | `referrerPolicy` defaults to `no-referrer`; middleware sets headers after the handler and overwrites by default (`overwrite: false` to keep a handler-set value) |
| S13 | Hono, *JWT Helper* — <https://hono.dev/docs/helpers/jwt> | `sign()` / `verify()`, HS256 default, payload validation of `exp`/`nbf`/`iat`/`iss`/`aud`, and the JWT-specific error types |
| S14 | PostgreSQL, *UPDATE* — <https://www.postgresql.org/docs/current/sql-update.html> | `RETURNING` computes values "based on each row actually updated"; `count` is 0 when nothing matched |
| S15 | PostgreSQL, *CREATE INDEX* (and *Partial Indexes*) — <https://www.postgresql.org/docs/current/sql-createindex.html>, <https://www.postgresql.org/docs/current/indexes-partial.html> | "Another possible application is to use WHERE with UNIQUE to enforce uniqueness over a subset of a table" |
| S16 | Microsoft Learn, *Safe Links in Microsoft Defender for Office 365* — <https://learn.microsoft.com/en-us/defender-office-365/safe-links-about> | URLs are scanned prior to delivery and rewritten/wrapped; "URLs that don't have a valid reputation are detonated asynchronously in the background"; the intermediary validation page means the target is reached via a cross-site redirect |
| S17 | WHATWG, *HTML Standard*, §4.10.18 Autofill — <https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofill> | The autofill field-name tokens including `name`, `given-name`, `family-name` |
| S18 | W3C WAI-ARIA APG, *Radio Group Pattern* — <https://www.w3.org/WAI/ARIA/apg/patterns/radio/> | The radiogroup carries its own visible label; per-item and group-level explanatory text is referenced with `aria-describedby`; keyboard interaction for moving into and within the group |
| S19 | TFF media rights release template (host-church copy) — <https://www.deltachristianchurch.org/uploads/2/2/5/2/22523790/nts_participant_media_release.pdf> | The template's own signer fields: "Name of Participant", "Signature of Participant: Date:", "Signature of Parent/Caretaker/Guardian (if under 18) Date:"; and the signer's self-attestation "I am of full age and have the right to contract in my own name". Reproduced by a host church, not published on timtebowfoundation.org |

Repo sources (not URLs — the code is the source):

- `quick-concessions/src/routes/auth.ts` — reset-token generation, SHA-256 hashing, one-hour expiry,
  consume-in-one-`UPDATE` with `RETURNING`
- `quick-concessions/src/db/schema.ts` — `passwordResetTokenHash` / `passwordResetExpiresAt`; the
  `transactionItems` snapshot comment
- `quick-concessions/src/routes/client.ts` — `Referrer-Policy: no-referrer` on `/reset-password`
- `quick-concessions/src/utils/config.ts` — `getAppBaseUrl()` and the Host-header rationale
- `quick-concessions/src/utils/rateLimiter.ts`, `src/utils/mailer.ts`, `src/middleware/auth.ts`,
  `src/spa/pages/ResetPasswordPage.tsx`, `playwright.config.ts`

All web sources retrieved 2026-12-06.
