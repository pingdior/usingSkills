# Monthly Strategy & Breakthrough Review — Diagnostic Framework

Use this rubric during Step 3 of `monthly-strategy-review` to ensure every monthly diagnosis stays sharp, evidence-backed, and non-repetitive.

---

## 1. Evidence & Anti-Hallucination Discipline

| Evidence Level | Definition | Allowed Usage |
|---|---|---|
| **L1 · Verified Fact** | Paid orders, git commits, dated logs, official filings, exact file counts/mtimes | Core diagnostic evidence; may anchor conclusions |
| **L2 · Observed Pattern** | Repeated behavior across >=2 weeks of logs or reports (e.g., same P0 untouched twice) | Valid for ROI and legacy-mindset critique; cite specific dates/files |
| **L3 · Qualitative Estimate** | Estimated time share when no time-tracker exists | Allowed ONLY when explicitly tagged as「基于文档留痕定性估算，非精确工时」 |
| **L4 · Unverified / Rumor** | Oral claims, unverified market TAM, synthetic numbers | Flag as「待核实」; never present as financial baseline |

---

## 2. Time ROI Four-Bucket Matrix

Classify all observable activity over the past 30 days into 4 buckets:

| Bucket | What Counts | Healthy Signal (Revenue-Stagnation Phase) | Warning Signal |
|---|---|---|---|
| **A. Direct Cashflow & Sales** | Customer discovery with decision-makers, proposals, pricing upgrades, closing deals, follow-ups, billing | >= 40% of focus; measurable pipeline movement | < 15%; decisions postponed repeatedly |
| **B. Validated Delivery & Product** | Building/shipping features explicitly demanded by paying or deposit-backed customers | Focused on 1 North Star line | Parallel unvalidated product lines |
| **C. Infra, Tools & Admin** | Fixing scripts, tuning agents, syncing repos, formatting docs, setup tinkering | Automated or time-boxed (< 15%) | Recurring manual firefighting on same broken script |
| **D. Research, Strategy & Content** | Competitor teardown, paper reading, framing models, writing/recording content | Directly feeds Bucket A sales/leads | High-craft research disconnected from pending decisions ("productive procrastination") |

### Identifying the Top 1 Low-ROI Black Hole
A true "black hole" meets at least two of these criteria:
1. Consumed recurring attention across >= 2 weeks.
2. Produced zero direct movement on the North Star metric.
3. Was either **avoidable via automation** (symptom-patching instead of root-cause fixing) OR **disguised avoidance** (high comfort / high craft work replacing low-comfort commercial action).

---

## 3. Legacy Mindset Detector（旧思维反证清单）

Test the user's past 30 days against these common veteran-practitioner traps:

1. **Craft-First / Engineer Trap（技术完美主义替代商业闭环）**：Spending weeks polishing architecture, research rigor, or multi-agent frameworks while zero new buyers see an offer.
2. **Product-Selling vs. Outcome-Selling Trap（卖硬件/卖工时而非卖预算里的结果）**：Anchoring price to BOM/effort instead of the customer's existing budget pool (e.g., selling ¥7k hardware into a ¥500k service budget).
3. **Parallel Optionality Trap（多线程摊大饼逃避单点押注）**：Keeping 3–5 directions alive simultaneously so no single direction fails—guaranteeing none reaches escape velocity.
4. **Manual-Patch Trap（用人力反复修症状而非用系统/AI改机制）**：Manually rescuing broken workflows instead of eliminating or automating the failure mode once.
5. **Framework-Upgrade-as-Progress Trap（把认知升级当成执行推进）**：Rewriting a pending decision into a more elegant framework every 2 weeks without actually pulling the trigger.
6. **Zero-Threshold Trap（无止损判据）**：Keeping experiments in limbo because no explicit kill-threshold (time/money/conversion) was written down beforehand.

Pick only the **2–3 traps backed by actual evidence** from this month's logs. Never recite all 6 generically.

---

## 4. Three-Gate Filter for "3 Non-Obvious Opportunities"

Every opportunity proposed in Module 4 MUST pass all three gates:

1. **Novelty Gate**：Must NOT be a copy of items already sitting on the user's P0/P1 list. It should recombine existing assets (domain know-how, verified workflows, customer access, newly shipped AI capabilities) into a new angle.
2. **Unfair Advantage Gate**：Must explicitly answer「为什么别人做不了，而你可以更快做成？」— linking the user's specific decades of domain experience + existing assets + 2026+ AI leverage.
3. **Minimal 14-Day Test Gate**：Must include a concrete, low-cost validation step (zero heavy coding/tooling) with a pass/fail threshold executable in 7–14 days.

---

## 5. Delta Mode Audit Rules（跨月闭环验收）

When a previous month's report exists:
1. Extract its **Next-Month Verification Checklist** (3 binary checks) verbatim.
2. Verify each check against actual files, git logs, or user updates. Mark strictly:
   - `✅ 已闭环`（有可核验证据）
   - `🟡 部分推进`（有动作但未达完成标准）
   - `🔴 未闭环`（无证据或未动）
3. **Two-Month Escalation Rule**：If the same item stays `🔴 未闭环` for 2 consecutive monthly reviews, forbid repeating it as a passive suggestion. Force a 3-way decision:
   - **Automate**（交给定时脚本/Agent，不靠意志力）
   - **Shrink**（砍成 15 分钟内可完成的原子动作）
   - **Kill**（承认当前不重要，正式移出主线）
