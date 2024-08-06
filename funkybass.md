## Funky Bass (```funkybass```)
Funky bass sound from the 1980s

Author: Guy Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```cutoff``` | 0 | 1000 | 380 | controls the brightness |
| ```noise``` | 0 | 1 | 0.1 | controls the amount of noise |
| ```resonance``` | 0 | 20 | 4 | controls the resonance of the filter |
| ```accent``` | 0 | 1 | 0.33 | controls the level of the attack transient |
| ```volume``` | 0 | 1 | 0.7 | controls the volume |
### WebAudio graph
```mermaid
graph TD;
   pwm_id(["PULSE-OSC:pwm"])-->mix1_id("VCA:mix1");
   saw_id(["SAW-OSC:saw"])-->mix2_id("VCA:mix2");
   sub_id(["SQR-OSC:sub"])-->mix3_id("VCA:mix3");
   noise_id("NOISE:noise")-->mix4_id("VCA:mix4");
   mix1_id("VCA:mix1")-->mixer_id("VCA:mixer");
   mix2_id("VCA:mix2")-->mixer_id("VCA:mixer");
   mix3_id("VCA:mix3")-->mixer_id("VCA:mixer");
   mix4_id("VCA:mix4")-->mixer_id("VCA:mixer");
   mixer_id("VCA:mixer")-->vcf_id["LPF:vcf"];
   vcf_id["LPF:vcf"]-->vca_id("VCA:vca");
   vca_id("VCA:vca")-->audio_id("audio");
   env1_id[/"ADSR:env1"\]-.->vca_id("VCA:vca");
   env2_id[/"ADSR:env2"\]-.->vcf_id["LPF:vcf"];
```
### Examples
