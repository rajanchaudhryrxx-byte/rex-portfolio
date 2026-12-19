# REX Portfolio

A premium cybersecurity-student portfolio: glassmorphism, neon purple/cyan lighting, an animated
gradient backdrop, a real Three.js hero, and an interactive terminal that actually runs commands.

**Stack:** React 18 · Vite 5 · Tailwind CSS 3 · Framer Motion · Lucide Icons · Three.js

![Hero](screenshots/01-hero-desktop.png)

---

## Run it

```bash
npm install
npm run dev        # http://127.0.0.1:5173
npm run build      # production bundle → dist/
npm run preview    # serve the build on http://127.0.0.1:4173
npm run single     # single-file build → rex-portfolio-standalone.html
```

`npm run dev` binds to **127.0.0.1:5173** on purpose: it is a local preview, not a public site.

## Test it

```bash
node tools/test-portfolio.js                      # 26 checks against the dev server + screenshots
node tools/test-standalone.js                     # 8 checks against the standalone file
node tools/test-portfolio.js http://127.0.0.1:4173/   # same suite against the production build
```

Both harnesses need `puppeteer-core` and a Chromium binary (`PUPPETEER_EXECUTABLE_PATH`).

---

## Make it yours — one file

Everything you need to edit lives in **`src/data/portfolio.js`**:

| Export | What it controls |
|---|---|
| `profile` | brand, name, role, headline, tagline, location, email, resume link, bio paragraphs |
| `stats` | the four hero counters (currently `00` placeholders) |
| `cyberSkills` | six security skills, blurbs, tool tags and self-assessed levels |
| `techSkills` | languages / platforms / tooling with levels, grouped by category |
| `projects` | four template project cards (title, tag, summary, stack, links) |
| `certifications` | three **empty placeholders** — add only qualifications you actually hold |
| `socials` | GitHub, LinkedIn, X, TryHackMe, HackTheBox, email |
| `navLinks` | section navigation |
| `terminalIntro` | the lines typed in the hero terminal |

No personal claim is hard-coded anywhere else. The site ships with placeholders and an explicit
integrity note so it cannot accidentally present invented credentials.

---

## Sections

1. **Hero** — REX wordmark, availability chip, animated terminal intro, 3D icosahedron (lazy-loaded).
2. **About** — bio paragraphs plus a glass "dossier" card.
3. **Cybersecurity skills** — six cards with animated level bars and tool chips.
4. **Technical skills** — grouped stack with the same self-assessed bars.
5. **Projects** — four template cards, each clearly marked `template`.
6. **Certifications** — placeholder slots only, plus an integrity note.
7. **Interactive terminal** — `help`, `whoami`, `about`, `skills`, `tech`, `projects`, `certs`,
   `contact`, `socials`, `ls`, `cat <file>`, `neofetch`, `banner`, `date`, `clear`, `sudo`, plus
   arrow-key history and `Ctrl+L`.
8. **Contact** — copy-to-clipboard email, six social links, and a form that composes a `mailto:`
   message (no backend).
9. **Footer** — build stamp with version and timestamp.

---

## Design system

- **Glass:** `.glass` = translucent white gradient + `backdrop-blur-xl` + 1px hairline + inner
  highlight. `.glass-hover` adds a purple rim and lift.
- **Neon:** purple `#a855f7` → cyan `#22d3ee` gradients for text, bars, buttons and focus rings.
- **Backdrop:** three drifting blurred orbs plus a masked grid overlay, both `pointer-events: none`.
- **Cursor:** desktop only (`.cursor-dot` + lagging `.cursor-ring`), skipped for coarse pointers and
  for `prefers-reduced-motion`.
- **Motion:** Framer Motion reveals on scroll (`Reveal`), CSS keyframes for the backdrop, and a
  global `prefers-reduced-motion` override that disables animation.

## Performance

- Three.js is code-split (`React.lazy`), so first paint does not wait for it; the dev bundle splits
  into a 316 kB app chunk and a 474 kB scene chunk.
- The scene caps `devicePixelRatio` at 2, pauses when scrolled out of view (IntersectionObserver),
  and disposes geometry/materials on unmount.
- Particle sprites use a generated canvas texture so they never render as squares.

## Accessibility

- Skip link, semantic sections, `aria-label` on every icon-only control.
- Focus-visible outlines in cyan, 3px offset.
- Tap targets are at least 28×28 px on mobile (verified by the test harness).
- Colour contrast is tuned for the dark surface; body text sits at `white/60`–`white/80`.

## Deploying

`npm run build` emits a static `dist/` folder — host it anywhere that serves files (Netlify, Vercel,
Cloudflare Pages, GitHub Pages, nginx). No server code, no environment variables, no secrets.
`rex-portfolio-standalone.html` is a single 800 KB file you can email or open from disk.

## Notes and limits

- The contact form is client-side only; it opens the visitor's mail client.
- Fonts load from Google Fonts when online and fall back to a system stack offline.
- The Three.js scene needs WebGL; without it the hero keeps its CSS glow and stays usable.
