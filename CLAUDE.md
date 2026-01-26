# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build and Development Commands

```bash
npm install      # Install dependencies
npm run dev      # Start development server (Vite)
npm run build    # Build for production (outputs to docs/)
npm run lint     # Run ESLint
npm run preview  # Preview production build
```

## Architecture

This is a React 19 application built with Vite, used as a learning project for the LinkedIn Learning course "Claude Code 4: Agentic Coding for Professional Developers."

**Tech Stack:**
- React 19 with the experimental React Compiler (babel-plugin-react-compiler)
- Vite 6 for bundling
- Pico CSS for styling

**Application Structure:**
- `App.jsx` - Main component that manages cast data and modal state, fetches from `cast.json`
- `components/Nav.jsx` - Navigation with cast member search
- `components/ListCast.jsx` - Grid display of cast members
- `components/Modals.jsx` - Modal for viewing cast member details
- `components/ToggleTheme.jsx` - Dark/light theme switcher

**Data Flow:**
- Cast data is fetched from `/cast.json` (or `docs/cast.json` in production)
- Parent `App` component holds state for cast list and selected member
- Child components receive data and callbacks via props

**Build Output:**
- Production builds go to `docs/` directory (configured in `vite.config.js`)
- Uses relative base path (`./`) for GitHub Pages compatibility
