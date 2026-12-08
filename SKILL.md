---
name: folio-resume-workbench
description: Connect to Folio (https://resume.puppytodo.ai) via MCP or the bundled Folio CLI to guide first-time users through registration, login and device binding, then collaborate on resumes and long-form Markdown documents via progressive reads, built-in templates, layout diagnostics and optimistic-locked proposals for human review. Never accept/reject, delete, export (.pdf/.md/.docx) or share on the user's behalf.
metadata:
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

# Folio Resume Workbench

Folio has no built-in AI. You are the user's external Agent; use business
actions, not SQLite, browser DOM/storage, source files or original attachments.

## Tool and connection

### Dual-channel routing (MCP Apps first, CLI fallback)

- **If Folio MCP tools are already mounted in this host** (`list_resumes`, `get_resume`, `create_proposal`, `preview_proposal`):
  1. Always use Folio MCP tools for reading resumes, submitting proposals, and previewing proposals — **`create_proposal` and `preview_proposal` are bound directly to `ui://folio/proposal-card.html`** so MCP Apps-capable hosts immediately render the interactive Before/After Diff + Default Resume Preview card in one step.
  2. Never paste the full resume body into chat after calling `create_proposal` or `preview_proposal`; keep your reply to 2–4 concise bullet points summarizing key edits and guide the user to confirm or open the workbench from the card.
  3. If the host supports configuring remote `mcpServers` and Folio MCP is not yet attached, you may suggest connecting `https://resume.puppytodo.ai/mcp` (standard MCP OAuth 2.1 one-click login; or `https://resume.puppytodo.ai/mcp/pair` for hosts without OAuth) with zero manual token copying.
- **If no Folio MCP server is attached**, continue using the `folio` CLI flow below seamlessly.

`SKILL_DIR` is the directory containing this file. Invoke `"$SKILL_DIR/folio"`;
caller cwd need not be the project. Node 24+ is required.
When installed from the standalone public Skill repository (`folio-resume-skill`),
the wrapper resolves the bundled `bin/folio.mjs` automatically — no Folio source
checkout, `npm install`, `FOLIO_PROJECT_ROOT`, or `FOLIO_CLI_BIN` is needed.
Only when copied out of a Folio source checkout without `bin/folio.mjs` (or when
overriding the CLI path), set `FOLIO_PROJECT_ROOT` to the absolute Folio
directory or `FOLIO_CLI_BIN` to an already installed CLI's absolute path.
No automatic software installation or builds.
Installation and the shortest handoff message: [START-HERE.md](START-HERE.md).

### Product entry & first-time onboarding (Install ➔ Registration ➔ Login ➔ Binding)

- **Default official hosted entry**: `https://resume.puppytodo.ai` (both CLI and
  MCP default to this production origin — never probe `http://127.0.0.1:4180`
  unless the user explicitly asks for a local dev server).
- **If the user has not installed this Skill yet** (e.g. they pasted the repo URL
  or asked how to set up Folio): ask for their approval first, then guide or run
  a one-step install from `https://github.com/suntianchong/folio-resume-skill`
  (`git clone https://github.com/suntianchong/folio-resume-skill "<skills-dir>/folio-resume-workbench" && chmod +x "<skills-dir>/folio-resume-workbench/folio"`).
  It ships `bin/folio.mjs` (Node 24+ only; no Folio source checkout or `npm install`
  needed). Never run `curl|sh` or overwrite an existing Skill without approval.

1. Run `doctor`, then `auth status` (CLI defaults to `https://resume.puppytodo.ai`
   when `FOLIO_ORIGIN` is unset and no profile exists); verify returned origin and
   account against the user's intended environment/email. An offline/old server is
   a maintainer stop, not permission to start services or modify payloads.
2. If not connected yet, use the single resumable pairing flow — it guides
   **brand-new users (no account yet) and returning users alike** in one link:
   - If the user already confirmed their Folio email:
     `auth login --name "<client>" --email "<user-confirmed email>" --no-wait`
   - If the user is **brand-new / has not registered yet / prefers Google
     sign-in**: omit `--email` and run
     `auth login --name "<client>" --no-wait` so they can register and bind in
     one flow without being blocked upfront.
3. Send the returned `verificationUri` (`https://resume.puppytodo.ai/pair?code=...`)
   to the user **as a clickable link**, and open it in a browser yourself when
   one is available (`open`/`xdg-open`/`start`). Give clear one-shot guidance:
   - **还没有 Folio 账号（首次注册并绑定）**：点开链接后，可直接点 **「使用 Google 账号快捷登录」** 一键完成注册并进入授权页；或点下方 **「创建账号」**，输入你的 **谷歌邮箱或 QQ 邮箱**（亦支持其他常用邮箱，如 1 分钟内未收到 6 位验证码请查垃圾箱）验证注册，完成后会自动跳回授权页。
   - **已有 Folio 账号（直接登录绑定）**：点开链接登录（如浏览器已登录将直达授权页）。
   - 最后说：**“请在 Folio 核对账号与权限后点击「确认授权」；不要发送 Token。确认后回复我继续。”**
   If no browser can be opened, give the link and wait — never retry pairing in a
   loop or approve on the user's behalf. Stop until the human approves. Then run
   `auth complete --no-wait`, `auth status`, confirm the bound account email and
   workbench link (`https://resume.puppytodo.ai`), and ask whether they want to
   start with **简历（Resumes）** or **文档（Documents）**.
   `awaiting_browser_approval` still means STOP, not success. Never approve via
   API/UI for a real user. `--no-wait` produces one JSON result per call.
4. On account/profile mismatch, stop. Use a separately authorized
   `FOLIO_CONFIG_DIR`; do not logout/replace old credentials without consent.
   Browser login and CLI identity are independent.

## Discover only what this task needs

- For "看看我的机会" / current market opportunities and a version-bound job table,
  read [references/opportunities.md](references/opportunities.md). External
  authorized search only; no score/application or automatic Folio report saving.

- `help --json`: commands, flags, exits and environment (offline).
- `action catalog`: live account/scope-filtered permissions (connected).
- `action schema <actionName>` / `action validate <actionName> --file <json>`:
  offline input schema (including nested Proposal fields and refinements),
  not proof of factual truth, current version, permissions or actual page fit.
- For read/create/copy/archive/Proposal workflows, read
  [references/tasks.md](references/tasks.md).
- For complete rewriting or explicitly requested synthetic portrait, read
  [references/complete-resume.md](references/complete-resume.md).
  [COMPLETE-RESUME-TASK.md](COMPLETE-RESUME-TASK.md) remains a fictional task card.
- For deriving a role-specific demo from an existing resume, cleaning up merged
  imported entries, 1-page fitting loops, or error recovery, read
  [references/playbook-and-pitfalls.md](references/playbook-and-pitfalls.md).
- Whenever drafting, diagnosing, rewriting, mining experience, or tailoring
  resume prose to a JD, read [references/writing-craft.md](references/writing-craft.md)
  (3-layer HR optimization: information hygiene, business-value translation
  under `no_new_facts`, and fact-only experience mining via `brief.questions`).
- When targeting a specific company type (大厂 / 国央企 / 银行金融 / 外企) or
  role track (PM/FDE, Eng, Data, Ops, Marketing, Sales, Design, Finance, Audit,
  Legal, HR, Consulting), read
  [references/industry-and-role-patterns.md](references/industry-and-role-patterns.md).
- For long-form document collaboration (`doc templates/list/outline/get/propose/preview`, open text-selection annotations, optimistic locking, mobile H5 preview links, and Markdown/Word export boundaries), read [references/documents.md](references/documents.md).

## Invariants

- Read in ascending cost. `resume list` returns summaries plus account `quota`
  (`used`, `limit: 10`, `remaining`, `active`, `archived`, even when archived
  resumes are omitted from `resumes[]`) — never body text or image data. Then
  `resume outline <id>` for structure (ids, headings, dates, sizes), then
  `resume get <id>` for prose (plus `lastChange` showing whether a human or
  Agent saved the latest version). The photo is omitted unless the user asks about
  the portrait, and only then use `resume get <id> --photo`; never paste base64
  or data URLs back into the conversation.
- Read `brief get <resumeId>`, `target get <resumeId>` (when `target.hasJd` or
  `target.role` is set in `resume list` / `resume outline`), and
  `proposal decisions <resumeId>` before you propose anything. Together they are
  the target JD, goal, constraints, what was already accepted or rejected, and why —
  recorded by earlier sessions so you do not have to interview the user again.
  Do not re-derive them, and do not re-propose a rejected batch unchanged.
- When the user pastes or describes a target role / company / JD in chat, persist
  it with `target update <resumeId> --role "..." --company "..." --jd-file <jd.txt>`
  (or `--jd "..."`). Like `brief`, `target` never enters the exported resume or
  PDF, **but `target update` advances `resume.version` (unless unchanged)** so an
  older browser tab cannot silently overwrite the saved JD. Therefore, **always run
  `target update` BEFORE `proposal submit`**, and use the `version` returned by
  `target update` as your `baseVersion`.
- When the user states a goal, an audience, a constraint, something that must
  stay or go, or answers one of the open questions, record it with
  `brief update`. The brief is context: it never enters the resume body or the
  PDF. Send only what changed and pass the current `expectedBriefVersion`.
  If `brief update` or `target update` fails for a missing `brief:write`
  capability, the connection was
  paired before this scope existed: say so, ask the user to re-pair, and carry on
  without recording rather than silently dropping what they told you.
- `proposal list` returns summaries (status, intent, operations). Read one
  proposal with `proposal get` only when you need its exact changes.
- Every batch you submit must state its own reasoning, because the reviewer sees
  the proposal without your chat: `notes.rationale` (one entry per changed item,
  `target` = `document` / `style:<key>` (or `style`) / `photo` / `target` / `order` /
  `section:<id>` / `entry:<id>`), `notes.tradeoffs` (what the user gives up),
  `notes.rejected` (options you considered and dropped, with the reason) and
  `notes.openQuestions`. The next Agent inherits these; do not rely on being the
  only Agent that will ever touch this resume.
- After submitting, run `proposal diff <proposalId>` and check it against what
  you intended: anything in `removed` disappears from the user's resume when
  they accept, and the diff is what the human will actually read. Fix the batch
  rather than explaining it in chat.
- Then run `proposal preview <proposalId>` for any batch where layout matters
  (a full rewrite, a cut for one page, added sections). It renders the exact PDF
  and returns `pages`, `onePageFits`, `layoutUnsafe`, a short-lived `url`, page
  images and `pdfUrl`. **Give the human the `url`** — do not describe the layout
  in words, and do not claim a page count you did not get from `pages`. If
  `layoutUnsafe` is true there is no PDF: something cannot be split across
  pages, so shorten that entry and resubmit instead of promising it will fit.
- Use only the user-selected resume. Re-read latest saved `resume get` and
  numeric version immediately before proposing; never invent identity,
  experience, dates, skills, metrics or other facts.
- Existing content/style/order changes go through one whole-batch Proposal.
  Submission is not application. Never accept/reject, delete/trash, export,
  back up, share, publish or send.
- Create/copy and archive/restore require the user's request. Check `quota`
  first (or pre-flight with `resume copy ... --dry-run` / `resume create ...
  --dry-run`, which validates version and quota without consuming a slot). When
  deriving or tailoring a new resume from an existing resume (e.g. a demo or
  role-specific cut from a base resume), ALWAYS use `resume copy <sourceId> --id
  <newId> --title "<title>" --version <latestSourceVersion>` rather than `resume
  create`: `copy` avoids a blank v1 intermediate state, records `derivedFrom`,
  inherits `brief`, and lets `proposal diff` show every removed, changed and
  kept entry against the source resume. Use `resume create` only when starting
  from scratch with no source resume in Folio. No quota bypass.
- Writing/layout tasks must be measured, not estimated. `layout diagnose
  <resumeId> --file <document.json>` dry-runs the document you are about to
  propose; `--proposal <proposalId>` measures a batch already submitted; the
  bare form measures saved content. The response's `source` (`saved` /
  `proposal` / `document`) states which one you measured — quote it accurately,
  and never claim a fit you did not measure.
