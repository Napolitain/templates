# Repository Instructions

This repository collects nine independent templates as Git submodules. Six are
language starters, two are frontend starters and one is for desktop apps.
Each template's `AGENTS.md` must remain self-contained because projects created
from that template do not inherit this parent repository.

## Collection Workflow

- Inspect `git status --short --branch` and `git submodule status` before editing.
  Initialize missing checkouts with `git submodule update --init --recursive`.
- Read the affected template's `AGENTS.md`, README, `prek.toml` and CI workflow.
  Run its commands from that template's root.
- Apply shared policy changes consistently across all nine `AGENTS.md` files,
  retaining language-specific commands and constraints. Keep each template usable
  independently; do not require files or tools from a sibling or parent checkout.
- For frontend work, ask the user about visual style, interaction, motion and scale.
  Both `template-front` and `template-svelte` support rich interfaces using SVG,
  animations, Canvas 2D and WebGL, including full-screen canvas rendering.
  Ask about performance budgets and agree on targets per project and device.
  Review the running page and screenshots from phone to ultrawide. Keep the
  guidance self-contained. Require Chromium and accessibility checks. Keep
  extra browsers, screenshot comparisons and performance measurements local
  and optional. Use distinct test ports for each project.
- Commit each changed template in its own repository first, then commit the
  corresponding parent gitlink updates with any collection documentation.
  Advance only the intended gitlinks. When publishing, make the referenced
  template commits available before publishing the parent commit.
- Each template keeps its own `docs/decisions.md`, `docs/architecture.html` and
  `docs/security.html`; follow its Project Records Policy. When the user decides
  something for all templates, record it in each one. Keep `docs/assets/` identical
  across templates; lint and format it in `template-svelte`.
- This collection has no aggregate build or test runner. Validate changed
  templates using their own gates. For collection documentation, verify links,
  commands, policy consistency and `git diff --check`.
- Keep `README.md` and agent instructions aligned with executable configuration.
  Do not claim hooks enforce a policy that is only documented.

## Vocabulary

In every reply, teach the user the standard terminology and domain-specific
vocabulary relevant to the task. When the user describes something informally,
give its accepted name so they can look it up and discuss it. At first use,
expand abbreviations and explain each term in plain language using the current
work as context. Distinguish project-specific names from widely used terms.

## Working Policy

Read `README.md`, the relevant source, build configuration, hooks and CI before
editing. Inspect the branch and worktree; preserve unrelated user changes and
keep the work focused on the requested outcome. Finish implementation,
verification and documentation together.

Prefer small, clear changes that fit the existing design. Keep entry points thin,
put reusable behavior in testable modules, and refactor excessive complexity
instead of suppressing checks. Do not weaken warnings, type checks, safety rules,
coverage thresholds or tests to make a change pass. Review every autofix,
especially fixes that can change behavior.

Use the latest stable compatible languages, runtimes, tools and dependencies when
selecting or upgrading them. Verify choices against current primary sources and
document compatibility constraints. Respect the existing pinned environment for
routine work; keep dependency upgrades intentional and include the relevant lock
files. Clarify consequential library choices or missing constraints with the user
before adopting them.

Usually prefer lower-level APIs, or ones low-level enough for the task: they tend to
be more powerful and flexible. At the start of each project, ask the user which level
of abstraction they want.

## Application Security Policy

For browser templates, review access to page data, devices and network services,
how input is rendered and where the Content Security Policy is set. Keep native
process restrictions confined to templates that control a host process.

Design applications and CLIs to give up unnecessary permissions by default.
Review which files, network connections, devices and subprocesses each feature
and dependency needs. Keep restrictions easy to extend, change or remove.
Apply them inside the executable as early as practical, before starting workers.
Importing a library must never restrict its caller.

For native Linux applications, enable Landlock by default and keep seccomp
opt-in. Prefer the project's language, direct Landlock syscalls and libseccomp
for filters. In Rust, use the Landlock maintainers' safe crate and check its ABI
support. Keep working protections if a layer is unavailable. Report status only
through opt-in diagnostics. Test allowed and denied operations and document
remaining access in `docs/security.html`. Restrictions limit the damage a
compromised dependency can do after setup. It can still access data and
permissions shared with the host process.

