# Maven SDKman Publisher

Automated publishing of Apache Maven releases to [SDKman](https://sdkman.io/).

## Background

Publishing new Apache Maven releases to SDKman currently depends on a single person manually triggering an API call.
This repository provides a GitHub Actions workflow to make the process more resilient, accessible, and auditable.

See [Discussion #156](https://github.com/support-and-care/maven-support-and-care/discussions/156) for the full proposal.

## How It Works

The `publish` workflow derives a download URL from the version number, verifies the archive exists on `repo.maven.apache.org`, fetches its SHA-512 checksum, then publishes the release to [sdkman-state](https://github.com/sdkman/sdkman-state) (`https://state.sdkman.io`).

Releases are tagged as follows (see [Tags, `latest` and the Default Version](https://github.com/sdkman/sdkman-state/wiki/Tags-and-Defaults)):

- `stable` — with `make_default`; this makes the version the SDKman default (`sdk install maven`)
- `latest` — the newest release, pre-releases included. With `tag_latest: auto` (the default) the workflow looks up the version currently tagged `latest` and tags the new one only if its major version is at least as high. So a Maven 3.x patch release does not take `latest` away from a 4.x release candidate. `true` / `false` override this.

Note that sending tags replaces all tags of the version; with neither tag the version keeps its existing tags.

There are two ways to trigger a publication:

- **Workflow dispatch** — maintainers trigger it manually via the GitHub Actions UI with a version input
- **PR-based** — contributors update `versions/maven.json` in a PR; a verification workflow validates the version on the PR, and merging to `main` triggers the publication

Both paths use the official [sdkman-release-action](https://github.com/sdkman/sdkman-release-action) (v1).

## Prerequisites

The following repository secrets must be configured (an sdkman-state vendor account, see [Vendor Onboarding](https://github.com/sdkman/sdkman-state/wiki/Vendor-Onboarding)):

- `SDKMAN_EMAIL` — sdkman-state vendor account email
- `SDKMAN_PASSWORD` — sdkman-state vendor account password

Optionally, the repository variable `SDKMAN_BACKEND` overrides the backend URL (default: `https://state.sdkman.io`), e.g. for testing against a local sdkman-state instance.

## Usage

### Option 1: Manual Workflow Dispatch

1. Go to **Actions** → **Publish Maven to SDKman**
2. Click **Run workflow**
3. Enter the Maven version (e.g., `4.0.0`)
4. Choose whether to set it as the SDKman default
5. Optionally override `tag_latest` (default: `auto`)
6. Click **Run workflow**

### Option 2: PR-Based Publishing

1. Fork this repository (or create a branch)
2. Edit `versions/maven.json` with the new version:
   ```json
   {
     "version": "4.0.0",
     "make_default": true
   }
   ```
   Optionally add `"tag_latest": "auto" | "true" | "false"` (default: `auto`).
3. Open a pull request — CI automatically verifies the version format and download URL
4. A maintainer reviews and merges — the `publish` workflow triggers automatically

### Download URL Construction

The download URL is derived automatically from the version:

```
https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/{version}/apache-maven-{version}-bin.zip
```

The workflow verifies the URL exists before publishing to SDKman.

## Open Questions

- **Multiple versions in parallel**: Currently, the version file holds a single version. If Maven 3 and Maven 4 need to be published independently, separate branches (e.g., `maven-3`, `maven-4`) could each maintain their own `versions/maven.json`. The manual workflow dispatch already supports publishing any version independently.

## License

This project is licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
