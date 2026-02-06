# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

**OpenClaw** is a personal AI assistant that runs on your own devices. It answers you on channels you already use (WhatsApp, Telegram, Slack, Discord, Google Chat, Signal, iMessage, Microsoft Teams, WebChat), plus extension channels like BlueBubbles, Matrix, Zalo, and more. It can speak and listen on macOS/iOS/Android, and can render a live Canvas. The Gateway is the control plane; the product is the assistant.

- **Repository**: https://github.com/openclaw/openclaw
- **Documentation**: https://docs.openclaw.ai
- **License**: MIT

## Technology Stack

**Language & Runtime:**
- TypeScript 5.9.3 (ESM modules, strict mode)
- Node.js ≥22.12.0 (baseline requirement)
- Bun support (optional, preferred for dev scripts and faster TS execution)

**Build & Tooling:**
- **pnpm 10.23.0** (package manager, monorepo workspaces)
- **TypeScript compiler** (`tsc`) for type-checking and transpilation
- **Rolldown 1.0.0-rc.2** for bundling
- **Oxlint 1.42.0** - Fast, type-aware linting
- **Oxfmt 0.27.0** - Code formatting
- **Vitest 4.0.18** - Testing with V8 coverage

**Core Dependencies:**
- `@mariozechner/pi-*` (v0.50.x) - Pi agent core, AI, TUI, coding agent
- `@whiskeysockets/baileys` 7.0.0-rc.9 - WhatsApp web library
- `express` 5.2.1 - HTTP server
- `ws` 8.19.0 - WebSocket server
- `commander` 14.0.3 - CLI framework
- `zod` 4.3.6 - Runtime validation
- `@sinclair/typebox` 0.34.48 - JSON schema builder
- `sharp` 0.34.5 - Image processing
- `playwright-core` 1.58.1 - Browser automation

**Mobile Platforms:**
- iOS/macOS: Swift/SwiftUI (Xcode, xcodegen)
- Android: Kotlin/Gradle

## Architecture Overview

### Gateway Architecture
- WebSocket-based control plane (`src/gateway/`)
- Stateless HTTP methods with persistent WS subscriptions
- Server-client protocol defined via TypeBox schemas (`src/gateway/protocol.ts`)
- Hot reloading support for sessions and config
- Runs as menubar app on macOS; no separate LaunchAgent/helper label

### Agent Architecture
- Embedded Pi agent using `@mariozechner/pi-*` packages
- Session persistence in JSONL format (`~/.openclaw/agents/<agentId>/sessions/`)
- Auth profile rotation and model fallback
- Tool execution via bash/docker sandbox
- Session compaction and transcript management
- Entry point: `src/agents/pi-embedded-runner.ts`

### Plugin System
- **Channel plugins**: Inbound adapters + outbound drivers
- **Extension packages**: Live in `extensions/` workspace
- **Plugin registry**: Runtime loading and lifecycle management
- **SDK export**: Via `openclaw/plugin-sdk` alias (`src/plugin-sdk/index.ts`)
- **Config-driven**: Channel setup via configuration files
- **Install mechanism**: `npm install --omit=dev` in plugin dir; runtime deps must be in `dependencies`

### Channel Routing
- Modular channel drivers: Telegram, Discord, Slack, Signal, iMessage, WhatsApp web
- Core channels: `src/telegram`, `src/discord`, `src/slack`, `src/signal`, `src/imessage`, `src/web`
- Extension channels: `extensions/msteams`, `extensions/matrix`, `extensions/zalo`, `extensions/voice-call`, etc.
- Common allowlist/gating logic in `src/routing`
- Multi-account support per channel
- Delivery modes: direct vs gateway-routed

### Dependency Injection
- Factory functions for creating dependencies
- `createDefaultDeps` pattern throughout codebase
- Config-driven initialization
- Session resolution via key derivation

## Project Structure

