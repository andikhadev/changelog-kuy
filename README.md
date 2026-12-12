# changelog-kuy

An interactive CLI that writes your changelog in the [Keep a Changelog](https://keepachangelog.com) format. It asks you what changed, groups each change by type, and adds a release using the version in your `package.json`.

## Install

```bash
npm install --save-dev @andikhadian/changelog-kuy
```

Or run it once without installing:

```bash
npx @andikhadian/changelog-kuy
```

## Usage

Bump the version in `package.json` first, then run the CLI from the project root:

```bash
npx @andikhadian/changelog-kuy
```

The CLI asks three things for each change:

```
Changelog Generation

Change Types:
1. Added
2. Changed
3. Removed
4. Fixed
5. Deprecated
6. Security
Choose change type, Please type number: 1
Describe the change (eg: New Home UI): New checkout page
OK!
Add more log? Please type [y/n]: n
✅ Changelog from 1.2.0 has been created!
```

You can also add it as a script:

```json
{
  "scripts": {
    "changelog": "npx @andikhadian/changelog-kuy"
  }
}
```

## Output

Changelogs are split per minor version and saved in a `changelogs/` folder:

```
changelogs/
├── 1.1.x.md
└── 1.2.x.md
```

If the file for that minor version already exists, the new release is added to it. Version `1.2.0` and `1.2.3` both go to `1.2.x.md`.

Example `changelogs/1.2.x.md`:

```markdown
# Changelog

All notable changes to 1.2.x version will be documented in this file.

## 1.2.0 - 2026-12-12

### Added

- New checkout page

### Fixed

- Wrong total on the cart summary
```

## Change types

| Type | Use it for |
| --- | --- |
| Added | New features |
| Changed | Changes to existing features |
| Removed | Features that are gone |
| Fixed | Bug fixes |
| Deprecated | Features that will be removed soon |
| Security | Vulnerability fixes |

## Requirements

- Node.js
- A `package.json` with a `version` field in the folder where you run the CLI

## License

ISC
