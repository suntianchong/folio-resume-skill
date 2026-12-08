---
event_date: "2026-12-08"
recorded_at: "2026-12-08 02:26:00"
domain: "interview"
type: "component"
client: "antigravity"
author: "agent"
agent_role: "doc_cli_skill"
status: "active"
superseded_by: null
---

# Long-form document collaboration

Run through `"$SKILL_DIR/folio"`. Documents live in a separate workspace from
resumes (they do not share resume tables or the 10-resume quota). Folio has no
built-in AI: you read via CLI, submit pending proposals with optimistic locking,
and return a short-lived mobile H5 preview link so the human can review and
decide in Folio.

## Permissions & consent scopes

Document operations require dedicated scopes explicitly approved by the user on
the Folio consent screen:

- `document:read`: required for `doc list`, `doc outline`, `doc get`, full diff
  output on `doc propose`, and generating H5 previews.
- `document:propose`: required for `doc propose` and `doc preview` (`doc preview`
  requires both `document:read` and `document:propose`).

Bare resume scopes (`resume:read` / `proposal:read`) cannot access documents. If
a connection paired before these scopes existed returns `FORBIDDEN`, tell the
user clearly and ask them to re-pair in Folio so they can review and approve
`document:read` / `document:propose`.

## 1. Progressive token-saving read order

Always read in strictly ascending token cost:

```bash
"$SKILL_DIR/folio" doc list                  # add --archived only when asked
"$SKILL_DIR/folio" doc outline <docId>       # metadata, ATX headings, openAnnotations (no body)
"$SKILL_DIR/folio" doc get <docId>           # full Markdown body + annotations + pendingProposals
```

- `doc list` returns summaries only (`id`, `title`, `summary`, `version`,
  `wordCount`, `paragraphCount`, `openAnnotationCount`, `pendingProposalCount`)
  — **never** body `content`.
- `doc outline <docId>` returns ATX headings and `openAnnotations` — **never**
  body `content`. Inspect outline and annotations first to confirm the target
  document and scope.
- Only call `doc get <docId>` on the user-selected document. Do not bulk-read
  multiple documents into context.

## 1.5 Built-in writing templates (`doc templates`, offline)

Folio ships 8 structured preset writing templates in the unified **Template
Gallery (`模板画廊` → `文档`)** (`blank`, `meeting-notes`, `weekly-report`,
`prd-brief`, `tech-rfc`, `retro-review`, `essay-note`, `reading-notes`).
Inspect them offline without consuming tokens on unused bodies:

```bash
"$SKILL_DIR/folio" doc templates                        # metadata & headings only (no body)
"$SKILL_DIR/folio" doc templates --category work        # all | work | product | writing
"$SKILL_DIR/folio" doc templates meeting-notes          # full Markdown skeleton on demand
"$SKILL_DIR/folio" doc templates weekly-report --lang en
```

- Use `doc templates` (summary mode) first to confirm the template ID and section
  outline; only call `doc templates <templateId>` when restructuring an existing
  document into that preset or helping the user prepare a draft.
- Creating a brand-new document from a template is still human-only in Folio
  (open **模板画廊 → 文档** or **`+ 新建`** in the web workbench, then collaborate
  via `doc propose`).

## 2. Target user text-selection annotations & formatting compatibility

When `openAnnotations` exist in `doc outline` / `doc get`, treat each item
(`id`, `quote`, `paragraphIndex`, `comment`, `docVersion`) as an explicit human
review instruction:

- Edit the cited passages directly without rewriting unrelated sections.
- Pass every addressed annotation ID via `--annotations <id1,id2>` (or
  `addressedAnnotationIds` in JSON).
- Provide `rationale` entries (`[{ "target": "...", "reason": "...", "annotationId": "..." }]`)
  explaining each change, because the reviewer sees the proposal diff in Folio
  without your chat transcript.
- **Markdown & Word (`.docx`) compatibility**: standard ATX headings (`#`–`######`),
  bold/italic/strikethrough/inline code, safe `https://` links, ordered/unordered
  lists, blockquotes, fenced code blocks, horizontal rules, and **GFM pipe tables**
  (`| Col A | Col B |`) render natively on Folio's reading paper and mobile H5
  preview, and convert cleanly into native Word `.docx` structures when the human
  exports. Avoid raw HTML tags (escaped for safety).

## 3. Submit a proposal with optimistic locking (`baseVersion`)

Use a private temporary directory outside the repository for `--content-file` /
`--rationale-file` / `--file`:

```bash
# Option A: ergonomic flags + Markdown content file
"$SKILL_DIR/folio" doc propose <docId> \
  --base-version <latestVersion> \
  --intent "按批注精简第二段论证并补齐结构过渡" \
  --content-file "$content_file" \
  --rationale-file "$rationale_file" \
  --annotations "ann_1,ann_2" \
  --idempotency-key "<stableKey>"

# Option B: full JSON payload via --file or stdin
"$SKILL_DIR/folio" doc propose <docId> --file "$proposal_json"
```

- Always set `baseVersion` to the latest numeric `document.version` just read
  from `doc get <docId>`.
- Proposal submission **never** mutates saved `content` or `version`; it creates
  a `pending` proposal and returns `diff` (`summary` + paragraph `blocks`).
- **On `STALE_VERSION` (HTTP 409)**: the human saved a newer version meanwhile.
  **Never** retry the stale payload or overwrite human edits. Re-read
  `doc get <docId>`, re-apply your intended edits on top of the latest version,
  use a fresh `--idempotency-key`, and pass `--supersedes <oldProposalId>` (or
  `supersedesProposalId`) if replacing an earlier pending proposal.

## 4. Mobile cloud-sandbox H5 preview loop

Immediately after `doc propose` succeeds, **always** mint a short-lived H5
preview link:

```bash
"$SKILL_DIR/folio" doc preview <docId> <proposalId>
# Equivalent form:
"$SKILL_DIR/folio" doc preview <proposalId> --doc <docId>
```

Response contains `preview.url`, `preview.workbenchUrl`, `preview.expiresAt`,
and `preview.diffSummary`:

- Hand `preview.url` strictly to the user for their own mobile/chat review (it
  renders a clean mobile-first read-only H5 page with a direct button to open
  `workbenchUrl` for side-by-side diff review and acceptance).
- Treat `preview.url` as a capability secret: it requires no login, expires in
  30 minutes, and is auto-revoked immediately once the human accepts, rejects,
  or supersedes the proposal. **Never share `preview.url` with third parties.**
- **Never paste the full document body into chat.** Keep your reply to 2–4
  concise bullets summarizing what changed, which annotations were addressed,
  `diffSummary`, `proposalId`, `baseVersion`, and the preview `url`.
- **Never claim the document was saved or accepted.** Explicitly state the
  proposal is `pending` and the saved document stays unchanged until the human
  confirms in Folio.

## 5. Hard boundaries

- **Human-only actions**: CLI intentionally blocks `doc accept`, `doc reject`,
  `doc export` (both **Markdown `.md`** and **Word `.docx`**), `doc delete`,
  `doc create`, `doc save`, `doc archive`, and `doc restore`
  (`ACTION_NOT_ALLOWED`). Only the human performs these in Folio. When the user
  wants a `.md` or `.docx` file after reviewing a proposal, remind them to
  confirm the proposal and click **「导出」** in the Folio web workbench.
- **Zero fabricated facts**: never invent data, dates, quotes, metrics, or
  claims not present in the document or explicitly provided by the user.
