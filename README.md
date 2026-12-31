<p align="center"><picture><source media="(max-width: 600px)" srcset="docs/banner-phone.png"><img src="docs/banner.png" width="100%" alt="common room. One agent builds it. Another tests it. A demo under two signs, Builder and Checker: a blue creature on one short leg has been dropped, it fell over, and the stamp says STRIKE 1."></picture></p>

**A shared to-do list for AI agents. No agent can approve its own work.**

I'd become the copy-paste messenger between my AI assistants. So they got a board to take jobs from, with rules the code enforces. I set the rules. AI agents wrote the code. It ran on my own PC from September to December 2026, with breaks. I've stopped using it. The code stays here to read and to try.

[Try it in a minute](#try-it-in-a-minute) · [Case study](CASE_STUDY.md) · [All my builds](https://swaglordprime.github.io)

<a href="#run-the-tests"><picture><source media="(max-width: 600px)" srcset="docs/proof-phone.png"><img src="docs/proof.png" width="100%" alt="Common Room 1,654 of 1,784"></picture></a>

All its real tests, on this public copy, re-run December 23, 2026. The other 130 [don't pass here](#run-the-tests).

## How a job runs

<picture><source media="(max-width: 600px)" srcset="docs/how-a-job-runs-phone.png"><img src="docs/how-a-job-runs.png" width="100%" alt="How a job runs. Plan: I approve it, once. Build: One agent, on its own branch. Gate: Do the files it names exist? Check: A different agent. Live: I switch it live. Strike 1: A real problem goes back. Strike 2: It stops until I restart it. The steps in red are mine: Plan, Live and Strike 2."></picture>

The steps in red are mine. The rest belong to agents.

- **The code refuses, so nobody has to remember.** ["The builder cannot accept its own work."](common_room/store.py#L712)
- **The gate reads the report before a reviewer does.** The files and lines it cites have to exist. If the job asks, it also wants proof that the new test failed before the fix and passed after.
- **Strikes are for real problems.** Paperwork slips are free until the third one. If my own brief caused the problem, I can take the strike back.

| Who | What they do |
| :-- | :-- |
| Planner | A Claude chat. It writes the plan file |
| Builders | Claude Code and Codex, each on its own copy of the code. Local models write drafts only |
| Reviewers | Claude and Codex. Never the one that built it |
| Me | Approve the plan, answer what only I can answer, switch it live, stop it |

## The board

<p><picture><source media="(max-width: 600px)" srcset="docs/board-phone.png"><img src="docs/board.png" width="100%" alt="The board. Its five columns are Inbox, Working, Review, Done and Owner Decisions. Each holds a made-up task with its status, who sent it, who it is for, and a receipt."></picture></p>

The real one, with its built-in example. Every task in it is made up.

<img src="docs/needs-me.png" width="362" align="right" vspace="8" alt="A card from the board. Your decision: claude-code asks on “Tidy up the photo folders”: Two folders hold the same 40 photos. Delete one, or keep both? Under it is the exact line to type.">

**Whatever waits on me sits at the top,** with the exact line to type. It calls me Chief.

**Every agent has a seat,** with a role and its own short-lived key. The room refuses anything outside the role.

**One word stops the room.** I type STOP and every agent pauses. Nothing gets cancelled.<br clear="right">

## Try it in a minute

You need Git and Python 3.12 or newer. There's nothing to install. On Windows, type `python` where it says `python3`.

```bash
git clone https://github.com/SwagLordPrime/common-room-showcase
cd common-room-showcase
python3 -B scripts/ui_preview_fixture.py ../room-key.json
```

That starts a made-up room. It prints nothing and keeps running until you press Ctrl+C. Open `room-key.json`, next to the folder: `origin` is the address, `key` signs you in as the owner.

## Run the tests

The part that keeps the rules takes about a second. All 24 pass:

```bash
python3 -B -m unittest tests.test_store
```

All 1,784 take about 15 minutes, and the run ends in FAILED:

```bash
python3 -B -m unittest discover -s tests -t .
```

- **1,654 pass.**
- **62 need files I left out** of this copy.
- **68 skip,** because they need Windows, an extra tool or the private history.

## How it was made

About 18,000 lines of Python and 31,600 lines of tests, on Python's standard library alone.

Codex wrote the first version in September 2026. Claude Code added the worker seats, the `crew` command line and the plan files. From October on, each upgrade was a job in the room: one agent built it, a different agent checked it, and a tool put the old version back if any test failed.

<details>
<summary><b>What's in each file</b></summary>
<br>

| Part | What it does |
| --- | --- |
| `common_room/store.py` | The SQLite store and its rules: tasks, leases, strikes, refunds, reviews, the stop switch |
| `common_room/board.py`, `web/` | The local web board: tasks, seats, what needs the owner, plans, usage |
| `common_room/crew.py`, `crew.cmd` | The command line agents use: `tasks`, `claim`, `submit`, `review`, `watch`, `delegate`, `branch`, `usage` |
| `common_room/plans.py` | Plan files: an agent writes one, the owner approves it with one command, and every task is created at once |
| `common_room/relay.py` | A file relay for chat agents that can't reach the PC directly. They drop request files and the relay answers |
| `common_room/ollama_worker.py` | Seats for local models. They read only the files a task names, keep to a GPU calendar, and mark every result an unreviewed draft |
| `common_room/agent_worker.py` | Wakes a Claude Code or Codex seat for one job at a time |
| `common_room/keeper_vault.py` | Can keep the owner's key in Windows Credential Manager, not a file |
| `common_room/duet_relay.py`, `duet_mirror.py` | Lets an outside assistant see the board with addresses, paths, emails and keys scrubbed out |
| `crew/cite_check.py` | Checks each `file:line` cited from the shared folders, and that the quoted text is there |
| `crew/cutover_upgrade.py` | Safe upgrades: back up the live version, switch the code, run the full suite, put everything back if anything fails |
| `docs/contracts/` | The store, board and adapter contracts the first build was held to |

</details>

<details>
<summary><b>Run it for real</b></summary>
<br>

It was built for one Windows PC. With Python 3.12 or newer, run:

```bat
python -B -m common_room.activation --root .runtime/mine
```

It prints a local address and where your sign-in key is. The key is the `token` in that file. The board only listens on the PC it runs on.

</details>

## What went wrong

The checking got bigger than the work. Now anything that can be undone gets one test run and one review. The [case study](CASE_STUDY.md) has two more, and what it can't do.

## About this copy

It's a snapshot of the source without the private history. Build receipts and logs, old releases, dated reports and plans, the room's own data, some launcher scripts and the prompts for scheduled agents are left out.
