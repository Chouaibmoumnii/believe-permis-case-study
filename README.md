<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Believe Permis — a fast, accessible website for a driving school near Paris" src="assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://believe-permis-website-85a12a.netlify.app"><b>Preview deployment</b></a> ·
  <a href="#the-brief">Brief</a> ·
  <a href="#results">Results</a> ·
  <a href="#how-it-is-built">How it is built</a> ·
  <a href="#testing">Testing</a> ·
  <a href="#stack">Stack</a>
</p>

> [!NOTE]
> This is a case study of a website built for a driving school in Poissy, France. The source code is private.

## The brief

Replace the school's dated site with one that explains the offers clearly, shows prices people can trust, and turns visits into enrolment requests — on a phone first. The owner had to be able to change prices and texts without a developer, and the site had to be cheap to host.

<img alt="Believe Permis home page on desktop: hero, the three main offers with prices, and the enquiry form" src="assets/desktop.png" width="100%">

<img alt="Believe Permis on mobile: home, training page and key figures" src="assets/mobile.png" width="100%">

## Results

Lighthouse, measured on the production build:

| Page | Device | Performance | Accessibility | Best practices | SEO |
|---|---|---:|---:|---:|---:|
| Home | Desktop | 100 | 100 | 100 | 100 |
| Pricing | Desktop | 100 | 100 | 100 | 100 |
| Enrolment | Desktop | 100 | 100 | 100 | 100 |
| Pricing | Mobile | 98 | 100 | 100 | 100 |
| Enrolment | Mobile | 95 | 100 | 100 | 100 |
| Home | Mobile | 71 | 100 | 100 | 100 |

The mobile home page carries the heaviest hero visuals; it is the next performance target.

## How it is built

- **Static by design.** Next.js App Router with a full static export: no server to run or patch, served from a CDN (Netlify) with redirects and security headers defined in code.
- **Content as configuration.** Contact details, opening hours, prices, training texts, FAQ and articles live in typed modules (`config/` and `content/`), so a price change is a one-line edit — and a test fails if two pages disagree on a price.
- **Privacy-friendly forms.** The enquiry form has no backend: it prepares a WhatsApp or e-mail message that the visitor sends themselves. Nothing is stored by the site.
- **Pixel-faithful layout.** The home page is laid out against the approved mock-up with a scale unit derived from the design, from 1024 px up, and stacks cleanly below.
- **SEO groundwork.** Metadata, Open Graph, JSON-LD, sitemap and robots generated from the same configuration; dedicated pages per training and per location.

```mermaid
flowchart LR
  CFG["config/ · content/<br/>prices · texts · FAQ · articles"] --> PAGES["App Router pages<br/>React Server Components"]
  PAGES --> BUILD["next build<br/>static export"]
  BUILD --> CDN["Netlify CDN<br/>headers · redirects"]
  T["Playwright + axe<br/>visual regression"] -. checks .-> BUILD
  L["Lighthouse script"] -. measures .-> CDN
```

## Testing

- **20 Playwright tests**: navigation, forms, price consistency across pages, accessibility with axe, and a visual-regression snapshot of the home page.
- **Lighthouse** runs from a script against the built site; the reports are versioned with the code.
- `tsc` in strict mode and ESLint on every change.

## Stack

| | |
|---|---|
| Framework | Next.js 15 (App Router, static export), React 19, TypeScript (strict) |
| Styling and motion | Tailwind CSS 4, design tokens in CSS, Motion, Three.js for the 3D car visuals |
| Forms | React Hook Form, Zod |
| Quality | Playwright, @axe-core/playwright, Lighthouse, ESLint |
| Hosting | Netlify |

---

<sub>Designed and built by <a href="https://github.com/Chouaibmoumnii">Chouaib Moumni</a>.</sub>
