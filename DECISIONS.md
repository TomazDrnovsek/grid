# DECISIONS.md — why Grid is the way it is

**Rules for this file.**
- These are decisions that future work must not silently reopen. A decision changes only through a new dated entry that supersedes it; the superseded entry is reduced to a row in the index (§9).
- Identifiers are `G-nnn`. They are addresses: never renumbered, never reused, never edited after the fact except to add a pointer to what superseded them.
- **The next free number is read from this file** (the highest `G-` heading plus one). There is no count to read.
- Entries G-001 to G-005 are **reconstructed**: written on 2026-10-06 from the code, the git history, the Play Console and the owner's local clone, describing choices made before this file existed. Each says what it was read from. Treat their *Why* lines as the best available reading, not as the owner's words.

Entry shape: *What changed* · *Why* · *What is settled* · *What is not settled* · *Verified* · *Paths not taken*. Not every entry needs every heading.

## Product and platform

**G-001 — Grid is a local-only photo-feed planner for Android, built in Flutter (reconstructed; built from 2025-07-26).** The owner designed and directs it. It was built with AI coding tools on his Windows machine. Its first bundle (1.0.0, code 1) was uploaded to a Google Play closed testing track on 25 Aug 2025.

*What is settled.* Flutter, Android as the only shipped platform, everything on the device (CLAUDE.md constraint 4). `SPEC.md` describes the app as built.
*Verified.* Read from `lib/`, `pubspec.yaml`, `AndroidManifest.xml`, and the git history (first commit 2025-07-26, "Release Version 1.0.0" 2025-08-25).
*Not verified.* The app's behaviour on a device while `SPEC.md` was being written.

**G-002 — The application id is `si.tomazdrnovsek.grid`, and Play App Signing holds the app signing key (reconstructed; 2025-08-24/25).** Google Play holds the app signing key. The owner signs each upload with an upload key: alias `upload`, PKCS12, created 24 Aug 2025, valid until 2053. Its certificate fingerprints are in `OPERATIONS.md` §1.

*What is settled.* The id is an address (CLAUDE.md §6). The upload key is the only key a release is signed with. Losing it is recoverable through Play Console's upload-key reset, at the cost of time (`OPERATIONS.md` §5).
*Verified (2026-10-06).* The upload key certificate shown in Play Console → App integrity matches the keystore on the owner's clone (SHA-1 and SHA-256). The bundle of production 1.0.3 (6) on that clone carries the same certificate.

**G-004 — Compile and target SDK 36, minimum SDK 21 (reconstructed; shipped 2026-07-22 in 1.0.3 (6)).** Set on the owner's clone in a 2026-07-22 session with Google's Antigravity agent (its notes are kept verbatim in `docs/history/2026-07-22-antigravity/`).

*Why.* Target 36 is Google Play's requirement for new apps and updates from 31 Aug 2026. `minSdk 21` was set explicitly after Play Console reported a large drop in supported devices. The session's notes give the reason as Flutter's default minimum moving up; that diagnosis is the session's, not verified here.
*What is settled.* Target API keeps pace with Play's requirement (CLAUDE.md constraint 6).
*Verified (2026-10-06).* The production bundle's manifest reads `minSdkVersion 21`, `targetSdkVersion 36`, version code 6, name 1.0.3.
*Paths not taken.* `abiFilters` to force 32-bit ABIs was proposed in the same session's plan and is not in the shipped `build.gradle`.
*Superseded in part.* The minimum SDK: G-014.

**G-005 — `pubspec.yaml` `version:` is the single source of the version name and code (reconstructed; 2026-07-22).** `android/app/build.gradle` reads `flutter.versionCode` and `flutter.versionName`, which Flutter writes from `pubspec.yaml`. Before this, the code and name were hard-coded in `build.gradle` and had drifted from `pubspec.yaml`.

*What is settled.* A release changes `version:` and nothing else does. The code is a hand-kept integer that only goes up. It is never derived from a commit count, which a shallow clone makes meaningless. Play Console is the authority on which codes have been used, including codes uploaded to testing tracks only.
*Not settled.* `Constants.appVersion` and the menu's version line are separate, stale copies (`docs/DEBT.md`). → Settled by G-012.

## Workflow and delivery

