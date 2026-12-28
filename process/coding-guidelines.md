# Coding guidelines

**Status:** Published organization-wide guidance, not a policy. Projects may
adapt it to their needs.

These guidelines aim to make code readable and reasonably consistent across
editors and other tools while allowing contributors to work in ways that
suit them. The keywords **SHOULD**, **SHOULD NOT**, and **MAY** have the
meanings described in [Requirement language](requirement-language.md) when
they appear in all capitals.

## For contributors

- Write code that is clear to readers and maintainers. Prefer straightforward
  solutions and descriptive names.
- Follow the project's documented conventions and the style of the
  surrounding code. Where there is no project convention, use common
  practices for the language or platform.
- Keep formatting readable across tools. Follow project settings for things
  such as indentation, encoding, and line endings when they are provided.
- Keep changes focused; avoid reformatting unrelated code unless there is a
  reason to do so.

## For maintainers

Projects MAY define their own coding guidelines to suit their languages,
platforms, and communities. Document conventions that contributors need to
know, including any formatting or linting tools used by the project.

Coding standards SHOULD NOT impose unnecessary constraints on contributors.
Prefer guidelines with a clear benefit to readability, consistent display,
maintainability, or the needs of the project. Allow room for contributors to
use their preferred editors and workflows, and avoid enforcing preferences
that provide little practical benefit.

Shared configuration, such as an [EditorConfig](https://editorconfig.org/)
file, can help supported tools apply agreed formatting without prescribing
an editor. Automated checks can be useful when they address a project need,
but need not enforce every stylistic preference.

## Example

The [ASP.NET Core coding guidelines](https://github.com/dotnet/aspnetcore/wiki/Engineering-guidelines#coding-guidelines)
illustrate one project's approach to .NET code. They are a reference, not a
Foundation-wide standard; projects can choose practices appropriate to them.
