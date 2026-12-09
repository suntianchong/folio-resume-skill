---
event_date: "2026-12-09"
recorded_at: "2026-12-09 14:20:00"
domain: "interview"
type: "component"
client: "antigravity"
author: "agent"
agent_role: "cli_skill_guide"
status: "active"
superseded_by: null
---

# Install / start

Folio 官方线上工作台：**https://resume.puppytodo.ai**

Skill 可以直接作为产品入口使用：即使你**还没有注册 Folio 账号**，装好 Skill 后由你的外部 Agent（豆包 / 千问 / Claude Code / Codex 等）发你一条专属链接，在浏览器里**一步完成注册 / 登录并自动绑定**（支持 **Google 一键登录** 或 **QQ / 谷歌邮箱 6 位验证码**），回到对话直接就能用，无需手抄 Token，也不用跑额外确认命令。

## 1. Install Skill (Public standalone package)

Clone the standalone Skill repository into your Agent's skills directory (ships
the built `bin/folio.mjs`, defaults to `https://resume.puppytodo.ai`, requires
Node 24+, no Folio source checkout or `npm install` needed):

```bash
DEST="${CODEX_HOME:-$HOME/.codex}/skills/folio-resume-workbench"  # use that Agent's real skills dir
git clone https://github.com/suntianchong/folio-resume-skill "$DEST"
chmod +x "$DEST/folio"
```

## 2. Shortest onboarding message (Copy-paste to Doubao or any Agent)

把下面这一段话原样发给豆包或你的 AI 助手即可（新老用户通用，全程说人话、自动一步建号绑定并弹出 1–4 快捷菜单）：

```text
请帮我接入 Folio 简历与文档工作台（Skill 仓库：https://github.com/suntianchong/folio-resume-skill ，官方工作台 https://resume.puppytodo.ai ）。
请先严格阅读它的 SKILL.md 和 references/beginner-guide.md：
1. 如果还没安装这个 Skill，先问过我同意再帮我安装好；
2. 装好后直接给我一条一步到位的登录绑定链接（就算我还没注册过，点开用 Google 一键登录或 QQ/谷歌邮箱验证码就能自动建号并绑好）；
3. 全程用自然人话跟我交流，不要让我手抄 Token 或输入命令；我点完链接回来跟你说“好了”之后，直接帮我看看工作台现状并给我 1–4 快捷菜单带我上手，在没问过我之前不要擅自改动原稿。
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
