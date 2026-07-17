# Wisp releases

Public release channel for **[Wisp](https://github.com/devall-group/wisp)** — direct
device-to-device file transfer with a short code phrase.

This repository holds **published builds and changelogs only**; Wisp's source lives in
the private `devall-group/wisp` repository. Each GitHub Release here carries three
assets:

| Asset | What it is |
|---|---|
| `Wisp-windows-amd64.exe` | the Windows build |
| `manifest.json` | version + SHA-256 + size of the build, the signed source of truth |
| `manifest.json.sig` | detached ed25519 signature over `manifest.json` |

Wisp's in-app updater fetches the latest release, verifies `manifest.json.sig` against a
public key baked into the app, checks the download against the signed checksum, and only
then swaps the running executable. A build whose signature or checksum does not verify is
refused — the installed version keeps running.

## Downloads

Grab the latest `Wisp-windows-amd64.exe` from the [Releases](../../releases) page. Per-asset
download counts on that page are the project's adoption metric.