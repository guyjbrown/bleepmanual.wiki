## Soft lead (```softlead```)
A soft lead sound

Author: Guy J Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```cutoff``` | 100 | 3000 | 1000 | cutoff frequency |
| ```attack``` | 0 | 5 | 0.1 | attack time |
| ```decay``` | 0 | 5 | 0.2 | decay time |
| ```sustain``` | 0 | 1 | 0.8 | sustain level |
| ```release``` | 0 | 5 | 0.1 | release time |
| ```volume``` | 0 | 5 | 0.7 | release time |
### WebAudio graph
```mermaid
graph TD;
   osc_id(["SAW-OSC:osc"])-->lowpass_id["LPF:lowpass"];
   lowpass_id["LPF:lowpass"]-->vca_id("VCA:vca");
   vca_id("VCA:vca")-->audio_id("audio");
   lfo1_id(["TRI-OSC:lfo1"])-->pitchmod_id("VCA:pitchmod");
   pitchmod_id("VCA:pitchmod")-->osc_id(["SAW-OSC:osc"]);
   lfo2_id(["TRI-OSC:lfo2"])-->filtermod_id("VCA:filtermod");
   filtermod_id("VCA:filtermod")-->lowpass_id["LPF:lowpass"];
   env_id[/"ADSR:env"\]-.->vca_id("VCA:vca");
```
### Examples
