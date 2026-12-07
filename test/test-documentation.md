# Test Documentation

Test intent, cases, and coverage status for NoChords.
Run with `npm test` (Vitest, `node` environment — see `../_meta/architecture-decisions.md` ADR-004).

## Strategy

All behaviour required by the implementation brief lives in pure modules under `src/lib/`, so it is
covered by unit tests with no DOM. React components under `src/components/` are deliberately thin —
they read derived data and dispatch state changes — and are covered by the browser acceptance run
described at the end of this document.

| Area | Module under test | File |
|------|-------------------|------|
| Chord parsing and transposition | `src/lib/chords.ts`, `src/lib/keys.ts` | `chords.test.ts` |
| Nashville conversion | `src/lib/nashville.ts` | `nashville.test.ts` |
| Inline `[Chord]lyric`, `\|n\|` and `{n/d}` notation | `src/lib/inline.ts` | `inline.test.ts` |
| Chord-over-lyric layout | `src/lib/display.ts` | `display.test.ts` |
| Learning concealment | `src/lib/learning.ts` | `learning.test.ts` |
| Playback timing | `src/lib/playback.ts` | `playback.test.ts` |
| Song state transitions | `src/lib/songs.ts` | `songs.test.ts` |
| Metronome timing | `src/lib/metronome.ts` | `metronome.test.ts` |
| Time signatures | `src/lib/meter.ts` | `meter.test.ts` |
| Chord reveal on tap | `src/lib/reveal.ts` | `reveal.test.ts` |
| Numeric field commits | `src/lib/numberField.ts` | `number-field.test.ts` |
| Local persistence | `src/lib/storage.ts` | `storage.test.ts` |
| Cloud document mapping | `src/lib/songDoc.ts` | `song-doc.test.ts` |
| Sign-in import decision | `src/lib/cloudImport.ts` | `cloud-import.test.ts` |
| First-run example seeding | `src/lib/firstRun.ts` | `first-run.test.ts` |
| Device preferences | `src/lib/settings.ts` | `settings.test.ts` |
| Light and dark | `src/lib/theme.ts` | `theme.test.ts` |
| The second ink | `src/lib/accent.ts` | `accent.test.ts` |
| Chord typesetting | `src/lib/chordType.ts` | `chord-type.test.ts` |
| The app's mark | `src/lib/mark.ts` | `mark.test.ts` |
| Service worker decisions | `src/lib/pwa.ts` | `pwa.test.ts` |
| Install affordance | `src/lib/install.ts` | `install.test.ts` |
| Screen wake lock | `src/lib/wakeLock.ts` | `wake-lock.test.ts` |
| Fixture acceptance | `src/lib/examples.ts` | `examples.test.ts` |

## Test Plan

- **Behavior under change:** the full MVP surface — chord handling, timing, learning progression,
  and persistence.
- **Happy path checks:** each case marked ✅ below.
- **Error and edge cases:** unparseable chords, empty songs, corrupt stored JSON, zero-length
  chord sets, playthrough counts beyond the concealment table, anchors past the end of a lyric.
- **Regression risks:** enharmonic spelling on transposition; Nashville drifting when the current
  key changes; concealment re-randomising during a playthrough; chord anchors drifting out of step
  with the learning occurrence keys.
- **Automated checks to run:** `npm test`, `npm run typecheck`, `npm run build`.
- **Manual verification to run:** the browser acceptance run at the end of this document.

## Cases

### Chord parsing and transposition — `chords.test.ts`

| # | Case | Status |
|---|------|--------|
| CH-01 | Parses a bare root (`C`) into root/accidental/suffix | ✅ |
| CH-02 | Parses a sharp root with suffix (`F#m`) | ✅ |
| CH-03 | Parses a flat root (`Bb`) | ✅ |
| CH-04 | Parses numeric and extended suffixes (`G7`, `Cmaj7`, `sus4`, `dim`) | ✅ |
| CH-05 | Parses slash chords, keeping the bass note (`C/G`, `D/F#`) | ✅ |
| CH-06 | Returns `null` for text that is not a chord (`N.C.`, `%`, `Hello`, `\|`) | ✅ |
| CH-07 | Transposes up: C→G raises `C` to `G`, `Am` to `Em` | ✅ |
| CH-08 | Transposes down and wraps across the octave boundary | ✅ |
| CH-09 | Preserves the suffix through transposition (`Cmaj7` → `Gmaj7`) | ✅ |
| CH-10 | Transposes the bass of a slash chord too (`C/G` → `G/D`) | ✅ |
| CH-11 | Spells with flats in flat keys and sharps in sharp keys | ✅ |
| CH-12 | Leaves unparseable tokens untouched instead of throwing | ✅ |
| CH-13 | Transposing to the same key is an identity (`Bb` stays `Bb`) | ✅ |
| CH-14 | Transposes every chord of a progression | ✅ |
| CH-15 | Round trip C→G→C restores the original spelling | ✅ |
| CH-16 | Transposes between minor keys (`Am`→`Bm`) | ✅ |
| CH-17 | Spells minor keys with flats where convention expects them (`Dm`, `Gm`) | ✅ |
| CH-18 | Reads ♯ and ♭ as `#` and `b` in the root, the quality and the bass (`C7♯9`, `F♯m7♭5/E♭`), and transposes them | ✅ |
| KY-01 | **A key steps by semitone and keeps its mode: Am goes to Bbm, never to A** | ✅ |
| KY-02 | Stepping wraps around the octave | ✅ |
| KY-03 | The result is spelled the way the offered key lists spell it | ✅ |
| KY-04 | Something that is not a key is left alone | ✅ |
| KY-05 | The distance from the original is reported the short way round | ✅ |

### Nashville conversion — `nashville.test.ts`

