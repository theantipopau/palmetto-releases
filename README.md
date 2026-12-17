# Palmetto downloads

Public release downloads for [Palmetto](https://theantipopau.github.io/palmetto/), an unofficial fan project: a Rust compatibility layer that runs the Xbox build of GTA VI on Windows over Direct3D 12.

The source repository is private. This repository holds only the release downloads.

- [Latest release](https://github.com/theantipopau/palmetto-releases/releases/latest)
- `Palmetto-0.2.19-win64-full.zip`: all-in-one (Palmetto.exe, LARP build 82, four mods and three starter profiles). SHA-256 `15B2FCA2C5543C3697D23EF069045F3AB4180627C6E04321F28F2EEBE853AD3F`.
- `Palmetto-0.2.19-win64.zip`: launcher only, for an existing LARP folder. SHA-256 `3FC2C72638ED9D9FEB4AABF996F12F4973DD6D9ADF51F975C90E4F1FD4C84565`.

No game files are included. You need your own copy of the game.

## Licence and source

- Palmetto is GPL-3.0-or-later, as VIctory. The launcher's own source is in the private repository; contact the owner through GitHub if you need the source.
- The bundled runtime is the official [larpcity/larp](https://github.com/larpcity/larp) v1.4-amd-rc.1 package (public source) with a local build 82. `BUILD.txt` in the full zip records the build, and `Larp/source-patches/0001-local-v1.4.patch` holds the local patch.
- The four mods are GPL-3.0-or-later; their notices are in `Larp/mods/licenses/`.
