# Agent Docs Standard (ADS) - Specification

**Version:** 2.0
**Status:** Draft

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHOULD**, **SHOULD NOT**,
**MAY**, and **OPTIONAL** in this document are to be interpreted as described in RFC 2119.

For the motivation behind these rules, see [`README.md`](./README.md).

---

## 1. Scope

This specification defines a filesystem-and-Markdown convention for documenting a software
project so that AI agents can locate and load relevant context efficiently. It defines:

- the **context file** and its dual naming (§3),
- **node kinds** and the **frontmatter** schema (§4),
- the **pointer graph** and its three edge types (§5),
- the **discovery and rooting** algorithm agents use (§6),
- the **`docs/` taxonomy**, and the split between the repository and the tracker (§7),
- the **agent navigation protocol** (§8),
- **conformance levels** (§9).

It is deliberately silent on programming language, build system, and directory names for code.

ADS is a **profile of [AGENTS.md](https://agents.md)**, not a competing convention. The
context file is a standard `AGENTS.md` exactly as existing tools consume it (a plain-Markdown
file, nearest-file precedence); everything this specification adds - the frontmatter, the
pointer graph, the `docs/` taxonomy, the substrate split - layers on top of what AGENTS.md
deliberately leaves unspecified. Every ADS-conformant project is a valid AGENTS.md project.

---

## 2. Terminology

- **Node** - a unit of the project that owns a context file: either the *project index* (the
  root) or a *module*.
- **Context file** - the Markdown file at a node's root that an agent reads first. Canonically
  `AGENTS.md`, aliased by `CLAUDE.md` (§3).
- **Pointer** - a typed, directed edge from one node to another location, declared in
  frontmatter. One of `up`, `ref`, `dep` (§5).
- **Pointer graph** - the directed graph formed by all pointers across all nodes.
- **Durable doc** - a document in `docs/` (ADR, decision, record, guide). Every document in
  `docs/` is durable; it is part of the permanent record (§7.2).
- **Substrate** - one of the two places a project keeps knowledge: the *repository*, which
  describes, and the *tracker*, which tracks work (§7.3).
- **Record** vs **scaffolding** - a document of a class, versus a file that helps an author
  write one (`README.md`, `_`-prefixed files). Class rules bind records only (§7.1.4).
- **Slug** - the descriptive part of a filename: lowercase alphanumerics, hyphens and dots,
  starting with an alphanumeric (`event-schema`, `collector-0.156`).

---

## 3. The context file

3.1. Every node **MUST** have a context file named **`AGENTS.md`** at its root directory.
`AGENTS.md` is the **canonical** file.

3.2. A node **SHOULD** also expose the file under the name **`CLAUDE.md`**, for tools that look
for that name. When both exist they **MUST** resolve to identical content; the **RECOMMENDED**
mechanism is a symbolic link `CLAUDE.md → AGENTS.md` so there is a single source of truth.

> Where symlinks are impractical (e.g. Windows checkouts without Developer Mode), `CLAUDE.md`
> **MAY** instead be a one-line stub whose entire body is the import line `@AGENTS.md` -
> Claude Code's import syntax, which loads the target at session start. (A plain Markdown
> link is **not** auto-loaded and does not qualify.) Duplicating content between the two is
> **NOT** conformant - it guarantees drift.

3.3. A context file **MUST** consist of a YAML **frontmatter** block (§4) followed by a
Markdown **body** (§4.5).

3.4. Context files are **read on every task**; they **MUST** be kept small (a soft budget of
**~200 lines** is **RECOMMENDED**). Detail belongs in `docs/` (§7), reached by pointer.

3.4.1. The budget has a **floor** as well as a ceiling. A context file whose body is under
**~20 lines** is evidence that admissible content (§4.6) was never written rather than evidence
of discipline, and tooling **MAY** report it for review. Absence of content is not conformance.
The floor is weaker than the ceiling on purpose: a node genuinely can have little to say, while
no node needs 500 lines to say it.

---

## 4. Node kinds and frontmatter

4.1. Frontmatter **MUST** be a valid YAML mapping delimited by `---` fences at the very top of
the file.

4.2. **Required and optional keys:**

| Key | Type | Requirement | Meaning |
|-----|------|-------------|---------|
| `kind` | enum | **REQUIRED** | `project-index` or `module`. |
| `title` | string | **RECOMMENDED** | Human-readable name of the node. |
| `up` | pointer | **REQUIRED** for `module`; **MUST NOT** appear on `project-index` | Parent context file (§5.1). |
| `ref` | list of pointers | OPTIONAL | Child / related peer context files (§5.2). |
| `dep` | list of dep-pointers | OPTIONAL | Upstream dependencies (§5.3). |
| `topology` | enum | **REQUIRED** on `project-index`; **MUST NOT** appear on `module` | `monorepo` or `polyrepo` (§6.3). |
| `docs` | path | OPTIONAL | Location of this node's docs folder; defaults to `./docs`. |
| `tracker` | tracker | **RECOMMENDED** on `project-index`; **MUST NOT** appear on `module` | Where work state lives (§7.3.5). |

4.2.1. There is deliberately **no** key for the date a context file was last changed. Version
control already holds that answer exactly (`git log -1 --format=%cs <file>`), which makes a
hand-maintained copy derivable content (§4.6.4, A1) and a self-report nothing can check. It
is also precisely the undatable claim §4.7.2 rejects, wearing a frontmatter key: a reader
cannot tell "updated on that date and still true" from "updated on that date and abandoned
the same day". Freshness is a property of the tree, not a declaration a file makes about
itself. A key left over from an earlier version is tolerated as an unknown key (§4.4) rather
than reported, but nothing in this standard asks for it.