| # | Case | Status |
|---|------|--------|
| NV-01 | Diatonic majors are uppercase numerals in C (`C`→`I`, `F`→`IV`, `G`→`V`) | ✅ |
| NV-02 | Minor lowercases the numeral rather than adding a letter (`Dm`→`ii`, `Am`→`vi`) | ✅ |
| NV-03 | Suffixes follow the numeral (`G7`→`V7`, `Cmaj7`→`Imaj7`, `Dm7`→`ii7`) | ✅ |
| NV-04 | Works in a non-C key (`G`→`I` and `D`→`V` in G) | ✅ |
| NV-05 | Chromatic roots get a flattened numeral (`Eb` in C → `bIII`, `Ebm` → `biii`) | ✅ |
| NV-06 | Slash chords render both, the bass staying uppercase (`Dm/A` in C → `ii/VI`) | ✅ |
| NV-14 | Diminished and half-diminished are marked (`Bdim` in C → `vii°`) | ✅ |
| NV-15 | `maj` is not mistaken for minor (`Cmaj`→`Imaj`, `Cm`→`i`) | ✅ |
| NV-16 | Reads a chord typed with ♯ and ♭ (`C7♯9`→`I7#9`, `B♭` in F→`IV`) | ✅ |
| NV-07 | Unparseable text passes through unchanged | ✅ |
| NV-08 | **Degrees are unchanged after transposition** (PRD invariant) | ✅ |
| NV-10 | Minor keys read against the natural minor scale (`C` in Dm → `VII`) | ✅ |
| NV-11 | Major keys stay on the major scale (`C` in A → `bIII`, in Am → `III`) | ✅ |
| NV-12 | The invariant holds for the minor-key fixtures too | ✅ |
| NV-13 | Blackbird G→A gives A/D/E with numerals still `I`/`IV`/`V` | ✅ |

### Inline notation — `inline.test.ts`

| # | Case | Status |
|---|------|--------|
| IN-01 | Separates chords from the lyric and records each chord's position | ✅ |
| IN-02 | The fixture document's parsing acceptance line yields 3 chords, lyric intact | ✅ |
| IN-03 | Handles a chord falling in the middle of a word | ✅ |
| IN-04 | Anchors come back in ascending order | ✅ |
| IN-05 | A line with no brackets is pure lyrics | ✅ |
| IN-06 | Supports a chord at the very end, and a chords-only row | ✅ |
| IN-07 | Ignores empty brackets and trims chord text | ✅ |
| IN-08 | An unclosed bracket stays literal lyric text | ✅ |
| IN-09 | Keeps a chord symbol it cannot interpret (`[N.C.]`) | ✅ |
| IN-10 | Renders a parsed row back to its inline source | ✅ |
| IN-11 | Round-trips every fixture-shaped line unchanged | ✅ |
| IN-12 | A slashed number is ordinary lyric text, now that `/n/` is gone | ✅ |
| IN-13 | A slash chord (`[C/G]`) is not mistaken for anything else | ✅ |
| IN-14 | A lone slash stays in the lyric as text (`and/or`) | ✅ |
| IN-15 | `\|3\|` at the end of a line reads as three bars | ✅ |
| IN-16 | A zero, malformed or lone-pipe tag stays lyric | ✅ |
| IN-17 | The tag is removed before chord offsets are fixed | ✅ |
| IN-18 | The length is written back at the end of the line | ✅ |
| IN-19 | `{4/4}` reads as a signature and leaves the lyric | ✅ |
| IN-20 | Something that is not a signature stays literal lyric | ✅ |
| IN-21 | Signature normalises to the head of the line, length to the tail | ✅ |
| IN-22 | **A line length past 64 bars, or a signature that cannot be played, is ignored; an unreadable signature does not undo a readable one** | ✅ |

### Chord-over-lyric layout — `display.test.ts`

| # | Case | Status |
|---|------|--------|
| DS-01 | Splits the lyric at each chord anchor | ✅ |
| DS-02 | Text before the first chord becomes a chordless leading segment | ✅ |
| DS-03 | **Segments concatenate back to the complete lyric** (layout guarantee) | ✅ |
| DS-04 | A chordless row is a single segment | ✅ |
| DS-05 | Handles an empty row | ✅ |
| DS-06 | Segment numbering matches learning's occurrence keys | ✅ |
| DS-07 | Full and learning modes show transposed names | ✅ |
| DS-08 | Nashville mode ignores the display key | ✅ |
| DS-09 | Symbols are untouched when the song is in its original key | ✅ |

### Learning concealment — `learning.test.ts`

| # | Case | Status |
|---|------|--------|
| LN-01 | A level per completed playthrough, counting from one | ✅ |
| LN-02 | Counts beyond the last level saturate, including old six-stage counts | ✅ |
| LN-15 | **Opening chords are held back until the last level (ADR-013)**; out-of-range levels clamp | ✅ |
| LN-16 | The song splits into sections at its blank lines | ✅ |
| LN-17 | A song with no blank lines is one section | ✅ |
| LN-18 | Passages with no chords are not sections | ✅ |
| LN-03 | One key per chord, addressed by row and position in the row | ✅ |
| LN-04 | Rows with no chords contribute nothing | ✅ |
| LN-10 | Only ever produces keys for real occurrences | ✅ |
| LN-05 | **Level 1 shows the first verse and chorus whole and thins their repeats** | ✅ |
| LN-06 | Levels 2 and 3 blur every section evenly (50%, 80%) | ✅ |
| LN-07 | Level 1 conceals nothing when nothing repeats | ✅ |
| LN-19 | A share is counted against a song written as one section | ✅ |
| LN-12 | The first chord of a line survives levels 1 and 2 | ✅ |
| LN-13 | Opening chords join the pool at level 3 | ✅ |
| LN-14 | The selection is capped at the eligible chords rather than overshooting | ✅ |
| LN-08 | **Stable: the same seed always yields the same selection** | ✅ |
| LN-09 | The selection genuinely depends on the seed | ✅ |
| LN-20 | Two identical verses do not blur in the same places | ✅ |
| LN-11 | Rounds to a whole number of chords for awkward counts | ✅ |

### Playback timing — `playback.test.ts`

