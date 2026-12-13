# Developer Tools, Agent Workflows & Security References

These projects support the people and agents building VYLO. They are not automatically dependencies of the deployed marketplace. Install only tools that fit the actual development workflow, and review their permissions before giving them access to code, credentials or local files.

## 1. Herk Edit Kit

- **Repository:** https://github.com/nateherkai/herk-edit-kit
- **Description:** Video-editing skill kit for Codex and Claude Code, built around HyperFrames. Its README describes workflows for cutting dead air, reviewing mistakes, planning a story and creating motion graphics.
- **Technology:** HyperFrames, GSAP and agent-driven editing workflows.
- **Licence:** MIT (repository LICENSE inspected).
- **VYLO use:** Could help create launch videos, product explainers and social promotional edits. It is a content-production workflow, not a marketplace UI library.
- **Reuse decision:** Adapt after review for internal creative production; check footage, music, font and generated-asset rights separately.

## 2. Magpie

- **Repository:** https://github.com/yetone/magpie
- **Description:** Desktop and local gateway application that pools AI provider plans/accounts and routes models to supported coding agents. It also describes local prompt-secret masking as an optional feature.
- **Technology:** Desktop app, local gateway, CLI/TUI/web UI and provider integrations; supports macOS, Windows, Linux, Docker and Termux according to its README.
- **Licence:** MIT (repository LICENSE inspected).
- **VYLO use:** Developer productivity only if the team legitimately uses multiple supported AI providers. It is not a VYLO runtime service.
- **Reuse decision:** Reference only. Review each provider's current terms and account rules before connecting subscriptions; do not assume that pooling or proxying a plan is permitted. Keep credentials local and do not route production customer data through it without a privacy/security review.

## 3. JasonHarness

- **Repository:** https://github.com/detroitshock/jason-harness
- **Description:** Repo-agnostic Claude Code hook/guardrail engine. Its README describes session briefs, memory-map pointers, destructive-shell-command guards, write-location checks and skill-precedence nudges.
- **Technology:** Claude Code plugin/hook setup with JavaScript modules and local Git-managed configuration.
- **Licence:** No LICENSE file was found at the inspected repository path; treat as unlicensed for reuse until the owner clarifies the terms.
- **VYLO use:** Potentially useful as a developer-workstation workflow reference, but it should not be installed into VYLO's production runtime. Its hooks and guardrails need independent security review before use.
- **Reuse decision:** Reference only; do not copy or redistribute code without licence clarification.

## 4. OpenMausBot

- **Repository:** https://github.com/milind-soni/OpenMausBot
- **Description:** Open-source desktop application for coordinating multiple local AI coding/assistant agents through a chat-style interface, with agent personalities, models, computer access and approval-oriented workflows described in its README.
- **Technology:** React 19, TypeScript and Electron; desktop builds for macOS, Windows and Linux are described by the project.
- **Licence:** Apache-2.0 (repository LICENSE inspected).
- **VYLO use:** Interesting reference for human-in-the-loop agent orchestration during development. It is not a component to embed in the marketplace.
- **Reuse decision:** Reference only; inspect permissions, tool execution boundaries and data handling before connecting it to any VYLO repository or account.

## 5. FancyScrollView

- **Repository:** https://github.com/setchi/FancyScrollView
- **Description:** Configurable, performant scroll-view and cell-animation package with snapping, infinite scrolling and programmatic navigation.
- **Technology:** Unity / C# package. It is not a React, browser or CSS scrolling library.
- **Licence:** Not confirmed in this review; inspect the repository's current licence and package terms before reuse.
- **VYLO use:** Not suitable for the VYLO web application. Keep only as a reference if a separate Unity project is ever developed.
- **Reuse decision:** Reference only; exclude from the VYLO web stack.

## 6. Sherlock

- **Repository:** https://github.com/sherlock-project/sherlock
- **Description:** OSINT username-search tool that checks whether a username appears across many public websites and services.
- **Technology:** Python command-line tool.
- **Licence / maintenance:** Could not verify repository contents, current licence or maintenance status through the connected GitHub retrieval during this review. Recheck the upstream repository before any use.
- **VYLO use:** Not a VYLO feature or dependency. Do not use it to profile marketplace users or automate searches against people. If ever considered for a legitimate security investigation, require a clear lawful purpose, minimisation and privacy review.
- **Reuse decision:** Excluded from the VYLO product; reference only pending verification.

## Selection rule

Agent tools can have broad access to source code, shell commands, credentials and external services. Use least-privilege accounts, isolated environments, scoped tokens and explicit approval for destructive or externally visible actions. A tool that helps developers does not automatically belong in the deployed product.
