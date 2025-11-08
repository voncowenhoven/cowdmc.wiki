## Why does this project exist if TDMC still works?
My motivation for writing cowdmc came from TDMC's attached 'Basic License.' This license was written by a non-laywer and states:

*"Basic License: You are free to use this in any project personal or commercial; no credit necessary.  Just don't be a dick and redistribute it or claim that it is your own."*

There are multiple problems with this license:
* The terminology is too vague. Terms like "don't be a dick" have no legal significance. "Redistribution" could also mean anything--many other licenses have conflicting views on what constitutes "redistribution."
* What exactly is licensed? A good license specifies what is licensed (e.g., source code, documentation, images), the scope (e.g., worldwide, perpetual), and what constitutes a violation (e.g., reverse engineering, sublicensing without permission). This license only vaguely restricts two actions ("redistribute it or claim that it is your own").

It's a good statement of intent, but it produces problems for developers who want to package TDMC into a larger project. For people who want to make and release projects under copyleft licenses like the AGPLv3, it produces additional problems because it's basically like putting the project under no license. [Here's a good quick read if you want to explore the details further.](https://choosealicense.com/no-permission/)

## Why Apache as the license? Why not MIT?
My first thought was to put it under the AGPLv3 for maximum freedom, but part of this project spawned out of my frustration with TDMC's license and I want people to be able to use this code how they want, even for proprietary commercial products, without fear of getting in trouble. I want using it to be frictionless.

MIT isn't bad but it's the ultimate paper tiger license. It's an invitation for people (large corporations included) to benefit from your code for free and give nothing back in return. Apache at least gives you strong protections against patent trolls and other people trying to mess with you.