# Volum Splash

One-screen splash site built with **Astro + Tailwind CSS v4 + Lenis**, based on the
same engine as the `plusthreeeightzero` project. The `volum` repo/folder is
reserved for the future full website.

## Commands

```bash
npm install       # install dependencies
npm run dev       # dev server
npm run build     # production build → dist/
npm run preview   # preview production build
```

Dev server in background: `astro dev --background` (manage with
`astro dev stop`, `astro dev status`, `astro dev logs`).

## Notes

- Served from the `/volum.splash/` subpath (`base` in `astro.config.mjs`) — https://coolin.cc/volum.splash/
- English only
- Auto-deploy to GitHub Pages on push to `main` (`.github/workflows/deploy.yml`)
- See `AGENTS.md` for full development rules
