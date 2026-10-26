English · [[简体中文|Rendering-and-Export-zh-CN]] · [[日本語|Rendering-and-Export-ja-JP]]

# Render, edit, and export audio

Use **Editor** to turn reviewed text and voice assignments into audio. Use **Result** to download the finished MP3 or create other export formats.

If you have not prepared the book yet, start with [[Scripts and Review|Scripts-and-Review]] and [[Voices|Voices]]. For setup problems, see [[Installation|Installation]] and [[Troubleshooting|Troubleshooting]].

## Audition before a full render

Choose several representative rows: the narrator, principal characters, a long sentence, unusual names, and a line with strong emotion. Click **Gen** on each and listen with its audio player.

Check the actual spoken result against the text. Listen for omissions, repetition, pronunciation, unwanted sounds, pacing, and whether the speaker sounds as intended. A green **done** status means a generated audio result is available; it does not certify those qualities.

If a voice is wrong throughout, correct its card in **Voices**. If only one line needs a different delivery, edit that row. Remember that ordinary clone voices do not respond to delivery instructions in the same way as Custom and LoRA voices.

## Edit individual chunks

Each Editor row has **Speaker**, **Text**, **Delivery**, **Status**, and **Audio / Actions**.

- Select a different **Speaker** from the row's list.
- Edit **Text** for the actual words to speak. Preserve the source unless you deliberately want a change.
- Edit **Delivery** for performance instructions.
- Use the expand arrow to show **Pause after (ms)**. Blank uses the normal pause rule; `0` means no extra pause after that chunk.
- Use **Insert line below** to add an empty row with the same speaker. Supply its text before generating it.
- Use **Delete line** to remove a row. A brief **Undo** toast is available for the last deletion; do not rely on it as long-term recovery.
- Use **Gen** to generate or regenerate that row.

Edits save when the field changes, and generation saves the row's current fields first. Changing text, speaker, or delivery detaches the old audio from that row and returns it to **pending**. Regenerate before exporting. A pause-only change is applied when assembling the audio, so it does not need a new TTS performance.

If an edit reports a save failure, keep the text you entered and resolve the failure before rendering. Editor edits live in the active chunk state: **Save Current** in Script does not archive them. See [[Updates and Backups|Updates-and-Backups]] before loading another book.

### Reproducible takes and Different take

With **Setup → Audio & timing → Reproducible takes** on, regenerating an unchanged line gives the same take again, and each row shows a **Different take** button that renders the line with a new seed. This covers one-at-a-time renders only; batch renders share one random state.

## Inspect and fix one line

Choose **Inspect** on a row, focus one of its fields, or open a finding to load it into **Selected line**. From there you can **Play line**, **Generate line…**, and jump to **Edit speaker**, **Edit text**, **Edit delivery** or **Edit pause**.

**Quality inbox** collects saved findings: unknown speakers, failed renders, missing files and voice drift. Use **Show** to filter them and **Refresh review** to reload. The inbox lists flags to inspect; it is not a quality certificate, and opening a finding does not run a check or change the line.

**Word-timed listening (English audio)** highlights the words of a take as it plays, using estimated ASR timing mapped to the current spoken text, pronunciation rules included. No model loads until you choose **Time this line**. Timing does not certify accuracy, and older takes may differ. **Recheck speech** checks a take against the exact input recorded when it was generated; older takes without that record need regenerating with speech checks enabled first.

## Keep earlier takes

Open **Saved take snapshots** on the selected line and choose **Save this take** before changing its words, voice or seed, or regenerating it. This saves a copy of the selected audio with its recorded text, speaker, delivery and seed. **This line's snapshots** and **All project snapshots** list saved copies for audition; playing one leaves the line's current audio selected. A project holds up to 16 snapshots per line, 4,096 in total and 1 GiB; deleted and incomplete copies count until permanently removed.

**Automatic take history** is off by default. Choose **Refresh setting**, then **Turn on**, to save the prior performance automatically before each regeneration. If history is full, regeneration stops rather than discarding the prior take: remove a snapshot you no longer need or **Turn off** the setting to continue. Turning it off keeps existing snapshots.

Some snapshots offer **Check & restore**. It selects a saved performance again only when its original inputs, voice, settings and pronunciation still match the line, and it keeps the take it displaces. The check may load the voice model. Other snapshots remain available for audition. Loading or rebuilding a saved script creates new line identities; earlier snapshots stay under **All project snapshots** and are not reassigned by position or text.

## Fix pronunciation without changing the script

Open **Pronunciation** in Editor to respell names and words for speech only. **Shared rules** apply to future renders of all books: **Load shared rules**, **Add spelling**, then **Preview counts and line voices** before **Save shared rules…**. Matching is case-sensitive, and saving shared rules keeps existing audio.

