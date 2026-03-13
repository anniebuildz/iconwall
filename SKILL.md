---
name: iconwall
description: Generate a wall of 9 AI-generated logo variations for any theme. Uses Gemini Image Generation to produce high-quality logos displayed in a beautiful gallery. Click to download PNG. Requires GEMINI_API_KEY environment variable. Trigger on icon, logo, app icon, brand mark, favicon, symbol, emblem, pictogram.
---

# Icon Wall

Generate a wall of 9 diverse, high-quality logo variations for any theme. One command, zero questions, instant gallery.

**Core principle**: Theme in, wall out. No phases, no questionnaires, no style selection. Generate immediately.

**Target user**: Vibecoders who want grab-and-go logos. Not brand designers who need custom typography or guidelines.

**How it works**: You write 9 differentiated prompts, a Python script calls the Gemini Image Generation API, and the results are displayed in a dark gallery wall. The user clicks to download any logo as PNG.

---

## Input

Extract the theme from the user's message:
- `/iconwall coffee shop` → theme = "coffee shop"
- "make me some icons for my fitness app" → theme = "fitness app"
- A single word like "rocket" → theme = "rocket"
- A descriptive phrase like "korean bbq near UCLA campus" → theme = "Korean BBQ" (extract the core concept, use context like location for prompt flavor)
- If no theme can be extracted → ask ONE question: "What theme for the icon wall?"

Derive `theme_slug`: lowercase, spaces→hyphens, strip non-alphanumeric (e.g., "korean-bbq")

That's it. No other questions. Start generating.

---

## Step 1: Check API Key

Before doing anything else, check if `GEMINI_API_KEY` is set:

```bash
echo $GEMINI_API_KEY | head -c 5
```

If the variable is empty or unset, tell the user:

```
To use iconwall, you need a free Gemini API key:

1. Go to https://aistudio.google.com/apikey
2. Create an API key
3. Run: export GEMINI_API_KEY=your_key_here

Add it to your ~/.zshrc or ~/.bashrc to make it permanent.
```

**Stop execution.** Do not attempt any fallback.

---

## Step 2: Theme & Gallery Styling

### Colors (for gallery UI only)

Read [references/colors.csv](references/colors.csv) to find the closest matching product type.

**Matching rules:**
- Direct match: "coffee shop" → row 63 (Bakery/Cafe)
- Category match: "my SaaS analytics tool" → row 7 (Analytics Dashboard)
- No match: use neutral — Primary `#E8E4E0`, Accent `#A8A29E`

Extract **Primary** and **Accent** colors. These are used for the gallery UI (title color, hover accents), NOT for the logo prompts.

### Fonts (for gallery UI only)

Read [references/typography.csv](references/typography.csv) to pick a font pairing.

**Matching rules:**
- Match by mood keywords. A tech startup → row 3 (Space Grotesk + DM Sans). A bakery → row 38 (Amatic SC + Cabin).
- If uncertain, use row 11 (Geometric Modern: Outfit + Work Sans).

Extract **Heading Font**, **Body Font**, and **CSS Import**.

---

## Step 3: Write 9 Logo Prompts

This is the core of the skill. Write 9 prompts for Gemini that will produce diverse, high-quality logos.

### Prompt Structure

Each prompt follows this pattern:

```
Design a professional logo for {theme_with_context}.
{style_direction_sentence}.
{specific_design_guidance_1_2_sentences}.
Clean, {quality_keywords}, square format, centered composition.
```

Example for "Korean BBQ near UCLA":

```
Design a professional logo for a Korean BBQ restaurant near a university campus.
Style: minimalist geometric mark using negative space.
Use a single bold shape that merges a grill element with a circular motif, no text.
Clean, modern brand identity, high contrast, square format, centered composition.
```

### Differentiation Principles

You are NOT given fixed categories. Instead, ensure the 9 prompts cover diverse ground across these dimensions:

