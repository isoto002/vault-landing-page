# VAULT Landing Page Rebuild — Design Spec

## Overview

Rebuild the VAULT landing page as a premium, Apple-quality single-page experience using Three.js for interactive 3D visuals and GSAP for scroll animations. The 3D pipeline visualization is the centerpiece — five glowing nodes representing each automation stage, telling a story as the user scrolls.

## Product Context

| Attribute | Value |
|-----------|-------|
| Product | VAULT — Automated Faceless YouTube Pipeline |
| Price | $97 one-time |
| Delivery | Instant access to working automation pipeline |
| Target | People who want passive YouTube income without being on camera |
| Pipeline | Research → Script → Voice → Edit → Publish |
| Differentiator | Real working end-to-end pipeline, not a course |

## Design Direction

- **Reference**: Apple product launch pages
- **Vibe**: Dark, techy, premium, minimal
- **Palette**: #06070A (background), #00E5C3 (teal accent), #F0F2F7 (white text), #6B7080 (muted text)
- **Typography**: Space Grotesk (headlines), Inter (body)
- **Tone**: Calm, authoritative, confident — zero hype
- **Imagery**: 3D renders only — no stock photos

## Technical Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Structure | Single HTML file, inline CSS/JS | No build step, fast deploy |
| 3D | Three.js (CDN) | Interactive 3D pipeline visualization |
| Animation | GSAP 3 + ScrollTrigger (CDN) | Scroll-linked animations |
| Fonts | Space Grotesk + Inter (Google Fonts) | Typography |
| Video | hero-video.mp4, section-video.mp4 | Cinematic background depth |
| Hosting | Netlify | Already configured |

## Page Sections (7 total)

### Section 1: Hero
- **Headline**: "Your YouTube Channel. On Autopilot."
- **Subhead**: One sentence describing VAULT
- **CTA**: "Start Automating" button
- **3D Scene**: Five glowing nodes floating in 3D space, connected by particle trails. Nodes orbit slowly. Mouse movement creates subtle parallax. On scroll, nodes begin drifting toward assembly positions.
- **Background**: hero-video.mp4 at ~20% opacity behind the Three.js canvas
- **Layout**: Full viewport, centered content, z-indexed above 3D canvas

### Section 2: The Problem
- **Headline**: "Running a Channel Shouldn't Be a Full-Time Job"
- **Content**: 3-4 pain points (research, scripting, voiceover, editing, uploading)
- **Animation**: GSAP — text fades in line by line on scroll, staggered reveal
- **Visual**: Minimal — large typography, dark background, subtle dot grid pattern
- **No 3D in this section** — let the words breathe

### Section 3: The Solution
- **Headline**: "One Pipeline. Every Step. Zero Manual Work."
- **Copy**: "This isn't a course. This isn't a tool that does one thing. This is the entire machine."
- **3D Scene**: The five nodes from the hero snap together into a connected pipeline. Assembly animation triggered by scroll position. Complete pipeline glows and rotates slowly.
- **Transition**: Nodes that were scattered in hero are now assembled — visual payoff

### Section 4: How It Works — 5 Stages
- **Headline**: "Five Stages. Fully Automated."
- **3D + GSAP**: Camera zooms into each pipeline node one by one as user scrolls. Each stage gets a close-up with a glassmorphism description panel sliding in.
- **Stages**: Research → Script → Voice → Edit → Publish
- **Interaction**: Scroll-linked camera movement through the pipeline
- **Panels**: One sentence per stage, no jargon, glass-effect cards

### Section 5: What You Get
- **Content**: 3-5 concrete deliverables (the pipeline, setup guide, niche templates, etc.)
- **Animation**: GSAP — list items slide in from left, staggered
- **Style**: Apple product-page list — icon + text pairs, clean grid
- **No 3D** — clean information delivery

### Section 6: "This Isn't a Course" Differentiator
- **Headline**: "This Isn't a Course."
- **Animation**: GSAP — "Course" text glitches/dissolves, replaced by "This is the machine."
- **Visual**: High-contrast typography moment, bold statement
- **Short**: 2-3 sentences max after the headline animation

### Section 7: Final CTA
- **Headline**: "Your Channel Is Waiting."
- **CTA**: "Start Automating" — $97 button
- **3D Scene**: Complete pipeline from Section 3 returns, rotating, fully glowing, particles flowing through it
- **Background**: AI video at low opacity
- **Layout**: Minimal — headline, one line, button. Bookend effect mirrors hero.

## 3D Narrative Thread

The Three.js pipeline tells a continuous story:
1. **Hero**: Nodes floating separately — potential, not yet connected
2. **Solution**: Nodes snap together — the product assembles before your eyes
3. **How It Works**: Camera flies through — see each stage up close
4. **Final CTA**: Complete pipeline rotating — alive, ready, waiting for you

This is one persistent Three.js scene that transforms across sections via scroll position.

## Three.js Scene Specification

### Geometry
- **Pipeline nodes**: 5 icosahedron geometries (low-poly spheres) with emissive teal material
- **Connections**: Line geometries with animated dash patterns between connected nodes
- **Particles**: BufferGeometry point cloud flowing along connection paths

