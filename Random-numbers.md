Using random numbers is a great way to generate changing patterns of pitch and rhythm. We can use a function called ``math.random`` to do this. Here is a version of the example from the last tutorial which now uses a random number to decide what to play:

```
if math.random()>0.5 then
    sample("elec_ping")
    sleep(0.25)
    sample("bd_tek")
else
    sample("elec_flip")
    sleep(0.25)
    sample("bd_sone")
end
```

The ``math.random()`` function generates a random number between 0 and 1. So if we test for it being greater than 0.5, it's like flipping a coin. About half the time it will be greater than 0.5, and about half the time it will be less than or equal to 0.5. 

🚀 Run the code above ten times. How many "pings" did you get? How many "flips" did you get?

There is another version of the ``math.random`` function that takes two parameters. If you give it two whole (integer) numbers it will generate a random number between them. Here is a simple example that plays a random sequence of notes:

```
use_bpm(100)
use_synth("pluck")
for i=1,8 do
    pitch = math.random(60,72)
    play(pitch) 
    sleep(0.25)
end
```

🚀 Change the code above to use note names rather than numbers, for example ``math.random(C3,C4)``

Using random numbers gets even more interesting when we make random decisions repeatedly. We did that in the example above by generating a random pitch inside the loop, but we can put an ``if`` statement inside a loop (we say that the ``if`` is **nested** inside a loop). Try this:

```
use_bpm(60)
for i=1,16 do
    if (math.random()<0.7) then
        sample("guit_e_fifths")
        sleep(1)
    else
        sample("guit_em9")
        sleep(0.5)
    end
end
```

In this example, about 70% of the time around the loop we will play the E chord and sleep for 1; and about 30% of the time we will play the Em9 chord and sleep for a shorter time of 0.5.

🚀 Try making a your own music using random decisions and different samples. 

**Next**: [Scales](scales)
