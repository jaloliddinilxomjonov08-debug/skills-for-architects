# code-compliance

Check a design against applicable building-code provisions — egress, accessibility, fire separation, height and area, plumbing — and return a sourced checklist marking each requirement `complies`, `does not comply`, `unresolved` or `not applicable`. No bundled code tables are shipped; every requirement comes from the applicable original retrieved for the task.

**Inputs:** jurisdiction, analysis date, adopted code edition, work type, occupancy, construction type, sprinkler status, the checks requested, and the design values (drawings, schedules or measurements).

**Outputs:** an inline checklist, or a requested `code-compliance.json`, with locators for every finding and a list of checks not performed.

**Example:** `/as:code-compliance Check egress and accessibility for this 2-story B-occupancy alteration in NYC, sprinklered, plans attached.`

Occupant loads come from [occupancy-calculator](../occupancy-calculator); zoning from the zoning skills. See [the skill](SKILL.md) for the current procedure and [source navigation](../../corpus/sources/catalog.json) for registered originals.