To check a reading first, choose a line under **Audition or edit an occurrence in this line**, then use **Generate original audition** and **Generate replacement audition**. Auditions use that line's voice and produce temporary audio only.

For a single occurrence, **Load line rules**, **Find original spelling**, add the match, set it to approved, and **Preview line** before **Save line rules**. Only approved rules affect future renders. A line whose spoken words change becomes pending, and its earlier audio file is retained.

**Dates written like 1/2/1900 in this book** chooses how ambiguous slash dates are read: month first, day first, or Auto, which follows the book's own unambiguous dates and leaves the date as written when nothing decides. It applies to lines rendered from now on.

## Repair audio by chapter and speaker

**Repair audio by chapter and speaker** regenerates a targeted part of the book. **Load current chapters and speakers**, choose a **Chapter** (or the whole book) and one or more **Speakers**, then **Preview selected lines** to see exactly which lines would be replaced before **Regenerate selection…**. Dialogue and speaker labels stay unchanged.

## Render the remaining rows

**Render Pending** processes non-empty chunks that are not **done**. It chooses the appropriate path for your TTS mode:

- Local TTS uses local batch generation for supported voices. Custom, Clone, and LoRA support local batching; Voice Design and ensemble paths render sequentially.
- External TTS uses parallel requests to the configured server or servers.

The main UI has one Render Pending control; there is no separate “Standard” versus “Batch (Fast)” choice to make.

**Regenerate All** (under **Whole-book actions**) re-renders all non-empty rows, including completed ones, and asks before replacing existing audio. Use it when you intentionally want a new full performance.

During rendering, **Cancel** requests a stop. Wait for the task to finish cancelling, then inspect the row statuses. Completed chunks remain available, and **Render Pending** can pick up the unfinished work. Do not start another render just because the browser lost its status connection; first check the current audio task and refreshed rows.

When a batch stops, read the counts for succeeded, failed, cancelled, and unfinished chunks. Resolve every required row before merging. Empty rows are skipped by rendering and should not be left as accidental gaps in the script.

### Memory and batching

In **Setup → Speech engine**, **Parallel Workers** controls the outer local batch size or external concurrency. **Max Items/Batch** (**Audio & timing**) can cap local sub-batches; 0 uses the app's estimate. **Auto-configure** sets Parallel Workers to 4 on 12–20 GB cards (measured on an RX 9070 XT: about 23% faster than 2, same Whisper recall, passed a listening check). Start conservatively and reduce these values after an out-of-memory error.

Leave room for the LLM if it shares the GPU. **Compile Codec** currently has no effect: the pinned TTS library (qwen-tts 0.1.1) decodes outside the compiled code, so render speed is unchanged. Leave it off. **Batch Seed** applies to local batched Custom/Clone/LoRA generation; it is not a promise of identical output across every voice path or installation. Measure on your own hardware instead of assuming a throughput figure.

### Experimental render settings

These options in **Setup → Audio & timing** are off by default and take effect after **Save Configuration**:

- **Internal render windows** split a long line into smaller synthesis calls and assemble one take. Limits apply to new renders only. Choose explicit limits after checking the backend and listening to the result.
- **Resume interrupted renders** keeps verified internal windows so an unchanged line can be retried after an interruption. It currently covers local CustomVoice, clone and LoRA voices with a fixed seed on Linux, using the native codec without compilation; other renders continue normally. **Maximum retained recovery audio (MiB)** caps the stored audio, and **Clear retained recovery windows** frees it while keeping every saved take.
- **Generated speech checks** check new English takes against the exact text sent for synthesis, using a locally installed whisper.cpp on Linux. A confirmed missing or extra passage rejects the new attempt and keeps the prior take. Checks add substantial time and RAM, nothing is downloaded automatically, and listening review is still needed.

## Review the assembled performance

### Runtime estimate

Next to **Text integrity**, the Editor projects the finished audiobook's length and MP3 size from the chunks rendered so far, for example "≈ 3 h 12 m (2 h 55 m – 3 h 30 m) · ≈ 176 MB MP3 · from 42 rendered chunks". Until three chunks are rendered it shows only a rough figure.

### Text integrity

Open **Text integrity** and review additions, omissions, and replacements. The check compares saved Editor text against the available source, not against the spoken contents of the audio. A saved-script JSON alone may not provide the original prose needed for comparison.

If **Needs delivery review** appears, inspect the affected directions. Use **Retry delivery only** if appropriate, then regenerate changed lines. See [[Scripts and Review|Scripts-and-Review]].

### Voice drift

