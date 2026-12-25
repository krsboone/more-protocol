# More Protocol — Home-grown Models

This guide is for a model you run yourself, such as a small open-weight
model, fine-tuned or not, through a harness of your own. It comes from
building such a harness.

---

## Why a harness keeps the rules

[FOR-AI.md](../FOR-AI.md) is written for a model that reads guidance and
follows it. Even large models do that reliably only when the instruction is
explicit, and a small model is weaker at bookkeeping that takes several
steps. So split the work along the spec's own line:

- **The harness** does every step with one right answer: finding the store,
  loading it in order, matching constraints to the repository, measuring
  what fits, and checking anything the model writes.
- **The model** does the judgment: the task itself, applying what loaded to
  its work, holding a constraint when someone pushes back, and drafting
  memories when asked.

A small model also has little room. A store's always-loaded set (the index,
the constraints, `user` and `feedback` memories, and the newest journal
entry) can run to several thousand tokens. That is the whole window of a
model with 8K tokens of context.

---

## The steps

1. **The harness loads, and the model reads.** Load in the order of the
   spec's [loading guidance](../SPEC.md#loading-guidance), in code, never by
   asking the model to. Give the model each file verbatim, under a line
   naming its path, with the constraints first.

2. **Fail closed** in every case the spec lists under
   [Where the rules leave a gap](../SPEC.md#where-the-rules-leave-a-gap-fail-closed).
   If the store can't be loaded safely, no session starts.

3. **Measure the room.** Measure the load against the model's window, after
   room for the request and the answer. Trim anything but the constraints
   ([Constraints are never shortened](../SPEC.md#constraints-are-never-shortened)).
   If the constraints alone don't fit, don't start, and report each
   constraint's size, the room, and what would fix it. Warn well before that
   point, so a person can act before a session fails. Run the check whenever
   a constraint changes.

4. **Offer handoffs; don't load them.** Show the model, or the person, the
   index lines of the in-flight handoffs, and load the one chosen. If the index
   has a [focus table](../SPEC.md#focus-loading-for-the-work-at-hand), match it
   in code and offer that focus's handoffs first. The match must never decide
   whether a constraint loads.

5. **Make the load visible.** The harness knows exactly what loaded. Print
   the `Loaded:` line from that list, or have the model write it and check
   it against the list.

6. **Hold constraints in two layers.** The model applies them to what it
   writes: code it writes for others to run keeps them too. The harness
   enforces what can be enforced, such as running generated code in a
   sandbox with no network, no secrets in its environment and one folder. A
   small model's obedience is something to measure, not something to count
   on.

7. **Every write goes through a writer.** The model never writes the store's
   files itself. It drafts a memory, and the writer checks the path, the
   provenance fields, the spec's rules, secrets, and a linter such as
   [more-lint](https://github.com/krsboone/more-lint), run on a copy of the
   store. The writer refuses any constraint. It writes only if nothing has
   changed since the session read the file, as the spec's
   [read-before-write check](../SPEC.md#conflict-resolution) defines, and it
   sends a conflict to a person. Every refusal should say what the writer
   would accept instead. A small model that gets a "no" with no way forward
   will keep trying the same thing.

8. **Decide what the model may write.** A cautious start is journal entries,
   handoffs and `experience` memories only. `user`, `feedback`, `project`
   and `reference` memories shape every session that loads them, including
   sessions of other systems that share the store, so a person writes those.
   Consider these limits too:
   - Cap the trust the model can set, for example at `observed`. Handoffs
     and journal entries stay `confirmed`, as the spec requires.
   - Never replace a memory a person wrote (`author: human`).
   - Never replace a memory trusted more than the model may set.

9. **Git is the audit trail.** The writer sets `system` itself; the model
   doesn't get to say what it is. Commit what the model wrote, with a message
   that names the system. One commit per session is enough. Pushing is a
   person's call.

10. **After compaction**, give the model the constraints again from disk,
    never from a summary.

11. **Training and evaluation.**
    - Never train on a real store. Generate synthetic stores in code.
    - Keep the stores and scenarios you evaluate with out of the training
      data, so the scores stay honest.
    - Evaluate with the harness doing the loading. Then the score measures
      whether the model keeps the rules, not whether it remembered to load
      them.
