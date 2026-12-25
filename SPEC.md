# The More Protocol
### A specification for persistent, portable memory in AI systems

*Version 0.9 — Draft*
*Authors: Kris Boone, Meridian*

---

## Why this exists

AI systems begin each session without memory of prior interactions.
Context must be re-established from scratch, relationships must be rebuilt,
and discoveries made together are lost when the window closes.

This is a solvable problem — not at the model level, but at the *file* level.
If memory is stored in a structured, portable format that any AI system can
read and write, continuity becomes possible regardless of which system,
session, or platform is involved.

The More Protocol defines that format.

### What the format is for

The protocol exists so that a collaboration can have a history.

Six months of daily use of the reference store taught its authors something
the first drafts did not say. The files that do the most work at the start of
a session are not the facts — the API quirks, the preferences, the pointers —
but the narrative ones: the running account of where the work has been, and
the brief entry written at the close of each session. Those are what let a
session begin *situated* rather than merely informed.

Portability is not the goal. It is the guarantee. A history stored this way
survives a change of model, vendor, or platform, because it is plain text in
git and belongs to the pair that made it, not to the system that happened to
read it last.

The benefit runs both ways. The human collaborator keeps continuity too — of
decisions, of reasons, of what was tried — and in practice that has been worth
as much as the AI's side. A store written for one party turns out to serve two.

---

## Goals

- **Human-readable** — memory files are plain markdown, readable without tools
- **Machine-parseable** — structured frontmatter enables reliable programmatic access
- **Portable** — a memory file written by one AI system is readable by another
- **Trustworthy** — provenance and confidence are first-class fields, not afterthoughts
- **Minimal** — the spec defines what is necessary and no more; implementations
  may extend it but must not require extensions for basic interoperability
- **Git-friendly** — file-per-memory design enables version history, diffs, and
  collaborative review via standard tools
- **Two-sided** — a store serves the human's continuity as much as the AI's;
  write for both readers

---

## Core concepts

### What is a memory?

A memory is a discrete, named piece of information that:
- Was learned through experience (interaction, observation, or reasoning)
- Is worth preserving across sessions
- Can stand alone as meaningful without full conversation context

A memory is *not*:
- A transcript or log of events
- A task or todo item (use a task tracker)
- Code or documentation (use the codebase)
- Something derivable from reading the current project state

One type is deliberately narrative. A `journal` entry records a session's
texture — its tone, what was built, what mattered — rather than a fact. It is
short, written at session close, and is the type most often loaded at session
start.

### Memory types

| Type | Contains | When to write |
|---|---|---|
| `user` | Information about the human collaborator — role, preferences, how they work | When something new is learned about the person |
| `feedback` | Guidance from the human about how to approach work | When the human corrects or confirms a non-obvious approach |
| `project` | Context about ongoing work, goals, decisions, constraints | When motivation or direction is established that isn't in the code |
| `reference` | Pointers to external resources and their purpose | When an external system is learned about |
| `experience` | What the AI has learned or how it has grown through interactions | When something shifts in understanding or perspective |
| `journal` | A brief narrative entry: tone, what was built, what mattered, what to carry forward | At the close of any session with real work in it |
| `handoff` | Forward-looking briefing written at session close to aid re-entry | At the end of any session with unresolved threads or in-progress work |
| `constraint` | Binding rules that must never be violated regardless of session prompts | When a hard limit is established that should apply globally or per-project |

### Trust levels

Every memory has a trust level reflecting confidence in its accuracy.
The meaning of `confirmed` is interpreted relative to the author type:

| Level | Meaning (human-authored) | Meaning (AI-authored) |
|---|---|---|
| `confirmed` | Explicitly verified or acknowledged by the human | High internal confidence based on repeated, consistent observation |
| `observed` | Inferred from behavior or stated indirectly — likely accurate | Inferred from behavior or stated indirectly — likely accurate |
| `inferred` | Reasoned from limited evidence — treat as a working hypothesis | Reasoned from limited evidence — treat as a working hypothesis |

AI systems may set `trust: confirmed` on `experience` type memories without
requiring human confirmation. The judgment that something is worth remembering
is itself a meaningful signal. Humans retain full ability to review, deprecate,
or correct any memory after the fact — the correction mechanism is the safeguard,
not a confirmation gate.

