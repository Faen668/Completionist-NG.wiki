# Building from Source

Completionist NG is a C++ SKSE plugin built on **CommonLibSSE-NG**, with **Dear ImGui** for its window.

## What you need

- **Visual Studio 2022** with the *Desktop development with C++* workload
- **CMake** 3.21 or newer
- **vcpkg**, with the `VCPKG_ROOT` environment variable set to it
- **Git**

## Getting the code

Clone with its submodules (CommonLibSSE-NG and DKUtil live in `extern`):

```bash
git clone --recursive https://github.com/Faen668/Completionist-NG.git
cd Completionist-NG
```

Already cloned without `--recursive`? Run `git submodule update --init --recursive`.

## Building

```bash
cmake --preset ALL
cmake --build --preset ALL
```

vcpkg fetches Dear ImGui, spdlog and the other libraries on the first configure, so that one takes a while.

| Preset | Builds |
|---|---|
| `ALL` | Skyrim SE, AE and VR |
| `FLATRIM` | SE and AE only, without VR |

The plugin lands in `build/ALL/Release`: `Completionist.dll`, `Completionist.pdb` and `version.txt`.

## Trying your build

Copy the DLL (and the PDB, for readable crash logs) into your Completionist install's `SKSE\Plugins` folder, then start the game. The game only loads SKSE plugins at start-up, so restart it after every build.

The data files the plugin needs (translations, fonts, the Dev Kit) ship with the mod on [Nexus Mods](https://www.nexusmods.com/skyrimspecialedition/mods/46358), so install the mod first and put your DLL over its own.

## Using Completionist's data from another plugin

Other SKSE plugins can read what Completionist tracks through its API. **QuickLootIE** uses it to show Completionist's icons in its loot window. Look at the source on [GitHub](https://github.com/Faen668/Completionist-NG) for the interface.

## Contributing

Bug reports and pull requests are welcome.

- Keep pull requests focused on one thing.
- Follow the existing project structure and coding style.
- Describe what changed for the player, and how you tested it.

## Licence

Completionist NG is released under the **GNU General Public License v3.0 or later**, with the **Modding Exception** and the **GPL-3.0 Linking Exception (with Corresponding Source)**, following the model used by CommonLibSSE-NG. See [`LICENSE`](https://github.com/Faen668/Completionist-NG/blob/master/LICENSE) and [`EXCEPTIONS.md`](https://github.com/Faen668/Completionist-NG/blob/master/EXCEPTIONS.md).

The licence covers the source code. It doesn't grant permission to redistribute Bethesda's game assets or other third-party material.
