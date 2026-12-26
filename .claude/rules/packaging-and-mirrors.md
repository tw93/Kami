---
paths:
  - "skills/kami/**"
  - "scripts/build_metadata.py"
  - "scripts/package-skill.sh"
  - "scripts/release_gate.py"
  - "scripts/draft-release-notes.py"
  - "scripts/tests/test_package.py"
  - "plugins/**"
  - ".claude-plugin/**"
  - ".agents/**"
  - "docs/release.md"
  - ".github/workflows/release.yml"
  - "site/.well-known/**"
  - "site/feeds/**"
  - "site/schemamap.xml"
  - "site/kami-skill.md"
---

# Packaging, Generated Mirrors, And Release Hard Stops

## Generated Mirrors

`plugins/kami/skills/kami/` mirrors the distributable files from `skills/kami/`;
the two plugin manifests live in the outer `plugins/kami/` directory. The generated
copy excludes local fonts, render output, and caches. `.claude-plugin/marketplace.json`
and `.agents/plugins/marketplace.json`
point at it. Edit `skills/kami/` only and let `python3 scripts/build_metadata.py
--check` catch drift. Regenerate after any change under `skills/kami/`.

The same generator owns the site's machine-readable files under `site/`:
`.well-known/agent-skills/index.json` (carries a SHA-256 digest of `SKILL.md`, so any
skill edit changes it), `.well-known/mcp/server-card.json` (version plus the tool list
parsed out of `scripts/mcp_server.py` without importing it), `feeds/catalog.jsonld`
(built from `HTML_TEMPLATES` / `DIAGRAM_TEMPLATES`), `schemamap.xml`, and
`kami-skill.md` (the copy served at `/SKILL.md`). Never hand-edit these; change the source and
regenerate.

Marketplace, plugin path, version, or install-path changes need runtime installation
proof, not metadata proof. Claude Code: an isolated `HOME=/tmp/...` smoke with
`claude plugin marketplace add <path>`, `claude plugin install kami@kami`,
`claude plugin details kami@kami`, confirming the installed cache is the lightweight
`plugins/kami` tree. Codex: an isolated `CODEX_HOME=/tmp/...` smoke with
`codex plugin marketplace add <path>`, `codex plugin add kami@kami`,
`codex plugin list`.

## Refactor And Packaging Hard Stops

- The shipped archive must be the output of `bash scripts/package-skill.sh`: a
  top-level `kami/` directory under a 6 MB ceiling. A hand-zipped checkout is
  rejected on size.
- `scripts/package-skill.sh` packages `git ls-files skills/kami`, so an untracked new
  module passes every local import and silently disappears from the archive. When
  adding a runtime module, confirm it is tracked by Git before calling the change done.
- The archive is not tracked. `release.yml` builds it from the tagged commit and
  uploads it, so a fix reaches `npx skills add` and plugin installs on the next `main`
  push but reaches Claude Desktop users only at the next release; name the channel
  that actually carries the fix before saying "fixed, please update".
- A versioned release must come from a commit reachable from `origin/main` with a
  successful exact-SHA `check.yml` run triggered by a `main` push. Published
  same-version assets are immutable in practice: a rerun may reuse `kami.zip` only
  when its entry names and payloads are identical, otherwise cut a new patch version.

## Verification

- Packaging changes: `bash scripts/package-skill.sh dist/kami.zip`, then `unzip -l
  dist/kami.zip` to inspect for accidental large fonts, cache files, or a missing new
  helper.
- Marketplace or plugin changes: `python3 scripts/build_metadata.py --check` plus the
  isolated install smoke described under Generated Mirrors.
