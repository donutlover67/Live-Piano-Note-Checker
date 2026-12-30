# How it works

The code is split into one small module per step. Each file begins with a comment saying
what it does.

| Step | File | What happens |
|---|---|---|
| Read input | `loader.py` | Cleans the typed text (quotes, spaces, PowerShell's `& '...'`), checks the extension, downloads links. A link that isn't a direct file (wrong extension, error, or an HTML page) gives the "That link isn't a direct file" message. |
| Read the music | `score.py` | music21 parses the file. For each note we store: piano key number, the spelling on the sheet (e.g. `F#4`), start time in beats, length, measure and beat. Rests are not stored; they only affect timing. Repeat signs are expanded with music21's `expandRepeats()`; if that fails, the music is used as written. Tied notes count once, and grace notes are skipped. |
| Pick a hand | `score.py`, `hands.py` | MusicXML: upper staff = right hand, lower = left. MIDI with two note tracks: first = right, second = left. MIDI with one track: notes C4 and above = right hand, with a warning. |
| Choose measures | `hands.py` | `parse_measure_range` reads `1-4` / `3` / Enter, and `select_measures` keeps only the notes in those measures. So measures you don't play are never marked as missed. |
| Chord check | `hands.py` | Notes that start at the same moment are grouped. If any group has 2+ notes, you get the warning. If you continue, only the highest note of each chord is kept. |
| Record | `recorder.py` | A background thread reads the microphone while the main thread waits for you to type `s` to finish (or `r` to discard the take and start over). |
| Find note starts | `detect.py` | `librosa.onset.onset_detect` finds sudden rises in loudness. `ONSET_DELTA` in `config.py` sets the sensitivity. |
| Start at the first note | `detect.py` | You can take as long as you like to start playing. Sounds before your first note that are much quieter than a typical note (the click of pressing Enter, hands settling) are ignored: see `FIRST_NOTE_MIN_LOUDNESS_RATIO`. Only the start is trimmed. |
| Merge echoes | `align.py` | One key press can be detected twice (the note swells, the room echoes). An extra note with the same pitch as the played note just before or after it, within 0.5 s (`ECHO_WINDOW_SECONDS`), is dropped, so a wrong note is not also listed as an extra. A real repeated note played within 0.5 s of the same pitch would be merged too. |
| Ignore noise | `detect.py` | Detected notes more than 2 octaves (`PITCH_OCTAVE_MARGIN`) below the lowest or above the highest expected note are dropped. Keyboard clicks (pressing Enter, typing `s`) otherwise show up as very low "notes". One octave off is still reported as a real mistake. |
| Find pitches | `detect.py` | For each note start, a slice of audio (until just before the next note) goes to `librosa.pyin`, which estimates the pitch. We take the median, convert to a MIDI key number, and round. Each note is analysed on its own slice with a short 46 ms window, not the whole recording at once (see [Things I learned](#things-i-learned-while-building-it)). Notes below A1 are not detected. |
| Line up notes | `align.py` | Needleman-Wunsch alignment, explained below. |
| Tempo | `tempo.py` | Explained below. |
| Report | `feedback.py` | Builds the text shown at the end. |

All comparisons use MIDI key numbers, not note names, so E#4 and F4 (the same key) match.
The feedback shows the spelling from your sheet music for the expected note. Played notes
have no spelling, so black keys are shown as sharps.

## Alignment (Needleman-Wunsch)

Comparing note 1 with note 1, note 2 with note 2, and so on fails as soon as you skip a note:
everything after it would look wrong. Instead we build a table with one row per expected
note and one column per played note. Each cell holds the best score for lining up the notes
so far, from three possible moves:

- **Pair** an expected note with a played note: **+2** if same key, **-1** if different.
- **Expected note has no partner** → it was **missed** (-1).
- **Played note has no partner** → it is an **extra** note (-1).

Walking back from the bottom-right corner shows which moves gave the best score. Because
matches earn points, the later notes stay lined up after a miss, so one skipped note
costs exactly one error. A single wrong note (-1) is cheaper than "missed + extra" (-2), so
it is reported as one wrong note. The detailed explanation is at the top of `align.py`.

The same pitch class in a different octave (`midi % 12` equal) is still wrong, but gets the
label "right note, wrong octave". Extra notes are listed separately. A few are forgiven: up to 25% of the notes in your section, rounded up (`FREE_EXTRA_NOTES_RATIO`), so a stray click does not hurt you. Each extra beyond that counts as a wrong note and is added to the total, so a flood of notes cannot score well just because the right ones are somewhere in it. The score is `correct / (notes in the music + extra notes beyond the allowance)`.

## Tempo scoring

Only runs when the file has a **numeric** tempo marking (for example ♩ = 100). Words such as
"Allegro" are ignored. If there are several markings, `beat_to_seconds` adds up each stretch
at its own tempo, so tempo changes are handled. All tempos are converted to quarter-note BPM.

Only correctly matched notes are used (for a wrong or missed note we don't know when the
right one would have been played):

- The first correctly played note is time zero, so starting late is not an error.
- **Average timing error:** for each matched note, the gap between when you played it and when
  the music says it should fall (measured from that first note), averaged, in milliseconds.
- **Your average tempo:** beats between the first and last matched notes divided by the
  time you took.
- **Sped up / slowed down / steady:** your speed relative to the target in the first half of
  the matched notes, compared with the second half. More than 5% difference
  (`TEMPO_CHANGE_THRESHOLD_PERCENT`) counts as sped up or slowed down. Comparing with the
  target, not raw BPM, means that a tempo change written in the music is not mistaken for
  speeding up. Note that "steady" can still go with an average tempo far from the target,
  if you played steadily at the wrong speed; the average BPM line shows that.

"Beat" in the feedback always means a quarter-note beat counted from the start of the
measure (so 6/8 music is counted in quarter notes, and eighth notes fall on x.5).

## Settings

`evenkeys/config.py` holds everything you might want to change, most importantly
`ONSET_DELTA` (lower finds quieter notes but also more noise; higher is stricter).

## Things I learned while building it

- **pyin can "correct" big leaps by an octave.** Run over a whole recording, it assumes the
  pitch moves smoothly, so a jump from D4 up to C6 was reported as C5. Raising its
  jump limit instead made it fail completely for some settings. The fix is to analyse each
  note on its own slice of audio.
- **Short notes need a short analysis window.** With a 93 ms window, fast passages (sixteenth notes at 100+ BPM, like the run in Rondo alla Turca) were mislabelled by a semitone, even on perfect synthetic audio, because the window reached into neighbouring notes. A 46 ms window with small steps fixed it from 60 to 160 BPM (see [known limitations](../README.md#known-limitations) for faster). Found when a correctly played run was marked wrong.
- **A change of tempo written in the music looked like speeding up** until the trend compared
  speed with the target tempo, not with raw BPM. (Found by a test.)
- **Abrupt note endings are heard as new notes** by the onset detector, so the synthetic notes
  fade out like a piano damper.
