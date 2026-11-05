# Release

Every version uses the same number across the app, website and GitHub tag.

## Order

1. **Syntax:** run `node --check` on every changed JavaScript file.
2. **End-to-end tests:** run the tests for the changed area and call stack.
3. **Manual test:** required when the change affects video, audio or WebRTC.
4. **Build:** compile Windows, Linux, macOS, Android and AppImage artifacts.
5. **Publish the site:** update release metadata and upload the binaries.
6. **Verify:** confirm `latest.json`, `releases.json` and downloads respond successfully.
7. **GitHub:** publish a clean source mirror with the matching commit, tag and source ZIP.

## Rules

- Source releases are generated from a clean commit, not from the working tree.
- Old downloads and release metadata are never deleted.
- Infrastructure setup is not part of a routine release.
- A release is only announced after the website, downloads and GitHub release are verified.
