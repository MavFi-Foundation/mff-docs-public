# Work-item types

**Status:** Proposed vocabulary. 
It is not a list of configured GitHub issue types. Issue-type selection and
GitHub configuration remain open decisions.

Scrum does not prescribe this complete taxonomy or a required issue hierarchy.
Use the terms to aid communication, not to force every piece of work into a
ceremony or rigid structure. A work item may stand alone; use relationships
only when they make planning or navigation easier.

## Proposed initial issue types

| Type | Use it for | Useful information | Example |
| --- | --- | --- | --- |
| **Epic** | A broad outcome spanning multiple pieces of work | Purpose, intended outcome, scope, links | Improve the onboarding experience |
| **Feature** | A coherent capability delivering value | User need, expected behavior, acceptance criteria | Allow users to export their settings |
| **User Story** | A small, testable slice of user value | Who needs what and why; acceptance criteria | Export settings as JSON for backup |
| **Bug** | Behavior that differs from an expected or specified outcome | Expected and actual behavior, reproduction, environment, impact | Export omits saved preferences |
| **Task** | A discrete piece of work that needs tracking | Outcome, context, completion checks | Document the export format |
| **Technical Work** | A non-routine technical improvement or enabler | Motivation, affected systems, intended result | Refactor export code to support additional formats |
| **Maintenance** | Routine or recurring upkeep needed to sustain a project | Reason, scope, timing or recurrence, verification | Update a supported dependency |
| **Research Task** | A bounded investigation to reduce uncertainty | Question, time or effort limit, expected findings | Compare approaches to settings export |

Feature and Epic are planning concepts, not formal Scrum Guide artifacts.
A story is one way to express user value, not the only valid form of backlog
item. The familiar “As a ..., I want ..., so that ...” form is optional.
Acceptance criteria describe observable outcomes, not a prescribed
implementation.

Choose the type that best communicates the primary purpose. For example, a
defect remains a Bug even if discovered during maintenance. Use Maintenance
for upkeep and Technical Work for an improvement or enabler; use Task when
the distinction does not help. Research should end with findings or a
decision, even when the answer is inconclusive.

## Supporting concepts

- **Test Case:** A reproducible scenario with preconditions, steps, and
  expected results. Keep it in an automated test, documentation, a task, or
  a separate issue when independent tracking is valuable. It is not
  automatically an issue for every test.
- **Impediment:** An obstacle to progress. Record its impact and next step
  on the affected work or in a separate issue if independent ownership or
  tracking helps. Escalation and removal are shared responsibilities; do
  not assume a dedicated Scrum Master is available.

## Relationships and sizing

An Epic may group Features or other work; a Feature may group User Stories
and related Bugs or Tasks. A Research Task, Technical Work, Maintenance
item, or Bug can also stand alone or relate directly to a larger outcome.
Use sub-issues or links when appropriate and supported. This is a useful
pattern, not a mandatory chain: a small project or change need not create
every level.

Keep work small enough to understand, review, and make progress on. Split
items when it helps, not to meet an arbitrary number of hours. If a team
uses iterations, size planned work to the team's capacity and revisit
estimates as it learns; volunteer schedules may change.

## GitHub mapping

Issue types classify tracked work; labels add flexible context; Projects
help organize and view work; relationships link related items. Types are not
the same as issue templates or labels. Check current GitHub capabilities,
permissions, limits, and the organization's actual configuration before
implementing this vocabulary. 

Organization-wide issue templates are configured in the 
[.github repository](https://github.com/MavFi-Foundation/.github/tree/main/.github/ISSUE_TEMPLATE)
to support this vocabulary. Projects may customize templates as needed; check 
the .github repository for the current baseline configuration.
