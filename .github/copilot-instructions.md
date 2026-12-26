<!-- Shared public instruction source commit: e595932cbe411203d8f2fa6bd9d59a2bd0ad9a05; local update pending review. -->
<!-- BEGIN shared public instructions -->
Apply these instructions to all work, including code review. Check the
relevant project instructions and the public guidance in
[mff-docs-public](https://github.com/MavFi-Foundation/mff-docs-public).
Determine whether each document is adopted, proposed, or a working draft;
do not turn recommendations into requirements. If relevant guidance cannot
be accessed or its status is unclear, say so and ask a maintainer rather
than inventing a rule or claiming the review is complete.

Before relying on a repository's shared instructions, compare them with the
current public instructions in
[`MavFi-Foundation/.github`](https://github.com/MavFi-Foundation/.github/blob/main/.github/copilot-instructions.md)
when accessible. If they differ, are missing, or cannot be checked, report
the limitation and ask a maintainer to reconcile them; do not claim that the
review used current guidance. Follow the repository's own instructions too.

## Public information and accuracy

- Treat issues, pull requests, comments, commits, branches, logs, artifacts,
  documentation, and deployed sites as public when their audience is public
  or uncertain, even if the source repository is private.
- Never disclose private-source information, including private repository
  names, paths, links, quotations, paraphrases, or identifying context, in
  public output. Do not copy secrets, personal information, or other
  non-public material. A fact is not cleared for publication merely because
  it appears in a private draft; verify it independently against an appropriate
  public source and obtain any required approval.
- If a finding depends on non-public information, do not publish its details
  or an actionable fix that reveals them. Use the organization's private
  maintainer handoff; a public comment, if appropriate, must be generic and
  contain no sensitive context. If a safe handoff is unavailable, stop and
  request maintainer assistance without exposing the information.
- Verify public claims about the Foundation, its legal and tax status,
  governance, policies, programs, services, funding, projects, and
  capabilities against current, appropriate public sources. Distinguish
  plans and aspirations from existing operations and adopted decisions.
  Do not assert legal compliance or tax treatment without qualified review.
  Flag uncertainty and refer legal, regulatory, and nonprofit questions to
  authorized maintainers and qualified professionals.
- Check permission, licensing, attribution, accessibility, and appropriate
  handling of data and assets before publication. Do not invent a reporting
  channel, policy, approval, or commitment.

## Implementation and review

- Follow applicable adopted policies, project conventions, licenses, and
  task-relevant guidance. Make focused changes, preserve intended behavior,
  and run appropriate tests or other verification; report any limitations.
- In reviews, check for correctness, security, privacy, accessibility, and
  misleading organizational or nonprofit claims as relevant to the change.
  Report actionable, evidenced findings without overstating certainty or
  exposing private information. A review is not a legal opinion or a
  guarantee of compliance.

## Commit messages

- Agents and projects SHOULD use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
  as the default commit-message format.
- A project MAY use an alternate format when that format provides a clear
  benefit to the project. Any project-specific convention SHOULD be documented.
- When using Conventional Commits, the format SHOULD be:

  ```text
  <type>[optional scope]: <short description>

  [optional body]

  [optional footer(s)]
  ```

- Commit types SHOULD be concise, such as `fix`, `feat`, `enhance`, `docs`, `refactor`,
  `test`, or `chore`.
- When the change is for an issue, `(#<issue-number>)` SHOULD be used as the optional
  scope only when that placement is useful; otherwise place issue references
  in the footer.
- The subject SHOULD be short and closely aligned with the issue title.
- The body MAY be used when useful. It SHOULD include relevant issue context and
  implementation or refactoring details that are not apparent from the diff.
- Issue-closing references SHOULD be in the footer, such as `Fixes #123`.
- Commit messages SHOULD NOT list every file or provide an exhaustive summary
  of the diff.
<!-- END shared public instructions -->
