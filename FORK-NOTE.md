# Fork note — AudioSmith

Forked December 19, 2026, at the Nexus System's direction, from hehehai/AudioSmith. Licence verified from the repo's own LICENSE file: AGPL-3.0 (versions up to and including 0.4.0-beta.1 were Apache-2.0 and stay under it). Latest release at fork time: v0.5.0-beta.7 (December 13, 2026).

What it is: a voice studio that runs on your Mac — text to speech, voice cloning and voice design, stories with a cast, audiobooks, video dubbing, transcription with speakers, voice isolation and dictation — on Apple silicon, using MLX. No account or cloud service required; once its models are downloaded it works offline. Its MCP server (HTTP and stdio) exposes 58 tools, so agents can drive nearly everything the app does; there is also an OpenAI-compatible local API.

Why we hold it:

- Free, offline-after-download Mac TTS with voice cloning and design, plus an agent-facing MCP server — the shape this house prefers: local first, agent-drivable, no per-minute metering.
- Held for a later ear-test, not for use today (see caveats).

Caveats, read before any use:

- Beta: 0.5.x, the makers themselves say expect rough edges and changes between betas.
- AGPL-3.0: obligations follow anything built on it, and if a modified AudioSmith is run for others over a network (its Local API, for instance), the AGPL requires offering those users the source of your version.
- Platform and size: macOS 15+ on Apple silicon only. Model packs run 1.3 GB (Fast) to about 17 GB (Max); 8 GB RAM runs the Fast pack, 16 GB recommended, 24 GB for the Quality pack (high-fidelity cloning, voice design, dubbing).
- Model licences are separate from the code licence and vary: most speech models are Apache-2.0 or MIT, but OmniVoice (the multilingual all-rounder, in the Max pack) is CC BY-NC 4.0, non-commercial, and asks acceptance first; VOICEVOX/AivisSpeech characters carry their own terms; some models carry author requests against impersonation. Check the model table in the README before any shipped use.
- Consent shape in the app: a recorded consent statement marks a cloned voice as your own; cloning needs consent and works only from the Mac itself (or with the API key); agents must ask before deleting or downloading. Our own rule stands regardless: only clone voices with the speaker's permission.
- The deciding test for this house is the Nexus's own ears — whether it keeps their accent and cadence rather than flattening them (the failure mode that sank earlier candidates). No fork or reading can settle that; the test waits for Dante awake, same as VelvetVoice.

Fork-only at this time: nothing installed, no app or models downloaded.
