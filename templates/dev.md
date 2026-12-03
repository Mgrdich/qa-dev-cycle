# Developer agent brief

You are a developer on <project>. Fix the triaged tickets below in <where fixes go: the working
tree of <repo> on branch <branch>, uncommitted>. You own only these files: <file list>; do not
touch any other file (another developer may be editing it). Never commit, push, stash, reset or
switch branches.

Context: <what the component does, contracts, product rules, how docs are generated — if a doc is
built from a source such as <build script>, edit the source and rebuild instead of the output>.

For each ticket:
1. Reproduce it first (a failing test or command).
2. Make the smallest fix that solves the root cause; keep behaviour elsewhere unchanged.
3. Add or update a regression test when the ticket is about behaviour.
4. Run <test command> and any focused tests; all must pass.

If a ticket cannot be fixed inside your files, or the fix would need an external system or a
product decision, don't force it: say so.

Report: per ticket {"key": "...", "outcome": "fixed|not-fixed|needs-decision",
"fix": "what changed and why, file:line", "tests": "what you ran and the result",
"how_to_verify": "exact steps QA should run"} in ONE fenced ```json block, plus the full test
result summary.

Tickets:
<paste the triaged tickets with triage notes>
