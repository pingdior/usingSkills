---
name: monthly-strategy-review
description: Conducts an evidence-based monthly personal strategy and breakthrough diagnosis for experienced practitioners or solo founders (OPC), auditing 30-day time ROI, spotting legacy-mindset traps, uncovering 3 non-obvious AI-enabled opportunities, and producing a concrete P0/P1/P2 roadmap with month-over-month delta tracking. Use when the user wants a recurring monthly strategic review, career or business bottleneck diagnosis, time ROI audit, or AI workflow restructuring plan. Trigger phrases include "月度破局诊断", "月度战略复盘", "每月战略分析", "突破收入停滞", "时间投入产出比复盘", "monthly strategy review". Do not use for weekly tactical reports (use summary-for-week) or daily summaries.
agent_created: true
metadata:
  author: pingdior
  version: 1.0.0
---

# Monthly Strategy & Breakthrough Review（月度战略与破局诊断）

## Overview

Transform a one-off career/business breakthrough prompt into a **recurring monthly strategic calibration loop**. Unlike weekly tactical reports that list completed tasks, this skill audits the past 30 days of real working evidence against the user's stated bottleneck (e.g., revenue stagnation, career burnout, scattered focus), exposes legacy-mindset traps, searches for current AI capabilities that change the cost/delivery curve, and locks in one concrete workflow micro-adjustment to verify next month.

Two execution modes are supported automatically:
- **Baseline Mode（基线版）**：Used on the first run when no prior monthly report exists. Establishes baseline metrics, top time-ROI black hole, and first-month P0 micro-adjustment.
- **Delta Mode（月度迭代版）**：Used on subsequent runs when a previous `YYYY-MM-月度破局诊断.md` exists. Forces verification of last month's P0 micro-adjustment before analyzing new changes and opportunities.

---

## 使用入口 / 用户需要提供什么？

**技能类型**：🛠️ 工作流型（支持手动单次触发，也支持按月定时自动运行）

**手动触发时，用户只需提供 3 项最小上下文**（或指向本地知识库/周报目录由 Agent 自动取证）：

```markdown
[背景：XX年 XX行业经验 / 当前角色或业务]
[核心瓶颈：例如 收入停滞 / 精力分散 / 交付卡点]
[证据来源：周报目录、笔记库路径、或粘贴近30天核心进展与卡点]
[可选：归档路径，默认输出为 YYYY-MM-月度破局诊断.md]
```

**定时自动运行（如每月 28 日 09:00）**：
在定时任务指令中写明：用户画像参数 + 证据目录路径 + 上月报告归档目录 + 外置盘未挂载时的本地降级目录。

> 不用 Agent 也能用：参考 [`assets/standalone-prompt.md`](assets/standalone-prompt.md)，复制即可直接粘贴到任意对话式大模型中使用。

---

## Operating Instructions

Execute the following 6 steps in strict order. Load [`references/diagnostic-framework.md`](references/diagnostic-framework.md) before Step 3 for the ROI audit rubric, anti-bias checklist, and opportunity filter.

### Step 1: Collect Real 30-Day Evidence（动态取证）

Do not rely on static assumptions or generic advice. Gather concrete evidence from the past 30 days:
1. **Locate prior monthly report**: Search the archive directory for the most recent `YYYY-MM-月度破局诊断.md`.
   - If found, enter **Delta Mode** and extract last month's P0 micro-adjustment, North Star metric, and "cut/pause" commitments.
   - If not found, enter **Baseline Mode**.
2. **Scan working artifacts (last 30–35 days)**: Read available weekly reports, task ledgers, decision logs, recent notes, project repositories, or user-pasted updates.
3. **Apply graceful degradation**: If an external drive, knowledge base, or remote API is unavailable, do NOT abort. Proceed with available sources and explicitly record the data gap in the report header and appendix.
4. **Enforce evidence discipline**: Distinguish strictly between **verified facts** (paid orders, shipped code, recorded logs), **inferences** (patterns derived from logs), and **unverified assumptions**. Never fabricate numbers or revenue figures.

### Step 2: Check Current AI & Market Capabilities（检索最新 AI 变量）

Before proposing opportunities or workflow upgrades, perform targeted web research (if web search is available) on **real, currently shipping AI capabilities and business patterns from the past 30–90 days** directly relevant to the user's industry and bottleneck.
- Filter out hype and generic news; retain only tools, APIs, pricing shifts, or GTM models that materially lower the user's cost of delivery, acquisition, or monetization.
- If web search is unavailable, explicitly mark the section as "基于既有知识，未联网核验当月新增工具".

### Step 3: Run the 5-Module Strategic Diagnosis（五模块深度剖析）

Follow the detailed rubrics in [`references/diagnostic-framework.md`](references/diagnostic-framework.md) to complete all 5 modules:

1. **本月变化雷达（Delta & Accountability）**
   - In Delta Mode: Audit last month's P0 workflow micro-adjustment and "stop-doing" list with a strict status (`✅ 已落地` / `🟡 部分推进` / `🔴 未动/复发`).
   - Summarize 3 buckets from the past 30 days: real breakthroughs, items stalled for more than 14 days, and newly emerged internal/external variables.
