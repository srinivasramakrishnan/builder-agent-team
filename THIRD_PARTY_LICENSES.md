# Third-Party Licenses & Attributions

This repository is licensed under the [MIT License](./LICENSE). Every skill in `skills/` is hand-tailored Markdown; no external code or install scripts were copied or executed.

The following open-source repositories informed the patterns, guardrails, and structure of these skills:

| Repository | License | Skills Informed & Patterns Adapted |
| :--- | :--- | :--- |
| [wshobson/agents](https://github.com/wshobson/agents) | MIT | `security-bharat` (`security-auditor` & `protect-mcp` governance format), `android-pavi` (`mobile-android-design` Material 3 & Jetpack Compose), `orchestrator-amy` (workflow composition), and least-privilege frontmatter structure. |
| [bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/bmad-method) | MIT | `qa-veena` (`TEA` risk-based test architect & release-gate structure), `security-bharat` (`SECURITY.md` threat-model scoping), `orchestrator-amy` (`BMad Loop` gated build-review-verify cycles), and named specialist personas producing specs before code (`pm-srini`, `architect-ram`, `designer-ellie`). |
| [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) | MIT | `android-pavi` (`kotlin-specialist.md` Kotlin/Gradle discipline), and role-based `tools:` allowlist scoping across all skills (e.g., strictly read-only `Read, Glob, Grep` for `security-bharat`, `critic`, and `orchestrator-amy`). |
| [twostraws/SwiftUI-Agent-Skill](https://github.com/twostraws/swiftui-agent-skill) | MIT | `ios-jessica` (`SwiftUI Pro` guardrails: deprecated-API avoidance, structured concurrency, accessibility, and performance). |
| [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) | MIT | `qa-veena` (conceptual inspiration for the adversarial Reality Checker mindset; loose tool defaults were not adopted). |
| [open-gsd/gsd-core](https://github.com/open-gsd/gsd-core) *(formerly `gsd-build/get-shit-done`)* | MIT | Durable charter and stage-gate discipline (`pm-srini`, `architect-ram`, `orchestrator-amy`). |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | — | YAGNI architectural discipline in `architect-ram`. |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) & [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills) | — | Design-system rigor and anti-slop critique in `designer-ellie`. |
| [anthropics/skills](https://github.com/anthropics/skills) | — | Portable `SKILL.md` frontmatter format. |
