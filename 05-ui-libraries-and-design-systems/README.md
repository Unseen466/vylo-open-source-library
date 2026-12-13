# UI Libraries & Design Systems

These are component sources and design references. They are not interchangeable, and several require React, Tailwind or a build process. VYLO's current prototype is a single HTML file, so use these as references unless the stack is deliberately changed.

## 1. shadcn/ui

- **Repository:** https://github.com/shadcn-ui/ui
- **Description:** Composable, accessible components with thoughtful defaults. Source is added to your project so you can customise and own the implementation.
- **Technology:** React, TypeScript, Tailwind CSS and accessible component primitives.
- **Licence:** MIT.
- **VYLO use:** Excellent reference for component APIs, accessibility, dialogs, dropdowns, forms, command menus and consistent interaction states. A strong option for a future React component foundation.
- **Current prototype fit:** Not directly installable into a standalone HTML file; it uses React and a configured build environment.

## 2. Magic UI

- **Repository:** https://github.com/magicuidesign/magicui
- **Description:** Library of animated interface components and visual effects designed to complement shadcn/ui.
- **Technology:** React, TypeScript, Tailwind CSS and Motion.
- **Licence:** MIT.
- **VYLO use:** Browse selected examples for polished empty states, animated text, subtle backgrounds and high-quality interaction ideas. Keep VYLO's marketplace UI calmer and more product-focused than a component-demo gallery.
- **Current prototype fit:** Not vanilla-compatible as-is. Treat as visual reference until a React/Tailwind stack is in use.

## 3. React Three Fiber

See [Animation & Motion](../03-animation-and-motion/README.md#5-react-three-fiber) for the 3D renderer entry.

## Selection rule

Do not add a library because it is popular. Choose the smallest implementation that meets the requirement, preserves VYLO's design system and works with the actual project architecture.