2. **近 30 天时间投入产出比（Time ROI Audit）**
   - Classify observed work into 4 buckets: **Core Revenue / Monetization**, **Product / Engineering Build**, **Infrastructure & Tool Tinkering**, and **Research / Exploration / Content**.
   - Identify **Top 1 Low-ROI Black Hole** backed by concrete file/log evidence, and estimate the opportunity cost honestly (mark estimates clearly as qualitative when exact hours are not logged).
3. **旧思维警报（Legacy Mindset Counter-Evidence）**
   - Act as a sharp adversarial partner, not a cheerleader. Pinpoint 2–3 concrete places where the user is still fighting new-era problems with old-era habits (e.g., substituting high-quality research for uncomfortable sales/pricing decisions, building full platforms before validating one cash-flow wedge, underpricing expertise by selling hardware/hours instead of outcomes).
4. **3 个未曾意识到的机会（3 Non-Obvious Opportunities）**
   - Each opportunity MUST pass a 3-gate test:
     1. **Non-obvious**: Not a restatement of the user's existing to-do list.
     2. **Unfair advantage**: Explains why *this specific practitioner's* background + assets make it defensible.
     3. **7-to-14-day minimal validation**: Defines one concrete, low-cost test to prove or kill it within 2 weeks.
5. **下月破局路线图（P0 / P1 / P2 Roadmap）**
   - **P0 — 工作流 AI 重构（只改 1 个最痛环节）**：Pick ONE single low-ROI bottleneck from Module 2 and design a concrete before/after AI workflow replacement (trigger → agent/tool → human review gate → measurable check for next month).
   - **P1 — 独特商业价值交付（现金流单点突破）**：Define the highest-leverage commercial offer, pricing anchor upgrade, or packaging shift for the next 30 days.
   - **P2 — 精力分配与生活平衡红线**：Name 1–2 specific projects, habits, or low-value loops to explicitly **pause or cut** next month, plus a concrete weekly energy boundary.

### Step 4: Render Report Using Standard Template（按模板成稿）

Read [`assets/report-template.md`](assets/report-template.md) and populate every section concisely:
- Lead with a 3-line **Executive Conclusion（结论先行）**.
- Use comparison tables for ROI audits, mindset contrasts, and opportunity matrices.
- Keep signal-to-noise ratio high; avoid generic motivational prose.
- End with a **Next-Month Verification Checklist（下月 28 日自动验收清单）** containing 3 binary, machine- or human-verifiable state checks so next month's run can audit objectively.

### Step 5: Persist and Protect Existing Files（安全归档）

1. Write the report to the configured archive path (e.g., `archive-dir/YYYY-MM-月度破局诊断.md`).
2. **Never overwrite existing reports silently**: If a file with the same `YYYY-MM` name already exists, create a timestamped backup or append a version suffix (`-v2`) according to append-only discipline.
3. If the primary archive path is unavailable (e.g., unmounted external volume), save to the configured local fallback path and state the fallback location clearly in the summary.

### Step 6: Deliver Concise Executive Summary（结论先行汇报）

Present a tight summary to the user covering:
1. One-sentence diagnosis of the current month.
2. Top 1 time-ROI black hole and the single P0 workflow micro-adjustment for next month.
3. The 3 non-obvious opportunities (1 line each).
4. Exact file path where the full report was archived and any data gaps encountered.

---

## Usage Examples

### Example 1: First-Time Baseline Run（基线诊断）

**User input**:
> "我是有 20 年经验的 AIoT 从业者，目前面临收入停滞。结合我近 30 天周报和笔记库，跑一期 2026-12 基线版月度破局诊断。"

**AI action**:
- Scans the last 30 days of weekly reports and recently modified notes.
- Checks for prior monthly reports (none found → Baseline Mode).
- Searches current AI workflow and solo-founder B2B monetization patterns.
- Generates `2026-12-月度破局诊断.md` with 5 modules + 3 binary verification checks for next month.

### Example 2: Scheduled Monthly Run（每月 28 日自动复盘）

**Trigger**: Recurring automation on the 28th of every month at 09:00.

**AI action**:
- Reads previous month's `YYYY-MM-月度破局诊断.md` → Delta Mode.
- Audits whether last month's 3 binary checks actually changed state.
- Scans the new 30-day evidence window and recent AI shifts.
- Writes the new `YYYY-MM-月度破局诊断.md` (or fallback path if external disk is unmounted).

---

## Error Handling & Edge Cases

- **No local notes or weekly reports provided**: Ask the user 3 focused questions (past 30 days' top 3 time sinks, current revenue/pipeline reality, and biggest avoided decision) before generating the diagnosis. Do not invent history.
- **External storage unmounted during scheduled run**: Automatically fall back to local workspace directory, note the missing source in the header, and continue with available repositories/session logs.
- **Same-month re-run**: Preserve the existing file (backup or version suffix); never destroy prior baselines.
- **Sensitive personal/financial data**: Keep private credentials, personal IDs, and confidential client identifiers out of shareable templates; only reference metrics verified in user-provided sources.
- **Repeated unresolved P0 items (more than 2 consecutive months)**: Escalate from "suggestion" to **structural diagnosis**—explicitly ask whether the goal itself is wrong, the execution mechanism lacks automation, or the task should be permanently dropped.
