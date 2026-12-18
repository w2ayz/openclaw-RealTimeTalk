## v3.33.8 — 2026-12-17

Ported from the Mac fork's v3.33.8 — adapted (PipeWire names are stable, so
the Mac's index/reinit problem doesn't exist here). **Not yet verified on real
Pi hardware** — compile-checked only.

### Added

- **Revert on unplug.** The audio hotplug watcher remembers the mic/speaker each
  auto-switch replaced; when the auto-switched device is unplugged it goes back
  to that one (A→B→C reverts to B, then A), else the previous first-remaining
  fallback. History is persisted to `~/.config/rtt/av_prev.json` because a mic
  switch restarts the service. A new `Av-hotplug: unplugged …` log line names
  whatever disappeared.

## v3.33.7 — 2026-12-17

### Added

- **Auto-switch mic/speaker to the newest device, Windows-style.** A new
  background thread (`_av_hotplug_watcher`, polling every 3s, independent of
  anyone having `/dashboard` open) now redirects AGC's capture source or the
  PipeWire default sink the moment a genuinely new physical device shows up
  — no manual Calibrate-page click needed. Uses the same device filter the
  Calibrate page's own device table already applies (drops `rtt_agc_*`
  internals, `*.monitor` sources, and anything recognized as the radio
  interface, which `_radio_hotplug_watcher` already owns exclusively).
  A newly-seen device must survive two consecutive polls (~6s) before it's
  switched to, so one flaky enumeration blip can't trigger a restart; if
  more than one new device of the same kind appears in the same tick it's
  left for manual pick instead of guessing. If the device currently in use
  disconnects, the watcher falls back automatically to another connected
  device rather than going silently dead. HDMI audio participates like any
  other device (not special-cased out).
- New `_auto_switch_mic()`/`_auto_switch_speaker()` helpers wrap the same
  underlying calls the manual `/device-set` HTTP handler already uses
  (`_update_agc_capture_source`, `pactl set-default-sink`,
  `_apply_device_cal`), so hotplug-driven and human-driven switches behave
  identically (same calibration restore, same daemon restart for mic
  changes, same dashboard/system log entry).

## v3.33.6 — 2026-12-17

Ported from the Mac fork's v3.8.0 (2026-07-29) — generalizes this fork's own
`radio: bool` mic/radio split, adapted to Pi idioms rather than
cherry-picked: the per-device key is the physical PipeWire source name
(`RAW_MIC_SOURCE`, already kept in sync with whichever hardware is live by
`_apply_agc_profile()`), following this fork's own `_cal_store`
per-sink-name convention for speaker calibration.

### Added

- **Per-device voice profiles.** Owner-only verification now supports an
  enrolled profile for an arbitrary number of input devices instead of
  exactly two (mic, radio) — any USB mic swap gets its own profile, not
  just the mic/radio split. `_verify_speaker` resolves which profile to
  score against from whichever input device is currently active,
  automatically — no manual mode switch needed. Combined store:
  `rtt_voice_profiles.json`, keyed by PipeWire source name.
- `/voice-enroll` now always enrolls/tests against the currently active
  input device (labeled by its friendly name) and lists any other
  already-enrolled devices with a per-device Clear button, instead of the
  old fixed two-card Mic/Radio layout — the page already showed only the
  active card (since v3.17.1), this just generalizes the backend to match.
- Dashboard fail-open banner, the Calibrate page's Voice ID button, and the
  radio-active banner's accept-all warning all name the specific device
  that's missing a profile, rather than a generic or radio-only message.
- `/status` reports `enrolled_devices: [...]` and `current_device` instead
  of the old `enrolled`/`enrolled_radio` booleans.
- One-time migration: the old `rtt_voice_profile.json` (mic) and
  `rtt_voice_profile_radio.json` (radio) files are adopted into the new
  per-device store under their resolved hardware source names, then
  archived as `.migrated` rather than deleted.

## v3.33.5 — 2026-12-16

Version-locked with the Mac fork (the `/widget` page is shared code; this
change is byte-identical to the Mac's).

### Added

- **Widget shows the live transcription while monitoring.** `/widget-state`
  gains `live` (`{text, who}`), the open Monitor turn's partial transcript from
  the same source as the dashboard's live box. The collapsed one-line bar shows
  it in green with the newest words visible (right-anchored, ellipsis clips the
  old start); the expanded view gets a green live box above the log. Once the
  turn lands in the log the text is white again. Previously the bar only showed
  the last finished line.

## v3.33.4 — 2026-12-15

Version-locked with the Mac fork (the `/widget` page is shared code; this
change is byte-identical to the Mac's).

### Fixed

- **Widget text overlapped when the card was short.** The text area was a
  flex column whose rows could shrink below their wrapped text height, so the
  transcript, read-along and system lines printed over each other. Rows now
  keep their natural height and the area scrolls. The read-along box has a
  solid background, wraps to 3 lines, and is pinned (`position:sticky`) at the
  top of the text area, so scrolled text slides under it and is hidden instead
  of overprinted.

## v3.33.3 — 2026-12-15 (Pi-only — no native floating window on this fork)

### Added

- **Dashboard header link to `/widget`.** v3.33.1 ported the `/widget` page
  itself but not the Mac fork's dashboard button — that button toggles a
  native always-on-top Swift window via `widget/rtt-widget-ctl.sh` and a
  LaunchAgent, neither of which exist here. Added a plain link instead
  (opens `/widget` in a new tab, no on/off state to track) next to Calibrate
  and Newest first in the header row.

## v3.33.1 — 2026-12-14

Version-locked with the Mac fork (same changes, adapted to this fork's idioms).
The Mac fork shipped the floating widget in v3.33.0 and a small fix in v3.33.1;
this release brings everything portable over in one step. The native window
(`widget/` Swift app), its LaunchAgent and the dashboard Widget On/Off button
are macOS-only and are not part of this fork.

### Added

- **`/widget` page + `/widget-state` JSON.** A compact status/control page —
  state pill, mic-level bar, latest transcript line, latest system message, live
  read-along sentence, and Wake/Sleep, Monitor, Owner-only, Stop/Continue/
  Replay/Cancel buttons; collapsible to a one-line bar with its own Stop. Open
  it in any browser, or point the Mac fork's always-on-top floating window at
  this Pi: `RTTWidget --url http://<pi-ip>:19000/widget`. State naming is shared
  with the dashboard through the new `_state_name()`. (The agent's log role here
  is `"five"`; `_widget_state` maps it to the widget's agent role.)

### Fixed

- **Stop now also stops the OpenClaw run.** `/interrupt` (dashboard and widget
  Stop) only cancelled the daemon's local waiting task and TTS; the gateway kept
  executing, so a mis-heard command still ran. It now sends `chat.abort` for the
  in-flight voice run(s) (`GatewayClient._voice_runs`, `abort_voice_runs()`),
  per `runId` — meeting helper sessions and other channels' work on the same
  session are left alone. The run set is snapshotted before the local task is
  cancelled, since its cleanup forgets the id. Verified on the Mac fork against
  the live gateway (ack `aborted: true`, run state `aborted`, no further output).
- **Widget never shows an empty agent line.** Empty log entries (they clear the
  "thinking…" counter) are skipped when picking the latest line.

## v3.32.0 — 2026-12-02

Version-locked with the Mac fork (same changes, adapted to its idioms).

### Added

- **Meeting notes survive a closed RTT, a daemon restart or a reboot.** The
  transcript, speaker names, per-segment summaries and the whole-meeting summary
  are autosaved every 5 s (only when something changed) to
  `~/.openclaw/workspace/rtt_meeting_state.json` (mode 0600, atomic write) and
  reloaded at startup; a final save also runs at exit. Only the **New meeting**
  button deletes the file. Previously `MEETING_LOG` lived only in memory, so a
  restart lost the meeting. The turn being spoken at the moment of a crash is the
  only thing not captured. Helpers: `_meeting_state_save` / `_restore` /
  `_delete`, `_meeting_state_saver`.
- **Archived meeting sessions are restored automatically.** OpenClaw archives
  sessions left idle (`session.maintenance.archiveDashboardAfter`, 7 d), after
  which `chat.send` refuses with `Session "..." is archived. Restore it before
  starting new work.` — every Optimize batch then failed instantly. New
  `GatewayClient.ensure_session_active()` (via `sessions.describe` +
  `sessions.patch archived:false`) runs at the start of every Optimize run, and
  before the live punctuation and speaker-name passes (throttled to once per
  `SESSION_CHECK_SECS` = 10 min). A session that doesn't exist yet is left alone.

### Fixed

- **Optimize reported every failure as "timed out".** The dashboard message now
  carries the real reason (the gateway's own message, or "timed out" for a real
  timeout), e.g. `3 part(s) failed: Session "..." is archived...`. The button
  shows ⚠ instead of ✓ when parts failed, and a run where nothing worked is
  reported as failed rather than "Optimized".
- **Optimize could not outlast OpenClaw's agent run limit.** The per-request wait
  `MEETING_OPT_TIMEOUT_S` was 240 s while `agents.defaults.timeoutSeconds` in
  `openclaw.json` was 180 s, so a large chunk of a 2-hour meeting was killed at
  180 s. `MEETING_OPT_TIMEOUT_S` is now 600 s; raise
  `agents.defaults.timeoutSeconds` to match (`openclaw config set
  agents.defaults.timeoutSeconds 600`).

## v3.31.5 — 2026-11-21

### Changed

- **Software Vol is now on a dB scale.** The dashboard position (1–100) maps to
  0 dB … about −40 dB, so each +/− step of 10 is ~4 dB and sounds evenly spaced
  (the old linear steps did almost nothing in the top half and jumped 20 dB at
  the bottom). `_cal_sw_volume` and the saved `sw_vol` stay linear gains, so
  existing calibrations keep their exact loudness — only the displayed
  percentage and the step size changed (linear 0.7 now reads 92%, 0.2 reads 65%).
  Helpers: `_sw_gain_to_pos` / `_sw_pos_to_gain`, `SW_DB_RANGE`.
- **Removed the "Eff" (effective volume) readout** from the status panel and
  speaker-calibration table; a product of percentages is meaningless on a log
  scale. Audio gain is unchanged.

### Fixed

- **/speak readout cut off at the start.** A `replace` stream event arriving
  while a `/speak` readout owned the turn called `StreamingSpeaker.reset()`,
  which armed `_http_interrupt` and stopped the readout that had just begun
  (whole reply parked behind Continue). `reset()` now takes `cut_playback`;
  the `replace` handler passes `False` when `_speak_used_this_turn` is set.

Version-lock bump with the Mac fork (same changes ported, adapted to its idioms).

## v3.31.4 — 2026-11-20

### Added

- **Bare `"<name> sleep"` voice phrase** now puts the agent to sleep, alongside
  `"<name> go to sleep"` (exact match only, like the rest of `SLEEP_PHRASES`).
  Ported to the Mac fork (v3.31.4).

### Fixed

- **Active-state wake false positive.** While already Active, a wake-phrase
  hit returns "Yes, I'm here." and drops the transcript, so the fuzzy
  word-overlap match swallowed ordinary commands like "Echo, clean up the…".
  Active now requires an exact `WAKE_PHRASES` match; the fuzzy pass still
  applies for Silent/Monitoring → Active. (Already present on the Mac fork.)
- **Read-along banner frozen after an agent-call timeout.** The timeout path
  now clears `_live_speech`, so the dashboard no longer sticks on the
  abandoned partial reply. (Already present on the Mac fork.)

### Docs

- CLAUDE.md: `IDLE_SLEEP_MINS` stays at the upstream default of `10` on this
  fork — don't re-apply the old `99999` override on merges.

## v3.30.4 — 2026-11-18

### Changed

- **Calibration page button layout regrouped** — RTT-Config moved onto the
  same row as Voice ID/Headset/Speaker/Auto mode; Radio, Monitor, Playback
  and DTMF buttons (everything radio-related) now sit together in their own
  row below, instead of RTT-Config splitting them from Radio/Monitor; Latency
  test moved onto the Audio Devices toggle row (was its own line under
  Play/Stop/Set-this-level).

### Fixed

- **Play Test could stack multiple overlapping test-audio playbacks.**
  Clicking `/speaker-cal/loop-start` more than once spawned a new playback
  thread each time with no check for one already running, and the shared
  `_headset_cal_loop`/`_headset_cal_proc` flags couldn't safely distinguish
  threads once more than one was alive — confirmed live, 4 rapid clicks left
  4 `aplay` processes running concurrently. Fixed with a generation token
  (`_headset_cal_gen`, bumped on every start/stop): a new loop-start now
  kills whatever's currently playing and invalidates the old thread's loop
  condition before starting fresh, with a compare-and-clear guard on
  `_headset_cal_proc[0]` to avoid a narrow clobbering race between an old
  thread's cleanup and a new thread's process reference. Also ported to the
  Mac fork (v3.30.3), adapted to its `sd.OutputStream`-callback loop instead
  of a subprocess.
- **`rtt_agc_loop` (the Mixed Input/Zoom loopback virtual sink) kept getting
  reset to ~1% volume.** Root cause: `_safe_volume_new_sinks()` and
  `_apply_device_cal()` — RTT's own "unknown device" safety clamp, meant to
  protect ears/speakers from a surprise-loud *real* new speaker — ran
  unconditionally over every sink, including our own internal routing sink,
  which never has (or needs) a calibration entry and so got clamped to the
  minimum-safe 1% on every device-change event (headset/radio connect or
  disconnect, or the loopback sink itself being recreated). Same bug class
  as v3.30.3's loopback-misidentification fix: code iterating "all
  sinks/modules" without excluding the reserved `rtt_agc_*` prefix. Both
  functions now skip any sink name containing `rtt_agc`. Local-tooling-only
  symptom (the loopback sink isn't part of this repo's shipped feature set),
  but the fix is in the daemon itself.
- **Waking directly into Monitoring/Active from Sleeping Mode could leave a
  stale idle clock on the new session**, ported defensively from the Mac
  fork's v3.30.0 fix (same symptom: a long sleep followed by an almost
  immediate re-auto-sleep after waking). Pi's wake paths already reset
  `_last_activity` inline at the trigger point (HTTP `/wake`, `/monitor`,
  DTMF, OWW) and again when the main loop's sleep-wait returns, so no live
  repro of the bug itself was found here — this adds the same reset at the
  exact point Mac's fix targeted (where the new session's restored
  active/monitoring state lands) to close any path not already covered and
  keep the two forks structurally aligned.

## v3.30.3 — 2026-11-17 (Pi-only — no AIOC radio monitor on the Mac fork)

### Fixed

- **Startup loopback-module recovery could mistake an unrelated
  `module-loopback` for the AIOC radio monitor loopback.** `main()`'s
  "recover loopback modules from a previous run" scan adopted *any*
  currently-loaded `module-loopback` whose source still existed, with no
  check that it was actually radio-related — so a user-created loopback
  (e.g. a Mixed Input capture pipeline feeding `rtt_agc_loop`) got
  misidentified as the radio monitor on every daemon restart, even with no
  AIOC interface connected. Symptom: the Calibration page's Monitor button
  showed active/✓ with no radio plugged in, and clicking it to turn off a
  radio feature that didn't exist would actually `pactl unload-module` the
  unrelated loopback, silently breaking it. Fix: the scan now skips any
  loopback whose source contains `rtt_agc` — the same reserved-prefix
  exclusion already used by the radio fallback-sink picker and AGC source
  checks elsewhere in this file (lines ~971/8777), just missing here.

## v3.30.2 — 2026-11-17

### Changed

- **The custom extend/shorten input moved onto the same row as the countdown
  and presets** (was its own line below), ported from Mac v3.30.2.

## v3.30.1 — 2026-11-17

### Added

- **Meeting Notes auto-sleep countdown can now be revised down, not just
  extended**, ported from Mac v3.30.1. A "-10 min" preset sits alongside
  "+5 min"/"+10 min", and a custom `[−] [minutes] [+]` control lets you type
  any number of minutes and push the deadline either direction.
  `/meeting/extend?secs=N` now accepts negative `N` (clamped to ±3600s) and
  logs "Meeting shortened by X min" vs "...extended by X min" accordingly.

## v3.30.0 — 2026-11-17

### Added

- **Meeting Notes panel shows a live auto-sleep countdown with manual extend
  buttons**, ported from Mac v3.30.0. While Monitoring, the dashboard shows
  "⏳ Auto-sleep in MM:SS" (turns amber under 60s) plus "+5 min" / "+10 min"
  buttons. New `/meeting/extend?secs=N` endpoint adds `N` seconds to the
  *current* deadline (not a flat reset), so repeated clicks stack. Uses this
  fork's own idle-clock names (`_last_activity`, `IDLE_SLEEP_MINS*60`) in
  place of Mac's `_last_interaction`/`AUTO_SLEEP_SECS`.
  Mac v3.30.0 also fixed a stale-idle-after-wake bug in `_pending_monitor_wake`
  — **not applicable here**: this fork has no `_pending_monitor_wake`:
  `/monitor`'s sleeping-branch already resets `_last_activity` at the moment
  it arms the wake (see `do_GET`'s `/monitor` handler), before the new
  session even starts, so the stale-clock race Mac had doesn't exist here.

## v3.29.9 — 2026-11-13

### Changed

- **"Call audio" is now "Mixed Input"** (dropdown, tooltip, log lines), in
  lockstep with Mac v3.29.9. Pref file and `/call-audio` endpoints unchanged.
  The Mac-only same-device greying, the 10 s open limit and the BlackHole docs
  (PortAudio/CoreAudio-specific) are not ported; this fork's Mixed Input is
  still untested on a Pi.

## v3.29.8 — 2026-11-13

### Added

- **Log order toggle.** A new header button (`⬇ Newest first` / `⬆ Newest last`)
  flips the dashboard log between newest-on-top and a normal-document order with
  the newest at the bottom. Remembered per browser (`localStorage`); in
  newest-last mode the view follows new lines only while you are already at the
  bottom. The "Main points" block stays on top with its speakers in
  first-to-last order. Ported from Mac v3.29.8.

### Fixed

- **No false "Owner-only… accepting ALL speakers" banner while Monitoring.**
  Owner-only is a Wake-mode gate; Monitoring records everyone and never routes
  to the agent. (Mac v3.29.8 also has a BlackHole-banner suppression and a
  device-switch-while-speaking guard; both are PortAudio-specific and do not
  apply here, since the Pi switches devices via pactl.)

## v3.29.7 — 2026-10-23

### Fixed

- **A false "Hey Jarvis" no longer ends Monitoring.** When a mis-heard wake
  phrase started the confirmation countdown and it ran out, the daemon went to
  sleep and switched Monitoring off mid-meeting. If Monitoring is on and
  someone has spoken in the last 30 s, the false wake is now dropped
  ("False wake ignored — Monitoring continues") and notes carry on. With no
  speech for 30 s the old behaviour (sleep) still applies.

## v3.29.6 — 2026-10-22

### Added

- **Optimize can be postponed or stopped.** While it runs, `⏸ Later` pauses it
  after the request in flight (it resumes by itself once the meeting is idle —
  Monitoring off or 30 s without speech — or on `▶ Resume`), and `⏹ Stop`
  abandons it at once, keeping the corrections and speaker points already made.
- **Speaker main points are grouped at the top of the log**: one block,
  "✨ Main points", in order of appearance (first speaker at the bottom,
  newest-first like the log), instead of rows between the speaker lines.

### Fixed

- **Optimize no longer dies on a long meeting.** A big edit request outlived the
  90 s voice-chat limit and the whole run failed with an empty `TimeoutError`.
  Requests now get 240 s and are smaller (~3,500 chars); a timed-out batch is
  split in half and retried once, a failed whole-meeting summary no longer
  discards the corrections, and failures name their type.
- **Speaker-name review fired constantly** (51 times in one session on phrases
  like "我是"): it now runs only for a speaker with no name yet, at most every
  30 s, and not while Optimize is working.
- **New meeting now clears the meeting lines from the dashboard log** (it only
  cleared the notes), and stops a running Optimize.

## v3.29.5 — 2026-10-22

### Added

- **Call audio: mix a second input with the mic for Muse.** While
  Monitoring, a loopback input (`Call audio` selector in Meeting Notes) is
  mixed with the microphone before the gate/NS chain, so Zoom/Meet/Teams or
  YouTube audio and your own voice reach the transcriber digitally instead of
  through the room. Ported from the Mac fork, where it defaults to BlackHole 2ch (macOS-only
  virtual device, documented in the Mac README/DEPLOYMENT §7.5). On the Pi there
  is no default — pick any input in the dropdown (e.g. a PipeWire monitor
  source if PortAudio lists one); the choice is saved in
  `~/.openclaw/workspace/call_audio_prefs.json`. Untested on a Pi.
- **Optimize progress in the live box**: step, batch, progress bar, counts
  (lines, segments, corrections, speaker points, meeting summary, summary
  language) and example corrections, kept ~25 s after it finishes.
- **Unpunctuated speech is punctuated.** The live box pushes to the log at
  ~3 lines even with no full stops (clause break, else a word boundary), and
  OpenClaw then adds punctuation and sentence breaks to those lines without
  changing any word (words-only check; raw text kept).
- **Sentence re-flow**: an opening fragment that continues the previous line is
  moved onto its end and lower-cased, so lines start at sentence starts.
- Proper English capitalization on every line (sentence starts, "I").

### Changed

- Meeting Notes panel: one-line button row (✨ Optimize · EN · 中文 · 🔎 Names ·
  ⬇ .md · Call audio · New meeting), a short parenthetical beside the title
  instead of the intro paragraph.
- Optimize notes can be pressed again at any time (v3.29.4 behaviour kept).

### Fixed

- `/call-audio` routes were unreachable (registered under `/meeting/`).

## v3.29.4 — 2026-10-22

### Changed

- **Optimize notes can be pressed again at any time.** Each press redoes the
  corrections, segment summaries and whole-meeting summary with the current
  settings, so changing the English / 中文 toggles (or just retrying)
  regenerates the summary instead of answering "Nothing new". Toggling
  changes the button label to "settings changed, press to regenerate".
  Earlier summaries are replaced, not kept alongside.

## v3.29.3 — 2026-10-22

### Added

- **Notes optimizer** (`✨ Optimize notes` in the Meeting Notes panel).
  OpenClaw re-reads the transcript, corrects recognition errors from context
  (originals kept in `entry["orig"]`), and writes a one-sentence main point
  for each speaker segment — a segment ends at a speaker change or a pause
  over 10 s (measured from speech start/end). Summaries show between
  segments in the log in their own font. English / 中文 toggles pick the
  summary language(s); both on = both, both off = as spoken.
- **Whole-meeting summary at the top of the `.md` download**: date, time,
  duration, participants (lines + speaking time), languages, then overview,
  key concepts, key facts, decisions, action items, open questions (written
  by OpenClaw at the end of an Optimize run; chunked + merged for long
  meetings). Download is `.md` only.
- **Agent-assisted speaker naming**: "this is Sarah", "I'm Dr. Lee",
  "我是小王" etc. trigger a review by OpenClaw (own session, tool-free,
  transcript treated as data) that names the speaker label; `🔎 Identify
  names` runs it on demand. Typed names always win.
- Live box shows at most 5 lines; once a turn grows long, its finished
  sentences (`.` `?` `!` `。` `？` `！`) move to the log (as "Speaker …", labelled
  when the turn ends) and the box keeps only the unfinished tail.

### Changed

- A turn that Muse closes mid-sentence no longer becomes its own log line:
  the unfinished tail is carried into the same speaker's next turn (7 s
  limit), so log lines end at full stops.
- Live box hides when Monitoring is off.

## v3.29.2 — 2026-10-22

### Added

- **Auto-naming speakers.** Self-introductions ("my name is Victor",
  "我的名字是Victor", "call me …", "我叫…") rename the speaker label to the
  heard name; a manual rename always wins.
- Live box (`#mtx`) shows only the current turn, prefixed with the speaker
  (`Speaker …` until Muse sends the label at turn end).

### Changed

- **Monitoring never gates or routes.** The owner-voice check is skipped and
  nothing is passed to the agent while Monitoring; any voice is transcribed.
- Live box hides when Monitoring is off.
- Mic-gate calibration is robust: the loudest 20% of blocks are dropped
  before taking 1.5x the max, and a startup gate more than 3x the last good
  one is rejected (last good kept in `rtt_gate_state.json`). Fixes a
  speech-inflated gate (1254) that blanked transcription.
- Logs `Muse turn N closed — speaker events this turn` and the Muse mode on
  connect.

## v3.29.1 — 2026-10-22

### Fixed

- **Meeting notes appeared only after a whole turn ended, several seconds
  late, then up to 3 s more.** Measured against the real Muse API with a
  paced two-voice clip: Muse emits partial (cumulative) text ~0.1-0.3 s
  behind the speech and the turn's `speaker` label ~0.5 s after the last
  word — but the daemon ignored every partial and the dashboard polled every
  3 s, so a 17 s turn showed up ~17-20 s late. Now partials feed a live line
  (`MEETING_LIVE`) and a new `#mtx` transcript box polls
  `/meeting/live?since=N` every 300 ms (finalized lines, the live partial,
  and the speaker-name map so renames apply instantly).
- **Speaker label could attach to the wrong turn.** It was bound to "the
  latest speechStart"; Muse emits `speaker` just before its turn's
  `speechEnd`, and turns may overlap, so a next turn that had already opened
  stole the label. Now bound at `speechEnd` by `turnId`.

### Notes

- Measured, not assumed: Muse itself splits turns and labels speakers
  correctly with no pause between them (A,B,A,B,A on five back-to-back
  clips), and running the same clips through this daemon's gate +
  WebRTC + resample chain did not change the labels. The speaker label
  can't appear mid-sentence — Muse resolves it at the end of the turn — so
  the live line shows text first and the name attaches when the turn closes.
- Not fixed / unverified: in a live session every voice (including a
  different voice from a speaker/TV) was labelled `A`. Not reproducible
  with synthetic voices, so likely acoustic (far-field, similar voices);
  needs a real two-person test.

## v3.29.0 — 2026-10-22

### Added

- **Monitoring mode is now a meeting note-taker (Muse engine).** Turning
  Monitoring on makes `MuseTranscribeSession` reconnect in Muse's
  `DIARIZATION` mode (the mode is fixed per session, so on/off is applied
  by a reconnect in `_muse_sender`); turning it off reconnects in
  `ENDPOINTING` again, since diarization is not tuned for voice commands.
  `speaker` events are attached to their turn (latest `speechStart`'s
  `turnId`) and delivered with the `speechComplete` text.
- Every monitored utterance goes into a new uncapped `MEETING_LOG`
  (separate from the 40-entry `CONVERSATION_LOG`, and not wiped by "Clear
  Log"). A **Meeting notes** panel on the dashboard (outside `#log`, so the
  3 s refresh can't wipe typing) explains what's happening, asks the user to
  **name each speaker** (`A`, `B`, … — names apply retroactively to the
  whole transcript), and offers **Download .txt / .md** plus **New meeting**.
  Routes: `/meeting/name?label=&name=`, `/meeting/download?fmt=txt|md`,
  `/meeting/clear`. Other STT engines still record notes, but unlabelled,
  and the panel says to switch to Muse for speaker labels.

### Changed

- In Monitoring, voices that fail the owner-only check are now recorded as
  notes (they previously vanished) but still never reach the control-phrase
  checks.
- Diarized monitoring refreshes `_last_interaction`, so auto-sleep no longer
  ends a meeting 10 min in while people are still talking. Plain
  (undiarized) monitoring stays passive and still auto-sleeps.

Verified: meeting store/export, Muse event-to-speaker mapping and the HTTP
routes against a stub; **not yet verified live against the real Muse
API** (reconnect on mode change, real `speaker` event timing). Ported from the Mac fork (v3.29.0), adapted to this fork's
`_last_activity` idle timer.

### Repo hygiene

- `CHANGELOG.md` had been emptied on `main` by the v3.28.1 commit
  (`11a291f`, 172 KB deleted — unnoticed through v3.28.2). Restored here from
  `40a2f0b` (v3.28.0). The v3.28.1 and v3.28.2 entries were never written on
  this fork; see the Mac fork's CHANGELOG for those.

## v3.27.14 — 2026-10-10

### Fixed

- **Same bug as Mac's v3.27.14 (confirmed identical here by reading the
  code, not assumed)**: dashboard banner stuck on "CONFIRMING … back to
  sleep in 0s" after idle auto-sleep. A successful step-2 wake
  confirmation re-arms `_name_wake_deadline` but never cleared it; the
  banner ignores it while Active, and `_idle_watcher`'s auto-sleep
  didn't clear it either, so once the session went inactive the stale
  expired deadline made `name_wake_pending` true forever. Both spots now
  clear it. Same class as v3.27.11. (Mac's v3.27.13 has no Pi
  counterpart yet — this bump just restores the version lock.)

## v3.27.12 — 2026-10-07

### Fixed

- **Same bug as Mac's v3.27.12 (confirmed byte-for-byte identical here
  before porting)**: saying "Hey Jarvis" correctly sends every
  co-located agent into step 1 (shared OWW wake word, by design), but
  saying e.g. "Zeebot wake up" to pick one was ALSO sending every OTHER
  agent into its own step-2 "<Name>?" confirmation. Root cause:
  `_matches_phrase`'s fuzzy pass (word overlap ≥60% of a *phrase*'s
  words) never required the matching agent's own name among the
  overlapping words — "zeebot wake up" vs. another agent's own default
  "grogu wake up" share 2 of 3 words ("wake", "up"), clearing that
  agent's bar too regardless of whose name was said. `_matches_phrase`
  now takes a `require_words` param; WAKE_PHRASES' one call site passes
  this agent's own name (`AGENT_NAME_LC`), so the fuzzy pass still
  tolerates garbling of the *other* words but can no longer fire on a
  phrase that never named this agent.
