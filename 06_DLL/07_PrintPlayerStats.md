---
id: l_mqppez6k
title: PrintPlayerStats
excerpt: "An exercise: reverse PrintPlayerStats on your own to learn more about the Player class."
---

# PrintPlayerStats

Before we use `InitializePlayer` in our own program, let's see what other information we can find about the class. To find more information, let's look at `PrintPlayerStats`.

![Disassembly of PrintPlayerStats, with printf calls for the Score, Health and Name format strings](assets/PrintPlayerStats/PrintPlayerStats.png)

This function is actually quite simple, all it does is print information about a `Player`. I want you to try to reverse this function on your own. I challenge you to figure out what the purpose is of each line of code.

I do want to let you know something before you start. There is some extra code after the final `printf()` call. If you do not follow the `JB` after the final `printf()` call, execution goes into some memory freeing code. Feel free to reverse this if you want, but you can ignore it.

Here is the code I'm talking about (in the red box):

![The same PrintPlayerStats disassembly with a red box around the memory-freeing code after the last printf call](assets/PrintPlayerStats/FreeCode.png)

Anyways, good luck and have fun! We'll be reversing one more thing and then we will implement this `Player` class in our own code.
