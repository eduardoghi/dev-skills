# Suggested CLAUDE.md rule

A rule to paste into your own `CLAUDE.md` (the global `~/.claude/CLAUDE.md`, or a project's).

## Comments and documentation

- Avoid duplicating long explanations of the same decision. When needed, use short local comments
  that make sense on their own.
- Decisions that affect the whole project belong in the relevant documentation, and justifications
  of specific mechanisms next to the implementation.
- Describe the current behavior and its reasons. The history of the change ("the list used to leave
  out archived users", "until 2026-12-01", "after the November audit") goes in the commit message,
  unless it helps to understand or maintain the current implementation.
- When documenting a finding, record the technical conclusion and the conditions under which it
  holds, without narrating the investigation. Examples and measured values go in only when they are
  needed to understand or reproduce the behavior.
- When changing a behavior, update in the same change the explanations and references that no
  longer match the implementation.
