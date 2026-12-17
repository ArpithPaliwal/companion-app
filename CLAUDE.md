# Companion: voice wall-tablet app (handoff for Claude / any coding agent)

Owner: Arpit. Runs full screen in Chrome on a Samsung Galaxy Tab, wall-mounted, landscape, always charging. Controlled by voice. He judges the look on tablet and phone.

## What it is
One file, `index.html` (inline CSS and JS, no build step, no framework). State lives in `localStorage` key `comp` and is mirrored to the cloud. Edit the file, push, done.

- Live (Netlify): https://arpit-companion.netlify.app
- Also on GitHub Pages: https://arpithpaliwal.github.io/companion-app/
- Repo: https://github.com/ArpithPaliwal/companion-app (account ArpithPaliwal)
- Netlify project id: b3006060-330a-4e88-a20b-02f59f45177f (site name arpit-companion)

## Deploy
```
git add -A && git commit -m "msg" && git push origin main        # GitHub Pages rebuilds in ~1 min
npx netlify-cli deploy --prod --dir . --site b3006060-330a-4e88-a20b-02f59f45177f   # Netlify, instant
```
On this Windows host: terminal is git-bash; create project dirs under C:/Users/arpit (not inside OneDrive, mkdir fails there); use `gh repo create <name> --public` without `--source`. `git commit` and `push` should be run as separate commands and checked, a quiet chained commit once silently failed.

## Design rules
- Look: dark glowing blue "AI" style. Radial navy gradient, animated particle network + pulsing orb on a canvas (`#bg`), glass-blur cards (`.card`). NOT a clock app: time is a small chip in the top bar.
- Layout: 3 columns (trackers+tasks | orb, status, custom widgets | mantra player + Discover), top bar, bottom help + settings. Collapses to one column under 800px.
- Everything must be doable by voice. Settings are only a fallback.
- Simple commands NEVER call an AI. AI is used only when no built-in command matches AND an AI helper URL is set in settings.

## Voice engine (in `index.html`)
- Web Speech API `SpeechRecognition`, continuous, `lang en-IN`. Restarted every 3s by an interval (it stops by itself). Aborted while `speechSynthesis` speaks so it does not hear itself.
- STRICT GATE: speech without the wake word is dropped in `rec.onresult` before display or `handle()`. Only exception: a yes/no reply in the 90s after the nightly prompt. Caveat: Chrome's recognizer still streams audio to Google's service while the mic is open; a truly on-device gate needs a wake-word library (Porcupine / openWakeWord WASM).
- Wake word (default `jarvis`, stored in `S.wake`): substring match in each final transcript. Text after it is the command. If the wake word is alone, the next utterance within 8s is the command (`awakeUntil`). Without the wake word nothing is processed.
- `awaitYes`: for 90s after the nightly prompt, yes/no replies work without the wake word.
- One "Tap to wake" overlay unlocks mic, audio, TTS, fullscreen and `navigator.wakeLock` (screen stays on).
- `say(text)` = TTS + status line. `handle(text)` = the command router: a chain of regex checks, first match wins. Add a feature = add a regex branch in `handle()` before the final fallback. Order matters (specific before generic).

## Built-in commands (all local, no AI)
Wake word: `set wake word to X`. Time/info: what's the time, what's the date, battery. Trackers (day streaks): `track X`, `I did X`, `stop tracking X`. Tasks: `add task X`, `task done X`, `remove task X`, `read my list`, `clear tasks`. Mantra (YouTube inside the app via IFrame API): `play mantra`, `play <name>`, `next`, `stop`, `play all night`, `volume 40`, `louder`, `softer`, `sleep timer 30 minutes` (fades out), `cancel timer`, `add mantra <name>` (reads the YouTube link from the clipboard: user copies a link, then says it), `remove mantra X`, `which mantras`, `set night prompt to 9 30 pm`. Widgets: `create counter X`, `create note X`, `create list X`, `add one to X`, `add 5 to X`, `reset X`, `write <text> in X`, `add <item> to X`, `remove <item> from X`, `read X`, `clear X`, `rename widget X to Y`, `remove widget X`, `which widgets`. Lookup (internet): `tell me about X` (Wikipedia search + REST summary), `quote` (dummyjson). Every night at `S.ntime` (default 22:00) it asks "Shall I start the background mantra?".

