# Security scanning

**Status:** Proposed guidance, including a proposed CodeQL requirement. It
has not been adopted and does not claim that scanning is configured or
successful in any repository.

## CodeQL for public repositories

The proposed requirement is that public repositories with CodeQL-supported
code or GitHub Actions workflows run CodeQL security scanning. Repositories
with no supported content should document that CodeQL does not currently
apply and revisit that assessment when their contents change.

For an applicable repository:

1. Enable CodeQL code scanning with an appropriate security query suite,
   using default or advanced setup as appropriate for the project.
2. Check that the supported content intended for analysis is included and
   that a scan completes successfully. An enabled configuration or a
   failed scan alone is not evidence of a successful scan.
3. Review scan failures and alerts, investigate findings, and track
   appropriate follow-up. Revisit coverage as languages, workflows, and
   build processes change.

CodeQL's default setup is a reasonable starting point, but it does not
necessarily analyze generated code. Projects that depend on generated code
should assess whether a build-based configuration is needed. Check an
existing configuration before switching setup types: GitHub notes that
switching to default setup can disable an existing CodeQL workflow.

Code scanning does not guarantee that software is secure. It complements
review, testing, dependency and secret scanning, and a private vulnerability
reporting process.

## Reviewing and resolving alerts

Treat an alert as a potential problem, not proof of a vulnerability or a
false positive. Review the rule description, affected code, applicable
versions and execution paths, and the potential impact. For a CodeQL
data-flow alert, inspect the reported path from source to sink and assess
whether any validation or other protection actually applies in that context.
Use safe, focused tests or a second review when helpful; a passing test
alone does not prove that every relevant path is safe.

- **Confirmed or plausible issue:** Assess priority and track investigation
  or remediation. Fix or mitigate it, verify the change with relevant tests
  and a successful scan, and check the alert's state. Handle sensitive
  findings through an established private process rather than exposing
  details in public issues or comments.
- **Uncertain:** Keep the alert open while gathering evidence or seeking
  relevant expertise. Record a safe next step where appropriate.
- **Confirmed false positive:** Document the evidence and assumptions
  supporting that conclusion. In GitHub code scanning, dismiss the alert
  with the **false positive** reason and a concise, non-sensitive
  explanation. A dismissal applies across branches; review affected
  branches before dismissing. The alert can be reopened if its assumptions
  change or the conclusion proves incorrect.
- **Real issue not being fixed:** Do not call it a false positive. Use the
  appropriate available dismissal reason only after assessing the risk and
  documenting the decision and any follow-up.

Revisit dismissed alerts when relevant code, configuration, or assumptions
change. Avoid broad suppressions and bulk dismissals unless each affected
case has been assessed; do not disable a rule merely to reduce alert counts.
Keep sensitive evidence out of comments and other records that may be
visible to an unintended audience.

## Additional tools

Additional tools for analyzing compiled code are candidates for evaluation.

## Further reference

- [GitHub: CodeQL code scanning](https://docs.github.com/en/code-security/concepts/code-scanning/codeql/codeql-code-scanning)
- [GitHub: Configuring CodeQL default setup](https://docs.github.com/en/code-security/how-tos/find-and-fix-code-vulnerabilities/configure-code-scanning/configure-code-scanning)
- [GitHub: CodeQL scanning for compiled languages](https://docs.github.com/en/code-security/how-tos/find-and-fix-code-vulnerabilities/manage-your-configuration/codeql-code-scanning-for-compiled-languages)
- [GitHub: Resolving code scanning alerts](https://docs.github.com/en/code-security/how-tos/manage-security-alerts/manage-code-scanning-alerts/resolve-alerts)
- [Security vulnerability reporting and response](security-reporting.md)
