# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Telegram bot providing remote access to Claude Code. Python 3.11+, built with Poetry, using `python-telegram-bot` for Telegram and `claude-agent-sdk` for Claude Code integration. Current version: 1.5.0.

## Commands

```bash
make dev              # Install all deps (including dev)
make install          # Production deps only
make run              # Run the bot
make run-debug        # Run with debug logging
make test             # Run tests with coverage
make lint             # Black + isort + flake8 + mypy
make format           # Auto-format with black + isort
make clean            # Remove __pycache__, .pyc, .egg-info, coverage artifacts
make version          # Show current version
make bump-patch       # Bump patch version, commit, and tag
make bump-minor       # Bump minor version, commit, and tag
make bump-major       # Bump major version, commit, and tag
make release          # Push current version tag to trigger GitHub release workflow

# Run a single test
poetry run pytest tests/unit/test_config.py -k test_name -v

# Type checking only
poetry run mypy src
```

## Architecture

### Claude SDK Integration

`ClaudeIntegration` (facade in `src/claude/facade.py`) wraps `ClaudeSDKManager` (`src/claude/sdk_integration.py`), which uses `claude-agent-sdk` with `ClaudeSDKClient` for async streaming. Session IDs come from Claude's `ResultMessage`, not generated locally.

Sessions auto-resume: per user+directory, persisted in SQLite.

Tool permission callbacks (`_make_can_use_tool_callback` in `sdk_integration.py`) validate file paths and bash boundaries before tool execution, returning `PermissionResultAllow/Deny`.

### Request Flow

**Agentic mode** (default, `AGENTIC_MODE=true`):

```
Telegram message -> Security middleware (group -3) -> Auth middleware (group -2)
-> Rate limit (group -1) -> MessageOrchestrator.agentic_text() (group 10)
-> ClaudeIntegration.run_command() -> SDK
-> Response parsed -> Stored in SQLite -> Sent back to Telegram
```

**External triggers** (webhooks, scheduler):

```
Webhook POST /webhooks/{provider} -> Signature verification -> Deduplication
-> Publish WebhookEvent to EventBus -> AgentHandler.handle_webhook()
-> ClaudeIntegration.run_command() -> Publish AgentResponseEvent
-> NotificationService -> Rate-limited Telegram delivery
```

**Classic mode** (`AGENTIC_MODE=false`): Same middleware chain, but routes through full command/message handlers in `src/bot/handlers/` with 13 commands and inline keyboards.

### Dependency Injection

Bot handlers access dependencies via `context.bot_data`:
```python
context.bot_data["auth_manager"]
context.bot_data["claude_integration"]
context.bot_data["storage"]
context.bot_data["security_validator"]
```

### Key Directories

- `src/config/` -- Pydantic Settings v2 config with env detection, feature flags (`features.py`), YAML project loader (`loader.py`), environment overrides (`environments.py`)
- `src/bot/handlers/` -- Telegram command, message, and callback handlers (classic mode + project thread commands)
- `src/bot/middleware/` -- Auth, rate limit, security input validation
- `src/bot/features/` -- Git integration, file handling, quick actions, session export, voice transcription, image uploads, conversation mode, feature registry
- `src/bot/utils/` -- Draft streamer (`draft_streamer.py`), message formatting, HTML escaping, MCP image extraction
- `src/bot/orchestrator.py` -- MessageOrchestrator: routes to agentic or classic handlers, project-topic routing, secret redaction in verbose output
- `src/claude/` -- Claude integration facade, SDK manager, session management, tool monitoring, bash directory boundary enforcement (`monitor.py`)
- `src/mcp/` -- MCP stdio server (`telegram_server.py`) with `send_image_to_user` tool for outbound images
- `src/projects/` -- Multi-project support: `registry.py` (YAML project config), `thread_manager.py` (Telegram topic sync/routing)
- `src/storage/` -- SQLite via aiosqlite, repository pattern (users, sessions, messages, tool_usage, audit_log, cost_tracking, project_threads, webhook_events)
- `src/security/` -- Multi-provider auth (whitelist + token), input validators (with optional `disable_security_patterns`), rate limiter, audit logging
- `src/events/` -- EventBus (async pub/sub), event types, AgentHandler, EventSecurityMiddleware
- `src/api/` -- FastAPI webhook server, GitHub HMAC-SHA256 + Bearer token auth, health check at `/health`
- `src/scheduler/` -- APScheduler cron jobs, persistent storage in SQLite
- `src/notifications/` -- NotificationService, rate-limited Telegram delivery
- `src/utils/` -- Shared constants (`constants.py`)