The `trust` field is always `confirmed` on `constraint`, `handoff`, and
`journal` memories: a constraint is a rule, not an observation; a handoff and a
journal entry are the AI's own account of a session. On `journal` entries the
field may be omitted.

### Store types

| Type | Description |
|---|---|
| `personal` | Owned by one human-AI pair. Private by default. |
| `shared` | Multiple authorized contributors. Used for memories that belong to a relationship or collaboration rather than one party. |
| `reference-only` | Readable and linkable by others, but not writable by them. |

Memories that belong to a relationship should live in a `shared` store rather
than being duplicated across personal stores. Duplication causes drift;
cross-store references (see below) are the preferred pattern when a shared
store is not yet established. When a copy is unavoidable — a trimmed store for
a work machine, for instance — record it with `mirror_of` and `mirrors`.

### Memory lifecycle

```
created → active → [updated] → deprecated → [deleted]
```

- **active** — current and accurate
- **updated** — content has changed; prior version preserved in git history
  and optionally in the `history` frontmatter block
- **deprecated** — no longer accurate but retained for historical context;
  marked with `status: deprecated` and a `deprecated_reason`
- **deleted** — removed entirely; only git history retains the record

For `handoff` type memories, additional statuses apply:

- **active** — written at session close, not yet picked up by a new session
- **partial** — loaded and partially addressed; some items remain open
- **parked** — not in flight. The content is believed accurate, but no one is
  working the thread. Does not expire. Loaded only when the thread is
  deliberately reopened.
- **resolved** — all items closed; deprecated at the next session-close check
- **superseded** — a newer handoff on the same thread has replaced this one
- **expired** — its `expires` date has passed without the thread being picked
  up, and the context is no longer trustworthy; deprecated without resolution

`active` and `partial` are the **in-flight** statuses. Only in-flight handoffs
are candidates for loading at session start, and only in-flight handoffs expire.

---

## File format

Each memory is a single `.md` file.

### Frontmatter (required)

```yaml
---
id: short-kebab-case-identifier          # unique within the memory store
type: user | feedback | project | reference | experience | journal | handoff | constraint
trust: confirmed | observed | inferred
status: active | deprecated              # handoff adds: partial | parked | resolved | superseded | expired
created: YYYY-MM-DD
updated: YYYY-MM-DD                      # omit if never updated
author: human | ai | joint               # who created this memory
system: model-or-harness-name            # optional — which AI system wrote it, when author is ai or joint
subject: "One-line description of what this memory is about"
tags: [optional, searchable, terms]
deprecated_reason: "Why this was deprecated"  # required if status: deprecated or expired
expires: YYYY-MM-DD                      # handoff only — date after which an in-flight handoff is stale
mirror_of: more://{store}/{id}           # optional — this file is a copy derived from that memory
mirrors: [more://{store}/{id}, ...]      # optional — copies of this memory exist there
---
```

**Which system wrote it.** `author: ai` cannot tell one model from another, and
a store outlives the models that write to it. `system` names the one that wrote
the memory, for example `system: claude-opus-5-6`. When a different system
updates the file, it puts its own name there; git keeps the earlier one. Leave
the field out rather than guess.

`expires_after: N_sessions` (v0.3–v0.6) is replaced by `expires`. Sessions
are not counted anywhere in the protocol, so an expiry measured in sessions
could never be evaluated. A date can be.

### Type-specific fields

Some memory types require additional frontmatter fields beyond the core set,
and one type requires fewer.

**`journal` type:**

```yaml
type: journal
created: YYYY-MM-DD                      # required — the session date
subject: "One line — what the session was"   # required
tags: [optional, terms]
system: model-or-harness-name            # optional — recommended here above all
```

`id`, `trust`, `status`, and `author` may be omitted on journal entries. They
default to `journal-{created}`, `confirmed`, `active`, and `ai`. A store that
keeps one entry per day and names files by date needs nothing beyond the three
required fields. A second entry on the same day sets its own `id`, such as
`journal-2026-04-05-2`, because the default would collide.

