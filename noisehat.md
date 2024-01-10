## simple noise-based hi hat (```noisehat```)
simple noise-based hi hat

Author: Guy J Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```decay``` | 0.05 | 1 | 0.15 | decay |
| ```volume``` | 0 | 1 | 0.8 | master volume control |
### WebAudio graph
```mermaid
graph TD;
   noise_id("NOISE:noise")-->highpass_id["HPF:highpass"];
   highpass_id["HPF:highpass"]-->vca_id("VCA:vca");
   vca_id("VCA:vca")-->volume_id("VCA:volume");
   volume_id("VCA:volume")-->audio_id("audio");
   env_id[/"DECAY:env"\]-.->vca_id("VCA:vca");
```
### Examples
