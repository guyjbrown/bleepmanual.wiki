Using random numbers is a great way to generate music. Here is a simple example that plays a random sequence of notes:

```
use_synth("pluck")
for i=1,8 do
    pitch = math.random(C3,C4)
    play(pitch) 
    sleep(0.25)
end
```