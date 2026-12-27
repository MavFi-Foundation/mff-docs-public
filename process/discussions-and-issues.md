# Discussions, support, and issues

**Status:** Proposed workflow. Use a project's actual instructions and
available channels; the categories below are not necessarily enabled.

## Choosing a starting point

| Request | Suggested starting point |
| --- | --- |
| Enhancement idea or substantial change | Discussion, so the need and options can be explored |
| Question or uncertain behavior | Support discussion, if available |
| Clear, reproducible bug | Bug issue using the project's reporting instructions |
| Small correction | Issue or pull request, according to project guidance |
| Suspected security vulnerability | Private channel described by the project's security policy, if available; not a public discussion or issue |

Possible Discussion categories include Ideas and enhancements, Questions
and support, Project proposals, General collaboration, and Process
suggestions. Start with fewer if that better suits the community.

Before creating a request, search existing discussions and issues for a
match. Describe the goal or problem and relevant context without including
passwords, tokens, private data, or other sensitive information.

## Issue templates

Organization-wide issue templates are available to guide reporters toward
providing relevant information for Bugs, Features, Tasks, and Research work.
See the [.github repository](https://github.com/MavFi-Foundation/.github/tree/main/.github/ISSUE_TEMPLATE)
for the configured templates.

Projects can customize their issue templates and chooser, including adding a
link to their own Discussions when available. GitHub does not combine these
with the organization defaults: a repository with valid issue templates or
chooser configuration in its own `.github/ISSUE_TEMPLATE` folder does not
use any files from the default folder. Include any desired shared templates
and links in the project configuration. See GitHub's
[default community health files guidance](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file).

## From discussion to tracked work

1. Explore the need and alternatives with interested participants.
2. A maintainer or other person responsible for triage determines whether
   the work is understood and appropriate to track, needs more information,
   or should remain a discussion. Record the reasoning when useful.
3. For work worth tracking, create an issue with a concise outcome, enough
   context to proceed, and a link to the discussion. Link back from the
   discussion. Use conversion when supported and appropriate, checking that
   relevant context and links remain accessible.
4. Add the issue to a Project when that helps with planning. Link related
   issues and pull requests rather than maintaining duplicate descriptions.
5. Communicate the outcome in the relevant thread. An issue can be closed
   without implementation with a short explanation.

Not every idea needs an issue, and an issue does not guarantee scheduling,
assignment, or acceptance. Contributors can ask questions without first
producing a complete proposal.

## Uncertain support reports

Ask for the expected and actual behavior, relevant environment, and safe
reproduction steps. If investigation is needed, a triage label can make that
visible. When a defect is confirmed, create or update a Bug issue; when the
request is an enhancement, track it using the appropriate work-item type.
If the answer is usage or configuration guidance, answer in the discussion
and improve documentation when appropriate. Keep links between records.

If a vulnerability is suspected, do not request exploit details publicly.
Follow an established private reporting channel if one exists. If no such
channel is documented, do not post sensitive details publicly; maintainers
should establish and document a suitable private route before soliciting
security reports.
