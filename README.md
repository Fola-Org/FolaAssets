# FolaAssets
<img width="640" alt="Fola Banner" src="https://github.com/Fola-Org/FolaMC/blob/main/assets/fola_pink_nobg.png?raw=true" />
An Assets place for FolaMC Launcher

## The two release pages — how FolaMC finds updates

The update source is **GitHub's own release page** of a channel's repo —
not any file in the repo. A release page never loses a version: every
published build is a release whose tag doubles as its version id, and
GitHub dates and hosts the artifacts itself.

**The repo is the channel.** FolaMC reads exactly one release page, chosen
by the channel it runs on, and both pages serve **full releases only** —
a pre-release or a draft is never offered as an update.

| Channel | Release page | Who reads it |
| --- | --- | --- |
| **Release** | `Fola-Org/FolaAssets` — <https://github.com/Fola-Org/FolaAssets/releases> | every Release build by default |
| **Beta** | `Fola-Org/FolaAssets-BETA` — <https://github.com/Fola-Org/FolaAssets-BETA/releases> | every Beta build (the build's own channel is the floor), and a Release build after flipping the "Get Beta Release" switch on |

- A **Release** build reads this repository. A **Beta** build (its version
  string carries the `Beta` word — "0.1.2 Beta 3") reads [FolaAssets-BETA](https://github.com/Fola-Org/FolaAssets-BETA)
  whatever the switch says, and hands its updater the Beta channel. A
  Release build joins Beta by flipping the update channel to Beta (the
  launcher's "Get Beta Release" switch, or the installer wizard's
  Release/Beta target selector — which itself opens on the detected
  install's channel).
- **Tags are the ids**: `r1` = release id 1, `b1` = beta id 1. The letter
  only names the channel; the NUMBER is the id the launcher compares
  against its build `VERID` — a higher number than the running build
  means an update exists. Each channel counts on its own repo, so `r4`
  here and `b4` on FolaAssets-BETA can coexist.
- **Artifacts are the release's assets**, one per platform target, named
  `folamc-<platform>.<ext>`:

  | Asset | Platform |
  | --- | --- |
  | `folamc-windows-universal.zip` | Windows x86 (universal build) |
  | `folamc-windows-arm.zip` | Windows on Arm |
  | `folamc-linux-universal.zip` | Linux x86 (universal build) |
  | `folamc-linux-arm.zip` | Linux ARM64 |
  | `folamc-mac.dmg` | macOS Apple Silicon |
  | `folamc-android-armv7.apk` | Android 32-bit (armeabi-v7a) |
  | `folamc-android-arm.apk` | Android 64-bit (arm64-v8a) |
  | `patches.md` | The version's **Patch Notes** (Markdown) — what the launcher's
  *Patch Notes* button downloads and shows; written in the FolaMC repo |

  Each asset is the clean release payload only — no `bin/` staging folder
  ships inside it.

To publish a version on the **Release** channel: create the release here
with the next `r<N>` tag, attach this platform's assets, leave it a **full
release** (do not tick "Set as a pre-release"), and publish. The FolaMC
Build workflow's log prints the last published pair of each channel before
a build, so the next free id is always visible there.

## How a version is named

The Build workflow's dispatch form composes the version string the
binaries carry out of four fields:

| Field | Example | What it is |
| --- | --- | --- |
| Version String | `0.1.2` | the bare dotted version — nothing else goes here |
| VersionID | `6` | the track number; the `r<N>` / `b<N>` tag's `N` |
| Channel | `Release` | the release page (this repo) — `Beta` drafts on FolaAssets-BETA |
| Channel label | `1` | a number or a word that follows the channel; may be empty |

The result is `<Version String> <Channel> <Channel label>`:

| Channel | Label | Version string | The launcher shows |
| --- | --- | --- | --- |
| Release | `1` | `0.1.2 Release 1` | `v0.1.2 Release 1 (6)` |
| Release | `Preview` | `0.1.2 Release Preview` | `v0.1.2 Release Preview (6)` |
| Release | *(empty)* | `0.1.2` | `v0.1.2 (6)` |
| Beta | `3` | `0.1.2 Beta 3` | `v0.1.2 Beta 3 (6)` |

An unlabelled Release is the plain version, as the stable line has always
been named. **Name the GitHub release with exactly that string** (`0.1.2
Release 1`) — the launcher shows a release's *name* as its version, so the
name is what users read under "Latest version". The track is shown in
parentheses after it, `(6)`, and comes from the tag.

## Beta lives in FolaAssets-BETA

Beta builds are published as **ordinary releases** on
[FolaAssets-BETA](https://github.com/Fola-Org/FolaAssets-BETA) with
`b<N>` tags — never as pre-releases here. This keeps the two lines
apart: a Release install reads this repo and can never see a Beta, and a
Beta install reads FolaAssets-BETA.

Before the move, the Beta line (`b1`, `b2`, `b3`) was published on this
repo as pre-releases. The launcher no longer serves pre-releases on
either repo, so those releases are retired: they stay here for the record,
their files are not offered as updates, and their ids stay taken — the
next Beta id continues after `b3` on FolaAssets-BETA.

To move a Beta to the stable line: publish the same payload here as a new
**full release** with the next `r<N>` tag.

## Drafts from the FolaMC Build workflow

FolaMC's **Build** workflow can hand its finished payloads over as a
**draft release** — dispatch it with the `release_draft` checkbox ticked
(plus the legs to build). The draft lands on the repo of the dispatch's
channel:

| Dispatch channel | The draft is created on |
| --- | --- |
| Release | this repository (`Fola-Org/FolaAssets`) |
| Beta | `Fola-Org/FolaAssets-BETA` |

The draft is deliberately **untagged** and is an **ordinary release, not
a pre-release**: no Git tag exists yet, and drafts are invisible to every
install (the launcher updater only reads published releases). Publishing
it is a human's job:

1. open **Releases** on this repository and find the draft (named
   "FolaMC Release draft — v<version> id <N> (run #<N>)", the version
   being the composed string — e.g. `v0.1.2 Release 1`), already
   carrying the run's assets,
2. **set the tag** to the next `r<N>` id (the `N` the run printed as its
   VersionID),
3. **name the release** with the composed version string exactly as the
   run printed it (`0.1.2 Release 1`) — the launcher shows a release's
   name as its version,
4. **leave "Set as a pre-release" unticked** — a pre-release is never
   offered as an update,
5. write the notes and click **Publish release** — GitHub creates the Git
   tag and makes everything public in that one click.

The draft also carries **`patches.md`** when the FolaMC repo had that file
at the dispatched commit: it is the version's *Patch Notes*, the text the
launcher's update popup shows when you press **Patch Notes** on the
version's card (the release body you write in step 5 is its *Notice*).
Edit `patches.md` in FolaMC **before** dispatching, or replace the asset
on the draft before publishing; a release without it simply shows "not
published" on that button.

The workflow never picks a tag and never publishes anything; it only
uploads the payloads for review, and it fails before building when the
entered VersionID is not newer than this repo's last full release.
Cross-repo access works through the `RELEASE_TOKEN` secret on FolaMC — a
fine-grained PAT (Resource owner `Fola-Org`, Repository access:
**FolaAssets and FolaAssets-BETA**, Permissions: Contents read and write).

## The release index system (legacy)

The three-file `Binary/` system below predates the release pages. No
current launcher, updater or installer reads it, and the files are no
longer stored in this repository; the text is kept for reference only.

Three files inside the **`Binary/`** folder drove every FolaMC install
and update — the same folder the artifacts they pointed at lived in. All
were hand-written in the same loose brace format the launcher parsed with
a small stack reader (bare keys, `KEY=VALUE` leaves) — no strict JSON.

### `config.json` — mapped everything, per channel

The per-platform artifact templates, split into a `release` and a
`beta` block. Each block carried one key per target; the value was the
repo-relative path of that platform's artifact, with `<VERSIONID>`
where the version's track number went:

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

- The installers/updater picked the BLOCK by the user's update channel
  (release unless they opted into beta) and the KEY inside it by build
  tag (`universal` / `arm64`, exported per CI leg as `FOLAMC_ARCH_TAG`),
  matching case-insensitively. Untagged local builds resolved by their
  own target architecture — the universal artifact was the x86 flavor,
  there was no per-tuning split anymore.
- `<VERSIONID>` was replaced with the release's track number from the
  channel's index file (track `1` →
  `Binary/Release/WINDOWS_UNIVERSAL/1/folamc.zip`-style folder). One
  artifact per platform and channel served BOTH fresh installs and
  in-place updates.
- The launcher fetched the file exactly as it was named here
  (`config.json`); the capital-C `Config.json` spelling was accepted as a
  fallback, since raw.githubusercontent paths are case-sensitive.

### `index_release.json` — the Release channel's versions

The stable line, the channel every install read by default. Inside
`launcher > folamc > release`, every entry was a numbered track whose
leaves were the display version and the release date — no artifact paths
lived here:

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

The preview line, in the same shape under `beta`:

```text
launcher{
    folamc{
        beta{
            1{  VERSION_STR=0.1.0  DATE_ADDED=24/12/2026  }
        }
    }
}
```

- The **track number** (`1`, `2`, `3`…) was the only ordering/comparison
  input — a higher track than the build's `VERID` meant an update
  existed. `VERSION_STR` was the display label only; `DATE_ADDED` was
  display-only.
- A stable install could never see a beta track: it polled
  `index_release.json`, and beta published only through
  `index_beta.json`. Bumping a track number was what marked a release; a
  version moved from beta to release by being added under
  `index_release.json` (and removed from `index_beta.json`).

### The `Binary/` folder

Everything the OLD system read lived here: the three files above
(`Binary/config.json`, `Binary/index_release.json`,
`Binary/index_beta.json`) and the artifacts themselves — one channel
folder per line, `Binary/Release/` and `Binary/Beta/`, each holding one
artifact per platform per track — `WINDOWS_UNIVERSAL`, `WINDOWS_ARM`,
`LINUX_UNIVERSAL`, `LINUX_ARM`, `MAC_ARM`, `ANDROIDv7`, `ANDROID_ARM`.
Each artifact was the clean release payload only (the launcher's
`folamc.zip` / `folamc.dmg` / `.apk`) — no `bin/` staging folder shipped
inside it.
