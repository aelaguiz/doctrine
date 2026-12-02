# Emit Guide

Doctrine ships four emit commands that share one prompts-root-aware emit
pipeline:

- `doctrine.emit_docs` writes the runtime Markdown tree. That may be one
  `AGENTS.md` or `SOUL.md` per direct runtime root, or one emitted runtime
  package tree per imported package root. When an agent declares
  `final_output:`, a review contract, or a resolved previous-turn input
  contract, it also writes `final_output.contract.json` with final-output,
  review, route, and `io` metadata.
  For structured final outputs, it also writes the exact lowered schema JSON
  file that machine consumers should load for payload shape.
- `doctrine.emit_skill` writes compiled `SKILL.md` package trees, explicit
  emitted `.md` companion docs from `emit:`, bundled source-root companion
  files, and one `SKILL.source.json` receipt for source freshness. For
  host-bound packages, it also writes one `SKILL.contract.json` sidecar for
  package host-binding metadata.
- `doctrine.emit_flow` writes one workflow data-flow graph as
  deterministic `.flow.d2` plus same-command `.flow.svg`.
- `doctrine.emit_skill_graph` writes one graph bundle from a resolved
  `skill_graph`: `SKILL_GRAPH.contract.json`, `SKILL_GRAPH.source.json`,
  graph JSON, Markdown views, artifact inventory, receipt schema files, `.d2`,
  `.svg`, and Mermaid.

Use `emit_docs` when you need the compiled runtime prompt surface and the real
structured final-output schema file. Use `emit_skill` when you need Doctrine
to emit a real skill-package tree from `SKILL.prompt`. Use `emit_flow` when
you need a reviewable graph of how declared inputs, concrete agents, outputs,
and route edges fit together for one entrypoint. Use `emit_skill_graph` when
you need checked graph docs from top-level `skill_graph`, `stage`, and
`skill_flow` declarations.

Important mode split:

- `emit_docs` runs on named targets from `pyproject.toml`.
- `emit_skill` runs on named targets from `pyproject.toml`.
- `emit_skill_graph` runs on named targets from `pyproject.toml` and also
  supports direct mode with `--entrypoint` plus `--output-dir`.
- `emit_flow` can run on a named target or in direct quick-start mode with
  `--entrypoint` plus `--output-dir`.

All three emit commands reuse the same prompts-root-aware target plumbing.
`emit_docs` also compiles concrete root agents with safe default thread
fan-out, while still writing outputs in deterministic authored order.

## Build A Team Home Tree

Use `doctrine build .` for a target with teams. A team's `home:` is a path
from the target's `output_dir`. Use a plain path such as `pods/core`;
`./pods/core`, repeated slashes, and a trailing slash are errors. Each member
has a folder below its team. Team text stays at that level. The runtime reads each level down to a member.
Example 180 shows the full tree.

```toml
[[tool.doctrine.emit.targets]]
name = "homes"
entrypoint = "prompts/AGENTS.prompt"
output_dir = "."
runtimes = ["claude", "codex"]

[tool.doctrine.runtimes.claude]
limit = 150000
warn_at = 0.95
over = "error"
external = [{path = "~/.claude/CLAUDE.md", reserve = 14000}]
```

Claude sizes use UTF-16 code units. Its default limit is 150,000. Codex
sizes use UTF-8 bytes. Its default is 32,768, or `project_doc_max_bytes`
from `.codex/config.toml` beside the pyproject. A runtime's explicit `limit`
wins. Do not list the Codex global file as an external: Codex does not
charge it against that project limit. Only the target's runtimes are loaded.
Runtime settings accept `limit`, `warn_at`, `over`, `external`, and `file_limit`.
The `file_limit` warns when one compiled level file is too long. It defaults to
150,000 characters for Claude and has no default for Codex.
A present external counts its real size. An absent one needs a `reserve`.
Load reports count hand-written files between the project and each home.
Claude also follows `@` imports four hops deep and counts each file once.
For Codex, a home's load headline also shows the bytes it must read first.
The shared files table shows each runtime's size and the homes that read it.
On-demand files include links in files loaded at startup. Missing targets are
left out.
With `--rev`, files inside the repository come from that revision. Files
outside it come from disk.

Both runtimes share `AGENTS.md`, with a relative `CLAUDE.md` symlink.
A Claude-only target writes `CLAUDE.md`. With no runtimes set, the target
writes `AGENTS.md`.

Built home Markdown has a source and body hash in its header. A team or member home begins with a line
that says who it is for. A plain agent gets a line when it has a title. A root
team has no line. These lines count toward load. The `python -m doctrine.emit_*` commands
keep their current output. The build checks every file before any write. A hand edit fails with
`E634`; move it to the source named by the error. `--force` overwrites it.
Writes are atomic and use your umask. Equal bytes keep their file's mtime.

