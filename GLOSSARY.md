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
An organization that registers Guests as a group. Staff-maintained record with name, contact, and address; chosen from a list at registration. A registrant choosing "Other" supplies the agency's details for staff follow-up.
_Avoid_: organization, group home

**Agency coordinator**:
The Care agency person registering Guests on the agency's behalf. Registers several Guests in one sitting; has no account.

**Volunteer**:
A person registering to serve at the Event. Moves `submitted` → `pending background check` → `confirmed`. A Volunteer is never waitlisted; the red carpet role is uncapped, so there is always somewhere to place one.
_Avoid_: worker, helper

**Role**:
A job a Volunteer can fill, such as Buddy or a support role (hair and makeup, shoe shine, food service, red carpet). Each Role carries a cap per Event that staff configure.
_Avoid_: position, job, duty

**Role interest**:
A Role a Volunteer ticks during registration. Interest never reserves a slot and never consumes capacity.

**Role assignment**:
Staff pairing a confirmed Volunteer with a Role. An assignment consumes one slot of that Role's cap; once the cap is reached the Role shows as disabled on the registration form.
_Avoid_: placement

**Buddy**:
The Role assigned one-to-one to a Guest for the evening. Staff pair a Guest with a Buddy; there is no self-service request or preference intake.

**Red carpet**:
The uncapped Volunteer Role. It never fills, which is why no Volunteer is ever turned away.

**Guest cap**:
The maximum number of confirmed Guests for an Event. Staff-configured and staff-overridable.

**Waitlist**:
The ordered list of Guests who registered after the Guest cap was reached. Applies to Guests only.

**Staff**:
A church user with an account. Two kinds: **admin** (Event setup, caps and Roles, registration open/close, staff accounts) and **coordinator** (review, confirm, assign Roles, pair Buddies, export reports).

**Registration open/close**:
A manual, per-Event staff action. Nothing opens or closes on a timer.
