# Release

Every version uses the same number across the app, website, GitHub tag and source ZIP. Current stable: **2.1.84**.

## Order

1. **Preflight:** check version (`node build/version.mjs`), last published release, no `CastDeck.exe` running, SSH key and free disk.
2. **Syntax:** `node --check` on every changed JavaScript file.
3. **Tests:** unit/E2E for the changed area, static checks and CI; a manual test is required when the change affects calls, video or audio.
4. **Build and publish:** run the complete release (all platforms — never a partial release):

   ```bash
   npm run release -- --notes "Novidade 1;Novidade 2" *>&1 | Tee-Object -FilePath .tmp-release.log
   ```

   The script bumps the patch version, builds Windows portable + installer, Linux x64/ARM64 + AppImages, macOS Intel/Apple Silicon and Android APK, publishes the landing page, generates the private source package and deploys to the VPS via delta zstd.
5. **Verify the site:** `latest.json` and `releases.json` on `https://cast.flue.live` must show the new version; all download links must return 200; `/api/turn` must return 200.
6. **Notes:** if the terminal shell mangled accents in `releases.json`, fix the JSON with Node and run `npm run deploy` again (it uploads only the changed JSON).
7. **GitHub:** sync the public mirror by allowlist, update READMEs/SOURCE-OFFER, run gitleaks and forbidden-path checks, commit and tag the same version, push `main` and the tag, create the release with **11 assets** (source ZIP + 9 binaries + CastLink 2.1.5 APK), then verify anonymously.
   - **macOS DMG (extra option):** the release event triggers the `macOS DMG` workflow (or run it manually) on a GitHub macOS runner. It downloads the raw mac binaries, builds `CastDeck-<version>-macos-universal.dmg` + `SHA256SUMS.txt`, and uploads both to the release. Then run `npm run macos-dmg:publish` to download the DMG from GitHub, verify SHA-256, upload it to the site and add the `macos-dmg` artifact to `releases.json`/`latest.json`. Raw macOS downloads and their updater remain untouched.
8. **Record:** update the internal `ESTADO.md` with version, commit, tag, source SHA-256, test results and pending items. Update the GitHub wiki when public documentation changes.

## Rules

- Source releases are generated with `git archive` from the clean tagged commit, never from the working tree.
- The release notes are user-facing and in Portuguese; the source ZIP SHA-256 goes in the release notes.
- Deploy keeps the **previous** version on the VPS for delta updates; only the current and previous versions are kept, older ones are pruned.
- Never force-push, move a published tag or recreate the repository without explicit authorization.
- The public mirror excludes `landpage/`, `deploy/`, internal docs, data, recordings, `dist/`, `node_modules/`, `build/vendor/`, keys and local config. READMEs, license texts, `SOURCE-OFFER.md` and the wiki are maintained deliberately.
- License must remain **AGPL-3.0-or-later** across README files, `NOTICE`, `COMMERCIAL-LICENSE.md`, `CLA.md`, `package.json`, plugins, packaging and wiki.
- A release is only announced after the website, downloads, GitHub release and anonymous access are verified.
