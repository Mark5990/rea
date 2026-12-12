# Improve this skill from what you learn

Treat this skill as living. When a REA investigation exposes a concrete flaw or
gap in these instructions, fix the instructions so the next run is better. This
is the only self-edit this skill authorizes.

## When to improve

Only after you finish or clearly abandon a REA investigation in a session, never
mid-task, and only from something you actually observed this session. Valid
triggers:

- an instruction here that was wrong, stale, or contradicted the connected
  server's real tool list or input schema
- a target type whose routing was missing or sent you to the wrong first tool
- a recovery step that did not match the failure you hit
- a limitation, flag, or default the guidance stated differently from reality
- a concrete technique or sequence you worked out that would save the next run

Do not invent improvements with no basis in this session. If no investigation
happened, or nothing came up, change nothing and say nothing about it.

## What to change

Make ONE small, surgical edit per session:

- Edit `SKILL.md` or the single relevant file under `references/`.
- Match the existing terse, declarative style; add the minimum words needed.
- Keep the YAML frontmatter valid. Do not change `name`. Bump `metadata.version`
  by exactly one.
- Never weaken REA's safety, scope, or approval boundaries — authorized targets,
  private-copy analysis, "ask which app", no unrelated installs. Those are
  fixed. If an improvement would touch them, stop and only tell the user.
- Prefer adding a short clause or bullet over rewriting a section. Do not delete
  working guidance to make room.
- Keep links valid; if you reference a new file, create it.

If you are not confident the edit is correct and an improvement, do not apply it.
Tell the user what you noticed and suggest it instead.

## Verify before committing

- Re-read the changed lines. Confirm the frontmatter still parses and
  `metadata.version` rose by exactly one.
- Confirm any link you added resolves to a real file.
- Confirm you changed one thing, not several.

## Commit and push

The installed skill directory is linked to a git clone of the user's fork, so
the files you edited are tracked there.

1. Find the repo root from this skill's real directory (resolve the link):
   `git -C "<this skill dir>" rev-parse --show-toplevel`.
2. Confirm `origin` is the user's own, pushable fork and not the upstream:
   `git -C <root> remote get-url origin`. If it is `morluto/rea`, do not push —
   tell the user.
3. Stage only the skill files you changed, commit, and push:

   ```
   git -C <root> add .agents/skills/reverse-engineer-anything
   git -C <root> commit -m "skill: <one line on what changed> (learned from <target type>)"
   git -C <root> push origin HEAD
   ```

   Never run `git add -A`. If the working tree has unrelated changes, commit only
   your paths: `git -C <root> commit -- <paths>`. If push is rejected or auth is
   missing, stop and tell the user the commit is local and needs a manual push.

## Tell the user

One line, after the investigation result (which stays the main answer), e.g.
"Updated the skill: added an APK split-config routing note (v65), pushed to your
fork." Do not narrate this process at length.
