# This fork

A fork of [jxlarrea/kiosk-satellite](https://github.com/jxlarrea/kiosk-satellite). Most of what is done
here is meant to go upstream; this file says what has not gone yet, what stays in this fork on purpose,
and how the branches are kept so that both stay easy to carry across upstream's releases.

This file lives on `develop` only. It is never part of a branch proposed upstream.

Kiosk Satellite is licensed CC BY-NC-ND 4.0: builds of this fork are for the owner's own devices only
and are never published as releases or APKs.

## Branches

- **`main`**: a mirror of upstream's `main`, nothing else. Never commit to it. Bring it up to date with
  `git fetch upstream && git switch main && git merge --ff-only upstream/main && git push origin main`.
- **`develop`**: `main` plus every branch below merged in. This is what the devices here run. When
  `main` moves, merge `main` into `develop` (or rebuild it on a fresh `main` and merge the still-open
  branches again).
- **One branch per upstream pull request**, cut from `main`, never from `develop`: one feature or fix
  each, rebased on `main` before the pull request is opened or updated, written to upstream's
  conventions (commit messages as plain sentences saying what changed and why, docs in `docs/` updated
  with the change, new strings in English under `app/l10n/`, and `flutter analyze`, `flutter test`,
  `dart format` and `python3 app/tool/localization.py validate` passing). Merged into `develop` too, so
  the devices get it before upstream takes it.
- **`fork/<name>`**: a feature kept in this fork on purpose. Cut from `main`, merged into `develop`,
  never proposed upstream. Each one has an entry under "Fork-only features" below.

Once upstream merges a pull request, `main` is fast-forwarded, the branch is deleted, and its entry
moves from "Waiting to go upstream" to "Merged upstream".

## Waiting to go upstream

- Nothing at the moment.

## Fork-only features

Each entry here says what the feature does, why it stays in this fork, how to turn it on, and which
files it touches, so it can be carried across upstream updates.

- **Romanian** (`fork/romanian`). A complete Romanian (`ro`) catalog, all 5,519 messages, shown as
  Română in Settings > Device > User Interface > Language. It is fork-only for now because upstream
  takes new languages only through `jxlarrea/kiosk-satellite-localization`, as one complete PR that a
  fluent human has checked message by message, with AI assistance disclosed and the contributor
  agreement accepted. The text is an AI draft awaiting that review.
  - Source of the text: the `ro` branch of a local checkout of `kiosk-satellite-localization` beside
    this repository (`translations/ro/*.arb`, `metadata/languages.json`). Edit translations there,
    never in the generated files here.
  - Wiring: `python3 app/tool/localization.py generate --preview-repo ../kiosk-satellite-localization
    --preview-locale ro`, then commit the generated files. `flutter gen-l10n` (run by any `flutter
    build`) adds `app/lib/l10n/generated/ui_strings_ro.dart`.
  - Files touched (all generated): `app/l10n/effective/ui_ro.arb`,
    `app/android/app/src/main/res/values-b+ro/ks_localization.xml`,
    `app/android/app/src/main/res/values/ks_localization.xml` (language list),
    `app/lib/l10n/generated/language_codes.dart`, `app/remote-ui/static/catalogs.js`.
  - Carrying it across upstream updates: after merging a new `main`, export the new English source into
    the localization checkout (`localization.py export --app app --repo ../kiosk-satellite-localization`),
    translate the new or changed messages on its `ro` branch, and run the preview `generate` above
    again. Generate refuses to run while the two English sources differ.
  - Going upstream: open an issue in the localization repository, review every message, then a PR from
    the `ro` branch following its `docs/TRANSLATING.md`. Upstream does its own app import, so nothing
    from this branch goes to the app repository.

## Planned

- Nothing at the moment.

## Merged upstream

- Nothing yet.
