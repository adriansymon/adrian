# Adrian Symon

**Defined by Purpose. Driven by Possibility.**

[Visit the portfolio](https://adriansymon.github.io/adriansymon/) · [GitHub](https://github.com/adriansymon) · [LinkedIn](https://www.linkedin.com/in/adriansymonsoco)

**Current approved version: 2.0 — Sculptural Glass Edition**

## About

Adrian Symon is the personal portfolio and parent identity of Adrian Symon Baquero Soco, an analytics professional, independent creator, outdoor explorer, photographer, and lifelong learner. It brings together professional experience, academic development, mountaineering, digital products, original games, and visual storytelling through one interconnected brand ecosystem.

The portfolio is guided by four core pillars: **Intelligence, Exploration, Creativity, and Growth**. Its purpose is to build intelligent systems, explore new perspectives, and create meaningful experiences.

## Brand ecosystem

The website connects five independently developed brand identities. Each brand maintains its own focus, website, and project roadmap while sharing the Adrian Symon parent identity.

| Brand | Focus | Website |
| --- | --- | --- |
| **Altitudian** | Outdoor exploration, expedition technology, trail mapping, and personal growth | [Explore Altitudian](https://adriansymon.github.io/altitudian/) |
| **Acadestian** | Education, academic technology, and research-oriented digital tools | [Explore Acadestian](https://adriansymon.github.io/acadestian/) |
| **Analytian** | Business analytics, reporting, workforce management, and business intelligence | [Explore Analytian](https://adriansymon.github.io/analytian/) |
| **Avenorian Studios** | Original games and interactive experiences | [Explore Avenorian Studios](https://adriansymon.github.io/avenorian/) |
| **Adrian Soco Photography** | Landscapes, aerial perspectives, outdoor portraits, and visual storytelling | [Explore Photography](https://adriansymon.github.io/photography/) |

## Project portfolio

Version 2.0 contains **23 project records across five brands**, expanding the eight-record catalog of Version 1.0. The catalog combines published applications, professional systems, interactive demonstrations, projects in development, a released browser game, and photography gallery previews.

| Brand | Projects | Current scope |
| --- | ---: | --- |
| Altitudian | 7 | Wayfinder, Waygrade, Waycast, Waypack, Wayguide, Waypoints, and Altitudian Intelligence |
| Acadestian | 2 | Trace and Switchback |
| Analytian | 9 | Operations and WFM analytics systems, Analytical Command Center, case studies, and planned data tools |
| Avenorian Studios | 2 | Trail & Hearth and Summit Calling: Friends of Baguashan |
| Adrian Soco Photography | 3 | High-Altitude Solitude, Patterns From Above, and Pocket Light & Everyday Frames |
| **Total** | **23** | |

The count excludes the five separate brand profile entries. Statuses reflect the approved Version 2.0 portfolio data, not an independent verification that every linked page is deployed or available. Applications and games are hosted in their respective repositories; this repository acts as a central discovery and portfolio hub.

## What's new in Version 2.0

### Design and experience

- A cinematic hero featuring coordinated light and dark artwork, with position-preserving fluid theme transitions and a fallback when WebGL is unavailable.
- A consistent frosted-glass visual language, including 16 embedded sculptural glass icons, restrained hover motion, and subtle floating animation for core pillars.
- An interactive brand ecosystem map with a refined brand information panel and direct website links.
- A horizontal brand-filter carousel with navigation controls, touch and keyboard navigation, and a hidden native scrollbar.
- Refined brand and project detail dialogs, consistent logo presentation, status indicators, and clear calls to action.
- Responsive layouts, including compact profile tiles, redesigned milestones, competencies, academic history with university logos, and a unified contact section.

### Content and functionality

- Expansion from three brands to five, including Analytian and Avenorian Studios, and direct links to the photography website.
- Project catalog expansion from eight records to 23, with brand filtering, text search, and status filtering.
- Dedicated My Story, Ecosystem, Portfolio, and Connect views alongside Home.
- Rewritten personal introduction and selected milestones reflecting professional, academic, creative, and outdoor development.
- English (US) and Traditional Chinese (Taiwan) language options, with locally remembered language and theme preferences.
- Accessible navigation and dialogs, keyboard controls, reduced-motion support, and a client-side contact form that opens a prepared email draft rather than submitting data to a server.

## Version history

| Version | Summary |
| --- | --- |
| **1.0 — Original Portfolio** | Established the Adrian Symon identity, hero, professional profile, competencies, education, three-brand ecosystem, eight-record project catalog, and contact section. |
| **2.0 — Sculptural Glass Edition** | Approved redesign introducing the five-brand ecosystem, 23-record catalog, bilingual interface, cinematic adaptive hero, expanded personal milestones, interactive brand navigation, and a refined frosted-glass design system. |

Version 2.0 is the approved visual baseline. Future releases will focus primarily on updating brand information, adding projects, maintaining links, and incorporating verified milestones rather than redesigning the site without a clear reason.

## Technology and deployment

The portfolio is a static, browser-based website built with native **HTML, CSS, and JavaScript**. Its graphics include embedded artwork, CSS animations, and a custom WebGL hero renderer with a non-WebGL fallback. Inter is loaded from Google Fonts when a network connection is available.

```text
adriansymon/
├── index.html       # Complete website, embedded assets, styles and browser logic
└── README.md        # Project overview, release history and maintenance guide
```

No package installation, build process, database, API key, or backend application is required for the portfolio itself.

### Run locally

Open `index.html` in a modern browser. For a local HTTP preview, optionally run the following command from the repository directory:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000/`. An internet connection is needed for external fonts and linked websites. The contact form relies on the visitor's configured email application.

### Publish on GitHub Pages

1. Place the approved `index.html` and this README at the repository root.
2. Commit the files to the publishing branch.
3. Set the Pages publishing source to the intended branch and root folder, if it is not already configured.
4. Verify the published site, both themes, both languages, mobile layouts, project filters, and external links.

## Maintenance and future updates

The website is intended to remain a stable home for the evolving Adrian Symon ecosystem. When a brand launches an application, releases a game, changes its website, or publishes new information:

- Update the relevant brand record in `BRANDS` and project entry in `ITEMS` within `index.html`.
- Maintain the corresponding project cards and both language strings, and confirm that displayed catalog counts and status filters are accurate.
- Verify destination URLs, project descriptions, status labels, and fallback behavior before publishing.
- Update the project totals and version history in this README when the catalog changes.
- Preserve the approved theme, brand marks, responsive layouts, and restrained motion unless a new design direction is intentionally approved.

## Credits and usage

Concept, independent brand development, portfolio content, and website direction: **Adrian Symon Baquero Soco**.

Brand marks, photography, and project content retain their respective ownership. Institutional logos identify the educational institutions represented in the portfolio. Third-party assets and their attributions are documented in the website's About & Credits dialog; separately hosted applications and games may carry their own terms or licenses. This README does not grant an open-source license to the website or brand assets.

For professional inquiries and brand-related communication, use the [Connect section](https://adriansymon.github.io/adriansymon/#contact) of the portfolio.
