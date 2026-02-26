# juanlacroix.com - Personal Website

## Project Overview
Personal website for Juan Lacroix. Multi-purpose site, starting with a birthday invitation feature.

## Tech Stack
- **Framework:** Next.js 15 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS v4
- **Deployment:** Vercel
- **Domain:** juanlacroix.com (GoDaddy → Vercel)

## Project Structure
```
src/
├── app/
│   ├── layout.tsx       ← Root layout
│   ├── page.tsx         ← Homepage
│   └── globals.css      ← Global styles
└── ...
```

## Development
- `npm run dev` — Start dev server (Turbopack)
- `npm run build` — Production build
- `npm run lint` — Run ESLint

## Design Principles
- Mobile-first responsive design
- Clean, modern aesthetic
- Fast loading (optimize images, minimize JS)
- Accessible (semantic HTML, proper contrast)

## Git Workflow
- Main branch: `main`
- Feature branches: `feature/<name>`
- Always commit working code
