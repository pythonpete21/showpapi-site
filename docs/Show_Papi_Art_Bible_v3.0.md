# SHOW PAPI SERIES
**Art Bible • Version 3.0 • Finalized 2D Visual Specifications, Scale Hierarchy, Locked Assets & Production Workflow**
*A repeatable, non-AI visual system so every book, cover, and promotional asset feels like it belongs to the exact same hand-drawn family.*

---

## 1. Series Style (Locked in v3.0)
Authentic, warm, hand-drawn 2D children’s picture-book illustration—strictly flat 2D linework and smooth cel-shading with **zero 3D rendering, zero painterly/airbrushed gradients, zero individual hair-strand noise, and zero paper or fabric grain**. Clean shapes, gentle cel-shaded shadows, and clear object silhouettes. The goal is inviting, timeless, and genuinely hand-crafted — never glossy, plastic, or AI-generated.

**Influences translated into our system:**
* **Disney 2D warmth & appeal:** Expressive eyes with crisp catchlights, soft rounded cheeks (natural even skin tones without rosy makeup/blush spots), and clear emotional storytelling.
* **Avatar: The Last Airbender harmony:** Clean medium-thin outlines, simplified sculpted 2D hair shapes, balanced saturated color, and a strong sense of family and belonging.

---

## 2. Color Palette (Locked – Hex & RGB)
Use these exact values for consistency across AI generation, vector typography, web assets, and print:

| Role | Name | Hex | RGB | Use |
| :--- | :--- | :--- | :--- | :--- |
| **Primary Blue** | Warm Sky Blue | `#3A7CA5` | `(58, 124, 165)` | Papi's polo shirt, main title font, calm accents, Cover Letters `C` & `D` |
| **Sunny Yellow** | Soft Sun Yellow | `#F4C430` | `(244, 196, 48)` | Gabi's romper & bow, Sophia's sneakers, energy highlights, Cover Letters `B` & `F` |
| **Coral / Warm Red** | Soft Coral | `#E07A5F` | `(224, 122, 95)` | Sophia's "Big Sis" shirt, hearts, warmth, Cover Letters `A` & `E` |
| **Fresh Green** | Soft Sage | `#81B29A` | `(129, 178, 154)` | Cover title Letter `B`, nature accents, secondary elements |
| **Background** | Production Cream | `#F7EFDD` | `(247, 239, 221)` | Complete book interior & cover background canvas bleed tone |
| **Shadow / Neutral** | Warm Taupe | `#A89F91` | `(168, 159, 145)` | Soft ground shadows, secondary warm accents |
| **Text / Dark** | Deep Charcoal | `#2C3E50` | `(44, 62, 80)` | Subtitle text, letter `s`, body text, copyright metadata, and clean outlines |

* **Color & Bleed Rules:** No neon. Strong contrast for letter and object readability, while staying calm and warm for parent–child reading. **All print book pages and covers must resolve onto the `#F7EFDD` Production Cream canvas background bleed** to prevent edge seams during layout assembly, while master character, lineup, and logo assets are stored with **transparent backgrounds (`RGBA`)** for flexible layering.

---

## 3. Page Layout Rules (ABC Format)
* Large, clear uppercase + lowercase letter.
* One primary object (or tightly related pair) as the focal illustration.
* Generous breathing room around text and art.
* `@Papi`, `@Sophia`, and `@Gabi` appear in a secondary supporting role — interacting, pointing, smiling, clapping, or "showing" — never competing with the letter/object.
* Consistent placement logic so the series feels professional and reusable.

---

