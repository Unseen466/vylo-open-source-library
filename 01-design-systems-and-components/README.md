# Design Systems & UI Components

Curated UI libraries to inspect for reusable interface patterns and component behaviour.

## 1. Vanilla UI Kit

- **Repository:** https://github.com/vanilla-ui-kit/components
- **Website:** https://vanilla-ui-kit.github.io/
- **Category:** Vanilla JavaScript component library
- **Description:** Standalone, zero-dependency components designed for plain JavaScript projects.
- **Key features:** Date picker, toast notifications, tooltips, menus, modals, tabs, selects, command palette, forms, drawers, upload, pagination and more.
- **Technology:** Vanilla JavaScript, CSS; UMD and ESM distributions.
- **Vanilla compatibility:** Yes. Individual components can be loaded as standalone files without a build step.
- **Licence:** README states MIT. Confirm the current LICENSE file and notices before copying code into VYLO.
- **Maintenance:** Repository reports recent activity; recheck before adoption.
- **Potential VYLO use:** Toasts, accessible dialogs, drawers, dropdowns, tabs, autocomplete and form interactions.
- **Reuse decision:** Reference / evaluate individual components. Do not import the full kit by default.
- **Notes:** Headless mode and CSS variables may make it possible to adapt components to VYLO's own visual tokens. Test keyboard support, screen readers, mobile behaviour and style collisions before adoption.

## 2. NudaUI

- **Repository:** https://github.com/sgomez-dev/NudaUI
- **Website:** https://nudaui.dev/components
- **Category:** CSS and JavaScript micro-interactions
- **Description:** Large copy-paste library of framework-agnostic UI effects and components.
- **Key features:** Buttons, card hover states, navigation, notifications, skeletons, galleries, image effects, drawers, tabs, empty states and many animation patterns.
- **Technology:** Component snippets use CSS and vanilla JavaScript; showcase site uses Next.js, React, TypeScript and Tailwind.
- **Vanilla compatibility:** Yes, at the component-snippet level.
- **Licence:** MIT for component code. NudaUI name, branding and marketing-site copy remain creator property.
- **Maintenance:** Active at time of review; verify latest activity when selecting components.
- **Potential VYLO use:** Subtle hover states, transitions, image reveals, drawers, toast feedback and polished micro-interactions.
- **Reuse decision:** Adapt after review. Select restrained effects only; avoid flashy effects that conflict with VYLO's premium marketplace direction.
- **Notes:** Do not copy NudaUI branding or its marketing site. Respect reduced-motion preferences and preserve accessibility.

## Selection principles

- Prefer components that can be restyled with VYLO tokens.
- Avoid importing a full framework for one small interaction.
- Check component-level code and licence notices, not just the showcase website.
- Record the exact component and source file before any reuse.