### Monorepo Organization
```
openclaw/
├── src/                    # Main TypeScript source (2,519 .ts files)
│   ├── cli/               # CLI command implementations and routing
│   ├── commands/          # Individual command handlers (agent, gateway, channels)
│   ├── gateway/           # WebSocket-based gateway server
│   ├── agents/            # Pi agent embeddings (models, tools, sessions)
│   ├── channels/          # Messaging channel integrations
│   ├── telegram/          # Telegram channel driver
│   ├── discord/           # Discord channel driver
│   ├── slack/             # Slack channel driver
│   ├── signal/            # Signal channel driver
│   ├── imessage/          # iMessage channel driver
│   ├── web/               # WhatsApp web channel
│   ├── infra/             # Infrastructure (ports, paths, env, bonjour)
│   ├── config/            # Configuration management
│   ├── media/             # Media processing pipeline
│   ├── memory/            # Session and conversation memory
│   ├── plugins/           # Plugin runtime and registry
│   ├── plugin-sdk/        # Public SDK for plugin developers
│   └── providers/         # AI model providers (auth, fallback)
├── apps/                   # Native applications
│   ├── macos/             # Swift/SwiftUI macOS app
│   ├── ios/               # Swift/SwiftUI iOS app
│   ├── android/           # Kotlin/Gradle Android app
│   └── shared/            # Shared native libraries
├── extensions/             # Plugin workspace (32 plugins)
│   ├── matrix/            # Matrix channel plugin
│   ├── msteams/           # Microsoft Teams plugin
│   ├── signal/            # Signal plugin
│   ├── whatsapp/          # WhatsApp plugin
│   ├── memory-lancedb/    # LanceDB memory backend
│   └── ...                # Other channel/auth/memory plugins
├── packages/               # Monorepo packages
│   ├── clawdbot/          # Bot instance variant
│   └── moltbot/           # Another bot variant
├── skills/                 # 54 bundled skills (1password, github, canvas, discord)
├── ui/                     # Web UI (separate package)
├── docs/                   # Mintlify documentation (docs.openclaw.ai)
├── test/                   # Integration tests, helpers, mocks
├── vendor/                 # Vendored third-party code (a2ui)
├── scripts/                # Build and development scripts
├── git-hooks/              # Pre-commit hooks
├── dist/                   # Built output (TypeScript compilation)
└── openclaw.mjs            # CLI entry point
```

### Key Files & Entry Points
- **CLI Entry**: `openclaw.mjs` → `dist/entry.js`
- **Main Export**: `src/index.ts`
- **CLI Program**: `src/cli/program.ts` → `src/cli/program/build-program.js`
- **Gateway Server**: `src/gateway/server.ts` (WebSocket + HTTP)
- **Agent Runner**: `src/agents/pi-embedded-runner.ts`
- **Plugin SDK**: `src/plugin-sdk/index.ts`

### Module Organization
- **Tests**: Colocated `*.test.ts` files next to source
- **Built output**: `dist/` (TypeScript compilation target)
- **Docs**: `docs/` (Mintlify-hosted, images, configuration examples)
- **Plugins**: `extensions/*` (workspace packages)
  - Plugin-only deps stay in extension `package.json`
  - Don't add to root `package.json` unless core uses them
  - Avoid `workspace:*` in `dependencies` (breaks npm install)
  - Put `openclaw` in `devDependencies` or `peerDependencies`
- **Installers**: Served from `https://openclaw.ai/*` (live in sibling repo `../openclaw.ai`)

### Configuration & Storage
- **Base path**: `~/.openclaw/` (not configurable)
- **Sessions**: `~/.openclaw/sessions/` (JSONL format)
- **Agent sessions**: `~/.openclaw/agents/<agentId>/sessions/`
- **Credentials**: `~/.openclaw/credentials/` (web provider)
- **Environment variables**: See `~/.profile`

## Development Commands

### Installation & Setup
```bash
# Install dependencies (prefer pnpm)
pnpm install

# Also supported: bun install
# Keep pnpm-lock.yaml + Bun patching in sync when touching deps

# Install pre-commit hooks (runs same checks as CI)
prek install

# Build UI (auto-installs UI deps on first run)
pnpm ui:build

# Build TypeScript
pnpm build
```

### Development Workflow
```bash
# Run CLI in dev mode (using Bun for TS execution)
pnpm openclaw <command>
pnpm dev

# Node remains supported for built output
node dist/entry.js <command>

# Dev loop with auto-reload (watch mode)
pnpm gateway:watch

# Gateway dev mode (skip channels)
pnpm gateway:dev
```

### Build & Type-Checking
```bash
# Type-check and build
pnpm build

# Components:
# 1. Bundle A2UI canvas assets
# 2. TypeScript compilation (tsc)
# 3. Copy canvas assets to dist
# 4. Copy hook metadata
# 5. Write build info
```

### Linting & Formatting
```bash
# Lint (oxlint with type-aware checking)
pnpm lint

# Format check (oxfmt)
pnpm format

# Auto-fix formatting
pnpm format:fix

# Lint and format together
pnpm lint:fix
```

