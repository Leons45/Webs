# webs

Static sites hosted on GitHub Pages: https://leons45.github.io/Webs/

## Pages

- **`/`** — The Iron Sovereign: original dark-fantasy concept landing page (not affiliated with any film/comic/studio).
- **`/portfolio/`** — Personal portfolio. Exaggerated-minimalism + motion-driven style, with a Three.js wireframe scene in the hero.
- **`/atlas/`** — An Atlas of Imaginary Insects: a pannable/zoomable specimen drawer, not a scrolling page. Every creature is procedurally generated SVG (deterministic seeded RNG, no stock art), individually draggable, with a detail drawer per specimen.
- **`/refraction/`** — "Refraction": a real WebGL piece built with **React 19 + Three.js + React Three Fiber + drei + postprocessing + Framer Motion**, compiled with Vite. A hand-jittered glass crystal with physically based transmission/refraction/chromatic aberration, bloom + vignette postprocessing, scroll-driven camera dolly, and cursor parallax. Source lives in `/refraction-src/` (not auto-built by Pages — rebuild locally with `npm install && npm run build`, then copy `dist/` over `/refraction/`).
- **`/lens/`** — "Lens": a director-format prompt studio for Nano Banana 2.1 (`gemini-nano-banana-2.1`). Builds a scene from labeled fields into one conversational prompt, runs a "clarity notes" pass that flags wording image filters commonly misread (with one-click same-meaning swaps), generates three-shot coverage (wide/medium/detail) from a single scene, and parses a pasted rough description into the fields. No build step; viewfinder-style UI with a single iris-open entrance animation.
- **`/masthead/`** — "Masthead": a fashion-magazine-cover prompt atelier for Nano Banana. 13 fashion styles (couture, avant-garde, beauty, street, menswear, resort, bridal, athleisure, vintage, red carpet, accessories, illustration, zine), a live fit-to-width cover preview with zone overlay, and eight output formats (Brief, Director, JSON, Layout-first, Clean plate + type sheet, Compact, Variants, Refine). Includes a prompt-health check, share links and snapshots. No build step.

## Stack / tooling notes

- Plain self-contained HTML/CSS/JS per page — no build step, so GitHub Pages serves it as-is.
- Design direction pulled from the `ui-ux-pro-max` skill (style/typography/color/motion search).
- **[Three.js](https://github.com/mrdoob/three.js)** — used in `/portfolio/` for the hero's animated wireframe icosahedron (loaded from jsdelivr CDN as an ES module, respects `prefers-reduced-motion`).
- **[Excalidraw](https://github.com/excalidraw/excalidraw)** — not integrated into the code; kept as a visual/UX reference for clean, minimal product design when sketching new pages.

## Adding a new page

Create a new folder with its own `index.html` (self-contained — fonts via Google Fonts `<link>`, no external build tooling), commit, push to `main`. GitHub Pages serves it at `https://leons45.github.io/Webs/<folder>/` automatically.
