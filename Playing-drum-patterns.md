In bleep, a drum pattern is a string of beats which make up a drumming rhythm. To play a drum pattern you use the command ``drum_pattern``. For example, try this:  

```
drum_pattern("b--- b--- b--- b---", {
    b ="bishi_bass_drum",
    duration=0.25})    
```

In this drum pattern, the ‘b’ represents the sound of a drum beat and the ‘-’ represents a silent gap within the pattern. Spaces in the pattern string are ignored, so this is an equivalent statement (but harder to read):

```
drum_pattern("b---b---b---b---", {
    b ="bishi_bass_drum",
    duration=0.25})    
```


This will now set each beat as a “bishi_bass_drum” making the whole beat sound completely different than before. 

As well as this, we can start to add more complexity to the sequence by adding multiple drum patterns into the beat for example: 

drum_pattern("B-B-xxx B x--x-B-x", 

{duration=0.25,  

B="bd_fat", 

x="bd_sone"}) 

 

This drum pattern adds multiple beats into the one sequence, making the pattern more complex and interesting to listen to. It uses a duration of 0.25 seconds and the B value has the sample “bd_fat” whilst the x value has the sample “bd_sone”. 

🚀 Now experiment! There is a list of different available samples here. Select different ones and test how they sound. You could even add more beats, gaps or longer/shorter durations!   