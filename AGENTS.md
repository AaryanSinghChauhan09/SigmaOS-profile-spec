# AGENTS — SigmaOS-profile-spec

JSON schema specification for SigmaOS system profiles.

Automated agents working on this component must:
- Keep the schema compatible with existing profile consumers.
- Follow JSON Schema draft-07 specification.
- Keep all documentation SigmaOS-native.
- Keep `COMPONENT.toml`, `README.md` (`## See Also`), and `tools-sigmaos.sh` up to date.

## Build & Test

```sh
# Validate schema
python3 -c "import json; json.load(open('schema.json'))"
```

## Rules

- GPL-3.0-or-later license.
- Schema must remain backward compatible.
- Component manifest: `COMPONENT.toml`.

## Repository Skill

- Read `.agents/skills/sigmaos-profile-spec-maintenance/SKILL.md` before changing code, tests, manifests, or documentation.
- Also load `~/.agents/skills/sigmaos-universal-component-maintenance/SKILL.md` (universal rules for all SigmaOS repos).
- Also load `~/.agents/skills/sigmaos-engineering-principles-extended/SKILL.md` (domain-specific rules).
- Also load `.agents/skills/sigmaos-debian-mint-parity/SKILL.md`, `.agents/skills/sigmaos-testing-and-verification/SKILL.md`, and `.agents/skills/sigmaos-docs-wiki-and-security/SKILL.md`.
