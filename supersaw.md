## demo of the supersaw module (```supersaw```)
A demo of the supersaw module with controls for detune, cutoff and stereo spread

Author: Guy J Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```cutoff``` | 0 | 8000 | 4000 | changes the filter cutoff |
| ```resonance``` | 0 | 20 | 0 | changes the filter resonance |
| ```detune``` | 0 | 30 | 5 | changes the detuning |
| ```spread``` | 0 | 1 | 0.5 | changes the stereo spread |
| ```attack``` | 0 | 5 | 0.01 | attack time |
| ```decay``` | 0 | 5 | 0.1 | decay time |
| ```sustain``` | 0 | 1 | 1 | sustain level |
| ```release``` | 0 | 5 | 0.1 | release time |
| ```volume``` | 0 | 1 | 0.8 | volume |
### WebAudio graph
```mermaid
graph TD;
   osc_id("SUPERSAW:osc")-->lowpass_id["LPF:lowpass"];
   lowpass_id["LPF:lowpass"]-->vca_id("VCA:vca");
   vca_id("VCA:vca")-->audio_id("audio");
   env_id[/"ADSR:env"\]-.->vca_id("VCA:vca");
```
### Examples
