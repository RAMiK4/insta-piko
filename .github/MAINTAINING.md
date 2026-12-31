# Maintaining

Builds of Instagram (com.instagram.android) with [RLX Patches](https://github.com/RAMiK4/rlx-patches): the Instagram patches of
[Piko](https://github.com/crimera/piko) as Morphe Manager selects them by default, and *Disable Play Store updates*
(Morphe), which Morphe Manager leaves for the user to choose. These are set in `EXTRA_PATCHES` of the workflow.

## Build

1. Upload the stock Instagram app (com.instagram.android), the .apkm bundle or an .apk, to the draft release `source`
   (drafts are not public). The newest version there is used; the recommended version is the one
   Morphe Manager shows.
2. Run the workflow **Release Instagram Piko RLX** (Actions): `rlx` = `release`, a release tag such as
   `v2.6.0` or a branch of RLX Patches (branches: test builds only). With **publish** unchecked
   (default), the APK is in the Artifacts of the run (`test-build`, kept 3 days).

Files: `Instagram_Piko-v<Instagram version>_RLX-v<RLX version>_Mod.apk` (test builds: `...-b<build>_Mod.apk`).

A published build also makes the clone of the owner, `..._Mod_Clone.apk`: the same patches and *Clone* (package
`com.instagram.android.piko`, name *Instagram Piko*, installs next to the original app), set in `CLONE_PACKAGE` and
`CLONE_NAME` of the workflow. It is only in the Artifacts of the run (`clone`, kept 30 days), not in
the release. Test builds have the original package name only.

Each published build (**publish** checked) removes the older releases at its end: the newest 3 published releases stay (the new one and the two before it); older ones are removed with their tags, and so are the tags of releases removed by hand. Drafts such as `source` are never touched.

The release page starts with *✨ New features*: those of the app in Piko and in RLX since the RLX version of the last
release here (`rlx/scripts/release_notes.py --app` of RLX Patches). A release with the same RLX version (only a newer
app) has no such list. Test builds show the list in the summary of the run.

## 4PDA post

`notes/4pda-post.txt` is the post for the 4PDA topic, in the layout of the YT Morphe post (`.github/MAINTAINING.md`
of yt-morphe, "4PDA post"). Update it with each release: versions, What's new (the new features since the last
release), the version in the download line. The line under the download line stays empty: the APK is attached
there on 4PDA, after the upload.

## Secrets

- `KEYSTORE_B64`: the signing key (keystore, base64), the same as in yt-morphe. Required to publish;
  without it a test build is signed with a new test key each time.
- Optional, as in yt-morphe: `KEYSTORE_PASSWORD` (empty if not set), `KEY_ALIAS` and `KEY_PASSWORD`
  (`Morphe` if not set).
