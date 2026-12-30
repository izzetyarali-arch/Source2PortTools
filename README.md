<p align="center">
  <img src="docs/logo.png" width="128" alt="Source2PortTools">
</p>

<h1 align="center">Source2PortTools</h1>

<p align="center">
  Ports Source 1 and Source 2 models, animations, textures, materials, particles, sounds, maps and SFM sessions to <b>Source 2</b> in one click:<br>
  <b>Half-Life: Alyx / S2FM</b> · <b>Counter-Strike 2</b> · <b>Deadlock</b> · <b>S&amp;Box</b>
</p>

<p align="center">
  <a href="https://github.com/izzetyarali-arch/Source2PortTools/releases/latest"><b>⬇ Download</b></a> ·
  <a href="https://discord.gg/Kwc4ZZNqfN"><b>💬 Discord</b></a> ·
  <a href="https://developer.valvesoftware.com/wiki/Source2PortTools"><b>📖 Valve Developer Wiki</b></a> ·
  <a href="https://github.com/izzetyarali-arch/Source2PortTools/issues/new/choose"><b>🐞 Report a Bug</b></a>
</p>

<p align="center">
  <img src="docs/main_window.jpg" width="820" alt="Source2PortTools main window">
</p>

---

## What does it do?

Point it at a game folder or archive, pick the target game and your addon (or S&Box project), and the program does the rest. Sources it reads:

