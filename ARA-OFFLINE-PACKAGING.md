# Ara 3D Gen — Offline packaging

This isolated branch contains packaging automation only. It does not modify the upstream Ara project or the original purpose of this repository.

## Build

Open the Actions tab and run **Build Ara 3D Gen offline bundle**. The workflow uses a Windows Server 2022 x64 runner and checks out the official source from `olatunde85/3d-gen`.

The workflow installs dependencies on the runner, runs `npm run setup-assets`, fetches the upstream media manifest assets, and executes the upstream full multi-page build. It then verifies the Builder, Studio, Play, Educate, Characters, Developers, and documentation entry points and creates a ZIP artifact.

## Target machine

The target is Windows 10 x64 with Node.js 20+ already installed. Git and npm are not required at runtime. The offline launcher uses Node's built-in HTTP server only; no npm modules are installed on the target PC.

## Important limits

"Offline" means the local built pages and assets are served without internet. Any upstream feature that calls a remote API, needs an account, publishes to a cloud service, or loads external content remains unavailable offline. The workflow must be run and the artifact downloaded before disconnecting the target PC.

## Artifact

The Actions run publishes `Ara3DGen-Windows10-x64-Offline.zip` and its SHA-256 sidecar file. The ZIP is not committed to this repository.