4.3. **Exactly one** node in a reachable graph **MUST** have `kind: project-index`. It is the
**root** and **MUST NOT** declare `up`.

4.4. Unknown frontmatter keys **MAY** be present (for local extensions) and **MUST** be ignored
by conformant tooling.

4.5. **Body sections.** The Markdown body **SHOULD** use these headings, in this order,
omitting any that do not apply:

| Heading | Requirement | Content |
|---------|-------------|---------|
| `## Purpose` | **REQUIRED** | One or two sentences: what this node is and where its boundary runs. |
| `## Working here` | **REQUIRED** | How to build, test, lint, and run; local conventions; entry-point files. |
| `## Constraints` | **RECOMMENDED** | Invariants an agent **MUST** respect, each naming the mechanism that enforces it (§4.5.2); links to governing ADRs. |
| `## Traps` | OPTIONAL | Things that look correct and are not: the counter-intuitive fact that otherwise costs an agent a wasted attempt. |
| `## Decisions in force` | OPTIONAL | One line per decision an agent would otherwise undo, each linked to its ADR (§7.2.1) or `decisions/` entry (§7.2.2). |
| `## Principles` | OPTIONAL, `project-index` only | One line per principle that decides cases no constraint enumerates, each linked to its rationale in `concept/` (§7.2.5). |

4.5.1. Headings other than these **SHOULD NOT** appear. A section with no admissible content
(§4.6) **MUST** be omitted rather than retained empty or filled with placeholder text.

4.5.2. **Enforcers.** Each entry under `## Constraints` **SHOULD** name the test, lint rule, or
CI job that enforces it. A constraint with no such mechanism **SHOULD** be marked
`(unenforced)`, so that the difference between an invariant and an aspiration stays visible to
the reader. Naming the enforcer also makes the constraint checkable: an agent can run it.

4.5.2.1. **File-shaped enforcers.** Where the enforcer is a file in this repository - a test,
a fixture, a policy - it **SHOULD** be written as a relative Markdown link to that file,
resolved from the declaring file's directory like any other pointer (§5). A named file that is
not there is worse than `(unenforced)`: it reads as an invariant, sends an agent looking, and
the absence is discoverable only by trying. The link form also makes the claim mechanically
checkable, and conformance tooling **SHOULD** report a path in a `## Constraints` entry that
does not resolve.

The link **SHOULD NOT** be pinned to the enforcer's content. The constraint claims that a
mechanism exists, not that the mechanism still reads the way it read when the constraint was
written; a pin would fire on every edit to the test and teach its reader to re-bless it
unexamined. A lint rule or CI job named in prose is not file-shaped and needs no link.

4.5.3. A node's section set is determined by what that node has to say. A template **MAY** be
used as an authoring prompt; every heading it offers for which the node has no admissible
content **MUST** then be deleted (§4.5.1). What is forbidden is the uniform outcome, not the
tool: identical section sets across every node are evidence of headings filled rather than of
nodes described, and that is how derivable filler (§4.6.4) enters a project at scale.

4.5.4. Off-repo context is carried by `dep` pointers (§5.3), **not** by a body section. Prose
that lists or narrates dependencies duplicates machine-readable frontmatter and is
inadmissible under §4.6.4. Where a pointer needs a one-line description of what lives at the
other end, that description belongs in the pointer's `hint` (§5.3.2), not in the body.

4.5.5. **Principles.** `## Principles` **MUST NOT** appear on a `module` node. A principle
that holds for only part of a project is a constraint (§4.5.2) and belongs beside its enforcer;
a principle proper is project-wide, which is why the section is index-only in the same way
`topology` is (§4.2). Entries **MUST** be one line each and **SHOULD** link their rationale in
`concept/` (§7.2.5): a principle whose statement needs a paragraph is being argued rather than
stated, and the argument belongs in the durable document.

> A constraint decides the cases a project enumerated. A principle decides the cases it did
> not. This is why principles are admissible under §4.6.2 despite belonging to no particular
> task: they bear on all of them.

4.6. **Content admissibility.** Context files are read on every task, so every line is paid for
again on every session, indefinitely. A line is admissible only if an agent would produce worse
work without it, often enough to justify that recurring cost.

4.6.1. **Truth precedes admissibility.** The tests in §4.6.2 weigh what a line costs against
what it is worth. They assume the line is true; not one of them establishes it, and a
fabricated line passes all four - an invented fact is not recoverable from the tree (A1), an
agent that believes it will act on it (A2), it can be written to bear on most tasks (A3),
and nothing will ever falsify an invented rationale (A4). Invention is ruled out *before*
the tests are reached rather than by them: a line whose content is not known to be true
**MUST NOT** be written into a context file, however well it would score.

4.6.1.1. Where a fact is wanted and unknown, the answer is to leave it out, not to supply a
plausible one. A section with nothing known to put under it is omitted (§4.5.1); an unknown
that a durable document has a field for is written as *not recorded* (§7.1.5), which is a
statement about the record rather than a placeholder (§4.6.4) - it says the answer was not
captured, and it cannot be mistaken for one that was.

4.6.1.2. Rationale: this is the one failure a context file cannot absorb. Inadmissible content
(§4.6.4) costs budget, and an agent recovers from it by reading past it; a false line is acted
on, and the work it misdirects is not recovered by reading more carefully. The clause is worth
stating because these files are increasingly written *by* agents, and an agent asked to
describe a node whose facts it has not established is precisely the author that produces a
fluent, confident, false line. It binds a human author identically, and is stated here
because §4.6.2 gives neither of them any ground to refuse on.

4.6.2. An admissible line **SHOULD** satisfy all four tests:

