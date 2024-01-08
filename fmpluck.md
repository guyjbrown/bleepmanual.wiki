## Plucked or struck sounds using FM (```fmpluck```)
This patch uses two-operator frequency modulation (FM) to make a range of plucked or struck sounds. It consists of a carrier and modulator, each with exponentially decaying envelopes. Increasing the feedback makes the sound more complex, leading to noise at high feeback levels. Play with the ratio control to get a range of sounds from plucked strings to bells.

Author: Guy J Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```op1_transpose``` | 0.25 | 4 | 1 | operator 1 transpose |
| ```op1_fm``` | 0 | 1 | 0 | fm |
| ```op1_fback``` | 0 | 1 | 0 | feedback |
| ```op1_ratio``` | 0.5 | 32 | 1 | frequency ratio |
| ```op1_mod_decay``` | 0.1 | 10 | 2 | modulator decay |
| ```op1_car_decay``` | 0.1 | 10 | 2 | carrier decay |
| ```volume``` | 0 | 1 | 0.8 | master volume control |
### WebAudio graph
```mermaid
graph TD;	carrier-->vca;
	vca-->audio;
	modulator-->gain;
	gain-->mix;
	mix-->carrier;
	carrier-->feedback;
	feedback-->mix;
	carenv-.->vca;
	modenv-.->gain;
```
### Examples
