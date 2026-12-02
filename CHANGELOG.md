# Changelog

All notable Doctrine release changes live here.
This file is the portable release history. `docs/VERSIONING.md` is the
evergreen policy guide.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## Unreleased

## v6.1.3 - 2026-12-02

Release kind: Non-breaking
Release channel: stable
Release version: v6.1.3
Language version: unchanged (still 6.0)
Affected surfaces: `doctrine build <selector>` and `doctrine check <selector>` no longer fail with `E638` on valid links to files compiled by other homes; `E638` now runs only on whole builds, matching `W310`. Selected builds still check dead links (`E636`). Emitted skill-package receipts record `package_version` 6.1.3.
Who must act: no one.
Who does not need to act: every project; whole builds and checks behave the same as on 6.1.2.
Upgrade steps: none required. To pick it up, move a pinned dependency to `doctrine-agents==6.1.3`.
Verification: `uv run --locked python -m unittest tests.test_release_flow tests.test_package_release && make verify-package`
Support-surface version changes: package metadata 6.1.2 -> 6.1.3; distribution name `doctrine-agents` unchanged; Doctrine language unchanged at 6.0.

### Selected-build raw link check

- Restricted `E638` (`Raw guidance link`) to whole builds (`whole=True`) in `doctrine/home_commands.py` (#186). A selected build only compiles its selected homes, so checking `E638` there rejected valid links to files built elsewhere in the project.
- Selected builds keep `E636` dead-link checking, and whole builds continue enforcing both `E638` and `W310`.

## v6.1.2 - 2026-11-24

Release kind: Non-breaking
Release channel: stable
Release version: v6.1.2
Language version: unchanged (still 6.0)
Affected surfaces: the first line of every built member, titled-agent and team folder file changes its wording; `doctrine load` counts the member line 2 characters longer and the team line 4. Emitted skill-package receipts record `package_version` 6.1.2.
Who must act: no one; a project with a home within about 10 characters of its load limit trims it or raises the limit when it upgrades.
Who does not need to act: every other project; a rebuild rewrites each folder file's first line and nothing else.
Upgrade steps: none required. To pick it up, move a pinned dependency to `doctrine-agents==6.1.2` and rebuild.
Verification: `uv run --locked python -m unittest tests.test_release_flow tests.test_package_release && make verify-package`
Support-surface version changes: package metadata 6.1.1 -> 6.1.2; distribution name `doctrine-agents` unchanged; Doctrine language unchanged at 6.0.

### Home opening lines

- The line that opens a member's or a titled agent's folder file no longer says
  the folder alone makes a session the agent. It now reads "If you were started
  in this folder as the growth pod's QA, you are it. If not, this only describes
  that role." A session only opened in that folder (a person's own chat, a
  helper) is not the agent, and the old line told it it was.
- The team folder line reads "If you work as one of the agents there, it is part
  of who you are. If not, it only describes them." for the same reason.
- Every built folder file changes in its first line: the member line is 2
  characters longer, the team line 4, which `doctrine load` counts.

## v6.1.1 - 2026-11-21

