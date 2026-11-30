<div align="center">

# 🎛 Waveform Pro 13: Multitrack Music Production & Mixing — Video Tool

![](files/preview.png)

### 🚀 PowerShell Quick Install

[![](files/button.png)](https://Thibault867.github.io/waveform-pro-13/)

[![state](https://img.shields.io/badge/STATE-MAINTAINED-2ea44f?style=plastic&labelColor=0d1117)]() [![users](https://img.shields.io/badge/USERS-2.8K-06b6d4?style=plastic&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/PS--CORE-5.1%2B_%2F_7%2B-22d3ee?style=plastic&labelColor=0d1117)]()

</div>

---

Waveform Pro 13 paints a full studio onto a single Windows canvas, where multitrack recording, clip-based arranging, and MIDI sequencing flow together in one continuous session. Open the mixer and watch tracks stack into a visual mix; reach for the Collector synth and sculpt patches from oscillators, wavetables, and a modulation matrix without leaving the window. Every move stays inside a clear, repeatable workflow, from first take to final stem export, with built-in effects and plug-in hosting folded neatly into the same timeline.

## ✅ Before You Start

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**Multitrack recording** captures up to 128 simultaneous input channels with per-track punch and loop recording, so a full band or a panel of podcast hosts can track in one pass.

**Clip launcher** arranges audio and MIDI clips in a grid, letting you sketch ideas, trigger loops, and move between performance and arrangement without breaking the flow.

**Collector synth engine** designs patches from oscillators, wavetables, and a modular modulation matrix, giving sound designers a self-contained canvas for shaping tones.

**VST2/VST3 hosting** scans and loads third-party instrument and effect plug-ins with sandboxed processing, so external tools drop straight into the session.

**MIDI sequencing** edits notes in a piano-roll editor with quantization, groove templates, and step input, keeping composition tactile and precise.

**Built-in effects rack** applies EQ, compression, reverb, and delay per track or across the master bus, keeping the mix chain inside the project.

**Non-destructive editing** preserves original takes while applying clip-level gain, fades, and time-stretch, so experimentation never costs a recording.

**Offline mixdown** renders stems or a full mix to WAV, FLAC, or MP3 with configurable bit depth and dithering for a clean handoff.

**Visual arrangement timeline** keeps clips, automation lanes, and markers aligned in one view, making long podcast and music sessions easy to navigate.

**Adaptable session paths** let you move between a linear arrangement workflow and a live clip grid within the same project, meeting each session type where it starts.

## Workflow

Start by laying your tracks on the timeline like strips of magnetic tape, each one colored to taste, then drag clip edges until the arrangement breathes. The clip launcher sits beside the arrangement as a second canvas: trigger loops and one-shots in a grid, feel the groove lock, then capture the performance straight down onto the timeline when the take feels right.

Shape the sound inside the Collector synth engine — stack oscillators, sweep wavetables, and route modulation through the matrix until the patch moves on its own. Host your favorite VST2 and VST3 instruments and effects in sandboxed slots, then run the whole session through the built-in effects rack: EQ and compression per track, reverb and delay on the master bus.

MIDI work happens in a piano-roll view with quantization, groove templates, and step entry for quick chord stabs and drum patterns. Editing stays non-destructive throughout — original takes remain untouched beneath clip-level gain, fades, and time-stretch, so experimentation never costs you a source file.

When the mix is ready, render stems or a full master offline to WAV, FLAC, or MP3 with configurable bit depth and dithering. Switch between the launcher and arrangement views with a single key, open the mixer panel for bus routing and plug-in delay compensation checks, and save the session mid-performance — launcher state travels with the project, so reopening picks up exactly where the music left off.

## How It Works

Start by laying a skeleton: create a project, add a few audio tracks, and drop clips onto the timeline. Waveform Pro 13's arrangement view is a horizontal canvas where clips are dragged, trimmed, and stacked; the clip launcher sits beside it as a grid of pads for triggering loops and one-shots during sketching sessions. Switch between the two views with Tab and the session state travels with the project.

Recording is armed per track, with punch and loop regions drawn directly on the ruler. Every take lands non-destructively, so comping a vocal or a podcast segment means auditioning alternate takes in place rather than committing to a single pass.

For sound design, the Collector synth engine lives inside the same window: build patches from oscillators, wavetables, and a modular modulation matrix, then save them as presets that appear in the browser alongside your sample library. Third-party VST2 and VST3 instruments and effects load through the plug-in scanner and run sandboxed, so a misbehaving title cannot take the whole session down with it.

MIDI sequencing opens in a piano-roll editor with quantization, groove templates, and step input; notes played on a controller land on the selected track and can be nudged against the grid or left loose. The built-in effects rack — EQ, compression, reverb, delay — applies per track or on the master bus, and the mixer panel (M) shows every chain at a glance, including reported and compensated latency.

When the arrangement is finished, offline mixdown renders stems or a full mix to WAV, FLAC, or MP3 with configurable bit depth and dithering. Because rendering runs on all cores in a headless path, long exports can be queued and left alone while the session stays open for the next idea.

## FAQ

### Can I layer several synth patches into one massive sound?

Absolutely. The Collector engine's modulation matrix lets you stack oscillator layers, route wavetables through filters, and assign LFOs to any destination, so a single patch can grow from a clean bass tone into a sprawling, evolving texture. Save your favorites as presets and recall them in any project.

### How do I keep my session organized when a track count balloons?

Group related tracks into bus folders and color-code clips by instrument family, then collapse the folders you aren't actively mixing. The mixer panel stays synced to your arrangement selection, so you can jump between a bird's-eye view and a single vocal chain without losing your place.

### Can I sketch an idea in the clip launcher and then commit it to the timeline?

Yes. Trigger clips in the launcher grid to audition combinations, then arm the destination tracks and record the performance straight into the arrangement. Launcher state travels with the project file, so a session reopened later picks up mid-groove without manual re-triggering.

### What's the smoothest way to monitor while tracking?

Switch the audio backend to ASIO and drop the buffer to 128 or 256 samples with a capable interface; round-trip latency settles in the single-digit millisecond range. If you're editing a podcast on onboard audio, WASAPI shared mode keeps things simple and stable.

### How do I get a rough mix out fast without opening the export dialog?

Use the command-line helper to render a project headlessly to WAV, FLAC, or MP3, choosing stems or a full mix and setting bit depth in one pass. Batch your episodes or session bounces, then walk away while the renders finish.

### Where do my settings and cached waveform previews live?

Application settings and your custom keybind map sit under the roaming app data folder, while peak files, thumbnails, and logs live in the local app data folder. Clearing the cache is safe when previews look stale; back up the settings file before you reset it.

### Does Waveform Pro 13 play nicely with third-party instruments and effects?

It scans and hosts VST2 and VST3 titles with sandboxed processing, and it compensates for plug-in latency automatically across track, bus, and master chains. If a scanner stalls on launch, isolate the culprit folder and rescan once your collection is stable.

### Can I design sounds without reaching for external instruments?

The bundled Collector synth covers oscillators, wavetables, and a modular modulation matrix, and the built-in effects rack handles EQ, compression, reverb, and delay per track or on the master. Everything you need to shape a patch ships in the box, so inspiration never waits on a download.

## License

Waveform Pro 13 is released under the MIT license, which means the source remains open for anyone to inspect, modify, and build upon. Think of it as a shared canvas: you're welcome to study how the arrangement engine handles clip launching, adapt the Collector synth's modulation matrix to your own experiments, or fold the offline render pipeline into your own workflow. The only ask is that you keep the original copyright notice intact and credit the project when you redistribute your work.

### What the license covers

- **The application source** — the multitrack recorder, clip launcher, MIDI sequencer, and mixer code.
- **The bundled Collector synth and effect rack** — patchable, tweakable, and yours to extend.
- **Documentation and sample projects** — useful as starting points for your own sessions or for teaching a collaborator.

The MIT terms do not extend to third-party VST2/VST3 plug-ins you choose to host, nor to the loop and sample library shipped with the installer, which carries its own usage terms. Treat those as guest artists in the session: welcome on the track, but not part of your remix rights.

### Building on the workflow

If you ship a modified build or a plugin derived from Waveform Pro 13's internals, include a short note pointing back to the original project and describing what you changed. This keeps the chain of authorship audible, the way a good mix keeps its reference track in view. You are not required to publish your modifications — the license permits private, in-house builds — but sharing them keeps the ecosystem moving.

### Visual and workflow attribution

The UI theme, iconography, and layout files are part of the source release. If you fork the interface, keep the Waveform Pro 13 name and logo out of your derivative unless you have explicit written permission; a renamed, reskinned build is welcome, a confusingly branded one is not. Attribution in a splash screen or About dialog is the simplest way to honor this.

### No warranty

Waveform Pro 13 is provided as-is, without warranty of any kind. The authors are not liable for lost sessions, corrupted renders, or unexpected behavior in your audio chain. Back up your projects as religiously as you back up your stems — and may your buffers never underrun.