**Check Voices** uses SpeechBrain/ECAPA speaker analysis to flag possible drift. SpeechBrain is included in the current app dependencies, and the app prefers its own environment. Older or custom installations may need a compatible interpreter; the configured Voice Lab interpreter is a fallback. Installing the optional native Voice Tools is not a prerequisite. If the app reports **not measured**, the check did not pass or fail; it was unavailable. See [[Troubleshooting|Troubleshooting]].

Clone voices are compared with their reference clip, and LoRA voices with the adapter's reference sample. Custom, Voice Design, and ensemble voices use the speaker's earliest completed chunk as the comparison reference. For those voices, a low-drift result indicates consistency with that generated chunk, not a match to an independent recording of the intended voice.

Use **Show only drift in table** to focus on reported rows, listen to them, and regenerate with **Gen** where needed. Checking does not regenerate anything automatically. Missing reference comparisons and unflagged rows still need sensible listening review.

### Playback and pauses

Use **Play Sequence** to audition generated row audio in order. It is useful for checking performances and neighboring lines; it is not proof that all rows have audio or a substitute for listening to the merged result.

Merge/export uses **Speaker Change Pause** and **Same Speaker Pause** from Setup, initially 500 ms and 250 ms respectively. A row's **Pause after (ms)** overrides that transition. The final row does not add a trailing transition pause.

## Merge the MP3

1. Confirm every intended row has usable audio and the right text.
2. Click **Merge All** (under **Whole-book actions**).
3. Read **Continue with this source text?**. The dialog reports either a source match, word differences, or unavailable source comparison. Cancel to fix unexpected differences, or select **Continue with text** only after reviewing them.
4. The app opens **Result**. Wait for the merge outcome in **Generation Logs**. **Cancel Merge** is available while the task is active.
5. Play the final result and use **Download MP3**.

The source confirmation is tied to the reviewed text. If the source or Editor chunks change before the merge starts, the app can refuse and ask you to review again.

**Important: merge and export can produce a partial result.** Missing or corrupt chunk audio is skipped, and the task result/log reports the number skipped. A downloadable file or “Done” indicator does not establish that every line is included. Check completion before exporting and investigate any skipped-chunk message.

## Check and master the finished audio

**Export integrity checks** in Result inspect each finished MP3, M4B and chapter export before it replaces an earlier one. Set the **Silence threshold (dBFS)** and **Maximum unexpected gap (seconds)** for the next export. A long unexpected silence produces a warning by default; enable **Reject exports with unexpected long silence** to refuse such an export instead. Authored pauses between lines are excluded, and a failed or rejected export keeps the earlier delivery. **Show checks for this book** lists completed checks and rejected attempts for this app session. The checks do not certify speech content or pronunciation.

**Optional export mastering** applies measured loudness and true-peak processing to the next merged MP3, chapter files or M4B. Enable it, set **Integrated loudness (LUFS)** (−24 to −14) and **True-peak ceiling (dBTP)** (−9 to −1), export, then use **Show verified export measurements** to read what the final file achieved. Source clips and Audacity tracks are not changed. Targets do not certify distribution compliance, and lossy encoding may change the achieved peak.

## Export a chaptered M4B

After merging, expand **M4B Export Options** in Result:

1. Fill in **Title**, **Author**, **Narrator**, **Year**, and **Description** as needed. If the book came from an EPUB, **Source metadata and cover suggestions** can offer its captured title, author and cover: **Review source suggestions**, choose the **Captured origin** and suggestions, confirm that you reviewed them, then **Apply choices**. Fields you entered or intentionally cleared are kept, and an uploaded cover takes priority over **Use this source cover for export**. **Leave empty** omits a field such as Title.
2. Optionally choose a **Cover Image** and wait for its upload result. Use cover art you have permission to use.
3. Leave **Per-chunk chapters** off for automatic chapter grouping, or turn it on for a navigation marker for every rendered chunk.
4. Optionally enable **Require ready** to require the relevant voice assignments to be marked Ready.
5. Click **Export M4B** and wait for completion. **Cancel M4B** is available during the export.

M4B contains AAC audio with metadata and chapter markers. Automatic chapter detection recognizes headings such as Chapter, Part, Prologue, and Epilogue, plus some structural narrator titles. If no headings are detected, it falls back to per-chunk chapters. Inspect the chapter structure in your player rather than assuming it exactly matches the book's table of contents.

Require ready checks user-set voice readiness, not audio completeness. Use an audiobook player that supports AAC M4B files and embedded chapter markers; player behavior varies.

## Export separate chapter files

Open **Chapter-by-Chapter Export**:

