# Use Jarvis

This guide assumes you already installed Jarvis and can open http://localhost:5173. Install steps are in [INSTALL.md](INSTALL.md). The short customer overview is the [README](../README.md).

![Standby screen: J.A.R.V.I.S., the reactor, SYSTEMS, and the hint to say “hey jarvis”](images/standby.png)

*Running page and bridge from this repository. The line under the reactor is a built-in example, not a reply.*

## A normal session

1. Start the stack with `npm start`, or with `npm run bridge` and `npm run dev` in two terminals.
2. Open http://localhost:5173 in **Chrome or Edge**, in a normal window.
3. Click **INITIALISE**. The subtitle also says you can clap. Clap detection uses the microphone, so the first successful path is the click, then allowing the mic.
4. Let the boot animation finish. The boot log is a scripted graphic.
5. Say **“Hey Jarvis”**, pause, and ask the question. You can also put the question in the same breath: “Hey Jarvis, what’s the weather tomorrow?”
6. Speak while he is talking to cut him off. The next thing you say replaces the turn.
7. Press **Esc** when you want the session to stand down. Closing the terminal with Ctrl-C stops the bridge and, if you used `npm start`, the page as well.

The first questions to try, with nothing connected beyond Claude Code:

- “What’s the weather tomorrow?”
- “Summarise the top story on Hacker News.”
- “Draft a short reply to a customer who says the invoice looks high.”

Calendar, inbox, image, and phone phrases work after the matching tool is connected. They are listed on the standby screen so you can hear how to phrase them. They are not a promise that those accounts are already linked. A fresh install shows **none linked** under SYSTEMS, plus **Web**.

## Controls

| Input | Result |
|---|---|
| “Hey Jarvis” | Wakes him, then listens. |
| Space | Listens without the wake word. Useful when the name is misheard. |
| Talking over him | Stops the current sentence (barge-in) and takes the new request. |
| Esc | Stands down. |
| D | Opens or closes the diagnostics panel. |
| T | Speaks a fixed test line. It does not call Claude. Use it when you cannot tell a silent speaker from a silent recogniser. |
| V | Cycles the browser’s installed voices and speaks the new name. |
| G | Turns hand tracking on or off. **G** asks for the camera. The camera stays off until you press it. |

## How a request moves

```text
  browser (the face)                         bridge (the brain)
  "Hey Jarvis"                               Node, bridge/server.mjs
  microphone → text                          Claude Code, headless
  the reactor and panels          WebSocket  your MCP servers, if any
  text → speech                   port 8787  permission gate
```

The page never holds your Claude credential. The bridge does, because it is the Claude Code login on that computer. Tool calls are checked by `decideTool()` in `bridge/policy.mjs` before they run. Read-style work (search, fetch, list, get) is allowed. Effectful work (send, delete, update, pay, tap, shell) waits for writes.

## Mail, calendars, and other actions

Connecting an assistant to a real inbox is the decision to make on purpose. Two switches exist, and a normal `npm start` leaves both off.

### 1. Let the Claude account’s connectors in

Mail, drive, calendar, and the other connectors on your claude.ai account are fetched by Claude Code itself. They are not in `~/.claude.json`, and this bridge keeps them out of the session until:

```bash
JARVIS_ACCOUNT_CONNECTORS=1 npm run bridge
```

Windows PowerShell:

```powershell
$env:JARVIS_ACCOUNT_CONNECTORS = "1"
npm run bridge
```

Windows Command Prompt:

```bat
set JARVIS_ACCOUNT_CONNECTORS=1
npm run bridge
```

With that set, and with writes still off:

- Tools whose names are reads (list, get, search, and the other read verbs the gate allows) can run. “What’s on my calendar tomorrow?” and “Summarise what’s in my inbox” are this case, provided the connector exists on the Claude account.
- Send, share, delete, create, and edit stay denied. The bridge log at startup is the place to confirm the switch: it prints `account connectors ON` or `account connectors off`.

Restart the bridge after you change the variable. A page that is already open reconnects on the next load.

### 2. Allow changes

Voice is a poor yes/no dialog, so the product does not ask “are you sure?” in the middle of a sentence. You decide before the session, by starting the bridge in write mode:

```bash
npm run bridge:writes
```

Or, if you start both halves together:

```bash
npm start -- --writes
```

The same switch is `JARVIS_ALLOW_WRITES=1`. The log then prints `writes ENABLED`.