| # | Test | Question it answers |
|---|------|---------------------|
| A1 | Non-derivable | Could an agent recover this by reading the tree or running the build? |
| A2 | Load-bearing | Does work actually go wrong without it? |
| A3 | Frequently relevant | Does it apply to most tasks in this node, rather than to a recognisable minority of them? |
| A4 | Stable | Will it still be true after the next few changes? |

A1 and A2 decide whether content may enter a context file at all. **A3 is the only test that
licenses removal of content that is true and useful**: such content is not deleted but
relocated to `docs/` (§7) and reached by pointer, so it is loaded when relevant instead of
always. A4 decides whether a line will still be worth its cost later.

4.6.3. **Admissible content.** The classes of admissible content are exactly the body
sections of §4.5, and nothing further: a line that belongs under none of those headings does
not belong in the file. Two of them are narrower than their heading suggests - a command is
admissible only where it is not discoverable from the tree or where the discoverable form is
wrong here, and a decision in force is one line and a link, never the rationale.

4.6.4. **Inadmissible content.** The following **SHOULD NOT** appear:

| Content | Why |
|---------|-----|
| Directory listings, file inventories, module maps | Derivable from the tree (A1). |
| Restatements or narration of frontmatter pointers | Duplicates machine-readable data (§4.5.4). |
| Explanation of the navigation protocol (§8) | Spec content, not instance content. |
| Descriptions of a language, framework, or tool | Available upstream, and better there. |
| Generic engineering advice | Not specific to this node (A2). |
| Aspirations, intentions, and unenforced conventions | Fail A2; if they are rules, give them enforcers (§4.5.2). |
| Placeholder or `TODO` text | Fails every test, and signals a template (§4.5.3). |
| Status, sequencing, ownership, what is next | Belongs to the tracker, not the repository (§7.3). |
| Anything time-connotated | See §4.7. |

4.7. **Time neutrality.** A context file **MUST** describe only the current state of the node.
Statements about what was formerly true, what has changed, or why something is no longer done
**MUST NOT** appear.

4.7.1. The following read as narration of a change and **SHOULD** be reported as findings by
conformance tooling: `currently`, `recently`, `no longer`, `previously`, `used to`, `formerly`,
`as of`, `we moved`, `migrated from`, `for now`, `temporarily`, `going forward`, and `TODO`.

Terms whose innocent uses are common - `now`, `since`, `still`, `new`, `old`, `legacy` - are
deliberately **absent** from that list. They violate §4.7 whenever they date a claim, but a
check that fires on every appearance of `now` teaches its readers to dismiss it, and a
dismissed check is worse than none. They are caught by review, not by grep. (`deprecated`
remains admissible as a declared ADR `status` (§7.2.1), but not as narration in a body.)

4.7.2. Rationale: an agent reading such a statement cannot date it. "Recently migrated to X" is
indistinguishable from "migrated to X three years ago", and both are indistinguishable from "a
migration to X is in progress". The reader must then verify the claim against the tree, which
is precisely the cost the context file existed to remove.

4.7.3. Nothing is lost by the rule. Change history is recorded by version control; decision
history by `adr/` (§7.2.1) and `decisions/` (§7.2.2); event history by `records/` (§7.2.3).
All three are dated **by design** (§7.1.3). Removing history from a context file
relocates it to the artifacts that can carry a date honestly.

4.7.4. §4.7 governs context files. It reaches every *time-neutral* document in `docs/` by way
of §7.1.3, and reaches none of the dated ones: a dated record may narrate freely, because its
reader can date what it says.

---

## 5. Pointers

A pointer's target is resolved **relative to the directory of the file that declares it**,
unless it is an absolute URL.

### 5.1 `up` - parent (cardinality 0..1)

5.1.1. `up` points to the context file of the node one level broader in ownership (a module's
`up` points at the project index, or at an intermediate parent module).

5.1.2. Every `module` **MUST** declare exactly one `up`. Following `up` transitively **MUST**
terminate at the `project-index` (no cycles - §5.5).

5.1.3. Semantics: **"zoom out."** An agent follows `up` to obtain broader context - project-wide
conventions, the module map, global constraints.

### 5.2 `ref` - children / related peers (cardinality 0..n)

5.2.1. `ref` is a list of pointers to context files that are **narrower** (children) or
**laterally related** (coupled siblings).

5.2.2. On the project index, `ref` **SHOULD** enumerate **every** module (it is the module
map). On a module, `ref` **SHOULD** list only siblings with which it is tightly coupled.

5.2.3. Semantics: **"zoom in / go sideways."**

5.2.4. `ref` entries **MAY** be plain path strings, or objects `{ at: <path>, hint: <string> }`
where `hint` is a one-line description of what lives there.

### 5.3 `dep` - upstream dependencies (cardinality 0..n)

5.3.1. `dep` is a list of pointers to context this node **builds on but does not own**. Targets
**MAY** lie outside the repository entirely (other repos, package registries, external doc
sites) - these are the *arbitrary upstream pointers*.

> A node with no upstreams **SHOULD** omit the `dep` key entirely. An empty list
> (`dep: []`) is valid and equivalent to omitting it; the same applies to `ref`.

5.3.2. Each `dep` entry **SHOULD** be an object:

```yaml
dep:
  - id: ng-ui                                   # short stable identifier   (REQUIRED)
    at: git@github.com:acme/ng-ui.git#AGENTS.md # path | git URL | https URL (REQUIRED)
    kind: repo                                  # repo | package | external-doc (RECOMMENDED)
    hint: shared Angular component library      # one line: what & why       (RECOMMENDED)
```

5.3.3. `at` **MAY** be: an in-repo path, a sibling-workdir path (polyrepo), a git URL
(optionally with a `#path` fragment naming the file to read in that repo), or an `https://`
URL to external documentation.

