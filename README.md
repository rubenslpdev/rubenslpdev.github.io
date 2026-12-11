# Rubens LP — Portfolio & Project Hub

My personal website: a single-page hub for my work as a **designer and web developer**, bringing together selected projects, a short bio and contact links.

**Live:** [www.rubenslp.com.br](https://www.rubenslp.com.br)

---

## About

I'm a freelance designer & web developer from São Paulo, Brazil. With over two decades between art, design and technology, I build functional websites and interfaces where typography, visual rhythm and microinteractions work in balance.

I started on the web in the late 90s, creating FluxusCentral while studying Industrial Design at Mackenzie University. The following years working as an illustrator and designer refined my eye for composition, detail and visual storytelling. Today I combine that aesthetic background with full-stack development to create custom digital experiences that are lightweight and attentive to the smallest details.

Over my career I've collaborated with brands such as **Adidas, Nike, Absolut Vodka, Coca-Cola, Microsoft, MTV, Rede Globo, Ed. Abril, Sony Ericsson and Veuve Clicquot**.

**Expertise:** Web Design · Development · Branding · React · TypeScript · Python · Figma · UX/UI · Illustration

---

## Featured projects

The gallery currently showcases ten projects, in this order:

| # | Project | Link |
|---|---------|------|
| 1 | **Notes App** — minimalist notepad for daily use, with tags and pinned notes | [GitHub](https://github.com/rubenslpdev/note-app) |
| 2 | **Mostro — usability testing** — P2P Bitcoin exchange (Lightning + Nostr) tested at Bitcoin++ | [Details](https://www.rubenslp.com.br/mostro) |
| 3 | **Bitcoin UX Bootcamp** — usability tests and benchmarks on Bitcoin apps | [Details](https://www.bitcoinuxbootcamp.xyz/) |
| 4 | **Read the Holy Bible** — personal project built to learn APIs and sharpen my JavaScript | [Visit](https://www.leiaabibliasagrada.com.br/) |
| 5 | **Branding** — logos and visual identities backed by an Industrial Design background | [Other works](https://www.rubenslp.com.br/illustration/portfolio.html) |
| 6 | **Satoshi Needs You Contest** — second place at the 2025 Bitcoin privacy design contest | [BTC Design](https://bitcoin.design/) |
| 7 | **Ubuntu Wallpaper Competition 26.04** — selected wallpaper for Ubuntu 26.04 | [Ubuntu](https://ubuntu.com/) |
| 8 | **Illustrations** — freelance illustration work since 2005 | [Portfolio](https://www.rubenslp.com.br/illustration) |
| 9 | **Front-End dev portfolio** — 18+ years building responsive interfaces | [Portfolio](https://www.rubenslp.com.br/frontend) |
| 10 | **GitHub** — Python and shell tools for my Linux workflow | [GitHub](https://github.com/rubenslpdev) |

---

## How the site works

This is a lightweight static website — **HTML5, CSS3 and vanilla JavaScript**, no frameworks and no build step.

- `index.html` — Portuguese version (served at the domain root)
- `index-eng.html` — English version
- `styles.css` — design tokens (`:root`), layout, animations and media queries
- `app.js` — all interactions
- `imgs/` — images, icons, favicons and project screenshots
- `CNAME` — custom domain configuration for GitHub Pages

### Language detection

`index.html` checks the browser language on load and redirects visitors to the matching version — `index.html` for Portuguese, `index-eng.html` for everything else. Both pages share the same markup, styles and scripts; only the copy differs.

### Features

- **Scroll-driven background** — the page background switches between blue, yellow and green as each section becomes active.
- **Animated section titles** — hand-drawn SVG titles are "drawn" through a stroke animation, triggered by an `IntersectionObserver`.
- **Reveal-on-scroll cards** — project cards fade/slide in as they enter the viewport. Without JavaScript or with `prefers-reduced-motion`, cards stay visible.
- **Continuous project gallery** — all projects are rendered in one gallery and revealed as you scroll; there is no "load more" button.
- **Per-project image sliders** — arrow controls are shown only for projects with more than one image.
- **Zoom modal** — click (or press Enter/Space on) any image to open it full screen; navigate with the modal arrows and close with `Esc`.
- **Expandable bio** — the "Read full bio" accordion reveals the long version of the introduction.
- **Floating contact button** — follows the scroll on every section and hides itself over the contact section.
- **Rotating contact words** — a CSS-only word rotator ("Hey :)", "Design engineer", "Freelancer", …).
- **Responsive typography and layout** — `clamp()` sizing, flexible grids and breakpoints down to small phones.
- **Accessibility** — semantic sections, image `alt` text, keyboard-operable gallery/modal, reduced-motion support.

Google Analytics (gtag.js) is loaded from both pages for traffic measurement.

---

## Contact

- **Email:** [info@rubenslp.com.br](mailto:info@rubenslp.com.br)
- **LinkedIn:** [linkedin.com/in/rubenslp](https://www.linkedin.com/in/rubenslp)
- **GitHub:** [github.com/rubenslpdev](https://github.com/rubenslpdev)
- **Instagram:** [@rubenslp](https://www.instagram.com/rubenslp)
- **X / Twitter:** [@rubenslp](https://www.twitter.com/rubenslp)

Thanks for stopping by!
