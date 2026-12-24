# Release notes — what the next store build carries

THE LIST OF CHANGES A STORE USER HAS NOT GOT YET (G-023). A store build is made
only when the owner says **release**; until then every change merged to `main`
that a user of the app would notice adds one line under **Unreleased** in the
same commit. When the owner says release, the session that builds writes the
store's notes from this list and moves the list under that release's heading.

## The HQ copy

Grid HQ (artifact `b7b5a5de-d06e-4d76-9079-a1cbb89575ee`) shows a copy of this file, and
nothing else writes it. Every session that merges to `main` checks it, after the
merge and whatever the task was:

1. Run `git fetch --unshallow` if `.git/shallow` exists, then
   `git log -1 --format=%h origin/main -- docs/RELEASE-NOTES.md`. That SHA is
   the version of this file the copy must name.
2. Read the board's database document `release_notes/current` with the artifact
   database tool.
3. If its `commit` is not that SHA, or its stores or lines differ from this
   file, write it (pinned to the version read) as
   `{ commit, syncedAt, stores: [{ id: "play", name: "Google Play", build, commit, ref }],
   lines: [{ ref, stores: ["play"], text }] }`: `commit` the SHA from step 1,
   `syncedAt` now in ISO 8601, `stores` the table below and `lines` the
   Unreleased list. Otherwise write nothing.
4. The After Four Studio HQ keeps its own count, and offers Build only when it
   is above 0. In artifact `c1a9072f-82c9-4876-b99c-a66419b41caf`, read the
   document `data/hq/releases/grid`; if it differs from this file, `update` it
   (pinned to the version read): `waiting` the number of Unreleased lines,
   `waiting_text` the same in words by store (for example `2 changes for Google
   Play`, empty at 0), `synced` now in ISO 8601, and after a build also `play`.
   Touch no other document there.

The report says whether the copy moved. A session that cannot reach the board
says so.

---

## Where each store stands

A row moves when a build is uploaded, in the same commit as its record.

| store | last build | built from | reference |
|---|---|---|---|
| Google Play | 1.0.5 (12), in production since 2026-10-06 | `482b47b` | Actions run 37499476227, PR #12 |

There is no iOS build (`SPEC.md` §11).

---

## Unreleased

One line per change, newest last: the PR or decision, then what a user would
notice, in a user's words. A change no user can see (a record, a document, a
tool) is not listed.

Nothing. On 2026-12-23 no app file had changed since `482b47b`.

---

## How a release is written

1. **The procedure** is `OPERATIONS.md` §3: the `version:` bump, the workflow
   run, the upload by the owner.
2. **Play's `<en-US>` block**, at most 500 characters, from every line under
   Unreleased, never naming the build code (G-017). It is handed to the owner
   with the bundle, never left for the owner to write.
3. **Release checklist**, with the device check of `OPERATIONS.md` §3 step 6:
   - [ ] Look at the app once on a large screen (tablet or unfolded phone)
     before a release.
4. **Move the lines** under a heading for the release below, with the notes as
   handed over, and update the table above.

---

## Released

Earlier releases are recorded in `WORKPLAN.md`; this list starts with the first
release made after G-023.