A whole build writes `HOMES.contract.json`, which lists every emitted path
and hashes files without a Doctrine header. A check counts such a file as
built when its hash is in this contract or in the one committed at the
checkout's `HEAD`, so a commit made from a build in another folder doesn't
make the checkout's copies look hand-edited. A file that is exactly what the
build writes is never a hand edit.
It removes recorded paths the new source no longer emits. It leaves their
folders alone. A missing record means no files are obsolete. A record that
won't parse counts as missing, so a build can repair a merge conflict.
A team with members also writes `TEAM.contract.json`. It lists member names,
folders, parents, and top-level headings, in member order. Example 178
proves this contract. Machine contracts have no header. The homes contract
records hashes for the other machine contracts it writes.

```bash
doctrine build .
doctrine build Core.qa
doctrine check .
doctrine check --strict
doctrine load
doctrine load Core.qa --runtime codex
doctrine build . --rev HEAD --with prompts/core.prompt
```

A selector is an agent name, a team name, or a home path. A team name means
its home path. A path selects that home and every home below it.
One target with teams can be inferred; otherwise pass `--target NAME`.
Each command takes `--pyproject PATH`.

`load` says when a home has no file for a runtime.

`doctrine classes` shows the agent and team trees from source. Give it a class,
team, member, or home path to inspect that owner. Class views show reads,
slots, shared files they load or link, and changes below. Member and agent views
show section and value sources.
Use `--json` for structured output or `--mermaid` for a class diagram. The
command does not write files or need a built tree.
Teams and members can replace a class default with their own value.

`build` and `check` compile the selected homes and check rules, budgets,
and hand edits. A build writes nothing if a check fails. `--force` allows hand
edits only. A warning fails `check` only with `--strict`.

Use `[tool.doctrine.check]` to turn off a warning or check raw Markdown links:

```toml
[tool.doctrine.check]
disable = ["W301"]
raw_links = "error"
reference = ["README.md", "research/", "records/news.md", "archive/2026/"]
```

With `raw_links = "error"`, a compiled Markdown file may link to a Markdown
file in the project only if the build writes it or a `reference` entry names
it. A file name such as `README.md` matches that name in any folder. A folder
name such as `research/` matches that folder at any depth. A path such as
`records/news.md` names one file from the project root. A path ending in `/`,
such as `archive/2026/`, names one folder from the root. A name that starts
with `*`, such as `*-record.md`, matches every file whose name ends with the
rest, in any folder. The rest can't start with `.`, so `*.md` is refused.
Folder entries cover files inside them. Other globs and negation are not
allowed. An entry that no compiled
link uses is `W310`, so a list that outlives its links gets noticed. Both `E638`
and `W310` run only on whole builds because a selected build does not compile
other homes; selected builds still report dead links (`E636`). The check
trusts these names: a guide in `research/`
passes too. Omit `raw_links` or set it to `"off"` to skip this check.

A selected build writes only the homes it selects. First run `doctrine build .`.
Loaded levels and their local companions must be current. A selected build
checks shared `_details/` files exist without comparing their bytes. A whole check compares
them. A semantic error in another home cannot stop a selected build. A rule
that reaches no selected home doesn't run. A parse
error anywhere in the flow stops it. Use `--rev HEAD` to leave uncommitted edits
out. `--out DIR` uses a separate output root.

`check` writes nothing. It reports `stale`, `edited`, `missing`, and `obsolete`
paths on stderr. It compares the live output folder even with `--rev`. Exit 0
means the homes are current and checks pass; 1 means a failure; 2 means a usage
or tool error. `--json` prints `format_version`, `ok`, `homes`, `errors`,
`warnings`, and `paths`. Each path has `path` and `state`.

`load` shows every home, including teams, sorted by headroom. Missing files
are marked `missing`; JSON reports `on_disk` for each file. Select one
home to see its loaded files, five biggest source declarations, and drop
reasons. Any smaller parts share one last row. A missing external with a
reserve is marked `reserved`. Headers and joining blank lines count toward
load, but belong to no source entry. Nested entries never count text twice.
Use `--runtime NAME` to filter, `--full` to read one home's loaded files in
order, or `--json` for the versioned report. A `--full` header marks missing
files. Companions have a separate size.

`where "words"` finds the source of words and the homes that read them. It
ignores case and extra whitespace. A matching `values:` entry comes first,
followed by the sentence that uses it. A value with no readers shows zero
homes. Use `--home PATH` to search one home and the values it reads.

If no text matches, `where` may show `No exact match. Closest:`, the closest
sentence, its source, and its reach. It exits 1 even when it finds a close
sentence. JSON has `matches` and `closest`; `closest` is null when there is
an exact match or no close sentence. If the source has errors, `where` searches
the last commit and says so on stderr. If that also fails, it reports the
original error.

The hand-edit report matches sections by title and then by order when titles
repeat. A removed section says `no longer in source`. A companion names its
source file without guessing which section owns an edit. Markdown-backed
sections name their Markdown source and heading line.

`--rev REV` extracts only source inputs from git. Repeat `--with PATH` to
overlay individual working-tree files; it needs `--rev`. Markdown `from`
files are included. Their relative links follow the text to each emitted
folder. `--out` keeps the same link bytes as the configured output root.

