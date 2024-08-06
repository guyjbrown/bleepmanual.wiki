## random noise with drifting filter (```dognoise```)
random noise with drifting filter

Author: Guy J Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```cutoff``` | 10 | 14000 | 500 | filter cutoff |
| ```rate``` | 0 | 10 | 0.1 | LFO rate |
| ```resonance``` | 0 | 20 | 17 | filter resonance |
| ```attack``` | 0 | 5 | 0.1 | attack time |
| ```decay``` | 0 | 5 | 0.1 | decay time |
| ```sustain``` | 0 | 1 | 1 | sustain level |
| ```release``` | 0 | 5 | 0.1 | release time |
| ```volume``` | 0 | 1 | 0.8 | volume |
### WebAudio graph
```mermaid
graph TD;
   lfo_id(["SIN-OSC:lfo"])-->gain_id("VCA:gain");
   gain_id("VCA:gain")-->lowpass_id["LPF:lowpass"];
   noise_id("NOISE:noise")-->lowpass_id["LPF:lowpass"];
   lowpass_id["LPF:lowpass"]-->vca_id("VCA:vca");
   vca_id("VCA:vca")-->audio_id("audio");
   env_id[/"ADSR:env"\]-.->vca_id("VCA:vca");
```
### Examples
