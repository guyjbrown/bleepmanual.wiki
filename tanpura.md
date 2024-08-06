## Tanpura (```tanpura```)
A first attempt at a tanpura

Author: Guy J Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```cutoff``` | 100 | 8000 | 3300 | cutoff frequency |
| ```decay``` | 0.1 | 12 | 12 | decay |
| ```amp_attack``` | 0 | 0.5 | 0.25 | decay |
| ```freq_attack``` | 0 | 0.5 | 0.35 | decay |
| ```detune``` | 0 | 10 | 0.55 | decay |
| ```volume``` | 0 | 1 | 0.8 | master volume |
### WebAudio graph
```mermaid
graph TD;
   osc1_id("RAND-OSC:osc1")-->mix_id("VCA:mix");
   osc2_id("RAND-OSC:osc2")-->mix_id("VCA:mix");
   mix_id("VCA:mix")-->lowpass_id["LPF:lowpass"];
   lowpass_id["LPF:lowpass"]-->vca_id("VCA:vca");
   vca_id("VCA:vca")-->audio_id("audio");
   env_id[/"DECAY:env"\]-.->lowpass_id["LPF:lowpass"];
   amp_id[/"ADSR:amp"\]-.->vca_id("VCA:vca");
```
### Examples