- **Source 1 games:** game folders (HL2, Black Mesa, L4D2, SFM, GMod content...), `.vpk` archives, Garry's Mod addons (`.gma`) and Steam Workshop links.
- **Source 2 games:** compiled models (with animations), materials, textures and particles from other Source 2 games, such as Deadlock, Counter-Strike 2 or Half-Life: Alyx. VPK archives can be browsed and single files picked or extracted.
- **Other engines through plugins:** the RE Engine plugin *(experimental)* reads Capcom RE Engine games; see [Plugins](#plugins).

Target games:

| Target | Output |
|---|---|
| **Half-Life: Alyx / S2FM** | Addon content compiled by the program's own compiler or by Alyx's `resourcecompiler.exe` |
| **Counter-Strike 2** | Materials on CS2's own shaders (`csgo_complex`, `csgo_simple`, `csgo_glass`...), CS2 lights, fog and sky in maps; compiled by CS2's `resourcecompiler.exe` |
| **Deadlock** | Materials on Deadlock's `pbr`, `environment_blend` and `cables` shaders, maps with Deadlock's entities. Source files only until Deadlock's Workshop Tools come out |
| **S&Box** | Assets in the project's `Assets` folder: PNG textures, S&Box materials, `.sound` events, `.vmap` maps and `.prefab` particle effects; the S&Box editor compiles them |

What each Source 1 asset becomes:

| Source 1 | Source 2 output |
|---|---|
| `.mdl` models | `.vmdl` / `.vmdl_c` + binary DMX meshes, animations, physics and ragdolls, bodygroups, flexes/morphs |
| `.vtf` textures | `.png` / `.tga` + `.vtex` / `.vtex_c`, generated PBR maps (normal, roughness, metalness, AO, height) |
| `.vmt` materials | `.vmat` / `.vmat_c` (Valve's HLA shaders, eye shader and wrinkle maps included) |
| `.pcf` particles | `.vpcf` / `.vpcf_c` |
| Sounds (`.wav`, `.mp3`) | `.vsnd_c` + sound events (`.vsndevts`) |
| Skyboxes | HDR panorama |
| SFM sessions (`.dmx`) | Source 2 Filmmaker sessions |
| `.bsp` maps | `.vmap` |

No external tools needed: no model decompiler, 3D modeling program, texture converter or Source 2 asset viewer. Everything runs inside the program, compiling included. For Half-Life: Alyx the program has its own compiler for models, materials, textures, particles and sounds; the game's `resourcecompiler.exe` from the Workshop Tools is used for maps, for the few things the program's own compiler does not cover yet, and for Counter-Strike 2.

<p align="center">
  <img src="docs/port.gif" width="820" alt="Porting a Left 4 Dead 2 character to Half-Life: Alyx">
  <br><sub>Porting a Left 4 Dead 2 character (model, animations, materials and textures) to a Half-Life: Alyx addon.</sub>
</p>

A step-by-step guide is on the <a href="https://developer.valvesoftware.com/wiki/Source2PortTools">Valve Developer Community wiki</a>.

---

## Highlights

- **Native C++17:** a single multi-threaded application with a Qt5 interface. No Python, no external converters.
- **Four target games:** Half-Life: Alyx / S2FM, Counter-Strike 2, Deadlock and S&Box. Options → Target game picks one; shaders, map entities, file formats and the compiler follow the game. The command line detects the game from the addon folder or takes `--game`.
- **Source 2 → Source 2:** compiled `.vmdl_c` models with their animations, `.vmat_c` materials, `.vtex_c` textures and `.vpcf_c` particles from one Source 2 game become source files for another, straight from the game's VPK archives. Models with more bone influences per vertex than the target supports get weights refitted to their own animations, so faces and joints keep their shape.
- **Plugins:** importers for other engines are installed from the program's Plugins page; see [Plugins](#plugins).
- **Built-in model decompiler:** reads `.mdl` (v44–v49), `.vvd`, `.vtx`, `.phy` and `.ani` directly and writes binary DMX meshes and animations plus `.vmdl`, keeping skeleton, animations, flexes and physics.
- **Pause and resume:** a long port can be paused; running files finish and nothing new starts until you resume.
- **Its own compiler:** models, materials, textures, particle systems, sounds and sound events are written straight to their compiled Source 2 files, without resourcecompiler. It comes with the material types and particle rules it has learned from resourcecompiler, so a fresh install compiles most content directly. In Preferences you choose the program's compiler, resourcecompiler, or both (the default).
- **Steam Workshop and Garry's Mod addons:** paste a Workshop link or item number into the source field and the item is downloaded and unpacked (one already in your Steam library is used from there). `.gma` addons, and older `_legacy.bin` Workshop downloads, are unpacked automatically; no gmad needed.
- **Model subdivision:** optional smoothing (1x to 3x) for curved and organic surfaces. Hard corners, flat faces, the round rims of wheels and pipes, flexes and skinning are kept, and only edges that still look angular are split.
- **SFM sessions to S2FM:** animation, cameras, lights and the timeline carry over; bones are matched to the ported skeletons, and the models, materials, sounds and particles the session uses are found and ported with it.
- **GPU work:** BC7 texture compression, AI upscaling, PBR maps and image filters run on the graphics card through Direct3D 12 + DirectML (tensor cores), Direct3D 12 or Direct3D 11.
- **PBR material generation:** Source 1 shaders (`VertexLitGeneric`, `LightmappedGeneric`, `EyeRefract` and more) become Source 2 PBR materials, on the shaders the target game's own content uses. Normal, roughness, metalness and AO maps are generated, optionally with a trained AI model, and textures can be upscaled by an AI upscaler.
- **Built-in AI:** neural networks with about 10.2 million parameters in total, trained from scratch for this program, help the port along: texture upscaling and cleanup, PBR maps, parallax height maps, surface types and wrinkle maps. It runs locally on the CPU or GPU, with no internet connection and no third-party model.
- **Missing file recovery:** models, materials, particles and sounds a port needs but the source folder lacks are looked up in installed games (loose files and `.vpk` archives) and ported with it.
- **Parallel by design:** conversion runs on every core; models compile in parallel while materials are still compiling.
- **39 languages, themes and dockable panels:** the interface speaks 39 languages. The theme library comes with Modern, Classic, Cyberpunk and Dracula; the theme editor makes your own from any of them and shares it as a single `.s2theme` file. Panels can be docked where you want them.
- **Built-in updater:** the program can update itself to the next release.

---

## Measured Performance

**The full Half-Life 2 content folder**, conversion only (no compiling), textures upscaled to 2048×2048, 16 worker threads, source on an HDD (measured with v1.0.0):

| | |
| :--- | :--- |
| Source | 43,791 files, 8.77 GB |
| Assets converted | 27,779 |
| Output | 110,911 files, 47.1 GB |
| Total time | **49 min 26 s** |
| Peak memory | 7.45 GB |

| Stage | Files | Time |
| :--- | ---: | ---: |
| Models | 3,312 | 65 s |
| Textures | 7,243 | 23 min 12 s |
| Materials | 7,052 | 22 min 36 s |
| Particles | 61 | 1 s |
| Sounds / maps / other | 10,111 | 75 s |

Over 90% of the time goes to texture upscaling and PBR map generation. With the texture size set to **Original**, both the time and the output size drop sharply. Since v1.1.0 the AI runs on the GPU's tensor cores, and upscaled textures are kept, so a texture ported again is not upscaled a second time.

**Half-Life: Alyx character port** (models, materials and full compiling): **17.6 s**.

Times depend on the drive (HDD/SSD), core count, GPU and texture sizes.

---

## Details

### Models & Animations
- Embedded and external animation packages (`*_animations.mdl`, `$includemodel`) are extracted and linked to the model.
- Meshes, physics and animations are written as binary DMX only.
- `.phy` physics models become Source 2 collision shapes; ragdolls get one body per bone with their Source 1 joint limits.
- Flex sliders keep their Source 1 controllers (`jaw_drop`, `blink`, right / left pairs...) and the rules that drive them, like in SFM. Optionally each right / left pair can be merged into one slider.
- Large models that studiomdl split into extra bodyparts (`clamped1`…`clamped8`) are kept whole.
- Damaged `.vtx` files, or ones written by a different compiler version, are read safely: an unreadable part is skipped instead of crashing.
- Eye reflections and eye sockets are set up for human models.
- Subdivision (Model content → "Subdivide models", off by default) smooths low-poly curves at 1x, 2x or 3x.

<p align="center">
  <img src="docs/modeldoc.jpg" width="820" alt="A ported model in ModelDoc">
  <br><sub>The ported Left 4 Dead 2 Coach in Half-Life: Alyx's ModelDoc: materials, skins, animations, flexes and attachments carried over, compiled with no errors.</sub>
</p>

### Textures & Materials
- About 35 VTF formats are decoded in-process: DXT1/3/5, ATI1N/ATI2N, 8-bit RGB/RGBA variants and HDR (16/32-bit float).
- Animated textures and sprite sheets become `.mks` sheets, downscaled when needed to fit.
- Material paths follow the model's `$cdmaterials`. When a model built from parts of several packs has a material in another folder, it is found by file name.
- Optional parallax: wall and floor materials get a height map and HLA's parallax shader, so bricks and stones gain depth.
- Materials without their own detail get a subtle detail normal map by surface type (skin, stone, metal, wood, fabric).

<p align="center">
  <img src="docs/texture_before_after.jpg" width="820" alt="Texture before and after, with the generated PBR maps">
  <br><sub>A Left 4 Dead 2 brick texture: the original 512×512 VTF, the AI-upscaled 1024×1024 color map, and the PBR maps generated with it.</sub>
</p>

### Maps
- `.bsp` brushes, faces, displacements, entities, static props and I/O connections are rebuilt as a Hammer 5 `.vmap`, without an intermediate `.vmf`.
- Displacement blend painting becomes Hammer 5 vertex paint; overlays and decals are placed on their surfaces; grass sprites and detail models are carried over.
- Files embedded in the `.bsp` (community maps' own textures, models and sounds) are extracted, and the materials, models, sounds and particles the map uses are found and ported with it.
- Each kind of entity (NPCs, sounds, props, lights, triggers, particles, decals, grass...) can be left out of the map.
- `light_environment`, `light` and `light_spot` become Source 2 lights; skybox names become `env_sky`; a light probe volume is added automatically.

<p align="center">
  <img src="docs/hammer.jpg" width="820" alt="A converted map in Hammer 5">
  <br><sub>Left 4 Dead 2's <code>c1m4_atrium</code> converted to a <code>.vmap</code> and opened in Half-Life: Alyx's Hammer, with its props, materials and entities.</sub>
</p>

### Resource Use
- Cores, the RAM limit, process priority and the texture cache size are set in Preferences. The RAM limit is enforced: at the limit no new file is started until running ones finish, so the port slows down instead of stopping.
- The status bar shows the program's memory, CPU use and free space on the destination drive; when the drive fills up, the port stops with one clear message.
- When the source folder is on an HDD, file scanning uses fewer threads so the disk head does not keep seeking.
- Folder and file names that would exceed Windows' 260-character path limit are shortened automatically.

<p align="center">
  <img src="docs/preferences.png" width="640" alt="Preferences: GPU and compiling">
  <br><sub>Preferences: GPU backend, compiler choice and resource limits.</sub>
</p>

---

## Plugins

Importers for other engines come as plugins. Open the **Plugins** page in the program, pick one from the list and it is downloaded, checked and installed; plugins can be turned off or removed there too.

| Plugin | What it reads | State |
|---|---|---|
| **RE Engine Asset Importer** | Capcom RE Engine models (`.mesh`), materials (`.mdf2`), textures (`.tex`), animations (`.mot`, `.motlist`), facial flexes, cloth and hair physics, particles (`.efx`) and Wwise sounds (`.bnk`, `.pck`) | *Experimental.* Built and tested on Devil May Cry 5; other RE Engine games will be tested and the plugin updated as they are |

---

## Requirements

- Windows 10 / 11 (64-bit)
- DirectX 11 (feature level 11_0) capable GPU; DirectX 12 recommended
- For the target game you port to:
  - **Half-Life: Alyx** + **Half-Life: Alyx Workshop Tools** (needed for maps; recommended for everything else, the program finds `resourcecompiler.exe` by itself)
  - **Counter-Strike 2** + **CS2 Workshop Tools** (CS2 addons are compiled with CS2's `resourcecompiler.exe`)
  - **S&Box**: the S&Box editor compiles the project's assets when it opens the project
  - **Deadlock**: nothing yet; source files are written for when Deadlock's Workshop Tools come out

## Install

Download the latest `.zip` from [Releases](https://github.com/izzetyarali-arch/Source2PortTools/releases/latest), extract it anywhere and run `Source2PortTools.exe`. No installer; the Visual C++ runtime comes with the program in its `runtime` folder.

## Command Line

`Source2PortTools.exe` is the interface. Everything can also be done from a terminal with **`Source2PortTools-cli.exe`**, next to it:

```bash
# Full port (no compiling):
Source2PortTools-cli port "E:/hl2" "C:/Steam/steamapps/common/Half-Life Alyx/content/hlvr_addons/my_addon"

# Port and compile, looking for missing models and textures in installed games:
Source2PortTools-cli port "E:/hl2" "C:/.../hlvr_addons/my_addon" --compile --rescue

# Port a Steam Workshop item (link or item number):
Source2PortTools-cli port "https://steamcommunity.com/sharedfiles/filedetails/?id=123456789" "C:/.../hlvr_addons/my_addon"

# Selected files only:
Source2PortTools-cli port "E:/hl2" "C:/.../hlvr_addons/my_addon" models/alyx.mdl models/props_c17/oildrum001.mdl

# Only models and materials:
Source2PortTools-cli port "E:/hl2" "C:/.../hlvr_addons/my_addon" --types models,materials

# Port to Counter-Strike 2 (the game is also detected from a csgo_addons folder):
Source2PortTools-cli port "E:/hl2" "C:/.../csgo_addons/my_addon" --game cs2 --compile

# Port a compiled model with its animations from another Source 2 game's VPK:
Source2PortTools-cli port "C:/.../Deadlock/game/citadel/pak01_dir.vpk" "C:/.../hlvr_addons/my_addon" models/heroes_wip/abrams/abrams.vmdl_c --game hla --compile

# Convert an SFM session for Source 2 Filmmaker:
Source2PortTools-cli session "E:/sfm/elements/sessions/scene.dmx" "C:/.../my_addon"

# Convert a BSP map to a Hammer 5 VMAP:
Source2PortTools-cli map "E:/hl2/maps/d1_trainstation_01.bsp" "maps/d1_trainstation_01.vmap"

# Decompile a single model to SMD/DMX + QC:
Source2PortTools-cli decompile "models/alyx.mdl" "output/alyx"
```

| Command | What it does |
|---|---|
| `port <source> <addon> [file ...]` | Port a Source 1 / Source 2 folder, a `_dir.vpk`, a `.gma` file or a Steam Workshop item (link or number), or only the listed files, into an addon of the target game |
| `session <in.dmx> <addon> [out.dmx]` | Convert an SFM session for Source 2 Filmmaker |
| `decompile <model.mdl> [folder]` | Decompile a model (`--transform` turns it to Source 2 axes) |
| `map <map.bsp> <out.vmap>` | Convert a BSP map to a VMAP |
| `texture <file.vtf> [out prefix]` | Decode a VTF to TGA (`--mips` for every mip level) |
| `wrinkle <color> [normal] [ao]` | Make squish / stretch wrinkle maps for a face texture |
| `compile-model <addon .vmdl>...` | Compile models without resourcecompiler (`--out <folder>` to write elsewhere) |
| `compile-material <addon .vmat>...` | Compile materials (or every `.vmat` in a folder) without resourcecompiler |
| `compile-texture <addon .vtex>` | Compile a `.vtex` without resourcecompiler |
| `compile-particle <addon .vpcf>...` | Compile particle systems without resourcecompiler |
| `compile-sound <addon .wav/.mp3>...` | Compile sounds without resourcecompiler |
| `check` | Check that every program module works |
| `version` | Show the version |
| `help` | List every command and option (`<command> --help` works too) |

`port` options: `--types` (models, textures, materials, particles, maps, sounds, sessions), `--game hla|cs2|deadlock|sbox`, `--compile`, `--compiler both|native|rc`, `--rescue`, `--rescue-vpks` / `--no-rescue-vpks`, `--merge-flexes`, `--subdivide [1..3]`, `--no-pbr`, `--pbr-ai`, `--max-size <N|original>`, `--format png|tga`, `--flat`, `--skip-existing`, `--threads <N>`, `--gpu-api d3d11|d3d12|directml`. The `compile-*` commands take `--threads <N>` to compile several files at once. Messages follow the interface language, or `--lang tr|en`; `--verbose` shows the full technical log. A mistyped option is an error, not ignored. Exit code: `0` done, `1` failed or finished with errors, `2` wrong usage.

---

## Found a bug?

[Open an issue](https://github.com/izzetyarali-arch/Source2PortTools/issues/new/choose) or tell us on [Discord](https://discord.gg/Kwc4ZZNqfN). Please attach:
- the latest run log from the `logs` folder (`Run_Log_....txt`) and `source2porttools.log` (next to the executable),
- the `.dmp` file from the `crash` folder if it crashed,
- the name/path of the file that failed and a screenshot.

The program sends no data about you or your files. It only contacts this GitHub repository, to look for updates and to list plugins, and the optional feedback panel sends what you type there when you choose to send it.

---

<p align="center">
  Developer: <b>İzzet Yaralı</b><br>
  <sub>Closed source — this repository hosts releases, plugins and bug reports.</sub>
</p>
