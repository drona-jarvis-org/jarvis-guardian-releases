# Jarvis Guardian

An intent-aware security layer for AI coding assistants (Cursor, Claude Code, Codex CLI) and the claude.ai browser interface.

## Install (macOS / Linux)

```bash
curl -sSL https://github.com/dronaprod/jarvis-guardian-releases/releases/latest/download/install.sh | bash
```

The installer auto-detects your OS and architecture, downloads the correct binary, configures the LLM backend, and wires IDE hooks for Claude Code, Cursor, and Codex CLI.

**Non-interactive:**

```bash
JARVIS_LLM_BACKEND=litellm \
JARVIS_LITELLM_BASE_URL=https://my-litellm.example.com \
JARVIS_LITELLM_MODEL=gpt-4o \
JARVIS_LITELLM_API_KEY=sk-my-key \
bash <(curl -sSL https://github.com/dronaprod/jarvis-guardian-releases/releases/latest/download/install.sh)
```

## Uninstall

```bash
bash <(curl -sSL https://github.com/dronaprod/jarvis-guardian-releases/releases/latest/download/uninstall.sh)
# Full removal: add --purge
```

## After install

```bash
jarvis-guardian --version

# Project-level hooks
jarvis-guardian --guard all

# Disable / enable
jarvis-guardian --disable all
jarvis-guardian --enable all
```

## Windows

Download [install.ps1](https://github.com/dronaprod/jarvis-guardian-releases/releases/latest/download/install.ps1) from the latest release and run it in PowerShell.

---

For full documentation see the [release notes](https://github.com/dronaprod/jarvis-guardian-releases/releases/latest).
