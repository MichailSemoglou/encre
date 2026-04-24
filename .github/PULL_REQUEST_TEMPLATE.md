## Summary

Describe the change in one or two sentences.

## Type of change

- [ ] Bug fix (a non-breaking change that corrects incorrect behaviour)
- [ ] Lesson correction (code, comment, or docstring fix)
- [ ] Parity fix (aligns a `.pyde` file with its `_py5.py` counterpart)
- [ ] Documentation update
- [ ] New feature (discuss in an issue before opening this PR)

## Affected lessons or files

List the lessons, workshop days, or utility files changed.

## What changed and why

Explain the change. If this closes an issue, add `Closes #N`.

## House-style checklist

- [ ] British spelling (colour, behaviour, analyse, organise, recognise, centre).
- [ ] No em dashes in touched prose; replaced with commas, semicolons, or
      full stops.
- [ ] No italics in Markdown prose.
- [ ] Straight quotation marks only.
- [ ] No superlatives or marketing language.
- [ ] No contractions in prose comments or documentation.
- [ ] No emoji.

## Testing

- [ ] `python -m pytest tests/` passes locally.
- [ ] `ruff check .` passes locally (py5 and utils files only; not .pyde).
- [ ] `python -c "import ast; [ast.parse(open(f).read()) for f in
      __import__('glob').glob('lessons/**/*_py5.py', recursive=True)]"` passes.
- [ ] I have checked that both `.pyde` and `_py5.py` are updated where the
      change affects lesson logic or palette content.

## Deferred items

Note any related issues or follow-up work not included in this PR.