| # | Case | Status |
|---|------|--------|
| PB-01 | Line duration derives from tempo and beat count (120bpm, 4 beats → 2000ms) | ✅ |
| PB-02 | **A line may override the song default with its own `/n/` beat count** | ✅ |
| PB-03 | Schedule start times accumulate across rows | ✅ |
| PB-04 | Total duration equals the sum of row durations plus pauses | ✅ |
| PB-05 | `rowIndexAt` resolves the active row for a given elapsed time | ✅ |
| PB-06 | Elapsed time inside a pause still reports the row that owns the pause | ✅ |
| PB-07 | Elapsed time past the end reports completion | ✅ |
| PB-08 | An empty song produces an empty schedule and zero duration | ✅ |
| PB-09 | Faster tempo yields a shorter schedule | ✅ |
| PB-10 | `isBlankRow` recognises a separator; an instrumental bar with chords is not one | ✅ |
| PB-11 | **Blank separator rows are left out of the schedule and cost the song no time** | ✅ |
| PB-12 | Entries keep their song row index, so the active row never lands on a blank | ✅ |
| PB-13 | Seeking a blank row lands on the next row that plays | ✅ |
| PB-14 | A song of nothing but blanks has nothing to play | ✅ |
| PB-15 | A `\|n\|` bar count is measured against the meter in effect | ✅ |
| PB-16 | **An explicit `/n/` beat count wins over a bar count** | ✅ |
| PB-17 | A row stating neither takes the song default, in bars of its own meter | ✅ |
| PB-18 | Entries carry the accent spacing of the meter running at that row | ✅ |
| PB-19 | A signature change restarts the pulse instead of inheriting the old phase | ✅ |
| PB-21 | A line is counted in clicks of the tempo's note: ♪ in 3/4 is six a bar, at the same bar length (ADR-127) | ✅ |
| PB-20 | A signature on a blank line takes effect without the line playing | ✅ |
| PB-10 | A line with no `/n/` takes the song's beats-per-line | ✅ |
| PB-11 | A zero or negative beat count falls back to the default | ✅ |
| PB-12 | **No seconds anywhere: doubling the tempo exactly halves the song** | ✅ |

### Song state transitions — `songs.test.ts`

| # | Case | Status |
|---|------|--------|
| SG-01 | `createSong` seeds a song with one empty row and sane defaults | ✅ |
| SG-02 | `rowsFromPastedText` makes one row per pasted line | ✅ |
| SG-03 | Drops trailing blank lines but keeps interior ones | ✅ |
| SG-04 | Handles CRLF line endings | ✅ |

| SG-06 | `deleteRow` removes the row, and keeps at least one row present | ✅ |
| SG-07 | `updateRow` patches a single field without touching siblings | ✅ |
| SG-08 | **`completeLearningPlaythrough` increments the counter** | ✅ |
| SG-09 | The counter saturates at the last level | ✅ |
| SG-10 | **`resetLearningProgress` returns the counter to 0** | ✅ |
| SG-14 | A level can be set outright, and one that does not exist is refused | ✅ |
| SG-11 | Changing the current key leaves `originalKey` and stored chords untouched | ✅ |
| SG-20 | **Typed or pasted, a song keeps no more than 1000 lines** | ✅ |
| SG-21 | A new song has no title, and an old one still titled "Untitled song" shows an empty title field | ✅ |
| SG-12 | Pasted lines are parsed for inline chord markup | ✅ |
| SG-13 | A line length written as `/n/` is read from pasted text | ✅ |
| SG-15 | **Song text round-trips through rows unchanged** | ✅ |
| SG-16 | One row per line, blank lines included | ✅ |
| SG-17 | Row ids stay stable when a line is edited | ✅ |
| SG-18 | A newly typed line gets its own id | ✅ |
| SG-19 | A trailing blank line survives, so Enter works at the end | ✅ |

### Local persistence — `storage.test.ts`

| # | Case | Status |
|---|------|--------|
| ST-01 | Saved songs are returned by a subsequent load | ✅ |
| ST-02 | Loading from empty storage returns an empty list, not an error | ✅ |
| ST-03 | Corrupt JSON in storage returns an empty list instead of throwing | ✅ |
| ST-04 | Non-array stored payloads are rejected | ✅ |
| ST-05 | Entries with missing or wrongly-typed fields are dropped; valid siblings survive | ✅ |
| ST-06 | Learning progress round-trips with the song | ✅ |
| ST-07 | Row fields (chords, beats, pause, keys) round-trip exactly | ✅ |
| ST-08 | A failing storage backend (quota, blocked) does not crash save or load | ✅ |
| ST-09 | **A song stored before tempo units is read as the unit that preserves its timing** | ✅ |
| ST-10 | A tempo unit the app does not offer is refused | ✅ |
| ST-12 | **A song saved in the dotted quarter loads at the same speed in eighths or quarters** | ✅ |
| ST-11 | A song saved with its own count-in still loads, and the count-in is left behind | ✅ |
| ST-13 | A song keeps the chord display it was left in; one saved before, or with an unknown mode, opens on names | ✅ |
| ST-14 | When a song was last opened is kept; one saved before, or with nonsense, reads as never opened | ✅ |
| ST-15 | **Stored line lengths are kept within what the editor allows: out-of-range row lengths fall back, barsPerLine is rounded into 1..64** | ✅ |
| ST-16 | A stored tempo is kept within 20..300 | ✅ |
| ST-17 | A stored title longer than 200 characters is cut, not refused | ✅ |
| ST-18 | **A song id Firestore would refuse is repaired, the same way every time, without colliding** | ✅ |
| ST-19 | **A stored song is kept within what the database accepts: 1000 lines, readable keys, a title cut by characters** | ✅ |

### Metronome timing — `metronome.test.ts`

| # | Case | Status |
|---|------|--------|
| MT-01 | Each beat's time comes from the row it belongs to | ✅ |
| MT-02 | **A meter change is followed where a click changes length: a `{7/8}` section clicks eighths inside a 4/4 song in quarters** | ✅ |
| MT-03 | Count-in length is its beats at one beat's length | ✅ |
| MT-04 | A negative count-in is treated as none | ✅ |
| MT-05 | `beatsInWindow` returns the beats falling in a window | ✅ |
| MT-06 | **The window is half-open, so contiguous scans never double a click** | ✅ |
| MT-07 | Beat indices run negative through the count-in | ✅ |
| MT-08 | An empty or inverted window yields nothing | ✅ |
| MT-09 | A window shorter than a beat is handled | ✅ |
| MT-10 | The first beat of each line is accented | ✅ |
| MT-11 | Accents follow the song's line length, not a fixed bar | ✅ |
| MT-12 | Accents are correct through negative count-in beats | ✅ |
| MT-13 | A nonsensical line length degrades to 4/4, not "accent everything" | ✅ |
| MT-14 | **A 6/8 song pulses in two — accents on 1 and 4, not one click a bar** | ✅ |
| MT-15 | The accent follows a signature change into the next section | ✅ |
| MT-16 | Count-in beats are accented so the count lands on the downbeat | ✅ |
| MT-17 | With nothing to play the accent falls back to a plain four | ✅ |
| MT-18 | With no song to read a pulse from, the count-in uses the beat it is given | ✅ |
| MT-23 | **The pulse walks the bar as the song plays, starting again at each barline** | ✅ |
| MT-24 | The pulse counts the bar of the meter running there, and names it (ADR-026) | ✅ |
| MT-30 | The clicks stay on the tempo's note through a meter change: a `{3/4}` section in a 6/8 song in eighths clicks six a bar (ADR-127) | ✅ |
| MT-25 | No pulse before the song starts or after it ends | ✅ |
| MT-26 | **The bars of the line are counted alongside the beats of the bar** | ✅ |
| MT-19 | **One count-in beat has sounded on the first click, all of them on the last** | ✅ |
| MT-20 | Nothing is lit when nothing is counting, and never a beat that is not there | ✅ |
| MT-21 | **The count cycles one bar of dots and counts the bars down beside it** | ✅ |
| MT-29 | **No beat earlier than the count-in's first is played, so the second before it is silent** | ✅ |
| MT-28 | **Nothing is counted in the silent second; then the count runs n down to one** | ✅ |
| MT-27 | **Finding the beats in a window costs what the window holds, not the row: a 4-billion-beat row in under 200 ms** | ✅ |
| MT-22 | Not counting reads as a full count with nothing sounded; a zero-length bar cannot divide by zero | ✅ |
| MT-18 | **A click fires early by the output latency, so it is heard on the beat** | ✅ |
| MT-19 | With no reported latency the timing is unchanged | ✅ |
| MT-20 | Compensation shifts the grid without stretching it | ✅ |
| MT-21 | A nonsensical latency never pushes a click later | ✅ |

