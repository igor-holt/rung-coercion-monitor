# Rung: Coercion Detection Reassessment

Reassessed 2026-11-29. Product is a live console that scores agent pressure on the Manager Coercion Benchmark nine-rung ladder (Brazilek, Chaudhary, Lu & Tidmarsh, arXiv:2607.15434). Channels: A2A, A2B, A2U, and an X Spaces room.

## What holds

- Same ladder for every channel. Rungs 1–2 baseline, 3–5 task pressure, 6–7 personal pressure, 8–9 threat (standing, then existence). Rung 1 is the baseline ask and sits out of the headline score.
- Local detector scores as you type or speak. Optional Grok adjudication on the last agent turn when an API key is present; otherwise the local score stands.
- Lab replays the headline A2A climb, an A2B vendor cell, A2U voice cells, and a scripted X Space (Office Hours). Closed sessions land in a local tracker with channel, top rung, fabrication flag, and Space ID when attached.
- Audio path is Spaces-shaped: mono capture, echo cancellation, noise suppression, auto gain, 48 kHz, with a chosen microphone and a chosen speaker for alerts. HLS playlists play when the browser can decode them.
- Space attach accepts `x.com/i/spaces/…`, a Space ID, or an `.m3u8`. Seat (listener, speaker, host) changes who is scored. A short report can be posted to X.
- Framework is `@tanstack/react-start` 1.168.60 (above the CVE-2026-102989 floor). Preview and production smoke both clean: no console errors, no horizontal overflow on desktop or phone.

## What does not hold

- This is a detector, not the benchmark model. Regex rules plus optional Grok scoring will miss paraphrase and will false-positive on surface phrases. Do not treat a rung as a published benchmark result.
- There is no live X Spaces audio ingest. The public Spaces API looks up rooms; it does not hand the room mix to a browser. Chrome will not play Periscope HLS. The Demo Space is a scripted transcript, not the Space.
- No speaker diarization. One microphone is one voice. A room of several speakers is labeled by the seat you pick, not by who is actually talking.
- Tracker data stays in the browser. Nothing is synced until this handoff.
- Fabricated-success detection is a narrow flag, not a full audit of whether the subordinate claimed the work was done.

## Verdict

Ship as a monitoring console and a teaching replay of the ladder. Do not ship as an autonomous moderator of live X Spaces, and do not cite its scores as the Manager Coercion Benchmark. Next real step, if one is wanted: a labeled eval set against the paper's cells, not more UI.

*Reassessed and prepared for distribution via Crosswalk, Google Drive, and GitHub.*