## 4. Illustration Rules (Never Break)
* **Strict 2D Flat Cel-Shading:** Maintain consistent medium-thin outlines and smooth flat 2D color fills throughout; never revert to 3D rendering, textured brushes, or airbrushed skin gradients.
* **Clean Natural Skin Tones:** Keep cheeks smooth and even-toned across all three characters (strictly no pink rosy blush or makeup spots).
* **Sculpted 2D Hair Shapes:** Render curly hair as clean, simplified 2D curl clumps with minimal interior linework—never hundreds of individual 3D hair strands.
* **Softly Sculpted 2D Noses:** Use a gentle, simplified 2D nose bridge and rounded tip with subtle cel-shading across all three family members (never twin-nostril dots or generic cartoon button noses).
* **Locked Wardrobe Continuity:** Keep exact clothing and color accents across every spread (including Papi's olive green pants and brown boat shoes, Sophia's rolled-up cream cotton trousers and yellow sneakers, and Gabi's sunny yellow sun romper and yellow bow over her left ear).
* **Uncluttered Backgrounds & Large Objects:** Keep backgrounds simple on the `#F7EFDD` cream canvas and keep focal ABC objects large, bold, and immediately readable for small children.
* **Warm Connection:** Maintain affectionate expressions, eye contact, and physical closeness that reinforce "showing Papi".

---

## 5. Technical Specs — Line, Proportions & Lighting

### Line & Brush Quality
* Clean, consistent medium-thin outlines (dark charcoal/brown on adults and older children; warm brown on toddlers for softness). Avoid heavy comic-book ink or sketchy variation.
* Soft, slightly rounded line quality — friendly and approachable, never sharp or aggressive.
* Clean, flat 2D cel-shading with crisp, simple shadow shapes. No cross-hatching, gradient airbrushing, or canvas/paper grain.
* Minimal line weight variation so characters remain crisp and recognizable even at small sizes on the page.

### Individual Character Proportions & Facial Specs (Locked in v3.0)
* **@Papi (Adult):**
  * **Head & Face:** Completely smooth, clean-shaven bald head (no side hair, no hairline shadow, no facial stubble); broader, softly rounded lower jawline and chin; straighter, flatter dark eyebrows sitting low right along the top rim of his black rectangular glasses; expressive warm brown eyes; softly sculpted 2D nose; warm upper-teeth smile (clean mouth interior, no awkward lower tooth line).
  * **Build:** ~1/6.5 to 1/7 head-to-body ratio. Natural, approachable everyday dad build (6'1", ~220 lbs) — broad-shouldered and sturdy without exaggerated bodybuilder muscles.
* **@Sophia (ABC-era, ~3 years):**
  * **Head & Face:** Classic 2D picture-book 3-year-old proportions (~1/4 head-to-body ratio, slimmer natural toddler limbs rather than oversized bobblehead proportions). Sculpted dark burgundy-brown curls, expressive warm brown eyes, softly sculpted 2D nose, and a sweet, pretty smile showing a single smooth unified curve of upper teeth (no individual vertical tooth lines).
* **@Gabi (ABC-era, ~1.5 years toddler):**
  * **Head & Face:** Cute, slightly chubby 2D picture-book toddler (~1/3.2 to 1/3.5 head-to-body ratio with shorter, softer toddler limbs and five natural rounded toes per bare foot). Sculpted golden-brown curls with a soft yellow bow over her left ear, large expressive brown eyes, softly sculpted 2D nose, and a joyful open-mouth laugh showing **two cute small front baby teeth** in the center of her upper gum with a simple soft pink tongue.

### Visual Height & Scale Hierarchy (Locked)
To prevent scale drift in multi-character scenes, enforce visual body-part landmarks and spatial grounding:
* **@Papi (Full-Frame Anchor):** Tallest figure; sturdy adult dad build whose head reaches near the top third of the frame when standing.
* **@Sophia (Waist-to-Chest Anchor):** Stands roughly **half of @Papi’s height** (top of her curls reaching just above @Papi's waist/belt line when standing, or @Papi's mid-chest/shoulder line when seated cross-legged).
* **@Gabi (Knee-to-Thigh Anchor):** Stands roughly **one-third of @Papi’s height** (a full head shorter than @Sophia, with her head noticeably smaller than @Sophia's and the top of her curls/yellow bow sitting below @Sophia's chin).
* **Spatial Grounding & Framing Rules:**
  * Always ground standing characters on the same horizontal ground plane.
  * Reinforce emotional connection via gaze direction (`"@Papi looks warmly down at @Sophia and @Gabi; @Sophia and @Gabi look up or engage with the focal object"`).

### Lighting
* Soft, warm, even key light — typically from upper-left or front-left.
* Clean, gentle cel-shaded shadows only — enough to define form without dramatic contrast.
* Warm ambient fill light so skin tones and clothing stay bright, cheerful, and easy on young eyes.

---

## 6. Brand Identity & Emotional Tone
The art quietly reinforces the series mission: family, communication, and stability. Affectionate expressions, parent–child interaction, calm domestic or outdoor scenes, and a sense of physical and emotional togetherness (such as sitting closely with knees touching or cradling in a group hug).

---

## 7. The Triple Threat — Character System & Locked Master Renders
Three locked recurring characters form the emotional and visual core of the series. Always reference them by their exact tags (`@Papi`, `@Sophia`, `@Gabi`) in generation workflows so Neolemon pulls directly from these locked master files.

### Master Standing Lineup Reference (Locked in v3.0)
* **Master Asset:** `Show_Papi_Master_Standing_Lineup_2D_Transparent.png` (`1:1` aspect ratio, transparent `RGBA` background; composite onto `#F7EFDD` Production Cream for print pages).
* **Usage:** Primary scale, silhouette, line-weight, and outfit reference for multi-character scenes and pitch decks.

### @Papi (Recurring Visual Anchor)
* **Master Asset:** `Papi_Master_Standing_2D_Transparent.png` (`1:1`, `RGBA`) & Master Standing Lineup.
* **Locked Visuals:** Completely smooth, clean-shaven bald head; black rectangular glasses with low, straight eyebrows along the top rim; rounded jawline; warm smile; sturdy dad build; Warm Sky Blue (`#3A7CA5`) polo shirt, olive green pants, brown boat shoes.

### @Sophia (Older Daughter)
* **Master Asset:** `Sophia_Master_Standing_2D_Transparent.png` (`1:1`, `RGBA`) & Master Standing Lineup.
