# Second Brain — Obsidian plugin

Capture notes into a chosen day's log and review ranges in a week/month activity map via the Claude / OpenAI API. Mobile-first.

This is the PWA-equivalent surface for the [2nd-brain](https://github.com/jmoraispk/2nd-brain) framework — same daily loop, running inside Obsidian on your phone.

<p align="center">
  <img src="docs/mobile-dashboard.png" width="340" alt="Second Brain in dark mode showing daily capture counts for June and a note drafted for June 26">
  <br>
  <em>Month view on an emulated phone with sample data.</em>
</p>

## Vault structure

The plugin organizes the vault into two authoring zones plus the PARA tier. The AI side mirrors the human side — same hierarchy, same anchors — so the two streams stay legible side-by-side.

| 🧑 Me/ (you write)                       | 🤖 AI/ (AI writes)                              | Cadence            |
| --------------------------------------- | ----------------------------------------------- | ------------------ |
| `Logs/{Y}/Q{q}/W{ww}/<date>.md`         | `Reviews/Daily/{Y}/Q{q}/W{ww}/<date>.md`        | daily              |
| `Reviews/Daily/{Y}/Q{q}/W{ww}/<date>.md`| `Plans/Daily/<tomorrow>.md`                     | daily              |
| `Reviews/Weekly/{Y}-W{ww}.md`           | `Reviews/Weekly/{Y}-W{ww}.md`                   | weekly             |
| `Reviews/Monthly/{Y}-{mm}.md`           | `Reviews/Monthly/{Y}-{mm}.md`                   | monthly            |
| `Reviews/Quarterly/{Y}-Q{q}.md`         | `Reviews/Quarterly/{Y}-Q{q}.md`                 | quarterly          |
| `Reviews/Yearly/{Y}.md`                 | `Reviews/Yearly/{Y}.md`                         | yearly             |
| `Activity/Daytrace/Evidence/{Y}/Q{q}/W{ww}/<date>.json` | `Activity/Daytrace/Summaries/{Y}/Q{q}/W{ww}/<date>.md` | on demand (desktop) |
| `Reviews/Qs-Year/<NN>-<slug>.md`        | _(no mirror — pure reflection)_                 | weekly rotation    |
| `Reviews/Qs-Decade/<NN>-<slug>.md`      | _(no mirror — pure reflection)_                 | monthly rotation   |

Alongside Me / AI sit the PARA folders (knowledge organized by topic, not by author):

```
1. 🎯 Projects/     time-bounded outcomes
2. 🌳 Areas/        ongoing standards to maintain
3. 📚 Resources/    topical reference material
4. 🗄️ Archives/    inactive
```

**Write-scope rule:** the AI never writes to `🧑 Me/`, PARA, or any other zone — only `🤖 AI/`. A shared PreToolUse guard in the [framework repo](https://github.com/jmoraispk/2nd-brain) enforces this for coding agents — Claude Code (`.claude/`) and Cursor (`.cursor/hooks.json`); the plugin itself only writes to its configured output paths.

## The daily loop

The default Simplified dashboard puts the whole loop on one screen:

The calendar appears first and starts in **Week** mode whenever the plugin restarts or updates. The single box below it has a **Capture / Review** toggle on the left and its date title on the right of the same header row. Click the toggle to switch modes, or hold it to choose from the menu. Switching preserves both draft texts and any generated review.

1. In **Capture** mode, tap a calendar day, then capture a plain note → appends `[HH:MM] ...` to the underlined day's log (today by default). Hold a day for half a second to move the underline from either mode while preserving your review range. On a laptop, hold the mouse/trackpad click; keyboard users can focus a day and press Shift+Enter. Double-click or double-tap a day to select it for both Capture and Review. The heading shows the capture date, so an after-midnight note can still go to yesterday.
2. On desktop, select one or more dates and press the compact **Activity** button beside **Review** to probe ActivityWatch for that range. Each date gets one evidence file under `🧑 Me/Activity/Daytrace/Evidence/` and one validated summary under `🤖 AI/Activity/Daytrace/Summaries/`. Fresh evidence is always saved; the AI summary is generated only when missing or when the evidence size differs by more than 5% from its generation baseline. Successful runs leave the Capture draft untouched; if AI summarization fails, the deterministic fallback is placed in Capture for editing.
3. Use the **Week/Month** toggle on the left of the date heading to change the activity map; the **Captures/Words** toggle stays on the right. Arrows move one week or month. Weeks run Monday–Sunday, including days across month and year boundaries.
4. Switch to **Review**, select a date range in the visible week or month, and press **Review**. The highlight and Review heading show the review range; they do not move the underlined capture day. Saved Activity summaries join the model context, Activity-only dates are supported, and an exact copy of each saved workstream table is appended under `## Activity`.
5. Read the AI summary inline and save your own reflection without leaving the dashboard.
6. Use the phone button beside **Capture** or **Save reflection** to talk through either draft. A Capture call uses the underlined day's context and returns its draft to that same date even if midnight passes during the call. The call result returns to the text box for editing; it is never saved automatically.
7. Press the book icon beside Settings—or open Settings → Second Brain → **History**—to see refreshed metadata-only cost totals and per-interaction details. Vapi charges become exact after desktop reconciliation; OpenAI and Anthropic amounts are token-based estimates.

Range summaries live at `🤖 AI/Reviews/Custom/<start>--<end>.md`; reflections remain separate under `🧑 Me/Reviews/Custom/`. Settings → Second Brain → Interface can restore the Complete dashboard with Habits, Projects, Review, Think, proposals, and TODOs.

### Voice setup

Voice calls use Vapi's WebRTC SDK directly inside Obsidian—no Twilio or public vault endpoint.

1. Put a Vapi private key in the desktop `VAPI_PRIVATE_KEY` environment variable and fully restart Obsidian so it inherits the value. Run `node scripts/provision-vapi-assistant.mjs` once to create or update the dedicated Capture + Review assistant and print its assistant ID. The plugin also uses this environment variable on desktop to reconcile exact Vapi call charges; it is never saved in plugin settings or the vault.
2. In Vapi → API Keys, create a **public** key restricted to that assistant. Allow `http://localhost` for Obsidian on Android, `capacitor://localhost` for iOS, and `app://obsidian.md` for desktop as needed.
3. Paste the public key and assistant ID into Settings → Second Brain → Voice (Vapi), and enter **Your name**. Talkativeness and both call prompts are editable there. The agent addresses you by name occasionally and responds with warmth and patient curiosity.

Calls receive your current draft, compact **Voice Memory**, and the exact previous ISO week's review if it exists. Review calls also receive the displayed review. Raw historical daily logs and project/goal files are not loaded for calls. Total draft/context is capped at 12,000 characters; long reviews and drafts are excerpted while preserving space for memory.

After hang-up, the speech-recognition transcript of **both** speakers returns directly to Capture or Your reflection, appended to any existing text. It has a call header and **João said / Agent said** labels (using your configured name). No model summarizes or rewrites it. An unfinished last user turn is retained verbatim and labelled as still being transcribed. Review, edit, and press **Capture** or **Save reflection** to save; closing/cancelling the call leaves the original draft unchanged. Speech recognition may still mishear words.

With **Voice memory** enabled (default when a Vapi assistant is configured), successful Capture and Save reflection actions update `🤖 AI/Voice Memory.md` in the background using your configured text provider and Ask model route. Only user statements become evidence; agent questions and suggestions are excluded, including when generating subsequent reviews. Ongoing threads record explicitly mentioned goals/projects/decisions and their last-confirmed dates; recent updates cover the past seven calendar days. The file is capped at 6,000 characters and editable through **View voice memory**. Memory starts from your next saved capture/reflection; there is no automatic import of old logs. Failed memory updates leave both the saved entry and previous memory intact.

Weekly: **Week's Review** rolls up the seven daily logs and threads in the current Kepano yearly question. Monthly threads in the current Kepano decade question.

## Cache-busting (v0.7.2+)

Every AI-generated file carries a small `sb-*` frontmatter block recording the plugin version, command id, provider, model, timestamp, and a per-input fingerprint (path + size + SHA-1). On re-run:

- **Inputs unchanged** → no API call, the existing file opens (Notice: `✅ inputs unchanged`).
- **Inputs changed** → regenerate, with a Notice naming *what* drifted (`🔄 regenerated — Logs/2026-05-15.md (+412 bytes), model changed`).

The fingerprint also invalidates on plugin version bump so prompt edits take effect.

## Custom commands (v0.2.0+)

Settings → Second Brain → **Commands** lets you edit any built-in (label / input / output path / prompt) or add your own. Built-ins can be reset; custom commands can be deleted. Provider-agnostic — the same command works against OpenAI or Anthropic.

A command consists of:
- **Label** — button text.
- **Input** — `today's log`, `yesterday's log`, `today's review`, `this week's logs`, `all logs`, anchor-driven variants, etc.
- **Output path** — templated with `{YYYY-MM-DD}`, `{TOMORROW}`, `{ISO_YEAR}`, `{Q}`, `{WW}`, `{REVIEWS_TEMPLATE}` (= settings' daily-review template).
- **System prompt** — instructions for the LLM.

## Install (mobile, recommended)

Use [BRAT](https://github.com/TfTHacker/obsidian42-brat) — Obsidian's standard way to install plugins from GitHub releases, with auto-update on new tags. iOS + Android.

1. Settings → Community plugins → Browse → install **BRAT**, enable it.
2. Settings → BRAT → Add Beta plugin → paste `https://github.com/jmoraispk/2nd-brain-plugin`.
3. Settings → Community plugins → Installed → enable **Second Brain**.
4. Settings → Second Brain → paste your Anthropic or OpenAI API key.

## Install (desktop, manual)

```bash
git clone <this repo> 2nd-brain-plugin
cd 2nd-brain-plugin
npm install
npm run build
mkdir -p "<vault>/.obsidian/plugins/obsidian-second-brain"
cp manifest.json main.js styles.css "<vault>/.obsidian/plugins/obsidian-second-brain/"
```

Then Settings → Community plugins → Installed → enable **Second Brain**.

### Dev loop

```bash
# Symlink the repo into your vault's plugins folder, then:
npm run dev    # esbuild watch — rebuilds main.js in place
```

Reload Obsidian (Cmd/Ctrl-R) after each rebuild.

## Settings

| Setting                          | Default                                                                | Notes                                                          |
| -------------------------------- | ---------------------------------------------------------------------- | -------------------------------------------------------------- |
| Dashboard mode                   | `simplified`                                                           | Switch to `complete` to restore every advanced panel.           |
| Provider                         | `openai`                                                               | `openai` or `anthropic`. Switching preserves both keys.        |
| OpenAI / Anthropic API key       | _empty_                                                                | Sent only to the provider's API.                               |
| Model                            | `gpt-5` / `claude-opus-4-7`                                            | Dropdown of curated models; custom ids also accepted.          |
| Logs folder                      | `🧑 Me/Logs`                                                           | Recursively searched for `<today>.md`.                         |
| Daily log path template          | `🧑 Me/Logs/{ISO_YEAR}/Q{Q}/W{WW}/{YYYY-MM-DD}.md`                     | Used when today's file doesn't exist yet.                      |
| Daily review path template       | `🤖 AI/Reviews/Daily/{ISO_YEAR}/Q{Q}/W{WW}/{YYYY-MM-DD}.md`            | Where Today's Review writes. Cache-busted on re-run.           |
| Vapi public key / assistant ID   | _empty_                                                                | Client-safe credentials for in-plugin internet calls.          |
| Voice talkativeness              | `5`                                                                    | Tunable from 1 (quiet) to 10 (active).                          |
| History                          | _metadata only_                                                        | Exact Vapi costs on desktop; token-based LLM estimates.         |

## Privacy / costs

- **BYOK.** Text generation goes to the configured Anthropic or OpenAI API. Voice calls additionally use Vapi and its WebRTC transport only when you press a phone button.
- Daily-log content is sent to the configured provider when you press a review command. A voice call sends your name, draft, compact Voice Memory, previous-week review if available, and the selected review for Review calls to Vapi.
- With Voice memory enabled and a Vapi assistant configured, saved captures/reflections send their user statements plus existing compact memory to the configured text provider. Each update appears as **Voice memory update** in History. Turning the setting off stops updates and excludes the memory file from calls.
- ActivityWatch stays local. Pressing **Activity** sends only DayTrace's minimized, sanitized episode evidence to the configured provider; OpenAI activity-summary requests explicitly set `store: false`. If the model step fails, the local deterministic evidence remains available and is placed in Capture as a fallback.
- Usage History stores only timestamps, action labels, provider/model names, token counts, call duration, status, and costs. It never stores prompts, captures, reviews, transcripts, generated text, raw provider responses, or API keys.
- Vapi reports authoritative per-call USD charges, which History reconciles on desktop through `VAPI_PRIVATE_KEY`. Calls made or viewed on mobile remain pending until desktop Obsidian runs a refresh. OpenAI and Anthropic expose per-request token counts rather than an authoritative request charge, so their dollar amounts are estimates using the versioned pricing table shown by the plugin.
- All vault writes happen client-side via Obsidian's normal API.

## Required Obsidian plugins (v0.8+)

The plugin auto-creates the vault structure on first launch. For habit
heatmaps you also need two community plugins:

| Plugin | Why |
| --- | --- |
| **BRAT** | installs and auto-updates this plugin from GitHub releases |
| **Second Brain** (via BRAT) | this plugin |
| **Heatmap Calendar** | renders per-habit yearly heatmaps in any markdown note |
| **Dataview** | data-source plumbing the Heatmap Calendar plugin reads |

Settings → Community plugins → Browse → install each of the above. Then
enable them under Installed.

## Wheel of Life areas

First launch creates the canonical areas layout (Ali Abdaal's Wheel of
Life — 3 macro × 3 sub):

```
2. 🌳 Areas/
  Health/       Body · Mind · Soul
  Relationships/ Romance · Family · Friends
  Work/         Mission · Money · Growth
```

These are fixed by design — see the [structure-is-the-flexible-part](https://github.com/jmoraispk/2nd-brain/blob/main/blog/2026-05-17-structure-is-the-flexible-part.md)
blog post for the philosophy. Habits link to areas via the `area`
frontmatter field.

## Release log

- v0.20.5 — **Mobile preview.** Added a phone screenshot of the activity calendar and Capture panel to the README.
- v0.20.4 — **Compact Capture + date-icon clearance.** Capture's text area starts at three rows with a 96px minimum instead of five rows with a 126px minimum. Review date text has left-side clearance for Obsidian's left-positioned calendar icon, including on Android. Review fields stay side by side, Review sizing stays compact, and the top calendar is unchanged.
- v0.20.3 — **Revert phone layout changes.** Restores the v0.20.1 calendar arrangement, Review date layout, and original Capture/Review sizing by reverting v0.20.2. No further layout changes are included.
- v0.20.2 — **Phone calendar and panel spacing (reverted in v0.20.3).** Moved phone calendar arrows beside the title with toggles below, stacked Review date inputs, and added a shared minimum panel height.
- v0.20.1 — **One-line mode header + Review layout fixes.** The Capture/Review control sits on the left with the selected date or range title on the right. Inactive panels stay hidden even under theme display overrides, and native Review date inputs can shrink within narrow columns without overlapping. The desktop-only Activity button remains available beside Review.
- v0.20.0 — **Calendar first + combined Capture/Review box.** The calendar moves to the top and starts in Week mode after restart or update. A compact Capture/Review switch below it shares one card while preserving each mode's draft and the generated review. Calendar taps select a single capture day in Capture mode or a review range in Review mode; long-press and double-tap shortcuts remain available.
- v0.19.4 — **Refresh captures for today.** Clicking the simplified dashboard's Refresh button resets the capture day to the current local date, including after midnight. Existing notes, unsaved draft text, the visible calendar period, and the selected Review range are preserved. The next capture saves to today; to backdate that draft, select the earlier capture day again before saving.
- v0.19.3 — **Calendar number alignment.** Moves the date and activity count down slightly and tightens their gap from 6px to 4px while preserving the capture-day underline.
- v0.19.2 — **Cleaner calendar spacing.** Removes the helper sentence below the calendar controls and adds space between each date and its capture/word count, keeping the capture-day underline closer to the date and clear of the count below.
- v0.19.1 — **Personal, caring voice calls with memory and verbatim transcripts.** Voice settings add Your name and compact editable Voice Memory. Calls use explicit saved goals/projects/threads, seven days of updates, and only the exact previous week's review when present; Review calls also receive the current review. Successful saves update memory in the background with tracked provider costs, preserving saved text and existing memory on failure. Hang-up appends both speakers' unchanged transcript to the draft with a call header and name/agent labels. Subsequent summaries and memory use only the user's statements. Draft/context limits reserve space for memory; desktop and mobile keep the microphone-first call setup and selected capture date.

- v0.19.0 — **Shared capture calendar + Week/Month view.** A left-side Week/Month toggle matches the right-side Captures/Words control, with Monday–Sunday weeks and cross-month/year reviews. The underlined day controls typed and audio Capture; highlighted ranges control Review independently. Hold a day to move Capture, double-click/double-tap to select one day for both, or use Shift+Enter for keyboard capture selection. Section headings show the destination dates, audio drafts retain their call's day across midnight, and calendar redraws preserve the live cells until vault reads finish so double taps remain available.
- v0.18.4 — **Capture shortcut before Obsidian interception.** Desktop `Ctrl+Enter` now uses one plugin-lifecycle window capture listener, so the focused simplified Capture box submits before Obsidian's document-level keyboard routing can consume the event. Empty or unfocused boxes remain untouched, plain Enter remains a new line, and mobile registers no listener.
- v0.18.3 — **Reliable desktop Capture shortcut.** `Ctrl+Enter` now routes through Obsidian's desktop hotkey system when the simplified Capture box is focused, reusing the normal Capture button path while plain Enter continues to insert a new line.
- v0.18.2 — **Selected-range Activity fetching.** The compact Activity button moves from Capture to Review and processes every selected date sequentially with per-day progress and failure isolation. Each date keeps one raw evidence file and one AI summary; current evidence is always refreshed, while AI runs are skipped unless the summary is missing or evidence size changed by more than 5% from the summary's recorded baseline. Activity-only ranges remain reviewable, and multi-day Reviews continue appending each exact DayTrace table under its date.
- v0.18.1 — **Activity-aware Review + quick History.** Both dashboard modes now include a compact book shortcut that opens, scrolls to, and refreshes Settings → History. Successful DayTrace runs save Human evidence and the AI summary without changing the Capture draft; selected-date Reviews accept Activity-only dates, include saved summaries as source context, fingerprint them for cache invalidation, and append verbatim workstream tables under `## Activity`. OpenAI's Test Connection now uses `max_completion_tokens`, fixing GPT-5 validation errors.
- v0.18.0 — **Conversational voice + private cost History.** Capture and Review calls now stay on specific threads, ask one direct question at a time, and remain tunable at talkativeness 5; Capture context is capped at 12,000 characters while preserving the current draft and newest log text. Settings → History stores metadata only, groups multi-call actions (including Ask, Activity, and voice synthesis), estimates OpenAI/Anthropic costs from exact token counts and versioned rates, and reconciles exact Vapi charges on desktop through the local `VAPI_PRIVATE_KEY`. Mobile calls remain clearly pending until desktop sync.
- v0.17.1 — **Compact Activity progress control.** Activity now uses the same 44px square footprint as the call button, displays an activity icon at rest and a spinning loader for the full run, while the persistent progress notice reports every ActivityWatch, processing, and AI stage with elapsed time and item counts.
- v0.17.0 — **DayTrace activity capture.** Desktop Capture now has an **Activity** button that reads today's local ActivityWatch watchers through the browser-compatible `@jmoraispk/daytrace` core, saves sanitized deterministic evidence under `🧑 Me/Activity/Daytrace/Evidence/`, saves validated AI workstream Markdown under `🤖 AI/Activity/Daytrace/Summaries/`, and places the resulting table in the editable Capture box without overwriting an existing draft. OpenAI and Anthropic both use structured JSON output; OpenAI requests opt out of storage. Mobile remains compatible for reading synced artifacts while activity fetching stays desktop-only.
- v0.16.14 — **Voice deployment refresh.** Republishes the mobile Capture + Review call buttons as the newest plugin release so phone updaters receive the voice interface immediately.
- v0.16.13 — **File paths restored in open notices.** Successful file notifications retain the full vault path and finish with `· Open file`, preserving context while keeping the target one click away.
- v0.16.12 — **Mobile Capture + Review calls.** Compact phone buttons beside Capture and Save reflection start a Vapi internet call on desktop or Obsidian Mobile. The agent has editable Capture/Review prompts and a 1–10 talkativeness control. Hang-up synthesizes only the user's spoken words into the visible editable box; nothing auto-saves. Vapi's browser dependencies are fully bundled for mobile, microphone permission is requested from the initiating tap, CSP-safe Daily settings are enabled, and staged connection failures are logged.
- v0.16.11 — **Open created files from notifications.** Successful capture, interview, project, goal, habit, saved-review, and generated-review notices now end with a clickable `· Open file` action that opens the exact vault file.
- v0.16.10 — **Visible installed version.** Settings now ends with a quiet footer that reads the running plugin version from its manifest, making update status easy to confirm.
- v0.16.9 — **Tap-to-cycle activity metric.** The centered Captures / Words control advances on a short click or tap; holding it opens the full metric menu.
- v0.16.8 — **Full-width simplified actions.** Capture, Review, and Save reflection now span their card width on laptop as well as mobile while retaining the compact 44px action height.
- v0.16.7 — **Consistent compact actions.** Review now has the same 44px height as Capture despite Obsidian's generic button styling, the reflection action reads `Save reflection`, and the full month label has a little horizontal breathing room.
- v0.16.6 — **Editable simplified review prompt.** Settings → Prompts shows the exact system prompt used by the simplified Review button, supports live editing and reset to the built-in default, and invalidates cached reviews whenever the prompt changes.
- v0.16.5 — **Matching Capture and Review actions.** The simplified dashboard's Review button now matches Capture's responsive dimensions and uses the shorter `Review` label.
- v0.16.4 — **Full month label + explicit bottom gap.** Calendar navigation now reads `‹ August 2026 ›`; the Captures / Words selector uses a 15px font in a compact 90px box. Simplified mode ends with a real 150px mobile spacer after Review so fixed Obsidian navigation cannot cover the panel.
- v0.16.3 — **Calendar header alignment.** The month navigation is grouped as `‹ Aug ’26 ›`, with the Captures / Words selector moved outside the arrows. The selector is slightly narrower with a 1px larger font.
- v0.16.2 — **Facts-first reviews + mobile clearance.** Simplified Capture and Review headings are centered. Mobile keeps a real 150px bottom safe area instead of accidentally resetting it to 12px, so Obsidian/browser navigation no longer covers the final action. Range reviews now output only factual bullets for Key progress, Main lessons, Unique events that mattered, and optional evidence-based Health statistics.
- v0.16.1 — **Compact activity calendar.** Capture and calendar helper copy is removed to save vertical space. The month header is now one line with small arrows, an abbreviated date (`Aug ’26`), and the Captures / Words selector. Daily frequency uses a broader six-level color scale.
- v0.16.0 — **Simplified Capture + Review dashboard.** The new default interface removes proposals, TODOs, interviews, and navigation tabs from the daily surface. Capture is now a plain inline note box. A strict one-month calendar shows daily capture or word counts, supports two-click date-range selection, and runs a cached range summary inline beside an append-only personal reflection. The previous Habits / Projects / Review / Think interface remains available as **Complete** mode in Settings.
- v0.15.1 — **🐛 Mobile load fix.** v0.15.0 imported the Vapi voice SDK at startup, which crashed the **whole plugin on mobile** (the SDK touches desktop-only globals). The SDK now loads **lazily**, only when you start a voice call on desktop, and voice interview is explicitly **desktop-only** with a friendly note on mobile. Everything else works on the phone again.
- v0.15.0 — **📞 Voice interview (Vapi).** Talk to the agent **out loud** about your day. Capture → **📞 Voice interview** starts a real WebRTC voice call (via [Vapi](https://vapi.ai)) to your assistant, injecting today's log as context; you get a **live transcript + call status** on a clean screen, and on hang-up it synthesizes an enriched capture into the day's log — same back-end as the text Interview, just spoken. **BYO Vapi public key + assistant id** in Settings → Voice (Vapi); configure the agent's persona in the Vapi dashboard (add a `{{dayLog}}` placeholder). **Desktop-first** — mobile mic may be unavailable; the text 🎙️ Interview stays as the fallback. (Path 2 of `docs/voice-call.md`, no Twilio/server.)
- v0.14.3 — **Interview moved into Capture.** The 🎙️ Interview action now lives inside the Capture modal (tap Capture → 🎙️ Interview) instead of the Dashboard, keeping the day-header to Capture + Summarize.
- v0.14.2 — **🎙️ Interview me (capture).** New Interview action on the Dashboard: the agent asks about your day **one question at a time** (you type or phone-dictate), then synthesizes the exchange into an enriched capture appended to the day's log — a text/dictation stand-in for the future voice call. ~5 questions, Finish & save anytime. (Path 1 of `docs/voice-call.md`.)
- v0.14.1 — **Lessons ledger.** New **Extract Lessons** command (Think → Tier A) distils durable, generalizable lessons from your recent reviews into a single growing, area-tagged file at `🤖 AI/Lessons/lessons.md` — append-only and **deduped**, so re-running only adds what's new. Each lesson is dated and tagged to a Wheel sub-area. The ledger is indexed by the **Ask** chat, so "what have I learned about focus?" reads it directly. Reviews (not raw logs) are the input — high-signal and cheap.
- v0.14.0 — **Ask your vault (chat).** New **Ask** sub-tab in Think: ask anything about your life ("what have I been avoiding?", "how's exercise trending?", "what did I decide about the plugin?"). It's **structure-aware and efficient** — a cheap planner pass sees a *map* of the vault (zones + a bounded file index, no contents) and picks only the files it needs; a second pass reads just those (capped at 8 files / 60k chars) and answers with **sources** cited. Read-only. Routable via Settings → Task routing → "Ask (chat)".
- v0.13.1 — **Habit suggestion library.** New **💡 Suggestions** button on the Habits tab opens a categorized palette (🏃 Fitness · 🥗 Health · 🧠 Mind · 🧹 Chores · 📉 Reduce · 🚫 Quit · 😀 Mood & Body). Picking a chip opens the AI designer **pre-seeded** with that idea — so it still boosts it (cue, minimum dose, recovery) rather than dropping in a bare habit. Quit chips seed a quit-clock; Mood/Body chips seed those tracking kinds. Closes the HelloHabit enrichment track.
- v0.13.0 — **Increment logging + mood & body-weight types.** Habits now carry a **per-day value** (`🧑 Me/Habits/_values.md`). A habit with a numeric target shows **value/target with +/−** in the Today cell (6/8 cups → tap +); a logged value ≥ target counts as a pass, partial as in-progress, and feeds the count/magnitude heatmaps. Two new tracking kinds: **mood** (tap 1–5 each day) and **body-weight** (a number input). The AI designer can create all of them ("track my mood", "log my weight"). Mood/weight/quit live in the Habits list with their own controls (not the pass/fail heatmaps).
- v0.12.2 — **% on all heatmap views + boosted goal designer.** Completion % now shows on the **Week** and **Year** Stats views too (Month already had it), so every period matches HelloHabit's reports — computed over *scheduled* days. The **Describe a goal** designer now actively *boosts* the goal: it makes the success-criterion crisp and Goodhart-proof, ties it to identity + the user's own why, builds an ordered milestone ladder, names a tiny first step, and asks one sharpening question — instead of just transcribing.
- v0.12.1 — **Goals by message + goal-link in the habit designer.** Goals now have **✨ Describe a goal** — say the outcome ("bench 200 lbs, I'm at 155") and the AI structures it into a goal with success-criterion, measure, target, and ordered milestones (the manual form stays as **+ New (blank)**). All three entities are now message-first: Projects, Habits, Goals. The habit designer also gains a **Goal** picker, so "✨ Design a habit" can link the habit to a goal it feeds at creation time — completing the habit→goal "showing up" loop.
- v0.12.0 — **Quit habits · flexible scheduling · % per period.** Habits can be **quit** type (negative) — instead of a pass/fail tick they show a running **abstinence clock** (Xd Yh Zm) with a **↺ reset** for a relapse; the AI designer detects "quit/stop" intent and sets it up. **Flexible scheduling**: a habit can target **specific weekdays** (`schedule-days: Mon, Wed, Fri`) or **N per week** (`per-week: 3`) — off-days no longer break streaks or count against you. Stats now shows a **completion %** per habit, computed over *scheduled* days only (so a 3×/week habit isn't punished for the other four). Quit habits are excluded from the heatmaps (they live as clocks in the list).
- v0.11.1 — **Plugin detail views.** Clicking a habit or goal now opens a focused in-plugin detail (depth off the main lists). **Habit detail** has Overview / Boost / Stats sub-tabs — Boost surfaces the anatomy (identity · why · cue · environment · reward · recovery · constraints · evidence) that the AI designer wrote; Stats shows the numeric tiles + a 30-day strip. **Goal detail** shows the progress bar, the "showing up" linked-habits (active days/14), and a records timeline with **+ Record** inline. Each has an "Open file ↗" escape hatch.
- v0.11.0 — **Goals as first-class.** A goal is an *outcome*, not a project — a project bundles many goals, a goal can span projects, and a habit can serve many goals (training transfers). New **Goals** sub-tab under Projects, listing **Active** goals (linked to a project) and a collapsible **Someday** group (standalone in `🧑 Me/Goals/`). Progress is **event-derived** from two signals: **showing up** (active days from linked habits, last 14) and **records/milestones** (PRs logged in `## Records` + `## Milestones` checkboxes). **+ New Goal** (name · area · project · success-criterion · measure · target · unit) and **+ Record** (log a PR; a numeric value updates the goal's `current`). Habits gain a `goals:` link. Per the corrected ontology in [`docs/habit-theory.md`](https://github.com/jmoraispk/2nd-brain/blob/main/docs/habit-theory.md).
- v0.10.0 — **AI habit-designer (the keystone).** New **✨ Design a habit** on the Habits tab: say what you want ("exercise more, mornings, I keep skipping it") and the AI applies the habit-design canon (Atomic Habits, Tiny Habits, implementation intentions, Goodhart-proofing) to write a habit that *sticks* — a tiny minimum dose, a concrete cue, an environment tweak, a reward, and a never-miss-twice recovery — into `🧑 Me/Habits/<id>.md`. The habit schema gains the full **anatomy** (identity · why · cue · minimum/target · constraints · evidence · environment · reward · recovery). The AI supports *your* habit and reasons (autonomy) — it never invents habits or moralizes. Foundation: [`docs/habit-theory.md`](https://github.com/jmoraispk/2nd-brain/blob/main/docs/habit-theory.md).
- v0.9.9 — **Projects/Areas visual layer.** Projects get a **`## Milestones`** section (intermediate checkpoints toward Done) in the scaffold + talk-create. A **Progress** box on the Projects list shows a bar per project (milestones cleared, or open-TODO count). The **Areas** (Wheel) sub-tab gains **aliveness** — each slice's brightness scales with recent activity (last 14 days: habit pass-days + project completions), so dormant areas fade and active ones glow. A **Journey** box below the wheel labels each sub-area active / quiet (Nd since activity) / empty. Closes the v0.9.x line.
- v0.9.8 — **Stat dimensions.** The Stats sub-tab gets a measure selector — **Did it** (binary) / **How many** (count) / **How much** (magnitude). Binary keeps the pass/fail colors; count & magnitude switch to a green **intensity** scale (darker = more), normalized to each habit's window max. The **Daily capture** auto-habit is the first multi-measure case: *count* = captures/day, *magnitude* = words/day — same data, two lenses. For other habits, magnitude reads the number the summary extracted ("gym 40min" → 40); count falls back to binary. Works across Week / Month / Year views.
- v0.9.7 — **Manual knobs + reconciliation.** Tick habits by hand: the **Today** cell in the Habits list is now a tap-to-cycle control (pass → fail → clear) that writes a durable manual mark to `🧑 Me/Habits/_manual-marks.md`. Manual marks **win over** the AI summary's habit status and survive re-summarizing. Complete TODOs by hand: each **📌 Pinned TODO** on Home gets a checkbox that moves it to the project's History. **Reconciliation**: when you manually complete or create a TODO the AI also had pending as a proposal (same text + project), that proposal auto-retires so it doesn't double up. Manual TODO creation already shipped in v0.9.3.
- v0.9.6 — **Per-task model orchestration.** New Settings → **Task routing** section. Every task-group (Daily summary · Periodic reviews · Think-deep · Think-light · Project AI · Backfill/Draft-habit) runs on your default model unless you route it elsewhere. Per group: a model dropdown (Default + the full OpenAI/Anthropic catalog) and a **thinking-mode** dropdown (default / off / low / high → OpenAI `reasoning_effort`), with a live **cost-per-run hint** (`gpt-5.5 · ~$0.70/run`) so the speed/cost tradeoff is visible while you choose. Zero-config stays "everything on default"; reset clears all routes. Provider is inferred from the chosen model id.
- v0.9.5 — **Default model → gpt-5.** New installs default to OpenAI `gpt-5` (was `gpt-5-mini`); a one-time migration bumps existing installs still on the old default. ~10× the reasoning for the habit-matching / TODO-extraction prompts at ~$0.25–0.60/mo typical. Per-task model routing + thinking mode is scoped next (v0.9.6).
- v0.9.4 — **Projects via speech.** Projects tab gains **✨ Describe a project** — talk (dictate) freely about a project and the AI structures it into the full schema (Why · Done criteria · Current state · Active TODOs · History) and writes the file, with an area picker. Each project row gets **✏️ AI** — dictate a change ("mark the testbed task done, add a README TODO, note the sync bug is fixed") and the AI proposes a **section-bounded** edit (only Current state / Active TODOs / History — never Why or Done criteria) shown as a preview you Apply or Discard. The blank manual form stays as **+ New (blank)**.
- v0.9.3 — **Summarize/Review split · status updates · manual quick-TODO.** The daily AI output is now a **Summary** (factual digest — captures, habit status, threads, forward items, TODO proposals) with the reflection prompts dropped: reflection is your deliberate act in the Review tab, not part of the summary. Summarize now reads each active project's **Active TODOs** and proposes **completions** too — a `✓ done:` proposal on Home that, on Accept, moves the TODO into the project's History (dated). Capture modal gains a **Note / TODO** toggle: pick TODO + a project to drop a task straight into that project's Active TODOs (no project → a pending proposal you assign later on Home).
- v0.9.2 — **Auto-habits + flat-tag areas + emoji chips.** Two built-in habits ship for everyone, evaluated deterministically from vault state (no LLM): **Daily capture** (did you capture today) and **Weekly review** (did you review this week). Heatmap granularity now follows periodicity — weekly habits render week-blocks, not day cells. Areas + projects are now **flat lists** (`areas:` / `projects:` frontmatter, legacy `area:` still read) — an item can belong to many areas or none, and the Wheel counts membership across all of them. Habits & projects lists show **emoji-on-color area chips** (💪 Body, 🎯 Mission, …) instead of folder words; macro color = green/red/blue, tap a tab's ⓘ for the legend.
- v0.9.1 — **Five-tab restructure (the redesign skeleton).** Tabs are now **Home · Habits · Projects · Review · Think**, each shown as a verb with an ⓘ (Act / Track / Build / Reflect / Discover). The old "Life" tab split into **Habits** (List · Stats) and **Projects** (List · Areas/Wheel). Review reminders moved off Home into the **Review** tab. Home's daily action button now toggles **Summarize ↔ View Summary** — fresh (captures unchanged since last summary) opens the file with no LLM call; stale/missing runs it. North-star plan: `docs/v0.10-redesign.md`. (Auto-habits + emoji-color area chips land next in v0.9.2.)
- v0.9.0 — **Projects + TODO proposals + Dashboard restructure.** Project files get a 5-section schema (`Why · Done criteria · Current state · Active TODOs · History`) plus a `pinned:` frontmatter flag. New `🤖 AI/Proposals/<date>.md` store: each daily review extracts TODOs from your captures via a fenced YAML block, matches them to a project from the active list, and merges them in (deduped, append-only across re-runs). Dashboard drops the old `🎯 Projects` list and `Threads in motion` section; in their place: **⏰ Pending AI proposals** (one row per pending TODO with ✓ Accept / ✕ Delete — Accept writes directly into the target project's Active TODOs section, structurally) and **📌 Pinned project TODOs** (live `- [ ]` checkboxes pulled from any project with `pinned: true`). The plugin owns project-file mutations within named-section walls; Claude Code's guard hook stays strict for direct framework writes.
- v0.8.9 — **v0.8 closer: project-as-folder + area↔project/habit connections.** Projects can now be a single `1. 🎯 Projects/<name>.md` _or_ a folder `<name>/` with a folder note (`<name>/<name>.md`) — supporting files inside the folder are project sub-files, not separate projects. Areas sub-tab now shows live counts: each Wheel slice gets a `· N ·` badge for the number of active habits + projects linked to it, and the legend reads `Body (2) · Mind (0) · Soul (1)` style. Marks the end of the v0.8 line; see [`docs/v0.9-scope.md`](https://github.com/jmoraispk/2nd-brain/blob/main/docs/v0.9-scope.md) for what's coming next.
- v0.8.8 — **Year view + habit dropdown + numeric stats.** Stats picks up a third period option, **Year** (52-week × 7-day grid with month labels), and a **habit dropdown** at the top — pick "All habits" for the existing stacked overview, or pick a single habit to drill in. When drilled in, four numeric tiles appear above the grid: 🔥 Current streak · 🏆 Best streak ever · ✅ Pass count (last 365 days) · 📊 Completion rate (last 365 days). Cell shading distinguishes three gray shades: lighter for future days, darker for past days without logs, plus green/amber/red for pass/uncertain/fail.
- v0.8.7 — **Stats: period toggle + Week view + Today badge.** Stats sub-tab now has a Week / Month switcher and ◀ ▶ arrows that step a period back at a time. **Week view** is a Loop Habit-style calendar grid: rows = Sun-Sat, columns = the last 12 weeks, one grid per habit — patterns like "I never run on Mondays" become visible. **Month view** is the existing 30-day strip (now navigable into the past). **Today badge** at the top: `🎯 N/M habits today` showing how many active habits passed in today's review.
- v0.8.6 — **Streaks folded into Stats.** One fewer sub-tab. Each habit's strip in Stats now shows a 🔥 streak badge to the right of the 30-day grid; the count is the current consecutive run of pass/uncertain days (failing or missing-review breaks it). Removed the standalone Streaks sub-tab.
- v0.8.5 — **Projects sub-tab in Life.** New Projects sub-tab alongside Habits / Areas / Stats / Streaks. Lists active projects with their linked area, status, and dates. **+ New Project** button opens a small modal: name + area picker (the 9 Wheel-of-Life sub-areas). On create, writes `1. 🎯 Projects/<name>.md` with a SMART scaffold (Why · Done criteria · Status · Next steps) + frontmatter linking to the chosen area. This ties projects, habits, and the Wheel together: habits can declare `linked-goal: [[project]]`, and projects declare `area: [[wheel-area]]` — so every habit traces up to an area of life.
- v0.8.4 — **Logs moved out of the topbar.** The 🐛 button is gone — topbar is back to just ↻ and ⚙. Logs live at the bottom of Settings now (Settings → Logs → Open). Failure notices point users there.
- v0.8.3 — **In-plugin error log + modal polish + Wheel fixes.** New 🐛 button in the topbar opens a Logs modal showing every error this session (timestamp, command, message, stack) with Copy-all and Clear. Empties to "🎉 No errors". When a run fails the Notice now points you at the 🐛 button. Topic-input modal (Draft Habit, Trace, Challenge, etc.) rebuilt to match the Capture modal: anchored near the top, single-line title next to X, prompt as a muted label below. Empty submissions are now allowed (was a bug — Draft Habit's prompt literally said "leave empty" but the modal refused). Wheel of Life: legend moved above the wheel, Relationships changed to real reds, Work blues spread further apart, extra bottom margin so Obsidian Mobile's tray stops covering the last slice.
- v0.8.2 — **Life tab + Wheel of Life + Habit backfill + unlimited capture-back.** Habits tab renamed to **Life** with four sub-tabs (Habits / Areas / Stats / Streaks). The **Areas** sub-tab now renders an actual SVG Wheel of Life — three macro segments × three sub-segments each — clickable to navigate into the folder. New **📜 Backfill history** button runs a single LLM pass over all historical logs and writes per-habit pass/uncertain/fail data so streaks + heatmaps reflect real history. Dashboard date arrows no longer cap at yesterday — go back as far as you need. Draft Habit button moved below the table so it stops dominating the page.
- v0.8.1 — **Native habit heatmap + Heatmap Calendar integration + Habits-tab rename.** Native 30-day heatmap strip per habit in the Habits → Stats sub-tab (no plugin dep). Daily review now also writes `🤖 AI/Habit-Data/<id>.md` files containing a `dataviewjs` codeblock that the Heatmap Calendar plugin renders — embed those anywhere for yearly heatmaps. Top-level **Goals** tab renamed to **Habits**. Top-level **Qs** tab folded into Think as a sub-tab (cleans up the top nav). Capture modal now triggers a Dashboard re-render on save so the count updates immediately. **Draft Habit** is now a prominent button at the top of the Habits tab.
- v0.8.0 — **Habits + Dashboard navigation + Wheel of Life.** Habit files at `🧑 Me/Habits/<id>.md` with LogLife boost schema (Define / Why / Plan / Environment / Recover). Daily review now infers per-habit status (✅ pass · ⚠️ uncertain · ❌ fail) from the captures — no `#tags` required. New **Goals** tab (Goals · Stats · Streaks) lists active habits with today's status. Dashboard gets `◀ ▶` arrows to navigate today ↔ yesterday; Capture and This Review act on the displayed day. Plan Tomorrow drops off the Dashboard but stays as a runnable command. `/draft-habit` command boosts a habit (or proposes a new one) using LogLife framing. Wheel-of-Life areas auto-created on first load. Hook simplification (legacy `_AI` zone dropped).
- v0.7.2 — Review metadata frontmatter (cache-busting): re-runs skip the LLM call when inputs + model + plugin version match the last run; otherwise the Notice names what drifted. README rewrite around the Me ↔ AI mirror.
- v0.7.1 — Capture modal X-alignment fix on desktop.
- v0.7.0 — Qs tab: Kepano 40 yearly + 40 decade questions, deterministic weekly/monthly rotation, append-only per-question files, auto-updating status index, Kepano question threaded into weekly + monthly review prompts.
- v0.6.x — Edit/Copy split, user reviews append-only, capture-modal polish, Tier-S/A/B Think commands, Test connection button, model picker dropdown.
- v0.5.x — Three tabs (Dashboard / Review / Think), Tier-S Think commands, AI-writable zone renamed `_AI/` → `🤖 AI/`, PARA folders reordered.
- v0.4.x — Last-period reviews, pending-review banner.
- v0.3.0 — Dashboard view.
- v0.2.0 — User-editable commands, Week's Review, settings auto-migration.
- v0.1.x — Commands abstraction, Plan Tomorrow, Year/Quarter/Week folder layout.
- v0.0.2 — Multi-provider (OpenAI + Anthropic).
