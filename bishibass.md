## Bishi synth bass sound (```bishibass```)
Pulse width modulation bass sound with an analog feel

Author: Guy Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```cutoff``` | 100 | 8000 | 4000 | Controls the brightness of the sound |
| ```attack``` | 0 | 5 | 0.01 | attack time |
| ```decay``` | 0 | 5 | 0.5 | decay time |
| ```sustain``` | 0 | 1 | 0 | sustain level |
| ```release``` | 0 | 5 | 0.5 | release time |
| ```volume``` | 0 | 1 | 0.7 | Controls the overall volume |
### WebAudio graph
```mermaid
graph TD;
   vco_id(["PULSE-OSC:vco"])-->lowpass_id["LPF:lowpass"];
   lowpass_id["LPF:lowpass"]-->highpass_id["HPF:highpass"];
   highpass_id["HPF:highpass"]-->vca_id("VCA:vca");
   sub_id(["SIN-OSC:sub"])-->vca_id("VCA:vca");
   vca_id("VCA:vca")-->volume_id("VCA:volume");
   volume_id("VCA:volume")-->audio_id("audio");
   lfo_id(["SIN-OSC:lfo"])-->pwm_id("VCA:pwm");
   pwm_id("VCA:pwm")-->vco_id(["PULSE-OSC:vco"]);
   env_id[/"ADSR:env"\]-.->volume_id("VCA:volume");
```
### Examples