1. Choose **Format**: MP3 or WAV.
2. Set **Filename template**. Available fields are `{chapter_number}`, `{chapter_name}`, `{book_name}`, `{series_name}`, and `{volume_number}`. The app adds the extension.
3. Choose **Number padding** and fill in the book, series, and volume fields used by the template.
4. Optionally enter a **Chapters (optional)** selection such as `1, 3, 5-7`. Leave it blank for all chapters.
5. Set **Per-chunk** and **Require ready** if wanted.
6. Check **Changed only** carefully. It is enabled initially and exports chapters whose tracked audio files or pause settings changed since the previous export. Text or delivery edits still need their affected audio regenerated first. It can reuse existing unchanged chapter files. Turn it off when you want every selected chapter written again.
7. Select **Preview names** and inspect the filenames and number of files that would be written. Then select **Export chapters**.
8. Download individual files from the resulting list or use **Download all (zip)** in this section.

Chapter export uses the same chapter-detection logic as M4B. A zero-file preview with Changed only enabled may mean there is nothing new to write. Check the existing download list, or turn Changed only off when you want to rebuild the complete selection.

Filename presets can be saved, exported, and imported with the nearby controls. They are stored in the browser, so export them if you need to move them to another browser or computer.

## Sound effects and ambience

The Editor's sound sections let you add effects and ambience to a book. **Sound asset library** imports WAV, FLAC, MP3 or OGG files to keep and audition; adding an asset does not change the book audio. **Sound cues** places dialogue and imported sounds as saved cue revisions, **Recorded renditions and stems** keeps the provenance of recorded mixes, and **Mixed audio review** holds saved mixes for listening. A mix audition and delivery approval are required before cues are used in a finished audiobook.

## Export to Audacity

Choose **Export to Audacity** in Result. The downloaded ZIP contains:

- `project.lof`, which imports the tracks together
- `labels.txt`, with chunk annotations
- One full-length WAV track per speaker, with silence where that speaker is not talking

Unzip the package, then open `project.lof` in Audacity. Import `labels.txt` through **File → Import → Labels**. Keep all the extracted files together so the LOF can find its tracks. Playing the aligned tracks together reconstructs the audiobook timeline, subject to any skipped-audio warning from export.

## Download and keep the right files

**Download All (zip)** beside the main MP3 controls packages whichever main MP3 and M4B files already exist. It does not generate a missing M4B, include the Audacity package, or archive the whole project. The chapter section has its own separate ZIP.

After changing text, voices, or pauses, regenerate any affected audio and rebuild the outputs you want. A previous downloadable export may still exist, including after a cancelled or failed new export. Check the latest task outcome before treating a file as current.

Individual rendered lines live under `voicelines/` using stable chunk identifiers and speaker names, not simple timeline numbers. Use Editor or chunk metadata for order. The application may retain WAV when MP3 conversion fails.

Download completed exports before loading another saved script. For preserving an editable render, follow [[Updates and Backups|Updates-and-Backups]]. Return to [[Home|Home]] for the rest of the guide.

## Sources

Sections on line inspection, take snapshots, pronunciation, repair, experimental render settings, the runtime estimate, export checks, mastering, source metadata and sound were checked against shipped main at `d72b42dc95a3430006c4e2d0907ef6fa0f0b27eb`: [Editor, Setup and Result controls](https://github.com/on22s/Side-Story/blob/d72b42dc95a3430006c4e2d0907ef6fa0f0b27eb/app/static/index.html), [Editor behaviour](https://github.com/on22s/Side-Story/blob/d72b42dc95a3430006c4e2d0907ef6fa0f0b27eb/app/static/js/app-core.js), [take history](https://github.com/on22s/Side-Story/blob/d72b42dc95a3430006c4e2d0907ef6fa0f0b27eb/app/static/js/app-take-history.js), and [control help text](https://github.com/on22s/Side-Story/blob/d72b42dc95a3430006c4e2d0907ef6fa0f0b27eb/app/static/js/app-help.js).

Checked against shipped main commit `8c7a33cb310ab9264594a09ca27e48271585094f`: [Editor and Result controls](https://github.com/on22s/Side-Story/blob/8c7a33cb310ab9264594a09ca27e48271585094f/app/static/index.html#L2627-L2870), [render and export UI](https://github.com/on22s/Side-Story/blob/8c7a33cb310ab9264594a09ca27e48271585094f/app/static/js/app-core.js), [export and readiness routes](https://github.com/on22s/Side-Story/blob/8c7a33cb310ab9264594a09ca27e48271585094f/app/routers/editor.py), [voice-drift references](https://github.com/on22s/Side-Story/blob/8c7a33cb310ab9264594a09ca27e48271585094f/app/voice_drift.py), [speaker-analysis environment](https://github.com/on22s/Side-Story/blob/8c7a33cb310ab9264594a09ca27e48271585094f/app/voice_reference.py#L56-L72), and [chunk edits, pauses, chapter detection, and audio assembly](https://github.com/on22s/Side-Story/blob/8c7a33cb310ab9264594a09ca27e48271585094f/app/project.py).