**G-006 — Grid moves onto the cloud-first workflow (2026-10-06).** Decided by the owner in the Grid Claude Project; prepared and executed in a Claude Code session on branch `claude/cloud-workflow-bootstrap`.

*What changed.* The production source — uncommitted changes on the owner's Windows clone since January — was committed first, verbatim. Then came this document set, the committed hooks, the two workflows, `.gitattributes`, the Jekyll exclusions (G-009) and the Antigravity notes under `docs/history/`.
*Why.* The source of the live release existed only on one PC, and so did the only copy of the upload key. Development had to continue from the cloud and the phone, without a local machine.
*What is settled.*
- Chat plans and writes briefs and never writes to the repository. A Claude Code session implements one change on a `claude/…` branch and opens a PR. The owner merges.
- This repository's documents are the only source of project state. The Claude Project's instructions are `docs/claude-project-instructions.md`.
- Configuration: prefix `G-`; no work-order numbers (the PR is the unit); full document tier (there is a lockfile and a multi-step release); gate `flutter analyze` (superseded by G-013); CI on every PR; no hosting preview (G-010); secrets in Actions secrets plus the owner's password manager; no `.vercelignore` (no Vercel), with Jekyll exclusions in its place (G-009).
- The local clone is retired once a CI-built bundle has been accepted by Play and installed from internal testing (`WORKPLAN.md` Phase 0).

*Paths not taken.* A private repository (G-003). Release builds on the Windows clone: a single machine is the failure this entry exists to remove. A Vercel project: there is no web build to preview.

**G-007 — Release bundles are built by GitHub Actions on manual dispatch from `main`, signed with the upload key from repository secrets (2026-10-06).** `.github/workflows/android-release.yml`.

*What is settled.*
- Nothing builds a release on a push. A release is a deliberate act.
- The workflow refuses to run off `main` or without its three secrets (the key alias is a plain value, not a secret). It writes the keystore outside the checkout, builds, and then **refuses the bundle unless its signing certificate's SHA-1 equals the upload key's** (`OPERATIONS.md` §1). It uploads the bundle as a workflow artifact.
- The owner uploads it in Play Console: internal testing first, production after a device check.
- The keystore is kept in two places: the repository secret, and an item in the owner's password manager. A secret cannot be read back, so the password manager is the only copy outside GitHub.

*Verified (2026-10-06, in the bootstrap session).* A clean clone of this branch built a signed release bundle in a cloud machine (Flutter 3.32.8, JDK 21, a throwaway key): version code 7, name 1.0.3, min 21, target 36. The certificate check was run by hand against that bundle (refused: wrong key) and against production 1.0.3 (6) (admitted).
*Not verified.* The workflow itself, until its first run on GitHub's runner (`WORKPLAN.md` Phase 0).
*Paths not taken.* Uploading to Play automatically through a service account: deferred (§12).

**G-008 — The toolchain is pinned: Flutter 3.32.8 stable (Dart 3.8.1), JDK 21 in CI (2026-10-06).** 3.32.8 is the version production 1.0.3 was built with, read from `.dart_tool/version` on the owner's clone. JDK 21 is the JDK the bootstrap's proof build used. The Android Gradle Plugin, Gradle and Kotlin versions are pinned by `android/settings.gradle.kts` and the Gradle wrapper.

*What is settled.* An upgrade of Flutter, AGP or Gradle is its own PR. It changes `CLAUDE.md` §1, the hook, both workflows and this entry together.

**G-009 — The documents are excluded from the GitHub Pages site (2026-10-06).** `_config.yml` lists them under `exclude`.

*Why.* Pages runs Jekyll over the repository root, and Jekyll processes Markdown files as pages and Liquid inside them. A document containing `{{` or `{%` could fail the Pages build, and that build is what serves `privacy.html` (G-003). This is the counterpart of the guide's `.vercelignore`.
*What is settled.* Every new top-level Markdown document is added to `_config.yml` in the same PR. `privacy.html` and `README.md` stay served.
*Not verified.* The first Pages build after the merge. `OPERATIONS.md` §4 has the check.
*Paths not taken.* `.nojekyll` (serve everything raw): it would drop the rendered `README.md` index page the site has served since 2025.

