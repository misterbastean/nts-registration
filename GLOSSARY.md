# Night to Shine Registration

A registration portal for the Night to Shine event at our church. Guests and volunteers register through the portal; staff review, confirm, assign roles, pair buddies, and pull reports.

## Language

**Event**:
One year's Night to Shine. Owns its own dates, registration open/close state, guest cap, volunteer roles, and per-role caps. A new Event starts as a clone of the previous one; past Events stay read-only and exportable.
_Avoid_: edition, season

**Guest**:
A person attending the Event who registers to attend. Aged 14 or older and living with a disability; the Tim Tebow Foundation publishes no other eligibility criteria. Auto-confirmed while the Event's guest cap has room; a Guest registering after the cap is reached is waitlisted, in submission order. Staff may override the cap.
_Avoid_: attendee, registrant, honoree. Note that the Tim Tebow Foundation's own public term is "honored guest"; the product and this glossary say Guest, and the TTF phrasing belongs in copy, not in identifiers.

**Care agency**:
An organization that registers Guests as a group. Staff-maintained record with name, contact, and address; chosen from a list at registration. A registrant choosing "Other" supplies the agency's details for staff follow-up. Holds guardianship of the Guests it registers, so its coordinator signs the media release on their behalf.
_Avoid_: organization, group home

**Agency coordinator**:
The Care agency person registering Guests on the agency's behalf. Registers several Guests in one sitting; has no account.

**Caretaker**:
The adult who accompanies a Guest to the Event. A Self or Parent or guardian registration records the caretaker; a Care agency's Guests are accompanied by the agency's own caretakers.
_Avoid_: caregiver, chaperone

**Parent or guardian**:
The person who completes a Guest's registration on the Guest's behalf and signs the media release. May be the Guest's parent, legal guardian, or someone otherwise authorised to sign; for an adult Guest they attest to that authority.
_Avoid_: caretaker, submitter

**Registration mode**:
Who completes a Guest's registration: the Guest (Self), the Guest's parent or guardian, or an Agency coordinator. The mode fixes who may sign the media release.
_Avoid_: submission type, registration type

**Submission**:
One completion of a public form: one Guest in the Self and Parent or guardian modes, one or more in the Care agency mode. A Submission is the unit that carries the media release acceptance, and an Agency's Submission is confirmed or waitlisted as a whole.
_Avoid_: registration (unqualified), entry

**Media release**:
The Tim Tebow Foundation consent document by which a participant grants the Foundation and the church permission to record and use their likeness, voice, and biographical information. Reissued with new wording each year. The only consent document the portal captures; there is no liability waiver.
_Avoid_: photo consent, photo release, waiver

**Media release acceptance**:
A record that a person agreed to a specific version of the media release, naming the signer, their relationship to the Guest or Volunteer, and when. Never edited; a correction or a later signature adds another media release acceptance.
_Avoid_: acceptance (unqualified), consent form, consent record, signature

**Guardian signature**:
A parent or legal guardian's permission for a minor Volunteer to serve, given together with their acceptance of the media release on that Volunteer's behalf. It is what gates confirmation for a Volunteer under 18, in place of a background check.
_Avoid_: parental consent form, permission slip

**Document version**:
A year-labelled snapshot of the media release wording. Every media release acceptance cites the version that was on screen when it was signed.
_Avoid_: form revision

**Volunteer**:
A person registering to serve at the Event. Moves `submitted` → `pending` → `confirmed`, where `pending` names what is still outstanding — a background check for an adult, a guardian signature for a minor — and a failed check lands on `not cleared`, which a new check can undo. A Volunteer who drops out is `withdrawn` and may rejoin at any of those states if they return. A Volunteer is never waitlisted; Red Carpet is uncapped, so there is always somewhere to place one.
_Avoid_: worker, helper

**Background check**:
The screening an adult Volunteer must clear before being confirmed. Run and tracked outside the portal, which records only its status; Volunteers under 18 are not checked.
_Avoid_: screening, vetting

**Role**:
A job a Volunteer can fill, such as Buddy or a support role (hair and makeup, shoeshine, food service, Red Carpet). Each Role carries a cap per Event and a minimum age, both staff-configured.
_Avoid_: position, job, duty

**Role catalog**:
The set of Roles an Event offers, each with its cap and minimum age. Staff edit it in the UI; a new Event starts as a clone of the previous Event's catalog.
_Avoid_: role list, job board

**Role interest**:
A Role a Volunteer ticks during registration. Interest never reserves a slot and never consumes capacity.

**Role assignment**:
Staff pairing a Volunteer with a Role. An assignment consumes one slot of that Role's cap from the moment it is made, whatever state the Volunteer is in, and is released when they are withdrawn or not cleared; Staff may also unassign by hand. A Volunteer may hold several Roles. Once a Role's cap is reached it shows as disabled on the registration form.
_Avoid_: placement

**Serving window**:
When a Volunteer can serve: Set-up before the Event, During the Event, or Tear-down after it. The window is not a Role and consumes no capacity; Role interest is asked only of Volunteers whose window includes During the Event, because every Role is during-Event work.
_Avoid_: availability, shift

**Buddy**:
The Role assigned one-to-one to a Guest for the evening. Staff pair a Guest with a Buddy; there is no self-service request or preference intake.

**Red Carpet**:
The uncapped Volunteer Role. It never fills, which is why no Volunteer is ever turned away.

**T-shirt order**:
A Volunteer's request to buy an Event t-shirt at the price Staff set for that Event. Recorded at registration; payment is collected outside the portal.

**Guest cap**:
The maximum number of confirmed Guests for an Event, staff-configured and staff-overridable. It gates automatic confirmation at submission only: Staff may confirm past it, and a lowered cap never sends a Guest back to the waitlist.

**Waitlist**:
The ordered list of waitlisted Guests, oldest Submission first. The order tells Staff who has waited longest; it is guidance, not a queue that serves itself. Applies to Guests only.

**Promotion**:
Moving a waitlisted Guest to confirmed. Always a Staff action, one Guest at a time, and allowed past the Guest cap.
_Avoid_: auto-promotion, next in line

**Withdrawal**:
A Guest's or Volunteer's exit from the Event, recorded on their record. A withdrawn Guest stops consuming a seat; a withdrawn Volunteer releases every Role assignment and may be reinstated by Staff if they return.
_Avoid_: cancellation, dropout

**Staff**:
A church user with an account. Two kinds: **admin** (Event setup, caps and Roles, registration open/close, staff accounts) and **coordinator** (review, confirm, assign Roles, pair Buddies, export reports).

**Staff action**:
A change to a Guest's or Volunteer's state made by a Staff member, recorded with who made it, when, and an optional note saying why. The automatic confirmation or waitlisting at submission is recorded the same way, without a Staff member, so a Staff decision is always distinguishable from the cap.

**Registration open/close**:
A manual, per-Event staff action. Nothing opens or closes on a timer.
