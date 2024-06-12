It's often useful to temporarily remove sections of code, to stop them from playing. You can do this by making **comments**.

A **single-line comment** starts with a double-hyphen and runs until the end of the line. For example:

``-- this is a comment``

You can also use **block comments** in Bleep, which start with ``--[[`` and end with a corresponding ``]]``. 

There is a neat trick here (see also this [link](https://www.lua.org/pil/1.3.html)). The following will not play anything because it is commented out:

```
--[[
play(C3)
--]]
```

If we want to reinstate that line of code and actually play the sound, all we need to do is to add an extra hyphen to the first line. 

```
---[[
play(C3)
--]]
```

Note that the first line is now a single-line comment starting with ``--`` rather than the start of a comment block, so the last line is also read as a single-line comment. This approach allows us to comment out or reinstate blocks of code by changing a single hypen at the start of a comment block. Cool!