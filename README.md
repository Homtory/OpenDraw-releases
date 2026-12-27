# OpenDraw releases

OpenDraw is a drawing and animation app for illustration, comics,
painting and animation. Its goal is real performance: huge canvases and many layers without lag, and low pen latency.
It runs on Windows and Linux, with GPU or CPU rendering, and supports pen input on both.

OpenDraw is in **alpha** (`0.1.0-alpha.N`): expect rough edges, and keep backups of your work. This repository only
holds the downloadable builds; the source code is not public yet. Each release lists what changed. Licence: MIT (builds up to alpha.11: MIT OR Apache-2.0).

## Download

Open the [latest release](https://github.com/Homtory/OpenDraw-releases/releases) and take the file for your system
(every build is also verified by the checksums below).

| OS | File | Install |
|---|---|---|
| Windows (x64) | `OpenDraw-<version>-<build>-windows-x64.zip` | Unzip anywhere and run `opendraw.exe`. The build is not code-signed yet, so SmartScreen may warn: choose *More info* > *Run anyway*. |
| Linux (x64) | `OpenDraw-<version>-<build>-linux-x64.tar.gz` | `tar xzf` it, then run the `opendraw` program inside. Needs X11 or Wayland and ALSA. |

Files ending in `-symbols.zip` are debug symbols for bug reports; you do not need them.

## Verify your download

Each release has `SHA256SUMS` (checksums of every file) and `SHA256SUMS.sig` (an ed25519 signature over the exact bytes
of `SHA256SUMS`, 64 raw bytes). Download both next to your file.

The release public key (base64, 32 bytes):

```
MLooMKpvAvlIr98rSB8uPtkbm40V1YhN6u/TY4ohswo=
```

**1. Check the signature** (needs [uv](https://docs.astral.sh/uv/); works on Windows and Linux):

```sh
uv run --with cryptography python -c "import sys,base64;from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PublicKey as K;K.from_public_bytes(base64.b64decode(sys.argv[1])).verify(open('SHA256SUMS.sig','rb').read(),open('SHA256SUMS','rb').read());print('signature OK')" MLooMKpvAvlIr98rSB8uPtkbm40V1YhN6u/TY4ohswo=
```

It prints `signature OK`, or fails with `InvalidSignature`: then do not run the download.

**2. Check the file against the signed list:**

- Linux: `sha256sum --ignore-missing -c SHA256SUMS`
- Windows (PowerShell): `(Get-FileHash .\OpenDraw-<version>-<build>-windows-x64.zip).Hash.ToLower()` and compare it with the
  line for that file in `SHA256SUMS`.