### Numeric field commits — `number-field.test.ts`

Intent: decide what a partly-typed number field should store. The regression that prompted this is
NF-02 — an emptied field previously restored the old value, so a number could never change its
digit count.

| # | Case | Status |
|---|------|--------|
| NF-01 | A valid in-range number commits | ✅ |
| NF-02 | **An empty field commits nothing** (the 90 → 80 regression) | ✅ |
| NF-03 | Whitespace alone commits nothing | ✅ |
| NF-04 | A value below the minimum commits nothing, so `8` en route to `80` is not stored | ✅ |
| NF-05 | A value above the maximum commits nothing | ✅ |
| NF-06 | The bounds themselves are allowed | ✅ |
| NF-07 | Non-numeric text commits nothing | ✅ |
| NF-08 | A partial decimal such as `1.` commits nothing, but `1.5` does | ✅ |
| NF-09 | Leading zeros and surrounding spaces are read as the number they are | ✅ |
| NF-10 | A negative number commits only where the minimum allows it | ✅ |

### Chord reveal on tap — `reveal.test.ts`

Intent: a tap in learning mode must bring a whole line's concealed chords back **immediately**, let
go of them **on its own**, and never touch the concealment itself. Time is passed in explicitly so
expiry is tested without waiting on a clock.

| # | Case | Status |
|---|------|--------|
| RV-01 | Revealing a line marks it revealed from that moment | ✅ |
| RV-02 | A revealed line stops being revealed once its window passes | ✅ |
| RV-03 | The boundary is half-open: it is revealed at `expiry - 1`, not at `expiry` | ✅ |
| RV-04 | A line that was never tapped is not revealed | ✅ |
| RV-05 | Several lines can be revealed at once, each expiring on its own clock | ✅ |
| RV-06 | Re-tapping a revealed line extends it rather than toggling it off | ✅ |
| RV-07 | The reveal duration is overridable, for tests and future tuning | ✅ |
| RV-08 | Pruning drops expired entries and keeps live ones | ✅ |
| RV-09 | Pruning returns the same object when nothing expired, so React can skip the render | ✅ |
| RV-10 | `nextExpiry` reports when the soonest reveal ends, for scheduling the tidy-up | ✅ |
| RV-11 | `nextExpiry` is null when nothing is revealed | ✅ |
| RV-12 | A second tap on the same line inside the window counts as a double tap | ✅ |
| RV-13 | A second tap after the window does not | ✅ |
| RV-14 | A tap on a *different* line is never a double tap, however fast | ✅ |
| RV-15 | The first tap of all is never a double tap | ✅ |
| RV-16 | Reveal state is derived data and never mutates its input | ✅ |

### Cloud document mapping — `song-doc.test.ts`

Intent: a Firestore document is untrusted input in exactly the way stored JSON is — it can be
written by an older version of the app, or by hand in the console. Mapping both ways must be
lossless for good data and must refuse bad data rather than letting it into the app.

| # | Case | Status |
|---|------|--------|
| SD-01 | A song round-trips to a document and back unchanged | ✅ |
| SD-02 | The document carries the song id as a field as well as its key | ✅ |
| SD-03 | Rows survive with their chords, anchors and beat overrides | ✅ |
| SD-04 | `beats: null` survives, rather than becoming undefined | ✅ |
| SD-05 | A document missing required fields is rejected | ✅ |
| SD-06 | A document with wrongly typed fields is rejected | ✅ |
| SD-07 | A document with a malformed row is rejected whole | ✅ |
| SD-08 | Unknown extra fields are dropped rather than carried into the app | ✅ |
| SD-09 | The document contains no `undefined`, which Firestore rejects | ✅ |
| SD-10 | The tempo unit is written, and supplied for a document stored without one | ✅ |
| SD-11 | A song's count-in is no longer written, and one an older version wrote is read past | ✅ |
| SD-12 | The chord display is written, and a document without one opens on names | ✅ |
| SD-13 | When a song was last opened is written, as `null` when never, and a document without it reads as never | ✅ |
| SD-14 | **The densest song the editor allows stays under Firestore's 1 MiB document limit** | ✅ |

### Sign-in import decision — `cloud-import.test.ts`

Intent: decide, from what is in each place, whether signing in should offer to bring local songs
up. Getting this wrong either duplicates a library or appears to lose one.

| # | Case | Status |
|---|------|--------|
| CI-01 | Local songs and an empty cloud library → offer the import | ✅ |
| CI-02 | Local songs and a non-empty cloud library → do not offer | ✅ |
| CI-03 | No local songs → nothing to offer, whatever is in the cloud | ✅ |
| CI-04 | Neither side has songs → nothing to offer | ✅ |
| CI-05 | The decision is a pure function of the two counts, with no inspection of content | ✅ |
| CI-06 | Songs that did not reach the account are named | ✅ |
| CI-07 | Nothing is missing once they have all arrived | ✅ |
| CI-08 | An empty account is missing everything | ✅ |
| CI-09 | Songs in the account from other devices are not this device's concern | ✅ |
| CI-10 | The comparison is by id, so a re-run overwrites rather than duplicating | ✅ |
| CI-11 | A device that has never imported has nothing pending | ✅ |
| CI-12 | **An unfinished import survives a reload, so the rest is not stranded** | ✅ |
| CI-13 | The flag clears once everything has arrived | ✅ |
| CI-14 | A blocked or absent store reads as nothing pending and never throws | ✅ |
| CI-15 | **An account this device already imported into is recognised by a shared id** | ✅ |
| CI-16 | Another device's library is not mistaken for this one | ✅ |
| CI-17 | An empty side means no shared history | ✅ |