### Testing
```bash
# Run all unit tests (Vitest)
pnpm test

# Run tests with coverage (V8)
pnpm test:coverage

# Watch mode
pnpm test:watch

# E2E tests
pnpm test:e2e

# Live tests (requires real API credentials)
CLAWDBOT_LIVE_TEST=1 pnpm test:live
LIVE=1 pnpm test:live  # includes provider live tests

# Docker E2E tests
pnpm test:docker:live-models
pnpm test:docker:live-gateway
pnpm test:docker:onboard

# Full test suite
pnpm test:all
```

### Platform-Specific Commands

**macOS:**
```bash
# Package Mac app (defaults to current arch)
pnpm mac:package
# See release checklist: docs/platforms/mac/release.md

# Open Mac app
pnpm mac:open

# Restart Mac app
pnpm mac:restart
```

**iOS:**
```bash
# Generate Xcode project
pnpm ios:gen

# Build iOS app
pnpm ios:build

# Run on simulator
pnpm ios:run

# Open in Xcode
pnpm ios:open
```

**Android:**
```bash
# Assemble debug build
pnpm android:assemble

# Install debug build
pnpm android:install

# Build, install, and launch
pnpm android:run

# Run tests
pnpm android:test
```

## Coding Guidelines

### Style & Conventions
- **Language**: TypeScript (ESM modules), strict typing, avoid `any`
- **Formatting**: Run `pnpm lint` before commits (Oxlint + Oxfmt)
- **Comments**: Add brief comments for tricky or non-obvious logic
- **File size**: Aim for ~500-700 LOC; split/refactor when it improves clarity
- **Patterns**: Use existing patterns for CLI options and `createDefaultDeps` dependency injection

### Naming Conventions
- **Product name**: **OpenClaw** (in prose, docs headings, app names)
- **CLI/binary**: `openclaw` (lowercase - command, package, paths, config keys)
- **Config keys**: lowercase with dashes

### Code Organization
- Keep files concise; extract helpers instead of "V2" copies
- Use existing patterns for CLI options and dependency injection
- Prefer `createDefaultDeps` factory pattern for dependencies

## Testing Guidelines

### Framework & Coverage
- **Framework**: Vitest 4.0.18 with V8 coverage provider
- **Coverage thresholds**: 70% lines/branches/functions/statements
- **Test naming**: Match source with `*.test.ts`; E2E in `*.e2e.test.ts`
- **Max workers**: Do not set above 16 (already tested)

### Test Organization
- **Unit tests**: Colocated `*.test.ts` next to source (~2000 files)
- **E2E tests**: `*.e2e.test.ts` (docker, onboarding, gateway)
- **Live tests**: `*.live.test.ts` (real API credentials via env vars)
- **Test setup**: `test/setup.ts` (Vitest global hooks)
- **Test helpers**: `test/` directory

### Running Tests
- Run `pnpm test` (or `pnpm test:coverage`) before pushing logic changes
- Mobile: Before using simulator, check for connected real devices (iOS + Android) and prefer them
- Pure test additions/fixes generally don't need changelog entries unless they alter user-facing behavior

### Coverage Exclusions
- CLI wiring
- Gateway integration
- Some agent tools
- Channel surfaces

## Git Workflow

### Commits
```bash
# Create commits with scoped staging (preferred)
scripts/committer "<msg>" <file...>

# Avoid manual git add/git commit
```

**Commit message style:**
- Concise, action-oriented (e.g., `CLI: add verbose flag to send`)
- Group related changes
- Avoid bundling unrelated refactors

### Pull Requests

**PR Workflow - Two Modes:**

1. **Review mode (PR link only):**
   - Read via `gh pr view` / `gh pr diff`
   - Do NOT switch branches
   - Do NOT change code