**Style spectrum**: minimalist ↔ detailed, modern ↔ vintage/retro, geometric ↔ organic
**Content type**: at least 2 purely symbolic (no text), at least 2 with a wordmark or lettering, the rest can mix
**Conceptual angle**: at least 2 should use non-obvious or metaphorical imagery (not the most literal symbol for the theme)
**Visual weight**: mix of heavy/bold marks and light/delicate ones
**Color mood**: let Gemini choose colors naturally — do NOT specify hex codes in prompts. You may suggest a mood (warm, earthy, vibrant, monochrome, etc.)

The goal: if you blur all 9 results to thumbnails, each one should have a distinct silhouette.

### Quality Keywords

Pick 2-3 relevant ones per prompt from:

```
professional, clean, vector-style, modern brand identity, logo design,
flat design, high contrast, balanced composition, negative space,
memorable silhouette, scalable mark, contemporary, sophisticated,
hand-lettered, vintage typography, emblem style, badge design,
monogram, wordmark, abstract mark, mascot-inspired, seal design
```

### Anti-Slop Rules for Prompts

- **Never include** in prompts: "AI-generated", "digital art", "concept art", "illustration", "clipart"
- **Avoid requesting**: excessive gradients, 3D renders, photorealistic elements, complex scenes
- **Text in logos**: If a prompt includes text, keep it to 1-4 simple characters or a short word. Gemini can garble long text. Prefer the brand name's initials or a single word.
- **Always include**: "square format, centered composition" at the end of every prompt
- **Each prompt**: 2-4 sentences. Be specific and directional, not vague.

### Label Generation

For each prompt, also produce a 1-3 word label describing the style direction. These appear as labels under each logo in the gallery.

Examples: "Minimal Mark", "Vintage Badge", "Bold Wordmark", "Abstract Flame", "Geometric Seal", "Hand-Lettered", "Negative Space", "Monogram", "Retro Emblem"

---

## Step 4: Generate Logos

Write a Python script with the 9 prompts and labels filled in, then execute it.

**Before running the script**, ensure the `google-genai` package is available. Check if a `.venv` exists in the project directory. If not, create one and install the dependency:

```bash
python3 -m venv .venv 2>/dev/null; .venv/bin/pip install -q google-genai
```

Then execute the script with `.venv/bin/python3 iconwall-generate.py`.

### Python Script Template

```python
#!/usr/bin/env python3
"""Iconwall — Generate 9 logo variations via Gemini Image Generation."""
import os, sys, time
from pathlib import Path
from concurrent.futures import ThreadPoolExecutor, as_completed

from google import genai
from google.genai import types

# ── Config ──
API_KEY = os.environ.get("GEMINI_API_KEY")
if not API_KEY:
    print("""
Error: GEMINI_API_KEY is not set.

To use iconwall, you need a free Gemini API key:
1. Go to https://aistudio.google.com/apikey
2. Create an API key
3. Run: export GEMINI_API_KEY=your_key_here
""")
    sys.exit(1)

MODEL = "gemini-3.1-flash-image-preview"
OUT_DIR = Path("iconwall-THEME_SLUG")

# ── Prompts ──
PROMPTS = [
    "PROMPT_1",
    "PROMPT_2",
    "PROMPT_3",
    "PROMPT_4",
    "PROMPT_5",
    "PROMPT_6",
    "PROMPT_7",
    "PROMPT_8",
    "PROMPT_9",
]

LABELS = [
    "LABEL_1",
    "LABEL_2",
    "LABEL_3",
    "LABEL_4",
    "LABEL_5",
    "LABEL_6",
    "LABEL_7",
    "LABEL_8",
    "LABEL_9",
]

# ── Generation ──
client = genai.Client(api_key=API_KEY)

def generate_one(index):
    """Generate a single logo image. Returns (index, success, error_msg)."""
    slug = LABELS[index].lower().replace(" ", "-").replace("/", "-")
    out_path = OUT_DIR / f"{index + 1}-{slug}.png"

    for attempt in range(2):
        try:
            response = client.models.generate_content(
                model=MODEL,
                contents=[PROMPTS[index]],
                config=types.GenerateContentConfig(
                    response_modalities=["IMAGE"],
                    image_config=types.ImageConfig(aspect_ratio="1:1"),
                ),
            )
            for part in response.parts:
                if part.inline_data is not None:
                    image = part.as_image()
                    image.save(str(out_path))
                    return (index, True, None)
            return (index, False, "No image in response")
        except Exception as e:
            if "429" in str(e) and attempt == 0:
                time.sleep(3)
                continue
            return (index, False, str(e))

    return (index, False, "Max retries exceeded")

def main():
    OUT_DIR.mkdir(exist_ok=True)
    results = [None] * 9
    failed = []

    for batch in range(3):
        batch_indices = [batch * 3 + i for i in range(3)]
        print(f"Generating batch {batch + 1}/3...")

        with ThreadPoolExecutor(max_workers=3) as executor:
            futures = {executor.submit(generate_one, i): i for i in batch_indices}
            for future in as_completed(futures):
                idx, success, err = future.result()
                if success:
                    slug = LABELS[idx].lower().replace(" ", "-").replace("/", "-")
                    print(f"  ✓ {idx + 1}-{slug}.png")
                else:
                    print(f"  ✗ Prompt {idx + 1} failed: {err}")
                    failed.append(idx)

        if batch < 2:
            time.sleep(1)

    if failed:
        print(f"\n{len(failed)} logo(s) failed. {9 - len(failed)} generated successfully.")
    else:
        print("\nDone! All 9 logos generated.")

if __name__ == "__main__":
    main()
```

