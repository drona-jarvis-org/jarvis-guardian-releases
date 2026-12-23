<div align="center">

# 🛡️ Jarvis Guardian

### Security for AI coding assistants — thin client, server-decided

**Stop your AI from sending credentials or personal data to a model — scanned, explained, and remediated with your say, before anything reaches it.**

[![Latest Release](https://img.shields.io/github/v/release/drona-jarvis-org/jarvis-guardian-releases?label=latest&color=brightgreen)](https://github.com/drona-jarvis-org/jarvis-guardian-releases/releases/latest)
[![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20%7C%20Windows-blue)](#install)
[![Works with](https://img.shields.io/badge/works%20with-Cursor%20%7C%20Claude%20Code%20%7C%20Codex%20CLI-purple)](#what-it-protects)

[![License](https://img.shields.io/badge/license-MIT-black)](https://github.com/drona-jarvis-org/jarvis-guardian-server/blob/main/LICENSE)

**Open source.** Both halves, MIT licensed:
[**server**](https://github.com/drona-jarvis-org/jarvis-guardian-server) · [**agent**](https://github.com/drona-jarvis-org/jarvis-guardian-agent)

</div>

---

## Run your own server

The detection engine is open source and **offline by default** — in its
default mode it makes no outbound network call at all, and the text it scans
never leaves the machine.

```bash
git clone https://github.com/drona-jarvis-org/jarvis-guardian-server.git
cd jarvis-guardian-server
cp .env.example .env     # set POSTGRES_PASSWORD and JG_ADMIN_TOKEN
docker compose up -d
```

Dashboard, entity editor and API on `:8610` — the one published port. The
detection engine runs behind it, inside the Compose network, and is not
exposed. Then point the agent at it:

```bash
jarvis-guardian --set-server http://localhost:8610
```

### 133 entities, tagged by regulation

| Region | Identifiers |
|---|---|
| 🇮🇳 **India** | Aadhaar (Verhoeff), PAN, voter ID, UAN, CKYC, UPI, ABHA, GSTIN, IFSC |
| 🇸🇦 **Saudi Arabia** | National ID, iqama, IBAN (mod-97), mobile, CR, VAT, unified number, passport |
| 🇺🇸 **United States** | SSN, NPI, DEA, ABA routing, SEC, ITAR |
| 🌍 **Global** | names, addresses, cards (Luhn), IBAN, cloud keys, private keys, JWTs |

**GDPR · DPDPA · CCPA/CPRA · PDPL · HIPAA · PCI-DSS · SOX · ITAR** — so a scan
answers "what did we find that the DPDPA cares about", not "here are some
regexes that matched".

[Full entity list →](https://github.com/drona-jarvis-org/jarvis-guardian-server/blob/main/docs/ENTITIES.md)

### Every definition is yours to change

![The Jarvis Guardian entity editor listing entity definitions with their category, jurisdiction, regulations and risk](docs/screenshots/portal-entities.png)

Every pattern and every written definition is editable in the entity editor
at `:8610/entities`, with a live tester that shows what a change matches
**before** you save it, and an audit trail recording who changed what and
what it said before. Editing requires the admin role on your dashboard
account; the engine's own credentials never reach a browser.

![The entity editor open on Aadhaar Number, showing its definition, pattern, Verhoeff validator and a pattern tester reporting checksum ok](docs/screenshots/portal-editor.png)

### Two modes, and a deterministic variant

**Mode 1 — `local`** *(default)*: `regex → validators → NER ensemble →
precision check`. A local decision model re-examines every candidate the
pattern and NER layers found without independent corroboration — laya or a
zero-shot NLI model on CPU, kev-4b on a GPU host.

**Mode 2 — `llm`**: `regex → validators → LLM read + LLM precision check`.
No NER models are downloaded at all; the LLM supplies the semantic read.

| | `regex` | `local` *(default)* | `llm` |
|---|:--:|:--:|:--:|
| Patterns + checksums | ● | ● | ● |
| Local NER models | | ● | |
| Precision check | | ● local model | ● the LLM |
| **Leaves the host** | never | never | scanned text → your LLM |
| Credentials needed | none | none | provider key or IAM role |
| Models downloaded | none | spaCy + adjudicator | none |

`regex` is fully deterministic and every hit traces to a named pattern — the
right choice for an audit. `llm` adds the highest recall and works with
Bedrock, LiteLLM, vLLM or Ollama; point it at a model you run yourself and the
text stays inside your network.

In mode 1 the local adjudicator can **raise** a finding's confidence but not
delete it. Measured zero-shot these models reject real PII — the NLI model
rejected a real payment card in a chargeback note — so letting one drop a
finding would make the precision check manufacture false negatives. The
numbers, and how to opt in once you have fine-tuned one, are in
[docs/MODELS.md](https://github.com/drona-jarvis-org/jarvis-guardian-server/blob/main/docs/MODELS.md#measured-why-a-local-backend-cannot-drop-a-finding).

---

## What It Protects

Jarvis Guardian is a **thin client** — it intercepts what your IDE is about to send or has just received, and asks your organization's **Jarvis Server** what to do. There's no local detection model and no per-project setup: one server, one global config, every IDE on the machine covered the same way.

| Surface | What happens |
|---|---|
| **Prompts** | Every typed message is scanned before it reaches the model |
| **Attached files** | `@file` content is scanned chunk by chunk, not just the mention text |
| **Sensitive files** | Reads of `.env`, private keys, credential files, etc. are intercepted |
| **Tool / MCP results** | What a tool call hands *back* — a Confluence page, a Jira ticket, shell output — is scanned too |

Works the same way in **Cursor**, **Claude Code**, and **Codex CLI**.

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
JARVIS_SERVER_URL=https://guardian.example.com \
JARVIS_USERNAME=alice \
JARVIS_PASSWORD=secret \
bash <(curl -sSL https://github.com/drona-jarvis-org/jarvis-guardian-releases/releases/latest/download/install.sh)
```

The installer:
- Detects your OS/architecture and downloads the matching binary to `~/.local/bin/` (or installs system-wide via the `.pkg` on macOS)
- Connects it to your Jarvis Server (URL + username + password → an api_key, valid 90 days) — nothing to configure locally beyond that
- Installs hooks **globally** for every AI IDE it finds (`~/.claude/settings.json`, `~/.cursor/hooks.json`, `~/.codex/config.toml`) — every project on the machine is covered the moment you install, not just the one you ran the installer in

```bash
# Confirm install
jarvis-guardian --status
```

---

## How It Works

```
IDE (Claude Code / Cursor / Codex) → hook fires → jarvis-guardian --*_hook
                                                          │
                                                          ▼
                                              Jarvis Server (your org's)
                                     /guardian/inspect → BOTH chains at once:
                                       credential gate + PII/PHI/PCI pipeline
                                     /guardian/apply   → mask / anonymise / both
                                    (all detection and remediation logic lives here)
```

Every prompt, attachment, and tool result goes through **both** detection
chains in a single call — the credential gate (API keys, tokens, passwords)
and the PII/PHI/PCI pipeline (names, emails, national ids, cards, accounts) —
run concurrently, so one round trip costs the slower chain, not the sum. The
merged verdict decides what you're offered:

| verdict | found | your options |
|---|---|---|
| `clean` | nothing | sent straight through |
| `sensitive` | credentials only | `proceed` · `mask` · `cancel` · `edit` |
| `pii` | personal data only | `proceed` · `anonymise` · `cancel` · `edit` |
| `both` | both | `proceed` · `mask & send` · `anonymise` · `cancel` · `edit` |

A `both` verdict never offers a half-measure that touches only one category —
every choice masks the credential unconditionally; `mask & send` also masks
the PII, `anonymise` replaces it with realistic pseudonyms instead. In Claude
Code these appear as a reply menu (type `mask`, `anonymise`, `proceed`, …); in
Cursor and Codex they appear as a native dialog.

All detection is server-side — there's no local model, no per-client policy
file, and no `--*-mode` flag to configure on this client. Point at a server,
sign in, done.

---

## Why teams run this

**Prevent accidental credential leaks.** Developers routinely paste configs or ask an AI to "fix the .env" — sending live database passwords, API keys, and private keys straight to a model. Jarvis Guardian catches these before they leave the machine.

**Compliance (SOC 2, HIPAA, GDPR).** An AI coding tool has no awareness of what data is sensitive. Jarvis Guardian adds a policy layer that masks or anonymises PII/PHI and credential data, giving compliance teams an auditable control point on every AI interaction — logged to your Jarvis Server's Incidents dashboard.

**Consistent policy across a multi-developer team.** One org-wide server means one policy, enforced identically for every developer's IDE — not a config file each person could edit or skip.

**On-prem / data-residency control.** The entire detection stack — including whichever LLM your org points it at — runs on **your** Jarvis Server, which you can deploy on-prem or air-gapped. Nothing about model choice happens on this client.

---

## Feature 1 — Scan, Explain, Ask, Remediate

Jarvis Guardian scans every prompt before it reaches the model. When it finds something, it stops the submission, names exactly what was found (a credential, PII, or both), and gives you the choice — nothing is rewritten silently.

**In Cursor** — a prompt is stopped at submission:

![Cursor: submission blocked by hook pending review](docs/screenshots/cursor-block.png)

**A blocked prompt, with a safe (masked) alternative offered:**

![A blocked prompt showing a detected credential alongside a safe, masked version](docs/screenshots/claude-prompt-block.png)

**After choosing to mask and send** — the model receives only the masked version and still helps:

![After masking, the AI uses the placeholder values and still completes the task](docs/screenshots/claude-after-bypass.png)

The model constructs its answer using placeholders — **the real value never left the machine.**

---

## Feature 2 — Sensitive File Read Protection

When an AI tool tries to **read** a credential file (`.env`, `id_rsa`, `credentials.json`, and similar), Jarvis Guardian intercepts it. Your Jarvis Server admin sets the policy per user or org-wide — `block` (default), `mask-send`, or `let-go` — from the server's dashboard, not a local file.

**`mask-send` mode** — a tool requests a config file, receives a masked copy instead:

![A masked file read: password value replaced with a placeholder, structure preserved](docs/screenshots/claude-mask-send.png)

The model sees the file's structure intact, with the actual secret value replaced by a placeholder, and correctly asks the developer to supply the real value themselves — the credential never left the machine.

---

## Tool Results Get the Same Treatment

What a tool call hands **back** to the model — a Confluence page, a Jira ticket, an MCP fetch, shell output — goes through the identical scan → explain → ask → remediate flow a prompt does, in all three IDEs. Nothing is auto-masked, auto-anonymised, or auto-redacted without you seeing what was found first.

Only the tool's actual returned content is ever touched. Fields that are the tool call's own plumbing — an MCP envelope's connection URL, a request/trace id, an embedded auth token a connector attaches to its response — are excluded from the scan by field name, so a connector's own metadata is never mistaken for your data and never rewritten.

If there's no way to ask (not macOS, or the prompt times out), the result is withheld rather than passed through unremediated.

---

## Related

[**jarvis-guardian-server**](https://github.com/drona-jarvis-org/jarvis-guardian-server) — the detection engine, entity definitions, dashboard and API. MIT licensed.

[**jarvis-guardian-agent**](https://github.com/drona-jarvis-org/jarvis-guardian-agent) — the source of the client this page installs. MIT licensed.

[**jarvis-graphify**](https://github.com/drona-jarvis-org/jarvis-graphify-releases) builds a full knowledge graph of your codebase — every file, class, function, import, and dependency — enriched with LLM-generated summaries, impact analysis, and library vulnerability detection. It can tag files that handle credentials or PII, useful context alongside Guardian's own runtime protection.

![jarvis-graphify knowledge graph: files, functions, and libraries with a sensitive-node detail panel](docs/screenshots/graphify-graph.png)

---

## Commands

```
jarvis-guardian --login [--server-url URL]     # browser sign-in; fetches and stores your key
jarvis-guardian --set-server URL               # point at a different Jarvis Server
jarvis-guardian --status                       # config + live server reachability
jarvis-guardian --guard [claude|cursor|codex|all]     # (re)install IDE hooks (default: all)
jarvis-guardian --unguard [claude|cursor|codex|all]   # remove IDE hooks
jarvis-guardian --enable-gateway / --disable-gateway  # Claude Code masking gateway (seamless masking on the wire)
jarvis-guardian --install-watcher / --uninstall-watcher  # gateway self-heal background job
jarvis-guardian --tray                         # run the tray widget in the foreground
jarvis-guardian --install-tray / --uninstall-tray     # toggle tray autostart at login
jarvis-guardian --last-block                   # show the most recent block event
jarvis-guardian --logs [--logs-n N] [--logs-ide IDE]  # local audit log
jarvis-guardian --uninstall                    # remove everything
jarvis-guardian --version                      # print version
```

`--configure` (server URL + username + password → api_key) also works for non-interactive/headless setups where a browser isn't available; `--login` is the default path.

### Optional — seamless masking gateway (Claude Code)

Routes Claude Code's traffic through the Jarvis Server so registered secrets are masked on the wire automatically — no reply round-trip needed, and a secret stays masked if it recurs later in the conversation. Enabled automatically after your first sign-in; toggle manually with `--enable-gateway` / `--disable-gateway`. If the detection engine cannot scan a request, the gateway **refuses** it rather than forwarding data it has not inspected.

---

## Local Diagnostics

```
~/.jarvis_guardian/config.json         # server URL + api_key (0600)
~/.jarvis_guardian/audit/hooks.jsonl   # local audit log
~/.jarvis_guardian/hook_debug.log      # trace log
~/.jarvis_guardian/last_block.json     # most recent block event
```

Every block, mask, anonymise, proceed, and tool-result decision is also logged server-side to your Jarvis Server's Incidents dashboard, regardless of these local files.

---

## Uninstall

```bash
bash <(curl -sSL https://github.com/drona-jarvis-org/jarvis-guardian-releases/releases/latest/download/uninstall.sh)
bash <(curl -sSL https://github.com/drona-jarvis-org/jarvis-guardian-releases/releases/latest/download/uninstall.sh) --purge   # also delete ~/.jarvis_guardian/
```

```powershell
# Windows
.\uninstall.ps1
.\uninstall.ps1 -Purge
```

This is the *only* way to disable Guardian — there's no separate on/off switch on the client, because a client that can be silently switched off isn't a security control. Admins can still enable/disable it per user or org-wide from the Jarvis Server dashboard.

---

<div align="center">
<sub>Jarvis Guardian — keeping your AI honest</sub>
</div>
