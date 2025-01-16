square wave bass synth modelled on a patch by The Black Dog
### WebAudio graph
```mermaid
graph TD;
   osc_id(["PulseOscillator:osc"])-->lowpass_id(["LowpassFilter:lowpass"]);
   lowpass_id(["LowpassFilter:lowpass"])-->vca_id(["Amplifier:vca"]);
   vca_id(["Amplifier:vca"])-->output_id("output");
```