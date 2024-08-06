## Breton electric piano (```breton```)
Breton electric piano

Author: Guy Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```attack``` | 0 | 5 | 0 | attack time |
| ```decay``` | 0 | 5 | 2 | decay time |
| ```sustain``` | 0 | 1 | 0 | sustain level |
| ```release``` | 0 | 1 | 0.2 | release time |
| ```volume``` | 0 | 1 | 0.7 | overall volume |
### WebAudio graph
```mermaid
graph TD;
   vco_id(["PULSE-OSC:vco"])-->hpf_id["HPF:hpf"];
   hpf_id["HPF:hpf"]-->lpf_id["LPF:lpf"];
   lpf_id["LPF:lpf"]-->atten_id("VCA:atten");
   atten_id("VCA:atten")-->vca_id("VCA:vca");
   vca_id("VCA:vca")-->audio_id("audio");
   env1_id[/"ADSR:env1"\]-.->vca_id("VCA:vca");
   env2_id[/"ADSR:env2"\]-.->lpf_id["LPF:lpf"];
```
### Examples
