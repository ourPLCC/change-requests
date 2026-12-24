---
id: CR-196
title: A Java `top` fragment is silently discarded
status: Done
assignee:
  - '@StoneyJackson'
created_date: '2026-10-06'
updated_date: '2026-12-24 21:07'
labels: []
dependencies: []
references:
  - ../../../plcc-ng/dev-docs/specs/2026-12-24-java-top-fragment-design.md
type: fix
project: plcc-ng
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
[`docs/language-guide/languages/java.md`](../../../plcc-ng/docs/language-guide/languages/java.md)
documents a `top` fragment kind for Java — *"Top of the file, before the class
/ Package declarations"* — but the Java emitter never emits it. A
`SomeClass:top` block in a Java spec is accepted, validated, carried all the
way into `model.json`, and then dropped on the floor without an error, a
warning, or any output.

The code never selects the fragment.
[`java/emit.py`](../../../plcc-ng/src/plcc/lang/ext/java/emit.py) renders its class
template with four fragment kinds:

```python
content = class_template.render(
    cls=cls,
    import_fragments=[f for f in frags if f['kind'] == 'import'],
    class_fragments=[f for f in frags if f['kind'] == 'class'],
    init_fragments=[f for f in frags if f['kind'] == 'init'],
    body_fragments=[f for f in frags if f['kind'] == 'body'],
)
```

There is no `top_fragments` argument, and
`templates/class_file.java.jinja` contains no reference to one. Compare
[`python/emit.py`](../../../plcc-ng/src/plcc/lang/ext/python/emit.py), which passes
`top_fragments=[f for f in frags if f['kind'] == 'top']`, and whose template
renders it first.

`'top'` is a recognized modifier in
[`build_model.py`](../../../plcc-ng/src/plcc/model/build_model.py)'s `_compute_kind`, so
nothing upstream rejects the block — which is why the failure is silent rather
than an error.

Java is the only affected target:

| Target | `top` in `emit.py` | `top` in template |
| --- | --- | --- |
| Python | yes | yes |
| JavaScript | yes | yes |
| Haskell | yes | n/a (no Jinja templates) |
| **Java** | **no** | **no** |

### Steps to Reproduce

1. Write a Java spec with a `top` fragment on any grammar class:

   ```text
   SomeClass:top
   %%%
   // marker comment
   %%%
   ```

2. Run `plcc-make` (or `plcc-java-emit` directly on the model JSON).
3. Inspect the generated `SomeClass.java`.

The block's content is absent, and the command exits 0.

### Notes

Two defensible fixes, and they are not equivalent:

1. **Implement it.** Pass `top_fragments` and render it ahead of the imports,
   matching Python and JavaScript. Note that what the docs claim it is *for* —
   package declarations — is questionable: plcc-ng generates Java into a flat
   directory with no package statement, and a user-supplied `package` line
   would break the build layout rather than help. So implementing the hook
   faithfully may deliver a feature whose documented use case does not work.
2. **Remove it from the Java docs.** If there is no legal Java construct that
   belongs above the import section in generated output, the honest fix is to
   drop the row from the fragment-kinds table and reject `top` for the Java
   target, so the error is loud instead of silent.

Deciding between them needs an answer to "what would a Java author legitimately
put there?" — worth settling before writing code.

Either way, the silent discard is the bug: an accepted, validated block that
produces nothing is the worst of the three outcomes.

Found while scoping CR-195, which audits
how the `top` and `import` hooks behave per target because those hooks are
file-relative and a single module has no per-class file.

Migrated from plcc-ng #196.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A Java 'top' fragment is rendered in the generated class file before the import fragments, for concrete and abstract classes
- [x] #2 Generated Java is unchanged for specs with no 'top' fragment
- [x] #3 docs/language-guide/languages/java.md describes 'top' as before the imports, for file header comments, and says package declarations are not supported
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Found while designing: JavaScript accepts a ':class' fragment and silently drops it (javascript/emit.py never selects it; the docs say JavaScript has no class hook, but nothing reports an error). Haskell appears, from reading emit.py and validate.py (not reproduced), to drop ':class' and ':init' the same way. Triage at close.

At close: confirmed by running the emitters. plcc-javascript-emit drops ':class'; plcc-haskell-emit drops ':class' and ':init'; both exit 0 with no message.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Java 'top' fragments are now rendered at the start of the class file, before the import fragments, instead of being dropped; java.md now describes 'top' as for file header comments and says package declarations are not supported. Merged in https://github.com/ourPLCC/plcc-ng/pull/357 and released in v2.0.11. Verified by a new unit test for concrete and abstract classes, a plcc-make build of the CR's example, a byte-identical comparison with the previous output for a sample model without 'top', and passing CI.
<!-- SECTION:FINAL_SUMMARY:END -->