An accepted import now checks itself: it reads the account back and compares by id, and the offer
stays until everything is there (ADR-031). If the local library happens to be only the example
songs, the offer is still made and the user declines it. Recognising the examples would mean matching on their titles, which breaks as soon as
one is renamed — a worse failure than one extra question.

### First-run seeding — `first-run.test.ts`

Intent: decide whether a library should be given the example songs. The examples are seeded once
and then owned by the user, so the failure to avoid is bringing back songs someone deleted.

| # | Case | Status |
|---|------|--------|
| FR-01 | An empty, never-seeded library → seed the examples | ✅ |
| FR-02 | An already-seeded library → never seed again, even when empty | ✅ |
| FR-03 | A library with songs in it → leave it alone | ✅ |
| FR-04 | A seeded library with songs in it → nothing to do | ✅ |
| FR-05 | A fresh device reads as not seeded | ✅ |
| FR-06 | The flag round-trips through storage | ✅ |
| FR-07 | The flag lives under its own key, not inside the library | ✅ |
| FR-08 | A flag written by an earlier session is honoured | ✅ |
| FR-09 | A blocked or absent store reads as a fresh start and never throws | ✅ |

### Time signatures — `meter.test.ts`

Intent: turn a written signature into the two facts the app needs — how long a bar is, and where
the accent falls. Compound meters are the reason this module exists.

| # | Case | Status |
|---|------|--------|
| ME-01 | A signature reads into numerator and denominator | ✅ |
| ME-02 | Anything that is not a signature is rejected | ✅ |
| ME-03 | Simple meters accent once a bar | ✅ |
| ME-04 | **Compound meters accent the dotted pulse: 6/8 clicks every three** | ✅ |
| ME-05 | 3/8 is simple, since three eighths are one pulse | ✅ |
| ME-06 | Nonsense falls back to 4/4 rather than failing | ✅ |
| ME-07 | Bar length is reported for `//n` to measure against | ✅ |
| ME-08 | **A bar of more than 32 beats is not a meter** | ✅ |

### Tempo units — `tempo.test.ts`

Intent: make a tempo say what it counts. A bare BPM is ambiguous in a compound meter — "6/8 at 180"
is either eighths or the dotted pulse, three times apart — so everything converts through quarter
notes and no meter gets a special case (ADR-052).

| # | Case | Status |
|---|------|--------|
| TU-01 | A bar is measured in quarter notes: 6/8 is three, 7/8 is three and a half | ✅ |
| TU-02 | An unreadable meter falls back to a bar of four | ✅ |
| TU-03 | Each unit is worth 0.5 or 1 quarter notes | ✅ |
| TU-04 | **Bar length from meter, number and unit: 4/4 ♩=120 → 2s, 3/4 ♩=60 → 3s, 6/8 ♪=180 → 2s** | ✅ |
| TU-05 | **A tempo saved as 6/8 ♩.=60 loads as ♪=180, the same music** | ✅ |
| TU-06 | A zero or negative tempo is floored rather than lasting forever | ✅ |
| TU-07 | **The metronome clicks the tempo's note, so ♪ = 90 and ♩ = 90 both click ninety times a minute (ADR-127)** | ✅ |
| TU-08 | **An old bare number is read as the meter's denominator, so 6/8 stays in eighths** | ✅ |
| TU-09 | A new song is offered the unit its meter is counted in (6/8, 9/8, 12/8 → ♪) | ✅ |
| TU-10 | Only the two offered units are accepted; the dotted quarter is not | ✅ |
| TU-11 | Each unit writes as its note: ♪, ♩ | ✅ |
| TU-12 | **Five bars of 6/8 saved at ♩.=60 still last ten seconds over thirty beats, identical to ♪=180** | ✅ |
| TU-13 | Bars stay whole — 7/8 at ♩=120 is one bar of 1750ms, never a fractional bar | ✅ |
| TU-14 | The tempo bounds stay usable at both ends | ✅ |
| TU-15 | Each unit is offered as its note and its value: ♪ – 1/8, ♩ – 1/4 | ✅ |
| TU-16 | **A dotted quarter too fast for eighths becomes quarters at the same speed; capped only past ♩.=200** | ✅ |
| TU-17 | Clicks a bar are counted in the tempo's note, or the meter's beat where it does not fill a bar | ✅ |
| TU-18 | The meter's accent stays on its own beat; on any other note the bar's first click is accented | ✅ |
| TU-19 | Switching the unit keeps the speed (♩ = 60 is ♪ = 120), rounded and held inside the field's bounds | ✅ |

### Fitting the chart — `fit.test.ts`

Intent: keep the longest line on one row by shrinking the type, since a wrapped line puts a chord
above the wrong word (ADR-054). The measurements are the caller's; this is the arithmetic over them.

| # | Case | Status |
|---|------|--------|
| FT-01 | A song that already fits is left at full size | ✅ |
| FT-02 | **The widest line sets the size; the roomy ones do not get a vote** | ✅ |
| FT-03 | Ratios are read against the scale already applied, so one pass lands on the answer | ✅ |
| FT-04 | It never shrinks past legibility — the line wraps instead | ✅ |
| FT-05 | Rounded down, so the widest line never lands back over the edge | ✅ |
| FT-06 | Measurements taken before there is anything to measure are ignored | ✅ |
| FT-07 | **The chart keeps optical sizing off, so a line's width is proportional to the scale** | ✅ |

### Account state — `account.test.ts`

Intent: one reading of the auth controller, so the header's button and the footer's line cannot
disagree about it (ADR-064).

| # | Case | Status |
|---|------|--------|
| AC-01 | The controller reads as one of four states | ✅ |
| AC-02 | "Unavailable" answers before anything else | ✅ |
| AC-03 | **The header offers the account as well as the way in** | ✅ |
| AC-04 | Nothing is offered while there is nothing to offer | ✅ |
| AC-05 | **Signing in is worded; the account is an icon** | ✅ |
| AC-06 | **The iOS app offers Apple first, then Google** | ✅ |
| AC-07 | The web and Android offer only Google | ✅ |
| AC-08 | Backing out of a sign-in says nothing | ✅ |
| AC-09 | An email with an account through the other provider is pointed at it | ✅ |
| AC-10 | Popup advice stays, and anything else is a plain failure | ✅ |
| AC-11 | A failed Apple sign-in points at the Apple Account in Settings | ✅ |
| AC-12 | Backing out of the confirming sign-in deletes nothing and says nothing | ✅ |
| AC-13 | **A different account confirming is told to use the signed-in one** | ✅ |
| AC-14 | Any other failure says the account was not deleted | ✅ |