## Verification Policy

Use the repository's existing build, lint and test commands. Add meaningful
regression tests for bug fixes and cover new behavior, boundaries and failure
paths. Prefer observable behavior over tests that duplicate implementation.
Use the existing property and mutation testing tools where they help validate
invariants or expose weak assertions.

Run focused checks while iterating. Before committing code, run the affected
template's pre-commit and pre-push gates and the relevant build, including the
release build when compilation, packaging or performance is affected. Review
autofixes and rerun affected checks after the final edit. Run configured manual
mutation checks when changing critical logic or assessing test quality.

For documentation-only changes, verify commands and paths against the actual
configuration, check formatting and links, and run hooks on the changed files.
Hooks configured to always run still apply. Do not add artificial tests or run
unrelated builds merely to validate prose. Changes to executable examples,
configuration or build instructions may require the corresponding commands.

All required checks must pass before committing. If a required check cannot run,
report the blocker and leave the affected work uncommitted unless the user
explicitly accepts that verification gap. Record exact commands, results and
limitations; distinguish static review, local tests, builds, CI and runtime proof.
Never report an unrun check as passing.

## Performance Policy

For frontends, follow each starter's web performance guide. Aim for 100/100 in
Lighthouse Performance, Accessibility, Best Practices and Search Engine
Optimization. Keep the audits optional. Check real interactions and animation
frame times separately. Keep native compiler guidance out of browser starters.

Treat performance as part of design, alongside correctness and maintainability.
Consider algorithmic cost, allocations, data layout, I/O, concurrency, dependency
weight and build cost. Prefer efficient supported options, but justify tradeoffs
with evidence and avoid speculative complexity.

Before optimization, establish the workload, baseline and success metric. Clarify
missing latency, throughput, memory, startup or resource constraints with the user
when they affect the approach. Profile to identify the bottleneck, then compare
baseline and candidate on representative inputs using the same toolchain,
dependencies, flags and environment.

Use optimized production builds for performance measurements and test their
correctness. Keep debug, coverage and instrumentation overhead out of the final
comparison. Use repeated runs and appropriate warmups; record variability, relevant
tail latency, peak memory, output size and build cost. Preserve reproducible
commands and results, and report regressions as well as gains. A greeting or
pipeline smoke test is not evidence of an application speedup.

Keep profile-guided optimization optional. Separate training inputs from evaluation
inputs, regenerate profiles after relevant source/toolchain/workload changes, and
check the final optimized artifact. Use only modes supported by this template.
Retain the baseline when gains are within noise or violate agreed constraints.
Respect host resource limits and run competing benchmarks or profiling builds
serially.

## Commit Message Policy

Create git commits automatically as work reaches coherent checkpoints unless the
user explicitly asks not to commit, the worktree contains user-owned changes that
cannot be safely separated, or verification has not reached a reasonable commit
point. Keep commits as granular as practical: one commit per independently
reviewable feature, fix, test, documentation update, refactor, performance change,
build change, CI change, chore or revert. Do not mix unrelated concerns to reduce
commit count, or split a behavior change from the tests, documentation and
generated artifacts needed to understand and verify it. Every commit must pass
the required checks and tests described above before it is made.

Every commit must use a Conventional Commits subject and a highly descriptive
body. Use the type matching the change: `feat`, `fix`, `test`, `docs`,
`refactor`, `perf`, `build`, `ci`, `chore` or `revert`. The body is mandatory:
commit descriptions are the durable audit trail and are used for internal logging.

Every commit body and pull request description must use the following four
labels exactly as written, in this order. Start each section on a new line and
fill it with details specific to the change.

```text
What: Describe what changed in this commit or pull request.

Why: Explain the problem or need that motivated the change.

How: Explain how the change was implemented.

Result: State the observed outcome. Include before-and-after behavior or
verification results where relevant, and identify anything still unverified.
```

Use specific evidence such as affected options, issue numbers and generated files.
Avoid vague subjects such as `fix`, `update` or `changes`, bodies that merely
repeat the subject, and unsupported verification claims. A future reader must be
able to understand the task, motivation and implementation from the commit alone.
