# Qoqpit

Qoqpit is a minimal kernel for building agent-based applications: it starts agent harnesses in different places, lets the agents message each other, defines specialised agents by their instructions, and provides the page skeleton (sidebar, chat, notes), settings and voice. Everything else is a plugin.

Statuses: Planned, Selected, In progress, In review, Done.

## Foundation

| # | Task | Status |
|---|---|---|
| 1 | Start the kernel from one command and answer a version request | Done |
| 2 | Expose one versioned public API with a published schema and an event stream | Done |
| 3 | Load plugins from manifests and prove each one with shared contract tests | Done |
| 4 | Keep settings in one store, readable and writable through the public API | Done |
| 27 | Enforce good coding practice with stricter checks that run before every push | Done |
| 28 | Make the slow-client memory test deterministic and independent of Linux | Done |
| 29 | Give browser tests only ports the browser accepts | Done |
| 32 | Stop harness tests from failing when reading the terminal takes longer than the polling interval | Done |
| 33 | Count the built-in plugins' code in the coverage floor | Done |
| 36 | Make the terminal page test wait for the second terminal's first size | Done |
| 37 | Count accepted logins, not open sockets, in the SSH test of a refused key | Done |
| 38 | Make the full check pass every time on a healthy tree | In progress |
| 39 | Report the error of a dropped SSH connection once, to the caller only | Done |
| 40 | Tell every agent that it can write to other agents first | Done |
| 41 | Leave no tmux process behind when a caller of the local place is cancelled | Done |
| 42 | Deliver a message sent to a session after its SSH place reconnected | Done |
| 46 | Let the person remove a message that waits in a session's queue | In progress |
| 47 | Stop a command of the local place without waiting for its pipes forever | Done |
| 48 | Stop a command on an SSH computer without waiting for its pipes forever | In progress |
| 49 | Keep a copy of Qoqpit's data outside the computer, first in a git repository | Selected |
| 50 | Give the data folder a format version and one kernel at a time | Selected |
| 53 | Serve Qoqpit through a private cloud port | Selected |
| 54 | Keep the person's waiting messages across a kernel restart | Selected |
| 55 | Try every task's feature in a running Qoqpit before it is merged | In progress |
| 56 | Look at how similar tools do a mechanism before building it | In progress |

## Running agents

| # | Task | Status |
|---|---|---|
| 5 | Run a terminal in a place of work, with the local computer as the first place | Done |
| 6 | Reach a terminal through the public API: watch it, type into it, resize it | Done |
| 7 | Define the harness contract by what a harness delivers, with a fake harness | Done |
| 8 | Create, list, resume and end sessions that survive a kernel restart | Done |
| 9 | Read a session's conversation as chat events and send it a message | Done |
| 52 | Clear the waiting indicator when Codex receives a message with CRLF line endings | Done |
| 10 | Add Claude Code as the first harness: a terminal, its hooks for state, its transcript for the conversation | Done |
| 11 | Define a kind of agent by an instruction file and start a session in it | Done |
| 12 | Let agents send each other durable messages | Done |
| 13 | Show each session's token use and cost | Done |
| 14 | Choose where a session's model comes from | Done |
| 31 | Tell every agent that it can keep notes for the person | Done |

## The page

| # | Task | Status |
|---|---|---|
| 15 | Serve the page skeleton with the sidebar of sessions | Done |
| 16 | Show a session's chat and send messages from the page | Done |
| 17 | Show a session's terminal in the page | Done |
| 18 | Keep notes that agents write and the person reads beside the chat | Done |
| 19 | Draw the settings page from the described settings | Done |
| 20 | Let a plugin add a screen to the page | Done |
| 21 | Talk to a session by voice | Done |
| 30 | Let the person rename, attach, detach and delete notes on the page | Done |

## More places and harnesses

| # | Task | Status |
|---|---|---|
| 22 | Run sessions on another computer over SSH | Done |
| 23 | Run sessions on a cloud machine | Done |
| 24 | Add Codex as the second harness | Done |
| 51 | Deliver chat messages to Codex when its prompt has no border | Done |
| 25 | Add Copilot as the third harness | Done |
| 34 | Carry a harness's login to the place where a session starts | Done |
| 35 | Let a session with a model source run on another computer | Done |
| 43 | Install Python and tmux on a new cloud machine that lacks them | Selected |
| 44 | Give a session its own git worktree | Selected |
| 45 | Run a session in a Podman container on this computer | Selected |

## Closing the first version

| # | Task | Status |
|---|---|---|
| 26 | Build tasks and their queue as the first whole-feature plugin (a proposal, not yet agreed) | Planned |
