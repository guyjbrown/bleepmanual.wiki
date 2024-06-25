## Analogue lead (```analoguelead```)
Analogue lead with filter envelope control

Author: Guy J Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```cutoff``` | 100 | 8000 | 3500 | cutoff frequency |
| ```resonance``` | 0 | 20 | 2 | filter resonance |
| ```detune``` | 0 | 200 | 5.6 | detuning |
| ```lfo1_rate``` | 0.01 | 10 | 3.4 | rate of LFO1 |
| ```lfo1_depth``` | 0 | 10 | 0.05 | depth of LFO1 |
| ```lfo2_rate``` | 0.01 | 10 | 1.3 | rate of LFO2 |
| ```lfo2_depth``` | 0 | 10 | 0.06 | depth of LFO2 |
| ```attack``` | 0 | 5 | 0.1 | attack time |
| ```decay``` | 0 | 5 | 0.1 | decay time |
| ```sustain``` | 0 | 1 | 1 | sustain level |
| ```release``` | 0 | 5 | 0.5 | release time |
| ```vcf_attack``` | 0 | 5 | 0.48 | attack time |
| ```vcf_decay``` | 0 | 10 | 5 | decay time |
| ```vcf_sustain``` | 0 | 1 | 0.1 | sustain level |
| ```vcf_release``` | 0 | 5 | 0.6 | release time |
| ```volume``` | 0 | 1 | 0.7 | overall volume |
### WebAudio graph
```mermaid
graph TD;
   osc1_id(["SAW-OSC:osc1"])-->mix_id("VCA:mix");
   osc2_id(["SAW-OSC:osc2"])-->mix_id("VCA:mix");
   mix_id("VCA:mix")-->lowpass_id["LPF:lowpass"];
   lowpass_id["LPF:lowpass"]-->vca_id("VCA:vca");
   vca_id("VCA:vca")-->audio_id("audio");
   lfo1_id(["SIN-OSC:lfo1"])-->gain1_id("VCA:gain1");
   gain1_id("VCA:gain1")-->osc1_id(["SAW-OSC:osc1"]);
   lfo2_id(["SIN-OSC:lfo2"])-->gain2_id("VCA:gain2");
   gain2_id("VCA:gain2")-->osc2_id(["SAW-OSC:osc2"]);
   ampenv_id[/"ADSR:ampenv"\]-.->vca_id("VCA:vca");
   filterenv_id[/"ADSR:filterenv"\]-.->lowpass_id["LPF:lowpass"];
```
### Examples
