# AJDominic Project Agent Guide

This repository contains the official single-page artist website for AJDominic, a Nigerian Afrobeat / cinematic music artist.

The site is intentionally simple:

- Plain HTML5
- Tailwind CSS loaded from CDN
- Google Fonts for `Noto Serif` and `Inter`
- Google Material Symbols Outlined icons
- Small inline vanilla JavaScript at the bottom of the page
- No build step
- No Node.js
- No framework

Open `index.html` directly in a browser to preview the site locally.

## Mission

Preserve a quiet, premium, cinematic artist website that feels editorial rather than app-like. The design direction is not generic music-tech UI. It should feel like a limited-edition vinyl sleeve, mood journal, or private archive.

## Non-Negotiable Design Direction

The original design system name was `Nocturnal Journal`. That source file was removed during repo cleanup, so this document now preserves the important rules.

Brand personality:

- Poised
- Soulful
- Intentionally quiet
- Poetic realism over digital noise
- Hybrid of tactile minimalism and nocturnal cinematic

Visual rules:

- Use sharp corners only
- Avoid rounded corners
- Avoid glossy or startup-style UI
- Favor strong editorial spacing and asymmetry
- Use borders and tonal layering instead of heavy digital shadows
- Gold is an accent, not a dominant fill color
- Deep navy is for immersive mood blocks
- The background should feel like paper, not flat white

## Core Palette

These values were explicitly defined in the original handoff and should be treated as canonical unless the user changes direction.

- Canvas / paper: `#F5E9D8`
- Ink / charcoal: `#1C1C1C`
- Shadows / navy: `#1F2A44`
- Glimmer / gold: `#C2A15A`
- Paper border: `#E8DCC8`

Important note:

- `index.html` contains a larger Tailwind color map with some values inherited from an earlier design export.
- If there is ever a conflict between a generic token and the artist brief, prefer the artist brief values above.

## Typography

- Headings: `Noto Serif`
- Body and UI: `Inter`

Functional roles from the original system:

- Display large: artist name / major hero heading
- Headline H1: section titles
- Headline H2: supporting serif text
- Body main: paragraph copy
- Body caps: all-caps Inter for nav, buttons, labels
- Label small: micro text such as track numbers and timestamps

## Shape and Depth

- Sharp 0px corners are the rule
- Use `stack-border` style borders for paper-stack framing
- Use `paper-texture` on the page background
- Use `vignette` and `hero-overlay` for cinematic image treatment
- Prefer tonal contrast over box-shadow

## Current Site Architecture

All site code lives in `index.html`.

Major sections:

1. Fixed top navigation
2. Mobile full-screen navigation overlay
3. Hero section
4. Releases section
5. Story section
6. Mood gallery
7. Footer / contact section

## Content and Interaction Snapshot

Navigation:

- Desktop links: `Music`, `Story`, `Gallery`, `Contact`
- Mobile menu opens from hamburger button
- Mobile menu closes on X click, nav link click, and `Escape`

Hero:

- Local hero image source: `1.webp`
- Main title: `AJDOMINIC`
- Subtitle: `Silence carries weight`
- CTA 1 links to `#releases`
- CTA 2 links to `#story`

Releases:

- The featured release card is visual only
- Audio controls are decorative right now
- Do not wire real playback unless the user asks for it and provides audio assets
- Current lead track title: `Check on Me`
- Current track list:
  - `01 Saranbara — 3:03`
  - `02 Bash — 3:47`
  - `03 Straight — 3:35`

Story:

- Bio direction centers Nigeria, pressure, introspection, Afrobeat, and ancestral drums
- Tone must remain restrained and cinematic

Gallery:

- Uses an asymmetric grid
- Hover treatment is subtle zoom plus dark overlay
- Images are rectangular and sharp-edged

Footer / Contact:

- This is the contact destination for nav anchors
- All public social handles are `@iamajdominic`

## Social Links

Current live link pattern:

- Instagram: `https://www.instagram.com/iamajdominic`
- TikTok: `https://www.tiktok.com/@iamajdominic`
- Threads: `https://www.threads.com/@iamajdominic`
- Facebook: `https://www.facebook.com/iamajdominic`
- X: `https://x.com/iamajdominic`
- YouTube: `https://www.youtube.com/@iamajdominic`

If a future agent adds a new platform, default to the same `iamajdominic` handle unless the user says otherwise.

## Repo Rules

- Keep this as a static site
- Do not introduce a build step unless the user explicitly requests a stack change
- Do not add Node.js, bundlers, or frameworks by default
- Keep the main entry file as `index.html`
- Preserve `.nojekyll` for GitHub Pages
- Avoid deleting `1.webp` unless the hero image is replaced in `index.html`

## Deployment Context

This repo was cleaned into a GitHub Pages-friendly state.

Expected deployable files:

- `index.html`
- `1.webp`
- `.nojekyll`

Documentation files like this one do not affect the deployed page.

## Known Implementation Notes

- Tailwind is configured inline in `index.html`
- There is inline custom CSS near the top of the file
- The mobile navigation logic is an IIFE at the bottom of the file
- Some token names in Tailwind reflect an older export naming scheme
- A few values in the current HTML may not perfectly match the sharper design brief; preserve the brief if refining the page later

## What A Future Agent Should Optimize For

- Respect the current mood before adding anything new
- Preserve sparse, cinematic pacing
- Keep interactions minimal and intentional
- Avoid turning the site into a busy streaming-platform clone
- When making additions, reuse the established palette, serif/sans hierarchy, and paper/nocturnal contrast

