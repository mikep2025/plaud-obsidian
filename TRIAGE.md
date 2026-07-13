# Triage pattern

`plaud-ingest` only gets recordings *into* your vault as `status: untriaged` notes. What you
do with them is up to you. This file describes a simple, battle-tested pattern for processing
them — by hand, or by handing the folder to an LLM assistant (Claude, ChatGPT, a local model,
whatever you use). Adapt it freely; it is a starting point, not a rule set.

The core idea: **don't ingest a recording you only half understand.** A vague, misfiled note
is worse than one that's still sitting in the inbox with a question attached. So every
untriaged note gets sorted into one of a few outcomes, and anything genuinely ambiguous is
parked for a human answer instead of guessed at.

## Four outcomes

Decide one per recording.

**1. Ignore** — not a real conversation worth keeping.
- Vendor/onboarding clips, bundled demo recordings, empty or aborted test captures.
- Action: set `status: triaged`, add `triage: ignored` and a one-line reason. No task, no
  follow-up. Done.

**2. Triage-clear** — a real recording you can fully place.
- You can name **(a)** who was talking (or that it's a solo memo), **(b)** the topic, and
  **(c)** where it belongs (a project/area, or a confident "general / none").
- Action: extract genuine commitments into your task list (only owed actions, not every idea
  mentioned in passing); link the note to the right project/area; set `status: triaged`; add a
  short cleaned summary. Call out anything time-bound.

**3. Needs-clarification** — real and substantive, but ambiguous.
- A real conversation where the people, the topic, or the place it belongs genuinely can't be
  pinned down from the transcript.
- Action: move the note to an `Inbox/Plaud/_needs-clarification/` folder, set
  `status: needs-clarification`, and record your best guesses plus the specific
  `open_questions` only you can answer ("Who was the second speaker?", "Which project is 'the
  hillside lot'?"). Nothing gets filed until the questions are answered.

**4. Directive** *(optional)* — you dictating a work order to yourself or your assistant.
- A memo that opens with a keyword you reserve for this (e.g. the spoken word "dispatch"),
  addressed to the system rather than a person.
- Action: turn it into whatever your workflow uses for queued work (a task, a work-order file,
  an issue). Then set `status: triaged` and link the result.

When you're torn between 2 and 3, choose **3**. Ingesting a half-understood conversation is how
trackers fill up with garbage.

## The disambiguation test

A recording is *clear* (outcome 2) only if all three resolve:

1. **Who** — name the other party, or confirm it's a solo memo.
2. **What** — the topic in a phrase.
3. **Where it lands** — the project/area, or a confident "general / none".

All three answerable → triage-clear. Any one genuinely unknown after you've read the full
transcript → needs-clarification. Demo/empty content → ignore (don't send junk to the
clarification queue; that defeats the purpose).

Edge calls:
- A solo voice memo with clear content but no named party still passes #1 — it's a memo. Place
  it by topic.
- An unfamiliar name isn't automatically ambiguous. If the topic and destination are clear,
  file it and note the unknown name. Ambiguity that *blocks filing* is what triggers the queue.

## Frontmatter examples

Triaged-clear (note stays in place, status flipped):

```yaml
status: triaged
triage: clear
players: [You, Alex]
topic: website redesign kickoff
links: "[[Website Redesign]]"
```

Ignored:

```yaml
status: triaged
triage: ignored
reason: demo content
```

Needs-clarification (moved to `_needs-clarification/`):

```yaml
status: needs-clarification
title: Short title
recorded: 2025-01-05
players: [You, "?"]
topic: "?"
open_questions:
  - Who was the second speaker?
```

## Guardrails worth keeping

- **Clarify > ingest.** Ambiguous real recordings go to the queue, not straight into your tasks.
- **Commitments only.** A discussed idea is not a task. Extract owed actions.
- **Never delete.** Change `status` or move the file; the transcript always survives.
- **Idempotent.** Only touch `status: untriaged`. A rerun should re-do nothing already handled.

## Pulling a fuller transcript

The ingested note contains whatever Plaud's ASR and summary returned. If a note is thin but
the conversation clearly mattered, the official CLI can fetch more by id:

```bash
plaud transcript <id>    # full transcript
plaud summary <id>       # Plaud's AI summary, if present
plaud file <id>          # metadata + availability
```

The `plaud_id` in each note's frontmatter is that id.
