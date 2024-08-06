## Choir (```choir```)
An ahhhh choir sound best in C2-C3 range

Author: Guy Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```cutoff``` | 0 | 6000 | 1600 | cutoff of the filter |
| ```vibrato``` | 0 | 5 | 0.85 | amount of vibrato |
| ```attack``` | 0 | 5 | 0.2 | attack time |
| ```decay``` | 0 | 5 | 0.1 | decay time |
| ```sustain``` | 0 | 1 | 1 | sustain level |
| ```release``` | 0 | 5 | 1.2 | release time |
| ```volume``` | 0 | 1 | 0.8 | overall volume |
### WebAudio graph
```mermaid
graph TD;
   lfo_id(["TRI-OSC:lfo"])-->pitchmod_id("VCA:pitchmod");
   pitchmod_id("VCA:pitchmod")-->saw_id(["PULSE-OSC:saw"]);
   saw_id(["PULSE-OSC:saw"])-->f3_id["LPF:f3"];
   f3_id["LPF:f3"]-->mix_id("VCA:mix");
   saw_id(["PULSE-OSC:saw"])-->f2_id["LPF:f2"];
   f2_id["LPF:f2"]-->mix_id("VCA:mix");
   saw_id(["PULSE-OSC:saw"])-->f1_id["LPF:f1"];
   f1_id["LPF:f1"]-->mix_id("VCA:mix");
   mix_id("VCA:mix")-->lowpass_id["LPF:lowpass"];
   lowpass_id["LPF:lowpass"]-->highpass_id["HPF:highpass"];
   highpass_id["HPF:highpass"]-->vca_id("VCA:vca");
   vca_id("VCA:vca")-->audio_id("audio");
   env_id[/"ADSR:env"\]-.->vca_id("VCA:vca");
```
### Examples
