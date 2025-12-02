# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Static frontend website built with Vite and Tailwind CSS v4. An interactive guide about AI agent interaction patterns - single-page application with no JavaScript interactivity beyond Vite's dev tooling.

## Commands

```bash
pnpm run dev      # Start dev server (auto-opens browser)
pnpm run build    # Production build to dist/
pnpm run preview  # Preview production build
```

## Architecture

- `index.html` - Main single-page application with all content
- `src/style.css` - Tailwind imports + custom theme variables (`@theme` block)
- `src/main.js` - Entry point (only imports CSS)
- `public/` - Static images referenced with `/` paths

## Tailwind v4 Theming

Custom design tokens defined in `src/style.css`:
```css
@theme {
  --color-cream: #fceed5;
  --color-dark-blue: #152e47;
  --color-accent-blue: #73aaca;
}
```

Use these in Tailwind classes: `bg-cream`, `text-dark-blue`, `border-accent-blue`
