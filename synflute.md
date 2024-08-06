## Synth Flute (```synflute```)
Hollow synth reminiscent of the lead in the song King in a Catholic Style by China Crisis

Author: Guy Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```cutoff``` | 100 | 4000 | 2000 | filter cutoff |
| ```resonance``` | 0 | 1 | 0.1 | filter resonance |
| ```noise``` | 0 | 1 | 0.5 | amount of noise |
| ```attack``` | 0 | 5 | 0.02 | attack time |
| ```decay``` | 0 | 5 | 0.05 | decay time |
| ```sustain``` | 0 | 1 | 0.5 | sustain level |
| ```release``` | 0 | 5 | 0.1 | release time |
| ```volume``` | 0 | 1 | 0.7 | volume |
### WebAudio graph
```mermaid
graph TD;
   vco_id(["SQR-OSC:vco"])-->mix_id("VCA:mix");
   noise_id("NOISE:noise")-->noisegain_id("VCA:noisegain");
   noisegain_id("VCA:noisegain")-->highpass_id["HPF:highpass"];
   highpass_id["HPF:highpass"]-->mix_id("VCA:mix");
   mix_id("VCA:mix")-->filter_id["LPF:filter"];
   filter_id["LPF:filter"]-->vca_id("VCA:vca");
   vca_id("VCA:vca")-->audio_id("audio");
   env_id[/"ADSR:env"\]-.->vca_id("VCA:vca");
   noiseenv_id[/"ADSR:noiseenv"\]-.->noisegain_id("VCA:noisegain");
```
### Examples