- **Step-2 confirmation no longer accepts a bare "yes"/"ok"/etc. with no
  name**, same reasoning: with multiple agents possibly mid-confirmation
  together, a bare affirmative doesn't say which one it answers.
  `_WAKE_CONFIRM_AFFIRM` replaced by `_WAKE_CONFIRM_WORDS`/
  `_WAKE_CONFIRM_IDIOMS` plus a name+affirm combination check in
  `_handle_transcript`: accepted replies are now the bare agent name
  alone, the name combined with any confirmative word/idiom in either
  order ("Yes Zeebot", "Zeebot yes", "Only Zeebot", "Zeebot only", ...),
  or a repeat of the full wake phrase — never a bare affirmative alone.
  Verified against the real source (import blocked here by Python
  3.9/missing hardware deps — this dev machine isn't the Pi target, so
  the touched functions/constants were extracted verbatim from the real
  file and exercised directly, not reimplemented) before committing.

## v3.27.11 — 2026-10-05

### Fixed

- **Same bug as Mac's v3.27.11**: dashboard banner stuck on "CONFIRMING
  … back to sleep in 0s" forever after saying the sleep phrase. Checked
  this fork's actual `SLEEP_PHRASES` handler before porting: byte-for-
  byte identical bug — unlike the DTMF deep-sleep sequence and the HTTP
  `/sleep` endpoint (both of which already clear `_name_wake_deadline`
  before/while setting `_dtmf_force_deepsleep`), the voice-phrase sleep
  path never reset it. The stale deadline, armed by the last "Hey
  Jarvis" wake window, was left in the past; with `active` false the
  dashboard's `name_wake_pending` check (`_name_wake_deadline and not
  active`, from v3.27.10) stayed true indefinitely, clamped to 0s, with
  nothing left to ever clear it short of the next wake cycle re-arming
  and re-expiring it. The daemon itself was never stuck — only the
  banner. Fixed by clearing `_name_wake_deadline` in the `SLEEP_PHRASES`
  handler too, matching the other two deep-sleep paths.

## v3.27.10 — 2026-10-05

### Fixed

- **The v3.27.9 confirm-countdown banner only showed during step 2
  ("<AgentName>?" asked), never during step 1** (OWW's "Hey Jarvis"
  reconnected to Silent, this agent's own name not yet heard at all) —
  which is the half users actually hit most (e.g. the original "Grogu"
  report: the shared wake word fired, nobody said this agent's name, no
  step 2 ever started). Keyed the banner off `_name_wake_deadline`
  itself (armed for both halves) instead of `_pending_wake_confirm`
  (step 2 only), with the message text still varying by which half it
  is. Also fixed the displayed number jumping to `20` for an instant on
  every 3s `/dashboard-frag` poll before the next 500ms tick corrected
  it — now computed from the live deadline at render time so it starts
  accurate.

## v3.27.9 — 2026-10-05

### Fixed

- **Same bug as Mac's v3.27.9**: a mis-addressed step-2 wake
  ("<AgentName>?" asked, no valid reply) never fell back to Sleep in
  the ~20s users expect — it lingered in Silent until the full idle
  timeout. Checked this fork's actual `_handle_transcript` before
  porting (not assumed): it had the byte-for-byte identical bug — the
  WAKE_PHRASES branch cleared `_name_wake_deadline` to `0.0` the instant
  a wake phrase was heard, same wrong assumption that the separate
  `_WAKE_CONFIRM_TIMEOUT` round-trip "takes over" enforcement on its
  own (it only runs reactively, on the next transcript). Now re-arms
  the deadline fresh at step-2 entry instead, so `_name_wake_watcher`
  (already polling it every 1s for step 1) covers step 2 too.

### Added

- **Dashboard now shows a live countdown during step-2 confirmation**,
  ported from Mac's v3.27.9: a `<AgentName>?`-waiting banner (adapted to
  this fork's `spkbanner` class, not Mac's `speaking`) with a counter
  ticking down every 500ms from `NAME_WAKE_TIMEOUT`, mirroring the
  existing `.tctr` "thinking…" counter as `.cctr`. New `CONFIRMING`
  state-pill color too.

## v3.27.8 — 2026-10-05

### Not ported (version-lock bump only, no functional change)

- **Mac's v3.27.8 made `_oww_wakeword_listener`'s callback feed
  `_mic_level_current`/`_last_mic_cb` while Sleeping**, so its
  `/calibration` page's live meter and `/calibrate/run` work before
  waking, not just after. Checked this fork's actual `_cb` (the one
  passed to `_oww_wakeword_listener`'s `sd.InputStream`) before assuming
  anything needed to change: it already writes `_mic_level_current` on
  every callback — the comment right there says so explicitly ("Feed mic
  level meter so calibration page stays alive during sleep"). It doesn't
  also write `_last_mic_cb`, but this fork's `/calibrate/run` has no
  liveness wait on that global to begin with (no `if sess:` gate around
  sampling here, ever — see the note in the v3.27.7 entry above), so
  there's nothing for that omission to affect. No code change; version
  bumped to stay in lockstep.

## v3.27.7 — 2026-10-05

### Not ported (version-lock bump only, no functional change)

- **Mac's v3.27.7 fixed `/calibrate/run` sampling a stale zero-init
  `_mic_level_current` before the mic stream's first callback had fired**
  (right after a wake/reconnect), which could tank the gate to
  `MIC_GATE_MIN`. Checked this fork's actual code before assuming it
  didn't apply (not just the Mac commit message): `_oww_wakeword_listener`
  runs an always-on background thread, independent of the main STT
  session, whose own callback keeps `_mic_level_current` fed continuously
  — PipeWire's multiple-simultaneous-consumer support (unlike Mac's
  single-stream constraint) means this fork's `/calibrate/run` can never
  observe a stale/never-yet-written value the way Mac's could. No code
  change here; version bumped to stay in lockstep.

## v3.27.6 — 2026-10-05

### Added

- **Automatic mic gate calibration on every startup**, by request.
  Ported from the Mac fork's v3.27.6, adapted for this fork's 3-way gate
  selection: applies to the two raw-signal paths (`--input-source`
  explicit, and AGC-unavailable fallback) via a small shared
  `_auto_calibrate_raw_gate()` helper, and is deliberately **not**
  applied to the AGC-active branch — `AGC_MIC_GATE` is a self-
  normalizing light-touch constant by existing design, not something
  meant to be calibrated away from (see that branch's own comment).
  `--no-auto-calibrate` skips the ~2s measurement on both raw-signal
  paths and restores the old fixed-`--mic-gate`-or-default behavior; the
  two existing "never calibrated" OpenAI warnings now only fire when
  auto-calibration was explicitly disabled AND no `--mic-gate` was given
  either. Not independently verified on real Pi hardware from this
  session (no local Pi runtime available) — verify before relying on it,
  especially the AGC-path exclusion.

## v3.27.5 — 2026-10-05

### Changed

- **Step-2 wake confirmation tightened to require the agent's own name**,
  by request. Ported from the Mac fork's v3.27.5: `_WAKE_CONFIRM_AFFIRM`
  had `"wake up"`/`"wake"` as literal accepted strings — removed, since
  neither names the agent, and the `WAKE_PHRASES` repeat-check switched
  from `_matches_phrase`'s fuzzy ≥60%-of-words pass to
  `_matches_phrase_exact` (the fuzzy pass let bare `"wake up"` satisfy
  the 3-word default phrase `"<name> wake up"` without the name ever
  being said — unsafe here specifically because this check IS the
  confirmation gate, nothing after it to catch a false positive). Also
  fixed: `"Yes, Zeebot"` (comma) didn't match `f"yes {name}"` because
  the shared `normalized` var only strips trailing punctuation — now
  uses `_normalize()` for this comparison. Not independently verified
  live on Pi hardware from this session (ported by direct code mirror
  + lint only, no local Pi runtime available) — verify on real hardware
  before relying on it.

## v3.27.4 — 2026-10-05

### Changed

- **Step-2 wake confirmation now also accepts a bare `"<AgentName>"` or
  `"yes <AgentName>"` reply** (alongside existing `"yes"`/`"ok"`/etc.),
  by request. Ported from the Mac fork's v3.27.4, adapted: that fork
  needed a second fix because its "drop bare prompt echo" filter ate the
  bare-name reply before it ever reached the confirmation check — this
  fork has no such filter, and its noise-hallucination filter already
  sits after the `_pending_wake_confirm` block's unconditional early
  return, so only the accepted-phrase widening (`AGENT_NAME_LC` /
  `f"yes {AGENT_NAME_LC}"`, derived rather than hardcoded so a custom
  `--agent-name` gets it for free) applies here.

## v3.27.3 — 2026-10-05

### Changed

- **The daemon now always boots into Sleeping Mode**, regardless of
  whatever was persisted from the previous run. This fork actually had
  the identical restore-from-disk behavior as the Mac fork, not a
  guaranteed "always starts asleep" — v3.26.x's "SLEEPING state lost on
  service restart" fix added persistence so a restart *while already
  sleeping* stayed asleep, but a restart while Active or Silent came back
  the same way too, with no re-confirmation at all, silently defeating
  the step-1/step-2 wake gate until the next deliberate sleep. Removed
  the now-dead `_load_sleep_state` (startup no longer reads the file at
  all); `_save_sleep_state` calls elsewhere are unchanged and still keep
  the file accurate for diagnostics. Ported from the Mac fork (confirmed
  live there first).

## v3.27.2 — 2026-10-05

### Fixed

- **Saying "yes" to the step-2 "`<AgentName>`?" confirmation left the
  daemon stuck in Silent** — confirmed live on the Mac fork right after
  v3.27.1 removed the owner-voice bypass: `_verify_speaker`'s
  `SPK_MIN_SECS` (0.8s) floor routinely rejects a one-word reply like
  "yes" as "too short to verify", and that gate ran *before* the
  `_pending_wake_confirm` check — so the rejected "yes" never reached the
  code that would have cleared the flag and activated. `_pending_wake_confirm`
  stayed `True` indefinitely (until `_WAKE_CONFIRM_TIMEOUT` lapsed on some
  later transcript), and nothing short enough to pass as a confirmation
  word could ever get through. Fixed by moving the `_pending_wake_confirm`
  check ahead of the owner-only gate's early return: the wake phrase that
  set the flag already passed `_verify_speaker` (the gate still runs first
  and unconditionally, just no longer *blocks* on its own result until
  after this check), so the confirmation reply doesn't need a second,
  inherently-unreliable biometric pass on a one-word utterance.

## v3.27.1 — 2026-10-05

### Fixed

- **Owner-voice verification was bypassing step-2 confirmation entirely** —
  confirmed live on the Mac fork: the agent went straight to Active off
  its wake phrase alone when the speaker biometrically verified as the
  owner, with no "<AgentName>?" reconfirmation ever asked. That bypass
  (`_owner_only[0] and _verification_available(...)` in the
  `WAKE_PHRASES` branch) predates v3.27.0's multi-agent isolation work and
  defeats it — in a room with several agents sharing "Hey Jarvis", the
  owner's voice being verified says nothing about *which* agent they
  meant to address, which is exactly what the name + "<AgentName>?"
  round-trip exists to pin down. Removed the bypass: owner verification
  still gates who's allowed to speak commands at all (`_verify_speaker`,
  unchanged), but no longer skips the confirmation round-trip for this
  agent's own wake phrase.

## v3.27.0 — 2026-10-05

### Changed

- **Step 2 (Silent→Active) now requires this agent's own name, with a 20s
  deadline, for multi-agent setups sharing "Hey Jarvis" as step 1** — OWW
  has no per-agent wake-word model, so "Hey Jarvis" wakes every agent
  instance on the box the same way (step 1, unchanged). `_build_phrase_sets`
  previously also put generic "hey jarvis"/"jarvis"/"hej jarvis"/"hay
  jarvis" into `WAKE_PHRASES`, and `_oww_wakeword_listener` primed
  `_oww_confirm_pending` so the *next transcript after "Hey Jarvis" —
  whatever it said* — was accepted as the step-2 trigger. Both let any
  agent be confirmed Active by a generic utterance that was never actually
  directed at it. Removed `_oww_confirm_pending`/`_oww_confirm_t`/
  `_OWW_CONFIRM_WINDOW` and the generic jarvis entries entirely; step 2 now
  requires this agent's own name-derived phrase, full stop. New
  `NAME_WAKE_TIMEOUT` (20s) + `_name_wake_deadline`/`_name_wake_watcher`:
  `_oww_wakeword_listener` arms the deadline whenever "Hey Jarvis" wakes
  this agent to Silent (or primes it while already connected); if its own
  name isn't heard before the deadline, it drops straight back to full
  Sleep rather than lingering in Silent (previously unbounded short of
  `IDLE_SLEEP_MINS`). Every explicit/authenticated wake path (DTMF
  wake/wake-silent/monitor-on, HTTP `/wake` and `/monitor`) clears the
  deadline instead of being subject to it — the name-check only applies to
  the shared voice-triggered OWW path. Ported from the Mac fork, adapted to
  this fork's `_idle_disconnected`/`_oww_wakeword_listener` idioms rather
  than Mac's `_is_sleeping`/`_oww_listener`.
- **Step-2 confirmation prompt changed from generic "Yes?" to
  "`<AgentName>`?"** — e.g. the agent now asks "Zeebot?" instead of "Yes?"
  once it hears its own wake phrase, making it audible which agent
  responded in a multi-agent room.

## v3.26.2 — 2026-10-04

### Fixed

- **SLEEP_PHRASES voice command was a no-op from Silent mode** — the
  default state on every fresh daemon start, and also where you land
  after OpenWakeWord's step-1 reconnect. The `if self._active:` guard
  made sense for the old light-sleep behavior (skipping an already-silent
  session was a sensible no-op then); it silently blocked the sleep
  phrase entirely once Sleep meant a full STT disconnect. The HTTP
  `/sleep` handler here never had this problem — its own guard was always
  just `if sess:` — only the voice phrase needed the fix. Found on the Mac
  fork first (same bug there, in both the HTTP handler and the voice
  phrase — see that fork's v3.26.2 CHANGELOG), then confirmed by reading
  this fork's own code rather than assumed to be present.

## v3.26.1 — 2026-10-04

### Version-lock only — no functional change on this fork

- Mac fork's `WAKE_PHRASES` was missing `"hey jarvis"` / `"hey jarvis wake
  up"` / `"hej jarvis"` / `"hay jarvis"` / `"jarvis"` entirely, so saying
  "Hey Jarvis" again after reconnecting from Sleeping Mode didn't work as
  the step-2 wake request/confirmation there, only as OpenWakeWord's
  step-1 reconnect trigger. This fork's `WAKE_PHRASES` (`_build_phrase_sets`)
  already had all five — confirmed by direct comparison, not assumed —
  so nothing to port here. Bumped purely to keep the two forks' version
  numbers in lockstep; see the Mac fork's v3.26.1 CHANGELOG entry.

## v3.26.0 — 2026-10-04

### Changed

- **Sleep button and the "`<agent name>` go to sleep" voice phrase now
  trigger full Sleeping Mode (STT disconnect, same as DTMF `987`)**,
  instead of just going quiet while staying connected (that lighter
  behavior is now only reachable via DTMF `321`). Both call sites now just
  set `_dtmf_force_deepsleep[0] = True`, reusing `_apply_dtmf_flags`'s
  existing close-the-websocket path (polled by `_send_mic` at least every
  0.5s). No changes needed to `_oww_wakeword_listener` — it already treats
  this the same as auto-sleep's `_idle_disconnected` state, so "Hey
  Jarvis" already worked for button/phrase-triggered sleep once this
  landed; it just couldn't be reached that way before, since the button
  and phrase weren't actually disconnecting STT.

  **Lockstep note:** ported from the Mac fork, which built this feature —
  including an independent, lesser OpenWakeWord implementation it mistook
  for new — without first checking that this fork already had one. Mac's
  version has since been reworked to match this fork's existing design
  (wake-to-Silent-only, not straight to Active; `0.60` threshold) rather
  than the reverse. See the Mac fork's v3.26.0 CHANGELOG entry for the
  full story.

## v3.25.7 — 2026-10-02

### Fixed

- **The configured ElevenLabs voice and model were never used; RTT always
  spoke as Lily on `eleven_v3`.** The TTS-config block that sets
  `_elevenlabs_voice_id` / `_elevenlabs_model` runs inside `async def
  main()`, which declared only `global ALSA_OUTPUT`, so both assignments
  bound function locals. `_elevenlabs_tts()` kept reading the module
  defaults, while the startup log printed the local copy and reported the
  configured voice, hiding the bug. Affects the `elevenlabsVoiceId`
  setting since it was introduced and the `elevenlabsModel` setting since
  v3.25.5. Verified live in radio mode: with Kevin Tu configured, the
  played audio's speaker embedding matched Kevin 0.80 and Lily 0.04
  (before the fix: Lily 0.45, Kevin -0.01). An AST scan of `main()` found no
  other module globals assigned without a `global` declaration. The Mac
  fork isn't affected: it mutates list cells (`_elevenlabs_voice_id[0]`,
  `_elevenlabs_model[0]`), which work from any scope. Its v3.25.7 is a
  version-lock bump only.

## v3.25.6 — 2026-10-02

### Added

- **ElevenLabs voice and model step in `RTT-Config.sh`** (and the
  installer), via a new `run_elevenlabs_setup` in
  `RealTimeTalk-config-lib.sh`. It lists the account's own voices
  (cloned/professional/generated, plus Lily) and every TTS-capable model
  live from the ElevenLabs API, marks the current choice, and writes
  `elevenlabsVoiceId` / `elevenlabsModel` to `rtt_tts_config.json`. Enter
  keeps the current values; a voice ID can also be pasted directly, which
  is the fallback when the key lacks `voices_read`. Skipped when there's no
  ElevenLabs key or `elevenlabs` isn't in the TTS order. Ported to the Mac
  fork in its v3.25.6 (Python helper run from a `mktemp` file there, for
  Bash 3.2).

## v3.25.5 — 2026-10-02

### Added

- **`elevenlabsModel` in `rtt_tts_config.json`** selects the ElevenLabs
  model (default `eleven_v3`, unchanged). The model was hardcoded, which
  made an instant voice clone sound very different from the ElevenLabs
  website: `eleven_v3` reinterprets voices heavily, and a quick clone built
  from 2 short samples drifted toward a generic voice. Measured against the
  clone's own preview audio with the daemon's speaker-embedding model:
  `eleven_v3` 0.53, `eleven_flash_v2_5` 0.68, `eleven_turbo_v2_5` 0.73,
  `eleven_multilingual_v2` 0.77. The startup log line now prints the model
  next to the voice id. Ported to the Mac fork in its v3.25.5.

## v3.25.4 — 2026-10-02

### Fixed

