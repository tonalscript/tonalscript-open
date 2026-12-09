# TonalScript — open materials

[TonalScript](https://tonalscript.com) is a text language for music: melody, rhythm, harmony, lyrics, chord
charts, guitar TAB and drums, written as plain text and turned into notation and sound by the
[TonalScript editor](https://app.tonalscript.com).

This repository shares three parts of it openly.

| | What it is | License |
| --- | --- | --- |
| [**Tonal Pad**](tonal-pad/) | Your computer keyboard as a MIDI instrument. Play scale degrees and chords by German function theory (T, S, D, Tp, DD) with live Roman numerals, send them to any MIDI port, step-record and save a MIDI file. Switch to the TonalScript drum pad at the top. A mini window works as a controller beside your DAW. [Try it](tonal-pad/index.html). | MIT |
| [**Grammar**](grammar/GRAMMAR.md) | The TonalScript language: notes, rhythm, chords and functions, staves, lyrics, form, drums and TAB. | CC BY 4.0 |
| [**AI prompt**](ai/AI_PROMPT.md) | A prompt that teaches ChatGPT, Claude, Gemini and other assistants to write TonalScript. | MIT |

```tonalscript
# Morning Light
<tempo=84> <4/4> <1=C>
<s> 1 2 3 5 | 6 5 4 3 |
<ly:s> Morn- ing light is | com- ing through the |
<ch:s> [C] | [Am] [F] |
```

Numbers are degrees of the key, so the same text plays in any key; `_` halves a note, `-` adds a beat,
`[C]` is a chord, and `5T` is a C major chord with G on top. The [grammar](grammar/GRAMMAR.md) explains the rest.

## Licenses

- **Tonal Pad** (`tonal-pad/`) and the **AI prompt** (`ai/`): [MIT License](LICENSE).
- **Grammar** (`grammar/`): [Creative Commons Attribution 4.0 International](LICENSE-docs.md).
- **Names**: "TonalScript" and "Tonal Pad" name the TonalScript project. Neither license grants the right to
  use these names or logos for another product. You are welcome to say that your work is *compatible with
  TonalScript*.

The TonalScript editor and its notation, harmony and playback engine are not part of this repository.

## Feedback

Questions, ideas and bug reports are welcome as GitHub issues.
