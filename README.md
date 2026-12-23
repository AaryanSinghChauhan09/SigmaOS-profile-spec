# SigmaOS-profile-spec

JSON schema specification for SigmaOS system profiles.

## Purpose

Defines the schema for declarative system profiles that describe which components (kernels, themes, package managers, init systems) are enabled on a SigmaOS system.

## Schema

The profile is a JSON object with:

- `name` (required) — Profile name
- `parent` (optional) — Parent profile to inherit from
- `components` (required) — Object mapping component names to their configuration

Each component entry requires:
- `name` — Component name
- `kind` — Component type (kernel, theme, package_manager, init, etc.)
- `version` — Component version
- `format` — Distribution format (auto, source, binary)
- `profile` (optional) — Profile-specific variant name

## Example

```json
{
  "name": "desktop",
  "parent": null,
  "components": {
    "kernel": {
      "name": "sigmaos-kernel-arch",
      "kind": "kernel",
      "version": "6.6.7",
      "format": "auto",
      "profile": "arch"
    },
    "theme": {
      "name": "sigmaos-theme-arch",
      "kind": "theme",
      "version": "1.0",
      "format": "source",
      "profile": "arch"
    },
    "pm": {
      "name": "sigmaos-pacman",
      "kind": "package_manager",
      "version": "1.0.0",
      "format": "source"
    }
  }
}
```

## Usage

Profiles are consumed by `sigmaos-system-profile` for declarative configuration and by the installer for component selection.

## What's next

- Declared next milestone: Profile migration tools
- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- [SigmaOS-system-profile](https://github.com/AaryanSinghChauhan09/SigmaOS-system-profile) — Profile resolver
- [SigmaOS-live-installer](https://github.com/AaryanSinghChauhan09/SigmaOS-live-installer) — Installation wizard
