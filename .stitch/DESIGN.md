# Design System: Immersive Ecosystem
**Project ID:** 13557472808624200759

## 1. Visual Theme & Atmosphere
A dark, cinematic luxury aesthetic — the visual language of a high-end concierge experience. The mood is nocturnal sophistication: deep blacks create negative space while warm gold accents act as beacons of interaction. Surfaces are translucent and glassmorphic, evoking frosted glass panels floating over rich imagery. The overall feel is immersive, editorial, and tactile.

## 2. Color Palette & Roles
- **Obsidian Night** (#0A0A0B) — Primary background, the canvas for all content
- **Burnished Gold** (#f0aa42) — Primary accent for CTAs, active states, and highlights
- **Deep Charcoal** (#161618) — Surface color for cards, bottom sheets, and overlays
- **Smoke Border** (#2A2A2E) — Subtle borders separating glassmorphic layers
- **Frost White** (#f1f5f9 / slate-100) — Primary text on dark backgrounds
- **Silver Mist** (#94a3b8 / slate-400) — Secondary text, labels, descriptions
- **Ghost White** (rgba(255,255,255,0.05-0.10)) — Hover states and subtle fills
- **Gold Glow** (rgba(240,170,66,0.2-0.4)) — Pulsing indicators, active ring shadows

## 3. Typography Rules
- **Font Family:** Manrope (sans-serif) — geometric, modern, highly legible
- **Headlines:** Bold (700-800), tight tracking, sizes from 3xl to 5xl
- **Body Text:** Regular (400) to Medium (500), comfortable line-height
- **Micro Labels:** Bold (700), uppercase, letter-spacing widest (2px+), 10-12px
- **Monospace accents:** DM Mono for pricing and spec data (uppercase, tracking-wide)

## 4. Component Stylings
* **Buttons:** Pill-shaped (rounded-full), gold primary fill or ghost (white/5 + white/10 border). Gold buttons cast a warm glow shadow.
* **Cards/Bottom Sheets:** Rounded-t-[40px] for sheets, glassmorphic (bg-surface-dark/60 + backdrop-blur-2xl), subtle top border
* **Navigation:** Floating pill bar, glassmorphic dark surface, centered at bottom with icon-only items. Active state = gold icon + dot indicator
* **Map Pins:** Gold dot with pulsing ring animation, dark ring border. Labels in floating glassmorphic pills
* **Carousel Items:** Circular thumbnails (size-16) with gold border when active, transparent border when inactive. Labels below in uppercase micro text

## 5. Layout Principles
- Full-bleed imagery with gradient overlays (from-black/80 via-black/40 to-transparent)
- Content pushed to bottom of viewport with flex justify-end
- Generous padding (p-6 to p-8), max-width containers for text
- Glassmorphic overlays float above content with backdrop-blur
- Snap scrolling for feed-style content (snap-y mandatory)

## 6. Design System Notes for Stitch Generation

**DESIGN SYSTEM (REQUIRED):**
- Platform: Web/Mobile, Mobile-first
- Theme: Dark mode, cinematic luxury
- Background: Obsidian Night (#0A0A0B)
- Surface: Deep Charcoal (#161618) with 60% opacity + backdrop-blur-2xl
- Primary Accent: Burnished Gold (#f0aa42) for CTAs, active states, indicators
- Text Primary: Frost White (#f1f5f9)
- Text Secondary: Silver Mist (#94a3b8)
- Borders: Smoke Border (#2A2A2E) or white/10
- Font: Manrope, sans-serif
- Roundness: Pill-shaped buttons (full), 1rem default, 2rem large, 40px for bottom sheets
- Shadows: Warm gold glow on primary elements (0 0 15-20px rgba(240,170,66,0.3-0.6))
- Overlays: Gradient from-black/80 via-black/40 to-transparent over full-bleed images
- Style: Glassmorphism, floating UI panels, editorial photography
