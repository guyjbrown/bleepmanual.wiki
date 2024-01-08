## Electric Piano (```elpiano```)
Electronic piano roughly on the Juno-106 patch Electric Piano II

Author: Guy Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```timbre``` | 0 | 1 | 0.5 | changes the timbre |
| ```release``` | 0 | 1 | 0.2 | release time |
| ```volume``` | 0 | 1 | 0.5 | overall volume |
| ```trem_rate``` | 0 | 1 | 0.55 | rate of tremolo |
| ```trem_depth``` | 0 | 1 | 0.9 | depth of tremolo |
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
   vca_id("VCA:vca")-->leftgain_id("VCA:leftgain");
   vca_id("VCA:vca")-->rightgain_id("VCA:rightgain");
   leftgain_id("VCA:leftgain")-->leftpan_id("PAN:leftpan");
   rightgain_id("VCA:rightgain")-->rightpan_id("PAN:rightpan");
   lefttrem_id(["LFO:lefttrem"])-->leftdepth_id("VCA:leftdepth");
   leftdepth_id("VCA:leftdepth")-->leftgain_id("VCA:leftgain");
   righttrem_id(["LFO:righttrem"])-->rightdepth_id("VCA:rightdepth");
   rightdepth_id("VCA:rightdepth")-->rightgain_id("VCA:rightgain");
   leftpan_id("PAN:leftpan")-->stereomix_id("VCA:stereomix");
   rightpan_id("PAN:rightpan")-->stereomix_id("VCA:stereomix");
   stereomix_id("VCA:stereomix")-->audio_id("audio");
   env1_id[/"ADSR:env1"\]-.->vca_id("VCA:vca");
   env2_id[/"ADSR:env2"\]-.->lpf_id["LPF:lpf"];
   env3_id[/"ADSR:env3"\]-.->tinkle_id("VCA:tinkle");
```
### Examples