## State shape (`S`)
`{wake, ntime, key, ai, links:[youtubeUrl], names:{url:name}, widgets:[{title,type:'counter'|'note'|'list',value|text|items}], trackers:{name:{'YYYY-MM-DD':true}}, tasks:[{t,done}], vol, idx}`. `save()` writes localStorage and sets `dirty` so the next sync pushes it.

## Cloud sync + MCP (how other agents reach it)
The tablet talks to Arpit's Learning Galaxy backend (Netlify site learning-galaxy-arpit, repo C:\Users\arpit\learning-galaxy, deployed from `main`). Companion tools live in `scripts/galaxy-tools.mjs` (group `companion`) and store one document in Supabase table `lg_docs` (collection `companion`, id `state`; queued commands in collection `companion_inbox`).
- Tools: `companion_get`, `companion_save` (tablet), `companion_task_add`, `companion_task_done`, `companion_tracker_mark`, `companion_command` (text is run on the tablet like a spoken command, or `say <text>` to speak), `companion_inbox` / `companion_inbox_ack` (tablet).
- MCP endpoint: https://learning-galaxy-arpit.netlify.app/api/mcp (Bearer or `?key=`). REST twin: `POST /api/v1/tools/<name>` with `Authorization: Bearer <GALAXY_API_KEY>`.
- The key is in `%LOCALAPPDATA%\learning-galaxy\galaxy.env` (GALAXY_API_KEY). Never commit it; this repo is public. On the tablet it is pasted once into Settings > Sync key (stored in localStorage `S.key`).
- Sync loop (`syncNow`, every 8s): if local changed push `companion_save`, otherwise pull `companion_get` and adopt remote; then run and ack inbox commands via `handle()`. Last writer wins.
- To add a new MCP tool: add a `{name, group:'companion', doc, args, run}` entry to `defs` in galaxy-tools.mjs, run `npm test` in learning-galaxy, push to main (auto-deploys).

## Known limits / ideas
- Browser speech recognition cannot run with the screen off or the tab in background; hence wake lock + charger.
- A spoken YouTube URL cannot be dictated: hence the clipboard route. Idea: name-based search through a search API key.
- Ideas for Claude to add: weather widget, prayer/mantra schedule per weekday, habit reminders by voice, Google Calendar read-out, AI helper function on Netlify that answers open questions, installable PWA manifest + service worker, offline TTS voices, per-widget colors, voice "move widget".
- Test in a real browser (headless Chrome via the browser tool): call `handle('create counter water')` in the console, check `S.widgets` and `localStorage.comp`.

## On-device wake word (current default, `S.engine==='device'`)
- Vosk (WASM, `vosk/vosk.js` + `vosk/model.tar.gz`, small English model, ~41 MB, self-hosted) runs in the browser. The mic feeds only Vosk; recognized text is used ONLY to look for the wake word (`wakeIn`: substring or edit distance 1 for single words of 5+ letters) and is never shown or stored. Nothing leaves the tablet until the wake word is heard.
- On wake: `captureOnce()` starts ONE single-shot Chrome `SpeechRecognition` (cloud) for the command (9s max), `handle()` runs it, then Vosk resumes with a fresh recognizer (`mkRec`). Night prompt answers use the same capture.
- Fallback: if Vosk fails to load the app falls back to the cloud strict gate (`listen()`); voice "use cloud listening" / "use on device listening" switches and reloads.
- Tested with synthesized speech: works for jarvis, hey jarvis, friday, hey buddy, guru, assistant, hey hermes. Not in the model vocabulary: computer, namaste (heard as "no masti"). Pick wake words from the working list or test new ones.
- Risk to verify on the tablet: Android Chrome may mute the Web Audio mic while `SpeechRecognition` is active; `micCheck()` re-acquires the stream every 5s when it is dead.
- Never commit `_*.wav` test files (see .gitignore). First load downloads the model (cached after).