5.3.4. Semantics: **"go upstream."** `dep` targets are **read-only** from this project's
perspective. An agent follows `dep` to understand an interface or contract it consumes.

5.3.5. **Completeness.** Every dependency a node consumes across an ownership boundary
**SHOULD** be declared as a `dep`. This clause is **normative but not certified** (§9):
establishing that a declaration is *complete* means finding what a node consumes and does not
declare, which means reading source in every language the project builds with. That is a
language-aware job, and the ecosystem the project already uses does it better than a Markdown
linter can. A project that wants the completeness half enforced states it as a constraint and
names the enforcer that does it (§4.5.2) - an import-boundary lint rule, an architecture
test - exactly as it would for any other invariant tooling here cannot see.

### 5.4 Direction and reciprocity

5.4.1. `up` and `ref` **SHOULD** be reciprocal where they describe the same parent/child
relationship: if index `ref`s module *M*, then *M* **MUST** `up` to the index. Tooling **MAY**
verify this.

5.4.2. `dep` is **not** reciprocal; upstream nodes are unaware of their consumers.

### 5.5 Acyclicity

5.5.1. The `up` relation **MUST** be acyclic (it is a tree toward the root). `ref` and `dep`
**MAY** form cycles; agents traversing them **MUST** track visited nodes to terminate.

---

## 6. Discovery, rooting, and topology

### 6.1 Nearest-context discovery

6.1.1. An agent beginning work in directory *D* **MUST** locate its **current node** by taking
*D*, and if it contains no `AGENTS.md`/`CLAUDE.md`, walking up the directory tree to the nearest
ancestor that does. That file governs work in *D*.

### 6.2 Rooting

6.2.1. To reach the **project index** from any node, an agent follows `up` transitively until it
reaches the node with `kind: project-index`. This is guaranteed to terminate by §5.1.2 and
§5.5.1.

6.2.2. An agent **SHOULD** read the project index early: it holds the topology, the global
conventions, and the complete `ref` module map.

### 6.3 Topology

6.3.1. The project index **MUST** declare `topology`.

6.3.2. **`monorepo`** - all modules are subdirectories under the root, which is anchored at the
`.git` directory. `up`/`ref` pointers are in-repo relative paths.

6.3.3. **`polyrepo`** - the root is a **local workdir** that aggregates independently-versioned
module repos (e.g. as sibling checkouts or submodules). Cross-module pointers that cross a repo
boundary **MUST** be expressed as `dep` with a git URL (or a documented sibling-workdir path).

6.3.4. The node structure, frontmatter, and navigation protocol are **identical** across
topologies. Only pointer *target forms* differ (§5.3.3).

---

## 7. The `docs/` folder

### 7.1 Structure

7.1.1. Any node **MAY** have a `docs/` folder (at the path given by `docs`, default `./docs`).

7.1.2. Documents are partitioned by **subfolder**, each subfolder being one document *class*.
Every class is **durable**: `docs/` is the project's permanent record, and work in flight
belongs to the other substrate (§7.3). The standard defines the classes in §7.2; projects
**MAY** add classes, subject to §7.1.3 and §7.1.4.

7.1.3. **A class is dated or time-neutral.** Every document is either *dated*, so its reader can
date what it says, or *time-neutral*, so it says only what is true now. Its class decides
which, and a project adding a class **MUST**
declare which side that class falls on:

| Class | Mutability | Time |
|-------|------------|------|
| `adr/` (§7.2.1) | edited in place while the decision holds; a reversal is a new ADR | dated **by design**; the project's decision history |
| `decisions/` (§7.2.2) | immutable once recorded | dated **by design**; the project's decision history |
| `records/` (§7.2.3) | immutable once written | dated **by design**; the project's event history |
| every other class (§7.2.4 onward) | edited in place | time-neutral; §4.7 applies |

A time-neutral document that narrates its own history has no reader who can date the narration
and no mechanism that keeps it true. The history of a time-neutral document is its diff; the
history of a decision is an ADR; the history of an event is a record.

7.1.4. **Records and scaffolding.** Within `docs/`, a `README.md` and any file or folder whose
name begins with `_` (e.g. `_template.md`) is **scaffolding**: a file that helps an author
write records, rather than a record itself. Class naming, frontmatter and lifecycle rules apply
to records only. Scaffolding **SHOULD** sit inside the class it serves, so that an author
writing a document of that class encounters its template.

7.1.5. **An unknown is recorded as unknown.** A durable document is written from what was
established, and a field whose answer was not established **MUST NOT** be filled with a
plausible one: the honest entry is *not recorded*. This is §4.6.1 applied to the permanent
record, and it bites harder here than in a context file. An ADR outlives the
people who could correct it, so an invented alternative or an invented force stays, and the
next decision is argued against an option nobody ever considered; a record is dated evidence of
an event, and an invented detail in it is evidence of something that did not happen. Neither
gets repaired, because neither is distinguishable afterwards from what the document got right.

### 7.2 Document classes

7.2.1. **`adr/`** - Architecture Decision Records.
- Files **MUST** be named `NNNN-slug.md`: a zero-padded sequence number and a slug (§2),
  e.g. `0007-event-schema.md`.
- Each ADR **MUST** carry frontmatter `status: proposed | accepted | superseded | deprecated`.
- An `accepted` ADR is edited in place while its decision holds: where it drifted from the
  code, was refined, or was wrong in detail. It states the decision in force, and version
  control keeps the earlier wording. A change to what the ADR requires **SHOULD** leave a line
  `Changed YYYY-MM-DD: <what and why>` at the end of its Decision, so the document stays dated
  (§7.1.3).
