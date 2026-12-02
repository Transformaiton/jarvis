# Jarvis by Transformaiton.com

Jarvis is a voice assistant for the work you already do at a desk. You open it in Chrome or Edge, click **INITIALISE**, and say **“Hey Jarvis.”** The page is the face: a holographic heads-up display. The brain is [Claude Code](https://docs.claude.com/en/docs/claude-code), running on your computer through a small local bridge. It can look things up, talk through a task, and — only after you turn on the matching switches — use tools already attached to your Claude account, including mail and calendars.

[Transformaiton.com](https://transformaiton.com/) shares this tool with small-business customers. The application code is the MIT-licensed project by Aditya Dewaskar. We changed the customer documentation and corrected one commented default in `.env.example` so it matches the bridge. See [Credits and licence](#credits-and-licence).

![Jarvis on standby, with the reactor ring, a Web systems badge, and the prompt “hey jarvis, search for the best coffee near me”](docs/images/standby.png)

*Captured from this copy while it was running: `npm run dev` on port 5173 and `npm run bridge` on port 8787. The suggestion line is the app’s own rotating prompt, not a completed search. No Claude answer is shown, because this capture had no Claude Code login. The signal meter moved because the capture browser supplied a test microphone.*

## What it does

Two programs run on your machine.

| Part | What you run | What it is |
|---|---|---|
| The face | `npm run dev` (or `npm start`, which starts both) | A web page at http://localhost:5173. Wake word, microphone, speech, and the display. |
| The brain | `npm run bridge` | A Node process on `127.0.0.1:8787`. It starts Claude Code headless and applies a permission gate before any tool runs. |

You talk to the page. The page talks to the bridge over a WebSocket on your own computer. Claude Code calls Anthropic’s model (`claude-opus-5` at effort `high`, unless you override `JARVIS_MODEL` and `JARVIS_EFFORT`). Search, page reading, and any connected tools happen from that bridge, under the rules in [Safety](#safety-before-you-connect-mail-or-a-calendar).

With no extra accounts, Jarvis can still hold a spoken conversation and use Claude’s built-in web search and page fetch. Mail, calendars, a signed-in browser, image generators, and a phone are optional and stay off until you connect them.

## Ways a small business can use it

These are tasks the software can actually attempt. Each one names what has to be connected first.

**Works with Claude Code alone**

- Ask for a short briefing from the public web: the weather, overnight news, or a page you name.
- Talk through a reply. You speak the situation, Jarvis drafts a few sentences, and you send the email yourself.
- Practise a customer call, a quote chase, or an awkward conversation out loud.
- Ask it to summarise a public article or a block of text you read aloud.

**Needs an extra connection, still read-only until you enable writes**

- “What’s on my calendar tomorrow?” and “Summarise what’s in my inbox.” These need the mail or calendar connector on your Claude account, plus `JARVIS_ACCOUNT_CONNECTORS=1`. In the default setup those connectors are excluded.
- “Open my GitHub notifications” or “read this dashboard.” Browser control needs Chrome with the Claude browser extension. Reading a page can run while writes are off. Clicking and typing need writes enabled.
- “Generate an image of …” needs an image tool you have already configured in Claude Code, such as `higgsfield` or `openrouter-image`, and that vendor’s own account.

**Needs writes, which means the assistant can change things**

- Sending email, creating or moving calendar events, tapping a phone, installing software, or paying. Start that mode only with `npm run bridge:writes` or `npm start -- --writes`. Read the safety section before you do.

The rotating prompts on the standby screen (“what’s on my calendar tomorrow”, “summarise what’s in my inbox”, and the others) are examples of how to phrase a request. They succeed only when the matching tool is connected.

## Requirements

### Hardware

- A computer with a microphone, and speakers or headphones. Windows, macOS, and Linux all use the same install commands below.
- A normal laptop is enough to draw the page. The language model runs on Anthropic’s servers, not on a GPU in your machine.
- **Google Chrome or Microsoft Edge**, in a normal browser window. The page needs WebGL, which those browsers provide. An embedded preview inside an editor blocks the microphone: the page looks alive and never hears you.
- An internet connection, so the bridge can reach Claude.
- Optional: a webcam. It stays off until you press **G**.
- Optional, only if you turn on the Kokoro voice: a browser with WebGPU. That voice is off by default.

### Accounts and API keys

| Account or key | Required? | What it is for |
|---|---|---|
| **Claude Code, installed and logged in** | Yes, for the normal setup | The brain. The bridge reuses that login. You do not put an Anthropic API key in the project for this mode. Usage is billed to that Claude account. Install with `npm install -g @anthropic-ai/claude-code` or the installer at <https://docs.claude.com/en/docs/claude-code>, then run `claude` once and finish login. |
| **Node.js 20 or newer** | Yes | Runs the page and the bridge. Free from <https://nodejs.org>. |
| **Chrome or Edge** | Yes | The window you talk to. |
| **ElevenLabs API key** (`ELEVENLABS_API_KEY`) | No | A more natural voice and ElevenLabs Scribe transcription. Without it, the browser’s own speech is used. Audio for those calls goes to `api.elevenlabs.io`. |
| **Claude account connectors** (mail, drive, calendar, and others you attached at claude.ai) | No | Off until `JARVIS_ACCOUNT_CONNECTORS=1`. They are the connectors on the Claude account, not a password stored in this repository. |
| **MCP servers in `~/.claude.json`** | No | Search, images, phone, and other tools you already configured for Claude Code. Each one uses that vendor’s own key. Limit the list with `JARVIS_MCP_SERVERS`. |
| **Anthropic API key** (`VITE_ANTHROPIC_API_KEY`) | No | Direct mode only (`VITE_BACKEND=direct`). The key is compiled into the page. Keep that mode on your own machine. |
| **Picovoice** | No | You do not need a Picovoice account. A key setting exists in the source and is not wired to the wake-word loop. “Hey Jarvis” uses the browser’s speech recognition. |

Full key-by-key notes are in [docs/INSTALL.md](docs/INSTALL.md#accounts-and-api-keys).

### Costs

This repository does not charge a fee and does not add a subscription of its own.

- **Claude Code** is the cost of the brain in the normal setup. Anthropic sets that plan’s price. Check their current plans before you rely on it for a workday. Every question, and every tool result the model reads (including an email it opened), is sent to Anthropic through your Claude login.
- **ElevenLabs**, if you add a key, bills on their account. The project notes that their free tier is enough to try the voice.
- **Optional tools** (web-search APIs, image generators, Zapier, a phone bridge, and the rest) bill on those vendors’ accounts. Leave them unconfigured and Jarvis simply does not have them.
- **Browser speech**, the default when ElevenLabs is absent, uses Chrome or Edge’s speech recognition. In Chrome that audio is processed by Google’s speech service. There is no separate invoice from this project for that.
- **Direct mode**, if you switch it on, is pay-as-you-go Anthropic API usage, and the key sits in the browser bundle. The bridge mode above is the one to use.
- **Kokoro**, if you set `VITE_TTS_ENGINE=kokoro`, downloads the on-device model `onnx-community/Kokoro-82M-v1.0-ONNX` (about 86 MB) once. No API key. It is slower than the system voice, which is why it is not the default.

## Install

1. Install **Node.js 20 or newer** from <https://nodejs.org>.
2. Install **Claude Code** and log in once:

   ```bash
   npm install -g @anthropic-ai/claude-code
   claude
   ```

   The second command is where you complete login. If the global install fails on permissions, use the platform installer at <https://docs.claude.com/en/docs/claude-code> instead.

3. Download this repository and install its dependencies:

   ```bash
   git clone https://github.com/Transformaiton/jarvis.git
   cd jarvis
   npm install
   npm run setup
   ```

   `npm run setup` only prints a check. It does not install anything and it does not change your machine. You want a Node 20+ line and a line that Claude was found.

4. Start Jarvis:

   ```bash
   npm start
   ```

   That starts the bridge and the page together. Open **http://localhost:5173** in Chrome or Edge, click **INITIALISE**, allow the microphone, and say **“Hey Jarvis.”**

Platform notes, the two-terminal layout, and optional keys are in [docs/INSTALL.md](docs/INSTALL.md).

## Quick start

After the steps above:

1. Confirm the terminal shows the bridge listening on `ws://127.0.0.1:8787`, with **account connectors off** and **writes disabled**.
2. In the browser, click **INITIALISE** (or clap, once the microphone is allowed).
3. Wait through the boot animation. The lines such as `MOUNT F:/BACKUP/GHOST` are a scripted display. They do not mount a disk.
4. When the status reads **STANDBY — SAY “HEY JARVIS”**, say that, then your question. Or press **Space** and talk without the wake word.
5. Press **Esc** to stand down. Press **D** if something is silent. Press **T** for a spoken audio test that does not call the model.

Day-to-day controls, the permission switches, and every setting are in [docs/USAGE.md](docs/USAGE.md).

![Boot animation: the name J.A.R.V.I.S. inside reticle rings. The status bar and boot log are part of the animation.](docs/images/boot-name.png)

*The boot log is drawn by the page. It is not a record of your files.*

## Safety before you connect mail or a calendar

Jarvis can act only through tools you have already given Claude. Two switches decide how far that goes, and both start off.

| Switch | Default | What changes when you turn it on |
|---|---|---|
| `JARVIS_ACCOUNT_CONNECTORS=1` | Off | Mail, drive, calendar, and the other connectors on your Claude account may join the session. Read-style tools (list, get, search) can run. |
| Writes (`npm run bridge:writes`, `npm start -- --writes`, or `JARVIS_ALLOW_WRITES=1`) | Off | Send, delete, update, create, pay, tap, and a shell. The shell can reach anything your computer user can reach. |

Leave both off while you learn the voice. Turn connectors on when you want it to *look*. Turn writes on only when you are willing for a misheard sentence to *change* something, including sending mail or editing a calendar. The product does not pop a yes/no dialog in the middle of a sentence. The decision is the switch you set before you start the bridge.

A few boundaries that stay in place either way:

- The bridge listens on `127.0.0.1` only. Putting it on a LAN address (`JARVIS_BRIDGE_HOST`) exposes the agent to your network. Put your own login in front of it before you do that.
- File tools stay inside `~/.jarvis/workspace`, the temp directory, and any folders in `JARVIS_FILE_ROOTS`. Paths that hold credentials, including `~/.ssh`, `~/.claude`, and `.env` files, are refused.
- Session transcripts are not written unless `JARVIS_KEEP_TRANSCRIPTS=1`.
- Anything the model reads, including a message it fetched, is part of the prompt sent to Anthropic.

The longer version, with the exact commands, is in [docs/USAGE.md](docs/USAGE.md#mail-calendars-and-other-actions).

## Troubleshooting and FAQ

**He cannot hear me, or I cannot hear him.** Use Chrome or Edge in a normal window, and allow the microphone. Press **D**. The panel says whether the recogniser is hearing you and whether speech produced sound. Press **T** for a one-line audio test that never calls Claude.

![Diagnostics panel open over the reactor. Listening reports audio-capture because this capture had no working microphone.](docs/images/diagnostics.png)

*This panel is the real **D** screen. The red “not hearing you” and `audio-capture` lines are from the capture environment, which had no usable microphone. On your machine, after you allow the microphone, listening should show words as you speak.*

**The page says it cannot reach the bridge.** The brain is not running, or something else has port 8787. Start `npm start` or `npm run bridge`, and read the terminal. If the port is taken, the bridge prints that and exits. It only answers `localhost`, `127.0.0.1`, and `[::1]` unless you set `JARVIS_ALLOWED_HOSTS`.

![Standby screen with a red error: the page cannot reach ws://localhost:8787](docs/images/bridge-unreachable.png)

*Captured with the page running and the bridge stopped, which is the usual cause of this message.*

**It talks, but it will not open my inbox or calendar.** Connectors are off by default. Attach them in your Claude account, restart the bridge with `JARVIS_ACCOUNT_CONNECTORS=1`, and ask again. Sending or changing an event also needs writes.

**It refused to send, delete, or click.** That is the default gate. Use `npm run bridge:writes` only after you have read the safety section.

**Browser control is unavailable.** Open Chrome with the Claude extension signed in, then ask again. You do not need to restart the bridge. On Windows the bridge looks for the extension’s named pipe on its own. Under WSL, open the page at http://127.0.0.1:5173 if `localhost` is slow.

**`npm run setup` says the Claude CLI is missing.** Install Claude Code, run `claude`, and finish login. The bridge has nothing to think with until that login exists.

**Do I need a GPU, an OpenAI key, or a Picovoice key?** No. The model runs on Anthropic’s side. The default voice and wake word use the browser. Picovoice is not part of the running wake-word loop.

More cases are in [docs/USAGE.md](docs/USAGE.md#troubleshooting).

## Built and supported by Transformaiton.com

Transformaiton.com is an AI consultancy for small businesses. We share tools like this one with our customers and we support the copy in this repository.

- Website: <https://transformaiton.com/>
- Email: <info@transformaiton.com>
- GitHub: <https://github.com/Transformaiton>

Write to us if the install on a customer machine fails, or if you want help deciding whether mail and calendar access is appropriate for your shop. Please do not send live API keys or mailbox passwords by email.

## Credits and licence

This software is MIT licensed. The copyright notice is in [LICENSE](LICENSE) and is included unchanged:

> Copyright (c) 2026 Aditya Dewaskar

The original project is <https://github.com/adewaskar/jarvis> by Aditya Dewaskar. Transformaiton.com is not affiliated with, endorsed by, or sponsored by Aditya Dewaskar or that project. We maintain this public copy for our customers under the MIT licence, which requires us to keep that copyright and permission notice with the software.

The boot and background tracks in `public/audio/` are by Kevin MacLeod (incompetech.com), under Creative Commons Attribution 4.0. Attribution and the track list are in [public/audio/CREDITS.md](public/audio/CREDITS.md).

The interface is an original heads-up display. It is not a product of, or endorsed by, the owners of the film it visually recalls.

Anthropic, Claude, Chrome, Edge, and ElevenLabs are products of their respective owners. Connecting to them uses your own accounts.

## Modifications by Transformaiton.com

This public copy keeps the application behaviour of <https://github.com/adewaskar/jarvis>. Our changes are the customer documentation you are reading:

- This README, rewritten for small-business operators.
- [docs/INSTALL.md](docs/INSTALL.md) and [docs/USAGE.md](docs/USAGE.md).
- Screenshots in `docs/images/`, taken from this copy while the page and the bridge were running.
- A comment in `.env.example`: the bridge’s default reasoning effort is `high`, matching `bridge/server.mjs`. The previous comment said `medium`.

No tool gate, prompt, model default, or voice path was changed.
