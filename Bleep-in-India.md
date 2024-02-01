![electronic music in India](https://github.com/guyjbrown/bleepmanual/blob/main/bleep-india.jpg)

Most software for music is embedded in the Western musical tradition. However, Bleep is built on top of Lua and can be extended in a flexible way. We have taken this approach so that we write domain-specific languages for Bleep that meet the requirements of different musical cultures, genres or the working methods of specific musicians. 

We're planning to trial Bleep in some Indian schools and are very interested in collaborating with Indian musicians to adapt the language to reflect Indian musical theory and tradition. 

### Indian scales

Bleep already supports a wide range of scales which can be microtonal. You use the ``scale`` command to make a data structure (ring) containing a scale, given a root note and a number of octaves. At the moment there is some limited support for Indian scales. For example:

```
notes = scale("raga_bhairav",C4,2)
use_synth("fmbell")
play_pattern(notes,{duration=0.25})
```
Todo - add list of scales and how to define in Lua

