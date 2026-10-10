English · [[简体中文|First-Audiobook-zh-CN]]

# Make your first audiobook

This walkthrough takes one book through the five numbered tabs: **Setup → Script → Voices → Editor → Result**. Start with a short text so you can check the voices and workflow before committing to a whole book.

Need the app first? See [[Installation|Installation]]. For the full guide, return to [[Home|Home]].

## Before you start

- Have a `.txt`, `.md`, or `.epub` book file. Use material you have permission to process and distribute.
- Set up an LLM for script annotation, or choose the manual copy-and-paste workflow described in [[LLM Setup|LLM-Setup]].
- Decide where processing happens. A remote LLM receives the text sent for annotation and review; external TTS receives synthesis requests. Check the selected providers before starting.
- Keep the original book. A generated script and a finished audio file are not substitutes for the source.

## 1. Save your setup

In **Setup**, configure the LLM. For an API connection, use **Test Connection**; for manual transport, skip that test and save your settings. For a straightforward first render, choose local TTS, start with the device set to `auto`, and select the language of the book. Set **Runs on this machine's GPU?** accurately for your LLM profile so the app can coordinate local GPU work.

Click **Save Configuration**. If the LLM is not ready, follow [[LLM Setup|LLM-Setup]] before continuing. Leave advanced batching and prompt controls at their current defaults for your first short test.

## 2. Turn the book into a script

1. Open **Script** and use **Select Book/Novel (Text, Markdown, or EPUB)**. Choosing a file uploads it automatically. Wait for the upload result. EPUB is converted to text.
2. If appropriate, enter the exact character name in **First-person narrator (optional)**. The name must occur at least three times in the prepared source to pass validation. Leave it blank for other books.
3. Check **Strip known translator front matter**. It is enabled initially and removes recognized non-story boilerplate before generation. Turn it off if you need that material retained.
4. With an API-connected LLM, use **Test this book with the LLM** for a book-specific check. Then select **Generate Annotated Script**. In manual transport, test a short excerpt through normal generation and follow the requests.
5. Watch **Generation Logs**. In manual transport, use each **Your turn** request, paste the model's answer into **Model reply**, and select **Submit reply**.

Generation separates source text into entries, assigns speakers, and adds delivery directions. Inspect the result; a completed run does not establish that every speaker or word is correct. **Review Script (Optional)** is available for a further LLM review. See [[Scripts and Review|Scripts-and-Review]] for difficult passages, checkpoints, and recovery.

Under **Saved Scripts**, give the result a distinct name and click **Save Current**. This saves the annotated script and current voice configuration. Save again under a new name after setting up voices if you want a separate version.

## 3. Choose and audition voices

Open **Voices**. Each detected speaker has a card, including the narrator.

For a simple first run:

1. Choose **Custom voice** on each card.
2. Pick a preset such as Ryan, Serena, or Aiden.
3. Optionally add a persistent character style.
4. Wait for the voice-save indicator to show **saved**.

Use **Alias of** when two labels should share one voice. If you prefer automatic character descriptions and reference voices, **Generate Personas** uses the configured LLM and local VoiceDesign model; inspect the generated references before rendering.

For your own reference clips, use **Clone voice → Upload**. The import requires the exact transcript, confirmation that you have the right to use the voice, and a usable 3–30 second clip. See [[Voices|Voices]] for the full import requirements and voice-type differences.

## 4. Render a few lines, then the book

1. Open **Editor**. Use **Gen** beside a few representative rows: narration, dialogue, and a difficult line.
2. Listen with each row's audio player. Fix the **Speaker**, **Text**, or **Delivery** where needed, then use **Gen** again.
3. Open **Text integrity** and review any dropped, added, or changed words. This compares saved text with the available source; it does not listen to the audio.
4. Once the samples sound right, click **Render Pending**.
5. Check the final batch counts and row statuses. Resolve errors and unfinished rows, then listen to transitions with **Play Sequence**.

**Check Voices** can flag voice drift using the SpeechBrain speaker analysis included in the current app dependencies. A “not measured” result is not a pass; see [[Troubleshooting|Troubleshooting]] if the analysis is unavailable. Listen to the result even when no drift is flagged.

## 5. Merge and download

Click **Merge All**. Read the source-text confirmation. Cancel and fix unexpected differences; continue only if you accept the exact text shown or understand why source comparison is unavailable.

In **Result**, wait for the merge outcome, play the audiobook, and use **Download MP3**. Check the log for skipped chunks: a merge can produce a file even when some audio is missing or corrupt.

For chaptered M4B, individual chapter files, or an Audacity editing package, see [[Rendering and Export|Rendering-and-Export]]. Download finished files before switching books.

## Stop and return safely

- For script generation, **Generate Annotated Script** continues a compatible checkpoint. **Start over** discards that text's saved generation progress.
- **Save snapshot** preserves the finished part of a running script job. A snapshot is partial, not a completed book.
- For audio, cancel the current render, wait for it to stop, and later use **Render Pending** for unfinished chunks.
- **Save Current is not a full project backup.** It does not save Editor-only chunk edits, rendered audio, or exports. **Load** replaces the active script and chunks and clears active exports. Follow [[Updates and Backups|Updates-and-Backups]] before switching away from an in-progress render.

If something fails, keep the logs and check [[Troubleshooting|Troubleshooting]] before starting a duplicate task.

## Sources

Checked against shipped main commit `8c7a33cb310ab9264594a09ca27e48271585094f`: [core walkthrough](https://github.com/on22s/alexandria-audiobook-nya/blob/8c7a33cb310ab9264594a09ca27e48271585094f/README.md#quick-start), [current interface](https://github.com/on22s/alexandria-audiobook-nya/blob/8c7a33cb310ab9264594a09ca27e48271585094f/app/static/index.html), [saved-script behavior](https://github.com/on22s/alexandria-audiobook-nya/blob/8c7a33cb310ab9264594a09ca27e48271585094f/app/routers/scripts_library.py), and [audio assembly](https://github.com/on22s/alexandria-audiobook-nya/blob/8c7a33cb310ab9264594a09ca27e48271585094f/app/project.py).
