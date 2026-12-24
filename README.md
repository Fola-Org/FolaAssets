# FolaAssets
<img width="640" alt="Fola Banner" src="https://github.com/Fola-Org/FolaMC/blob/main/assets/fola_pink_nobg.png?raw=true" />
An Assets place for FolaMC Launcher

## The release index system

Three files inside the **`Binary/`** folder drive every FolaMC install
and update — the same folder the artifacts they point at live in. All
are hand-written in the same loose brace format the launcher parses
with a small stack reader (bare keys, `KEY=VALUE` leaves) — no strict
JSON.

### `config.json` — maps everything, per channel

The per-platform artifact templates, split into a `release` and a
`beta` block. Each block carries one key per target; the value is the
repo-relative path of that platform's artifact, with `<VERSIONID>`
where the version's track number goes:

```text
launcher{
    folamc{
        config{
            release{
                windows_universal{  Binary/Release/WINDOWS_UNIVERSAL/<VERSIONID>/folamc.zip  }
                windows_arm{        Binary/Release/WINDOWS_ARM/<VERSIONID>/folamc.zip        }
                linux_universal{    Binary/Release/LINUX_UNIVERSAL/<VERSIONID>/folamc.zip    }
                linux_arm{          Binary/Release/LINUX_ARM/<VERSIONID>/folamc.zip          }
                mac_aarch64{        Binary/Release/MAC_ARM/<VERSIONID>/folamc.dmg            }
                Android_ARMv7{      Binary/Release/ANDROIDv7/<VERSIONID>/folamc.apk          }
                Android_ARM{        Binary/Release/ANDROID_ARM/<VERSIONID>/folamc.apk        }
            }
            beta{
                windows_universal{  Binary/Beta/WINDOWS_UNIVERSAL/<VERSIONID>/folamc.zip  }
                windows_arm{        Binary/Beta/WINDOWS_ARM/<VERSIONID>/folamc.zip        }
                linux_universal{    Binary/Beta/LINUX_UNIVERSAL/<VERSIONID>/folamc.zip    }
                linux_arm{          Binary/Beta/LINUX_ARM/<VERSIONID>/folamc.zip          }
                mac_aarch64{        Binary/Beta/MAC_ARM/<VERSIONID>/folamc.dmg            }
                Android_ARMv7{      Binary/Beta/ANDROIDv7/<VERSIONID>/folamc.apk          }
                Android_ARM{        Binary/Beta/ANDROID_ARM/<VERSIONID>/folamc.apk        }
            }
        }
    }
}
```

- The installers/updater pick the BLOCK by the user's update channel
  (release unless they opted into beta) and the KEY inside it by build
  tag (`universal` / `arm64`, exported per CI leg as `FOLAMC_ARCH_TAG`),
  matching case-insensitively. Untagged local builds resolve by their
  own target architecture — the universal artifact is the x86 flavor,
  there is no per-tuning split anymore.
- `<VERSIONID>` is replaced with the release's track number from the
  channel's index file (track `1` →
  `Binary/Release/WINDOWS_UNIVERSAL/1/folamc.zip`-style folder). One
  artifact per platform and channel serves BOTH fresh installs and
  in-place updates.
- The launcher fetches the file exactly as it is named here
  (`config.json`); the capital-C `Config.json` spelling is accepted as
  a fallback, since raw.githubusercontent paths are case-sensitive.

### `index_release.json` — the Release channel's versions

The stable line, the channel every install reads by default. Inside
`launcher > folamc > release`, every entry is a numbered track whose
leaves are the display version and the release date — no artifact
paths live here:

```text
launcher{
    folamc{
        release{
            1{  VERSION_STR=0.1.0  DATE_ADDED=24/12/2026  }
        }
    }
}
```

### `index_beta.json` — the Beta channel's versions

The preview line, read ONLY after the user flips the update channel to
beta (the launcher's "Get Beta Release" switch, or the installer
wizard's Release/Beta target selector). Same shape, under `beta`:

```text
launcher{
    folamc{
        beta{
            1{  VERSION_STR=0.1.0  DATE_ADDED=24/12/2026  }
        }
    }
}
```

- The **track number** (`1`, `2`, `3`…) is the only ordering/comparison
  input — a higher track than the build's `VERID` means an update
  exists. `VERSION_STR` is the display label only; `DATE_ADDED` is
  display-only.
- A stable install can never see a beta track: it polls
  `index_release.json`, and beta publishes only through
  `index_beta.json`. Bumping a track number is what marks a release;
  move a version from beta to release by adding it under
  `index_release.json` (and removing it from `index_beta.json`).

### The `Binary/` folder

Everything the launcher reads lives here: the three files above
(`Binary/config.json`, `Binary/index_release.json`,
`Binary/index_beta.json`) and the artifacts themselves — one channel
folder per line, `Binary/Release/` and `Binary/Beta/`, each holding
one artifact per platform per track — `WINDOWS_UNIVERSAL`,
`WINDOWS_ARM`, `LINUX_UNIVERSAL`, `LINUX_ARM`, `MAC_ARM`, `ANDROIDv7`,
`ANDROID_ARM`. Each artifact is the clean release payload only (the
launcher's `folamc.zip` / `folamc.dmg` / `.apk`) — no `bin/` staging
folder ships inside it.
