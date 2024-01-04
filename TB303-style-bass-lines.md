# TB-303 style bass lines

```
      t = 0.12 -- time step

      use_synth("rolandtb")

      notes = ring({C3,Cs3,C3,C3,C3,C3,C4,C4,C3,C3,C3,C3,C3,Ds3,Cs3,C3})
      bends = ring({0,0,0,0,C4,0,0,Cs3,0,C4,0,0,0,0,0,0})
      accent = ring({1,0,0,0,0,0,0,0,0,0,0,0,0,0,1,0})

      for i=0,15 do
          lev = 0.2+0.1*accent:get(i)
          if (bends:get(i)>0) then
              play(notes:get(i),{duration=t,bend=bends:get(i)})
          else
              play(notes:get(i),{duration=t*0.8})
          end
          sleep(t)
      end
```