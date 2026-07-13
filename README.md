# plaud-obsidian

Pull your [Plaud](https://www.plaud.ai/) voice recordings into an [Obsidian](https://obsidian.md/)
vault as clean, triage-ready markdown notes.

Plaud recorders (Note, Note Pro, NotePin) capture conversations and meetings anywhere and
transcribe them in Plaud's cloud. This is a small, dependency-free script that fetches each new
recording and drops it into your vault as a markdown note with YAML frontmatter — one note per
recording, marked `status: untriaged` and ready for you to process.

```
Plaud cloud ──(official plaud CLI)──> plaud-ingest ──> Obsidian/Inbox/Plaud/*.md
                                                        (status: untriaged)
```

## Why

Plaud's own app is fine for playback, but the transcripts live in its cloud, not in your notes.
If you keep your thinking in Obsidian, you want each conversation as a plain markdown file you
own — searchable, linkable, and yours to file against a project. This script is the bridge, and
[`TRIAGE.md`](TRIAGE.md) is a simple pattern for turning the raw notes into action items.

## How it works

It shells out to the **official Plaud CLI** (`@plaud-ai/cli`) — no reverse-engineered API, no
scraped tokens. Auth is whatever `plaud login` set up (OAuth, stored by the CLI at
`~/.plaud/tokens.json`).

For each recording newer than the last import, it runs `plaud file`, `plaud transcript`, and
`plaud summary`, then writes a note like:

```markdown
---
type: plaud-transcript
title: Project kickoff — website redesign
plaud_id: sample-meeting-001
recorded: 2025-01-05
duration: 07:41
captured: 2025-01-05
status: untriaged
tags: [plaud, transcript, untriaged]
---

# Project kickoff — website redesign

> [!info] Plaud capture — untriaged
> Recorded 2025-01-05 · 07:41 · Plaud ID `sample-meeting-001`
> Triage: mine this for action items, note any deadlines or follow-ups,
> then set `status: triaged` in the frontmatter when done.

## Plaud summary
...

## Transcript
...
```

Design choices:

- **Idempotent.** A JSON ledger (`Inbox/Plaud/.ledger.json`) records every imported id, so
  reruns import nothing already seen. Safe to run on a schedule.
- **Cross-machine safe.** If your vault syncs across machines but the ledger doesn't, the script
  detects a note already written by another machine (by recording id) and adopts it instead of
  re-writing — so a note never gets re-flagged `untriaged` and triaged twice.
- **Never destructive.** It only ever *adds* markdown and updates its own dot-files. It never
  edits or deletes your notes.
- **Stdlib only.** One Python 3 file, no `pip install`, no virtualenv.

## Requirements

- Python 3.8+
- The official Plaud CLI:
  ```bash
  npm install -g @plaud-ai/cli
  plaud login          # one-time OAuth
  ```
- An Obsidian vault (or really any folder — the notes are just markdown).

## Install

```bash
curl -o plaud-ingest https://raw.githubusercontent.com/mikep2025/plaud-obsidian/main/plaud-ingest
chmod +x plaud-ingest
mv plaud-ingest ~/bin/        # or anywhere on your PATH
```

Or clone the repo and symlink `plaud-ingest` onto your PATH.

## Configure

Two environment variables, both optional:

| Variable     | Default      | Meaning                              |
| ------------ | ------------ | ------------------------------------ |
| `VAULT_ROOT` | `~/Obsidian` | Path to your Obsidian vault          |
| `PLAUD_BIN`  | `plaud`      | Path to the plaud CLI (if not on PATH) |

Notes land in `$VAULT_ROOT/Inbox/Plaud/`.

## Use

```bash
plaud-ingest                 # import new recordings from the last 7 days
plaud-ingest --days 2        # narrower window (good for frequent scheduled runs)
plaud-ingest --self-test     # render a sample note to a temp dir and print it (no auth, no writes)
plaud-ingest --sample        # drop one clearly-marked SAMPLE note into the vault, to try triage
```

Start with `--self-test` to see the output format, then `--sample` to get a note you can
practice triaging, then delete it and run for real.

### Run it on a schedule

The script is built to run unattended a few times a day. On macOS, a `launchd` agent works
well — a template is in [`examples/com.example.plaud-ingest.plist`](examples/com.example.plaud-ingest.plist)
(runs every 10 minutes). On Linux, a cron entry or systemd timer does the same:

```cron
*/10 * * * * VAULT_ROOT=$HOME/Obsidian /usr/local/bin/plaud-ingest --days 1 >> /tmp/plaud-ingest.log 2>&1
```

Before login it no-ops cleanly, so a scheduler won't spam failures if auth ever lapses.

## Then what? — triaging

Getting recordings into the vault is half the job. [`TRIAGE.md`](TRIAGE.md) describes a simple
four-outcome pattern (ignore / file it / ask a clarifying question / turn it into a work order)
that works whether you process notes by hand or hand the folder to an LLM assistant. It's a
pattern to adapt, not a dependency.

## FAQ

**Does this send my recordings anywhere?** No. It reads from Plaud (via the official CLI, over
your own logged-in session) and writes markdown to your local vault. Nothing else leaves your
machine.

**Where are my Plaud credentials?** Managed entirely by the Plaud CLI (`~/.plaud/tokens.json`).
This script never touches them; it just calls `plaud`.

**Can I use a folder that isn't an Obsidian vault?** Yes. The output is plain markdown with YAML
frontmatter. Point `VAULT_ROOT` anywhere.

## License

MIT — see [LICENSE](LICENSE).

---

Not affiliated with or endorsed by Plaud. "Plaud" and "Obsidian" belong to their respective owners.
