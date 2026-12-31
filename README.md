# diff

`diff.unified` creates a patch from two texts. `diff.apply` applies it. The [tests](tests/checks/main.hl) cover empty input, trailing newlines, Unicode and mismatched input.

Use `PatchLine` and `PatchHunk` to describe and export part of a change.
The [partial patch test](tests/checks/hunk.hl) shows how to select a hunk.