**G-010 — Merge policy, and what stands in for a preview (2026-10-06).** Grid has no web build, so there is no preview URL. A change a user can see or touch is verified by the owner: build it with the release workflow, upload to the internal testing track, install from Play on the phone. Production follows that check. A change to documents, CI or hooks only is merged on reading the PR and its CI result.

*What is settled.* Internal testing is the device surface, and its version codes count against the code sequence (G-005).

**G-011 — A session merges a PR when the owner tells it to (2026-10-06; supersedes G-010's "the owner merges" and CLAUDE.md constraint 7's wording).** The owner, on PR #1: "you can and should do it! do it". The merge was first refused by the session's permission check, which reads `CLAUDE.md`'s "the owner merges". It went through once the owner switched the session to a mode that asks him to approve the action.

*What is settled.* The owner decides when a PR merges. A session merges when the owner says so in the conversation, after CI is green and the report is read. Without that instruction it pushes, opens the PR and stops. G-010's device-check rule for user-facing changes is unchanged.
*Not settled.* Whether merges should also be approved in advance through the session's permission settings rather than case by case. That is the owner's setting, not a repository rule.

## Dependencies

**G-012 — The app reads its version at runtime with `package_info_plus` (2026-10-06).** Asked for by the owner in the brief for release 1.0.4 (8): the menu shows the real version name and build code instead of a hard-coded string.

*What changed.* `package_info_plus` is a new dependency. The menu's version line, and the same line on the Local Backup screen (which read `'Version 1.0.1'`), read `PackageInfo.fromPlatform()` and show `Version <name> (<code>)` (`SPEC.md` §8). The backup manifest's `appVersion` field, which was filled from the stale `Constants.appVersion = '1.0.0'`, now gets the installed version name the same way; `Constants.appVersion` and `Constants.appBuildNumber` are gone. The field's name and type are unchanged (CLAUDE.md §6).
*Why.* The version line was a hand-typed copy of `pubspec.yaml` and had drifted twice (G-005). The installed package carries the name and code Flutter wrote from `pubspec.yaml`, so reading it leaves `version:` as the only place a release changes.
*What is settled.* No version name or code is typed into Dart source. A place that needs one asks `PackageInfo`.
*Constraint.* Pinned to `^8.3.1`. 9.0 and later require Android Gradle Plugin 8.12.1, Gradle 8.13 and Kotlin 2.2.0 (its changelog), above this repository's pins (G-008). Moving to 9 waits for that toolchain upgrade. 8.3.1's Android manifest declares no permissions, so `SPEC.md` §9 and `privacy.html` are unchanged.
*Not verified.* The line on a device.
*Paths not taken.* A build-time constant passed with `--dart-define`: it would need the release workflow and every local build to pass it, a second path for the same value.
*Superseded in part.* What the version line shows: G-017.

