# Qteee

**A native video editor and motion-graphics studio, built from scratch in C++ and Vulkan.**

🌐 **Website:** https://raushan-kumar-yadav.github.io/Qteee/
⬇️ **Download (Windows, portable):** [latest release](../../releases/latest)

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

Measured with Qteee's playback benchmark on an **RTX 3050 Laptop GPU**: 10 seconds of steady playback of a 60 fps timeline, using the same Release build as the download.

| Timeline | Frames shown | Avg time per frame |
|---|---|---|
| 1080p60 H.264, 1 layer | 58.4 fps | 2.0 ms |
| 4K60 H.264, 1 layer | 58.5 fps | 6.6 ms |
| 4K60 HEVC, 1 layer | 58.7 fps | 6.6 ms |
| 4K60 H.264, 2 stacked layers | 53.5 fps | 18.7 ms |

## 🔒 Why is the source private?

Qteee is more than a year of solo work: evenings, weekends and a lot of rewrites, from a blank Vulkan window to a full editor with its own renderer, animation engine and six workspaces. Because so much of my time is in it, I'm not ready to make the source public yet.

The full source lives in a private repository: **[Raushan-kumar-yadav/QteeeVulkan](https://github.com/Raushan-kumar-yadav/QteeeVulkan)** (visible to collaborators only).

**Recruiters, interviewers and engineers:** email **raushankumar911316@gmail.com** and I'll give you read access.

## Try it

1. Download `Qteee-portable-win64.zip` from the [latest release](../../releases/latest).
2. Extract it anywhere and keep all the files together.
3. Run `Qteee.exe`. If SmartScreen warns you, click **More info → Run anyway** (the app isn't code-signed yet).

**Requirements:** Windows 10/11 64-bit, a GPU with Vulkan 1.2 and a current driver (NVIDIA, AMD or Intel), 8 GB+ RAM recommended for 4K.

This is a preview build, so expect rough edges.

---

© 2026 Roshan Kumar. Qteee is proprietary software. All rights reserved. Third-party components (Qt, FFmpeg, Skia and others) are under their own licenses; see `THIRD_PARTY_NOTICES.txt` in the download.
