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
push_fx("mono_delay",{delay=0.75,wetLevel=0.4})
push_fx("reverb_large",{wetLevel=0.1})
for k=1,4 do
for i=1,3 do
sleep(0.25)
play(D3,{level=0.4,duration=0.75})
sleep(2)
play(D2,{level=0.05,duration=0.5})
sleep(1.75)
end
sleep(0.25)
play(D3,{level=0.4,duration=0.75})
sleep(2)
play(F2,{level=0.3,duration=0.6})
sleep(1.75)
end
```

