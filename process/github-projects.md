# Using GitHub Projects

**Status:** Proposed approach; no Project, fields, automation, or schedule
is assumed to exist.

Use a Project when it helps maintainers and contributors see and manage
work across one or more repositories. Issues remain the source of the
work's discussion and details; Project fields and views provide planning
and visibility. Avoid maintaining the same information in multiple places.

## Suggested starting configuration

- Start with a single Project for the pilot and add relevant issues.
- Consider a small status field such as **Backlog**, **Ready**, **In
  progress**, and **Done**. Backlog means tracked, not promised or scheduled.
- Consider a priority field only when it supports actual decisions; explain
  the levels before using them.
- Create simple board and table views if useful. Filter by repository or
  type rather than making separate boards for every category.
- Record a blocker on the issue and link its dependency. Add a blocked field
  or label only if a view of blocked work is useful.

Before implementation, check current GitHub functionality and permissions,
including how issue state, Project status, and automation interact. Closing
an issue and moving a Project item are distinct actions unless configured
otherwise; document any automation actually enabled.

## Working with the board

Triage incoming work regularly as capacity allows, and review priorities
with the people doing the work. Assign someone only with their agreement;
an assignee is a coordination aid, not a guarantee of availability. Keep
status and important decisions reasonably current. Explain closures or
deferrals on the issue.

Iterations, estimates, daily meetings, and velocity metrics are optional.
Do not use a Project as a surveillance or individual performance tool.
Adapt fields and views after trying them with real work.
