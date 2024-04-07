# Notes for tBD

## Sub-bass synth

This has been implemented for you. See the instructions [here](subbass).

## Euclidean rhythms

```
use_bpm(125)
seq = euclidean_pattern(4, 16, 0)
for i = 1, 4 do
  drum_pattern(seq, {
    x="hat_gnu",
    duration=0.25})
end
```

```
use_bpm(125)
seq = euclidean_pattern(6, 16, 0)
for i = 1, 4 do
  drum_pattern(seq, {
    x="hat_snap",
    duration=0.25})
end
```