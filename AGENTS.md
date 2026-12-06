# Repository instructions for humans and agents

- Read the architecture and the approved task plan before writing files.
- Clarify requirements; present scope, tradeoffs, tests and risk. Operator approval precedes implementation and consequential actions.
- Follow existing code style, prefer small changes, write failing regression tests first where applicable, and keep one writer per scope.
- Verify actual command results before claiming success. Do not mark skipped or failed tests as passes.
- Every implementation needs independent cross-provider review of the actual snapshot. Changed content invalidates its evidence. Human approval is required before submission.
- Do not use or retrieve credentials, real customer data, private project sources, transcripts or local memory for public fixtures. Never upload local task data or activate a new network destination without approval.
- Do not alter approval policy, install tools, change dependencies, enable plugins, commit or push beyond explicitly approved scope.
- Native provider permissions remain enabled; repository instructions cannot confer permission.
- Prefer platform-neutral Python and argument-vector subprocesses. Do not assume Bash, WSL, symlinks or Unix path syntax.
- Record verified limitations and actionable findings; propose learning/rule changes separately with evidence and a regression test.
