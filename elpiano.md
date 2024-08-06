## Electric Piano (```elpiano```)
Electronic piano roughly on the Juno-106 patch Electric Piano II, add tremolo effect

Author: Guy Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```timbre``` | 0 | 1 | 0.5 | changes the timbre |
| ```attack``` | 0 | 5 | 0 | attack time |
| ```decay``` | 0 | 5 | 0.2 | decay time |
| ```sustain``` | 0 | 1 | 0 | sustain level |
| ```release``` | 0 | 5 | 0.2 | release time |
| ```volume``` | 0 | 1 | 0.5 | overall volume |
### WebAudio graph
```mermaid
graph TD;
   vco_id(["PULSE-OSC:vco"])-->mix_id("VCA:mix");
   mix_id("VCA:mix")-->hpf_id["HPF:hpf"];
   hpf_id["HPF:hpf"]-->lpf_id["LPF:lpf"];
   lpf_id["LPF:lpf"]-->vca_id("VCA:vca");
   mod_id(["SIN-OSC:mod"])-->gain_id("VCA:gain");
   gain_id("VCA:gain")-->carrier_id(["SIN-OSC:carrier"]);
   carrier_id(["SIN-OSC:carrier"])-->tinkle_id("VCA:tinkle");
   tinkle_id("VCA:tinkle")-->mix_id("VCA:mix");
   vca_id("VCA:vca")-->audio_id("audio");
   env1_id[/"ADSR:env1"\]-.->vca_id("VCA:vca");
   env2_id[/"ADSR:env2"\]-.->lpf_id["LPF:lpf"];
   env3_id[/"ADSR:env3"\]-.->tinkle_id("VCA:tinkle");
```
### Examples
