---
name: seedance-horacle
description: Genera video motion graphics con ByteDance Seedance 2.0 via Horacle MCP — text-to-video, image-to-video, reference-to-video a 480p / 720p / 1080p, prompting liquid glass e pipeline completa da screenshot a promo finito. Nessuna API key richiesta — Horacle gestisce auth e billing in crediti / EUR (1 credito = €0,005). Usa questa skill ogni volta che l'utente chiede di generare un video con Seedance, creare motion graphics, fare un promo, animare screenshot, costruire un ad in liquid glass, o menziona seedance, seedance2, seedance 2.0, motion graphics, liquid glass, app promo, video promo, horacle video — anche se non nomina esplicitamente il modello.
---

# Seedance — Seedance 2.0 Motion Graphics Skill (Horacle Edition)

Generate cinematic motion graphics videos using ByteDance's Seedance 2.0 model via *Horacle MCP*. No API keys, no external services — just the Horacle connection already configured.

## Setup

*No setup required.* Horacle MCP is already connected. All tools are available immediately.

> This skill replaces all fal.ai curl commands with Horacle MCP tool calls. Do not use third part provider or any other external API credentials.

---

## Horacle MCP Tools Used by This Skill

| Tool | Purpose |
|---|---|
| upload_image | Upload a base64 image → get permanent public URL |
| get_upload_link | Get a temp upload link for larger files (browser upload) |
| check_upload_status | Confirm upload completed |
| seedance2_optimize_prompt | Optimize a prompt before sending to Seedance |
| seedance2_generate | Generate video (text-to-video or image-to-video) |
| check_generation_status | Poll until video is ready |
| list_generations | Browse recent generations |

---

## Generation Modes

Seedance 2.0 via Horacle supports:

| Mode | When to use |
|---|---|
| *image-to-video* | Single image → animated video (supports start + end frame) |
| *reference-to-video* | Multiple screenshots blended into motion graphics promo (T2V + `reference_image_urls`) |
| *text-to-video* | No visual references, pure prompt-driven generation |

*Default to `model_type: seedance-2`* — best quality, only marginally more expensive than `seedance-2-fast` and noticeably better. Use `seedance-2-fast` only for cheap test passes at 480p / 720p (at 1080p the rate is flat — Fast saves nothing).

---

## Parameters

| Param | Options | Default |
|---|---|---|
| `prompt` | string | required |
| `mode` | `text-to-video`, `image-to-video` | `text-to-video` |
| `model_type` | `seedance-2`, `seedance-2-fast`, `seedance-2-asset` | `seedance-2` |
| `reference_image_urls` | array, up to **7** public URLs | — |
| `start_image_url` / `end_image_url` | URL — *only* for I2V on explicit user request | — |
| `resolution` | `480p`, `720p`, `1080p` | `720p` |
| `duration` | `1`–`15` (seconds) | `8` |
| `aspect_ratio` | `16:9`, `9:16`, `1:1`, `4:3`, `3:4` | `16:9` |
| `generate_audio` | boolean | `false` (safer default) |
| `seed` | integer | random |

- Max **7** reference images total (@Image1 … @Image7)
- Golden rule: *1 reference image per ~2 seconds of video*
- Max recommended references: *5* (more degrades quality)
- **1080p is supported** but should only be used with `seedance-2` — see cost section

### Cost Reference (Horacle billing — what the client actually pays)

Horacle bills in **credits**. Conversion: **1 credito = €0,005** (1.000 cr = €5,00 · 5.000 cr = €25,00).

**Per-second rate:**

| Resolution | `seedance-2` (quality) | `seedance-2-fast` |
|---|---|---|
| 480p | ~23 cr/s ≈ €0,115/s | ~18 cr/s ≈ €0,090/s |
| 720p | ~50 cr/s ≈ €0,250/s | ~40 cr/s ≈ €0,200/s |
| **1080p** | **153 cr/s = €0,765/s** | **153 cr/s = €0,765/s** *(flat)* |

⚠️ At **1080p** the rate is flat — `seedance-2-fast` saves nothing. Always use `seedance-2` at 1080p.

**Common durations (`seedance-2` standard):**

| Durata | 480p | 720p | 1080p |
|---|---|---|---|
| 4s | ~92 cr / €0,46 | ~200 cr / €1,00 | 612 cr / €3,06 |
| 6s | ~138 cr / €0,69 | ~300 cr / €1,50 | 918 cr / €4,59 |
| 8s | ~184 cr / €0,92 | ~400 cr / €2,00 | 1.224 cr / €6,12 |
| 10s | ~230 cr / €1,15 | ~500 cr / €2,50 | 1.530 cr / €7,65 |
| 15s | ~345 cr / €1,73 | ~750 cr / €3,75 | 2.295 cr / €11,48 |

