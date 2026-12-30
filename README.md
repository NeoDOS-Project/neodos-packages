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

System updates:

```
neoupdate /CHECK
neoupdate /INSTALL
neoupdate /ROLLBACK
neoupdate /STATUS
```

## Packages (22)

Core and data:

- `org.neodos/neoget` 0.2.3 — package manager (side-by-side update)
- `org.neodos/datetime` 0.3.0 — date/time and timezone CLI
- `org.neodos/tzdata` 2026.6.0 — IANA tzdata 2026f (`kind = "data"`)

Recommended applications (dependencies on `nxl-*` are resolved by NeoGet):

- `org.neodos/neocfg` 0.9.1 — NeoCfg control panel (`core = true`; `/REMOVE` requires `/FORCE`; About shows its version; Updates status panel)
- `org.neodos/neoupdate` 0.3.0 — NeoDOS Update CLI (`/CHECK`, `/INSTALL`, `/BASE` A/B kernel updates with runtime bootloader ABI/ELF preflight, `/BASE /ROLLBACK`, `/ROLLBACK`, `/STATUS` showing bootloader version/ABI, `/RECOVER`, `/HISTORY`, `/VERSION`; `core = true`)
- `org.neodos/base` 0.58.0 (release 2) — signed A/B kernel base package (`kind = "base"`, installs via `neoupdate /BASE` into the inactive ESP slot and publishes runtime bootloader metadata)
- `org.neodos/neotop` 0.1.2 — process and thread monitor
- `org.neodos/neocurl` 0.1.8 — HTTP/HTTPS client
- `org.neodos/nxlocale` 0.2.0 — locale manager
- `org.neodos/certctl` 0.1.4 — trust store administration
- `org.neodos/powercfg` 0.1.0 — power plan configuration CLI
- `org.neodos/ipconfig` 0.1.1 — network configuration viewer
- `org.neodos/ping` 0.1.2 — ICMP echo client
- `org.neodos/nslookup` 0.1.2 — DNS resolver query tool
- `org.neodos/nxverify` 0.1.3 — NXE/NXP integrity verification
- `org.neodos/nxres` 0.1.3 — resource explorer for NXE applications
- `org.neodos/neoedit` 0.1.2 — line-oriented text editor

System NXL libraries (`kind = "lib"`, version major = ABI version):

- `org.neodos/nxl-fs` 8.0.0 — `fs.nxl` (libneodos ABI 8)
- `org.neodos/nxl-console` 3.0.0 — `console.nxl` (ABI 3)
- `org.neodos/nxl-i18n` 1.0.0 — `i18n.nxl` (ABI 1)
- `org.neodos/nxl-net` 1.0.0 — `net.nxl` (ABI 1)
- `org.neodos/nxl-math` 4.0.0 — `math.nxl` (ABI 4)
