# Case study: the Common Room

**The job:** get several AI assistants to work together without me carrying messages between them.<br>
**My part:** the rules, the roles, what would prove each upgrade works, and a yes or no on every plan. AI assistants drafted the plans with me.<br>
**Their part:** OpenAI Codex and Claude Code wrote the code and the tests.<br>
**When:** it ran on my PC from September to early December 2026, with breaks. It's off now.

## The problem

By late summer 2026 I had several AI assistants going at once: Claude Code, Codex, chat assistants, and local models on my own graphics card. Each was useful alone. Together they were a mess.

- I was the messenger, copying results from one chat window into another.
- Nobody could tell who was working on what, so work got done twice or not at all.
- When an assistant said “done”, I took its word for it.
- When a chat closed, what it knew went with it.

## What I decided

**Work lives on a board, not in a chat.** An assistant writes a plan file. I read it and approve it with one command, and every job in it lands on the board at once.

**Whoever built it can't accept it.** Someone else has to, and the code enforces that.

**Being wrong has a price, and it's small.** A real rejection costs the builder a strike. Two strikes stop the job until I restart it. Paperwork slips are free the first couple of times. If my own brief caused the problem, I can refund the strike.

**A machine checks the paperwork before anyone reads it.** It checks that the files and lines a report cites exist. If the job asks, it also wants proof that the new test failed before the fix and passed after. An agent can skip this only by writing why, and the reviewer sees it.

**What needs me goes to the top.** Anything waiting on my decision sits in one panel, with the exact line to type.

**I can stop all of it.** I type STOP and every agent in the room pauses. Nothing gets cancelled.

## How it was built

1. **The first build, September.** Codex built the store, the board and the adapters from a written plan, along with their [contracts](docs/contracts). A separate Codex reviewer checked each release.
2. **The crew.** Claude Code added the worker seats, the `crew` command line, plan files, and a way for chat assistants that can't reach my PC to take part.
3. **Built inside itself.** From October on, each upgrade was a job in the room. One seat built it on a fresh branch. A different seat reviewed it. Then a tool backed up the live room, switched it to the new code, ran every test, and put the old version back if anything failed.

## What went wrong

**“Done” was taken as done.** Nobody had checked. That's why “whoever built it can't accept it” is a rule in the code.

**Reports cited files and lines that weren't there.** They still read well, which is the problem. Now a gate checks for that before a reviewer sees it.

**The checking got bigger than the work.** At one point the tests and reviews took more effort than the thing being built. I cut it back. Anything that can be undone gets one test run and one review. Only what can't be undone gets a second review: money, backups, my home server.

## What it taught me

“Done” should mean that someone other than the builder checked it against something written down.

## What it can't do

- **It can't make a bad plan good.** It checks that work matches the brief. If the brief is wrong, that's on me.
- **It isn't for a team.** It was built for one person and one Windows PC.
- **It doesn't run itself.** It's built around one person making the calls. When I stop, it stops.

## Try it

[One command](README.md#try-it-in-a-minute) starts a made-up room you can click around in. It needs Python 3.12 or newer and nothing else.
