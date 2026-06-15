# MockdrinksWeb

A modern, animated web experience built with React and GSAP, focused on smooth interactions, rich motion, and a clean UI.

## The Problem

Marketing pages for products (here, a cocktail/drinks brand) live or die on how they feel to scroll through. This project explores advanced GSAP animation techniques — scroll-triggered reveals, split-text effects, and section transitions — on a single-page product showcase, while keeping performance and structure in mind.

## Demo

Live: https://mockdrinks-web.vercel.app

## Tech Stack

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-88CE02?logo=greensock&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)

- React 19 + Vite
- GSAP with `ScrollTrigger` and `SplitText` plugins (via `@gsap/react`)
- Tailwind CSS 4
- `react-responsive` for responsive behavior

## Architecture

- `src/App.jsx` — registers GSAP's `ScrollTrigger`/`SplitText` plugins and composes the page sections
- `src/components/` — one component per page section: `Navbar`, `Hero`, `Cocktails`, `About`, `Art`, `Menu`, `Contact`
- `constants/index.js` — static content (nav links, cocktail list data, etc.) consumed by the components
- `public/images`, `public/videos`, `public/fonts` — media assets used throughout the scroll-driven animations

## Features

- Scroll-triggered section animations (GSAP `ScrollTrigger`)
- Animated text reveals (GSAP `SplitText`)
- Responsive layout via `react-responsive`
- Sections: Hero, Cocktails menu, About, Art/gallery, Menu, Contact

## Local Setup

```bash
git clone https://github.com/Vedantd2003/MockdrinksWeb.git
cd MockdrinksWeb
npm install
npm run dev
```

Other scripts:
- `npm run build` — production build
- `npm run preview` — preview the production build
- `npm run lint` — run ESLint

## What I Learned

- Combining `ScrollTrigger` with `SplitText` for staggered text reveals required careful sequencing so animations don't fire before content is laid out.
- Splitting a single long landing page into per-section components made it much easier to scope and debug GSAP timelines independently.
- Tailwind 4's Vite plugin (`@tailwindcss/vite`) simplifies the build setup compared to the older PostCSS-config approach.
