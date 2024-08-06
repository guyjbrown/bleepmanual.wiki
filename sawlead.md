## Classic saw lead (```sawlead```)
Simple saw lead with two detuned oscillators

Author: Guy Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```cutoff``` | 50 | 8000 | 7000 | filter cutoff |
| ```detune``` | 0 | 10 | 4 | amount of oscillator detune |
| ```filter_mod``` | 0 | 1 | 0.5 | amount of filter envelope modulation |
| ```filter_attack``` | 0 | 1 | 0.1 | length of filter envelope attack |
| ```filter_decay``` | 0 | 2 | 0.8 | length of filter envelope decay |
| ```attack``` | 0 | 5 | 0.01 | attack time |
| ```decay``` | 0 | 5 | 0.2 | decay time |
| ```sustain``` | 0 | 1 | 0.7 | sustain level |
| ```release``` | 0 | 5 | 0.01 | release time |
| ```volume``` | 0 | 1 | 0.8 | overall volume |
### WebAudio graph
```mermaid
graph TD;
   saw1_id(["SAW-OSC:saw1"])-->mix_id("VCA:mix");
   saw2_id(["SAW-OSC:saw2"])-->mix_id("VCA:mix");
   mix_id("VCA:mix")-->lowpass_id["LPF:lowpass"];
   lowpass_id["LPF:lowpass"]-->vca_id("VCA:vca");
   vca_id("VCA:vca")-->audio_id("audio");
   filterenv_id[/"ADSR:filterenv"\]-.->lowpass_id["LPF:lowpass"];
   ampenv_id[/"ADSR:ampenv"\]-.->vca_id("VCA:vca");
```
### Examples
