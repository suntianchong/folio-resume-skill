---
event_date: "2026-12-08"
recorded_at: "2026-12-08 13:10:00"
domain: "interview"
type: "component"
client: "antigravity"
author: "agent"
agent_role: "cli_skill_auditor"
status: "active"
superseded_by: null
---

# Install / start

Folio 官方线上工作台：**https://resume.puppytodo.ai**

Skill 可以直接作为产品入口使用：即使你**还没有注册 Folio 账号**，装好 Skill 后由你的外部 Agent 发起配对链接，在浏览器里即可一站式完成 **注册 / 登录 → 授权绑定**（支持 **Google 快捷登录** 或 **谷歌邮箱 / QQ 邮箱验证码**），无需手抄 Token。

## 1. Install Skill (Public standalone package)

Clone the standalone Skill repository into your Agent's skills directory (ships
the built `bin/folio.mjs`, defaults to `https://resume.puppytodo.ai`, requires
Node 24+, no Folio source checkout or `npm install` needed):

```bash
DEST="${CODEX_HOME:-$HOME/.codex}/skills/folio-resume-workbench"  # use that Agent's real skills dir
git clone https://github.com/suntianchong/folio-resume-skill "$DEST"
chmod +x "$DEST/folio"
```

## 2. Shortest onboarding message (New or Returning User ➔ https://resume.puppytodo.ai)

```text
请读取并严格遵守 Folio Skill：https://github.com/suntianchong/folio-resume-skill
若尚未安装，先经我同意再 clone 到你的 skills 目录并 chmod +x folio（自带 bin/folio.mjs，默认连接官方线上工作台 https://resume.puppytodo.ai ，无需源码或 npm 安装）。
先运行 doctor 和 auth status；如未绑定（即使我还没有注册账号），请直接运行 auth login --no-wait 给我可点击的 verificationUri，
引导我在浏览器用 Google 快捷登录或谷歌邮箱 / QQ 邮箱验证码完成注册/登录并点击「确认授权」（不要索要 Token 或代批准）。
我回复确认后，请运行 auth complete --no-wait 和 auth status 核对账号；先不要擅自修改任何简历或文档。
```

## Local / Self-hosted instance (Optional)

Only if you are connecting to a local development or private self-hosted Folio
server instead of `https://resume.puppytodo.ai`, provide your custom
`FOLIO_ORIGIN` and an isolated `FOLIO_CONFIG_DIR`:

```text
FOLIO_ORIGIN=<the API address shown by my Folio>
FOLIO_CONFIG_DIR=<separate absolute profile directory for this client/environment>
预期账号：<my confirmed Folio email>（可选；新用户尚未注册时可不填）
```

## Optional copy from a local Folio source checkout

**Only after user authorizes installation.** Choose that Agent's actual skill
directory (Codex example: `${CODEX_HOME:-$HOME/.codex}/skills`). Do not replace an
existing installation without approval; do not run `curl|sh` or install software.
Copy the **whole directory**, retaining wrapper, references and both task cards:

```bash
export FOLIO_PROJECT_ROOT="/absolute/path/to/folio"
DEST="${CODEX_HOME:-$HOME/.codex}/skills/folio-resume-workbench"
test ! -e "$DEST" || { echo "已有Skill；请先确认如何更新" >&2; exit 1; }
mkdir -p "$(dirname "$DEST")"
cp -R "$FOLIO_PROJECT_ROOT/apps/folio-cli/skill" "$DEST"
chmod +x "$DEST/folio"
```

Supply `FOLIO_PROJECT_ROOT` to **each terminal invocation / Agent environment**
only when running from a source checkout without `bin/folio.mjs`. Alternatively
set `FOLIO_CLI_BIN="/absolute/path/to/already/installed/folio"`; PATH-installed
`folio` is also found. `FOLIO_NODE` can select an executable Node 24+ path.

`FOLIO_ORIGIN` may be omitted for an already-configured profile; wrapper honors
its saved origin. Don't reuse a profile across services/accounts; mismatch fails
without sending/storing that profile's old token in the new service. `--replace`
only with user's explicit credential-replacement approval.

After binding, choose **简历（Resumes）** or **文档（Documents）** (`doc templates/list/outline/get/propose/preview`). The Agent submits pending proposals, while **you** preview, accept/reject, and export (`.pdf` / `.md` / `.docx`) in Folio.