- `STALE_VERSION`: re-read resume + `history changes`, re-evaluate the whole
  batch, use fresh IDs/key and latest `baseVersion`; use
  `supersedesProposalId` for a pending batch being replaced. No old-payload retry.
- After submitting, re-read Proposal + resume. Report actual status, baseline,
  whether accepted content changed, and the user's next step (whole-batch review).
  If another actor saved meanwhile, report that conflict; do not overwrite.

## Pitfall quick-check

| Scenario | Never do this | Do this instead |
| :--- | :--- | :--- |
| **Derive a demo/cut from an existing resume** | `resume create` (leaves a blank v1 draft and hides what was cut from source) | `resume copy <sourceId> --id <newId> --version <v>` (preserves baseline, `derivedFrom` and `brief`) |
| **Locate resumes or inspect structure** | `resume get --photo` across resumes (400KB+ Base64 blows up context) | `resume list` ➔ `resume outline <id>` ➔ `resume get <id>` (omit `--photo`) |
| **Imported resume has merged entries** | Edit prose inside a single merged entry or leave items in `"其他原文内容"` | Use `replace_document` to split distinct companies/projects into separate `entries[]` and explain in `notes.rationale` |
| **Fit onto 1 page** | Guess page fit from character count or describe layout in words | Dry-run `layout diagnose <id> --file <doc.json>` before submitting; run `proposal diff` + `proposal preview` after and share `url` |
| **Proposal rejected or session resumed** | Re-submit the same batch or re-interview the user from scratch | Read `brief get <id>` + `proposal decisions <id>` (`reason`); use `supersedesProposalId` when replacing a pending batch |
| **Save a pasted JD and submit a Proposal** | Embed JD inside a giant `replace_document` just to store it, or run `target update` *after* `proposal submit` (makes the proposal stale) | Run `target update <id> --role ... --company ... --jd-file ...` **first**, then submit Proposal at the returned `version` |
| **Missing metrics or vague prose (`大量/很多`)** | Invent numbers (`提升 35%`) or leave `[待补充]` placeholders inside resume body | Write factual Action + Mechanism prose, ask 3–5 concrete fact questions, and record them in `brief.questions` + `notes.openQuestions` |

