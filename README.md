# Shiny Computers Homebrew Tap

Homebrew formulae and casks maintained by Shiny Computers.

## Add The Tap

Add and trust the tap once before installing any package from it:

```bash
brew tap cbusillo/tap
brew trust cbusillo/tap
```

## Available Formulae

| Formula | Description | Platform |
| --- | --- | --- |
| `bd-to-avp` | Convert 3D Blu-ray video to Apple spatial video | Apple Silicon, macOS 14+ |

### `bd-to-avp`

The `bd-to-avp` formula installs the Apple Silicon command-line version of
[BD_to_AVP](https://github.com/cbusillo/BD_to_AVP) on macOS 14 or later.

```bash
brew install bd-to-avp
bd-to-avp --help
```

The formula intentionally omits the PySide6 GUI. Install the signed DMG from
the BD_to_AVP releases page for the desktop app. MakeMKV remains a separate
optional requirement for reading Blu-ray discs; existing MKV, MTS, and M2TS
sources do not require it.

## Repository Policy

Formula changes must pass audit, source installation, command tests, and
linkage checks before merge.
The same checks run on Launchplane train candidates. Renovate proposes
`bd-to-avp` release updates with the source archive URL and SHA-256.
Routine updates follow the shared Renovate schedule and release-age rules.
Security updates remain separate.

## Security reporting

Use the repository's [security policy](https://github.com/cbusillo/homebrew-tap/security/policy) to report a vulnerability.

Include the affected formula name.

### Supported versions

Security fixes target the current `main` branch. There are no separate
supported release lines.

### Scope

Relevant reports include:

- a formula downloading from an unexpected source or without checksum
  verification;
- install steps that change files outside the Homebrew prefix; and
- GitHub Actions supply-chain problems in this tap.

Problems in an installed program itself belong to that program's project,
for example [BD_to_AVP](https://github.com/cbusillo/BD_to_AVP/security).
Problems in Homebrew itself should go to Homebrew.
