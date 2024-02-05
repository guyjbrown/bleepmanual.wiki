![electronic music in India](https://github.com/guyjbrown/bleepmanual/blob/main/bleep-india.jpg)

Most software for music is embedded in the Western musical tradition. However, Bleep is built on top of Lua and can be extended in a flexible way. We have taken this approach so that we can write domain-specific languages for Bleep that meet the requirements of different musical cultures, genres or the working methods of specific musicians. 

We're planning to trial Bleep in some Indian schools and are very interested in collaborating with Indian musicians to adapt the language to reflect Indian musical theory and tradition. 

### Indian scales

Bleep already supports a wide range of scales. You use the ``scale`` command to make a data structure (ring) containing a scale, given a root note and a number of octaves. At the moment there is some limited support for Indian scales. For example:

```
notes = scale("raga_bhairav",C4,2)
use_synth("fmbell")
play_pattern(notes,{duration=0.25})
```

Scales are defined by simple Lua statements and it's easy for us to add more. The definition in Lua is just a table that contains the semitone intervals between each step in the scale (these can be fractional for microtonal scales). For example, the scale used above is defined in Lua as:

```
scale_table["raga_bhairav"] = { 1, 3, 1, 2, 1, 3, 1 }
```
A few other Indian scales are defined in the same way:

| Scale | Intervals |
| -------- | ---------- |
| raga_bhairavi | 1, 2, 2, 2, 1, 2, 2 |
| raga_pahadi |  2, 2, 3, 2, 3 |
| raga_pilu |  2, 1, 1, 1, 2, 1, 1, 1, 1, 1 |
| raga_marwa | 1, 3, 2, 3, 2, 1 |
| raga_yaman |  2, 2, 2, 1, 2, 2, 1 |

We welcome feedback on this approach and contribution of additional ideas, such as how best to incorporate the Aroha (ascending) and Avaroha (descending) motifs of a Raga.

### Samples

Bleep has inherited the tabla samples from Sonic Pi, which are:

tabla_ghe1, tabla_ghe2, tabla_ghe3, tabla_ghe4, tabla_ghe5, tabla_ghe6, tabla_ghe7, tabla_ghe8, tabla_ke1, tabla_ke2, tabla_ke3, tabla_na, tabla_na_o, tabla_na_s, tabla_re, tabla_tas1, tabla_tas2,
tabla_tas3, tabla_te1, tabla_te2, tabla_te_m, tabla_te_ne, tabla_tun1, tabla_tun2, tabla_tun3  

For example:

```
hits = {"tabla_ghe1","tabla_na","tabla_te1","tabla_na_o"}
for i=1,#hits do
   sample(hits[i])
   sleep(0.2)
end
```

We are interested in providing a syllabic (bol) language for specifying tabla patterns. Ideas are welcome. It would also be good to have a broader range of high quality tabla samples with more articulations, slides and so on.

### Experiments with Nitin

Initial experiments with bends:
```
push_fx("reverb_large",{wetLevel=0.2})
use_synth("catholicstyle")
play_pattern({C4,C4,C4,E4},{
    duration={1,0.3,0.3,0.4}, 
    gate={0.8,1,1,1}, 
    bend={C4,C4,E4,D4},
    bend_time={1,1,0.4,0.4}})
```

Timing for drone notes on a tanpura:
```
use_synth("elpiano")
notes = ring({G3,C4,C4,C3})
for i=1,4 do
play_pattern(notes,{duration={1,0.6,0.8,2.3}})
end
```




