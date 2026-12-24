# FolaAssets
<img width="640" alt="Fola Banner" src="https://github.com/Fola-Org/FolaMC/blob/main/assets/fola_pink_nobg.png?raw=true" />
An Assets place for FolaMC Launcher

## The release index system

Two files inside the **`Binary/`** folder drive every FolaMC install
and update — the same folder the artifacts they point at live in. Both are
hand-written in the same loose brace format the launcher parses with a small
stack reader (bare keys, `KEY=VALUE` leaves) — no strict JSON.

### `config.json` — maps everything

The per-platform artifact template. One key per target; the value is the
repo-relative path of that platform's artifact, with `<VERSIONID>` where the
version's track number goes:

```text
launcher{
    folamc{
        config{
            windows_universal{  Binary/WINDOWS_UNIVERSAL/<VERSIONID>/folamc.zip  }
            windows_arm{        Binary/WINDOWS_ARM/<VERSIONID>/folamc.zip        }
            linux_universal{    Binary/LINUX_UNIVERSAL/<VERSIONID>/folamc.zip    }
            linux_arm{          Binary/LINUX_ARM/<VERSIONID>/folamc.zip          }
            mac_aarch64{        Binary/MAC_ARM/<VERSIONID>/folamc.dmg            }
            Android_ARMv7{      Binary/ANDROIDv7/<VERSIONID>/folamc.apk          }
            Android_ARM{        Binary/ANDROID_ARM/<VERSIONID>/folamc.apk        }
        }
    }
}
```

- The installers/updater pick their key by build tag (`universal` / `arm64`,
  exported per CI leg as `FOLAMC_ARCH_TAG`), matching case-insensitively.
  Untagged local builds resolve by their own target architecture — the
  universal artifact is the x86 flavor, there is no per-tuning split anymore.
- `<VERSIONID>` is replaced with the release's track number from `index.json`
  (track `1` → `Binary/WINDOWS_UNIVERSAL/1/folamc.zip`-style folder). One
  artifact per platform serves BOTH fresh installs and in-place updates.
- The launcher fetches the file exactly as it is named here (`config.json`);
  the capital-C `Config.json` spelling is accepted as a fallback, since
  raw.githubusercontent paths are case-sensitive.

### `index.json` — maps only versions

The published versions, split into two channels. Every channel entry is a
numbered track whose leaves are the display version and the release date —
no artifact paths live here:

```text
launcher{
    folamc{
        release{
            1{  VERSION_STR=0.1.0  DATE_ADDED=24/12/2026  }
        }
        beta{
            1{  VERSION_STR=0.1.0  DATE_ADDED=24/12/2026  }
        }
    }
}
```

- The **track number** (`1`, `2`, `3`…) is the only ordering/comparison input
  — a higher track than the build's `VERID` means an update exists.
  `VERSION_STR` is the display label only; `DATE_ADDED` is display-only.
- `beta` publishes preview builds ahead of `release`. The launcher's
  "Get Beta Release" switch and the installer wizard's Release/Beta target
  selector both read this channel.
- Bumping a track number is what marks a release; move a version from beta
  to release by adding it under `release` (and removing it from `beta`).

### The `Binary/` folder

Everything the launcher reads lives here: the two files above
(`Binary/config.json`, `Binary/index.json`) and the artifacts themselves —
`Binary/<OS>/<track>/` holds one payload per platform —
`WINDOWS_UNIVERSAL`, `WINDOWS_ARM`, `LINUX_UNIVERSAL`, `LINUX_ARM`,
`MAC_ARM`, `ANDROIDv7`, `ANDROID_ARM`. Each artifact is the clean release
payload only (the launcher's `folamc.zip` / `folamc.dmg` / `.apk`) — no
`bin/` staging folder ships inside it.
