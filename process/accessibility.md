# Accessibility

**Status:** Proposed organization-wide guidance, not an adopted policy or a
determination of legal compliance.

Accessible digital resources are part of MavFi Foundation's commitment to
inclusion. This guidance applies to digital products MavFi uses or offers:
internal systems, public websites and documentation, and applications that
MavFi develops, commissions, publishes, or makes available to the community.
It covers web, mobile, and native applications, including integrated
third-party components.

The keywords **MUST** and **SHOULD** in this document have the meanings
described in [RFC 2119][rfc2119] and [RFC 8174][rfc8174] only when they
appear in all capitals.

## Recommended baseline

Websites, web-based mobile apps, and web content that MavFi develops, commissions,
publishes, operates, or provides MUST conform to [WCAG 2.2 Level AA][wcag22],
whether for internal use or community use.

For native and other non-web applications, teams MUST design and evaluate
accessibility using applicable platform standards and
[WCAG2ICT][wcag2ict] as guidance for applying WCAG 2.2 criteria. Record
criteria that do not apply and the rationale. Do not claim formal WCAG
conformance when its conformance model does not fit the product.

WCAG version and conformance level are separate: 2.2 is the version; A, AA,
and AAA are levels. Level AA includes all Level A and Level AA success
criteria. Projects SHOULD also apply relevant Level AAA criteria where they
are practical and beneficial. This does not require full Level AAA
conformance; W3C does not recommend requiring it for entire sites.

This is an organization-wide target, not a statement that a particular law
applies to every project. Applicable laws, contracts, or other obligations
may specify a different or additional standard; projects MUST identify and
follow those obligations. For example, U.S. Section 508 and the ADA Title II
web rule specify different WCAG versions for their respective scopes.

## Tools and third-party components

A documentation generator or UI framework does not by itself establish that
the published site conforms. With tools such as DocFX or VuePress,
accessibility depends on the selected theme, plugins, customizations,
content, and generated output. The conformance target applies to the
integrated experience, including third-party components MavFi selects or
incorporates; a vendor limitation is not automatically an exception.

Before adopting or substantially changing a platform, theme, plugin, or
embedded service, projects SHOULD review current, version-specific
accessibility conformance information and test the integrated output.
Documentation or a vendor report is useful evidence, not a guarantee that
the configured site conforms. In particular, a report for WCAG 2.1 does not
establish conformance to the additional criteria in WCAG 2.2.

An integrated component that prevents conformance MUST be fixed, replaced,
or removed before a final release. Projects SHOULD fix, replace, or remove
such a component before publishing a pre-release. If a pre-release has an
unresolved barrier, projects SHOULD clearly communicate its scope and impact
to users and provide an accessible alternative where possible. Do not
describe an experience with an unresolved barrier as conforming.

## Evaluation

Evaluate the published site or app, not just its source content. Automated
tools can identify some issues, but do not establish conformance on their
own. Combine them with manual checks, including keyboard-only operation,
screen-reader use, zoom and reflow, and review of text alternatives,
captions, focus behavior, and color contrast. Repeat evaluation after
significant content, theme, plugin, or platform changes.

For downloadable documents and other non-web digital resources, use
accessible formats and identify the standards that apply to that content;
the web-content baseline does not replace any applicable document or ICT
requirements.

## Further reference

- [WCAG 2.2][wcag22] and its [conformance requirements][wcag-conformance]
- [WCAG2ICT][wcag2ict], guidance for applying WCAG to non-web documents and
  software
- [Section 508 Revised Standards][section-508]
- [U.S. ADA Title II web accessibility rule][ada-title-ii]
- [Requirement language](requirement-language.md)

[rfc2119]: https://www.rfc-editor.org/rfc/rfc2119.html
[rfc8174]: https://www.rfc-editor.org/rfc/rfc8174.html
[wcag22]: https://www.w3.org/TR/WCAG22/
[wcag-conformance]: https://www.w3.org/TR/WCAG22/#conformance-reqs
[wcag2ict]: https://www.w3.org/TR/wcag2ict-22/
[section-508]: https://www.access-board.gov/ict/
[ada-title-ii]: https://www.ada.gov/resources/2024-03-08-web-rule/
