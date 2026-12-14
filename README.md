# Soundcut

Soundcut is a single-file audio editor for trimming recordings, joining clips, changing pitch and speed, and exporting WAV or MP3 files. Audio stays in your browser. Once you download [Soundcut.html](Soundcut.html), you can work offline without installing anything.

## Quick start

1. Open `Soundcut.html` in a modern browser. Try the built-in **Amber Steps** demo or choose **Import audio**. The first successful import replaces the demo.
2. Drag across the waveform to select audio. For precise boundaries, enter **Start** and **End** in seconds.
3. Press **▶ Selection** to hear the highlighted audio. Turn on **Loop** to repeat it.
4. Trim, cut, or adjust effects. Choose **Preview effects** to listen, then **Apply to selection** to commit the changes.
5. Choose **Export**, enter a filename, pick the output settings, and click **Download**.

**Export before closing or refreshing the tab.** Edits and undo history live in memory. Your original files stay unchanged.

## Edit the waveform

Click the waveform to move the playhead. Press **Space** to play or pause when focus is outside the controls.

| Control | What it does |
| --- | --- |
| Select all | Highlights the entire clip. |
| Invert selection | Highlights everything outside the current range. Click again to restore the range. |
| Cut out | Removes highlighted audio and joins the remaining sections. |
| Trim to selection | Keeps only highlighted audio. |
| Reverse | Plays each selected section backwards once applied. |
| Normalize | Adjusts gain so the loudest selected peak reaches 98% of full scale. |
| Undo / Redo | Steps backward or forward through edits. Soundcut keeps up to 12 undo steps. |

### Example — edit the beginning and end together

On a 12-second clip, select seconds 2 through 9 and click **Invert selection**. The highlighted sections are now 0–2 and 9–12 seconds.

- To save those five seconds together without changing the clip, choose **Export → Selection**.
- To remove both ends and keep the middle seven seconds, choose **Cut out**.
- To change only the two ends, adjust an effect and choose **Apply to selection**. Soundcut processes each section separately.

Inverting a full-clip selection leaves nothing selected. Click **Select all** or drag a new range to continue.

## Join recordings

Import multiple files or drop them onto the editor. Select a clip to edit it and use the up and down arrows to arrange the list. Clips play in sequence when joined.

- **Join all** replaces the list with one editable clip.
- **Export → All clips joined** saves the sequence while keeping the clips separate in the editor.

## Effects

Adjust pitch independently from speed. Pitch ranges from −12 to +12 semitones, and speed ranges from 0.5× to 2×. Gain, bass, fade-in, and fade-out controls work alongside the selected sound effect.

| Effect | Controls |
| --- | --- |
| Echo | Delay, repeats, decay, echo level |
| Reverb | Decay, room size, reverb level |
| Chorus | Rate, depth, mix |
| Tremolo | Rate, depth |
| Distortion | Drive, mix |
| Radio | Low cut, high cut, mix |

To combine effects, apply the first one, reselect the intended range, then apply the next one. **Reset** clears pending settings. **Undo** reverses an applied edit.

Echo and reverb can overlap later audio or extend the end of a clip. With an inverted selection, the first section’s tail stops at the excluded middle.

## Export options

Choose **Current clip**, **Selection**, or **All clips joined**. Both formats support mono and stereo. Export includes applied edits only.

| Format | Quality | Sample rates |
| --- | --- | --- |
| WAV | 16, 24, or 32-bit integer PCM | 16, 22.05, 32, 44.1, or 48 kHz |
| MP3 | 96, 128, 192, 256, or 320 kbps | 32, 44.1, or 48 kHz |

For further editing, try 24-bit WAV. For smaller files to share, start with 192 kbps MP3. Use WAV when you need an exact clip length because MP3 encoding can add a short delay or padding.

## Browser support and troubleshooting

- **Import fails** — Audio decoding depends on the browser and operating system. Try a PCM WAV file if a recording fails to open.
- **Edits feel slow** — Soundcut processes decoded audio in memory at 48 kHz. Long recordings and repeated edits can use substantial memory. Try shorter clips.
- **Audio sounds distorted** — Reduce gain or the effect level and preview again before applying.

## Run or publish

The interface, audio processing code, demo, and MP3 encoder are bundled in `Soundcut.html`. No build step, backend, or package installation is required.

To publish with GitHub Pages, put `Soundcut.html` and `README.md` in the same publishing directory. Open the published site at `/Soundcut.html` relative to the site root. To serve the editor as the homepage, rename the HTML file to `index.html` and update the link in this README.

## Credits

Soundcut uses the Web Audio API for decoding and playback. MP3 encoding uses [lamejs 1.2.1](https://github.com/zhuker/lamejs), a JavaScript port of [LAME](https://lame.sourceforge.net/), distributed under the LGPL.