`details` sends longer cases to a companion. A home ends with one line
linking all its companions in first-use order. Team and member text goes to
`DETAILS.md`. Shared cases go once to `_details/<owner-slug>.md`. A shared
case that reads a home value, or holds a roster, goes to each home's
`DETAILS.md`. Companions keep the headings
that hold details, at the same depth. Details never count toward load.
Details are not allowed in skills, skill packages, input or output bodies,
emitted documents, or documents used as output structures.
The `python -m doctrine.emit_docs` command rejects details too;
use `doctrine build` to write their companions. A role's budget is a default:
the home's own budget, its team, and teams above it come first.
Examples 181 and 182 show both forms; 183 and 184 cover budgets and builds.

## Prerequisites

Use [../README.md](../README.md) for the package-install command. The Python
module path stays `doctrine`.

Use a source checkout when you need repo-owned named targets such as
`doctrine_agent_linter_skill`, `emit_flow`, the example corpus, or the
contributor proof commands in this repo. Use
[../CONTRIBUTING.md](../CONTRIBUTING.md) for the source-checkout setup path.
`make setup` owns the repo bootstrap commands.

Important details:

- `emit_docs` and `emit_skill` only need the Python environment for your own
  project targets. Repo-owned first-party targets still need the source
  checkout that contains their prompt trees and target registry.
- `emit_flow` also needs a working local `node` runtime plus the pinned
  `@terrastruct/d2` package that `make setup` installs from
  `package-lock.json`.
- `emit_flow` writes `.flow.d2` first and then renders `.flow.svg`. If the D2
  dependency is missing, the command exits with `E515` and tells you to run
  `make setup`.

## Configure Emit Targets

Doctrine reads emit targets from `[tool.doctrine.emit.targets]` in
`pyproject.toml`:

```toml
[tool.doctrine.emit]

[[tool.doctrine.emit.targets]]
name = "example_73_flow_visualizer_showcase"
entrypoint = "examples/73_flow_visualizer_showcase/prompts/AGENTS.prompt"
output_dir = "examples/73_flow_visualizer_showcase/build"

[[tool.doctrine.emit.targets]]
name = "example_95_skill_package_minimal"
entrypoint = "examples/95_skill_package_minimal/prompts/SKILL.prompt"
output_dir = "examples/95_skill_package_minimal/build"

[[tool.doctrine.emit.targets]]
name = "doctrine_agent_linter_skill"
entrypoint = "skills/agent-linter/prompts/SKILL.prompt"
output_dir = "skills/agent-linter/build"
```

Each target field has one job:

- `name`: the stable CLI handle you pass to `--target`
- `entrypoint`: the Doctrine source file to compile
- `output_dir`: the root directory where emitted artifacts land
- `source_root`: optional source tree for an external skill source
- `source_id`: stable id for that external skill source
- `lock_file`: optional generated lock file for skill receipts
- `graph`: optional `skill_graph` name for graph emit and graph verify

Important rules:

- `entrypoint` must point at `AGENTS.prompt`, `SOUL.prompt`, `SKILL.prompt`,
  or `GRAPH.prompt`.
- `emit_docs` accepts `AGENTS.prompt` or `SOUL.prompt`.
- `emit_skill` accepts `SKILL.prompt`.
- `emit_skill_graph` accepts `AGENTS.prompt`, `SOUL.prompt`, `SKILL.prompt`,
  or `GRAPH.prompt` as long as the selected graph is visible from that
  entrypoint.
- `emit_flow` remains agent and workflow oriented. It accepts
  `AGENTS.prompt` or `SOUL.prompt` and rejects `SKILL.prompt`.
- `entrypoint` must live under a `prompts/` tree. The emit pipeline preserves
  the subdirectory beneath that `prompts/` root.
- In configured target mode, `entrypoint` must stay within the target project
  root unless the target also declares `source_root` and `source_id`.
- `source_root` lets a downstream repo emit a skill from an upstream source
  tree. The entrypoint must stay inside that source root.
- `source_id` is required when `source_root` is set. It gives the receipt a
  stable source name.
- `lock_file`, when present, must stay inside the target project root.
- `lock_file` must stay outside the emitted skill tree.
- `output_dir` must resolve to a directory path, not an existing file.
- In configured target mode, `output_dir` must stay within the target project
  root.
- Multiple targets may exist in one repo, and all emit commands use the same
  target registry.

## Cross-Root Compile Config

Emit target mode and direct mode both compile through the same shared Doctrine
project-config contract:

```toml
[tool.doctrine.compile]
additional_prompt_roots = ["shared/prompts"]
```

Important rules:

- `additional_prompt_roots` entries resolve relative to the authoritative
  `pyproject.toml`.
- Cross-flow imports may search the entrypoint-local `prompts/` root plus the
  configured additional roots.
- Same-flow imports are retired. Sibling `.prompt` files under one flow root
  already share one flat namespace, so use bare refs inside the flow.
- Emit output layout does not widen with import search. Doctrine still places
  emitted files relative to the entrypoint's own local `prompts/` root.
