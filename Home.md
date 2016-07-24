This page first describes the mission of this Wiki,
followed by the motivation and content overview,
followed by the modus operandi used throughout this Wiki,
and ends with some conventions to enable efficient public collaboration.


## Mission

The mission of this Wiki is to
inform users and developers of various aspects of Force-Feedback (FF) support on Linux.
The key thing here is to make all information public,
and collaboration is strongly encouraged:
by the community, for the community.

Collaboration can be done in many ways:
by giving suggestions, ideas, writing documentation, testing stuff and provide feedback, creating tools, etc.

Eventually, running and creating FF applications on Linux should feel/program better than
on non-free operating systems (such as Windows).
However, if the experience on Windows improves because of this work,
that's also good...


## Motivation

A number of problems exist with the current FF support,
and can be split up into two levels:
- API level
- Implementation level

Multiple FF APIs exist for Windows,
of which some things are poorly documented, and have mutual contradictory parts.
Adding the current Linux FF API only contributes to this problem.
There is a clear lack of standardization.

On the implementation level,
almost all gaming devices have worse FF driver support on Linux compared to Windows, currently.
Additionally,
the number of FF-enabled Linux applications is much lower compared to Windows-only applications.

Aside from these problems, we can make a difference by, to begin with,
standardizing a well-documented API that is more capable than competitors.


## Contents

This Wiki consists of four main parts (pages):
- [[Documentation of Linux FF API]] (part of kernel ABI)
- [[Supported Devices]] (FF support by kernel)
- [[Driver Features]] (kernel space)
- [[Interesting Applications and Libraries]] (user space)

Internal topics that would otherwise render these four Wiki pages too large,
deserve their own page.


## Modus Operandi

Each internal problem/suggestion/topic requires

- a description and motivation,
- a difficulty level,
- and completion status,

where appropriate.

#### Difficulty Levels

![Difficulty Level: Unknown](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Progress/Difficulty-0.png) means: Unknown  
![Difficulty Level: Easy](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Progress/Difficulty-1.png) means: Easy  
![Difficulty Level: Moderate](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Progress/Difficulty-2.png) means: Moderate  
![Difficulty Level: Hard](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Progress/Difficulty-3.png) means: Hard  
![Difficulty Level: Almost impossible](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Progress/Difficulty-4.png) means: Almost impossible

#### Completion Status

![Completion Status: Not yet started](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Progress/Complete-0.png) means: Not yet started  
![Completion Status: Research/Development started](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Progress/Complete-1.png) means: Research/Development started  
![Completion Status: Approximately working prototype](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Progress/Complete-2.png) means: Approximately working prototype  
![Completion Status: Working, but needs more love](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Progress/Complete-3.png) means: Working, but needs more love  
![Completion Status: Done](https://github.com/Eliasvan/Linux-Force-Feedback/blob/master/img/Progress/Complete-4.png) means: Done


## Conventions

Everyone is allowed and encouraged to make edits to this Wiki,
and create new Wiki pages if needed.
When doing so, please provide a meaningful _Edit Message_.

When embedding an image,
ideally the original image data should be copied to 
[this repository's file system](../tree/master/img),
unless not possible due to license conflicts.
This is to avoid dead links.
If you don't have write access to the repo's file system, either ignore this convention,
or post an _Issue_ to ask for permission.

Questions/discussions should be asked/performed using GitHub _Issues_,
to keep the Wiki pages readable.

The repo's file system serves as limited data storage (images, documents, etc.),
and may also contain code examples and small tools.
Big applications/projects belong in their own repositories.