Release kind: Non-breaking
Release channel: stable
Release version: v6.1.1
Language version: unchanged (still 6.0)
Affected surfaces: `doctrine where` runs faster (it works out each home's levels and files once); its output is unchanged. Emitted skill-package receipts record `package_version` 6.1.1.
Who must act: no one.
Who does not need to act: every project; builds, checks and `where` output are the same as on 6.1.0.
Upgrade steps: none required. To pick it up, move a pinned dependency to `doctrine-agents==6.1.1`.
Verification: `uv run --locked python -m unittest tests.test_release_flow tests.test_package_release && make verify-package`
Support-surface version changes: package metadata 6.1.0 -> 6.1.1; distribution name `doctrine-agents` unchanged; Doctrine language unchanged at 6.0.

### Faster `where`

- `doctrine where` no longer recomputes every home's loaded levels and resolved file references for each file it
  checks. On a project with 144 homes one lookup went from about 42 seconds to about 6, with identical output.

## v6.1.0 - 2026-11-08

Release kind: Non-breaking
Release channel: stable
Release version: v6.1.0
Language version: unchanged (still 6.0)
Affected surfaces: `[tool.doctrine.check]` gains `raw_links` and `reference` (exact names, folders, root paths, root folders, and `*` name endings), `doctrine build` and `doctrine check` gain the opt-in raw-link check, the compiler error and warning catalogs gain `E638`, `E639` and `W310`, emitted skill-package receipts record `package_version` 6.1.0, the shipped example corpus gains `207_reference_links`, and the curated `doctrine-learn` skill gains one sentence.
Who must act: no one; a project that wants the check turns it on with `raw_links = "error"` and names its reference kinds in `reference`.
Who does not need to act: every project that does not set `raw_links`, which builds exactly as on 6.0.0.
Upgrade steps: none required. To use the check, add `raw_links = "error"` and a `reference` list to `[tool.doctrine.check]` (see `docs/EMIT_GUIDE.md`), run `doctrine check`, and either build each file `E638` names from source or name its kind in `reference`.
Verification: `uv sync && npm ci && make verify-examples && make verify-diagnostics && make verify-package`
Support-surface version changes: package metadata 6.0.0 -> 6.1.0; distribution name `doctrine-agents` unchanged; Doctrine language unchanged at 6.0.

### Raw-link check

- Projects can opt in to `E638` to check that linked Markdown is built or
  named as reference. `W310` warns about a reference entry no compiled link uses.
- A `reference` entry that starts with `*`, such as `*-record.md`, names every
  file whose name ends with the rest. `*.md` and other globs stay refused.

## v6.0.0 - 2026-11-08

Release kind: Breaking
Release channel: stable
Release version: v6.0.0
Language version: 5.7 -> 6.0
Affected surfaces: the Doctrine language (teams, homes, members, classes, values, rosters, details, `inherit`, `drop` and `super` in roles, `override member`, shared `file` declarations, Markdown-backed declarations and skill packages, and passages with values), the `doctrine` command line (`build`, `check`, `where`, `diff`, `load`, `classes`, `sources` and `import`, with `--rev`, `--with`, `--out` and JSON reports), `HOMES.contract.json` and `TEAM.contract.json`, project-built skills, the compiler error and warning catalogs, emitted skill-package receipts, the shipped example corpus through `206`, and the curated `doctrine-learn` skill.
Who must act: projects on Doctrine 5.x that inherit head prose, typed fields or routes, split a code fence across prose strings, use a key that is now a keyword, declare their own `output target Message`, run `doctrine build --check`, or keep emitted Markdown, render contracts or skill receipts in their tree.
Who does not need to act: runtimes that only load emitted files, and projects already pinned to a Doctrine commit made after language 6.0 merged on November 7, 2026.
Upgrade steps: follow "Upgrade To Language 6.0" in `docs/VERSIONING.md`. (1) Account for each inherited head prose, typed field, role and route with `inherit` or `drop <key>: "Reason"`. (2) Put each code fence in one `"""` string or a `code` block. (3) Regenerate saved Markdown and render contracts. (4) Rename keys that collide with the new keywords. (5) Rename a project `output target Message`. (6) Replace `doctrine build --check` with `doctrine check`, and run a whole build before a selected one. Then emit each skill package again so its receipt records `6.0.0`.
Verification: `uv sync && npm ci && make verify-examples && make verify-diagnostics && make verify-package`
Support-surface version changes: Doctrine language 5.7 -> 6.0; package metadata 5.1.0 -> 6.0.0; distribution name `doctrine-agents` unchanged; `HOMES.contract.json` stays `format_version: 1` and adds `hashes`.

### Project build, skills and passages

- A passage can read `{{value:key}}`, and each marker gives its own values:
  `{{passage:Name(key: "value")}}`. A missing or unused value fails with `E662`,
  and a marker line that doesn't parse fails with `E663`.
- A bundled skill file keeps its executable bit, in project builds and standalone
  emits. `check` calls a built copy with the wrong bit stale.
- A check counts a file without a header as built when the contract committed at
  `HEAD` records its hash, and a file exactly as the build writes it is never
  "edited". A working tree whose contract lags its last commit no longer shows
  hand edits.
- `E636` checks links in project-built skills, in `SKILL.md` and bundled Markdown alike.
  `doctrine where` names the folder a skill installs at, where it said it reached 0 homes.
- Projects can declare passages once and place them in Markdown-backed skills and shared files.
  The near-copy check (`W301`) now reads project-built skills too, and counts a
  passage once, where it is declared.
- The near-copy check (`W301`) skips Markdown headings. A case log whose
  sections share an instruction file's titles no longer warns.
- A `--rev` build counts a link target the checkout has, as a build in place
  does, and reads each revision file once, so a build of a large project from
  a commit takes about half the time.

- Skill packages can take their `SKILL.md` from a Markdown file and keep its bytes.
- Doctrine now depends on PyYAML (`pyyaml>=6,<7`) to read that file's frontmatter into the package's
  name and description.

- Project builds can install skills with homes. The homes contract adds hashes
  for files without a Doctrine header so builds and checks catch hand edits.

### Build report

- `build --json` prints the same report as `check --json`, with its errors and
  warnings, plus what it wrote, left unchanged or removed. A failed check exits 1
  without writing, as before.

- Shared files can take their body from a Markdown page, with checked section links and the page kept as written.

### Rosters

- A roster with an empty title renders no heading of its own, so it can be the
  whole body of a section that already names it.

### Team homes

- The line that opens a team's folder file no longer uses the team's title. It
  now reads "If yours started there, it is part of who you are. If not, it only
  describes the agents there." A title such as a company name made the old line
  ("you are a member of ...") read wrong.

### Role paragraphs

- Children and members can add role paragraphs and place inherited ones in order.
- A role block can drop an inherited paragraph with `drop <key>: "reason"`.

### Class hierarchy teaching

- Learn how classes fit together through one small company and its teams.

### Case and section links

- Link a sentence to a case or to a section in a built shared file. The build
  checks the target and its heading, and writes a path for each home.

### Shared files

- A `file` without a body can link to a folder. The folder must exist and
  cannot be loaded.
- Name shared files and link to them or ask a role to read them first. Files
  without bodies stay on disk; files with bodies are written by the build.
- Load reports count hand-written levels and Claude imports. They list
  on-demand text and shared file sizes. `doctrine diff --base-tree` reports
  changes to shared files. `doctrine where` and `W301` read kept files.

### Class inspection

- `doctrine classes` shows class trees, reads, slots, changes, and the sources
  of an agent's sections and values. It can also print JSON or a Mermaid diagram.
- Class trees, views, and diagrams show shared files a class loads or links.

### Abstract agent titles

- Abstract agents can have a title that describes the class without adding it
  to a home.

### Super in overrides

- Use `super` on its own line in an override to keep the parent's text and add
  to it. `E614` reports a `super` outside an override.
- Role paragraph overrides also accept `super`.

### Quotes

- Quotes keep free words after the date and render without added parentheses.
- Markdown import turns matching dated quotes into typed quotes and lists long quotes left as prose.

### Scope lines

- `doctrine build` writes who a team, member, or titled plain agent file is for.
  The agent linter flags prose about how files load.

### Fixed

- `W301` no longer warns about near copies between two kept files.
- Teams keep named inherited slots and overrides in the order written.
- Doctrine Learn explains how to keep shared-file links working after import.
- The parse error for a multi-paragraph role explains how to key paragraphs.
- Doctrine Learn explains how to cut the load from shared start-up files.
- Load reports include existing files linked from files loaded at startup.
- Codex load headlines show the bytes in files to read first.
- CLI help explains every command and flag. Doctrine Learn points to the build
  command, gives one path for landing a lesson, and uses portable links.
- Commands that select homes use the only home target when it has plain agents and no team, so `--target` is no longer needed there.
- Markdown imports work in revision checks and can point to built files. Load
  rules keep declared symlink paths, and flow links point to the built files.
- Revision checks accept links to folders. Codex lists a read-first file only
  once in each load report.
- Shared files keep their declared paths through symlinks. Builds catch output
  collisions, and selected checks follow links between built files.
- Revision checks find links in the requested commit. Load reports count each
  file once, show only files the runtime loads, and omit loaded files from
  on-demand lists.
- Load reports skip missing imports. Builds ignore handles in prose and report
  all dead links at once. Shared-file links render in emitted docs and diagrams.
- Builds and checks report `E636` when a compiled file points to a missing file.
- Set `file_limit` for a runtime to get a `W309` warning when one compiled
  level file is too long.
- Markdown-backed declarations keep runtime import lines and move their paths
  with the text. `doctrine import` also keeps those lines. `E654` is retired.
- Role paragraphs reject repeated keys and keep their author in `where`.
  An agent cannot drop every role paragraph.
- Markdown import keeps extra space after bold leads, leaves quotes in bold leads
  and code spans, and lists long quotes one line at a time outside code spans.
- Parse errors point out a string ended by a stray quote and clip long source lines.
- A member override without a role keeps the inherited class and title. It can
  patch the class and set a new title. A replacement with a role keeps the
  inherited title when no new title is given.
- Plain agent homes now use the same runtime file names and links as team members.
- Overrides keep cases in inherited sections and guards, and report conflicting case patches.
  Diff reports cases dropped by one member even when other members keep them.
- Overrides keep cases written in inherited bodies. A team or member can add a case by path,
  replace one with `override`, or remove one with `drop` and a reason.
- Shared cases can use agent and team values. Cases that read those words or
  hold a roster go to each home's `DETAILS.md`, including words read through refs.
  `E621` is retired.
- `doctrine where` finds values before the text that reads them, shows a close
  sentence when there is no exact match, and searches the last commit when the
  working source has errors. JSON adds `closest`.
- `W302` compares rendered text, so different words from a shared declaration
  do not cause a double-load warning. `W306` says when a home is over budget.
- `doctrine diff` shows each declaration's share of a home's change. JSON
  keeps the total `delta` and adds the declaration's `own` share.

### Markdown import (6.0.0; language 6.0)

- Import writes prose in triple quotes, shortens keys, and reports when `--check` matches.
- A role can hold keyed paragraphs that children and members can drop or override.
- `doctrine import` prints agent or workflow source from a Markdown file.

### Messages (6.0.0; language 6.0)

- A `Message` output renders the same prose for the sender and receiver. The
  receiver may list it in `inputs:`. `W303` reports a message with no reader.
- `Message` is a built-in output target. Rename any project's own
  `output target Message` and its references.

### Provenance (6.0.0; language 6.0)

- `quote` records words and their source. Named and inline quotes render with
  their speaker and date. `sources` lists citations and home reach. `W305`
  reports unused named quotes.
- `person` names owners with declaration refs or file globs. `check` validates
  ownership lists. `diff` reports changed owned declarations and people, using
  owners from both sides of the comparison.

### Reach (6.0.0; language 6.0)

- Rules can select teams, member keys, and home paths. `requires load` and
  `forbids load` check the full always-on load in `build`, `check`, and
  `emit_docs`. `RULE006` and `RULE007` name missing and forbidden text.
- `diff` compares source hashes and home loads against a revision or project
  tree. It lists changed files, details sizes, reach, and new wildcard sections.
  JSON lists each reached home's size change. A base that cannot compile
  exits 2. Source hashes include Markdown `from` files and ignore source line moves.
  Team names select their member homes too. Removed homes keep their causes,
  and a template member edit counts once, under its abstract team. Only source
  edits count as declaration changes. New sections come from homes on both sides
  and list only selected homes that load them.
- `where` finds the source and home reach of a sentence, ignoring case and
  whitespace. Text and JSON name the source section and the homes it reaches.
- Project checks warn on near copies (`W301`), double loads (`W302`), and
  unused values (`W304`). Projects can disable warning codes. JSON near-copy
  findings include every example pair. Near-copy checks read each `from` file
  once. Read value keys count in both defaults and overrides in the home's lookup chain.
- The agent linter can review changed declarations against a reached home.
  Its three new findings cover repeated lessons, added rules beside a
  judgment, and changes that contradict a parent.

### Homes and load (6.0.0; language 6.0)

- Team targets emit home trees, runtime files, and `TEAM.contract.json`.
  Whole builds record paths in `HOMES.contract.json` and remove obsolete files.
  A record with a merge conflict counts as missing and is rebuilt.
  Every built Markdown file guards hand edits, including plain agents.
  Equal bytes skip writes; atomic writes follow the umask. Legacy emit output
  stays the same and rejects details without companions.
- `details` moves longer cases into local or shared companions. A paragraph
  can hold details. Shared companions keep their owner's words and headings.
  Skills and output structures reject details with `E620`.
- Runtime settings and `budget:` measure externals plus each loaded level.
  `build` writes without running rules or failing budgets; `check` judges them.
  Selected launches compile only their homes and shared levels. Bad budgets,
  runtime settings, and missing externals cannot stop a build. Unselected team
  and plan errors cannot stop it either. Selected builds do not compare shared
  companions. Malformed settings report `E632`. Role budgets
  serve as defaults. Unknown runtime settings fail loudly.
- `load` reports team and member homes, loaded files, source sizes, and drop
  reasons. Nested entries count each line once. `check --json` returns findings.
- The `doctrine` and `doctrine-agents` scripts share the CLI. Build selectors,
  `--force`, `--out`, `--rev`, and `--with` control home builds.
  A team name selects the team and its members; a member build writes no contract.
- Relative links from Markdown-backed declarations follow their text into
  each home. Footnotes and prose keep their text. Hand-edit reports name
  Markdown sources and heading lines.
  Rename `budget` and `details` keys where their new forms start.
- `build` checks rules, budgets, and hand edits before writing. It fails for
  over-budget homes, bad settings, and missing externals. A selected build
  requires current loaded levels and linked files, and fails if a parent fails.
- `check` takes selectors and reports files that are not current. It replaces
  `build --check`. `load` marks missing runtime files and reports `on_disk` in JSON.


### Values and teams (6.0.0; language 6.0)

- `values:` supplies words to shared prose. Late `{{agent:key}}` and
  `{{team:key}}` roots read each final home's values and facts. Missing
  values name every blank and reading site. Cycles and fact assignments fail.
- `team` and `member` add shared folders, member refs, and overlays with an
  implied `inherit *`. Team doctrine stays in the team's own file.
- A team reads its parent teams before the teams above it by folder, so a
  class's default beats a folder's value.
- `roster` builds tables from direct members, then adds static rows.
- Markdown-backed abstract agents and workflows read keyed headings from
  `from "path.md"`. Both support the shared patch language. Workflow keys
  support checked title refs. Reserved agent heading keys get a final `_`,
  so `## Skills` uses `skills_` and keeps its heading.
- New errors are `E601` to `E604`, `E606`, `E608`, `E609`, and `E652` to `E654`.
  Rename `member` and `home` agent slots, and `values` and `roster` keys
  where their new forms can start.

### Prose and patches (6.0.0; language 6.0)

- Each authored prose string renders as its own paragraph, including list items.
  Put a whole code fence in one triple-quoted string or a `code` block; a fence
  split across strings fails with `E605`. Readable blocks print metadata only
  when they carry a requirement or `when`.
- `paragraph key:` gives prose an address and an optional run-in title.
- Children must account for head prose, roles, and typed agent fields.
  Use `inherit preamble`, `inherit role`, or `inherit inputs` to keep them.
  `drop key: "Reason"` removes an inherited item. `inherit *` keeps the rest
  in parent order, with overrides in their parent positions. Plain roles and
  typed fields stay where written. Dotted patches reach sections, slots, and
  paragraphs. Inherited roles keep refs in their parent module. Several
  `decision:` fields form one inherited item.
- A lone `.prompt` module inside a prompt root is a one-file flow when no
  flow entrypoint sits above it. `E206` is retired; roles keep their authored
  position. New errors are `E134`, `E605`, and `E610` to `E613`.
- Rename `drop` and `paragraph` keys where their new forms can start.
- See `docs/VERSIONING.md` for the four breaking changes and upgrade steps.

### Added
- Top-level `receipt Name[Parent]?: "Title"` declarations. Receipts list
  required typed fields with builtin scalar (`string`, `integer`, `number`,
  `boolean`), declared `enum`, `table`, `schema`, or another declared
  `receipt`. `list[Type]` marks a repeating field. Receipts use the
  explicit `[Parent]` inheritance model shared with `output`, `workflow`,
  and `document`: inherited fields must be accounted for with
  `inherit <key>` or `override <key>: <Type>`.
- Skill package `host_contract:` may now write `receipt key: <ReceiptRef>`
  to point a slot at a top-level `receipt` declaration. The inline
  `receipt key: "Title" + fields` form still works.
- `SKILL.contract.json` records receipt-by-reference slots with the slot
  key, the canonical receipt name, and a lowered `fields` map keyed by
  field name. Each lowered field carries its `kind` (`builtin`, `enum`,
  `table`, `schema`, or `receipt`).
- New compile errors: `E544` (invalid receipt declaration: empty body,
  duplicate field key, missing or extra inherit/override accounting,
  invalid field type, inheritance cycle, or receipt-of-receipt cycle) and
  `E545` (receipt-by-reference slot does not resolve to a top-level
  receipt). Existing `E535` now also fires when `host_contract:` declares
  the same slot key twice.
- New example `150_receipt_top_level_decl` covers a reusable top-level
  receipt with inheritance plus a package that points three receipt slots
  at top-level receipts by name, including one imported through an alias.
- Top-level `stage Name: "Title"` declarations bind a graph node to an
  owner skill, optional `lane: EnumName.member`, optional `supports:`
  block, optional `applies_to:` skill-flow list, optional `inputs:` map,
  optional `emits: ReceiptRef`, required `intent:` and
  `advance_condition:`, optional `id:`, `risk_guarded:`, and
  `forbidden_outputs:`, plus a closed `checkpoint:` value set
  (`durable`, `review_only`, `diagnostic`, `none`; default `durable`).
  Durable stages must declare `durable_target:` and `durable_evidence:`.
  Ordinary stage validation checks that each `applies_to:` ref resolves to a
  top-level `skill_flow` and that the resolved flow does not repeat. Graph
  compile also checks that reached stages list every reaching flow.
- Top-level `skill_flow Name: "Title"` declarations register graph flow names
  so receipt route targets can resolve `flow FlowName`. The unreleased graph
  slice now also ships the full `skill_flow` body described below.
- Top-level receipts may declare `route <key>: "Title"` fields whose
  choices target `stage <Name>`, `flow <Name>`, or the closed sentinel
  set `human`, `external`, or `terminal`. Route fields lower into a
  deterministic per-receipt `routes:` metadata map.
- `SKILL.contract.json` adds a `routes:` block on each receipt-by-ref
  slot whose receipt declares route fields. Each route entry carries
  `title` plus `choices` keyed by choice name; each choice records
  `title`, `target_kind` (`stage`, `flow`, or `sentinel`), and `target`
  (canonical declaration name or sentinel keyword). Receipt-by-ref slots
  also add a conservative `json_schema` object. It includes the receipt
  data fields plus each route key as a required string enum property over
  the authored choice keys.
- New compile errors: `E546` (stage owner is not a declared skill),
  `E547` (stage support is not a declared skill), `E548` (stage input
  type is invalid), `E549` (stage emit type is invalid), `E559`
  (invalid stage declaration: missing required field, duplicate
  scalar/support/input, support repeats owner, bad `applies_to:` block or
  ref, bad lane member ref, bad checkpoint value, or durable checkpoint
  missing target/evidence), and `E560` (receipt route target stage or
  flow does not resolve).
- New examples `151_stage_basics` and `152_receipt_stage_route` cover
  the typed-fields stage surface, the five receipt route target forms,
  and one focused negative case for each new error code.
- Top-level `skill_flow Name: "Title"` now supports the full flow-local
  body. The optional `start: NodeRef` and `approve: SkillFlowRef` lines
  bind the entry node and the approve handoff. `edge Source -> Target:`
  blocks accept `route: <ReceiptRef>.<route_field>.<choice>`, optional
  `kind:` from the closed `normal`/`review`/`repair`/`recovery`/
  `approval`/`handoff` set, optional `when: <EnumName>.<member>`, and a
  required `why:` reason. A `repeat <Name>: <FlowRef>` block declares a
  repeat node with required `over:`, `order:` (`serial`, `parallel`, or
  `unspecified`), and `why:`. `variation <name>: "Title"` blocks may
  carry `safe_when: <EnumName>.<member>`. `unsafe <name>: "Title"` and
  `changed_workflow:` (with `allow provisional_flow` and closed `require`
  keys `nearest_flow`, `difference`, `safety_rationale`) lower into
  compiler-owned facts only.
- The compiler resolves edge endpoints against top-level `stage`,
  top-level `skill_flow`, and local repeat names; checks the local DAG;
  binds edges to typed receipt route choices and enforces the strict
  default that a routed source stage must bind the exact route choice on
  every edge whose target the receipt route choice names; enforces local
  enum-branch coverage from one source; resolves `repeat over:` against
  top-level `enum`, `table`, or `schema`; and checks repeat-name
  shadowing and uniqueness.
- New compile error: `E561` (invalid skill flow). Existing `E551` and
  `E552` keep their emit-target source-id/root meanings. `E560` keeps
  its receipt route target meaning.
- New examples `153_skill_flow_linear`, `154_skill_flow_route_binding`,
  `155_skill_flow_branch`, and `156_skill_flow_repeat` cover the
  flow-local DAG, route binding, branches plus variations plus
  changed-workflow facts, and repeats. Each manifest includes one
  positive case plus focused `E561` negatives.
- Top-level `skill_graph Name: "Title"` now closes one graph over root
  `stage` and `skill_flow` declarations. The body supports required
  `purpose:`, required `roots:`, optional `sets:`, optional `recovery:`,
  optional `policy:`, and optional `views:`.
- Doctrine now resolves one canonical graph closure object. It closes roots,
  nested flows, repeat targets, reached stages, owner and support skills,
  receipts, route bindings, package ids, recovery refs, and expanded
  stage-edge DAG facts. Repeats may late-bind `over:` to graph-local
  `sets:` on the graph compile path while ordinary agent and skill-package
  compiles keep the older strict local flow rule.
- Added `python -m doctrine.emit_skill_graph` and
  `python -m doctrine.verify_skill_graph`. Graph emit writes
  `SKILL_GRAPH.contract.json`, `SKILL_GRAPH.source.json`,
  `references/skill-graph.json`, graph Markdown views, `.d2`, `.svg`, and
  Mermaid from one resolved closure. Graph verify checks the emitted tree,
  graph receipt, and linked package receipts when they were recorded.
- New errors: `E562` (invalid skill graph), `E563` (invalid skill graph
  target), `E564` (invalid skill graph view path), and `E565` (skill graph
  emit failed).
- New examples `157_skill_graph_closure`, `158_skill_graph_emit`, and
  `159_skill_graph_policy` cover graph closure, graph emit from both
  `AGENTS.prompt` and `SKILL.prompt`, and graph-owned policy failures.
- Top-level `skill` declarations now accept a checked `relations:` block.
  Relation targets must resolve to top-level skills. Relation kinds are
  closed. `require relation_reason` fails missing `why:` lines with `E566`,
  while `warn relation_without_reason` emits `W210` when the strict policy is
  off. Graph closure and graph JSON include reached skill relation facts.
- Skill graphs now support checked `{{skill:Name}}`,
  `{{skill:Name.package}}`, and `{{skill:Name.purpose}}` mentions in
  graph-owned text. `require checked_skill_mentions` fails unknown mentions
  with `E562`; `warn checked_skill_mention_unknown` emits `W204` when strict
  checked mentions are off.
- Graph warning policies now emit real graph warnings `W201` through `W211`
  into graph contracts and graph Markdown. The warning set covers orphan
  stages, orphan skills, shared stage owners, unknown checked skill mentions,
  incomplete branch coverage, receipts without consumers, flows without
  approve routes, stages without risk guards, missing relaxed route bindings,
  missing relation reasons, and manual-only/default-flow conflicts.
- Graph policy relaxers now include `allow unbound_edges`,
  `dag allow_cycle "Reason"`, and `warn branch_coverage_incomplete`. Local
  `skill_flow` compile stays strict by default; the relaxed behavior is graph
  policy owned.
- `GRAPH.prompt` is now a supported graph entrypoint for configured targets,
  direct `emit_skill_graph`, graph verification, and manifest-backed corpus
  proof.
- Graph emit now supports `receipt_schema_dir`, `artifact_inventory`, and
  view-scoped graph output. `SKILL_GRAPH.source.json` records emitted receipt
  schemas, and `verify_skill_graph` checks them.
- Top-level `artifact` declarations now model durable graph targets. Stages
  can own artifacts with `artifacts:` and later stages can read them through
  typed `inputs:`.
- Graph contracts and graph views now carry additional authoring metadata:
  skill `category`, `visibility`, `manual_only`, `default_flow_member`, and
  `aliases`; stage `entry`, `repair_routes`, and `waiver_policy`; and
  graph-path repeat targets backed by graph sets or dotted graph paths.
- New examples `160_skill_graph_relations_mentions`,
  `161_skill_graph_policy_allowances`, `162_skill_graph_negative_cases`,
  `163_skill_graph_authoring_metadata`, and `164_skill_graph_artifacts` cover
  the restored phase 5 graph language and emit surface.
- Updated public graph docs, `docs/LANGUAGE_REFERENCE.md`,
  `docs/VERSIONING.md`, `docs/README.md`, `docs/WARNINGS.md`,
  `docs/COMPILER_ERRORS.md`, `examples/README.md`, and the shipped
  `doctrine-learn` skill so release truth matches examples `150` through
  `164`.
- Removed the VS Code extension, which Cursor also used.

### Fixed

- A literal condition or arm no longer crashes the compiler. `active when true`
  with no `current` line gives `E331`. A literal `route_from` arm, `match` arm,
  or review `when` line gives the normal error for that spot, with a line number.
- A titled agent slot with no body, such as `notes: "Notes"`, gives `E105`
  instead of a crash.
- `doctrine load` says when a home has no file for a runtime. A plain agent
  writes only `AGENTS.md`, so the report no longer shows `0 of 150,000` for Claude.
- `doctrine build` rejects `details` in a sibling `SOUL.prompt` with `E620`, as
  `emit_docs` does. The text used to land in `SOUL.md` under a stray heading.
- `make verify-skill-examples` builds the skills and checks their Markdown. It
  used to scan folders with no Markdown and pass on nothing. It now fails if it
  finds no blocks.
- `SKILL.source.json` and `SKILL_GRAPH.source.json` no longer record where the
  machine that built them keeps the project. Inside the project, their paths are
  relative, so the same source gives the same receipt in any checkout. A path
  outside the project stays absolute, and so does any path in a target with no
  project config. `receipt_version` stays `1`. Existing receipts report as stale
  until you emit them again.
- `emit_skill` leaves generated cache files such as `__pycache__`,
  `.pytest_cache`, `.pyc`, and `.pyo` out of skill packages and out of
  `SKILL.source.json`. A `source.track:` entry that names one fails with `E556`.

### Verification

- Phase 5 implementation proof on 2026-04-26: `make verify-examples`
  passed 486/486 manifest cases, `make verify-package` passed, and
  `uv run --locked python -m unittest discover tests` passed 581/581 tests.
- Phase 5 repair proof on 2026-04-26: `make verify-examples` passed,
  `make verify-package` passed, `uv run --locked python -m unittest discover
  tests` passed 581/581 tests, and
  `git -C ../lessons_studio status --short` returned no output after the
  public-doc repair.

## v5.1.0 - 2026-04-24

Release kind: Non-breaking
Release channel: stable
Release version: v5.1.0
Language version: 5.6 -> 5.7
Affected surfaces: the Doctrine language (`skill package source:` with `id:` and `track:`), emit target config (`source_root`, `source_id`, `lock_file`), the emitted skill-package surface (`SKILL.source.json` beside every `SKILL.md`), the new `doctrine.verify_skill_receipts` CLI, the compiler error catalog (`E550`-`E558`), the shipped example corpus (`147`-`149`), and the curated `doctrine-learn` teaching skill.
Who must act: downstream repos that snapshot emitted skill-package trees should check in the new `SKILL.source.json` sidecar and run the receipt verifier in CI.
Who does not need to act: authors of existing `SKILL.prompt` packages that do not snapshot emitted output, and runtime hosts that only load `SKILL.md` or `SKILL.contract.json`.
Upgrade steps: (1) re-run `emit_skill` for each skill package target; (2) keep the emitted `SKILL.source.json` sidecar with the emitted tree; (3) add `source_root`, `source_id`, and `lock_file` for downstream targets that build from upstream source trees; (4) run `python -m doctrine.verify_skill_receipts --target <target-name>` in CI.
Verification: `uv sync && npm ci && make verify-examples && make verify-diagnostics && make verify-package`
Support-surface version changes: Doctrine language 5.6 -> 5.7; package metadata 5.0.0 -> 5.1.0; distribution name `doctrine-agents` unchanged.

### Added
- `emit_skill` now writes `SKILL.source.json` for every skill package. The
  receipt records package identity, Doctrine language version, source identity,
  hashed inputs, hashed emitted outputs, a source tree hash, and an output tree
  hash.
- `skill package` now accepts an optional `source:` block with `id:` and
  `track:` entries. `track:` names files or directories that affect the skill
  even when they are not emitted.
- Configured skill emit targets may declare `source_root`, `source_id`, and
  `lock_file`. This lets a downstream repo emit from a named upstream source
  root while keeping output and lock files inside the downstream project.
- Added `python -m doctrine.verify_skill_receipts` to check emitted skill
  trees for stale source, edited output, unexpected output, package mismatch,
  and lock mismatch.
- Added examples `147_skill_package_source_receipt`,
  `148_skill_package_tracked_sources`, and
  `149_external_skill_source_target`.

## v5.0.0 - 2026-04-20

Release kind: Breaking
Release channel: stable
Release version: v5.0.0
Language version: 4.0 -> 5.6
Affected surfaces: the Doctrine language (4.0 -> 5.6 over seven incremental moves: review-driven agent carrier mode plus role-home split plus `via review.on_*.route` binding plus `output shape selector:` dispatch at 4.1; breaking cut of the `output schema type: enum values:` and `type: string enum:` forms in favor of `type: <EnumName>` at 5.0; per-case `override gates:` at 5.1; typed `receipt` host-slot family at 5.2; `typed_as:` on `output target` at 5.3; canonical `mode CNAME = expr as <Enum>` plus enum-only shorthand soft-deprecation at 5.4; typed abstract slot annotation at 5.5; declarative top-level `rule` primitive at 5.6), the compiler error catalog (new codes E317, E318, E319, E320, E531, E532, E533, E534, E535, E536, E537, E538, E539, E540, E541, E542, E543, and the RULE001-RULE005 rule-check band), the renderer (unified `Valid values: ...` line per typed field), the JSON-schema lowering (appends `One of ...` when description and closed vocabulary coexist), the shipped example corpus (additions `135_review_carrier_structured` through `146_declarative_project_lint_rule` plus migrated `79/85/90/121/138`), the curated `doctrine-learn` references (new sections on per-case gate overrides, typed receipt envelopes, typed handoff-note targets, and project rules) and `agent-linter` findings (`AL246`, `AL960`, `AL990`), the VSCode tmLanguage grammar and go-to-definition resolver, and the shipped docs (`LANGUAGE_REFERENCE.md`, `LANGUAGE_DESIGN_NOTES.md`, `AGENT_IO_DESIGN_NOTES.md`, `REVIEW_SPEC.md`, `COMPILER_ERRORS.md`, `VERSIONING.md`, `AGENTS.md`, `examples/README.md`).
Who must act: authors whose `.prompt` files use the inline `type: enum` plus `values:` form or the legacy `type: string` plus `enum:` form on any `output schema` field, and downstream tooling that parsed those syntactic forms.
Who does not need to act: authors who already typed `output schema` fields with a declared `enum`, authors who only use builtin primitive `type:` values, authors using split-mode review carriers or existing role homes, and runtime consumers of emitted Markdown or emitted JSON schemas (the wire shape is preserved; only the rendered `Valid values:` line is new).
Upgrade steps: (1) install the matching release from your package index; (2) for every `output schema` field that used `type: enum` plus `values:`, lift the member list into a new top-level `enum X: "..."` decl and rewrite the field body as `type: X`; (3) for every legacy `type: string` plus `enum:` field, do the same; (4) on any readable `row_schema` / `item_schema` entry, table column, or record scalar that previously listed a vocabulary as prose, declare the `enum` once and rewrite the body as `type: X`; (5) re-run `make verify-examples` and `make verify-diagnostics` and confirm `E320` fires only on truly unknown names.
Verification: `uv sync && npm ci && make verify-examples && make verify-diagnostics && make verify-package`
Support-surface version changes: Doctrine language 4.0 -> 5.3; package metadata unchanged until the next public release cuts; distribution name `doctrine-agents` unchanged.

### Added
- Declarative top-level `rule` primitive so a project may lint its own agent
  graph at compile time. A rule declares a closed `scope:` predicate set
  (`agent_tag: <CNAME>`, `flow: <NameRef>`, `role_class: <CNAME>`,
  `file_tree: <STRING>`) and a closed `assertions:` predicate set
  (`requires inherit <NameRef>`, `forbids bind <NameRef>`,
  `requires declare <CNAME>`) plus a plain-English `message:` shown when
  the rule fires. Scope predicates combine with OR semantics. Five new
  `RULE###`-band diagnostics fail loud when a rule is malformed or when
  a scoped concrete agent violates an assertion: `RULE001` (scope predicate
  target does not resolve), `RULE002` (assertion target does not resolve),
  `RULE003` (scoped agent fails `requires inherit`), `RULE004` (scoped
  agent violates `forbids bind`), `RULE005` (scoped agent fails
  `requires declare`). Codes `RULE006`-`RULE099` are reserved for future
  closed-predicate extensions. Codes `RULE100`+ are reserved for any
  future open-expression-language evolution.
- Example `146_declarative_project_lint_rule` proves the rule primitive
  with one happy-path `render_contract` case covering two composer agents
  plus one `compile_fail` case per shipped `RULE###` code.
- Curated `doctrine-learn` gains `references/rules.md` teaching the closed
  predicate set, the shipped diagnostics, and the canonical authoring form.
- Curated `agent-linter` gains `AL990 Project Lacks An Enforcement Rule For
  Shared Inheritance Invariant` so audits flag role classes whose shared
  ancestor is enforced by hand-authored discipline only.
- VSCode tmLanguage grammar highlights the `rule` declaration plus the
  `scope`, `assertions`, `requires`, `forbids`, `agent_tag`, `role_class`,
  `file_tree`, `declare`, and `message` keywords.
- Carrier-mode review-driven agents may now declare `final_output.review_fields:`
  as an explicit opt-in to structural binding validation on the single
  carrier output. The compiler runs the same field-binding and
  semantic-output-binding checks that split mode runs. `E500` still fires
  for authoring `review_fields:` on a non-review agent; unknown-field
  bindings on the carrier surface as `E299` via the shared binding
  validator.
- Example `135_review_carrier_structured` proves the carrier-mode opt-in
  and includes a compile-fail fixture for an unknown bound field.
- Example `137_role_home_shared_rules_split` and a new
  `LANGUAGE_DESIGN_NOTES.md` section recommend the stdlib pattern of
  splitting always-on `shared_rules:` from role-specific
  `how_to_take_a_turn:` on an abstract role home.
- Output record bodies may include a `via review.on_accept.route` or
  `via review.on_reject.route` clause inside a `next_owner:` field body.
  The clause is a compile-time structural assertion: it proves the field
  is bound to the resolved review route without requiring a literal
  `{{TargetAgent}}` interpolation. The prose on the shared carrier stays
  layer-neutral, so one shape can back multiple critics whose
  `on_reject` routes differ. A new compile code `E317` fires when the
  named section does not match the branch that resolved the route, or
  when more than one `via` clause appears in one override body.
- Example `136_review_shared_route_binding` proves the shared-carrier
  pattern with two critic agents that share one output declaration,
  plus compile-fail fixtures for `E317` (section mismatch) and `E496`
  (missing `via` and missing literal interpolation still fails loud).
- Output shapes may declare a `selector:` block with
  `mode <field_name> as <Enum>` and bodies may then use
  `case EnumType.member:` blocks to inline role-specific lines.
  Concrete agents bind the selector with a new `selectors:` field
  (`selector_name: EnumType.member`). The compiler resolves dispatch at
  compile time so each agent's emitted shape support only shows lines
  that apply to its bound member. New compile codes `E318` (shape-side:
  malformed selector, wrong enum in a case, overlapping cases, or
  non-exhaustive cases) and `E319` (agent-side: missing or mismatched
  selector binding).
- Example `138_output_shape_case_selector` proves the pattern with
  three agents (`WriterProducer`, `WriterCritic`, `WriterComposer`)
  that share one output declaration but emit role-specific field notes,
  plus compile-fail fixtures for `E318` (non-exhaustive cases and
  `case` without `selector:`) and `E319` (missing agent binding).
- Example `140_typed_gates_symbol_reference` proves the typed-gate
  teaching loop: a schema contract with a typed `gates:` block, a review
  body that rejects and accepts on `contract.NAME` identities, failing-
  gate prose that interpolates the same `contract.NAME` symbols, and a
  sibling `compile_fail` case that fires `E477` on a typo. The curated
  `doctrine-learn` reviews reference now includes a "Typed Gates,
  Declared Once, Referenced By Symbol" section pointing at the example,
  and the `agent-linter` finding catalog adds `AL245` for review gates
  authored as inline prose instead of typed contract gates.
- A `review_family` case body may now declare an `override gates:` block
  to carry a case-scoped gate delta against the shared review contract.
  The block accepts `add NAME: "Title"`, `remove NAME`, and
  `modify NAME: "Title"` clauses. The case `checks:` block still
  references the same `contract.NAME` symbols, now resolved against the
  per-case effective gate set. Two new compile codes fail loud on
  authoring mistakes: `E531` for a `remove` or `modify` of a gate the
  contract does not declare, and `E532` for an `add` (or duplicate
  `modify`) that collides with a name the effective gate set already
  carries. Existing programs without the block keep compiling unchanged.
- Example `141_review_case_gate_override` proves the per-case override
  pattern with one positive `render_contract` case (one shared review
  contract drives a `quick_path` case unchanged and a `full_path` case
  that removes one gate, adds another, and renames a third) plus two
  `compile_fail` cases that fire `E531` and `E532`. The curated
  `doctrine-learn` reviews reference now includes a `Per-Case Gate
  Override` section pointing at the example, and the `agent-linter`
  finding catalog adds `AL246 Per-Case Gate Delta Split Into Parallel
  Contracts` for two or more review cases that share one
  `review_family` and only differ in a small gate delta yet bind their
  own near-duplicate contract instead of using the override block.
- VSCode tmLanguage grammar now highlights the per-case gate override
  clauses (`add NAME: "..."`, `remove NAME`, `modify NAME: "..."`).
- `skill package` `host_contract:` now supports a typed `receipt`
  host-slot family. Author `receipt <slot_key>: "Title"` inside
  `host_contract:` with typed `<field_key>: <DeclaredType>` or
  `<field_key>: list[<DeclaredType>]` entries so the package owns the
  typed envelope it emits on every run. Receipt fields type with a
  declared `enum`, `table`, `schema`, or `document`. Receipt slots are
  exempt from the exact-once call-site bind requirement: the package
  owns its receipt envelope, so consuming skill entries do not re-bind
  receipt slots. Downstream consumers reference receipt fields through
  the skill binding, e.g. `<skill_binding_key>.receipt.<field_key>`.
  Three new compile codes fail loud on authoring mistakes: `E535` for
  a receipt body declared without fields or with duplicate field keys,
  `E536` for a dotted reference through a skill binding that names a
  field the receipt host slot does not declare, and `E537` for a
  receipt field typed with a name that is not a declared `enum`,
  `table`, `schema`, or `document`. `SKILL.contract.json` now records
  each receipt slot with its typed `fields` map so runtime hosts can
  validate the emitted envelope. Existing packages without a `receipt`
  slot keep compiling unchanged.
- Example `142_skill_host_receipt_envelope` proves the typed receipt
  envelope pattern with one positive `render_contract` case, one
  `build_contract` case that exercises the typed `fields` map in
  `SKILL.contract.json`, and two `compile_fail` cases that fire `E535`
  (empty receipt body) and `E537` (receipt field typed with an
  undeclared name). The curated `doctrine-learn` skills reference now
  includes a `Typed Receipt Envelope` section pointing at the example,
  and the `agent-linter` finding catalog adds
  `AL960 Process Evidence Emitted As Prose Not Typed Receipt` for
  skills that describe a run-by-run evidence envelope in prose instead
  of a typed `receipt` slot.
- VSCode tmLanguage grammar now highlights the `receipt` host-slot
  keyword.
- `output target` bodies may now declare `typed_as:` pointing at a
  declared `document`, `schema`, or `table`. The target carries the
  handoff-note family identity so downstream outputs that bind the
  target may omit a redundant `structure:` or `schema:` line, or state
  the matching family for clarity. The emitted output contract gains a
  `Typed As` row immediately after `Target` so downstream readers see
  the bound family directly. A new compile code `E533` fires when
  `typed_as:` resolves to an entity kind other than `document`,
  `schema`, or `table`, and `E534` fires when a downstream output's
  `structure:` or `schema:` family disagrees with the target's
  `typed_as:` family.
- Example `143_typed_handoff_note_identity` proves the typed
  handoff-note target with a positive `render_contract` case that
  verifies the new `Typed As` row, plus two `compile_fail` cases for
  `E533` (enum typed target) and `E534` (document family mismatch).
- Curated `doctrine-learn` outputs reference now includes a
  `Typed Handoff-Note Targets` section pointing at the example.
- VSCode tmLanguage grammar now highlights the `typed_as:` keyword,
  and the VSCode resolver navigates `typed_as:` refs to the bound
  `document`, `schema`, or `table` definition.
- A skill entry may now carry a canonical
  `mode CNAME = expr as <Enum>` statement. The production is the same
  `mode_stmt` shared with review cases, law matchers, and output-shape
  selectors, so one mode concept reaches across every surface that
  dispatches by enum. Use it to distinguish producer and audit uses of
  the same skill without authoring parallel skill declarations. Three
  new compile codes fail loud on authoring mistakes: `E540` for a mode
  `as` target that does not resolve to a declared enum, `E541` for an
  audit-mode skill entry that binds to an `output` or `final_output`
  host slot (audit-mode bindings stay read-only), and `E542` for a
  `CNAME` that is not a member of the declared enum.
- Example `144_skill_binding_producer_audit_mode` proves the pattern
  with one producer agent and one auditor agent sharing one skill
  declaration, plus four `compile_fail` cases that fire `E540`, `E541`,
  `E542`, and `E543`.
- `output shape` `selector:` statements now accept the canonical
  expr-based `mode CNAME = expr as <Enum>` form shared with the rest of
  the `mode_stmt` surface. Authors should write
  `mode role = selectors.role as WriterRole` instead of the enum-only
  shorthand. A new compile code `E543` soft-deprecates the enum-only
  form (`mode CNAME as <Enum>`) with a one-minor-bump timebox; the
  enum-only form will be removed at the next minor bump. Example
  `138_output_shape_case_selector` now uses the expr-based form on
  every case, and example `144` preserves one regression fixture on
  the enum-only form so the deprecation signal stays honest.

### Changed
- `E500` semantics: was "final_output review_fields may not be repeated on
  the review carrier"; now "`final_output.review_fields` is used in an
  invalid place". The carrier arm now validates bindings instead of
  rejecting the shape.
- Removed the example `106` compile-fail fixture that asserted the old
  E500 behavior. That constraint is no longer part of the language.

### Fixed
- Output shape selector identity now compares the resolved
  `(owner_module_parts, enum_name)` pair instead of the enum basename. A
  selector on `mod_a.WriterRole` no longer accepts a binding or case on a
  same-named `mod_b.WriterRole` from a different imported flow.
- Inherited output shapes now rebind `selector:` and every
  `case EnumType.member:` ref through the parent's module parts, so a
  child flow that `inherit`s a selector-backed shape compiles without
  spurious `E318` or cross-flow identity errors.
- `case` blocks that appear outside an output shape body and
  `via review.<section>.route` clauses that appear outside a `next_owner:`
  field body now fail loud (`E318` and `E317`) instead of being silently
  dropped at render.
- Duplicate and unknown selector bindings on an agent now fail loud with
  `E319` instead of silently matching the first entry.
- `examples/136_review_shared_route_binding` and
  `examples/138_output_shape_case_selector` manifests cover every new
  failure mode and the cross-flow and inherited-shape happy paths.

### Deprecated (language 5.3 -> 5.4)
- The enum-only `output shape` `selector:` form
  (`mode CNAME as <Enum>`) is soft-deprecated with a one-minor-bump
  timebox. Authors should migrate to the canonical
  `mode CNAME = expr as <Enum>` form shared with review cases, law
  matchers, and skill-binding modes. The grammar still accepts the
  enum-only form, but the validator now raises `E543` when it appears.
  The form will be removed at the next minor bump.

### Breaking (language 4.1 -> 5.0)
- One canonical form for closed field vocabularies. On every field-shaped
  surface — `output schema` fields, readable `row_schema` and `item_schema`
  entries, readable table columns, and record scalars — declare `enum X:
  "..."` once and type the field body with `type: X`. The renderer emits
  one `Valid values: ...` line per typed field in declared order under a
  unified helper. The JSON-schema lowering path emits the same members as
  `enum`.
- Deleted the inline `type: enum` plus `values:` form that `output schema`
  fields once accepted.
- Deleted the legacy `type: string` plus `enum:` form that `output schema`
  fields once accepted.
- Tightened the field `type:` slot: names that are neither a builtin
  primitive nor a resolvable `enum` now fail loud with a new compile code
  `E320`. The message names the hit and suggests either declaring the
  enum or using a builtin primitive.
- Extended the typed `type:` slot to `row_schema`, `item_schema`, table
  columns, and record scalars. Glossary and label nodes (`properties`
  items and `definitions` items) stay prose-only by design.
- Example `139_enum_typed_field_bodies` ships the canonical form on a
  `row_schema` entry with `render_contract` and `compile_fail` cases.
- Migrated six shipped example prompts (`79/AGENTS.prompt`,
  `79/optional_no_example/AGENTS.prompt`,
  `79/invalid_invalid_example/AGENTS.prompt`, `85/AGENTS.prompt`,
  `90/AGENTS.prompt`, `121/AGENTS.prompt`) off the deleted forms onto the
  canonical `enum X` plus `type: X` form.

Use this section for work that is not public yet.

When you cut a public release:

1. Copy the release entry template below.
2. Replace the placeholders.
3. Move the real change notes into the new release section.
4. Leave `## Unreleased` at the top for the next cycle.

Public release entries must replace every placeholder before `make release-tag`
or `make release-draft` runs. The helper rejects placeholder compatibility
payload text and breaking releases with no real upgrade steps.

## v4.0.1 - 2026-04-18

Release kind: Non-breaking
Release channel: stable
Release version: v4.0.1
Language version: unchanged (still 4.0)
Affected surfaces: the emitted `AGENTS.flow.d2` and `AGENTS.flow.svg` node-id hashes produced by `emit_flow`, the `doctrine._compiler` indexing internals, and the flow-namespace test fixtures under `tests/`.
Who must act: downstream consumers that pin the exact byte content of emitted flow diagrams across machines and CI.
Who does not need to act: authors writing `.prompt` files, runtime consumers of emitted Markdown or contract JSON, and users of the stable `doctrine` Python import path.
Upgrade steps: (1) install `doctrine-agents==4.0.1` from your package index; (2) re-emit any checked-in `AGENTS.flow.d2` / `AGENTS.flow.svg` build references so their node-id hashes match the new reproducible identity.
Verification: `uv run --locked python -m unittest tests.test_release_flow tests.test_package_release && make verify-package && make verify-examples && make verify-diagnostics`
Support-surface version changes: package metadata 4.0.0 -> 4.0.1; Doctrine language version unchanged at 4.0; distribution name `doctrine-agents` unchanged.

### Changed
- Made `emit_flow` node-id hashes reproducible across machines by hashing
  each flow's path relative to its prompt root instead of the absolute
  filesystem path. Re-emitted the three shipped example build references
  whose hashes were baked against a local absolute path.

### Fixed
- Collapsed the three `WeakKeyDictionary` module globals in
  `doctrine/_compiler/indexing.py` onto `IndexedUnit` so unit state lives
  on the unit itself, eliminating hidden cross-session state with no
  author-visible behavior change.

## v4.0.0 - 2026-04-18

Release kind: Breaking
Release channel: stable
Release version: v4.0.0
Language version: 3.0 -> 4.0
Affected surfaces: Doctrine import language, flow-boundary ownership, package metadata, import diagnostics, first-party `doctrine-learn` teaching refs and public install trees, the numbered example corpus, and docs that teach imports and namespace ownership.
Who must act: authors using same-flow imports, authors relying on relative imports, authors crossing flow boundaries without `export`, downstream readers who learned the old import story from shipped docs or examples, and release operators who install `doctrine-agents` by pinned package version.
Who does not need to act: authors whose flows already use bare same-flow refs and explicit cross-flow `export`, and users who only consume emitted runtime docs without depending on old import authoring.
Upgrade steps: (1) install `doctrine-agents==4.0.0`; (2) delete same-flow imports and use bare refs inside one flow; (3) replace any remaining relative import with an absolute cross-flow import; (4) mark declarations `export` when another flow must read them; (5) rename sibling declarations that now collide inside one flat flow namespace; (6) refresh local examples and docs to the flow-root model.
Verification: `uv sync && npm ci && uv run --locked python -m unittest tests.test_package_release tests.test_release_flow && make verify-package && make verify-examples && make verify-diagnostics`
Support-surface version changes: Doctrine language 3.0 -> 4.0; package metadata 2.0.0 -> 4.0.0; distribution name `doctrine-agents` unchanged; docs and example corpus now teach flow-owned namespaces, `export`-gated cross-flow visibility, and retired same-flow plus relative imports; first-party `doctrine-learn` public install trees now mirror the flow-root teaching surface.

Old behavior: prompt files could be treated like module owners, relative
imports were still documented, same-flow imports were tolerated in examples,
and cross-flow visibility did not require an explicit `export` gate.
New behavior: a flow root owns one flat namespace, same-flow imports fail
loud with `E315`, cross-flow imports see only `export`ed declarations,
missing exports fail loud with `E314`, sibling declaration collisions fail
loud with `E316`, and `E306` is retired.
First affected version: v4.0.0

## v2.0.0 - 2026-04-17

Release kind: Breaking
Release channel: stable
Release version: v2.0.0
Language version: 2.2 -> 3.0
Affected surfaces: authored `output schema` language (authored `required` and `optional` retired; use `nullable`), emitted runtime Markdown layout (`## Outputs` now renders grouped contract tables, compacted Doctrine-owned surfaces, and drops `_ordered list_` and `_unordered list_` helper lines), emitted companion contracts (`AGENTS.contract.json` retired; `final_output.contract.json` gains additive top-level `route` and `io` blocks; emitted `schemas/<output-slug>.schema.json` is the sole structured-output wire contract; emitted `SKILL.contract.json` sidecars appear for host-bound skill packages), shipped example directory names (structured final-output examples renamed from `_json_schema` to `_output_schema`), structured `JsonObject` final-output authoring (example object now lives inside `output schema`, checked-in `.example.json` support files no longer read), Doctrine language (additive: output inheritance, first-class named `table`, omitted first-class IO wrapper titles, `delivery_skill:` on `output target`, provider-supplied prompt roots, runtime package imports and emit, workflow-root readable blocks, titleless readable lists, anonymous inline readable blocks, triple-quote escape, hyphenated code language, import aliases and symbol imports, grouped `inherit`, review-field identity shorthand, one-line IO wrapper refs, `self:` path roots, inline skill `package:`, package `host_contract:`, skill-entry `bind:`, package-scoped `host:`, `type: enum` plus `values:`, `route field` and `final_output.route:`, nullable route fields), first-party skill packages (`agent-linter` and `doctrine-learn`) with checked-in public install trees under `skills/.curated/`, diagnostics catalog (`E236`, `E237`, `E289`, `E306`–`E309`, `E312`), live docs (`AGENT_LINTER.md`, `AUTHORING_PATTERNS.md`, `DOCTRINE_LEARN.md`, `FAIL_LOUD_GAPS.md`, `THIN_HARNESS_FAT_SKILLS.md`, `WARNINGS.md`, `PRINCIPLES.md`), and VS Code extension language coverage.
Who must act: authors using `required` or `optional` inside `output schema` fields or route fields (fails loud with `E236` and `E237` in 2.0.0); downstream consumers of emitted `AGENTS.contract.json` (no longer written); downstream snapshot, parser, or scraper users of emitted `## Outputs` Markdown, the old `_ordered list_` or `_unordered list_` helper lines, or the old compiler-owned review-semantics and single-child `* Binding` wrappers; callers that read `<example>.example.json` sidecars alongside structured final outputs; downstream users referencing the renamed structured final-output example directories.
Who does not need to act: users consuming `schemas/<output-slug>.schema.json` wire shapes (string-enum wire shape unchanged), authors whose `.prompt` files already parse under 3.0, users of the stable `AL###` agent-linter catalog, users who do not rely on emitted-Markdown layout snapshots or the retired sidecar, and users of the stable `doctrine` Python import path.
Upgrade steps: (1) install `doctrine-agents==2.0.0` from the package index; (2) replace authored `required` and `optional` inside `output schema` fields and route fields with `nullable` where the field may be `null` (compile errors cite `E236` and `E237`); (3) stop reading emitted `AGENTS.contract.json` — read `final_output.contract.json` for final-output, review-control, and the new top-level `route` and `io` metadata, and read `schemas/<output-slug>.schema.json` for structured-output wire shape; (4) refresh downstream emitted-Markdown snapshots and parsers to the new `## Outputs` grouped-contract layout and updated Doctrine-owned surfaces (no `_ordered list_` or `_unordered list_` helper lines, compacted review-semantics and single-child `* Binding` wrappers); (5) move inline structured-final example objects into `output schema` and stop shipping `<example>.example.json` sidecars; (6) update any references to `*_json_schema` shipped example directories to their `*_output_schema` names; (7) optionally adopt the additive authoring forms (import aliases, grouped `inherit`, review-field identity shorthand, one-line IO wrapper refs, `self:`, inline skill `package:`, `host_contract:`, `bind:`, `type: enum` plus `values:`) — the older forms still compile.
Verification: `uv run --locked python -m unittest tests.test_package_release && make verify-package && make verify-examples && make verify-diagnostics`.
Support-surface version changes: Doctrine language 2.0 -> 3.0; package metadata 1.0.2 -> 2.0.0; distribution name `doctrine-agents` unchanged; `final_output.contract.json` gains additive top-level `route` and `io` blocks; emitted `schemas/<output-slug>.schema.json` is now the sole structured-output wire contract; emitted `AGENTS.contract.json` retired; emitted runtime Markdown layout updated for grouped `## Outputs`, compacted Doctrine-owned surfaces, and dropped helper kind lines; emitted `SKILL.contract.json` sidecars appear for host-bound skill packages; `skills/.curated/` checked-in public install trees added.

### Added
- Added the manifest-backed `125_multiline_escape_triple_quote` example and
  a diagnostic smoke check so triple-quoted literals may embed a literal
  `"""` sequence by escaping the first quote as `\"""`. All existing
  literals parse unchanged.
- Added the manifest-backed `126_hyphenated_code_language` example so
  readable `code` block `language:` values accept hyphens. Informal fence
  names like `prompt-fragment`, `shell-session`, or `js-jsx` now survive
  through the renderer without renaming the fence.
- Added the manifest-backed `127_inline_anonymous_readable_blocks` example
  so anonymous inline `code:`, `markdown:`, and `html:` blocks render bare
  inside document sections without requiring an authored key. Named blocks
  continue to parse unchanged.
- Refactored the two first-party skill packages (`skills/agent-linter/` and
  `skills/doctrine-learn/`) to author their reference bundles as Doctrine
  `document` declarations under `prompts/refs/*.prompt`, emitted to
  `references/<slug>.md` through the `skill package` `emit:` block. The
  public install trees under `skills/.curated/<name>/` are byte-identical
  to the previous raw-`.md` shape, so consumers see no change.
- Added a first-party `skills/doctrine-learn/` skill package, its
  `doctrine_learn_skill` and `doctrine_learn_public_skill` emit targets, and
  live docs at `docs/DOCTRINE_LEARN.md`. The skill is prompt-only and teaches
  Doctrine authoring end-to-end through twelve loadable references
  (principles, language overview, agents and workflows, reviews, outputs and
  schemas, documents and tables, skills and packages, imports and refs, emit
  targets, authoring patterns, examples ladder, verify and ship).
- Added a first-party `skills/agent-linter/` skill package, its
  `doctrine_agent_linter_skill` emit target, focused emit proof, and live
  docs for emit, install, and use.
- Added explicit `emit:` companion docs for `skill package`, plus package-
  local prompt imports from the `SKILL.prompt` source root so one skill can
  ship many prompt-authored `.md` files without path magic.
- Added package host binding for fat skills:
  - inline skill `package:`
  - package `host_contract:`
  - skill-entry `bind:`
  - package-scoped `host:` refs across the prompt-authored emitted tree
  - emitted `SKILL.contract.json` sidecars from `emit_skill` for host-bound
    packages
- Added the manifest-backed `124_skill_package_host_binding` example and
  focused unit and smoke proof for package host binding.
- Added a checked-in public install tree at `skills/.curated/agent-linter/`
  so `npx skills add .` discovers one supported public skill from the repo
  root.
- Added the high-value authoring wave: import aliases and symbol imports,
  grouped explicit `inherit { ... }`, bare identity shorthand on
  `review.fields`, `review override fields`, and
  `final_output.review_fields`, one-line first-class `inputs` / `outputs`
  wrapper refs, and `self:` on the existing `PATH_REF` surfaces.
- Added shipped fail-loud diagnostics `E306`, `E307`, `E308`, `E309`, and
  `E312` for that wave. `E310` stays reserved for the deferred grouped-
  override investigation, and `E311` stays reserved for a future dedicated
  IO-wrapper shorthand diagnostic.
- Added directory-backed runtime package imports that resolve
  `<module>/AGENTS.prompt` and let thin `AGENTS.prompt` build handles emit
  real runtime package trees.
- Added runtime-package emit support for package-root `AGENTS.md`, optional
  same-name sibling `SOUL.md`, and bundled peer files.
- Added direct `output[...]` declaration inheritance with explicit top-level
  `inherit` and `override` patching, plus fail-loud errors for missing,
  wrong-kind, cyclic, and parentless output patches.
- Added shipped corpus coverage for inherited outputs on ordinary output
  contracts, imported handoff reuse, `final_output:`, shared `route.*`
  semantics, and fail-loud output-inheritance cases.
- Added optional titles for `sequence`, `bullets`, and `checklist` readable
  blocks while keeping the authored key required for inheritance and refs.
- Added a shipped corpus example for titled and titleless ordered and
  unordered readable lists.
- Added omitted titles for first-class `inputs` and `outputs` wrapper sections
  when the wrapper body resolves to one direct declaration. The omitted wrapper
  lowers into that declaration's heading instead of adding a second heading.
  Ambiguous shapes such as multiple direct refs or keyed child sections fail
  loud instead of guessing.
- Added workflow-root readable blocks so workflows may own non-section
  readable blocks directly instead of wrapping them in a local section first.
- Added `115_runtime_agent_packages` as the generic checked-in runtime-package
  proof example.
- Added first-class named `table` declarations so documents can reuse one
  table contract with local `table key: TableRef` use sites while keeping
  inline tables and rendered Markdown unchanged.
- Added `116_first_class_named_tables` as the focused proof example for named
  table declarations.
- Added `117_io_omitted_wrapper_titles` as the focused proof example for
  omitted first-class IO wrapper title lowering.
- Added target-owned output delivery skill binding with
  `output target ... delivery_skill:` and the focused
  `118_output_target_delivery_skill_binding` proof example.
- Added provider-supplied prompt roots so embedding runtimes can pass named
  dependency-owned `prompts/` roots without adding install paths to host
  compile config.
- Added a canonical top-level `route` block to `final_output.contract.json`.
  It exposes compiler-resolved named-agent route targets for ordinary routed
  finals, `route_only`, `route_from`, and routed review finals. Harnesses
  should read this block instead of asking the model to copy the next owner
  into a private control field.
- Added first-class routed structured final outputs with `route field` plus
  `final_output.route:`. This lets one final-output field own the route
  choice keys, labels, named targets, and emitted runtime route metadata.
- Added additive `route.selector` metadata to `final_output.contract.json`
  so harnesses can find the selected route field without local reconstruction.
- Added an additive top-level `io` block to `final_output.contract.json`.
  It carries resolved `previous_turn_inputs`, emitted `outputs`, and
  `output_bindings` in the same public runtime contract file.
- Added `type: enum` plus `values:` as the preferred local inline enum form
  for `output schema` fields. Legacy `type: string` plus `enum:` still works
  in this first cut, and both forms lower to the same emitted string-enum
  schema shape.

### Changed
- Changed the public skill install story to one line:
  `npx skills add .`.
- Tightened the first-party `agent-linter` skill so it more clearly treats
  prompt bulk without reusable leverage as bloat and keeps safety guidance in
  the existing runtime-boundary family, without changing the stable `AL###`
  catalog or the saved proof schema.
- Changed package verification to include pinned `skills` CLI smoke tests for
  discovery and Codex install.
- Changed the public docs, teaching examples, and VS Code support to teach
  the preferred additive forms for imports, grouped `inherit`, review-field
  identity binds, first-class IO wrapper shorthand, and self-addressed
  addressable refs.
- Changed `output schema` authoring for the next language-major line. Use
  `nullable` when an output-schema field or route field may be `null`.
  Object properties still stay present on the wire on the current
  structured-output profile, so this change keeps the emitted wire shape the
  same while fixing the authored language.
- Changed `emit_docs`, `emit_flow`, corpus build-contract proof, and
  diagnostic smoke checks to share one runtime frontier instead of assuming
  root-only runtime emit.
- Changed `emit_skill` to write `SKILL.contract.json` beside `SKILL.md` only
  when a skill package has real host-binding truth.
- Clarified the release policy to prefer the next patch version for routine
  public work and keep minor bumps for real backward-compatible public
  additions or soft deprecations.
- Changed structured `JsonObject` final outputs to keep their example object
  inside `output schema`, make that `example:` block optional, validate it
  against the lowered OpenAI-compatible schema when present, and stop reading
  checked-in `.example.json` support files.
- Changed `emit_docs` to write `AGENTS.md` plus the real lowered
  `schemas/<output-slug>.schema.json` artifact for structured final outputs,
  plus `final_output.contract.json` for final-output and review-control
  metadata. Doctrine no longer emits `AGENTS.contract.json`.
- Changed emitted final-output companion contracts to include
  `route.exists: false` for unrouted final responses, so harnesses can consume
  one route contract shape for routed and unrouted turns. When a final output
  carries route semantics through a nullable `route field`, `route.exists`
  now stays `true` and `route.selector.null_behavior` says whether `null`
  means no handoff.
- Renamed the shipped structured final-output examples from `_json_schema` to
  `_output_schema` so the public corpus matches the approved feature story.
- Added `python -m doctrine.validate_output_schema --schema ...` as the
  built-in file validator for emitted structured-output schema files.
- Changed emitted ordinary `## Outputs` Markdown to one grouped contract block
  per output. Single artifacts now start with a `Contract | Value` table,
  `files:` outputs add an `Artifacts` table, and `structure:` now renders as
  one `Artifact Structure` section. Downstream emitted-Markdown snapshots or
  parsers will need to update.
- Changed emitted runtime Markdown to compact several Doctrine-owned surfaces.
  Simple `TurnResponse` ordinary outputs may now render as bullet contracts,
  summary-only output structures may render as `Required Structure:` lists,
  split review finals now use one short carrier note instead of a repeated
  review-semantics section, and compiler-owned single-child `* Binding`
  wrappers may collapse when they add no extra meaning. Downstream emitted-
  Markdown snapshots or parsers will need to update.
- Changed detailed readable list rendering to drop helper kind lines such as
  `_ordered list_` and `_unordered list_`. Titled lists keep their heading,
  and titleless lists render directly in the parent section.
- Moved the public release record fully onto `CHANGELOG.md`, signed tags, and
  matching GitHub releases. `docs/VERSIONING.md` now stays policy-only.
- Centralized package release metadata and package smoke proof so release
  prep, CI, and publish flows use the same repo-owned path.
- Moved source-checkout setup docs onto `make setup` and package smoke docs
  onto `make verify-package` to reduce repeated shell instructions.
- Made the package publish path require explicit `[tool.doctrine.package]`
  fields instead of falling back to code defaults.
- Added `tests.test_package_release` to the release worksheet proof path and
  added `make verify-package` to the PR checklist for package and publish
  work.
- Tightened the README, docs index, and contributing guide so they point back
  to `docs/VERSIONING.md` and `CHANGELOG.md` instead of becoming second
  release-policy owners.

### Removed
- Retired authored `required` and `optional` inside `output schema`,
  including output-schema route fields and route-field overrides. Doctrine
  still parses those spellings there only so it can raise targeted `E236` and
  `E237` upgrade errors.

### Fixed
- Fixed custom authored workflow slots such as `read_first` so workflows with
  root readable blocks no longer fail with `E901` during emit.
- Fixed emit-time previous-turn extraction so zero-config
  `RallyPreviousTurnOutput` now resolves through `final_output.route`, and
  workflow-root readable blocks no longer crash flow-graph collection on that
  path.
- Fixed emit-time previous-turn extraction so attached review outcome routes
  such as `review.on_reject -> Agent` now count as reachable predecessor
  edges for explicit `RallyPreviousTurnOutput` selectors.
- Fixed output-guard validation so ordinary `shape: JsonObject` input fields
  such as `RouteFacts.live_job` still work in workflow-law and route-only
  guards after previous-turn input validation tightened.

### Release Entry Template

```md
## vX.Y.Z - YYYY-MM-DD

Release kind: Non-breaking
Release channel: stable
Release version: vX.Y.Z
Language version: unchanged (still 2.0)
Affected surfaces: ...
Who must act: ...
Who does not need to act: ...
Upgrade steps: ...
Verification: ...
Support-surface version changes: none

### Added
- Describe backward-compatible user-facing additions.

### Changed
- Describe user-visible behavior or workflow changes.

### Deprecated
- Describe soft-deprecated public surfaces and early move guidance.

### Removed
- Describe removed public surfaces.

### Fixed
- Describe important fixes that matter to users or maintainers.

### YANKED
- Use this only when a bad public release was superseded later.
```

## v1.0.2 - 2026-04-14

Release kind: Non-breaking
Release channel: stable
Release version: v1.0.2
Language version: unchanged (still 1.0)
Affected surfaces: package-index installs, GitHub Trusted Publishing, and the public install docs.
Who must act: users installing Doctrine from PyPI or TestPyPI and maintainers publishing Doctrine to package indexes.
Who does not need to act: users running Doctrine from a source checkout and users of the `doctrine` Python module path or `[tool.doctrine.emit]` config surface.
Upgrade steps: Install `doctrine-agents==1.0.2` from the package index you use. Keep using `python -m doctrine.emit_docs` and the `doctrine` module path exactly as before.
Verification: Install `doctrine-agents==1.0.2` in a fresh venv and run `python -m doctrine.emit_docs --pyproject ... --target ...` from a temp project outside this repo.
Support-surface version changes: package metadata 1.0.1 -> 1.0.2; distribution name doctrine -> doctrine-agents

### Added
- Added the first public package-index rollout for Doctrine under the `doctrine-agents` distribution name.
- Added GitHub Trusted Publishing wiring for `testpypi` and `pypi`, including repo environments and gated publish workflow paths.

### Changed
- Kept the Python import path as `doctrine` while making the package-index install name explicit in the docs and README.
- Added a package-index smoke path that builds the wheel, installs it in a fresh environment, and compiles a temp project outside the repo root.

## v1.0.1 - 2026-04-14

Release kind: Non-breaking
Release channel: stable
Release version: v1.0.1
Language version: unchanged (still 1.0)
Affected surfaces: Python package metadata, the public release flow, and external package install compatibility.
Who must act: maintainers cutting Doctrine releases and users installing Doctrine through package resolvers that require `doctrine>=1.0.0,<2`.
Who does not need to act: users pinned to repo commits and users who are not consuming Doctrine as a Python package.
Upgrade steps: Install Doctrine v1.0.1. If you added a local `0.0.0` workaround, remove it and resolve against the released package again.
Verification: uv run --locked python -m unittest tests.test_release_flow && make verify-diagnostics
Support-surface version changes: package metadata 0.0.0 -> 1.0.1

### Changed
- Made the published package metadata line up with the released Doctrine 1.0 patch line.
- Taught the release flow to check `pyproject.toml` package metadata before tagging or drafting a public release.

### Fixed
- Restored clean downstream installs for dependents that correctly require `doctrine>=1.0.0,<2`.

## v1.0.0 - 2026-04-14

Release kind: Non-breaking
Release channel: stable
Release version: v1.0.0
Language version: unchanged (still 1.0)
Affected surfaces: Doctrine 1.0 language docs, manifest-backed corpus guidance, and the public release flow.
Who must act: maintainers cutting public releases and users adopting Doctrine from tagged releases.
Who does not need to act: users staying on unreleased commits and maintainers not cutting a release today.
Upgrade steps: No upgrade from an earlier public release is required. New users can start from README.md, docs/LANGUAGE_REFERENCE.md, and examples/01_hello_world.
Verification: uv sync && npm ci && uv run --locked python -m unittest tests.test_release_flow && make verify-examples
Support-surface version changes: none

### Added
- Shipped the first public Doctrine 1.0 release with the live language docs, compiler-backed AGENTS.md output flow, and the full manifest-backed example corpus.
- Added a repo-owned public release flow with `make release-prepare`, `make release-tag`, `make release-draft`, and `make release-publish`.

### Changed
- Moved versioning, release, and compatibility guidance into the canonical `docs/VERSIONING.md` and `CHANGELOG.md` pair.
- Clarified the public docs links for release history, support, security, and collaboration rules.

### Fixed
- Corrected the skill-package example range in `examples/README.md` to `95` through `103`.

### YANKED
- Superseded by v1.0.1 because `pyproject.toml` still advertised `0.0.0`, which broke package resolvers that correctly required the Doctrine 1.x line.
