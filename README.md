# Notify CLI: Slack, email and desktop notifications from your terminal

[![Notify CLI: Slack, email and desktop notifications from your terminal](docs/og-image.png)](https://spacecorps.github.io/Notify-Cli/)

[![Release](https://img.shields.io/github/v/release/SpaceCorps/Notify-Cli?color=blue&label=version)](https://github.com/SpaceCorps/Notify-Cli/releases/latest)
[![CI](https://github.com/SpaceCorps/Notify-Cli/actions/workflows/ci.yml/badge.svg)](https://github.com/SpaceCorps/Notify-Cli/actions/workflows/ci.yml)
[![Docs](https://img.shields.io/badge/docs-online-success)](https://spacecorps.github.io/Notify-Cli/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Notify CLI** is a command-line tool that sends notifications to Slack, to email through the Gmail API, to the desktop on macOS, Linux and Windows, and as message boxes that wait for an answer. Use it at the end of a build, in a cron job, or to let an AI agent reach you. It is one native Rust binary.

Originally created as [`Notify.Console`](https://github.com/nielsbosma/Notify.Console) by Niels Bosma and rewritten in Rust by [SpaceCorps](https://github.com/SpaceCorps).

[Install](#installation) · [Quickstart](#quickstart) · [Documentation](https://spacecorps.github.io/Notify-Cli/) · [AI agent guide](https://spacecorps.github.io/Notify-Cli/llms.txt)

---

## Highlights

- ⚡ **Single Native Binary**: Written in Rust, with no .NET, Node.js or Python runtime to install.
- 💬 **Slack Webhooks**: Post text messages, custom JSON, or Slack Block Kit components directly to incoming webhooks with channel and username overrides.
- ✉️ **Gmail REST API**: Send plain text or rich HTML emails with auto-fallback, multiple recipients (To, CC, BCC), attachments (up to 25MB), or draft creation (`--draft`).
- 🖥️ **Native Desktop Alerts**: Non-blocking desktop toast notifications on macOS (`osascript`), Linux (`notify-send`), and Windows (PowerShell balloon tips).
- 🛑 **Modal Message Boxes**: Blocking GUI dialogs on macOS (`display dialog`), Linux (`zenity`), and Windows (`MessageBox`) for critical user confirmation.
- 🔐 **OS Keystore Integration**: Secrets never touch plaintext files without explicit opt-in. Stored securely in macOS Keychain, Windows DPAPI, or Linux Secret Service (`secret-tool`).
- 🤖 **AI Agent Native**: Emits YAML by default for terminal readability, structured JSON via `--json`, standardized stderr error envelopes with remediation guidance, and embedded `notify agent-readme`.

---

## Installation

### Using Cargo

```bash
cargo install --git https://github.com/SpaceCorps/Notify-Cli --locked
```

### Pre-built Standalone Binaries

Prebuilt binaries are not attached to the current release yet. Install with Cargo for now (Rust 1.89 or later), and check the [releases page](https://github.com/SpaceCorps/Notify-Cli/releases) later.

---

## Quickstart

### 1. System Notifications (Non-Blocking)

```bash
notify system --title "Build Finished" --description "All tests passed in 3.4s"
```

| Platform | Underlying Engine |
|:---|:---|
| **macOS** | `osascript` / `display notification` |
| **Linux** | `notify-send` |
| **Windows**| PowerShell `System.Windows.Forms.NotifyIcon` |

### 2. Modal Message Boxes (Blocking)

Blocks the calling process until the user clicks OK or dismisses the dialog:

```bash
notify message-box --title "Deploy Ready" --message "Review complete. Proceed with deployment?"
```

| Platform | Underlying Engine |
|:---|:---|
| **macOS** | `osascript` / `display dialog` |
| **Linux** | `zenity --info` |
| **Windows**| PowerShell `[System.Windows.Forms.MessageBox]::Show` |

### 3. Slack Webhooks

```bash
# Direct webhook URL
notify slack --webhook-url "https://hooks.slack.com/services/..." --message "Production deploy completed"

# Using a saved profile from OS keystore
notify slack alerts --message "High CPU alert on worker node 3"

# Custom Block Kit or JSON payload
notify slack alerts --json-payload '{"text":"Deploy done","blocks":[{"type":"section","text":{"type":"mrkdwn","text":"*Deploy done*"}}]}'

# Piping from stdin
cat alert.json | notify slack alerts
```

### 4. Email (Gmail REST API)

```bash
# Basic email
notify email work --to "team@company.com" --subject "Status" --body "All checks green"

# Multiple recipients & CC/BCC
notify email work \
  --to "dev1@company.com,dev2@company.com" \
  --cc "lead@company.com" \
  --subject "Release Notes" \
  --body "Version 1.0.0 is live"

# HTML email via stdin (automatic HTML detection & plain-text fallback)
cat report.html | notify email work --to "team@company.com" --subject "Weekly Report"

# Email with file attachments
notify email work \
  --to "client@company.com" \
  --subject "Invoices" \
  --body "Attached files for review" \
  --attach invoice.pdf \
  --attach summary.xlsx

# Create draft in Gmail without sending
notify email work --to "client@company.com" --subject "Draft Proposal" --body "Draft..." --draft
```

### 5. Managing Accounts & Profiles

```bash
# List all accounts
notify accounts list --check

# Store Slack incoming webhook URL in native OS keystore
notify accounts add alerts --type slack --webhook-url "https://hooks.slack.com/services/..." --channel "#alerts"

# Store Email configuration
notify accounts add work --type email --from "me@company.com" --default-to "team@company.com"

# Test account credentials
notify accounts test alerts

# Remove account and purge credentials from keystore
notify accounts remove alerts --yes
```

---

## Agentic Discovery & Automation

Notify CLI is designed for first-class autonomous AI agent integration:

- **Self-Documentation**: Run `notify agent-readme` (or `notify agent-readme --json`) for embedded instructions, operational invariants, and error mappings without network roundtrips.
- **Machine-Readable Outputs**: Pass `--json` to receive structured JSON on stdout and stderr.
- **Standardized Error Envelopes**: Exit codes map to structured categories (`auth_required`, `not_found`, `rate_limited`, `invalid_input`, `no_account`).

```json
{
  "error": "Slack profile 'missing' not found.",
  "code": "no_account",
  "detail": "Available profiles: alerts, team",
  "remediation": "Add this profile: notify accounts add missing --type slack --webhook-url <url>"
}
```

---

## Documentation & Links

- **Documentation Site**: [https://spacecorps.github.io/Notify-Cli/](https://spacecorps.github.io/Notify-Cli/)
- **Agent Overview (`llms.txt`)**: [https://spacecorps.github.io/Notify-Cli/llms.txt](https://spacecorps.github.io/Notify-Cli/llms.txt)
- **Exhaustive Agent Manual (`llms-full.txt`)**: [https://spacecorps.github.io/Notify-Cli/llms-full.txt](https://spacecorps.github.io/Notify-Cli/llms-full.txt)
- **Authentication Guide**: [auth.md](https://spacecorps.github.io/Notify-Cli/auth.md)
- **Pricing & Licensing**: [pricing.md](https://spacecorps.github.io/Notify-Cli/pricing.md)
- **About & Lineage**: [about.html](https://spacecorps.github.io/Notify-Cli/about.html)

---

## More SpaceCorps tools

| Tool | What it does |
|:---|:---|
| [Gmail CLI](https://github.com/SpaceCorps/Gmail-Cli) | Search mail, read threads and messages, fetch attachments, write drafts. |
| [Bugsink CLI](https://github.com/SpaceCorps/Bugsink-Cli) | Work with the self-hosted Bugsink error tracker. |
| [Sliplane CLI](https://github.com/SpaceCorps/Sliplane-Cli) | Deploy and manage services on Sliplane cloud hosting. |
| [open-agents](https://github.com/SpaceCorps/open-agents) | One interface over seven coding-agent CLIs, with memory between runs. |

See [all SpaceCorps repositories](https://github.com/SpaceCorps). Built by [SpaceCorps](https://spacecorps.tech), the team behind the [Space3d](https://github.com/SpaceCorps/Space3d) game engine and the space MMO [SpaceCorps 2027](https://play.spacecorps.tech/).

---

## License

Notify CLI is open-source software licensed under the [MIT License](LICENSE).
Originally created by Niels Bosma as `Notify.Console`.
