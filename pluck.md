## Plucked string (```pluck```)
A plucked string based on a variant of Karplus String synthesis. The brightness of the pluck depends on the level.

Author: Guy J Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```cutoff``` | 100 | 8000 | 1500 | cutoff frequency in Hz |
| ```decay``` | 0.1 | 12 | 4 | filter decay time in sec |
| ```volume``` | 0 | 1 | 0.8 | master volume |
### WebAudio graph
```mermaid
graph TD;
   osc_id("RAND-OSC:osc")-->lowpass_id["LPF:lowpass"];
   lowpass_id["LPF:lowpass"]-->vca_id("VCA:vca");
   vca_id("VCA:vca")-->audio_id("audio");
   env_id[/"DECAY:env"\]-.->lowpass_id["LPF:lowpass"];
```
### Examples
