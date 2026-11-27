# SHOW PAPI SERIES
**Art Bible • Version 2.1 • Visual Specifications, Scale Hierarchy, Assets & Copyright**
*A repeatable visual system so every book feels like it belongs to the same family.*

---

## 1. Series Style
Bright, friendly, softly polished children’s picture-book illustration. Clean shapes, gentle soft shadows, and clear object silhouettes. The goal is inviting, modern, and consistent — never flashy or chaotic. Visual grammar stays the same across every page and every future title.

**Influences translated into our system:**
* **Disney warmth & appeal:** Expressive eyes, soft cheeks, emotional clarity.
* **Avatar: The Last Airbender harmony:** Clean lines, balanced saturated color, sense of family and belonging.

---

## 2. Color Palette (Locked – Hex)
Use these exact values for consistency across AI generation, web assets, and print:

| Role | Name | Hex | Use |
| :--- | :--- | :--- | :--- |
| **Primary Blue** | Warm Sky Blue | `#3A7CA5` | Papi clothing, main title font, calm accents, Letter C |
| **Sunny Yellow** | Soft Sun Yellow | `#F4C430` | Gabi clothing, energy, highlights |
| **Coral / Warm Red** | Soft Coral | `#E07A5F` | Sophia clothing, Letter A, hearts, warmth |
| **Fresh Green** | Soft Sage | `#81B29A` | Letter B, nature, secondary clothing |
| **Background** | Production Cream | `#F7EFDD` | Complete book interior & cover background canvas bleed tone |
| **Shadow / Neutral** | Warm Taupe | `#A89F91` | Soft shadows, secondary outlines |
| **Text / Dark** | Deep Charcoal | `#2C3E50` | Subtitle text, letter s, text, credits, and strong outlines |

* **Color & Bleed Rules:** No neon. Strong contrast for letter/object readability, but overall calm enough for parent–child reading. **All print book pages and covers must resolve onto the `#F7EFDD` Production Cream canvas background bleed** to prevent edge seams during layout assembly, while master character lineup assets are stored with **transparent backgrounds (`RGBA`)** for flexible layering onto `#F7EFDD` spreads, covers, and promotional graphics.

---

## 3. Page Layout Rules (ABC Format)
* Large, clear uppercase + lowercase letter.
* One primary object (or tightly related pair) as the focal illustration.
* Generous breathing room around text and art.
* Papi and/or the girls appear in a secondary supporting role — interacting, pointing, smiling, or “showing” — never competing with the letter/object.
* Consistent placement logic so the series feels professional and reusable.

---

## 4. Illustration Rules (Never Break)
* Keep the same face style, proportions, and outline weight for all recurring characters.
* Keep the same clothing color accents for each character across books (including Sophia's **rolled-up cream cotton trousers** and Gabi's **yellow bow over her left ear**).
* Keep backgrounds simple and uncluttered on the `#F7EFDD` cream book canvas.
* Keep object scale large and readable for small children.
* Use the same outline weight and soft shading style throughout.
* Warm, affectionate expressions that reinforce connection and “showing Papi.”

---

## 5. Technical Specs — Line, Brush, Proportions & Lighting

### Line & Brush Quality
* Clean, consistent outline weight (medium-thin). Avoid heavy comic-book ink or sketchy variation.
* Soft, slightly rounded line quality — friendly and approachable, never sharp or aggressive.
* Gentle cel-shading or very soft gradient shadows. No heavy cross-hatching, textured brushes, or painterly noise.
* Minimal line weight variation so characters remain recognizable even at small sizes on the page.

### Individual Character Proportions (Locked)
* **Papi (Adult):** Slightly stylized adult proportions. Head is approximately 1/6.5 to 1/7 of total height. Broad shoulders and solid torso that read as sturdy and athletic rather than slim or exaggerated. Arms and legs have natural bulk consistent with a 6'1", ~220 lb build.
* **Sophia (ABC-era, ~3 years):** Classic picture-book toddler proportions. Larger head (roughly 1/4 of total height), shorter limbs, soft rounded features, and a gently sturdy little body.
* **Gabi (ABC-era, toddler):** Even higher head-to-body ratio than Sophia. Softer, slightly chubbier overall silhouette. Features remain simple and highly readable.

