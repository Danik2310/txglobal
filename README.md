# TX Global — US Company Formation Landing Page

> Bilingual corporate landing page for a US company formation and compliance services firm. Fully responsive single-page React application with multilingual support (EN/ES), Framer Motion animations, pricing plans, entity comparison, US state comparison, and an interactive video section.

** Private codebase — developed under client confidentiality agreement.**

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-txglobalc.com-112883?style=for-the-badge)](https://txglobalc.com)

---

## Project Overview

TX Global is a professional services company that helps international entrepreneurs open LLCs and C Corporations in the United States. The landing page was built to attract and convert clients by clearly presenting the company's services, pricing plans, entity type comparisons (LLC vs. C Corp), US state comparisons for registration, and a streamlined contact section with multiple channels.

The site is fully bilingual (English and Spanish) with a live language switcher, and uses Framer Motion throughout for polished entrance and scroll animations.

---

## Key Features

- **Bilingual content (EN/ES)** — Full i18n implementation with `react-i18next`, persistent language preference via `localStorage`, and an animated toggle switcher with spring transitions
- **Framer Motion animations** — Entrance animations on every section using `initial/whileInView` with staggered delays, plus scale and opacity transitions on the hero
- **Pricing plans section** — Three tiered plans (Starter $877 / Essential $2,327 / Scale $5,147) with feature lists, original price strikethrough, and WhatsApp CTA buttons
- **Entity comparison** — Side-by-side LLC vs. C Corporation comparison cards with feature highlights over a parallax background image
- **US State comparison** — Breakdown of 5 states (Wyoming, Florida, Delaware, Texas, New Mexico) with registration fees and key characteristics
- **Business video section** — Autoplay `.webm` video with `IntersectionObserver`-based playback control and a mute/unmute toggle that appears only when the video is in viewport
- **Timeline section** — Animated vertical timeline showing the company formation process steps
- **Contact section** — Five contact channel cards (WhatsApp, Instagram, X/Twitter, Email, Telegram) with direct links
- **Testimonials** — Client testimonials section
- **Services included** — Breakdown of what's included across plans
- **About Us & Support sections** — Company background and support highlight
- **Animated text component** — Custom text animation component for hero headings
- **Language transition wrapper** — Smooth content transition on language change
- **PWA-ready** — Web App Manifest, favicons, sitemap, robots.txt

---

## Tech Stack

### Frontend
![React](https://img.shields.io/badge/React_18-61DAFB?style=flat&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat&logo=tailwind-css&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=flat&logo=framer&logoColor=white)

### UI & Components
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=flat&logo=shadcnui&logoColor=white)
![Radix UI](https://img.shields.io/badge/Radix_UI-161618?style=flat&logo=radix-ui&logoColor=white)

### Key Libraries
| Library | Purpose |
|---|---|
| `react-i18next` + `i18next` | Full EN/ES internationalization with localStorage persistence |
| `framer-motion` | Scroll-triggered and entrance animations throughout |
| `react-bootstrap-icons` | UI iconography |
| `embla-carousel-react` | Carousel components |
| `react-hook-form` + `zod` | Form validation |
| `@tanstack/react-query` | Server state management |
| `sonner` | Toast notifications |

### Infrastructure & Deploy
![GoDaddy](https://img.shields.io/badge/GoDaddy-1BDBDB?style=flat&logo=godaddy&logoColor=black)
![cPanel](https://img.shields.io/badge/cPanel-FF6C2C?style=flat&logo=cpanel&logoColor=white)

- Hosted on **GoDaddy Hosting with cPanel**
- **SSL configured** on the main domain
- **PWA manifest** and favicon set configured for all platforms

---

## Project Architecture

```
src/
├── components/
│   ├── Hero                   # Hero with animated text, feature cards, and CTA
│   ├── BusinessSection        # Video section with IntersectionObserver + mute toggle
│   ├── Pricing                # Three-tier pricing plans with WhatsApp CTA
│   ├── EntityComparison       # LLC vs. C Corp cards over parallax background
│   ├── StatesComparison       # 5 US states with fees and descriptions
│   ├── TimelineSection        # Animated formation process timeline
│   ├── ServicesIncluded       # Included services breakdown
│   ├── Testimonials           # Client testimonials
│   ├── AboutUs                # Company background section
│   ├── SupportSection         # Support highlight
│   ├── Contact                # 5-channel contact cards
│   ├── Navbar                 # Responsive navbar with language switcher
│   ├── LanguageSwitcher       # Animated EN/ES toggle with spring transition
│   ├── LanguageTransitionWrapper  # Content fade on language switch
│   ├── AnimatedText           # Custom text entrance animation component
│   ├── NavLink                # Smooth scroll nav link component
│   └── Footer
├── pages/
│   ├── Index                  # Single landing page — all sections
│   └── NotFound
└── assets/
    ├── open-company.webm      # Business section background video
    ├── hero-image.jpg
    ├── team-collaboration.jpg
    ├── business-person.jpg
    ├── business-woman.jpg
    └── cta-background.png
```

---

## Multilingual Implementation

The site supports **English and Spanish** with a custom animated language switcher in the navbar:

- All content managed via `i18next` translation keys across `en.json` and `es.json` locale files
- Language preference persisted in `localStorage` and restored on page load
- The switcher uses a **spring-animated sliding pill** (Framer Motion) that transitions between the ES 🇪🇸 and EN 🇺🇸 flags
- A `LanguageTransitionWrapper` component adds a fade transition when content switches between languages

---

## Video Section — Technical Detail

The `BusinessSection` component features an autoplay `.webm` video with smart playback control:

- `IntersectionObserver` (threshold: 0.5) tracks when the video enters the viewport
- The mute/unmute button renders **only when the video is in view**, reducing UI clutter
- On unmute, the video restarts from the beginning and resumes playback for a clean audio experience
- Fully accessible with `aria-label` on the toggle button

---

## Page Sections

| Section | Description |
|---|---|
| Hero | Headline, description, feature cards, CTA buttons |
| Business | Autoplay video with mute control + company pitch |
| Entity Comparison | LLC vs. C Corp side-by-side over parallax background |
| States Comparison | Wyoming, Florida, Delaware, Texas, New Mexico |
| Timeline | Animated step-by-step company formation process |
| Services Included | What's included in every plan |
| Pricing | Starter / Essential / Scale plans with WhatsApp CTA |
| Testimonials | Client testimonials |
| About Us | Company background |
| Support | Support availability highlight |
| Contact | WhatsApp, Instagram, X, Email, Telegram |

---

## My Role

Full frontend development. The visual design was provided by the client; my responsibilities included:

- Translating the design into a fully responsive React + TypeScript application
- i18n architecture and implementation for EN/ES bilingual support
- Framer Motion animation system across all sections
- Video section with IntersectionObserver and audio control
- Pricing, entity comparison, and state comparison components
- GoDaddy hosting setup, domain configuration, and SSL

---

## Timeline

**~2 weeks** of development (December 2025).

---

## Contact

Interested in seeing more projects or working together?

[![Portfolio](https://img.shields.io/badge/Portfolio-melvin--dev.vercel.app-112883?style=for-the-badge)](https://melvin-dev.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Melvin_Añez-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/melvin-a%C3%B1ez-berrio-897168164/)
[![GitHub](https://img.shields.io/badge/GitHub-danik2310-181717?style=for-the-badge&logo=github)](https://github.com/danik2310)

---

*Developed under client confidentiality agreement. Source code is not publicly available.*