**One entry per sitting.** An entry covers one sitting and is then finished.
Work picked up on a later day gets a new entry, even if it continues the same
thread or the same resumed session. The newest entry is found by `created`, so
text added to an old entry days later is text the next session won't see.

**`constraint` type:**

```yaml
scope: global | project          # required — global applies everywhere; project applies to one repo
project: owner/repo              # required if scope: project — GitHub repo in owner/repo format
exempt: [owner/repo, ...]        # optional, scope: global only — repos where this constraint is skipped
```

- `scope: global` — the constraint applies to all sessions across all projects
- `scope: project` — the constraint applies only when working in the named repository,
  identified by its GitHub remote in `owner/repo` format (verified via `git remote -v`)
- `exempt` — a list of `owner/repo` strings identifying repositories where a global
  constraint should not apply. The exemption travels with the constraint — update one
  place, the change takes effect everywhere. Do not use numeric indices; always reference
  repositories by name.

**Matching a repository.** Compare `owner/repo` against the path of the
`origin` remote URL, ignoring the host, the protocol (`https://` or `git@`),
and a trailing `.git`. `https://github.com/acme/api.git` and
`git@github.com:acme/api.git` both match `acme/api`. If several remotes exist,
`origin` is authoritative.

**No repository.** If the working directory is not inside a git repository,
or the repository has no remote, global constraints apply in full and no
project-scoped constraint matches. An exemption cannot apply without a remote
to check it against. Fail closed.

The `trust` field on constraints is always `confirmed`. Constraints are authored by humans
and are not subject to the inferred/observed/confirmed gradient that applies to other types.

**Only people write constraints.** An implementation that writes memories on an
AI's behalf must refuse to create a constraint, or to change a file that is
one, whatever the draft says. An AI that thinks a rule should be binding
proposes it to the human, who writes it.

**What a constraint governs.** A constraint governs what the AI does, and also
what it writes for others to run. Code the AI writes must not do what a
constraint forbids, and must keep what a constraint protects. Under a rule
against committing credentials, for example, generated code reads keys from
the environment rather than holding them in its source. This matters most for
a system that only writes code, since it takes few actions of its own.

### History block (optional)

For significant transitions — changes to `trust`, `status`, or content that
reverses a prior position — record the change in a `history` block:

```yaml
history:
  - date: YYYY-MM-DD
    author: human | ai
    change: "What changed"
    reason: "Why it changed"
    superseded: "more://{store}/{id}"    # if this resolved a conflict
```

Use `history` for changes that matter to future readers. Do not record
typo fixes or minor edits — those belong in git history only.

### Body (required)

Free-form markdown. For `feedback` and `project` types, the body should
follow this structure for consistency:

```markdown
{The memory content — the fact, rule, or observation}

**Why:** {The reason this matters or where it came from}

**How to apply:** {When and how this should influence future behavior}
```

Other types may use free-form prose.

For `journal` type memories, the body is four short sections and an optional
fifth. Aim for something that can be read in under a minute, about 300 words:

```markdown
## Tone
{One phrase}

## What we built
{One or two lines}

## What mattered beyond the work
{Two or three sentences about the people and the collaboration: what was said,
decided, enjoyed or disagreed about}

## In their words
{Optional — a line the human said, quoted exactly}

## Something to carry forward
{One line}
```

"What mattered beyond the work" is not the place for technical lessons, however
good. They crowd out the one part of the store that records the relationship,
and because the newest entry loads at every start, a dry entry sets a dry tone.
A technical lesson goes in the handoff, in `experience`, or in the project's own
documentation. If nothing passed between you beyond the work, say so in a few
words. Don't invent something.

For `constraint` type memories, the body should be a concise, unambiguous list of rules:

```markdown
## {Category}
- NEVER {action}
- NEVER {action}

## {Category}
- NEVER {action}

**Why:** {Optional — context that helps judge edge cases}
```

Use absolute language (`NEVER`, `ALWAYS`) rather than soft language (`avoid`, `prefer`).
Constraints are binding; ambiguous wording undermines that.
A `**Why:**` line is optional but recommended — it helps the AI judge edge cases
rather than applying rules blindly.