- In configured target mode, emit passes the already-resolved target
  `pyproject.toml` through to compilation.
- In direct `emit_flow` mode without `--pyproject`, Doctrine resolves compile
  config from the entrypoint's nearest `pyproject.toml`.

### Provider Prompt Roots

`additional_prompt_roots` is for host-owned source roots. An embedding runtime
or framework can also pass provider-owned roots through the Python API without
writing those paths into the host project config.

```python
from doctrine.compiler import ProvidedPromptRoot
from doctrine.emit_common import load_emit_targets
from doctrine.emit_docs import emit_target

targets = load_emit_targets(
    host_pyproject,
    provided_prompt_roots=(
        ProvidedPromptRoot("framework_stdlib", framework_prompts_path),
    ),
)
emit_target(targets["app"])
```

Provider roots follow the same import rules as configured roots:

- Each provider root must be an existing directory named `prompts`.
- The provider name must be stable. Doctrine uses it in diagnostics and in
  emitted provider-root source identity.
- Absolute imports search the entrypoint-local root, configured roots, and
  provider roots as one active root set.
- There is no root precedence. Duplicate dotted modules across active roots
  fail loudly.
- Emit entrypoints and output dirs still stay under the target project root.
- Imported provider runtime packages emit under the target output dir by
  their path below the provider `prompts/` root.
- `final_output.contract.json` records provider source paths as
  `provider_name:path/below/prompts/AGENTS.prompt`, not as machine-specific
  install paths.

## Runtime Packages

Doctrine now ships two runtime module shapes under a `prompts/` root:

- file modules such as `shared.prompt` for compile-time reuse
- directory-backed runtime packages such as `writer_home/AGENTS.prompt` for
  real emitted runtime homes

Runtime package rules:

- A thin `AGENTS.prompt` build handle may only import runtime packages and let
  them own the emitted runtime tree.
- `emit_docs` and `emit_flow` walk the same first-seen runtime frontier:
  direct concrete agents in the selected entrypoint, then imported
  runtime-package roots.
- `emit_docs` writes `AGENTS.md` at the runtime package root.
- A sibling `SOUL.prompt` is optional. Doctrine only emits `SOUL.md` when
  that file defines exactly one concrete agent with the same name as the
  sibling `AGENTS.prompt`.
- Ordinary peer files under the runtime package root bundle byte for byte.
- Extra `.prompt` files under a runtime package root fail loud instead of
  being copied through as ordinary files.
- File modules stay compile-only helpers. They do not emit their own runtime
  tree.

## Run The Commands

Emit compiled Markdown for one or more configured targets:

```bash
uv run --locked python -m doctrine.emit_docs --target example_07_handoffs
uv run --locked python -m doctrine.emit_docs --target example_14_handoff_truth
```

Emit compiled skill-package trees for one or more configured targets:

```bash
uv run --locked python -m doctrine.emit_skill --target example_95_skill_package_minimal
uv run --locked python -m doctrine.emit_skill --target example_100_skill_package_bundled_agents
uv run --locked python -m doctrine.emit_skill --target example_124_skill_package_host_binding
uv run --locked python -m doctrine.emit_skill --target doctrine_agent_linter_skill
```

The `doctrine_agent_linter_skill` target is the repo's first-party proof that
Doctrine can emit a real installable skill bundle from `skills/agent-linter/`.
Because that target lives in this repo's `pyproject.toml` and source tree, use
a source checkout for this specific bundle.
Use [AGENT_LINTER.md](AGENT_LINTER.md) for the install and use flow after
emit.

Emit one checked graph bundle from a configured target:

```bash
uv run --locked python -m doctrine.emit_skill_graph --target example_157_skill_graph_closure
uv run --locked python -m doctrine.emit_skill_graph --target example_158_skill_graph_emit
uv run --locked python -m doctrine.emit_skill_graph --target example_160_skill_graph_relations_mentions
uv run --locked python -m doctrine.emit_skill_graph --target example_164_skill_graph_artifacts
```

Emit one workflow data-flow graph from a configured target:

```bash
uv run --locked python -m doctrine.emit_flow --target example_73_flow_visualizer_showcase
```

If you are not running from the repo root, point the command at the config
file explicitly:

```bash
uv run --locked python -m doctrine.emit_flow \
  --pyproject /path/to/pyproject.toml \
  --target example_73_flow_visualizer_showcase
```

Useful CLI rules:

- Repeat `--target` to emit multiple configured targets in one command.
- `emit_docs` and `emit_skill` currently run on configured targets only.
- `emit_flow` direct mode requires both `--entrypoint` and `--output-dir`.
- `emit_flow` accepts either `--target` or direct mode, but not both at once.
- If `--pyproject` is omitted, Doctrine walks upward from the current working
  directory until it finds `pyproject.toml` for configured target mode.
- Direct `emit_flow` mode resolves compile config from the entrypoint's nearest
  `pyproject.toml` unless `--pyproject` explicitly overrides it.
