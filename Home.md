
## K-AIKO file format
`.k-aiko` (or `.kaiko`/`.ka`) is a human-readable file format for K-AIKO.  It is designed as a sub-langauge of python, so it is easier to hack and produces more flexible beatmaps.  One can also designs your own notes just by a little coding.  Even without touching program things, you can already produces amazing beatmaps using default properties.
K-AIKO file format provides three kinds of mode for different customizabilities: Stardard mode `K-AIKO-std` only contains default properties.  Extended mode `K-AIKO-ext` can use installed custom notes.  Hack mode `K-AIKO-hack` doesn't have any restriction; it is just a python script.  The benfit of the extended mode is it can be edited by beatmap editor, but notice that it is very dangerous to run untrusted programs, and it is as dangerous as the hack mode.
K-AIKO beatmap is composed of multiple note charts, and each note chart can be represented as an ABC-liked musical notation.  The note chart format is designed for both program and human, so one can use the beatmap editor to compose your notes, or just use a text editor to arrange them.

### beatmap
The main structure of K-AIKO file format are composed by four parts: header, metadata, declarations and charts.

- **header**

  K-AIKO file format should start with header: `#K-AIKO-<mode>-<version>`, where `<mode>` can be `std`, `ext`, `hack` standing for three modes, and `<version>` has the form `<major>.<minor>.<patch>` indicate the version of file format.

- **metadata**

  The metadata of beatmap are written as the form: `beatmap.<field> = <value>`.  The field setting can be ignored but should be written in order, and the value should be written in specific form.  
  Field `info` is a multiline-string, which describes the information of this beatmap.  
  Field `audio` is a singleline-string, which is the relative path of the audio file.  
  Field `volume` is a floating number, which is the volume (in dB) of the audio.  
  Fields `offset` and `tempo` are floating numbers, which define the timing points of this beatmap.  Notice that timing points are not necessarily linear⁽ᴺᴼᵀ ᴵᴹᴾᴸᴱᴹᴱᴺᵀᴱᴰ⁾; some song have variation of beats, and all notes should follow the beat, not the absolute time.

- **declarations**⁽ᴺᴼᵀ ᴵᴹᴾᴸᴱᴹᴱᴺᵀᴱᴰ⁾

  In the extended mode, one can use custom notes by declarations.  It should be written as the form: `beatmap['<symbol>'] = <custom note>`.  The custom notes can be imported by `import <mod>` below the header.

- **charts**

  One beatmap can have multiple note charts, and each note chart should be written as
  ```
  beatmap += r'''
  ......
  ......
  ......
  '''
  ```
  In the triple quotes, K-AIKO file format uses ABC-liked notation to represent a note chart.  It is harder to parse, but also more readable, expressive and processable.  Note chart will produce a sequence of targets according to the notes.  One can use different note charts to create multi-track play experience in one scrolling bar.

### chart
note chart in K-AIKO file format look like
```
(beat=0, length=1, meter=4)
x x o x | x x [x x] o |
# clap
x x [x x] x | [x x x x] [_ x] x |
# others
%(2) ~ ~ ~ | < < < < | < < < < | @(2) ~ ~ ~ |
```
Each token (except bars) represents a note with fixed length `length`, and bars separate beats into specific segments with length `meter`.

- **chart parameters**

  The first parentheses-enclosed arguments are NoteChart parameters, which effect the default arrangement of notes.  `beat` (default is `0`) determines the starting time of this note chart; `length` (default is `1`) defines the default note `length`; `meter` (default is `4`) is the length of measure, and the flag `hide` (default is `False`) turns off/on this chart while playing, which is just for testing.

- **comment**: `# ...`

  Same as python, the text after the sharp symbol `#` will be ignored, but it cannot contain substring `'''` here (it will break out the quotes in the K-AIKO file format).

- **token**

  The note is the word without characters `' \b\t\n\r\f\v()[]{}\'"\\#|~'`, adjacent notes should be separated by whitespace.  
  Bar `|` and tilde `~` are special notation of chart.  
  Parentheses `(...)` represent arguments of previous token, the format are same as python, and the valid values are None, boolean value, decimal integer, fraction, floating number, single-quoted string.  The format should be strict, just like the form printed by repr function.  
  Bracket `[...]` and `{...}` are special pattern of notes.

Different from ABC notation, there are only 6 types of notations in `K-AIKO-std`:

- **note**: `x`

  Note represents a target during playing.  The sequence of notes will be arranged at regular intervals of `beat`s and default `length`: they indicate the time and duration considered for hitting the object while playing.  The notes can be further configured by parentheses-enclosed arguments.  
  There are 6 default notes: rest `_`, soft `x`, loud `o`, incr `<`, roll `%`, spin `@`.  All notes, including custom notes, should have common property `beat`, and some notes (roll and spin) have property `length`.  Notes may be related to the context of note chart (for example, incr notes should play louder and louder).  The rest note `_` is a special note, which is actually not a note; it doesn't produce target.  
  The starting `beat` and default `length` can be set by chart parameters.  You should not set properties `beat` and `length` by hand, they are set automatically by correct arrangement.

- **script**

  Script is an action during playing.  They are usually served as performances of beatmap and are unrelated to your score.  
  There are 5 default scripts: `TEXT`, `CONTEXT`, `SHIFT`, `FLIP`, `GIGGLE`.  
  `TEXT` can be used by single-quoted string `'...'`, which shows a text pass through the scrolling bar.  
  `CONTEXT` can also be used by `{(...)}`, which can globally change behaviors of notes, such as `speed`, `volume`, etc..  

- **lengthen**: `~`

  As the name, it lengthen the previous note by value `length`.  If the previous note has no property `length`, it works just like the rest note.

- **measure**: `|`

  Just like ABC notation, it separates the beats as segments of given length (defined by chart parameter `meter`).  However it is not necessary to put the bar every time; it's just an assertion of time segments.  It has no effect on the beatmap, so you can remove them without changing gameplay.

- **division**: `[...]`

  It halves the default `length` inside the bracket.  The nested bracket further halves the `length`.  the `length` of rest note `_` and lengthen symbol `~` are also halved.  One can make triplet or others divisions by giving argument `divisor` like `[(3) ... ]` or `[(divisor=3) ... ]`.

- **instant**: `{...}`

  In the curvy brace, all notes will be playing in the current `beat` simultaneously with zero `length`, or you can set the properties `beat`, `length` by hand.  Notice that you should not set `beat` less then the previous note or larger than the next note; every notes should be arranged chronologically.
