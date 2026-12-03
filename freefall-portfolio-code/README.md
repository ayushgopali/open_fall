# OpenFall — Software Developer Portfolio

A single-page, scroll-driven portfolio for a software developer and systems engineer (`Ayush Gopali`). Scrolling drives everything: a procedural code-stream & telemetry canvas (or optional WebP frame sequences), a 3D monospace & display type world, progressive scroll-based font scaling, stacked project screens with inline code snippets, and a deployment portal leading to contact.

## Sections, in scroll order

1. **Boot Loader.** Terminal progress shaft initializes the runtime, then lets you boot with or without synthesized Web Audio.
2. **Init & Drop.** Coding terms, stack tags, and engineering lines fly past in 3D while stack telemetry counts down. Font sizes subtly scale down as you scroll deeper.
3. **Build & Tech Debt.** At the flash cut, legacy noise (`Tech Debt`, `Merge Conflict`, `works on my machine`) is cleared by a shockwave.
4. **C O D E.** `C-O-D-E` assembles out of depth as the telemetry canvas stabilizes.
5. **Project Index.** Floating code-snippet cards (`PulseQueue`, `TraceForge`, `SchemaSync`, `EdgeShell`) fan out in 3D space—click any card to jump to its case.
6. **Selected Code.** Four stacked project screens with orbiting stack rings, code previews, architecture descriptions, and performance metrics.
7. **About & Stack.** Word-by-word developer manifesto, engineering bio, scrolling tech-stack marquee, and hoverable capability rows with code-card previews.
8. **Deploy Portal & Contact.** Wireframe deployment tunnel, closing call to action, email copy button, GitHub link, live IST clock, and rewind to top.

## Run it locally

Serve `freefall-portfolio-code/` with any static server:

```bash
python -m http.server 8000 -d freefall-portfolio-code
```

Then open http://localhost:8000. Fonts (`Archivo`, `Instrument Serif`, `JetBrains Mono`) and smooth scrolling ([Lenis](https://github.com/darkroomengineering/lenis)) load from CDNs.

## Optional frame sequences

If you want to replace the built-in procedural code canvases with custom WebP frame sequences, add numbered frames (`000.webp`...) to `assets/fall/` (`FALL_N = 465`) and `assets/portal/` (`PORTAL_N = 239`). Without `assets/`, the page automatically renders its interactive code-stream and deployment-tunnel canvases.

## Customizing

- **Name, projects, code snippets, capabilities, contact:** `index.html`
- **Palette, code cards, and typography scale:** `:root` and type rules in `css/style.css`
- **3D scroll words, lines, and progressive `--scroll-font-scale`:** `js/main.js`
