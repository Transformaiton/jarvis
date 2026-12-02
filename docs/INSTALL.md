# Install Jarvis

This is the step-by-step install for [Jarvis by Transformaiton.com](../README.md). It covers a Windows, macOS, or Linux computer that you or your staff will sit in front of. The page and the bridge both run on that computer. Nothing in this repository is a hosted service.

When you finish, Chrome or Edge will show the start screen below, and a terminal will show the bridge listening on your machine only.

![The INITIALISE start screen: a cyan ring and the words “click, or clap, to power up”](images/ignition.png)

## What you need first

Install these before the repository. Versions and accounts are the same on every operating system.

1. **Node.js 20 or newer**, from <https://nodejs.org>. Take the current Long Term Support installer. After it finishes, open a new terminal and check:

   ```bash
   node -v
   ```

   The first number must be 20 or higher. The bridge and the preflight check both expect Node 20 or newer.

2. **Google Chrome or Microsoft Edge.** Use a normal window. A preview pane inside an editor, or the preview inside Claude Code, blocks the microphone. The display needs WebGL, which both of those browsers include.

3. **Claude Code, installed and logged in.** This is the account the assistant thinks with. There is no separate Anthropic API key in the normal setup.

   ```bash
   npm install -g @anthropic-ai/claude-code
   claude
   ```

   `claude` opens the login. Finish it before you go on. If `npm install -g` stops with a permission error, skip the npm line and use the official installer at <https://docs.claude.com/en/docs/claude-code>, then run `claude` again.

   Check that the terminal can see it:

   ```bash
   claude --version
   ```

A microphone and speakers (or headphones) are required when you want to talk. A webcam is optional and stays off until you press **G** in the page.

## Get the code and install dependencies

```bash
git clone https://github.com/Transformaiton/jarvis.git
cd jarvis
npm install
```

`npm install` downloads the packages in `package-lock.json` from the npm registry. It does not log in to Claude and it does not start the assistant.

If `onnxruntime-node` fails while trying to fetch a CUDA build, you can retry with the CUDA helper skipped. Jarvis does not need an NVIDIA GPU:

```bash
npm install --onnxruntime-node-install-cuda=skip
```

That flag only affects an optional speech library. The default voice uses the browser and does not load it.

## Run the preflight check

```bash
npm run setup
```

The script changes nothing. It prints one line each for Node, the Claude CLI, any MCP servers in `~/.claude.json`, and an ElevenLabs key if it can see one. Then it exits 0.

You want:

- Node.js 20 or newer, marked ok.
- `Claude CLI found`, with a version.
- Either some MCP servers, or a note that none are configured yet. Jarvis still answers with none.
- Either an ElevenLabs key, or a note that browser speech will be used. Browser speech is a complete setup.

If the Claude line is a warning, go back to the login step. The page can still draw, and the bridge can still listen, but a question has no model behind it until `claude` is logged in.

## Start it

One terminal is enough:

```bash
npm start
```

`npm start` runs the bridge and the page together and stops both when you press Ctrl-C. Open the URL it prints. That is http://localhost:5173 unless the port was already taken.

Two terminals, when you want to read each log on its own:

```bash
npm run bridge
```

```bash
npm run dev
```

Then open http://localhost:5173 in Chrome or Edge.

On macOS you can run `open http://localhost:5173`. On Windows, `start http://localhost:5173`. On Linux, `xdg-open http://localhost:5173`. Typing the address into the browser is the same thing.

### What a healthy start looks like

The bridge log should include lines like these (the model effort is `high` unless you set `JARVIS_EFFORT`):

```text
[jarvis] bridge listening on ws://127.0.0.1:8787
[jarvis] speech using browser fallback voice
[jarvis] model claude-opus-5 · effort high
[jarvis] MCP servers from config: none · account connectors off
[jarvis] writes disabled
```

