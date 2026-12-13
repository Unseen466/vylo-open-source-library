

## 2. Cloudflare Security Audit Skill

- **Repository:** https://github.com/nightmaregaming6969-art/cloudflare-security-audit-skill
- **Description:** Coding-agent skill for structured, multi-phase security reviews: reconnaissance, coverage-led hunting, independent validation, structured findings and reporting. Its README describes it as derived from the approach behind Cloudflare's vulnerability-discovery harness; this fork is not itself an official Cloudflare repository.
- **Technology:** Agent skill with Node.js validators and an environment that supports isolated agents. The documented workflow requires an OS-enforced sandbox for running target-controlled code, with external networking disabled and resource limits enforced.
- **Licence:** MIT (LICENSE inspected).
- **VYLO use:** High-value candidate for a security review before production launches and after major auth, database, upload, messaging or payment changes. Run only in a properly isolated environment and review findings manually.
- **Reuse decision:** Adapt after review. Never treat an automated report as proof that VYLO is secure, and never run untrusted target code on a developer's unsandboxed machine.