Writes add the shell and file-editing tools, and they allow effectful MCP tools: sending mail, changing a calendar, tapping a phone, clicking and typing in the signed-in browser, installing, paying. File edits stay inside `~/.jarvis/workspace`, the temp directory, and `JARVIS_FILE_ROOTS`. The shell does not. It can do anything that computer user can do.

Turn writes on only for a session where that is acceptable. Turn them off again by starting the bridge without the flag. A sensible order for a shop inbox:

1. Run for a day with both switches off. Use it for research and for drafts you send yourself.
2. Turn connectors on, leave writes off, and ask it to *read* the inbox and the calendar. Watch the bridge terminal.
3. Enable writes for a single session when you actually want it to send or to book. Sit with it. Disable writes when that session ends.

Narrow the tools if the Claude config has more servers than this desk needs:

```bash
JARVIS_MCP_SERVERS=exa npm run bridge
```

An empty `JARVIS_MCP_SERVERS=` passes none of the `~/.claude.json` servers. Account connectors are a separate switch from that list.

You can also remove whole capabilities:

```bash
JARVIS_DISABLE=browser,camera,interface npm run bridge
```

`browser` is signed-in Chrome control, `camera` is the page camera, `interface` is the tools that recolour the display. Left-out tools are never offered to the model.

### What still gets sent to Anthropic

A read of an email is a tool result. That text is part of the conversation Claude Code sends to Anthropic, on the account you logged in with. Treat “summarise my inbox” the way you would treat pasting the same thread into Claude. Do not point Jarvis at a mailbox you are not willing to process there.

Transcripts of those results are not stored under `~/.claude/projects` unless `JARVIS_KEEP_TRANSCRIPTS=1`. Leave that off on a shared PC.

Credential paths stay refused even inside an allowed folder: `~/.ssh`, `~/.claude`, and `.env` files.

### Signed-in websites

Browser control uses the Claude extension in Chrome. The bridge looks for it on each request. If the startup log says browser control is unavailable, open Chrome with the extension signed in. You do not have to restart the bridge.

With writes off, browser control is limited to reading. Clicking and typing need `npm run bridge:writes`. That is a signed-in browser: mail, calendars, and dashboards the person at the keyboard is logged into. The same caution as the connectors applies.

On Windows the bridge finds the extension pipe itself. Under WSL, with Chrome on Windows, open http://127.0.0.1:5173 if `localhost` stalls. WSL interop needs to be on, which it is by default.

## Settings

Copy `.env.example` to `.env.local` only if you need a frontend override. The bridge reads environment variables from the terminal you start it in, not from `.env.local`. Frontend variables are the ones that start with `VITE_`.

### Bridge

| Variable | Default | Effect |
|---|---|---|
| `JARVIS_BRIDGE_PORT` | `8787` | WebSocket and HTTP port. Match `VITE_BRIDGE_URL` if you change it. |
| `JARVIS_BRIDGE_HOST` | `127.0.0.1` | Bind address. Anything else puts the agent on the network. |
| `JARVIS_ALLOWED_HOSTS` | localhost names only | Extra hostnames the bridge will answer. Other names get 403. |
| `JARVIS_MODEL` | `claude-opus-5` | Model Claude Code is asked to run. |
| `JARVIS_EFFORT` | `high` | Reasoning effort. `low`, `medium`, `high`, and `xhigh` are the values the bridge comments describe. The startup log prints the value in force. |
| `JARVIS_ALLOW_WRITES` | off | `1` allows effectful tools. Prefer `npm run bridge:writes` so the flag is visible in the command. |
| `JARVIS_MCP_SERVERS` | every server in `~/.claude.json` | Comma-separated allowlist. Empty passes none. |
| `JARVIS_ACCOUNT_CONNECTORS` | off | `1` admits claude.ai mail, drive, calendar, and other account connectors. |
| `JARVIS_DISABLE` | none | Comma-separated: `browser`, `camera`, `interface`. |
| `JARVIS_ALLOWED_ORIGINS` | local dev origins | Extra browser origins for the WebSocket. |
| `JARVIS_ALLOW_NO_ORIGIN` | off | Accept clients that send no Origin header. Leave off. |
| `JARVIS_WORKSPACE` | `~/.jarvis/workspace` | Working directory. File tools are confined here, plus temp and `JARVIS_FILE_ROOTS`. |
| `JARVIS_FILE_ROOTS` | none | Extra folders file tools may use. |
| `JARVIS_KEEP_TRANSCRIPTS` | off | `1` stores session transcripts under `~/.claude/projects`. |
| `JARVIS_CLAUDE_EXECUTABLE` | the bundled CLI | Run Claude through another executable, such as a sandbox wrapper. |
| `JARVIS_CHROME_PIPE` | unset | WSL only: Windows pipe name for the browser relay. |
| `JARVIS_DEBUG` | off | `1` logs agent messages, including answer text and tool calls, to the bridge terminal. |
| `JARVIS_VOICE_ID` | `JBFqnCBsd6RMkjVDRZzb` | ElevenLabs voice. Used only when an ElevenLabs key is present. |
| `ELEVENLABS_API_KEY` | unset | Optional. Enables the ElevenLabs voice and Scribe. |