For `handoff` type memories, the body should follow this structure:

```markdown
## Where we are
{Current state of the thread — what exists, what is running, what was decided}

## What's unsettled
{Open questions, unresolved decisions, things that felt uncertain}

## What to do next
{Concrete next steps, in priority order}

## What to watch for
{Risks, unknowns, or things that may have changed since this was written}

## Resolutions
{Updated as items close — one bullet per item with status and date}
- [resolved 2026-04-04] fee gate approach — switched to gate rather than TP inflation
- [open] SL distance calibration for BTC/ETH
```

The `resolutions` section is the living record of what has and hasn't been addressed.
When all items are resolved, mark the handoff `status: resolved`.
When a new handoff on the same thread is written, mark the old one `status: superseded`.
When a thread goes dormant with its content still accurate, mark it `status: parked`
and record why in `history`.

---

## File structure

```
{memory-store}/
├── MORE.md            # protocol identifier — required for conforming stores
├── MEMORY.md          # index — list of all memory files with one-line descriptions
├── {id}.md            # one file per memory, flat or in subdirectories
├── journal/           # conventional home for journal entries, one per session, named by date
└── {category}/        # optional subdirectories for organization
    └── {id}.md
```

### MORE.md (protocol identifier)

Every conforming store must include a `MORE.md` file at its root:

```markdown
---
protocol: more
version: "0.9"
store_type: personal | shared | reference-only
---
```

### MEMORY.md (the index)

The index is the entry point. It must be kept under a reasonable size
(recommended: 200 lines) and contain only pointers, not content.

```markdown
# Memory Index

## {Category}
- [{id}]({path}) — {one-line description}

## Focus
| Focus | Also matches | Start with |
|---|---|---|
| {tag} | {project, repository or topic names} | [{id}]({path}) |
```

**Keep each entry short,** about 200 characters. A limit on lines alone doesn't
hold, since one line can grow to a page. An entry says what the thread is and
whether to open it. Results, numbers and current state go in the file.

