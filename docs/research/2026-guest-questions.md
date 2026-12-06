# 2026 Guest registration questions

The question list the church collected Guests on for the 2026 Event, before this portal existed.
Captured verbatim from the registration lead's comment on
[Guest question set and branching rules](https://github.com/misterbastean/nts-registration/issues/6),
2026-12-06. Used as the baseline for the v1 question set; see
[`docs/spec/guest-questions.md`](../spec/guest-questions.md).

## Caveats

- The list is an outline of a Google Form, not its export: question types, required toggles, and
  option lists are not recorded here.
- The `IF AGENCY` block lists only agency-level questions. The per-Guest questions under agency were
  in a repeatable section the outline collapsed; the per-Guest set was confirmed with the
  registration lead and is recorded in the spec.
- "Caretaker Agency" in the 2026 wording is the glossary's **Care agency**; "honored guest" is the
  **Guest**.

## Questions

```
Are you registering as part of a Caretaker Agency?
IF AGENCY:
    Agency Name
    Agency Address
    Agency Contact Phone
    Agency Contact Email
    If the guest lives in a shared residence, please provide the name or identifier of their specific house or group.
IF INDIVIDUAL:
    Caretaker Name
    Caretaker relationship to Guest
    Caretaker Phone Number
    Caretaker Email
    Caretaker will be... (Staying with Guest, Enjoying the Respite Room, or Dropping-Off Guest)
    Guest First Name
    Guest Last Name
    Guest Name as you would like it to appear on your name tag
    Guest Date of Birth (guests must be at least 14 years old to participate)
    Guest Gender
    Guest Address
    Guest Email (if different from caretaker)
    Guest Phone (if different from caretaker)
ALL:
Emergency Contact Name during event (will be listed on guest's name tag)
Emergency Contact Phone during event (will be listed on guest's name tag)
Would the Guest prefer a quiet red carpet walk?
Fun Facts (will be announced during the guest's red carpet walk)
What is the Guest's t-shirt size?
Health Concerns
Mobility Needs
Communication Needs
Sensory Issues/Concerns
Allergies
Food Needs (food cut up or pureed, gluten free, dairy free, nut free, etc.)
Additional notes/concerns you would like us to be aware of
(Media Release Text Here)
I have read the above media release and hereby grant permission for such photographs and videos during Night to Shine 2027.
Relationship to Guest (Self, Parent/Guardian, Caretaker)
Electronic Signature
```
