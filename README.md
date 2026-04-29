# dot-tag

`dot-tag` is a minimal convention for attaching named, discoverable tags to
directories using ordinary files.

The core idea is simple:

- A file named `<name>.tag` indicates that the containing directory carries the
  tag `<name>`.
- The protocol defines discovery and naming only.
- The meaning of a tag is defined by the provider that owns the tag name.

This keeps the base convention small and portable:

- no central manifest file
- no shared schema between providers
- no platform-specific filesystem features
- no required file contents

## Example

If a directory contains:

```text
generated.tag
```

then the directory is tagged with `generated`.

If a tool knows what `generated` means, it may interpret that tag according to
its own specification. Tools that do not know the tag must ignore it.

## Scope

`dot-tag` intentionally does not define:

- inheritance
- subtree behavior
- negation
- precedence between different tag types
- automatic behavior for unknown tags

Those semantics are provider-defined, not part of the core protocol.

## Files

- [SPEC.md](./SPEC.md): v0 protocol draft
- [examples/generated.tag](./examples/generated.tag): example tag file

## Status

Draft.