- **Speech over the radio never reached speech recognition; only the
  local USB mic was heard.** PipeWire held three nodes all named
  `rtt_agc_source`, and the daemon's STT stream was bound to a stale one
  fed by the C-Media USB mic, while the AIOC-fed one the daemon had just
  loaded sat unused (DTMF still worked because its listener reads the
  AIOC directly). Cause: `99-rtt-agc.conf` (and a leftover
  `99-rtt-agc-radio.conf` pointing at an old AIOC serial) made PipeWire
  load a native `libpipewire-module-echo-cancel` at its own startup, and
  that module **can't be removed while PipeWire runs**: `pactl
  unload-module` returns "Access denied" and `pw-cli destroy` is a silent
  no-op (live-confirmed). The v3.12.3 fix relied on `pw-cli destroy`, so
  every mic↔radio switch made without a PipeWire restart could still leave
  the stale duplicate in place. Now:
  - `_write_agc_conf()` writes the profile with every line commented out,
    as a state record only (radio vs mic, `target.object`), so PipeWire
    never loads a module from it.
  - The daemon is the only owner of the echo-cancel module (via pactl).
    `_activate_agc_source()` recreates it from the recorded profile on
    every start, choosing radio mode when the conf names a radio interface
    and one is connected.
  - Mic mode now prefers the user-selected `RAW_MIC_SOURCE` when picking
    the capture device, since the conf module no longer preserves it.
  - If a legacy native module is still loaded, the daemon keeps using it
    for that session, rewrites the conf to the inert form, and logs a
    warning to restart `pipewire pipewire-pulse wireplumber`.
  - `_load_cal_store()` now runs before AGC activation, so the radio sink
    no longer briefly drops to the 1% "unknown device" level at startup.
  Pi-only: the Mac fork doesn't use PipeWire.

## v3.25.3 — 2026-10-02

### Fixed

- **DTMF commands didn't take effect on the Gemini STT engine until the
  next transcript.** DTMF `123` while Five was awake-but-silent logged
  `DTMF wake '123' received` and then did nothing: the force flags
  (active / silent / monitor / deep-sleep) were only applied in
  `BaseVoiceSession._send_mic`, which the OpenAI engine uses but
  `GeminiTranscribeSession` doesn't (it has its own `_gemini_sender`).
  On Gemini, active/silent waited for the next transcript in
  `_handle_transcript`, and monitor and deep-sleep (`456`/`654`/`987` on
  a live session) were never applied at all. The flag handling now lives
  in a shared `_apply_dtmf_flags(ws)` that both send loops call each
  iteration. The Mac fork had the same gap; ported in its v3.25.3.

## v3.25.2 — 2026-09-24

### Fixed

- **`RealTimeTalk-config-lib.sh` (RTT-Config / installer) now accepts
  Gemini API keys starting with `AQ.`** — the newer key format, usually
  53 characters. It previously only accepted the legacy `AIza...` format
  (39 characters, still accepted), so a real `AQ.` key hit the "doesn't
  look like a gemini key" warning and was refused unless overridden. An
  `AQ.` key that isn't 53 characters gets a "truncated paste?" confirm
  rather than a hard rejection. `Deployment.md` updated to match. **Ported
  to the Mac fork in its own v3.25.2** (adapted: Mac's `ensure_provider_key`
  takes the prefix regex as a parameter rather than switching on `$prov`
  internally, so the port added an optional `<hint>` parameter for the
  human-readable "expected X..." wording instead of deriving it from the
  regex).
- **The daemon ignored SIGTERM (and `/stop`) while auto-sleeping**, so
  `systemctl --user restart` (and `RealTimeTalk-toggle.sh restart`, and
  RTT-Config's "restart now?" prompt) hung for systemd's full 90 s
  `TimeoutStopSec` before SIGKILL. `main()` parks in
  `run_in_executor(None, _wake_event[0].wait)` while asleep and only
  watched `stop_event` afterwards; both stop paths now go through a
  `_request_stop()` that also sets `_wake_event`. **Not applicable to the
  Mac fork** — confirmed its equivalent sleep-wait already races
  `wake_task`/`stop_task` via `asyncio.wait(..., FIRST_COMPLETED)` rather
  than blocking on a thread-pool executor, so its signal handler
  (`stop_event.set()`) already interrupts the wait immediately; it was
  never exposed to this bug.

## v3.25.1 — 2026-09-24

### Added

- **ElevenLabs TTS voice is now configurable**, not hardcoded to "Lily" —
  ported from the Mac fork. `_resolve_elevenlabs_voice_id()` reads an
  `elevenlabsVoiceId` key from `rtt_tts_config.json` at startup (falling
  back to `DEFAULT_ELEVENLABS_VOICE_ID` — Lily — if absent/blank).
  Adapted to this fork's plain-module-global idiom (`global
  _elevenlabs_voice_id` inside `__main__`, matching `_elevenlabs_key`'s
  existing pattern) rather than Mac's mutable-list-cell trick, since this
  fork's `main()` body already runs as top-level code under `__main__`
  and its other lazily-resolved TTS/STT values use plain globals, not
  list cells. **No interactive setup prompt writes this key yet** — add
  it to `rtt_tts_config.json` by hand for now.

### Fixed

- **`RealTimeTalk-config-lib.sh`'s TTS-order setup step no longer
  clobbers the rest of `rtt_tts_config.json`** — same bug as the Mac
  fork, same fix: `json.dump({"order": terms}, ...)` overwrote the whole
  file (destroying `elevenlabsVoiceId` above, or anything else set by
  hand) every time `RTT-Config.sh`'s TTS-order step ran. Now reads the
  existing config first and merges `terms` into it before writing back.

### Not ported

- **Mac fork's v3.25.0 (auto-build the mic-permission wrapper app on
  install)** does not apply here — this fork already has no
  microphone-permission wrapper step (see Deployment.md's install
  section: "no microphone-permission wrapper needed"), since Linux/
  PipeWire has no TCC-equivalent privacy subsystem to work around.
  Version bumped straight past 3.25.0 to keep in lockstep with the Mac
  fork's version number without introducing a no-op step here.

## v3.24.0 — 2026-09-18

### Added

- **RTT-Config button on the Calibration page**, next to Monitor — ported
  from the Mac fork. Opens a small panel with the exact
  `bash <absolute-path>/RTT-Config.sh` command and a Copy button (SSH-
  friendly, since this fork is normally headless) rather than trying to
  drive the script's interactive prompts from the browser, which isn't
  possible. New `RTT_CONFIG_SCRIPT` module constant computes the absolute
  path so the command is correct regardless of install location. Zero new
  server-side surface — pure client-side JS, no new HTTP endpoint.

### Changed

- **`RealTimeTalk-configure.sh` renamed to `RTT-Config.sh`** (shorter,
  matches the dashboard button's label), matching the Mac fork. All
  references updated; `RealTimeTalk-config-lib.sh` keeps its name (sourced
  internally). Old CHANGELOG entries below still say
  `RealTimeTalk-configure.sh` — left as historical record.

## v3.23.1 — 2026-09-18

### Fixed

- **Fuzzy voice-command matching false-fired on ordinary questions,
  hijacking the turn.** Ported from the Mac fork, where it was caught
  live: asking "what's on your keyword list?" triggered "monitoring ON"
  instead of being answered. `_matches_phrase`'s fuzzy pass only requires
  60% of a *phrase*'s words to appear in the transcript — for short
  phrases where one word is the agent name (in nearly every utterance) and
  another is a common word ("on", "start", "to"), any unrelated sentence
  containing both cleared the bar without the actual command word
  ("monitor"/"monitoring"/"sleep"/etc.) ever being said. Same class hits
  `MONITOR_ON/OFF_PHRASES` ("turn on the porch light", "start a timer"),
  `SLEEP_PHRASES` (worst case — silences the daemon, no confirmation, no
  fallback — "go to the store website..."), and `OWNER_ONLY_ON_PHRASES`
  ("get that book to me...").
  Added `_matches_phrase_exact()` (substring-only, no fuzzy pass) and
  switched every phrase set that fires immediately with no confirmation
  step — `SLEEP_PHRASES`, `MONITOR_ON/OFF_PHRASES`,
  `OWNER_ONLY_ON/OFF_PHRASES`, `CONTINUE_PHRASES` — to use it.
  `WAKE_PHRASES` keeps the fuzzy `_matches_phrase` (verified still working:
  "zeebot break up" still fuzzy-matches "zeebot wake up") since a false
  wake is cheap — it only asks "Yes?" and self-corrects on no reply. This
  fork's phrase sets are built by `_build_phrase_sets()` (a cleaner,
  already-refactored design than the Mac fork's inline literal-set +
  manual rebuild) and were left as-is — only the matcher used at each call
  site changed, no phrase-set content needed touching since exact-substring
  matching is safe regardless.

Verified via `ast.parse` + `pyflakes` (no undefined names/syntax errors)
and the real phrase sets exercised against both the reported false
positives (all now correctly fall through) and legitimate commands (all
still fire) — not yet booted on real Pi hardware, same caveat as v3.23.0.

## v3.23.0 — 2026-09-18

### Added

- **STT is now optional — RealTimeTalk can run TTS-only.** With no
  OpenAI/Gemini key configured (or `rtt_stt_config.json`'s `"provider"`
  explicitly set to `"none"`), `_resolve_stt_engine()` resolves to the new
  `STT_ENGINE_NONE` and `main()` skips mic/wake-word session setup
  entirely instead of `sys.exit(1)`ing. The HTTP server, dashboard, and
  `POST /speak` keep working, so OpenClaw can still push text to be read
  aloud — and the systemd service no longer crash-loops waiting for a key
  the installer already let you skip past. Dashboard shows "Text-only (no
  STT)" instead of a raw `none`.
- **TTS engine order is now configurable and droppable**
  (`~/.openclaw/workspace/rtt_tts_config.json`'s `"order"`, resolved once
  per session by the new `_resolve_tts_order()` into the module-level
  `TTS_ORDER`). Default order is ElevenLabs → Edge TTS → OpenAI TTS →
  Piper; any engine can be dropped except Piper, force-appended as the
  last-resort entry since it needs no key or network.
- **Ported from the Mac fork, adapted to this fork's idioms**:
  `RealTimeTalk-configure.sh` (re-runnable STT/TTS/vocabulary setup,
  including the Skip → TTS-only option, without repeating apt/venv/Piper-
  voice/systemd-unit steps) and `RealTimeTalk-config-lib.sh` (the shared
  `run_stt_setup`/`run_tts_setup`/`run_vocabulary_setup`/
  `ensure_provider_key`/`write_stt_engine` functions behind both the new
  configure script and the installer's §5). Both check the shell
  environment (`OPENAI_API_KEY`, `GEMINI_API_KEY`/`GOOGLE_API_KEY`,
  `ELEVENLABS_API_KEY`) and offer a key found there before prompting.

### Changed

- **TTS engine order now applies uniformly to all text, not just
  Chinese/mixed.** Previously, English replies always went straight to
  Piper (zero network calls by design) and only Chinese/mixed text tried
  the ElevenLabs → Edge → OpenAI network tiers first. That
  language-conditional split is gone: `_synthesize()` now runs the same
  `TTS_ORDER` chain over the whole text regardless of language, matching
  the Mac fork exactly — done on request. **This changes default runtime
  behavior**: English replies will now attempt network TTS first (cost/
  latency) unless reconfigured to `["piper"]` via
  `RealTimeTalk-configure.sh`.
- **ElevenLabs key migrated off the flat `~/.openclaw/secrets/elevenlabs`
  file onto `talk.providers.elevenlabs.apiKey`** in `openclaw.json` — same
  convention as openai/gemini and the Mac fork, via the same
  `_resolve_provider_api_key()` (SecretRef-aware) helper this fork already
  had. The old file is no longer read at all; re-run
  `RealTimeTalk-configure.sh` to move an existing key over.
- `RealTimeTalk-install-pi.sh`'s STT-key interview (previously inline,
  §5) now delegates to `RealTimeTalk-config-lib.sh` and includes the new
  Skip/TTS-only and TTS-order/vocabulary steps.

Verified only via syntax check (`ast.parse`) and a `pyflakes` undefined-
name/syntax pass (this fork's own pre-commit gate is
`ruff check --select F821,E9`, unavailable in the environment this port
was written in) — **not yet booted on real Pi hardware.** Per this file's
own history (v3.22.0–v3.22.5's `load_gemini_key` NameError, undetected for
6 versions), boot this on a real Pi and watch a few replies in both
languages before trusting it.

## v3.22.19 — 2026-09-18

### Fixed

- **v3.22.18's uncalibrated-gate warnings could false-positive on a
  genuinely calibrated setup.** They fired whenever an OpenAI key was
  configured on the two raw-signal paths, regardless of whether
  `--mic-gate` had ever actually been calibrated — a real, working,
  intentionally low value would still trip them. Ported from the Mac
  fork, caught there before restarting to pick up v3.22.18 (its own
  LaunchAgent passes an explicitly calibrated `--mic-gate 64`, below
  the old `<= 80` threshold). Now checks whether `--mic-gate` was ever
  passed on the command line at all (`sys.argv`), not the resulting
  number.

## v3.22.18 — 2026-09-18

### Added

- **Startup warnings for an uncalibrated noise gate with OpenAI STT.**
  Ported from the Mac fork's finding: `gpt-live-transcribe`
  (`turn_detection: null`) has no server-side voice detection anymore —
  this daemon's own noise gate is the sole signal deciding when
  someone's stopped talking, so a stale gate can leave OpenAI
  transcripts never finalizing. This fork's own `MIC_GATE_PEAK = 300`
  and `AGC_MIC_GATE = 60` already reflect deliberate reasoning for this
  exact concern (the Mac fork's old default of 20 didn't) — so the
  numeric defaults are untouched here. Added a `log.warning` on the two
  *raw*-signal paths (explicit `--input-source`, and the static
  fallback when the WebRTC AGC source is unavailable) reminding to run
  `--calibrate` if transcripts don't finalize; deliberately **not**
  added to the AGC-active path, since AGC normalizes gain/noise
  upstream and `AGC_MIC_GATE` is a fixed light-touch constant by
  design, not something `--calibrate`'s room-noise measurement is
  meant to override. Also added a matching reminder to
  `RealTimeTalk-install-pi.sh`'s post-install notes when an OpenAI key
  is configured.

## v3.22.17 — 2026-09-18

### Added

- **`rtt_stt_config.json` now self-seeds a starter `"vocabulary"` on
  startup** via new `_ensure_stt_config_seeded()`, called from `main()`
  right before the vocabulary is read for the STT engines. Fixes an
  upgrade gap: a daemon updated in place (`git pull` + restart, no
  installer re-run) from a pre-v3.22.4 version — which never had this
  file at all — silently started with an empty custom-vocabulary hint
  for both STT engines. Seeds `[agent_name, "OpenClaw", "STT", "TTS",
  "RealTimeTalk", "RTT"]` when the file is missing, or when it exists
  but has no `"vocabulary"` key yet (e.g. one written by the installer's
  `write_stt_engine`, which only ever wrote `provider`/`fallback`).
  Never touches `provider`/`fallback`, and never overwrites a
  `"vocabulary"` key that already exists — including a deliberately
  emptied `[]`, which is left as-is rather than reseeded. Ported from
  the Mac fork (`RealTimeTalk-daemon.py` here uses the module-level
  `AGENT_NAME` global rather than Mac's local `_agent_name`; verified
  it's already resolved from `--agent-name` before `main()`'s body —
  where the seed call lives — runs, same as the pre-existing vocabulary
  block right below it).

### Fixed

- **Installer's `write_stt_engine` no longer wipes the config file.**
  It previously overwrote `rtt_stt_config.json` outright with just
  `{"provider":..., "fallback":...}` whenever the STT-provider step ran
  — destroying any `"vocabulary"` list the daemon had seeded or the
  user had customized. It now merges `provider`/`fallback` into the
  existing file instead. Ported from the Mac fork's
  `RealTimeTalk-install-mac.sh`; same fix applied to
  `RealTimeTalk-install-pi.sh`.

## v3.22.16 — 2026-09-18

### Changed

- **`_split_sentences` now also breaks on line breaks, ':', and ';'** —
  previously it only split on `.!?`/`。！？`, so a `/speak`-pushed bullet
  list (newline-separated, no periods between items) was queued as a
  single oversized TTS call. Ported from the Mac fork (which shipped it
  as v3.22.16 on 2026-09-17). Confirmed there: a 4-item news bullet list
  rendered as one ~19s ElevenLabs call producing 59.7s of audio, versus
  8-10s for normal single-sentence chunks. New `_CHUNK_BOUND_RE` (used
  only by `_split_sentences`, not by `_last_sentence_boundary`/
  `_release_point` — those still decide when live-streamed text is safe
  to release, a separate question from how a released region gets sliced
  for TTS) adds `\n+`, and `:`/`;`/`：`/`；` reusing `_is_fake_boundary`'s
  digit-adjacency guard, via a small `_is_fake_chunk_boundary` wrapper,
  so clock times ("4:20") and ratios ("3:1") aren't split mid-number.
  The wrapper exists because that digit guard would otherwise veto
  splitting before a numbered list item ("1. xxx") on a line break.

### Notes

- Port verified by differential test against the Mac fork's splitter:
  13/13 cases produce byte-identical chunk lists, covering the live
  bullet-list case, colon-led clauses, clock times, ratios, decimals,
  abbreviations, numbered lists, URLs with a colon, and mixed CJK/Latin.

## v3.22.15 — 2026-09-18

### Changed

- **ElevenLabs TTS request timeout raised 15s → 30s**, now a named
  `ELEVENLABS_TIMEOUT` constant instead of a literal in
  `_elevenlabs_tts()`. Ported from the Mac fork (which shipped it as
  v3.22.15 on 2026-09-17). Observed there: a news-brief chunk mixing
  English proper nouns into Chinese text took ElevenLabs >15s to render
  and hit the timeout, dropping *that one chunk* to the Edge TTS
  fallback — and Edge, unlike ElevenLabs' single-voice multilingual
  `eleven_v3` rendering, must split mixed-script text into separate
  zh/en segments and alternate voices per segment (`_split_by_script`
  / `_edge_tts_seg` here). That produced an audible voice switch
  mid-reply. Successful ElevenLabs calls in the same session were
  already taking up to ~13s, so 15s left almost no headroom. This fork
  is if anything more exposed: it requests `output_format=pcm_22050`
  with no MP3 decode, and is the slower of the two machines.

## v3.22.14 — 2026-09-18

### Fixed

- **README still documented the pre-v3.22.13 OpenAI STT path** —
  `gpt-4o-transcribe` with server-side VAD, and a "VAD / STT settings"
  table listing `server_vad`, a 0.3 threshold, an 1100 ms silence
  window and 300 ms prefix padding, none of which the code has used
  since v3.22.13 switched to `gpt-live-transcribe` with
  `turn_detection: null` and a client-side VAD. Corrected in the
  feature list, both "How it works" diagrams, the timing line, the
  settings table (now documenting `CLIENT_VAD_START_DEBOUNCE_SECS` /
  `CLIENT_VAD_STOP_SILENCE_SECS` / `_mic_gate_ref` as the real knobs),
  and the "speech cut off" troubleshooting row, which pointed at the
  removed `silence_duration_ms`. Ported from the Mac fork, which made
  the equivalent correction as its v3.22.14.

### Notes

- **The Mac's v3.22.14 had a second half that does not apply here.** It
  also replaced generic conceptual references to the default agent name
  ("Zeebot's reply text") with "the agent"/"Agent" while leaving literal
  citations intact. This fork's README never had that problem — its only
  two `Zeebot` mentions (`--agent-name, default **Zeebot**` and the
  `"vocabulary"` JSON example) are exactly the literal kind the Mac
  deliberately left untouched, so no change was needed for that half.
- Not fixed here, because it is shared with the Mac fork and this was a
  port, not a retune: `SPK_PREROLL_MS`'s comment still reads "matches
  server VAD prefix_padding_ms so onsets aren't lost", naming a config
  that no longer exists. Comment-only, identical on both forks.

## v3.22.13 — 2026-09-17

### Fixed

- **`GEMINI_CUSTOM_VOCABULARY` was declared but never populated in `main()`
  on this fork** — Gemini custom vocabulary has been silently inert here
  since it was introduced. Found while porting the shared-vocabulary
  feature below; fixed in the same commit.

### Added

- **Shared custom-vocabulary list now hints both STT engines.**
  `rtt_stt_config.json`'s `"vocabulary"` array now feeds both Gemini's
  `custom_vocabulary` (fixed above) and OpenAI's `keywords` via a new
  `OPENAI_TRANSCRIPTION_KEYWORDS`, built from the same source. Terms
  containing `<`, `>`, CR, or LF are filtered out for OpenAI only (its
  API rejects the *whole* session update on one bad term; Gemini has no
  such constraint), with a warning naming any dropped term.

### Changed

- **OpenAI engine switched from `gpt-4o-transcribe` to `gpt-live-transcribe`.**
  Verified live against the real API before making this change:
  `gpt-4o-transcribe` hard-rejects the `keywords` field outright.
  `gpt-live-transcribe` in turn hard-rejects *all* automatic turn detection
  (`server_vad`, what this daemon used before, and `semantic_vad` are both
  rejected — confirmed live) — only `turn_detection: null` is accepted.
  `OpenAIRealtimeSession` now drives its own client-side speech start/stop
  from mic chunk peak level in `_send_audio_chunk` (~150ms sustained sound
  to start, ~700ms sustained silence to stop — matches the old `server_vad`
  config's felt latency) and sends `input_audio_buffer.commit` itself on
  detected stop, reusing the existing calibrated `_mic_gate_ref`. Verified
  live before shipping: commit alone produces a transcript, and multiple
  commits work correctly within one connection. The now-dead
  `input_audio_buffer.speech_started`/`speech_stopped` branches are removed
  from `_handle_engine_message`.
- Added `TRANSCRIPTION_PROMPT` — this fork never sent an OpenAI transcription
  prompt at all before; the Mac fork always has.

### Notes

- Keywords are a *hint*, not a guarantee, on both engines — verified live:
  the shared list fixed "Annabel" → "Annabelle" but did not fully correct
  a synthetic call sign in the same test. Documented in CLAUDE.md and
  README so this isn't oversold. Same feature as the Mac fork v3.22.13.

## v3.22.12 — 2026-09-17

### Notes — version-number alignment only, no functional change

The Mac fork ended up at v3.22.12 after discovering its `feat/gemini-stt-
engine` branch had already been merged into its `main` weeks ago and had
kept diverging unnoticed all session (two independent fixes for the same
bugs, one pair even colliding on the same version number with different
content, plus two older fixes -- macOS Keychain `SecretRef` resolution
and an ARM ffmpeg-path fix -- the branch never had). Reconciling that cost
one extra version number on the Mac side that this fork never needed.

Audited every Mac daemon.py commit since the last confirmed-synced point
(v3.21.8) against this fork's actual code, not just commit titles, before
bumping: the two Mac-only fixes above are legitimately platform-specific
(macOS Keychain has no Linux equivalent; this fork never uses ffmpeg at
all -- confirmed zero references, its ElevenLabs path requests raw PCM
directly) and every other fix already exists here as its own independent
port. Bumped to 3.22.12 purely to keep the version number matching across
forks -- there is nothing new in this file.

## v3.22.11 — 2026-09-17

### Added
- **Pre-commit quality gate + repo-local `CLAUDE.md`.** `.githooks/pre-commit`
  runs `ruff check --select F821,E9` (undefined names, syntax errors) on
  staged Python files and blocks the commit on a hit. It exists because of
  the `load_gemini_key` bug fixed in v3.22.6 — called in `main()` but never
  defined, a `NameError` on every startup for 6 versions, undetected because
  nothing exercised that code path — and because the Mac fork independently
  shipped the same class of bug once too (v3.21.0, a bare `time.monotonic()`
  with no top-level `import time`). Both are syntactically valid Python;
  `py_compile` can't catch either. Activate once per clone with
  `git config core.hooksPath .githooks` — this file is tracked, so it
  survives cloning, unlike `.git/hooks/`. (`.claude/` stays fully gitignored
  per the existing policy, so there's no `PreToolUse` auto-activation here —
  the `git config` step is a manual, one-time command; `CLAUDE.md` says so
  plainly.) `CLAUDE.md` also documents the two-fork version-lock convention
  and — specific to this fork — that it has shipped multiple bugs only a
  live Pi run would catch, so the hook is a floor, not a substitute for an
  actual boot on real hardware. Same tooling change as the Mac fork v3.22.6
  / v3.22.7 (that fork's `.claude/` policy landed a version later, once this
  repo's `60c6390` made the right call clear).

## v3.22.10 — 2026-09-16

### Changed
- **ElevenLabs voice switched from Rachel to Lily, and the model from `eleven_multilingual_v2` to `eleven_v3`.** The Pi's primary TTS voice is now `pFZP5JQG7iQjIQuC4Bku` ("Lily - Velvety Actress") on `eleven_v3` — the same voice and model the Mac fork has been using — so the two devices now sound identical on Chinese and mixed replies instead of speaking in two different English-native voices. Since ElevenLabs serves effectively every Chinese/mixed reply (the Edge/OpenAI/Piper tiers below it only run when it fails), this is the voice actually heard day to day. Constants only; no logic changed.

### Notes
- **Verified before shipping, because the failure mode here is silent.** The Pi requests `output_format=pcm_22050` with `Accept: audio/pcm` (no MP3 decode step, unlike the Mac), and a model that rejected PCM would make `_elevenlabs_tts()` return `False` and drop the whole chain to Edge TTS — a different voice, no error, nothing in the journal. Probed the live API with the Pi's own key: Lily + `eleven_v3` + `pcm_22050` returns HTTP 200 (222 KB of PCM for a 20-char sample), as does the Rachel/`eleven_multilingual_v2` baseline. `pcm_16000` and `pcm_24000` also work. `pcm_44100` returns HTTP 403 `subscription_required` (Pro tier and above) — not used by the Pi, but worth knowing before raising `PIPER_SAMPLE_RATE`.
- The Mac fork already runs Lily on `eleven_v3`; this change removes a voice divergence rather than introducing one. Its `SAY_VOICE_ZH`/`SAY_VOICE_EN` offline tier remains Mac-only, and the Pi's Piper tier remains Pi-only — the forks' chains are mirror images at the bottom, unchanged here.
- Companion doc fix, outside this repo: `~/.openclaw/workspace/AGENTS.md` claimed the Pi ran OpenAI `gpt-4o-transcribe` (stale since v3.22.0 — it runs Gemini) and described Piper as the TTS engine with Chinese "auto-selected when reply is >20% CJK". `_is_chinese_text()` is `any(_is_cjk(c) for c in text)` — a **single** CJK character routes the whole reply to the network chain, not a percentage. Both corrected.

## v3.22.9 — 2026-09-16

### Changed
- **Language-gate rejections now log at `info`, not `debug`.** A transcript dropped by the EN/ZH gate or the whitelist gate was invisible in the journal at default log level, so the symptom was an utterance that passed the owner check and then simply drew no reply — indistinguishable from the agent ignoring you. Both drop paths now report at `info`; the message text is unchanged and there is no behavioural change. This is the exact failure mode that hid the v3.22.8 Chinese-punctuation bug: the gate was discarding every Chinese sentence containing `？` `。` `，` `！` and logging nothing to say so, which is why it presented as "RTT ignores Chinese" rather than as a filter rejection.

### Notes
- Log-level change only. Ported to the Mac fork as v3.22.4 so the shared core stays aligned.

## v3.22.8 — 2026-09-16

### Fixed
- **Speaking Chinese to RTT did nothing: the EN/ZH language gate silently discarded every Chinese sentence that contained Chinese punctuation.** `_is_english_or_chinese()` accepted only ASCII, CJK ideographs (`0x4E00–0x9FFF`, `0x3400–0x4DBF`) and whitespace — so `？` (U+FF1F, Fullwidth Forms), `。` (U+3002, CJK Symbols and Punctuation), `，` (U+FF0C) and `！` (U+FF01) hit the catch-all `return False` and the whole utterance was thrown away. Almost every spoken Chinese sentence ends in one of those, so Chinese appeared completely non-functional while English (whose `?` is ASCII) worked normally. Chinese *transcription* was never at fault — Gemini's transcripts were accurate; the text was dropped after the owner check, which is why the journal showed `Voice check PASS` followed by silence. Two things hid it: the drop logs at `log.debug` (invisible at default level), and punctuation-free input (`你好`) passed, so the failure looked intermittent. Reported from live use 2026-09-16.
  Fix ports the Mac fork's `_is_english_or_chinese()` verbatim (byte-identical, verified), which short-circuits on `has_cjk` and accepts the CJK-punctuation/fullwidth blocks (`0x3000–0x303F`, `0xFF00–0xFFEF`) before the accented-Latin reject. Also raises the pure-Latin langdetect threshold from ≥2 to ≥3 words and moves its rejection log from `info` to `debug`, both as on the Mac. Verified against the actual transcripts from the affected session plus Japanese/Korean/Arabic/Cyrillic negatives — 14/14 expected outcomes.

### Notes
- Pi-only port; **the Mac fork never had this bug** — it has carried the fixed implementation all along, which is why this is a port rather than a shared fix. Worth remembering as a general lesson: the Pi's `_is_english_or_chinese()` had silently diverged from the Mac's.
- Pre-existing cosmetic nit carried over verbatim for parity: the `all_ascii` local is assigned but never read, in both forks' copies of this function.
- The drop path itself (`log.debug("Dropped non-EN/ZH…")` in the transcript handler) is still debug-level, so future gate rejections remain invisible in the journal — raised separately, not changed here.

## v3.22.7 — 2026-09-16

### Fixed
- **The wake log line named the wrong STT engine.** Every wake printed `Wake signal received — reconnecting to OpenAI…` regardless of which engine was configured, so a Gemini session was reported as OpenAI in the journal — most misleading exactly when reading the journal to diagnose an STT problem. It now reports the real engine once `_resolve_stt_engine()` has run: `Wake signal received — connecting to the GEMINI STT engine…`, using the same `.upper()` label idiom as v3.22.3's auto-sleep line. The message could not simply be made dynamic in place — it sits *before* the engine is resolved and would have had to guess, which is precisely how the hardcoded "OpenAI" got there.

### Notes
- Pi-only. The Mac fork still hardcodes the equivalent line (`Wake received — reconnecting to OpenAI…`); worth porting back. This is the wake-side twin of v3.22.3, which fixed only the auto-sleep side.

## v3.22.6 — 2026-09-16

### Fixed
- **The daemon could not start at all: `load_gemini_key()` was called but never defined, so every run of v3.22.0–v3.22.5 died with `NameError: name 'load_gemini_key' is not defined`.** `main()` calls it unconditionally at startup (right beside `load_openai_key()`), so this was not a Gemini-only or edge-case failure — *any* start, on any config, crashed before the engine was ever resolved. Because the systemd unit sets `Restart=no`, the service then stayed down rather than crash-looping, making the failure look like "RTT silently stopped" instead of a startup error. The v3.22.0 port took the call site from the Mac fork but not the function itself; the Mac has always had it, which is why the fork was unaffected and the gap went unnoticed. An AST sweep of all 8,177 lines confirms it was the only undefined name in the file.
- **`load_openai_key()` still raised when no OpenAI key was configured, contradicting the v3.22.0 changelog and breaking Gemini-only installs.** v3.22.0 was supposed to make the loader permissive so the daemon could default to Gemini for users without an OpenAI key; that change was never ported either, so a Pi with only a Gemini key exited with `No OpenAI API key at talk.providers.openai.apiKey`. Both loaders now share a ported `_resolve_provider_api_key(cfg, provider)` helper (the Mac fork's), which resolves `file` and `store` SecretRefs and returns `""` when the key is unset or unresolvable. A missing key for the *selected* engine is still fatal — `main()` already guards that with a clear error and `sys.exit(1)` — so the guard moved to the right layer rather than being lost.
- **`--stt-engine` was silently ignored.** argparse defined it and `main()` read it into `_cli_stt_engine`, but the entrypoint never passed `args.stt_engine` through, so the parameter always fell back to `None` and the CLI override documented in README/Deployment.md did nothing. The entrypoint now passes it, matching the Mac fork. Engine selection via `rtt_stt_config.json` and key availability was unaffected.
- **`_openai_tts()` would call the API with an empty bearer token** once the loader went permissive; it now returns `False` immediately so the TTS chain falls through to Piper. (`_openai_tts_key` is cached lazily, so a `""` result previously stuck and re-attempted a doomed 401 on every Chinese segment.)

### Notes
- Pi-only release — the Mac fork already had `load_gemini_key()` and the permissive loader, and already passed `--stt-engine`. Nothing to port back.
- Unrelated cosmetic leftover, unchanged here: `--stt-engine`'s help text advertises `openai,gemini` / `gemini,openai` / `auto` forms that `_resolve_stt_engine()` does not implement — it accepts only `openai` or `gemini`, and anything else falls through to the OpenAI branch while still being reported on the dashboard. Identical on the Mac.

## v3.22.5 — 2026-09-16

### Changed
- **Installer + Deployment.md now support Gemini-only, OpenAI-only, or both STT providers.** Installer step 5 is an interactive choice menu — `[1] OpenAI Realtime / [2] Gemini Transcribe Live / [3] Both / [4] keep existing` — instead of an OpenAI-only prompt: each key is entered with hidden input, format-checked (`sk-...` / `AIza...`, override confirm), and verified against the provider API (best-effort; `401`/`403` keys are refused and not saved; offline installs continue with a warning). Existing keys prompt "Enter to keep, or paste a replacement". With both keys you pick the default engine and the other is written as the fallback; the engine choice goes to `~/.openclaw/workspace/rtt_stt_config.json` (v3.22.4's daemon-owned file — the installer never writes `talk.stt` to `openclaw.json`). Lenient like before: warns and continues if no key is configured. Deployment.md restructured to match (§3.1 provider keys, §3.2 engine selection, §4 step list). Same change as the Mac fork v3.22.5.

## v3.22.4 — 2026-09-16

### Changed
- **STT engine settings moved out of `openclaw.json` into the daemon's own config file: `~/.openclaw/workspace/rtt_stt_config.json`** (same shape the old `talk.stt` block used). OpenClaw's TalkSchema has no `stt` key, so keeping the block in `openclaw.json` caused a recurring mess: the gateway **stripped it on every config rewrite** (silent STT revert on next daemon restart), **blocked config hot-reloads** while it was present, and `openclaw models status` / `config validate` **hard-failed** with "Unrecognized key: stt". Resolution priority unchanged: CLI `--stt-engine` > `rtt_stt_config.json` > legacy `openclaw.json` `talk.stt` (still read for unmigrated configs) > key-availability auto > openai. Same fix as the Mac fork v3.22.4.

## v3.22.3 — 2026-09-15

### Fixed
- **Auto-sleep log line names the actual STT engine** (`_active_stt_engine`) instead of a hardcoded "disconnecting from OpenAI" (predates Gemini support). Same fix as the Mac fork v3.22.3.

## v3.22.2 — 2026-09-15

### Fixed
- **`_cli_stt_engine` was never declared** — v3.22.0 read it in `_resolve_stt_engine()`, the dashboard template, and `main()`, but the module-level declaration was missing, so the first engine resolution raised `NameError` and the daemon would crash-loop on startup (compile-only checks didn't catch it; still awaiting a live Pi test).
- **Dashboard `#dp` STT label now shows the resolved engine** (`_active_stt_engine`, set by `main()` each session) instead of only the CLI flag — a config-selected Gemini session previously displayed `STT: openai`. Same fix as the Mac fork v3.22.2.

