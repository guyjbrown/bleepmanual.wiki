## demo of the formant filter module (```formant```)
A demo of the formant filter module

Author: Guy J Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```vowel``` | -1 | 1 | 0 | changes the vowel quality |
| ```mod_rate``` | 0.01 | 10 | 0.1 | changes the modulation rate |
| ```mod_level``` | 0 | 1 | 0.5 | changes the modulation level |
| ```cutoff``` | 0 | 20000 | 12000 | filter cutoff |
| ```attack``` | 0 | 5 | 0.2 | attack time |
| ```decay``` | 0 | 5 | 0.5 | decay time |
| ```sustain``` | 0 | 1 | 0.7 | sustain level |
| ```release``` | 0 | 5 | 0.1 | release time |
| ```volume``` | 0 | 1 | 0.7 | overall volume |
### WebAudio graph
```mermaid
graph TD;
   osc_id(["PULSE-OSC:osc"])-->formant_id("FORMANT:formant");
   formant_id("FORMANT:formant")-->vcf_id["LPF:vcf"];
   vcf_id["LPF:vcf"]-->vca_id("VCA:vca");
   vca_id("VCA:vca")-->audio_id("audio");
   lfo_id(["SIN-OSC:lfo"])-->modgain_id("VCA:modgain");
   modgain_id("VCA:modgain")-->formant_id("FORMANT:formant");
   env_id[/"ADSR:env"\]-.->vca_id("VCA:vca");
```
### Examples
