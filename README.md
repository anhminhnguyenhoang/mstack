# mstack

mstack is a Cursor plugin for AMD GPU kernel development and Jira-ticket-driven work. It targets aiter, FlyDSL, Triton, and HIP/MFMA kernels on MI300X (gfx942) and MI355X (gfx950).

It is a fork of [pstack](https://github.com/cursor/plugins/tree/main/pstack) (see [Upstream](#upstream)). It keeps pstack's process: go deep first, write less code, verify against the real artifact. It adds the kernel domain and a ticket lifecycle.

**mstack ends in a deliverable, not always a PR.** A ticket can end in a PR, a Jira comment draft, or both. A human approves every Jira post.

**mstack routes kernel work through skill functions.** A playbook names a skill function, such as `lever.menu` or `isa.diff`. One file, [`skill-functions.md`](./skills/ateam-mode/references/skill-functions.md), binds each skill function to the matching skill in your skills dir, the `skills` resource. `python3 scripts/check.py` checks that file against the installed skills.

## install

```bash
/add-plugin mstack
```

the plugin ships hooks ([`hooks/hooks.json`](./hooks/hooks.json)). the `sessionStart` hook syncs the skills that the `pr.review` and `pr.validate` skill functions bind to. it syncs each one to the latest `origin` of its repo. it runs in the background, so a session never waits on it. the `beforeSubmitPrompt` hook acts on the first prompt of a chat only. when an earlier chat in the workspace opened with a near-identical prompt, it names those chats and suggests `/recall` or `/ketchup`, so the agent can load that state instead of re-deriving it. it never blocks a prompt. the rule lives in `scripts/repeat-prompt.py`. the `stop` hook acts only in a chat that froze a hillclimb harness with `scripts/climb-gate.py freeze`. it sends the turn back to the agent, at most 3 times in a row, in five cases: a frozen file changed in a worktree of the climb, a lock with no baseline record, B moved off the SHA recorded at freeze, a bench artifact at the current best that names another `base_sha`, and a current best with no bench artifact that has correctness passed at its HEAD. the current best is S\* (the best lever subset) once it is registered, and B (the baseline commit) before that. `climb-gate.py pause` lets one stop pass past the last case only, and it takes a reason.

## get started

two steps:

1. run [`/setup-mstack`](./skills/setup-mstack/SKILL.md), pick a reasoning budget, and choose which models you want. it then maps this machine (gpu hosts, your containers, PR tool, jira sites, gpu lock) into `~/.cursor/mstack/env.md`. it also looks up your local resources and optional modules by what they contain, and asks only for what it did not find. see [local resources and optional modules](#local-resources-and-optional-modules).
2. use [`/ateam-mode`](./skills/ateam-mode/SKILL.md) whenever you're doing anything that requires rigor.

new here? the [mstack guide](./docs/guide/README.md) walks you through a first real task, from setup and prompting through verification and overnight runs. stuck, or unsure which skill fits? ask [`/ateam-help`](./skills/ateam-help/SKILL.md).

that's it. the other skills are situational; the mode skill uses them for you as needed. out of the box the mode splits work by model strength. code delegates (feature, refactoring, bug fix, perf, hillclimb) go to sonnet 5.5, while the hardest changes, prose, and judgment go to opus 5.5. each list role defaults to two entries, opus 5.5 and sonnet 5.5. [`/setup-mstack`](./skills/setup-mstack/SKILL.md) changes any of it.

## local resources and optional modules

setup looks first and asks second. it finds each thing by what it contains, never by its name or location. it asks only when it finds nothing, finds several, or cannot verify what it found.

```
/setup-mstack env
   │
   ▼
read-only search of your home  (bounded depth, time limit, no .git internals)
   │
   ├── one match ────────► recorded, listed in the report
   ├── several matches ──► asks which one
   ├── no match ─────────► required: asks     optional: asks once, may skip
   └── check fails ──────► shows the failing test, asks again
   │
   ▼
~/.cursor/mstack/env.md   (outside the plugin, an update never overwrites it)
```

| resource | what it enables | required | how setup finds it | without it |
|---|---|---|---|---|
| `repos` | gpu runs, worktrees, prs, sha records | for a gpu run, a worktree, or a pr | a git checkout whose remote url ends in `ROCm/aiter`, `ROCm/FlyDSL`, or `triton-lang/triton`. several checkouts of one repo: it asks which | gpu runs and prs stop |
| `skills` | every skill function. the domain skills dir | for a skill function | `$MSTACK_SKILLS_DIR`, else a folder that cursor loads user skills from and that holds `*/SKILL.md` with valid frontmatter. if several folders qualify, the one that resolves the most skill function bindings. link each skill from its repo so it stays current | skill functions stop |
| `tickets` | ticket folders for jira work | for ticket work | folders that hold `ticket-raw.md`, `ticket-description.md`, or `ticket-description.txt`. the root is their common parent | ticket work stops |
| `refs` | cited peaks, rooflines, numerics | no | markdown in your repos' docs, outside the kb, that covers peaks, roofline, or numerics. setup proposes the topics | peaks come from public sources |
| `kb` | cited notes, and `kb.capture` for lessons. any name, any layout | no | a directory whose root index links to subfolders that have their own index files, with notes that carry `name` and `description` frontmatter. setup maps its folders to roles, and asks only about a role it cannot match | no cited notes, no `kb.capture` |
| `wavescope` | the trace annotation loop. an independent checkout with a node cli | no | a checkout whose remote url ends in `/WaveScope`, or a directory that holds `src/cli/att.js`, and the cli runs | trace findings go in the reply or the ticket folder |
| `tla2tools` | the statechart model check of a stateful design before a run. the tla2tools jar | no | a `.jar` file whose listing contains `tlc2/TLC.class` | protocol changes are timed without a model check |

the knowledge base, wavescope, and the tla2tools jar are independent, optional modules. mstack works without them.

if setup missed one, answer its question with a path, or rerun `/setup-mstack env`. for the skills dir, you can also set `$MSTACK_SKILLS_DIR`. the report at the end lists every resource, its value, and how it was identified, so you can correct any of them.

pushing works over ssh or https with the credentials you already have. setup reads each repo's remote scheme, tests it read-only, and never changes a remote or stores a token.

## usage

use [`/ateam-mode`](./skills/ateam-mode/SKILL.md) at the start of a task. it reads your request, picks from a set of playbooks, and runs the other skills as the steps need them.

### just use [`/ateam-mode`](./skills/ateam-mode/SKILL.md)

this skill is the main shortcut. i use it whenever i need the agent to do rigorous engineering work. it comes with twenty-six playbooks:

```
/ateam-mode this flydsl kernel returns nan at T=4096 on gfx950. repro first, then fix and
verify.
```

```
/ateam-mode i'm going to bed. land the stack even if ci flakes. i want everything merged by
morning.
```

<details>
<summary>the twenty-six playbooks</summary>

| playbook | for |
|---|---|
| [investigation](./skills/ateam-mode/playbooks/investigation.md) | a read-only question. how does x work, why was y built this way, are we sure. |
| [bug fix](./skills/ateam-mode/playbooks/bug-fix.md) | reproduce a defect, root-cause it, and fix with runtime evidence. |
| [perf](./skills/ateam-mode/playbooks/perf-issue.md) | trace a measured slowness and improve it against a baseline. |
| [kernel hillclimb](./skills/ateam-mode/playbooks/kernel-hillclimb.md) | sustained improvement of one metric against a target, mostly a gpu kernel: correctness-gated harness, isa resource pre-check before any benchmark, benchmarks queued on one locked gpu, levers named from the `lever.menu` skill function, one commit per accepted win. other metrics use its non-kernel section. |
| [bound probe](./skills/ateam-mode/playbooks/bound-probe.md) | before a redesign, measure the ceiling cheaply (analytic bound, copy roofline, remove-one-piece diagnostic, staged copy, in-model share) and decide go, no-go, or re-target. a probe proves a ceiling, never a speedup. |
| [repro audit](./skills/ateam-mode/playbooks/repro-audit.md) | verify someone else's claim, number, or bug report on the real gpu: pin the environment, reproduce as stated, vary one axis, and give each claim a verdict. |
| [runtime forensics](./skills/ateam-mode/playbooks/runtime-forensics.md) | diagnose a live symptom (a hang, wrong results, nan, a slowdown, a gpu stuck busy, or a host-side leak) from instrumentation. |
| [trace forensics](./skills/ateam-mode/playbooks/trace-forensics.md) | diagnose a captured profiling artifact (an att trace, rocprofv3 output, isa or ir dumps, or a host-side profile). |
| [feature](./skills/ateam-mode/playbooks/feature.md) | new or changed behavior, built from a named data shape. |
| [refactoring](./skills/ateam-mode/playbooks/refactoring.md) | a behavior-preserving change to structure or shape. |
| [prototype](./skills/ateam-mode/playbooks/prototype.md) | a throwaway sketch to make a design or behavioral decision cheaply, or to settle an empirical fork by observing it. |
| [authoring a skill](./skills/ateam-mode/playbooks/authoring-a-skill.md) | writing or editing a SKILL.md. |
| [eval](./skills/ateam-mode/playbooks/eval.md) | test how a skill or prompt change affects agent behavior, blinded. |
| [pr review](./skills/ateam-mode/playbooks/pr-review.md) | advisory review of an aiter, flydsl, or triton pr: one rule set and its gates run in the pr's own repo, gpu base-vs-head evidence, the repo's conventions, a review group on several models, and a draft you approve before it posts with line comments. |
| [babysit](./skills/ateam-mode/playbooks/babysit.md) | drive a pr or a stack to merge-ready: conflicts, review threads, ci. |
| [shipping](./skills/ateam-mode/playbooks/shipping.md) | independently verify a green stack, then land the contiguous verified run bottom-up through the resolved PR tool. |
| [autonomous run](./skills/ateam-mode/playbooks/autonomous-run.md) | drive a long task to completion without stopping. |
| [autopilot-full](./skills/ateam-mode/playbooks/autopilot-full.md) | run independent prs to merged with one owner per pr and a root fan-out verdict on each round, from the code-ready head on. |
| [autopilot-stack](./skills/ateam-mode/playbooks/autopilot-stack.md) | autopilot-full without the merge. build and verify prs for the operator to review and land, stacking a pr only on a pr it builds on. |
| [session pickup](./skills/ateam-mode/playbooks/session-pickup.md) | resume or take over a prior agent's in-flight work. |
| [pause safely](./skills/ateam-mode/playbooks/pause-safely.md) | suspend in-flight work cleanly so it can be resumed later. |
| [multi-phase plan](./skills/ateam-mode/playbooks/multi-phase-plan.md) | work that spans phases or stacked PRs. |
| [worktree cleanup](./skills/ateam-mode/playbooks/worktree-cleanup.md) | reclaim disk by pruning merged or abandoned worktrees, safety-gated. |
| [ticket](./skills/ateam-mode/playbooks/ticket.md) | work that starts from a jira key. loads the ticket into its ticket folder with `/ticket-init`, sets a checkable predicate, routes to the matching playbook, and ends in deliver. |
| [deliver](./skills/ateam-mode/playbooks/deliver.md) | classify the output as code, finding, or both. code goes to opening a pr. a finding becomes a jira comment draft the human approves. invoked at the end of every other playbook. |
| [opening a pr](./skills/ateam-mode/playbooks/opening-a-pr.md) | open a draft pr from small ordered commits with a conventional commits title and a briefing-style body. invoked by deliver for code output. |

</details>



when invoked it:

1. matches your task to a [playbook](./skills/ateam-mode/playbooks/) and opens a todo list whose first items are its steps, copied in verbatim.
2. routes to the other skills as the steps fire.
3. writes replies diagram-first in short asd-ste100-lite sentences, with a one-line number, unit, and run count for each measurement, and an html page when a diagram alone is not enough.

the full rules and playbooks live in [`skills/ateam-mode/SKILL.md`](./skills/ateam-mode/SKILL.md).

to keep [`/ateam-mode`](./skills/ateam-mode/SKILL.md) on across turns, pick it from the `/` menu and press option+enter (mac) or alt+enter (windows) instead of enter. that makes it a [custom mode](https://cursor.com/docs/skills), which cursor offers in the agents window and the cli. it stays in context every turn, applies itself when a playbook matches or the task needs rigor, and does nothing otherwise. plain enter attaches it to one message only. say so to opt out, or exit the mode to turn it off.

[`/ateam-mode`](./skills/ateam-mode/SKILL.md) works well with cursor's `/loop` command. cursor can then work for many hours without sacrificing rigor.

## skills

[`/ateam-mode`](./skills/ateam-mode/SKILL.md) runs most of these for you when a step needs them (`how`, `why`, `architect`, `arena`, `interrogate`, `unslop`, `no-comments`, `technical-writing`, `tdd`, and the principles). the table below is for when you want one directly:

```
/how does aiter pick between the hip and triton kernels for this gemm? where does the M threshold live?
```

```
/interrogate review this branch.
```

<details>
<summary>all skills</summary>

| skill | use it when |
|---|---|
| [`/ateam-mode`](./skills/ateam-mode/SKILL.md) | default entry point for any non-trivial task. |
| [`/ateam-help`](./skills/ateam-help/SKILL.md) | you're new to mstack, or unsure which skill, playbook, or principle fits. finds out what you're trying to do, answers that part, and hands you a prompt to type. runs only when you type `/ateam-help`. |
| [`/ticket-init`](./skills/ticket-init/SKILL.md) | you start from a jira key. writes `ticket-raw.md` in the ticket folder, a brief of at most 150 words, and an acceptance predicate. |
| [`/verify-gpu-kernel`](./skills/verify-gpu-kernel/SKILL.md) | you need to run, reproduce, or benchmark a kernel on the real gpu. resolves the host and container, locks one idle gpu, runs the op_test, and writes a json artifact into the ticket folder. |
| [`/how`](./skills/how/SKILL.md) | you want a walkthrough of how a subsystem works. |
| [`/why`](./skills/why/SKILL.md) | you want to know why something was built this way. queries its sources in parallel: source control and prs (github), issue tracker (jira), long-form docs (confluence), chat (slack), code history, and incidents. |
| [`/recall`](./skills/recall/SKILL.md) | you're starting or resuming work and want your recent context on a topic rebuilt from your own chat history and the shared record, handed back as a tight current-state brief. |
| [`/ketchup`](./skills/ketchup/SKILL.md) | you want everything in this chat since your last message, in plain words, with an executive summary for each action item so you can make the call. |
| [`/in-your-own-words`](./skills/in-your-own-words/SKILL.md) | you want the agent to play back your goal and the problem before it starts. runs only when you type `/in-your-own-words`. |
| [`/sharpen`](./skills/sharpen/SKILL.md) | you want a prompt made deeper, not bigger, before you send it: what a top professional would do that you didn't ask for, the raw material they'd start from, their methods and tools, and an outside check that the result is right. hands back the rewritten prompt and leaves your choices open. doesn't do the task. runs only when you type `/sharpen`. |
| [`/reframe`](./skills/reframe/SKILL.md) | you can't name what you're building, so you can't ask an agent for it clearly. starts from your files and your own words. if they could describe more than one problem, it lists the two or three it could be, with the sign that tells each apart, and picks the likeliest. then it gives 8 to 12 expert terms ranked by how much they'd change what you build, each tied to the part of your description it names and to a real project whose link it checked. borrows terms from 2 or 3 neighboring fields that solved the same problem under other names, says where each analogy breaks, then rewrites your description with the new words. runs only when you type `/reframe`. |
| [`/blast-radius`](./skills/blast-radius/SKILL.md) | you have a small-looking change and want to know what else it could break, with the one fact it's safe because of proven by running code, not asserted. |
| [`/architect`](./skills/architect/SKILL.md) | you're about to write code that crosses a function boundary and want the caller's usage, types, and module shape settled first. |
| [`/arena`](./skills/arena/SKILL.md) | you want N parallel attempts at the same thing, then to grab the best parts of each. |
| [`/interrogate`](./skills/interrogate/SKILL.md) | you have a diff and want different models to try to break it, keeping only findings a run proves. |
| [`/setup-mstack`](./skills/setup-mstack/SKILL.md) | you want to pick which models mstack uses per role, or map this machine for kernel work. `/setup-mstack models` writes the model rule. `/setup-mstack env` writes `~/.cursor/mstack/env.md`. |
| [`/reflect`](./skills/reflect/SKILL.md) | a long task landed and you want the recipe captured as a skill edit. |
| [`/correct`](./skills/correct/SKILL.md) | you keep correcting agents for the same mistakes. mines history for mistake classes, fixes each at the highest level that works (architecture, then types, lint, and ci, then tests, with docs last), and keeps a table pairing each rule with what enforces it. |
| [`/statechart`](./skills/statechart/SKILL.md) | you need to check a stateful design before you build, run, or time a change to it: a sync protocol (barriers, lds buffers, flags, a lock), an iterative loop and its stop rule, a hand-off between workers, or an item lifecycle. checks a tla+ model and draws each bad path as a mermaid statechart. |
| [`/teach`](./skills/teach/SKILL.md) | you want to understand a kernel or a kernel change: data flow, tiling, pipeline waits, and what the numbers mean. runs how + why, diagrams first, optional HTML page. |
| [`/tdd`](./skills/tdd/SKILL.md) | you're fixing a bug and there's a cheap local test path. write the failing test first, then the fix. |
| [`/benchmark-checklist`](./skills/benchmark-checklist/SKILL.md) | you ran a benchmark or measured a speedup or regression. vets the number (limiter, tuning, errors, repeat runs, end-to-end relevance) before you report or act on it. |
| [`/no-comments`](./skills/no-comments/SKILL.md) | strip comments before review; spawns Comment Sicko, fixes accepted findings, offers encodings for claimed constraints. |
| [`/no-prose`](./skills/no-prose/SKILL.md) | you want to audit agent-facing markdown. replaces enforceable rules with code or checks and tests the value of remaining prose by blinded ablation. runs only when you type `/no-prose`. |
| [`/figure-it-out`](./skills/figure-it-out/SKILL.md) | no bundled playbook fits. designs a rigorous, auditable playbook for the task. |
| [`/show-me-your-work`](./skills/show-me-your-work/SKILL.md) | you want a reviewable decision trail. logs decisions to a tsv you can commit. |
| [`/create-verification-skill`](./skills/create-verification-skill/SKILL.md) | a kernel library has no scripted way to prove its ops. generates a repo-local verify skill with one feature file per op family for correctness, perf, and ISA resources. |
| [`/maintain-verification-skill`](./skills/maintain-verification-skill/SKILL.md) | the verify map of a kernel library may be stale. detects op test, tolerance, arch gate, and harness drift, re-proves each feature on one locked GPU, and reports drift per op family. |
| [`/unslop`](./skills/unslop/SKILL.md) | you're cleaning up writing. removes AI tells. |
| [`/bro`](./skills/bro/SKILL.md) | you want the last message restated without kernel or ROCm jargon (VGPR, LDS, MFMA, occupancy, spills). |
| [`/explain`](./skills/explain/SKILL.md) | you want a quoted line, term, or number explained, or a kernel, design, optimization, lever, idea, or concept. runs only when you type `/explain`. |
| [`/technical-writing`](./skills/technical-writing/SKILL.md) | layered doc standard (Diátaxis + Google developer style + STE + Global English) for docs, RFCs, readmes, PR descriptions, commit messages. |
| [`/pstack-updates`](./skills/pstack-updates/SKILL.md) | you want to know what changed upstream in pstack since mstack last reviewed it, and which changes touch the skills mstack ships. lists the new commits, and recommends port, adapt, or skip for each. |

</details>



### examples

mostly i type [`/ateam-mode`](./skills/ateam-mode/SKILL.md) at the start of a task and let it route to a playbook. the other skills fire as the steps need them. a few i reach for directly.


<details>
<summary>all the examples</summary>

```
bug fix:           /ateam-mode this flydsl kernel returns nan at T=4096 on gfx950. repro first,
                   then fix and verify.
perf:              /ateam-mode close the 1.4x gap to the triton reference for this gemm on
                   gfx950. run a counter pass and tell me what limits it.
feature:           /ateam-mode add an fp8 path to this aiter op behind a dtype flag. verify it
                   against the torch reference on a locked gpu.
prototype:         /ateam-mode build two prototypes of the lds layout for this kernel so we can
                   compare. spawn an agent for each.
multi-phase:       /ateam-mode open source these skills as a plugin. nothing internal leaks, work
                   in a temp dir, show me the dependency graph first.
overnight run:     /ateam-mode i'm going to bed. get the stack green even if ci flakes. i want
                   every pr verified and ready for my review by morning.
pr review:         /ateam-mode review ROCm/aiter#123. draft it, i'll approve before it posts.
babysit:           /ateam-mode check on pr 123. anything outstanding?
figure it out:     /ateam-mode i'm stepping away. migrate every op test from the old timing helper
                   to run_perftest, keeping the reported numbers identical. i want to trust it
                   was done right when i'm back.
how:               /how does aiter pick between the hip and triton kernels for this gemm? where
                   does the M threshold live?
why:               /why does this dispatch threshold route M<=64 to the hip kernel?
architect:         design the shape dispatch for this kernel family so it never routes a shape to
                   a slower path. /architect this first.
bound probe:       /ateam-mode bound the ceiling of a fused redesign before we build it.
repro audit:       /ateam-mode reproduce the numbers claimed in this pr.
ticket:            /ateam-mode resume PROJ-123.
trace:             /ateam-mode here is an att trace of the slow kernel. where does the time go?
refactor:          /ateam-mode clean up this aiter kernel without changing its isa.
arena:             /arena take my prompt to the arena verbatim. i want to compare their proposals
                   with yours.
fan-out:           /ateam-mode check every kernel under aiter/ops/flydsl/ with the isa.diff skill function.
                   one worker per kernel. one report.
interrogate:       /interrogate review this branch.
tdd:               /tdd implement
unslop:            can we unslop and tighten the new changes?
reflect:           /reflect that took too long. capture what we learned so the next run doesn't
                   repeat it.
correct:           /correct
no-prose:          /no-prose <dir or repo>
show-me-your-work: /show-me-your-work keep a decision trail i can review when i'm back.
help:              /ateam-help which skill should i use to review this branch?
```

</details>

## the `ateam-agent` and Comment Sicko subagents

[`/ateam-mode`](./skills/ateam-mode/SKILL.md) runs in the chat that receives it. that chat owns the playbook, the todo list, and every subagent spawn.

mstack also ships [`subagent_type: "ateam-agent"`](./agents/ateam-agent.md) as the wrapper for delegates spawned during a run. it reads `ateam-mode` in full, including its inline principles index, before doing any work. substituting `generalPurpose` skips that read and drifts. do not spawn `ateam-agent` to run the playbook itself.

[`/ateam-mode`](./skills/ateam-mode/SKILL.md) and [`subagent_type: "ateam-agent"`](./agents/ateam-agent.md) route through the same wrapper.

mstack also ships [Comment Sicko](./agents/comment-sicko.md), a read-only comment reviewer available as `subagent_type: "comment-sicko"`. usually invoke it through [`/no-comments`](./skills/no-comments/SKILL.md), not directly.

## principles

twenty short skills, one principle each. `ateam-mode` indexes them inline and reads that index at task start. the standalone files are there so other skills can reference a principle by name, and so the index can point at the full rule for each.

<details>
<summary>all twenty principles</summary>

| principle | group | rule |
|---|---|---|
| [redesign-from-first-principles](./skills/principle-redesign-from-first-principles/SKILL.md) | core | Redesign as if the requirement had been a foundational assumption from day one, instead of bolting it on. Pick core types, data structures, and scaffold before logic. |
| [attack-the-premise](./skills/principle-attack-the-premise/SKILL.md) | core | Apply when two or more fixes that share one premise have failed the same gate. Write the premise down and test it directly before you write another fix that assumes it. |
| [subtract-before-you-add](./skills/principle-subtract-before-you-add/SKILL.md) | core | Remove dead weight, redundant validators, and stub references first. Make the smallest change that solves the problem. |
| [minimize-reader-load](./skills/principle-minimize-reader-load/SKILL.md) | core | Count layers between question and answer, and hidden state in the reader's head; collapse one-caller wrappers and shrink mutable scope. |
| [exhaust-the-design-space](./skills/principle-exhaust-the-design-space/SKILL.md) | core | Build 2-3 competing prototypes and compare side by side before committing. |
| [build-the-lever](./skills/principle-build-the-lever/SKILL.md) | core | Apply to any non-trivial work, not just bulk work: edits, migrations, analyses, checks. Build the tool that does it or proves it (codemod, script, generator, or a skill your subagents follow) instead of working by hand. The tool is the artifact a reviewer can rerun. |
| [model-the-domain](./skills/principle-model-the-domain/SKILL.md) | architecture | Encode the domain in a structure instead of scattered conditionals. |
| [migrate-callers-then-delete-legacy-apis](./skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md) | architecture | Migrate callers and delete the old API in the same wave instead of preserving compatibility layers. |
| [separate-before-serializing-shared-state](./skills/principle-separate-before-serializing-shared-state/SKILL.md) | architecture | Eliminate the sharing first; serialize structurally only when one shared writer is a real invariant. |
| [prove-it-works](./skills/principle-prove-it-works/SKILL.md) | verification | Apply after completing a task, before declaring done. Verify against the real artifact (run the feature, read the actual value, inspect the diff), not a proxy, self-report, or 'it compiles.'. |
| [fix-root-causes](./skills/principle-fix-root-causes/SKILL.md) | verification | Trace each symptom back to the first place the system went wrong and fix it there. A guard is a fix only when the state it handles is legitimate. |
| [sequence-verifiable-units](./skills/principle-sequence-verifiable-units/SKILL.md) | verification | Apply to multi-step work (sweeps, migrations, runs of similar edits) and to how you stack commits and PRs. Break work into small units that each end in a verifiable state, check each before the next, and order delivery so the sequence proves itself to a reviewer. |
| [test-behavior-not-implementation](./skills/principle-test-behavior-not-implementation/SKILL.md) | verification | Apply when you write, change, or keep a test. Assert what the code's users can observe, so the test fails when that behavior breaks and keeps passing when only the internals change. |
| [explain-the-number](./skills/principle-explain-the-number/SKILL.md) | verification | Apply before you trust, report, or act on a number you measured: a speedup, a regression, a throughput, a latency, or an eval result. Find what limits it, state a GPU kernel number as a percent of peak with the peak's source, and rule out that it measured something other than the work you think. |
| [prove-it-reached-codegen](./skills/principle-prove-it-reached-codegen/SKILL.md) | verification | Apply when you change a compile hint, flag, attribute, or kernel structure and want credit for a result. A knob is real only if the ISA or IR changed. |
| [correctness-before-speed](./skills/principle-correctness-before-speed/SKILL.md) | verification | Apply before you time, report, or keep any kernel change. A perf number counts only after an allclose check and a NaN count pass on the same run. |
| [guard-the-context-window](./skills/principle-guard-the-context-window/SKILL.md) | delegation | Route bulk to subagents; keep summaries in the main thread, not raw payloads. |
| [encode-lessons-in-structure](./skills/principle-encode-lessons-in-structure/SKILL.md) | meta | Encode the rule as a lint, metadata flag, runtime check, or script instead of more text. |

</details>

## pr review caveats

- **pr review needs `gh` 2.24 or later, signed in.** the review's fetch step reads the pr through `gh`, and git or the github mcp cannot replace it in a script. a distro package can be too old (ubuntu 22.04 ships 2.4.0), so install a [release binary](https://github.com/cli/cli/releases) if needed. sign in with `gh auth login`, or set `GH_TOKEN` to a token that can read pull requests. if you want mstack to post reviews, the token needs write access to pull requests too.
- **nda model names are optional.** before a review posts, `scripts/post-review.py` blocks local paths and internal ticket keys. it can also block nda model names, but mstack ships no list, because a list in this repo would leak the names. to add one, prompt your agent: "add these model names to `~/.cursor/mstack/leak-patterns.txt`, one case-insensitive regex per line." the file stays on your machine, and a plugin update never overwrites it.
- **the review-group steps need local cursor transcripts.** `scripts/review-group-gate.py` reads each reviewer's reply from its own subagent transcript under the workspace's `agent-transcripts/` directory, so a pr review runs in a local chat, not a cloud agent.
- **the merge gate depends on the review skill's layout.** the gate re-runs the bash block under that skill's `## Step 8` heading. if upstream changes the layout of that section, the gate fails closed and reviews stop until you update mstack.
- **triton is not fully compatible yet.** a triton pr gets the same rule set, gates, review group, and conventions check as aiter and flydsl, in a snapshot of your triton checkout. two gaps remain:
  - the skill bound to the `pr.validate` skill function does not recognize triton's repo layout, so the gpu base-vs-head check always reports `INCONCLUSIVE`. runtime evidence comes from the pr's own tests through the `bench.run` skill function, and this evidence is advisory.
  - the review rules come from aiter's review history. the triton rule families target triton kernels (`tl.load` masks, launch configs, accumulator precision). they do not target the compiler's c++ and mlir passes, and those passes get only the generic rules.

## not shipped here

a few things `ateam-mode` references but doesn't bundle:

- the kernel skills bound to its skill functions (listed in [`skill-functions.md`](./skills/ateam-mode/references/skill-functions.md)) live in your skills dir (the `skills` resource), not in this plugin. `python3 scripts/check.py` checks that each one resolves. it reads the dir from `$MSTACK_SKILLS_DIR`, else from the skills table of `~/.cursor/mstack/env.md`, and skips the check with a note when neither is set. `--no-skills` skips it on purpose.
- [ponytail](https://github.com/DietrichGebert/ponytail) is optional and separate. when you install it and it is on, `ateam-mode` passes its level to each code delegate, since a cursor subagent does not receive it from the hook. ponytail cuts code, never a playbook step or a verification gate. `/ponytail off` turns it off for mstack too.
- `/create-skill` is a cursor built-in. cursor also ships a built-in `/babysit`; inside `ateam-mode`, the [babysit playbook](./skills/ateam-mode/playbooks/babysit.md) supersedes it for pr-status requests.

## why are there no planning skills?

cursor already has a plan mode, and it works with mstack. but personally, i don't believe in planning. the best spec is code. if you do want to make a plan, [`/ateam-mode`](./skills/ateam-mode/SKILL.md) covers it, but it's not a default.

## make it yours

`ateam-mode` is one engineer's style. you may not want exactly that.

models are configurable. type [`/setup-mstack`](./skills/setup-mstack/SKILL.md). it detects the models you have access to and writes a small always-applied rule mapping each role (code, judgment, the list roles) to a model. every skill reads it and falls back to sensible defaults when the rule is absent, so you override only what you want.

when a default changes, run `/setup-mstack` again. the rule's `# defaults: N` line tells it which values are old defaults, so it replaces those and keeps the roles you chose.

## Upstream

mstack is a fork of [pstack](https://github.com/cursor/plugins/tree/main/pstack) 0.15.20 by poteto (Lauren Tan), MIT licensed. The pristine import is commit `1491916`. [`LICENSE`](./LICENSE) keeps the upstream copyright notice.

To list what upstream changed since the last review, run `python3 scripts/pstack-updates.py`. Port the changes you want by hand. [`UPSTREAM.md`](./UPSTREAM.md) holds the reviewed commit, each decision, and the [name map](./UPSTREAM.md#name-map) from upstream names to mstack names.

## license

MIT
