A ring is a circular array. To understand what that means, try this example:
```
notes = ring({C4,D4,E4})
for i=1,8 do
    play(notes[i])
    sleep(0.25)
end
```

You'll hear 8 notes being played which are C4, D4, E4, C4, D4, E4, C4, D4. So a ring is like an array with indexes that wrap around in a circle. If we step forwards through the array and run off the end, we start again at the beginning. Also, if we step backwards through the array and run off the beginning, we start again at the end! This is a pretty wacky, so maybe a diagram will help:
```mermaid
graph LR;
id1((C4))-->id2((D4));
id2((D4))-->id3((E4));
id3((E4))-->id1((C4));
```

### Scales are rings

The scale function in Bleep always returns a ring. Try this:
```
notes = scale("minor_pentatonic",C4,1)
for i=1,24 do
    play(notes[i])
    sleep(0.25)
end
```

### Ring functions

Rings are powerful features of Bleep because we provide lots of  functions that you can use to chop them up, squish them, mix them together, sort them and do all sorts of other amazing stuff. These functions provide some great ways to experiment with melodies and rhythms. 

#### pick

``pick(n)`` randomly selects ``n`` values from the current ring and returns a new ring containing them. This is great for making sequences of notes that conform to a scale:
```
the_scale = scale("harmonic_minor",D3,2)
play_pattern(the_scale:pick(4),{
    duration=0.25})
```

#### clone

``clone(n)`` returns a new ring that contains ``n`` copies of the current ring. This is very handy for making bass lines and other melodies that consist of a repeating sequence of notes.
```
use_synth("rolandtb")
three_notes = ring({D2,Fs3,G3})
play_pattern(three_notes:clone(4),{
    duration=0.25, 
    gate=0.8, 
    env_mod=0.7})
```

#### shuffle

``shuffle()`` return a new ring that contains a random permutation of the current ring; in other words the values get shuffled like a pack of cards. So maybe you want to play all of the notes in a scale but in a random order:
```
use_synth("elpiano")
the_scale = scale("major_pentatonic",E4,1)
play_pattern(the_scale:shuffle(),{
    duration=0.25})
```
🚀 Experiment! Copy this into Bleep and press the Run or Cue button several times - each time, you will get a different random sequence.

#### reverse

``reverse()`` returns a new ring that is a time-reversed version of the current ring. Let's play a scale backwards over two octaves, from the highest note to the lowest one:
```
use_synth("elpiano")
the_scale = scale("major_pentatonic",E4,2)
play_pattern(the_scale:reverse(),{
    duration=0.25})
```

#### stretch
WIERD BUG WITH THIS, CURRENTLY ONLY DOUBLES NOTES.
``stretch(n)`` returns a new ring in which each value in the current one is repeated ``n`` times. We can use this to make a fast repeating bass line, for example:
```
notes = scale("harmonic_minor",D2,1):pick(3)
play_pattern(notes:stretch(8),{
    duration=0.125, gate=0.5}
})
```
Notice that we introduced a new trick there. Since ``scale`` returns a ring, we don't need to store it in an intermediate variable; we can just apply a ring function such as ``pick`` directly. We'll look at this in more detail below. 

#### length
This is a simple one. It returns an integer value which is the length of the ring. Sometimes it's useful to know that, particularly if you are writing your own functions that extend Bleep. 

#### head
``head(n)`` makes a new ring from the first ``n`` elements of the current ring. 

#### tail
``tail(n)`` makes a new ring from the last ``n`` elements of the current ring. 

#### slice
``slice(a,b)`` make a new ring which contains the elements of the current ring with indexes from ``a`` to ``b``. In Bleep, the first index of a ring or an array is 1 (not 0, as it is in many programming languages).

#### concat
``concat(r)`` concatenates (joins) the current ring with the ring ``r``, and returns a new ring.

#### multiply
``multiply(s)`` returns a new ring which contains each value of the current ring multiplied by a scalar value ``s``.

#### add
``add(s)`` returns a new ring which contains each value of the current ring summed with the scalar value ``s``.

#### mirror
``mirror()`` returns a new ring that is a time-reversed (mirrored) version of the current ring.

* `reflect()` - returns a mirror with the duplicate middle element removed
* `sort()` - return a sorted ring
* **NEW!** `alternate(n)` - make alternating intervals by duplicating each value and adding a constant
* **NEW!** `merge(n)` - merge (intercalate) the values of two rings
* **NEW!** `quantize(n)` - quantise values in the ring to nearest n 
* **NEW!** `const_ring(n,v)` - make a Ring of size n with constant value v
* **NEW!** `rand_ring(n,min,max)` - make a Ring of n random values between min and max
* **NEW!** `range_ring(n,min,max)` - make a range of n values between min and max
