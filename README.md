# Miranda Editorial Portfolio Concept

An interactive editorial portfolio webpage inspired by Niccolo Miranda's award-winning brutalist newspaper layout, combining custom display typography, Locomotive Scroll smooth scrolling, GSAP entrance choreography, and interactive stacked testimonial cards.

- **Live Deployment**: [https://itsdewendra.github.io/Miranda/](https://itsdewendra.github.io/Miranda/)
- **Repository**: [https://github.com/itsdewendra/Miranda](https://github.com/itsdewendra/Miranda)

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Local Preview](#local-preview)

## Overview

Miranda is a static multi-section editorial showcase styled with warm parchment `#C8C0B6` and charcoal `#1C1C1A` newspaper blocks, custom `@font-face` typefaces (`Canopee`, `DomaineDispCondMedium`, `EditorialNew-Light`), and relative `./Assets/` paths so every image, vector graphic, and font resolves cleanly under subpath deployments such as GitHub Pages (`/Miranda/`).

## Features

- **GSAP Page Entrance Choreography**: Initial viewport scale, vertical reveal, and 360-degree editorial rotation sequence orchestrated via `gsap.timeline()` in `script.js`.
- **Smooth Vertical Scrolling**: Integrated with Locomotive Scroll (`v3.5.4`) wrapping `.main`.
- **Interactive Stacked Testimonial Cards**: Four overlapping dashed-border cards (`.card-1` through `.card-4`) that dynamically fan apart on hover via `mouseenter` and `mouseleave` transforms.
- **Kinetic Marquee Banner**: Continuous horizontal scrolling callout (`Let's create something together EMAIL ME`) that pauses on hover.

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| Markup | HTML5 (`index.html`) |
| Styling | Vanilla CSS3 (`style.css`, custom `@font-face` typography, CSS keyframe marquee) |
| Animation and Scrolling | GSAP (`v3.12.2`), Locomotive Scroll (`v3.5.4`), Vanilla JavaScript (`script.js`) |
| Icons | Google Material Symbols Outlined |

## Project Structure

```text
Miranda/
|-- index.html          # Editorial layout and section markup
|-- style.css           # Custom @font-face declarations, grid/flex layout, card & marquee styles
|-- script.js           # Locomotive Scroll init, GSAP intro timeline, card hover transforms
`-- Assets/             # Local .ttf fonts, SVG headers/arrows, PNG stamp, and JPEG/WebP imagery
```

## Local Preview

```bash
git clone https://github.com/itsdewendra/Miranda.git
cd Miranda
npx serve .
```