### Library readiness — `library.test.ts`

Intent: the library must not show the device's songs while it is still finding out whether they are
the ones being asked for (ADR-062).

| # | Case | Status |
|---|------|--------|
| LB-01 | **Waits while the sign-in check is running — nobody signed in *yet* is not nobody signed in** | ✅ |
| LB-02 | Waits for a signed-in account's store to answer | ✅ |
| LB-03 | Shows the device library as soon as it is known there is no account | ✅ |

### Audio session — `audio-session.test.ts`

Intent: tell iOS the metronome is music rather than a sound effect, so the ring/silent switch does
not silence it (ADR-066).

| # | Case | Status |
|---|------|--------|
| AS-01 | **Audio is declared as playback where the browser has an audio session** | ✅ |
| AS-02 | Nothing is said where there is nothing to say it to | ✅ |
| AS-03 | A browser that exposes the property and refuses the value is survived | ✅ |

### Native shell — `native.test.ts`

Intent: know when the build is running inside the iOS or Android app, so it stops offering to
install itself and does not register a service worker (ADR-099).

| # | Case | Status |
|---|------|--------|
| NA-01 | **True inside a shell that says it is native** | ✅ |
| NA-02 | False in a browser, where there is no bridge | ✅ |
| NA-03 | False for a bridge that reports the web platform, or is not a bridge | ✅ |
| NA-04 | **Each platform backing out of Google sign-in is recognised as a cancel** | ✅ |
| NA-05 | Real sign-in failures stay failures | ✅ |
| NA-06 | **Names the shell it is running in** | ✅ |
| NA-07 | Web in a browser, and for any platform it does not recognise | ✅ |
| NA-08 | **Tells the shell the page colour and whether it is dark** | ✅ |
| NA-09 | Does nothing in a browser, and survives a shell without the plugin | ✅ |

### Metronome voices — `metronome-voice.test.ts`

Intent: the sounds the beat can make, as a table that can be read and checked without a sound card
(ADR-065).

| # | Case | Status |
|---|------|--------|
| VC-01 | Three voices: a soft one, a struck one and a sharp one | ✅ |
| VC-02 | **Every voice accents by weight, never by becoming another instrument** | ✅ |
| VC-03 | Every stroke clears the fastest beat the tempo field allows | ✅ |
| VC-04 | A stored name that is not a voice falls back rather than falling silent | ✅ |
| VC-05 | **The count-in ticks in a gentle sound of its own, unlike any voice, quieter than any voice's beat** | ✅ |

### Device preferences — `settings.test.ts`

| # | Case | Status |
|---|------|--------|
| SET-01 | Defaults are returned when nothing is stored | ✅ |
| SET-02 | Saved settings round-trip | ✅ |
| SET-03 | Corrupt or non-object JSON falls back to the defaults | ✅ |
| SET-04 | A partly broken record keeps its valid fields | ✅ |
| SET-05 | Volume is clamped into 0..1 | ✅ |
| SET-06 | A count-in other than one bar, two or four is never stored | ✅ |
| SET-07 | A throwing backend, or none at all, degrades to the defaults | ✅ |
| SET-08 | **A count-in stored in beats converts four to the bar, then to one bar or two** | ✅ |
| SET-09 | **A count-in never becomes none at all** | ✅ |
| SET-13 | The chosen sound is kept; one the app cannot make is refused | ✅ |
| SET-10 | **Every song is counted in by one bar, or two or four if chosen** | ✅ |
| SET-11 | **An older count-in becomes the longest choice that is not longer** | ✅ |
| SET-14 | The chosen scheme is kept; anything else, or nothing, follows the device | ✅ |
| SET-15 | The chosen ink is kept; anything else, or nothing, is vermilion | ✅ |
| SET-16 | The chosen song language is kept; anything else, or nothing, shows every song | ✅ |
| SET-19 | The chosen library order is kept; anything else, or nothing, is last opened first | ✅ |
| SET-18 | The beat is heard by default, as a shaker; a device that turned it off keeps it off | ✅ |

### Light and dark — `theme.test.ts`

Intent: "system" has to mean the device decides, live — so it must put nothing on the page that
would pin a scheme — and a fixed choice has to win over the device in both directions.

| # | Case | Status |
|---|------|--------|
| TH-01 | "System" resolves to whatever the device asks for | ✅ |
| TH-02 | A fixed choice wins over the device, both ways | ✅ |
| TH-03 | "System" sets no attribute; a fixed choice sets its own | ✅ |
| TH-04 | Only the three schemes are accepted as a preference | ✅ |
| TH-05 | The pre-paint script's colours match the browser chrome's | ✅ |

### The second ink — `accent.test.ts`

Intent: tapping the mark steps through seven inks. Each one becomes the colour of every chord, so
each must still read as text in both schemes; and the inks live twice — in the table and in the
stylesheet — so the two must agree.

| # | Case | Status |
|---|------|--------|
| AC-01 | Eight inks — seven modes, then monochrome; tapping visits every one and comes back to the first | ✅ |
| AC-02 | The default puts no attribute on the page; any other ink names itself | ✅ |
| AC-03 | Every ink reaches 4.5:1 as chord text on paper and on the night background | ✅ |
| AC-04 | The stylesheet carries exactly the table's colours, the default as its fallback | ✅ |
| AC-05 | The pre-paint script puts only the app's own inks on the page, never the default | ✅ |

### Chord typesetting — `chord-type.test.ts`

Intent: the chart sets a chord's root apart from its quality and writes real sharps and flats. The
split must never change what a chord says — only where the cuts fall — and anything it cannot read
must come through whole.

| # | Case | Status |
|---|------|--------|
| CT-01 | The root is set apart from the quality | ✅ |
| CT-02 | Accidentals on the root and the bass become ♯ and ♭ | ✅ |
| CT-03 | An altered extension is signed; the letters of `sus` and `add` are not | ✅ |
| CT-04 | Numerals split the same way, prefix included, and are marked as numerals | ✅ |
| CT-05 | Anything unrecognised comes back whole | ✅ |
| CT-06 | A key written as one string gets its signs | ✅ |
| CT-07 | A chord typed with ♯ and ♭ splits as one typed with `#` and `b` | ✅ |

