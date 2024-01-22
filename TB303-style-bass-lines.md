Typical base line:

```
use_synth("rolandtb")
tim = 0.125
push_fx("stereo_delay", {wetLevel=0.15,feedback=0.2,leftDelay=2 * tim,rightDelay=4 * tim})
push_fx("reverb_medium")
notes = {C3,Cs3,C3,C3,C3,C3,C4,C4,C3,C3,C3,C3,C3,Ds3,Cs3,C3}
bends = {0,0,0,0,C4,0,0,Cs3,0,C4,0,0,0,0,0,0}
accent = {0.3,0.2,0.2,0.2,0.2,0.2,0.2,0.2,0.2,0.2,0.2,0.2,0.2,0.2,0.3,0.2}
the_cutoff = 0.05
for i = 1, 4 do
  play_pattern(notes, {
    dur=tim,
    gate=0.8,
    level=accent,
    bend=bends,
    bend_time=0.7,
    env_mod=0.3,
    distortion=0.3,
    resonance=0.3,
    cutoff=the_cutoff})
  the_cutoff = the_cutoff + 0.05
end
```