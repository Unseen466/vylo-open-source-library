# VYLO Open Source Library — Master Catalogue

A curated collection of open-source projects, UI components, design systems and developer tools that can help us build VYLO.

This library is a research and reuse catalogue. A project being listed here does **not** mean its code is automatically approved for copying or redistribution.

## Categories

| ID | Category | What belongs here |
|---|---|---|
| 01 | Design systems | Design languages, tokens, typography and UI foundations |
| 02 | Ecommerce & marketplaces | Storefronts, marketplace interfaces and commerce flows |
| 03 | UI components | Buttons, cards, forms, modals, menus and reusable patterns |
| 04 | Animations & motion | Transitions, micro-interactions and motion utilities |
| 05 | Product displays | Product cards, galleries, zoom, carousels and detail layouts |
| 06 | Navigation & search | Search, filters, menus, breadcrumbs and navigation |
| 07 | Icons & illustrations | Icon sets, SVG resources and illustrations |
| 08 | Mobile UI | Bottom navigation, sheets, responsive and touch patterns |
| 09 | Dashboards & seller tools | Analytics, inventory, seller and admin interfaces |
| 10 | Typography & fonts | Open-source typefaces and typography resources |
| 11 | Utilities & libraries | Useful HTML, CSS and JavaScript libraries |
| 12 | Inspiration & references | Exceptional interfaces and websites worth studying |
| 13 | Design tools & code generation | Screenshot-to-code, visual editors and website recreation tools |
| 14 | UI libraries & design systems | Framework-based component libraries and visual patterns |
| 15 | AI design skills & references | Agent skills, design analysis and prompt collections |
| 16 | Testing & quality | Browser automation, end-to-end testing and quality checks |
| 17 | Developer tools & agent workflows | Coding agents, local harnesses, editing workflows and developer utilities |
| 18 | AI media generation | Image/video generation systems and model-provider integrations |

## Repository entry template

Use this template for every project added to the catalogue:

### [Project name](GitHub URL)

- **Category:**
- **Description:**
- **Key features:**
- **Technology:**
- **Vanilla HTML/CSS/JavaScript compatibility:** Yes / Partial / No
- **Dependencies / build requirements:**
- **Licence:**
- **Maintenance:** Active / Slow / Archived / Unknown
- **Potential VYLO use:**
- **Reuse decision:** Reference only / Adapt after review / Approved for reuse
- **Notes:**

## Review standards

1. Prefer maintained, documented projects with clear source code.
2. Prioritise production compatibility with VYLO's React + TypeScript architecture.
3. Record the exact licence and inspect its conditions before copying, modifying or redistributing code or assets.
4. Preserve attribution and required licence notices.
5. Do not copy entire websites or another product's branding.
6. Adapt selected patterns to VYLO's own design system and accessibility requirements.
7. Check dependencies, security posture, browser support and mobile behaviour.
8. Avoid duplicates, abandoned projects and low-quality collections.
9. Never add a library because it is popular; require a clear product or engineering reason.
10. Never claim a project has been tested unless it has.

## VYLO compatibility priorities

- Production direction: proper React + TypeScript application with a build pipeline, routing, reusable components, tests and backend integration.
- The existing single-file prototype is a reference for existing functionality and visual decisions, not a technical constraint.
- See [VYLO Production Architecture](VYLO-PRODUCTION-ARCHITECTURE.md) for the recommended stack, structure, security, internationalisation and delivery phases.
- Evaluate every library against the production architecture; do not reject useful tools solely because they do not run in a standalone HTML file.
- Visual direction: premium, clean, product-led, accessible and responsive.
- Brand: VYLO's own emerald/mint identity; do not copy another brand's visual identity.
