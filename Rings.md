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

Rings are really useful for representing musical scales because the notes in a scale are a repeating cycle. For example, consider the major scale starting on C3 and a variable that refers to the third note in the scale, which is E3. We can get the octave above (E4) by adding 12 to the index, or get the octave below (E2) by subtracting 12 from the index. Neat!
```
notes = ring([C3,D3,E3,F3,G3,A3,B3])
index = 3
play(notes[index])
sleep(1)
play(notes[index+12])
sleep(1)
play(notes[index-12])
```

For this reason, the scale function in Bleep always returns a ring. So the first line of the program above could be written as follows:
```
notes = scale("major",C3,1)
```

### Ring functions

Rings are powerful features of Bleep because we provide lots of  functions that you can use to chop them up, squish them, mix them together, sort them and do all sorts of other amazing stuff. These functions provide some great ways to experiment with melodies and rhythms. 

#### pick

``pick(n)`` randomly selects ``n`` values from an existing ring and returns a new ring containing them. This is great for making sequences of notes that conform to a scale:
```
the_scale = scale("harmonic_minor",D3,2)
play_pattern(the_scale:pick(4),{
    duration=0.25})
```

#### clone

``clone(n)`` returns a new ring that contains ``n`` copies of the original ring. This is very handy for making bass lines and other melodies that consist of a repeating sequence of notes.
```
three_notes = ring({D4,Fs4,A4})
play_pattern(three_notes:clone(4),{
    duration=0.25})
```

#### shuffle

``shuffle()`` return a new ring that contains a random permutation of the original ring; in other words the values get shuffled like a pack of cards. So maybe you want to play all five notes in the E pentatonic scale but in a random order:
```
the_scale = scale("pentatonic",E4,1)
play_pattern(the_scale:shuffle(),{
    duration=0.25}
})
```

#### reverse

``reverse()`` returns a new ring that is a time-reversed version of the original ring. Let's play an F major scale backwards, from the highest note to the lowest one:
```
the_scale = scale("pentatonic",E4,1)
play_pattern(the_scale:reverse(),{
    duration=0.25}
})
```

#### stretch

``stretch(n)`` returns a new ring in which each value in the original one is repeated ``n`` times. We can use this to make a fast repeating bass line, for example:
```
notes = scale("harmonic_minor",D2,1):pick(3)
play_pattern(notes:stretch(8),{
    duration=0.125, gate=0.5}
})
```
Noticed that we introduced a new trick there. Since ``scale`` returns a ring, we don't need to store it in an intermediate variable; we can just apply a ring function such as ``pick`` directly. We'll look at this in more detail below. 

#### length

This is a simple one. It returns an integer value which is the length of the ring. Sometimes it's useful to know that, particularly if you are writing your own functions that extend Bleep. 

* `head(n)` - makes a new ring from the first n elements
* `tail(n)` - makes a new ring from the last n elements
* `slice(a,b)` - returns a new ring sliced from a to b (first element is zero)
* `concat(r)` - concatenates the current ring with r, returns a new ring
* `multiply(s)` - returns a new ring, each element multiplied by s
* `add(s)` - return a new ring, each element summed with s
* `mirror()` - returns a mirror of the ring
* `reflect()` - returns a mirror with the duplicate middle element removed
* `sort()` - return a sorted ring
* **NEW!** `alternate(n)` - make alternating intervals by duplicating each value and adding a constant
* **NEW!** `merge(n)` - merge (intercalate) the values of two rings
* **NEW!** `quantize(n)` - quantise values in the ring to nearest n 
* **NEW!** `const_ring(n,v)` - make a Ring of size n with constant value v
* **NEW!** `rand_ring(n,min,max)` - make a Ring of n random values between min and max
* **NEW!** `range_ring(n,min,max)` - make a range of n values between min and max
