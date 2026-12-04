# Qoqpit

Qoqpit is a minimal kernel for building agent-based applications: it starts agent harnesses in different places, lets the agents message each other, defines specialised agents by their instructions, and provides the page skeleton (sidebar, chat, notes), settings and voice. Everything else is a plugin.

Statuses: Planned, Selected, In progress, In review, Done.

## Foundation

| # | Task | Status |
|---|---|---|
| 1 | Start the kernel from one command and answer a version request | In progress |
| 2 | Expose one versioned public API with a published schema and an event stream | Planned, after 1 |
| 3 | Load plugins from manifests and prove each one with shared contract tests | Planned, after 2 |
| 4 | Keep settings in one store, readable and writable through the public API | Planned, after 2 |

## Running agents

| # | Task | Status |
|---|---|---|
| 5 | Run a terminal in a place of work, with the local computer as the first place | Planned |
| 6 | Reach a terminal through the public API: watch it, type into it, resize it | Planned |
| 7 | Start Claude Code as the first harness and read its state | Planned |
| 8 | Create, list, resume and end sessions that survive a kernel restart | Planned |
| 9 | Read a session's conversation as chat events and send it a message | Planned |
| 10 | Define a kind of agent by an instruction file and start a session in it | Planned |
| 11 | Let agents send each other durable messages | Planned |
| 12 | Show each session's token use and cost | Planned |
| 13 | Choose where a session's model comes from | Planned |

## The page

| # | Task | Status |
|---|---|---|
| 14 | Serve the page skeleton with the sidebar of sessions | Planned |
| 15 | Show a session's chat and send messages from the page | Planned |
| 16 | Show a session's terminal in the page | Planned |
| 17 | Keep notes that agents write and the person reads beside the chat | Planned |
| 18 | Draw the settings page from the described settings | Planned |
| 19 | Let a plugin add a screen to the page | Planned |
| 20 | Talk to a session by voice | Planned |

## More places and harnesses

| # | Task | Status |
|---|---|---|
| 21 | Run sessions on another computer over SSH | Planned |
| 22 | Run sessions on a cloud machine | Planned |
| 23 | Add Codex as the second harness | Planned |
| 24 | Add Copilot as the third harness | Planned |

## Closing the first version

| # | Task | Status |
|---|---|---|
| 25 | Build tasks and their queue as the first whole-feature plugin (a proposal, not yet agreed) | Planned |