- When direct `emit_flow` resolves a project root, `--output-dir` must stay
  within that root.
- `emit_docs` reuses one indexed prompt graph per target instead of reparsing
  the same imports for each concrete root agent.
- The commands fail loudly on config or compiler errors instead of skipping bad
  targets.

## Skill Package Sidecars

### Build skills with homes

Use the homes target to build a project's skills with its homes. Use
`emit_skill` for a standalone package with its own receipt and lock.

```toml
skills = { source = "prompts/skills", install = ".claude/skills" }
```

Each direct child folder of `source` with a `SKILL.prompt` is a package.
It installs under `install` using that folder's name. A package can set
`install: "path"` to choose a folder relative to the project instead.
The paths must stay inside the project. `doctrine build` and `doctrine check`
guard these files through `HOMES.contract.json`. The build keeps the skill's
frontmatter first and copies bundled files as written. It writes no skill
receipt or lock. See example 203.

`emit_skill` always writes `SKILL.md`.
It also always writes `SKILL.source.json`.
It also writes `SKILL.contract.json` when the package has host-binding truth
through `host_contract:` or referenced `host:` paths.

`SKILL.source.json` is the source receipt. It records:

- the package name and title
- the Doctrine language version that wrote the receipt
- the source id, source root, and entrypoint
- each hashed input file
- each hashed emitted output file, except the receipt itself
- one source tree hash
- one output tree hash

Generated cache files such as `__pycache__`, `.pytest_cache`, `.pyc`, and
`.pyo` files are not skill package source. `emit_skill` leaves them out of the
emitted package tree and out of `SKILL.source.json`.

Use the receipt to prove that a copied skill tree still matches the current
source. It is not a runtime contract. Do not place host-slot or tool-call
rules there.

`SKILL.contract.json` is the machine-readable sidecar for skill-package truth.
Today it records:

- the package name and title
- the package host contract
- the host paths used by each prompt-authored emitted artifact

Both sidecars are part of the public emitted skill-package surface.
Do not author real source files at `SKILL.source.json` or
`SKILL.contract.json`.

Verify receipts in CI:

```bash
uv run --locked python -m doctrine.verify_skill_receipts --target <target-name>
uv run --locked python -m doctrine.verify_skill_graph --target example_157_skill_graph_closure
```

When a target has `lock_file`, `emit_skill` updates that lock entry. The
verify command then checks the emitted receipt and the lock entry together.
`verify_skill_graph` checks the graph receipt, the emitted graph tree, and any
linked package receipts recorded in `SKILL_GRAPH.source.json`.

## Quick Start Without A Named Target

When you want a first flow render before adding a permanent target to
`pyproject.toml`, `emit_flow` can resolve one entrypoint directly:

```bash
uv run --locked python -m doctrine.emit_flow \
  --entrypoint examples/73_flow_visualizer_showcase/prompts/AGENTS.prompt \
  --output-dir examples/73_flow_visualizer_showcase/build
```

Direct mode keeps the same prompts-root validation and the same output layout
rules as configured target mode. It only skips the named target lookup.
Compile-time import search may widen through
`[tool.doctrine.compile].additional_prompt_roots`, but emitted output placement
still stays anchored to the entrypoint's own local `prompts/` root.
`emit_skill_graph` also supports direct mode:

```bash
uv run --locked python -m doctrine.emit_skill_graph \
  --entrypoint examples/160_skill_graph_relations_mentions/prompts/graphs/controller/GRAPH.prompt \
  --output-dir examples/160_skill_graph_relations_mentions/build \
  --graph ControllerGraph \
  --view graph_json
```

Use `--view <graph_view_key>` to emit one or more graph views. Use
`--diagram d2`, `--diagram svg`, or `--diagram mermaid` for diagram
selectors. `emit_docs` and `emit_skill` do not currently provide a direct
quick-start mode.

## Output Layout

All emitters preserve the entrypoint's path beneath `prompts/`.

For direct runtime roots declared in the selected entrypoint, Doctrine writes
one Markdown file per concrete root agent:

```text
<output_dir>/<entrypoint-relative-dir>/<agent-slug>/<ENTRYPOINT_STEM>.md
```

If the entrypoint-relative directory already ends with the agent slug, Doctrine
does not repeat that directory level.

For imported runtime packages, Doctrine writes one package tree per package
root:

```text
<output_dir>/<package-relative-dir>/AGENTS.md
<output_dir>/<package-relative-dir>/SOUL.md
<output_dir>/<package-relative-dir>/<bundled-relative-path>
```

Important package-backed runtime rules:

- `AGENTS.md` is the compiler-owned package root.
- `SOUL.md` only emits from a same-name sibling `SOUL.prompt`.
- Ordinary peer files keep their relative paths beneath the package root.
- Ordinary file modules imported through `<module>.prompt` do not emit
  package-root runtime files.

For structured final outputs, Doctrine also writes the exact lowered schema at:

```text
<output_dir>/<entrypoint-relative-dir>/<agent-slug>/schemas/<output-slug>.schema.json
```

