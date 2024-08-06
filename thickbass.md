## Thick Bass (```thickbass```)
Thick synth bass sound

Author: Guy Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```cutoff``` | 100 | 8000 | 1800 | controls the brightness |
| ```pwm_rate``` | 0.05 | 10 | 0.95 | controls the rate of pulse width modulation |
| ```pwm_depth``` | 0 | 1 | 0.4 | controls the depth of pulse width modulation |
| ```sub_level``` | 0 | 1 | 0.1 | controls the level of the sub oscillator |
| ```noise``` | 0 | 1 | 0.1 | controls the amount of noise |
| ```resonance``` | 0 | 20 | 10 | controls the resonance of the filter |
| ```attack``` | 0 | 5 | 0.01 | attack time |
| ```decay``` | 0 | 5 | 0.5 | decay time |
| ```sustain``` | 0 | 1 | 1 | sustain level |
| ```release``` | 0 | 5 | 0.1 | release time |
| ```volume``` | 0 | 1 | 0.7 | controls the volume |
### WebAudio graph
```mermaid
graph TD;
   lfo_id(["TRI-OSC:lfo"])-->lfogain_id("VCA:lfogain");
   lfogain_id("VCA:lfogain")-->pwm_id(["PULSE-OSC:pwm"]);
   pwm_id(["PULSE-OSC:pwm"])-->mix1_id("VCA:mix1");
   sub_id(["SQR-OSC:sub"])-->mix3_id("VCA:mix3");
   noise_id("NOISE:noise")-->mix4_id("VCA:mix4");
   mix1_id("VCA:mix1")-->mixer_id("VCA:mixer");
   mix3_id("VCA:mix3")-->mixer_id("VCA:mixer");
   mix4_id("VCA:mix4")-->mixer_id("VCA:mixer");
   mixer_id("VCA:mixer")-->vcf_id["LPF:vcf"];
   vcf_id["LPF:vcf"]-->vca_id("VCA:vca");
   vca_id("VCA:vca")-->audio_id("audio");
   env1_id[/"ADSR:env1"\]-.->vca_id("VCA:vca");
   env2_id[/"ADSR:env2"\]-.->vcf_id["LPF:vcf"];
```
### Examples
