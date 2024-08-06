## Bansuri (```bansuri```)
Indian flute sound

Author: Guy Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```cutoff``` | 0 | 4000 | 1800 | filter cutoff |
| ```resonance``` | 0 | 1 | 0.1 | filter resonance |
| ```noise``` | 0 | 1 | 0.6 | amount of noise |
| ```rate``` | 0 | 10 | 2.9 | rate of tremolo (amplitude modulation) |
| ```depth``` | 0 | 1 | 0.22 | depth of tremolo (amplitude modulation) |
| ```chiff``` | 0 | 1 | 0.5 | high values give more chiff |
| ```attack``` | 0 | 5 | 0.02 | attack time |
| ```decay``` | 0 | 5 | 0.1 | decay time |
| ```sustain``` | 0 | 1 | 0.5 | sustain level |
| ```release``` | 0 | 5 | 0.1 | release time |
| ```volume``` | 0 | 1 | 0.7 | overall volume |
### WebAudio graph
```mermaid
graph TD;
   vco_id(["TRI-OSC:vco"])-->mix_id("VCA:mix");
   noise_id("NOISE:noise")-->noisegain_id("VCA:noisegain");
   noisegain_id("VCA:noisegain")-->highpass_id["HPF:highpass"];
   highpass_id["HPF:highpass"]-->mix_id("VCA:mix");
   mix_id("VCA:mix")-->filter_id["LPF:filter"];
   filter_id["LPF:filter"]-->vca_id("VCA:vca");
   vca_id("VCA:vca")-->tremolo_id("VCA:tremolo");
   tremolo_id("VCA:tremolo")-->audio_id("audio");
   lfo_id(["SIN-OSC:lfo"])-->tremdepth_id("VCA:tremdepth");
   tremdepth_id("VCA:tremdepth")-->tremolo_id("VCA:tremolo");
   env_id[/"ADSR:env"\]-.->vca_id("VCA:vca");
   noiseenv_id[/"ADSR:noiseenv"\]-.->noisegain_id("VCA:noisegain");
```
### Examples
