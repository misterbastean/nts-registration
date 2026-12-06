# Volunteer question set, Role catalog, and background check tracking (v1)

The v1 Volunteer form: the Role catalog with its caps and minimum ages, the serving window, every
field, whether it is required, and the rule that shows or hides it — plus how a Volunteer's background
check and a minor's guardian signature gate confirmation. Resolved on
[Volunteer question set, Role catalog, and background check tracking](https://github.com/misterbastean/nts-registration/issues/7);
the 2026 baseline it grows from is in
[`docs/research/2026-volunteer-questions.md`](../research/2026-volunteer-questions.md).

Scope: the Volunteer form, the Role catalog, and the Volunteer's record of screening. Guest questions,
capacity and waitlist mechanics, answer storage, reporting columns, and the guardian-signature flow are
other tickets.

## Role catalog

The Tim Tebow Foundation publishes no volunteer Role taxonomy, so this catalog is the church's. Staff
add, rename, cap, and set a minimum age per Role in the UI; a new Event starts as a clone of the
previous Event's catalog. Buddy and Red Carpet are the two uncapped Roles.

| Role | Cap | Minimum age | Notes |
| --- | --- | --- | --- |
| Buddy | Uncapped | 16, fixed | Staff-paired one-to-one with a Guest, so the practical ceiling is the Guest count, not a Role cap. Its 16 is a legal requirement and is not staff-editable ([ADR-0001](../adr/0001-volunteer-age-floor.md)). |
| Greeter | 10 | 12 | |
| Guest Check-In | 2 | 12 | Volunteers serving a check-in table. The portal does not perform check-in or attendance. |
| Support Volunteer Check-In | 2 | 12 | |
| Coat Check | 2 | 12 | |
| Food Prep | 20 | 12 | |
| Server | 20 | 12 | |
| Host/Hostess | 2 | 12 | |
| Flowers | 2 | 12 | |
| Hair & Makeup | 10 | 12 | |
| Shoeshine | 5 | 12 | |
| Emcee | 1 | 12 | |
| Red Carpet | Uncapped | 12 | Never fills, which is why no Volunteer is ever turned away. |
| Photography | 4 | 12 | |
| Videography | 1 | 12 | |
| Safety | 10 | 12 | |
| Parking | 5 | 12 | |
| Medical | 2 | 12 | |
| Karaoke | 1 | 12 | |
| Glow Room | 2 | 12 | |
| Sensory Room | 2 | 12 | |
| Respite Room | 4 | 12 | Staffs the Respite Room that Guests' caretakers use during the Event. |

**Sizing.** The 20 capped Roles total **107 seats**. Buddy adds at most one seat per Guest (≤ 100
against the Guest cap of 100 this year), and Red Carpet absorbs everything left. That is what makes the
map's "Volunteers sized for 400, never waitlisted" hold: the capped work runs out, the uncapped Roles
do not.

**Minimum age is data, except Buddy.** Every Role except Buddy carries a staff-editable minimum age,
defaulting to 12. Age is evaluated against the Event's start date, not the calendar date of submission.
A Role above a Volunteer's age is shown disabled with its minimum ("16 and older") rather than hidden,
so the Volunteer sees what exists and why they cannot take it.

## Who may register

- There is **no age floor in code**. A Role's minimum age is the only floor, and a Volunteer who ticks
  no Role (see *Serving window*) has none at all.
- **Under 18** → the guardian branch: the media release is signed by the parent or guardian, and a
  guardian signature is what gates confirmation.
- **18 or older** → the Volunteer signs for themselves, and a background check gates confirmation.
- **Minors are not background-checked.** Screening is adult-only in this church's process.

## Serving window

Every Role in the catalog is during-Event work, but not every Volunteer can serve during the Event.
The **serving window** asks when a Volunteer can serve:

| Field | Type | Required | Rule |
| --- | --- | --- | --- |
| Serving window | Three checkboxes: Set-up before the Event / During the Event / Tear-down after the Event | Required, at least one | Role interest is asked only when **During the Event** is ticked. A set-up-only or tear-down-only Volunteer skips the Role catalog and is placed by Staff from the set-up or tear-down pool. |

Serving window is not a Role and consumes no capacity, and it does not change screening: adults are
checked whichever window they choose, and minors are gated on a guardian signature whichever window
they choose. The window is a placement input for Staff, nothing more.

## Field table

"Per submission" means once, regardless of how many Roles the Volunteer expresses interest in.

### Volunteer identity

| Field | Type | Required | Rule |
| --- | --- | --- | --- |
| First name | Short text | Required | |
| Last name | Short text | Required | |
| Date of birth | Date | Required | Drives each Role's minimum age, the Buddy 16 rule, and the guardian branch. A date picker, never free text. |
| Gender | Single choice: Male / Female | Required | Used only as a pairing filter when Staff pair Buddies. |
| Email | Email | Required | 2026 did not ask it; confirmation and background-check follow-up need a written channel. |
| Phone | Phone | Required | Exactly 10 digits. |

### Role interest

| Field | Type | Required | Rule |
| --- | --- | --- | --- |
| Role interest | Multi-select over the Role catalog | Required when the serving window includes During the Event; at least one Role | Interest never reserves a slot and never consumes capacity; Role assignment does. A Role whose cap is met by assignments shows disabled as **Full**. A Role above the Volunteer's age shows disabled with its minimum age. Buddy and Red Carpet never show as full. |

### Skills and history

| Field | Type | Required | Rule |
| --- | --- | --- | --- |
| Special skills or training | Multi-select from the staff-managed Skills list | Optional | The Skills list is Event data Staff edit in the UI, not code; a new Event clones the previous Event's list. |
| Other skills or training | Multi-line text, max 500 | Optional | Always shown, so a Volunteer does not have to match the list to be heard. |
| Have you volunteered at Night to Shine before? | Single choice: Yes / No | Required | |

### Emergency contact

| Field | Type | Required | Rule |
| --- | --- | --- | --- |
| Emergency contact name | Short text | Required | |
| Emergency contact relationship | Single choice: Spouse / Parent or Guardian / Grandparent / Sibling / Friend / Other | Required | Choosing Other reveals the field below. |
| Emergency contact relationship, other | Short text | Required when Other | |
| Emergency contact phone | Phone | Required | Exactly 10 digits. |

### T-shirt purchase

Staff toggle T-shirt sales on or off per Event and set the price. When sales are off, this whole block
is absent. The portal records the order; **payment is collected outside it**, so buying a shirt is never
a payment feature. See *Out of scope* on the map.

| Field | Type | Required | Rule |
| --- | --- | --- | --- |
| T-shirt price | Display only | — | The price Staff set for this Event. Shown only when sales are on. |
| Would you like to purchase a Night to Shine t-shirt? | Single choice: Yes / No | Required when sales are on | |
| T-shirt size | Single choice: XS / S / M / L / XL / 2XL / 3XL | Required when the answer is Yes | Asked only on Yes. Never asked when sales are off. |

A t-shirt order records the price shown at submission, so a mid-season price change does not repaint
what the Volunteer agreed to.

### Media release

The media release is the only consent document, exactly as for Guests: one acceptance per submission,
append-only, and versioned by Event year. There is no liability waiver. Below 18, the guardian signs on
the Volunteer's behalf and the guardian signature also carries permission for the Volunteer to serve.

| Field | Type | Required | Rule |
| --- | --- | --- | --- |
| Media release text | Display only | — | The full Tim Tebow Foundation wording, supplied by Event staff, versioned by Event year. |
| Media release acceptance | Checkbox with grant statement | Required | "I have read the above media release and hereby grant permission for such photographs and videos during Night to Shine {Event year}." |
| Guardian name | Short text | Required under 18 | First and last name of the parent or legal guardian. |
| Guardian phone | Phone | Required under 18 | Exactly 10 digits. |
| Guardian email | Email | Required under 18 | |
| Guardian consent to serve | Checkbox | Required under 18 | "I am this Volunteer's parent or legal guardian, I consent to them serving at Night to Shine {Event year}, and I accept the media release on their behalf." |
| Signature | Short text: typed full name | Required | The Volunteer when 18 or older; the parent or guardian when under 18. No drawn signature. |
| Signer relationship | System-recorded | — | Self / Parent or guardian. Derived from the Volunteer's date of birth, never asked. |
| Accepted at | System-recorded timestamp | — | |
| Document version | System-recorded | — | The media release version on screen when acceptance was given. |

## Branching rules

1. Identity first — the date of birth has to be known before a Role's minimum age or the guardian
   branch can be decided.
2. Serving window next; Role interest appears only when **During the Event** is ticked.
3. **Full** Roles are disabled; Roles above the Volunteer's age are disabled with their minimum.
4. Under 18 → the media release block gains the guardian fields, the guardian consent to serve, and the
   guardian's signature. A minor never sees a background check requirement.
5. 18 or older → the Volunteer signs; the background check gates confirmation.
6. T-shirt block appears only when Staff have enabled sales for the Event; the size question appears
   only on Yes.
7. Emergency contact relationship **Other** reveals free text.

## Volunteer states and screening

A Volunteer's state is the staff-facing answer to "where is this person up to?". A Volunteer is never
waitlisted, so there is no waitlist state.

| State | Meaning |
| --- | --- |
| `submitted` | The Volunteer has submitted. Staff have not acted yet. Every submission lands here. |
| `pending` | Staff have accepted the submission and the portal is waiting on something outside Staff's hands. **Waiting on** is explicit: either a **background check** (adult) or a **guardian signature** (minor). |
| `confirmed` | Cleared to serve. Staff set this once the wait is satisfied. |
| `not cleared` | The background check came back failed. Kept, excluded from counts. Unreachable for minors, who are not checked. |

- Every transition is a Staff action: Staff request the check (adult) or begin chasing the guardian
  (minor), and Staff mark the check cleared or the guardian signature captured, then confirm.
- **Background check record**: status only — `not requested`, `requested`, `cleared`, `failed` — set by
  Staff. No dates, no vendor, no adjudication detail, no document upload: the check itself is run and
  tracked in a separate system, and the portal is not integrating with it.
- **Guardian signature record**: present or absent. Capturing it is
  [Guardian signature capture for minor Volunteers](https://github.com/misterbastean/nts-registration/issues/17);
  until that flow exists Staff record it as captured by hand, as they do today.

## Validation

- **Phones**: exactly 10 digits and no other characters — Volunteer phone, emergency contact, guardian
  phone.
- **Emails**: format-checked — Volunteer email, guardian email.
- **Date of birth**: a date picker.
- **Maximum lengths**: other skills 500; names are short text.
- **Age**: evaluated against the Event's start date.

## Consent and staff editing

- A media release acceptance is **never edited**, exactly as for Guests. A wrong signer or a missing
  signature is fixed by adding a new record, never by overwriting one
  ([Media-release re-signature without re-registering](https://github.com/misterbastean/nts-registration/issues/16)).
- Staff may edit every other answer field after submission — including Role interest, serving window,
  and T-shirt size — with no change log.
- There is no Volunteer-facing edit: Volunteers have no account, so corrections go through Staff.

## Not decided here

- How a guardian's signature is captured, and how Staff chase it
  ([Guardian signature capture for minor Volunteers](https://github.com/misterbastean/nts-registration/issues/17)).
- Notification content and timing — confirmation, background-check follow-up, guardian requests
  (unfiled; on the map's *Not yet specified*).
- The contents of the Skills list, which are staff data.
- Where the T-shirt price lives in Event configuration, and the Staff UI for turning sales on and
  changing the price.
- How answers are stored ([Registration schema and answer storage](https://github.com/misterbastean/nts-registration/issues/13)).
- How the conditional branching is rendered and re-validated
  ([Conditional-logic prototype: one definition, two forms](https://github.com/misterbastean/nts-registration/issues/11)).
- Filter and report columns ([Reporting requirements and exports](https://github.com/misterbastean/nts-registration/issues/9)).
- The media release wording itself, and its version labels. Supplied by Event staff.
