### Using different synths

In Bleep, a **synth** is a program that makes a particular kind of sound (like a [synthesizer](https://en.wikipedia.org/wiki/Synthesizer)). There are a few to choose from, and they have parameters that can you change to get even more different sounds. Try this:

```
use_synth("voxhumana")
play(C5)
sleep(2)
use_synth("funkybass")
play(C3)
```
Notice that we have introduced a new command called ``use_synth``. We write the name of the synth we want to use in quotes. This synth will then be used to make sounds with the ``play`` command until we select a different synth. 

🚀 Now experiment! There is a list of available synths [here](list-of-synths). Select different ones and see how they sound.