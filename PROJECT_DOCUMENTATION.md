# DermaScope.ai Website: Project Documentation

> Single source of truth for the `dermascope.ai` marketing website and its Node.js backend.
> Every statement below is traced to a file in this repository. Where something could not be verified, this document says **"Not identified in the source code"**.
>
> Documentation baseline: commit `ed7e784` on `main` ("Add LinkedIn company page to footer social links").

---

## Table of Contents

- [A. Project Overview](#a-project-overview)
- [B. Project Structure](#b-project-structure)
- [C. Pages & Sections](#c-pages--sections)
- [D. Features & Functionality](#d-features--functionality)
- [E. Forms & Email Configuration](#e-forms--email-configuration)
- [F. Backend & API](#f-backend--api)
- [G. Environment Variables & Configuration](#g-environment-variables--configuration)
- [H. SEO & Performance](#h-seo--performance)
- [I. Security](#i-security)
- [J. Dependencies](#j-dependencies)
- [K. Deployment & Hosting](#k-deployment--hosting)
- [L. Maintenance & Troubleshooting](#l-maintenance--troubleshooting)
- [M. External Services & Integrations](#m-external-services--integrations)
- [N. Implementation Status Summary](#n-implementation-status-summary)

---

## A. Project Overview

### A.1 What the website is

| Item | Value | Source |
|---|---|---|
| Name | DermaScope.ai | `index.html` `<title>`, `src/components/Hero.jsx` |
| Purpose | Marketing landing page for a physician-supervised clinical AI product that analyses skin images, plus an **Early Access** sign-up form. | `src/components/Hero.jsx`, `src/components/DemoForm.jsx` |
| Business type / industry | Healthcare technology (dermatology / clinical AI / medical imaging software) | Site copy in `src/data.js`, `src/components/*.jsx` |
| Product form factor | A mobile app (iOS and Android store links), promoted by this website | `src/components/PromoBanner.jsx`, `src/components/ui/CinematicFooter.jsx` |
| Legal entity named on the site | "Human Studio Labs" (Privacy Policy contact, footer credit) | `src/pages/PrivacyPolicy.jsx`, `src/components/ui/CinematicFooter.jsx` |
| Production domain | `https://dermascope.ai` (default of `SITE_URL`; also CORS allow-list) | `server/server.js` lines 32–37, 198 |

### A.2 Target audience

Defined by the "Who It's For" personas (`src/data.js` → `personas`) and the form's "Type of Interest" options (`src/components/EarlyAccessForm.jsx` → `INTEREST_OPTIONS`):

- Dermatologists
- General Practitioners (GPs)
- Plastic & Aesthetic Surgeons
- Academic Institutions / researchers
- Clinics & Hospital Networks
- Clinic Administrators
- Investors, business partners, insurers/payers (interest options only)

### A.3 Main objectives

1. Explain the product (multi-angle imaging, AI analysis, documentation, monitoring).
2. Collect **Early Access** applications through a three-step form (`POST /api/contact`).
3. Drive app downloads (App Store / Google Play links).
4. Publish legal pages (Privacy Policy, Delete Account) required by the app stores.
5. Expose machine-readable "agent-ready" endpoints (OAuth, MCP, auth.md, API catalog). See `docs/agent-readiness.md`.

### A.4 Feature summary

- Single-page React landing page with code-split, lazily mounted sections.
- Three-step Early Access form, reachable from an in-page section **and** a floating slide-in drawer.
- Express backend that validates the form, sends two HTML emails via SMTP (Nodemailer), mirrors the submission to Google Sheets, and appends it to a local JSON-Lines file.
- OAuth 2.0 token server, a single-operator login, and an "auth.md" agent-registration claim ceremony protecting one admin endpoint (`GET /api/admin/submissions`).
- A minimal MCP (Model Context Protocol) server at `/mcp` and a WebMCP tool registered in the browser.
- Web Bot Auth (RFC 9421) signing of the outbound Google Sheets request.
- Google Tag Manager.
- Rich animation (Framer Motion, GSAP ScrollTrigger, CSS keyframes) with `prefers-reduced-motion` fallbacks.

### A.5 Technology stack (resolved versions from lock files)

| Layer | Technology | Declared | Resolved (lock file) |
|---|---|---|---|
| Runtime | Node.js | `"engines": { "node": ">=18" }` (`package.json`) | n/a |
| UI library | React / React DOM | ^18.3.1 | 18.3.1 |
| Routing | react-router-dom | ^6.30.4 | 6.30.4 |
| Build tool | Vite | ^5.4.11 | 5.4.21 |
| Vite React plugin | @vitejs/plugin-react | ^4.3.4 | 4.7.0 |
| Animation | framer-motion | ^11.18.2 | 11.18.2 |
| Animation | gsap (+ ScrollTrigger) | ^3.15.0 | 3.15.0 |
| Icons | lucide-react | ^1.24.0 | 1.24.0 |
| Phone/country input | react-international-phone | ^4.8.0 | 4.8.0 |
| Server | express | ^4.18.3 | 4.22.2 (root) / 4.22.1 (`server/`) |
| CORS | cors | ^2.8.5 | 2.8.6 |
| Env loading | dotenv | ^16.4.5 | 16.6.1 |
| Email | nodemailer | ^6.9.13 | 6.10.1 |
| JWT | jsonwebtoken | ^9.0.3 | 9.0.3 |
| HTTP signatures | http-message-signatures | ^1.0.6 | 1.0.6 |
| (unused) | react-ga4 | ^3.0.1 | 3.0.1 (see [L.4](#l4-known-limitations-inconsistencies-unused-code)) |
| Sheets bridge | Google Apps Script (V8 JavaScript) | n/a | `google-apps-script/Code.gs` |

Language: JavaScript (JSX on the frontend, CommonJS on the server). No TypeScript.

---

## B. Project Structure

### B.1 Folder tree (tracked files; `node_modules/`, `dist/` and lock-file contents excluded)

```
derma-scope-ai/
├── index.html                    Vite HTML entry: GTM snippet, title, meta description, fonts, LCP preload
├── package.json                  Root manifest: scripts (dev/build/preview/start) + ALL frontend AND server deps
├── package-lock.json             Root lock file
├── vite.config.js                Vite config: React plugin + dev proxy /api -> http://localhost:5000
├── cspell.json                   Spell-checker word list (editor tooling only)
├── .gitignore                    Ignores node_modules, dist, .env*, server/data/, standalone HTML exports
├── PROJECT_DOCUMENTATION.md      This file
├── _*.mjs (20 files)             Ad-hoc Playwright screenshot/measurement scripts (see L.4)
│
├── src/                          React frontend
│   ├── main.jsx                  Frontend entry: router, lazy routes, registers WebMCP tool
│   ├── App.jsx                   Home page composition (Hero + lazily mounted sections + floating CTA)
│   ├── data.js                   Static copy: pain points, steps, personas, FAQs, option lists
│   ├── index.css                 Global styles, utility classes (.ds-*), keyframes, reduced-motion rules
│   ├── hooks/
│   │   ├── useResponsive.js      useMediaQuery + useResponsive (mobile <=640, tablet 641–1024)
│   │   └── useHashScroll.js      Holds deep-link anchors (e.g. /#early-access) on cold load
│   ├── lib/
│   │   └── webmcp.js             Registers "submit_early_access_request" via navigator.modelContext
│   ├── components/
│   │   ├── Hero.jsx / Hero.css   Header, fixed nav, mobile menu, hero copy, floating stat cards, VideoModal
│   │   ├── PainPoints.jsx        "The Clinical Reality" sticky cards + "One Unified Platform" block (#challenge)
│   │   ├── WhyDermaScope.jsx     "Why DermaScope.ai" features 01–05 (#why)
│   │   ├── WhyChoose.jsx/.css    "Why Healthcare Professionals Choose DermaScope.ai" three cards
│   │   ├── HowItWorks.jsx        Four-step pinned scroll story (#how)
│   │   ├── DemoForm.jsx          "Get Started" section hosting EarlyAccessForm (#early-access)
│   │   ├── EarlyAccessForm.jsx   THE Early Access form (shared by DemoForm and FloatingEarlyAccess)
│   │   ├── FloatingEarlyAccess.jsx/.css  Floating "Join Early Access" pill + slide-in drawer
│   │   ├── WhoItsFor.jsx/.css    Persona selector (#who)
│   │   ├── FAQ.jsx               Accordion (#faq)
│   │   ├── PromoBanner.jsx       App-store CTA banner (#promo)
│   │   ├── VideoModal.jsx        Video lightbox (mounted by Hero; trigger currently disabled)
│   │   ├── SiteHeader.jsx        Header for sub-pages (Privacy, Delete Account)
│   │   ├── LazyMount.jsx         IntersectionObserver gate for code-split sections
│   │   ├── Reveal.jsx            Fade/slide-in on scroll wrapper
│   │   ├── SectionSubtitle.jsx   Animated eyebrow label (dot + line + text)
│   │   ├── BattleWithAI.jsx      Diagnostic quiz section (NOT rendered; commented out in App.jsx)
│   │   ├── Navbar.jsx            Alternative navbar (NOT imported anywhere)
│   │   ├── TrustedBy.jsx         "Trusted by" marquee (NOT imported anywhere)
│   │   └── ui/
│   │       ├── CinematicFooter.jsx            Footer (GSAP reveal, store links, legal links, socials)
│   │       ├── ContainerScroll.jsx            Scroll-linked 3D tilt wrapper (used by PainPoints)
│   │       ├── OrbitalImaging.jsx/.css        Orbiting capture-angle cards (WhyDermaScope 01)
│   │       ├── MelanomaDepthSim.jsx           Interactive Breslow-depth slider (WhyDermaScope 02)
│   │       ├── ConfidenceDashboard.jsx/.css   95% gauge + trust cards (WhyDermaScope 03)
│   │       ├── DisplayCards.jsx               Rotating card stack (imported by WhyDermaScope but NOT rendered)
│   │       └── PhoneMockup.jsx                iPhone frame (NOT imported anywhere)
│   └── pages/
│       ├── PrivacyPolicy.jsx/.css  /privacy-policy
│       ├── DeleteAccount.jsx       /delete-account (re-uses PrivacyPolicy.css)
│       ├── OperatorLogin.jsx       /login (operator password sign-in)
│       └── OperatorClaim.jsx       /claim (confirm an agent registration code)
│
├── server/                       Express backend (CommonJS)
│   ├── server.js                 Server entry: all routes, email, OAuth, MCP, static hosting
│   ├── package.json              Server-only manifest (start / dev --watch)
│   ├── package-lock.json
│   └── .env.example              Template for every server environment variable
│   (server/.env and server/data/ are created locally/at runtime and are gitignored)
│
├── google-apps-script/
│   ├── Code.gs                   Apps Script Web App: appends a row per submission to a Google Sheet
│   └── README.md                 Deployment guide for the Apps Script
│
├── docs/
│   ├── agent-readiness.md        What "agent-ready" features exist and why; DNS-AID / Cloudflare notes
│   ├── mcp-server.md             How to call the /mcp server
│   └── oauth-admin-api.md        Operator guide for the OAuth admin API and claim ceremony
│
└── public/                       Copied verbatim to dist/ by Vite
    ├── robots.txt, sitemap.xml, llms.txt
    ├── auth.md                   Agent registration walkthrough (served at /auth.md)
    ├── openapi.yaml              OpenAPI 3.0.3 spec (version 1.3.0)
    ├── docs/api.md               Human-readable API reference (served at /docs/api.md)
    ├── .well-known/agent-skills/early-access-request.json   Agent skill descriptor
    ├── favicon.png, logo.webp, logo-email.png (inline email logo), EWMC/partner logos
    ├── *.webp images used by sections (+ unused *.avif twins)
    └── app-store-badge*.svg, google-play-badge*.png, devicesmockup.webp, hero-mockup.webp, ...
```

### B.2 Entry points

| Side | File | What it does |
|---|---|---|
| HTML | `index.html` | Loads GTM, fonts, preloads `/hero-mockup.webp?v=3`, mounts `#root`, loads `/src/main.jsx` |
| Frontend JS | `src/main.jsx` | Calls `registerWebMcpTools()`, renders `<BrowserRouter>` with 5 routes |
| Backend | `server/server.js` | Express app on `PORT` (default 5000). Root `npm start` runs `node server/server.js` |
| Apps Script | `google-apps-script/Code.gs` | `doPost(e)` appends a row; `doGet()` health check |

### B.3 Routing structure

**Client-side (React Router, `src/main.jsx`):**

| Route | Component | Loading |
|---|---|---|
| `/` | `App` | Eager |
| `/privacy-policy` | `pages/PrivacyPolicy.jsx` | `React.lazy` |
| `/delete-account` | `pages/DeleteAccount.jsx` | `React.lazy` |
| `/login` | `pages/OperatorLogin.jsx` | `React.lazy` |
| `/claim` | `pages/OperatorClaim.jsx` | `React.lazy` |

There is **no catch-all 404 route**: an unknown path renders an empty page (the `<Routes>` matches nothing).

**Server-side fallback (`server/server.js` lines 1619–1664):** only when `dist/` exists, Express serves static files from `dist/` and answers every unmatched `GET *` with `dist/index.html`, so client routes work on refresh. Without `dist/`, the server runs in API-only mode.

**In-page anchors:** `#top`, `#challenge`, `#why`, `#how`, `#early-access`, `#who`, `#faq`, `#promo`.

### B.4 Component tree

```
main.jsx
└── BrowserRouter > Suspense > Routes
    ├── "/" App
    │   ├── Hero (header#top)
    │   │   ├── fixed <nav> (desktop links | hamburger + fullscreen menu)
    │   │   ├── SectionSubtitle
    │   │   └── VideoModal (never opened: trigger commented out)
    │   ├── <main>
    │   │   ├── LazyMount > PainPoints (#challenge) > Reveal, SectionSubtitle, ContainerScroll
    │   │   ├── LazyMount > WhyDermaScope (#why) > OrbitalImaging, MelanomaDepthSim,
    │   │   │                                      ConfidenceDashboard, BeforeAfter (local)
    │   │   ├── LazyMount > WhyChoose
    │   │   ├── LazyMount > HowItWorks (#how)
    │   │   ├── LazyMount > DemoForm (#early-access) > EarlyAccessForm
    │   │   ├── LazyMount > WhoItsFor (#who)
    │   │   ├── LazyMount > FAQ (#faq)
    │   │   └── LazyMount(rootMargin 0px) > PromoBanner (#promo)
    │   ├── LazyMount > CinematicFooter
    │   └── FloatingEarlyAccess > (on open) lazy EarlyAccessForm
    ├── "/privacy-policy" PrivacyPolicy > SiteHeader, SectionSubtitle, CinematicFooter
    ├── "/delete-account" DeleteAccount > SiteHeader, SectionSubtitle, CinematicFooter
    ├── "/login"          OperatorLogin
    └── "/claim"          OperatorClaim
```

### B.5 State management

- **Local component state only** (`useState`, `useRef`, `useEffect`). No Redux, Context, Zustand or similar.
- Static content is imported from `src/data.js`.
- `EarlyAccessForm` keeps a single controlled `form` object plus `errors`, `step`, `sending`, `submitted`, `error`.
- No client-side persistence (no `localStorage`/`sessionStorage`/cookies written by the frontend). The only cookie is the server-set `ds_operator_session` (HttpOnly).

---

## C. Pages & Sections

### C.1 Page list

| Route | Purpose | `document.title` |
|---|---|---|
| `/` | Marketing landing page + Early Access form | "DermaScope.ai — Physician-Supervised Clinical AI" (`index.html`) |
| `/privacy-policy` | Privacy Policy (Last Updated: July 19, 2026) | "Privacy Policy — DermaScope.ai" (set in `useEffect`) |
| `/delete-account` | Instructions for requesting account deletion (mailto) | "Delete Account — DermaScope.ai" |
| `/login` | Operator password sign-in for the agent claim ceremony | Not changed (inherits the default title) |
| `/claim` | Operator confirms an agent's 6-digit code | Not changed |

### C.2 Home page (`/`) sections, in display order

| # | Section (component, anchor) | Content | Behaviour | Data source |
|---|---|---|---|---|
| 1 | **Hero** (`Hero.jsx`, `#top`) | Eyebrow "Physician-supervised clinical AI"; H1 "When Every Detail Matters, AI Sees More. Physicians Decide."; intro paragraph; "Join Early Access" button (→ `#early-access`); phone mockup `/hero-mockup.webp?v=4`; four stat cards (300+ conditions, Multi-angle Capture, 95% accuracy, Results in 2–3 min) | Fixed pill nav turns solid after 20 px scroll; desktop inline links vs. hamburger + fullscreen overlay on ≤1024 px (Escape closes, body scroll locked); orbit rings rotate (`orbitSpin`); cards float (`floatA/floatB`). "Watch Video" button and "Trusted by" logo marquee are **commented out** | Inline in `Hero.jsx` |
| 2 | **The Clinical Reality** (`PainPoints.jsx`, `#challenge`) | H2 "Skin Care Is Becoming More Complex—But Clinical Time Isn't."; 7 full-width sticky stacking cards (image + title + body + tags) | Cards use `position: sticky; top: 90` to stack; images lazy-loaded; alternate image/text order on mobile/tablet | `painPoints` in `src/data.js` |
| 2b | **One Unified Platform** (inside `PainPoints.jsx`) | H3 "That's Why We Built DermaScope.ai"; CTA "See Why DermaScope ↓" (→ `#why`); `/mobile_mockup_home.webp?v=4` | Wrapped in `ContainerScroll` (scroll-linked 3D tilt to flat) | Inline |
| 3 | **Why DermaScope.ai** (`WhyDermaScope.jsx`, `#why`) | H2 "More Clinical Insight. Greater Confidence. Better Patient Care."; 01 Multi-Angle Clinical Imaging; 02 AI Skin Intelligence; 03 confidence dashboard; 04 Structured Clinical Workflow (`/Clinical%20Workflow.webp?v=4`); 05 Longitudinal Patient Monitoring | 01: `OrbitalImaging` CSS orbit (stacked on small screens). 02: `MelanomaDepthSim` slider updates simulated staging. 03: `ConfidenceDashboard` animated 95% gauge. 05: before/after comparison slider (range input 4–96) | `angleWhy`, `aiFeatures`, `workflowOutputs`, `monitoringTags`, `confidenceTags` in `src/data.js` |
| 4 | **Why Healthcare Professionals Choose DermaScope.ai** (`WhyChoose.jsx`, no anchor) | Three cards: Clinical Capabilities, AI Performance ("Up to 95%"), Built For; disclaimer paragraph | Hover styles (`WhyChoose.css`) | `whyChoose` in `src/data.js` + inline lists |
| 5 | **How It Works** (`HowItWorks.jsx`, `#how`) | H2 "Simple. Fast. AI-Powered."; four steps: Capture, AI Analysis, Generate Reports, Monitor Progress | Desktop: GSAP ScrollTrigger pins the section and scrubs/snaps through steps; clicking a step scrolls to its position. Mobile/tablet: separate pin with snap. Reduced motion: static list (mobile/tablet) or 5-second auto-advance paused when off-screen (desktop) | `steps` in `src/data.js` |
| 6 | **Get Started / Join Early Access** (`DemoForm.jsx`, `#early-access`) | H2 "Ready to Transform Skin Care with AI?"; two paragraphs; "Be Among the First to Experience DermaScope.ai"; the **Early Access form** | See [Section E](#e-forms--email-configuration) | `EarlyAccessForm.jsx` |
| 7 | **Who Is DermaScope.ai Built For?** (`WhoItsFor.jsx`, `#who`) | H2 "One Intelligent Platform. Multiple Clinical Workflows."; six personas, each with 5 challenge → solution pairs | Click a persona (vertical list; horizontal swipe carousel on mobile); pairs animate in with stagger (Framer Motion) | `personas` in `src/data.js`; icons/subtitles in `personaMeta` |
| 8 | **FAQ** (`FAQ.jsx`, `#faq`) | H2 "Frequently Asked Questions"; 11 Q&As | Single-open accordion; first item open by default; `aria-expanded`/`aria-controls` | `faqs` in `src/data.js` |
| 9 | **Promo banner** (`PromoBanner.jsx`, `#promo`) | Logo; H2 "Ready to Experience Smarter Dermatology?"; App Store + Google Play badges; `/devicesmockup.webp` | Lazily mounted with `rootMargin="0px"` | Inline `BADGES` |
| 10 | **Footer** (`ui/CinematicFooter.jsx`) | "Ready to Transform Your Practice?"; Download iOS / Android; Privacy Policy / Delete Account links; Facebook, Instagram, X, LinkedIn; © 2026 line; "Crafted with ❤ by Human Studio Labs"; Back-to-top button | Curtain reveal (fixed footer inside clip-path wrapper); GSAP scroll-scrubbed giant "DERMASCOPE" text; magnetic buttons follow the pointer | Inline |
| — | **Floating Early Access** (`FloatingEarlyAccess.jsx`) | Bottom-left pill "Join Early Access" on every viewport | Opens a right-side drawer containing the same `EarlyAccessForm`; Escape/backdrop/✕ close; body scroll locked; focus moved to the close button | — |

### C.3 Privacy Policy (`/privacy-policy`)

`SiteHeader` → hero ("Last Updated: July 19, 2026") → 14 cards: Who We Are; Data We Collect; How We Use Your Data; How Skin Images Are Processed and Stored; Third Parties We Share Data With (names Firebase and OpenAI, with links to their privacy pages); Your Consent to AI Processing; Data Retention; Security Measures; Your Rights; Children's Privacy; International Data Transfers; Medical Disclaimer; Changes to This Policy; Contact Us (Human Studio Labs, `info@dermascope.ai`) → `CinematicFooter`.

Behaviour: on tablet/desktop (`showToc = !isMobile`) a table of contents is shown with scroll-spy highlighting (IntersectionObserver); on mount the page scrolls to the URL hash target if present, otherwise to the top.

> The Firebase and OpenAI references describe the **mobile app**. Neither service is integrated anywhere in this website's code.

### C.4 Delete Account (`/delete-account`)

`SiteHeader` → "Delete Your Account" → cards: Requesting Account Deletion, What Gets Deleted, What May Be Retained, Deletion Timeline (30 days) → contact card with `mailto:info@dermascope.ai?subject=Account%20Deletion%20Request` ("Contact Support") → `CinematicFooter`. **There is no form and no backend call on this page.**

### C.5 Operator pages

- `/login` (`OperatorLogin.jsx`): one password field; posts to `/api/operator/login`; on success navigates to `return_to` (default `/claim`).
- `/claim` (`OperatorClaim.jsx`): checks `/api/operator/session` (redirects to `/login` if not signed in), loads context from `/api/operator/claim/:attemptToken`, and accepts a 6-digit code posted to `/api/operator/claim/confirm`.

### C.6 Shared components and where they are used

| Component | Used by |
|---|---|
| `Hero` (contains the home-page nav) | `App` |
| `SiteHeader` | `PrivacyPolicy`, `DeleteAccount` |
| `CinematicFooter` | `App`, `PrivacyPolicy`, `DeleteAccount` |
| `EarlyAccessForm` | `DemoForm`, `FloatingEarlyAccess` |
| `FloatingEarlyAccess` | `App` (home page only) |
| `VideoModal` | `Hero` (never opens; see L.4) |
| `Reveal` | PainPoints, WhyDermaScope, WhyChoose, HowItWorks, DemoForm, WhoItsFor, FAQ, BattleWithAI |
| `SectionSubtitle` | Hero, PainPoints, WhyDermaScope, HowItWorks, DemoForm, FloatingEarlyAccess, WhoItsFor, FAQ, PrivacyPolicy, DeleteAccount, BattleWithAI |
| `LazyMount` | `App` |
| `ContainerScroll` | `PainPoints` |
| `OrbitalImaging`, `MelanomaDepthSim`, `ConfidenceDashboard` | `WhyDermaScope` |
| `useResponsive` / `useMediaQuery` | Nearly every component |
| `useHashScroll` | `App` |

---

## D. Features & Functionality

| Feature | Details | Status |
|---|---|---|
| Desktop navigation | Fixed pill nav, 6 anchor links (Home, Features, How It Works, Clinical Applications, About, Contact) + CTA. Smooth scrolling via `scroll-behavior: smooth` (`index.css`) | Implemented |
| Mobile/tablet navigation | Hamburger (≤1024 px) → fullscreen overlay, closes on link click or Escape, body scroll locked | Implemented |
| Sub-page navigation | `SiteHeader` links back to `/#…` anchors | Implemented |
| Deep-link landing | `useHashScroll` + `LazyMount` mount everything on hash loads and hold the anchor until layout settles | Implemented |
| 404 page | No catch-all route | Not implemented |
| Early Access form | Three steps, client + server validation, email, Sheets, local store | Implemented (see E) |
| Floating Early Access drawer | Lazy-loads the form on open | Implemented |
| Search / filters | Only the searchable Country, Phone-code and "Type of Interest" comboboxes inside the form. No site search | Partially implemented (form-only) |
| Before/after slider | Range input over two images | Implemented |
| Melanoma depth simulation | Interactive slider | Implemented |
| Persona selector | Tabs/carousel | Implemented |
| FAQ accordion | Single-open | Implemented |
| "How It Works" scroll story | GSAP pin + snap; reduced-motion fallbacks | Implemented |
| Video lightbox | `VideoModal` with Cloudflare R2 video; trigger button commented out in `Hero.jsx` | Partially implemented (built, hidden) |
| "Trusted by" logo marquee | Commented out in `Hero.jsx`; `TrustedBy.jsx` unused | Not implemented (disabled) |
| "Live Battle with AI" quiz | `BattleWithAI.jsx` exists; commented out in `App.jsx`; nav link commented in `data.js` | Not implemented (disabled) |
| End-user authentication | None. The site has no visitor accounts | Not implemented |
| Operator authentication | Single password from `OPERATOR_PASSWORD`, HttpOnly session cookie (1 h), 5-failure/60 s IP lockout | Implemented |
| OAuth 2.0 admin API | `client_credentials`, claim grant, JWT-bearer grant, revocation, discovery docs | Implemented |
| auth.md agent registration | `service_auth` and `anonymous` identity types + claim ceremony | Implemented |
| MCP server | `POST /mcp` JSON-RPC: `initialize`, `tools/list`, `tools/call` | Implemented |
| WebMCP browser tool | `navigator.modelContext.provideContext` if the browser supports it | Implemented (no-op where unsupported) |
| Web Bot Auth | Ed25519 signature on the outbound Google Sheets request + public key directory | Implemented |
| Markdown for agents | `GET /` with `Accept: text/markdown` returns a hand-written digest (production only) | Implemented |
| Analytics | Google Tag Manager container `GTM-MD6Z8QML` in `index.html`. No custom `dataLayer.push` events in code | Implemented (container only) |
| Accessibility | `aria-*` on nav, dialogs (`role="dialog"`, `aria-modal`), comboboxes (`role="combobox"`, `listbox`, `aria-activedescendant`), accordion; `role="alert"` on errors; focus moved to first invalid field / close buttons; keyboard support in comboboxes (Arrow/Enter/Escape); `prefers-reduced-motion` honoured throughout; alt text on images | Implemented |
| Focus trap in drawers/menus | Focus is moved in, but Tab is not trapped | Partially implemented |
| Responsive design | Breakpoints mobile ≤640, tablet 641–1024, desktop >1024 (`useResponsive.js`) | Implemented |
| Internationalisation | English only | Not implemented |

### D.1 Animation inventory

| Where | Technique |
|---|---|
| Hero orbit rings / floating cards | CSS `orbitSpin`, `floatA`, `floatB` (`Hero.css`) |
| Scroll reveals | `Reveal.jsx` (IntersectionObserver + `.ds-reveal`/`.ds-visible` classes) |
| Section eyebrows | `SectionSubtitle.jsx` (dot, line, text animate in on view) |
| One Unified Platform | `ContainerScroll.jsx` (Framer Motion `useScroll`/`useTransform`, rotateX 20°→0) |
| Pain-point cards | CSS sticky stacking |
| Orbital imaging | Pure CSS rotor (`OrbitalImaging.css` keyframes) |
| Confidence dashboard | 95% gauge animated with `requestAnimationFrame` once in view (IntersectionObserver) + CSS float keyframes |
| Privacy Policy TOC | IntersectionObserver scroll-spy |
| How It Works | GSAP ScrollTrigger pin/scrub/snap |
| Who It's For | Framer Motion staggered variants |
| FAQ / form steps / drawer / video modal | Framer Motion `AnimatePresence` |
| Footer | GSAP ScrollTrigger scrub, magnetic buttons (GSAP), CSS breathe/heartbeat |
| Floating CTA | CSS idle bob `ds-cta-float` (`FloatingEarlyAccess.css`) |

---

## E. Forms & Email Configuration

### E.0 Form inventory

| # | Form | Page / location | Component | Reaches backend? | Sends email? |
|---|---|---|---|---|---|
| 1 | **Join Early Access** | `/` section `#early-access` **and** the floating drawer | `src/components/EarlyAccessForm.jsx` (rendered by `DemoForm.jsx` and `FloatingEarlyAccess.jsx`) | Yes, `POST /api/contact` | **Yes**: internal notification + applicant confirmation |
| 2 | Operator sign-in | `/login` | `src/pages/OperatorLogin.jsx` | Yes, `POST /api/operator/login` | No |
| 3 | Confirm agent registration | `/claim` | `src/pages/OperatorClaim.jsx` | Yes, `POST /api/operator/claim/confirm` | No |
| — | Delete Account "Contact Support" | `/delete-account` | `src/pages/DeleteAccount.jsx` | **No.** It is a `mailto:` link that opens the visitor's own mail client | No server email |

Non-UI callers of the same endpoint: the WebMCP tool (`src/lib/webmcp.js`) and the MCP tool `submit_early_access_request` (`server/server.js`) both call `POST /api/contact`.

---

### E.1 Form 1: Join Early Access (the only form that sends email)

**Purpose:** collect clinician/organisation applications for the Early Access programme.

#### E.1.1 Fields

| Step | Payload key | Label | Input type | Required | Client validation (exact message) | Server validation (exact message) |
|---|---|---|---|---|---|---|
| 1 About You | `name` | Full Name | text (`autocomplete=name`) | Yes | trimmed length ≥ 2, else "Please enter your full name." | string, trimmed length ≥ 2, else "Please enter your full name." |
| 1 | `title` | Professional Title | text | Yes | non-empty, else "Please enter your professional title." | non-empty string, else "Please enter your professional title." |
| 1 | `specialty` | Specialty | text | Yes | "Please enter your specialty." | "Please enter your specialty." |
| 1 | `organization` | Clinic / Hospital / Organization | text | Yes | "Please enter your clinic, hospital, or organization." | "Please enter your clinic, hospital, or organization." |
| 1 | `country` (form state `countryIso`) | Country | searchable combobox (react-international-phone country list) | Yes | "Please select your country." | "Please select your country." |
| 1 | `city` | City | text | Yes | "Please enter your city." | "Please enter your city." |
| 2 Contact Information | `email` | Email Address | email | Yes | regex `^[^\s@]+@[^\s@]+\.[^\s@]+$`, else "Please enter a valid email address." | same regex, else "Please enter a valid email address." |
| 2 | `phone` | Mobile / WhatsApp | dial-code combobox + tel input (E.164 output, default country = selected country or `ae`) | Yes | national part ≥ 4 digits, else "Please enter a valid phone number." | non-empty string, else "Please enter your mobile / WhatsApp number." |
| 3 Practice Information | `interest` | Type of Interest | searchable select: Individual Physician Subscription; Clinic Subscription; Hospital / Enterprise License; Academic / Research Collaboration; Investor / Business Partnership; Insurance / Payer Collaboration; Other | Yes | "Please select your type of interest." | "Please enter your type of interest." |
| 3 | `physicians` | Physicians in Organization | number (min 0) | No | none | none |
| 3 | `emr` | Current EMR / HIS | text | No | none | none |
| 3 | `challenges` | Main Challenge to Solve (select all that apply) | multi-select pill buttons: Diagnosis Support, Documentation, Coding, Insurance Reports, Patient Education, Follow-up Monitoring, AI Skin Analysis, Enterprise Integration | No | none | none |
| 3 | `consent` | "I agree to be contacted regarding DermaScope.ai updates, early access opportunities, and launch announcements." | checkbox | Yes | must be checked, else "Please confirm your consent to continue." | `true` or string `true/yes/on/1`, else "Please confirm your consent to be contacted." |

Notes:
- Client validation runs per step on **Continue** and again for step 3 on submit (`validateStep`). Steps 1–2 are not re-validated at submit, but the server re-checks everything.
- The `<form>` uses `noValidate`; browser-native validation is off.
- On error, the first invalid field receives focus and is scrolled into view; errors render with `role="alert"`.
- Client and server error messages differ for **phone**, **interest** and **consent** (see table).
- The server accepts and emails **any additional keys** in the JSON body (rendered with a prettified label; values HTML-escaped).

#### E.1.2 Submission

| Item | Value |
|---|---|
| Method | `fetch` `POST` with `Content-Type: application/json` |
| URL | `${VITE_API_URL || ''}/api/contact`; same-origin `/api/contact` by default |
| Dev routing | Vite proxies `/api` → `http://localhost:5000` (`vite.config.js`) |
| Body | `{ name, title, specialty, organization, country (full country name), city, email, phone (E.164), interest, physicians, emr, challenges: string[], consent: boolean }` (all strings trimmed) |
| Double-submit guard | `sending` flag; submit button disabled and shows "Submitting…" |

#### E.1.3 Email service

| Item | Value | Source |
|---|---|---|
| Library | Nodemailer `createTransport` (SMTP) | `server/server.js` 47–55 |
| SMTP host | `EMAIL_HOST` | env |
| SMTP port | `Number(EMAIL_PORT) \|\| 587` | env |
| TLS mode | `secure: false` **hard-coded** (STARTTLS upgrade on 587). `EMAIL_SECURE` in `.env.example` is **not read** by the code | `server/server.js` 50 |
| Auth | `EMAIL_USER` / `EMAIL_PASS` | env |
| Connection check | `transporter.verify()` at startup; logs "SMTP connection error: …" or "✓ SMTP connected and ready" | `server/server.js` 57–60 |
| Provider | Not identified in the source code (`.env.example` shows a generic `mail.yourdomain.com`) | — |

#### E.1.4 Email #1: internal notification (critical)

| Field | Value |
|---|---|
| From | `"DermaScope.ai" <${EMAIL_USER}>` |
| To | `EMAIL_TO`; if unset, falls back to the hard-coded `customer.service@everlastwellness.com` (`server/server.js` 1264) |
| Reply-To | The applicant's `email` |
| CC / BCC | None configured |
| Subject | `New Early-Access Request — ${name}` |
| Attachment | `public/logo-email.png` embedded inline as `cid:brandlogo` |
| HTML | `emailLayout()` shell: light-blue gradient header with logo → "New Early Access Request" / "A new user has submitted the Join Early Access form." / "Submitted · {date} (GST)" → "Applicant Information" (each field as label + rounded value block; challenges as a bulleted list; consent as coloured Yes/No; email as `mailto:` link) → "Why this matters" box → footer (© year, AI disclaimer) |
| Plain text | Same content as `Label: value` lines; list items as `  • item` |
| Timestamp | `Intl.DateTimeFormat('en-GB', { dateStyle: 'long', timeStyle: 'short', timeZone: 'Asia/Dubai' })`, labelled "(GST)" |
| Field order | name, title, specialty, organization/org/company, role, country, city, email, phone, interest, physicians, emr, challenges, message/notes, consent, then any other submitted keys |
| Escaping | All user values pass through `escapeHtml()` in the HTML version |

#### E.1.5 Email #2: applicant confirmation (best-effort)

| Field | Value |
|---|---|
| Sent automatically? | **Yes**, after the internal notification succeeds |
| From | `"DermaScope.ai" <${EMAIL_USER}>` |
| To | The applicant's `email` |
| Reply-To / CC / BCC | None |
| Subject | `Welcome to DermaScope.ai — your Early Access request has been received` |
| HTML | Standalone white card: logo → "Welcome to DermaScope.ai" → thank-you message → "Visit DermaScope.ai" button linking to `SITE_URL` (default `https://dermascope.ai`) → © year + AI disclaimer |
| Plain text | Same message plus "Visit DermaScope.ai: {SITE_URL}" |
| Failure handling | Logged as "Confirmation email error: …"; the request **still succeeds** |

#### E.1.6 Data storage

| Destination | When | Behaviour | Source |
|---|---|---|---|
| Email inbox (`EMAIL_TO`) | Always (critical) | Source of truth per code comments | `server/server.js` 1494–1500 |
| Google Sheet via Apps Script | If `GOOGLE_SHEETS_WEBAPP_URL` is set | `POST` JSON `{ token, timestamp, name, title, specialty, organization, country, city, email, phone, interest, physicians, emr, challenges (comma-joined), consent ("Yes"/"No") }`, 8 s timeout, follows redirects, signed with Web Bot Auth headers. Errors are logged and swallowed | `appendToGoogleSheet`, lines 72–137 |
| Sheet layout | Tab "Early Access", header row created on first use: Timestamp, Full Name, Professional Title, Specialty, Clinic / Hospital / Organization, Country, City, Email Address, Mobile / WhatsApp, Type of Interest, Physicians in Organization, Current EMR / HIS, Main Challenge to Solve, Consent. Writes serialised with `LockService` | `google-apps-script/Code.gs` |
| Local file `server/data/submissions.jsonl` | Always (after Sheets) | One JSON line per submission; read newest-first by `GET /api/admin/submissions`. Write errors are logged and swallowed. **Not persistent on hosts without a volume** (resets on redeploy, per code comment) | `appendSubmissionRecord`, lines 150–173 |
| Database | None | — | — |

#### E.1.7 Spam protection

| Mechanism | Present? |
|---|---|
| Honeypot field | No |
| CAPTCHA (reCAPTCHA/hCaptcha/Turnstile) | No |
| Rate limiting on `/api/contact` | No |
| CORS allow-list | Yes, but it only restricts browsers on other origins; it does not stop direct HTTP clients |
| Server-side validation | Yes (required fields, email format, consent) |

See [I.6](#i6-potential-security--privacy-concerns) for the resulting risk.

#### E.1.8 Responses visible to the user

| HTTP status | Server body | What the user sees |
|---|---|---|
| 200 | `{ "success": true, "message": "Email sent successfully." }` | Success screen: "You're on the early access list" / "Thank you for your interest in DermaScope.ai. We've received your details and sent a confirmation to your email. Our clinical team will reach out within 2 business days to set up your access." |
| 400 | `{ "success": false, "errors": ["…", "…"] }` | Red alert under the buttons: all server messages joined with a space |
| 500 | `{ "success": false, "error": "Failed to send email. Please try again." }` | "Failed to send email. Please try again." |
| Network failure (`Failed to fetch`) | — | "Could not reach the server. Please check your connection and try again." |
| Non-JSON / other | — | "Something went wrong. Please try again." |

#### E.1.9 Related environment variables

`EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USER`, `EMAIL_PASS`, `EMAIL_TO`, `SITE_URL`, `GOOGLE_SHEETS_WEBAPP_URL`, `GOOGLE_SHEETS_SECRET`, `WEB_BOT_AUTH_PRIVATE_KEY_PEM`, `WEB_BOT_AUTH_PUBLIC_KEY_PEM`, `VITE_API_URL` (frontend). Apps Script side: `SHARED_SECRET` constant in `Code.gs` (default `''`, check disabled).

#### E.1.10 End-to-end flow

```
User clicks "Join Early Access" (step 3)
 │
 ├─1. EarlyAccessForm.submit(): preventDefault; ignore if already sending
 ├─2. validateStep(2) ──fail──► inline errors, focus first invalid field (STOP)
 ├─3. Build payload (country ISO → country name, trim strings)
 ├─4. fetch POST /api/contact  ──network error──► "Could not reach the server…" (STOP)
 │
 ▼ server/server.js
 ├─5. express.json() parses body (malformed JSON → Express default 400; UI shows generic error)
 ├─6. validateContact() ──errors──► 400 {success:false, errors[]} → shown to user (STOP)
 ├─7. Resolve recipient = EMAIL_TO || customer.service@everlastwellness.com
 ├─8. Build notification + confirmation emails (HTML + text, inline logo)
 ├─9. transporter.sendMail(notification) to SMTP EMAIL_HOST:EMAIL_PORT
 │      └─fail──► log "Nodemailer error", 500 "Failed to send email. Please try again." (STOP;
 │                nothing is written to Sheets or the local file)
 ├─10. transporter.sendMail(confirmation → applicant)   fail → logged only, continue
 ├─11. appendToGoogleSheet()  (skipped if URL unset; timeout/HTTP/result errors logged only)
 │       └─ Apps Script doPost(): secret check → append row → {"result":"success"}
 ├─12. appendSubmissionRecord() → server/data/submissions.jsonl  (errors logged only)
 └─13. 200 {success:true, message:"Email sent successfully."}
 │
 ▼ Browser
 └─14. setSubmitted(true) → success screen; onSuccess() callback (no-op in the drawer)
```

---

### E.2 Form 2: Operator sign-in (`/login`)

| Item | Value |
|---|---|
| Field | `password` (type password, HTML `required`) |
| Endpoint | `POST /api/operator/login` with `{ password }` |
| Server check | Timing-safe compare against `OPERATOR_PASSWORD`. `OPERATOR_EMAIL` is **not** checked, only returned in the response |
| Lockout | 5 failures per IP → 60 s lockout (in memory) |
| Responses | 200 `{success:true,email}` + `Set-Cookie: ds_operator_session=…; HttpOnly; Path=/; Max-Age=3600; SameSite=Lax[; Secure]`; 401 `{success:false,error:"invalid_credentials"}` (also when env vars are unset); 429 `{success:false,error:"too_many_attempts"}` |
| UI messages | "Incorrect password.", "Too many attempts. Try again in a minute.", "Sign in failed." |
| On success | `window.location.assign(return_to || '/claim')` |
| Email | None. Storage: in-memory session map only |

### E.3 Form 3: Confirm agent registration (`/claim`)

| Item | Value |
|---|---|
| Field | 6-digit numeric code (`pattern="[0-9]{6}"`, non-digits stripped, button disabled until 6 digits) |
| Endpoint | `POST /api/operator/claim/confirm` with `{ claim_attempt_token, user_code }` (requires the session cookie) |
| Responses | 200 `{success:true}` / `{success:true, already_claimed:true}`; 400 `invalid_code` / `code_expired`; 401 not authenticated; 404 `not_found`; 410 `claim_expired`; 429 `too_many_attempts` (≥5 wrong codes) |
| UI messages | Mapped in `ERROR_COPY` (e.g. "That code doesn't match. Double-check it and try again."); network: "Network error — please try again." |
| Storage | Updates `server/data/agent-registrations.json` (`status: 'claimed'`, `claimed_at`, `claimed_by`) |
| Email | None |

### E.4 Endpoints with no UI form

`POST /api/operator/logout` exists but **no page calls it**. All OAuth, agent-identity, MCP and discovery endpoints are machine-facing (see F). There are **no forms that fail to reach a backend**; the Delete Account action is intentionally a `mailto:` link.

---

## F. Backend & API

### F.1 Architecture

- **Technology:** Node.js + Express 4, single file `server/server.js` (CommonJS). No controllers/services split; route handlers and helpers live in the same file.
- **Start:** `npm start` (root) → `node server/server.js`; or `cd server && npm start` / `npm run dev` (`node --watch`).
- **Env loading:** `dotenv` from `server/.env` regardless of working directory. In production on Railway, variables come from the dashboard (code comment, line 14).
- **Port:** `PORT` or 5000.
- **Production mode:** if `../dist` exists, the same process serves the built frontend.

### F.2 Middleware (execution order)

1. `app.set('trust proxy', 1)`: trusts one proxy hop for `req.ip` / `req.secure`.
2. `express.json()`: JSON bodies (default 100 kb limit).
3. `express.urlencoded({ extended: false })`: form bodies (OAuth token requests).
4. `cors({ origin: ALLOWED_ORIGINS, methods: ['POST'] })`: allow-list `http://localhost:5173`, `http://localhost:4173`, `https://dermascope.ai`, `https://www.dermascope.ai`.
5. Route-level: `requireOperatorSession` (operator claim routes), `requireAdminAuth` (admin API).
6. Production only: `GET /` Link-header / Markdown handler → `express.static(dist)` with `Cache-Control` → `GET *` SPA fallback.

### F.3 Endpoint reference

| Method | Path | Purpose | Request | Responses |
|---|---|---|---|---|
| POST | `/api/contact` | Early Access submission | JSON (see E.1.2) | 200 / 400 / 500 (see E.1.8) |
| GET | `/health` | Liveness | — | 200 `{status:"ok"}` |
| POST | `/api/operator/login` | Operator sign-in | `{password}` | 200 / 401 / 429 (E.2) |
| POST | `/api/operator/logout` | Clear session | cookie | 200 `{success:true}` (clears cookie) |
| GET | `/api/operator/session` | Session status | cookie | Always 200: `{authenticated:true,email}` or `{authenticated:false}` |
| GET | `/api/operator/claim/:attemptToken` | Claim context | cookie | 200 `{login_hint,scopes,status,code_expires_at}`; 401; 404 `{error:"not_found"}` |
| POST | `/api/operator/claim/confirm` | Confirm code | `{claim_attempt_token,user_code}` + cookie | 200/400/401/404/410/429 (E.3) |
| POST | `/agent/identity` | Register agent (`service_auth` needs `login_hint` email; `anonymous` needs nothing) | JSON | 200 registration (+ `claim` block or pre-claim `identity_assertion`); 400 `invalid_request` |
| POST | `/agent/identity/claim` | (Re)start claim ceremony | `{claim_token[, email]}` | 200 `{registration_id,claim_attempt_id,status:"initiated",expires_at,claim_attempt}`; 400; 401 `invalid_claim_token`; 409 `claimed_or_in_flight`; 410 `claim_expired` |
| POST | `/oauth/token` | Token endpoint: `client_credentials`, `urn:workos:agent-auth:grant-type:claim`, `urn:ietf:params:oauth:grant-type:jwt-bearer` | form or JSON; Basic or body client auth | 200 `{access_token,token_type:"Bearer",expires_in:3600,scope[,identity_assertion,assertion_expires]}`; 400 `invalid_grant`/`slow_down`/`authorization_pending`/`expired_token`/`unsupported_grant_type`; 401 `invalid_client` |
| POST | `/oauth/revoke` | RFC 7009 revocation (in-memory) | `token` + proof (client secret or assertion) | Always 200 (empty) |
| GET | `/api/admin/submissions` | List submissions (newest first) | `Authorization: Bearer` with `admin:submissions:read` | 200 `{count,submissions}`; 401 `invalid_request`/`invalid_token`; 403 `insufficient_scope` |
| GET | `/.well-known/oauth-authorization-server` | RFC 8414 metadata + `agent_auth` block | — | 200 JSON |
| GET | `/.well-known/openid-configuration` | Discovery alias (not a full OIDC provider) | — | 200 JSON |
| GET | `/.well-known/oauth-protected-resource` | RFC 9728 | — | 200 JSON |
| GET | `/.well-known/jwks.json` | RS256 public key | — | 200 `{keys:[…]}` |
| GET | `/.well-known/http-message-signatures-directory` | Web Bot Auth Ed25519 key | — | 200 |
| GET | `/mcp` | — | — | 405 `method_not_allowed` |
| POST | `/mcp` | MCP JSON-RPC (`initialize`, `tools/list`, `tools/call`); tools `submit_early_access_request`, `list_early_access_submissions` | JSON-RPC 2.0 | 200 result/error; 202 for notifications; 400 invalid request / unsupported `MCP-Protocol-Version`; 403 `forbidden_origin` |
| GET | `/mcp/server-card` and `/.well-known/mcp/server-card.json` | MCP Server Card | — | 200 |
| GET | `/.well-known/ai-catalog.json` | AI catalog | — | 200 |
| GET | `/.well-known/api-catalog` | RFC 9727 linkset | — | 200 |
| GET | `/.well-known/agent-skills/index.json` | Skills index (SHA-256 of the skill file computed per request) | — | 200 |
| GET | `/` | (production) adds `Link` headers; Markdown digest if `Accept: text/markdown` | — | 200 HTML or Markdown |
| GET | `/*` | (production) static files + SPA fallback | — | 200 |

Static files served from `public/` (via `dist/`): `/robots.txt`, `/sitemap.xml`, `/llms.txt`, `/auth.md`, `/openapi.yaml`, `/docs/api.md`, `/.well-known/agent-skills/early-access-request.json`.

### F.4 Helpers

`appendToGoogleSheet`, `appendSubmissionRecord`, `readSubmissions`, `timingSafeEqualStr`, `parseBasicAuth`, `loadOrGenerateSigningKey`, `signAccessToken`, `signIdentityAssertion`, `read/write/saveRegistration`, `genId`, `genUserCode`, `buildClaimBlock`, `parseCookies`, `requireOperatorSession`, `requireAdminAuth`, `loadOrGenerateWebBotAuthKey`, `signOutboundRequest`, `emailLayout`, `isConsented`, `validateContact`, `escapeHtml`, `jsonRpcError`.

### F.5 Storage

| Store | Location | Contents | Persistence |
|---|---|---|---|
| Submissions | `server/data/submissions.jsonl` | Applicant PII | File system; gitignored; lost on redeploy without a volume |
| Agent registrations | `server/data/agent-registrations.json` | `login_hint` emails, claim tokens, codes | Same as above |
| Operator sessions, login attempts, revoked JTIs | In memory (`Map`) | — | Lost on restart |
| Signing keys | Env vars, or generated per process | — | Ephemeral unless PEM env vars set |

No database is used.

### F.6 Token lifetimes

Access token 1 h (`TOKEN_TTL_S`); identity assertion 30 days; user code 10 min; registration window 24 h; poll interval 5 s (+5 s on `slow_down`); operator session 1 h.

---

## G. Environment Variables & Configuration

### G.1 Server variables (loaded from `server/.env` locally, host dashboard in production)

| Variable | Used in | Purpose | Required | Default | Safe example |
|---|---|---|---|---|---|
| `PORT` | `server.js` 23 | Listen port | No | `5000` | `5000` |
| `EMAIL_HOST` | 48 | SMTP host | **Yes** (for email) | none | `smtp.example.com` |
| `EMAIL_PORT` | 49 | SMTP port | No | `587` | `587` |
| `EMAIL_USER` | 52, 1376, 1423 | SMTP username **and** From address | **Yes** | none | `no-reply@example.com` |
| `EMAIL_PASS` | 53 | SMTP password | **Yes** | none | `<smtp-password>` |
| `EMAIL_TO` | 1264 | Notification recipient | Recommended | `customer.service@everlastwellness.com` | `team@example.com` |
| `SITE_URL` | 198, 1420 | OAuth issuer, discovery URLs, confirmation-email link | No | `https://dermascope.ai` | `https://dermascope.ai` |
| `GOOGLE_SHEETS_WEBAPP_URL` | 69 | Apps Script Web App URL | No (Sheets disabled if empty) | `''` | `https://script.google.com/macros/s/<id>/exec` |
| `GOOGLE_SHEETS_SECRET` | 70 | Sent as `token`; must equal `SHARED_SECRET` in `Code.gs` when that is set | No | `''` | `<random-string>` |
| `OAUTH_ADMIN_CLIENT_ID` | 204 | `client_credentials` client id | No (admin API disabled if id or secret empty) | `''` | `admin-dashboard` |
| `OAUTH_ADMIN_CLIENT_SECRET` | 205 | Client secret | No | `''` | `<long-random-secret>` |
| `OPERATOR_EMAIL` | 485 | Shown on login/claim; stored as `claimed_by` | Needed for claim ceremony | `''` | `operator@example.com` |
| `OPERATOR_PASSWORD` | 486 | Operator login password | Needed for claim ceremony | `''` | `<strong-password>` |
| `OAUTH_SIGNING_PRIVATE_KEY_PEM` / `OAUTH_SIGNING_PUBLIC_KEY_PEM` | 239–240 | RS256 key (`\n`-escaped PEM) | Recommended in prod | Ephemeral key per start | `-----BEGIN PRIVATE KEY-----\n...` |
| `WEB_BOT_AUTH_PRIVATE_KEY_PEM` / `WEB_BOT_AUTH_PUBLIC_KEY_PEM` | 865–866 | Ed25519 key for outbound signatures | Recommended in prod | Ephemeral key per start | `-----BEGIN PRIVATE KEY-----\n...` |
| `EMAIL_SECURE` | **Only in `.env.example`** | Intended SSL toggle | — | **Ignored by code** (`secure:false` hard-coded) | — |

### G.2 Frontend variables (bundled into public JavaScript)

| Variable | Used in | Purpose | Default |
|---|---|---|---|
| `VITE_API_URL` | `EarlyAccessForm.jsx`, `lib/webmcp.js`, `OperatorLogin.jsx`, `OperatorClaim.jsx` | API base URL for split deployments | `''` (same origin) |

Any `VITE_*` value is embedded in the public bundle at build time; never put secrets in it. No `.env` file for the frontend is committed, and none was found locally.

### G.3 Configuration files

| File | Controls |
|---|---|
| `package.json` | Scripts, Node engine (>=18), dependencies |
| `server/package.json` | Server-only scripts/deps |
| `vite.config.js` | React plugin; dev proxy `/api` → `localhost:5000` |
| `index.html` | GTM, title, description, font loading, LCP preload |
| `.gitignore` | Keeps `.env*`, `server/data/`, `dist/`, standalone HTML exports out of git |
| `server/.env.example` | Variable template |
| `cspell.json` | Spell-checker dictionary |
| `google-apps-script/Code.gs` | `SHARED_SECRET`, `SHEET_NAME`, `HEADERS` |
| `public/robots.txt`, `sitemap.xml`, `llms.txt`, `openapi.yaml`, `auth.md` | Crawl rules and machine-readable docs |

---

## H. SEO & Performance

### H.1 Titles and meta

| Page | Title | Meta description |
|---|---|---|
| All (from `index.html`) | DermaScope.ai — Physician-Supervised Clinical AI | "DermaScope.ai transforms clinical images into actionable intelligence—helping physicians detect critical visual patterns, prioritize high-risk findings, and make more informed clinical decisions." |
| `/privacy-policy` | Privacy Policy — DermaScope.ai (client-side) | Same as above (not changed) |
| `/delete-account` | Delete Account — DermaScope.ai (client-side) | Same as above |
| `/login`, `/claim` | Default | Default |

- **Open Graph / Twitter cards:** Not implemented.
- **Canonical links:** Not implemented.
- **Structured data (JSON-LD):** Not implemented.
- **Favicon / apple-touch-icon:** `/favicon.png`.
- Titles are set by JavaScript only; there is no server-side rendering or pre-rendering.

### H.2 Sitemap and robots

`public/sitemap.xml` lists `https://dermascope.ai/`, `/privacy-policy`, `/delete-account` (lastmod 2026-07-27). **All three URLs exist** as routes.

`public/robots.txt`: allows `/`; disallows `/api/`, `/oauth/`, `/agent/identity`, `/mcp`, `/login`, `/claim`, `/server/`; explicitly allows major search and AI crawlers; blocks `CCBot` and `Bytespider`; `Content-Signal: search=yes, ai-input=yes, ai-train=no`; points to the sitemap.

`public/llms.txt`: summary and links for AI agents.

### H.3 Analytics and tracking

- Google Tag Manager `GTM-MD6Z8QML` (`index.html` head script + noscript iframe). Tags configured inside GTM are not visible in this repository: Not identified in the source code.
- GA4 via `react-ga4` was added in `248504b` and removed in `f82da60`; the package remains in `package.json` but is not imported.

### H.4 Performance techniques

| Technique | Where |
|---|---|
| Route-level code splitting | `React.lazy` in `main.jsx` |
| Section-level code splitting + viewport-gated mounting | `App.jsx` + `LazyMount.jsx` (800 px root margin; 0 px for the promo banner) |
| Form lazy-loaded only when the drawer opens | `FloatingEarlyAccess.jsx` |
| Non-blocking Google Fonts (preload + `media="print"` swap, `noscript` fallback) | `index.html` |
| LCP image preload with `fetchpriority="high"` | `index.html`, `Hero.jsx` |
| `loading="lazy"` / `decoding="async"` images | Sections, PromoBanner |
| WebP images, cache-busting `?v=N` query strings | `src/data.js`, components |
| Long-term caching: `/assets/*` → `public, max-age=31536000, immutable`; other static files → `max-age=2592000` | `server/server.js` 1645–1659 |
| Explicit `width`/`height` on key images (layout stability) | Hero, logos |
| AVIF variants | Present in `public/` but **not referenced** |

---

## I. Security

### I.1 Input validation and sanitisation

- `/api/contact`: server-side required-field, email-regex and consent checks (`validateContact`); all values HTML-escaped in email HTML (`escapeHtml`). No length limits beyond Express's 100 kb body limit.
- Agent endpoints validate `type`, email format and token formats.
- Code comparisons use `crypto.timingSafeEqual`.

### I.2 API protection

| Control | Status |
|---|---|
| CORS allow-list (`POST` only) | Implemented |
| Rate limiting on `/api/contact` | Not implemented |
| Login rate limit | Implemented (in-memory, per IP) |
| Claim code attempts | Max 5 per code |
| Token polling back-off | `slow_down` per RFC 8628 |
| MCP Origin check | Rejects browser origins outside the allow-list |

### I.3 Authentication and authorization

- Visitors: none.
- Operator: password-only session (HttpOnly, SameSite=Lax, Secure when behind HTTPS).
- Admin API: RS256 JWT bearer tokens, audience `${SITE_URL}/api/admin`, scope `admin:submissions:read`, revocation list.
- Registration revocation: manual edit of `server/data/agent-registrations.json` (`docs/oauth-admin-api.md`).

### I.4 Security headers / CSP

No `helmet`, no Content-Security-Policy, no HSTS or X-Frame-Options set by the application. Headers set by an upstream proxy (e.g. Cloudflare): Not identified in the source code.

### I.5 Secrets handling

- `.env` and `.env.*` are gitignored; only `server/.env.example` (placeholders, plus the business recipient address) is committed.
- A local `server/.env` file **exists in this working copy** (gitignored, not committed). Its contents were not read or reproduced here.
- `server/data/` (applicant PII) is gitignored; it does not currently exist in this working copy.
- `.claude/settings.local.json` exists locally (gitignored).
- The only frontend variable (`VITE_API_URL`) is non-secret.

### I.6 Potential security & privacy concerns

| # | Concern | Location |
|---|---|---|
| 1 | **No spam protection on `/api/contact`.** Anyone can POST repeatedly; each request sends an internal email **and a confirmation email to any address supplied**, which could be abused to send unsolicited mail from the company's SMTP account and harm sender reputation. | `server/server.js` 1256–1519 |
| 2 | **Open redirect on `/login`.** `return_to` is passed straight to `window.location.assign`, so a crafted link can send the operator to any URL after sign-in. | `src/pages/OperatorLogin.jsx` 11, 32 |
| 3 | No security headers / CSP. | `server/server.js` |
| 4 | Operator login checks only the password (no username/email factor, no MFA). | `server/server.js` 533–553 |
| 5 | In-memory sessions, lockouts and revocations reset on restart and do not work across multiple instances. | `server/server.js` |
| 6 | PII stored in plain JSON files on the server disk (`submissions.jsonl`, `agent-registrations.json`). | `server/server.js` 147–183, 315 |
| 7 | `secure:false` is hard-coded, so SMTP on port 465 (implicit TLS) cannot be used; `EMAIL_SECURE` is ignored. | `server/server.js` 50 |
| 8 | Ephemeral signing keys if PEM variables are unset (tokens and assertions invalidated on restart). | `server/server.js` 238–255, 864–881 |
| 9 | The Apps Script `SHARED_SECRET` defaults to empty, so anyone who learns the Web App URL can append rows. | `google-apps-script/Code.gs` 19 |
| 10 | GTM loads third-party scripts on every page, including legal pages; no consent banner is implemented. | `index.html` |

---

## J. Dependencies

### J.1 Runtime dependencies and their use

| Package | Used for | Where |
|---|---|---|
| react, react-dom | UI | everywhere |
| react-router-dom | Client routing, `<Link>` | `main.jsx`, `CinematicFooter.jsx`, `SiteHeader.jsx`, `PrivacyPolicy.jsx` |
| framer-motion | Transitions, AnimatePresence, scroll transforms | Form, drawer, modal, FAQ, WhoItsFor, ContainerScroll, DisplayCards |
| gsap (+ ScrollTrigger) | Pinned scroll story, footer reveal, magnetic buttons | `HowItWorks.jsx`, `CinematicFooter.jsx` |
| lucide-react | Icons | Many components |
| react-international-phone | Country list, flags (SVG from the library's CDN), phone formatting | `EarlyAccessForm.jsx` |
| express | HTTP server | `server.js` |
| cors | CORS | `server.js` |
| dotenv | `.env` loading | `server.js` |
| nodemailer | SMTP email | `server.js` |
| jsonwebtoken | RS256 JWTs | `server.js` |
| http-message-signatures | RFC 9421 signing | `server.js` |
| vite, @vitejs/plugin-react | Build/dev server (listed under `dependencies`, not `devDependencies`) | `vite.config.js` |
| react-ga4 | **Unused** | — |

Server dependencies are declared in **both** `package.json` (root) and `server/package.json`.

### J.2 Development tooling

| Tool | Status |
|---|---|
| ESLint / Prettier | Not identified in the source code |
| Test framework / tests | Not identified in the source code |
| CI configuration | Not identified in the source code |
| TypeScript | Not used |
| cspell | `cspell.json` word list only |
| Playwright | Imported by the root `_*.mjs` scripts but **not declared** in any `package.json` |

---

## K. Deployment & Hosting

### K.1 Commands

| Command | Runs | Effect |
|---|---|---|
| `npm install` | — | Installs root deps (frontend + server) |
| `npm run dev` | `vite` | Frontend dev server on `http://localhost:5173`, proxying `/api` to port 5000 |
| `npm start` | `node server/server.js` | Starts the API (and serves `dist/` if it exists) |
| `npm run build` | `vite build` | Builds to `dist/` |
| `npm run preview` | `vite preview` | Serves `dist/` on port 4173 (no API proxy configured for preview) |
| `cd server && npm run dev` | `node --watch server.js` | API with auto-restart |

Local development needs **two terminals**: `npm start` (API) and `npm run dev` (frontend).

### K.2 Hosting platform

- **Railway**: verified from code comments (`server/server.js` lines 13–14, 25, 142), `docs/oauth-admin-api.md`, `google-apps-script/README.md`, and commit `5cca758` ("chore: trigger Railway production redeploy").
- **Cloudflare**: DNS and proxy in front of the domain (`docs/agent-readiness.md`; "Railway/Cloudflare terminate TLS upstream" comment). The hero video is on **Cloudflare R2** (`Hero.jsx`).
- Railway build/start settings (e.g. `railway.json`, `nixpacks.toml`, `Procfile`): Not identified in the source code. The code is designed for a single service that runs `npm run build` and then `npm start`.

### K.3 Production requirements

- Node.js ≥ 18 (global `fetch` and `AbortController` are used by the server).
- `dist/` built **before** `npm start` so the server serves the frontend.
- SMTP credentials and `EMAIL_TO` set.
- Optional persistent volume mounted at `server/data/` if the admin API must keep history.

### K.4 Deployment checklist

1. Set `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USER`, `EMAIL_PASS`, `EMAIL_TO`, `SITE_URL`.
2. (Optional) Deploy the Apps Script per `google-apps-script/README.md`; set `GOOGLE_SHEETS_WEBAPP_URL` (+ `GOOGLE_SHEETS_SECRET` and matching `SHARED_SECRET`).
3. (Optional) Set `OAUTH_ADMIN_CLIENT_ID/SECRET`, `OPERATOR_EMAIL/PASSWORD`, and both PEM key pairs.
4. `npm install` → `npm run build` → `npm start`.
5. Check logs for "✓ SMTP connected and ready" and "✓ Serving frontend build from /dist".
6. `GET /health` returns `{"status":"ok"}`.
7. Submit a test Early Access form; confirm both emails arrive and the Sheet row appears.
8. Confirm `/robots.txt` and `/sitemap.xml` are reachable.

---

## L. Maintenance & Troubleshooting

### L.1 Common commands

See [K.1](#k1-commands). Useful checks:

```bash
curl -s https://dermascope.ai/health
curl -s -X POST http://localhost:5000/api/contact -H "Content-Type: application/json" -d "{}"   # expect 400 + errors[]
```

### L.2 Where to edit common things

| Change | File |
|---|---|
| Pain points, steps, personas, FAQs, challenge options, feature lists | `src/data.js` |
| Hero headline, stat cards, nav items | `src/components/Hero.jsx` |
| Sub-page nav items | `src/components/SiteHeader.jsx` |
| Form fields, interest options, validation messages, success text | `src/components/EarlyAccessForm.jsx` |
| Server validation messages, email subjects/templates, recipient fallback | `server/server.js` (`validateContact`, `/api/contact`) |
| Notification recipient | `EMAIL_TO` env var |
| App Store / Google Play links | `src/components/PromoBanner.jsx` and `src/components/ui/CinematicFooter.jsx` |
| Social links, footer text, © year | `src/components/ui/CinematicFooter.jsx` |
| Contact email on legal pages | `src/pages/PrivacyPolicy.jsx`, `src/pages/DeleteAccount.jsx`; FAQ answer in `src/data.js` |
| Images | `public/` (bump the `?v=` query in the referencing file to bust caches) |
| Global styles / animations | `src/index.css`, component `.css` files |
| Page title / meta description | `index.html` |
| Sitemap / robots | `public/sitemap.xml`, `public/robots.txt` |
| Hero video URL | `HOW_IT_WORKS_VIDEO` in `Hero.jsx` |
| Sheet columns | `google-apps-script/Code.gs` (`HEADERS` + `appendRow` order) **and** `appendToGoogleSheet` in `server.js` |

### L.3 Extending the site

- **New page:** create `src/pages/X.jsx`, add `const X = lazy(() => import('./pages/X.jsx'))` and a `<Route>` in `src/main.jsx`; use `SiteHeader` + `CinematicFooter`; add the URL to `public/sitemap.xml`. The server's SPA fallback already serves it.
- **New home-page section:** create a component, then in `App.jsx` add a `lazy()` import and a `<LazyMount><Suspense fallback={null}>…</Suspense></LazyMount>` block at the right position; give the `<section>` an `id` and `scrollMarginTop: 70` if it needs a nav link.
- **New component:** place it in `src/components/` (or `ui/`), use `useResponsive` for breakpoints and respect `prefers-reduced-motion`.
- **New API endpoint:** add `app.get/post(...)` in `server/server.js` **before** the `dist` static/fallback block (otherwise `GET *` would swallow it); call it from the frontend with a relative `/api/...` path; update `public/openapi.yaml` and `public/docs/api.md`; add `methods` to the CORS config if a non-POST cross-origin call is needed.

### L.4 Known limitations, inconsistencies, unused code

| Item | Detail |
|---|---|
| Stale `#demo` link | `HOMEPAGE_MARKDOWN` in `server.js` still says `https://dermascope.ai/#demo`; the anchor was renamed to `#early-access` in commit `1fef911` |
| Success message vs. confirmation email | UI promises contact "within 2 business days"; the email says "as soon as Early Access becomes available". The UI also claims a confirmation was sent even if that best-effort send failed |
| Client/server message mismatch | Phone, interest and consent messages differ (E.1.1) |
| `EMAIL_SECURE` ignored | `.env.example` documents it, code hard-codes `secure:false` |
| Contact email casing | FAQ says `info@Dermascope.ai`; legal pages use `info@dermascope.ai` |
| Hard-coded year | Footer "© 2026" is static (emails compute the year dynamically) |
| No 404 route | Unknown paths render blank |
| Unused components | `Navbar.jsx`, `TrustedBy.jsx`, `ui/PhoneMockup.jsx`; `BattleWithAI.jsx` (commented out); `DisplayCards` imported but not rendered; `AngleFeature` and `angleCards` in `WhyDermaScope.jsx` unused |
| Unused data exports | `heroStats`, `angles`, `roleOptions`, `navLinks` (`dermCases` only used by the disabled quiz) |
| Missing asset | `HowItWorks.jsx` local `PhoneMockup` references `/phone-report.png`, which is not in `public/` (code path unreachable: all steps are `type: 'image'`) |
| Unused assets | All `*.avif` files, `app.png`, `app-store-badge.svg`, `google-play-badge.png`, `Clinical Workflow1.webp` |
| Unused dependency | `react-ga4` |
| Disabled UI | "Watch Video" button and "Trusted by" marquee commented out in `Hero.jsx` |
| Comment drift | `FloatingEarlyAccess.jsx` says "left, vertically centered on desktop"; code positions it bottom-left |
| Logout unused | `POST /api/operator/logout` has no UI |
| Scratch scripts in repo root | 20 `_*.mjs` Playwright scripts are committed; Playwright is not a declared dependency |
| Ephemeral storage | `server/data/*` resets on Railway redeploys without a volume |
| Untracked local files | `DermaScope Landing*.html` standalone exports (gitignored) |

### L.5 Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Form shows "Could not reach the server…" in dev | API not running | Run `npm start` alongside `npm run dev` |
| Form shows "Failed to send email. Please try again." | SMTP misconfigured / unreachable | Check `EMAIL_*` vars; look for "SMTP connection error" at startup and "Nodemailer error" in logs |
| SMTP fails on port 465 | `secure:false` hard-coded | Use port 587 (STARTTLS) or change the code |
| Notification arrives at the fallback address | `EMAIL_TO` unset | Set `EMAIL_TO` |
| No applicant confirmation email | Best-effort send failed (logged "Confirmation email error") or spam filtering | Check logs and SPF/DKIM for `EMAIL_USER`'s domain |
| No row in Google Sheet | URL unset, timeout, wrong secret, Apps Script not redeployed | Check logs for "GOOGLE_SHEETS_WEBAPP_URL not set", "Google Sheets append failed/error/unexpected response"; see `google-apps-script/README.md` |
| Refreshing `/privacy-policy` returns 404 | `dist/` missing when the server started | Run `npm run build` before `npm start` |
| `GET /api/admin/submissions` empty after deploy | `server/data` not persistent | Mount a volume or rely on Google Sheets |
| Agents' identity assertions stop working after redeploy | Ephemeral RS256 key | Set `OAUTH_SIGNING_*_KEY_PEM` |
| `/login` always "Incorrect password." | `OPERATOR_EMAIL`/`OPERATOR_PASSWORD` unset | Set both and restart |
| `/#early-access` deep link lands at top | Section chunk not yet mounted | Handled by `useHashScroll`; verify the section `id` is unchanged |
| Old image still shown after replacement | Browser/CDN cache (30-day `max-age` on public files) | Bump the `?v=` query string |

---

## M. External Services & Integrations

| Service | Purpose | Integrated in | Configuration | Required for the site to work? |
|---|---|---|---|---|
| SMTP mail server (provider not identified) | Notification + confirmation emails | `server/server.js` | `EMAIL_HOST/PORT/USER/PASS`, `EMAIL_TO` | **Yes** for form submissions (otherwise 500) |
| Google Apps Script + Google Sheets | Submission mirror | `server/server.js`, `google-apps-script/Code.gs` | `GOOGLE_SHEETS_WEBAPP_URL`, `GOOGLE_SHEETS_SECRET`, `SHARED_SECRET` | No |
| Google Tag Manager | Tag management / analytics | `index.html` | Container `GTM-MD6Z8QML` | No |
| Google Fonts | Outfit and Poppins | `index.html` | — | No (falls back to system fonts) |
| Cloudflare R2 | Hosts the "How It Works" video (`pub-e511adfe5e1a4ce4917d8efdafa8dbec.r2.dev/DermaScope.mp4`) | `Hero.jsx`, `VideoModal.jsx` | — | No (trigger currently hidden) |
| Flag images (react-international-phone `FlagImage`) | Country flags in the form | `EarlyAccessForm.jsx` | — | No (cosmetic) |
| Apple App Store | App download (`apps.apple.com/app/id6787643958`) | `PromoBanner.jsx`, `CinematicFooter.jsx` | — | No |
| Google Play | App download (`com.dermascopeai.app`) | `PromoBanner.jsx`, `CinematicFooter.jsx` | — | No |
| Facebook, Instagram, X, LinkedIn | Social profile links | `CinematicFooter.jsx` | — | No |
| Railway | Hosting | Comments, docs, git history | Dashboard env vars | Yes (production) |
| Cloudflare (DNS/proxy) | DNS, TLS termination | `docs/agent-readiness.md`, comments | Cloudflare dashboard | Yes (production) |
| Firebase, OpenAI | Named in the Privacy Policy (mobile app); **not integrated in this website** | `PrivacyPolicy.jsx` (text and links only) | — | No |

---

## N. Implementation Status Summary

| Feature | Status |
|---|---|
| Home page with 10 content blocks (Hero → Footer) | Implemented |
| Privacy Policy page | Implemented |
| Delete Account page (mailto only) | Implemented |
| Operator login / claim pages | Implemented |
| 404 page | Not implemented |
| Responsive desktop/tablet/mobile layouts | Implemented |
| Desktop + mobile navigation, deep-link handling | Implemented |
| Early Access form (3 steps, validation) | Implemented |
| Floating Early Access drawer | Implemented |
| Internal notification email | Implemented |
| Applicant confirmation email | Implemented (best-effort) |
| Google Sheets mirror | Implemented (optional, needs config) |
| Local submissions store | Implemented (non-persistent on Railway) |
| Spam protection (CAPTCHA/honeypot/rate limit) on the form | Not implemented |
| OAuth 2.0 admin API + discovery | Implemented |
| auth.md agent registration + claim ceremony | Implemented |
| Operator logout UI | Not implemented (endpoint only) |
| MCP server + server card + AI catalog | Implemented |
| WebMCP browser tool | Implemented |
| Web Bot Auth signing | Implemented |
| Markdown homepage digest | Implemented (contains a stale `#demo` link) |
| Google Tag Manager | Implemented |
| GA4 (react-ga4) | Not implemented (removed; dependency left over) |
| Open Graph / canonical / structured data | Not implemented |
| Sitemap / robots / llms.txt | Implemented |
| Security headers / CSP | Not implemented |
| Video lightbox | Partially implemented (hidden) |
| "Trusted by" marquee | Not implemented (disabled) |
| "Live Battle with AI" quiz | Not implemented (disabled) |
| Accessibility (ARIA, keyboard, reduced motion) | Implemented (no focus trap) |
| Automated tests / linting / CI | Not implemented |
| Internationalisation | Not implemented |
