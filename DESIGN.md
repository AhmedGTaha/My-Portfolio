# Design guide

This file describes the design choices behind this portfolio and the rules for changing it. If you are an AI assistant or a new contributor, read it before editing anything, and keep it accurate when you change something it describes.

## What the site is for

This is the portfolio of a software engineering graduate who works across the full stack. It is aimed at recruiters and engineering leads. They should see within seconds that he ships real, production software: an AI recruitment SaaS that a company bought and uses, and a production feature for ILUMIS at the Bahrain Paralympic Committee.

The tone is calm, precise and editorial: an engineer's portfolio, not a marketing page. When in doubt, choose restraint.

**Avoid generic AI styling.** That means no purple or blue gradients, no glowing blobs, no emoji bullets, no stock "hero illustration", no buzzword copy and no card shadows on everything. Every decoration should do a job.

## Architecture

- **One file.** `index.html` holds all the markup, CSS (inline `<style>`) and JavaScript (inline `<script>`, plain JS). There is no build step, framework or package manager. Keep it that way.
- **Hosting.** The site is served by GitHub Pages from `main`, at https://ahmedgtaha.github.io/My-Portfolio/.
- **Test.** Run `node tests/portfolio-ilumis.test.mjs` after every change. It must print nothing and exit 0.
  - It checks specific strings, including ILUMIS content, gallery keys, the Alexandria font import, the Arabic line-height rule and the ILUMIS images. Don't rename those classes, keys or paths without updating the test.
- **Private files.** `Source/` (the CV) and `mobile so/` (a mobile design reference) are git-ignored and must never be committed.

## Colour

All colour comes from the CSS custom properties at the top of the `<style>` block. Never hard-code a colour in a component. The only exceptions are third-party logos (for example NVIDIA green) and the white backing tile behind organisation logos.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` | `#f6f7f8` | `#0a0b0d` | Page background |
| `--surface` | `#ffffff` | `#111316` | Cards |
| `--surface-2` | `#eceef1` | `#1a1d21` | Image wells, subtle fills |
| `--ink` | `#0b0d10` | `#f3f5f7` | Headings, primary text |
| `--text` | `#262a30` | `#c8cdd4` | Body text |
| `--muted` | `#5d646e` | `#8a919b` | Secondary text, labels |
| `--line` | `#e1e4e8` | `#22262b` | Borders, separators |
| `--line-strong` | `#bfc5cd` | `#3b4149` | Hover borders, chevrons |
| `--accent` | `#0e7490` | `#22d3ee` | Cyan: links, active states, small highlights |
| `--on-accent` | `#ffffff` | `#03222a` | Text on an accent fill |

- **Neutrals.** They are cool greys on purpose. Don't drift back to warm cream or beige backgrounds or orange accents; they were removed because they looked like Claude's own colour scheme.
- **The accent is a highlight colour.** Use it for the active nav underline, section numbers, hover underlines, the app-icon cursor and focus rings. Don't use it for large fills or whole buttons.
- **Primary buttons use ink.** Solid `--ink` background with `--bg` text.
- **Contrast.** Every text and background pair must pass WCAG AA (4.5:1). Check before introducing a new pair.
- **Themes.** There are three: system, light and dark. `data-theme` on `<html>` is set by `applyTheme()`. Saved preferences live in `localStorage` under `portfolio-theme` and `portfolio-language`.
- **Theme colour.** `theme-color` follows the resolved theme: `#0a0b0d` dark, `#f6f7f8` light. `site.webmanifest` uses `#0a0b0d`.

## Typography

| Role | Font | Notes |
|---|---|---|
| Interface and headings | Geist (400 to 700) | Tight negative tracking on large headings (about -0.02 to -0.04em) |
| Labels, dates, tags, IDs | Geist Mono | Small, uppercase, letter-spaced labels; never body text |
| Arabic | Alexandria (400 to 800) | `html[lang="ar"] body` uses `--font-arabic` with `line-height: 1.75` |

- Fonts load from Google Fonts in one `<link>`. Don't add more families.
- Arabic text gets `letter-spacing: 0` and `text-transform: none` wherever Latin text is tracked or uppercased. Keep those overrides when you add new label styles.

## Layout (desktop and tablet)

- **Container.** `--max-width: 1240px`, horizontal padding `--gutter`.
- **Header.** Sticky, showing the avatar, name, nav links, AR/EN toggle and theme menu. The active link gets a cyan underline through `aria-current`.
- **Hero.** A kicker, a large headline, then a three-column grid: portrait, intro with buttons, and a facts card.
- **Sections.** They are numbered `01` to `07`, in this order: Experience, Projects, Skills, Education, Certifications, Languages, Contact. Section padding is `clamp(50px, 6.3vw, 90px)`. It was deliberately reduced by 30%, so don't add vertical space back.
- **Card grids.** Experience and Projects use `.cards-grid`: two columns of `.card` at every width. Phones use compact two-up tiles; see the Mobile section.
- **Card behaviour.**
  - Collapsed, a card shows only a scannable summary: date or meta, title, a one-line `.card-summary`, a single-line tag row that fades out, and a footer.
  - **"Show details"** (`.expand-toggle`), or clicking anywhere on the card, opens an `.expand` region inline. It animates `grid-template-rows` from `0fr` to `1fr`.
  - `setCardOpen()` manages `is-open`, `aria-expanded`, `inert` and the button label.
  - While a card closes it carries `is-closing`, so its neighbour doesn't stretch mid-animation. Keep this if you touch the grid.
