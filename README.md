# Qteee

**A native video editor and motion-graphics studio, built from scratch in C++ and Vulkan.**

> [!NOTE]
> **Qteee is under development.** The download is a preview build only, and "Qteee" is a development name, so the final product may ship under another name.

**Website:** https://qteee.vercel.app
**Download (Windows, portable):** [latest release](../../releases/latest)

![Qteee Studio workspace](assets/qteee-studio.png)

Qteee combines editing, After Effects-style motion graphics, Resolve-style color grading, audio effects and image layers in one GPU-accelerated app. No game engine, no Electron, and no editing SDK.

| Workspace | What it does |
|---|---|
| **Media** | Multi-track editing with trimming, splitting, transitions, markers and real-time playback |
| **Studio** | Compositions, keyframes, a graph editor, masks, track mattes, precomps, text animators, JavaScript expressions |
| **Color** | Color wheels, curves, qualifiers, windows and live scopes |
| **Audio** | Mixer and effects rack: EQ, dynamics, reverb, delay, denoise, de-hum, de-reverb and more |
| **Image** | Pixel layers, brushes, shapes, clipping masks, history |
| **Export** | FFmpeg encoding with audio mixdown |

## Under the hood

- **Vulkan** render pipeline with Skia on the GPU; FFmpeg **hardware decode** (D3D11VA)
- **Two-tier GPU/CPU frame cache** for instant scrubbing and replay
- **Keyframe engine** with a Bézier solver and graph editor; **command-pattern undo/redo** on a dedicated edit thread
- **SDF / MSDF text**, shape layers, Lottie, SVG, SkSL effects, motion blur, 3D camera layers
- **Agent API**, so an LLM can edit the timeline through tool calls

About 114k lines of C++ and 17k lines of QML, in 467 commits.

## Performance

Measured with Qteee's playback benchmark on an **RTX 3050 Laptop GPU** using the development build: 10 seconds of steady playback of a 60 fps timeline. The preview download is slower for now.

| Timeline | Frames shown | Avg time per frame |
|---|---|---|
| 1080p60 H.264, 1 layer | 58.7 fps | 2.8 ms |
| 4K60 H.264, 1 layer | 57.4 fps | 3.8 ms |
| 4K60 HEVC, 1 layer | 58.3 fps | 3.8 ms |
| 4K60 H.264, 2 stacked layers | 57.4 fps | 5.2 ms |

## In progress

These are being worked on now, so the preview build doesn't have them yet:

- **The Qteee language:** a scripting language for Qteee, for describing and editing timelines in code
- **Fine-tuned LLMs for Qteee language:** fine-tuning language models to write Qteee language, so the built-in agent can edit videos by writing it
- **Stacked 4K layers at 60 fps:** faster decoding and upload, so several 4K layers play back at full frame rate

## Why the source is private

Qteee is about a year of solo work: evenings, weekends and a lot of rewrites, from a blank Vulkan window to a full editor with its own renderer, animation engine and six workspaces. Because so much of my time is in it, I'm not ready to make the source public yet.

The full source lives in a private repository: **[Raushan-kumar-yadav/QteeeVulkan](https://github.com/Raushan-kumar-yadav/QteeeVulkan)** (visible to collaborators only).

**Recruiters, interviewers and engineers:** email **raushankumar911316@gmail.com** and I'll give you read access.

## Try it

1. Download `Qteee-portable-win64.zip` from the [latest release](../../releases/latest).
2. Extract it anywhere and keep all the files together.
3. Run `Qteee.exe`. If SmartScreen warns you, click **More info → Run anyway** (the app isn't code-signed yet).

**Requirements:** Windows 10/11 64-bit, a GPU with Vulkan 1.2 and a current driver (NVIDIA, AMD or Intel), 8 GB+ RAM recommended for 4K.

This is a preview build of software that's still in development, so expect rough edges.

---

© 2026 Roshan Kumar. Qteee (a development name) is proprietary software. All rights reserved. Third-party components (Qt, FFmpeg, Skia and others) are under their own licenses; see `THIRD_PARTY_NOTICES.txt` in the download.
