Bleep is an experimental web-based platform for live coding of music. 

Bleep is based on the Lua language, which was chosen because it has a nice clear syntax with few keywords (easy for a beginner to learn) and is secure (important for a web application). Equally, Lua is a powerful language so experienced programmers have many opportunities to customise Bleep to their own requirements. 

The core functions in Bleep are really just ``play``, ``sleep``, ``sample``, ``push_fx``, ``pop_fx`` and ``use_synth``. If you don't like the other functions (for playing patterns, making scales etc) you can write your own in Lua. Equally you can extend what we have provided to write functions for generative music, or to make a domain-specific language just for you.

One curiosity about Lua that is worth mentioning is that there is only one data structure - a _table_ - and this can be used flexibly and efficiently to represent arrays, lists, queues, sets and so on. Also, table indexes start at 1 in Lua, rather than 0 which is used in most other programming languages. 

For more information about the Lua language [click here](https://www.lua.org/pil/contents.html). 