- A **reversal** is a **new** ADR that references the old one; the old one's status becomes
  `superseded` with a pointer to the successor. An edit that changes what the decision *is* is
  a reversal and **MUST NOT** be made in place: its reasoning would be left in a diff nobody
  reads.
- Each ADR **SHOULD** additionally carry:

  | Key | Content |
  |-----|---------|
  | `revisit-when` | A **checkable** condition under which the decision reopens. |

- An ADR **MUST NOT** point at the document that states its decision as current fact. The link
  runs the other way (§7.4.2). The stating document is renamed
  or absorbed as the project changes while the decision stands, so a pointer in that direction
  goes stale in a file that the change gave nobody a reason to open.
- `revisit-when` **MUST** state a condition a reader can evaluate. *"When cost per signal type
  is measured"* is checkable; *"when we have more data"* is not, and **MUST NOT** be used - a
  field that degrades into "revisit later" is the same as no field.
- **Omitting `revisit-when` asserts permanence.** A provisional decision and a settled one look
  identical the moment they are written down, and nothing later separates them. The field is
  the only thing that tells them apart, so its absence is a claim,
  not an oversight.

7.2.2. **`decisions/`** - a lighter-weight decision log for choices too small for an ADR.
Append-only; entries **MUST** be dated. An entry **MUST NOT** be edited once written: an entry
someone needed to edit was a choice that deserved an ADR (§7.4.4).

7.2.3. **`records/`** - dated, immutable records of an event.

- A record states **what happened**, not what was chosen: a dependency upgrade and the API
  drift it caused, an incident and its cause, a completed migration, a benchmark run, a dated
  audit. An event has no alternatives; a decision does. That is the boundary against `adr/`
  and `decisions/`, and it is sharper than the boundary between those two.
- Files **MUST** be named `YYYY-MM-DD-slug.md`: the date the event happened, and a slug
  (§2), e.g. `2026-09-09-collector-0.155-to-0.156.md`. The date is the filename's job, so
  that the class sorts chronologically and every document in it is dated by construction.
- A record **MUST NOT** be edited once written. A correction is a **new** record.
- Time-connotated prose is **admissible and expected** here: the document is dated, so its
  reader can date every claim in it. §4.7 does not apply (§7.1.3).
- Records are the least rot-prone documents a project has, because nothing invalidates a
  completed event. A record is finished the moment it is written; there is nothing to revisit
  and nothing to garbage-collect.

7.2.4. **`glossary.md`** - the project's controlled vocabulary (its *ubiquitous language*).

- A project **SHOULD** maintain **exactly one** glossary, in the project index's `docs/`, so
  that one concept has one canonical term across every node.
- Each entry **MUST** give the canonical term and its definition. Each entry **SHOULD** also
  give the synonyms that are *not* to be used, and the reason each is rejected:

  ```markdown
  **Consumer**:
  Any client that reaches the platform through a published contract.
  Short form: none; always "Consumer".
  _Avoid_: "user" (conflates the person with the system), "client" (names the SDK).
  ```

- The rejected-synonym list is the load-bearing half of an entry. A glossary that only defines
  terms *records* vocabulary; one that names the terms to avoid *prevents drift*, and unlike a
  definition it is mechanically checkable, because an avoid-list is a search pattern.
  Conformance tooling **SHOULD** run that pattern over the project's context files and time-neutral
  documents, and report each hit.
- A synonym that one entry rejects and another entry makes canonical is the one case the
  pattern cannot decide: a grep does not know which entry a sentence is about, and the term is
  correct wherever the other entry applies. Such a synonym is still worth listing for a human
  reader, and tooling **SHOULD** exclude it rather than report it.
- Choose rejected synonyms knowing they will be run as a pattern. A word that ordinary
  technical English needs elsewhere - "message" in *commit message*, "measurement" in *the
  criterion is a measurement* - will fire on uses that have nothing to do with the domain, and
  a check that fires on innocent uses is dismissed rather than obeyed (§4.7.1 makes the same
  trade for the same reason). Either reject the specific phrase rather than the bare word, or
  accept the consequence and write the innocent sentence some other way.
- A glossary **MUST NOT** carry implementation detail or decisions. Its scope is naming:
  detail belongs to `AGENTS.md` (§4.5) or a durable class (§7.2.6), decisions to `adr/`
  (§7.2.1). A glossary **SHOULD** state this boundary in its own opening lines.
- The glossary is found **by convention, not by pointer**: it is `glossary.md` in the project
  index's `docs/`. `ref` carries edges between context files (§5.2.1), and a fixed path needs
  no edge - an agent that meets an unfamiliar term looks there without being told, exactly as
  it finds `AGENTS.md` itself. It **MUST NOT** be inlined into a context file: it grows with
  the domain, while §3.4 bounds what may be read on every task.
- Generated output that names a domain concept - identifiers, test names, commit messages,
  issue titles, doc prose - **SHOULD** use the glossary's term. A concept absent from the
  glossary is a signal: either language is being invented that the project does not use, or
  the glossary has a real gap and **SHOULD** be extended by the same change.

7.2.5. **`concept/`** - the project's durable design intent: the reasoning that shaped the
system and still governs how it is extended.

- It **SHOULD** cover, in whatever division suits the project: **purpose and drivers** (why the
  system exists, and the forces it was built against), **principles** (the rationale behind
  each entry in the project index's `## Principles`, §4.5.5), and **criteria** (what the system
  must achieve for its design to be considered met).
- Files **MAY** be numbered `NN-slug.md` to fix a reading order, so that an agent can load the
  document in the order its argument develops rather than alphabetically.
