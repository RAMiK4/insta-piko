# Piko working rules

These rules apply to all work on Piko (RAMiK4/piko, a fork of crimera/piko) and on this repository.
Talk to the user in Turkish.

## Commits

- Conventional, feature style messages, e.g. `feat(Instagram): Add Glass navigation bar patch`, `fix(X): ...`.
- Author and committer: `RAMiK4 <60112744+RAMiK4@users.noreply.github.com>`. Never use the user's real email.
- The only trailer allowed is `Co-Authored-By: Claude <noreply@anthropic.com>`.
  No model name, no `Claude-Session` link, no other Claude lines.
- Squash a finished feature into one clean commit on top of the latest `crimera/piko` `dev`.

## Branches and pull requests

- Feature branches in RAMiK4/piko are named `feat/<topic>` (e.g. `feat/x-glass-navigation-bar`)
  and are based on `crimera/piko` `dev`.
- Do not commit anything to RAMiK4/piko `main` or `dev`; they mirror upstream.
- Pull requests target `crimera/piko` `dev`. The user opens them:
  give a pre-filled compare link (`https://github.com/crimera/piko/compare/dev...RAMiK4:piko:<branch>?expand=1&title=...&body=...`)
  plus the text ready to copy.
- PR text contains no Claude lines, links, signatures or "Generated with" footers.
- Before a PR: remove debug logs, toasts and dead code; do not edit `README.md` or `patches-list.json`
  (release automation updates them).

## Building and testing

- Local build in RAMiK4/piko: `GITHUB_ACTOR=x GITHUB_TOKEN=dummy ./gradlew :patches:buildAndroid --no-daemon -q`
  (Android SDK at `/home/user/android-sdk` if present; if Maven Central answers 429, add a Gradle init script
  that puts `google()` and the Maven Central mirror
  `https://maven-central.storage-download.googleapis.com/maven2/` first).
- Instagram test builds on a device: dispatch this repository's `release.yml` on ref `claude/piko-branch-builds`
  with `inputs[rlx]=release` and `inputs[piko]=<RAMiK4/piko branch>`. That workflow builds Instagram only;
  for X a separate test build route is needed.
- One version of the app per release (owner's rule, also in x-piko): the original package name, no public clone, file
  `Instagram_Piko-v<app>_RLX-v<RLX>_Mod.apk` / `X_Piko-v<app>_RLX-v<RLX>_Mod.apk` (test builds: `...-b<build>_Mod.apk`).
- Instagram clone (owner's rule): a published build also makes the clone of the owner, `com.instagram.android.piko`
  (`..._Mod_Clone.apk`), only in the Artifacts of the run (`clone`): never in the release, the notes or the 4PDA post.
  Test builds have the original package name only.
- Decompile apps with jadx to find view ids, drawables and classes before patching.

## Reference work

- Instagram Glass navigation bar: crimera/piko PR #2501 (branch `feat/instagram-glass-navigation-bar`),
  main code in `extensions/instagram/.../patches/navigation/GlassNavigationBar.java`.
