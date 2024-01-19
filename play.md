```
play(note,params)
```
```note``` is a MIDI note number in the range 0 to 127 and can be fractional (in other words, unlike on a piano keyboard you can play pitches "in between the keys").

Constants are defined for MIDI note numbers in the range A0 (21) to G9 (127). Sharps are denoted by s (such as Gs3). There is no notation for flats.

The following are equivalent:

```
play(60)
play(C4)
```
```params``` is an optional list in curly braces, with standard parameters ```level``` (sound level in the range 0-1) and ```duration``` (in beats). Other parameters specific to the current synth can be specified such as ```cutoff``` and ```detune```.

**Examples**

```
use_synth("sawlead")
play(28)
```

```
use_synth("sawlead")
play(G7)
```

```
use_synth("sawlead")
play(Cs4)
```

```
use_synth("sawlead")
play(C4,{duration=0.125})
```

```
use_synth("sawlead")
play(35,{cutoff=650,resonance=2,level=0.6})
```