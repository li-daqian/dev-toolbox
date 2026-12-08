# Agent Skills

Install skills through upstream Codex marketplaces:

```bash
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock

codex plugin marketplace add mvanhorn/last30days-skill
codex plugin add last30days@last30days-skill
```

The repository no longer manages third-party skill checkouts, symlinks, copies,
removal scripts, or systemd update units. These Codex commands do not install
skills into Claude Code; use the upstream Claude Code installation instructions
when needed. Avoid activating both a legacy skill copy and its plugin.

last30days runtime dependencies, including Python 3.12+, Node.js and `yt-dlp`,
are separate from plugin installation. Prepare them according to upstream
instructions and ensure they are on the Agent's PATH. Additional data sources
may require credentials or optional tools configured through the upstream setup
workflow. Migrating the skill does not require deleting research configuration,
saved results, or existing runtime tools.

Verify Codex installation with:

```bash
codex plugin list --marketplace mattpocock --json
codex plugin list --marketplace last30days-skill --json
```

Confirm `installed` and `enabled` are true. For a runtime check, invoke
`$last30days` in a new Codex session and request a source health check; source
availability still depends on configured tools and credentials.
