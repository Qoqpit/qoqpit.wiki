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
| 38 | Make the full check pass every time on a healthy tree | Done |
| 39 | Report the error of a dropped SSH connection once, to the caller only | Done |
| 40 | Tell every agent that it can write to other agents first | Done |
| 41 | Leave no tmux process behind when a caller of the local place is cancelled | Done |
| 42 | Deliver a message sent to a session after its SSH place reconnected | Done |
| 46 | Let the person remove a message that waits in a session's queue | Done |
| 47 | Stop a command of the local place without waiting for its pipes forever | Done |
| 48 | Stop a command on an SSH computer without waiting for its pipes forever | Done |
| 49 | Keep a copy of Qoqpit's data outside the computer, first in a git repository | Done |
| 50 | Give the data folder a format version and one kernel at a time | Done |
| 53 | Serve Qoqpit through a private cloud port | Done |
| 54 | Keep the person's waiting messages across a kernel restart | Done |
| 55 | Try every task's feature in a running Qoqpit before it is merged | Done |
| 56 | Look at how similar tools do a mechanism before building it | Done |
| 57 | Keep records a kernel cannot read, and let newer fields pass | Done |
| 61 | Answer a page's requests side by side | Done |
| 65 | Write all kept data through one small helper | Done |
| 77 | Make the SSH model-key test pass everywhere | Done |
| 68 | Make a retried send or session start safe with a key the client chooses | Done |
| 73 | Load a plugin folder as a Python package | Done |
| 81 | Account for unreadable subprocess coverage in the full check | Done |
| 83 | Enforce the existing coverage floor before rounding | Done |
| 100 | Explain full-check coverage variation and give the existing floor headroom | Dropped |
| 104 | Work fast with deterministic tests only | Done |
| 168 | Generate the API schema without starting agent programs | Done |
| 180 | Make the Claude Code changes test wait for the idle prompt reliably | Done |
| 186 | Make the six noisy tests of the full check pass every time | Done |
| 187 | Run the tests of the full check side by side | Done |
| 192 | Make the stalled SSH worker test pass every time | Done |
| 193 | Make the terminal colour test pass every time | Done |
| 203 | Make the Codex side chat test pass every time | Done |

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
| 58 | Keep a terminal open in the page when its tmux clients are detached | Done |
| 59 | Show only the person's own words as theirs in a Claude Code chat | Done |
| 60 | Count Claude Code's subagents and one-hour cache writes in a session's cost | Done |
| 62 | Tell remote agents the truth about replies, and let finished messages expire | Done |
| 67 | Keep the agent's state right after a crash, with a Copilot subagent, and for questions in quotes | Done |
| 74 | Keep an open terminal view working when its session is resumed | Done |
| 75 | Offer an agent's message again when its recipient is resumed | Done |
| 76 | Send a long message to Copilot in a narrow terminal | Done |
| 78 | Show a Codex session as idle after the person stops its turn | Withdrawn |
| 69 | Type messages through one shared step for all three harnesses | Done |
| 79 | Leave a Codex draft for manual submission when another terminal input edits it | Done |
| 80 | Diagnose why the first chat message can stay queued in an idle Codex session | Done |
| 70 | Share the harness plugins' log plumbing, and read Copilot's screen only when needed | Done |
| 72 | Share one tmux client per terminal and publish size changes | Done |
| 87 | Include replies with dated and versioned model identifiers in the session cost estimate | Done |
| 90 | Start an agent with isolated settings in PRoot | Done |
| 92 | Diagnose and fix a Claude Code chat message left in the terminal draft with uncertain receipt | Done |
| 94 | Explain a missing folder on the selected computer before starting a session | Done |
| 96 | Confirm the agent has stopped when ending a session after a lost launch reply | Done |
| 98 | Explain a Stop pressed before Copilot displays its permission prompt | Done |
| 99 | Create a missing session folder when Start is pressed | Done |
| 101 | Start Claude Code ready for the first message in the chosen folder | Done |
| 102 | Show a rejected Claude Code slash command in chat and release the queue | Done |
| 103 | Track the Codex model picker from chat through selection or cancellation | Done |
| 105 | Wait for a slow agent to show the pasted message before calling it uncertain | Done |
| 106 | Start Codex ready for the first message in the chosen folder | Done |
| 107 | Approve Codex's hooks review on Start | Done |
| 108 | Approve folder trust on Start also inside a repository and for a project with its own settings | Done |
| 113 | Offer Claude Code's own models under its own login | Done |
| 114 | Switch a session's agent during a conversation | Done |
| 127 | Put a session to sleep and wake it | Done |
| 135 | Open a side chat beside a session | Done |
| 136 | Continue a copy of a conversation in a new session | Done |
| 146 | Tell the other sessions when a note they hold changes | Done |
| 147 | Let agents in remote places send and answer messages | Done |
| 148 | Let a session wake itself at set minutes of the hour | Done |
| 149 | Let an agent drive the page of its session | Done |
| 162 | A Helpful assistant kind of agent as the worked example | Done |
| 163 | An agent's message is pasted into the recipient's message box but never sent | Done |
| 164 | A message to a Codex session waits forever when its status line wraps | Done |
| 165 | Approve Copilot's folder-trust question on Start | Done |
| 167 | A Copilot session in a plain folder still stops at the folder-trust question | Done |
| 181 | Do not show a session waiting for a question while Qoqpit changes its model | Done |
| 188 | Confirm a long pasted message in Copilot | Done |
| 190 | Keep a note change notice when the write lands as the agent finishes | Done |
| 191 | Let an agent drive the page from a remote place | Done |
| 200 | Start every harness in its most permissive mode and confirm its prompts | Done |
| 207 | Keep a session's folder as a full path | Done |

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
| 71 | Start the terminal view with the program's modes and scrollback, and answer terminal queries once | Done |
| 85 | Show when the current note version was written after a rename or holder change | Done |
| 86 | Diagnose blank content when reopening a saved note | Done |
| 88 | Choose the reading voice from the answer the person hears | Done |
| 89 | Mark changed values in adjacent note table cells | Done |
| 91 | Show the correct talk button state after a hands-free conversation stops | Done |
| 93 | Preserve decimals and dotted version numbers when reading answers aloud | Done |
| 95 | Populate Harness when its first response arrives in an open New session form | Done |
| 97 | Choose a session folder by browsing the selected computer | Done |
| 109 | Show a session's model and effort in its header | Done |
| 110 | Change the model, effort and auto-compact of a running session | Done |
| 111 | Show how full a session's context is and compact it from the page | Done |
| 112 | Choose effort and permission mode at start, and set them as defaults for each agent | Done |
| 115 | Answer the agent's questions and permission requests from the chat | Done |
| 116 | Show images in the chat | Done |
| 117 | Show how long the agent has been working and what it is doing now | Done |
| 166 | Show an automatic compaction and background work that outlives the answer | Done |
| 118 | Colour code, show dates and remember where the chat was scrolled | Done |
| 119 | Complete commands and mention sessions in the message field | Done |
| 120 | Attach files and images to a message and to the terminal | Done |
| 121 | Choose the answer length for typed messages | Done |
| 122 | Recall earlier messages with the arrow keys | Done |
| 123 | Rename a session in the page and name it from its conversation | Done |
| 124 | Resume an interrupted session from the page | Done |
| 125 | Choose the kind of agent and a first message in the New session form | Done |
| 126 | Group and order sessions in the list, with a menu on each row | Done |
| 128 | Mark the kind of agent and the harness in a session's row | Done |
| 129 | Resize and collapse the sidebar, and show its indicators and warnings | Done |
| 130 | Open a plain terminal without an agent | Done |
| 131 | Show a session's terminals as tabs | Done |
| 132 | Open links and copy by dragging in the terminal | Done |
| 133 | Browse and read a session's files in a panel | Done |
| 134 | Make the terminal usable on a touch screen | Done |
| 137 | Voice conversation: manual listening, a pause the person sets, and spoken commands | Done |
| 138 | Voice conversation: speak progress while the agent works | Done |
| 139 | Voices and speech recognition from cloud services, as plugins | Withdrawn |
| 140 | A figure for the voice conversation, and reading a note aloud | Done |
| 141 | List all notes, with search and groups | Done |
| 142 | Let the person edit and create notes | Done |
| 143 | Show a note's earlier versions and restore one | Done |
| 144 | Let an agent show a note and point at a part of it | Done |
| 145 | Download a note as a PDF, view its pictures, and set its text size | Done |
| 153 | Keyboard shortcuts for the page | Done |
| 154 | A set-up checklist in Settings | Done |
| 155 | A phone layout, the page as an app, and a notification when a session waits | Done |
| 156 | Show a bubble of actions when text is selected in the chat | Done |
| 157 | Comment on a selected passage: a quote above the message field | Done |
| 158 | Copy with a confirmation, and copy buttons on messages and code blocks | Done |
| 159 | Read a selected passage aloud | Done |
| 160 | Talk about a selected passage by voice | Done |
| 161 | The same selection actions in a note | Done |
| 182 | Keep the chat at its end when content grows after the page scrolled | Done |
| 183 | Edit a text file in the files panel | Done |
| 184 | Show one session alone on the full screen | Done |
| 185 | Read a note aloud from its toolbar | Done |
| 194 | Load plugin screens through the cloud gateway | Done |
| 204 | Choose the voice engine in Settings | Done |
| 209 | Make a note's PDF when the browser cannot start its sandbox | Done |

