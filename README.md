# MERN Projects

The portfolio index for **M Abdullah** (Abudora). A single, dependency-free
`index.html` that catalogues nine full-stack applications, each one deployed
and running in production.

[![Live site](https://img.shields.io/badge/live-abudora--mern.netlify.app-1fa860?style=flat-square)](https://abudora-mern.netlify.app/)
[![License: MIT](https://img.shields.io/badge/license-MIT-1533ff.svg?style=flat-square)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-e34f26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572b6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![Vanilla JS](https://img.shields.io/badge/JavaScript-vanilla-f7df1e?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![No build step](https://img.shields.io/badge/build-none-6f6b62?style=flat-square)](#how-it-is-built)
[![Deployed on Netlify](https://img.shields.io/badge/deployed-Netlify-00c7b7?style=flat-square&logo=netlify&logoColor=white)](https://www.netlify.com)

**Live:** [abudora-mern.netlify.app](https://abudora-mern.netlify.app/)

`portfolio` `mern` `full-stack` `react` `nextjs` `typescript` `mongodb` `postgresql` `prisma` `no-build` `static-site`

---

## About

I'm a full-stack developer working mostly in the MERN stack and Next.js. I like
taking an idea all the way to production: real auth, real databases, real
payments, deployed and clickable. This site is the index of everything I have
shipped so far, each project with its own visual identity and its own hard
problem, from local-first encryption to background sync engines and payment
webhooks.

- **Email:** m.abdullah21306@gmail.com
- **LinkedIn:** [m-abdullah-94367b3a1](https://www.linkedin.com/in/m-abdullah-94367b3a1/)
- **GitHub:** [github.com/Abudora-0](https://github.com/Abudora-0)

---

## Projects

| # | Project | What it does | Stack | Live | Code |
|---|---------|--------------|-------|------|------|
| 01 | **Nebula** | Local-first password vault with a generator, strength meter, one-click copy and encrypted export. Zero backend. | React, Vite, Tailwind, Web Crypto | [Visit](https://nebuula.vercel.app/) | [Repo](https://github.com/Abudora-0/Nebula) |
| 02 | **iDO** | Priority-based todo app with live stats and filter tabs in a paper-planner interface. | React, Vite, Tailwind | [Visit](https://ido-it.vercel.app/) | [Repo](https://github.com/Abudora-0/iDO) |
| 03 | **DeLinks** | URL shortener with custom aliases and no signup. Short links resolve on whatever domain serves them. | Next.js, MongoDB | [Visit](https://delink.netlify.app/) | [Repo](https://github.com/Abudora-0/DeLinks) |
| 04 | **LinkTree Clone** | Link-in-bio platform. Claim a handle, add links, get a public profile with an image cropper and live preview. | Next.js, Prisma, Postgres, Supabase | [Visit](https://linkedtreee.netlify.app/) | [Repo](https://github.com/Abudora-0/Linktree-Clone) |
| 05 | **Get Me A Chai** | Patreon-style creator support platform. GitHub and Google OAuth, creator pages, a confirmation dashboard. | Next.js, NextAuth, Prisma, Postgres | [Visit](https://get-me-a-chaii.netlify.app/) | [Repo](https://github.com/Abudora-0/Patreon-Clone) |
| 06 | **Aetheria** | Social media scheduling and analytics suite. Cron worker, OAuth token refresh, aggregation-driven insights, Stripe billing. | Next.js, TypeScript, MongoDB, Stripe | [Visit](https://aetheriia.vercel.app) | [Repo](https://github.com/Abudora-0/Aetheria) |
| 07 | **Cadence** | Focus-first typing trainer that treats speed as rhythm. Live waveform, metronome, ghost of your best run. | Next.js, TypeScript, Tailwind, Web Audio | [Visit](https://cadencce.vercel.app) | [Repo](https://github.com/Abudora-0/Cadence) |
| 08 | **Kanzen** | Unified media tracker. Folds AniList, MyAnimeList, Kitsu and TMDB into one library with background sync queues. | React, Express, MongoDB, Redis, BullMQ | [Visit](https://kanzenn.vercel.app) | [Repo](https://github.com/Abudora-0/Kanzen) |
| 09 | **Deez Nutz** | Neo-brutalist arcade for original meme and gif art, rendered on the fly as SVG. No login walls, no tracking. | Next.js, TypeScript, Tailwind, Motion | [Visit](https://deez-nutzz.vercel.app) | [Repo](https://github.com/Abudora-0/Deez-Nutz) |

---

## Tech across the work

| Area | Tools |
|------|-------|
| Languages | JavaScript, TypeScript, HTML, CSS, SQL |
| Frontend | React, Next.js, Tailwind CSS, Vite, Framer Motion, Web Audio API |
| Backend | Node.js, Express, Next.js API Routes, NextAuth, OAuth 2.0, REST, BullMQ, webhooks |
| Data | MongoDB, PostgreSQL, Prisma, Redis, Supabase, aggregation pipelines |
| Platform | Git, GitHub Actions, Vercel, Netlify, Stripe, Razorpay |

---

## How it is built

The portfolio itself is deliberately simple:

- One `index.html`, no framework, no bundler, no dependencies.
- Fonts from Google Fonts, project thumbnails from an on-demand screenshot
  service with a themed CSS fallback if a shot fails to load.
- Light and dark themes, driven by `prefers-color-scheme` and a manual toggle
  saved to `localStorage`.
- Progressive enhancement: reveal-on-scroll, a tech filter, count-up stats and
  the animated wordmark all degrade to plain readable content with scripting off.

### Run locally

```bash
# any static server works
npx serve .
# or
python -m http.server 8000
```

Then open `http://localhost:8000`.

### Deploy

Push to `main`. Netlify serves the repo root as a static site at
[abudora-mern.netlify.app](https://abudora-mern.netlify.app/); there is no build
command.

---

## License

Released under the [MIT License](LICENSE).

## Author

**M Abdullah** (Abudora)
[github.com/Abudora-0](https://github.com/Abudora-0) &middot; [LinkedIn](https://www.linkedin.com/in/m-abdullah-94367b3a1/) &middot; m.abdullah21306@gmail.com