### Visual Height & Scale Hierarchy (NEW in v2.1 – Locked)
To prevent scale drift in multi-character scenes, enforce visual body-part landmarks and spatial grounding rather than numeric measurements:
* **Papi (Full-Frame Anchor):** Tallest figure; broad-shouldered adult dad build whose head reaches near the top third of the frame when standing.
* **Sophia (Waist-to-Hip Anchor):** Stands roughly **half of Papi’s height**, with the top of her head reaching **just above Papi’s waist / belt line**.
* **Gabi (Knee-to-Thigh Anchor):** Stands roughly **one-third of Papi’s height** (a full head shorter than Sophia), with the top of her head reaching **Papi’s mid-thigh / just above his knees**.
* **Spatial Grounding & Framing Rules:**
  * Always ground all standing characters on the same horizontal ground plane (`"full-body shot, all standing on the same ground plane"`).
  * For tight face-to-face close-ups, explicitly pose Papi kneeling or sitting (`"Papi kneeling down to Sophia and Gabi's eye level"`).
  * Reinforce vertical height via gaze direction (`"Papi looks down warmly; Sophia and Gabi tilt their heads up to look at Papi"`).

### Lighting
* Soft, warm, even key light — typically from upper-left or front-left.
* Very gentle shadows only. Enough to give form and volume, never dramatic or high-contrast.
* Warm ambient fill light so skin tones and clothing stay inviting and friendly.
* No strong rim lights, hard shadows, or cinematic lighting that would feel “grown-up” or moody.
* Overall lighting goal: clear, cheerful, and easy on young eyes during parent–child reading.

---

## 6. Brand Identity & Emotional Tone
The art quietly reinforces the series mission: family, communication, and stability. Affectionate expressions, parent–child interaction, calm domestic or outdoor scenes, and a sense of togetherness. Aim for trust, warmth, and recognition rather than flash.

---

## 7. The Triple Threat — Character System & Master Renders
Three locked recurring characters form the emotional and visual core of the series.

### Master Standing Lineup Reference (Locked in v2.1)
* **Master Asset:** `Show_Papi_Master_Standing_Lineup_Transparent.png` (`1:1` aspect ratio, transparent background `RGBA` for universal compositing; composite onto `#F7EFDD` Production Cream for all book pages).
* **Usage:** Primary scale, silhouette, and outfit reference for multi-character AI generation and print layout assembly.

### Papi (Recurring Visual Anchor)
* **Visual Standard Documented:** Standalone pose with hands in pockets (`image_hs7khN.png`) & Master Standing Lineup (`Show_Papi_Master_Standing_Lineup_Transparent.png`).
* **Attributes:** Bald on top with short black hair on the sides; clean-shaven; black rectangular glasses; warm, kind, proud smile. Build: 6'1", ~220 lbs — solid athletic/stocky dad physique. Default clothing: royal blue polo shirt (`#3A7CA5`), olive green/khaki trousers, brown boat shoes.

### Sophia (Older Daughter)
* **Visual Standard Documented:** Full-body illustration with hands behind her back (`image_ufZGS2.png`) & Master Standing Lineup (`Show_Papi_Master_Standing_Lineup_Transparent.png`).
* **Attributes:** Age appearance ~3 years old. Hair: dark with clear rich burgundy / red-brown hints. Confident big-sister energy. Costume: coral-pink t-shirt (`#E07A5F`) with white `"Big Sis"` text on the chest, **rolled-up cream cotton trousers** (strictly maintain cream trousers; never blue jeans), yellow sneakers with white laces.

