## Trance supersaw (```supersaw```)
Classic Roland trance supersaw

Author: Guy Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```cutoff``` | 0 | 1 | 1 | Controls the brightness of the sound |
| ```envelope``` | 0 | 1 | 0.18 | Controls how long it takes the sound to decay |
| ```resonance``` | 0 | 1 | 0.18 | Controls the sharpness of the filter usually set low for this sound |
| ```detune``` | 0 | 0.03 | 0 | Controls the amount of detuning |
### WebAudio graph
```mermaid
graph TD;
   vco1_id(["SAW-OSC:vco1"])-->mix_id("VCA:mix");
   vco2_id(["SAW-OSC:vco2"])-->mix_id("VCA:mix");
   vco3_id(["SAW-OSC:vco3"])-->mix_id("VCA:mix");
   vco4_id(["SAW-OSC:vco4"])-->mix_id("VCA:mix");
   vco5_id(["SAW-OSC:vco5"])-->mix_id("VCA:mix");
   vco6_id(["SAW-OSC:vco6"])-->mix_id("VCA:mix");
   vco7_id(["SAW-OSC:vco7"])-->mix_id("VCA:mix");
   mix_id("VCA:mix")-->shaper_id("SHAPER:shaper");
   shaper_id("SHAPER:shaper")-->hpf_id["HPF:hpf"];
   hpf_id["HPF:hpf"]-->lpf_id["LPF:lpf"];
   lpf_id["LPF:lpf"]-->vca_id("VCA:vca");
   vca_id("VCA:vca")-->audio_id("audio");
   env_id[/"ADSR:env"\]-.->vca_id("VCA:vca");
```
### Examples
