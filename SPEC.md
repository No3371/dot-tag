# dot-tag Specification

Version: v0-draft

## 1. Purpose

`dot-tag` defines a minimal filesystem convention for attaching named tags to
directories by the presence of files ending in `.tag`.

The protocol standardizes only how a tag is identified. It does not standardize
what any particular tag means.

## 2. Tag File

A tag file is any file whose name matches:

```text
<tag-name>.tag
```

Examples:

- `generated.tag`
- `readonly.tag`
- `io.example.generated.tag`

## 3. Attachment

The presence of `<tag-name>.tag` means the containing directory is tagged with
`<tag-name>`.

This protocol attaches tags to directories only.

## 4. Identifier

The tag identifier is the filename with the final `.tag` suffix removed.

Examples:

- `generated.tag` -> `generated`
- `io.example.generated.tag` -> `io.example.generated`

## 5. Contents

The contents of a tag file are optional.

If present, contents are provider-defined and outside the core protocol.

## 6. Consumer Rules

Consumers of this protocol:

- must recognize a tag by filename
- must treat unknown tags as opaque
- must ignore tags they do not understand
- must not assume any semantics beyond the presence of a known tag name

## 7. Non-Goals

This version of the protocol does not define:

- inheritance to descendants
- propagation to sibling files
- conflict resolution
- negation
- a registry
- trust or security guarantees

These may be defined by individual tag providers or by future extensions.

## 8. Recommended Conventions

The following conventions are recommended but not required:

- use plain text if file contents are included
- use reverse-DNS style names where collision risk matters
- treat the file's presence as the primary signal

Examples:

- `io.example.generated.tag`
- `dev.example.readonly.tag`

## 9. Example

Directory:

```text
/project
  generated.tag
  src/
  docs/
```

Interpretation under the core protocol:

- `/project` carries the tag `generated`

Anything more specific than that is defined by the `generated` tag provider, not
by `dot-tag`.
