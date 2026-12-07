# AI Modeling Studio (AI-Workflow-Free)

This is a complete DIY 3D figure generation studio — you point it at a picture of a dragon/character/toy, and it automatically generates a clean, colour, 3D-printable model with optional articulation (joints for poseability). It runs entirely on your local machine using AI models (Hunyuan3D, ComfyUI, Blender). The model and colour reviews approve themselves when every check passes; tick **Advanced mesh and paint** to approve each step yourself.

Windows image-to-3D-print workflow: reference pictures -> background removal -> Hunyuan3D-2 multi-view mesh (ComfyUI) -> geometry check -> joints (optional) -> AI paint colours -> Bambu Studio colour 3MF.

Current version: **0.021 (setup build 2026-12-07-2)** - new PC, repair or upgrade: `AI-Modeling-Studio-0.021-Setup.exe`

## Requirements (pinned)

| Part | Version |
|---|---|
| Windows + NVIDIA GPU 3080 10Gb Card OR BETTER !!!| driver 580+ |
| Python | 3.15.1 (Python install manager) |
| Blender | 5.2.2 + ThreeMF_io extension |
| ComfyUI portable | 0.42.1 (torch 2.14.0+cu130) |
| Models | Hunyuan3D-2 MV + single view, BiRefNet |
| AI paint runtime | uv 0.12.24, Python 3.12.15, torch 2.6.0+cu126, Hunyuan3D-2 paint (~19 GB) |
| Video reader | ffmpeg 7.1 |
| Optional | llama.cpp b11768 + Qwen2.5-VL-7B vision model (two GGUF files), Bambu Studio |

Smart install keeps a working Python 3.15.x, Blender 5.2.x, ComfyUI and llama.cpp that are already on the PC; Full install installs the pinned versions.

## Repo layout
| Folder | Contents | Installed to |
|---|---|---|
| `studio/` | the program (launcher, UI, pipeline, tests, Bambu templates). Files listed in `installer/payload_manifest.json` are the current program; other files in this folder are retired ones kept for history | `C:\AI-Workflow-Auto` |
| `comfyui/custom_nodes/ai_workflow_portal/` | ComfyUI node used by the workflows | `<ComfyUI>\custom_nodes` |
| `installer/` | `setup.nsi`, `payload_files.nsh` (the packed file list), `engine.ps1`, `payload_manifest.json`, `defaults/` (settings for a new PC), `Build-Installer.bat` | - |
| `updates/<version>/` | single-file update .bat files for an existing install | - |
| `tools/` | read-only collectors and the nozzle-template builder | - |
| `docs/` | project documents (state, source map, workflow map, standards, test matrix, known issues, release manifest) | - |
| `old/` | earlier material (kept as is) | - |

Not in the repo: jobs, source images, logs, backups, model files, access tokens (see `.gitignore`).

## Install
- New PC, repair or upgrade: run `AI-Modeling-Studio-0.021-Setup.exe`. Smart = install only what is missing or broken; Full = reinstall everything (jobs, models and settings kept). Tick "Check only" first to see what it would do.
- A new PC gets ComfyUI and llama.cpp inside the studio folder (`C:\AI-Workflow-Auto\ComfyUI_windows_portable`, `C:\AI-Workflow-Auto\llama`); an existing install keeps its own paths.
- Downloads (internet needed on a new PC): Python, Blender, ComfyUI, the Hunyuan3D / BiRefNet models (~10 GB), the AI paint runtime (~19 GB), ffmpeg, and optionally llama.cpp + the vision model (~5.5 GB) and Bambu Studio. Every model file is SHA-256 checked.
- Older Setup .exe files in the repo root are kept for history; use the newest one.

## Build the installer
Install NSIS 3.x, then double-click `installer\Build-Installer.bat`. Output: `dist\AI-Modeling-Studio-0.021-Setup.exe`.

## Notes
- `.gitattributes` turns off line-ending conversion: installers check file SHA-256 hashes (e.g. `WORKER_SHA256` in `hunyuan_color_bridge.py`), so files must stay byte-identical.
- `studio/` matches the installed copy on GAMING-2026 as of 2026-12-07 (0.020 Part 13b.6 = release 0.021); hashes in `installer/payload_manifest.json`.

## Using the studio (0.021)
- **Image to 3D:** upload pictures (or a sheet / turntable video), approve the model, optionally add joints, then the colour stage.
- **Colours:** AI paint makes `model-bambu-aipaint.3mf` with 4-9 filaments. After the export, **Re-colour** changes the count without painting again.
  - **Has props included:** a prop (for example a pinwheel) is found in the pictures; the creature gets its colours automatically and the rest go to the prop. **Creature colours** (Auto / 2-9) overrides the creature's count.
  - **Lower legs:** From the drawing / Light brown.
  - Markings use one brown, spots are cleaned, hooves are brown, and the eyes come from your picture on both sides of the face (white, round pupil).
- **Nozzle** 0.4 / 0.6 mm (both H2C nozzles). Reviews approve themselves when every check passes; tick **Advanced mesh and paint** to review a job yourself.
- Open the 3MF in Bambu Studio and check the colours before printing.
