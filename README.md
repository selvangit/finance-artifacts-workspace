# Finance Artifacts Workspace

A validated finance workspace skill: four linked artifacts, five dashboard
modes, and validation rules that make every number traceable.

Most finance dashboards fail the same way — a beautiful chart nobody can
trace back to a source. This skill builds finance work as a small system
instead of a single chart.

## The four-artifact chain

- **Data** — raw inputs only, each table carrying its source, as-of date,
  currency, and unit. No formulas, no hand-edited totals.
- **Sheets** — the model. All formulas live here; inputs are linked from
  Data, never re-typed.
- **Whiteboard** — the thinking. Drivers, assumptions, and open questions,
  written back into Sheets as named inputs.
- **Docs** — the narrative. What changed, why, what it means, what to
  decide — every number linked back to a Sheets cell.

Update order is the discipline: new data lands in Data first, Sheets
recalculates, Whiteboard records the thinking, Docs is refreshed last.

## Five dashboard modes

1. **Financial performance** — revenue, margin, opex, profit, and a bridge:
   price, volume, mix, cost.
2. **Budget vs actual** — variance in dollars and percent, favourable or
   adverse, full-year outlook, top variances with owners.
3. **Cash flow & liquidity** — operating, investing, and financing flows,
   closing cash, runway in months. Opening cash + net flow = closing cash,
   every period.
4. **Working capital & balance sheet** — receivables, inventory, payables,
   DSO / DIO / DPO, net debt. Assets = liabilities + equity, or it does
   not ship.
5. **Forecasting & scenario planning** — base, upside, and downside driven
   by named assumptions, with the assumption table beside every chart.

## Validation before visuals

- Reconcile every subtotal and KPI to its source cell
- Cross-foot row and column totals; opening + movement = closing
- One currency, one unit, one sign convention, stated on the page
- Missing data renders as missing — never as zero, never estimated
- Freshness stamp on every view
- Every number traceable to its formula and source in one step

When a check fails, show the failure first and fix upstream. Never patch
the chart.

## Try it

Copy `SKILL.md` into your agent skills directory (for example
`~/.claude/skills/finance-artifacts-workspace/SKILL.md`), or paste it into
a project as instructions. Then try a prompt with a small CSV:

```text
Build a budget vs actual workspace from this CSV. Flag variances beyond
±5% and ±$10k, show formulas, and reconcile every total before charting.
```

More sample prompts are in [`SKILL.md`](SKILL.md).

## Guardrails

This skill organises and explains numbers. It is not financial, investment,
tax, or accounting advice. Never invent figures or present illustrative
numbers without labelling them illustrative. Keep confidential data out of
shared workspaces unless the audience is explicit.

## License

MIT © Selvan Subramanian
