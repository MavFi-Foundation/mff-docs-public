# Requirement language

**Status:** Recommended writing convention, not a requirement for documentation.

When a document needs to distinguish obligations from recommendations and
permissions, authors SHOULD use the keywords defined by [RFC 2119][rfc2119]
and clarified by [RFC 8174][rfc8174]. Using these keywords is encouraged,
not required; ordinary prose is appropriate when it communicates the meaning
more clearly.

## Meaning of the keywords

- **MUST** means an absolute requirement. **MUST NOT** means an absolute
  prohibition. Use these only when failure to comply means the stated
  requirement is not met.
- **SHOULD** means a strong recommendation. A valid reason may justify a
  different choice, but the implications should be understood and weighed.
  **SHOULD NOT** means a strong recommendation against something, with
  possible exceptions considered in the same way.
- **MAY** means something is optional or permitted; it is allowed, but not
  required.

Use the terms sparingly and consistently. In particular, do not use **MUST**
just for emphasis or **SHOULD** when you mean an absolute requirement. State
requirements so readers can tell what they need to do and, where useful, how
to verify it.

## Applying the convention

The keywords have their defined meanings only when written in all capitals.
If a document uses them in this formal sense, say so near the beginning. For
example:

> The key words "MUST", "MUST NOT", "SHOULD", "SHOULD NOT", and "MAY" are to
> be interpreted as described in [RFC 2119][rfc2119] and [RFC 8174][rfc8174]
> when, and only when, they appear in all capitals.

Lowercase uses of words such as "must", "should", and "may" have their
ordinary English meanings unless the document says otherwise. Authors do not
need to add this convention to every document; use it when the formal
distinction improves clarity.

## Further reference

- [RFC 2119: Key words for requirement levels][rfc2119]
- [RFC 8174: Uppercase vs. lowercase keywords][rfc8174]

[rfc2119]: https://www.rfc-editor.org/rfc/rfc2119.html
[rfc8174]: https://www.rfc-editor.org/rfc/rfc8174.html
