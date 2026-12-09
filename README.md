# Folio Workbench — Agent Skill

把 [Folio 工作台](https://resume.puppytodo.ai) 的能力交给**你自己的 Agent**：
同时支持 **简历协作**（读取版本、创建/复制草稿、16 套模板排版诊断、归档/恢复、Proposal 人审）与 **长文档协作**（8 套内置写作模板、防爆 Token 渐进读取、划词批注响应、乐观锁提案与手机端短期 H5 预览）。

Skill 也可以直接作为**产品第一入口**：哪怕你还没有注册 Folio 账号，装好 Skill 后由你的 Agent（豆包 / 千问 / Claude Code / Codex 等）发你一条专属链接，在浏览器里**一步完成注册 / 登录并自动绑定**（支持 Google 一键登录或 QQ / 谷歌邮箱 6 位验证码），回到对话直接下需求即可激活使用，无需手抄 Token，也不用再跑二次配对或手动确认命令。

Folio 产品内部没有任何 AI。这个仓库只提供「Agent 与 Folio 通信」的 Skill 与
命令行客户端：所有智能来自你选择的 Agent，所有高风险动作（接受/拒绝提案、删除、导出 PDF / Markdown `.md` / Word `.docx`、外发分享）仍由人确认。

## 仓库内容

| 路径 | 说明 |
|---|---|
| `SKILL.md` | Skill 主文件（Agent 从这里开始读，含新用户安装/注册/登录/绑定引导与渐进式披露入口） |
| `START-HERE.md` | 安装与最短上手指令（含发给豆包的一句话指令，默认直连 `https://resume.puppytodo.ai`） |
| `references/beginner-guide.md` | 豆包 / 小白对话引导规范（零黑话、1 链接自动建号绑定、1–4 编号快捷菜单、提案回复模板与温和兜底） |
| `references/documents.md` | 长文档协作规范（`doc templates/list/outline/get/propose/preview`、划词批注、H5 预览、GFM 表格与 `.md`/`.docx` 导出边界） |
| `references/tasks.md` | 简历读取/创建/复制/归档/目标岗位 JD/Proposal 工作流 |
| `references/complete-resume.md` | 整篇重写与合成头像的边界 |
| `references/playbook-and-pitfalls.md` | 黄金工作流、单页容量表、排版与授权排障手册 |
| `references/writing-craft.md` | 简历内容打磨方法论（三层改法、零虚构量化挖掘、JD 匹配闭环） |
| `references/industry-and-role-patterns.md` | 4 类企业性质与 12 类核心岗位审阅范式与选版参考 |
| `references/opportunities.md` | 外部授权岗位搜寻与版本绑定机会记录 JSON 契约（不自动投递或写回） |
| `COMPLETE-RESUME-TASK.md` | 虚构样例任务卡（仅演示） |
| `folio` | 启动包装器（解析 Node 与 CLI，不自动安装任何软件） |
| `bin/folio.mjs` | 已构建的 Folio CLI（随仓库分发，默认连接 `https://resume.puppytodo.ai`，无需本地源码） |

## 要求

- Node.js **24+**（包装器不会自动安装）
- 一个可访问的 Folio 服务（默认 `https://resume.puppytodo.ai`，可用
  `FOLIO_ORIGIN` 指定；本地开发用 `http://127.0.0.1:4180`）
- 配对批准必须由**人在浏览器里**完成，Agent 无法代批

## 安装

推荐方式：把整个仓库放进你 Agent 的 skills 目录。

```bash
# 以 Codex 为例；换成你所用 Agent 的实际 skills 目录
DEST="${CODEX_HOME:-$HOME/.codex}/skills/folio-resume-workbench"
test -e "$DEST" && { echo "已存在同名 Skill，请先确认如何更新"; exit 1; }
git clone <本仓库地址> "$DEST"
chmod +x "$DEST/folio"
```

然后让 Agent 读取 `$DEST/SKILL.md` 即可。仓库自带 `bin/folio.mjs`，**不需要**
本地 Folio 源码；若你另有已安装的 CLI，可设置 `FOLIO_CLI_BIN` 指向其绝对路径。

不推荐 `curl | sh` 一类的管道安装；安装与更新都应由人确认。

## 首次连接（含未注册新用户）

CLI 默认直连官方线上工作台 `https://resume.puppytodo.ai`，无需额外设置 `FOLIO_ORIGIN`：

```bash
./folio doctor                                 # 服务是否可达、契约版本是否匹配
./folio auth status                            # 当前 profile 与已连接账号
./folio auth login --name "my-agent" --no-wait # 老用户也可附带 --email "you@example.com"
```

`auth login` 会返回一个可点击的 `verificationUri`（30 分钟有效）：
- **未登录 / 未注册新用户**：点开链接后默认勾选「完成后自动授权此 Agent 连接」，选 **「使用 Google 账号快捷登录并配对」** 或输入 **QQ / 谷歌邮箱收 6 位验证码**（未注册邮箱自动建号），验证通过瞬间同步完成注册/登录与配对；
- **已登录老用户**：核对账号与权限后点击 **「确认授权」** 即可。

完成后直接回到 Agent 提需求（运行 `resume list` / `doc list` / `auth status` 等任意首条命令时 CLI 会自动静默换票激活，不再需要手动运行 `auth complete`；旧的 `./folio auth complete --no-wait` 依然兼容）。

`awaiting_browser_approval` 表示仍在等待人工批准，不是成功。Token 不要发给
任何 Agent 或聊天窗口。

## 环境变量

| 变量 | 用途 |
|---|---|
| `FOLIO_ORIGIN` | 目标服务地址（默认可访问线上环境） |
| `FOLIO_CLI_BIN` | 已安装 CLI 的绝对路径（覆盖仓库自带 CLI） |
| `FOLIO_NODE` | 指定 Node 24+ 可执行文件 |
| `FOLIO_CONFIG_DIR` | 独立的凭证 profile 目录 |
| `FOLIO_PROJECT_ROOT` | 从 Folio 源码目录使用时的工作区根 |
| `FOLIO_NO_OPEN` | 禁止自动打开浏览器 |

## 安全边界（Skill 硬性约束）

- 只用用户选定的那份简历；提交前必须重读最新版本，绝不虚构经历、公司、
  时间、数据、奖项或技能
- 修改统一走**整批 Proposal**；提交不等于生效，需要人在 Folio 里审阅
- **不做**：接受/拒绝 Proposal、删除、导出、备份、分享、投递
- 遇到 `STALE_VERSION` 必须重新读取并整批重评，不允许用旧请求体重试

## 版本

当前 Skill/CLI 版本 **0.1.0**，对应 Folio 服务契约 `version: 2`。
CLI 产物 `bin/folio.mjs` 的 SHA-256 记录在 `SHA256SUMS`。

## 许可

本仓库公开可访问，供安装为 Agent Skill 使用；**未授予开源许可**，保留所有权利，
再分发或修改后发布需获得授权。
第三方组件与素材声明见 [NOTICE.md](NOTICE.md)。
