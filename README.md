<div align="center">

# aostop

**CPU, memory, GPU and processes, as a module.**<br>
The task manager of [Agent OS](https://github.com/abzu-studio/agent-os), on its own.

[![Release](https://img.shields.io/github/v/release/abzu-studio/mini-releases-aostop?label=release&color=3341c9&style=flat-square)](https://github.com/abzu-studio/mini-releases-aostop/releases/latest)
[![Signed](https://img.shields.io/badge/builds-signed-3341c9?style=flat-square)](https://github.com/abzu-studio/agent-os/blob/main/docs/supply-chain.md#tool-releases)
[![Rust](https://img.shields.io/badge/rust-LTO-0c1117?style=flat-square)](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/aostop)
[![License: MIT](https://img.shields.io/badge/license-MIT-0c1117?style=flat-square)](LICENSE)

[Install](#install) · [Releases](https://github.com/abzu-studio/mini-releases-aostop/releases) · [Agent OS](https://github.com/abzu-studio/agent-os) · [Issues](https://github.com/abzu-studio/agent-os/issues)

</div>

The Agent OS task manager: graphs first. One graph per resource (CPU, memory,
GPU, power), each its own kind, filling the tile in a grid that follows its
shape. Click a graph and it opens into the processes, from most to least of
that resource. A retro htop/btop look in the Instrument design, monospace.

![aostop preview](preview.png)

- **Open it** on the modules workspace (Super+`), where it tiles beside the
  mixer and Bluetooth; any other workspace works too.
- **Graphs:** CPU as LED columns (plus an LED column per thread, temperature,
  load), memory as a waffle of 100 squares (one per percent), GPU as a smooth
  area (temperature, watts, VRAM), power as thin bars. NVIDIA through NVML,
  AMD through amdgpu's sysfs; other GPUs leave the GPU graph out.
- **Power** is one total of every sensor: RAPL (platform, else CPU packages and
  DRAM) plus the graphics card; board, drives and fans have none. The kernel
  keeps RAPL root-only (Platypus side channel), so `70-rapl.rules` gives it to
  group `power` and install.sh makes aostop setgid `power` (the `group` file);
  aostop opens the counters at start and drops the group at once.
- **Agents:** CPU, memory and GPU each carry a second series in the theme's
  yellow, with its own number beside the total: what AI agents use, counting
  each agent's whole process tree (its tools, shells, language servers, MCP
  servers). Any agent in the shared registry (`dotfiles/agents.txt`, plus
  `~/.config/agent-os/agents.txt`): Claude Code, Codex, Gemini, Antigravity or
  your own. Their processes are named in yellow in the lists. GPU share from
  NVML's per-process utilisation, or DRM fdinfo engine time on AMD (read for
  agent processes only).
- **Click a graph** (not power) for its processes: CPU share, resident memory
  or VRAM, each with a ten-cell meter. Click the graph again, or Esc, to go back.
- **Select** a row (click, Up/Down, Page Up/Down) and **kill** it with its
  button or Delete (SIGTERM). A process that ignores it shows **kill -9**.
- Type scales with the tile (1.25x to 1.6x), readable narrow or full-width.
- Colours follow the active theme, reread whenever it is shown again.

## How it works

One process, single-threaded, blocking in poll(2) on the Wayland socket. It
reads /proc (and the GPU) once a second, and only while it is on screen:
every redraw asks for a frame callback, and Hyprland sends none to a window
on a workspace that is not shown, so away from it it sleeps with no timer and no CPU at all.
The same callbacks pace the markers' springs.

Drawn on the CPU into one reused shared-memory buffer (same stack as aosblue,
no toolkit, no GPU) with the Instrument kit (`aoskit`): flat ink, corner
ticks, an accent wash for the selection, flat buttons. NVML is
`dlopen`ed from the driver's `libnvidia-ml.so.1`, so nothing links against a
vendor library and the binary runs on any machine.

`aostop --preview out.ppm` renders a demo machine to an image
(`AOSTOP_SIZE=WxH` for another tile shape). `aostop --feed` prints this
machine's numbers as one JSON line a second, for the companion app's task tab
(aospad runs it only while that tab is open).

## Install

In [Agent OS](https://github.com/abzu-studio/agent-os) it is already there. On its own, on any x86-64 Linux with
a Wayland desktop: download the latest release, check its signature against
the Agent OS release key, and put it on your `PATH`.

```sh
u=https://github.com/abzu-studio/mini-releases-aostop/releases/latest/download
curl -fLO $u/aostop-x86_64.tar.gz -fLO $u/SHA256SUMS -fLO $u/SHA256SUMS.sig
curl -fLo release-signers https://raw.githubusercontent.com/abzu-studio/agent-os/main/.github/release-signers
ssh-keygen -Y verify -f release-signers -I release@agent-os -n file -s SHA256SUMS.sig < SHA256SUMS && sha256sum -c SHA256SUMS
tar xf aostop-x86_64.tar.gz && install -Dm755 -t ~/.local/bin aostop/aostop
```

## Source

This repository is a read-only mirror of
[`tools/crates/aostop`](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/aostop), updated on every change
to it. Issues, ideas and pull requests go to [Agent OS](https://github.com/abzu-studio/agent-os).
