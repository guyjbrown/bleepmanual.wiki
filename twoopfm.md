## Two operator FM (```twoopfm```)
Two operator FM with carrier, modulator and feedback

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

```mermaid
graph TD;
    SIN-OSC:osc-->LPF:lowpass;
    A-->C;
    B-->D;
    C-->D;
```
