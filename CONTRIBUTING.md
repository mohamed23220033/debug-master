# Contributing to Debug Master

Thanks for helping developers squash bugs faster! ⭐

## Ways to contribute

- **Examples** — add a bug → root cause → fix story to
  `examples/before-after.md` (symptom, evidence, root cause, minimal fix,
  why it works).
- **Skill improvements** — clearer instructions, new suspects in the
  bug-class checklist, or sharper safety rules in
  `skills/debug-master/SKILL.md`.
- **Bug reports / ideas** — open an issue describing where Debug Master
  helped or fell short — ideally the debugging session that went wrong.

## Guidelines

1. Keep changes small and focused — one idea per PR.
2. Explain the *why*: a good contribution teaches a reusable debugging pattern.
3. Match the existing style of the file you are editing.
4. Test the skill: load it (`@debug-master`) on a sample bug and confirm
   the output follows the workflow in `SKILL.md`.

## Getting started

```bash
git clone https://github.com/mohamed23220033/debug-master.git
cd debug-master
# Copy skills/debug-master into your coding assistant's skills directory,
# then load it (e.g. "@debug-master") to test your changes.
```

By contributing, you agree your contributions are licensed under the MIT License.
