# NeoDOS NXP package repository

Signed NXP1 packages and the NXI1 repository index for NeoGet.

Raw base URL:

```
https://raw.githubusercontent.com/NeoDOS-Project/neodos-packages/main
```

Public signing key (64 hex, key id `e7347a32`):

```
389bd60cd0d2056c3fe63aee278aae67c3c7ea326c5cf1aa70faf72a568739f2
```

Configure in NeoDOS:

```
neoget /REPO /ADD /NAME:github /URL:https://raw.githubusercontent.com/NeoDOS-Project/neodos-packages/main /KEY:389bd60cd0d2056c3fe63aee278aae67c3c7ea326c5cf1aa70faf72a568739f2
neoget /UPDATE
```

The `/KEY` option is required on images that do not ship this public key; it
pins the repository to that key. The key replaces the previous development
test key (key rotation).

## Packages

- `org.neodos/tzdata` 2026.6.0 — IANA tzdata 2026f (`kind = "data"`)
- `org.neodos/datetime` 0.3.0 — date/time and timezone CLI
- `org.neodos/neoget` 0.2.1 — package manager (side-by-side update)
- `org.neodos/neoedit` 0.1.2 — text editor