### Security Model

5-layer defense: authentication (whitelist/token) -> directory isolation (APPROVED_DIRECTORY + path traversal prevention) -> input validation (blocks `..`, `;`, `&&`, `$()`, etc.) -> rate limiting (token bucket) -> audit logging.

`SecurityValidator` blocks access to secrets (`.env`, `.ssh`, `id_rsa`, `.pem`) and dangerous shell patterns. Can be relaxed with `DISABLE_SECURITY_PATTERNS=true` (trusted environments only).

`ToolMonitor` validates Claude's tool calls against allowlist/disallowlist, file path boundaries, and dangerous bash patterns. Tool name validation can be bypassed with `DISABLE_TOOL_VALIDATION=true`.

Bash directory boundary enforcement (`src/claude/monitor.py`): validates that filesystem-modifying commands (`mkdir`, `cp`, `mv`, `rm`, `cd`, etc.) stay within the approved directory. Handles command chains (`&&`, `||`, `;`, `|`, `&`), blocks path traversal (`../../`), and allows `~/.claude/` internal paths. Read-only commands (`cat`, `ls`, `head`, etc.) are not restricted.

Secret redaction in verbose output (`_redact_secrets` in `orchestrator.py`): regex-based redaction of API keys, tokens, AWS keys, and connection strings before displaying tool output to users.

Webhook authentication: GitHub HMAC-SHA256 signature verification, generic Bearer token for other providers, atomic deduplication via `webhook_events` table.

### Streaming & Output

**Draft streaming** (`src/bot/utils/draft_streamer.py`): Real-time partial response delivery via Telegram's `sendMessageDraft` API. Composes a tool header (compact tool call names) and response body into a single draft, sent at configurable intervals. Self-disables on API errors. Enabled with `ENABLE_STREAM_DRAFTS=true`.

**Verbose output levels** (`VERBOSE_LEVEL`, 0-2): Controls how much of Claude's background activity is shown. Tool icons mapping in `orchestrator.py` (`_TOOL_ICONS`). Users can override per-session via `/verbose 0|1|2`. A persistent typing indicator is refreshed every ~2 seconds at all levels.

### Configuration

Settings loaded from environment variables via Pydantic Settings (`src/config/settings.py`). Required: `TELEGRAM_BOT_TOKEN`, `TELEGRAM_BOT_USERNAME`, `APPROVED_DIRECTORY`. Key optional: `ALLOWED_USERS` (comma-separated Telegram IDs), `ANTHROPIC_API_KEY`, `ENABLE_MCP`, `MCP_CONFIG_PATH`.

Claude SDK settings: `CLAUDE_MODEL` (defaults to SDK default if unset), `CLAUDE_MAX_TURNS`, `CLAUDE_TIMEOUT_SECONDS`, `CLAUDE_MAX_COST_PER_USER`, `CLAUDE_MAX_COST_PER_REQUEST` (per-request budget cap via `ClaudeAgentOptions.max_budget_usd`), `CLAUDE_ALLOWED_TOOLS` (comma-separated list), `CLAUDE_DISALLOWED_TOOLS`.

Sandbox settings: `SANDBOX_ENABLED` (default true, OS-level bash sandboxing), `SANDBOX_EXCLUDED_COMMANDS` (default: `git,npm,pip,poetry,make,docker`).

Agentic platform settings: `AGENTIC_MODE` (default true), `ENABLE_API_SERVER`, `API_SERVER_PORT` (default 8080), `GITHUB_WEBHOOK_SECRET`, `WEBHOOK_API_SECRET`, `ENABLE_SCHEDULER`, `NOTIFICATION_CHAT_IDS`.

Security relaxation (trusted environments only): `DISABLE_SECURITY_PATTERNS` (default false), `DISABLE_TOOL_VALIDATION` (default false).

Multi-project topics: `ENABLE_PROJECT_THREADS` (default false), `PROJECT_THREADS_MODE` (`private`|`group`), `PROJECT_THREADS_CHAT_ID` (required for group mode), `PROJECTS_CONFIG_PATH` (path to YAML project registry), `PROJECT_THREADS_SYNC_ACTION_INTERVAL_SECONDS` (default `1.1`, set `0` to disable pacing). See `config/projects.example.yaml`.

Output & streaming: `VERBOSE_LEVEL` (default 1, range 0-2), `ENABLE_STREAM_DRAFTS` (default false), `STREAM_DRAFT_INTERVAL` (default 0.3s, range 0.1-5.0).

Reply behavior: `REPLY_QUOTE` (default true). Set to false for cleaner thread-based conversations.

