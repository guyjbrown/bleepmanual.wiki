Drums
```
for k=1,4 do
for i=1,8 do
drum_pattern("B-xx Bxxx B-x- Bx--",{
    duration=0.25,
    level={0.5,0.4,0.4,0.4},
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
play(D3,{level=0.4,duration=0.75,filter_attack=0.4})
sleep(2)
if (i==4) then
play(F2,{level=0.3,duration=0.6,filter_attack=0.4})
else
play(D2,{level=0.05,duration=0.5,filter_attack=0.4})
end
sleep(1.75)
end
end
```

```
use_synth("highnoise")
for k=1,8 do
cut = rand_ring(16,6000,8000):sort():reverse()
for i=1,16 do
play(C4, {
    level=0.05*math.random(1,5)/5,
duration=0.1, 
cutoff=cut[i]})
sleep(0.25)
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