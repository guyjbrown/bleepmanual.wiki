## Square wave bass sound (```dogbass```)
A bass sound using a pulse oscillator, set a bit thinner than a square.

Author: Guy Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```cutoff``` | 100 | 8000 | 700 | Controls the brightness of the sound |
| ```attack``` | 0 | 5 | 0.01 | attack time |
| ```decay``` | 0 | 5 | 0.5 | decay time |
| ```sustain``` | 0 | 1 | 0 | sustain level |
| ```release``` | 0 | 5 | 0.15 | release time |
| ```volume``` | 0 | 1 | 0.8 | Controls the overall volume |
### WebAudio graph
```mermaid
graph TD;
   vco_id(["PULSE-OSC:vco"])-->lowpass_id["LPF:lowpass"];
   lowpass_id["LPF:lowpass"]-->vca_id("VCA:vca");
   vca_id("VCA:vca")-->volume_id("VCA:volume");
   volume_id("VCA:volume")-->audio_id("audio");
   env_id[/"ADSR:env"\]-.->vca_id("VCA:vca");
   filtenv_id[/"ADSR:filtenv"\]-.->lowpass_id["LPF:lowpass"];
```
### Examples
