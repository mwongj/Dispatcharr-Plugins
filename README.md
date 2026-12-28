# mwongj Plugin Forks

A Dispatcharr plugin distribution repository for mwongj's forks. Plugin source stays in its own repository; this repository builds pinned commits, hosts ZIP releases, and publishes the catalogue metadata.

Add this **manifest URL** under Dispatcharr's plugin repositories:

```text
https://raw.githubusercontent.com/mwongj/Dispatcharr-Plugins/releases/manifest.json
```

The GitHub repository page is not the JSON feed. Keep the official catalogue enabled for other plugins and select this repository when installing a fork.

## Plugins

| Plugin | Source | Current release |
| --- | --- | --- |
| VOD to Media Library | [mwongj/VOD2MLIB](https://github.com/mwongj/VOD2MLIB) | `1.21.4` — archives movie folders left with only NFOs and artwork after their STRM is removed |

The stable release includes the tested 1.21 enrichment features plus output-root isolation and repeated series refresh fixes. Prior stable and RC releases remain available in version history. Its source SHA is recorded in the definition, feed, and release notes. The publisher writes the release version, fork display name, repository/help links and About documentation link into the packaged manifest and Python class. An optional `author` definition field identifies the distribution maintainer; original authors remain credited in the README, copyright headers and LICENSE. Shared source can retain upstream metadata. Fork-specific installation instructions belong in VOD2MLIB's `FORK.md` and this distribution README. Original copyright and license information are retained; package metadata identifies mwongj as this fork's maintainer.

VOD2MLIB keeps the identifier **`vod2mlib`** and displays **VOD to Media Library (mwongj fork)**. Install this repository's version over the existing plugin to switch its managed source while keeping the existing settings. It is one installation, so upstream and this fork cannot run as separate plugins. Scheduled tasks keep the existing identities.

## Publish or add a fork

1. Add or edit `plugins/<slug>.json`. Pin `source_commit` to a full 40-character SHA and list only the files needed by the plugin. Use a new version for changed package contents.
2. Commit the definition to `main`. The **Publish plugin forks** workflow tests the publisher, builds the ZIP, uploads a GitHub release, verifies its SHA256, then updates the `releases` branch.
3. Refresh the repository in Dispatcharr to see the published version. To republish after a failed run, use **Actions → Publish plugin forks → Run workflow**. An identical existing release is reused; changed bytes at the same version are rejected.

Future forks need their own definition and source repository; they do not need another distribution repository. Published versions are retained in each plugin's detail manifest. Definitions select the current advertised version explicitly; there is no automatic tracking of upstream branches.

Local build without publication:

```sh
python -m unittest discover -s tests -v
python scripts/publish.py --plugin vod2mlib --dry-run
```

ZIPs are written to `dist/`. Publishing locally uses `GH_TOKEN` / `GITHUB_TOKEN`, or an existing Git credential-manager login. GitHub Actions uses its repository token with `contents: write`; no cross-repository secret is needed for public source forks.

## Repository layout

- `main`: plugin definitions, registry configuration, publisher, workflow, and tests.
- `releases`: generated `manifest.json`, per-plugin `metadata/<slug>/manifest.json`, READMEs, and logos.
- GitHub releases: versioned plugin ZIPs with recorded SHA256 checksums.

This is an independent feed named **mwongj Plugin Forks**. Its manifests are unsigned; Dispatcharr reports them as unverified. SHA256 checks detect mismatched downloads but are not signatures.

Earlier VOD2MLIB releases remain available in version history. Refresh **mwongj Plugin Forks** and select stable `1.21.4`. The package includes `FORK.md` with fork-specific installation instructions. Dispatcharr may suppress ordinary update notifications for installations marked as prereleases; select a version explicitly when needed. The stable release preserves settings and keeps the `vod2mlib` plugin identity. Generation applies current filters before batching, removes verified rejected STRMs, and archives confirmed rejected NFO-only folders regardless of NFO generation or ownership/source deletion scope. Enabled Emby ownership cleanup also archives passing-filter NFO-only duplicates, including series with episode NFOs but no tvshow.nfo; whole-show mode is required for series, and existing cleanup timing is respected. Preview selective cleanup shows proposals first; scan Emby after generation to clear cached empty items.

The current advertised release is stable `1.21.4`, which archives a movie folder when its STRM is removed and only NFOs and artwork remain (Deletion scope: STRMs and unedited generated NFOs). Release `1.21.3` halves provider requests for missing series episode lists by reusing the login, and also includes the fix for per-episode inventory lookups that slowed full rescans on large libraries. Release `1.21.1` scopes inventory and cleanup to the selected movie/series roots, so `series_tmp` and `series` can be used independently. Repeated series refresh batches advance past unchanged or cached-empty entries while respecting output and provider-fetch limits. The existing 1.21 enrichment features are retained. Refresh the mwongj feed and select stable `1.21.4`; Dispatcharr may suppress automatic update notifications while an RC is installed.
