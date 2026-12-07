# Lavanya Krishna – portfolio

Live site: https://lavanyakrishna-build.github.io/portfolio/

A portfolio that opens on a 1765 engraving of a woman at her desk. Scrolling zooms into her head, where a hand-hatched 3D brain grows from her forehead. Each region of the brain opens a different side of my work: product management, AI projects, education, music, art and crafts. The idea behind it is that nothing I learn is ever wasted.

## What's in this repository

| File | What it is |
| --- | --- |
| `index.html` | The whole site: layout, styles and scripts in one page |
| `plate.jpg` | The engraving, toned to the site's ink and paper colours |
| `brain.json` | The 3D brain model |
| `frame.webp` | A gilded museum frame, currently switched off |
| `resume.pdf` | My résumé, linked from the Product Management page |

## How it's built

- **Three.js** draws the brain, shaded with engraving-style hatching
- **GSAP** and **Lenis** handle the smooth scrolling and the zoom
- **Cormorant Garamond** and **EB Garamond** for type
- Designed and built with Claude, with inner-page styling worked out on a Claude Design board

The full release history is on the site's BTS page.

## Credits

- Engraving: *A woman at her desk in a library*, I. Taylor, 1765. Wellcome Collection, public domain.
- Brain model: Conte69 cortical surface, via the BrainSpace project.
- Frame: Louis XIV-style frame, British, 1720–30, The Metropolitan Museum of Art, public domain.
