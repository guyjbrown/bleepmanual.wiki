## Plucked or struck sounds using FM (```fmpluck```)
This patch uses two-operator frequency modulation (FM) to make a range of plucked or struck sounds. It consists of a carrier and modulator, each with exponentially decaying envelopes. Increasing the feedback makes the sound more complex, leading to noise at high feeback levels. Play with the ratio control to get a range of sounds from plucked strings to bells.

Author: Guy J Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```op1_transpose``` | 0.25 | 4 | 1 | operator 1 transpose |
| ```op1_fm``` | 0 | 1 | 0.93 | fm |
| ```op1_fback``` | 0 | 1 | 0 | feedback |
| ```op1_ratio``` | 0.5 | 32 | 1.01 | frequency ratio |
| ```op1_mod_decay``` | 0.1 | 10 | 0.42 | modulator decay |
| ```op1_car_decay``` | 0.1 | 10 | 0.32 | carrier decay |
| ```volume``` | 0 | 1 | 0.7 | master volume control |
### WebAudio graph
```mermaid
graph TD;
   carrier_id(["SIN-OSC:carrier"])-->vca_id("VCA:vca");
   vca_id("VCA:vca")-->audio_id("audio");
   modulator_id(["SIN-OSC:modulator"])-->gain_id("VCA:gain");
   gain_id("VCA:gain")-->mix_id("VCA:mix");
   mix_id("VCA:mix")-->carrier_id(["SIN-OSC:carrier"]);
   carrier_id(["SIN-OSC:carrier"])-->feedback_id("VCA:feedback");
   feedback_id("VCA:feedback")-->mix_id("VCA:mix");
   carenv_id[/"DECAY:carenv"\]-.->vca_id("VCA:vca");
   modenv_id[/"DECAY:modenv"\]-.->gain_id("VCA:gain");
```
### Examples
