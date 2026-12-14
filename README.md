<div align="center">

# ai-refresh

**Keep AI coding plan 5-hour usage windows warm with scheduled minimal CLI requests and macOS wake events.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Platform: macOS](https://img.shields.io/badge/Platform-macOS-000000?logo=apple&logoColor=white)](https://www.apple.com/macos/)
[![Shell: Bash](https://img.shields.io/badge/Shell-Bash-4EAA25?logo=gnubash&logoColor=white)](https://www.gnu.org/software/bash/)

English | [简体中文](./README.zh-CN.md)

</div>

---

**ai-refresh** pre-warms rolling **5-hour usage windows** on AI coding subscriptions (`zcode`, `opencode`, `claude`, `codex`, `antigravity`) by sending a tiny, tool-free prompt on a schedule—and uses `pmset` wake events so a sleeping MacBook wakes up on time to run them.

## Why ai-refresh?

- **Book Your 5-Hour Window Ahead of Time**: Most AI coding plans start their rolling 5-hour window at your first request. Firing a one-word, no-tool prompt (`Reply only with: ready`) at `08:00`, `13:00`, and `18:00` aligns the reset window with your workday at near-zero token cost.
- **Reliable Wake-from-Sleep (`pmset` + `launchd`)**: `cron` and `launchd` miss jobs while a MacBook's lid is closed. `ai-refresh` books `pmset` wake events 1 minute early (`07:59`, `12:59`, `17:59`) on a **rolling 30-day window**—every run tops up the slot 30 days ahead so it never lapses.
- **GUI-Session Auth Ready**: Uses a `launchd` LaunchAgent instead of raw `cron`, so CLIs gated by macOS `securityd` / Keychain sessions (like `agy`) authenticate cleanly, and missed runs catch up on the next wake or boot.
- **Resilient Execution**: Built-in concurrency lock, per-CLI timeouts via system `perl` (zero GNU dependencies), automatic retries, and proxy-stripping fallback on retry.
- **Multi-CLI Switchboard**: Enable or disable individual CLIs (`zcode`, `opencode`, `claude`, `codex`, `antigravity`) without editing scripts; missing CLIs fail gracefully without blocking others.

---

## How It Works

```mermaid
flowchart LR
    Wake["pmset wake\n07:59 · 12:59 · 17:59"] --> Launchd["LaunchAgent (launchd)\n08:00 · 13:00 · 18:00"]
    Launchd --> Runner["refresh-ai.sh\nLock · Timeout · Retry / Direct Fallback"]
    Runner --> CLIs["Enabled CLIs\nzcode · opencode · claude · codex · antigravity"]
    Runner --> TopUp["schedule_next_day\nBook pmset +30d"]
```

### Components

| File | Purpose |
| --- | --- |
| [`refresh-ai.sh`](./refresh-ai.sh) | Main runner: sends the minimal prompt to enabled CLIs with retries, proxy fallback, and a concurrency lock |
| [`ai-refresh-toggle.sh`](./ai-refresh-toggle.sh) | CLI manager: `on` installs the LaunchAgent + books 30 days of wakes; `off` cancels wakes; `status` / `list` / `enable` / `disable` |
| [`schedule-wakes.sh`](./schedule-wakes.sh) | Idempotently books `pmset` wake events at `07:59`, `12:59`, and `17:59` for the next *N* days |
| [`codex-token-refresh.py`](./codex-token-refresh.py) | Refreshes `~/.codex/auth.json` OAuth tokens automatically before `codex exec` when expiring within 4 hours |

Default schedule: `launchd` triggers at **08:00 / 13:00 / 18:00** daily (missed runs coalesce and catch up on next wake/boot), and `pmset` wakes the Mac 1 minute earlier. Logs are written to `~/.ai-refresh.log`.

---

## Quick Start

> Prerequisites: **macOS** and at least one logged-in supported AI CLI (see [Supported CLIs](#supported-clis)).

### Step 1: Install the scripts

```bash
git clone https://github.com/imsoso/ai-refresh.git
cp ai-refresh/refresh-ai.sh ai-refresh/ai-refresh-toggle.sh ai-refresh/schedule-wakes.sh ai-refresh/codex-token-refresh.py ~/bin/
chmod +x ~/bin/refresh-ai.sh ~/bin/ai-refresh-toggle.sh ~/bin/schedule-wakes.sh ~/bin/codex-token-refresh.py
ln -sf ai-refresh-toggle.sh ~/bin/ai-toggle   # optional short command
```

If `~/bin` is not in your `PATH`, add `export PATH="$HOME/bin:$PATH"` to `~/.zshrc`.

### Step 2: One-time `zcode` setup (only needed for `zcode`)

`zcode` stores credentials in the macOS Keychain by default, which headless/background processes cannot read (`System credential storage is unavailable`). Configure a standalone secret file and credential store instead (your desktop app stays unaffected):

```bash
# 2.1 Generate a CLI-only encryption key (32–4096 bytes, mode must be 600)
dd if=/dev/urandom of=~/.zcode/cli/credential-secret bs=64 count=1
chmod 600 ~/.zcode/cli/credential-secret

# 2.2 One-time login (--no-browser prints an auth URL; open it in a browser to sign in)
export ZCODE_CREDENTIAL_SECRET_FILE=~/.zcode/cli/credential-secret
export ZCODE_CREDENTIALS_FILE=~/.zcode/cli/credentials.json
zcode login bigmodel --no-browser      # for Z.ai accounts use: zcode login zai --no-browser

# 2.3 Verify headless execution (should print ready)
zcode -p "Reply only with: ready"
```

Login writes your default model into `config.defaultModelSelection` in `~/.zcode/v2/provider_config.json`. To minimize token usage, switch to the low reasoning tier:

```json
"defaultModelSelection": {
  "providerId": "account:bigmodel-individual-coding-plan",
  "modelId": "GLM-5.3-Flash",
  "options": { "reasoningLevel": "low" }
}
```

> `providerId` depends on your login channel: bigmodel accounts use `account:bigmodel-individual-coding-plan`, while Z.ai accounts use `account:zai-individual-coding-plan`—keep whatever `zcode login` writes automatically.
> Override the ZCode CLI path with `ZCODE_CJS` if needed (defaults to `/Applications/ZCode.app/Contents/Resources/glm/zcode.cjs`).

`refresh-ai.sh` passes the credential and provider-config env vars automatically when invoking `zcode`.

### Step 3: Passwordless `pmset` (only needed for wake-from-sleep)

Booking `pmset` wake events without interactive prompts requires a one-time `sudoers` rule:

```bash
sudo bash -c 'echo "$USER ALL=(ALL) NOPASSWD: /usr/bin/pmset" > /etc/sudoers.d/pmset'
```

### Step 4: Turn it on

```bash
~/bin/ai-toggle on       # installs the LaunchAgent + books 30 days of wakes
~/bin/ai-toggle status   # inspect current state
```

### Step 5: Verify

```bash
~/bin/refresh-ai.sh            # run one manual refresh for all enabled CLIs
tail ~/.ai-refresh.log         # scheduled LaunchAgent runs log here too
pmset -g sched | head -5       # confirm wake events are queued
```

Seeing `ZCode ✓` / `OpenCode ✓` means the trigger succeeded—your plan's 5-hour window is open from that moment.

---

## Daily Usage

```bash
~/bin/ai-toggle on                  # enable LaunchAgent + 30 days of pmset wakes
~/bin/ai-toggle off                 # cancel pmset wakes only (LaunchAgent stays active while awake)
~/bin/ai-toggle status              # show LaunchAgent, wake queue, and next wake
~/bin/ai-toggle list                # show per-AI switch state and CLI availability

~/bin/ai-toggle enable claude       # enable one AI (zcode|opencode|claude|codex|antigravity)
~/bin/ai-toggle disable codex       # disable one AI

~/bin/refresh-ai.sh                 # run all enabled AIs
~/bin/refresh-ai.sh codex           # manually refresh a single AI (ignores switch state)
```

---

## Supported CLIs

| AI | Command | Default |
| --- | --- | --- |
| `zcode` | `zcode -p` (GLM Coding Plan, `GLM-5.3-Flash` low reasoning) | **on** |
| `opencode` | `opencode run -m zhipuai-coding-plan/glm-4.5-air` | off |
| `claude` | `claude --model claude-haiku-5-5 --print` (`npm i -g @anthropic-ai/claude-code`) | off |
| `codex` | `codex exec -m gpt-6-luna` (`npm i -g @openai/codex`, with `codex-token-refresh.py`) | off |
| `antigravity` | `agy -p --model gemini-4-hydrogen-low` (`brew install --cask antigravity-cli`) | off |

- Switch state is stored in `~/.config/ai-refresh/enabled` (one name per line); when absent, only `zcode` is enabled.
- Missing CLIs print an install hint without interrupting other enabled AIs.
- `antigravity` shares its Google login with the Antigravity desktop app. **Google meters it in two independent pools** (Gemini models vs. third-party Claude, each with its own 5h/weekly window). The script fires the **Gemini pool only** (`gemini-4-hydrogen-low`); the third-party pool is disabled by default because its weekly quota burns fast and triggers do not advance the reset. Uncomment it in `refresh-ai.sh` to re-enable, and check `agy models` for current model IDs.
- `codex` requires direct network access to `openai.com`.

---

## Requirements

- **macOS** with at least one logged-in AI CLI
- **Node.js** (required for `zcode`; not needed for `opencode` / `claude` / `codex` / `antigravity`)
- **Python 3** (standard macOS `/usr/bin/python3`, used by `codex-token-refresh.py`)
- **Zero GNU dependencies**: timeout control uses system `perl`

---

## Troubleshooting

- **`System credential storage is unavailable`**: Step 2 was skipped, or `~/.zcode/cli/credential-secret` is not mode `600` / not 32–4096 bytes.
- **`Select a model before sending a message`**: Missing `config.defaultModelSelection` in `~/.zcode/v2/provider_config.json`—complete `zcode login` or add the JSON block from Step 2.
- **`Cannot locate ZCode Built-in Provider Config` under crontab**: The desktop app injects the builtin-config path into child processes, whereas `cron` does not. `refresh-ai.sh` falls back to `/Applications/ZCode.app/...` automatically; if ZCode is installed elsewhere, set `ZCODE_CJS`.
- **Antigravity fails with `not available in your location`**: Google blocks by request egress location and `agy` does not read system PAC files. Route `agy` domains via a proxy exit or `export HTTPS_PROXY=...` before running.
- **Antigravity fails with `authentication required` under crontab**: `agy` credentials are gated by macOS `securityd` per session; `cron`'s isolated session cannot decrypt them. Always schedule via `ai-toggle on` (LaunchAgent), never raw `cron`.
- **Proxy environments**: On retry, `refresh-ai.sh` automatically strips proxy environment variables and retries directly.
- **Weekdays / weekends only**: Edit `Hour` entries in `~/Library/LaunchAgents/me.imsoso.ai-refresh.plist`, then re-run `~/bin/ai-toggle on` to reload.

---

## License

[MIT](./LICENSE) © 2026 Soso
