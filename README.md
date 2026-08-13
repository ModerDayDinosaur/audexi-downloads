# Audexi — downloads

Release binaries for **Audexi**, a desktop audio converter for Windows and macOS.

**[Buy a licence at ctrlcolab.com/audexi](https://www.ctrlcolab.com/audexi)** — $4.99 one time, covering two installs and every 1.x update.

## Downloads

Always use these links rather than a direct release URL. They resolve to the current release automatically, so they keep working after every update:

| Platform | Link |
| --- | --- |
| Windows 10 & 11 (64-bit) | [ctrlcolab.com/audexi/download/win](https://www.ctrlcolab.com/audexi/download/win) |
| macOS (Apple silicon) | [ctrlcolab.com/audexi/download/mac](https://www.ctrlcolab.com/audexi/download/mac) |

Every release lists a SHA-256 for each file in its notes. Worth checking if you downloaded from anywhere other than the links above.

## Why this repo is public and separate

The Audexi source is private. A private repository's release assets return 404 to anyone without access, so a customer following a link from their receipt would see what looks like a broken purchase. Customer-facing binaries live here instead, where they resolve for everyone.

## Licensing and LGPL source

Audexi is commercial software; use is governed by the [End User License Agreement](https://www.ctrlcolab.com/audexi/eula.html). Activation happens entirely on your own machine — there is no activation server and the application makes no network requests at runtime.

Audexi encodes MP3 with **LAME**, which is licensed under the LGPL. LAME is **not** compiled into the application: it ships as a separate library file (`libmp3lame.dll` on Windows, `libmp3lame.dylib` inside the app bundle on macOS) that you are free to replace with your own build. The complete LAME source we build it from is attached to each release as `lame-3.100.tar.gz`, and the full component list ships with the application as `THIRD-PARTY-LICENSES.txt`.

## Support

<hello@ctrlcolab.com>