- **Planning state MUST NOT appear.** Phasing, roadmaps, risk registers, and open-item lists
  describe the project's current *position*, not its *intent*. This is not a rule peculiar to
  `concept/`: it is §7.3 applied to the class where the temptation is strongest, and the
  destination is the tracker.
- **Fulfilment MUST NOT be authored.** Criteria state what must be true; how much is true is a
  *measurement*. A measurement written as prose cannot be dated by its reader (§4.7.2), so
  fulfilment **MUST** be either generated from tests and checks, or written once as a dated
  assessment in `records/` (§7.2.3). It is never a maintained document.
- Description a reader could obtain from the tree - component inventories, module diagrams,
  configuration listings - **SHOULD NOT** appear: it is derivable (A1) and it rots (A4).

7.2.6. Other **RECOMMENDED** durable classes: `guides/` (how-to), `runbooks/` (operational),
`references/` (specs, schemas), `domain/` (domain rules and invariants that hold independently
of any implementation of them).

### 7.3 Substrates: the repository and the tracker

7.3.1. Durable knowledge lives in the **repository**. Work lives in the **issue tracker**.
These are a project's two substrates, and the boundary between them is load-bearing:

> **Docs describe. Issues track.**
> A document never states status. An issue never holds the durable answer.

7.3.2. Status, sequencing, ownership, and what is next **MUST NOT** appear in `docs/` or in a
context file. They belong to the tracker. This covers roadmaps, phasing, risk registers,
open-question lists, bug lists, feature backlogs, and any statement of how far a piece of work
has got.

> **The `status:` of an ADR is exempt** (§7.2.1), and is the only exemption. That field reports
> a decision's own lifecycle - whether the project is bound by it - and not how far any work has
> got. It is invalidated by a superseding ADR, which is an event in the repository that a reader
> can see, so it has the observer §7.3.3 requires. Conformance tooling **MUST NOT** report an
> ADR's `status:` as a §7.3.2 finding.

7.3.3. Rationale: the two substrates differ in **what invalidates them**. A tracker item is
invalidated by work happening, and the tracker is the thing that observes work happening. A
document has no such observer, so a document that states status has no invalidation event its
reader can see: it rots silently, and nothing detects it. That is the most common form of
documentation rot there is. The split is the durable-versus-transient axis of §7.1.3 applied
one level up.

7.3.4. The tracker **MAY** be any system that observes work - an issue tracker, a board, a
pull-request queue. A project without one has nowhere to keep work state; it **MUST NOT**
conclude that `docs/` will do.

7.3.5. **The tracker is addressed once, at the project index.** A standard whose whole method is
typed, explicit pointers cannot leave its second substrate unaddressed: §8.3 sends an agent to
the tracker, so the tracker needs a location. The `tracker` key (§4.2) carries it:

```yaml
tracker:
  at: https://github.com/acme/platform/issues   # URL or org/repo    (REQUIRED)
  kind: github                                  # github | gitlab | jira | linear | other
  hint: work state, one project board           # one line           (RECOMMENDED)
```

7.3.5.1. `tracker` appears **exactly once** in a project, on the `project-index`, for the same
reason `topology` does (§4.2): it is a property of the project, not of a node. A module
**MUST NOT** declare one.

7.3.5.2. **No document names an issue.** Individual documents **MUST NOT** carry a pointer to a
tracker item, singly or as a list. A durable document outlives the work that produced it, so a
link to that work is a pointer whose target stops being relevant while remaining resolvable: it
invites a reader to reconstruct a decision from a closed ticket rather than from the record in
front of them. The substrate boundary is crossed once, at the project level, and not once per
document.

7.3.5.3. The consequence is deliberate: *"which issue closed this?"* is **not** answerable from
the repository. *"Why is it like this?"* is, and that is the question the repository exists to
answer (§7.3.1). A project wanting the audit trail can keep it where the invalidation lives, by
having the issue link the durable document.

7.3.6. A document is **not** disqualified by having been produced *from* work. Distilling what
a completed piece of work established - a constraint learned, an interface fixed, a decision
taken - into the appropriate class (§7.2) is how durable knowledge is made. What may not cross
the boundary is the work's *state*.

### 7.4 Routing content to a destination

7.4.1. Sections 3 and 7 define **where** knowledge may live. This section defines **which**
destination a given piece of knowledge belongs in. Each piece has exactly one home. The
following rules **SHOULD** be applied in order; the first that matches wins.

| # | If the content is | It belongs in |
|---|-------------------|---------------|
| R1 | status, sequencing, ownership, or what is next | the tracker (§7.3) |
| R2 | an invariant, command, trap, or boundary that an agent needs on **most tasks** in a node (A3, §4.6.2) | that node's `AGENTS.md` (§3, §4.5) |
| R3 | a decision whose rationale would otherwise be re-litigated or silently reversed | `docs/adr/` (§7.2.1) |
| R4 | a decision that is thin, cheaply reversible, or was closed without commitment | `docs/decisions/` (§7.2.2) |
| R5 | a completed event whose detail is worth keeping | `docs/records/` (§7.2.3) |
| R6 | anything else a **recognisable minority** of tasks needs: explanatory or reference detail, and equally a rule that binds only those tasks (§7.4.1.1) | the appropriate durable class (§7.2.6), reached by pointer |

7.4.1.1. **R2 and R6 divide on frequency, not on kind.** Being a rule does not route content
to a context file: R2 carries A3 (§4.6.2) in its own wording, and A3 is the test that exists to
keep true-but-occasional content out of the file every task pays for. A genuine invariant that
binds a recognisable minority of tasks therefore falls to R6, and goes to the class that owns
what it constrains - `domain/` for an invariant that holds independently of its implementation,
a runbook for an operational rule, a reference for a schema - reached by pointer from the node's
`AGENTS.md` and not restated there (§7.4.2). R6 says *anything else* for this reason: the table
is applied in order and the first match wins, so a row that recognised only explanation would
leave a rarely-firing rule matching nothing, and the nearest row that would take it is the one
A3 refuses.

