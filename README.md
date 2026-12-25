# FolaAssets
<img width="640" alt="Fola Banner" src="https://github.com/Fola-Org/FolaMC/blob/main/assets/fola_pink_nobg.png?raw=true" />
An Assets place for FolaMC Launcher

## The release page system — how FolaMC detects updates

The update source is **GitHub's own release page**
(<https://github.com/Fola-Org/FolaAssets/releases>) — not any file in
the repo. A release page never loses a version: every published build
is a release whose tag doubles as its version id, and GitHub dates and
hosts the artifacts itself.

- **Full release → the Release (main) channel.** GitHub's `prerelease`
  flag left OFF. This is what every RELEASE build reads by default.
- **Pre-release → the Beta channel.** `prerelease` turned ON. This is
  what every BETA build reads by default — the build's own channel is
  the floor, so a Beta launcher checks Beta (and hands its updater the
  Beta channel) whatever the switch says, and a Release build joins it
  by flipping the update channel to beta (the "Get Beta Release"
  switch, or the installer wizard's Release/Beta target selector —
  which itself opens on the detected install's channel).
- **Tags are the ids**: `r1` = release id 1, `b1` = beta id 1. The
  letter flavors the channel, the NUMBER is the id the launcher compares
  against its build `VERID` — a higher number than the running build
  means an update exists. Both channels count separately: `r2` and `b2`
  can coexist.
- **Artifacts are the release's assets**, one per platform target,
  named `folamc-<platform>.<ext>`:

  | Asset | Platform |
  | --- | --- |
  | `folamc-windows-universal.zip` | Windows x86 (universal build) |
  | `folamc-windows-arm.zip` | Windows on Arm |
  | `folamc-linux-universal.zip` | Linux x86 (universal build) |
  | `folamc-linux-arm.zip` | Linux ARM64 |
  | `folamc-mac.dmg` | macOS Apple Silicon |
  | `folamc-android-armv7.apk` | Android 32-bit (armeabi-v7a) |
  | `folamc-android-arm.apk` | Android 64-bit (arm64-v8a) |

  Each asset is the clean release payload only — no `bin/` staging
  folder ships inside it.

To publish a version: create the release with the next `r<N>` (stable)
or `b<N>` (beta) tag, attach this platform's assets, and mark betas as
pre-release. Move a beta to stable by publishing the same payload as a
new full release with the next `r<N>` tag.

## Drafts from the FolaMC Build workflow

FolaMC's **Build** workflow can hand its finished payloads over as a
**draft release on this repo** — dispatch it with the
`release_draft` checkbox ticked (plus the legs to build). The draft it
creates is deliberately **untagged**: no Git tag exists yet, and drafts
are invisible to every install (the launcher updater only reads
published releases). Publishing it is a human's job:

1. open **Releases** here and find the draft (named "FolaMC draft —
   build run #<N>"), already carrying the run's assets,
2. **set the tag** to the next `r<N>` (stable) or `b<N>` (beta) id,
3. pick **full release or pre-release** — the `prerelease` flag is what
   the updater reads as the channel,
4. write the notes and click **Publish release** — GitHub creates the
   Git tag and makes everything public in that one click.

The workflow never picks a tag and never publishes anything; it only
uploads the payloads for review. Cross-repo access works through the
`RELEASE_TOKEN` secret on FolaMC (a fine-grained PAT with Contents
read-and-write on this repository).

## The release index system (legacy)

The three-file `Binary/` system below predates the release page; the
current launcher and installer read the release page only. It is kept
here for reference.

Three files inside the **`Binary/`** folder drove every FolaMC install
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

The preview line: what every BETA build reads by default (the build's
own channel is the floor — a Beta launcher checks Beta whatever the
switch says), and what a RELEASE build reads after flipping the update
channel to beta (the launcher's "Get Beta Release" switch, or the
installer wizard's Release/Beta target selector). Same shape, under
`beta`:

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

Everything the OLD system read lived here: the three files above
(`Binary/config.json`, `Binary/index_release.json`,
`Binary/index_beta.json`) and the artifacts themselves — one channel
folder per line, `Binary/Release/` and `Binary/Beta/`, each holding
one artifact per platform per track — `WINDOWS_UNIVERSAL`,
`WINDOWS_ARM`, `LINUX_UNIVERSAL`, `LINUX_ARM`, `MAC_ARM`, `ANDROIDv7`,
`ANDROID_ARM`. Each artifact is the clean release payload only (the
launcher's `folamc.zip` / `folamc.dmg` / `.apk`) — no `bin/` staging
folder ships inside it.
