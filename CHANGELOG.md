# Changelog

All notable changes to the `video-storyboard-from-script` Agentino skill are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this skill adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] — 2026-04-23

First public release for the Agentino marketplace.

### Added

- `agentino skill exec video-storyboard-from-script` turns a narration script into a fully rendered storyboard:
  - Calls `text-synthesis` with a JSON-shaped prompt to decompose the script into N ordered shots.
  - Robust LLM output parsing (handles markdown fences, stray prose, embedded JSON).
  - For every shot, calls `video-image-from-prompt` with the shot's consolidated image prompt and the user's model/size/quality/api_key.
  - Returns `shots`, flat `image_paths`, `total_duration_hint_s`, style + audit metadata.
- `shot_count` clamped to `[1, 20]` to cap cost and LLM drift.
- Aborts on the first failed shot rather than spending more tokens on a half-broken run.
- `sandbox_level: none` with `allowed_env: [OPENAI_API_KEY, OPENROUTER_API_KEY]` — inherits the same provider options as `video-image-from-prompt` v1.1.0, so OpenRouter (Gemini Flash Image, Flux) works out of the box.

### Tested

- YAML validation + `skill-security-check` pass cleanly (zero findings, fail-on = high).
- Live end-to-end: 2-shot Italian script → LLM planning → 2 × Gemini Flash Image renders → narrated slideshow → captioned 1080p MP4, ~8 s, $0.08 total cost.

### Requires

- Agentino ≥ 1.2.0-rc.1
- `agentino-os/agentino-skill-video-image-from-prompt` installed
- An OpenAI API key (image generation)
- A configured LLM provider for `text-synthesis`
