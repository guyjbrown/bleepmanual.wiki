### Counting with loops

Very often, we want to repeat part of a Bleep program a number of times; for example to play a repeating sequence of notes or drum sounds rather than just one. We can do that using a **loop**. Try this:

```
use_synth("rolandtb")
for i=1,4 do
play(C4,{duration=0.2})
sleep(0.25)
end
```
