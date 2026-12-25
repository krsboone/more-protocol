# Changelog

All notable changes to the More Protocol. Version history lives here and
only here — `bump.py` never rewrites this file.

## 0.9 — 2026-12-24

Driven by the reference store's first quarter of heavy use, and by its human
author noticing that conversations had grown colder. The rules had held. The
part the protocol exists for, a collaboration's history, had thinned. Nothing
here is required: a v0.8 store is a v0.9 store.

- **Focus.** An optional table in the index names the store's main subjects. A
  session picks one from what the human says, the request, or the repository,
  and loads the handoffs, memories and journal entry that belong to it. It uses
  existing `tags`. It never affects constraints, `user` or `feedback` memories.
- **The journal keeps the relationship.** "What mattered beyond the work" is now
  about the people, not technical lessons, with an optional "In their words" for
  an exact quote. In the reference store, lessons had taken the section over.
- **One journal entry per sitting.** The newest entry is found by `created`, so
  one that was extended for two weeks hid its later half from every new session.
  A second entry on the same day now sets its own `id`; before, following the
  file-naming advice produced two entries with the same default id.
- **Open conversations.** A handoff tagged `conversation` can be raised once, at
  a natural opening. Loading by relevance to the task never surfaced one.
- **`system`.** An optional field naming the AI system that wrote a memory. A new
  system says so once when it first loads the store.
- **Looking back.** A monthly reread that turns the few lasting lessons into
  `experience` or `feedback` memories. The index notes the date as `Last look:`.
- **Same-day journal entries, in order.** The tie rule compared full file names,
  which put `2026-04-05-2.md` before `2026-04-05.md` and loaded the older one.
- **Index entries of about 200 characters.** A limit on lines alone didn't hold.

## 0.8 — 2026-12-19

Driven by building a harness for small models run locally, where code, not
the model's judgment, has to keep the rules. Turning the spec into code
showed where it says how things are without saying what an implementation
must do. The file format is unchanged: a v0.7 store is a v0.8 store.

- **Fail closed, case by case.** Loading guidance now lists how a loader
  resolves a malformed store. A constraint with an unclear scope applies
  everywhere, an exemption that can't be read exempts nothing, and a listed
  constraint that is missing or unreadable stops the load. Two
  implementations now load the same binding rules from the same store.
- **Only people write constraints, enforced.** An implementation that writes
  memories for an AI must refuse to create a constraint, or to change one.
  Before, the spec only said that people write them.
- **Constraints are never shortened.** They reach the model verbatim, never
  summarized or cut to fit a context window. If they don't fit, the session
  doesn't start, and the implementation reports which constraints, how
  large, and what would fix it. This generalizes v0.7's re-read after
  compaction.
- **Read-before-write, defined.** The mechanism is still open. The check is
  now defined by four behaviours anyone can observe, so reading a file and
  then writing it no longer passes for one.
- **Constraints govern what the AI makes.** Code an AI writes for others to
  run is held to the constraints too, not only its own actions.
- **`implementations/home-grown.md`.** Connecting a model you run yourself,
  through a harness that loads the store, measures what fits, and checks
  every write.

## 0.7 — 2026-09-15

Driven by a fresh-eyes review of the spec against six months of daily use of
the reference store. The spec held; the usage had drifted, and mostly in
directions the spec should follow.

- **Purpose reframed.** "Why this exists" now says what the format is for: so a
  collaboration can have a history. Portability is the guarantee, not the goal.
  A new goal, *two-sided*, records that the store serves the human's continuity
  as much as the AI's.
- **`journal` memory type.** A brief narrative entry written at session close
  — tone, what was built, what mattered, what to carry forward — with a
  lightweight frontmatter (`type`, `created`, `subject`). Formalizes the
  most-written file kind in the reference store, which had drifted off-spec.
- **`parked` handoff status.** For threads that are dormant but not stale:
  index-visible, never expires, loaded only when reopened. Before this, parked
  ideas were filed as `active` handoffs and the lifecycle rules could not tell
  them from in-flight work.
- **`expires: YYYY-MM-DD` replaces `expires_after: N_sessions`.** Sessions are
  not counted anywhere in the protocol, so the old field could never be
  evaluated by human or AI. A date can be.
- **`mirror_of` and `mirrors`.** Frontmatter pointers, using `more://` URIs,
  for memories copied between stores. Sync policy stays out of scope; the
  pointer is now in scope.
- **Constraints: repository matching and the no-repository case.** `owner/repo`
  is matched against the `origin` remote path regardless of protocol or `.git`
  suffix. With no repository or no remote, global constraints apply in full
  and project-scoped ones do not match. Fail closed.
- **`trust` on `handoff` and `journal` is always `confirmed`**, as it already
  was for `constraint`.
- **Session-close check** now includes deprecating `resolved` handoffs and
  parking dormant ones. Loading guidance adds the most recent journal entry.
- **Claude Code implementation rewritten around `SessionStart`.** Claude Code
  now has the session-start hook event the v0.4 guide said did not exist. The
  hook is keyed by `session_id` from stdin instead of the shell's PPID, which
  is reused and could silently skip the load. A `compact` handler re-reads
  constraints after context compaction. `UserPromptSubmit` is kept as a
  fallback. Feedback memories added to the recommended load list.
- **Version history moved here from SPEC.md.** The in-spec history paragraph
  had been corrupted by the 0.4 → 0.5 bump, which rewrote the line describing
  0.4 to say 0.5. `bump.py` now only touches anchored live references and
  reports every other occurrence for review.
  The tool is now committed alongside the spec instead of gitignored.
- **Ecosystem:** `more-lint` added — a checker that makes the lifecycle rules
  fire. Examples added for `journal` and `parked`.

## 0.6 — 2026-06-11

- Added the `constraint` memory type: binding, human-authored rules with
  `scope: global | project` and an optional per-repository `exempt` list,
  loaded before all other memory and not overridable by session prompts.
- Documented the constraint reactive-loading failure (constraints loaded only
  when asked about) and its two-layer fix: explicit constraint-first language
  in the loading instruction, and naming constraints in the session-start hook.
- Added `FOR-HUMAN.md` (2026-06-12), the guide for the human half of the pair.
- Removed "reference implementation" sections that pointed at a private store;
  `examples/` does that job.
- Added the session-close status check for handoffs touched in passing.

## 0.5 — 2026-05-06

- Added a `VERSION` file and a version bump tool.
- Documented the `MORE_PATH` environment variable for ecosystem tools.
- Added `more-map` to the ecosystem.

## 0.4 — 2026-05-01

- Documented the task-first session failure: a session that opens with a task
  rather than a greeting tends to skip the memory load. Recommended two
  mitigations — explicit "even when the first message is a task" wording in
  the loading instruction, and a session-start hook where the platform has one.

## 0.3 — 2026-04-04

- Added the `handoff` memory type for session continuity: a forward-looking
  briefing written at session close, with statuses `active`, `partial`,
  `resolved`, `superseded`, `expired`, and the `expires_after` field.
- Added handoff guidance to `FOR-AI.md` and four handoff examples.
- Added the "Loaded:" confirmation line to loading guidance.

## 0.2 — 2026-03-26

- Resolved the five open design questions from 0.1: cross-store `more://`
  URI references, `history` blocks, three store types
  (personal / shared / reference-only), conflict resolution with a full audit
  trail, and AI-authored `experience` memories without a human confirmation gate.
- MIT license. `FOR-AI.md` and the Claude Code implementation guide followed
  the same week.

## 0.1 — 2026-03-26

- Initial draft: memory types, trust levels, frontmatter format, the index,
  loading guidance.
