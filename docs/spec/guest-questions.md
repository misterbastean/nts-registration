# Guest question set and branching rules (v1)

The v1 Guest form: every field, its type, whether it is required, who it applies to, and the rule that
shows or hides it. Resolved on [Guest question set and branching rules](https://github.com/misterbastean/nts-registration/issues/6);
the 2026 baseline it grows from is in
[`docs/research/2026-guest-questions.md`](../research/2026-guest-questions.md).

Scope: the Guest form only. Volunteer questions, capacity and waitlist states, answer storage,
reporting columns, and the re-signature flow are other tickets.

## Registration modes

One question decides the shape of the whole form: **who is completing it**. Three modes:

| Mode | Who completes it | Valid for | Media-release signer |
| --- | --- | --- | --- |
| **Self** | The Guest | Guests 18 or older | The Guest |
| **Parent or guardian** | The Guest's parent or guardian | Any Guest 14 or older | The parent or guardian |
| **Care agency** | An Agency coordinator | Any Guest 14 or older | The coordinator, under the agency's guardianship |

- Every Guest must be 14 or older on the Event's start date. An under-14 date of birth blocks submission.
- **Self** is only valid at 18 or older. A younger Guest is stopped at the date-of-birth question with
  "a parent or guardian must complete this form".
- **Parent or guardian** is valid at any age because many adult Guests still have a parent or guardian
  who holds guardianship and signs for them. The mode asserts that authority through a required
  attestation on the media release.
- **Care agency** relies on the agency holding guardianship of the Guests it registers, so its
  coordinator signs on their behalf. No separate guardian record is asked for.

Self and Parent or guardian submissions carry exactly one Guest. A Care agency submission carries one
or more Guests.

## Field table

"Applies to" is where a field is asked. "Once per submission" means asked once regardless of how many
Guests a Care agency registers.

### Mode

| Field | Type | Required | Applies to | Rule |
| --- | --- | --- | --- | --- |
| Who is completing this form? | Single choice: I am the Guest / I am the Guest's parent or guardian / I am a Care agency coordinator | Required | Once per submission | First question. Determines every branch below. |

### Care agency block

| Field | Type | Required | Applies to | Rule |
| --- | --- | --- | --- | --- |
| Care agency | Select from the staff-maintained list, or Other | Required | Once per submission, Care agency only | Choosing Other reveals the four fields below. When the agency is on the list, its address and contact details are not asked again. |
| Agency name | Short text | Required when Other | Once per submission, Care agency only | |
| Agency address | Multi-line text | Required when Other | Once per submission, Care agency only | Kept for staff follow-up. |
| Agency contact phone | Phone | Required when Other | Once per submission, Care agency only | Exactly 10 digits. |
| Agency contact email | Email | Required when Other | Once per submission, Care agency only | |
| Coordinator name | Short text | Required | Once per submission, Care agency only | The person completing the form. |
| Coordinator phone | Phone | Required | Once per submission, Care agency only | Exactly 10 digits. |
| Coordinator email | Email | Required | Once per submission, Care agency only | |

### Caretaker block

The caretaker is the adult who accompanies the Guest to the Event. It is asked in Self and Parent or
guardian submissions even when the caretaker is the person completing the form — there is no
"same as me" toggle.

| Field | Type | Required | Applies to | Rule |
| --- | --- | --- | --- | --- |
| Caretaker name | Short text | Required | Once per submission, Self and Parent or guardian | |
| Caretaker relationship to the Guest | Single choice: Parent / Grandparent / Sibling / Spouse or partner / Other relative / Paid caretaker / Friend / Other | Required | Once per submission, Self and Parent or guardian | Choosing Other reveals the field below. |
| Caretaker relationship, other | Short text | Required when Other | Once per submission, Self and Parent or guardian | |
| Caretaker phone | Phone | Required | Once per submission, Self and Parent or guardian | Exactly 10 digits. |
| Caretaker email | Email | Required | Once per submission, Self and Parent or guardian | |
| Caretaker will be | Single choice: Staying with the Guest / Enjoying the Respite Room / Dropping off the Guest | Required | Once per submission, Self and Parent or guardian | Never asked in Care agency mode: an agency's caretakers stay with their Guests and do not use the Respite Room. |

### Guest identity

Asked per Guest, in every mode.

| Field | Type | Required | Applies to | Rule |
| --- | --- | --- | --- | --- |
| Guest first name | Short text | Required | Per Guest, all modes | |
| Guest last name | Short text | Required | Per Guest, all modes | |
| Name-tag name | Short text, max 40 | Required | Per Guest, all modes | As the Guest wants it on their name tag. |
| Date of birth | Date | Required | Per Guest, all modes | 14 or older on the Event's start date. Under 14 blocks submission in every mode; under 18 blocks Self mode. |
| Gender | Single choice: Male / Female | Required | Per Guest, all modes | Drives the King or Queen crowning. |
| House or group | Short text | Required | Per Guest, Care agency only | The name or identifier of the Guest's house or group, when they live in a shared residence. Asked per Guest because one coordinator may register Guests from different houses. |

### Guest contact

Asked per Guest, in Self and Parent or guardian only. A Care agency submission records the
coordinator's contact instead.

| Field | Type | Required | Applies to | Rule |
| --- | --- | --- | --- | --- |
| Guest address | Multi-line text | Required | Per Guest, Self and Parent or guardian | One free-text block; no structured street, city, or postcode fields. |
| Guest email | Email | Required in Self; optional in Parent or guardian | Per Guest, Self and Parent or guardian | Labelled "if different from the caretaker" in Parent or guardian mode. |
| Guest phone | Phone | Required in Self; optional in Parent or guardian | Per Guest, Self and Parent or guardian | Exactly 10 digits. Labelled "if different from the caretaker" in Parent or guardian mode. |

### Emergency contact

Asked per Guest, in every mode. Both values are printed on the Guest's name tag.

| Field | Type | Required | Applies to | Rule |
| --- | --- | --- | --- | --- |
| Emergency contact name during the Event | Short text | Required | Per Guest, all modes | |
| Emergency contact phone during the Event | Phone | Required | Per Guest, all modes | Exactly 10 digits. |

### Event preferences

Asked per Guest, in every mode.

| Field | Type | Required | Applies to | Rule |
| --- | --- | --- | --- | --- |
| Quiet red carpet walk | Single choice: Yes / No | Required | Per Guest, all modes | |
| Fun facts | Multi-line text, max 1000 | Required | Per Guest, all modes | Announced during the Guest's red carpet walk. |
| T-shirt size | Single choice: XS / S / M / L / XL / 2XL / 3XL | Required | Per Guest, all modes | |

### Medical and accessibility

Asked per Guest, in every mode. Allergies, the accessibility fields, and the emergency contact are the
Tim Tebow Foundation's guest-record floor; the lanyard carries the allergies, the accessibility
summary, and the emergency contact, and the optional fields feed the evening's accessibility sheet.

| Field | Type | Required | Applies to | Rule |
| --- | --- | --- | --- | --- |
| Allergies | Multi-line text, max 1000 | Required | Per Guest, all modes | |
| Health concerns | Multi-line text, max 1000 | Optional | Per Guest, all modes | |
| Mobility needs | Multi-line text, max 1000 | Optional | Per Guest, all modes | |
| Communication needs | Multi-line text, max 1000 | Optional | Per Guest, all modes | |
| Sensory issues or concerns | Multi-line text, max 1000 | Optional | Per Guest, all modes | |
| Food needs | Multi-line text, max 1000 | Required | Per Guest, all modes | Cut up or pureed, gluten free, dairy free, nut free, etc. |
| Additional notes or concerns | Multi-line text, max 1000 | Optional | Per Guest, all modes | |

### Media release

The media release is the only consent document. There is **no separate liability waiver**: a waiver
template circulates among host churches, but this church does not use one, so the form asks for one
media release acceptance and the spec must not grow a second.

| Field | Type | Required | Applies to | Rule |
| --- | --- | --- | --- | --- |
| Media release text | Display only | — | Once per submission | The full Tim Tebow Foundation wording, supplied by the Event staff, versioned by Event year. A version in use is never edited. |
| Media release acceptance | Checkbox with grant statement | Required | Once per submission | "I have read the above media release and hereby grant permission for such photographs and videos during Night to Shine {Event year}." |
| Signature | Short text: typed full name | Required | Once per submission | The typed name is the signature; no drawn signature. |
| Parent or guardian authority | Checkbox | Required | Once per submission, Parent or guardian only | "I am the Guest's parent or legal guardian, or I am authorised to sign on the Guest's behalf." |
| Signer relationship | System-recorded | — | Once per submission | Self / Parent or guardian / Care agency guardianship, derived from the mode. Not asked. |
| Accepted at | System-recorded timestamp | — | Once per submission | |
| Document version | System-recorded | — | Once per submission | The media release version shown when the media release acceptance was given. |

A Care agency submission has **one** media release acceptance covering every Guest in that submission,
signed by the coordinator once at the end of the form. Self and Parent or guardian submissions have one
Guest, so their single media release acceptance is that Guest's consent.

## Branching rules

1. Ask the mode question first.
2. **Self** → caretaker block → one Guest section (identity, contact, emergency contact, preferences,
   medical) → media release.
3. **Parent or guardian** → caretaker block → one Guest section, with Guest email and phone optional →
   media release, including the authority attestation.
4. **Care agency** → agency block → one or more Guest sections (identity including house or group,
   emergency contact, preferences, medical; no Guest address, email, or phone, and no caretaker block
   or attendance plan) → one media release for the submission.
5. Choosing **Other** for the Care agency reveals agency name, address, contact phone, and contact
   email.
6. Choosing **Other** for the caretaker relationship reveals a free-text relationship.
7. A date of birth under 14 blocks submission in every mode.
8. A date of birth under 18 in Self mode blocks submission and tells the Guest a parent or guardian
   must complete the form.

## Validation

- **Phones**: exactly 10 digits and no other characters. Applies to every phone field: agency contact,
  coordinator, caretaker, Guest, and emergency contact.
- **Emails**: format-checked.
- **Date of birth**: a date picker, never free text.
- **Maximum lengths**: name-tag name 40, fun facts 1000, all medical and notes fields 1000.
- **Address**: one free-text block.

## Consent and staff editing

- A media release acceptance is **never edited**. A wrong signer or a missing signature is fixed by
  adding a new media release acceptance, not by overwriting one. The re-signature flow is
  [Media-release re-signature without re-registering](https://github.com/misterbastean/nts-registration/issues/16).
- A media release acceptance records the signer relationship it was given under. Correcting the
  registration mode later does not rewrite that relationship.
- Staff may edit every other answer field after submission, with no change log. The one blocked edit:
  changing a Self-mode Guest's date of birth to under 18, because the Guest signed as an adult and the
  media release acceptance's authority no longer holds. Staff fix it through the re-signature flow once
  that exists.

## Not decided here

- The media release wording itself, and its version labels. Supplied by the Event staff.
- Guest status — confirmed or waitlisted — and the submission states around the Guest cap
  ([Capacity, confirmation, and waitlist mechanics](https://github.com/misterbastean/nts-registration/issues/8)).
- How answers are stored ([Registration schema and answer storage](https://github.com/misterbastean/nts-registration/issues/13)).
- How the branching is rendered and re-validated ([Conditional-logic prototype: one definition, two forms](https://github.com/misterbastean/nts-registration/issues/11)).
- Filter and report columns ([Reporting requirements and exports](https://github.com/misterbastean/nts-registration/issues/9)).
