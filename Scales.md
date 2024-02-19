In the last tutorial we generated some random notes between two values. But that doesn't sound very musical. It would be much better if we could constrain the notes to a particular musical scale. 

Bleep actually has support for a lot of different scales. And we mean a lot. They are listed [here](https://github.com/guyjbrown/bleepmanual/wiki/List-of-scales). 

To specify from notes from a scale, we need to give the name of the scale, the root note (i.e. the note we are starting from) and the number of octaves. For example, the harmonic minor scale starting from D3 over two octaves:

```
notes = scale("harmonic_minor",D3,2)
```