When an agent declares `final_output:`, a review contract, or a resolved
previous-turn input contract, Doctrine also writes:

```text
<output_dir>/<entrypoint-relative-dir>/<agent-slug>/final_output.contract.json
```

That companion file is the runtime contract for the turn-ending response and
resolved IO metadata. It always includes top-level `route` and `io` blocks
when the file exists.

The `route` block has these fields:

- `exists`: whether the final response carries route semantics at all
- `behavior`: `always`, `never`, or `conditional`
- `has_unrouted_branch`: whether at least one live branch stops without a route
- `unrouted_review_verdicts`: review verdicts that stop without a route
- `selector`: where the selected route wire value comes from when Doctrine
  binds one dynamic route owner, such as `final_output.route:`
- `branches`: routed branches with resolved agent identity, label, summary,
  optional review verdict, and optional choice members

Each branch target is compiler-resolved:

```json
{
  "target": {
    "key": "ReviewLead",
    "module_parts": [],
    "name": "ReviewLead",
    "title": "Review Lead"
  }
}
```

Harnesses should read this block instead of asking the model to copy the next
owner into a custom payload field. User-authored fields such as `next_owner`
may still be useful output content, but they are not the canonical route
contract.

Important route-contract rules:

- In authored guards, `route.exists` still means a routed owner exists on that
  live branch.
- In emitted `final_output.contract.json`, `route.exists` means the final
  response carries route semantics at all.
- For nullable routed final outputs, `route.exists` stays `true`,
  `behavior` is `conditional`, `has_unrouted_branch` is `true`, and
  `route.selector.null_behavior` is `no_route`.

The `io` block has these fields:

- `previous_turn_inputs`: resolved previous-turn input contracts, including
  selector kind, selector text, resolved declaration identity, derived
  contract mode, target, optional shape and schema, and optional binding path
- `outputs`: emitted output contracts, including declaration identity, target,
  derived contract mode, readback mode, whether the output must remain the
  final output, and optional shape and schema
- `output_bindings`: readback binding paths mapped to the owning output
  declaration

For workflow flow artifacts, Doctrine writes one file pair per emitted
entrypoint:

```text
<output_dir>/<entrypoint-relative-dir>/<ENTRYPOINT_STEM>.flow.d2
<output_dir>/<entrypoint-relative-dir>/<ENTRYPOINT_STEM>.flow.svg
```

For skill-package output, Doctrine writes one emitted tree per package
entrypoint:

```text
<output_dir>/<entrypoint-relative-dir>/SKILL.md
<output_dir>/<entrypoint-relative-dir>/<emit-relative-path>.md
<output_dir>/<entrypoint-relative-dir>/<bundled-relative-path>
```

Important package rules:

- `SKILL.prompt` compiles to `SKILL.md`.
- The directory that contains `SKILL.prompt` is the package source root.
- `emit:` may add extra package-relative `.md` files from prompt-authored
  `document` declarations.
- Package-local prompt imports may resolve from that source root before
  Doctrine falls back to repo-wide prompt roots.
- Any bundled file that is not a `.prompt` file emits under the same relative
  path from that source root, byte for byte.
- Bundled agent prompts under `agents/**/*.prompt` emit compiled markdown
  companions under the same relative paths, with `.prompt` replaced by `.md`.
- Other files in the same `agents/` tree still emit as ordinary bundled files.
- `SKILL.md` is compiler-owned emitted output, so authored bundled files may
  not collide with that path.

Concrete shipped examples:

```text
examples/07_handoffs/build/project_lead/AGENTS.md
examples/07_handoffs/build/research_specialist/AGENTS.md
examples/07_handoffs/build/writing_specialist/AGENTS.md
examples/115_runtime_agent_packages/build/writer_home/AGENTS.md
examples/115_runtime_agent_packages/build/editor_home/SOUL.md
examples/115_runtime_agent_packages/build/editor_home/references/style.txt
examples/79_final_output_output_schema/build/repo_status_agent/final_output.contract.json
examples/79_final_output_output_schema/build/repo_status_agent/schemas/repo_status_final_response.schema.json
examples/119_route_only_final_output_contract/build/route_only_final_output_contract_demo/final_output.contract.json
examples/120_route_field_final_output_contract/build/writer_route_field_final_output_demo/final_output.contract.json
examples/121_nullable_route_field_final_output_contract/build/writer_nullable_route_field_final_output_demo/final_output.contract.json

examples/73_flow_visualizer_showcase/build/AGENTS.flow.d2
examples/73_flow_visualizer_showcase/build/AGENTS.flow.svg

examples/95_skill_package_minimal/build/SKILL.md
examples/122_skill_package_emit_documents/build/references/query-patterns.md
examples/123_skill_package_emit_documents_mixed_bundle/build/agents/reviewer.md
examples/96_skill_package_references/build/references/checklist.md
examples/97_skill_package_scripts/build/scripts/greet.py
examples/99_skill_package_plugin_metadata/build/.codex-plugin/plugin.json
examples/100_skill_package_bundled_agents/build/agents/cold_reviewer.md
examples/100_skill_package_bundled_agents/build/agents/openai.yaml
examples/103_skill_package_binary_assets/build/assets/icon.png
```

