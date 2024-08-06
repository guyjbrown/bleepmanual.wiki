## Bishi wobble bass (```bishiwobble```)
Bass with filter wobble as used by Bishi

Author: Guy Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```cutoff``` | 100 | 3000 | 420 | Controls the brightness of the sound |
| ```attack``` | 0 | 5 | 0.1 | attack time |
| ```decay``` | 0 | 5 | 1.2 | decay time |
| ```sustain``` | 0 | 1 | 0 | sustain level |
| ```release``` | 0 | 5 | 0.5 | release time |
| ```volume``` | 0 | 1 | 0.7 | Controls the overall volume |
| ```detune``` | 0 | 15 | 5 | Controls the detune amount |
### WebAudio graph
```mermaid
graph TD;
   vco1_id(["PULSE-OSC:vco1"])-->mix_id("VCA:mix");
   vco2_id(["SQR-OSC:vco2"])-->mix_id("VCA:mix");
   mix_id("VCA:mix")-->lowpass_id["LPF:lowpass"];
   lfo_id(["SIN-OSC:lfo"])-->modgain_id("VCA:modgain");
   modgain_id("VCA:modgain")-->lowpass_id["LPF:lowpass"];
   lowpass_id["LPF:lowpass"]-->vca_id("VCA:vca");
   vca_id("VCA:vca")-->volume_id("VCA:volume");
   volume_id("VCA:volume")-->audio_id("audio");
   ampenv_id[/"ADSR:ampenv"\]-.->volume_id("VCA:volume");
```
### Examples
