snare drum synth based on the Roland TR-808, usual pitch is B3
### WebAudio graph
```mermaid
graph TD;
   osc1_id(["osc1 : SineOperator"])-->vca_id("vca : Amplifier");
   osc2_id(["osc2 : SineOperator"])-->vca_id("vca : Amplifier");
   noise_id("noise : Noise")-->noiseGain_id("noiseGain : Amplifier");
   noiseGain_id("noiseGain : Amplifier")-->highpass_id("highpass : HighpassFilter");
   highpass_id("highpass : HighpassFilter")-->vca_id("vca : Amplifier");
   vca_id("vca : Amplifier")-->output_id("output");
```