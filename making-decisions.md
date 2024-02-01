We can make decisions in Bleep using the ``if`` statement. Try this:

```
value = 2
if (value<5) then
   sample("drum_heavy_kick")
end
if (value>3) then
   sample("drum_roll")
end
```

When you copy this into Bleep and run it, you'll hear the kick drum but not the drum roll. If the **condition** after ``if`` evaluates to ``true``, the statements inside the ``if`` block (between ``then`` and ``end``) are executed.