7.4.1.2. **A relocated rule keeps its enforcer.** Routing a rule to a durable class under
§7.4.1.1 does not relax §4.5.2: the entry **SHOULD** still name the test, lint rule, or CI job
that enforces it, or still be marked `(unenforced)`. Whether a statement is an invariant or an
aspiration is a property of the rule, not of the file it sits in, and a relocation that dropped
the enforcer would make A3 a route for quietly turning the first into the second.

7.4.2. Content **MUST NOT** be written to two destinations. Where a second destination needs
it, that destination **MUST** link to the first rather than restate it. Two copies of a rule
are two rules, and they will diverge.

7.4.2.1. **The link runs from the stating document to the ADR.** A document that
states a decision as current fact **MUST** cite the ADR that decided it; the ADR **MUST NOT**
cite the document (§7.2.1). Both halves of that rule earn their place. The citation lives in
the file that changes, so it is repaired by the same commit that invalidates it, and it is an
ordinary reference that a link checker can resolve. The reverse pointer would sit in a
file that commit does not touch. Where two documents could each reasonably state the same fact,
whichever one cites the ADR is the one that states it, and the other links to *it*.

7.4.3. A rule and the prose describing it are **substitutes, not complements**. When a
constraint gains an enforcer (§4.5.2), the prose arguing for it **SHOULD** be reduced to the
one-line statement plus the enforcer's name; the argument belongs in the ADR that decided it.

7.4.4. **On checking §7.4.** Routing is a judgment made at the moment content is written, and
it **cannot be reliably recovered afterwards**: a paragraph that should have been an ADR is not
distinguishable, after the fact, from a paragraph that belongs where it sits. Conformance
tooling therefore checks the **taxonomy** (that destinations exist and obey their own rules,
per §7.1 to §7.3) and **not** the routing. A misroute is nonetheless detectable *indirectly*,
by the symptom it leaves in the destination that wrongly received it:

| Symptom | Likely misroute |
|---------|-----------------|
| A document stating status, ownership, or what is next | an issue (R1) |
| A context file over the §3.4 budget | detail that belongs in a durable class (R6) |
| Time-connotated prose in a time-neutral document (§4.7) | rationale that belongs in an ADR (R3), or an event that belongs in `records/` (R5) |
| An ADR of two lines with no rationale | a `decisions/` entry (R4) |
| An edited `decisions/` entry or record | a choice that deserved an ADR (R3) |
| A durable doc no context file points to | content that was never routed, only filed |

Because §7.4 is applied when content is written, it **SHOULD** be reachable from the project
index, so that it governs at authoring time rather than at review time.

---

## 8. Agent navigation protocol

A conformant agent **SHOULD** follow this protocol. It is the operational payoff of the
standard.

8.1. **Orient.** On starting a task in directory *D*, discover the current node (§6.1). Read its
context file frontmatter and body.

8.2. **Widen only as needed.** If the task needs project-wide conventions, build/test commands,
or the module map, follow `up` to the project index (§6.2) and read it. Do **not** load
unrelated modules.

8.3. **Traverse by intent.** Resolve the task to a pointer:

| Intent | Traversal |
|---|---|
| project-wide rule / command / module map | `up` → project index (+ its `docs/`) |
| work inside another module *X* | index `ref` → *X*'s `AGENTS.md` → `X/docs/adr/` |
| understand a consumed interface/contract | `dep` → target repo's `AGENTS.md` or external doc |
| *why* is it built this way | nearest `docs/adr/` then `docs/decisions/` |
| what happened during an upgrade, incident, or migration | nearest `docs/records/` |
| what a domain term means | the project index's `docs/glossary.md` |
| current state of feature *F* | the project index's `tracker` (§7.3.5), never `docs/` |

8.4. **Respect constraints.** Before changing a node, read its `## Constraints` and the ADRs it
cites. An `accepted` ADR is binding (§7.2.1).

8.5. **Write to the right place.** Apply the routing rules of §7.4.1 in order. In short:
status and plans to the **tracker**; a hard-to-reverse decision to a **new ADR** in the nearest
owning node's `adr/`; a smaller lasting choice to a **`decisions/`** entry; a completed event
to **`records/`**; a stable rule about *how to work in this node* to the node's **`AGENTS.md`**.

8.6. **Close the loop.** When a piece of work lands, distil what it established into the
appropriate durable class (§7.3.6). The work's *state* stays in the tracker and is not copied
into `docs/`.

8.7. **Budget.** Prefer the smallest set of hops that answers the task. Every pointer not
followed is context budget preserved.

---

## 9. Conformance levels

A project **MAY** claim one of three cumulative levels.

**Level 1 - Minimal (navigable root).**
- The root has an `AGENTS.md` with `kind: project-index` and `topology`.
- Every module (if any) has an `AGENTS.md` with `kind: module` and a valid `up`.
- The project index is reachable from every node via `up` (§6.2).

**Level 2 - Navigable graph.**
- All of L1, plus: the index's `ref` enumerates every module (§5.2.2).
- Every declared `dep` is well-formed and its target resolves (§5.3.2, §5.3.3).
- `up`/`ref` reciprocity holds (§5.4.1).

**Level 3 - Documented & maintained.**
- All of L2, plus: the `docs/` taxonomy (§7) is in use; major decisions are captured as ADRs;
  every class obeys its own naming and mutability rules (§7.1.3, §7.2); context files respect
  the size budget (§3.4).

