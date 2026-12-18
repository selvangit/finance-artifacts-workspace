---
name: finance-artifacts-workspace
description: Build a validated finance workspace from four linked artifacts — Sheets (model), Data (inputs), Whiteboard (thinking), Docs (narrative) — with five dashboard modes: financial performance, budget vs actual, cash flow & liquidity, working capital & balance sheet, and forecasting & scenario planning. Use when a user wants a finance dashboard, FP&A pack, budget variance view, cash runway view, or scenario model they can inspect, update, and share.
---

# Finance Artifacts Workspace

Build finance work as a small system, not a single chart. Four artifacts, one
source of truth, validation before visuals.

## The four-artifact chain

1. **Data** — raw inputs only. Every table carries: source, as-of date,
   currency, unit (e.g. $000s), and owner. No formulas here, no hand-edited
   totals.
2. **Sheets** — the model. All formulas live here and only here. Inputs are
   linked from Data, never re-typed. Every calculated cell can show its
   formula on request.
3. **Whiteboard** — the thinking. Drivers, assumptions, open questions, and
   the "what would have to be true" notes. Assumptions made here must be
   written back into Sheets as named inputs, not buried in formulas.
4. **Docs** — the narrative. What changed, why, what it means, what to decide.
   Every number in Docs links back to a Sheets cell; no orphan figures.

Update rule: new data lands in Data first, Sheets recalculates, Whiteboard
records what changed in the thinking, Docs is refreshed last. Never edit a
downstream artifact to fix an upstream number.

## Five dashboard modes

Pick one primary mode per workspace; add others as views, not new models.

1. **Financial performance** — revenue, gross margin, opex, EBITDA/operating
   profit, trend + bridge (price / volume / mix / cost). Headline: "what
   moved, and which driver explains most of it?"
2. **Budget vs actual** — variance in $ and %, favourable/adverse, full-year
   outlook vs budget, top 5 variances with owners and commentary. Flag any
   line beyond a stated threshold (default ±5% and ±$10k, both must trip).
3. **Cash flow & liquidity** — operating / investing / financing flows,
   closing cash, runway in months at current burn, minimum-cash month.
   Reconcile: opening cash + net flow = closing cash, every period.
4. **Working capital & balance sheet** — receivables, inventory, payables,
   DSO / DIO / DPO, net working capital, net debt. Balance check:
   assets = liabilities + equity, or the dashboard does not ship.
5. **Forecasting & scenario planning** — base / upside / downside driven by
   named assumptions (growth, margin, collection days, capex). Show the
   assumption table next to every scenario chart; a scenario without visible
   assumptions is an opinion, not a model.

## Validation rules (run before any visual is shown)

- **Reconcile totals:** every subtotal equals the sum of its lines; every
  dashboard KPI equals its Sheets source cell.
- **Cross-foot:** row totals and column totals agree; opening + movement =
  closing for cash, debt, and equity.
- **Sign and unit check:** one currency, one unit, one sign convention per
  workspace, stated on the dashboard. Adverse variances never shown green.
- **Missing is missing:** absent data renders as "—" with a note, never as 0
  and never estimated silently.
- **Freshness stamp:** every view shows data as-of date and last model change.
- **Formula transparency:** any number can be traced to its formula and its
  Data source in one step. If it cannot, it is removed or labelled manual.
- **Sanity bounds:** margins outside −100%…100%, DSO/DIO/DPO outside 0…365,
  or growth beyond ±200% trigger a "check this" flag, not silent display.

If a check fails, show the failure first, fix upstream (Data or Sheets), and
re-run. Never patch the chart.

## Workflow

1. Ask: audience, decision, period, currency/unit, primary mode. If the user
   cannot name the decision, default to budget vs actual — it forces one.
2. Inventory inputs into Data with sources and dates. List what is missing.
3. Build Sheets with named inputs and visible formulas; run validation rules.
4. Sketch drivers and assumptions on Whiteboard; write assumptions back as
   named Sheets inputs.
5. Build the dashboard view for the chosen mode; every KPI traceable.
6. Write Docs: headline, bridge, risks, decision ask. Numbers linked, dated.
7. Share as one workspace; set an update cadence and an owner per artifact.

## Sample prompts

- "Build a budget vs actual workspace from this CSV. Flag variances beyond
  ±5% and ±$10k, show formulas, and reconcile every total before charting."
- "Cash flow & liquidity view: opening cash, three flow sections, closing
  cash, runway. Prove opening + net flow = closing for each month."
- "Forecast three scenarios. Put every assumption in one table, drive the
  model only from that table, and show which assumption moves cash most."
- "Working capital dashboard with DSO, DIO, DPO. Balance sheet must balance
  or stop and tell me which line breaks it."

## Guardrails

- This skill organises and explains numbers; it is **not financial, investment,
  tax, or accounting advice**. Say so when outputs could be read as advice.
- Never invent figures, fill gaps with estimates, or present illustrative
  numbers without labelling them illustrative.
- Show formulas, sources, and as-of dates by default. A confident chart with
  no provenance is a defect.
- Keep personal or company-confidential data out of shared workspaces unless
  the user explicitly approves the audience.
- Prefer one correct, reconciled view over five pretty, unverified ones.
