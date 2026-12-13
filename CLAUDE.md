# portfolio

Osebna predstavitvena stran: ena stran (`src/views/Home.vue`) iz komponent `HeroSection`,
`AboutMe`, `SkillSliders`, `Projects`, `Contact`, `NavBar`, `Footer`. Vue 3 + Vite + Tailwind,
animacije z GSAP, `@vueuse/core`, `vue-router`. Brez Supabase.

## Ukazi

- `npm run dev`: Vite na portu **5173** (`strictPort`).
- `npm run build`, `npm run preview`.
- `npm run deploy`: objavi `dist` na GitHub Pages (`gh-pages -d dist`). Najprej `npm run build`.
- Skripti `ngrok` in `start` uporabljata star, fiksen ngrok naslov; verjetno ne delata več.

## Opombe

- `base` v `vite.config.js` je v produkciji `/portfolio/`, v razvoju `/`. Poti do slik in
  povezave piši tako, da delujejo v obeh.
- Pisava Satoshi je lokalno v `src/assets/fonts/satoshi/`.
- `README.md` je še privzeta predloga Vite in ne opisuje projekta.
