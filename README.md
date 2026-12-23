# FolaAssets
<img width="640" alt="Fola Banner" src="https://github.com/Fola-Org/FolaMC/blob/main/assets/fola_pink_nobg.png?raw=true" />
An Assets place for FolaMC Launcher

## The release index system

Two files at the **repo root** (outside `Binary/`) drive every FolaMC install
and update. Both are hand-written in the same loose brace format the launcher
parses with a small stack reader (bare keys, `KEY=VALUE` leaves) — no strict
JSON.

### `Config.json` — maps everything

The per-platform artifact template. One key per target; the value is the
repo-relative path of that platform's artifact, with `<VERSIONID>` where the
version's track number goes:

```text
launcher{
    folamc{
        config{
            windows_intel{  Binary/WINDOWS_INTEL/<VERSIONID>/folamc.zip  }
            windows_amd{    Binary/WINDOWS_AMD/<VERSIONID>/folamc.zip    }
            linux_intel{    Binary/LINUX_INTEL/<VERSIONID>/folamc.zip    }
            linux_amd{      Binary/LINUX_AMD/<VERSIONID>/folamc.zip     }
            mac_aarch64{    Binary/MAC_ARM/<VERSIONID>/folamc.dmg       }
            Android_ARMv7{  Binary/ANDROIDv7/<VERSIONID>/folamc.apk      }
            Android_ARM{    Binary/ANDROID_ARM/<VERSIONID>/folamc.apk   }
        }
    }
}
```

- The installers/updater pick their key by build tag (`amd64` / `intel64` /
  `arm64`) and fall back to CPU feature probing, matching case-insensitively.
- `<VERSIONID>` is replaced with the release's track number from `index.json`
  (track `1` → `Binary/WINDOWS_AMD/1/folamc.zip`-style folder). One artifact per
  platform serves BOTH fresh installs and in-place updates.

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

`Binary/<OS>/<track>/` holds the artifacts the config points at —
`WINDOWS_INTEL`, `WINDOWS_AMD`, `LINUX_INTEL`, `LINUX_AMD`, `MAC_ARM`,
`ANDROIDv7`, `ANDROID_ARM`.
