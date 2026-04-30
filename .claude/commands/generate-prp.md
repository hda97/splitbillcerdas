# Generate PRP

Generate a Product Requirements Prompt for the feature described in $ARGUMENTS.

Output file: `PRPs/<feature-slug>.md` (lowercase, hyphens for spaces, no special characters).

Do not ask clarifying questions before starting. Gather context from the codebase first, then write.

## Step 1 — Research

Read the following before writing anything:

- `CLAUDE.md` — project conventions and stack (if decided)
- All files in `examples/` if that directory exists
- Any existing files in `PRPs/` to match the tone and depth of prior PRPs
- Source files related to the feature area (search by keyword); if the codebase is empty, note that explicitly in the Context section of the PRP

## Step 2 — Identify Unknowns

Before writing requirements, list the open architectural decisions this feature depends on:

- Authentication model (if user identity is involved)
- Data storage (local state, database, third-party service)
- External APIs or services
- Real-time vs. request/response behavior

These go into the PRP's **Open Questions** section, not silently assumed away.

## Step 3 — Write the PRP

Use `PRPs/TEMPLATE.md` as the base. Fill every section. A PRP is a contract — it must be specific enough that a different Claude session can pick it up and implement it without ambiguity.

Section names from the template are fixed. Do not rename them.

## Step 4 — Validate Before Finishing

After writing the file, confirm all of the following before reporting done:

- [ ] Goal is stated in exactly one sentence
- [ ] Requirements are numbered
- [ ] Implementation Blueprint has at least 3 concrete steps, each naming a specific file
- [ ] Validation section has at least one acceptance criterion per requirement
- [ ] Open Questions lists anything that would cause a silent wrong assumption if unresolved
