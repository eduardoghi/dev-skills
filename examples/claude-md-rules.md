# Suggested CLAUDE.md rules

Rules to paste into your own `CLAUDE.md` (the global `~/.claude/CLAUDE.md`, or a project's). Each
section stands on its own, so take only the ones you want.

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

## Library documentation

Check Context7 before answering about the APIs, configuration, commands or migrations of external
libraries, frameworks and SDKs, or before introducing a use the project doesn't have yet. Use the
documentation of the version the project uses and, in a migration, also that of the target version.
If it is unavailable or not enough, check the official documentation or the dependency's source code.

Equivalent uses that already exist in the project don't need a check, except when investigating a
problem related to them or migrating to another version. Don't check documentation for tasks that
don't depend on external APIs.

## Tests

- Don't use execution time as a performance criterion in automated tests. Time limits are fine to keep a
  test from hanging or to check timing behavior of the system, with room for differences between
  environments.
- To check algorithmic complexity, prefer counting operations at different input sizes. Measure
  performance by time only in a controlled environment.
- When waiting for asynchronous work, wait for the condition instead of an arbitrary delay.
- When testing behavior that depends on the date or time, prefer a controlled clock over the real one.
