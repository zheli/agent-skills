# Agent Skills Collection

A collection of reusable agent skills for infrastructure, deployment, development, and local workflows.

## Available Skills

### Server Setup & Configuration

- **[Hetzner Server Initial Setup with Docker](./skills/setup-hetzner-docker-server/)** - Initialize a fresh Hetzner Ubuntu server with a non-root user configured for Docker application deployment.

### Git & GitHub Workflow

- **[Git Commit, Push, and Pull Request](./skills/git-commit-push-pr/)** - Commit all changes, push to remote, and create a GitHub pull request with an auto-generated description.
- **[Code Review](./skills/code-review/)** - Dispatch a code reviewer subagent to evaluate completed work against requirements, returning categorized issues (Critical / Important / Minor) and a clear merge verdict.

### Secrets & Local Environment

- **[Tweak Pi Sandbox Rules](./skills/tweak-pi-sandbox-rules/)** - Adjust global or project pi-sandbox permissions and verify allowed and blocked behavior in fresh Pi instances.
- **[Manage Repository Secrets](./skills/manage-repository-secrets/)** - Inject secrets into environment variables via `.envrc` and the `pass` CLI (`pass show` / `pass add`).

### Network Configuration

- **[Configure Hetzner Cloud Floating IP](./skills/configure-hetzner-floating-ip/)** - Configure a Hetzner Cloud Floating IP persistently on Ubuntu servers using Netplan.

### Project Management

- **[Create Linear Ticket](./skills/create-ticket/)** - Create Linear tickets from natural language descriptions using the `linear` CLI, with structured Background and Definition of Done sections.
- **[Markdown Task Tracking](./skills/markdown-task-tracking/)** - Track project tasks and epics in individual markdown files under `docs/`, with `docs/PROJECT.md` as the central index.
- **[Setup GTD Obsidian](./skills/setup-gtd-obsidian/)** - Ask for the vault path, store it in `~/.config/gtd-obsidian/config.toml`, bootstrap numbered `gtd/*` files if needed, and verify git sync.
- **[GTD Obsidian Vault](./skills/gtd-obsidian/)** - Capture, review, mark done, and pick next actions on numbered GTD lists (`5-gtd-inbox.md`, etc.) with automatic git pull/commit/push.

### Documentation & Reporting

- **[Markdown to HTML Report](./skills/markdown-to-html-report/)** - Generate a self-contained, human-friendly companion HTML report from a markdown document, with optional GitHub Pages publishing and AES-GCM password protection.

### Writing & Style

- **[Simplified Technical English](./skills/simplified-technical-english/)** - Rewrite prose (docs, READMEs, PR descriptions, error messages) into ASD-STE100 Simplified Technical English to remove "AI slop", with a deterministic linter that scores violations per 100 words.
- **[Comment Why, Not How](./skills/comment-why-not-how/)** - Rewrite code comments and doc comments in any language into one causal sentence that states why, not what the next line already shows.

### Music Library

- **[Manage Beets Music](./skills/manage-beets-music/)** - Import selected local tracks, fix metadata, convert to Apple Lossless beside the originals, embed cover art, and remove tracks from Beets.

## Cursor Plugins

- **[GitHub Multi-Token](./plugins/github-multi/)** - Fork of Cursor's GitHub MCP plugin with separate work and personal PATs (`github-work` / `github-personal`).
- **[WeChat MCP](./plugins/wechat-mcp/)** - macOS WeChat read/reply via [WeChat-MCP](https://github.com/BiboyQG/WeChat-MCP) (`uvx` stdio server).
- **[Humanize Kit](./plugins/humanize-kit/)** - Cursor packaging of [humanize-kit](https://github.com/Branded-Mayhem-Collective-LLC/humanize-kit): voice-profiler, humanize, and humanize-ig skills (local; no third-party API).

**Install:** Customize → Plugins → add repository `https://github.com/zheli/agent-skills` → install the plugin. For GitHub Multi-Token, set both tokens under Configure. WeChat MCP needs macOS, WeChat running, Accessibility for Cursor, and `uv` on `PATH`. Humanize Kit: run `voice-profiler` once, then `humanize` / `humanize-ig`. Full steps: [plugins/github-multi/README.md](./plugins/github-multi/README.md), [plugins/wechat-mcp/README.md](./plugins/wechat-mcp/README.md), [plugins/humanize-kit/README.md](./plugins/humanize-kit/README.md).
## Paseo Plugins

- **[Worktrunk Worktree Location Support](./plugins/worktrunk-worktree-location-support/)** - Place new Paseo worktrees using `worktree-path` from your Worktrunk user or source project config, with Paseo defaults when absent.

## Adding Skills

You can add all skills from this collection to your project using:

```bash
npx skills add https://github.com/zheli/agent-skills
```

## Contributing

1. Create a new directory under `skills/<skill-name>/`
2. Add `SKILL.md` (with YAML frontmatter), `README.md`, and `LICENSE`
3. Add a reference here under the appropriate category

## License

Original material in this repository is licensed under [MITNC-1.1](./LICENSE), using the [MIT + No Capture license](https://github.com/zheli/mitnc). Third-party material retains its existing terms: [the GitHub Multi-Token fork](./plugins/github-multi/LICENSE) and the upstream material used by [Code Review](./skills/code-review/LICENSE.upstream) and [Simplified Technical English](./skills/simplified-technical-english/LICENSE.upstream) retain their MIT notices.