## AI brain (no API key)
Open questions that match no built-in command go to `askAI()`: tablet -> `companion_ask` (Galaxy MCP/REST) -> row in Supabase `lg_docs` collection `hermes` -> the Hermes bridge on Arpit's PC (`learning-galaxy/scripts/hermes-bridge.mjs`, started at logon via `%LOCALAPPDATA%\learning-galaxy\hermes-bridge.vbs`) -> local Hermes API (127.0.0.1:8642) -> his Claude subscription model -> reply written back -> tablet polls `companion_answer` and speaks/shows it. Needs the PC on and the bridge running; if offline the tablet says so after ~10s. Prompt wrapper (3 short spoken sentences, no markdown) is in `companion_ask` in galaxy-tools.mjs. The bridge model comes from `HERMES_MODEL` / `HERMES_PROVIDER` in `%LOCALAPPDATA%\learning-galaxy\mirror.env` (set to claude-sonnet-5-5 / claude-subscription-directsdk-experimental after the old free model was retired). Restart the bridge after editing that file.


## Gemini (preferred brain when set)
Settings > Gemini API key (free from aistudio.google.com/apikey, stored only in the tablet's localStorage `S.gemini`). `askAI()` calls Gemini `gemini-flash-latest` directly from the browser (no PC needed). Order: Gemini key, else Hermes bridge via sync key, else custom AI helper URL.


## Alarms and reminders
`S.alarms [{t:'HH:MM',label,once}]`, `S.reminders [{ts,label}]`, checked each second (`alarmCheck`). Ringing shows a full-screen overlay with Stop/Snooze buttons, beeps and speaks the label; by voice: wake word + stop / snooze. Commands: set alarm for 6 30 am, wake me at 6, remind me in 10 minutes to X, remind me at 5 pm to X, cancel alarms, what alarms. Synced to the cloud state.

## Installable app (PWA)
`manifest.webmanifest` (fullscreen, landscape), `sw.js` (network first, caches vosk files and icons for offline start), icons 192/512. On the tablet: open the site in Chrome, menu > Install app (Add to Home screen), then launch from the home screen: no browser bars. It is still a web app: it cannot control other Android apps. Whole-tablet control needs a native wrapper (Capacitor/TWA APK) plus an Android AccessibilityService or Tasker/AutoInput bridge, not built yet.

## Session listening, routines, YouTube (latest)
- After the wake word a 40s listening session starts (`startSession`): continuous cloud recognition, timer resets on every command, ends on "bye <wake word>" or timeout (`endSession`). Music volume ducks to 12 during a session (`duck`). Wake detection (Vosk) keeps running while music plays.
- Cards are tappable too: every task, tracker, widget, alarm, routine, saved video and mantra has a red cross (`data-act="d..."`, one delegated click handler), tasks/trackers toggle on tap, results/mantras/saved play on tap.
- Routines `S.routines [{name,t,steps:[command text],fired}]`: fire at time via `alarmCheck`, each step runs through `handle()` 1.8s apart. Voice: create routine night at 9 pm, add step play mantra to routine night, run/delete routine.
- YouTube stays inside the app: `searchYT` uses the keyless Piped API (https://api.piped.private.coffee, CORS ok; other Piped/Invidious hosts failed CORS) and plays through the IFrame player. `nowPlaying` is set from `yt.getVideoData()` on state 1, so "save this" (-> `S.saved`) and "add this to mantra list" (-> `S.links` + `S.names`) know what is playing. "open youtube" then the next utterance is the search.
- `initYT` is polled (500ms) because the IFrame API callback can fire before the main script defines it.
- Limits: a web app cannot run when the tablet screen is off, cannot come to the front over other apps, and cannot drive other Android apps. For that, build the native wrapper described under Installable app.

## Google Calendar and Tasks
Browser-only OAuth (Google Identity Services token client, scopes calendar + tasks), no backend. Needs `S.gcid` (OAuth Web client ID, pasted in Settings) and the "Connect Google" button (needs a user tap; the token lives in memory and is refreshed silently when possible). Tasks sync both ways with the default Google Tasks list (`gid` on each task); Calendar card shows today + tomorrow; voice: "what's on my calendar (tomorrow)", "add event dentist tomorrow at 5 pm", "sync google". Setup: console.cloud.google.com -> new project -> enable Calendar API + Tasks API -> OAuth consent screen (External, add Arpit as test user) -> Credentials -> OAuth client ID (Web) with authorized JavaScript origin https://arpit-companion.netlify.app.
Task phrases are matched tolerantly because speech recognition mishears "add task" as "ad task", "at task", "add tasks", "i need to ...", "add X to my task list"; keep that regex wide.

## Own task table and extras
Tasks are a local table (`S.tasks [{id,t,done,due?,gid?}]`) that works with no Google account; Google Tasks only mirrors it when connected. Due dates are parsed from "tomorrow / today / on friday (at 5 pm)". Extras: weather (Open-Meteo, keyless, `set city to X`), daily briefing ("good morning"), timers and focus sessions (reminders), dim/night mode (`S.dim`), streak read-out. How to connect Claude: see CONNECT-CLAUDE.md.

## Sync model (merge, not overwrite) and one-tap key setup
`syncNow` (every 5s): pull `companion_get`, UNION-merge tasks (by title; remote done wins; local deletions are remembered in `S.tomb` so they do not come back) and tracker days, fill empty lists only when nothing is dirty, then push if anything changed, then run the inbox. So a task added by Claude/MCP shows up on the tablet within ~5s and tablet edits are not lost. Top bar shows "Synced hh:mm", "Sync offline" or "add sync key". The key can be set once by opening `https://arpit-companion.netlify.app/#key=<GALAXY_API_KEY>` on the tablet (stored, then removed from the address bar). Verified end to end: REST/MCP `companion_task_add` -> visible on the app; `companion_command` "create counter" -> widget created.
`S.brain`: 'auto' (default) answers open questions hands free through the Gemini key / bridge, and only hands off to the Claude app if neither is set; 'claude' always hands off.

## Full control from Claude (`companion_apply`)
Claude edits anything via MCP tool `companion_apply {ops:[{op,key,...}]}` (queued in the inbox as `ops:<json>`, applied by `applyOps()` in index.html within ~5s). keys: tasks, alarms, reminders, routines, widgets, saved, links, trackers, wake, ntime, vol. ops: add(item), remove(match), update(match,changes), set(value). Removed tasks go to `S.tomb` so the merge sync does not resurrect them. Tool lives in learning-galaxy `scripts/galaxy-tools.mjs`, exposed on `/api/mcp-companion` via `COMPANION_TOOLS`. Existing Claude connectors must refresh/reconnect to see the new tool.

## Voice update (fuzzy wake, on-device commands, offline mode)
- Wake: `wakePos/wmatch` = alias list + consonant-skeleton fuzzy match (jarvis ~ service, travis, harvest, jarvish...). `stripWake` removes it from the start of the utterance.
- On-device engine: ONE always-on Vosk recognizer. Partial wake result starts the session; final results during a session go to `onSessionText` (no cloud SpeechRecognition any more in device mode, so audio never leaves the tablet).
- End a session by saying bye / goodbye / good night / see you / stop listening / that's all (no wake word needed). Ending is silent (TTS cancelled, no "Goodbye"); late AI answers after the session ended are shown, not spoken.
- `S.offline`: voice "go offline" / "go online". Offline blocks sync (so Claude control pauses), Gemini/bridge, Wikipedia, quotes, weather. YouTube still works.

## No AI brain (current)
Gemini, the Hermes bridge and the AI helper URL were removed (`askAI` is gone). Every answer comes from the app's own data (tasks, alarms, widgets, trackers, routines...) or explicit commands. Unmatched speech says "I did not get that" with a hint. Wikipedia only for "tell me about / who is / wikipedia X". Only "ask Claude ..." hands off to the Claude app.

## Indian English model
`vosk/model-en-in.tar.gz` (small en-in, ~36 MB, community copy from Hugging Face ytchg/vosk-indian-english, official alphacephei.com host did not resolve here) is loaded first by `startDevice`; if it fails to load the US model `vosk/model.tar.gz` is used. Not verified in a real browser with speech yet. The wake alias list and `FIXES` were tuned for the US model; check "Heard:" output and retune.

Update: Google listening (S.stt='google') is the default; the wake word answers "Yes boss".

## Ask Claude route
`handoffClaude(q)` writes `S.ask={id,q,ts}`, which is pushed in `cloudState()`. The Jarvis artifact (a Claude page on the same tablet) polls `companion_get`, answers with Claude, and sends `companion_command` 'say ...'. The tablet clears `S.ask` when a say arrives, or after 120 s. Fallback to the Claude app when there is no sync key, offline mode is on, or `S.askMode==='app'`.

## Full screen video
Voice: "full screen" / "theater mode" / "make it bigger" (CSS theater mode on #player plus best-effort real fullscreen); "exit full screen" / "small screen" or the X button to leave; "watch <name>" = search, play, go full screen. Limit: a web app cannot run with the screen off or in the background; keep it in the foreground (split view or pop-up).

## Two-app setup (ears + player here, face + brain in the Jarvis artifact)
Wake word (Vosk) -> session starts -> any playing YouTube video is PAUSED (`duck(true)`, remembered in `ytWas`) -> command heard by Google STT -> built-in commands run locally (youtube, mantra, tasks...), anything unmatched is written to `S.ask` (via `handoffClaude`) for the Jarvis artifact, which answers with Claude and sends `say ...` / tablet commands back. When the session ends the paused video resumes automatically unless a new video started or you said stop. The session is kept alive while `S.ask` is pending. Limits: the artifact cannot be started or brought to the front by the tablet (dictation needs a tap), so keep it open next to Companion (split view / pop-up).

## Claude hears everything (artifact dictation)
When the Jarvis artifact is open in Chrome and its dictation is on (tap "Start listening" once; it sends a heartbeat `S.hb` every 15 s), `claudeAlive()` is true: on wake the tablet only pauses media, says "Yes boss" and writes `S.listen={id,ts}`; it does NOT run its own STT (no Vosk commands, no Google). The artifact hears every phrase, answers with Claude + tools and sends `say ...` / tablet commands back; "end session" in the inbox ends the session. Session is extended by each inbox message and synced every 1.5 s while active. If the artifact is not listening (no heartbeat for 60 s) the tablet falls back to Google STT.

## Tap-free cloud mode (current default)
`S.v3` migration sets engine=cloud: one continuous Chrome SpeechRecognition (en-IN) hears wake word (fuzzy `wakeIn`) and commands; wake -> `startSession`, finals go to `onSessionText`; no Vosk download. The app auto-starts on load after the first "Tap to wake" (`comp_auto`). For fully tap-free launches set Chrome site settings for arpit-companion.netlify.app: Microphone Allow, Sound/Autoplay Allow.

## Claude-only control (current)
The tablet no longer listens: no mic, no wake word, no STT. The user talks to the Claude app (voice) which has the Galaxy/Companion connector and controls this page with `companion_command` (same text as spoken commands: watch X, play X, full screen, exit full screen, pause, resume, stop, next, volume 30, set alarm for 6 30 am, add task X, say <text>) and `companion_apply` / task tools. Sync polls every 2 s. Keep Chrome open, screen on, Sound allowed, so autoplay works.

## Remote app (remote.html)
Separate page on the same site: https://arpit-companion.netlify.app/remote.html (own manifest `remote.webmanifest`, installable). Opens and starts listening at once (Chrome SpeechRecognition en-IN, auto-restart, no wake word), sends every phrase to the tablet through MCP/REST `companion_command`, plus buttons for the player, task list (`companion_get`/`companion_task_done`/`companion_task_add`) and habits (`companion_tracker_mark`). Key: first open as remote.html#key=<GALAXY_API_KEY>, or it reuses the key the Companion saved in localStorage on the same origin.
Bug note: never write regexes with the two characters backslash-b through a non-raw python string in edit scripts: they turn into a backspace byte (0x08) and silently break the regex (full screen was broken by this).

## Mantra schedule + real time (latest)
`S.msch [{t:"HH:MM",on}]` fires in `alarmCheck` -> `mantraTime()` (stop everything, exit full screen, play mantra, theater mode). Voice/MCP: `mantra schedule add 06:00`, `remove`, `on/off`, `clear`, `list`, `mantra now`; `companion_apply` key `msch`. Remote page has a card for it. Commands arrive via `companion_wait` (server long poll ~7s, returns the instant a command is queued; falls back to `companion_inbox` polling on 404). State sync every 4s.
