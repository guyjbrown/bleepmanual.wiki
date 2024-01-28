### Using different synths

In Bleep, a **synth** is a program that makes a particular kind of sound (like a [synthesizer](https://en.wikipedia.org/wiki/Synthesizer)). There are a few to choose from, and they have parameters that can you change to get even more different sounds. Try this:

```
use_synth("voxhumana")
play(C5)
sleep(2)
use_synth("funkybass")
play(C3)
```
Notice that we have introduced a new command here called ``use_synth``, in which you specify the name of a synth in quotes. This synth will then be used to make sounds with the ``play`` command until we select a different synth. 

🚀 Now experiment! There is a list of available synths [here](list-of-synths). Select different ones and see how they sound.

### Setting parameters

If you look at the synth documentation you'll see that each one has a number of different parameters. Quite a few synths have a **filter** which removes certain frequencies to make the sound more dull or bright. We typically set the value of the filter using a ``cutoff`` parameter like this:

```
use_synth("rolandtb")
play(D3,{cutoff=800})
sleep(2)
play(D3,{cutoff=2000})
```
Notice that the second note is brighter than the first. The cutoff parameter is a frequency value in Hz. In the first note, only frequencies below 800 Hz are passed by the filter. In the second note, frequencies up to 2000 Hz are passed so the note sounds brighter.

You can set more than one parameter at a time. For example, a filter also has a **resonance** parameter. If the resonance is a high value, frequencies close to the cutoff frequency are boosted and you get a squelchy sound which is typical of acid bass lines. Try this:

```
use_synth("rolandtb")
play(D3,{cutoff=800, resonance=0})
sleep(2)
play(D3,{cutoff=800, resonance=0.8})
```

🚀 Now experiment! Select a synth and look up the parameters for it. Write some code that plays a few notes, varying the parameters to get different sounds.

### Playing notes with different durations

So far all the notes we have played have had the same duration. By default this is set to 1 beat, but you'll often want shorter or longer notes. We can change this by setting the value of the ``duration`` parameter:

```
use_synth("rolandtb")
play(D3,{duration=0.75)
sleep(1)
play(D3,{duration=0.2})
sleep(0.25)
play(D3,{duration=0.2})
sleep(0.25)
```

