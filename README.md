# server-releases
This repository hosts **prebuilt release artifacts** for the [Skopio Server](https://github.com/Skopio-app/skopio/tree/main/apps/server).

## Overview
The Skopio server is a Rust-based background service that powers the Skopio ecosystem.  
It provides local APIs for ingesting, querying, and synchronizing tracked activity data.

## Contents
- Signed and notarized server binaries for macOS (`aarch64` and `x86_64`).
- `latest.json` manifest used by the desktop app to fetch and verify updates.
- Cosign signatures and certificates for supply-chain security.

## Usage
The Skopio desktop app automatically:
- Downloads the correct binary from this repository.
- Verifies the checksum.
- Installs and manages the server as a background process.

Users normally don’t need to interact with this repo directly.

## Links
- Main project: [Skopio](https://github.com/Skopio-app/skopio)
- Desktop app: [Skopio Desktop](https://github.com/Skopio-app/skopio/tree/main/apps/desktop)
