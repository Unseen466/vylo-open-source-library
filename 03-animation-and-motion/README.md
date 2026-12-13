# Animation & Motion

Motion should make VYLO feel responsive and intentional. It should not slow down browsing or turn ordinary marketplace interactions into a showreel.

## 1. NudaUI

See [Design Systems & UI Components](../01-design-systems-and-components/README.md#2-nudaui).

- **Repository:** https://github.com/sgomez-dev/NudaUI
- **Useful areas:** Card hover, micro-interactions, navigation transitions, image effects, drawers, toasts, skeletons and reduced-motion-aware effects.
- **Technology:** CSS and vanilla JavaScript snippets; showcase site uses a modern framework.
- **Licence:** MIT for component code; brand assets and marketing content are not included in that permission.
- **VYLO use:** Reference and adapt selected effects after reviewing each snippet's source and accessibility.

## 2. Anime.js

- **Repository:** https://github.com/juliangarnier/anime
- **Description:** Lightweight JavaScript animation engine. Current v5 supports CSS, SVG, HTML, WebGL, WebGPU and Canvas2D objects, with a visual editor.
- **Useful areas:** Small UI transitions, animated SVG details, loading states, scroll-linked effects and timeline choreography.
- **Technology:** JavaScript ES modules; can be used without React.
- **Licence:** MIT.
- **VYLO use:** Candidate for the current single-HTML prototype if a specific interaction benefits from it. Keep effects restrained and test mobile performance.

## 3. Motion

- **Repository:** https://github.com/motiondivision/motion
- **Description:** Animation library for JavaScript, React and Vue; formerly known as Framer Motion.
- **Useful areas:** Gestures, springs, layout transitions, scroll-linked effects and component animation.
- **Technology:** JavaScript / React / Vue.
- **Licence:** MIT.
- **VYLO use:** More relevant to a future React application than the current standalone HTML prototype. Do not add it just for basic CSS transitions.

## 4. Theatre.js

- **Repository:** https://github.com/theatre-js/theatre
- **Description:** Visual motion-design editor and animation library for detailed, timeline-based web animation.
- **Useful areas:** High-fidelity hero sequences, SVG/DOM choreography and 3D scene animation.
- **Technology:** JavaScript; works with HTML/SVG and 3D libraries, including React integrations.
- **Licence:** Core package is Apache-2.0; the Studio editor package is AGPL-3.0. Check package-level terms before use.
- **Maintenance note:** The public repository README says active 1.0 development has temporarily moved to a private repository. Check current releases and package terms before depending on it.
- **VYLO use:** Reference for occasional brand/editorial moments, not routine marketplace UI.

## 5. React Three Fiber

- **Repository:** https://github.com/pmndrs/react-three-fiber
- **Description:** React renderer for Three.js, allowing declarative 3D scenes in React.
- **Useful areas:** Interactive 3D product previews, immersive campaign pages and experimental brand experiences.
- **Technology:** React, Three.js and TypeScript.
- **Licence:** MIT.
- **VYLO use:** Optional future enhancement only. It is not compatible with the current plain HTML setup without a React/Three.js build and would be excessive for ordinary product listings.

## Motion rules for VYLO

- Prefer CSS for simple hover, focus and state transitions.
- Use an animation library only when it materially improves a real interaction.
- Respect `prefers-reduced-motion`; provide a reduced or static alternative.
- Keep animation short, purposeful and performant on mid-range phones.
- Never delay product browsing, search, messaging or checkout for decorative animation.
