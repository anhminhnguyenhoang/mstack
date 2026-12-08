---
name: no-prose
description: "Audits agent-facing prose, replaces enforceable rules with code, types, lints, or tests, and prunes the rest by blinded ablation. Use for /no-prose."
disable-model-invocation: true
---

# No prose

Use this skill only when the caller invokes `/no-prose`. If the caller names files or directories, limit the audit and edits to them. Otherwise, use the repository root.

## 1. Inventory and classify

List unstructured agent-facing files in scope, including `AGENTS.md`, `CLAUDE.md`, `.cursor/rules/**`, `.cursor/skills/**`, and architecture or spec docs. For a multi-file audit, record each file's byte count and the total before and after edits.

Classify each claim: already enforced, mechanically enforceable, or dependent on judgment. If the caller asks only to audit, report the findings and stop before editing. Point to Step 3 for surviving prose.

## 2. Enforce first and delete duplicates

Read [Encode lessons in structure](../principle-encode-lessons-in-structure/SKILL.md) before testing any prose removal.

1. Delete claims that restate verified code, types, package scripts, or checks.
2. Replace other mechanically enforceable claims with code, types, typed APIs, lints that name the fix, or tests. Verify each new check fails on a real violation. Then delete the replaced prose. Do not keep a copy next to the check.
3. Keep operational, runtime, security, risk, and policy guardrails until a verified replacement enforces them. Inspect the replacement. Do not remove a guardrail based on a sketch. If a necessary edit is outside the caller's scope, keep the rule and report why.
4. Keep always-on root files such as `AGENTS.md` and `CLAUDE.md` short. Put task-specific judgment in on-demand skills or path-scoped rules when those files are in scope.

If no prose survives, stop. For a single short file, also stop if only concise guardrails that checks cannot enforce survive. Keep the reply short. Do not add an ablation section or a byte-count summary.

If the caller limits the audit to enforcement and cleanup, report the edits. Point to Step 3 for surviving prose without running it.

## 3. Test surviving prose by blinded ablation

Use the [Eval playbook](../ateam-mode/playbooks/eval.md) in `/ateam-mode` for blinding and grading.

1. Pick 1 or 2 representative tasks from the repository. Give each task objective criteria and automated probe or stress tests.
2. Preregister the prune rule. For example, keep the larger text set only if its median beats the smaller set by at least 2 points and no probe regresses.
3. Run 3 fresh, isolated replicates per condition for each task. Use clean snapshots from commits that differ only in the in-scope prose under test. Keep protected guardrails unchanged in every condition. Within scope:
   - Condition A keeps all current instructions and skills.
   - Condition B keeps only domain instructions and protected guardrails.
   - Condition C keeps only minimal root instructions and protected guardrails. Remove all other skills and docs in scope.
4. Audit every transcript. Distinguish files the agent opened from paths or contents supplied in the prompt. Flag any reads of another condition's Git history, sibling branches, or other runs.
5. Grade blinded diffs and built artifacts. Strip branch names, commit SHAs, and agent notes before grading. Run the automated probes first. Use a separate blinded judge from another vendor for subjective scores. Swap pair order per the Eval playbook.

## 4. Report, prune, and encode failures

1. Report medians, replicate spreads, probe pass rates, and byte counts before and after for all three conditions.
2. List the docs and skills no agent opened. Report any blinding defects and where extra prose helped or hurt.
3. Delete prose that fails the preregistered rule. Keep protected guardrails and prose with inconclusive results.
4. Encode recurring failures as tests, types, or lints when they can be checked in scope. Report any that cannot.