`account connectors off` and `writes disabled` are the safe defaults. Leave them there until you have read [Mail, calendars, and other actions](USAGE.md#mail-calendars-and-other-actions).

In the browser:

1. You see **INITIALISE**. Click it, or clap once the microphone permission exists.
2. The boot animation plays. Text such as `MOUNT F:/BACKUP/GHOST` is drawn by the page. It does not mount a drive on your computer.
3. The status becomes **STANDBY — SAY “HEY JARVIS”**.
4. Allow the microphone when the browser asks.
5. Say “Hey Jarvis” and a short question, or press Space and talk.

![Boot animation with the name J.A.R.V.I.S. in the centre of the rings](images/boot-name.png)

![Standby, after the bridge is running: reactor, SYSTEMS list, and a suggested phrase](images/standby.png)

The screenshots were taken from this repository while `npm run dev` and `npm run bridge` were running. The suggested phrase is the app’s own prompt, rotating through examples. It is not the result of a search.

## Accounts and API keys

### Required

| Name | Where it lives | Notes |
|---|---|---|
| Claude Code login | Your user account, created by running `claude` | The bridge reads that login. Do not paste an API key into the repo for the normal setup. Questions and tool results go to Anthropic on that account. |
| Node.js 20+ | The `node` on your PATH | Free. |
| Chrome or Edge | A normal window | The microphone and WebGL depend on it. |

### Optional voice

`ELEVENLABS_API_KEY` turns on the ElevenLabs voice and Scribe transcription. Set it in the environment of the bridge, or put it in the `elevenlabs` server’s `env` inside `~/.claude.json`. The bridge reads either place. Restart the bridge after you add it. The next boot of the page picks it up from `GET /health`. You do not set a frontend flag.

Without the key, speech stays in the browser. In Chrome, recognition audio is handled by Google’s speech service. That is the default, and it needs no key from you.

`JARVIS_VOICE_ID` chooses the ElevenLabs voice. If you leave it unset, the bridge uses `JBFqnCBsd6RMkjVDRZzb` (the voice named George in the sample file). It does nothing until an ElevenLabs key exists.

There is a Kokoro on-device voice (`VITE_TTS_ENGINE=kokoro` in `.env.local`). The browser then downloads `onnx-community/Kokoro-82M-v1.0-ONNX`, about 86 MB, and runs it locally. It needs WebGPU and is slower than the system voice. Leave it unset.

You do not need a Picovoice account. The file `.env.example` and the source mention `VITE_PICOVOICE_ACCESS_KEY`, and the running wake-word loop does not read it.

### Optional tools

Anything in `~/.claude.json` under `mcpServers` can be handed to Jarvis. If you set `JARVIS_MCP_SERVERS` to a comma-separated list, only those names are passed. If you leave it unset, every server in that file is passed. An empty value passes none.

Typical names people already have in Claude Code, each with that vendor’s own key and bill:

- Web search: `exa`, `serper`, `serpapi`
- Images and video: `higgsfield`, `openrouter-image`, `palmier-pro`
- Voice tools: `elevenlabs`
- A phone: `android`
- A browser driver: `playwright`

Claude’s own web search and page fetch are available from the Claude Code login even when that list is empty. Those calls still count as Claude usage.

### Mail, drive, and calendar

Connectors you added on the Claude account (mail, drive, calendar, and others) are not stored in this repository. The bridge excludes them unless you start it with:

```bash
JARVIS_ACCOUNT_CONNECTORS=1 npm run bridge
```

On Windows PowerShell:

```powershell
$env:JARVIS_ACCOUNT_CONNECTORS = "1"
npm run bridge
```

On Windows Command Prompt:

```bat
set JARVIS_ACCOUNT_CONNECTORS=1
npm run bridge
```

Reading is as far as that switch goes. Sending mail, deleting, sharing, or changing a calendar event also needs writes. See [USAGE.md](USAGE.md#mail-calendars-and-other-actions) before you enable either switch. Both are off after a normal `npm start`.

### Direct mode, and why to skip it

`VITE_BACKEND=direct` makes the browser call the Anthropic API itself and needs `VITE_ANTHROPIC_API_KEY`. That key is compiled into the JavaScript the browser downloads. Remote MCP tokens in the same mode (`VITE_ZAPIER_MCP_URL`, Notion, Linear, GitHub, Stripe, Sentry, Home Assistant, Pipedream) are compiled in as well. A Zapier MCP URL is itself a secret.

Use the bridge. It keeps those secrets on the machine, in the Claude Code config, and it is the mode `npm start` already runs.

## Ports

| Port | Process | Bind address |
|---|---|---|
| 5173 | The page (`npm run dev`) | Local dev server |
| 8787 | The bridge | `127.0.0.1` only |

If 8787 is busy, the bridge names the conflict and exits. Set `JARVIS_BRIDGE_PORT` and `VITE_BRIDGE_URL` to the same new port. Do not change `JARVIS_BRIDGE_HOST` away from `127.0.0.1` on a shop machine. Any other address puts the agent on the network.

## After install

Day-to-day use, the keyboard, and the safety switches are in [USAGE.md](USAGE.md).

If the page loads and then shows a red line about `ws://localhost:8787`, the bridge is not running. That screen looks like this:

![Red error on the standby page: cannot reach the bridge at ws://localhost:8787](images/bridge-unreachable.png)

Start `npm start` again, or keep `npm run bridge` running in its own terminal.

Support for this copy: <info@transformaiton.com>, [transformaiton.com](https://transformaiton.com/).
