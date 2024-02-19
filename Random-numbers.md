Using random numbers is a great way to generate music. Here is a simple example that plays a random sequence of notes:

```
use_synth("pluck")
for i=1,8 do
    pitch = math.random(C3,C4)
    play(pitch) 
    sleep(0.25)
end
```

Using an ``if`` statement to make a decision based on a random number is a powerful way of generating music. Also, we can put an ``if`` statement inside a loop to do this repeatedly (we say that the ``if`` is nested inside a loop). Try this:

```
for i=1,16 do
    if (math.random()<0.8) then
        sample("guit_e_fifths")
        sleep(1)
    else
        sample("guit_em9")
        sleep(0.5)
    end
end
```
