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

## Where heavy files go

Before proposing a folder for a tool environment, model weights, a cache or other data read on every
run, check what kind of drive each candidate is, not only how much space it has free. On Windows,
`Get-PhysicalDisk` gives the media type and `Get-Partition` maps drive letters to disks.

- Prefer an SSD for what is read often, and leave a large HDD for archives such as finished renders.
- Package managers that hardlink from a cache, such as uv and pnpm, only do it within one volume, so
  an environment on the cache's volume avoids a second copy of large packages.
- Name the media type in the recommendation, so a wrong guess is easy to catch.