2. **Landing mode:**
   - Create integration branch from `main`
   - Bring in PR commits (prefer rebase for linear history; merge allowed for complex conflicts)
   - Apply fixes
   - Add changelog entry (+ thanks + PR #)
   - Run full gate locally before committing: `pnpm lint && pnpm build && pnpm test`
   - Commit, merge back to `main`, then `git switch main`
   - Contributor must be in git graph after this

**PR Guidelines:**
- Summarize scope, note testing performed, mention user-facing changes
- Prefer rebase when commits are clean; squash when history is messy
- If squashing, add PR author as co-contributor
- When merging PR from new contributor: add avatar to README "Thanks to all clawtributors"
- After merging: run `bun scripts/update-clawtributors.ts` if needed
- Leave PR comment explaining what was done + SHA hashes

**Before starting review:**
- Run `git pull`
- If local changes or unpushed commits exist, stop and alert user

### Changelog Workflow
- Keep latest released version at top (no `Unreleased`)
- After publishing, bump version and start new top section
- When working on PR: add entry with PR # + thanks
- When working on issue: reference issue in changelog

### Shorthand Commands
- `sync`: If working tree dirty, commit all changes (sensible Conventional Commit message), then `git pull --rebase`; if rebase conflicts and can't resolve, stop; otherwise `git push`

## Documentation (Mintlify)

### Linking Conventions
- **Docs hosted at**: docs.openclaw.ai (Mintlify)
- **Internal doc links**: Root-relative, no `.md`/`.mdx` extensions
  - Example: `[Config](/configuration)`
  - With anchors: `[Hooks](/configuration#hooks)`
- **Doc headings**: Avoid em dashes and apostrophes (breaks Mintlify anchors)
- **When Peter asks for links**: Reply with full `https://docs.openclaw.ai/...` URLs
- **README links**: Keep absolute URLs (`https://docs.openclaw.ai/...`) for GitHub compatibility
- **Generic content**: No personal device names/hostnames/paths; use placeholders like `user@gateway-host`

### GitHub Integration
- Issues/comments/PR comments: Use literal multiline strings or `-F - <<'EOF'` for real newlines; never embed "\\n"

## Release Management

### Release Channels
- **stable**: Tagged releases (e.g. `vYYYY.M.D`), npm dist-tag `latest`
- **beta**: Prerelease tags `vYYYY.M.D-beta.N`, npm dist-tag `beta` (may ship without macOS app)
- **dev**: Moving head on `main` (no tag; git checkout main)

### Version Locations
- `package.json` (CLI)
- `apps/android/app/build.gradle.kts` (versionName/versionCode)
- `apps/ios/Sources/Info.plist` + `apps/ios/Tests/Info.plist` (CFBundleShortVersionString/CFBundleVersion)
- `apps/macos/Sources/OpenClaw/Resources/Info.plist` (CFBundleShortVersionString/CFBundleVersion)
- `docs/install/updating.md` (pinned npm version)
- `docs/platforms/mac/release.md` (APP_VERSION/APP_BUILD examples)

### Release Workflow
- Always read `docs/reference/RELEASING.md` and `docs/platforms/mac/release.md` before release work
- Do not change version numbers without operator's explicit consent
- Always ask permission before running npm publish/release steps
- Release signing/notary keys managed outside repo (follow internal release docs)

### NPM Publishing (with 1Password)
```bash
# Use 1password skill; all op commands in fresh tmux session
eval "$(op signin --account my.1password.com)"

# Get OTP
op read 'op://Private/Npmjs/one-time password?attribute=otp'

# Publish
npm publish --access public --otp="<otp>"

# Verify without local npmrc side effects
npm view <pkg> version --userconfig "$(mktemp)"

# Kill tmux session after publish
```

## Security & Configuration

### Storage Locations
- **Web provider creds**: `~/.openclaw/credentials/` (rerun `openclaw login` if logged out)
- **Pi sessions**: `~/.openclaw/sessions/` (base directory not configurable)
- **Agent sessions**: `~/.openclaw/agents/<agentId>/sessions/`

### Security Best Practices
- Never commit or publish real phone numbers, videos, or live config values
- Use obviously fake placeholders in docs, tests, examples
- Never edit `node_modules` (global/Homebrew/npm/git installs too) - updates overwrite
- Any dependency with `pnpm.patchedDependencies` must use exact version (no `^`/`~`)
- Patching dependencies (pnpm patches, overrides, vendored changes) requires explicit approval

## Platform-Specific Notes

### macOS
- **Gateway**: Runs only as menubar app (no separate LaunchAgent)
- **Restart**: Via OpenClaw Mac app or `scripts/restart-mac.sh`
- **Verify/kill**: `launchctl print gui/$UID | grep openclaw` (don't assume fixed label)
- **Debugging**: Start/stop via app, not ad-hoc tmux; kill temporary tunnels before handoff
- **Logs**: Use `./scripts/clawlog.sh` (queries unified logs, requires passwordless sudo for `/usr/bin/log`)
- **Rebuilds**: Never rebuild over SSH; must run directly on Mac
- **iOS Team ID**: `security find-identity -p codesigning -v` → use Apple Development TEAMID

### SwiftUI (iOS/macOS)
- **State management**: Prefer `Observation` framework (`@Observable`, `@Bindable`)
- Don't introduce new `ObservableObject` unless required for compatibility
- Migrate existing `ObservableObject` when touching related code

### Android
- Before testing, verify connected real devices before reaching for emulators

### Connection Providers
When adding new connection:
- Update every UI surface (macOS app, web UI, mobile if applicable)
- Update onboarding/overview docs
- Add matching status + configuration forms

## Agent-Specific Operational Notes

### Vocabulary
- "makeup" = "mac app"

### Multi-Agent Safety
- Do NOT create/apply/drop `git stash` entries unless explicitly requested
- Do NOT create/remove/modify `git worktree` checkouts unless requested
- Do NOT switch branches unless explicitly requested
- When user says "push": may `git pull --rebase` to integrate (never discard other agents' work)
- When user says "commit": scope to your changes only
- When user says "commit all": commit everything in grouped chunks
- When seeing unrecognized files: keep going, focus on your changes
- Running multiple agents OK if each has own session
- Focus reports on your edits; avoid guard-rail disclaimers unless truly blocked

### Lint/Format Churn
- If staged+unstaged diffs are formatting-only: auto-resolve without asking
- If commit/push already requested: auto-stage formatting follow-ups in same commit
- Only ask when changes are semantic (logic/data/behavior)

### Development Patterns
- **CLI progress**: Use `src/cli/progress.ts` (`osc-progress` + `@clack/prompts` spinner); don't hand-roll
- **Status output**: Keep tables + ANSI-safe wrapping (`src/terminal/table.ts`)
  - `status --all` = read-only/pasteable
  - `status --deep` = probes
- **CLI palette**: Use shared palette in `src/terminal/palette.ts` (no hardcoded colors)
- **A2UI bundle hash**: `src/canvas-host/a2ui/.bundle.hash` is auto-generated; regenerate via `pnpm canvas:a2ui:bundle` when needed

### Tool Schema Guardrails
- (google-antigravity): Avoid `Type.Union` in tool input schemas; no `anyOf`/`oneOf`/`allOf`
- Use `stringEnum`/`optionalStringEnum` (Type.Unsafe enum) for string lists
- Use `Type.Optional(...)` instead of `... | null`
- Keep top-level tool schema as `type: "object"` with `properties`
- Avoid raw `format` property names (some validators treat as reserved keyword)

### Session Files
- When asked for "session" file: open Pi session logs at `~/.openclaw/agents/<agentId>/sessions/*.jsonl`
- Use `agent=<id>` from Runtime line in system prompt (newest unless specific ID given)
- Not default `sessions.json`

### Messaging Channels
- Always consider ALL built-in + extension channels when refactoring shared logic
- Core channel docs: `docs/channels/`
- Core channel code: `src/telegram`, `src/discord`, `src/slack`, `src/signal`, `src/imessage`, `src/web`
- Extensions: `extensions/*` (e.g., `extensions/msteams`, `extensions/matrix`, `extensions/zalo`)
- Never send streaming/partial replies to external surfaces (WhatsApp, Telegram); only final replies
- When adding channels/extensions/apps/docs: review `.github/labeler.yml` for label coverage

### Voice Wake Forwarding
- Command template: `openclaw-mac agent --message "${text}" --thinking low`
- `VoiceWakeForwarder` already shell-escapes `${text}` - don't add extra quotes
- launchd PATH is minimal; ensure app's launch agent PATH includes standard paths + pnpm bin

### Bug Investigations
- Read source code of relevant npm dependencies and all related local code before concluding
- Aim for high-confidence root cause

### Dependency Notes
- Never update Carbon dependency
- Skill notes go in `tools.md` or `AGENTS.md`

### Working with GitHub Issues/PRs
- Print full URL at end of task
- When answering questions: respond with high-confidence answers only; verify in code, don't guess

## Troubleshooting

### Common Issues
- **Rebrand/migration or legacy warnings**: Run `openclaw doctor` (see `docs/gateway/doctor.md`)

### exe.dev VM Operations (General)
- **Access**: `ssh exe.dev` then `ssh vm-name` (assume SSH key set)
- **SSH flaky**: Use exe.dev web terminal or Shelley (web agent); keep tmux session for long ops
- **Update**: `sudo npm i -g openclaw@latest` (global needs root on `/usr/lib/node_modules`)
- **Config**: `openclaw config set ...`; ensure `gateway.mode=local`
- **Discord**: Store raw token only (no `DISCORD_BOT_TOKEN=` prefix)
- **Restart**: `pkill -9 -f openclaw-gateway || true; nohup openclaw gateway run --bind loopback --port 18789 --force > /tmp/openclaw-gateway.log 2>&1 &`
- **Verify**: `openclaw channels status --probe`, `ss -ltnp | rg 18789`, `tail -n 120 /tmp/openclaw-gateway.log`

### Signal Updates (Fly.io)
- "update fly" => `fly ssh console -a flawd-bot -C "bash -lc 'cd /data/clawd/openclaw && git pull --rebase origin main'"` then `fly machines restart e825232f34d058 -a flawd-bot`
