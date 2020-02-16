Good news! There's an OoT decompilation project! This means that an OpenZ64 actually has a plausible future now! https://github.com/n64decomp/oot

A decompilation project is not a useful basis of *source code* for an OpenZ64 project, but it *does* give a way to properly investigate the behavior of individual bits of game logic.

The rest of this page is based on oldschool romhacking knowledge, not decompilation knowledge, and is also significantly outdated. Consider it a historical artifact.

# Games using this architecture

* Ocarina of Time
* Majora's Mask
* Animal Crossing

Majora's Mask is essentially OoT with some fixes, particularly in the level format. Animal Crossing is more like a second iteration of the engine architecture as a whole.

This page focuses on Ocarina of Time and Majora's Mask, because Animal Crossing is significantly different.

The Zelda 64 engine is a child of Mario 64's engine. However, the two engines differ very dramatically, and knowledge from Mario 64 can only be used as a starting point for questions like "How does Zelda 64 handle this?" because virtually everything is done differently.

# Game logic

* Pretty much all game logic is opaque machine code, not scripted.
* That goes for actor behaviors, physics, etc
* Easiest way out is to use an interpreter for non-"engine" code, but comes with its own host of problems

# Engine

* Role of actors/entities is well understood, but not how they interact with eachother
* No comprehensive documentation of functions available to actors/entities, most research went into stuff like damage tables
* Data structure documentation only available for a limited number of entities
* Global state poorly documented
* File table understood 100% but you need to use an interpreter to access it "correctly", otherwise you need to use heuristics to find it

# Levels

* Level format well understood, but needs a lot of work, especially MM
* Models are microcode display lists, well understood but imperfect and hard to adapt to modern OpenGL

# Music

* Sequence format well understood
* Instruments under-documented but the knowledge is out there

# Audio

* Audio engine is literally an entire audio microcode
* Luckily emulators already HLE it and we can do the same thing
* We know where sound effect data is, and we _technically_ know how to access it, but it's not documented in a useful way
* A fixed number of audio samples are generated per vertical interrupt, in other words the audio system isn't truly asynchronous

# Some specific actors

* Shop keepers: Item/price list under-documented but the knowledge is out there
* Link: Wealth of data structure information, poor behavioral documentation
* Arrows: On the verge of being well-understood

# Summary

Our understanding of the Zelda 64 engine is good enough to modify the game and make tools that work with its data, but not good enough to reimplement the engine. In order to reimplement the engine, we first need to completely document our understanding of everything that doesn't qualify as game logic. We're not there yet, and nobody's doing the work. Even then, we'd need to start reimplementing game logic, which there's so much of that it's not even funny.

# External sources

Please copy documentation from external sources. If the source is an original source, credit them.

* http://wiki.spinout182.com/w/Main_Page
* http://wiki.cloudmodding.com/oot/Main_Page
* http://cloudmodding.com/zelda/oot
* http://en64.shoutwiki.com/wiki/Zelda:_Ocarina_of_Time
* http://wareya.moe/peanutbutter.html