**Rule of thumb:** at 1080p multiply seconds × **€0,765**. At 720p × **€0,25** (or €0,20 fast). At 480p × **€0,115** (or €0,09 fast).

Use `estimate_credits` to confirm exact cost before any expensive generation, and `get_credits` to check balance.

---

## The Full Pipeline (Horacle Edition)

### Step 1: Get Screenshots

*Option A — Website screenshot (Playwright):*
python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)
    page = browser.new_page(viewport={"width": 1920, "height": 1080})
    page.goto("https://example.com", wait_until="networkidle", timeout=30000)
    page.wait_for_timeout(2000)
    page.screenshot(path="screenshot.png")
    browser.close()


*Option B — Manual screenshots:* Take them yourself, save locally as PNG/JPG.

*Option C — App Store scraping:*
python
import json, urllib.request

search_url = "https://itunes.apple.com/search?term=APP_NAME&entity=software&limit=3"
data = json.loads(urllib.request.urlopen(search_url).read())
app_url = data["results"][0]["trackViewUrl"]
# Then scrape screenshot URLs from page using Playwright
# Look for <source> srcset containing "mzstatic.com"


---

### Step 2: Upload Images via Horacle

*For images under ~5MB (base64 upload — preferred):*

Convert the image to base64, then call upload_image with the base64 data. This returns a permanent public URL hosted on Horacle's CDN.


Tool: upload_image
Input: base64-encoded image data (PNG, JPG, WebP)
Output: permanent public URL


*For larger files:*

1. Call get_upload_link → get a temporary upload URL
2. User uploads the file via browser to that URL
3. Call check_upload_status to confirm completion

*Important:* Use the returned public URL as the image reference in the generation call. Never pass local file paths to Seedance.

---

### Step 3: Optimize the Prompt (Horacle Exclusive)

Before generating, always run the prompt through Seedance's optimizer:


Tool: seedance2_optimize_prompt
Input: your draft prompt
Output: optimized prompt ready for Seedance 2.0


This step is unique to Horacle and improves output quality significantly. Use the optimized prompt in Step 4.

---

### Step 4: Generate the Video


Tool: seedance2_generate
Inputs:
  - prompt: (optimized prompt from Step 3)
  - model_type: "seedance-2"  ← default; use "seedance-2-fast" for cheap tests at 480p/720p
  - reference_image_urls: [array of public URLs from Step 2]  ← for reference-to-video (T2V)
  - resolution: "720p"  ← or "1080p" for final premium output (always pair with seedance-2)
  - duration: 10
  - aspect_ratio: "16:9"
  - generate_audio: false
Output: generation job ID


For *image-to-video* (single image animation, only on explicit "anima questa immagine" request):

Tool: seedance2_generate
Inputs:
  - prompt: (describe the motion/action)
  - mode: "image-to-video"
  - start_image_url: "single_image_url"   ← NOT reference_image_urls
  - resolution: "720p"
  - duration: 4
  - aspect_ratio: "16:9"
  - generate_audio: false


For *text-to-video* (no images):

Tool: seedance2_generate
Inputs:
  - prompt: (timestamped motion sequence — see Prompt Patterns below)
  - resolution: "720p"
  - duration: 8
  - aspect_ratio: "16:9"
  - generate_audio: false


---

### Step 5: Poll Until Ready


Tool: check_generation_status
Input: generation job ID from Step 4
Output: status + video URL when complete


Poll every 10–15 seconds. Generation typically takes 1–3 minutes depending on duration and tier.

---

### Step 6: Download the Video

Once status is complete, the response includes a video URL. Download immediately — URLs may expire.

Save to the project folder with a descriptive filename: project_name_seedance_10s_720p.mp4

---

## Prompting Guide

### Rule 1: Logo References First (CRITICAL)

*NEVER describe logos or brand elements in the prompt text.* Seedance mangles text rendering.

Before writing any prompt:
1. Get the brand logo as an image file
2. Upload via Horacle upload_image
3. Pass as one of the @Image references
4. Reference it by number in the prompt: @Image1 is the brand logo

If no logo is available: generate without it, overlay logo in post-production.

*Best practice:* Generate motion graphics without text/logos embedded. Overlay branding in post (Premiere, Final Cut, etc). Cleanest results.

---

### Rule 2: The Liquid Glass Prompt Template (Default)