## v3.22.1 — 2026-09-15

### Fixed
- **Gemini engine auto-sleep reconnect loop.** `GeminiTranscribeSession._connect_and_run`'s internal reconnect loop (for the 10-min proactive reset) never checked sleep state: when auto-sleep fired, `_idle_watcher` closed the socket and the loop reconnected immediately, re-firing the idle watcher ~every 30 s while asleep ("Auto-sleep after N min idle" spam, endless Gemini reconnects). The loop now returns to `main()` when `_idle_disconnected` is set, so the daemon holds at the wake gate like the OpenAI engine. Same bug and fix as the Mac fork v3.22.1 (`_sleep_requested` there).

## v3.22.0 — 2026-09-15

### Added
- **Gemini 3.5 Transcribe Live as an alternative / fallback STT engine.** Same `BaseVoiceSession` refactor as the Mac fork: shared mic capture, wake/sleep phrases, owner-only speaker verification, and agent routing, with engine-specific `OpenAIRealtimeSession` and `GeminiTranscribeSession` subclasses. Engine selection follows CLI `--stt-engine`, then `talk.stt.provider/fallback` in `openclaw.json`, then whichever API key is available, defaulting to OpenAI. Gemini uses the raw v1alpha WebSocket, 24 kHz capture downsampled to 16 kHz per chunk, `realtime_input` audio, `voiceActivity` ACTIVITY_START/ACTIVITY_END for owner-only segment capture, `inputTranscription` finals, and a proactive reconnect at 9 minutes to stay ahead of the ~10-minute session cap. Custom vocabulary is built at startup from the agent name, `OpenClaw`, and `talk.stt.vocabulary`. The dashboard `#dp` panel now also shows the active STT engine.

### Changed
- `load_openai_key()` is now permissive: it logs a warning and returns `""` when no OpenAI key is configured, so the daemon can default to Gemini for users without an OpenAI key. A missing key for the *selected* engine remains fatal.

### Pi-specific
- Ported to PipeWire/ALSA capture, Piper TTS, OpenWakeWord, DTMF/HTTP controls, and the Pi-specific `_last_activity` idle timer. The deep-sleep DTMF handler now closes the STT WebSocket passed to `_send_mic` instead of the unrelated gateway `self._ws`.

## v3.21.8 — 2026-09-08

### Fixed
- **Speech-to-text (hearing) was dead: OpenAI Realtime rejected every connect with `3000 invalid_request_error.invalid_api_key`.** `openclaw.json` had been rewritten so `talk.providers.openai.apiKey` held a `{"source":"store","provider":"default","id":"OPENAI_API_KEY"}` SecretRef, but no such store provider exists — and `load_openai_key()` only resolved `source=="file"` refs, so it fell through and returned the reference **dict itself** as the bearer token. Every STT connect since then failed and retried every 5 s; the agent could not hear anything. Two-part fix: (1) the config ref was restored to the working `filemain` format; (2) `load_openai_key()` now also resolves `store` refs — trying the environment variable named by `id`, then the top level of every configured file-based secrets provider — and an unresolvable SecretRef now raises a clear error instead of ever being returned as the key. The underlying key was verified valid (`GET /v1/models` → 200); only the reference was broken. Also guards against any other unrecognized SecretRef shape. Kept in lockstep with the Mac fork (whose shared `_resolve_provider_api_key` helper gained the same `store` handling, fixing both its OpenAI and ElevenLabs loaders).

## v3.21.7 — 2026-09-08

Kept in lockstep with the Mac fork's v3.21.7.

### Changed
- **The dashboard `#dp` device panel's trailing slot now shows the live TTS engine instead of a redundant Owner-only/Everyone label.** The `👤 Owner Only` / `Everyone` nav button directly above the panel already signals that state (and highlights green when owner-only is active), so the panel's `👤 Owner-only` text was duplicating it. That slot now reads `🗣 TTS: <engine>` — brightened (teal, bold) while speaking, dimmed to the last-used engine when idle (`—` before the first utterance). `_synthesize()` records the winning engine in a new module global `_last_tts_engine`; `_dashboard_dynamic()` renders it, so it updates live over the existing 3 s `/dashboard-frag` poll. No layout change beyond the swapped slot. Adapted (not cherry-picked) from the Mac fork: this fork's `_synthesize` mixes tiers per script-segment (a ZH clause via ElevenLabs alongside an EN clause via Piper), so the engine label reports the **highest tier** that produced audio this call (`ElevenLabs > Edge > OpenAI > Piper`), where the Mac fork just takes last-wins over its whole-text chain.

## v3.21.6 — 2026-09-07

