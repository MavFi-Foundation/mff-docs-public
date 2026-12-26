# Contributing

**Status:** Proposed guidance. Contribution channels and review capacity vary
by project; this document does not establish a policy or promise a response.

Thank you for your interest in contributing. Check the project's README,
license, and contribution instructions first. Project-specific instructions
take precedence over this draft.

For a substantial idea, consider starting a discussion before investing in
implementation, if the project offers that channel. For a clear bug, follow
the project's reporting instructions; a support discussion can help when it
is unclear whether behavior is a bug. Small corrections may be suitable for
a pull request without a prior discussion. See
[Discussions, support, and issues](process/discussions-and-issues.md) for the
proposed workflow.

Follow the project's conventions, explain the change, and include appropriate
tests or other verification. Be considerate of volunteers' availability and
avoid assuming that a proposal or pull request will be accepted.

Do not disclose suspected security vulnerabilities or sensitive information
in public issues, discussions, or pull requests. Consult the project's
security policy for a private reporting channel, if one is available.

## Commit messages

**Status:** Proposed guidance. Project-specific conventions take precedence
when they are established.

Projects SHOULD use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
as the default format when they do not define a project-specific convention.
Projects MAY use an alternate format when it provides a clear benefit and the
convention is documented for contributors.

When using Conventional Commits, the format SHOULD be:

```text
<type>[optional scope]: <short description>

[optional body]

[optional footer(s)]
```

For example:

```text
fix(#123): correct the broken profile validation

The profile form accepted an invalid phone number.

Refactored the shared validator so registration can reuse it.

Fixes #123
```

Contributors SHOULD use concise types such as `fix`, `feat`, `enhance`, `docs`,
`refactor`, `test`, or `chore`. The subject SHOULD be short and closely aligned
with the issue title. A body MAY be used when useful: it SHOULD include relevant
issue context and implementation details that are not apparent from the diff.
Issue-closing references SHOULD be in the footer.

For general commit-message quality, the [seven rules of a great Git commit
message](https://cbea.ms/git-commit/) are also useful: separate the subject
and body, keep the subject concise, use an imperative mood, and explain context
and rationale where needed.
