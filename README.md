# Adrian Symon

**Defined by Purpose. Driven by Possibility.**

[Visit the portfolio](https://adriansymon.github.io/adriansymon/) · [GitHub](https://github.com/adriansymon) · [LinkedIn](https://www.linkedin.com/in/adriansymonsoco)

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

## Features

- Central directory of independently developed brands, web applications, original games, professional systems, and photography collections.
- Interactive brand ecosystem and searchable project catalog with brand and status filters.
- Cinematic light and dark hero backgrounds, with fluid theme transitions and a frosted-glass visual identity.
- Responsive navigation, project and brand details, professional milestones, core competencies, education, and contact information.
- English (US) and Traditional Chinese (Taiwan) localization, with remembered theme and language preferences.
- Keyboard navigation, accessible dialogs, reduced-motion support, and a contact form that prepares an email draft.

The portfolio links to separately hosted projects and distinguishes published work, professional examples, projects in development, and gallery previews. The live catalog is the maintained source for project counts, status labels, descriptions, and destination links.

## Technology and deployment

The portfolio is a static, browser-based website built with native **HTML, CSS, and JavaScript**. Its graphics include embedded artwork, CSS animations, and a custom WebGL hero renderer with a non-WebGL fallback. Inter is loaded from Google Fonts when a network connection is available.

```text
adriansymon/
├── index.html       # Complete website, embedded assets, styles and browser logic
├── README.md        # Project overview and maintenance guide
└── CHANGELOG.md     # Version history and release changes
```

No package installation, build process, database, API key, or backend application is required for the portfolio itself.

### Run locally

Open `index.html` in a modern browser. For a local HTTP preview, optionally run the following command from the repository directory:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000/`. An internet connection is needed for external fonts and linked websites. The contact form relies on the visitor's configured email application.

### Publish on GitHub Pages

1. Place the approved `index.html`, `README.md`, and `CHANGELOG.md` at the repository root.
2. Commit the files to the publishing branch.
3. Set the Pages publishing source to the intended branch and root folder, if it is not already configured.
4. Verify the published site, both themes, both languages, mobile layouts, project filters, and external links.

## Release history and versioning

See the [changelog](CHANGELOG.md) for a chronological record of changes and [GitHub Releases](https://github.com/adriansymon/adriansymon/releases) for officially published versions.

The repository follows a consistent `MAJOR.MINOR.PATCH` versioning convention:

| Update | Version change | Examples |
| --- | --- | --- |
| Major | `X.0.0` | Significant redesign, structural changes, or major evolution of the site |
| Minor | `X.Y.0` | New features, new brand entries, or meaningful content expansion |
| Patch | `X.Y.Z` | Bug fixes, small layout refinements, and link or content corrections |

The README provides a stable project overview rather than a record of individual releases. Update it when the site's purpose, brands, documented features, deployment requirements, or other information described here changes. Record version-specific changes in the changelog and use GitHub Releases for published versions.

## Maintenance and future updates

- Update the relevant brand records in `BRANDS` and project entries in `ITEMS` within `index.html` whenever the ecosystem changes.
- Maintain corresponding project cards and both language strings; check the catalog counts, status filters, and destination links.
- Verify both themes, both language options, desktop and mobile layouts, navigation, and contact functionality before publishing.
- Keep the approved brand identity and design language consistent unless a new design direction is intentionally approved.
- Add a changelog entry for each release, group significant updates into a new version, and publish the corresponding GitHub Release when appropriate.

## Credits and usage

Concept, independent brand development, portfolio content, and website direction: **Adrian Symon Baquero Soco**.

Brand marks, photography, and project content retain their respective ownership. Institutional logos identify the educational institutions represented in the portfolio. Third-party assets and their attributions are documented in the website's About & Credits dialog; separately hosted applications and games may carry their own terms or licenses. This README does not grant an open-source license to the website or brand assets.

For professional inquiries and brand-related communication, use the [Connect section](https://adriansymon.github.io/adriansymon/#contact) of the portfolio.
