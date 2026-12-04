<div align="center">

# ai-refresh

**定时用一次最小请求唤醒 AI 编程订阅的 5 小时用量窗口，并让休眠中的 Mac 按时醒来执行。**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Platform: macOS](https://img.shields.io/badge/Platform-macOS-000000?logo=apple&logoColor=white)](https://www.apple.com/macos/)
[![Shell: Bash](https://img.shields.io/badge/Shell-Bash-4EAA25?logo=gnubash&logoColor=white)](https://www.gnu.org/software/bash/)

[English](./README.md) | 简体中文

</div>

---

**ai-refresh** 通过定时发送一条禁用一切工具的极简请求，提前开启 `zcode`、`opencode`、`claude`、`codex`、`antigravity` 等 AI 编程订阅的 **5 小时滚动用量窗口**；同时结合 macOS `pmset` 定时唤醒，让合盖休眠的 MacBook 也能准时触发。

## 核心特性

- **提前预约 5 小时用量窗口**：多数 AI Coding 订阅从首次请求开始计算 5 小时滚动窗口。每天固定时间（`08:00` / `13:00` / `18:00`）发送极小请求（`Reply only with: ready`，禁用一切工具），以几乎为零的 token 成本将窗口对齐到工作时段。
- **休眠准时唤醒（`pmset` + `launchd`）**：MacBook 合盖睡眠时 `cron` 与普通定时任务不会执行。本工具提前 1 分钟（`07:59` / `12:59` / `17:59`）预约 `pmset` 唤醒，并在每次运行时**滚动补签** 30 天后的槽位，永不中断。
- **适配 GUI 会话鉴权**：采用 `launchd` LaunchAgent 调度而非裸 `cron`，确保依赖 macOS `securityd` / 钥匙串会话的 CLI（如 `agy`）正常鉴权，且错过的任务会在下次唤醒或开机时自动合并补跑。
- **高可靠执行**：内置并发锁、系统自带 `perl` 实现的超时控制（无 GNU 依赖）、自动重试，以及重试时自动剥离代理环境变量直连兜底。
- **多 CLI 独立开关**：按需启用或停用单个 AI CLI（`zcode`、`opencode`、`claude`、`codex`、`antigravity`），无需改脚本；未安装的 CLI 会给出提示并跳过，不影响其他任务。

---

## 工作原理

```mermaid
flowchart LR
    Wake["pmset 定时唤醒\n07:59 · 12:59 · 17:59"] --> Launchd["LaunchAgent (launchd)\n08:00 · 13:00 · 18:00"]
    Launchd --> Runner["refresh-ai.sh\n并发锁 · 超时 · 重试 / 直连兜底"]
    Runner --> CLIs["已启用的 CLI\nzcode · opencode · claude · codex · antigravity"]
    Runner --> TopUp["schedule_next_day\n补签 +30 天唤醒"]
```

### 组成

| 文件 | 作用 |
| --- | --- |
| [`refresh-ai.sh`](./refresh-ai.sh) | 主脚本：向已启用的 CLI 发送最小请求，带重试、代理降级与并发锁 |
| [`ai-refresh-toggle.sh`](./ai-refresh-toggle.sh) | 管理脚本：`on` 安装 LaunchAgent 并预约 30 天唤醒；`off` 仅取消唤醒；支持 `status` / `list` / `enable` / `disable` |
| [`schedule-wakes.sh`](./schedule-wakes.sh) | 幂等预约未来 *N* 天每天 `07:59` / `12:59` / `17:59` 的 `pmset` 唤醒事件 |
| [`codex-token-refresh.py`](./codex-token-refresh.py) | 在运行 `codex exec` 前检查 `~/.codex/auth.json`，若 OAuth token 4 小时内过期则自动续期 |

默认节奏：`launchd` 每天 **08:00 / 13:00 / 18:00** 触发（错过自动补跑），`pmset` 提前 1 分钟唤醒 Mac。日志统一输出到 `~/.ai-refresh.log`。

---

## 快速开始

> 前提：**macOS**，且至少已登录一个受支持的 AI CLI（见[支持的 CLI](#支持的-cli)）。

### 第 1 步：安装脚本

```bash
git clone https://github.com/imsoso/ai-refresh.git
cp ai-refresh/refresh-ai.sh ai-refresh/ai-refresh-toggle.sh ai-refresh/schedule-wakes.sh ai-refresh/codex-token-refresh.py ~/bin/
chmod +x ~/bin/refresh-ai.sh ~/bin/ai-refresh-toggle.sh ~/bin/schedule-wakes.sh ~/bin/codex-token-refresh.py
ln -sf ai-refresh-toggle.sh ~/bin/ai-toggle   # 可选短命令
```

如果 `~/bin` 不在 `PATH` 中，往 `~/.zshrc` 添加一行：`export PATH="$HOME/bin:$PATH"`。

### 第 2 步：`zcode` 一次性配置（使用 `zcode` 才需要）

`zcode` 默认将凭证保存在 macOS 钥匙串中，后台无头进程无法读取，会报 `System credential storage is unavailable`。改用独立密钥文件 + 独立凭证存储即可（与桌面端互不影响）：

```bash
# 2.1 生成 CLI 专用加密密钥（必须 32–4096 字节，权限必须为 600）
dd if=/dev/urandom of=~/.zcode/cli/credential-secret bs=64 count=1
chmod 600 ~/.zcode/cli/credential-secret

# 2.2 一次性登录（--no-browser 打印授权 URL，浏览器打开并登录后自动写入）
export ZCODE_CREDENTIAL_SECRET_FILE=~/.zcode/cli/credential-secret
export ZCODE_CREDENTIALS_FILE=~/.zcode/cli/credentials.json
zcode login bigmodel --no-browser      # Z.ai 账号则用: zcode login zai --no-browser

# 2.3 验证无头可用（应输出 ready）
zcode -p "Reply only with: ready"
```

登录会自动把默认模型写入 `~/.zcode/v2/provider_config.json` 的 `config.defaultModelSelection`。建议切换为低推理档以节省 token：

```json
"defaultModelSelection": {
  "providerId": "account:bigmodel-individual-coding-plan",
  "modelId": "GLM-5.3-Flash",
  "options": { "reasoningLevel": "low" }
}
```

> `providerId` 取决于登录渠道：bigmodel 账号为 `account:bigmodel-individual-coding-plan`，Z.ai 账号为 `account:zai-individual-coding-plan`，以 `zcode login` 自动写入的值为准。
> 若 ZCode 未安装在默认位置，可用环境变量 `ZCODE_CJS` 覆盖路径（默认 `/Applications/ZCode.app/Contents/Resources/glm/zcode.cjs`）。

`refresh-ai.sh` 调用 `zcode` 时会自动注入上述环境变量，日常无需手动 `export`。

### 第 3 步：`pmset` 免密（合盖唤醒才需要）

预约 `pmset` 唤醒需要免密 `sudo`，只需配置一次：

```bash
sudo bash -c 'echo "$USER ALL=(ALL) NOPASSWD: /usr/bin/pmset" > /etc/sudoers.d/pmset'
```

### 第 4 步：开启调度

```bash
~/bin/ai-toggle on       # 安装 LaunchAgent + 预约 30 天唤醒
~/bin/ai-toggle status   # 查看当前状态
```

### 第 5 步：验证

```bash
~/bin/refresh-ai.sh            # 手动刷新一次（所有已启用的 CLI）
tail ~/.ai-refresh.log         # LaunchAgent 定时触发日志也在这里
pmset -g sched | head -5       # 确认唤醒事件已预约
```

看到 `ZCode ✓` / `OpenCode ✓` 即表示触发成功——从这一刻起，订阅的 5 小时窗口已经开启。

---

## 日常使用

```bash
~/bin/ai-toggle on                  # 开启：LaunchAgent + 30 天唤醒
~/bin/ai-toggle off                 # 关闭：仅取消唤醒（LaunchAgent 保留，Mac 醒着时照常刷新）
~/bin/ai-toggle status              # 状态：LaunchAgent / 唤醒队列 / 下次唤醒
~/bin/ai-toggle list                # 各 AI 开关状态与 CLI 安装情况

~/bin/ai-toggle enable claude       # 启用某个 AI（zcode|opencode|claude|codex|antigravity）
~/bin/ai-toggle disable codex       # 停用某个 AI

~/bin/refresh-ai.sh                 # 运行所有开关打开的 AI
~/bin/refresh-ai.sh codex           # 手动刷新单个 AI（忽略开关状态）
```

---

## 支持的 CLI

| AI | 命令 | 默认 |
| --- | --- | --- |
| `zcode` | `zcode -p`（GLM Coding Plan，`GLM-5.3-Flash` 低推理档） | **开** |
| `opencode` | `opencode run -m zhipuai-coding-plan/glm-4.5-air` | 关 |
| `claude` | `claude --model haiku --print`（`npm i -g @anthropic-ai/claude-code`） | 关 |
| `codex` | `codex exec -m gpt-5.4-mini`（`npm i -g @openai/codex`，配套 `codex-token-refresh.py` 自动续期） | 关 |
| `antigravity` | `agy -p --model gemini-4-hydrogen-low`（Google AI Pro，`brew install --cask antigravity-cli`） | 关 |

- 开关状态保存在 `~/.config/ai-refresh/enabled`（每行一个名字）；文件不存在时默认仅启用 `zcode`。
- 未安装对应 CLI 时会输出安装提示并跳过，不影响其他已启用的 AI。
- `antigravity` 与 Antigravity 桌面版共享 Google 登录态。**Google 对其分池限额**（Gemini 组与第三方 Claude 组各自独立计算 5h/周限额）。脚本默认只触发 **Gemini 池**（当前最轻量档 `gemini-4-hydrogen-low`）；第三方池周限额消耗快且触发不推进重置，默认关闭，如需开启可取消 `refresh-ai.sh` 中的注释，模型名以 `agy models` 实时输出为准。
- `codex` 需能直连 `openai.com`。

---

## 依赖

- **macOS** + 至少一个已登录的 AI CLI
- **Node.js**（`zcode` 需要；`opencode` / `claude` / `codex` / `antigravity` 不需要）
- **Python 3**（macOS 自带 `/usr/bin/python3`，供 `codex-token-refresh.py` 使用）
- **无 GNU 依赖**：超时控制使用系统自带 `perl` 实现

---

## 故障排查

- **`System credential storage is unavailable`**：未完成第 2 步，或 `~/.zcode/cli/credential-secret` 权限不是 `600` / 字节数不在 32–4096 之间。
- **`Select a model before sending a message`**：`~/.zcode/v2/provider_config.json` 缺少 `config.defaultModelSelection`——完成 `zcode login` 或按第 2 步 JSON 手动补全即可。
- **`无法定位 CLI ZCode Built-in Provider Config`（crontab 下）**：桌面 app 会将内置配置路径注入子进程，而 `cron` 没有。脚本已自动兜底到 `/Applications/ZCode.app/...` 固定路径；若安装位置不同，设置 `ZCODE_CJS` 覆盖即可。
- **Antigravity 报 `not available in your location`**：Google 按请求出口位置拦截，且 `agy` 不读取系统 PAC——需在路由器或运行前通过 `export HTTPS_PROXY=...` 为相关域名配置代理出口。
- **Antigravity 报 `authentication required`（crontab 下）**：`agy` 的凭证由 macOS `securityd` 按会话管控，`cron` 独立会话无法解密。请务必使用 `ai-toggle on` 安装 LaunchAgent 调度，不要使用原生 `cron`。
- **代理环境**：脚本重试时会自动剥离代理环境变量并直连重试，无需手动干预。
- **仅工作日/周末运行**：编辑 `~/Library/LaunchAgents/me.imsoso.ai-refresh.plist` 中的 `Hour` 字段后，重跑 `~/bin/ai-toggle on` 重载即可。

---

## 开源协议

[MIT](./LICENSE) © 2026 Soso
