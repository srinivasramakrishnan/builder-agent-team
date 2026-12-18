# Builder Agent Team

A reusable, project-agnostic **10-agent software builder roster** for Google Antigravity, designed around spec-driven delivery, strict least-privilege tool boundaries, and stage-gate verification.

## Roster

| Persona | Skill | Role | Access Scope |
| :--- | :--- | :--- | :--- |
| **Amy** | `orchestrator-amy` | Team Orchestrator (Stage Gates & Loops) | Read-only coordinator |
| **Srini** | `pm-srini` | Product Manager | `docs/` only |
| **Ram** | `architect-ram` | Systems Architect | `docs/architecture/` only |
| **Ellie** | `designer-ellie` | Product Designer & Design System Steward | `design/`, `docs/design/` only |
| **Zack** | `gamedesigner-zack` | Interactive & Game Designer | `docs/specs/`, `docs/design/` only |
| **Critic** | `critic` | Brutal Playability & UX Critic | Strictly read-only |
| **Jessica** | `ios-jessica` | Native iOS Engineer | iOS source, packages & tests |
| **Pavi** | `android-pavi` | Native Android Engineer | Android source, Gradle & tests |
| **Veena** | `qa-veena` | Test Architect & Reality Checker | Read-only + test execution |
| **Bharat** | `security-bharat` | Security & Privacy Auditor | Strictly read-only |

## Central Setup (Single Source of Truth)

1. Clone this repository once on your machine:
   ```bash
   git clone https://github.com/srinivasramakrishnan/builder-agent-team.git ~/Documents/Projects/builder-agent-team
   ```
2. Register `skills/` globally in `~/.gemini/config/skills.json`:
   ```json
   {
     "entries": [
       {
         "path": "~/Documents/Projects/builder-agent-team/skills"
       }
     ]
   }
   ```

Every project you open will automatically discover all 10 skills with zero duplication.

## Supplying Project-Specific Context

Skills in this repo are intentionally **domain-agnostic**. Each project provides its own rules, product mission, design guardrails, and paths via:
- `AGENTS.md` at the project root (automatically loaded by Antigravity)
- `docs/PROJECT.md` for active roadmap and stage gates
- Optional per-project overrides in `<project>/.agents/skills/<name>/SKILL.md` (workspace skills take precedence over global skills).

## License & Third-Party Attributions

- Licensed under the [MIT License](./LICENSE).
- Pattern attributions and upstream open-source references are documented in [THIRD_PARTY_LICENSES.md](./THIRD_PARTY_LICENSES.md).
