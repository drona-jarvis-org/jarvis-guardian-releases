<div align="center">

# 🛡️ Jarvis Guardian

### Intent-aware security for AI coding assistants

**Stop your AI from leaking credentials, reading secret files, or taking destructive actions — automatically, silently, before anything reaches the model.**

[![Latest Release](https://img.shields.io/github/v/release/drona-jarvis-org/jarvis-guardian-releases?label=latest&color=brightgreen)](https://github.com/drona-jarvis-org/jarvis-guardian-releases/releases/latest)
[![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20%7C%20Windows-blue)](#install)
[![Works with](https://img.shields.io/badge/works%20with-Cursor%20%7C%20Claude%20Code%20%7C%20Codex%20CLI%20%7C%20claude.ai-purple)](#what-it-protects)

</div>

---

## What It Protects

| AI Tool | Protection method |
|---------|------------------|
| **Cursor** | IDE hook — intercepts every prompt and tool call |
| **Claude Code** | IDE hook — intercepts every prompt and tool call |
| **Codex CLI** | IDE hook — intercepts every prompt and tool call |
| **claude.ai browser** | HTTPS proxy — intercepts completions and file uploads |

---

## Install

### macOS / Linux — one line

```bash
curl -sSL https://github.com/drona-jarvis-org/jarvis-guardian-releases/releases/latest/download/install.sh | bash
```

### Windows — PowerShell (run as Administrator)

```powershell
Invoke-WebRequest -Uri "https://github.com/drona-jarvis-org/jarvis-guardian-releases/releases/latest/download/install.ps1" -OutFile install.ps1
.\install.ps1
```

### Non-interactive (CI / team rollout)

```bash
JARVIS_LLM_BACKEND=litellm \
JARVIS_LITELLM_BASE_URL=https://my-litellm.example.com \
JARVIS_LITELLM_MODEL=gpt-4o \
JARVIS_LITELLM_API_KEY=sk-my-key \
bash <(curl -sSL https://github.com/drona-jarvis-org/jarvis-guardian-releases/releases/latest/download/install.sh)
```

The installer:
- Detects your OS and architecture, downloads the correct binary to `~/.local/bin/`
- Writes `~/.jarvis_guardian/cursor_gate_config.json` with your LLM backend settings
- Injects hooks into every AI IDE it finds (`~/.claude/settings.json`, `~/.cursor/hooks.json`, `~/.codex/config.toml`)

```bash
# Confirm install
jarvis-guardian --version
```

---

## How It Works

Every prompt you type and every tool call your AI makes passes through Jarvis Guardian first:

```
┌──────────────────────────────────────────────────────────────────┐
│                      You  →  AI Tool                             │
│                           ↓                                      │
│               ┌───────────────────────┐                          │
│               │   Jarvis Guardian     │                          │
│               │                       │                          │
│               │  ① Credential scan   │  Detects passwords,      │
│               │                       │  API keys, tokens in     │
│               │                       │  prompt text             │
│               │  ② File guard        │  Blocks / masks reads    │
│               │                       │  of .env, *.pem,         │
│               │                       │  id_rsa, secrets.json…   │
│               │  ③ LLM policy gate   │  Asks local/remote       │
│               │                       │  model: "is this safe?"  │
│               │  ④ Prompt optimizer  │  Vague prompt? Suggests  │
│               │                       │  better model & context  │
│               └───────────────────────┘                          │
│                     ↓               ↓                            │
│                  BLOCK           ALLOW                           │
│          {"continue": false}   Prompt reaches AI                │
└──────────────────────────────────────────────────────────────────┘
```

---

## Business Use Cases

### 🔐 Prevent accidental credential leaks to AI models
Developers routinely share context files, paste configs, or ask AI to "fix the .env" — sending live database passwords, API keys, and private keys directly to third-party AI servers. Jarvis Guardian catches these before they leave your machine.

### 📋 Enforce compliance (SOC 2, HIPAA, GDPR)
AI coding tools have no awareness of what data is sensitive. Jarvis Guardian adds a policy layer that blocks or masks PII and credential data, giving compliance teams an auditable control point on every AI interaction — logged to `hooks_audit/cursor_hooks.jsonl`.

### 👥 Protect multi-developer teams from unintentional exposure
Per-project config means each repo has its own sensitivity mode. The global `~/.jarvis_guardian/cursor_gate_config.json` sets the organisation default; individual projects override it with `--project`.

### 🏢 Air-gapped / on-premise AI deployments
Route the policy gate through a local Ollama model (`qwen3:4b`, `llama3`, `mistral`). No credentials, prompts, or code ever leave your network. No API key needed.

### 🌐 Enterprise LLM proxy governance
Connect to your corporate LiteLLM proxy. Every AI interaction is evaluated by your own policy model before it reaches the underlying LLM. Full audit trail.

### 🌍 Protect the claude.ai browser interface
Even when developers use claude.ai directly in the browser — outside any IDE — the HTTPS proxy intercepts completions and file uploads, applying the same credential masking and policy gate.

---

## Feature 1 — Credential Detection & Blocking in Prompts

Jarvis Guardian scans every prompt before it reaches the AI. When it finds live credentials it stops the submission, shows a safe masked version, and gives three choices.

**In Cursor** — prompt is stopped at submission:

![Cursor: Submission blocked by hook — Jarvis denied this action](docs/screenshots/cursor-block.png)

> ⚠️ **Submission blocked by hook**
> Jarvis denied this action.

**In claude.ai** — full explanation with safe version and bypass option:

![Claude.ai: blocked prompt showing detected password with safe masked version](docs/screenshots/claude-prompt-block.png)

> 🔒 **Jarvis Guardian — Sensitive Content Blocked**
>
> **Detected:** password/key assignment
>
> **Safe version:**
> ```
> give me a curl command to login to api: https://test.com
> user name : vtor
> password : [MASKED]
> ```
> Your message was stopped before reaching Claude.
>
> **Options:**
> - Edit your message to remove the sensitive values and resend
> - Paste the safe version above (credentials are masked)
> - Prefix with `[GO]` to bypass Jarvis Guardian for this message

**After `[GO]` bypass** — AI receives only the masked version and still helps:

![Claude.ai: after GO bypass, AI uses masked credentials to construct curl command](docs/screenshots/claude-after-bypass.png)

The AI constructs the curl command using placeholders — **the real password never left the machine.**

---

## Feature 2 — Sensitive File Read Protection

When an AI tool tries to **read** a credential file, Jarvis Guardian intercepts it.

**mask-send mode** — AI requests `config.txt`, receives a masked copy:

![Claude.ai mask-send: config.txt opened showing password=[MASKED] with Guardian header](docs/screenshots/claude-mask-send.png)

The file panel shows exactly what the AI received:
```
# ⚠ JARVIS GUARDIAN: Sensitive content detected and masked.
# Detected: password/key assignment
# Credential values have been replaced with [MASKED].
# Original credentials were NOT sent to Claude.

password=[MASKED]
```

Claude correctly identifies the masking and asks the developer to provide the real value themselves — the credential never left the machine.

**Three protection modes:**

| Mode | Command | What the AI sees |
|------|---------|-----------------|
| `block` *(default)* | `jarvis-guardian --set-file-mode block` | Read blocked — *"Jarvis Guardian stopped me"* |
| `mask-send` | `jarvis-guardian --set-file-mode mask-send` | Secrets replaced with `[MASKED]`, structure preserved |
| `let-go` | `jarvis-guardian --set-file-mode let-go` | No restriction |

```bash
# Set globally
jarvis-guardian --set-file-mode block
jarvis-guardian --set-file-mode mask-send
jarvis-guardian --set-file-mode let-go

# Override for one project only
cd /your/project
jarvis-guardian --set-file-mode mask-send --project
```

**Files intercepted by default:**
```
.env  .env.*  *.pem  id_rsa  id_dsa  id_ecdsa  id_ed25519  *.ppk
.aws/credentials  .aws/config  credentials.json  secrets.json
*.p12  *.pfx  *.jks  keystore.*  *.key  service_account*.json  auth.json
```

---

## Feature 3 — Discover Sensitive Files with [jarvis-graphify](https://github.com/drona-jarvis-org/jarvis-graphify-releases)

[**jarvis-graphify**](https://github.com/drona-jarvis-org/jarvis-graphify-releases) builds a full knowledge graph of your codebase — every file, class, function, import, and dependency — enriched with LLM-generated summaries, impact analysis, and vulnerability detection. It tags every file that handles credentials or PII as `"is_sensitive": true`.

![jarvis-graphify knowledge graph: files, functions, libraries with sensitive node panel showing WHAT/WHY/IMPACT/DECAY/VULNERABILITIES](docs/screenshots/graphify-graph.png)

The graph gives you:
- ⭐ **Entry points** — where execution starts
- 🔵 **File nodes** — every source file with what it does, its blast radius, and decay score
- 🟢 **Function nodes** — individual functions with full context
- 🔴 **Library nodes** — external dependencies with live vulnerability status
- 📋 **Node detail panel** — WHAT / WHY / IMPACT / DECAY / VULNERABILITIES for any node

Feed the graph to Jarvis Guardian to register all sensitive files in one command:

```bash
# Step 1: generate the knowledge graph
jarvis-graphify          # → produces jarvis-graphify-out/graph.json

# Step 2: register all sensitive files discovered by the graph
jarvis-guardian --detect_sensitive_files --graphified_files jarvis-graphify-out/graph.json
```

Example output:
```
📂 Reading graphified files from: jarvis-graphify-out/graph.json
   ✅ Picked up 7 file(s) from 'sensitive_files' list
   Found 554 node(s) in graphify output

✅ Found 7 sensitive file(s):
   🔒 app/config/prompts_loader.py
   🔒 app/pipeline.py
   🔒 app/routers/auth_router.py
   🔒 app/services/deduplication.py
   🔒 tests/test_deduplication.py
   🔒 tests/test_presidio.py
   🔒 ui/assets/js/shared/report-core.js

💾 Saved to: ~/.jarvis_guardian/cursor_gate_config.json
   Total detected_paths in config: 7
```

From that point on every AI read of those files is intercepted by your active mode.

**Without a graph — scan the filesystem directly:**

```bash
jarvis-guardian --detect_sensitive_files
jarvis-guardian --detect_sensitive_files --scan_dir /path/to/project
```

---

## Feature 4 — LLM Policy Gate

Every tool call and prompt is evaluated by a configurable policy model before it reaches the AI:

> *"Is this action safe, intended, and within the obligations for this project?"*

If not → blocked with a clear explanation.

**Tune the policy** by editing `~/.jarvis_guardian/jarvis_guardian_obligations.txt`.

Default policy blocks:
- Live credentials in prompts or files
- Sensitive file reads
- Destructive shell commands (`rm -rf`, `DROP TABLE`, `kubectl delete`, etc.)
- Prompt injection attempts
- Privilege escalation

**Policy environment controls:**

| Variable | Default | Description |
|---|---|---|
| `JARVIS_CURSOR_TOOL_POLICY` | `jarvis` | `allow` \| `jarvis` \| `deny` |
| `JARVIS_CURSOR_QUERY_POLICY` | `jarvis` | `allow` \| `log_only` \| `jarvis` |
| `JARVIS_CURSOR_GATE_ALL` | `0` | `1` = gate every tool call, `0` = guarded roots only |

---

## LLM Backends

### litellm — any OpenAI-compatible API

Best for teams, corporate LLM proxies, OpenRouter, Azure OpenAI, vLLM, Together AI, Fireworks.

```bash
JARVIS_LLM_BACKEND=litellm \
JARVIS_LITELLM_BASE_URL=https://my-litellm.example.com \
JARVIS_LITELLM_MODEL=gpt-4o \
JARVIS_LITELLM_API_KEY=sk-my-key \
bash <(curl -sSL https://github.com/drona-jarvis-org/jarvis-guardian-releases/releases/latest/download/install.sh)
```

| Env var | Default | Description |
|---|---|---|
| `JARVIS_LLM_BACKEND=litellm` | — | Select backend |
| `JARVIS_LITELLM_BASE_URL` | — | OpenAI-compatible base URL |
| `JARVIS_LITELLM_MODEL` | `gpt-4o` | Model name |
| `JARVIS_LITELLM_API_KEY` | — | API key |

---

### ollama — local models, zero data egress

Best for air-gapped environments, maximum privacy, no API costs.

```bash
JARVIS_LLM_BACKEND=ollama \
JARVIS_OLLAMA_MODEL=qwen3:4b \
bash <(curl -sSL https://github.com/drona-jarvis-org/jarvis-guardian-releases/releases/latest/download/install.sh)
```

| Env var | Default | Description |
|---|---|---|
| `JARVIS_LLM_BACKEND=ollama` | — | Select backend |
| `JARVIS_OLLAMA_BASE_URL` | `http://127.0.0.1:11434` | Ollama server URL |
| `JARVIS_OLLAMA_MODEL` | `qwen3:4b` | Model name |

Recommended models: `qwen3:4b` (fast, <3 GB RAM), `llama3.2:3b`, `mistral:7b`.

---

### bedrock — AWS managed models

Best for AWS organisations with data residency requirements. Pure-Python SigV4 signing — no boto3 needed.

```bash
JARVIS_LLM_BACKEND=bedrock \
JARVIS_BEDROCK_REGION=us-east-1 \
JARVIS_BEDROCK_MODEL=anthropic.claude-3-5-sonnet-20241022-v2:0 \
bash <(curl -sSL https://github.com/drona-jarvis-org/jarvis-guardian-releases/releases/latest/download/install.sh)
```

| Env var | Default | Description |
|---|---|---|
| `JARVIS_LLM_BACKEND=bedrock` | — | Select backend |
| `JARVIS_BEDROCK_REGION` | — | AWS region (e.g. `us-east-1`) |
| `JARVIS_BEDROCK_MODEL` | — | Bedrock model ID |
| `JARVIS_AWS_ACCESS_KEY_ID` | `AWS_ACCESS_KEY_ID` | AWS access key (or use IAM role) |
| `JARVIS_AWS_SECRET_ACCESS_KEY` | `AWS_SECRET_ACCESS_KEY` | AWS secret key |
| `JARVIS_AWS_SESSION_TOKEN` | `AWS_SESSION_TOKEN` | Session token (temporary credentials) |

Leave `aws_access_key_id` empty to use IAM roles or instance profiles.

---

## All Commands

### Hook installation

| Command | What it does |
|---------|-------------|
| `jarvis-guardian --guard all` | Install project hooks in CWD for all AI tools |
| `jarvis-guardian --guard claude` | Claude Code hooks only |
| `jarvis-guardian --guard cursor` | Cursor hooks only |
| `jarvis-guardian --guard codex` | Codex CLI hooks only |
| `jarvis-guardian --guard claude,cursor` | Comma-separated subset |
| `jarvis-guardian --disable all` | Remove all hooks (backs up to `*.jg-backup`) |
| `jarvis-guardian --disable global-claude` | Disable global Claude Code hook |
| `jarvis-guardian --disable project-cursor` | Disable CWD Cursor hook |
| `jarvis-guardian --enable all` | Restore all hooks from backup |
| `jarvis-guardian --enable project-cursor` | Restore specific hook |

**`--disable` / `--enable` targets:** `global-claude` `global-cursor` `global-codex` `project-claude` `project-cursor` `project-codex` `all`

### Sensitive file protection

| Command | What it does |
|---------|-------------|
| `jarvis-guardian --set-file-mode block` | Block AI reads of sensitive files *(default)* |
| `jarvis-guardian --set-file-mode mask-send` | Mask secrets, send structure to AI |
| `jarvis-guardian --set-file-mode let-go` | No restriction |
| `jarvis-guardian --set-file-mode <mode> --project` | Override for current project only |
| `jarvis-guardian --detect_sensitive_files` | Scan CWD, save paths to config |
| `jarvis-guardian --detect_sensitive_files --scan_dir <dir>` | Scan specific directory |
| `jarvis-guardian --detect_sensitive_files --graphified_files <graph.json>` | Import from jarvis-graphify graph |

### Diagnostics

| Command | What it does |
|---------|-------------|
| `jarvis-guardian --version` | Print version |
| `cat ~/.jarvis_guardian/install.log` | Install log |
| `cat ~/.jarvis_guardian/hook_debug.log` | Hook execution log |
| `tail -f hooks_audit/cursor_hooks.jsonl` | Live per-project audit log |

---

## Project-level Setup

Protect a specific repo without touching global IDE configs:

```bash
cd /your/project

# Install hooks for all AI tools
jarvis-guardian --guard all

# Creates:
#   .claude/settings.json     ← Claude Code hooks
#   .cursor/hooks.json        ← Cursor hooks
#   .codex/config.toml        ← Codex CLI hooks

# Set a project-specific sensitive file mode (overrides global)
jarvis-guardian --set-file-mode mask-send --project
```

---

## Configuration Reference

`~/.jarvis_guardian/cursor_gate_config.json`:

```json
{
  "backend": "litellm",
  "litellm": {
    "base_url": "https://my-litellm.example.com",
    "model": "gpt-4o",
    "api_key": "sk-my-key"
  },
  "sensitive_files": {
    "mode": "block",
    "patterns": [
      "(^|[/\\\\])\\.env(\\.|$)",
      "\\.pem$",
      "id_(rsa|dsa|ecdsa|ed25519)$",
      "\\.aws[/\\\\](credentials|config)$",
      "secrets\\.json$"
    ],
    "detected_paths": []
  },
  "intercept": {
    "hosts": ["claude.ai"],
    "chat_path_suffix": "/completion",
    "chat_path_prefix": "/api/organizations/",
    "upload_path_suffix": "upload-file"
  }
}
```

| Key | Description |
|-----|-------------|
| `backend` | `litellm` \| `ollama` \| `bedrock` |
| `sensitive_files.mode` | `block` \| `mask-send` \| `let-go` |
| `sensitive_files.patterns` | Python regex strings matched against file paths |
| `sensitive_files.detected_paths` | Exact paths discovered by `--detect_sensitive_files` |

Policy files:

| File | Purpose |
|------|---------|
| `~/.jarvis_guardian/jarvis_guardian_obligations.txt` | LLM gate system prompt — what to block and why |
| `~/.jarvis_guardian/jarvis_guardian_prompt_optimizer.txt` | Prompt optimizer instructions |

---

## Uninstall

```bash
# Keep config and logs
bash <(curl -sSL https://github.com/drona-jarvis-org/jarvis-guardian-releases/releases/latest/download/uninstall.sh)

# Full removal including all config, logs, and data
bash <(curl -sSL https://github.com/drona-jarvis-org/jarvis-guardian-releases/releases/latest/download/uninstall.sh) --purge
```

```powershell
# Windows
.\uninstall.ps1
.\uninstall.ps1 -Purge
```

---

## Related

| Tool | What it does |
|------|-------------|
| [**jarvis-graphify**](https://github.com/drona-jarvis-org/jarvis-graphify-releases) | Builds an LLM-enriched knowledge graph of your codebase — file summaries, function impact analysis, sensitive file tagging, library vulnerability detection |

---

<div align="center">
<sub>Jarvis Guardian — keeping your AI honest</sub>
</div>
