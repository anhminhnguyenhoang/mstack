### Eval

**You own the experiment design. Plan, blind, run, synthesize.**

Skip a full eval for mechanical fixes that deterministic checks can verify. Use only the controls that can change the promotion decision.

**Non-negotiables for blinding:**

- No `eval`, `test`, `judge`, `experiment`, `rubric`, `score`, `compare`, `benchmark`, `candidate`, or `arena` in any directory, file, or prompt the candidate sees.
- The candidate prompt looks like an organic user request. State the goal, not the meta.
- No chain-eliciting cues. Don't ask the candidate to list which skills, principles, or files they applied. Ask for design notes generally and grade chain-following from code shape, not self-report.
- Sanitize directory and slug names. Use project-shaped names a user might pick.
- When a folder holds held-out or oracle files, the delegate brief lists each allowed file by its exact full path. The brief forbids `ls`, globs, `wc`, `find`, and any other listing of that folder. A listing leaks the held-out names.
- Don't tell the candidate other candidates exist.
- The judge can know it's judging but sees outputs by sanitized label only, never by model name.
- When comparing two variants, one judge scores both sets together on one scale without knowing which variant produced each output. For pairwise judging, swap the order in a second blind pass. Count preference reversals as ties. Check whether preferences track length without an improvement on the rubric.

**Steps:**

1. **Frame and preregister.** Before running, fix the variants, tasks, checks, exclusion rule, and promotion threshold. Pair the changed variant with an unmodified control on the same task and model. If the change could trigger on unrelated work or add needless steps, include a negative-control task where behavior should stay the same. For multi-part changes, test a minimal subset or remove one part at a time to see what the full change needs. Define deterministic behavioral checks first. If judgment is needed, write 3 to 6 concrete rubric criteria for the subjective parts. Keep the checks and rubric from candidates.
2. **Set up sanitized environments.** Give each candidate a clean, isolated working directory with its assigned instructions and the context the task would normally have. Keep sibling variants, shared Git history, and other runs out of reach.
3. **Author organic prompts.** Use words a user would type. Do not reveal what you measure. Run the baseline once before scaling up to check that the task is neither too easy nor too hard to distinguish the variants.
4. **Run parallel candidates.** Use the [Arena skill](../../arena/SKILL.md) for model routing and Phase B for dispatch. Use the same prompt, model, and reasoning level across arms for each task and model pair. If run-to-run variation could change the verdict, run at least 2 independent trials per arm for that pair. Report the spread or how many trials passed. Call differences within that variation inconclusive.
5. **Run deterministic checks first.** If the checks decide the outcome, skip the judge. Otherwise use the Arena skill's Phase C routing to pick one blinded judge from a vendor other than the parent's. Give the judge the outputs under sanitized labels and the subjective rubric. If no eligible judge can run, report the gap and mark the judge-dependent results inconclusive.
6. **Audit adherence and contamination from transcripts.** Read each candidate's local transcript under the active workspace's `agent-transcripts/` directory (the system prompt names this path). Do not glob across `~/.cursor/projects/*/`. That crosses workspace boundaries and reads private chats from unrelated projects. Confirm which files each candidate actually opened. Check that the treatment read the changed instructions where expected and that no run read a sibling variant, shared Git history, or another run's files. Grade chain-following from actual reads and output, never from self-report. Apply the preregistered exclusion rule. If any run drops out or deviates from its assignment, report results across all assigned runs before reporting any subset.
7. **Read every candidate output yourself.** If you used a judge, compare your assessment with its verdict. Investigate disagreements before recommending a result. For prose or judgment that the operator needs to assess, include blinded output pairs from the baseline and the variant.

**Reply:** variant under test, checks and rubric, per-candidate notes, judge's verdict if run, blinded pairs when prose or judgment matters, your synthesis, and whether to promote, trim, or reject the variant.
