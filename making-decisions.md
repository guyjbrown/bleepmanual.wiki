We can make decisions in Bleep using the ``if`` statement. Try this:

```
value = 2
if (value<5) then
   sample("drum_heavy_kick")
end
sleep(1)
if (value>3) then
   sample("drum_roll")
end
```

When you copy this into Bleep and run it, you'll hear the kick drum but not the drum roll. Why? If the **condition** after ``if`` evaluates to true, the statements inside the ``if`` block (between ``then`` and ``end``) are executed. In the first ``if`` statement, the condition is ``value<5``. This evaluates to true, since ``value`` contains 2 and 2<5. So the kick drum sample is played. Likewise, the condition in the second ``if`` statement evaluates to false, and the statement that plays the drum roll is skipped. 

🚀 Now experiment! Try setting ``value`` to different numbers and see what happens.
