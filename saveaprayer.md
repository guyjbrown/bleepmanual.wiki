## Square wave arpeggiator sound (```saveaprayer```)
A square wave arpeggiator sound based on the track Save a Prayer by Duran Duran. Add Roland Chorus and delay at 0.75 beats, apply mascara and play on a yacht in the Carribean.

Author: Guy J Brown

### Parameters

| parameter | minimum | maximum | default | description |
| --------- | ------- | ------- | ------- | ----------- |
| ```lowpass_cutoff``` | 100 | 3000 | 2000 | lowpass cutoff frequency |
| ```highpass_cutoff``` | 0 | 3000 | 400 | highpass cutoff frequency |
| ```detune``` | 0 | 100 | 15 | the detuning amount of the upper octave square wave |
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

```
use_synth("saveaprayer")
push_fx("roland_chorus", {wetLevel=1,dryLevel=0})
push_fx("mono_delay", {wetLevel=0.3,delay=0.375,pan=0.5,feedback=0.1})
push_fx("reverb", {wetLevel=0.2})

-- melody line

duran = ring({D4,E4,F4,A4,C5,A4,C5,A4})

-- make 8 identical pedal notes

pedal = const_ring(8, D3)

-- combine them

duran_duran = duran:merge(pedal)

for i = 1, 2 do
    duran_duran:map(function (n)
    play(n, {duration=0.12,level=1})
    sleep(0.125)
    end)
end
```