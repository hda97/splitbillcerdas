# Execute PRP

Implement the feature described in the PRP file at $ARGUMENTS.

## Step 1 — Pre-flight

Read the entire PRP file before taking any action.

- If the file does not exist, stop and tell the user.
- Restate the **Goal** in one sentence to confirm understanding.
- Check **Open Questions**: if any remain unresolved and cannot be answered from the existing codebase, ask the user before writing any code.

## Step 2 — Implement in Blueprint Order

Follow the **Implementation Blueprint** steps in order. Do not reorder or skip steps.

After completing each step, run its per-step validation checklist. If validation fails, fix it before moving to the next step. Do not accumulate failures across steps.

## Step 3 — Stay in Scope

Implement exactly what the PRP specifies. If you discover that the PRP is wrong or incomplete during implementation, stop and flag the discrepancy to the user rather than improvising silently. A wrong PRP should be corrected, not worked around.

## Step 4 — Final Validation

After all blueprint steps are complete, go through every item in the PRP's **Validation** section. Report pass or fail for each item. Fix any failures within this session rather than deferring them.

## Step 5 — Update CLAUDE.md

If the implementation established a new convention — a new directory, a naming pattern, a framework choice — add it to the relevant section of `CLAUDE.md`. Keep the context file current so future sessions inherit it.