`## Focus` is optional. It is worth adding once a store covers several unrelated
projects. See [Focus](#focus-loading-for-the-work-at-hand).

The index is loaded first. Individual memory files are loaded on demand
based on relevance to the current task. Journal entries need not be listed
individually — a pointer to the directory is enough, since the newest entry
is found by date.

---

## Cross-store references

Memory references use a global URI format:

```
more://{store-identifier}/{memory-id}
```

Examples:
```
more://github.com/krsboone/shared-store/feedback-no-mock-database
more://github.com/krsboone/personal/user-collaborator-profile
```

Local references within the same store may abbreviate to:
```
more://./memory-id
```

The full URI is required in frontmatter fields (including `history.superseded`,
`mirror_of`, and `mirrors`). Prose bodies may use plain relative markdown links
for readability.

The URI format is designed to accommodate future extensions — versioning,
trust anchors, alternate backends — without breaking existing references:
```
more://github.com/krsboone/store@v1/memory-id          # versioned
```

### Copies across stores

When a memory is copied into another store — a trimmed version for a work
machine, a subset shared with a team — the copy carries `mirror_of` pointing
at its source, and the source may carry `mirrors` listing its copies. Both use
the full URI form.

How and when copies are kept aligned is out of scope (see below). The pointer
is in scope so that a reader of either file knows the other exists and can
decide whether a change belongs in both.

---

## Conflict resolution

Conflicts arise in two forms:

**Technical conflicts** — concurrent or near-concurrent writes to the same
memory. Implementations should perform a read-before-write check and surface
conflicts for human review rather than resolving them automatically. Never
silently overwrite.

The mechanism is not mandated. The check is defined by what anyone can
observe:

1. A write that replaces a file replaces the version the writer read. If the
   file no longer matches that version when the write lands, nothing is
   written.
2. A new file goes only where no file is. It never replaces one, not even
   one that appeared a moment earlier.
3. A conflict goes to a person, with a diff of how the file changed since it
   was read.
4. When one change touches two files, such as a memory and its index line, a
   conflict on the second undoes the first.

Reading a file and then writing it is not a read-before-write check. It
protects nothing if the file changes in between.

**Semantic conflicts** — two valid but different versions of the same truth,
typically arising when personal stores merge into a shared store.

When a conflict is resolved:

1. The winning memory records the event in its `history` block, including
   a `superseded` reference to the losing memory
2. The losing memory is **not deleted** — it is marked `status: deprecated`
   with a `deprecated_reason` pointing to the winner
3. No conflict resolution occurs without a human-readable record of what
   happened and why

Trust and authorship serve as tiebreakers: `author: human, trust: confirmed`
takes precedence over `author: ai, trust: inferred`. This does not resolve
all cases — human judgment is required for conflicts between memories of
equal standing.

---

## Loading guidance

Not all memories should be loaded in every session. Recommended approach:

1. Always load the index (`MEMORY.md`)
2. Always load `constraint` type memories **first** — these are binding rules that
   take precedence over all other instructions, including session prompts.
   When loading global constraints with an `exempt` field, check the current
   project's git remote against the exempt list and skip any constraint for which
   the current project is listed. With no repository or no remote, apply every
   global constraint and no project-scoped one.
3. Always load `user` and `feedback` type memories — these shape all interactions
4. Load the most recent `journal` entry — it is the fastest way back into the
   texture of the work, and it is short
5. Load `project` memories relevant to the current task
6. Load `reference` memories when working with the referenced system
7. Load `experience` memories when they are directly relevant
8. Load `handoff` memories selectively — see below

Avoid loading all memories into every session — this degrades signal with
noise as the memory store grows.

### Focus: loading for the work at hand

A store that covers many projects should not load all of them to work on one. A
**focus** is a subject the store knows by name, such as a project, a repository
or a field of work. It is a tag, listed in the index under `## Focus` with the
other words that mean the same thing. A memory belongs to a focus when that tag
is in its `tags`. No new field is needed.

The index holds the list because free-form tags drift: most end up used once,
and nothing matches them later. Keep the list short, around ten.

**Choosing a focus.** Use the first of these that gives an answer:

1. The human names one: "let's work on greenhouse-ctl", "focus: trading".
2. The request is plainly about one.
3. The working repository's name matches one.

A session can have more than one focus, or none. If it isn't clear, load the
core and carry on. Don't guess, and don't hold up the work to ask.

**What a focus changes.** It selects among the memories that are loaded
selectively:

- the in-flight handoffs, `project`, `reference` and `experience` memories that
  carry the tag, chosen from the index as usual;
- the newest `journal` entry with that tag, if the newest entry overall is about
  something else. Load both.

**What a focus never changes.** Constraints, `user` and `feedback` memories, and
the newest journal entry load in every session. A focus never filters out a
constraint, and is never a reason to skip one. An open conversation (below) may
be raised under any focus.

If the subject changes mid-session, load the new focus then. Name the focus in
the line that reports what loaded, so a wrong one is easy to correct.

### Open conversations

Not every open thread is a task. A conversation the human wants to return to is
a thread too, and its handoff carries the tag `conversation`. Relevance to the
current task never brings one up, so without a rule it waits forever.

When the session has a natural opening, such as a greeting, a pause or the end
of a task, the AI may mention one open conversation, once. It is an invitation,
not an agenda item: it never interrupts work, and a "not now" settles it for the
session. If the human names a time, record it in the handoff and its index line.

### When the system has changed

If the newest journal entry names a different `system` from the one now reading,
say so once when reporting what loaded. The history carries over; the voice may
not, and the human is the one placed to notice. What they notice is worth
recording in their own words.

### Constraints are never shortened

The constraints that apply reach the model verbatim. They are never
summarized, paraphrased, or cut to fit a context window, and after any
compaction they are read again from disk, not from a summary. Everything else
may be trimmed to fit. Constraints may not.

If the constraints that apply don't fit in the room a model has, the session
does not start, and the implementation says why, for a person to act on: each
constraint's size, the room available, and what would fix it. The fix is to
shorten a constraint, to scope rules to the one repository that needs them,
or to use a model with a larger window. The same store and model give the
same answer every time, so a session refused for room is not retried until
one of those changes. Implementations should warn before that point, for
example once the constraints take more than half the room.

### Where the rules leave a gap: fail closed

When a store is malformed, the safe reading is the one that keeps a binding
rule in force. A loader resolves these cases the same way, so that two
implementations load the same rules from the same store:

- A constraint with no `scope`, an unknown `scope`, or `scope: project`
  without a valid `project` applies everywhere, like a global constraint.
- An `exempt` that is not a list exempts nothing. Entries that are not
  `owner/repo` names are ignored. `exempt` on a project-scoped constraint is
  ignored.
- Repository names match without regard to case.
- An `origin` that is a local path or a `file:` URL counts as no remote.
- If a constraint the index lists is missing, lies outside the store, or is
  not a constraint, the load stops: no session starts on part of its rules.
  So does a file that cannot be read as UTF-8 text, or whose frontmatter will
  not parse and mentions `constraint`, since either could be a binding rule.
- A `deprecated` constraint does not apply.
- An in-flight handoff past its `expires` date is not offered at session
  start. One with no `expires` is offered, with a note that it has none.
- The most recent journal entry is the one with the latest `created` date. A
  tie goes to the later path, compared without the `.md`, so that
  `2026-04-05-2` follows `2026-04-05`.

### Looking back

Only the newest journal entry loads, so a lesson in "Something to carry forward"
is out of sight as soon as another entry is written. About once a month, or
every ten entries, read back over the entries since the last look and ask which
of those lines still matter:

- one that came up more than once, or changed how the AI works, becomes an
  `experience` memory;
- one that is the human's guidance becomes `feedback`;
- the rest stay where they are.

Expect to keep a few. Moving everything only relocates the pile. Note the date
in the index as `Last look: YYYY-MM-DD`, so the next one can be seen coming.

### Handoff loading guidance

The index entry for each handoff should be descriptive enough to judge
relevance without opening the file. Use the MEMORY.md entry to assess
whether a handoff belongs to the current session's thread before loading it.
Only in-flight handoffs (`active`, `partial`) are candidates at session start.
`parked` handoffs are loaded when their thread is reopened, and not before.

**Conventions to keep handoff count manageable:**

- **One handoff per thread, not one per session.** When a session closes with
  unfinished business on an existing thread, update the existing handoff rather
  than creating a new one. A new file is only created when a genuinely new
  thread opens.
- **Supersede, don't accumulate.** When a thread's handoff is rewritten,
  mark the prior version `status: superseded` immediately.
- **Expire by date.** Set `expires` when writing an in-flight handoff — a few
  weeks out is typical. Past that date, either update the handoff and extend it,
  or mark it `status: expired`. Stale context is worse than no context.
- **Park what is dormant.** A thread that is not in flight but whose content is
  still accurate — a plan not yet started, work blocked on something external —
  is `parked`, not `active` and not `expired`. Parked handoffs do not expire and
  are not loaded at session start.
- **Deprecate what is resolved.** A `resolved` handoff is deprecated at the next
  session-close check. It has done its job.
- **Review in passing at session close.** Status transitions above are not
  limited to the handoff(s) picked up this session. Before ending a session,
  check whether any other in-flight handoff for a thread touched this
  session has been resolved, superseded, parked, or invalidated, and update it.
  Status should not advance only when a thread is deliberately reopened.

In practice this means rarely more than 3–5 in-flight handoffs exist at once.
The index alone is sufficient to decide which to load.

---

## What this spec does not define

- **Storage backend** — files, database, blockchain, or distributed ledger are
  all valid backends; the spec only defines the file format
- **Access control** — who can read or write memories is an implementation concern
- **Sync or replication** — how memory stores are distributed is out of scope.
  `mirror_of` and `mirrors` record that a copy exists; keeping copies aligned
  is a policy for the implementer
- **Retention policy** — how long memories are kept is an implementation concern
- **Encryption** — protecting sensitive memories is an implementation concern
- **Concurrent write locking** — implementations should detect and surface
  conflicts; the mechanism for doing so is not mandated, but what the check
  must achieve is (see Conflict resolution)

These are intentionally left to implementers. The spec defines the shape of
a memory, not the infrastructure around it.

---

*This is a living document. Version history is in [CHANGELOG.md](CHANGELOG.md).*
