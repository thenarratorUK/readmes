# Proofer

Proofer helps you listen through audio, mark problems at timestamps, and download those notes for editing.

Use it when you need a practical pickup list, proofing log, or Reaper marker file.

## Quick Start

1. Enter a user key.
2. Upload one or more audio files.
3. Choose the file you want to play.
4. Press play.
5. When you hear an issue, choose or enter a label, add a note, and log it.
6. Review the logged issues.
7. Download the Reaper CSV, Reaper ZIP, or raw log CSV before closing the page.

## Synced Chapter Proofer

The hosted Proofer also includes an experimental synced chapter mode behind the password gate.

Use this mode after creating the heavy analysis files locally on your Mac. The hosted page does not run Whisper, WhisperX, faster-whisper, or local Whisper/MPS detection.

Upload:

- the rendered chapter audio
- the book or chapter HTML
- the chapter timing JSON from Script Sync alignment
- optionally, the chapter `.detect.json` misread detection file

The top half of the embedded phone-sized view plays the uploaded audio and follows the script word by word. If a detection JSON is uploaded, suspected misreads are underlined in red. The bottom half keeps the usual Proofer pickup buttons and exports the same Reaper-compatible CSV format.

## Audio Files

Proofer is designed for browser-playable audio. MP3 and WAV are the safest choices.

If a file will not play:

- try MP3 or WAV
- avoid unusual characters in the filename
- try a different browser
- check that the upload finished before pressing play

## Logging Issues

When you log an issue, Proofer records:

- the audio file
- the playback time
- the timecode
- the label
- your note
- when the issue was logged

The timestamp comes from the browser audio player, so it is only as accurate as the playback position reported at the moment you click.

## Reviewing The Log

After logging, check the table before exporting.

You can edit issue details, remove mistakes, undo the last entry, or clear the whole log if you need to start again.

## Downloads

Proofer can download:

- a Reaper CSV when one audio file has logged issues
- a Reaper ZIP when multiple audio files have logged issues
- a raw log CSV with the detailed proofing data

Use the Reaper export for marker-style editing. Use the raw log CSV if you want a plain record you can open in a spreadsheet.

## Saving And Returning

Proofer can briefly restore your log, uploaded audio list, and last-played reminder if you return with the same user key.

Treat that as short-term convenience only. For safety, download the relevant CSV or ZIP before you stop working.

## Safe Working Habit

1. Upload the audio.
2. Log a few test issues.
3. Download a test CSV.
4. Confirm it opens as expected.
5. Continue the full proof.
6. Download the final export before closing the page.

## If Something Goes Wrong

- If the audio does not play, try MP3 or WAV.
- If a timestamp looks off, replay that section and adjust the logged issue.
- If you uploaded several files, make sure the correct file is selected before logging.
- If you need Reaper markers for several files, use the Reaper ZIP download.
- If you are worried about losing work, download the raw log CSV immediately.

## What Proofer Is Not

Proofer does not edit audio. It creates timestamped notes and marker exports so the editing work is easier to find.
