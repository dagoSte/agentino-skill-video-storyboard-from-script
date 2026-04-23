# video-storyboard-from-script

> **Decompose a narration script into N visual shots, then generate one illustration per shot. Output is ready to feed video-slideshow.**

An Agentino skill that bridges the narration-first and generative sides of the video marketplace:
1. calls an LLM (via Agentino's `text-synthesis`) to break the script into `shot_count` ordered shots, each with a description and a self-contained image prompt,
2. calls [`video-image-from-prompt`](https://github.com/agentino-os/agentino-skill-video-image-from-prompt) for every shot in turn,
3. returns a structured storyboard plus a flat list of `image_paths` you can drop directly into a slideshow.

Use it as the "visuals stage" of a fully generative pipeline (see [`script-to-video`](https://github.com/agentino-os/agentino-pipeline-script-to-video)).

## Install

Requires [Agentino](https://github.com/dagoSte/agentino) ≥ `1.2.0-rc.1`, an OpenAI API key (image gen), and a configured LLM provider for `text-synthesis` (any of: OpenAI, Anthropic, Ollama, Gemini, LiteLLM).

```bash
# Image generation backend (called N times per run)
agentino marketplace install agentino-os/agentino-skill-video-image-from-prompt

# This skill
agentino marketplace install agentino-os/agentino-skill-video-storyboard-from-script
agentino skill show video-storyboard-from-script

export OPENAI_API_KEY=sk-...
```

## Use

```bash
agentino skill exec video-storyboard-from-script --input-json '{
  "script": "Agentino runs on your machine. No cloud, no vendor lock-in. Automate anything you can describe. Ship in minutes.",
  "shot_count": 4,
  "style": "minimalist 3D render, soft pastel palette, isometric, no text",
  "output_dir": "/tmp/agentino-storyboard",
  "model": "gpt-image-1",
  "size": "1536x1024",
  "quality": "medium"
}'
```

### Example output

```json
{
  "shots": [
    {
      "index": 1,
      "description": "A single laptop on a desk running quietly, symbolising local-first execution.",
      "image_prompt": "Minimalist 3D render of a single sleek laptop on a wooden desk with a soft glow…",
      "image_path": "/tmp/agentino-storyboard/shot-01.png",
      "duration_s": 4.0
    },
    { "index": 2, "description": "…", "image_path": "…/shot-02.png", "duration_s": 4.5 },
    { "index": 3, "description": "…", "image_path": "…/shot-03.png", "duration_s": 5.0 },
    { "index": 4, "description": "…", "image_path": "…/shot-04.png", "duration_s": 4.0 }
  ],
  "image_paths": [
    "/tmp/agentino-storyboard/shot-01.png",
    "/tmp/agentino-storyboard/shot-02.png",
    "/tmp/agentino-storyboard/shot-03.png",
    "/tmp/agentino-storyboard/shot-04.png"
  ],
  "total_duration_hint_s": 17.5,
  "style": "minimalist 3D render, soft pastel palette, isometric, no text",
  "output_dir": "/tmp/agentino-storyboard",
  "model": "gpt-image-1",
  "size": "1536x1024"
}
```

## Use with agentino run

```bash
agentino run "break this script into 4 shots and generate images: Agentino is local, no cloud lock-in, automate anything you can describe"
```

The LLM planner picks this skill on phrases like "break into N shots", "storyboard this script", or "generate scene images for …". The script and shot count come from the prose; image keys are auto-hydrated from `~/.agentino/env`.

## Inputs

| Input | Type | Default | Description |
|---|---|---|---|
| `script` | string | **required** | Narration script (≤ 20k chars). |
| `shot_count` | integer | `5` | How many shots to plan (range 1-20). |
| `style` | string | cinematic default | Visual style brief baked into every generated image prompt. |
| `output_dir` | string | `<tmp>/storyboard-<hash>` | Where generated PNGs are written. Each shot becomes `shot-NN.png`. |
| `model` | string | `gpt-image-1` | Pass-through to `video-image-from-prompt`. |
| `size` | string | `1536x1024` | Pass-through. |
| `quality` | string | `medium` | Pass-through. |
| `api_key` | string | `$OPENAI_API_KEY` | Pass-through. |

## Outputs

- **`shots`** — list of `{index, description, image_prompt, image_path, duration_s}`.
- **`image_paths`** — flat list of paths in shot order (feed straight into `video-slideshow`).
- **`total_duration_hint_s`** — sum of `duration_s` across shots; useful for pacing.
- **`style`**, **`output_dir`**, **`model`**, **`size`** — configuration echo for audit.

## How it works

1. **Plan the shots** — build a detailed prompt that pins down JSON shape (`{"shots": [...]}`), per-shot fields, style, and pacing. Submit to `text-synthesis` with `format=json`.
2. **Parse the LLM output** — robust to markdown fences, leading prose, and stray text. Falls back to the first `{…}` match if a straight `json.loads` fails.
3. **Render every shot** — call `context.call_skill("video-image-from-prompt", …)` for each shot with the consolidated image prompt and the per-shot output path. Aborts and reports the offending shot on first failure (so you don't spend money on a half-broken run).
4. **Collect + return** — shots + flat paths + aggregated duration hint + audit metadata.

## Safety

- `sandbox_level: process`.
- `network_access: true` (both `text-synthesis` and `video-image-from-prompt` make outbound calls).
- `file_access: read-write` (writes PNGs to `output_dir`).
- `agentino skill exec skill-security-check -i path=skill.yaml` → zero findings.

## Notes on cost

Every run makes **1 LLM call + N image calls** (where N is `shot_count`). Budget scales roughly with `shot_count`. See [`video-image-from-prompt`](https://github.com/agentino-os/agentino-skill-video-image-from-prompt) for per-call pricing hints.

## License

MIT — see [`LICENSE`](./LICENSE).
