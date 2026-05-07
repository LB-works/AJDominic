# AJDominic Project State

Last updated: 2026-05-07

## Current Repo State

Repository path:

- `C:\Users\Ledge\Documents\_dev\stitch_ajdominic_silent_echoes`

Git remote:

- `origin = https://github.com/LB-works/AJDominic.git`

Primary branch:

- `main`

Current deploy model:

- GitHub Pages static site from repository root

## Present Files

- `index.html` — complete single-page website
- `1.webp` — local hero image used by the hero section
- `.nojekyll` — prevents GitHub Pages from running Jekyll processing
- `.gitignore` — local repo hygiene
- `agent.md` — long-lived AI project guide
- `state.md` — current state snapshot

## Files Removed During Cleanup

These existed during handoff but were removed to make the repo deploy-only:

- `code.html` — duplicate of `index.html`
- `DESIGN.md` — original visual brief
- `README.md` — deploy notes
- `screen.png` — earlier screenshot reference

The important knowledge from those files has been summarized into `agent.md`.

## What Has Been Done

1. Verified the project is a pure static HTML site with no build step.
2. Confirmed `index.html` and `code.html` were duplicates.
3. Reduced the repo to a cleaner deploy-ready state.
4. Kept `index.html` as the single canonical page file.
5. Preserved `1.webp` because it is referenced by the hero image.
6. Preserved `.nojekyll` because GitHub Pages should treat the repo as raw static files.
7. Added the Git remote and pushed the cleaned repo to GitHub.

## Current Functional Status

Navigation:

- Desktop navigation is present
- Mobile overlay menu is implemented
- Anchor navigation is in-page

Hero:

- Working
- Uses local `1.webp`

Releases:

- Visual section is complete
- Audio controls are decorative only
- No audio playback is implemented

Story:

- Present and complete as a content section

Gallery:

- Present and complete

Footer / contact:

- Present and complete

## Current Content Details

Artist:

- AJDominic

Tagline:

- `Silence carries weight`

Lead release card:

- `Check on Me`

Track list shown:

- `Saranbara`
- `Bash`
- `Straight`

Public handle:

- `@iamajdominic`

## Important Constraints For Future Work

- Keep edits inside `index.html` unless there is a strong reason to split files
- Do not add a framework casually
- Keep the site visually quiet and premium
- Use the design guidance captured in `agent.md`
- Do not make the decorative audio player functional without actual assets and a user request

## Known Caveats

- `index.html` still contains some token/config structure inherited from a larger design export
- The page may contain a few text-encoding artifacts inherited from earlier edits
- The inline Tailwind config includes rounded radius tokens even though the design direction prefers sharp corners; future cleanup can address that if the user requests refinement

## Useful Quick Start For Another Agent

1. Open `index.html`
2. Read `agent.md`
3. Confirm whether the requested change is visual, content, or deployment-related
4. Keep the page static and GitHub Pages-compatible unless told otherwise
5. Test by opening `index.html` directly in a browser