Design a motion-graphics style ad using glossy liquid glass design
language. Pure black background. @Image1 is [describe what it shows].
@Image2 is [describe]. @Image3 is [describe]. The [element] from
Image 1 becomes translucent glass [describe transformation].
[Element] from Image 2 [describe]. [Continue for each image].
Multiple camera angles: close-up on glass reflections, pull back
to reveal the full scene. No text, no logos, no words. Style: liquid
glass morphism, Apple Vision Pro aesthetic, premium 3D depth,
self-luminous forms on absolute black, [accent color] accent lighting.


Key rules:
- Describe each @Image by number and what it contains
- Describe how each element transforms into glass
- End with style line + brand accent color
- "Multiple camera angles" keeps it dynamic
- "No text, no logos, no words" prevents garbled text
- Keep under ~200 words — longer prompts get ignored

---

### Rule 3: Device Framing

*Floating desktop screens (best for SaaS/apps):*

Show the desktop screens floating in 3D space on a pure black
background, tilted at slight angles like a MacBook product shot.
The UI elements on screen become translucent glass with reflections
and refractions.


*iPad product reveal:*

A realistic iPad Pro with visible black bezels and physical frame
floating in empty black space, tilted at a cinematic angle. The iPad
is a real solid device — only the screen content has the glass effect.
Light catches the physical edges. The device slowly rotates.
No text, no logos, no words.


*MacBook:*

A MacBook Pro floating in empty black space, open at a cinematic
angle. The MacBook screen displays the app. Light catches the
aluminium edges.


*Rule:* "Floating in black void" produces better results than placing devices in environments.

---

### Rule 4: Audio

- generate_audio: false is the safe default
- Enable only when you need ambient SFX/music
- Abstract visuals may trigger content policy errors with audio on
- If generation fails, always retry with generate_audio: false

---

### Rule 5: Negative Guidance

Add these to every prompt to prevent common issues:
- "No text, no logos, no words" — prevents garbled text
- "No cuts" — one continuous shot
- "No camera shake" — keeps it stable

---

## Prompt Patterns Library

### Floating Desktop Screens (Best for SaaS/Apps)

Design a motion-graphics style ad based on these images, using
multiple camera angles — close-ups that highlight the glass
reflections, various tap and click interaction animations, and a
focus on this glossy glass UI design language. @Image1 is [describe].
@Image2 is [describe]. @Image3 is [describe]. Show the desktop
screens floating in 3D space on a pure black background, tilted at
slight angles like a MacBook product shot. The UI elements on screen
become translucent glass with reflections and refractions. No text,
no logos, no words. Style: liquid glass morphism, Apple product ad,
premium desktop app showcase, self-luminous forms on absolute black,
[color] accent lighting.


### iPad Product Reveal

Design a motion-graphics style ad using glossy liquid glass design
language. Pure black background, nothing else. A realistic iPad Pro
with visible black bezels and physical frame floating in empty black
space, tilted at a cinematic angle like an Apple product shot. The
iPad is a real solid device with clear borders and edges, not made
of glass. Only the screen content has the glass effect. The iPad
screen displays @Image1 and @Image2. The UI elements on the screen
are translucent glass with reflections and refractions. Light catches
the physical edges of the iPad frame. The device slowly rotates.
No text, no logos, no words. Style: Apple keynote product reveal,
real device with glass UI on screen, premium 3D depth, floating in
absolute black void, [color] accent lighting.


### Abstract Glass Network

Design a motion-graphics style ad using glossy liquid glass design
language. Pure black background. @Image1 is [describe]. @Image2 is
[describe]. @Image3 is [describe]. The elements become translucent
glass, each refracting light. Multiple camera angles: close-up on
glass reflections, pull back to reveal the full composition.
Style: liquid glass morphism, Apple Vision Pro aesthetic, premium 3D
depth, self-luminous forms on absolute black, [color] accent lighting.


### Text-to-Video (No Images — Timestamped Approach)

Ultra-sleek motion design sequence. Pure black background throughout.
Glossy liquid glass design language.

0-1s [FORM]: A translucent glass [object] materializes at center,
light refracting through it.

1-2s [CONNECT]: Glass connections form between elements, each a thin
glass tube filling with luminous light.

2-3s [REVEAL]: The structure rotates revealing depth and glass
reflections.

3-4s [GLOW]: A pulse of warm light passes through the entire glass
structure.

Style: liquid glass morphism, premium 3D depth, self-luminous forms
on absolute black, [color] accent lighting.


### Image-to-Video (Single Image Animation)

The [app/interface] comes alive — UI elements gently float and shift,
glass reflections ripple across panels, accent lighting pulses through
the layout. Smooth cinematic camera drift. No text, no logos.


---

## Before You Generate — Checklist

