# Miku Release

This repository publishes the patched Miku Android APK through GitHub Releases. GitHub Actions fetches the configured source package, runs the [MikuPatches build engine](https://github.com/naitiktuxx/mikupatches), checks the universal APK, and publishes release assets.

## Download

Open [Releases](https://github.com/naitiktuxx/miku-release/releases/latest) and download the APK asset. The filename follows the patched APK version name, for example `miku-1.0.apk`. The published APK is universal and includes the supported ARM ABIs.

Each release also includes:

- `PATCHES.txt` — applied patch list and install instructions for the APK
- `info.json` — app and build metadata

## Build automation

The **Build & Release Miku** workflow runs when triggered by the MikuPatches repository update event, or manually through GitHub Actions. It builds one universal standalone APK, reads its version name and version code from the generated APK, names the asset `miku-{version}.apk`, and publishes a release titled `v{version}`.

To start a build manually with GitHub CLI:

```bash
gh workflow run build-and-release.yml \
  --repo naitiktuxx/miku-release \
  --ref main
```

A consistent signing keystore can be configured with the repository secret `KEYSTORE_BASE64`. Without that secret, the workflow uses the build engine's default signing setup.

## License and affiliation

The automation and documentation in this repository are provided under the [MIT License](LICENSE). The Miku application and its assets belong to their respective rights holders. This project is independently maintained and is not affiliated with or endorsed by the app publisher. See the [MikuPatches legal notice](https://github.com/naitiktuxx/mikupatches/blob/main/LEGAL.md).