## The look

| # | Task | Status |
|---|---|---|
| 169 | Move the page tokens to the reference values | Done |
| 170 | Put each session in a card with the reference head and terminal tabs | Done |
| 171 | Give the sidebar the reference rows, groups, tabs and state dots | Done |
| 172 | Draw answers with the reference headings, code blocks and message foot | Done |
| 173 | Show the agent's work as quiet steps with a working mark and separators | Done |
| 174 | Turn the message field into a card with the model chip in its bottom row | Done |
| 175 | Give the files panel the reference head, rows and file search | Done |
| 176 | Give notes a one-line toolbar beside the chat and a quieter list | Done |
| 177 | Give dialogs, menus and the toast the reference shape | Done |
| 178 | Lay out Settings as the reference pages of cards | Done |
| 179 | Replace the voice line with the reference floating orb | Done |
| 189 | Keep a note's title readable on a phone | Done |
| 195 | Mark sessions with their harness logos | Done |
| 196 | Start a session with few choices and defaults from Settings | Done |
| 197 | Give attaching a note a note icon, not a paperclip | Done |
| 198 | Give the message box's plus the reference choices and order | Done |
| 199 | Show models by name alone in the model menu | Done |
| 201 | Default to very short answers and hide the length note | Done |
| 206 | Switch the session's view from one button with a menu | Done |
| 208 | Remove Open in a window from the Files panel | Done |
| 210 | Design a lighter session header | Done |
| 211 | Show a session's details under Properties | Done |
| 212 | Open a session in the chat view | Done |
| 213 | Make the Copilot unconfirmed-model test pass every time | Done |
| 214 | Offer a local voice on the computer's own processor | Done |
| 215 | Make the SSH liveness tests pass under load | Done |
| 216 | Make the activity line test pass under load | Done |
| 217 | Make the local terminal folder test pass under load | Done |
| 218 | Make the SSH test helper's port and the follow backoff test reliable | Done |
| 219 | Say when an agent is not signed in | Done |
| 220 | Make the prepared cloud check test reliable | Done |
| 221 | Make the status line compaction test reliable | Done |
| 222 | Say a terminal is gone when it is ended twice | Done |
| 223 | Find the test that leaves a subprocess running | Done |
| 224 | Make the third SSH lifetime test pass under load | Done |
| 225 | List a worker's terminals when its tmux has none | Done |
| 226 | Make the kept-message retry test wait for the message | Done |
| 227 | Bring the full check back to green | Done |
| 228 | Run a second full check separately | Done |
| 229 | Start a full check fast quickly | Done |
| 230 | Update the live instance with one command that verifies itself | Done |
| 231 | Show the agent's steps as one line with the latest call | Done |
| 232 | Show where a session works only in Files | Done |
| 233 | Show an unfinished model source without an error | Done |
| 234 | Size the sidebar tabs to their words | Done |
| 235 | Drop the first message from the New session form | Done |
| 236 | Put the Qoqpit logo before New session | Done |
| 237 | Start Codex with Full Access by default | Done |
| 238 | Set voice with two engines and a woman's and a man's voice | Done |
| 239 | Say why containers cannot run here, once and plainly | Done |
| 240 | Drop the Enabled label beside a plugin's switch | Done |
| 241 | Peek at a session from its row | Done |
| 242 | Let Codex and Copilot answer a one-shot question | Done |
| 243 | Show no steps in the chat, only the latest call under Working | Done |
| 244 | Add the Qoqpit engineer kind of agent | Done |
| 245 | Take Claude Code's hint in an empty input box for no draft | Done |
| 246 | Type again a message Claude Code lost when it began a new conversation | Done |
| 247 | Draw the chat in the order of time, with every word of the agent and the steps folded between them | Done |
| 248 | Run container sessions on macOS through podman machine | Done |
| 249 | Show the processor in the sidebar, with a setting to hide it | Done |
| 250 | Show how long a turn took as a quiet line with a check, without hairlines | Done |
| 251 | Take a picture and a long paste in Claude Code's box for the message, and drop the length tag | Done |
| 252 | Settle an uncertain message once the agent takes a later turn | Done |
| 253 | Draw the kernel's notices as quiet lines, like how long a turn took | Done |
| 254 | Let an unused session, and one waiting on an uncertain command, fall asleep | Done |
| 255 | Stand a group's sessions in from its head, under its folder | Done |
| 256 | Tell of a sleeping session before recovery reaches it | Done |
| 257 | Know a question in bold as answered in the chat | Done |
| 258 | Add the Analyst kind of agent | Done |
| 259 | Offer a Restart button when the code has changed | Done |
| 260 | Give the Analyst a brain icon and let it open the conversation | Done |
| 261 | Send a short answer-length tag, explained once | Done |
| 262 | Name a session in the New session window, after its kind | Done |
| 263 | Remove the General kind of agent | Done |
| 264 | Run the local voice on an Intel Mac and write down a dictation once it is stopped | Done |
| 265 | Name a session's model with its version before its first reply | Done |
| 266 | Say when a dictation heard nothing | Done |
| 267 | Send a dictation with Send or Enter | Done |
| 268 | Choose what stopping a dictation does, and record a manual turn whole | Done |
| 269 | Show the dictation modes as three icons with tooltips | Done |
| 270 | Remove the Auto way of listening from the voice conversation | Done |
| 271 | End a compaction Claude Code made ahead once its summary is made | Done |
| 272 | Show the chosen dictation mode in the microphone's corner | Done |
| 273 | Stack the dictation modes as rows of an icon and a short name | Done |
| 274 | Start the voice conversation at once and choose the figure's place in its menu | Done |
| 275 | Show no compaction under way while Claude Code makes it in the background | Done |
| 276 | Add optional skills, Task register and Mockups, turned on or off in Settings | Done |
| 277 | Fold another session's message in the chat, opened on request | Done |
| 278 | Show only the words of another session's message in the chat | Done |
| 279 | Attach terminals one at a time, so tmux does not crash and take every agent with it | Done |
| 280 | Submit a long Claude Code message the input box shows only in part, so it does not hold later ones | Done |
| 281 | Make a model change after a turn that ended in a question, so messages do not wait for it | Done |
| 282 | Read Claude Code's input box when its top border has a title after the hidden-rows count | Done |
| 283 | Keep the sidebar tabs their full height when the session list is long | Done |
| 284 | Read an empty Claude Code input box whose cursor is followed by colour codes | Done |
| 285 | Deliver a message from another agent to an idle Claude Code through a channel, whatever its input box holds | Done |
| 286 | Give the Claude Code channel to a session signed in by a token or key, as in a container | Done |
| 287 | Give an idle Codex a message from another agent through an app server of its own, as Claude Code gets its channel | Done || 202 | Keep built-in instructions out of Settings and leave no empty field | Done |
| 288 | Look again every minute for the agents of sessions whose place was out of reach at start, as a stopped Podman machine | Done || 205 | Add a model source in a few clicks | Done |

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
| 43 | Install Python and tmux on a new cloud machine that lacks them | Done |
| 44 | Give a session its own git worktree | Done |
| 45 | Run a session in a Podman container on this computer | Done |
| 63 | Connect to remote places only when needed, and notice a stalled connection | Done |
| 64 | Make cloud places only the machines Qoqpit created, never the kernel's own | Done |
| 66 | Run the same worker for the local place as for SSH and the cloud | Done |
| 150 | List the places and manage them from the page | Done |
| 151 | Show a place's disk and memory, as a plugin | Done |
| 152 | Keep a cloud machine awake while it is used | Done |

## Closing the first version

| # | Task | Status |
|---|---|---|
| 26 | Build tasks and their queue as the first whole-feature plugin | Done |
| 82 | Show how to start and queue assigned issues from a fresh checkout | Done |
| 84 | Read assigned issues for GitHub accounts with an underscore | Done |
