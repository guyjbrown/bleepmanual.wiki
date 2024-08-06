## Square wave arpeggiator sound (```saveaprayer```)
A square wave arpeggiator sound based on the track Save a Prayer by Duran Duran. Add Roland Chorus and delay at 0.75 beats, apply mascara and play on a yacht in the Carribean.

Author: Guy J Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```lowpass_cutoff``` | 100 | 3000 | 2000 | lowpass cutoff frequency |
| ```highpass_cutoff``` | 0 | 3000 | 400 | highpass cutoff frequency |
| ```detune``` | 0 | 100 | 15 | the detuning amount of the upper octave square wave |
| ```attack``` | 0 | 5 | 0.02 | attack time |
| ```decay``` | 0 | 5 | 0.1 | decay time |
| ```sustain``` | 0 | 1 | 1 | sustain level |
| ```release``` | 0 | 5 | 0.1 | release time |
| ```volume``` | 0 | 1 | 0.8 | the overall volume |
### WebAudio graph
```mermaid
graph TD;
   osc1_id(["SQR-OSC:osc1"])-->mix_id("VCA:mix");
   osc2_id(["SQR-OSC:osc2"])-->mix_id("VCA:mix");
   mix_id("VCA:mix")-->highpass_id["HPF:highpass"];
   highpass_id["HPF:highpass"]-->lowpass_id["LPF:lowpass"];
   lowpass_id["LPF:lowpass"]-->vca_id("VCA:vca");
   vca_id("VCA:vca")-->audio_id("audio");
   env_id[/"ADSR:env"\]-.->vca_id("VCA:vca");
```
### Examples
