### WebAudio graph
```mermaid
graph TD;
   highpass_id("highpass : HighpassFilter")-->lowpass_id("lowpass : LowpassFilter");
   lowpass_id("lowpass : LowpassFilter")-->vca_id("vca : Amplifier");
   vca_id("vca : Amplifier")-->output_id("output");
   osc1_id(["osc1 : SawtoothOscillator"])-->gain1_id("gain1 : Amplifier");
   gain1_id("gain1 : Amplifier")-->highpass_id("highpass : HighpassFilter");
   osc2_id(["osc2 : SawtoothOscillator"])-->gain2_id("gain2 : Amplifier");
   gain2_id("gain2 : Amplifier")-->highpass_id("highpass : HighpassFilter");
   osc3_id(["osc3 : SawtoothOscillator"])-->gain3_id("gain3 : Amplifier");
   gain3_id("gain3 : Amplifier")-->highpass_id("highpass : HighpassFilter");
```
