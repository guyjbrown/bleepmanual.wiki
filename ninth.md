## Ninth chord (```ninth```)
Atmospheric chord with added ninth.

Author: Guy J Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```cutoff``` | 100 | 8000 | 2500 | cutoff frequency |
| ```vibrato_rate``` | 0.1 | 10 | 4 | vibrato rate |
| ```vibrato_depth``` | 0 | 20 | 3.5 | vibrato depth |
| ```attack``` | 0 | 5 | 0.01 | attack time |
| ```decay``` | 0 | 5 | 0.2 | decay time |
| ```sustain``` | 0 | 1 | 1 | sustain level |
| ```release``` | 0 | 5 | 0.1 | release time |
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
   lfo_id(["SIN-OSC:lfo"])-->lfogain_id("VCA:lfogain");
   lfogain_id("VCA:lfogain")-->osc1_id(["SAW-OSC:osc1"]);
   lfogain_id("VCA:lfogain")-->osc2_id(["SAW-OSC:osc2"]);
   lfogain_id("VCA:lfogain")-->osc3_id(["SAW-OSC:osc3"]);
   lfogain_id("VCA:lfogain")-->osc4_id(["SAW-OSC:osc4"]);
   env_id[/"ADSR:env"\]-.->vca_id("VCA:vca");
   filterenv_id[/"ADSR:filterenv"\]-.->lowpass_id["LPF:lowpass"];
```
### Examples
