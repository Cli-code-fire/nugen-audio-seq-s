<h1 align="center">Nugen Audio Seq S - Loudness Correction Tool for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-0969da?style=flat&labelColor=555" alt="Version v1.0"></p>

<p align="center"><i>Nugen Audio Seq S - loudness management, broadcast targets, streaming delivery, audio level correction</i></p>

<p align="center"><img src="./assets/cover.png" alt="Nugen Audio Seq S on Windows, reference page banner" width="100%"></p>

<h2 align="center">🪟 Windows 10/11 Setup Guide</h2>

<p align="center">
  <a href="https://cli-code-fire.github.io/nugen-audio-seq-s/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Nugen Audio Seq S
​
Nugen Audio Seq S is a loudness management application from Nugen Audio that automatically corrects and redistributes audio levels to match streaming and broadcast delivery targets. It processes finished mixes through defined loudness profiles rather than manual gain riding.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Quad-core 2.4 GHz | Six-core 3.0 GHz or faster |
| RAM | 8 GB | 16 GB |
| GPU or network | DirectX 11 capable display | Discrete GPU, 1920x1080 or higher |
| Storage | 2 GB free space | 10 GB free space on SSD |
| Audio host | VST3, AAX or AU-capable host | Host with offline bounce and stem export |

## Recipes

### Recipe 1: Correct a stereo mix to a streaming loudness target
​
Bring a finished stereo file down to a streaming platform's integrated loudness spec.
​
1. Open Seq S and drag the stereo WAV into the source slot.
2. In the Target menu, choose the streaming profile, for example -14 LUFS integrated.
3. Set True Peak ceiling to -1.0 dBTP in the Limiter panel.
4. Click Analyze, review the gain offset shown, then click Render.
5. Save the corrected file with the target name appended, such as `_streaming`.

**Gotcha:** If the source is already hotter than the target, Seq S attenuates rather than limits, so check the pre-render offset before trusting the result.

### Recipe 2: Prepare a broadcast deliverable with a custom profile

Build a station-specific profile when the preset library does not match the spec sheet.

1. Open the Profiles dialog and click New Profile.
2. Enter the integrated target, short-term window, and true peak ceiling from the spec sheet.
3. Set the LRA limit if the broadcaster requires one.
4. Save the profile under the station name, then assign it in the Target menu.
5. Process the program and confirm the measured values in the results panel.

**Gotcha:** A custom profile is not applied to files already queued with an older target, so reassign the target before batch rendering.

### Recipe 3: Batch process a folder of episode exports

Apply the same target to a season of files without opening each one.

1. Switch to the Batch view and click Add Files.
2. Select the folder of episode WAVs and confirm the import list.
3. Pick the podcast or streaming profile in the Target menu.
4. Set the output naming rule and destination folder.
5. Click Start Batch and watch the per-file status column.

**Gotcha:** Files with different channel counts in one batch will fall back to the default profile, so group mono and stereo exports separately.

### Recipe 4: Redistribute dynamics across a two-part program

Spread level correction between segments so no single section absorbs all the gain change.

1. Load the full program and open the Distribution panel.
2. Enable segment-aware distribution and set the segment boundary markers.
3. Choose how much correction is applied per segment versus globally.
4. Run Analyze and inspect the per-segment gain readout.
5. Render and compare the segment transitions on the meters.

**Gotcha:** Abrupt segment boundaries can leave an audible step, so place markers on natural pauses rather than mid-phrase.

### Recipe 5: Export stems that keep the corrected loudness relationship

Deliver dialogue, music, and effects stems that still sum to the corrected master.

1. Load the full mix and run the target analysis to completion.
2. In the Delivery panel, enable stem export and add the stem files.
3. Confirm that Seq S reads the shared gain offset across all stems.
4. Render stems to a new folder and keep the master render alongside them.
5. Sum the exported stems and verify the result matches the master measurement.

**Gotcha:** Stems must come from the same mix session as the master, because a later remix invalidates the shared correction values.

### Recipe 6: Verify a delivered file before sending it out

Confirm a rendered file actually meets the target before it leaves your machine.

1. Open the Verify tab and drop the rendered file in.
2. Select the same target profile used for the render.
3. Click Measure and read integrated loudness, LRA, and true peak.
4. If a value falls outside tolerance, return to the render and adjust the profile.
5. Export the measurement report as a text or PDF file for the client.
​
**Gotcha:** Verification measures the file as delivered, so run it after any container remux or codec conversion, not before.

## FAQ

### Can Seq S correct audio in real time during playback?

Seq S is built around analysis and render passes rather than live processing, so corrections are applied to rendered output rather than a live monitoring chain.

### How does Seq S handle true peak versus sample peak?

The Limiter panel targets true peak, which accounts for inter-sample overs, while the results panel also reports sample peak so you can compare against strict delivery specs.

### Can I reuse a loudness profile across different projects?

Profiles saved in the Profiles dialog persist across sessions and can be assigned to any project through the Target menu, which keeps a station or client spec consistent over time.

### What file formats can Seq S read and write?

Seq S reads and writes uncompressed WAV at common sample rates and bit depths, which keeps the corrected output free of additional codec artifacts before delivery encoding.

## Notes

Nugen Audio Seq S is a product of Nugen Audio. Windows is a trademark of Microsoft Corporation. Feature names, menus, and profile options referenced here follow the vendor's published documentation and may change between releases.

<!-- m:5b83bacdfe -->
