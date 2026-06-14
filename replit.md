# Badra Tech Portfolio

A full-featured, cinematic professional portfolio for Mohamed Badra — Lead Full-Stack Developer. Built with dark indigo glassmorphism, animated particle network, and 18 interactive features.

## Run & Operate

- `pnpm --filter @workspace/portfolio run dev` — run the portfolio frontend (preview at `/`)
- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite + Tailwind CSS + Framer Motion
- Animations: Canvas 2D particle network (WebGL-free), react-type-animation, react-countup
- 3D Tilt: react-parallax-tilt
- PDF: jspdf
- Confetti: canvas-confetti
- API: Express 5
- DB: PostgreSQL + Drizzle ORM (not used yet — portfolio is static)

## Where things live

- `artifacts/portfolio/src/pages/Home.tsx` — main page, renders all 9 sections
- `artifacts/portfolio/src/components/sections/` — all section components (Hero, About, Skills, Projects, etc.)
- `artifacts/portfolio/src/components/GlobalFeatures.tsx` — cursor, command palette, chatbot, loading screen, scroll bar
- `artifacts/portfolio/src/components/layout/Navbar.tsx` — fixed nav
- `artifacts/portfolio/src/data/portfolio.ts` — all portfolio data (projects, skills, testimonials, case studies)
- `artifacts/portfolio/src/hooks/use-mobile.tsx` — exports both `useIsMobile` and `useMobile` (alias)

## Architecture decisions

- Canvas 2D particle network instead of Three.js — WebGL is not available in Replit's preview sandbox; the canvas-based particle system delivers the same visual effect with zero dependencies.
- Static-only portfolio — no backend routes needed; all data is in `portfolio.ts`.
- Always-dark — no light mode toggle; `dark` class applied to `<html>` on mount.

## Product

Mohamed Badra's professional portfolio with 18 interactive features:
1. Canvas particle network background (Hero)
2. Live Status Board (Hero)
3. Animated type-cycling title
4. CountUp stats on scroll
5. Parallax tilt on project cards
6. Case Study popups (full-screen modal per project)
7. Interactive Skill Matrix with progress bars + hover tooltips
8. Animated experience timeline
9. Testimonials carousel
10. Pricing Calculator (real-time estimate)
11. Contact form with Confetti on submit
12. AI Chatbot (keyword-matching, bottom-right)
13. Command Palette (Ctrl/Cmd+K)
14. Keyboard shortcuts (P, C, H, A, S, E, T)
15. Custom magnetic cursor (desktop only)
16. Scroll progress bar (fixed top)
17. Loading splash screen (1.5s)
18. PDF Resume download (jspdf)

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- WebGL is unavailable in Replit's preview sandbox — always use Canvas 2D or CSS for animations instead of Three.js/WebGL.
- `use-mobile.tsx` exports `useIsMobile` (original) and `useMobile` (alias) — use either.
- Loading screen is 1.5s intentional delay — screenshot tools will always capture it on page load.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
