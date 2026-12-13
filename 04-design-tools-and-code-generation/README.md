# Design Tools & Design-to-Code

These projects help inspect references, explore interfaces and accelerate implementation. They are tools for the development workflow, not dependencies that automatically belong inside VYLO.

## 1. Screenshot to Code

- **Repository:** https://github.com/abi/screenshot-to-code
- **Description:** Converts screenshots, mockups, Figma designs and screen recordings into editable frontend code.
- **Outputs:** HTML/CSS, HTML + Tailwind, React + Tailwind, Vue and other supported stacks.
- **Licence:** MIT.
- **VYLO use:** Useful for turning a visual reference into a rough starting point. Treat generated output as a draft: inspect layout, semantics, responsive behaviour, accessibility and interactions. Do not copy another marketplace's protected branding or assets.
- **Current prototype fit:** Can generate HTML/CSS, but generated output still needs to be merged carefully into the existing single `index.html`.

## 2. Open Lovable

- **Repository:** https://github.com/firecrawl/open-lovable
- **Description:** Open-source Firecrawl example that recreates websites as modern React applications through an AI coding workflow.
- **Technology:** React-based app; requires Node tooling, an AI provider key, Firecrawl and a sandbox provider configuration.
- **Licence:** MIT.
- **VYLO use:** Useful for studying how reference websites can be analysed and recreated as editable React code. Use only sites you have permission to inspect and respect site terms, copyright and access controls.
- **Important distinction:** This is a Firecrawl project, not the official Lovable product and not an official Lovable source-code release.
- **Current prototype fit:** Not a drop-in library for the existing HTML file. It is a separate development tool with setup and external service requirements.

## 3. Onlook

- **Repository:** https://github.com/onlook-dev/onlook
- **Description:** Open-source visual editor for working directly on a React codebase, with visual styling and AI-assisted editing.
- **Technology:** React-oriented code editor / desktop development tooling.
- **Licence:** Apache-2.0 for source code. Some icons, brand marks, artwork and sounds have separate rights; the repository documents asset restrictions.
- **VYLO use:** Potentially useful later if the project moves to a React codebase and visual editing would speed up iteration.
- **Current prototype fit:** Not a direct tool for the current plain HTML workflow. Check the current project version and supported platforms before installing.