### Fixed
- **A `/speak` readout queued while Five's reply was still streaming was never read aloud — and every later player deadlocked.** The `/speak` handler sets `_speak_used_this_turn`, which makes `_consume_stream()` skip `speaker.final(reply)` at chat-final so the reply isn't double-spoken — but nothing ever told the turn's `StreamingSpeaker` it was finished. Its synth worker only breaks on an empty queue once `_final_given` is set, and its playback worker never receives the `"end"` item — so both spin forever, and the playback worker holds `_speak_lock` for the rest of the process's life. The queued `/speak` text waits on that lock forever (observed live: a 3116-char news roundup queued at 21:42 was still silent 10+ minutes later, `_is_speaking` stuck true with the dashboard's "Five is speaking…" banner up, and a third worker thread still waiting on the lock). `StreamingSpeaker` gained `abandon()` — sets `_final_given` so the workers drain what's already queued (the text streamed before the `/speak` arrived still plays) and exit cleanly — and `_consume_stream()` calls it in the `_speak_used_this_turn` branch at chat-final. The timeout branch already had the equivalent via `reset()`.
## v3.21.5 — 2026-09-07

Kept in lockstep with the Mac fork's v3.21.5 — docs only.

### Docs

- **OpenClaw wiring instructions pointed at the retired `TOOLS.md`.** `README.md` and `Deployment.md` told the operator to add the `/speak` capability note to the agent's `TOOLS.md`. OpenClaw 2026.8 retired that file; local tool notes now live in the `## Tools` section of `AGENTS.md`, and `openclaw doctor --fix` migrates an existing `TOOLS.md` in place (runs the same on Raspberry Pi OS as anywhere else). Both docs now say `AGENTS.md` → `## Tools`, with a legacy-workspace note. Installer was never affected — it doesn't write the snippet.

## v3.21.4 — 2026-09-07

Version-number alignment with the Mac fork's v3.21.4 — **no functional change here.** That release adds a top-level `import time` the Mac fork was missing, which crashed every streamed gateway reply with `NameError`. This fork has always imported `time` at module scope, so it was never affected.

## v3.21.3 — 2026-09-07

Version-number alignment with the Mac fork's v3.21.3 — **no functional change here.** That release anchors the Mac fork's read-along highlight to the wall clock instead of a tick count so it stops drifting behind the audio on long replies; this fork's `_play_audio` already computes read-along position as `(monotonic() - _t0) * sr` (see the "Wall clock at process spawn" note in `_monitor_and_play`), so there was nothing to port.

## v3.21.2 — 2026-09-07

Kept in lockstep with the Mac fork's v3.21.2. The Mac fork's fourth fix
(its `speak()` lost `_speak_lock.release()` in the 3.21.0 refactor and
deadlocked the second consecutive `/continue`) does **not** apply here —
this fork kept the release, so only the three below were ported.

### Fixed

- **Barge-in during a streamed reply left the synthesis worker running.** A mid-reply interrupt stopped playback but never signalled `StreamingSpeaker`'s synth worker, so it kept calling `_synthesize()` on every remaining sentence — queuing audio nobody would play, and billing ElevenLabs/Edge for any Chinese runs — for as long as the reply had left. The playback worker's interrupt path now sets `_gen_stop` and drains the queues; at most one already-in-flight sentence completes.
- **A long or quiet streamed reply could interrupt itself on its own echo.** `_play_audio`'s per-tick coupling EMA was allowed to drift downward, and the streaming pipeline hands each sentence's ending `coupling_now` to the next sentence as its skip-guard threshold basis — so the barge-in threshold ratcheted down sentence over sentence until the speaker's own output tripped it. `coupling_now` is now floored at the guard's honest measurement (the per-tick-loudness gate added earlier only reduced how often it drifted; it didn't stop the cross-sentence ratchet). The EMA may still rise for genuinely louder passages.
- **`/continue` and `/replay` with nothing paused now log the no-op** instead of silently redirecting to the dashboard.

## v3.20.1 — 2026-09-05

Kept in lockstep with the Mac fork's v3.20.1.

### Fixed
- **`_ptt_open()` could flood the log with an identical warning every 3 seconds.** The `_radio_hotplug_watcher` calls `_ptt_alive()` on a 3s loop; when a radio interface is plugged in but its serial port won't open (permissions, a missing `dialout` group membership, a flaky adapter), `_ptt_alive()` retries `_ptt_open()` every tick and each call logged `<iface> PTT unavailable (…) — PTT disabled`. `_ptt_open()` now logs the reason at `warning` **once per failed streak** (new `_ptt_unavail_logged` flag, cleared on a successful open) and at `debug` — below the daemon's log level — thereafter. Narrower on Pi than on Mac: Pi's `_ptt_alive()` already guards the retry on `find_radio_port()` returning a port, so the "no radio attached at all" case only logged once at startup and was never the flood source here.

## v3.21.1 — 2026-09-06

### Added

- **POST `/speak` — OpenClaw can now push long text to the speaker reliably.** The local-only `/speak` endpoint previously accepted text only via the URL query string (`?text=...`), which mangles `&`, `#`, `+` and other characters that appear in real news copy, and was undocumented for the agent. It now also accepts the text in the request body — form-encoded `text=...` or raw UTF-8 — so an OpenClaw agent can read out a gathered news roundup with `curl -s -X POST --data-urlencode "text=<copy>" http://127.0.0.1:19000/speak`. GET still works unchanged. The endpoint works even while RTT is in auto-sleep. Documented for the agent in `~/.openclaw/workspace/AGENTS.md`.
- **README.md / Deployment.md readout sections updated to the POST syntax** — both still showed the old GET-only `?text=` + manual-URL-encode curl one-liner and a "keep it to a spoken-length summary" caveat; the embedded `TOOLS.md` snippet installers copy into the agent workspace now uses `--data-urlencode`, notes long text streams (reading starts within the first sentence or two), and links the same 127.0.0.1:19000 endpoint.

## v3.21.0 — 2026-09-06

### Added

- **Output-latency compensation for the read-along (Pi only).** The dashboard word-highlight ran ~400–550 ms ahead of the audio because the tick is wall-clock based from playback start and ignores output-device latency. The playback tick now subtracts the per-device latency (`_output_latency_ms`), measured by a new **Latency test** button on the Calibration page (`/speaker-cal/latency-test`: a 0.3 s chirp played via paplay, recorded from the raw mic, FFT cross-correlated). Measured true latency ~87–140 ms depending on capture path; the value persists to `~/.openclaw/workspace/rtt_output_latency.json` and `RTT_OUTPUT_LATENCY_MS` overrides it.
- **Streaming TTS — the reply starts being spoken while OpenClaw is still writing it.** The daemon no longer waits for the complete reply (chat-final) before synthesizing: a new `StreamingSpeaker` consumes the gateway's incremental `assistant` stream events and starts voicing the reply as soon as a configurable start threshold is met, overlapping generation with speech. On a live test the first text arrived at 3.19s but TTS only began at 4.59s (after chat-final); with streaming, speech can start at the first threshold-crossing rather than at the end. The new pipeline reuses the existing synthesis and playback machinery, refactored into two shared halves — `_synthesize()` and `_play_audio()` — so `speak()` keeps its exact previous behavior for `/speak`, `/continue`, `/replay`, wake confirmations, and one-off readouts.
  - New `GatewayClient.ask_stream()` async generator: races the gateway's stream queue against the reply future and yields `("delta", data)` events, then `("final", text)` resolved with the exact same fallbacks as `ask()` (chat-final → assistant stream → status-token → chat.history → stale-reply rejection). Codex `message`-tool turns (no streaming) fall through to today's whole-reply path automatically.
  - `TTS_MAX_SENTENCE` (env `RTT_TTS_MAX_SENTENCE`, default 500 chars) caps how long a single long sentence can stall the pipeline — the buffer flushes at the last clause boundary.
  - `replace` stream events (model rewrites its answer) reset the speaker mid-turn and re-arm it for the new text.

### Changed

- **New `RTT_TTS_START` environment variable** controls when TTS first starts on a reply (parsed once at startup; see the systemd unit for how the Edge-TTS script path is injected):
  - `sentence` (default) — wait for one complete sentence before starting speech.
  - `time:N` — start after N seconds of streamed text.
  - `chars:N` — start once N characters have accumulated.
  - `words:N` — start once N words have accumulated.
  After the first release, the pipeline flushes on sentence boundaries as they complete, so a long reply keeps flowing.
- **Live "now reading" cue on the dashboard.** A `#nowreading` panel (outside the 3s-polled `#log`) streams the current speaking position from a new `/speech` SSE endpoint: the sentence being read with the in-progress word highlighted, plus a progress bar (`pos/tot`) that trails the live reply text by however long synthesis+playback takes. Shown for streamed replies and manual readouts (`/speak`, `/continue`, `/replay`) alike.
- **Voice barge-in still works across streamed sentences.** The playback worker measures the mic↔speaker coupling on the first sentence's guard and passes it to subsequent parts (`skip_guard`), so barge-in is never deaf for 2s at the start of each sentence, and an `on_tick` callback reports read-along position ~20 Hz.
- **`speak()` refactored** into `_synthesize()` (markdown strip → per-script split → TTS chain → concatenation → volume) + `_play_audio()` (PTT routing/keying, coupling monitor, Continue/Replay bookkeeping, auto-reduce) with no behavior change; the streaming pipeline reuses both. `_synthesize` gained `pad_lead`/`pad_tail` so streamed sentences don't get a 600 ms gap between them — only the first sentence is lead-padded and the last tail-padded.

## v3.20.0 — 2026-09-02

Kept in lockstep with the Mac fork's v3.20.0.

### Added

- **Edge TTS as a network TTS tier for Chinese/mixed replies.** The chain for text containing Chinese is now **ElevenLabs → Edge TTS → OpenAI TTS → Piper** (was ElevenLabs → OpenAI → Piper). Edge TTS is the [edge-tts skill](https://github.com/w2ayz/openclaw-edge-tts): free, no API key, native `zh-CN-XiaoxiaoNeural` / `en-US-AriaNeural` neural voices — for a bilingual user that beats OpenAI's English-accented Mandarin, and it's a free tier ahead of paid OpenAI TTS. New `_edge_tts()` splits by script and voices each run natively; `_edge_tts_seg()` handles one run. Edge emits MP3, decoded to WAV via `mpg123` (new apt dependency, ~100 KB) then resampled to `PIPER_SAMPLE_RATE` like the OpenAI TTS path. **Pure-English replies are unchanged** — they still go straight to the offline Piper `en_US-lessac-medium` voice; Edge only enters on the Chinese/cloud path.
  - Script path resolved by `_resolve_edge_tts_script()`: `$RTT_EDGE_TTS_SCRIPT` (set by the installer in the systemd unit) → sibling `skills/edge-tts/scripts/tts-converter.js` → `$OPENCLAW_WORKSPACE/...` → official `~/.openclaw/workspace/skills/edge-tts/...`. Missing skill or Node → the tier is silently skipped.
  - `RealTimeTalk-install-pi.sh` adds `mpg123` to the apt list, resolves the edge-tts skill, installs `nodejs`/`npm` + the skill's `npm` deps if the skill is present (warns and continues if not), and writes `RTT_EDGE_TTS_SCRIPT` into the systemd unit.

### Changed

- **Auto-sleep (10 min idle) is now text-only.** `_idle_watcher` no longer speaks "Going to sleep." — it just writes the `Auto-sleep after N min idle…` line to the dashboard log and flips the state to **SLEEPING**. The spoken line fired during quiet time (often an empty room) and was more startling than useful.

## v3.19.0 — 2026-08-30

Skips 3.18.1 to stay aligned with the Mac fork — that version was a Mac-only wrapper-app rename (`ZeebotTalk.app` → `RealTimeTalk.app`) with no Pi equivalent.

### Added

- **`RealTimeTalk-toggle.sh disable` / `enable`** — a persistent mic kill-switch. `disable` runs `systemctl --user disable --now openclaw-realtimetalk` (stopped **and** no autostart on next login/boot, unlike `stop` which comes back) and verifies systemd reports the unit inactive before returning. `enable` runs `systemctl --user enable --now` and polls `/status` until the daemon answers. `status` now also prints the unit's enabled/disabled state. No process-reaping needed — systemd tears down the whole service cgroup (the Mac fork needs this because its wrapper app could orphan the daemon). Deployment.md §9 gains a "Disabling RealTimeTalk (make it inert)" section.

## v3.18.0 — 2026-08-28

Kept in lockstep with the Mac fork's v3.18.0 — same change, released on both at once (Pi was on 3.17.1, Mac on 3.17.0; both land on 3.18.0).

### Changed

- **`/voice-enroll`: "Clear this device's profile" is now split out of the Save/Test row into its own red-bordered "Danger zone" card**, with a line spelling out the cost of clearing (re-recording all three samples). It previously sat immediately next to Save.
- **Clearing a profile now confirms inline instead of via a native `confirm()` dialog.** Clicking Clear (active profile, or the "Other enrolled devices" row) replaces the button in place with a "Delete the enrolled … voice profile? This can't be undone." prompt and explicit **Yes, clear** / **Cancel** buttons; only "Yes, clear" hits `/voice-enroll/clear?target=…`. Native `confirm()` dropped partly because it can hang headless/automated browser sessions.

## v3.17.1 — 2026-08-20

### Changed

- **`/voice-enroll` now shows only the currently-active profile**, matching the Mac fork's enrollment UI. Previously both the Mic and Radio profile cards (each with their own Sample 1/2/3 recording controls) rendered stacked on the page at all times, pushing Save/Test/Clear for whichever one you actually wanted out of easy reach. Now the page shows one full card — Mic or Radio, whichever device PipeWire currently has as the default source — labeled with its real device name (e.g. "RTT AGC Mic (WebRTC)"), with Save/Test/Clear combined into a single row right under the samples. The other profile (if enrolled) collapses to a one-line entry under "Other enrolled devices" with just a Clear button; switch which one is active via the Calibrate page's Radio toggle before recording to enroll the other.
- **Text referring to the agent by the fixed name "Five" replaced with generic "AI Agent" phrasing** across README.md, UI-BUTTONS.md, and code comments in RealTimeTalk-daemon.py — the agent's actual name is configurable per-install (`--agent-name`), so prose examples and comments shouldn't imply one fixed name. Deployment.md's literal historical-default-value mentions (`Five` as the pre-v3.11.0 fallback) were left as-is since those describe real config behavior, not identity text. No functional/config changes — `AGENT_NAME`-driven runtime text (spoken prompts, dashboard banners) already used the configured name dynamically before this change.

## v3.17.0 — 2026-08-20

### Changed

- **Voice barge-in threshold lowered.** `_SAFETY` (the multiplier applied to measured self-echo to set the interrupt threshold) dropped from `3.5` to `1.8`, matching the Mac fork's own tuned `INTERRUPT_SAFETY`. Headless operation means voice is often the only way to interrupt a reading — 3.5 measured a live threshold of ~19,000+ and still didn't catch a deliberate spoken interrupt attempt; 1.8 does (confirmed live: `Speech interrupt — stopping TTS (peak=11792 thr=7722)`), while still leaving roughly a 2× margin over measured self-echo in testing so far. Different hardware than the Mac fork this value was copied from (USB speaker + separate mic vs. built-in), so keep half an eye out for false self-interrupts on long readings.

### Fixed

- **A queued item could auto-play over an unresolved pause and wipe it.** Two `speak()` calls close together (e.g. `/speak` news content, then Echo's own reply queued right behind it) serialize on a lock; if the first got interrupted, the second would start the instant the lock freed, finish normally, and its own cleanup (`_paused_speech = None` on non-interrupted completion) cleared the still-unresolved pause from the first — making the Continue/Replay/Cancel buttons vanish before anyone could use them. `speak()` now holds any new call behind the lock while `_paused_speech` is set, re-checking after each acquisition (not just once) so a call already queued when the interrupt lands can't slip through; `/continue` and `/replay` clear the pause themselves before their own call so a legitimate resume isn't blocked, and Cancel releases anything waiting.
- **A voice-triggered reply could get read aloud twice.** After using `/speak` to read something (e.g. news) on a voice turn, Echo's own normal reply for that turn was *also* spoken automatically — first as a full recap of the same content, then (after a prompt fix) as a short "sent to RTT, reading now"-style line, but *any* non-empty reply on a voice turn gets voiced, not just a long one, so it kept duplicating. Now tracked structurally: `_speak_used_this_turn` records whether `/speak` fired during the current turn, and if so the turn's reply is logged to the dashboard as a de-emphasized status line (same styling as other system/meta entries) instead of being spoken — no more relying on prompt discipline to avoid it.
- **Mic audio wasn't muted (at capture time) during `/speak`/Continue/Replay playback.** Only `self._busy` gated whether mic input got forwarded to OpenAI's transcription API, and those three paths never set it (unlike a normal reply), so Five's own voice kept getting streamed and transcribed — wastefully, though harmlessly, since a separate downstream check (`_is_speaking`) already discarded any resulting transcript before acting on it. Mic callback now also checks `_is_speaking` directly, closing the gap for all speaking paths without touching `_mic_level_current` (updated earlier in the same callback), so voice barge-in during any of them is unaffected.

## v3.16.0 — 2026-08-19

### Added

- **Continue / Replay / Cancel buttons** on the dashboard's paused banner, replacing the old single Continue link (which actually restarted from the top despite its name). Continue now does a real resume: `speak()` estimates how far into playback it got when interrupted (from the same 50ms-tick position the barge-in monitor already tracks), maps that to a character offset in the text, and rounds back to the start of whichever sentence was in progress (`_sentence_start_before()`) — so it picks up close to where it left off instead of replaying everything. Replay plays the whole message again from the top (the old Continue behavior). Cancel discards the paused state with no replay. Deliberately not named `/restart` — that path already exists (nav bar) for restarting the RealTimeTalk daemon itself via `systemctl`, and since `do_GET`'s `elif` chain matches whichever handler is defined first, reusing it would have silently shadowed the new route.

### Fixed

- **`/speak` ignored Stop.** The endpoint called `speak()` without `interruptible=True`, so long OpenClaw-triggered readouts played via a plain blocking `subprocess.call()` that never checked the interrupt flag — Stop set the flag but nothing was watching for it. Now passes `resumable=True, interruptible=True`, matching the main conversational reply.
- **Two concurrent `/speak` calls raced on shared state.** `_is_speaking` and `_http_interrupt` are single global flags; two overlapping `speak()` calls (e.g. two `/speak` requests close together) could have the shorter one's `finally` clear `_is_speaking` while the longer one was still playing, hiding the Stop button mid-reading and leaving `/interrupt` targeting whichever playback happened to still be polling the flag. `speak()` is now serialized behind a module-level lock so a second item waits for the first to fully finish before it starts.
- **Stop was silently deferred for the first 2 seconds of any reply.** The acoustic-coupling calibration guard's `continue` skipped straight past the `_http_interrupt` check for its full `_GUARD_TICKS` window, so clicking Stop early did nothing until the guard ended. The explicit interrupt check now also runs during the guard window; only the mic-based auto-barge-in threshold stays gated by it.
- **Paused banner never appeared while the device was asleep.** It required `active` (voice-listening state) in addition to a saved pause, but `/speak` readouts — and their interruptions — happen regardless of listening state, and RTT boots asleep by default. Banner now shows on `paused` alone.
- **Continue/Replay silently no-op'd.** Both routed playback through `sess._resume_from_http()`, which needs a live `RealtimeSession`; `session_ref[0]` is `None` until the device has actually been woken once, so any `/speak` readout interrupted while asleep (the common case) made both buttons do nothing with no error. They now call `speak()` directly in a plain thread, the same pattern `/speak` and `/cancel` already used, with no session dependency. `_resume_from_http()` removed as dead code.

## v3.15.0 — 2026-08-19

### Added

- **`/speak?text=...`** — a local-only (127.0.0.1/::1 only) endpoint that pushes arbitrary text through the normal `speak()` TTS pipeline on demand, independent of the voice conversation flow. Lets another process on this machine — an OpenClaw agent, a script — read results back through RTT's voice instead of as text (e.g. "look into X and read me what you find"). Ported from the Mac fork's v3.15.0 feature (its own `_json`-shadowing bug, from a local `import json as _json` alias used elsewhere in `do_GET`, doesn't apply here since this port never introduces a helper named `_json`).

## v3.14.0 — 2026-08-18

Version-number alignment with the [Mac fork](https://github.com/w2ayz/openclaw-RealTimeTalk-mac)
— no functional changes here. Mac's own counter had raced ahead to
v3.14.0 largely from parity work already mutually ported between the two
forks this session (its DTMF remote control port at v3.13.0 catching up
to what Pi already had; the DTMF hold-ticks and Monitoring-state fixes,
both originated on Mac and already ported back here as v3.12.4/v3.12.5;
and the dashboard-flash fix, originated *here* as v3.12.6 and ported to
Mac). This repo jumps its own counter to match so `vX.Y.Z` means the
same release point on both platforms going forward.

One fix from Mac's v3.14.0 isn't ported here: a voice-enrollment
recording bug where its device self-heal logic wrote a fresh-subprocess-
resolved PortAudio device index directly into the same variable used to
open the live audio stream in-process, which can diverge once that
process's own device cache goes stale. This is specific to Mac's
`sounddevice`/PortAudio numeric-index device model — this repo resolves
devices by PipeWire name (`pactl`/`pw-cli`), not numeric indices, so the
same failure mode doesn't apply here.

## v3.12.6 — 2026-08-18

### Fixed

- **The dashboard flashed the whole page every ~3 seconds.** It kept itself live via `location.reload()` on a 3s timer, which re-fetched the page, its Google Fonts stylesheet, and repainted everything from scratch — visible as a periodic flicker, most noticeable on the state pill and conversation log. Replaced with a `/dashboard-frag` JSON endpoint (backed by a shared `_dashboard_dynamic()` helper, factored out of the old inline page-render code so both paths stay in sync) that the page now polls on the same 3s cadence and uses to patch just the state pill, nav buttons, device panel, device banner, and log in place — no navigation, no flash. The still-active "pause refresh while hovering a nav button" behavior was moved to event delegation (`mouseover`/`mouseout` on `document`) since the nav buttons themselves now get replaced on every refresh.

## v3.12.5 — 2026-08-18

### Fixed

- **`_handle_transcript()`'s belt-and-suspenders `_dtmf_force_active` handling (a duplicate of `_send_mic()`'s, for the unlikely case a transcript races the mic poll) had the same Monitoring-not-cleared bug fixed in v3.12.4, but only in `_send_mic()`.** Caught by comparing against an independent port of the v3.12.4 fix on the Mac fork, which fixed both call sites. Mirrored here.
- **The middle digit of a fast 3-digit DTMF sequence (e.g. `789` decoding as `7,9` with no `8`) could get silently dropped** — `_dtmf_listener` required a digit to decode identically for 3 consecutive polls (~150ms at its ~50ms chunk cadence) before accepting it, and a digit sandwiched between two tone transitions often didn't hold stable that long. Ported from an identical fix live-confirmed on the Mac fork: reduced to `DTMF_HOLD_TICKS = 2` (~100ms) — still enough to reject noise, but no longer squeezes out legitimate middle digits at normal keying speed. `dtmf_monitor.py` (the standalone training CLI) was intentionally left untouched, matching the Mac fork's scope — it runs with far less thread contention and isn't affected by this.

## v3.12.4 — 2026-08-18

### Fixed

- **DTMF wake (`123`) sent while in Monitoring state left the dashboard/status stuck showing Monitoring instead of switching to Active.** `_send_mic()`'s `_dtmf_force_active` handler set `self._active = True` but never cleared `self._monitoring`, so both flags stayed set simultaneously — every other path that transitions into Active (e.g. the openwakeword confirm-wake path) already clears `self._monitoring` first; this was the one path that missed it. Also cleared the persisted `_persist_monitoring` flag in the DTMF `123` handler itself, so the stuck state didn't survive a reconnect either.

## v3.12.3 — 2026-08-16

### Fixed

- **Mic↔radio AGC mode switches stopped actually reaching speech recognition, even though logs claimed success — a USB mic kept feeding STT/wake-word detection while the AIOC radio was supposedly active.** Root cause was two-layered. First, RTT routes all mic audio through a single virtual PipeWire source (`rtt_agc_source`) that gets re-pointed at either the radio or a fallback mic on mode switch, but the already-running wake-word listener and main STT capture streams (opened once via the ALSA "pipewire" device) never re-bind to a changed default source on their own — they just keep reading from whatever concrete node was live when they first connected. Second, and the actual trigger: `_apply_agc_profile()`/`_update_agc_capture_source()` also write a PipeWire config file (`~/.config/pipewire/pipewire.conf.d/99-rtt-agc.conf`) that PipeWire itself auto-loads an echo-cancel module from at its own startup, for resilience across a PipeWire restart — but every hot-swap's attempt to unload *that* module via `pactl unload-module` silently returned "Access denied" (live-confirmed 2026-08-16: it's a native `context.modules` entry, not a pulse-compat module, so only `pw-cli destroy` can remove it). Left alive, it produced a permanent, stale duplicate node under the identical name `rtt_agc_source` — and PipeWire/WirePlumber's default-source resolution was observed binding the daemon's real capture client to that *stale* node regardless of what the live-managed one was pointed at. Fixed by (1) falling back to `pw-cli destroy` when `pactl unload-module` fails on the config-loaded module, eliminating the duplicate-node collision at its source, and (2) adding a generation counter (`_mic_restart_gen`) bumped on every mode switch that the wake-word listener and main STT capture watcher now check, explicitly closing and reopening their stream to follow it — belt-and-suspenders in case a duplicate ever recurs. Verified live by toggling mic→radio→mic three times via the dashboard: exactly one `rtt_agc_source` node existed at all times (previously it doubled), and the daemon's actual capture stream migrated to the correct new node on every switch.

## v3.12.2 — 2026-08-15

### Fixed

- **EchoTest (`_playback_listener`/`_playback_worker`, the AIOC "on-air replay" dashboard toggle) fragmented real transmissions into unusable sub-second clips.** It shared `DTMF_COS_TAIL_S` (0.5s) as its squelch-open hangover with the DTMF digit decoder, which needs a tight tail for digit-boundary timing — but live-measured on a Baofeng HT, natural gaps between syllables/words during normal speech reached up to 0.55s, just over that hangover, so the listener kept closing the capture mid-sentence. Only the last fragment (if it happened to clear `PLAYBACK_MIN_SECS`) got queued and replayed; the rest were silently dropped. Gave the Playback listener its own `PLAYBACK_TAIL_S` (1.0s), decoupled from DTMF's.
- **EchoTest replays were far too quiet to be reliably heard**, even after the fragmentation fix restored full-length captures. Captured RX audio sits at whatever level the transmitting radio's speaker/data-out line produces (live-measured peaks ~1600 of int16 full-scale 32767, roughly -26 dBFS) — much quieter than Piper's normalized TTS output, which the same sink volume is tuned for. `_playback_worker` now normalizes each captured segment to a consistent target peak before transmitting (first pass: 90% target/20x gain cap, still measured a bit quiet in the field; raised to 97% target/32x cap).

## v3.12.1 — 2026-08-13

### Fixed

- **`_oww_wakeword_listener()`'s two-way version-compat fallback for loading `hey_jarvis_v0.1.onnx` still failed on some openwakeword 0.4.0 builds** — both the `wakeword_models=`+`inference_framework='onnx'` attempt and the `wakeword_model_paths=`+`inference_framework='onnx'` fallback pass `inference_framework` unconditionally, but on this build `Model.__init__` forwards unrecognized kwargs into an internal `AudioFeatures(...)` call whose constructor has no `inference_framework` parameter at all (its only supported format is onnx, so there's nothing to select) — both attempts raised the identical `TypeError: AudioFeatures.__init__() got an unexpected keyword argument 'inference_framework'`, silently disabling "Hey Jarvis" deep-sleep wake on affected installs (confirmed on a real Pi 5 install). Added a third fallback that drops `inference_framework` entirely on a second `TypeError`.

## v3.12.0 — 2026-08-13

Ported the applicable fixes from the Mac fork's v3.9.3 session
([`openclaw-RealTimeTalk-mac`](https://github.com/w2ayz/openclaw-RealTimeTalk-mac)),
which also bumps to v3.12.0 to align version numbers between the two going
forward.

### Changed

- **Owner-only mode now skips the wake-confirmation round-trip.** Previously every wake phrase — even in owner-only mode, where `_verify_speaker()` had already biometrically confirmed the speaker as the enrolled owner before the wake phrase is even evaluated — still got a "Yes?" and waited for a second confirming utterance. That confirmation step exists to filter unauthenticated false-positives, which doesn't apply once the voice is already verified; owner-only mode now activates immediately ("I'm listening.") on a verified wake phrase instead. Non-owner-only mode is unaffected — it still asks for confirmation, since there's no biometric check to lean on.

### Fixed

- **`strip_markdown()`'s backtick-stripping regex deleted the entire content of backtick-wrapped spans** instead of keeping the inner text, unlike the adjacent bold/italic regexes which correctly preserve it via a capture group. Since replies often wrap numeric values in backticks (e.g. `` `72°F` ``), this was silently erasing temperatures and other figures from spoken replies entirely.
- **The TTS self-interrupt threshold could decay below its own guard-measured baseline on long replies**, eventually low enough that an ordinary loud syllable falsely triggered a self-interrupt. Two compounding causes, both fixed: (1) the continuously-tracked coupling estimate learned from any tick louder than a flat 200-sample floor, including quiet passages where the mic/output ratio is dominated by room noise rather than real echo — now requires the tick's output to be comparably loud to the reply's peak (≥30%) before learning from it; (2) even with (1), the guard's initial measurement is a max-over-max ratio across a full 2s window, which is statistically always ≥ any single later per-tick sample, so continuous EMA tracking would still trend downward over any sufficiently long reply regardless of gating — the threshold can now still rise if echo genuinely gets louder later in a reply, but never drops below the guard's own measurement (`guard_floor`).

### Not ported (Mac-specific, doesn't apply here)

- **ElevenLabs switched to the primary TTS engine for all replies** (Mac v3.9.3) — Pi's design deliberately keeps Piper as the primary, fully-offline TTS engine for an always-on headless deployment; ElevenLabs/OpenAI stay fallback-only for Chinese. Not a bug fix, a platform-appropriate design difference.
- **CJK unit-reading fix for `_preprocess_units()`** (code-switching mid-sentence into English for °F/%/etc. in Chinese replies) — this workaround only exists on Mac because `eleven_v3` (its new primary TTS model) skips ElevenLabs' automatic text normalization. Pi still uses `eleven_multilingual_v2` (which normalizes automatically) as a Chinese-only fallback, and Piper's per-segment script-splitting already renders each language segment with the matching voice — Pi's architecture doesn't hit this bug class in the first place.
- **`INVALID_OUTPUT_DEVICES` blocklist for "LG ULTRAWIDE"** — a CoreAudio phantom-audio-endpoint quirk specific to a monitor on the Mac Mini's desk. No Pi equivalent.

## v3.11.0 — 2026-08-12

### Added

- **Configurable agent name and wake phrase via `--agent-name`/`--wake-phrase` CLI flags**, ported from the Mac fork ([`openclaw-RealTimeTalk-mac`](https://github.com/w2ayz/openclaw-RealTimeTalk-mac) v3.9.2). Every wake/sleep/monitor/owner-only-mode phrase set, plus all agent-name references in the dashboard, voice-enrollment pages, and log output, is now rebuilt from `--agent-name` at startup instead of the name being hardcoded as `Five` throughout the source. Defaults to `Zeebot` (matching the Mac fork and the wider OpenClaw convention) when the flag is omitted. `--wake-phrase` optionally overrides just the primary wake phrase (e.g. a custom phonetic respelling); `<name> wake up` is always kept as an additional recognised phrase alongside it. "Hey Jarvis" (the deep-sleep wake word) is intentionally **not** renamed — it's tied to openwakeword's pretrained `hey_jarvis_v0.1.onnx` model, not a phrase this daemon can substitute without training a custom model.
- **`RealTimeTalk-install-pi.sh` now prompts for agent name and wake phrase** and injects `--agent-name`/`--wake-phrase` into the systemd `ExecStart` line. Re-running the installer (e.g. after `git pull`) preserves whatever name/phrase is already in the existing service file as the prompt default — and for an install predating this feature (no `--agent-name` in the unit file yet), the prompt defaults to `Five` specifically, not the new `Zeebot` code default, so a routine re-run never silently renames a live deployment.
- **New `Deployment.md`**, adapted from the Mac fork's `DEPLOYMENT.md`: step-by-step prerequisites, folder structure, install/upgrade flow, and the agent-name/wake-phrase configuration steps above, written for someone who hasn't seen this repo before.

---

## v3.10.2 — 2026-08-04

### Fixed

- **v3.10.1's openwakeword fix broke wake-word loading on this Pi's actual environment.** That commit assumed openwakeword 0.4.0's API everywhere (`wakeword_model_paths` kwarg, no explicit `inference_framework`) — but this Pi has 0.6.0 installed, which deprecated `wakeword_model_paths` back in favor of `wakeword_models` again (the API renamed the same argument in both directions across versions) and defaults `inference_framework` to `"tflite"`. Since the daemon always loads a hardcoded `.onnx` model file regardless of installed version, the missing `inference_framework='onnx'` made loading fail outright: `"The tflite inference framework is selected, but onnx models were provided!"`. Fixed by always passing `inference_framework='onnx'` (correct on any version, since the model file's format never changes) and trying `wakeword_models=` first, falling back to `wakeword_model_paths=` on `TypeError` — works across the openwakeword version installed here (0.6.0) and the one the previous fix targeted (0.4.0), instead of assuming a single specific version everywhere this daemon runs.

### Changed

- **TTS self-interrupt guard window doubled, 1s → 2s** (`_GUARD_TICKS` in `speak()`). The echo-coupling estimate from only ~700ms of real audio was too short a sample — a self-interrupt could trip almost immediately once the guard ended, cutting off a reply within about a second of it starting. Confirmed on real hardware: a reply got self-interrupted this way, immediately followed by a rejected non-owner voice check on whatever the mic picked up next — consistent with Five's own TTS bleeding into the mic before the coupling estimate had converged.

---

## v3.10.0 — 2026-08-03

### Added

- **`RealTimeTalk-install-pi.sh` now provisions a complete working install on a fresh Pi, not just the systemd unit.** Previously it only created the venv (with 3 of the 5 `requirements.txt` packages), installed `libportaudio2`, and wrote the service — everything else (Piper TTS binary + voice models, the speaker-verification model, `espeak-ng`, `pactl`, `pipewire-alsa`, a color-emoji font for the dashboard, and the OpenAI API key) had to be discovered and installed by hand, one missing piece at a time, on a real fresh install. The script is now idempotent end to end (every step checks first and skips what's already present) and covers, in order: system packages (`libportaudio2`, `pulseaudio-utils`, `pipewire-alsa`, `espeak-ng`, `fonts-noto-color-emoji`), the full Python `requirements.txt` (now includes `openwakeword`/`onnxruntime`, previously missing from the file entirely despite the daemon depending on them), the Piper native binary + English/Chinese voice models (downloaded from the upstream `rhasspy/piper` release and `rhasspy/piper-voices` on Hugging Face, architecture-detected for aarch64/x86_64/armv7l), the CAM++ speaker-verification model, and an interactive (hidden-input) prompt for the OpenAI API key if `talk.providers.openai.apiKey` isn't already set. Re-running the script after `git pull` is now the supported way to pick up new dependencies.
- **`--input-device` accepts a device name, not just a numeric index**, and the installer now defaults to `--input-device pipewire --alsa-output default` instead of a hardcoded `plughw:N,0` guess. sounddevice/PortAudio indices shift every time a USB audio device is hot-plugged (confirmed on real hardware: plugging in a second USB device shifted every later index by one), silently breaking a pinned numeric device. The named PipeWire pseudo-devices resample to any requested rate and always follow PipeWire's actual default source, so the pinned device survives hot-plug.
- `fonts-noto-color-emoji` is now an installer prerequisite. The Owner/Everyone dashboard button uses 👤 (U+1F464), which is outside the Basic Multilingual Plane despite `UI-BUTTONS.md`'s claim that all button glyphs are BMP-safe — without a color-emoji font it renders as a blank box. (Chromium only re-scans installed system fonts at its own startup, not on page reload — a full browser restart is needed after this package is installed for the first time.)

### Fixed

- **`_find_usb_speaker_sink()` / `_find_usb_speaker_sink_name()` ignored PipeWire's actual default sink**, instead always returning the first non-HDMI sink in `pactl`'s listing order (sink creation order — i.e. whichever output existed first, typically the onboard 3.5mm jack). On a Pi with both onboard audio and a USB speaker, TTS and calibration audio silently played out the onboard jack regardless of which speaker was selected in the dashboard, while the actually-selected sink sat at `SUSPENDED`/"Idle" indefinitely. Both helpers now prefer the current default sink when it qualifies (non-HDMI/monitor/AGC), falling back to the previous first-match behavior only if the default doesn't qualify.
- **The manual "Play test" button (`/speaker-cal/loop-start`'s non-radio, non-monitor branch) played via raw `aplay -D <ALSA_OUTPUT>` instead of `paplay` through PipeWire**, unlike every other playback path in the daemon (including "Run auto calibration" right above it on the same page, which already has a comment explaining exactly why: PipeWire holds USB devices exclusively, so direct-ALSA access to one fails or silently targets the wrong device). Now routes through the same PipeWire sink-discovery helper as the rest of the codebase.
- **openwakeword's `Model()` call used a newer API** (`wakeword_models=`, `inference_framework=`) than what's actually installable on arm64/Python 3.13 — versions ≥0.5.0 hard-require `tflite-runtime`, which has no published wheel for that platform/Python combination at all, so 0.4.0 (whose constructor uses `wakeword_model_paths=` and auto-detects the inference framework from the `.onnx` extension) is the only version pip can resolve. `openwakeword` is now pinned to `==0.4.0` in `requirements.txt` to keep this call site correct going forward.
- **The WebRTC AGC virtual mic source never activated on any install without a radio interface, ever — confirmed on a real fresh install.** `_apply_agc_profile()` (which writes the PipeWire echo-cancel config and loads the module that creates `rtt_agc_source`) was only ever invoked reactively from radio hotplug/PTT code paths; nothing called it for the plain mic+speaker case, so `_agc_source_available()` was always `False` at startup and every session silently used the static `--mic-gain`/`--mic-gate` fallback instead of the documented adaptive gain/noise suppression. `_activate_agc_source()` now calls `_apply_agc_profile(radio=False)` itself when the source doesn't already exist, before falling back.
- **`_apply_agc_profile()` wrote to `~/.config/pipewire/pipewire.conf.d/99-rtt-agc.conf` without creating the `pipewire.conf.d` directory first** — on a truly fresh Pi (nothing else creates that directory) this raised `FileNotFoundError` and silently killed AGC activation, including on a radio interface's very first plug-in event. Now creates the directory before writing.
- **`requirements.txt` was missing two dependencies the daemon actually imports and depends on for advertised features**: `zhconv` (Traditional→Simplified Chinese normalisation) and `langdetect` (the EN/ZH-only language filter). Both degrade silently when absent (wrapped in `try/except ImportError`), so this went unnoticed rather than crashing — confirmed neither was installed on a fresh install despite both features being documented as on-by-default.

---

## v3.10.1 — 2026-08-03

### Fixed

- **`_dtmf_listener`'s multimon-ng fallback branch crashed with `UnboundLocalError: cannot access local variable 'mmng'`** whenever `sox` or `multimon-ng` weren't installed. `pacat`, `sox`, and `mmng` were only ever assigned inside the `try:` block; if an early `Popen()` call raised (e.g. `FileNotFoundError` for a missing binary), the `finally:` block's `for p in (mmng, sox, pacat):` referenced names that were never bound. Neither package was an installer prerequisite despite the DTMF listener thread running — and probing for a radio interface — unconditionally on every install, radio hardware or not. Fixed the `UnboundLocalError` by pre-initializing all three to `None` before the `try:`, and added `sox`/`multimon-ng` to the installer's system packages so plugging in an AIOC/Digirig later doesn't crash the thread.

---

## v3.9.1 — 2026-07-29

### Fixed

- **EchoTest (and the DTMF listener) could go permanently silent until the AIOC was physically unplugged and replugged.** A longstanding bug, not new to this release: the AIOC's `pacat` audio capture can go silently unresponsive without the process ever exiting and without the PipeWire source ever disappearing from `pactl list` — so neither of the listener loops' existing recovery checks (`if not chunk: break`, `_find_radio_source()` going falsy) ever caught it, leaving `proc.stdout.read()` blocked forever. New `_read_radio_chunk()` helper wraps that read with a 5s `select()`-based timeout; a stall is now treated exactly like EOF — the stuck `pacat` is killed and the listener's existing reconnect loop respawns it against a freshly-resolved source, without needing the physical replug. Applied to `_playback_listener` (EchoTest), `_dtmf_listener`'s Goertzel path, and its new COS sub-loop. Mirrors the same class of fix already in place on the mic-input side (`_watch_mic_stream`'s `_last_mic_cb` staleness check). The multimon-ng DTMF fallback's `for line in mmng.stdout` iteration has the same theoretical exposure but isn't covered by this fix yet — lower priority since it's only reached when no DTMF profiles are trained.

---

## v3.9.0 — 2026-07-29

### Added

- **Adaptive squelch/COS threshold.** New `SquelchTracker` class (`radio_interfaces.py`) replaces the static peak-threshold-plus-hangover logic that was independently duplicated three times (the daemon's DTMF listener and EchoTest listener, and `dtmf_monitor.py`'s capture thread). `cos_threshold` (per-interface, unchanged: AIOC 200, Digirig 500) is now a floor rather than a fixed value — the effective threshold can rise above it via an EMA of the ambient peak level (tracked only from ticks that don't already look like an open squelch, so it can't be fooled into raising the bar mid-transmission), and settles back down once the environment quiets. Never drops below the hand-tuned floor. Investigated using AIOC v1.2's new external hardware-COS-input capability (confirmed present and HID-configurable this session) instead, but the connected radio (Kenwood TH-D74) doesn't expose a squelch/busy signal on its standard 2-pin speaker+mic jack — no public pinout evidence of one — so real hardware COS isn't usable here without an unconfirmed internal radio mod; this adaptive-threshold approach was chosen instead.
- **DTMF training dashboard** (`/dtmf-monitor`, `/dtmf-train`, `/dtmf-retrain`) now shows the live adaptive threshold value instead of a hardcoded constant that didn't reflect the connected interface.

### Fixed

- **The DTMF listener's multimon-ng fallback path never gated on COS at all** — unlike its own Goertzel path, and unlike `dtmf_monitor.py`'s equivalent fallback (which does gate). It piped `pacat → sox → multimon-ng` directly with no peak sampling on the Python side, so any decoded DTMF tone was accepted regardless of squelch state. Fixed by adding a dedicated always-running COS-sampling sub-loop (mirrors `dtmf_monitor.py`'s `raw_capture_thread` design) that both the Goertzel and multimon-ng branches now consult.

---

## v3.8.0 — 2026-07-24

### Added

- **Separate voice profile for Radio mode.** Owner-only verification no longer auto-disables while Radio mode is on — it now scores against a dedicated radio-enrolled profile (`rtt_voice_profile_radio.json`) instead of the mic profile, since radio audio's frequency response/compression makes cross-matching against a mic-enrolled profile unreliable. The Voice ID page (`/calibration` → Voice ID) gained a second enrollment section — record/save/clear/test all take a `target=mic|radio` parameter, and radio recording is disabled until Radio mode is actually on with a live signal. If Owner-Only is turned on while Radio mode is active with no radio profile enrolled yet, the dashboard banner and a spoken note warn that all speakers are accepted over radio until one is added.
- **Continuous echo-coupling tracking during TTS playback.** The self-interrupt threshold used to be frozen from a 1-second guard window at the start of each reply; it now keeps an EMA of the output/mic coupling ratio for the whole reply, so a long or unevenly-loud response doesn't drift out of range of a threshold set from its first second. Ticks that already look like a real barge-in are excluded from the running estimate.

### Changed

- **Radio TX no longer runs the self-interrupt monitor at all.** Known TX→RX crosstalk on this hardware makes mic-based barge-in detection untrustworthy while transmitting (same reason transcription is already muted during PTT) — `/interrupt` still works, but the mic-peak monitor is skipped entirely during radio playback instead of just being more lenient.
- **Dashboard buttons resized to stay on one row.** Nav button padding/font-size trimmed (`a.btn`, `.nav` gap) across all breakpoints so all 8 top-bar buttons — including Gateway Reset — reliably fit on a single line instead of occasionally wrapping.

---

## v3.7.0 — 2026-07-23

### Added

- **Digirig Mobile support as a second radio interface, alongside AIOC.** New shared `radio_interfaces.py` module holds both interfaces' USB VID:PID, PTT line (DTR for AIOC, RTS for Digirig), and per-interface tuning — auto-detected on hotplug exactly like AIOC always has been, no manual selector. Digirig's CM108 audio codec reports the identical USB product string as an unrelated desk mic already on this Pi (confirmed on real hardware, not theoretical); resolved by correlating the ALSA card's `usbid` (`/proc/asound/cardN/usbid`) to its PipeWire `alsa.card` property instead of name matching, which isn't unique enough for this chip.
- **Background radio-hotplug watcher thread.** Plugging in a radio interface now reliably switches PipeWire's default input/output to it and activates Radio Mode within a few seconds, independent of anyone viewing the dashboard — previously this only ran as a side effect of loading `/dashboard`, so it could go undetected indefinitely with nobody watching the browser.

### Fixed

- **Digirig's onboard CM108 "Auto Gain Control" pumps its idle noise floor up into a noisy, non-stationary band (~114-372 measured over 30s)**, landing on top of the old shared `DTMF_COS_THRESHOLD` (200, tuned for AIOC's much quieter floor) and causing spurious squelch-open + garbage DTMF digit reads. `cos_threshold` is now per-interface instead of one global constant shared across both radios: Digirig runs AGC-on with threshold 500, AIOC is unchanged at 200. (AGC-off was also tried and gives a much larger safety margin — ~45-90 idle floor — and is documented as the more robust fallback in `radio_interfaces.py` if 500 proves insufficient once Digirig sees real transmissions.)
- **PipeWire's `set-source-volume` was silently fighting the ALSA-level gain tuning on Digirig.** Its PipeWire source is `HARDWARE`-flagged, meaning `pactl set-source-volume` writes to the exact same physical ALSA "Mic" capture register as the new ALSA-mixer fixups — the two code paths were clobbering each other on every profile switch and daemon startup. Aligned Digirig's `source_volume_pct` to match the ALSA-level target so they no longer fight.
- **EchoTest (renamed from "Playback" this release) echo-chamber loop.** Digirig has measurable TX-into-RX audio crosstalk, and the listener wasn't gated on an active transmission at all — only on the cooldown *after* one finished. It would watch through the entire duration of its own transmission, capture the bleed-through as a same-length "new" signal, and queue it for replay the instant PTT released, cascading into a multi-cycle decaying echo loop. Now ignores audio for the full duration of any PTT-keyed transmission (not just its own), plus a settle window afterward regardless of what triggered the release.
- **Transmitted/retransmitted audio could reach OpenAI's transcription API during EchoTest's on-air replay.** Its PTT keying runs from a background thread outside the conversational session object and never set the session's existing mic-mute flag (used to fully protect normal TTS replies from being sent for transcription). Mic capture now also checks the shared PTT-active flag directly, closing the gap for any PTT source, not just conversational replies.

### Changed

- **"Playback" button renamed to "EchoTest"** on the Calibrate page (label only — routes/JS function names unchanged).

---

## v3.6.0 — 2026-07-22

### Changed

- **Playback now transmits on-air instead of replaying on the Monitor device.** Once a detected transmission (squelch/COS, unchanged) finishes recording, Playback keys PTT (`AIOC_PTT_PREKEY_MS`/`AIOC_PTT_TAIL_MS`, same choreography `speak()` uses), transmits the recording back out over the radio, then releases PTT — an automatic echo/repeat of what it just heard. If PTT/radio isn't available, the capture is dropped rather than falling back to local playback. New `PLAYBACK_COOLDOWN_S` (2s) window after each on-air replay during which the listener ignores incoming audio, to avoid re-capturing our own tail/echo (or a repeater's echo of us) as a fresh transmission and looping.
- **Known risk:** on a repeater or any path where your own retransmission can reach your own receiver, this can still set up a longer-period echo loop that the 2s cooldown doesn't fully rule out — worth testing on simplex first, and keeping an eye on it before leaving it running unattended.

---

## v3.5.1 — 2026-07-22

### Fixed

- **Reverted the v3.5.0 AIOC volume boost — it broke Playback and the over-the-air DTMF listener.** Boosting `AIOC_SOURCE_VOLUME_PCT` to 130% pushed the idle noise floor from ~112 to ~500 (measured directly on the live device), well above `DTMF_COS_THRESHOLD` (200) — squelch read as permanently "open," so it could never detect a clean transmission start/end. Confirmed even 100% alone already crosses unsafe (~225 measured). Reverted to 80% (the pre-v3.5.0 value); confirmed idle noise floor is back to ~116 and no false transmissions are detected while idle. Raising input gain again safely would require also raising `DTMF_COS_THRESHOLD` to match, which needs a live transmission to verify real signal peaks still clear the new threshold with margin — not something verifiable from noise-floor measurements alone.

---

## v3.5.0 — 2026-07-22

### Fixed

- **AIOC mic input was quieter than it needed to be** — the ALSA hardware capture level was already maxed at 100%/0dB, but PipeWire's software volume on top was sitting at 80% (actually attenuating the signal below unity). Radio mode now sets the AIOC's PipeWire source volume to a fixed `AIOC_SOURCE_VOLUME_PCT` (130%, +6.8dB) whenever it activates — on manual toggle, hotplug auto-detect, and daemon startup restore — giving real extra gain on top of the maxed-out hardware level. This affects everything reading from the AIOC source: live conversation audio, Monitor, and Playback.

---

## v3.4.0 — 2026-07-22

### Changed

- **Reverted Playback to squelch (COS)-based transmission detection**, undoing v3.3.0's fixed 5-second window. A hardware-PTT-line detection mode was investigated (the AIOC's actual COS mechanism requires an external hardware input wired into a specific PCB revision, read via a HID feature-report protocol — not a simple serial control line — and depends on firmware version) and shelved for now since it needs hardware/firmware details only confirmable on the physical unit. Squelch mode is back to exactly its v3.1.0/v3.2.0 behavior: raw peak > `DTMF_COS_THRESHOLD` with `DTMF_COS_TAIL_S` hangover, `PLAYBACK_MIN_SECS`/`PLAYBACK_MAX_SECS` bounds restored.

---

## v3.3.0 — 2026-07-22

### Changed

- **Simplified Playback to a fixed 5-second record→replay loop** — no longer detects transmissions via squelch/COS; while Playback is on, it just repeatedly records a fixed `PLAYBACK_RECORD_SECS` (5s) window of whatever is coming through the radio's RX audio and replays each clip on the Monitor device, back to back, regardless of content. Removes the transmission-detection logic and its `PLAYBACK_MIN_SECS`/`PLAYBACK_MAX_SECS` bounds entirely — every window is played, not just ones that cross a squelch threshold.

---

## v3.2.0 — 2026-07-22

### Changed

- **Owner-only voice mode is now auto-disabled while Radio mode is on** — voice verification can't reliably recognize an enrolled profile over radio audio (different frequency response/compression than the mic samples it was trained on), so entering radio mode now automatically switches owner-only off, restoring whatever the prior state was when radio mode turns back off. Attempting to manually re-enable owner-only (voice phrase or dashboard button) while radio mode is active is refused with an explanation, so it can't silently defeat the auto-disable.
- **Calibrate page button order** — `Voice ID` now comes first (before Radio/Monitor/Playback/DTMF).

---

## v3.1.0 — 2026-07-22

### Added

- **Playback button (Calibrate page)** — next to Monitor, shown only when a radio profile is active. Where Monitor streams incoming radio audio live (and can sound choppy/low-quality), Playback instead detects a transmission using the same carrier-operated-squelch (COS) technique already used for DTMF signaling (raw peak > 200, 0.5s hangover), records it, and replays the clean captured clip on whatever device Monitor is currently pointed at once the transmission ends. It never transmits back over the air — if Monitor is off, the capture is just dropped with a log line rather than falling back to on-air playback. New `/aioc-playback` toggle endpoint (mirrors `/aioc-monitor`'s shape, no sink argument — it always follows Monitor's current device). Captures shorter than 0.6s are discarded as squelch noise; a single capture is capped at 30s.

---

## v3.0.1 — 2026-07-20

### Changed

- **Moved the `Voice ID` button** from the dashboard nav to the Calibrate page (next to the Radio/Monitor/DTMF buttons) — enrollment is a one-time/rare action, not something used every day. `/voice-enroll` itself is unchanged; its "back" link now points to `/calibration` instead of `/dashboard`. The `Owner Only`/`Everyone` toggle stays on the dashboard since it's the frequently-used control.

---

## v3.0.0 — 2026-07-19

### Added

- **Speaker verification (owner-only mode)** — Five can now recognize the owner's voice and obey only it. Each VAD speech segment is mirrored locally (500 ms pre-roll matching the server VAD's `prefix_padding_ms`), embedded with the bilingual 3D-Speaker CAM++ zh-en model via sherpa-onnx (192-dim, ~110 ms per utterance on Pi 5), and scored against the enrolled profile by max cosine similarity over the mean + per-sample embeddings. Non-owner speech is silently ignored and logged with its score.

- **Voice enrollment page (`/voice-enroll`)** — records three 5-second samples (English / Chinese / free speech) on the Pi's mic, with live level meter, "Test my voice" scoring, and profile clear. Profile persists in `~/.openclaw/workspace/rtt_voice_profile.json`.

- **Owner-mode controls** — dashboard `Owner Only / Everyone` toggle + `Voice ID` button; `/ownermode[/on|/off]` and `/ownermode/threshold?value=` endpoints; voice phrases "only listen to me" / "listen to everyone" (只听我的 / 听大家的); `--spk-threshold` CLI override. Mode + threshold persist in `rtt_voice_mode.json`.

- **Strict gating** — in owner-only mode *everything* (wake/sleep/monitor/control phrases included) requires the owner's voice; the gate runs before all control-phrase handling. Web buttons and DTMF bypass by design; segments too short to verify (< 0.8 s) are rejected fail-safe. Missing lib/model/profile degrades to accept-all with an amber dashboard banner.

### Why v3.0.0

Behavioral major: with owner-only mode enabled, voice input that previously worked (any speaker) is intentionally rejected.

---

## v2.11.0 — 2026-07-19

### Added

- **ElevenLabs multilingual v2 for Chinese TTS** — Chinese and mixed Chinese/English replies now use ElevenLabs `eleven_multilingual_v2` (voice: Rachel) for consistent voice across languages. Mixed-language text is sent as full sentences rather than per-segment, so the voice no longer switches mid-reply. OpenAI TTS (`tts-1-hd`/nova) remains the fallback when the ElevenLabs key is missing or the request fails, and it too now receives the full mixed-language text.

- **OpenAI TTS for Chinese** — before the ElevenLabs integration, Chinese TTS moved from Piper to OpenAI `tts-1-hd` (voice: nova), with Piper retained as offline fallback.

- **MIT license** — repository is now public under the MIT license.

### Fixed

- **Wake confirmation in silent mode now driven by OWW detection** — the openWakeWord detector, not just transcript phrase matching, triggers the "Yes?" confirmation flow, so wake works even when the transcript mangles the wake phrase.

- **Wake phrase variants** — added "hej jarvis" / "hay jarvis" / "jarvis" to catch common transcription spellings.

### Changed

- **Wake confirmation timeout extended to 15 s** (was 8 s) and **"yes please" added** to the affirmative replies.

- **`__version__` constant resynced** — the daemon reported `1.8.1` since that release; it now tracks the changelog version.

---

## v2.10.0 — 2026-06-08

### Added

- **Wake confirmation step** — when a wake phrase ("Five wake up", "Hey Jarvis", etc.) is detected in Silent or Monitoring mode, Five now asks **"Yes?"** instead of activating immediately. Activation only proceeds if an affirmative reply ("yes", "yeah", "ok", "sure", "wake up", "好", "是", etc.) or a repeated wake phrase arrives within 8 seconds. Any other response — or silence — is logged as a mis-fire and Five stays silent. This prevents accidental activation from radio noise or passing speech. DTMF 123 and the web Wake button bypass confirmation and activate immediately.

- **README: Audio device hot-plug section** — documents the plug/unplug logic: safety volume reset, calibration restore, TTS announcement, AIOC profile switch, HDMI suppression, mic stream recovery, and default sink preference.

---

## v2.9.0 — 2026-06-05

### Fixed

- **DTMF 789 woke to ACTIVE instead of SILENT** — when DTMF 123 activated a running session, `_wake_activate` was set but only consumed by the next session creation. If the session later went to deep sleep (via 987 or auto-sleep), `_wake_activate` remained `True` and caused the next wake (including 789) to start Active. Fixed by clearing `_wake_activate` in both the 987 (deep-sleep) and 789 (wake-silent) DTMF handlers.

- **Punctuation-only transcripts routed to OpenClaw** — transcripts of `.` or `...` normalized to an empty string, which had length 0 and bypassed the single-word noise guard (which checks `len == 1`). Now explicitly dropped with a debug log entry immediately after normalization.

---

## v2.8.0 — 2026-06-05

### Fixed

- **dtmf_monitor Source field blank** — `src.split('.')[-1]` on `mono-fallback` stripped to empty. Now reads the PipeWire `Description:` field via `pactl list sources` using a proper `_in_block` flag so the correct source's description is found (not the first description in the output). Shows e.g. `All-In-One-Cable Mono` for the AIOC.

- **dtmf_monitor sequence labels corrected** — header previously showed `Silent=789` (wrong — 789 is wake-to-silent) and `Deep=987`. Now shows `Silent=321  DeepSleep=987/789` matching actual behaviour.

- **dtmf_monitor removes AIOC branding** — title changed from `AIOC DTMF Monitor` to `Radio DTMF Monitor` so it reads correctly for any radio interface, not just AIOC.

---

## v2.7.0 — 2026-06-05

### Added

- **Full DTMF state machine via radio.** All Five states are now reachable by transmitting DTMF sequences:

  | Sequence | Action |
  |---|---|
  | **123** | Wake → **ACTIVE** (Five listens and responds) |
  | **321** | → **SILENT** (connected, no routing to Five) |
  | **789** | Wake from deep sleep → **SILENT** (like OWW, no routing) |
  | **456** | → **MONITORING** (passive transcription only, no Five response) — works from any state including Deep Sleep |
  | **654** | → **SILENT** (stop monitoring) |
  | **987** | → **DEEP SLEEP** (disconnect from OpenAI immediately, skip 10-min wait) |

- **DTMF 987 deep-sleep** skips the normal 10-minute idle wait and disconnects immediately. Clears monitoring state so the Monitor toggle shows Off after sleeping.

- **DTMF 789 wake-to-silent** — wakes from deep sleep into Silent mode (session reconnects but Five does not respond). Equivalent to OWW "Hey Jarvis" wake but via radio.

- **DTMF 456/654 monitoring toggle** — start/stop passive radio transcription via DTMF. 456 from Deep Sleep automatically wakes the session into monitoring mode.

- **Copy button on DTMF pages** — each terminal command block on the Monitor/Train/Retrain calibration pages has a Copy button that copies the command to clipboard.

- **DTMF buttons hidden until Radio profile active** — the three DTMF buttons (Mon/Train/Retrain) on the calibration page only appear when `📡 Radio ✓` is active.

- **Calibration page reloads after Radio toggle** — so DTMF buttons appear/disappear immediately without manual refresh.

### Fixed

- **DTMF 321 sleep did not silence current session** — only set `_persist_active` (affects next session). Now sets `_dtmf_force_silent` flag checked in `_send_mic` every 500ms.
- **DTMF 123 wake did not activate current silent session** — same pattern. Now sets `_dtmf_force_active` flag applied in `_send_mic`.
- **DTMF 987 stopped entire daemon** — `stop_event.set()` terminated the daemon process. Fixed to close `self._ws` (WebSocket) instead so only the current session ends.
- **dtmf_monitor display wraps/loops in narrow terminals** — build line as plain text first, truncate to terminal width, inject ANSI colours after. Add `\033[K` (erase to end of line) to clear ghost characters on resize.

---

# Changelog

## [3.31.3] — 2026-11-20

### Changed

- Version lock only — the Mac fork's v3.31.3 makes its installer build the
  macOS mic-permission wrapper app unconditionally, which has no Pi
  equivalent.

## [3.31.2] — 2026-11-20

### Changed

- Version lock only — the Mac fork's v3.31.2 changes the RealTimeTalk.app
  wrapper icon, which the Pi has no equivalent of.

## [3.31.1] — 2026-11-20

### Changed

- **Dashboard header logo** — the plain "● RealTimeTalk" title is now a logo:
  a five-bar voice icon, REALTIMETALK in capitals with R, T and T enlarged in
  sky blue, and the version number (from `__version__`) in small type at the
  end. Mirrored on the Mac fork (v3.31.1).

## [3.31.0] — 2026-11-20

### Changed

- **Radio buttons only show when a radio is connected** — the whole radio row
  (Radio, Radio Listen, EchoTest, DTMF) is hidden unless a radio interface is
  present (`find_radio_port()`) or Radio Mode is on, as a single non-wrapping
  line; the Calibration page's status poll reloads it when the radio is
  plugged/unplugged. Ported from the Mac fork (v3.31.0).
- **"Monitor" renamed "Radio Listen"** (button and Speakers table column).
- **Cal mode is now one toggle button** (Speaker / Headset, ✎ when manually
  overridden) replacing the Headset / Speaker / Auto buttons. Auto-detection
  still sets the initial mode.
- **Volume labels**: Vol → System Vol, SW → Software Vol (Sys Vol / SW Vol in
  the top panel).

Not ported from the Mac fork's v3.31.0: per-input-device mic gate (the Pi's
AGC path uses a fixed gate for every mic) and the RTT-Config "open Terminal"
button (headless Pi — keeps the copy-command panel). Static-checked only
(`py_compile`, `pyflakes`); **not verified on real Pi hardware**.

## [3.30.5] — 2026-11-18

### Fixed

- **Daemon no longer dies if the gateway is slow to start at boot** — the
  startup `gw.connect()` retry loop only caught refused connections/`OSError`,
  so a websocket opening-handshake timeout (gateway up but not yet answering,
  as after a reboot) raised an uncaught `TimeoutError` and the daemon exited
  instead of retrying. The loop now also retries on `asyncio.TimeoutError`
  and `websockets.exceptions.WebSocketException`. Found on the Mac fork
  (v3.30.5), ported here; not separately reproduced on the Pi.

## [3.29.2] — 2026-10-22

### Added

- **Auto-naming speakers.** Self-introductions ("my name is Victor",
  "我的名字是Victor", "call me …", "我叫…") rename the speaker label to the
  heard name; a manual rename always wins.
- Live box (`#mtx`) shows only the current turn, prefixed with the speaker
  (`Speaker …` until Muse sends the label at turn end).

### Changed

- **Monitoring never gates or routes.** The owner-voice check is skipped and
  nothing is passed to the agent while Monitoring; any voice is transcribed.
- Live box hides when Monitoring is off.
- Mic-gate calibration is robust: the loudest 20% of blocks are dropped
  before taking 1.5x the max, and a startup gate more than 3x the last good
  one is rejected (last good kept in `rtt_gate_state.json`). Fixes a
  speech-inflated gate (1254) that blanked transcription.
- Logs `Muse turn N closed — speaker events this turn` and the Muse mode on
  connect.

## [3.28.0] — 2026-10-21

### Added

- **Meta Muse Voice Transcribe as the third STT engine** (`--stt-engine muse`,
  or `"provider": "muse"` / `"fallback": "muse"` in `rtt_stt_config.json`).
  Ported from the Mac fork's v3.28.0 (same version, lockstep). New
  `MuseTranscribeSession` speaks the Meta Model API realtime protocol
  (`wss://api.meta.ai/v1/asr/realtime`, model `muse-voice-transcribe-1.0`):
  bearer token in the first JSON handshake frame, wait for the
  `{"sessionId"}` ack, then raw 24 kHz int16 mono binary frames (the Pi's
  native 24 kHz capture, no resampling). ENDPOINTING mode:
  `speechStart` / `speechEnd` / `speechComplete` map onto
  `_on_speech_started` / `_on_speech_stopped` / `_on_transcript`; partials
  are ignored. Shared STT vocabulary becomes `keywords`; the Gemini language
  list becomes `languageBias`. Proactive reconnect at 55 min, 80 ms silence
  keepalive, `endStream` on shutdown. Key: `talk.providers.muse.apiKey`
  (`load_muse_key()`). Opt-in: the default stays OpenAI. Pi adaptation: the
  auto-sleep return uses this fork's `_idle_disconnected[0]` (the Mac fork
  uses `_sleep_requested[0]`). `_resolve_stt_engine()` takes a third key.
  Not run on a Pi: validated on the Mac (engine-selection matrix + the real
  session I/O against Meta's API with the Mac class); compile/pyflakes only here.
- `RTT-Config.sh` STT menu gains "[6] Muse Voice Transcribe".

## v2.6.0 — 2026-06-04

### Added

- **DTMF wake/sleep via radio (DTMF 1-2-3 = wake, 3-2-1 = sleep).** Transmitting DTMF tones from another radio now wakes or sleeps Five without any voice command or button press.

- **`dtmf_monitor.py` — standalone real-time DTMF monitor.** Terminal tool for testing and training DTMF detection independently of the daemon. Run `python3 dtmf_monitor.py` to monitor, `--train` to train, `--retrain` to pick specific digits to retrain.

- **DTMF training mode with learned frequency profiles.** The radio's actual DTMF frequencies (which differ from ITU standard due to FM pre-emphasis and radio tolerances) are learned per-digit and stored in `~/.config/rtt/dtmf_profiles.json`. Training captures each tone burst, extracts row+col frequencies via FFT, prompts Accept/Reject per sample, and averages accepted samples. Minimum 1 sample per digit.

- **`--retrain` picker.** Shows a table of all trained digits with row/col Hz, sample count, and quality vs standard. Keyboard-driven: type a digit to toggle selection, A=all trained, C=clear, Enter=start. Only retrains selected digits.

- **VCOS constants for daemon.** `DTMF_COS_THRESHOLD=200` and `DTMF_COS_TAIL_S=0.5` control carrier detection — raw int16 peak from the AIOC source above 200 means squelch is open; hold-open for 500ms after signal drops.

- **📡 DTMF Train button on dashboard.** Appears only when Radio profile is active. Links to `/dtmf-train` which shows loaded profiles, attempts to launch `dtmf_monitor.py --train` in an xterm, and provides CLI commands as fallback.

### Fixed

- **Goertzel DTMF detection never triggered** — `_CHUNK` was calculated using `DTMF_SAMPLE_RATE=8kHz` but pacat records at 48kHz. Each chunk was only 8ms, and after 6:1 decimation gave 66 samples — far below the 800-sample `_FRAME` required. Detection condition was never met. Fixed with a rolling 48kHz accumulator: accumulate until 100ms available, decimate 6:1 to 8kHz, feed Goertzel.

- **multimon-ng pacat pipeline buffered indefinitely** — without `--latency-msec=100`, pacat buffers all audio in memory and never flushes to the pipe. Added flag so audio is flushed every 100ms enabling real-time detection.

### Notes

- AIOC serial DCD and HID VCOS are non-functional in firmware v1.0 (DCD code disabled with `#if 0`, HID sends no spontaneous reports). COS detection uses raw audio level from the AIOC source directly.
- When no profiles are trained, the daemon falls back to multimon-ng for DTMF detection.
- Train profiles with `python3 dtmf_monitor.py --train` then restart the daemon.

---

## v2.5.0 — 2026-06-03

### Fixed

- **Radio AGC audio quality — disabled voice_detection, transient_suppression and extended_filter.** Three WebRTC processing stages designed for close-talking microphones were harmful for radio audio:

  - **`voice_detection` (VAD)** classifies each audio frame as voice or not-voice using a model trained on clean close-mic speech. Radio audio has FM pre-emphasis (boosted treble), a different spectral shape, and varying SNR — frames are falsely classified as non-voice and suppressed, causing choppy audio where words get cut off mid-sentence.

  - **`transient_suppression`** is designed to remove brief loud clicks (keyboard, mouse clicks near a microphone). For radio it silences the squelch key-up click (a useful signal-onset cue) and clips sharp consonants (P, T, K sounds) in transmitted speech.

  - **`extended_filter`** is a longer-tail AEC (acoustic echo cancellation) filter designed to cancel speaker echo. No real echo exists in radio RX audio; the filter runs expensive DSP on data it cannot usefully model and can spuriously cancel parts of the received signal if any incidental correlation with local playback is detected.

  **Kept for radio mode:** `gain_control` (normalises varying signal levels), `noise_suppression` (reduces FM static/hiss — beneficial for OpenAI transcription), `high_pass_filter` (removes sub-300 Hz rumble; radio voice sits in the 300–3000 Hz band).

  Mic mode (non-radio) keeps all flags enabled as before.

---

## v2.4.0 — 2026-06-03

### Added

- **AIOC audio monitor loopback.** A 🔊 Monitor button is now in the Cal mode row (after Radio). Clicking it starts a PipeWire `module-loopback` tee from the AIOC source to a local speaker, so incoming radio audio is audible locally while simultaneously feeding OpenAI. A Monitor column in the Speakers table lets you pick which device to use — each non-AIOC speaker has an Off/On button. The active monitor device shows **Monitoring** in its State column instead of Running.

- **Manual Adjustment tracks monitoring device volume.** The Vol/SW display on the calibration page now shows the active monitoring device's volume, so the +/- buttons adjust how loud you hear incoming radio audio. When Radio profile fires a transmission, Vol/SW temporarily switches to AIOC TX levels in red with a countdown (`TX Ns ↑`) for 10 seconds after PTT releases, then reverts to monitoring device levels.

- **Play test loop routes to monitoring device.** When Radio profile is off and a monitor loopback is active, the Play test button plays through the monitoring speaker (not over the air). When Radio profile is on, it still keys PTT and transmits.

- **Built-in HDMI audio set to 30% in calibration store.**

### Fixed

- **PTT fires even when Radio profile is off.** `speak()` keyed PTT whenever AIOC was physically connected, ignoring the Radio toggle. Added `_radio_profile_active[0]` guard so PTT and AIOC audio routing only activate when Radio mode is explicitly on.

- **Device-change TTS announcement transmitted over radio.** The "Audio devices changed" announcement was spoken through the AIOC output with PTT keyed when Radio profile was active. Now skips TTS when `_radio_profile_active` is True — the dashboard banner still shows the message.

- **All sinks reset to 1% on device change, only default restored.** The safety volume reset set all sinks to 1% but only restored the default sink's calibrated level. Non-default sinks (Bluetooth monitoring devices etc.) stayed at 1% until manually fixed. Now restores all connected sinks from the calibration store after the safety reset.

- **Monitor loopback killed on daemon restart.** Startup cleanup unconditionally unloaded all `module-loopback` instances, including actively running monitor loopbacks. Changed to smart recovery: loopbacks whose source is still present are kept and their tracking state (`_aioc_monitor_module`, `_aioc_monitor_sink`) is restored; only loopbacks with a gone source are removed.

- **Monitor loopback not stopped when AIOC disconnects.** Added AIOC disconnect handling in `_ptt_alive()` to also unload the loopback module when AIOC unplugs, so the target speaker reverts from Monitoring to its normal state.

- **Monitor column hidden after AIOC disconnects.** `aiocAvail` was False when AIOC was unplugged, hiding the Monitor column and preventing the user from turning off an active loopback. Column now shows whenever a loopback is active (`monSink` set), regardless of AIOC connection.

- **AIOC speaker missing from Speakers list.** AIOC sink was filtered from the table. It now appears as Running with no Use/Monitor buttons (can't self-monitor or switch to AIOC via Use).

- **TX display window triggered without a real transmission.** `_ptt_release()` unconditionally set `_tx_display_until` even when called as a safety no-op (e.g. loop-stop with Radio off). Guard added: only starts the 10-second TX display window when `_is_tx` was True and Radio profile is active.

---

## v2.3.0 — 2026-06-02

### Added

- **Play test loop transmits over radio when Radio profile is active.** The calibration page "Play test" button now keys PTT (250 ms pre-key, 400 ms tail) and routes audio through the AIOC sink when Radio mode is on, instead of playing locally. Stop button releases PTT immediately if stopped mid-transmission.

- **Monitor button works from SLEEPING state.** Clicking Monitor while sleeping now pre-arms `_persist_monitoring=True` and fires the wake signal so the new session starts directly in Monitoring mode rather than Silent.

### Fixed

- **gain_control re-enabled for Radio (AIOC) mode.** Disabling WebRTC gain_control for radio caused Five to mishear because radio signal strength varies widely and a fixed 16× software gain couldn't compensate. Radio mode now uses the same AGC settings as mic mode (gain_control=true, 2× software gain) — the only difference is capture source (AIOC vs C-Media) and output routing (AIOC + PTT vs USB speaker).

- **PTT fails after AIOC replug with new ttyACM number.** After disconnect/reconnect the AIOC gets a new port number (e.g. ttyACM0→ttyACM1). `_ptt_alive()` now compares `serial.port` to the current VID:PID-discovered port and reopens if they differ. `_ptt_key()` also catches `[Errno 5] Input/output error` and retries on the new port.

- **AIOC ACTIVE banner showed even when Radio profile was off.** Banner was keyed off `_ptt_alive()` (AIOC cable connected), not the actual radio profile state. Changed to `_radio_profile_active[0]` — banner only appears when Radio mode is explicitly active.

- **`rtt_agc_source` used as its own AGC source_master (self-referential loop).** `_pre_aioc_mic[0]` could hold `rtt_agc_source` if `RAW_MIC_SOURCE` was already the virtual source at AIOC connection time. `_apply_agc_profile(False)` then loaded the echo-cancel module with `source_master=rtt_agc_source`, which the WebRTC AEC cancelled completely (peak output ≈ 0). Added explicit filter: any candidate containing `rtt_agc`, `AIOC`, or `All-In-One` is skipped; C-Media fallback is always used for mic mode.

- **Radio-mode MIC_GAIN not applied at startup.** After a daemon restart with AIOC already connected, `_activate_agc_source()` always set `MIC_GAIN=2x` before the AIOC startup check. Added explicit `MIC_GAIN=AGC_MIC_GAIN_RADIO` assignment immediately after `_ptt_open()` at startup.

- **Active state not persisted across session reconnects.** When the OpenAI session ended and reconnected (60-min limit, network drop), the daemon always restarted in Silent mode. Added `_persist_active` — set True on wake phrase / HTTP wake, False on sleep phrase / auto-sleep. New sessions restore this flag transparently.

---

## v2.2.0 — 2026-06-02

### Added

- **Radio mode toggle on calibration page.** A `📡 Radio` button is now appended to the Cal mode row (after Auto). Clicking it toggles the AGC profile between radio mode and mic mode. Button shows grey `📡 Radio` when inactive and red `📡 Radio ✓` when active. State is tracked server-side so it survives page reloads.

- **TX volume above 100%.** When AIOC is connected, the existing Manual Adjustment Vol `− Quieter` / `+ Louder` buttons allow PipeWire volume up to 500%. No additional buttons needed.

- **AIOC TX boost (line-level output).** AIOC hardware TX boost register (`0x78`, bit 8) is enabled via HID feature report, switching output from mic-level to line-level. Setting is stored in AIOC flash and persists across power cycles.

- **AIOC TX calibration.** AIOC speaker calibrated to PW=300%, SW=0.80 and saved to cal store.

- **Active state persists across session reconnects.** When the OpenAI session ends and reconnects (60-min limit, network drop), the daemon now restores the previous Active/Silent state via `_persist_active`. Five stays Active across reconnects until explicitly told to sleep.

### Fixed

- **AGC gain_control defeats noise gate when radio is silent.** WebRTC `gain_control=true` adaptively amplifies quiet signals toward a target level, so even tiny cross-coupling from the radio's built-in mic exceeded the gate threshold. Disabled `gain_control` in radio mode; kept noise suppression and high-pass filter. Two AGC profile templates (`radio` / `mic`) are hot-swapped via `_apply_agc_profile()`.

- **Radio→Mic profile switch left wrong AGC source and default sink.** When switching off Radio mode, `_apply_agc_profile(False)` fell back to `rtt_agc_source` as `source_master` (C-Media was SUSPENDED, `_pre_aioc_mic` was None after restart). Added hardcoded C-Media fallback. Profile switch now also restores the default PipeWire sink (USB speaker on mic, AIOC on radio) and applies saved calibration levels in both directions.

- **Radio profile toggle was a no-op.** `/radio/profile` toggle computed `go_radio = not (AIOC connected)` instead of `not _radio_profile_active`. When AIOC was connected but profile was Mic, clicking always toggled to Mic again. Fixed to use `_radio_profile_active` for the toggle decision.

- **MIC_GATE_MAX too low for AIOC line-level.** Previous ceiling of 3000 was appropriate for close-talking microphones but clipped calibration for AIOC radio RX audio. Raised to 15000.

- **MIC_GATE_MIN too high without AGC gain.** With `gain_control` off, the noise floor drops to near zero. The old minimum of 300 was blocking quiet radio transmissions. Lowered to 30; gate now calibrates to the true floor (~30 from noise peak of 3).

- **AIOC capture volume and mic gain.** Set AIOC capture volume to 100% (safe with gain_control off), `AGC_MIC_GAIN` raised from 2× to 16× to compensate for the missing adaptive amplification.

### Notes

- udev rule added at `/etc/udev/rules.d/99-aioc.rules` to grant `plugdev` group access to AIOC hidraw device (required for TX boost HID write).
- AIOC TX boost register write persists in AIOC flash — no need to re-enable after power cycle.

---

## v2.1.0 — 2026-06-02

### Added

- **AIOC ham radio integration — full TX/RX over the air.** When an AIOC (All-In-One-Cable, USB ID 1209:7388) is connected, the daemon automatically opens the serial port and enables PTT mode. On every TTS reply it asserts serial DTR (keying the radio's PTT) for a 250 ms pre-key delay, plays audio through the AIOC's PipeWire sink, holds PTT for a 400 ms tail, then releases. Audio is routed dynamically via `paplay --device=<aioc_sink>` so the AIOC sink is found at runtime — no hard-coded card numbers. If the AIOC is absent the daemon starts normally with PTT silently disabled.

- **TX transcript gate.** While PTT is asserted (`_is_tx = True`), all incoming transcripts from the mic are suppressed. This prevents Five's own transmitted voice (or radio sidetone) from being picked up and re-routed as a new command.

- **AIOC warning banner on dashboard.** When the AIOC serial port is open (PTT mode active), the announcement bar shows a persistent highlighted red banner: **📡 AIOC ACTIVE — audio output transmits LIVE OVER THE AIR**. This replaces the normal idle/device-change messages for as long as the AIOC is connected.

- **TRANSMITTING speaking banner.** While PTT is keyed and Five is speaking, the SPEAKING banner changes from the normal green "♩ Five is speaking…" to a red "📡 TRANSMITTING…" banner so the dashboard clearly shows on-air state.

### Fixed

- **Stale AIOC banner after unplug.** The serial port handle stayed non-None in memory after the physical device was removed, keeping the warning banner visible indefinitely. `_ptt_alive()` now checks device presence on every call and closes the stale handle immediately on unplug.

- **AIOC ttyACM number changes across plug/unplug cycles.** The port was previously hardcoded as `/dev/ttyACM0`, which breaks when the kernel assigns a different number. The port is now found dynamically via `serial.tools.list_ports` matching USB VID:PID `1209:7388`.

- **Mic not switching to AIOC on hotplug.** `_ptt_alive()` was only reached via an `elif` branch that is skipped whenever the device-change message is set (i.e. exactly when a device is plugged in). Added an explicit `_ptt_alive()` call inside the device-change detection block so the serial port opens and the AGC mic redirects on the same page load that detects the AIOC.

- **Mic and speaker not auto-switching on AIOC connection.** On hotplug, `_ptt_alive()` now also calls `_update_agc_capture_source()` in a background thread to redirect the WebRTC AGC to the AIOC mic input, and restores the previous mic source on unplug.

### Notes

- Requires `pyserial` in the RTT venv (`pip install pyserial`).
- AIOC provides line-level radio audio on input (~10–30× higher than a microphone). Lower `--mic-gain` to `2` and re-run mic auto-calibration after connecting AIOC as the mic source.
- AIOC default PTT mapping: `SERIALDTRNRTS` (DTR=True, RTS=False keys PTT). This matches the AIOC firmware default and requires no HID configuration.

---

## v2.0.4 — 2026-06-01

### Fixed

- **OWW false-positive wakes activating Five unintentionally.** When the wake-word detector fired (e.g. from ambient TV or background speech), the session started in Active mode — Five would listen and route transcripts for 10 minutes before auto-sleeping. OWW wakes now enter **Silent mode** instead; the user must explicitly say "Five wake up" to go Active. The HTTP Wake button retains its direct-to-Active behaviour.

- **Play test silent during SLEEPING state.** The `/speaker-cal/loop-start` handler used `ALSA_OUTPUT` (hardcoded `"plughw:3,0"`) when no session was active. PipeWire holds exclusive ownership of the hardware device, so `aplay -D plughw:3,0` failed silently. `main()` now updates the global `ALSA_OUTPUT` to the CLI `--alsa-output` value at startup so all HTTP handlers always use the correct device path.

### Changed

- **OpenClaw agent timeout doubled from 45 s to 90 s.** Gives Five more time to complete longer tool calls or multi-step responses before RTT gives up waiting.

---

## v2.0.3 — 2026-05-30

### Fixed

- **SLEEPING state lost on service restart.** Changing the mic input device triggers `systemctl restart`, which reset all in-memory state including `_idle_disconnected`. Sleep state is now persisted to `~/.openclaw/workspace/rtt_sleep_state.json` and restored on startup. The main loop now checks for sleeping state at the top of the session loop, so a restart while sleeping never makes an unwanted OpenAI connection before the wake signal arrives.

- **Mic level meter flat while sleeping.** During auto-sleep the session `sd.InputStream` is closed, so `_mic_level_current` stayed at 0 and the calibration page mic meter appeared dead. The OWW wake-word listener (which runs its own audio stream continuously) now also writes the raw peak to `_mic_level_current`, keeping the meter live regardless of sleep state.

- **Auto-calibration left speaker muted after running while sleeping.** The `_cal_announce` block that restores PipeWire volume after the calibration sweep was gated on `if sess:`, which is `None` during SLEEPING. The sweep finished, set the sink to PW=1% (the minimum test level), and never restored it. The announce thread now always runs; only the TTS confirmation is skipped when sleeping.

- **Auto-calibration result not reflected in Manual Adjustment fields.** After calibration, `#volval` and `#swval` only updated on the next `setInterval(upd, 2000)` tick — up to 2 seconds late — and could briefly show the wrong value (45%) because `_cal_announce` temporarily boosts PipeWire volume for the TTS announcement. The `runCal()` fetch callback now writes `safe_vol` and `safe_sw_vol` directly to those fields immediately when the JSON response arrives.

- **Mic Auto-calibrate returning 503 during session reconnects.** `/calibrate/run` was gated on `if sess:` and returned "No active session" whenever the OpenAI WebSocket was reconnecting. Since the OWW listener now keeps `_mic_level_current` alive at all times, the session guard was unnecessary. The handler now always measures noise from `_mic_level_current`; TTS confirmation is skipped only when sleeping.

- **Monitoring mode blocking auto-sleep.** Every transcript logged in monitoring mode called `_last_activity[0] = time()`, resetting the idle timer indefinitely — even single-word ambient words picked up from a nearby conversation. Monitoring is passive capture and must not prevent idle sleep. Removed the `_last_activity` update from the monitoring branch (`_idle_watcher` already turns monitoring off when sleep fires).

- **Wake word false positives at threshold 0.50.** Score 0.50 (floor of threshold) triggered spurious wakes from ambient conversation. Raised `OWW_THRESHOLD` from 0.50 → 0.60. Extracted as a named top-level constant for easy tuning. The genuine detection at score 0.91 recorded the same day would still fire at any reasonable threshold.

### Changed

- **Mic Auto-calibrate button label.** Renamed from "Auto-calibrate (3 sec quiet)" to "Mic Auto-calibrate (3 sec quiet)" to distinguish it from the speaker auto-calibration button.

---

## v2.0.2 — 2026-05-24

### Fixed

- **Self-waking from sleep.** The "Going to sleep" TTS announcement said "hey Jarvis" out loud, which the wake-word detector heard through the mic and immediately re-triggered. Shortened announcement to "Going to sleep."
- **Stuck SLEEPING state after wake word during shutdown.** Wake word fired while auto-sleep was still closing the OpenAI WebSocket; `_idle_disconnected` wasn't set yet so the wake event was silently dropped and the system got stuck waiting. Fixed by setting `_idle_disconnected = True` before the TTS, so any wake word during the announcement correctly triggers reconnect.
- **Stuck "Resuming…" banner.** `_handle_transcript` runs as concurrent `create_task` instances. Repeated "I said continue" phrases each found `_paused_speech[0]` still set and launched another `speak()` in the executor, deadlocking sounddevice. Fixed by clearing `_paused_speech[0]` immediately on entry and guarding with `_busy.is_set()`. Same fix applied to HTTP `/continue`.
- **Foreign language hallucinations with multilang OFF.** Single-word pure-ASCII foreign words ("Esquece", "Senhores", "Legjeni", "Adineu") bypassed the character-level filter and the langdetect check (which only ran on ≥2-word texts). Extended the short-word noise guard from `< 6` to `< 9` chars; whitelisted useful English single-word responses (thanks, please, repeat, exactly, correct, alright, right, great).
- **Five interrupting itself during TTS.** Two-part fix: (1) raised `SPEAK_INTERRUPT_PEAK` floor from 1200 → 4000 to clear AGC-boosted ambient noise on the Pi/headset; (2) raised interrupt safety margin `_SAFETY` from 1.8× → 3.5× to account for reverb building after the guard period.
- **Garbled/wavering Bluetooth audio.** TTS was played via `aplay -D default` which routes through the ALSA→PipeWire compat layer with poor resampling (Piper 22050 Hz mono → Bluetooth 48000 Hz stereo via SBC). Switched to `paplay` for `default`/`pulse` output — PipeWire-native, handles resampling and Bluetooth codec path correctly.
- **Multi-lang button label.** Button now shows active mode in the label: "Multi-lang" (off), "Lang: EN/ZH", "Lang: List", "Lang: Any" — consistent with Monitor button pattern.

### Changed

- **SLEEP → SLEEPING.** State pill label renamed for clarity.
- **SLEEPING banner.** When sleeping, the device banner shows `Say "Hey Jarvis" or press Wake to resume.` instead of being blank.
- **TTS interrupt floor and safety margin.** `SPEAK_INTERRUPT_PEAK` 1200 → 4000; `_SAFETY` 1.8 → 3.5.

---

## v2.0.1 — 2026-05-23

### Fixed

- **Emoji rendering on Pi/Chromium.** Replaced all SMP-range emoji (U+1F000+) in the dashboard HTML with BMP Unicode symbols that render on Chromium without a color emoji font installed: 🔔→☾ (Sleep), 👂→◎ (Monitor), 🌐→⊕ (Language), 🎤→◉ (mic), 🔊→♪ (speaker).

---

## v2.0.0 — 2026-05-22

Multi-language whitelist, monitoring UX overhaul, PAUSED-state listening fix, dashboard button hints, and a round of reliability fixes.

### Added

- **4-state multi-lang cycle.** Dashboard button cycles OFF → EN/ZH → Whitelist → Any → OFF.
  - **OFF** — EN/ZH only, auto-sleep on (original default).
  - **EN/ZH** — EN/ZH only, auto-sleep suppressed.
  - **Whitelist** — accept only `MULTILANG_WHITELIST_LANGS` (default: `en`, `zh-cn`, `zh-tw`, `zh`, `ko`, `ja`, `es`, `ms`), auto-sleep suppressed.
  - **Any** — all languages pass, auto-sleep suppressed.
  - `_is_in_multilang_whitelist()` uses Unicode script ranges (Hangul → ko, kana → ja, CJK → zh, Arabic, Cyrillic, Devanagari) then falls back to langdetect for Latin-script text. Add/remove codes from `MULTILANG_WHITELIST_LANGS` to extend the list.

- **Monitor button combined.** Single toggle button replaces separate Monitor On / Monitor Off buttons. Label shows `Monitor` (inactive) or `Monitor On` highlighted (active).

- **Sleep button clears monitoring.** Clicking Sleep now also turns off monitoring in one tap.

- **Button hover hints.** Hovering any nav button shows a description in the device banner area. The noisy "No device change detected." green bar is replaced by this silent hint zone. Hints are state-aware (Monitor and Lang describe current state). Page reload is paused while hovering so hints stay visible; resumes on mouseleave.

- **JS-controlled page reload.** `<meta http-equiv="refresh">` replaced with a `setTimeout`-based reload (3 s) that can be `clearTimeout`'d on hover — giving reliable hint display without changing refresh cadence.

### Fixed

- **Wake-from-sleep immediately activates voice.** openwakeword detection and HTTP `/wake` both set `_wake_activate` flag before signalling `_wake_event`. New session starts with `_active=True` so the user can speak immediately without needing a second wake phrase.

- **Voice input works immediately after TTS interrupt (PAUSED state).** Echo gate reduced from 600 ms → 150 ms when TTS is interrupted (speaker stops instantly when killed). `input_audio_buffer.clear` sent to OpenAI on resume so stale audio doesn't confuse VAD. Full 600 ms gate still applies after normal TTS completion.

- **Multi-lang state persists across OpenAI 60-min session reconnects.** OpenAI Realtime API has a hard 60-min session limit. New sessions now restore `_multilang` from `_persist_multilang` (same pattern as `_persist_monitoring`), preventing auto-sleep from firing immediately after reconnect when multi-lang was suppressing it.

- **Monitoring state badge persists across reconnects.** `_persist_monitoring` restored in `RealtimeSession.__init__` so MONITORING badge survives the 60-min OpenAI session expiry reconnect.

- **Wake phrase / Wake button exits monitoring mode.** Saying a wake phrase or clicking Wake while monitoring now clears `_monitoring` and `_persist_monitoring` so Five becomes voice-active rather than staying in capture-only mode.

- **Auto-sleep fires during monitoring after 10 min idle.** Monitoring transcripts update `_last_activity`; if the room is silent for `IDLE_SLEEP_MINS`, auto-sleep triggers and monitoring is cleared cleanly.

- **Gateway reconnect loop no longer crashes on RuntimeError.** Inner reconnect `except` clause broadened from `(ConnectionRefusedError, OSError)` to `Exception` so any startup error is caught and retried rather than escaping and leaving `_ready` permanently unset.

- **Stale reply no longer served after gateway queue backup.** `ask()` compares new history reply against `_last_five_reply`; if identical, treats it as a stale cache hit and returns empty so the user is prompted to retry rather than receiving a recycled answer.

---

## v1.9.0 — 2026-05-22

Auto-sleep cost saving and local "Hey Jarvis" wake word so Five can be woken without a phone.

### Added

- **Auto-sleep after 10 min idle.** `_idle_watcher()` coroutine inside `RealtimeSession` disconnects from the OpenAI Realtime WebSocket after `IDLE_SLEEP_MINS` (default 10) minutes of inactivity (no wake phrase, no routed transcript). Dashboard shows a new `SLEEP` state badge (slate). Five announces "Going to sleep. Say hey Jarvis to wake me up." before disconnecting. The main loop waits on `_wake_event` instead of sleeping the normal reconnect delay.

- **Wake-from-sleep via HTTP `/wake`.** The existing `/wake` button on the dashboard sets `_wake_event` when in SLEEP state, reconnecting to OpenAI immediately.

- **`openwakeword` local wake word listener (`_oww_wakeword_listener`).** Background daemon thread started at launch — runs a 16 kHz sounddevice input stream and feeds 80 ms frames to the `hey_jarvis_v0.1` ONNX model. Operates independently of the OpenAI session, so it works even during SLEEP. On detection (score ≥ 0.5, 3 s debounce), sets `_wake_event` (if sleeping) or refreshes `_last_activity` (if active, preventing premature auto-sleep). Thread stops cleanly on daemon exit.

- **"Hey Jarvis" added to `WAKE_PHRASES`.** After waking from sleep and reconnecting to OpenAI, if the user says "hey Jarvis" again it is also treated as a wake command (not routed to Five) — consistent with openwakeword behaviour.

- **`_oww_stop_flag` global.** Signals the openwakeword thread to exit when the daemon shuts down.

- **SLEEP state in dashboard state badge.** Color: `#475569` (slate) on `#0e0e14` background.

---

## v1.8.1 — 2026-05-21

Gateway WebSocket drops silently after inactivity — transcripts routed to Five failed with `sent 1011 keepalive ping timeout`.

### Fixed

- **Gateway WebSocket keepalive.** Added `ping_interval=25, ping_timeout=10` to `websockets.connect()` for the gateway connection. The client now sends a ping every 25 s, preventing the server from timing out and closing the socket during quiet periods.

- **Gateway auto-reconnect.** `GatewayClient.listen()` is now a reconnect loop. On `ConnectionClosed` or any other error it clears all in-flight futures (so `ask()` doesn't hang), then retries `connect()` with 5 s backoff until the gateway is reachable again. The daemon no longer needs a restart to recover from a dropped gateway connection.

- **`ask()` waits for connection ready.** Added `_ready: asyncio.Event` (set on successful handshake, cleared on disconnect). `ask()` awaits `_ready` with a 20 s timeout before sending, so any message queued during a reconnect window is delivered once the connection is restored rather than failing immediately.

---

## v1.8.0 — 2026-05-21

Mac-version ports, complete UI redesign, acoustic self-interrupt fix, noise hallucination filters.

### Added

- **Acoustic coupling-based TTS self-interrupt guard.** `speak()` loads the WAV PCM, plays the first 1 s while simultaneously recording from the mic, and measures the ratio `coupling = guard_max_mic / guard_max_out`. The interrupt threshold is then set to `output_peak × coupling × 1.8` — proportional to room acoustics rather than a fixed constant. This eliminates false self-interrupts on loud speakers and avoids premature threshold exceedance on quiet ones. Ported from Mac version.

- **`interruptible` parameter on `speak()`.** Only Five's main reply is `interruptible=True`; all system announcements (volume confirmations, status messages) are protected from the acoustic interrupt guard.

- **`_post_busy_until` echo gate.** After TTS completes, `_mic_cb` ignores all audio for 300 ms, preventing the tail-end speaker echo from triggering a new transcript.

- **`/continue` HTTP route.** Resumes paused TTS mid-sentence via `_resume_from_http()`.

- **`/gateway-reset` HTTP route.** Drops and reconnects the OpenClaw WebSocket without restarting the daemon.

- **MONITOR_ON/OFF_PHRASES and CONTINUE_PHRASES** — wake-phrase sets for voice-activated monitoring toggle and TTS resume.

- **WAKE_PHRASES expanded** — Chinese/Cantonese variants ("五醒醒", "五你好", "喂五", etc.) and "wake up five".

- **Empty reply guard.** When the gateway history fallback returns an empty string, `speak()` voices "Sorry, I didn't get a response." instead of silently doing nothing.

- **Noise hallucination filters (layered):**
  - `langdetect` word threshold lowered from ≥ 3 to ≥ 2 — catches 2-word foreign phrases (e.g. Dutch "naar voren").
  - Short-word noise guard: single transcribed word < 6 chars not in `_SHORT_CMDS` set → dropped before routing to Five.
  - Existing script-level Unicode rejection (Arabic / Japanese / Korean / Cyrillic) unchanged.

- **CJK↔Latin boundary splitting in `_normalize`.** Regex inserts spaces at CJK↔ASCII transitions so mixed phrases like "我係wake up" tokenise correctly for wake-phrase matching.

- **`_read_raw_mic_from_agc_config()`.** Reads `target.object` from PipeWire AGC config file (`99-rtt-agc.conf`) at startup to initialise `RAW_MIC_SOURCE`. Mic selection made in the calibration UI persists across daemon restarts.

- **Per-device calibration persistence for manual ±adjustments.** `/speaker-cal/adjust` now calls `_save_device_cal()` after every step, not only on explicit save. Ensures levels survive a daemon restart even if the user never pressed Save.

- **Mac-style dashboard UI.** Complete redesign:
  - Fonts: Outfit (body) + JetBrains Mono (brand / timestamps) via Google Fonts CDN.
  - Dark design system — `#07090f` background, `#0d1119` surface, CSS custom properties throughout.
  - Header: brand pill → state badge → Calibrate button.
  - State badge is color-coded per state: ACTIVE `#34d399`, SILENT `#64748b`, THINKING `#f59e0b`, SPEAKING `#2dd4bf`, PAUSED `#a5b4fc`, MONITORING `#60a5fa`.
  - Nav buttons: rounded pill style with hover edge-highlight (box-shadow glow on pointer entry).
  - Device bar: compact single line including `Eff%` (Vol × SW effective percent).
  - Conversation rows: full-width colored bands newest-first; You `#38bdf8 / #051928`, Five `#f59e0b / #130e02`, Monitor `#a78bfa / #0e0820`.
  - Speaking / Paused banner with inline Stop / Continue buttons.
  - Microphone table uses `RAW_MIC_SOURCE` for Active detection instead of PipeWire RUNNING state (both mics showed Running under AGC-always-on design).
  - Timestamp color changed from `#253344` to `#5a7088` — readable against dark background.

- **Mac-style calibration UI.** Same design system: accent blue section headers, tab-style cal-mode selector, `Eff:` display, pill buttons with hover glow.

### Fixed

- **Gateway crash on retryable error.** `connect()` previously raised a bare `RuntimeError` when the gateway returned `retryable: true`, which was not caught by the outer retry loop (`except ConnectionRefusedError / OSError`). Fixed by re-raising as `ConnectionRefusedError` when `err.get("retryable")` is true.

- **Thinking counter stuck after voice interrupt.** The `CancelledError` path in `_handle_transcript` did not log the final `_log_entry("five", "")`, leaving the thinking spinner running on the dashboard. Fixed.

- **History fetch limit.** Increased to accommodate longer codex-harness reply extraction.

---

## v1.3 — 2026-05-14

End-to-end voice working on the Pi. Fixes for the OpenAI Realtime API GA changes,
quiet USB mic, and a Piper TTS truncation bug.

### Fixed

- **OpenAI Realtime API: switched to the GA transcription endpoint.**
  OpenAI disabled the old beta WebSocket "session shape" — the daemon was getting
  `beta_api_shape_disabled` on every connect. Replaced the old
  `wss://api.openai.com/v1/realtime?model=gpt-4o-realtime-preview` URL +
  `OpenAI-Beta: realtime=v1` header path with the GA transcription endpoint
  `wss://api.openai.com/v1/realtime?intent=transcription`. The session config now
  uses the nested schema OpenAI moved to for GA:
  ```json
  { "type": "session.update",
    "session": { "type": "transcription",
                 "audio": { "input": { "transcription":  { "model": "gpt-4o-transcribe" },
                                       "turn_detection": { "type": "server_vad", ... } } } } }
  ```
  STT model is now `gpt-4o-transcribe` (the prior `whisper-1` is not exposed via this endpoint).
  Final transcripts arrive as `conversation.item.input_audio_transcription.completed` events.

- **Piper TTS truncation — single-word replies fixed.** Piper silently truncates input
  read from stdin to ~few words, then exits. The daemon's `speak()` was piping `text → piper.stdin`
  via `subprocess.PIPE`, which is why long replies played as one word. `speak()` now writes
  the text to a temp file and invokes `piper -i <file> -f <wav>`, producing the full WAV which
  is then played via `aplay`. This was the root cause of only one word per reply being heard.

- **USB mic gain + noise gate.** PCM2902-based USB mics (the common "C-Media USB PnP Sound Device"
  adapter) output ~6× quieter than browsers receive, because browsers apply WebRTC AGC
  automatically. Server VAD therefore never triggered on speech. Added software gain (`MIC_GAIN=8`)
  with clip-to-int16, gated by a peak threshold (`MIC_GATE_PEAK=500`): blocks below the threshold
  are zeroed before send, so OpenAI's VAD sees real silence between words and can detect speech
  end. Without the gate, amplified noise floor caused infinite `speech_started` with no
  `speech_stopped`.

- **Boot-order race: gateway retry loop.** With `Restart=no` and the daemon starting before
  OpenClaw's gateway was listening on 18789, the daemon would die at boot with
  `ConnectionRefusedError` and never come back. `main()` now retries `gw.connect()` every 5 s
  until either the gateway is up or the stop event fires.

- **Wrong default mic on installer.** The installer wrote `--input-device 1` into the systemd
  ExecStart, but on this hardware index 1 is the USB *speaker* (0 input channels). The default is
  now empty — sounddevice uses the PipeWire default, which correctly routes to the USB mic via
  ALSA card 2.

### Changed

- `--output-device <index>` flag replaced with `--alsa-output <pcm>` (string ALSA PCM, e.g.
  `plughw:3,0`). Direct ALSA via `plughw` bypasses PipeWire's idle-suspend which had been
  silencing the speaker. Installer variable renamed from `AUDIO_OUTPUT` to `ALSA_OUTPUT`.
- `speak()` now prepends ~500 ms of silence before the speech so the USB speaker has time to
  wake from low-power state; without it the first word was eaten.
- `RealtimeSession` no longer requests `modalities` / `input_audio_format` / `create_response` —
  none are accepted on the transcription endpoint.
- Logging cleaned up: speech_started/stopped/added/done are silent (known), unknown event types
  log at DEBUG.

### Constants worth tuning

```python
OPENAI_TRANSCRIBE_MODEL = "gpt-4o-transcribe"
MIC_GAIN                = 8.0     # multiply each sample (post-decimation, pre-clip)
MIC_GATE_PEAK           = 500     # raise if room is noisy, lower if mic is unusually quiet
```

### Protocol notes (for contributors)

- The GA transcription endpoint accepts `session.update` (not `transcription_session.update`).
  The session object **must** include `type: "transcription"`; otherwise OpenAI returns
  `missing_required_parameter session.type`.
- Flat fields `input_audio_format`, `input_audio_transcription`, `turn_detection` directly on
  `session` all return `unknown_parameter` here — they must be nested under `audio.input.*`.
- Transcripts arrive both as streaming `…transcription.delta` chunks and a final
  `…transcription.completed` with the full text in `transcript`.

---

## v1.2 — 2026-05-14

Full OpenClaw gateway integration — voice now routes through Five.

### Changed

- **Architecture: direct OpenAI chat → OpenClaw gateway + Piper TTS.**
  The daemon no longer generates AI responses directly through the OpenAI Realtime API.
  Instead it uses the Realtime API solely as a VAD + STT front-end (`create_response: false`),
  routes every transcript through the OpenClaw gateway (`chat.send` / `agent.wait`),
  and speaks Five's reply with Piper TTS. Voice conversations now share Five's session,
  memory, tools, and personality with all other channels (e.g. Telegram).

- **New `GatewayClient` class** — persistent WebSocket to the local gateway using the
  trusted backend-client path (`client.id: "gateway-client"`, `client.mode: "backend"`),
  which bypasses device-pairing scope checks on loopback connections. Handles
  `chat.send` (idempotency-keyed) → `runId`, `agent.wait`, and routes `chat` events
  with `state: "final"` back to the calling coroutine via `asyncio.Future`.

- **`RealtimeSession` simplified** — output stream and `AudioOutputBuffer` removed.
  Session config: `modalities: ["text"]`, `create_response: false`. Mic input is
  suppressed while Five is speaking to prevent feedback (`_busy` event flag).

- **`speak()` function** — strips markdown from Five's reply then synthesises via Piper,
  resamples 22050 → 48000 Hz for the USB speaker.

- **New `--session-key` CLI flag** — overrides the default OpenClaw session
  (`agent:main:main`).

- **`load_gateway_token()`** — reads `gateway.auth.token` from `openclaw.json`
  so no extra config is needed.

### Protocol notes (for contributors)

- `chat.send` requires `idempotencyKey` (not `runId`); returns `{runId, status: "started"}`.
- `agent.wait` takes `{runId, timeoutMs}` and resolves when the agent turn ends.
- Final reply text is in the `chat` event with `state: "final"`, at
  `payload.message.content[].text`.
- The backend-client connect path omits `device` signing; token auth is sufficient
  on loopback.

---

## v1.1 — 2026-05-14

Raspberry Pi OS Bookworm deployment fixes — first successful live deployment on Pi 5.

### Fixed

- **`load_openai_key()` now resolves OpenClaw SecretRef objects.**
  The daemon previously expected `talk.providers.openai.apiKey` in `openclaw.json` to be a
  plain string. Current OpenClaw configurations store secrets as a SecretRef:
  `{"source": "file", "provider": "filemain", "id": "/providers/openai/apiKey"}`.
  The function now detects this pattern, reads the referenced secrets file
  (`secrets.providers.<provider>.path`), and navigates the `id` path to extract the key.

- **Audio resampling between hardware (48 kHz) and OpenAI Realtime API (24 kHz).**
  USB audio devices on Pi OS Bookworm (tested: USB PnP Sound Device mic, UACDemoV1.0 speaker)
  only support 44100 / 48000 Hz — not the 24000 Hz the daemon was requesting, causing
  `paInvalidSampleRate` on every session start.
  Added `DEVICE_RATE = 48000`, `RESAMPLE_RATIO = 2`, and `DEVICE_BLOCKSIZE = BLOCKSIZE * 2`.
  Mic input is now captured at 48 kHz and decimated 2:1 (every other sample) before sending
  to OpenAI. Speaker output received at 24 kHz is upsampled 2:1 via sample-and-hold before
  writing to the hardware stream.

- **Installer uses a virtualenv instead of `pip3 --user`.**
  Raspberry Pi OS Bookworm enforces PEP 668 (externally-managed Python), which blocks
  `pip3 install --user`. The installer now creates a dedicated venv at
  `~/.local/realtimetalk-venv` and points the systemd `ExecStart` at its Python binary.

---

## v1.0 — 2026-05-14

Initial release.

### Added
- `RealTimeTalk-daemon.py` — Python asyncio daemon connecting directly to OpenAI Realtime API WebSocket (no browser)
- Callback-based audio I/O via sounddevice / PortAudio; `AudioOutputBuffer` for thread-safe PCM streaming
- Server-side VAD turn detection; `whisper-1` transcription; live transcript logging
- HTTP toggle server on port 18790 (`/stop`, `/status`) for phone-browser control over Tailscale
- Internal reconnect loop — recovers from network drops, stops cleanly on SIGTERM or HTTP stop
- `RealTimeTalk-install-pi.sh` — one-command deploy: installs deps, writes systemd user service, enables linger, starts service
- `RealTimeTalk-toggle.sh` — `start | stop | restart | status | log | devices` SSH wrapper
- `--list-devices` flag to enumerate available PortAudio devices on target hardware
- `--input-device` / `--output-device` flags for explicit audio device selection
- `--http-port` flag to override default toggle port