> **Levels certify structure, not content.** The body-section requirements (§4.5), enforcer
> naming (§4.5.2), content admissibility (§4.6) and the truth it presupposes (§4.6.1, §7.1.5),
> time neutrality (§4.7), the substrate rule (§7.3) and routing (§7.4) are **normative but not
> certified**. They are properties of prose
> rather than of the tree, and a level that claimed to verify them would claim more than
> tooling can establish (§7.4.4).
> A project **MAY** report them as separately reviewed; it **MUST NOT** present a conformance
> level as evidence of them.

L2 certifies that the graph a project **declares** is navigable and resolves. It does not
certify that the declaration is complete: §5.3.5 gives the reason, and it is a different one
from the clauses above - not that the property is prose, but that establishing it means
reading source in languages this standard knows nothing about. A level that claimed it would
be claiming the work of a tool that is not here.

---

## Appendix A - Minimal conformant project

```
my-project/
  AGENTS.md          # kind: project-index, topology: monorepo
  CLAUDE.md          # symlink → AGENTS.md
```

## Appendix B - Frontmatter quick reference

```yaml
# project index
---
kind: project-index
title: My Project
topology: monorepo
ref:
  - { at: services/api/AGENTS.md, hint: HTTP API }
  - { at: web/AGENTS.md,          hint: web client }
dep:
  - { id: shared-ui, at: git@github.com:acme/shared-ui.git#AGENTS.md, kind: repo, hint: design system }
tracker:
  at: https://github.com/acme/platform/issues
  kind: github
  hint: work state; nothing here states status
docs: ./docs
---

# module
---
kind: module
title: API service
up: ../../AGENTS.md
ref:
  - { at: ../worker/AGENTS.md, hint: shares the job queue }
dep:
  - { id: payments-api, at: https://docs.payments.example/api, kind: external-doc }
docs: ./docs
---
```

```yaml
# ADR (§7.2.1)
---
status: accepted                  # proposed | accepted | superseded | deprecated
date: 2026-09-09
revisit-when: cost per signal type is measured against real traffic
---
```

See [`templates/`](./templates/) for full, copy-ready files.

---

## Appendix C - What changed in 2.0

2.0 adds the content half of the standard: 1.0 governed where context files live and how they
link, and said almost nothing about what they contain.

The major version is deliberate. Two document classes are removed, along with a documented
linter flag, an L3 clause and a frontmatter key. A 1.0 tree that used the ephemeral classes
is no longer conformant, and a job pinned to `--strict` starts failing on it. That is a
breaking change and is versioned as one.

**New.** Body sections with per-section requirement levels and named enforcers (§4.5), a
file-shaped one written as a resolvable link (§4.5.2.1); the A1-A4 admissibility test (§4.6),
gated by the rule that a line must be true before it is worth anything (§4.6.1), with its
counterpart for the permanent record (§7.1.5);
time neutrality (§4.7); `records/`, a dated immutable class for events (§7.2.3);
`glossary.md` (§7.2.4); `concept/` (§7.2.5); the substrate rule (§7.3); routing rules R1-R6
(§7.4); the ADR field `revisit-when` (§7.2.1); the `tracker` key, which gives the second
substrate an address (§4.2, §7.3.5); a tree-wide scaffolding exemption (§7.1.4), generalised
from the `adr/`-only carve-out of 1.0.

**Changed.** An accepted ADR is edited in place while its decision holds, and only a reversal is a
new ADR (§7.2.1). Document classes are split into dated and time-neutral (§7.1.3).

**Removed.** Per-document issue links: no document names a tracker item, and the ADR field
`decides` is gone with that rule (§7.3.5.2). The ephemeral classes `plans/` and `reviews/`,
their filename grammar and `status`/`feature` frontmatter, the
distillation-and-garbage-collection lifecycle, and `docs/archive/`. The frontmatter key
`updated`: version control dates a file exactly, which made a hand-maintained copy of that
date derivable content and an unverifiable self-report at once (§4.2.1). An ephemeral
document is required to state its own status, which §7.3 assigns to the tracker; the
lifecycle existed to compensate for the fact that nothing invalidates such a document, and a
tracker provides that for free. What survives is the distillation *duty* (§7.3.6): a
completed piece of work still has to leave its durable residue behind.

**Migrating from 1.0.** Move open `plans/` and `reviews/` content to the tracker; distil the
rest and delete the files. Move anything in `docs/archive/` that records a completed event to
`records/`, renamed `YYYY-MM-DD-slug.md`; delete the remainder. Delete `updated:` from every
context file and read the date out of git instead. Renumbering: 1.0's section 7.5 is 2.0's
§7.4, and 1.0's section 7.2.3 class list is 2.0's §7.2.6. (Historical numbers are
written without the section sign, so that a mechanical reference check over this document
resolves every `§` it finds.)

**Effect on conformance levels.** A 1.0 project keeps the level it had. L3's
ephemeral-lifecycle clause is gone and nothing replaces it, so no level is lost by leaving
1.0 plans and reviews in place. **The migration signal is a finding, not a demotion**: every
1.0 plan and review declares its own `status:`, which §7.3.2 reports on every run, so a job
that runs `--strict` fails until those files are migrated. That is the intended shape. §9
certifies structure, and which substrate a project keeps its work state in is not a property
of the tree; a level that moved on it would claim more than the tooling establishes.

**Tooling.** `ads-lint`'s `--stale-days` flag is removed, along with the staleness clock it
served. A 1.0 invocation that passes it is accepted and ignored, with a deprecation notice, so
an existing CI job does not break on upgrade. Three checks are added, all ungated for the
reason above: the substrate check (§7.3.2), enforcer resolution (§4.5.2.1) and the glossary
avoid-list (§7.2.4). Each of them fails `--strict`.
