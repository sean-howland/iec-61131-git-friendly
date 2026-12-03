## What?

This is kind of weird. IEC 61131-3 is effectively the industry standard for automation controls across various fields and companies.
The frustrating thing about this... "language" is that basically every company's platform exports projects and files as a proprietary format that, in my experience, is in no way friendly with modern version control systems like git.
This repository is meant to be my best efforts to create a loose structure at how this could be achieved. The goal is to not recreate IEC 61131-3 from scratch, nor to act as some proposal for how it should evolve.
Instead, the goal is simply to demonstrate that this is possible, and to provide some concepts as to how it could be achieved.

The end-goal is to include the following functionality in the general concept:
- File "formats" for Ladder Logic and Structured Text that can be readily commited via a version control system of your choice.
- Data structures for example connection types like DNP3 and MODBUS to demonstrate how one could organize this data in a coherent way.
- Behaviors that mimic existing fundamentals in IEC 61131-3, such as variable definitions per-program as well as globally.

I must reiterate: **the end goal is not to design a brand new, functional implementation of IEC 61131-3.** My only goal is to demonstrate that it is possible for a company to create an exporting/importing system with their IDE that is friendly to using tools like git if desired.

Consider this project a reference design guide for someone else to take and extend, refine, or just use as a conceptual starting point for their own implementation.

## What'll be needed?

Part of the struggle with this project is that there are a myriad of different things that can exist within IEC 61131-3, and a variety of different "extensions" of the platform by different companies. Things such as custom modules from each company to what protocols are supported, how they get mapped, etc. is fairly unique per manufacturer.
So, I intend to devise a theoretical method to handle file structures and formatting to be generic yet extensible. If a protocol is similar to another, ideally it should be structured similarly at its core. Protocols that are too different need to be handled uniquely due its quirks.
This will likely create a variety of different mappings for how to define each protocol, its communication to a different device or broadcast, and the many ways things can be structured.
The way one would define a DNP3 connection on a device will differ from a MODBUS connection; but the end goal is for the overall structure to *feel* similar at its core.

There is also the matter of how you can program IEC 61131-3. The common implementations I have seen support at least Ladder Logic and Structured Text. Continuous Flow-Charts exist and I have seen used, but not with the frequency of the other two; thus, CFCs will be considered a bit of an afterthought at first.
Structured Text will be straightforward, I could adapt the many existing file formats for code into a new one that handles Structured Text hightlighting. The struggle will be with Ladder Logic - programming that way is done much more graphically, yet it still needs to be translated into some equivalent of ST. This will take much more work to find some general design consideration, but I do believe it should be possible.
The closest analog I could think of for Ladder Logic would be to translate each rung into an individual function of sorts, with common metadata stored in a concise way, that can be read in Structued Text and theoretically modified that way, but be graphically displayed and manipulated with Ladder Logic. I will not be creating a graphical implementation for what that will look like; my focus will be on what the file format could theoretically contain to make it happen.

## Licensing

While currently licensed under GPL-V3, this project is meant to serve as a conceptual starting point for anyone else to run away with. I don't expect any company to even think of touching this base version and expect to be forced to provide source for their implementation of these concepts if they lean a little too much on my design, which I don't expect to ever be picked up.
However, all I do ask is a bit of recognition from fellow automation engineers who appreciate the ability that version control provides to this realm that, in my opinion, could truly benefit from it.

I'm not talking monetary, as once this concept is mostly done, it's not going to change unless I add additional thoughts to protocol mappings. I just want you to think of me for coming up with this nonsense that I don't think anyone else has bothered to try designing.
