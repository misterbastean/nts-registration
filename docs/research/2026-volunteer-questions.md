# 2026 Volunteer registration questions

The question lists the church collected Volunteers on for the 2026 Event, before this portal existed.
Captured verbatim from the registration lead's comments on
[Volunteer question set, Role catalog, and background check tracking](https://github.com/misterbastean/nts-registration/issues/7),
2026-12-06. Used as the baseline for the v1 question set; see
[`docs/spec/volunteer-questions.md`](../spec/volunteer-questions.md).

## Caveats

- The 2026 tool was Google Forms, and Volunteers filled in **two separate forms**: one for Buddy
  Volunteers, one for Support Volunteers. Fields common to both are duplicated below rather than
  deduplicated, so the record of what each Volunteer actually saw stays intact.
- The lists are outlines of the forms, not exports: question types, required toggles, and option lists
  are not recorded. **The "Role Choices" options and the "Special Skills/Training" options are lost** —
  the Role catalog in the spec comes from the registration lead's answer on the ticket, not from this
  record.
- The forms asked **Age** and then a second question, "Are you at least 18?" (Buddy) or "Are you 18 or
  older" (Support). That split is a Google Forms restriction, not two distinct facts about a Volunteer.
- Neither form asked for an email address.
- Neither form had a signature line in the under-18 branch: Staff chased the guardian by hand for the
  permission form and the media release.
- "Buddy Volunteer" and "Support Volunteer" are the 2026 form names; the glossary's model is one
  Volunteer form with **Role interest**, where Buddy is one Role among the catalog.

## Buddy Volunteers

```
First Name
Last Name
Age
Gender
Phone Number
Emergency Contact Name
Emergency Contact Phone Number
Special Skills/Training (the options should be configurable in the staff UI)
Please list any other special skills/training you would like us to know about
Additional Notes or Concerns
Have you volunteered at Night to Shine before
Are you at least 18 years of age? (If not, we need to gather their parent/guardian info so they can sign a permission form and media release)
IF UNDER 18:
    Parent/Guardian Name (First & Last):
    Parent/Guardian Phone Number
    Parent/Guardian Email
IF OVER 18:
    (Media Release Text Here)
    I have read the above media release and hereby grant permission for such photographs and videos of myself during Night to Shine 2027.
    Electronic Signature
```

## Support Volunteers

```
First Name
Last Name
Age
Gender
Phone Number
Emergency Contact Name
Emergency Contact Phone Number
Role Choices
Are you willing to help set up the event beforehand?
Are you willing to help tear down the event afterwords?
Special Skills/Training (the options should be configurable in the staff UI)
Please list any other special skills/training you would like us to know about
Additional Notes or Comments
Have you volunteered at Night to Shine before
Are you 18 or older (If not, we need to gather their parent/guardian info so they can sign a permission form and media release)
IF UNDER 18:
    Parent/Guardian Name (First & Last):
    Parent/Guardian Phone Number
    Parent/Guardian Email
IF OVER 18:
    (Media Release Text Here)
    I have read the above media release and hereby grant permission for such photographs and videos of myself during Night to Shine 2027.
    Electronic Signature
```

## What the split tells us

- Buddy Volunteers were never asked Role Choices: the form itself was the Role choice.
- Only Support Volunteers were asked set-up and tear-down willingness. In the spec that becomes the
  **serving window**, asked of every Volunteer, because a Buddy is as likely to arrive early as a
  Server.
- Both forms treated the guardian block and the media release as alternatives: a minor never saw the
  media release text, because the form could not show it to someone who could not sign it.
