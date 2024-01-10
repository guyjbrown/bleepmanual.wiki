## Submarine (```submarine```)
Sounds a bit like a sonar ping, with noise and resonance

Author: Guy J Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```volume``` | 0 | 1 | 0.8 | master volume |
### WebAudio graph
```mermaid
graph TD;
   noise_id("NOISE:noise")-->lowpass_id["LPF:lowpass"];
   lowpass_id["LPF:lowpass"]-->highpass_id["HPF:highpass"];
   highpass_id["HPF:highpass"]-->noiselevel_id("VCA:noiselevel");
   noiselevel_id("VCA:noiselevel")-->vca_id("VCA:vca");
   osc_id(["SIN-OSC:osc"])-->vca_id("VCA:vca");
   vca_id("VCA:vca")-->volume_id("VCA:volume");
   volume_id("VCA:volume")-->audio_id("audio");
   env_id[/"ADSR:env"\]-.->vca_id("VCA:vca");
```
### Examples
