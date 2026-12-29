# Changelog

## Unreleased

- Document installation with `npx skills`, `gh skill`, and manually, including
  Claude Code and Codex specifics.
- Add `scripts/install` for manual copy or symlink installation.
- CI now runs `scripts/validate` (previously it checked only one skill) and
  smoke-tests the installer.
- `scripts/validate` derives the skill list from `skills/`, enforces the
  500-line `SKILL.md` guideline, checks staged changes for whitespace errors,
  and
  skips the `gh skill` check when the command is unavailable.
- Shorten `specification-reconciliation-audit/SKILL.md` below 500 lines without
  removing requirements.