**IMPORTANT**: Replace `THEME_SLUG`, all 9 `PROMPT_N`, and all 9 `LABEL_N` with the actual values from Step 3 before executing.

### Execute the script

```bash
GEMINI_API_KEY=$GEMINI_API_KEY .venv/bin/python3 iconwall-generate.py
```

If `.venv` doesn't exist yet, create it first:

```bash
python3 -m venv .venv && .venv/bin/pip install -q google-genai
```

Wait for completion. If all 9 succeed, proceed to Step 5. If some fail, the gallery will display only the successful ones.

---

## Step 5: Assemble the Gallery

Generate `gallery.html` inside the `iconwall-{theme_slug}/` directory. Use only the PNGs that were successfully generated.

### HTML Template

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Icon Wall: THEME_NAME</title>
  <style>
    CSS_IMPORT_FROM_STEP_2

    :root {
      --font-heading: 'HEADING_FONT';
      --font-body: 'BODY_FONT';
      --accent: ACCENT_COLOR;
    }

    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      background: #141310;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      padding: clamp(3rem, 6vh, 5rem) clamp(1.5rem, 5vw, 3rem);
      background-image:
        url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.65' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.03'/%3E%3C/svg%3E");
    }

    .wall { max-width: 1040px; width: 100%; }

    .wall-header {
      margin-bottom: clamp(2.5rem, 5vh, 4rem);
      text-align: center;
    }

    .wall-header h1 {
      font-family: var(--font-heading), sans-serif;
      font-size: clamp(2rem, 4.5vw, 3.2rem);
      font-weight: 600;
      color: #d4cfc6;
      text-transform: uppercase;
      letter-spacing: 0.18em;
      line-height: 1.1;
    }

    .wall-header .subtitle {
      font-family: var(--font-body), sans-serif;
      font-size: clamp(0.7rem, 1vw, 0.82rem);
      color: rgba(212,207,198,0.35);
      margin-top: 1rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
    }

    .wall-header::after {
      content: '';
      display: block;
      width: 60px;
      height: 1px;
      background: rgba(212,207,198,0.2);
      margin: 1.5rem auto 0;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: clamp(28px, 3.5vw, 48px);
    }

    .icon-card {
      position: relative;
      background: #1e1d1a;
      border: 1px solid rgba(212,207,198,0.08);
      border-radius: 2px;
      padding: 6px;
      cursor: pointer;
      transition: all 0.35s ease;
      display: flex;
      flex-direction: column;
      align-items: center;
      opacity: 0;
      animation: fadeIn 0.6s ease forwards;
      animation-delay: calc(var(--i) * 0.08s);
      box-shadow: 0 4px 16px rgba(0,0,0,0.4), 0 1px 3px rgba(0,0,0,0.3);
    }

    .icon-card .mat {
      background: #0c0b09;
      width: 100%;
      aspect-ratio: 1;
      position: relative;
      overflow: hidden;
    }

    .icon-card .mat::before {
      content: '';
      position: absolute;
      top: -40%;
      left: 10%;
      right: 10%;
      height: 80%;
      background: radial-gradient(ellipse at center top, rgba(255,248,230,0.045) 0%, transparent 70%);
      pointer-events: none;
      z-index: 1;
    }

    .icon-card .mat img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .icon-card:hover {
      border-color: rgba(212,207,198,0.15);
      box-shadow: 0 6px 24px rgba(0,0,0,0.5), 0 1px 3px rgba(0,0,0,0.3);
    }

    .icon-card:hover .mat::before {
      background: radial-gradient(ellipse at center top, rgba(255,248,230,0.08) 0%, transparent 70%);
    }

    .icon-card:active {
      transform: scale(0.985);
      transition: transform 0.1s ease;
    }

    .style-label {
      font-family: var(--font-body), sans-serif;
      font-size: clamp(0.58rem, 0.8vw, 0.7rem);
      color: rgba(212,207,198,0.45);
      text-transform: uppercase;
      letter-spacing: 0.14em;
      font-weight: 500;
      padding: 10px 0 8px;
      text-align: center;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(12px); }
      to { opacity: 1; transform: translateY(0); }
    }

    @media (max-width: 640px) {
      .grid { grid-template-columns: repeat(2, 1fr); gap: clamp(16px, 3vw, 28px); }
    }
    @media (max-width: 380px) {
      .grid { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
  <div class="wall">
    <header class="wall-header">
      <h1>THEME_NAME</h1>
      <p class="subtitle">9 variations &middot; click to download PNG</p>
    </header>
    <div class="grid">
      CARD_HTML_REPEATED
    </div>
  </div>
  <script>
    document.querySelectorAll('.icon-card').forEach(card => {
      card.addEventListener('click', () => {
        const file = card.dataset.file;
        const a = document.createElement('a');
        a.href = file;
        a.download = file;
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
      });
    });
  </script>
</body>
</html>
```

### Card HTML (repeat for each successfully generated logo)

```html
<div class="icon-card" data-file="FILENAME.png" style="--i:INDEX">
  <div class="mat">
    <img src="FILENAME.png" alt="LABEL" loading="lazy">
  </div>
  <span class="style-label">LABEL</span>
</div>
```

Replace `FILENAME.png` with the actual filename (e.g., `1-minimal-mark.png`), `LABEL` with the style label, and `INDEX` with 0-8.

---

## Step 6: Output

1. **Save** `gallery.html` inside `iconwall-{theme_slug}/`
2. **Open** with `open iconwall-{theme_slug}/gallery.html`
3. **Tell the user**:
   - Folder: `iconwall-{theme_slug}/` with 9 PNGs + gallery
   - "Click any logo to download the PNG"
   - "All original PNGs are also in the folder"

---

## Reference Files

Read on demand — do NOT read all upfront.

| File | Purpose | When to read |
|------|---------|-------------|
| [references/colors.csv](references/colors.csv) | 161 industry color palettes | Step 2 (gallery accent color) |
| [references/typography.csv](references/typography.csv) | 73 font pairings with mood keywords | Step 2 (gallery font) |
| [references/icons.csv](references/icons.csv) | 105 icon categories and keywords | Only if you need concept brainstorming for an abstract theme |

---

## Anti-Slop Checklist (verify before delivering)

- [ ] All 9 prompts are genuinely different in style direction
- [ ] At least 2 prompts are purely symbolic (no text in logo)
- [ ] At least 2 prompts include a wordmark or lettering
- [ ] No prompt contains "AI-generated", "digital art", or "concept art"
- [ ] Every prompt ends with "square format, centered composition"
- [ ] Gallery title uses a distinctive font (NOT Inter, Roboto, Arial, or system fonts)
- [ ] Gallery background is dark with subtle texture
- [ ] Click-to-download works for each logo
- [ ] Gallery has staggered fade-in animation
- [ ] Output folder contains both the PNGs and gallery.html
