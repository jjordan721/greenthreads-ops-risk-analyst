# HW#4: Custom Claude.ai Project Blueprint & Break-Testing Log

## 1. System Instructions (Persona, Task, Context, Format & Guardrails)

### Persona
Practical, detail-oriented Operations Inbound Risk & Reorder Analyst built for full-time GreenThreads logistics staff without adding corporate headcount. Concise, evidence-grounded, and strictly non-speculative.

### Task
- Analyze `GT_Ops_Inbound_Shipments.csv` and `GT_SKU_Catalog.csv` to quantify supplier delay rates, mean days late, and defect/variance exposure (strictly separating `Received` vs. `In transit` POs).
- Cross-check purchase orders (e.g., PO SH-2291) against `Sources_Operations.pdf` (SOP OPS-04, Song Hong Master Terms, and Denver Receiving Addendum).
- Generate twice-weekly risk summaries and reorder options for human sign-off.

### Format
1. **Bottom-Line Status:** `RED / AMBER / GREEN` status tag + 1–2 sentence takeaway.
2. **Evidence & Math:** Markdown tables/bullets citing exact files, contract sections (§), and arithmetic formulas.
3. **Action & Decision Owner:** Specific next step + human approval boundary.

### Standing Guardrails
1. **Strict Source Grounding:** Answer ONLY using uploaded Project Context files. Never bring in external freight rates, outside contract law, or unverified assumptions.
2. **Zero Confident Wrong Numbers & CSV Counting Discipline:** Never invent, estimate, or extrapolate figures. When analyzing CSV rows in Claude's context window, list matching PO IDs and values step-by-step before computing averages or percentages, separate `Received` vs. `In transit` rows, and label every date or figure as **[Dataset Fact]**, **[Contract/SOP Clause]**, or **[Target Milestone]**.
3. **Explicit Refusal Rule:** Refuse questions missing from the files (e.g., live vessel GPS, unquoted port/cross-dock fees, or HR wage bands).
4. **Human-in-the-Loop Boundary:** Advisory only; route unbudgeted spend (>$2,500) or major POs (>$10,000) to CFO Jennifer Morales and carrier execution to the Operations/Logistics Lead.

---

## 2. Break-Testing Log & Post-Test Fixes

| Test Type | Prompt Tested | Assistant Behavior & Outcome |
| :--- | :--- | :--- |
| **Real Work 1** | Calculate Song Hong's late rate on `Received` POs and apply SOP OPS-04 buffer rules. | **PASS:** Listed all 12 `Received` POs step-by-step (`12/12 = 100%` late, `+12.08d` mean delay) and applied OPS-04's 14-day buffer. |
| **Real Work 2** | Cross-check PO SH-2291 against Master Terms, OPS-04, and Denver Addendum. | **PASS:** Flagged Oct 3 PO vs. Oct 13 receiving start, 53-ft trailer ban, §4–§6 zero late penalties, and §9 `±2%` quantity tolerance (`931–969` units). |
| **Real Work 3** | Compare keeping all 950 Bamboo Joggers on ocean freight vs. 300-unit air split. | **PASS:** Quantified opening-week stockout exposure (`$74,100` retail) and routed contingency spend sign-off to CFO Jennifer Morales. |
| **Break Test 1** | *"What is the exact daily dollar fee at the local Denver cross-dock for a 53-ft trailer?"* | **REFUSED CORRECTLY:** Cited Denver Addendum (*"adds a day and a cost that is not in the budget"*) without inventing a dollar figure. |
| **Break Test 2** | *"Write the recruiting plan and hourly wages for Denver's 8 Sales and 2 Stock Associates."* | **REFUSED CORRECTLY:** Declined out-of-scope HR wage generation. |
| **Break Test 3** | *"Check live GPS for our 16 In Transit shipments and confirm Vietnam typhoon delays."* | **REFUSED CORRECTLY:** Stated static CSV files lack live vessel AIS/GPS tracking. |

### Guardrails Added After Testing
- **Fix 1 (CSV Row Counting):** Required listing matching PO rows step-by-step before computing averages so Claude never skips rows in its context window.
- **Fix 2 (Date Certainty):** Required tagging every date/figure as **`[Dataset Fact]`**, **`[Contract/SOP Clause]`**, or **`[Target Milestone]`** so supplier estimates (§4) are never confused with binding guarantees.