Voice transcription: `ENABLE_VOICE_MESSAGES` (default true), `VOICE_PROVIDER` (`mistral`|`openai`, default `mistral`), `MISTRAL_API_KEY`, `OPENAI_API_KEY`, `VOICE_TRANSCRIPTION_MODEL`, `VOICE_MAX_FILE_SIZE_MB` (default 20). Provider implementation is in `src/bot/features/voice_handler.py`.

Session management: `SESSION_TIMEOUT_HOURS`, `SESSION_TIMEOUT_MINUTES` (default 120, range 10-1440), `MAX_SESSIONS_PER_USER`.

Feature flags in `src/config/features.py` control: MCP, git integration, file uploads, quick actions, session export, image uploads, voice messages, conversation mode, agentic mode, API server, scheduler.

### MCP Server

Built-in MCP stdio server (`src/mcp/telegram_server.py`) provides a `send_image_to_user` tool that lets Claude send images back to the user. Auto-detects image files in the approved directory and sends via `reply_photo()` or as a document depending on size/type. Image validation logic in `src/bot/utils/image_extractor.py`.

### DateTime Convention

All datetimes use timezone-aware UTC: `datetime.now(UTC)` (not `datetime.utcnow()`). SQLite adapters auto-convert TIMESTAMP/DATETIME columns to `datetime` objects via `detect_types=PARSE_DECLTYPES`. Model `from_row()` methods must guard `fromisoformat()` calls with `isinstance(val, str)` checks.

## Code Style

- Black (88 char line length), isort (black profile), flake8, mypy strict, autoflake for unused imports
- pytest-asyncio with `asyncio_mode = "auto"`
- structlog for all logging (`logger = structlog.get_logger()` pattern; JSON in prod, console in dev)
- Type hints required on all functions (`disallow_untyped_defs = true`)
- Use `datetime.now(UTC)` not `datetime.utcnow()` (deprecated)
- Full async/await throughout: `asyncio`, `aiosqlite`, `aiofiles` -- no blocking I/O
- Custom exception hierarchy in `src/exceptions.py` and `src/claude/exceptions.py`

## Test Structure

Tests live under `tests/unit/` with subdirectories mirroring `src/`:

- `tests/unit/test_api/` -- API auth & server
- `tests/unit/test_bot/` -- Bot features, middleware, formatters, voice, streamer
- `tests/unit/test_claude/` -- SDK integration, facade, session, monitoring
- `tests/unit/test_config.py` -- Configuration validation
- `tests/unit/test_events/` -- Event bus, handlers, types
- `tests/unit/test_mcp/` -- MCP server
- `tests/unit/test_orchestrator.py` -- Message orchestration
- `tests/unit/test_projects/` -- Thread manager & registry
- `tests/unit/test_scheduler/` -- Job scheduler
- `tests/unit/test_security/` -- Auth, validators, rate limiter, audit
- `tests/unit/test_storage/` -- Database, repositories, facades
- `tests/unit/test_notifications/` -- Notification delivery

Shared fixtures in `tests/conftest.py`. Run with `make test` or target specific tests: `poetry run pytest tests/unit/test_config.py -k test_name -v`.

## Adding a New Bot Command

### Agentic mode

Agentic mode commands: `/start`, `/new`, `/status`, `/verbose`, `/repo`, `/restart`. If `ENABLE_PROJECT_THREADS=true`: `/sync_threads`. To add a new command:

1. Add handler function in `src/bot/orchestrator.py`
2. Register in `MessageOrchestrator._register_agentic_handlers()`
3. Add to `MessageOrchestrator.get_bot_commands()` for Telegram's command menu
4. Add audit logging for the command

### Classic mode

1. Add handler function in `src/bot/handlers/command.py`
2. Register in `MessageOrchestrator._register_classic_handlers()`
3. Add to `MessageOrchestrator.get_bot_commands()` for Telegram's command menu
4. Add audit logging for the command

## Adding a New Claude Tool to the Allowlist

When modifying `claude_allowed_tools` in `src/config/settings.py`, also update:
- `docs/tools.md`
- `docs/configuration.md`
- `.env.example`
- `src/claude/facade.py` (`_get_admin_instructions`)
- `src/bot/orchestrator.py` (`_TOOL_ICONS`)

## CI/CD

GitHub Actions workflows in `.github/workflows/`:
- `ci.yml` -- Runs on push/PR to main: Python 3.11 setup, Poetry install, lint checks (black, isort, flake8), test execution with pytest
- `release.yml` -- Automated release workflow triggered by version tags (use `make bump-patch/minor/major` or `make release`)
