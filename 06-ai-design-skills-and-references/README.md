# AI Design Skills & Reference Collections

These resources guide AI coding agents toward better design decisions. They are not all executable libraries, and their output should always be reviewed against VYLO's own design system.

## 1. UI UX Pro Max

- **Repository:** https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- **Description:** AI skill providing searchable design intelligence for building UI/UX across multiple platforms.
- **Included guidance:** Searchable UI styles, colour palettes, font pairings and UX reasoning rules; the repository README currently advertises 80 styles and 194 reasoning rules.
- **Technology:** Agent skill with supporting data and scripts; Python 3.x is listed in the project setup.
- **Licence:** MIT.
- **VYLO use:** Useful as a structured design reference when asking an agent to plan screens, select patterns and evaluate visual decisions. Always override generic recommendations with VYLO's approved palette, typography, spacing and accessibility rules.
- **Current prototype fit:** Can inform prompts and design decisions; installing the skill is separate from adding code to the website.

## 2. Taste — Design DNA Extractor

- **Repository:** https://github.com/senlindesign/taste-skill
- **Description:** Claude Code skill that analyses a website and documents its design tokens and the reasoning behind its visual choices.
- **Outputs:** A human-readable design map and structured JSON describing visual patterns and design rationale.
- **Technology:** Claude Code skill; README also mentions Gemini CLI support and Playwright MCP as a requirement.
- **Licence:** MIT.
- **VYLO use:** Particularly useful for studying why a reference feels premium, not just extracting its colours and font sizes. Analyse several references, then make an original VYLO design decision rather than cloning one site's identity.

## 3. Awesome Claude Design

- **Repository:** https://github.com/rohitg00/awesome-claude-design
- **Description:** Community-curated collection of Claude Design-related design prompts, aesthetic families, DESIGN.md examples, remix recipes, skills and teardown references.
- **Technology:** Reference collection and prompt resources.
- **Licence:** Verify the repository's current licence and the licence of each linked asset or resource before reusing content. Listing is reference-only.
- **VYLO use:** Browse for visual directions and prompt inspiration. Treat community claims and examples as unverified until checked against their original sources.
- **Important:** This is an independent community collection, not an official Anthropic repository or product.

## How to use these with VYLO

1. Start with VYLO's own design system and screen requirements.
2. Use a skill to research options or critique the design, not to replace the brief.
3. Ask for a rationale for layout, typography, spacing, colour and interaction decisions.
4. Reject generic patterns that do not suit a marketplace.
5. Verify generated code, accessibility, responsive layouts and real interactions.
