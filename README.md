# Techno Function Synth

Browser techno synth. Every sound is a formula, generated in code with the Web Audio API. No samples, no build step, no dependencies. One file: `index.html`.

## Run

Open `index.html` in a browser, or serve the folder:

    npx serve .

## Use

- Top left: play, then the two styles (150 and slipping). The other ten styles are still in the file; add a name to `KEEP` to show one.
- Each row of the graph is one sound. Left of the row: an icon and a dot. Click the icon to see that sound's knobs, click the dot to switch the sound on or off.
- Click a row to add a hit, click a hit to remove it, drag across to paint. On the acid row, higher up is a higher note; drag a note to move it, shift-click for louder, alt-click to slide. Drum hits drag sideways too.
- Knobs: drag up or right to turn up (shift for small steps), scroll, or arrow keys. Double-click goes back to the starting value. Hover for what the knob does.
- Under the knobs, one click each: `tune` (acid row: a synth plus a line of notes) or `beat` (a rhythm for the selected drum or bass row), `synth`, `sound`, and `effect`. An underlined name is the one in use.
- Effects work on the whole mix: `echo`, `space` (reverb), `pump` (the kick ducks everything deeper), `gate` (synth notes chopped into 16ths), `drive`, `muffle` (a lowpass closes over everything; switch it off for the drop).
- The tunes and beats are written for this page in the usual shapes of fast acid and trance techno (3+3+2 leads, minor arpeggios, off-beat stabs, rolling bass that leaves the kick's step empty). None is copied from a song or a MIDI pack.
- Frames (the strip at the top): up to five variations of the beat that play left to right, then start again. A frame is its own pattern, its own set of sounds that are on, and a length. Click a frame to open it, drag it to reorder, drag its right edge to set 1, 2, 4, 8 or 16 bars. `+` adds a copy of the open frame, `×` removes it. The dots on the left switch sounds on or off for the open frame only. `repeat this frame` stops it moving on. Between two different frames of 4 bars or more: a riser and snare roll before the kick returns, a crash on the drop, a crash and boom when the kick leaves, a dropped kick on the last beat otherwise.
- `roll the dice` writes a new random pattern for the selected sound in the open frame.
- Keyboard: space plays and stops. `a s d f g h j k` write the 8 scale notes to the acid row (hold several for a chord), ← → move the step, Backspace clears it.
- Tracks: audio clips you cut yourself, shown as boxes at the bottom. Click a box to play it once, double-click to loop it. `cut & arrange →` opens `editor.html`. A file at `tracks/default.mp3` loads on start, and files named in `tracks/list.json` show up in the editor.
- Tempo and swing are fixed per style. The formula line is hidden (`<div id="formula" hidden>`); remove `hidden` to show it again.

## Code map (all in index.html)

- `DEF`: parameters and ranges per voice · `TIP`: what each knob does · `ICON`: one solid shape per voice · `knob`: the knob control
- `EVERY`: all twelve styles (tempo, swing, root note, mode, colours, sound settings) · `KEEP`: the ones shown · `SCENES`: the result
- `initAudio`: master bus, sidechain duck, delay, reverb, rumble chain, acid voice
- `kick` `bass` `clap` `rim` `hat` `ride` `acid` `polyNote`: one function per voice
- `snare` `roll` `riser` `crash`: fills, placed by `frameBar` on the line between two frames
- `BASE` `FRAMES`: the default beats · `frameUI` and the block after it: the frames strip
- `tick`: lookahead scheduler (25 ms timer in a worker, so background tabs keep time, 100 ms window on the audio clock) with swing
- `draw`: canvas graph and playhead
- `FORM`: formula text per voice

## The maths

- Kick: `y = clip_k(sin 2π∫f dt)·e^(−5t/d)`, where the clip is `3s/(2+|s|)` on an off-centre signal (top clipped harder than the bottom), with the pitch dropping fast from 6× to its base frequency, plus a 12 ms click of highpassed noise. The base frequency is the scene's root note folded into 40-80 Hz (the fifth when the root lands above 62 Hz). The rumble reverb is mono.
- Hats: six square waves at the TR-808 frequencies 205.3, 304.4, 369.6, 522.7, 540 and 800 Hz, bandpassed at the tone and at 3.44 kHz. The squares run all the time, as in the circuit, and each hit opens a gate on them. A closed hat cuts off a ringing open hat. Hats inside a beat play at 0.75, 0.5, 1, 0.5 (scaled by the accent slider). The ride is the same metal in two bands, the crash is the metal plus noise above 4.5 kHz.
- Kick distortion, the open hat / ride / crash metal (three square x saw ring-mod pairs) and the two-stage ride envelope follow the drum models in Mutable Instruments Plaits (Emilie Gillet, MIT).
- Rim: the 808 rimshot, a 480 Hz triangle and a 1750 Hz sine overdriven for 20 ms.
- Clap: four noise bursts at uneven gaps (0, 8, 19, 31 ms) plus a tail. Three layers of the same noise: a wide band at the tone, everything above twice the tone, and a little at 0.45 of the tone.
- Acid: a saw through a 24 dB resonant lowpass, with `c(t) = cutoff + env·e^(−3t/d)`. Accents force a 0.2 s filter decay and stack. Slide is a 60 ms glide, as on a TB-303. The envelope shape follows Open303 (Robin Schmidt, MIT): the cutoff moves in octaves and settles below the knob, an accent adds a second push through a 15 ms smoother, and loudness follows the filter envelope a little. `303 square` is the same voice with a square wave.
- Dice: where acid notes fall follows The Endless Acid Banger (David Whiting, CC BY 4.0).
- Synths (`SYN`, `polyNote`): supersaw uses the JP-8000 detune offsets from Szabo's analysis, the FM bell is Chowning's two-operator recipe, the hoover is the Alpha Juno "What the?" (three octaves of detuned saws gliding up an octave into the note, through chorus), the dub chord is a parallel minor 7th into the dotted-eighth echo, the reese is two saws 50 cents apart over a sine sub, and the organ is four sine drawbars with a key click.
- Notes: `f = 440·2^((n−69)/12)`. Swing delays every second 16th by `(swing − 50%)·2·step`.

`docs/RESEARCH.md` has the research behind the numbers: circuit analyses, genre tables and 50 sources.
