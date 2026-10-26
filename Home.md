English · [[简体中文|Home-zh-CN]] · [[日本語|Home-ja-JP]]

# Side Story

*Formerly Alexandria Audiobook Nya.*

Turn a book into a multi-voice audiobook, then listen, edit, and export it in your browser.

**New here? [[Install the app|Installation]] → [[Make your first audiobook|First-Audiobook]].**

Side Story's core workflow has five tabs: **Setup → Script → Voices → Editor → Result**. The **Workspace** tab shows the selected book, its saved progress, the work currently running and your saved books, and offers short guides with listening checkpoints; opening a guide never starts a job. Start with a short passage and a preset voice. You can add voice design, cloning, LoRA training, and dataset tools when you need them.

## Start and configure

- [[Installation]]: recommended Pinokio setup, alternative installs, first-run downloads, and realistic platform/GPU expectations.
- [[LLM setup|LLM-Setup]]: connect a local or hosted model, use manual copy/paste transport, and understand which text leaves your machine.
- [[Your first audiobook|First-Audiobook]]: a complete short-book walkthrough, from upload to a checked download.

## Make the book sound right

- [[Scripts and review|Scripts-and-Review]]: annotation, source fidelity, review, checkpoints, manual requests, and saved scripts.
- [[Voices]]: presets, cloning, designed voices, LoRA adapters, aliases, and reusable casts.
- [[Rendering and export|Rendering-and-Export]]: preview and fix chunks, run checks, render pending audio, and export MP3, M4B, chapters, or Audacity tracks.

## Go further and keep your work safe

- [[Optional Voice Tools|Optional-Voice-Tools]]: Designer, Dataset, Training, Preparer, Voice Lab, and their dependency boundaries.
- [[Updates and backups|Updates-and-Backups]]: what to save before updating or resetting, including work that a saved script does not contain.
- [[Troubleshooting]]: connection failures, memory pressure, model downloads, broken audio, and useful bug reports.
- [[Acknowledgements]]: people and projects behind Side Story.

## Two separate jobs: annotation and speech

The **LLM** turns source text into an editable script with speakers and delivery directions. Automatic annotation needs an OpenAI-compatible endpoint; manual transport lets you copy requests and paste responses instead.

The **TTS engine** turns that script into audio. Local Qwen3-TTS is included with the normal installation; its weights download when needed. An external Qwen3-TTS Gradio server is another option. Installing the app does not also install an LLM or all optional Voice Tools.

## Before a full book

1. Use books and voice recordings you have permission to process and distribute.
2. Check where your configured LLM and TTS service run. Remote services receive the content needed for their tasks.
3. Complete a short sample on your own hardware. Installer branches describe intended support, not a guarantee for every GPU, driver, or workload.
4. Review the script against the source and listen to the audio before sharing it.
5. Keep a backup of the active project and reusable voices. A saved script is not a complete audio-project backup.

## About this guide

This wiki documents the Side Story application on `main`, verified against [commit 8c7a33c](https://github.com/on22s/Side-Story/tree/8c7a33cb310ab9264594a09ca27e48271585094f) on 10 October 2026. The English pages' sections on features merged from Alexandria Audiobook2 on 26 October 2026 were checked against [commit d72b42d](https://github.com/on22s/Side-Story/tree/d72b42dc95a3430006c4e2d0907ef6fa0f0b27eb); each page's Sources section says which parts. Guidance was checked against source and UI definitions; installation, GPU rendering, and platform performance were not tested for this documentation update. Newer app versions may change labels or behavior.

[App repository](https://github.com/on22s/Side-Story) · [README](https://github.com/on22s/Side-Story/blob/main/README.md) · [Report an issue](https://github.com/on22s/Side-Story/issues) · [MIT license](https://github.com/on22s/Side-Story/blob/main/LICENSE)
