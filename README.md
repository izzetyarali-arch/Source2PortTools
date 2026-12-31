# Source2PortTools

Source2PortTools is a Windows tool written in C++17 and Qt5 that converts Source 1 and Source 2 assets into Source 2 addons. It writes models, animations, textures, materials, particles, sounds, maps and SFM sessions for Half-Life: Alyx (and S2FM), Counter-Strike 2, Deadlock and S&Box. Blender, Crowbar, VTFEdit and Python are not required at any step.

Binaries are on the [Releases](https://github.com/izzetyarali-arch/Source2PortTools/releases/latest) page, and the step-by-step guide lives on the [Valve Developer Community wiki](https://developer.valvesoftware.com/wiki/Source2PortTools). Bugs go to [GitHub Issues](https://github.com/izzetyarali-arch/Source2PortTools/issues/new/choose) or the [Discord server](https://discord.gg/Kwc4ZZNqfN).

![Source2PortTools main window](docs/main_window.jpg)

## Supported Games and Formats

The source can be a Source 1 game directory (HL2, Black Mesa, L4D2, SFM, Garry's Mod content), a `.vpk` archive, a Garry's Mod `.gma` addon, a Steam Workshop link or item ID, or compiled assets inside another Source 2 game's VPK. Other engines are handled by plugins.

| Target | Output |
| :--- | :--- |
| Half-Life: Alyx / S2FM | Addon content compiled by the built-in compiler or by Alyx's `resourcecompiler.exe` |
| Counter-Strike 2 | Materials on `csgo_complex`, `csgo_simple` and `csgo_glass`, CS2 lights, fog and sky in maps, compiled with CS2's `resourcecompiler.exe` |
| Deadlock | Source files on Deadlock's `pbr`, `environment_blend` and `cables` shaders plus Deadlock entities, until its Workshop Tools ship |
| S&Box | PNG textures, S&Box materials, `.sound` events, `.vmap` maps and `.prefab` particles in the project's `Assets` folder; the S&Box editor compiles them |

| Source 1 input | Source 2 output |
| :--- | :--- |
| `.mdl` models | `.vmdl` / `.vmdl_c`, binary DMX meshes and animations, collision and ragdolls, bodygroups, flexes |
| `.vtf` textures | `.png` / `.tga`, `.vtex` / `.vtex_c`, generated normal, roughness, metalness, AO and height maps |
| `.vmt` materials | `.vmat` / `.vmat_c` on HLA shaders, including the eye shader and wrinkle maps |
| `.pcf` particles | `.vpcf` / `.vpcf_c` |
| `.wav`, `.mp3` audio | `.vsnd_c` and `.vsndevts` sound events |
| Skyboxes | HDR panoramas |
| SFM `.dmx` sessions | Source 2 Filmmaker sessions |
| `.bsp` maps | Hammer 5 `.vmap` |

## Features

Conversion and compiling run in parallel on every core. Thread count, process priority and a RAM ceiling are set in Preferences, and models start compiling while materials are still being written.

- Built-in reader for `.mdl` (v44 to v49), `.vvd`, `.vtx`, `.phy` and `.ani` that writes binary DMX and `.vmdl` directly.
- Built-in Source 2 compiler for Half-Life: Alyx models, materials, textures, particles and sounds. Maps, CS2 and the few cases it does not cover yet go to `resourcecompiler.exe`; Preferences decides which compiler runs.
- Source 2 to Source 2 extraction from VPKs. When a model has more bone influences per vertex than the target engine allows, the weights are refitted against its own animations.
- Steam Workshop download by link or ID, and native unpacking of `.gma` and older `_legacy.bin` addons.
- BC7 compression, image filters and PBR generation on the GPU through Direct3D 12 + DirectML, Direct3D 12 or Direct3D 11.
- SFM to S2FM session conversion with cameras, lights, the timeline and skeleton mapping. The models, materials, sounds and particles the session uses are ported along with it.
- Optional 1x to 3x subdivision for curved and organic meshes; hard corners, flat faces, skinning and flexes are kept.
- Missing files are looked up in installed games and their VPKs, and large batches can be paused and resumed.

The program ships with locally trained neural networks, about 10.2M parameters in total, for texture upscaling, compression cleanup, PBR map synthesis, parallax height maps, surface classification and facial wrinkle maps. They run offline on the CPU or GPU.

The interface comes in 39 languages, with dockable panels, a self-updater and a `.s2theme` theme editor (Modern, Classic, Cyberpunk and Dracula are included).

<details>
<summary>Conversion notes and screenshots</summary>

![Porting a Left 4 Dead 2 character to Half-Life: Alyx](docs/port.gif)

*A Left 4 Dead 2 character (model, animations, materials, textures) ported to a Half-Life: Alyx addon.*

### Models and Animations

Embedded and external animation sets (`*_animations.mdl`, `$includemodel`) are extracted and linked to the model. Geometry, physics and animations are written as binary DMX. `.phy` files become Source 2 collision hulls, and ragdolls get one body per bone with the original joint limits.

Flex controllers such as `jaw_drop`, `blink` and the left/right pairs keep the rules that drive them in SFM. Left/right pairs can optionally be merged into one slider. Models that studiomdl split into `clamped1` to `clamped8` bodyparts are put back together. A corrupted or mismatched `.vtx` chunk is skipped instead of crashing the port. Human models get eye sockets and eye reflections set up.

![Ported L4D2 Coach in ModelDoc](docs/modeldoc.jpg)

*The Left 4 Dead 2 Coach in Half-Life: Alyx ModelDoc, with materials, skins, animations, flexes and attachments.*

### Textures and Materials

About 35 VTF formats are decoded in-process: DXT1/3/5, ATI1N/ATI2N, the 8-bit RGB/RGBA variants and 16/32-bit float HDR. Animated textures and sprite sheets are packed into `.mks` sheets and resized when they do not fit.

Material lookup follows `$cdmaterials` and falls back to a file name search for kitbashed models. Wall and floor materials can get a generated height map for the HLA parallax shader. Materials without a detail texture receive a subtle detail normal that matches the surface (skin, stone, metal, wood or fabric).

![Brick texture before and after upscaling and PBR generation](docs/texture_before_after.jpg)

*The original 512x512 L4D2 brick VTF, the 1024x1024 upscaled color map and the generated PBR maps.*

### Maps

Brushes, faces, displacements, entities, static props and I/O connections from a `.bsp` are rebuilt into a Hammer 5 `.vmap` without going through a `.vmf`. Displacement blend weights become vertex paint. Overlays, decals, grass sprites and detail props are kept.

Assets packed inside community `.bsp` files are extracted together with the map's external dependencies. Whole entity categories (NPCs, lights, triggers, props, decals, grass and so on) can be left out. `light_environment`, `light` and `light_spot` become Source 2 lights, the skybox becomes `env_sky`, and a light probe volume is added.

![Converted c1m4_atrium map in Hammer 5](docs/hammer.jpg)

*Left 4 Dead 2's `c1m4_atrium` converted to `.vmap` and opened in Half-Life: Alyx Hammer.*

### Resource Management

When memory reaches the configured limit, new jobs wait for running ones instead of aborting the batch. On an HDD, file scanning drops to fewer threads so the disk does not thrash. Paths longer than the 260-character Windows limit are shortened. The status bar shows memory, CPU use and free space on the target drive, and the port stops with a clear message if that drive fills up.

![Preferences dialog](docs/preferences.png)

*Preferences: GPU backend, compiler selection and resource limits.*

</details>

## Plugins

Importers for non-Source engines are installed, turned on or off, and removed from the Plugins page inside the program.

| Plugin | Formats | Status |
| :--- | :--- | :--- |
| RE Engine Asset Importer | Capcom RE Engine `.mesh`, `.mdf2`, `.tex`, `.mot` / `.motlist`, facial flexes, cloth and hair physics, `.efx` particles, Wwise `.bnk` / `.pck` audio | Experimental. Tested on Devil May Cry 5; other RE Engine games have not been tested yet |

## Requirements and Installation

You need Windows 10 or 11 (64-bit) and a GPU with DirectX 11 (feature level 11_0). DirectX 12 is recommended.

Depending on the target game:

- Half-Life: Alyx with the Workshop Tools. They are required for maps, and `resourcecompiler.exe` is found automatically.
- Counter-Strike 2 with the CS2 Workshop Tools, which compile CS2 addons.
- The S&Box editor, which compiles the output when it opens the project.
- Nothing for Deadlock yet. Only source files are written.

Download the latest `.zip` from [Releases](https://github.com/izzetyarali-arch/Source2PortTools/releases/latest), extract it anywhere and run `Source2PortTools.exe`. There is no installer. The Visual C++ runtime is in the `runtime` folder.

## Command Line

`Source2PortTools-cli.exe` sits next to the GUI executable and runs the same pipeline from a terminal.

```bash
# Port a game folder to an Alyx addon, compile it, and pull missing files from installed games
Source2PortTools-cli port "E:/hl2" "C:/Steam/steamapps/common/Half-Life Alyx/content/hlvr_addons/my_addon" --compile --rescue

# Port only the listed models
Source2PortTools-cli port "E:/hl2" "C:/.../hlvr_addons/my_addon" models/alyx.mdl models/props_c17/oildrum001.mdl

# Port to Counter-Strike 2 (the game is also detected from a csgo_addons folder)
Source2PortTools-cli port "E:/hl2" "C:/.../csgo_addons/my_addon" --game cs2 --compile

# Convert a BSP map to a Hammer 5 VMAP
Source2PortTools-cli map "E:/hl2/maps/d1_trainstation_01.bsp" "maps/d1_trainstation_01.vmap"
```

<details>
<summary>All commands and flags</summary>

| Command | Description |
| :--- | :--- |
| `port <source> <addon> [file ...]` | Port a folder, `_dir.vpk`, `.gma`, Workshop item, or only the listed files into a target addon |
| `session <in.dmx> <addon> [out.dmx]` | Convert an SFM session to S2FM |
| `decompile <model.mdl> [folder]` | Decompile a `.mdl` to SMD/DMX + QC (`--transform` converts to Source 2 axes) |
| `map <map.bsp> <out.vmap>` | Convert a BSP map to a Hammer 5 VMAP |
| `texture <file.vtf> [out prefix]` | Decode a VTF to TGA (`--mips` exports every mip level) |
| `wrinkle <color> [normal] [ao]` | Generate squish and stretch wrinkle maps for a face texture |
| `compile-model <addon .vmdl>...` | Compile models with the built-in compiler (`--out <folder>` sets the output path) |
| `compile-material <addon .vmat>...` | Compile materials, or a folder of `.vmat` files, without resourcecompiler |
| `compile-texture <addon .vtex>` | Compile a `.vtex` without resourcecompiler |
| `compile-particle <addon .vpcf>...` | Compile particle systems without resourcecompiler |
| `compile-sound <addon .wav/.mp3>...` | Compile audio files without resourcecompiler |
| `check` | Verify that every internal module initializes |
| `version` | Print the application version |
| `help` | List commands and flags (`<command> --help` gives per-command help) |

`port` takes these flags:

```
--types models,textures,materials,particles,maps,sounds,sessions
--game hla|cs2|deadlock|sbox
--compile
--compiler both|native|rc
--rescue
--rescue-vpks / --no-rescue-vpks
--merge-flexes
--subdivide [1..3]
--no-pbr
--pbr-ai
--max-size <N|original>
--format png|tga
--flat
--skip-existing
--threads <N>
--gpu-api d3d11|d3d12|directml
```

The `compile-*` commands accept `--threads <N>`. Messages follow the UI language unless `--lang tr|en` is given, and `--verbose` prints the full technical log. An unknown flag is reported as an error rather than ignored.

| Exit code | Meaning |
| :--- | :--- |
| `0` | Success |
| `1` | Runtime or conversion error |
| `2` | Invalid arguments |

More examples:

```bash
# Port a Steam Workshop item by link or ID
Source2PortTools-cli port "https://steamcommunity.com/sharedfiles/filedetails/?id=123456789" "C:/.../hlvr_addons/my_addon"

# Port only models and materials, without compiling
Source2PortTools-cli port "E:/hl2" "C:/.../hlvr_addons/my_addon" --types models,materials

# Port a compiled Deadlock model with its animations into Alyx
Source2PortTools-cli port "C:/.../Deadlock/game/citadel/pak01_dir.vpk" "C:/.../hlvr_addons/my_addon" models/heroes_wip/abrams/abrams.vmdl_c --game hla --compile

# Convert an SFM session for Source 2 Filmmaker
Source2PortTools-cli session "E:/sfm/elements/sessions/scene.dmx" "C:/.../my_addon"

# Decompile a single model to SMD/DMX + QC
Source2PortTools-cli decompile "models/alyx.mdl" "output/alyx"
```

</details>

## Performance

A full Half-Life: Alyx character port, including models, materials and compiling, takes about 17.6 s.

Converting the whole Half-Life 2 content folder (43,791 files, 8.77 GB) with textures upscaled to 2048x2048 took 49 min 26 s on an HDD with v1.0.0. Upscaling and PBR generation account for more than 90% of that, so keeping the texture size at Original cuts both the time and the disk usage by a large margin. Since v1.1.0 inference runs on GPU tensor cores and upscaled textures are cached between ports.

Times depend on the drive, the core count, the GPU and the texture size.

<details>
<summary>Half-Life 2 benchmark breakdown</summary>

Conversion only (no compiling), 2048x2048 upscaling, 16 worker threads, source on an HDD, v1.0.0.

| Metric | Value |
| :--- | :--- |
| Source | 43,791 files (8.77 GB) |
| Assets converted | 27,779 |
| Output | 110,911 files (47.1 GB) |
| Total time | 49 min 26 s |
| Peak RAM | 7.45 GB |

| Stage | Files | Time |
| :--- | ---: | ---: |
| Models | 3,312 | 65 s |
| Textures | 7,243 | 23 min 12 s |
| Materials | 7,052 | 22 min 36 s |
| Particles | 61 | 1 s |
| Sounds / maps / other | 10,111 | 75 s |

</details>

## Bug Reports

Open an issue on [GitHub](https://github.com/izzetyarali-arch/Source2PortTools/issues/new/choose) or post on [Discord](https://discord.gg/Kwc4ZZNqfN). Attach these if you can:

- the latest `Run_Log_....txt` from the `logs` folder and `source2porttools.log` next to the executable

The program only goes online to check this repository for updates and plugin manifests. Anything you write in the optional feedback panel is sent only when you submit it.

Closed source. This repository hosts releases, plugins and bug reports. Developed by İzzet Yaralı.