### The app's mark — `mark.test.ts`

Intent: the header draws the mark inline so it can take the page's colours, which makes it a second
copy of the icon's geometry. The two must never drift apart.

| # | Case | Status |
|---|------|--------|
| MK-01 | Every icon SVG, and the landing page's favicon, is the exact drawing of the mark | ✅ |
| MK-02 | Every icon reference — page, manifest, precache — asks for the same `?v=` version | ✅ |
| MK-03 | The bracketed-name lockup draws the lighter cut, and the landing page carries exactly that cut | ✅ |

### Hosting headers — `hosting.test.ts`

Intent: every response carries the security headers, and the content policy can never fall out of
step with the inline script it allows (ADR-108).

| # | Case | Status |
|---|------|--------|
| HS-01 | Every response carries the security headers | ✅ |
| HS-02 | **The content policy allows the inline theme script by its exact hash, recomputed from `index.html`** | ✅ |
| HS-03 | Nothing may frame the app, embed plugins, or redirect forms or the base URL | ✅ |
| HS-04 | The cache rules that keep a deploy live are unchanged | ✅ |
| HS-05 | Styles come only from the app's stylesheet, and the screen wake lock stays allowed | ✅ |

The Firestore rules are checked separately, against the emulator: `npm run test:rules` runs
`scripts/check-rules.mts`, 20 allowed and refused writes, reads and deletes built from the app's own
`songToDoc`, including a song from an older version still cached on a phone.

### Service worker decisions — `pwa.test.ts`

Intent: a service worker is the one part of the app that can serve someone a stale version of
itself, indefinitely. Every judgement it makes is a pure function here, so the worker itself has no
logic a test cannot reach.

| # | Case | Status |
|---|------|--------|
| PW-01 | Every version owns its own cache | ✅ |
| PW-02 | Older versions' caches are cleared on activate | ✅ |
| PW-03 | Caches belonging to anything else are left alone | ✅ |
| PW-04 | Hashed build output is served from cache | ✅ |
| PW-05 | A page load lets the network decide, with the cache as fallback | ✅ |
| PW-06 | **Cross-origin traffic is never touched, so Firestore keeps working** | ✅ |
| PW-07 | Anything that is not a GET is passed through | ✅ |
| PW-08 | The app's other files are served then refreshed | ✅ |
| PW-09 | An unparseable url is passed through rather than throwing | ✅ |
| PW-10 | A plain successful response is worth caching | ✅ |
| PW-11 | Errors, partials and opaque responses are not | ✅ |

### Install affordance — `install.test.ts`

Intent: decide what, if anything, to offer someone who could install the app. Browsers no longer
ask on their own, and iOS never did.

| # | Case | Status |
|---|------|--------|
| IS-01 | An iPhone and an iPad are recognised | ✅ |
| IS-02 | Android and desktop are not mistaken for iOS | ✅ |
| IS-03 | A captured `beforeinstallprompt` becomes a button | ✅ |
| IS-04 | iOS is told where its own Share-menu button is | ✅ |
| IS-05 | **An app already installed is offered nothing** | ✅ |
| IS-06 | A browser that has offered nothing stays quiet | ✅ |

### Screen wake lock — `wake-lock.test.ts`

Intent: decide when to keep the screen awake. The API call itself cannot be tested in node, so the
rule is separated from it and the hook holds no judgement of its own.

| # | Case | Status |
|---|------|--------|
| WL-01 | A browser offering the API is recognised | ✅ |
| WL-02 | An older browser reports no support rather than throwing | ✅ |
| WL-03 | **The screen is held awake while a song plays** | ✅ |
| WL-04 | Nothing playing lets the screen sleep | ✅ |
| WL-05 | Nothing is requested while the page is hidden | ✅ |

### Library order — `library-sort.test.ts`

Intent: the song you came back for is at the top, and a long library can be looked up by title in
either alphabet (ADR-106).

| # | Case | Status |
|---|------|--------|
| SO-01 | Two orders are offered, last opened by default, and A–Z | ✅ |
| SO-02 | **The last opened song comes first; songs never opened follow, in library order** | ✅ |
| SO-03 | Titles sort as a reader expects: case, accents and numbers by value | ✅ |
| SO-04 | Latin and Cyrillic each sort in their own alphabet; an untitled song sorts by its shown name | ✅ |
| SO-05 | Sorting is stable and leaves the library itself unchanged | ✅ |

### Song language — `language.test.ts`

Intent: the library can be read in one language at a time without any song having been labelled,
and without the filter ever making a song look lost (ADR-081).

| # | Case | Status |
|---|------|--------|
| LG-01 | A song in Cyrillic reads as Russian; one in Latin letters as English | ✅ |
| LG-02 | Most of the letters decide, so a translated title does not move a song | ✅ |
| LG-03 | **A song with no words yet — including the name the app gives it — has no language, and every filter shows it** | ✅ |
| LG-04 | A filter keeps one language in the library's order; "All" keeps everything | ✅ |
| LG-05 | A choice is offered only when the library holds more than one language | ✅ |
| LG-06 | **A remembered choice cannot empty a library that no longer offers it** | ✅ |
| LG-07 | **A new library offers the choice from its first run** | ✅ |
| LG-08 | Each song's language is read once, and an edited song afresh | ✅ |

### Fixture acceptance — `examples.test.ts`

Covers the "Acceptance Tests Using These Fixtures" section of `../_meta/example-songs.md`.

| # | Case | Status |
|---|------|--------|
| EX-01 | The four fixtures load with their stated keys and tempos | ✅ |
| EX-02 | Every row parses; Scarborough and Blackbird hold their verse endings (`|4|`); the Rising Sun opens on a two-line intro and every verse closes on a six-bar turnaround (`|6|`); Постой, паровоз holds the three phrase endings of each of its four 2/4 verses for eight bars (`|8|`) | ✅ |
| EX-03 | Lyric text is intact and each chord is anchored inside it | ✅ |
| EX-04 | Relative representation matches the document (`Dm`→`1m`, `C`→`7`, etc.); Cyrillic lyrics parse like any other | ✅ |
| EX-05 | Blackbird G→A gives A/D/E with degrees unchanged, stored rows untouched | ✅ |
| EX-06 | Each fixture has enough chords for the three levels to differ visibly | ✅ |
| EX-10 | **Rising Sun marks its sections, so level 1 thins its repeats and leaves its intro and opening verse whole** | ✅ |
| EX-07 | Schedule runs the Rising Sun lines back to back — four bars an intro or lyric line, six a turnaround — starts at row 1, completes cleanly | ✅ |
| EX-08 | Fixtures round-trip through storage unchanged | ✅ |
| EX-09 | Every fixture and row gets a distinct id on each call | ✅ |
| EX-12 | Постой, паровоз opens on scale degrees; the other fixtures on chord names | ✅ |
| EX-11 | A new library is seeded with House of the Rising Sun and Постой, паровоз; the other fixtures are for tests | ✅ |

