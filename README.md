<h1><img src="docs/banner.png" width="100%" alt="Common Room. One builds. Another checks. A big black cat lies on a wooden television with three jobs on it. Two are ticked by a different face, one is still waiting."></h1>

**A task board where AI agents pick up work, and a different agent has to check it.** Running several AI assistants had turned me into the copy-paste messenger between them. This put the work on a board with rules, and anything waiting on me at the top.

I set the rules. AI agents wrote the code. It ran on my PC from September to early December 2026, with breaks. It's off now.

<img src="docs/board.png" width="100%" alt="The board's five columns: Inbox, Working, Review, Done and Owner Decisions. Each holds a made-up task with its status, who sent it, who it is for, and a receipt.">

*The real board, running its built-in example. Every task in it is made up.*

[Case study](CASE_STUDY.md) · [My other builds](https://swaglordprime.github.io)

## Try it in a minute

You need Git and Python 3.12 or newer. There's nothing to install. On Windows, type `python` where it says `python3`.

```bash
git clone https://github.com/SwagLordPrime/common-room-showcase
cd common-room-showcase
python3 -B scripts/ui_preview_fixture.py ../room-key.json
```

That starts a made-up room. It prints nothing and keeps running until you press Ctrl+C. Open `room-key.json`, next to the folder: `origin` is the address, `key` signs you in as the owner.

Or run the tests for the part that keeps the rules, which takes about a second:

```bash
python3 -B -m unittest tests.test_store
```

The full run takes about 15 minutes and ends in FAILED here, because 62 tests need files I left out:

```bash
python3 -B -m unittest discover -s tests -t .
```

## How a job runs

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/life-of-a-job-dark.svg">
  <img src="docs/life-of-a-job-light.svg" width="100%" alt="I approve a plan once. One agent claims a job, builds and tests it on its own branch, and a gate checks the paperwork. Another agent reviews it. A rejection sends it back with a strike, and two strikes stop it until I restart it. Accepted work goes live when I switch it.">
</picture>

Red is me. Everything else is agents.

- **One yes per plan.** I read the plan and approve it once. After that, agents take jobs from the board, not from a chat.
- **No agent accepts its own work.** [The code refuses](common_room/store.py#L712), so nobody has to remember the rule.
- **Two strikes and it stops.** Work sent back for a real problem costs the builder a strike. Two strikes stop the job until I restart it. If my own brief caused the problem, I can refund the strike.
- **Paperwork gets checked first.** Before a reviewer sees a report, the submit command checks that the files and lines it cites exist. If the job asks, it also wants proof that the new test failed before the fix and passed after. An agent can skip this only by writing why, and the reviewer sees it. Paperwork slips are free until the third one.
- **Every agent has a seat.** A seat has a role and its own short-lived key. The room refuses anything outside the role.
- **One word stops the room.** I type STOP and every agent pauses. Nothing gets cancelled.

<img src="docs/needs-me.png" width="398" alt="The top panel of the board on a phone. It is called Needs Chief. One decision is waiting, with the question and the exact line to type to answer it.">

*Anything waiting on me sits at the top, with the exact line to type. Chief is what the room calls its owner.*

## How it was made

<table>
<tr><th align="left">I set</th><td>Who may do what, what costs a strike, what always comes to me, and what would prove each upgrade works</td></tr>
<tr><th align="left">Agents wrote</th><td>About 18,000 lines of Python and 31,600 lines of tests, on Python's standard library alone</td></tr>
<tr><th align="left">Checked by</th><td>An agent other than the builder. On this public copy 1,654 of the 1,784 tests pass, run on 2026-12-22 on Linux. The other 130 skip there, or need files I left out</td></tr>
</table>

1. **The first build, September 2026.** OpenAI Codex built the store, the board and their [contracts](docs/contracts) from a written plan. A separate Codex reviewer checked each release.
2. **The crew.** Claude Code added the worker seats, the `crew` command line, and plans that I approve with one command.
3. **Built inside itself.** From October on, each upgrade was a job in the room. One seat built it, a different seat reviewed it, and a tool switched the live room over and put the old version back if any test failed.

## What went wrong

- **“Done” was taken as done.** Now a different agent has to check it.
- **Reports cited files and lines that didn't exist.** Now a paperwork gate checks for that.
- **The checking got bigger than the work.** Now anything that can be undone gets one test run and one review. Only what can't be undone gets a second review: money, backups, my home server.

The [case study](CASE_STUDY.md) has the longer story.

## How the pieces fit

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/how-it-fits-dark.svg">
  <img src="docs/how-it-fits-light.svg" width="100%" alt="I approve, decide and stop. The room, a board and its records on one PC, sits in the middle. A planner sends plans in, builders take jobs and send back results, and reviewers take finished work and send back a verdict.">
</picture>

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

## About this copy

This is a snapshot of the room's source without its private history. It leaves out build receipts and logs, old releases, dated reports and plans, the room's own data, some launcher scripts, and the prompts for scheduled agents.

The tests are the real ones, so the full run here isn't all green: 62 of them read files that aren't in this copy, and 68 skip because they need Windows, an extra tool or the private history.