1. *Do you have screenshots?* → reference-to-video (T2V + reference_image_urls). No images? → text-to-video.
2. *Upload all images* via Horacle upload_image → collect public URLs
3. *Optimize the prompt* via seedance2_optimize_prompt
4. *Pick model_type:* `seedance-2-fast` (cheap test passes at 480p/720p) or `seedance-2` (production, mandatory at 1080p)
5. *Pick resolution:* 480p (test) / 720p (default production) / 1080p (premium final, always seedance-2)
6. *Pick duration:* 4s (test) / 8–10s (production)
7. *Count refs:* max 5 used out of 7 max, golden rule = 1 ref per ~2 seconds
8. *Audio:* keep false unless specifically needed
9. *Estimate cost:* call `estimate_credits` or use rule of thumb (€0,765/s @ 1080p · €0,25/s @ 720p · €0,115/s @ 480p)

---

## Batch Generation Workflow

### Step 1: Assess Each Project
For each app/project determine:
- Screenshots available? → reference-to-video. Docs/GitHub only? → text-to-video
- Dominant visual: dark UI = strong glass match, icons = glass tiles
- Aspect ratio: phone app → 9:16, desktop/SaaS → 16:9

### Step 2: Test Batch (Cheap)
Run all projects with `model_type: seedance-2-fast`, `resolution: 480p`, `duration: 4s` first.
Each test ≈ 72 cr ≈ **€0,36**. A 5-project test batch ≈ **€1,80** total.

### Step 3: Promote Winners
Re-generate winners with `model_type: seedance-2`, `resolution: 720p` (or `1080p` for hero shots), `duration: 8–10s`.

### Step 4: Post-Production
Overlay logos and text in video editor. Seedance output = visual base. Branding goes on top in post.

---

## Cost Estimation

| What you're doing | Settings | Est. cost (cliente Horacle) |
|---|---|---|
| Quick concept test | fast, 480p, 4s | ~72 cr / **€0,36** |
| Single screenshot test | seedance-2, 720p, 4s | ~200 cr / **€1,00** |
| Short promo clip | seedance-2, 720p, 6s | ~300 cr / **€1,50** |
| Production promo | seedance-2, 720p, 10s | ~500 cr / **€2,50** |
| Long showcase | seedance-2, 720p, 15s | ~750 cr / **€3,75** |
| Premium hero shot | seedance-2, **1080p**, 8s | 1.224 cr / **€6,12** |
| 1080p production promo | seedance-2, **1080p**, 10s | 1.530 cr / **€7,65** |
| 5-project test batch | fast, 480p, 4s each | ~360 cr / **€1,80** |

**Formula:**
- 1080p: `seconds × 153 cr` = `seconds × €0,765` (flat, always seedance-2)
- 720p: `seconds × 50 cr` = `seconds × €0,25` (or × 40 cr / €0,20 with fast)
- 480p: `seconds × 23 cr` = `seconds × €0,115` (or × 18 cr / €0,09 with fast)

Conversion: 1 credito = €0,005. Always confirm with `estimate_credits` before lanci sopra le 1.000 cr.

---

## Gotchas & Known Issues

1. *Text rendering is bad* — never embed text. Overlay in post.
2. *Audio content policy* — abstract visuals trigger false positives. Default to generate_audio: false.
3. *Faces in screenshots* — may trigger "likenesses" policy. Crop faces out before uploading.
4. *6+ reference images* — quality degrades. Max **7** allowed, **5** recommended.
5. *1080p is supported* — but the rate is **flat at 153 cr/s (€0,765/s)** regardless of `model_type`. Use it only with `seedance-2` (Fast saves nothing at 1080p) and only for premium hero shots.
6. *seedance-2 vs seedance-2-fast* — Fast is ~20% cheaper at 480p/720p with slightly lower quality. Default to `seedance-2` for final output, `seedance-2-fast` only for cheap test passes.
7. *Always optimize prompt first* — use seedance2_optimize_prompt before every generation.
8. *Download immediately* — video URLs may expire. Save to disk as soon as generation completes.
9. *Confirm cost on big jobs* — always call `estimate_credits` and `get_credits` before any generation > 1.000 cr (≈ €5).

---

## Community Prompt Library

For non-motion-graphics styles (cinematic, anime, action):
**[awesome-seedance-2-prompts](https://github.com/YouMind-OpenLab/awesome-seedance-2-prompts)** — 1,700+ curated Seedance 2.0 prompts with video examples.

---

## Credits

Adapted for Horacle MCP integration.
Seedance 2.0 by ByteDance. Horacle MCP at auth.horacle.ai.