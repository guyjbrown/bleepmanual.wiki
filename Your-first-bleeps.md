Bleep is a web-based environment for live coding of music. Put another way, you write code and it bleeps.

Bleep is not currently available for general use because we're still writing it. It is being made available for selected testing by a few users and we're running a couple of trials in UK schools. Bleep is changing quickly and the material here might alter as a result. Updates will be posted here regularly, but if something doesn't work it will be because we've just changed it.

To get you started, here is a tutorial that covers the basic commands in Bleep. You can copy and paste the examples into a code box in the Bleep web page. 

### Your first bleep

To make your first sound, type this into a code box and press "cue".
```
play(C4)
```
You'll hear a bell-like sound lasting for one second. C4 is the pitch, corresponding to a note on the piano keyboard (in this case, C in the 4th octave). Note names are C, Cs, D, Ds, E, F, Fs, G, Gs, A, As, B where "s" means "sharp". Notes range from A0 to G9. A0 is so low you will barely hear it. G9 is so high that it will annoy dogs.

Note: there might be a delay between you hitting the "cue" button and hearing the sound. That's not because bleep is really slow, it's because it will wait until the start of a bar before playing the contents of a box. We'll say more about this later. 

If all this stuff about note names confuses you, don't worry. You can just use numbers to represent the notes. They go up from 21 (A0) to 127 (G9). Try this:
```
play(60)
```
You'll hear the same note, since 60 and C4 are the same thing. 

🚀 Now experiment! Try using ``play`` with different numbers or note names.

### Making more than one bleep

Now try this:

```
play(C4)
sleep(1)
play(C5)
```
You will hear two tones. The second one is an octave higher than the first and they are spaced one second apart. This is a sequence of instructions - in other words, a computer program! The computer starts at the top of the list of instructions and works down. So this program says: play a note, then wait a bit, then play another note. 

:rocket: Now experiment! Add more ``play`` and ``sleep`` commands and try to make a nice tune. 

### Playing samples

That's enough bell sounds. Let's make something more exciting, such as a drum loop. We can do this by playing a sample:

```
sample("loop_amen")
```
You can have some fun making the sample play at different speeds, using a parameter called ``rate``. Parameters are values that we can set to change how things happen in the program, and we list them in curly braces. The ``rate`` parameter controls the speed that a sample plays back, so for example if we set it to 2 then it will play twice as fast as usual. Try this:

```
sample("loop_amen", {rate=2})
sleep(2)
sample("loop_amen", {rate=0.5})
```

🚀 Now experiment! Try different rates to get different sounds. Then try some different samples by using different names. You can find a list of all the same names [here](list-of-samples).

**Next**: [Using synths and parameters](using-synths-and-parameters)
