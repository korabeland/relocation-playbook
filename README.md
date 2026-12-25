# Relocation Playbook

Moving countries involves interdependent decisions about housing, work, healthcare, documents, and more. When plans change, facts scattered across notes and task boards can become inconsistent. Relocation Playbook is a set of instructions and templates for an AI assistant and a household to coordinate that work.

The design brings three practices together: one approval contract for changes, dated records that distinguish confirmed facts from assumptions and recommendations, and a close after every session, including solo sessions. In the original setup, the first reconciliation after the redesign caught a wrong date and missing obligations. Later records still drifted, so the process requires ongoing checks. Read the [repository case study](docs/case-study.md) or the [portfolio case study](https://korabeland.com/lab/relocation-playbook) for the story and its limits.

This repository is a reusable kit, not a live relocation record. The original setup was used for one move; the restated kit has not been tested by another household. Keep your own working copy private. The kit does not run autonomously, and it is not legal or tax advice.

## Start here

You need an AI assistant that can read and write files in a folder you control, plus a task board set up using the [board instructions](docs/notion-setup.md). No programming is required. A shared folder and calendar are optional.

First, copy the kit into a private working folder, separate from this public repository. Then follow the [adoption guide](docs/adoption.md). For a preview, explore the [invented example](examples/synthetic-relocation/README.md) or read the [operating contract](AGENTS.md).

This kit is released under the [MIT License](LICENSE).

## What this is

Everything here is a set of instructions and templates that an assistant follows during a conversation, working inside a folder of plain files. There is no program to install, no scheduler, and no service this repository runs for you. No coding is needed.

What it gives you:

- **Only one person has to drive.** One member of the household works with the assistant. Everyone else can simply join the shared review, report progress on the tasks they own, and look things up on the task board or dashboard when they want to. In a shared review the assistant uses plain language, with no tool names, jargon, or file names, and anything the household will read is shown to you for approval first. Nobody else has to learn the tooling.
- **A place to check the current picture.** Facts, deadlines, open decisions, and research questions live in a few small structured records. The assistant uses them to compose agendas and summaries, but records still need checking for drift.
- **Confidence is recorded.** Each fact is marked confirmed, assumption, or recommendation, with its source and the date it was last checked. A label or review date does not guarantee certainty.
- **A close for every session.** The instructions call for the assistant to update records after solo and shared sessions, propose task board and agenda changes for your approval, and report anything it could not update.
- **Life events reshape the plan.** When an offer lands or flights get booked, one workflow finds the affected tasks and proposes moving them forward, and helps you re-date from the new date. Deadlines are marked hard (legal or booked) or soft (self-imposed).
- **Research on tap.** Say "do some research" and the assistant takes the next priority question from a queue and writes up what it finds, with sources.
- **You stay in charge.** The assistant drafts and proposes, and you say yes before anything outside the folder changes. It never deletes items in your other services.
- **Built for households.** Records are labeled household or private, an unlabeled record counts as private, and a personal job search stays separate from shared planning. These labels are conventions, not automatic access controls.

What you get: fill-in templates, eight step-by-step routines, a small invented example household, setup guides for Notion, Google Drive, and Calendar, and a case study.

Why trust it: it was used in one real relocation, and the case study is honest about that. It leads with what broke and why the system was rebuilt, and says plainly what was never built or measured.

What it is not: an app, an autopilot, or legal or tax advice for any particular country.

## What is in the kit

| Part | What it does |
|---|---|
| `AGENTS.md` | The operating contract: reading order, what the assistant may do alone, what needs your approval, and which file has which writer. |
| `CLAUDE.md` | One line that loads `AGENTS.md` into Claude at the start of a session. Claude Code users should keep it. |
| `PLAN.md` | Prompts for your strategy: situation, constraints, phases, triggers, and weekly rhythm. |
| `BACKLOG.md` | A quick-capture inbox, empty. |
| `state/` | Small structured records: facts with provenance, deadlines, open decisions, a research queue, contingency prompts, and a cached task board. |
| `templates/` | Task page, research file, and weekly summary layouts. |
| `workflows/` | Eight procedures the assistant follows: capture, backlog processing, research, documents, trigger activation, weekly summary, session start, session end. |
| `Research/`, `Documents/`, `Weekly/`, `memory/`, `Job-Search/` | Folder guides that say what goes where and who may see it. |
| `examples/` | A small invented household, plus a blank budget structure and a blank sale-list schema. |
| `docs/` | Adoption guide, setup notes for Notion, Drive, and Calendar, the case study, and design history. |

## What has and has not been tried

Be clear about what you are adopting.

| Piece | Honest status |
|---|---|
| The folder layout, plan, backlog, state records, templates, and session workflows | Used in one real relocation, then restated here in general wording. |
| The Notion task board and Calendar reminders | Used in the same setup. Setup notes here are written fresh with placeholders and have not been exercised by anyone else. |
| The synthetic example in `examples/` | Written for this kit. It shows the shapes of the records, not a tested run by another household. |
| Scheduled agents, text-message intake, recurring audits, an arrival concierge | Never built. See `docs/design-history.md` for the future ideas. |

The kit makes no claim about time saved or missed deadlines avoided. See the case study for what the original process did and did not show.

## How to adopt it

The short version. Read the full [adoption guide](docs/adoption.md).

1. Copy this kit into a private working folder your assistant can read and write. Keep that copy separate from this repository so personal data never lands here.
2. Fill in `PLAN.md` with your own origin, destination, constraints, and a target window or fixed date.
3. Create the required task board from `docs/notion-setup.md`. The board is authoritative; `state/board-snapshot.md` is only a cache.
4. Seed a few facts, deadlines, decisions, and research questions using the schemas in `state/README.md`.
5. Run one review session using `workflows/session-start.md`, research one question, and close with `workflows/session-end.md`.
6. Repeat on a short rhythm, and close solo sessions the same way you close shared ones.

## What you need

- An AI assistant that can read and write files in a folder you control and follow the [operating contract](AGENTS.md). The original ran in a terminal assistant; other setups have not been tested.
- A task board set up using `docs/notion-setup.md`.
- Optional: a separate Drive-style shared folder for approved outputs your household reads, and a calendar for deadline reminders.
- No programming is required.

## Privacy

Your working copy will hold sensitive material: identity documents, finances, health, tax, and housing. Keep it private. The [adoption guide](docs/adoption.md) explains how to separate the shareable kit from your live instance. Privacy labels are instructions, not access controls; set permissions on your folders and services yourself. `.gitignore` excludes common files but cannot identify everything sensitive. Sharing a record with your household is not the same as publishing it.

## Where to start reading

1. [Case study](docs/case-study.md) for the story and the lessons.
2. [Operating contract](AGENTS.md) for the rules the assistant follows.
3. [Invented example](examples/synthetic-relocation/README.md) for what filled-in records look like.
