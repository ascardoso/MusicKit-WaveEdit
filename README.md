# MusicKit WaveEdit

Draw a waveform and hear it as you draw. Change its harmonics and watch the shape follow. When you like it, take it into a MusicKit score.

**[Open it in your browser](https://ascardoso.github.io/MusicKit-WaveEdit/)**. There is nothing to install. To use it offline, download the folder and double-click `index.html`. The other MusicKit programs are listed in [the MusicKit](https://github.com/ascardoso/MusicKit#try-it-in-your-browser).

- **Waveform**: one cycle of the sound. Draw on it. When you let go, the line settles on what can be heard: its first 64 harmonics.
- **Harmonics**: how loud each one is. Drag across the bars, or use the arrow keys. **Decibels** shows quiet ones clearly.
- **Phases**: where in its cycle each harmonic starts. This changes the shape much more than the sound.
- **Second waveform**: **Keep** puts a copy aside. Hold **Hold to compare** (or the C key) to hear it in place of yours. You can also mix the two, multiply them, or filter one by the other.
- **For the MusicKit**: the waveform as a line for a scorefile. You can also paste a `waveTable` line from any scorefile and click **Use this text**.
- **Open score…**: load the waveform from a `.score` file, including the ones **Save test score** makes. If the score has several, choose one from the list. The score itself is not changed.

**Play** holds one steady note, which is best for hearing what each harmonic does. **Play tune** repeats a short tune while you edit, so you can hear the waveform low, high and in a chord, on notes that rise and fade. It is the tune that **Save test score** writes. The space bar plays and stops, and T starts the tune.

To hear what harmonics do, start from **Sine**, press **Play** and drag bars 2 to 8 up. A small change is easy to miss in a wave that already has many harmonics, such as a sawtooth.

## In a score

**Copy** the line into a scorefile, before `BEGIN`, and give its name to a note as its `waveform`. Instruments that use one include `Wave1i` and `Fm1i`.

**Save test score** writes a short score that plays your waveform. Open it in [MusicKit Score Viewer](https://github.com/ascardoso/MusicKit-Score-Viewer) to hear the MusicKit itself play it.

The page makes its own sound in the browser, so it is close to the MusicKit's but not identical.

To shape a sound with filters instead, try [MusicKit ResoLab](https://github.com/ascardoso/MusicKit-ResoLab).

## Credits and licence

The idea comes from WaveEdit, which J. Laroche wrote at UCSD for the NeXT computer and David A. Jaffe updated in 1993. It is in the [MusicKit](https://github.com/leighsmith/MusicKit). This is a new program: it uses none of the original's code.

[MIT licence](LICENSE).