- **Project order.** ILUMIS, Rentivo, Alsaeh, Canvas, Real-Time Forum, Care Center. Care Center is always last. The numbers `01` to `06` follow the order.
- **Organisation marks.** Logos sit in a white `.org-icon` tile with a hairline border and rounded corners. On experience cards the tile sits beside the role, not above it. Language rows have no badges, apart from the small IELTS wordmark beside "English".
- **Galleries.** Projects, the degree, certificates and the IELTS report open in one modal gallery, configured in `projectGalleries`. Any element with `data-gallery="key"` opens it.

## Mobile (768px and below): iOS 26-style app shell

On phones the site behaves like a native iOS 26 app. It keeps the same fonts and colours; only structure and motion change.

- **No desktop header.**
  - A floating glass **tab bar** (`.dock`) at the bottom has four tabs: Work, Projects, Skills, Studies. A sliding "lens" marks the active tab, which scroll-spy sets. The bar shrinks while you scroll down.
  - A round glass **paper-plane button** opens the contact and settings sheet: email, call, GitHub, LinkedIn, theme and language.
- **Collapsing title bar.** `.m-navbar` is a glass bar that fades in at the top once a section's large title scrolls away, and shows that section's name.
- **Large titles.** The short section name (`.section-label`) is the large bold title. The long headline (`.section-title`) is a grey subtitle. Section numbers are hidden.
- **Two-up tiles.** Experience and Projects are both two columns.
  - Tiles show only the essentials: logo or image, title, a clamped summary and a "Show details" pill.
  - Details, tags, links and galleries open in a **bottom sheet** (`openSheet('detail', …)`), never inline.
- **Grouped lists.** Certifications, Languages and Contact are inset grouped lists: 26px corners, no outlines, hairline separators inset from the leading edge, and a `›` chevron on tappable rows.
- **Buttons** are capsules with soft `--chip` fills.
- **Interaction.**
  - Tap feedback: items scale slightly when pressed, and rows highlight.
  - Sheets have a grab handle and can be dragged down to close.
  - The gallery is a bottom sheet with swipe navigation.
- **Glass is only for floating controls.** That means the tab bar, the paper-plane button, the title bar and sheet chrome. Never put glass behind body text. Honour `prefers-reduced-transparency` by switching to `--glass-solid`.
- **Width.** Nothing may scroll sideways at 360 to 430px. Check `document.documentElement.scrollWidth === innerWidth` in English and Arabic.

## Bilingual (English and Arabic)

- **Every visible string is translated.** Each one has a key in both the `en` and `ar` blocks of the `translations` object, and the HTML carries the English default.
- **Translation attributes.**
  - `data-i18n`: replaces the text content.
  - `data-i18n-html`: for strings that contain `<strong>`.
  - `data-i18n-text`: replaces only the first text node, so icons inside survive.
  - `data-i18n-aria-label` and `data-i18n-alt`: translate those attributes.
- **RTL.** Arabic sets `dir="rtl"`. Use logical properties (`margin-inline-start`, `inset-inline`, `padding-inline`), never left or right. Arrows and chevrons that point a direction get the `icon-flip` class or an RTL rotation. Latin technical text (tags, IDs, email) is wrapped in `direction: ltr; unicode-bidi: isolate`.
- **Switching animation.** `switchLanguage()` runs a short blur-and-fade view transition, with a fade fallback, and skips it under `prefers-reduced-motion`.
- **When you add or change copy, update both languages.** Write natural Arabic, not word-for-word translation.

## Writing

- Be short and factual. A card summary is one sentence. A bullet covers one idea and stays under about 20 words.
- Lead with outcomes: shipped, bought, adopted, in production.
- No filler adjectives such as "cutting-edge", "passionate" or "innovative", and no emoji.
- Keep all facts. Shorten the wording, not the claims.

## Accessibility

- Use semantic HTML: real `<button>` elements for actions and `<a>` elements for navigation. Headings stay in order; rows use `role="heading"` with `aria-level` where a button wraps the title.
- Every dialog (gallery, sheets) traps focus, closes on Escape and returns focus to the element that opened it.
- Tap targets are at least 40px on mobile.
- Respect `prefers-reduced-motion` and `prefers-reduced-transparency`.
- Decorative images get `alt=""`, and content images get translated alt text.

## Assets

| Path | What |
|---|---|
| `images/profile/ahmed-taha-headshot.webp` | Hero portrait |
| `images/profile/ahmed-taha-avatar.webp` | Face crop for the header and mobile profile card (256px) |
| `images/profile/ahmed-taha-share.jpg` | Link-preview image (Open Graph and Twitter) |
| `images/branding/` | App icon set: near-black tile, "AT" in Geist with a cyan `_` cursor. Sizes 1024, 512, 192, 180 and 32 |
| `images/logos/` | Organisation marks: Bahrain Paralympic Committee, Script Solutions, CU Boulder, UoB, IELTS |
| `images/education-credentials/` | Degree and certificate scans for the gallery |
| `images/ielts/` | IELTS test report shown in the gallery (the owner chose to show it unredacted) |

- **Image format.** Prefer WebP or JPG for photos and PNG for logos with transparency. Lazy-load everything below the fold.
- **App icon.** If you change it, bump the `?v=` query on the icon links in `index.html` and `site.webmanifest`, so browsers don't keep the old icon.

## Before you finish a change

1. Run `node tests/portfolio-ilumis.test.mjs`.
2. Look at the result at desktop (1440px) and phone (390px and 360px) widths, in light and dark mode, and in English and Arabic.
3. Make sure nothing scrolls sideways on phones and the console shows no errors.
4. Commit with a clear message to `main`.
