# Security vulnerability reporting and response

**Status:** Proposed guidance for discussion. It is not an adopted security
policy and does not establish a reporting channel, supported versions, or
response-time commitments.

## Purpose and scope

This guidance describes a possible shared approach for receiving and handling
suspected vulnerabilities in Foundation projects. Projects may need
additional instructions or a different process. Maintainers should identify
who can make and carry out security decisions for each project.

## Preparing to receive reports

For eligible public repositories, GitHub private vulnerability reporting is
the proposed starting point. It lets someone submit a report privately to
the maintainers of the affected repository. The feature must be enabled
separately from publishing a security policy.

Before directing reporters to it:

1. Enable private vulnerability reporting for the repository and verify
   that the reporting option is available.
2. Identify who can access reports and who will monitor and respond to
   them. Review access and notifications.
3. Publish a security policy explaining how to report, what information
   is useful, and which versions are supported, if applicable. State only
   expectations the project can actually meet.
4. Check the reporting instructions from a reporter's perspective and
   update links in contribution guides and issue forms.

A default `SECURITY.md` in the public organization `.github` repository can
provide shared instructions where a project has no policy of its own.
Individual repositories can override it. The default policy does not enable
private reporting, and its instructions must be accurate for the
repositories that inherit it.

If a repository does not have a working private reporting route, do not
direct people to an unavailable form or ask them to post vulnerability
details publicly. Establish and document a suitable private route before
soliciting reports. Someone seeking a contact can ask publicly for a private
reporting route without including vulnerability details.

## Handling a report

The following is a suggested workflow, not a promise of particular response
times or outcomes:

1. Acknowledge the report as capacity permits and communicate privately with
   the reporter. Request only information needed to understand the issue.
2. Assess the affected project, versions, impact, and next steps. Involve
   people who need access to investigate; keep the report and sensitive
   details private.
3. Investigate and verify the issue, coordinate a fix or other mitigation
   where appropriate, and validate the result. Use private collaboration
   mechanisms where available; avoid exposing the issue in public records
   before disclosure.
4. Coordinate disclosure with the reporter and relevant maintainers.
   Consider when users can act on the information and how to communicate
   affected versions and available mitigations. Credit the reporter with
   their agreement where appropriate.
5. After disclosure, publish appropriate guidance or an advisory and link
   relevant public changes. Record lessons and improve the process where
   useful.

Projects should avoid promising a fixed disclosure deadline, a reward, or
support for specific versions unless authorized maintainers have agreed to
and can sustain that commitment.

## Further reference

- [Configuring GitHub private vulnerability reporting](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/configure-vulnerability-reporting/configure-for-a-repository)
- [Coordinated disclosure on GitHub](https://docs.github.com/en/code-security/concepts/vulnerability-reporting-and-management/coordinated-disclosure)
- [GitHub default community health files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)