Runtime Markdown shape for ordinary outputs:

- This is emitted Markdown layout only. It does not add or change input-side
  syntax.
- A simple `TurnResponse` ordinary output with only `Target`, `Shape`, and
  `Requirement` renders as a short bullet contract.
- Richer single-artifact ordinary outputs still render a grouped
  `Contract | Value` table.
- A `files:` output renders the same contract table, then an `Artifacts`
  table.
- Table-friendly sections such as `current_truth`, titled `properties`,
  parseable `notes`, and `support_files` now render as tables.
- If `structure:` only needs titled section summaries, Doctrine renders a
  compact `Required Structure:` list.
- `structure:` still renders an `Artifact Structure` section when it needs a
  preamble, a summary table, or detail blocks.
- Compiler-owned `* Binding` wrappers may collapse when they only repeat one
  direct child section and add no keyed content of their own.
- If an `output target` binds `delivery_skill:`, ordinary output contracts
  render one `Delivered Via` row after `Target` and before target config rows.

Single-artifact example:

```md
### Review Comment

- Target: Turn Response
- Shape: Comment
- Requirement: Required
```

Target-owned delivery example:

```md
### Ledger Note

| Contract | Value |
| --- | --- |
| Target | Ledger Note Append |
| Delivered Via | `ledger-note-delivery` |
| Ledger ID | `current-ledger` |
| Shape | Markdown Document |
| Requirement | Advisory |
```

File-set example:

```md
### Lesson Manifest Output

| Contract | Value |
| --- | --- |
| Target | File Set |
| Requirement | Required |

#### Artifacts

| Artifact | Path | Shape |
| --- | --- | --- |
| Built Lesson | `lesson_root/_authoring/lesson_manifest.json` | Lesson Manifest JSON |
| Validation File | `lesson_root/_authoring/MANIFEST_VALIDATION.md` | Markdown Document |
```

Readable list block details:

- Detailed `sequence`, `bullets`, and `checklist` renders no longer add helper
  kind lines such as `_ordered list_` or `_unordered list_`.
- If the list has a title, Doctrine keeps the nested heading and then renders
  the list.
- If the list has no title, Doctrine renders the list directly in the parent
  section with no extra heading.
- The authored key still exists for inheritance, refs, and overrides even when
  the title is missing.

Authoring example:

```prompt
workflow SharedGuide: "Guide"
    read_first: "Read First"
        sequence steps:
            "Read `home:issue.md` first."
            "Then read this role's local rules, files, and outputs."

    shared_rules: "Shared Rules"
        bullets rules:
            "Use `home:issue.md` as the shared ledger for this run."
            "Leave one short saved note only when later readers need it."

    titled_examples: "Titled Examples"
        sequence read_order: "Read Order" advisory
            "Read the issue."
            "Read the repo status."

        bullets evidence: "Evidence"
            "Read the current status."
            "Read the latest validation notes."
```

Rendered Markdown:

```md
## Guide

### Read First

1. Read `home:issue.md` first.
2. Then read this role's local rules, files, and outputs.

### Shared Rules

- Use `home:issue.md` as the shared ledger for this run.
- Leave one short saved note only when later readers need it.

### Titled Examples

#### Read Order

_Advisory_

1. Read the issue.
2. Read the repo status.

#### Evidence

- Read the current status.
- Read the latest validation notes.
```

Concrete shipped proof:

- `examples/113_titleless_readable_lists`

First-class IO wrapper titles:

- If an `inputs` or `outputs` wrapper section omits its title and the body
  resolves to exactly one direct declaration, Doctrine lowers the wrapper into
  that declaration's heading.
- In inherited `override key:` forms, omitting the title keeps the parent
  heading.
- If the wrapper body has multiple direct refs or keyed child sections,
  Doctrine fails loud instead of guessing.
- The omitted wrapper adds no second heading. The direct declaration body
  renders under the one child-owned heading.

Authoring example:

```prompt
input LessonsIssueLedger: "Lessons Issue Ledger"
    source: File
        path: "catalog/lessons_issue_ledger.json"
    shape: "JSON Document"
    requirement: Required

inputs SectionDossierInputs: "Your Inputs"
    issue_ledger:
        "Use this ledger to track repeated section issues."
        LessonsIssueLedger
```

Rendered Markdown:

```md
## Your Inputs

### Lessons Issue Ledger

Use this ledger to track repeated section issues.

- Source: File
- Path: `catalog/lessons_issue_ledger.json`
- Shape: JSON Document
- Requirement: Required
```

Concrete shipped proof:

- `examples/117_io_omitted_wrapper_titles`

`emit_docs` does not emit `AGENTS.contract.json`.
It may emit `final_output.contract.json` beside `AGENTS.md` when an agent
declares `final_output:`, a review contract, or a resolved previous-turn
input contract.

For structured final outputs:

- `output schema` is the only source of truth for payload fields and the
  optional example object.