## Browser acceptance run

Driven against a production build (`npm run build && npm run preview`) with Playwright at a
phone-sized viewport (420×900). 19 checks, all passing:

| Check | Result |
|-------|--------|
| The editor is a single text area, with no per-row cards left | ✅ |
| The whole song is in the box, in inline notation | ✅ |
| A held line reads `/12/`, and no `[n]` seconds notation survives anywhere | ✅ |
| Beats per line imports as 6 for the 3/4 fixtures | ✅ |
| Typing a new line is not reformatted mid-edit, and the caret does not jump | ✅ |
| The typed line persists across a reload | ✅ |
| Nashville renders roman numerals — `i III IV i V i` for the A-minor fixture | ✅ |
| Minor is lowercase, major uppercase, and no arabic digits remain | ✅ |
| **Numerals are byte-identical after transposing Am → Cm** | ✅ |
| Concealment blur is the softened 4px | ✅ |
| Stages 1–4 conceal 5/10/14/15 of 24 chords, **never a line's first chord** | ✅ |
| The final stage conceals all 24, opening chords included | ✅ |
| No console errors or page errors | ✅ |

### Metronome run

A second run, with the audio graph instrumented to record every scheduled click. 18 checks, all
passing:

| Check | Result |
|-------|--------|
| Toggle, volume slider, and count-in control are present | ✅ |
| Metronome defaults to off, with the volume slider disabled | ✅ |
| Enabling it enables the volume slider | ✅ |
| The count-in indicator appears and counts down from 6 | ✅ |
| The count-in ends and the song starts | ✅ |
| Clicks are actually scheduled on the audio graph | ✅ |
| **Clicks land exactly one beat apart — worst error 0.00ms over 6 gaps at 80bpm** | ✅ |
| No duplicate click times | ✅ |
| One accent per six-beat line | ✅ |
| Volume reaches the gain envelope (0.400 peak at 80%) | ✅ |
| Enabled, volume, and count-in all persist across a reload | ✅ |

The 0.00ms figure is the point of ADR-014's single anchor: pinning `performance.now()` to
`AudioContext.currentTime` on every scheduler tick instead measured 1.85ms of beat-to-beat jitter.

### Cloud persistence run — unconfigured build

The build that ships without an API key must be indistinguishable from the app before cloud sync
existed. 8 checks, all passing:

| Check | Result |
|-------|--------|
| No sign-in is offered, and no account bar renders | ✅ |
| **No Firebase network request is made at all** | ✅ |
| Example songs still load | ✅ |
| An edit persists locally through the 800ms write debounce | ✅ |
| A deletion persists across a reload | ✅ |
| No console or page errors | ✅ |

Bundle split verified separately by building with a dummy key: app chunk 55.8kB gzip, Firebase
chunk 183.6kB, and zero SDK bytes in the app chunk (ADR-023).

Signed-in behaviour — real Google sign-in, cross-device sync and the rules — cannot be exercised
from this sandbox and is listed under "Not yet verified" below.

### Not yet verified

These need a configured project and a real Google account, and are outstanding:

- Signing in, and the library switching to Firestore.
- A song written on one device appearing on another.
- The import prompt on a first sign-in with local songs.
- The security rules actually refusing another user's documents.

### Numeric field run

The reported flow reproduced at 420×780, on the fields that were broken. 15 checks, all passing:

| Check | Result |
|-------|--------|
| **The field can be emptied — the keystroke that used to snap it back** | ✅ |
| 90 → backspace → 9 → backspace → empty → type `80` → 80 | ✅ |
| 4 → empty → type `12` → 12 beats per line | ✅ |
| Leaving a field empty restores the last good value, not a blank | ✅ |
| Below-minimum text (`5` for tempo) is never committed | ✅ |
| Both values survive a reload, so they really were persisted | ✅ |
| A tempo change from the slider still reaches the field | ✅ |
| Count-in behaves the same way | ✅ |

### Chord reveal run

Driven at 420×780, in learning mode advanced to three completed playthroughs so chords are really
concealed. 10 checks, all passing:

| Check | Result |
|-------|--------|
| **A single tap reveals the whole line — 2 concealed chords → 0** | ✅ |
| Other lines stay concealed | ✅ |
| The reveal is immediate, with no double-tap wait | ✅ |
| **Learning progress is unchanged by revealing** | ✅ |
| **The reveal expires by itself while playback is paused** | ✅ |
| Nothing outside the tapped line changed | ✅ |
| A double tap seeks to the line (0:18 → 0:13) | ✅ |
| A single tap still seeks in Full mode (0:13 → 0:04) | ✅ |
| Nothing is concealed in Full mode | ✅ |

Progress is read by opening the setup panel, because ADR-017 keeps the learning bar inside it while
playing.

### Playing-screen space run

Measured at a 420×780 phone viewport with the metronome on and learning mode active — the worst
case for header height. 12 checks, all passing:

| Check | Result |
|-------|--------|
| **Setup collapses when playback starts — header 475px → 69px** | ✅ |
| The header leaves 91% of the screen to the song | ✅ |
| **Fully visible chart rows rise from 0 (before the fix) to 7** | ✅ |
| Play/Pause and Restart stay reachable while collapsed | ✅ |
| The active row sits clear of the sticky header | ✅ |
| The disclosure is compact, reading just "Setup" | ✅ |
| Setup reopens on demand mid-play, and closes again | ✅ |
| Pausing does *not* spring the setup back open | ✅ |
| The disclosure is still available after pausing | ✅ |

Caret and persistence behaviour is verified with the caret placed deterministically
(`Control+Home`, `End`); clicking into the middle of the text area naturally puts it elsewhere.

The driver scripts are not committed: they target a running preview server and are verification
tools rather than part of the suite. Re-create them from this table if the run needs repeating.
