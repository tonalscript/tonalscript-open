# TonalScript grammar

TonalScript writes music as plain text: melody, rhythm, harmony, lyrics, chord charts, guitar TAB and drums.
A TonalScript file is readable in any text editor, can be written by hand or by an AI assistant, and opens in
the [TonalScript editor](https://app.tonalscript.com) as notation and sound.

This guide describes **Grammar 1.0** as implemented in TonalScript 0.16 (December 2026). Every complete example
in a `tonalscript` block was checked with the TonalScript engine.

```tonalscript
# Morning Light
### Your name
<tempo=84> <4/4> <1=C>
<m1>
<s> 1 2 3 5 | 6 5 4 3 |
<ly:s> Morn- ing light is | com- ing through the |
<ch:s> [C] | [Am] [F] |
```

Contents: [Document](#1-document) · [Pitch](#2-pitch) · [Rhythm](#3-rhythm) · [Chords and harmony](#4-chords-and-harmony) ·
[Staves](#5-staves-and-layers) · [Lyrics, chords and text](#6-lyrics-chord-charts-and-score-text) ·
[Form](#7-form-and-repeats) · [Octave signs](#8-octave-signs) · [Expression](#9-articulation-and-expression) ·
[Drums](#10-drums-and-percussion) · [Guitar TAB](#11-guitar-tab) · [Options](#12-document-options) ·
[Displayed forms](#13-typed-and-displayed-forms) · [Retired spellings](#14-retired-spellings)

## 1. Document

A document is a sequence of lines. Tags are written in angle brackets: `<tempo=84>`, `<s>`, `<ly>`.

| Line | Meaning |
| --- | --- |
| `# Title` | Title. `## Subtitle` and `### Composer` work the same way. The first line of each level counts. |
| `<tempo=84> <4/4> <1=C>` | Settings: quarter-note tempo, meter and key. |
| `<m1>` | Starts measure 1 and a new score system. `<m2>`, `<m3>` … start later measures. |
| `<s> 1 2 3 5 \|` | A music line: a staff tag, then notes. |
| any other line | Plain text. It never plays and does not appear in the score. |

A plain-text line directly under a music line, with no blank line between, continues that music line.
Leave a blank line before a paragraph of notes.

### Settings

- **Tempo** `<tempo=84>`: quarter notes per minute, 30–240.
- **Meter** `<3/4>`, `<6/8>`: numerator 1–16, denominator 2, 4, 8 or 16.
- **Key** `<1=C>`, `<1=F#>`, `<1=Bb>`; minor keys end in `m`: `<1=Am>`, `<1=C#m>`.

A setting placed after a measure tag changes from that measure on, for all staves:
`<m5><tempo=90><3/4><1=G>`.

### Pickup

`<m0>` is a pickup bar with its actual length. `<m1>` follows it.

```tonalscript
<tempo=96> <3/4> <1=G>
<m0>
<1> 5 |
<m1>
<1> 1 2 3 | 5-- |
```

## 2. Pitch

### Numbers: degrees of the key

`1`–`7` are the degrees of the major scale on the key's root, `0` is a rest. In C, `1` is C4 (middle C).

| Write | Meaning |
| --- | --- |
| `1 2 3 4 5 6 7` | In C: C D E F G A B |
| `19` / `18` | One octave up / down. `199` is two octaves up. Opposite marks cancel: `198` = `1`. |
| `4#` / `7b` | A semitone up / down. `##` and `bb` are allowed. |
| `0` | Rest |

The same number means the same pitch wherever it appears: in a melody, as the top note of a chord or as its bass.

**Minor keys are literal.** Numbers stay degrees of the parallel major, so the natural minor scale is written
`1 2 3b 4 5 6b 7b`. In A minor a bare `3` is C♯ and `3b` is C. Nothing is lowered automatically.

```tonalscript
<4/4> <1=Am>
<1> 1 2 3b 4 | 5 6b 7b 19 |
```

### Letters: note names

The editor can show and edit the same music with note names instead of numbers (**cde** view). Letters are
`c d e f g a h`; `h` is B and `hb` is B♭, as in German and much of Europe. Bare letters follow the key signature:
in A major, `a h c d e f g` is A B C♯ D E F♯ G♯. Write `♮` for a natural, `#` and `b` for an absolute sharp or
flat. Octave marks `9`/`8` and every rhythm mark work as with numbers.

Numbers are the stored form of a TonalScript file; the editor translates between the two views and switching
never changes the music. Choose whichever you read more easily.

## 3. Rhythm

An unmarked note is a quarter note. Marks follow the pitch.

| Write | Meaning |
| --- | --- |
| `1` | Quarter note |
| `1_` `1__` `1___` | Eighth, sixteenth, 32nd. Each `_` halves the value. |
| `1'` | Dotted: `1'` is a dotted quarter, `1_'` a dotted eighth. |
| `1-` `1--` `1---` | Each `-` adds a quarter: half, dotted half, whole. |
| `1_ 1_~` | Tie: `~` marks the receiving note, which repeats the pitch. |
| `(1_2_3_)` | Triplet: three equal notes in the time of two. |
| `0` `0_` `0-` | Rests take the same marks. |
| `\|` | Barline. `\|\|` is a double bar. |

Short notes written together share a beam: `1_2_3_4_`. A space starts a new beam group: `1_2_ 3_4_`.

```tonalscript
<4/4> <1=C>
<1> 1 1_ 1_ 1__1__1_ 1 | 1' 1_ 1- | (1_2_3_) 3_ 3_~ 1- |
```

## 4. Chords and harmony

### Notes together

Notes inside brackets sound together, written top to bottom or in any order: `[531]` is G E C in C.
The bracket takes rhythm marks after it: `[531]-` is a half note.

### Chord symbols in a staff

An uppercase letter after `[` is a sounding chord symbol: `[C] [Dm7] [G7] [Cmaj7] [F#m] [Bbmaj7] [C/E]`.
Use international roots (B is B natural, Bb is B♭). Lowercase letters in brackets are literal notes (`[gec]`).

```tonalscript
<4/4> <1=C>
<1> [Dm7] [G7] [Cmaj7]- |
```

### Harmonic functions

A function names a chord by its role in the key. Uppercase is major, lowercase minor.

| Write | In C major |
| --- | --- |
| `T` `S` `D` | Tonic C, subdominant F, dominant G (major) |
| `t` `s` `d` | C minor, F minor, G minor |
| `DD` / `SS` | Dominant of the dominant (D major) / subdominant of the subdominant (B♭ major) |
| `Tp` `Sp` `Dp` | Relative minor chords: A minor, D minor, E minor |
| `TP` | A major |
| `Tg` `Dg` | Counter-relative chords: E minor, B minor |
| `N` / `n` | A semitone up: D♭ major / D♭ minor |
| `Dv` | Diminished: B D F |
| `Dvv` | Diminished seventh: B D F A♭. `DV` is the same chord. |

How each letter after the first moves the chord:

| Letter | From a major chord | From a minor chord |
| --- | --- | --- |
| `p` / `P` | root down a minor third | root up a minor third |
| `g` / `G` | root up a major third | root down a major third |
| `N` / `n` | root up a semitone | root up a semitone |
| `v` | root up a major third, diminished | same root, diminished |
| `v` after `v` | adds the diminished seventh | |

A capital relation letter gives a major chord, a small one a minor chord. Rules:

- A path has at most three letters, not counting `v`.
- Only `DD` and `SS` repeat a letter. Another `T`, `S` or `D` starts a new chord: `TSD` is three chords, `T S D`.
- Relation letters do not repeat: `Tpp` is not a chord.
- Rhythm comes after the path: `T_` is an eighth-note chord, `T_S_D_` three eighth-note chords.

**Color and sevenths**, written after the path:

| Write | Chord on C |
| --- | --- |
| `T'` / `T"` | Minor seventh C E G B♭ / major seventh C E G B |
| `T~` | Suspended fourth C F G |
| `T9` | Suspended second C D G |
| `T99` | Augmented C E G♯ |
| `T8` / `T88` | Drop 2 / drop 3 voicing |

```tonalscript
<4/4> <1=C>
<1> T Tp S D' | DD D T" T~ |
```

### Soprano–Function–Bass (SFB)

A number before the function is the **top note**; the chord is built below it. A number after the function is the
**bass**. A figure at the end chooses an inversion instead of writing the bass.

| Write | Result in C |
| --- | --- |
| `5T` | C major with G on top: G E C |
| `19T` | C5 on top: C5 G4 E4 |
| `5T1.` | G on top, C4 written in the bass |
| `19T18.` | C5 G4 E4 over C3 |
| `T.` `T,` `T:` `T;` | Bass on the root, third, fifth, seventh |
| `T/` `T\` | Bass on the second, the fourth |

A figure places its bass in the closest register below the chord. A chord has at most four sounding notes.

A top note outside a plain triad completes it: `4T` is a suspended fourth (C F G), `7T` adds the major seventh,
`6T` plays the chord on 6 (A minor, written `6Tp`) and `2T` keeps the third as an added ninth (C E G D).
Explicit marks win: `2T9` is a suspended second.

The harmony lasts as long as the first top note, otherwise the first bass note, otherwise the function's own
rhythm (a quarter by default).

```tonalscript
<4/4> <1=C>
<1> 5T1. 6S1. 5D'78. 19T1. | 19T, 6S. 5D: 19T. |
```

## 5. Staves and layers

| Tag | Staff |
| --- | --- |
| `<1>` `<2>` `<3>` | General staves, treble clef, in number order |
| `<s>` `<a>` `<t>` `<b>` | Soprano, alto, tenor (treble 8vb), bass |
| `<p>` then `<rh>` and `<lh>` | Piano grand staff with right and left hand |
| `<g>` | Guitar staff with TAB |
| `<d>` / `<r>` | Drum kit / one-line percussion |

A number after the letter names another staff of that kind (`<s2>`, `<rh2>`). A dot adds an independent layer
(voice) on the same staff: `<s.2>`, `<rh.2>`. Instrument tags on their own line choose the sound:
`<piano>`, `<guitar>`, `<drum>`, `<vocal>`.

```tonalscript
<tempo=90> <4/4> <1=C>
<piano>
<p>
<rh> 3 5 19 5 | [135]--- |
<rh.2> 1- 1- | 0--- |
<lh> 18 58 18 58 | 18--- |
```

### Continuo layers

A layer can take its bass from another layer: write `bass=` and the layer's name in the layer tag. Each function
written without a top note, bass or figure then stands over the note sounding in that bass layer when it starts,
and that bass note chooses the inversion (root, third, fifth or seventh; any other note keeps root position). The
layer plays three upper voices in close position from F3 upward; the bass layer alone plays the bass.

```tonalscript
<4/4> <1=C>
<p>
<rh> 5 4 3 2 | 3 2 2 1 |
<rh.2 bass=lh> T-- T | S D T- |
<lh> 18 18 18 38 | 48 58 18- |
```

Here the second `T` sits over E3 and becomes `T,`. A `D` over the seventh (F under G) reads V⁴₂. Functions with
written numbers or a figure keep them exactly. Write `bass=` once; later lines may use the plain `<rh.2>`. Smart
voicing (`<voicing=full>`, `<voicing=shell>`) still chooses among the voicings over that bass.

Chord labels follow the same rule everywhere: when another staff's bass is the seventh of a written chord, the
analysis reads the seventh chord.

Each staff keeps its own timeline. Measure tags line staves up: write `<m2>` before the second measure of each
staff, or put a standalone `<m2>` line before the staves of that system.

## 6. Lyrics, chord charts and score text

Data rows follow the staff they belong to. A target after `:` names the staff explicitly.

| Row | Meaning |
| --- | --- |
| `<ly> …` | Lyrics, one syllable per note. `<ly:s>` targets the soprano, `<ly2:s>` is verse 2. |
| `<ch> …` | Chord symbols shown above the staff. Silent. |
| `<fn> …` | Functions shown as Roman numerals below the staff. Silent. |
| `<tx> … </tx>` | Text on the score, on one line. |
| `<pd> …` | Sustain pedal (piano) or let ring (guitar), one mark per note. Silent data. |
| `<tb:g1> …` | Guitar TAB for staff `g1` (section 11). |

**Lyrics.** Separate syllables with spaces and keep the barlines of the music. A trailing hyphen joins a word
(`Morn- ing`), `_` extends the previous syllable over the next note and `*` skips a note.

**Chord charts.** In a bar of chords only, the chords divide the bar evenly: in 4/4, `[C] [G]` puts G on beat 3.
With a hold, rest or rhythm mark in the bar, chords use note rhythm: an unmarked chord is a quarter, each `-`
holds it a quarter longer and `0` is a quarter rest, so `[C] - - [G]` puts G on beat 4. `·` hides a chord on its
beat. A `<ch>` row is a label only; to hear chords, write them in a staff.

**Functions in a chart.** `<fn> T | D' T |` labels I, V⁷, I in C. In a `<fn>` row `D` means the dominant;
in a `<ch>` row `D` is the D major chord.

**Score text.** `<tx> rit. </tx>` on its own line goes on the first measure of the music line above;
`<tx> <m5> a tempo </tx>` names the measure. Inside a music line it marks that beat.

**Pedal.** A `<pd>` row holds one mark per note attack: `P` presses the sustain pedal at that note (written
again while it is down, it changes the pedal), `*` releases it after that note and `-` leaves it as it is.
`|` may separate bars. On a piano both hands share the pedal and it prints as Ped. brackets; on a guitar staff the
same row lets the notes ring. Playback, MIDI export and MIDI out follow it (CC64). It never changes the notes.

```tonalscript
<tempo=84> <4/4> <1=C>
<p>
<m1>
<rh> 1 2 3 4 | 5 6 7 1̇ |
<pd:rh> P - - * | P - P - |
<lh> 1̣ - - - | 5̣ - - - |
```

**Multi-line rows.** A lyric or chord row closed with its own tag and a slash may wrap over several lines and
reads as one row: `<ly:1> …` … `</ly:1>`, `<ch> …` … `</ch>`. Staff tags never close.

```tonalscript
<tempo=100> <4/4> <1=C>
<1> 1 2 3 4 | 5 6 7 19 |
<ly:1> Bright stars
shine on | ev- er bright and | </ly:1>
<ch> [C] - - [G] | [F] [C] |
<tx> <m2> rit. </tx>
```

## 7. Form and repeats

| Write | Meaning |
| --- | --- |
| `\|: … :\|` | Repeat once (two passes) |
| `:\|*3` | Three passes in all (2–16) |
| `\|>` … `:\|` | First ending. The second ending follows the repeat sign; `>\|` closes a longer second ending. |
| `%` | Repeat the previous measure, alone in its bar |
| `\|\|` | Double bar |
| `<m8><d.c. al fine>` | Jumps at a measure: `<segno>`, `<coda>`, `<fine>`, `<to coda>`, `<d.c.>`, `<d.s.>`, `<d.c. al fine>`, `<d.c. al coda>`, `<d.s. al fine>`, `<d.s. al coda>` |
| `<m1> @[A]` | Section A from measure 1. `@[>ABBA]` sets the playing order. |

```tonalscript
<4/4> <1=C>
<1> |: 1 2 3 4 |> 5 4 3 2 :| 1--- ||
```

## 8. Octave signs

`<+8>` plays the following music of that staff an octave higher and draws 8va; `<-8>` an octave lower with 8vb.
`<+0>` returns to the normal register. Signs replace each other and never stack; they have no closing tag.

```tonalscript
<4/4> <1=C>
<1> 1 2 <+8> 1 2 | <+0> 1 2 <-8> 1 2 | <+0> 1--- |
```

## 9. Articulation and expression

A slur encloses two or more notes in single stars. Every other mark is a brace prefix written directly before the
note, chord or function it marks. Prefixes stack: `{mf}{st}1`, `{p}*1_2_ 3*`.

| Write | Meaning |
| --- | --- |
| `*1_2_ 3*` | Slur |
| `{st}` `{te}` `{ac}` `{ma}` `{fe}` | Staccato, tenuto, accent, marcato, fermata |
| `{ppp}` … `{fff}` | Dynamics: `{ppp}` `{pp}` `{p}` `{mp}` `{mf}` `{f}` `{ff}` `{fff}` |
| `{ap}[531]` | Arpeggiated chord |
| `{2}1` `{32}1` | Grace notes before the note |
| `{tr}3` | Trill with the scale's upper neighbour; `{tr#}` / `{trb}` alter it |
| `{mo}` / `{mo/}` | Upper / lower mordent |
| `{tm}` `{tm/}` `{tm//}` | Tremolo in 32nds, eighths, sixteenths |

Accents play louder and staccato notes half as long. `<groove=swing>` or `<groove=inegal>` changes the
performance of eighth notes, not the notation.

```tonalscript
<4/4> <1=C>
<1> {p}*1_2_ 3* {st}5 {ac}5 | {2}1 {tr}3 {ap}[531] {fe}19 |
```

## 10. Drums and percussion

`<d>` is a drum kit, `<r>` a one-line percussion staff. Each instrument is a letter; numbers 1–9 type the same
letters.

| Key | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Letter | `k` | `s` | `x` | `l` | `m` | `h` | `c` | `r` | `o` |
| Sound | kick | snare | closed hi-hat | low tom | mid tom | high tom | crash | ride | open hi-hat |

Uppercase adds an accent (`S`). `[kx]` hits together, `(k_s_x_)` is a triplet, `{s}s` a grace hit,
`{tm}s` a roll and `0` a rest. On `<r>`, `t` is a tambourine. `<ly:d>` writes sticking such as `R L R L`.
Other strikes: `sb` ghost snare, `s#` cross-stick, `k̶` acoustic bass drum, `x̶` pedal hi-hat and `r̸`
ride bell.

```tonalscript
<tempo=100> <4/4>
<drum>
<d> [kx]_ x_ [sx]_ x_ [kx]_ x_ [Sx]_ x_ | k s k s | k k s 0 |
```

## 11. Guitar TAB

A TAB row holds exact strings and frets. A shape in braces lists the strings from the lowest (string 6) to the
highest (string 1); `-` leaves a string silent, `x` is a muted attack. Frets 0–11 are `0123456789AB`; a dot above
adds 12. The duration follows the braces.

```tonalscript
<tempo=80> <4/4> <1=C>
<guitar>
<tb:g1> {-32010}--- | {3x0003}--- |
```

`<tuning=E2 A2 D3 G3 B3 E4>` and `<capo=2>` set the instrument before the TAB. In the cde view the same frets
are written with letters (`{-dcaba}`). The complete TAB grammar, including lutes and paired courses, is in the
editor's TAB reference.

## 12. Document options

| Tag | Effect |
| --- | --- |
| `<voicing=full>` | Smart voicing: functions choose smooth voice leading across a phrase. Written top and bass notes stay fixed. |
| `<voicing=off>` | Default: every function uses its close voicing under its top note. |
| `<fifth=omit>` `<doubling=allow>` | Smart voicing preferences |
| `<temperament=just>` | Playback tuning: `equal` (default), `just`, `pythagorean`, `meantone`, `meantone8`, `vallotti` |
| `<concert-pitch=415>` | A4 in Hz, 380–480 (default 440) |

## 13. Typed and displayed forms

The editor shows some marks as combining symbols. Both spellings mean the same thing, and files can use either.

| Typed | Displayed |
| --- | --- |
| `19` / `18` | `1̇` / `1̣` |
| `4#` / `7b` | `4̸` / `7̶` |
| `1_` / `1__` | `1̲` / `1̳` |
| `Dv` | `D̸` |
| `T9` / `T99` | `Ṫ` / `T̈` |
| `T8` / `T88` | `Ṭ` / `T̤` |
| `T~` | `T̃` |

An accidental is stored as one combining stroke in the accidental position, whatever order it was typed in:
`4#9`, `49#` and `4̇#` all become `4̸̇`; `3b9` becomes `3̶̇`. To search a saved file for sharps or flats, search
for the stroke (U+0338 sharp, U+0336 flat).

## 14. Retired spellings

These older forms are not grammar. The editor converts them once when an old file opens; do not write them.

| Old | Current |
| --- | --- |
| `<title="…">`, `<composer="…">` | `# Title`, `### Composer` |
| `<tab> … </tab>` | `<tb:g1> …` |
| `<C:s1>`, `<L>`, `<s1-ly>` | `<ch:s1>`, `<ly>`, `<ly:s1>` |
| `</+8>`, `</-8>` | `<+0>` |
| `**…**`, `***…***` | `{ac}`, `{st}` |
| `:\|x3` | `:\|*3` |
| `#` comment lines | plain text lines |

---

TonalScript grammar © 2026 the TonalScript project. This document is licensed under
[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
You may share and adapt it, also commercially, with attribution. The names "TonalScript" and "Tonal Pad" are not
licensed by it.