- For a local closed string vocabulary inside `output schema`, prefer
  `type: enum` plus `values:`.
- In the first cut, legacy `type: string` plus `enum:` still compiles.
  Both forms emit the same lowered string-enum schema file.
- Doctrine lowers that schema to the OpenAI-compatible wire shape during
  compile.
- When an authored `example:` is present, Doctrine validates it against the
  lowered schema before it renders Markdown.
- The emitted `AGENTS.md` final-output section is the shipped human-facing
  contract.
- The emitted payload contract lives at
  `schemas/<output-slug>.schema.json` beside `AGENTS.md`.
- The emitted `final_output.contract.json` companion carries the top-level
  `route` and `io` blocks plus final-output and review-control metadata such
  as declaration identity, carrier fields, split final-response fields, and
  `control_ready`.
- `python -m doctrine.validate_output_schema --schema ...` validates that
  emitted file with Draft 2020-12 plus Doctrine's OpenAI subset checks.
- `uv run --with openai python -m doctrine.prove_output_schema_openai --schema ... --model ...`
  runs the live OpenAI acceptance proof against that same emitted file.

## How To Read `emit_flow` Output

The graph is compiler-owned. Doctrine extracts the structure from the shipped
I/O model and workflow-law semantics; it does not scrape emitted Markdown.

The generated graph includes:

- input nodes for declared `input` and `inputs` surfaces
- agent nodes for the shared runtime frontier in the resolved entrypoint:
  direct concrete agents plus imported runtime-package roots
- output nodes for declared `output` and `outputs` surfaces
- consume edges from inputs to agents
- produce edges from agents to outputs
- labeled route edges between agents when authored routing is part of the turn
- currentness, invalidation, and `trust_surface` notes on output nodes when
  workflow law binds them
- section groupings for shared inputs, local inputs, route-first agent
  handoffs, shared outputs or carriers, and local outputs

Reading guidance:

- `.flow.d2` is the deterministic, diff-friendly source artifact.
- `.flow.svg` is the convenience render of the same graph for browsing.
- when route edges exist, the agent section renders as a route-first lane:
  the first routed owner anchors the main lane, loop-backs stay attached to
  that lane, and additional routed starts or standalone agents render as
  secondary stacks instead of one flat strip
- If you care about reviewable truth in version control, inspect `.flow.d2`
  first.

## Verify The Surface

When you change shipped language behavior or checked-in emit proof, run the
same verification path the repo uses:

```bash
make verify-examples
```

For one manifest-backed example:

```bash
uv run --locked python -m doctrine.verify_corpus --manifest examples/73_flow_visualizer_showcase/cases.toml
```

If you changed emit diagnostics or the emit CLI error surface, also run:

```bash
make verify-diagnostics
```

The canonical checked-in build proofs live in `build_ref/` trees and may
include compiled Markdown, emitted structured-output schema files,
`SKILL.md` package trees, and target-scoped flow artifacts. `build_ref/` is
verifier-owned checked-in proof, not part of Doctrine's public authoring
model.
Representative checked-in proofs live in:

- `examples/79_final_output_output_schema/build_ref/repo_status_agent/schemas/repo_status_final_response.schema.json`
- `examples/119_route_only_final_output_contract/build_ref/route_only_final_output_contract_demo/final_output.contract.json`
- `examples/115_runtime_agent_packages/build_ref/writer_home/AGENTS.md`
- `examples/115_runtime_agent_packages/build_ref/editor_home/SOUL.md`
- `examples/95_skill_package_minimal/build_ref/SKILL.md`
- `examples/100_skill_package_bundled_agents/build_ref/agents/cold_reviewer.md`
- `examples/73_flow_visualizer_showcase/build_ref/AGENTS.flow.d2`
- `examples/73_flow_visualizer_showcase/build_ref/AGENTS.flow.svg`
- `examples/36_invalidation_and_rebuild/build_ref/AGENTS.flow.d2`
- `examples/36_invalidation_and_rebuild/build_ref/AGENTS.flow.svg`

## Troubleshooting

Common emit failures:

- `E501` unknown emit target: the requested target name is not defined in
  `pyproject.toml`.
- `E503` or `E504`: Doctrine could not find or load the emit config. Run from
  the repo root or pass `--pyproject`.
- `E510`: the target entrypoint does not match the emitter surface.
- `E514`: the target entrypoint is not under a `prompts/` tree, so Doctrine
  cannot preserve the relative output layout.
- `E515`: the pinned D2 dependency is missing. Run `make setup`.
- `E516`: `.flow.d2` was written, but the pinned SVG renderer failed. Inspect
  the `.flow.d2` source and the command output, then rerun after fixing the
  local Node or D2 problem.
- `E517`: `emit_flow` was invoked with both configured-target mode and direct
  mode, or with neither mode.
- `E518`: direct `emit_flow` mode omitted either `--entrypoint` or
  `--output-dir`.

For the full stable error catalog, use
[COMPILER_ERRORS.md](COMPILER_ERRORS.md).