### Frontend (`.env.local`)

| Variable | Default | Effect |
|---|---|---|
| `VITE_BACKEND` | `bridge` | `direct` calls the Anthropic API from the browser and needs `VITE_ANTHROPIC_API_KEY` in the bundle. Stay on `bridge`. |
| `VITE_BRIDGE_URL` | `ws://localhost:8787` | Where the page finds the bridge. |
| `VITE_TTS_ENGINE` | `system` | `kokoro` downloads `onnx-community/Kokoro-82M-v1.0-ONNX` and speaks on-device. Slower. Needs WebGPU. |
| `VITE_KOKORO_VOICE` | `bm_george` | One of `bm_george`, `bm_fable`, `bm_lewis`, `bm_daniel`. |
| `VITE_USE_ELEVENLABS` | off | Preference flag. The bridge path already upgrades when a key is present. |
| `VITE_ANTHROPIC_API_KEY` | unset | Direct mode only. Do not deploy a build that contains it. |

Direct-mode tokens for Zapier, Pipedream, Notion, Linear, GitHub, Stripe, Sentry, and Home Assistant are read from `VITE_*` variables in `src/config.ts`. They are compiled into the page. Configure those products in Claude Code instead, and let the bridge see them through `~/.claude.json`.

## The display

Jarvis can change his own page: theme, the reactor, images in orbit, and short panels. Panels are sanitised in the browser before they render. Remote pictures are fetched by the bridge and served back from localhost, so the page does not contact an arbitrary image host itself.

You can say things like “make the reactor red” or “hide the systems list.” Those interface tools go away if you set `JARVIS_DISABLE=interface`.

## Troubleshooting

**Nothing hears you.** Chrome or Edge, normal window, microphone allowed. Press **D**.

![Diagnostics open. This capture shows audio-capture because the environment had no microphone.](images/diagnostics.png)

*The panel itself is what **D** opens on a running session. The red listening lines in this picture are from a capture machine with no working microphone (`audio-capture`). After you allow a real microphone, “last heard” should update when you speak. Press **T** to test the speaker. The speaking half of this picture shows the system voice, which is the default when ElevenLabs is not configured.*

**Red text about ws://localhost:8787.** The bridge process is down, or the page is open from a host the bridge refuses. Start `npm run bridge` and reload. Confirm the log says `bridge listening on ws://127.0.0.1:8787`.

![The page running while the bridge is stopped](images/bridge-unreachable.png)

**Port already in use.** Stop the other process, or set `JARVIS_BRIDGE_PORT` and `VITE_BRIDGE_URL` together.

**He answers and then will not touch the inbox.** `JARVIS_ACCOUNT_CONNECTORS` is still off, or writes are off and the action was a send or an edit. The startup log is the checklist: connectors line, writes line.

**Setup cannot find `claude`.** Install Claude Code, run `claude`, finish login, open a new terminal, and run `npm run setup` again.

**The boot screen mentions a drive.** That text is the animation in `src/ui/Boot.tsx`. It does not mount `F:`.

**You need the bridge from another machine.** That requires `JARVIS_BRIDGE_HOST`, `JARVIS_ALLOWED_HOSTS`, and authentication you provide. The defaults refuse this on purpose. Ask <info@transformaiton.com> before you expose a bridge that can see a business inbox.

## Tests

`npm test` runs the bridge’s unit tests with Node’s test runner. They cover the network bind, the tool policy, the MCP allowlist, and the WSL browser relay (that last one only runs under WSL). They do not open a Claude session and they do not need an API key.

## Support

Built and supported by Transformaiton.com.

- <https://transformaiton.com/>
- <info@transformaiton.com>
- <https://github.com/Transformaiton>

The original project and the MIT copyright are credited in the [README](../README.md#credits-and-licence). Transformaiton.com is not affiliated with or endorsed by the original author.
