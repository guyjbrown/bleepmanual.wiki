```
use_synth("rolandtb")
notes = {C3,Cs3,C3,C3,C3,C3,C4,C4,C3,C3,C3,C3,C3,Ds3,Cs3,C3}
bends = {0,0,0,0,C4,0,0,Cs3,0,C4,0,0,0,0,0,0}
accent = {0.3,0.2,0.2,0.2,0.2,0.2,0.2,0.2,0.2,0.2,0.2,0.2,0.2,0.2,0.3,0.2}
the_cutoff = 0.15
for i = 1, 4 do
  play_pattern(notes, {
    dur=0.125,
    gate=0.8,
    level=accent,
    bend=bends,
    bend_time=0.5,
    resonance=0.2,
    cutoff=the_cutoff})
  the_cutoff = the_cutoff + 0.1
end
```