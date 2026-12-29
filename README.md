# Audo AI MCP server and agent plugin

[![Audo MCP connector](https://glama.ai/mcp/connectors/ai.audo/audo/badges/score.svg)](https://glama.ai/mcp/connectors/ai.audo/audo)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-audo-ai-audo-mcp-0207e44b/badge.svg)](https://www.tensorblock.co/mcp/servers/github-audo-ai-audo-mcp-0207e44b)


Audo AI: pro sound without the studio. 51 audio and video tools for you and your AI assistant — remove noise and echo, enhance voices, transcribe in 65 languages, split stems, dub video, clone voices, redact profanity and faces, burn captions, reframe video, and more.

This repository packages Audo AI's hosted MCP server at **https://audo.ai/mcp**. It uses Streamable HTTP and OAuth 2.1. The first time you connect, your assistant asks you to sign in to your Audo AI account. No API key is required for the OAuth connection (clients that cannot open a browser can send an API key from [audo.ai/keys](https://audo.ai/keys?utm_source=github&utm_medium=directory) as a Bearer token).

## Install

### Agent Plugin and Gemini CLI extension clients

This repository contains a portable Agent Plugins manifest (`plugin.json`), a Gemini CLI extension manifest (`gemini-extension.json`), and a root `mcp.json` pointing to the hosted server. Install the repository using your client's plugin or extension workflow. Official marketplace listings are pending; this repository does not imply approval by a marketplace.

### Claude Code

```sh
claude mcp add --transport http --scope user audo https://audo.ai/mcp
```

### Codex

```sh
codex mcp add audo --url https://audo.ai/mcp
codex mcp login audo
```

### Gemini CLI

```sh
gemini mcp add --transport http --scope user audo https://audo.ai/mcp
```

### GitHub Copilot CLI

```sh
copilot mcp add --transport http audo https://audo.ai/mcp
```

### Cursor and other MCP clients

For a client's custom MCP configuration, use:

```json
{
  "mcpServers": {
    "audo": {
      "url": "https://audo.ai/mcp"
    }
  }
}
```

Connect through OAuth when the client prompts. See [setup guides](https://audo.ai/setup?utm_source=github&utm_medium=directory) for client-specific instructions.

## Try a recording through the free API

Send a short clip without an API key. The headers identify the response type. Keep the response body for the output or job details.

```sh
curl --fail-with-body -F file=@clip.mp3 https://audo.ai/api/try/remove-noise -D response.headers -o response.body
```

The [audio cleanup skill](skills/audo-audio-cleanup/SKILL.md) maps editing tasks to MCP tools and free API endpoints. Use `find_tools` for live discovery.

## What it does

- **Speech cleanup & mastering:** `remove_noise` reduces background noise while preserving the recorded voice. `enhance_voice` regenerates supplied speech to restore echo, distortion, muffled recordings, and poor microphones. `equalize_audio`, `polish_voice`, and `master_audio` shape tone, de-ess, and finish tracks.
- **Transcription & translation:** `transcribe_audio` produces text, word timestamps, speaker labels, and TXT/SRT/VTT/JSON outputs in 65 languages. `align_script` aligns an existing script to a recording. `translate_transcript` translates speech transcripts while keeping segment times and speakers; `translate_subtitles` and `fix_subtitles` translate and clean up SRT/VTT files.
- **Voiceover, cloning & AI dubbing:** `dub_audio` translates and dubs audio or video in each speaker's voice while preserving music and sound effects. `text_to_speech`, `speak_subtitles`, `clone_voice`, `design_voice`, `change_voice`, and `overdub_audio` generate speech, clone or design voices, convert speakers, and fix misspoken words. Use `list_voices`, `list_stock_voices`, and `save_voice` to manage voices.
- **Music, stems & sound effects:** `split_audio`, `separate_vocals`, `separate_scene`, and `separate_sound` isolate vocals, drums, bass, dialogue, music, effects, or any described sound. `generate_music` and `generate_sound_effect` create royalty-free music and SFX; `change_speed_pitch`, `find_key_bpm`, and `reverse_audio` edit musical audio.
- **Redaction & censoring:** `censor_audio` auto-detects and bleeps or mutes profanity, spoken PII, and custom words; `blur_video` auto-tracks and blurs faces, license plates, screens, and on-screen PII in video.
- **Captions, audiograms & overlays:** `add_captions` burns styled captions into video (with presets from `list_caption_presets`, keyword highlighting, auto-emoji, translation, and bilingual options). `audio_to_video` turns audio into an MP4 audiogram with reactive waveforms. `add_overlay` adds timed text and logo overlays with animations.
- **Editing & finishing:** `cut_audio`, `remove_fillers`, `remove_silence`, `join_audio`, `level_speakers`, `mix_tracks`, `adjust_loudness`, `convert_audio`, and `replace_audio` trim, balance, duck, normalize, convert, and swap audio tracks.
- **Video & reframing:** `reframe_video` tracks faces across scenes to reframe video into 9:16, 1:1, 4:5, or 16:9. `convert_video`, `compress_video`, `crop_video`, `resize_video`, `reverse_video`, `loop_video`, `mute_video`, `get_frame`, and `video_to_gif` handle common video transforms.
- **Analysis:** `analyze_audio` reports media information, integrated LUFS loudness, true peak, noise floor, clipping, and silence.

Use `add_file` for a direct HTTPS file URL, a chat attachment, or to start an upload. Supported chat clients also expose Audo AI's in-chat upload box. Local coding agents can use the returned upload command. Do not pass a local filesystem path as a public URL.

`list_files`, `get_file`, `get_job`, `get_transcript`, `cancel_job`, and `get_account` manage files, status, transcript reading, cancellation, and account information. Processing tools return either finished output or a job to check with `get_job`.

## Glama listing

You can inspect Audo AI's MCP connector and server listing on Glama:

- [Glama MCP connector (`ai.audo/audo`)](https://glama.ai/mcp/connectors/ai.audo/audo) — check connector status, authentication details, and schema changelog
- [Glama MCP server listing (`audo-ai/audo-mcp`)](https://glama.ai/mcp/servers/audo-ai/audo-mcp) — browse server metadata and test online with [Glama MCP Inspector](https://glama.ai/mcp/inspector)

## Example workflows

- Remove background noise or room echo from an interview and return the cleaned recording.
- Balance a quiet guest and loud host, then normalize the result for a podcast.
- Transcribe a recording with speaker labels, translate subtitles, or burn styled captions into a video.
- Dub a video into another language in the original speaker's voice while keeping background music.
- Auto-bleep profanity in audio or auto-blur faces and license plates in video.
- Reframe a horizontal talk into a 9:16 vertical clip following the speaker's face, or split vocals and instrumental stems.

## Free use, limits, and privacy

Tools include a free allowance subject to per-tool daily limits. Full-file processing beyond that allowance uses pay-as-you-go Audo AI credits (starting at $5, no monthly subscription, credits never expire). Current allowances and rates are on [Audo AI's pricing page](https://audo.ai/pricing?utm_source=github&utm_medium=directory).

Files and results are deleted after 24 hours. Output download links are temporary; use `get_file` for a fresh link while the file is retained. Only upload recordings you are permitted to process. See [privacy](https://audo.ai/privacy) and [terms](https://audo.ai/terms).

## Documentation and support

- [MCP documentation](https://audo.ai/docs/mcp?utm_source=github&utm_medium=directory)
- [API documentation](https://audo.ai/docs/api?utm_source=github&utm_medium=directory)
- [Browser AI studios](https://audo.ai/?utm_source=github&utm_medium=directory)
- [Agent-readable tool index](https://audo.ai/llms.txt)
- [Support](https://audo.ai/support) · support@audo.ai

The repository also contains `server.json` for the official MCP Registry entry `ai.audo/audo`. The hosted service is operated by Audo AI; its implementation and credentials are not included here.
