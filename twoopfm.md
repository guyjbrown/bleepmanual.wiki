## Two operator FM (```twoopfm```)
Two operator FM with carrier, modulator and feedback

Author: Guy J Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```transpose``` | 0.25 | 4 | 1 | carrier transpose |
| ```fm``` | 0 | 1 | 0.36 | fm amount |
| ```feedback``` | 0 | 1 | 0 | modulator feedback |
| ```ratio``` | 0.5 | 32 | 4.5 | frequency ratio |
| ```mod_decay``` | 0.1 | 10 | 2 | modulator decay |
| ```car_decay``` | 0.1 | 10 | 2 | carrier decay |
| ```attack``` | 0 | 5 | 0.1 | attack time |
| ```decay``` | 0 | 5 | 0.1 | decay time |
| ```sustain``` | 0 | 1 | 1 | sustain level |
| ```release``` | 0 | 5 | 0.1 | release time |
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
   env_id[/"ADSR:env"\]-.->vca_id("VCA:vca");
   carenv_id[/"DECAY:carenv"\]-.->vca_id("VCA:vca");
   modenv_id[/"DECAY:modenv"\]-.->gain_id("VCA:gain");
```
### Examples