### Materials
- **Nodes**: MeshStandardMaterial with emissive (#00E5C3), metalness 0.7, roughness 0.3
- **Connections**: LineBasicMaterial with teal color, dashed
- **Particles**: PointsMaterial with teal color, size attenuation, additive blending
- **Background**: Transparent renderer over video/dark background

### Lighting
- **Ambient**: Soft, low intensity (0.15)
- **Point lights**: 2-3 teal-tinted point lights near the pipeline for glow
- **Rim light**: Subtle white directional light for edge definition

### Camera
- **Type**: PerspectiveCamera, FOV 60
- **Hero position**: Pulled back, looking at scattered nodes
- **Solution position**: Closer, centered on assembled pipeline
- **How It Works**: Flies into each node sequentially
- **Final CTA**: Medium distance, slight angle, slow orbit

### Scroll Integration
- ScrollTrigger drives camera position, node positions, and particle intensity
- Smooth interpolation between keyframes (lerp)
- Pin the Three.js canvas for sections 1, 3, 4, and 7

## Copy Rules
- No income claims or earnings promises
- No fake urgency, countdown timers, or scarcity
- No stock photos
- No "revolutionary" / "game-changer" hype words
- No exclamation marks in headlines
- Short sentences, short paragraphs
- "Automated" over "AI-powered"

## Responsive Strategy
- Desktop-first, with mobile adaptations
- On mobile: 3D scenes render at lower resolution for performance
- Pipeline nodes scale down, camera pulls back further
- Description panels stack vertically
- Touch-friendly — scroll-driven, no hover-dependent interactions

## Performance Targets
- Three.js scene: target 60fps on desktop, 30fps on mobile
- Total page weight (gzipped transfer): under 150KB (Three.js ~55KB gzipped, GSAP ~30KB gzipped, page code ~50KB)
- Total page weight (uncompressed, excluding videos and fonts): ~500KB
- Lazy-load videos, defer Three.js init until DOM ready
- Use requestAnimationFrame, pause rendering when off-screen
- Particle count budget: 300 particles max for performance
- No post-processing passes — keep the render loop lean

## Files
- `index.html` — single file containing all HTML, CSS, and JS
- `hero-video.mp4` — AI-generated hero background video (1.4MB)
- `section-video.mp4` — AI-generated abstract gradient video (2MB)

## CTA Destination
- Button links to `#` as placeholder — user will provide Gumroad/Stripe/Stan Store link before launch
- Both hero and final CTA buttons link to the same destination

## WebGL Fallback
- If WebGL is not available or Three.js fails to load, fall back to a CSS-only experience:
  - Replace 3D canvas with a radial gradient glow effect (teal center fading to dark)
  - Pipeline stages shown as static styled cards instead of 3D nodes
  - All GSAP scroll animations still work — the page is functional without 3D
  - Detect via `document.createElement('canvas').getContext('webgl')` check

## Loading State
- Page renders immediately with dark background and hero text
- Three.js canvas fades in (opacity 0 → 1 over 0.5s) once the scene is initialized
- Videos load lazily — no blocking on video download
- No preloader spinner — content-first approach

## Meta / OG Tags
- Title: "VAULT — Your YouTube Channel. On Autopilot."
- Description: "The end-to-end automation pipeline for faceless YouTube channels. Research, script, voice, edit, publish — all automated."
- OG image: Use a screenshot or rendered frame of the 3D pipeline (to be created)
- Twitter card: summary_large_image

## Canvas Pin/Unpin Behavior
- The Three.js canvas is `position: fixed` covering the full viewport at all times
- Its opacity/visibility is controlled per section:
  - Sections 1, 3, 4, 7: canvas visible (opacity 1)
  - Sections 2, 5, 6: canvas fades to opacity 0, flat content renders on top
- This avoids complex pin/unpin logic — the canvas is always there, just hidden when not needed

## Section 4 Glass Panels
- Panels appear to the right of the focused 3D node on desktop, below on mobile
- Size: max-width 360px, auto height
- Style: background rgba(255,255,255,0.05), backdrop-filter blur(20px), border 1px solid rgba(255,255,255,0.08), border-radius 16px, padding 24px
- Slide in from right with GSAP (x: 40 → 0, opacity 0 → 1)

## Section 6 Text Effect
- Technique: CSS clip-path wipe animation — "Course" text clips away left-to-right, "machine" text clips in from right
- Implemented with GSAP + clip-path, no canvas needed
- Simple and reliable — no complex shader effects
- No 3D canvas visible in this section

## Section 7 Video
- Uses section-video.mp4 (the abstract dark gradient video) at 15% opacity
- Same gradient overlay treatment as the hero

## Accessibility
- `prefers-reduced-motion`: disable Three.js animations, show static pipeline render, keep GSAP fades but skip transforms
- Muted text color adjusted to #8B8FA0 for better contrast ratio (~4.5:1 against #06070A)

## What We're NOT Building
- No email capture / lead gen form
- No testimonials section (no proof yet)
- No FAQ section
- No comparison table
- No guarantee/refund section
- No navigation bar (single-page scroll)
- No footer (final CTA is the end)