**G-013 — The gate is `flutter analyze` and `flutter test` (2026-10-06; supersedes G-006's gate clause).** Asked for by the owner in the brief for release 1.0.4 (8), once the template counter test was replaced.

*What changed.* `test/widget_test.dart` is a smoke test: `GridApp` builds its first screen, the splash, without an exception. `flutter test` runs after `flutter analyze` locally (`CLAUDE.md` §3) and in `quality.yml`.
*What is settled.* A red test is a red gate.
*What is not settled.* The test reaches the splash only. Reaching the grid needs fakes for sqflite, path_provider and shared_preferences, or app changes; neither has been asked for. `android-release.yml` still runs `flutter analyze` alone before building.
*Verified.* The test passes, and fails when `SplashScreen.build` throws (a temporary edit, reverted).

**G-014 — Minimum SDK 24, so Play automatic protection stays on (2026-10-06; supersedes G-004's minimum SDK; decides O-4).** The owner, after reading the trade-off: "we do it all and then ship everything once instead of many builds. just proceed".

*What changed.* `minSdk` goes from 21 (Android 5.0) to 24 (Android 7.0) in `android/app/build.gradle`. The first release carrying it is 1.0.4 (9). Bundle 8, built from the same code at minimum SDK 21, is not uploaded, so 1.0.4 ships once.
*Why.* Play automatic protection rejects a bundle whose minimum SDK is below 24 (the owner's upload of bundle 7, 2026-10-06), and Google turns protection on for every new release. Keeping 21 meant turning it off by hand on every upload, and a forgotten step meant a rejected upload with its version code spent (incident 2).
*What is settled.* Protection stays on. `OPERATIONS.md` §3 step 5 no longer turns it off.
*Cost.* Phones on Android 5.0–6.x get no update after 1.0.3. They keep the version they have; Play stops offering Grid to new installs on them.
*Not verified.* How many of Grid's users are on Android 5.0–6.x: Play Console shows it, this session cannot. The minimum of 24 rests on the owner's rejection message and developers' public reports from late September and October 2026; no Google documentation stating it was found.
*Paths not taken.* Keeping 21 and turning protection off per release (the state since 1.0.3 (7)). Uploading bundle 8 first and raising the minimum in a later release: two releases instead of one.

**G-015 — The privacy policy names every permission and what Local Backup does with a cloud folder (2026-10-06; decides O-3).** The owner, on the remaining `docs/DEBT.md` items: "do it all".

*What changed.* `privacy.html` adds `READ_EXTERNAL_STORAGE` (Android 12 and older) and `INTERNET` (opening the support link; the app sends no data) to its permissions, matching `AndroidManifest.xml`. Under Photo Storage it adds that Local Backup copies photos and their order into a folder the user chooses, only when the user starts a backup, and that a cloud storage app owning that folder may sync it while Grid itself sends nothing. "No automatic uploads or syncing" stays: Grid does neither.
*Approval.* The wording is approved by the owner in the PR that carries it, and quoted there (CLAUDE.md constraint 5).
*Verified.* From code: the only network call is `launchUrl` for the Ko-fi link (`lib/ui/menu_screen.dart`); a backup starts only from the Local Backup screen's button (`lib/ui/backup_settings_screen.dart`).
*Not verified.* The Play Data safety form against the same facts: Play Console, owner's task (`WORKPLAN.md` Backlog).

## Features

**G-016 — Carousels: up to 20 photos on one tile, stored in two added database columns (2026-10-06; clarifies CLAUDE.md §6 on the schema and the manifest).** Asked for by the owner in a Claude Code session on branch `claude/trusting-lamport-nmx81h`, after reviewing design previews and a flow diagram. The owner's answers to the open choices: storage — "i want the best solution for the long run … pick the best option"; tapping outside the dialog discards the picks — "yes"; slide order — "the order they are picked - deleting deletes all"; the counter reads `x/N` — "yes, you're right"; the instructions go on the How to Use Grid screen.

*What changed.* `SPEC.md` §1–§4 and §7. Picking two or more photos opens an "Add as" dialog: **Separate** keeps today's one tile per photo; **Carousel** makes one tile, cover first, slides in picked order. Over 20 photos, Carousel is disabled. A carousel tile shows a carousel icon top right; the preview swipes through its slides with an `x/N` tag; delete removes every slide; share sends every slide in one share sheet. `photos.db` goes to version 3 with two nullable columns, `carousel_id` and `carousel_index`; the backup manifest gets two optional item keys, `carouselId` and `carouselIndex`, and stays at version 1. The How to Use Grid screen explains carousels.
*Why two columns.* The address rule in CLAUDE.md §6 exists because users' photos, order and backups live in that schema and format: renaming, removing or reinterpreting what a shipped build wrote would lose or corrupt them. An additive migration does none of that. Every existing row keeps its values and reads as "not in a carousel", and the migration has precedent (version 1 to 2 added `uuid`). The alternatives each reused an existing field for a new meaning: the `tags` column, unused but named for something else, or each backup item's free-form `metadata` map. Typed columns can be queried and indexed, and later carousel editing (reordering or removing slides, splitting a carousel) needs nothing new.
*What is settled.*
- CLAUDE.md §6 reads: a shipped table, column or manifest key is never renamed, removed or given a new meaning; a new one arrives only by a versioned, additive migration, or as an optional manifest key with `version` unchanged while older app versions must still read the backup. Older app versions read `version` above 1 as unsupported (`cloud_manifest_repository.dart`), so raising it would make them refuse every new backup.
- The choice comes after the photo picker, not before it: one photo never sees a dialog, and the picker call is unchanged.
- The grid's list holds one file per tile, so selection, reorder, preview and delete stay index-based; a carousel's other slides hang off its cover in `PhotoState.carousels`.
- The stored order puts a carousel's slides right after its cover, so an older app version restoring a new backup shows each slide as its own tile next to its cover, and loses no photo.
- The version 3 migration skips a column that already exists. sqflite does nothing on a downgrade (`sqflite_common` 2.5.6, `database_mixin.dart`), so columns survive one, and a later upgrade must not fail on them.
*Not settled.* Editing a carousel after it is made: adding, removing or reordering slides, or splitting it into tiles. Grouping existing tiles into a carousel from the selection bar. Neither was asked for.
*Not verified.*
- Anything on a device: the dialog, the icon, the pager, the migration on an existing install, and backup and restore with carousels.
- That the Android photo picker returns photos in the order they were tapped. Slide order is the order the picker returns; the dialog's strip shows it.
- What receiving apps do with several shared photos. Android hands them over in one share action (`share_plus` `shareXFiles`); whether a chat app sends them as an album or one by one, and whether a social app opens them as one post, is each app's behaviour.
*Verified.* `flutter analyze` and `flutter test`, with tests in `test/carousel_test.dart` for grouping rows into tiles, the stored order, the database row round trip, and the manifest round trip through `CloudManifestRepository` with an in-memory folder, including a backup made before carousels. `test/carousel_widgets_test.dart` mounts the "Add as" dialog and the carousel preview at 360 by 740: both buttons, the disabled Carousel over 20 photos, tap outside to cancel, swipe to the next slide and tap to close. It first failed on the dialog's buttons, whose fixed height overflowed when the label wrapped; they now have a minimum size instead. The grouping test fails when the sort by slide position is removed (a temporary edit, reverted). The two `ALTER TABLE` statements were run against a version 2 `photos` table with a row in SQLite 3.45; the row kept its values and read null in both new columns.
*Paths not taken.* The `tags` column or the manifest item `metadata` map, which reuse fields for a new meaning (above). A chooser before the picker: an extra tap on every import. Sharing only the cover: it leaves out the carousel's content.

**G-017 — The app shows the version name only, never the build code (2026-10-06; supersedes G-012's `Version <name> (<code>)`).** The owner, after 1.0.4 (9) showed "Version 1.0.4 (9)": "never put in game the additional number except the main game version".

*What changed.* The menu's version line and the Local Backup screen's read `Version <name>`, for example "Version 1.0.5" (`SPEC.md` §8). Both still read `PackageInfo` (G-012).
*What is settled.* The build code stays where it is needed, in `pubspec.yaml` and Play Console (G-005), and is not shown in the app.
*Not verified.* The line on a device.

**G-018 — Grid is finished: no next phase is planned (2026-10-09).** The owner, on a Grid HQ brief to define and brief "Phase 2": "we are dropping phase 2. the app is finished until and if we decide differently." The brief was written before Carousels shipped; in this repository Phase 2 is Carousels, complete in 1.0.5 (12). What the owner dropped is the next phase.

*What changed.* `WORKPLAN.md` has no current phase and no next one. No item is briefed or worked until the owner opens a new phase.
*What is settled.* The production app as it stands is the finished product. The Backlog line and D-1 stay as written; each still needs an owner brief, and none is one.
*Not settled.* Whether and when a later phase opens. That is the owner's call, made in a new dated entry that supersedes this one.

**G-019 — `README.md` is a short public landing page (2026-10-09; decides O-1).** The owner, on the O-1 brief, after reading the options: "go with your recommendation, open the PR". Done on the owner's instruction without opening a phase; G-018 stands.

*What changed.* `README.md` replaces Flutter's template text ("A new Flutter project.") with Grid's definition and promise from `SPEC.md` §0 and three links: the Play listing, the privacy policy and `SPEC.md`. It is the Pages index and the repository's front page, so both change when it reaches `main`.
*Why.* The Pages root is public and is the only page on the site besides the privacy policy. It showed the template while the app was in production.
*What is settled.* Links in `README.md` are absolute: `SPEC.md` is excluded from Pages (G-009), so a relative link to it returns 404 there (`/grid/SPEC.html` and `/grid/SPEC.md` both answered 404 on 2026-10-09). A change to the definition or the promise in `SPEC.md` §0 updates `README.md` in the same PR. `README.md` stays served (G-009) and contains no Liquid.
*Verified (2026-10-09).* After the merge of #15, "pages build and deployment" succeeded; the Pages root served the new heading, both paragraphs and all three links, and `privacy.html` answered 200. The page title changed from "grid | Instagram grid planner" to "Grid | grid": the README's heading now names the page, followed by the repository name. The meta description is still "Instagram grid planner", from the repository description. The theme's header still shows the repository name "grid" above the README's "Grid". Read from the served HTML; not seen in a browser or on a phone.
*Paths not taken.* Keeping the template. A single line: it gives a visitor no route to the app or the policy. A bare pointer to `SPEC.md` §0: a working document that opens with "None of it was seen on a device" is a poor first page for someone arriving from Play.

**G-021 — The unshipped platform folders are deleted (2026-10-09; decides O-2; supersedes G-020).** The owner, after reading the options: "go with your recommendation, open the PR". Done on the owner's instruction without opening a phase; G-018 stands.

*What changed.* `ios/`, `macos/`, `linux/`, `windows/` and `web/` are gone. `android/` is the only platform folder. `macos/Flutter/GeneratedPluginRegistrant.swift` goes with `macos/`, so G-020 no longer applies.
*Why.* The full history shows all five as Flutter's template from the first commit (2025-07-26), changed since only by generated plugin registrants. iOS and macOS still carried the template's `com.example.grid` bundle identifier. Nothing builds, tests or ships them (`SPEC.md` §11), and no Dart code branches on those platforms. They cost three incidents (3, 5, 9) and were served publicly by Pages: `/grid/web/` loaded a dead Flutter web shell and `/grid/ios/Runner/Info.plist` loaded too (checked 2026-10-09).
*What is settled.* Grid's repository holds the Android platform only. A port starts from `flutter create --platforms=<platform> .` on the Flutter version of that day, not from the 2025 template; the deleted folders stay in git history. `.metadata` and the two `ios/` lines in `.gitignore` are left as they are: `.metadata` is Flutter-managed, and the ignore lines are harmless.
*Not verified.* That `flutter create --platforms=<platform> .` restores a folder cleanly in this repository; it was not run.
*Paths not taken.* Keeping all five: the template would be stale by the time a port needed it, and the churn and public files stay. Keeping `ios/` only: the same, for a port that is not planned.

**G-022 — Release bundles are never uploaded to Play automatically (2026-10-09; drops D-1).** The owner, on the D-1 options: "no, no more updates on google play store for now. the app is good. need no more updates currently", then "no, delete that entirely, no auto upload release bundles anywhere".

*What changed.* D-1 is removed from §12, and its Backlog line from `WORKPLAN.md`. `OPERATIONS.md` §3 no longer calls the upload step deferred.
*What is settled.* The owner uploads every bundle in Play Console by hand (G-007, `OPERATIONS.md` §3 step 5). No workflow, service account or Play Developer API credential uploads to Play, by key or by federated identity. The repository keeps its three Actions secrets. The identifier D-1 is retired, not reused.
*Not settled.* Nothing here changes G-018: whether a later release happens at all is the owner's call.
*Paths not taken.* Keeping D-1 parked: the owner wants it gone, not deferred.

**G-023 — A store build is made only when the owner says release (2026-12-23; supersedes G-006's CI trigger).** The owner, for all products: "for all the products i'd like to start using the Iro workflow for publishing updates (to google play and app store)... we do the fixes and improvements and all that and it's all waiting for meto tel you to do next release so we don't burn githum minutes for every small update or fix.. you do release notes, what was done... and when i say release, the next version is published."

*What changed.* Merged changes wait in `docs/RELEASE-NOTES.md`, which the next release's notes are written from; Grid HQ shows a copy. CI no longer runs on a documents-only pull request, or on a push to `main`.
*What is settled.* The `Android release` workflow is run only when the owner says release. A merged change a user would notice adds one line under Unreleased in the same commit. The session that merges checks the HQ copy. The app is looked at once on a large screen before a release. The gate (`flutter analyze`, `flutter test`) still runs on every pull request that changes anything but documents. The merged tree is not tested again, and the `Android release` workflow runs `flutter analyze` but not `flutter test`.
*Not settled.* Nothing here changes G-018, who merges, or who uploads (G-022).
*Paths not taken.* Keeping the run on `main`: every change reaches `main` through a pull request that already passed it, and each run costs minutes on a private repository.

**G-024 — The privacy policy is served at `https://bauhaussuite.com/grid/privacy`, and this repository stays private (2026-12-23; supersedes G-003).** Found on 2026-12-23: the repository is private and GitHub Pages is off, so the policy address registered in Play Console answered 404 on the live store listing.

*What changed.* The policy has its own page on bauhaussuite.com, built from `src/pages/grid/privacy.astro` in `TomazDrnovsek/bauhaussuite.com` (its BW-024). The words are `privacy.html`'s, unchanged (G-015).
*Why.* Google Play needs a policy that opens for anyone, the owner keeps this repository private, and the site is already paid for and public.
*What is settled.* The address never moves. `privacy.html` stays here as the text of record, and both change together. `_config.yml` is kept but has no effect while Pages is off. The app holds no link to the policy, so no release is needed.
*Paths not taken.* Making the repository public again. `https://bauhaussuite.com/privacy`: it covers the four Bauhaus games and says they do not ask for photos, which is untrue of Grid.

## §9 Superseded index

| ID | Subject | Superseded by |
| --- | --- | --- |
| G-003 | The privacy policy served by GitHub Pages from this repository, kept public for it | G-024 |
| G-009, G-019 (Pages clauses only) | What GitHub Pages serves: `README.md` as a public index, the exclusions | G-024 |
| G-006 (CI trigger clause only) | When the gate runs in CI | G-023 |
| G-020 | The regenerated macOS plugin registrant is committed | G-021 |
| G-018 (Backlog and D-1 clause only) | What stays in the Backlog and §12 | G-022 |
| G-007 (automatic-upload path only) | Uploading to Play automatically | G-022 |
| G-012 (version line format only) | What the version line shows | G-017 |
| G-010 (merge clause only) | Who merges | G-011 |
| G-006 (gate clause only) | The gate | G-013 |
| G-004 (minimum SDK only) | Minimum SDK | G-014 |

## §10 Assumptions still to validate

- **A-1** GitHub's Ubuntu runner image installs whatever Android platform, build tools, NDK 27.0.12077973 and CMake the build asks for, as the cloud machine did on 2026-10-06. *Validated 2026-10-06:* the first `android-release` run passed every step.
- **A-2** Play accepts a bundle built by the workflow (same upload key, higher code). *Validated 2026-10-06:* bundle 7 was accepted on internal testing once automatic protection was turned off for the release (O-4), and installed on the owner's phone.
- **A-3** The prefix `G-` is unused in the owner's other repositories. The Bauhaus Suite repositories were not checked.
- **A-4** Play accepts a bundle with minimum SDK 24 while automatic protection stays on (G-014). *Validated 2026-10-06:* bundle 9 was accepted on internal testing, uploaded under `OPERATIONS.md` §3 step 5 without turning protection off, and promoted to production. Play's warning at upload: 2,038 device models no longer supported compared with bundle 7 (phones 1,633, −12%; tablets 404, −6%; TV 1). Those are catalogue models, not users; how many of Grid's users were on Android 5.0–6.x is still not known.

## §11 Open decisions — nothing here is briefed as if decided

- **O-1 README.** Decided 2026-10-09: a short landing page with links (G-019).
- **O-2 Scaffolding folders.** Decided 2026-10-09: deleted (G-021).
- **O-4 Android 5.0 support versus Play automatic protection.** Decided 2026-10-06: minimum SDK 24, protection on (G-014).
- **O-3 Privacy wording versus backup.** Decided 2026-10-06: the policy names all four permissions and the backup folder case (G-015).

## §12 Deliberately deferred

Nothing. D-1 (automatic upload to Play) was dropped (G-022).

## §13 Carried unverified, deliberately

- **U-1** The appearance choice resets on restart (`SPEC.md` §6). Read from code; not seen on a device.
- **U-2** On the owner's clone, `android/app/build.gradle` was modified about nine minutes after the production bundle was built. The bundle's manifest matches the committed file on every value checked (version, SDK levels). Whether that late edit touched anything else could not be determined.
