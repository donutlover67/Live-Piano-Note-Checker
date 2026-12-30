# Live Piano Note Checker

A terminal app that listens to you play piano and checks it against your sheet music.

Load a MusicXML or MIDI file, play one hand's part, and it reports the notes you missed or got wrong. If the music has a tempo marking, it also reports how well you kept time. The Python package is named `evenkeys`.

**Built with:** Python, librosa (note starts and pitch), music21 (sheet music), sounddevice (microphone).

> Tested on synthetic audio only. Accuracy with a real piano has not been measured yet.

Example output (from audio with a missed note, a wrong note and a gradual slow-down):

```
Notes correct: 12 / 14 (86%)

Target tempo: 100 BPM
Your average tempo: 91 BPM
Average timing error: 288 ms
Tempo trend: you slowed down over the piece

Measure 1, beat 3: expected E4, missed
Measure 2, beat 2: expected F#4, played G4
```

## Install

Requires **Python 3.11 or newer**, [Git](https://git-scm.com/), and a microphone.

```bash
git clone https://github.com/donutlover67/Live-Piano-Note-Checker.git
cd Live-Piano-Note-Checker
python -m venv .venv
# Windows:      .venv\Scripts\activate
# macOS/Linux:  source .venv/bin/activate
pip install -r requirements.txt
```

(`pytest` is in `requirements.txt` only so you can run the tests.) On macOS and Windows,
your terminal must be allowed to use the microphone in the system privacy settings.

## Run

From the project folder (the one that contains the `evenkeys/` package):

```bash
python -m evenkeys
```

Or, in VS Code, press **Run** on `evenkeys/__main__.py` or on `run.py` in the project folder (or type `python run.py`). Both start the same program.

The program then walks you through:

1. **Load a file.** Drag a `.musicxml`, `.xml`, `.mxl`, `.mid` or `.midi` file into the
   terminal, or paste a direct download link to one. Quotes and trailing spaces added by
   dragging are removed.
2. **Choose a hand** (`R` or `L`).
3. **Choose measures.** Type a range like `1-4` (or `3` for one measure) if you will only play part of the piece, or press Enter for the whole piece. Only those measures are checked; the rest is ignored.
4. If those measures have chords, you are warned and can continue (the highest note of each chord
   is used) or go back and load a different file.
5. Type `s` and press Enter to start recording, play, then type `s` and Enter again to stop. If you make a mess of it, type `r` while recording to throw the take away; you are asked for `s` again, with the same file, hand and measures.
6. Read the feedback, then type `again`, `new` or `quit`. After `again` you are asked whether to keep the same section. Answer `Y` to repeat it, or `N` to type a different range of measures (or press Enter for the whole piece). The file and hand stay the same. `new` loads a different file.

Try it with the files in `sample_music/`, for example `simple_piece.musicxml`.

### Getting a MusicXML file from MuseScore

1. Open your piece in MuseScore (free; musescore.org). Many pieces can be found on
   musescore.com or imslp.org, or you can enter them yourself.
2. **File → Export…**
3. Choose **MusicXML** (`.musicxml`, or compressed `.mxl`) as the format and save.
4. Drag that file into evenkeys.

Piano music should be one part with two staves. evenkeys treats the upper staff as the
right hand and the lower staff as the left hand.

## How it works

1. **Read the music:** music21 turns the file into a list of expected notes for the chosen hand and measures.
2. **Detect what you played:** librosa finds each note start, then estimates its pitch from its own slice of audio.
3. **Line up the two:** Needleman-Wunsch alignment matches played notes to expected ones, so one skipped note counts as one mistake.
4. **Score and report:** correct notes, mistakes by measure and beat, and tempo.

[docs/how-it-works.md](docs/how-it-works.md) covers each step, the scoring rules and what I learned. Settings such as note sensitivity (`ONSET_DELTA`) are in `evenkeys/config.py`.

## Tests

```bash
pytest
```

(Run it with the virtual environment active. `python -m pytest` does the same.)

**Result: 21 passed** (17 tests, one of them run on 5 different inputs). The tests are a small set that covers the rules
that matter most. They are not exhaustive.

There is probably no piano or microphone where you run tests, so `evenkeys/synth.py` creates
piano-like audio (a fundamental plus decaying overtones) from a list of notes and can plant
errors: wrong notes, missed notes, extra notes, wrong-octave notes, and tempo drift or a
uniform speed change. The tests play that audio through the real detection, alignment and
feedback code. The microphone and the keyboard are replaced by fakes only in `test_cli.py`.

| Test file | Covers |
|---|---|
| `test_loader.py` | Quoted and spaced paths from dragging a file (including PowerShell's format), and links that are not direct files |
| `test_score_and_hands.py` | E#4 and F4 are the same key; the chord warning text and counts; a measure range includes a repeat only if its repeat sign is in the range |
| `test_pipeline.py` | Each planted error is reported exactly (wrong, missed, extra, wrong octave); a missed note early in the piece reports only that note; E#4 matches F4; tempo is skipped without a numeric marking; a fast run of notes is read correctly |
| `test_align_tempo.py` | The right notes in the wrong order are not full marks; a barrage of notes hiding the right ones is not full marks |
| `test_cli.py` | A whole session including `again`; typing `r` discards a take and restarts with the same measures |

Sample files in `sample_music/` come from `python tests/make_samples.py`.

**What the tests do not show:** they use synthetic audio. I have not been able to test with a
real piano, so accuracy on real recordings is untested. See limitations.

## Known limitations

- **Single notes only.** For chords, only the highest expected note is checked, and the
  detector does not try to find several notes at once.
- **Sustain pedal and ringing notes blur things.** An extra note struck on top of another note
  that is still ringing can be misread (in my tests, as the ringing note or as the wrong
  octave). The tests plant extra notes in silent gaps for this reason. Holding the pedal
  through several notes will likely cause missed or wrong detections.
- **Background noise.** Noise can create false note starts, which show up as "extra notes"
  (harmless to the score, but cluttering). With synthetic white noise at 0.5% of full scale
  the detector found one false note, at 2% none, and at 5% and above several. Real rooms
  differ; adjust `ONSET_DELTA` and play close to the microphone.
- **Time resolution is about 23 ms** (one analysis frame), so very small timing errors
  can't be measured.
- **Very fast passages.** On clean synthetic audio, a run of sixteenth notes was exact up to 160 BPM, but at 180 BPM (a note every 0.083 s) 3 of 28 notes were mislabelled. On a real piano it will be worse.
- **Pitch detection** looks for notes from A1 to C8 (lower notes are not detected) with a 46 ms analysis window, which is least
  reliable for the lowest notes. Real piano low notes have a weak fundamental, which can
  cause octave errors that I could not test with synthetic sound.
- **MIDI hand separation.** A one-track MIDI file is split at middle C, which won't match the
  sheet music for passages that cross it. Files with more than two note tracks use only the
  first two. MusicXML files with only one staff have no left hand.
- **Measure ranges and repeats.** Choosing the whole piece plays every repeat. For a range like `1-4`, a repeat is played only if the measure holding its repeat sign is inside the range (for example, a section repeated by a sign on measure 8 is played twice in `1-8` but once in `1-4`). The measure count shown is the number printed on the sheet. If a range includes a repeat sign but only part of the repeated section, the skipped measures are left out of the timing, so you are not marked for silence you never waited through (real rests are kept). A pickup measure is measure 0, so type `0-4` to include it. Repeat detection looks for measure numbers jumping backwards, which covers normal repeats and endings; unusual jumps (D.C., D.S., codas) are handled by music21's expansion but are not tested here.

## Project layout

```
run.py               optional launcher (same as python -m evenkeys)
evenkeys/            the package (run with python -m evenkeys)
  config.py          settings
  models.py          the small data types
  loader.py          file path / link handling
  score.py           music21 reading, hands
  hands.py           hand selection and chord check
  recorder.py        background microphone recording
  detect.py          onset and pitch detection
  align.py           Needleman-Wunsch alignment
  tempo.py           tempo scoring
  feedback.py        the report
  synth.py           synthetic audio for testing
  cli.py             the terminal flow
  diagnose.py        developer tool: record a take and show what was detected
docs/                how it works in detail
tests/               pytest tests and make_samples.py
sample_music/        small generated test pieces
requirements.txt     libraries to install
pytest.ini           test settings
LICENSE, .gitignore
```

## License

MIT. See [LICENSE](LICENSE). Copyright (c) 2026 Bryan Xia.
