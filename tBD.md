# Notes for tBD

## Examples

* [beton_brut](https://bleep.sheffield.ac.uk/artist/beton_brut)
* [circle_ov_daath](https://bleep.sheffield.ac.uk/artist/circle_ov_daath)
* [lets_all_make_brutalism](https://bleep.sheffield.ac.uk/artist/lets_all_make_brutalism)

There is also a file which demos the overdrive, distortion and compressor effects (not properly documented yet):

* [distortion_demo](https://bleep.sheffield.ac.uk/artist/distortion_demo)

## Sub-bass synth

This has been implemented for you. See the instructions [here](subbass).

## Euclidean rhythms

The function `euclidean` makes a string of the form "x-x-" which can be used with the `drum_pattern` function. It takes three parameters, in order:
* the number of hits (x's) in the sequence
* the number of steps in the sequence
* the phase offset (where step on which the sequence starts)

For example try putting the following two code snippets into different boxes and pressing cue on each one; you should get a 2-against-3 rhythm going. 

```
use_bpm(125)
seq = euclidean(4, 16, 0)
for i = 1, 4 do
  drum_pattern(seq, {
    x="hat_gnu",
    duration=0.25})
end
```

```
use_bpm(125)
seq = euclidean(6, 16, 0)
for i = 1, 4 do
  drum_pattern(seq, {
    x="hat_snap",
    duration=0.25})
end
```

# Using your own samples

At the moment there is no ability to upload your own samples. We will set up a google drive - ping us when you put something there and we will transfer it to the server for you.

# saving your work

Currently there isn't the ability to save files - that will come shortly. As a workaround you can copy-and-paste from the bleep interface into a text editor. At the moment, reloading the web site causes your work to be lost.

