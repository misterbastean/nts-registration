# Volunteer age floor is per-Role configuration, except Buddy

The Tim Tebow Foundation publishes no volunteer minimum age
([research note](../research/tff-registration-requirements.md)), so any floor is this church's own
policy. Rather than fix one, each Role in the catalog carries its own minimum age, staff-editable and
defaulting to 12, so that raising Safety or Medical to 18 is a staff change and not a deploy. **Buddy
is the exception: fixed at 16 in code**, because the church treats 16 as a legal requirement for the
one-to-one pairing with a Guest.

## Considered options

- **One Event-level volunteer floor.** Cheaper to configure, but the first "Medical is adults only"
  request becomes a code change — which is the thing this decision exists to avoid.
- **No floor at all, Staff judgment only.** Applies no gate to a registration the church cannot see
  until after it lands.

## Consequences

- A Volunteer's date of birth is evaluated against each Role's minimum age, and a Role above their age
  is shown disabled with that minimum rather than hidden.
- A Volunteer who can only serve set-up or tear-down ticks no Role, so no minimum age applies to them.
- Volunteers under 18 are not background-checked; their guardian's signature is what gates
  confirmation, so the age floor and the screening rule are the same policy statement split by age.
