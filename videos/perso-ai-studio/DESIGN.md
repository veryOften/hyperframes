# Design System — STUDIO PERSO

## Overview

STUDIO PERSO is the marketing site for a premium, enterprise-focused Korean AI-human video creation platform. The visual personality is deeply cinematic and product-led: a pure black "void" canvas, large display Korean/English typography, and glossy product screenshots floating in negative space. Trust is signaled through a logo wall of recognized brands (Naver, Microsoft, Google, Adobe, Getty Images, sendbird) and through carefully framed AI-human portraits in studio-grade lighting. Motion is restrained but confident — soft fades, cinematic ease curves, and Framer-Motion-driven scroll reveals.

## Colors

- **Primary Surface**: `#0E0F11` — near-black void background (page-wide).
- **True Black**: `#000000` — deeper black for nav, cards, and contrast wells.
- **Primary Content**: `#FFFFFF` — high-purity white for all headings, body, borders.
- **Brand Violet (CTA / Accent)**: `#624AFF` — primary call-to-action color (Contact Us button, feature card highlight, "Rendering" badge).
- **Deep Blue Link**: `#0000EE` — saturated link blue (used sparingly for hyperlinks).
- **Card Charcoal**: `#262626` — secondary dark surface for feature cards / faq accordions.
- **Accent Red**: `#FF4649` — warm accent used on feature card stripes and badges.

## Typography

- **Display / Headings**: Google Sans Flex (300, 400, 500, 600, 700, 800, 900). Used at hero scale for Korean and English headlines (up to 100px, weight 700). Tight tracking, mixed Korean/Latin scripts.
- **Subheads / Section titles**: Inter Display (400, 600, 700) — English section labels like "Core features", "Inspiration for creation", "Questions?" at 36–48px, weight 600.
- **Body**: Inter (400) — long-form Korean/English paragraphs, ~16px.
- **Brand Wordmark**: CUSTOM Satoshi Bold — used in `STUDIO PERSO` wordmark in the top-left navigation.
- **Hierarchy**: Hero 100px / Section H2 48px / Feature H3 28px / Body 16-18px.

## Elevation

The page lives almost entirely in flat negative space. Depth is built through (a) layered glossy product mockups (a laptop screen showing the studio editor, vertical phone template cards) that float against the black, (b) subtle violet/red gradient washes inside individual feature cards, and (c) thin pill-style outlined CTAs. There are no large soft drop-shadows; instead, light comes from inside the product imagery itself. FAQ items are rounded pill containers (`#262626` background) with `+` glyphs and a 1px charcoal border.

## Components

- **Top Navigation**: Black bar, "STUDIO PERSO" wordmark left, "Features" / "Enterprise" links center, violet pill "Contact Us ↗" button right.
- **Hero Block**: Left-aligned mega Korean headline (3 lines, 100px), small "Perso AI Studio" eyebrow, body subtitle, outlined pill CTA. Right side hosts the floating laptop product render.
- **Logo Wall (Trust Bar)**: "Trusted by creative teams from" caption above a row of recolored brand logos — Naver (green), Microsoft, sendbird (violet), Getty Images Korea, Google (multi-color), Adobe (red), with horizontal fade-out at the edges.
- **AI Human Portrait Grid**: Vertical rounded-rectangle portraits (~3:4) of AI humans against pastel backgrounds (light blue, peach, mint, soft pink), arranged asymmetrically around centered Korean body copy.
- **Core Feature Cards**: Two-column dark cards with title on the left + supporting product UI screenshot on the right. Some cards have a saturated violet, red, or floral gradient background; others stay pure charcoal.
- **Template Showcase Strip**: Horizontal row of phone-aspect template cards ("Best things to do in Beijing", "Seoul Weather", "AI 사이버 먼데이"), each with its own bright brand palette.
- **FAQ Pills**: Full-width rounded pills with a question on the left and a `+` icon on the right. Background `#262626`.
- **Stat Trio Footer**: Three centered display numbers — `100+` AI 휴먼, `6000+` AI 보이스, `& AWARD Grand Prix` — separated by laurel wreaths.

## Do's and Don'ts

### Do's

- Sit every scene on `#0E0F11` (or pure `#000000`). The void IS the brand.
- Pair large Korean display type with smaller English eyebrow/subtitle text.
- Use the violet `#624AFF` exclusively for the primary CTA, the "Rendering" badge, and one accent moment per scene.
- Let product screenshots and AI-human portraits be the bright, saturated objects in the frame. The page itself stays dark.
- Use generous negative space — never crowd the headline.

### Don'ts

- Do not introduce gradients across the page background — keep it flat black with localized glow only.
- Do not use the violet across multiple elements in the same frame — it loses meaning.
- Do not use playful or rounded display fonts — Google Sans Flex's geometric clarity is the brand voice.
- Do not place text on top of the AI-human portraits — float them as separate objects.
- Do not animate aggressively. Movement is cinematic: 0.6–1.2s, power3.out / expo.out.
