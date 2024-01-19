```
play(note,params)
```
```note``` is a MIDI note number in the range 0 to 127 and can be fractional (in other words, unlike on a piano keyboard you can play pitches "in between the keys").

Constants are defined for MIDI note numbers in the range A0 (21) to G9 (127). Sharps are denoted by s (such as Gs3), there is no notation for flats.

The following are equivalent:

```
play(60)
play(C4)
```
```params``` is an optional list with standard parameters ```level``` (sound level in the range 0-1) and ```duration``` (in beats). Other parameters specific to the current synth can be specified such as ```cutoff``` and ```detune```.

**Examples**

```
play(28)
play(G7)
play(Cs4)
play(C4,{duration=0.125})
play(35,{cutoff=650,resonance=2,level=0.6})
```