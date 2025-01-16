snare drum synth based on the Roland TR-808, usual pitch is B3
### WebAudio graph
```mermaid
graph TD;
   osc1_id(["SineOperator:osc1"])-->vca_id("Amplifier:vca");
   osc2_id(["SineOperator:osc2"])-->vca_id("Amplifier:vca");
   noise_id("Noise:noise")-->noiseGain_id("Amplifier:noiseGain");
   noiseGain_id("Amplifier:noiseGain")-->highpass_id("HighpassFilter:highpass");
   highpass_id("HighpassFilter:highpass")-->vca_id("Amplifier:vca");
   vca_id("Amplifier:vca")-->output_id("output");
```