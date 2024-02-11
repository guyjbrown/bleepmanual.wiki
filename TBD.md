Drums
```
for k=1,4 do
for i=1,8 do
drum_pattern("B-xx Bxxx B-x- Bx--",{
    duration=0.25,
    level={0.5,0.4},
    B="bd_sone",
    x="bishi_bass_drum"
})
end
end
```
Synth bass
```
use_synth("sweepbass")
push_fx("mono_delay",{delay=0.75,wetLevel=0.3})
push_fx("reverb_large",{wetLevel=0.1})
for k=1,4 do
for i=1,4 do
sleep(0.25)
play(D3,{level=0.4,duration=0.75})
sleep(2)
if (i==4) then
play(F2,{level=0.3,duration=0.6})
else
play(D2,{level=0.05,duration=0.5})
end
sleep(1.75)
end
end
```

```
use_synth("highnoise")
push_fx("auto_pan",{rate=0.1,wetLevel=1,dryLevel=0})
push_fx("reverb_large")
for k=1,8 do
cut = rand_ring(16,6000,12000):sort():reverse()
for i=1,16 do
play(C4, {
    level=0.03,
    volume=0.1,
duration=1, 
cutoff=cut[i]})
sleep(1)
end
end
```

hats
```
push_fx("reverb_small",{wetLevel=0.4})
for i=1,16 do
drum_pattern("xxxxxxxx",{
    duration=0.25,
    x="bishi_closed_hat",
    level={0.7,0.1,0.6,0.6,0.3,0.1,0.3,0.1}})
    end
```
string
```
use_synth("voxhumana")
push_fx("reverb_large",{wetLevel=0.3})
play(D6,{duration=1,release=1,level=0.1,volume=0.2})
```

random atmospherics
```
use_synth("submarine")
push_fx("reverb_massive",{wetLevel=0.3})
notes = ring({G4,D6,D4})
for i=1,8 do
notes = notes:shuffle()
play(notes[1],{duration=1,release=2,attack=0.5,level=0.3,volume=0.5})
sleep(8)
end
```