## Brass pad (```brasspad```)
A brassy pad with added fifth

Author: Guy J Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```cutoff``` | 100 | 3000 | 1000 | cutoff frequency |
| ```attack``` | 0 | 5 | 1 | attack time |
| ```decay``` | 0 | 5 | 2 | decay time |
| ```sustain``` | 0 | 1 | 0.5 | sustain level |
| ```release``` | 0 | 5 | 1.5 | release time |
| ```vcf_attack``` | 0 | 5 | 1 | attack time |
| ```vcf_decay``` | 0 | 5 | 2 | decay time |
| ```vcf_sustain``` | 0 | 1 | 0.2 | sustain level |
| ```vcf_release``` | 0 | 5 | 2 | release time |
| ```volume``` | 0 | 1 | 0.7 | overall volume |
### WebAudio graph
```mermaid
graph TD;
   osc1_id(["SAW-OSC:osc1"])-->mix_id("VCA:mix");
   osc2_id(["SAW-OSC:osc2"])-->mix_id("VCA:mix");
   osc3_id(["SAW-OSC:osc3"])-->mix_id("VCA:mix");
   osc4_id(["SAW-OSC:osc4"])-->mix_id("VCA:mix");
   mix_id("VCA:mix")-->lowpass_id["LPF:lowpass"];
   lowpass_id["LPF:lowpass"]-->vca_id("VCA:vca");
   vca_id("VCA:vca")-->audio_id("audio");
   env_id[/"ADSR:env"\]-.->vca_id("VCA:vca");
   filtenv_id[/"ADSR:filtenv"\]-.->lowpass_id["LPF:lowpass"];
```
### Examples