### Gabi (Younger Daughter)
* **Visual Standard Documented:** Group hug emblem (`image_BlcOFI.png`), seated ABC illustration, & Master Standing Lineup (`Show_Papi_Master_Standing_Lineup_Transparent.png`).
* **Attributes:** Toddler. Hair: curly blondeish / light golden-brown with a **soft yellow bow over her left ear** (viewer's right when facing forward). Curious, joyful expression. Costume: sunny yellow short-sleeve romper (`#F4C430`) featuring a simple graphic sun emblem centered on the front.

---

## 8. Brand Assets & Book 1 Typography Layout

### The Franchise Logo Block
* **Visual Standard Documented:** Character sticker graphic over the cloud emblem (`image_BlcOFI.png`).
* **Usage:** Standardized, locked logo asset designated for the Back Cover, title pages, `showpapi.com`, and promotional media.

### Book 1 Cover Typography Master Spec
* **Visual Standard Documented:** Completed Book 1 Cover Design wrap layout (`image_caqM-F.png`).
* **Font Family Selection:** `Sniglet` (Bouncy, thick, rounded children's display font).
* **Layout Rule:** All text elements must sit strictly inside the innermost canvas safe margins to guarantee clean printing runs on the `#F7EFDD` cream background.
* **Text Hierarchy Metrics:**
  * **Main Header ("I'll Show Papi..."):** 56 pt – 64 pt, colored in Warm Sky Blue (`#3A7CA5`). Gently arced over the scene.
  * **Subtitle Bridge ("I Know My"):** 24 pt – 28 pt, colored in Deep Charcoal (`#2C3E50`).
  * **The Focal "A":** 48 pt – 52 pt, Bold Sniglet, colored in Soft Coral (`#E07A5F`).
  * **The Focal "B":** 48 pt – 52 pt, Bold Sniglet, colored in Soft Sage (`#81B29A`).
  * **The Focal "C":** 48 pt – 52 pt, Bold Sniglet, colored in Warm Sky Blue (`#3A7CA5`).
  * **The Suffix "s":** 48 pt – 52 pt, Bold Sniglet, colored in Deep Charcoal (`#2C3E50`).
  * **Author Line:** 14 pt – 16 pt, colored in Deep Charcoal (`#2C3E50`), reading: *Written by Peter Joseph Batista (Papi)*. Nestled cleanly inside the safe margin zone beneath Papi and the table.

---

## 9. Copyright Management & Layout Template
Having an ISBN and a Library of Congress Control Number (LCCN) elevates the front matter into a professional, library-grade metadata block. Because the original text was written years ago but this newly illustrated version is being published now, the copyright notice reflects both dates to protect both the original text and the new edition.

### Recommended Page 2 Layout (Left-aligned, 8pt–9pt font in Deep Charcoal `#2C3E50` on `#F7EFDD` Production Cream):

```text
I’ll Show Papi… I Know My ABCs
Written by Peter Joseph Batista
Copyright © 2008, 2026 by Peter Joseph Batista.

All rights reserved. No part of this book may be reproduced, stored in a 
retrieval system, or transmitted in any form or by any means—electronic, 
mechanical, photocopying, recording, or otherwise—without the prior written 
permission of the copyright owner, except as provided by U.S. copyright law.

First Edition: 2008
Revised Illustrated Edition: 2026

Published by [Insert Your Publishing Imprint Name or Full Name]
Palm Harbor, Florida
https://showpapi.com

Illustrations generated using Neolemon AI by Peter Joseph Batista. The 
underlying character concepts, character names, core text, branding, and 
layout designs are the exclusive intellectual property of the author. All 
rights reserved.

Library of Congress Control Number: [Insert your LCCN here]
International Standard Book Number (ISBN): [Insert your 13-digit ISBN here]

Printed in the United States of America.
```

### Action Items for Copyright:
* Obtain a 13-digit ISBN (through Bowker or your chosen aggregator/distributor).
* Apply for a Library of Congress Control Number (LCCN) via the Preassigned Control Number (PCN) program if eligible.
* Decide on the exact publisher / imprint name that will appear on the copyright page.
* Confirm the final dual-year notice: `Copyright © 2008, 2026 by Peter Joseph Batista.`
* Keep a digital master of this copyright page text so it remains consistent across print and ebook editions.

---

## 10. Status & Next Steps
* ABC-era character designs and standing scale lineup (`Show_Papi_Master_Standing_Lineup_Transparent.png`) are visually locked.
* Technical specs (palette hex, line quality, individual & relative proportions, lighting) are permanently locked in v2.1.
* Book assembly standard confirmed: use transparent character/lineup assets for flexible compositing, placed onto exact `#F7EFDD` Production Cream page canvases for print and ebook output.
* Future age stages for the girls and the aged-Papi look are documented for continuity.
* Copyright page template and dual-date notice are integrated for production.
* Pets (dog/cat) remain optional future additions and will follow the same style rules.

---

## 11. AI / Production Direction
Define one master style prompt, one locked scale hierarchy prompt, and one master character prompt set, then reuse them across all books. Change only the letter, object, and scene specifics.

### Master Style Keywords (Locked):
```text
children’s picture book illustration, bright friendly softly polished, clean shapes, gentle soft shadows, consistent medium-thin rounded outlines, Disney warmth, Avatar the Last Airbender clean appeal, soft even warm lighting, warm blues (#3A7CA5) sunny yellows (#F4C430) soft coral (#E07A5F) light greens (#81B29A) cream backgrounds (#F7EFDD), inviting and loving atmosphere, consistent character design and proportions --ar 1:1
```

### Master Character Scale & Continuity Lock (NEW in v2.1):
```text
Strict scale hierarchy: tall broad-shouldered adult dad @Papi is the tallest figure; 3-year-old @Sophia (wearing coral-pink "Big Sis" t-shirt, rolled-up cream cotton trousers, and yellow sneakers) stands half @Papi's height with the top of her head reaching @Papi's waist/belt line; chubby toddler @Gabi (wearing sunny yellow romper with sun emblem and yellow bow over her left ear) stands one-third @Papi's height, a full head shorter than @Sophia, with the top of @Gabi's head reaching @Papi's mid-thigh. Full-body shot on the same ground plane, realistic adult-to-toddler scale differences, consistent eye-level sightlines --ar 1:1
```
