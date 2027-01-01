# templates

See [AGENTS.md](AGENTS.md) for the working, verification, performance and commit policies.

Ten independent project templates for languages, frontends and desktop apps, collected here as Git submodules.

| Template | Stack | Coverage | Mutation testing |
|---|---|---|---|
| [template-ada](https://github.com/Napolitain/template-ada) | Ada 2022 + SPARK (gnatprove), Alire, GNAT, AUnit, GNATformat | GNATcoverage | |
| [template-cpp](https://github.com/Napolitain/template-cpp) | C++26, clang, CMake presets, FetchContent, GoogleTest, clang-tidy, cppcheck | llvm-cov | |
| [template-desktop](https://github.com/Napolitain/template-desktop) | Desktop apps: shared Rust core with native macOS (AppKit), KDE Plasma (Qt 6) and Windows (Win32) apps, signed automatic updates | cargo-llvm-cov, llvm-cov | cargo-mutants (shared core) |
| [template-front](https://github.com/Napolitain/template-front) | HTML, CSS, Tailwind, TypeScript, Vite, pnpm, ESLint, HTML-validate, Stylelint, Prettier, Playwright and axe | Vitest V8 | StrykerJS (optional, not installed) |
| [template-go](https://github.com/Napolitain/template-go) | Go, gofumpt, go vet, golangci-lint, deadcode | go test -cover | gremlins |
| [template-node](https://github.com/Napolitain/template-node) | Node.js command-line programs with TypeScript, Vite, pnpm, ESLint, Prettier and fast-check | Vitest V8 | StrykerJS (optional, not installed) |
| [template-python](https://github.com/Napolitain/template-python) | Python, uv, ruff, ty, pytest | pytest-cov | mutmut |
| [template-rust](https://github.com/Napolitain/template-rust) | Rust 2024, clippy pedantic, rustfmt | cargo-llvm-cov | |
| [template-svelte](https://github.com/Napolitain/template-svelte) | Svelte 5, TypeScript, Vite, Tailwind CSS, pnpm, ESLint, Prettier, Playwright and axe | Vitest V8 | StrykerJS (optional, not installed) |
| [template-zig](https://github.com/Napolitain/template-zig) | Zig, zig fmt, zig build test, Minish, built-in fuzzer | kcov | `tools/mutation.zig` |

Shared conventions: hooks via [prek](https://prek.j178.dev) with every available autofix enabled, 4-space indentation (`.editorconfig`), native CPU builds with LTO and stripping for release where applicable (`template-desktop` targets a portable CPU, because it builds apps for other computers), CI on GitHub Actions (`ubuntu-26.04`), latest compatible tool versions.

Each template keeps project records in `docs/`: `decisions.md` (what was decided, why and
how firmly), `architecture.html` and `security.html`, with animated Canvas 2D diagrams. The
pages need no build or network; open them from a checkout, because GitHub shows HTML as source.

To start a project, use a template directly (`gh repo create my-app --template Napolitain/template-go`), not this repository.

## Choose a frontend

Start with [template-front](template-front/README.md) for plain HTML and direct
control over the DOM. Choose [template-svelte](template-svelte/README.md) when
reactive components help keep multiple views and controls in sync.

Both show the same postcard with a static SVG and optional Canvas 2D reflections.
Both ask about visual direction, motion and scale, including full-screen canvas
rendering and WebGL 2 when useful. The [graphics guide](template-front/README.md#graphics)
explains when to use each technique. Each repository contains its own example and tests.

Review the running page and screenshots from phone to ultrawide. Agree on
performance budgets per project and device. Chromium tests with axe accessibility
checks run before push and in continuous integration. These additional commands
are optional and local to each starter.

| Command | What it covers |
|---|---|
| `pnpm test:engines` | Chromium, Firefox and WebKit with touch, resize and high pixel density |
| `pnpm test:visual` | Four layouts compared with reviewed screenshots for the current platform |
| `pnpm measure` | Script and image bytes, First Contentful Paint, JavaScript memory and animation timing |

See the [Front](template-front/README.md#browser-coverage) and
[Svelte](template-svelte/README.md#browser-coverage) guides for extra browser
downloads and screenshot setup. The included references are for macOS.
Browser tests use separate ports, 4181 for Front and 4182 for Svelte.

Both aim for **100/100** in Lighthouse Performance, Accessibility, Best Practices
and Search Engine Optimization. After setup, run `pnpm lighthouse` for mobile or
`pnpm lighthouse --desktop` for desktop. Each optional audit builds the site and
summarizes three runs. See the [Front](template-front/README.md#web-performance)
and [Svelte](template-svelte/README.md#web-performance) metric guides for how
to compare lab results with real visits. Scores do not block pushes.

## Application permissions

### Browser apps

Review access to page data, devices and network services. Keep secrets out of
the public build. [Front](template-front/docs/security.html#permissions) embeds
a Content Security Policy in its production HTML.
[Svelte](template-svelte/docs/security.html#permissions) leaves that policy to
the hosting server. Both use text rendering for user input.

### Native applications and command-line tools

Give up unnecessary permissions early, inside the application. Each template
owns its policy. Developers can edit it or remove the startup call. This limits
what a compromised dependency can do after setup. Build scripts, earlier
initialization, open descriptors and data already in memory remain exposed.

**Landlock is on by default for Linux applications. Seccomp is opt-in.** The
five greeting CLIs keep inherited output and ask Landlock to deny new file
access, program execution and supported TCP and UDP operations. Go requires
Landlock ABI 8 to cover existing threads. Both Go build modes work without cgo.
KDE only requests a TCP bind restriction from ABI 4 so settings, desktop
integration and signed updates keep working.

| Template | Where to edit the policy | How to opt in to seccomp |
|---|---|---|
| Ada | `src/linux/security.adb` and `src/seccomp/filters.adb` | `-XAPP_SECCOMP=true` |
| C++ | `src/permissions.cpp` | `-DAPP_SECCOMP=ON` |
| Desktop (KDE) | `linux/Permissions.cpp` | `-DAPP_SECCOMP=ON` |
| Go | `internal/security/permissions_linux.go` and `tools/seccomp/main.go` | `-tags seccomp` |
| Python | `src/template/security.py` | `apply_restrictions(seccomp=True)` |
| Rust | `src/security.rs` | `--features seccomp` |
| Zig | `security/permissions.zig` | `-Dseccomp=true` |

[Node](template-node/README.md#permissions) has no direct access to Landlock. Its CLI starts
itself again under Node's own permission model, on every platform. Edit `grants` in
`src/cli.ts`.

Python leaves the interpreter unchanged until the host calls
`apply_restrictions()`. Rust uses the Landlock maintainers’ safe crate. The
other native policies use direct syscalls. Optional filters use libseccomp.
Each template's README covers its build requirements. If the kernel lacks a
protection, startup continues with the working layers. Set
`TEMPLATE_SECURITY_DIAGNOSTICS=1` for a report on stderr.

## Development environments

Each template includes an optional Nix development shell using
`github:NixOS/nixpkgs/nixpkgs-unstable`. Installing tools directly on NixOS remains
supported; Nix is not required by the hooks or CI. From a template directory:

```sh
nix develop --command "$SHELL"       # keep your shell, aliases and prompt
nix flake update nixpkgs             # refresh the lock to latest unstable
```

Re-enter the shell after updating. Each template owns its flake and lock file,
so it works independently when used to create a project. See its README for
platform support and toolchain details.

Complexity limits run through each template's existing lint hooks and CI. Where supported,
the maximum is 10 for cyclomatic complexity and 15 for cognitive complexity; violations
require refactoring. Algorithms differ between tools, so scores are not directly comparable.

| Template | Cyclomatic | Cognitive |
|---|---|---|
| Go | `cyclop`: 10 | `gocognit`: 15 |
| Python | Ruff `C901`: 10 | Not provided by Ruff |
| Rust | No separate Clippy rule | Clippy `cognitive_complexity`: 15 (Clippy-specific heuristic) |
| Desktop | No separate Clippy rule | Clippy `cognitive_complexity`: 15 for Rust; clang-tidy: 15 for the KDE app; Objective-C++ is not measured |
| C++ | No configured gate | clang-tidy `readability-function-cognitive-complexity`: 15 |
| Front and Node / TypeScript | ESLint `complexity`: 10 | SonarJS `cognitive-complexity`: 15 |
| Svelte / TypeScript | ESLint `complexity`: 10 | SonarJS `cognitive-complexity`: 15 (script functions, not template markup) |
| Ada / Zig | Not configured in the current toolchains | Not configured in the current toolchains |

Ada's GNATcheck offers a cyclomatic-complexity rule, but is not supplied by the current
Alire dependencies/index. Zig currently uses compiler checks and `zig fmt`.

```sh
git clone --recurse-submodules https://github.com/Napolitain/templates
git submodule update --remote    # move every submodule to its latest main
```

## Profile-guided optimization

Profile optimization is opt-in; keep an ordinary release baseline and select a
mode supported by your template. Each linked README contains runnable commands.

| Template | Easy path | Sampling / code layout |
|---|---|---|
| [C++](template-cpp/README.md#profile-guided-optimization) | `tools/perf-build baseline` / `pgo -- ./train.sh` | `autofdo`, `propeller`, `propeller-pgo`, `propeller-autofdo`; Linux perf + LLVM |
| [Rust](template-rust/README.md#profile-guided-optimization) | `tools/perf-build baseline` / `pgo -- ./train.sh` | Instrumentation PGO; no stable AutoFDO/Propeller template mode |
| [Ada](template-ada/README.md#profile-guided-optimization) | `tools/perf-build baseline` / `pgo -- ./train.sh` | GNAT instrumentation; no supplied AutoFDO/Propeller mode |
| [Go](template-go/README.md#profile-guided-optimization) | Explicit `go build -pgo=off` / `-pgo=cpu.pprof` | Native sampled CPU pprof; no LLVM/Propeller mode |
| [Zig](template-zig/README.md#profile-guided-optimization) | Release full LTO (no LTO on macOS) | No supported Zig-source PGO workflow |
| [Python](template-python/README.md#profile-guided-optimization), [Desktop](template-desktop/README.md), [Node](template-node/README.md) | Normal app builds | No application PGO/Propeller build mode |

C++, Rust and Zig release builds retain full/fat LTO (Zig: except on macOS); Ada retains GCC LTO
(`-flto=auto` selects parallelism, not ThinLTO). LTO does not itself provide PGO.
The helpers require an executable workload driver, called with the training binary
as its last argument. In `train.sh`, run `"$1"` with your application's realistic
inputs. Instrumented processes must exit normally to flush profiles. All profiles
and optimized outputs stay in ignored build directories; normal builds need none.

### Compare before adopting

1. Train on typical inputs and concurrency; evaluate on **separate** representative
   inputs, including important cold/error paths. The greetings only test the pipeline.
2. Keep source, compiler, dependencies, LTO and CPU flags fixed. Check correctness
   of the final optimized binary. Retrain after those inputs or the workload change.
3. Compare baseline/optimized time or throughput with warmups and repeated runs;
   reverse their order too. Check tail latency, peak memory, binary size and build cost.
4. Retain the baseline if a critical workload regresses or gains fall within noise.
   No benchmark proves there are no disadvantages for every possible workload.

From `template-cpp/`, with an executable `evaluate.sh` accepting the binary path:

```sh
hyperfine --warmup 3 --runs 20 --export-json build/pgo/comparison.json \
    './evaluate.sh ./build/pgo-baseline/template_example' \
    './evaluate.sh ./build/autofdo-use/template_example'
perf stat -r 5 -e cycles,instructions,branches,branch-misses -- \
    ./evaluate.sh ./build/autofdo-use/template_example
```

Run the counters on both variants. `perf stat` measures; AutoFDO/Propeller use
`perf record` and converted profiles to change the build. Percent time saved is
`100 * (baseline - optimized) / baseline`.

**Ballpark:** gains can range from none (or regressions) to low double digits.
[Go documents 2–14%](https://go.dev/doc/pgo) for its representative benchmark set
as of Go 1.22; [Rust reports 15–20% for rust-analyzer](https://blog.rust-lang.org/2025/09/10/rust-compiler-performance-survey-2025-results/).
These are application examples, not predictions; PGO, AutoFDO and Propeller gains
are not additive. I/O-bound work may see little wall-clock improvement.
