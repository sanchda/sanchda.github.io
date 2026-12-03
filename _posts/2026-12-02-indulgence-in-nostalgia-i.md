---
date: 2026-12-01
title: "An Indulgence in Nostalgia, Pt I"
tags: systems-programming, compilers, emulation, web
---

Let's quote famous comedians because we lack our own originality and must therefore rely on fixtures of our shared culture to inspire engagement.
> I don't want fancy things,
> or fancy-schmancy things.
> I don't even want fancy-schmancy-wancy things,
> or fancy-schmancy-take-a-trip-to-Francey things.
> What I want,
> is wasting your time
> and mine.

Anyway.
I switched up how this blog is hosted.
Basically, I now just author .md content and it gets displayed as a static site.

Oh, and I also wrote a full 8086-like emulated CPU with its own DOS, a special graphics mode, an assembler, linker and C compiler.
There are, naturally, monuments to excess: a fully-functional Markdown viewer/editor in the style of WordPerfect 5.1.
You can check it out now with the navigation links at the top of the page.

This article is not a how-to-guide on building the same kind of thing yourself.
For me, it came together from a bunch of spare parts I had lying around.
BUT, I do want to talk about those parts and some of the things that came before them.


## Round Up to your Next Feature
One of the things I find in my own life as a corporate programmer is that solving a problem with technology becomes a little bit like building a bridge.
Given enough time, effort, and money, almost anyone can solve any given problem.
It may not be "the best" solution, it may not be a "scalable" solution, it may be rough and have its own issues and defects, but it is essentially true that _problems can be solved_.
However, it takes a considerable amount of skill and experience to just *barely* solve a problem.

These experiences don't do me a lot of good for the few instances where, in my own free time, _I_ am the problem.

POV: here you are, writing an article about statsd clients with the goal of investigating kernel and receiver-side buffering under realistic load conditions.
You realize you've been hosting this static site out of GitHub for years.
A good run, and if it ain't broke... but is it time for a change?
How about: a simple static site viewer that renders markdown, but also views things in a way that looks like an old-school DOS word processor?
OK, easy enough.

You play around with it for a while and it starts to look fine.
Render into a VGA-ish font, support function keys and shortcuts, have a file list, a split view (rendered/source), even add menus.
But then, in a moment of weakness, you make a terrible mistake.
The worst mistake.
Reading comprehension accidentally happens, then dominoes into a thought.

This "exit" menu could say "Exit to DOS..."
What would that imply?

So you add a simple terminal viewer.
Now you can see the directory layout of the site and open articles directly.
Create a kinda/sorta filesystem, allowing users to edit documents in their browsers and create new files.
Oh wait, terminal has to have a few easter eggs, right?
How about we add a new filesystem mode that encrypts files and give the user some breadcrumbs for accessing a secret file?
A flash of memory, hackthissite.org used to have some great steganographic tests.
Let's add the old `DEBUG` utility!

You implement `DEBUG`, and in the doing learn a bit more about WASM (WebAssembly, the bytecode your browser is running underneath all of this).
But it feels wrong?
Looking at a WASM dump is cool and all, but navigating "in-system" (the pretend terminal) is hard when almost everything is just WASM data.
How could you do better?

Here's the "ought" again.
In broad strokes, society knows how to solve this problem, and you even have some of the pieces.
You want a machine that _acts_ like a real machine--use an emulator.
But emulated hardware is just fake silicon; to interact with it you at least need an assembler.
Ah, but what about a compiler?
A shell!
An _optimizing_ compiler and a linker?
A word processor?
Graphics?

## Downloading a Computer
Let's think about an 8086 for a minute and figure out where to hide the smoke and mirrors.

In 1971, Intel released the 4004--the CPU part of the MCS-4 family (paraphrasing the joke: a 4-bit processor fabricated by a 2-bit company that can't stand 1 bit of competition).
Naturally, an 8-bit design would be called the 8008 (released in 1972).
In 1974, the 8080 was released--also an 8-bit processor, so the numbering just swapped some digits around (lysdexics of the world, untie).
The 5-volt version of the 8080? 8085 in 1976.
This all means that the 16-bit version of the 8086, with various considerable improvements, has to be...?
That's right, the 8086 (8085+1), which came out in '78 (not in '86, as some seem to believe).

I've [written about it before](https://david.kurchez.com/blog/memory-mapping/).
The 8086 is no 6502, but it's still a neat piece of kit.
It's a device with 16-bit registers (arithmetic), but its bus interface would recognize 20-bit addresses--up to 1MB!
Hm!
This has significant implications for addressing, how does it work?
Well, each address would specify a **segment** and an **offset**.

Any physical address combines the segment and the offset--left-shift segment by four bits, add the offset.
So, for instance, 1234:0010 and 1235:0000 are the same address, which is _fun_.
There aren't a lot of practical cases where this matters, but as someone who still twiddles bits, it's fun to recall that representationally distinct addresses might refer to the same physical memory.

The presence of segments means a few things, but notably that the 8086 exposes four "segment registers" out of both necessity and convenience.
Role descriptions below are my own, although they roughly align with Intel's docs.

Register|Role
--------|----
CS      | Code Segment; implies the segment used by the IP (instruction pointer)
DS      | Data/Default Segment; usually the one implied if no other is
SS      | Stack Segment; indicates which segment the stack is in
ES      | Extra Segment used for certain instructions

In addition,

Registers|Role
---------|----------
AX, BX, CX, DX | General-purpose registers
AH, BH, ...    | Just the high bytes of the above
AL, BL, ...    | We go low
SP, BP, SI, DI | stack and base pointer, and the source/dest indices (no detail provided here)
IP             | Instruction Pointer

And some flags--this is actually FLAGS, a 16-bit register, but I think they're mostly thought of as their own thing

Flag|Role
---|-----
CF | Carry flag (i.e., addition spills out of bit 15, or bit 7 for bytes; also a subtraction's borrow)
PF | Parity (the low byte contains an even number of set bits)
AF | Aux carry (carry/borrow crosses bits 3 and 4, this is mostly for decimal-adjust ops)
ZF | Zero; the result was zero
SF | Sign; copies the top bit (bit 15 for a word-register, bit 7 for a byte-register)
OF | Overflow (signed)
TF | Trap (control flag); single-stepping mode
IF | Interrupt (control flag); whether the CPU accepts maskable external interrupts
DF | Direction (control flag); which direction for certain string functions

All right, so that's a chunk of the physical hardware, but let's talk about how it works.
First of all, the 8086 has the concept of an "interrupt."
It has 256 interrupts (numbers `00h` through `ffh`) and the user/OS are expected to set up an interrupt table starting at (physical address) `0h`.
Each table entry is just a segment/offset pair for the handler to that interrupt.
That's two 16-bit words, so the entry for interrupt `n` is at `4n`.

Interrupts could be triggered in a number of ways.
User code can trigger an interrupt.
Internal conditions (e.g., divide-by-zero or single-step) can as well.
Not surprisingly, so can hardware (we'll avoid talking about IRQs/PIC/8259A here).

Some neat details.
DOS would install its own handler in `21h`, which in turn would take a user parameter in AH and use it to resolve the desired handler--a "DOS interrupt."
This became quite a useful little interface; the same CPU mechanism.
I'll probably mention these DOS interrupts later--it's a useful system since they relate closely to syscalls.

This and a table of opcodes is basically all we need to do some real damage.
Whereas contemporary Unices perform an abundance of features and provide tools and abstractions for heavy-duty use, DOS--albeit not _completely_ trivial by any stretch--is relatively simple.
You need to implement filesystem-like interfaces, console behavior, memory allocation, program loading, the PSP (we'll get there) and calling conventions, and some other bits and bobs.
Oh, and COMMAND.COM.


## Your Wish is my COMMAND.COM
An 8086 alone isn't really enough to serve as a useful computer.
Like, you can do things--you can write an application that bootstraps the system, handles IO, etc, etc.
But when you add enough services, like memory allocation, console I/O, a definition for what a "program" is and how to load it, your "application" is what we call an "operating system (OS)."
Once you _have_ an OS, you still need to interact with it.

If you think of the hardware as the central part of a computer, and the "OS kernel" (or just "kernel") as the layer of software around that, then you might imagine one more layer yet which in turn wraps around the OS.
This is known as a "shell."
COMMAND.COM is a shell.
Shells, as it happens, are useful.

When an application runs inside of an OS, it can call OS faculties.
For instance, a DOS application can call interrupt `21h` to write text to the screen, `10h` to draw directly through the BIOS, as well as other tiny miracles.
Ignore the question of where applications _come from_.
You can imagine a setup (indeed, this was a popular early way of doing things) where applications come from "somewhere else" and you ultimately just run them in DOS somehow.

This is pretty annoying, since it limits how dynamic and useful the computer could be.
We could have an application that interprets simple commands and can call the appropriate interrupt(s) on behalf of a user.
It would let them call _other_ applications and set up the environment.
When people think of the act of "interacting with a computer" (not a particular application), this is the category of experiences that probably come to mind.

Let's break down one such interaction.
1. User types `CC HELLO.C` and hits return or enter or whatever
2. COMMAND.COM is induced to read and parse the line
3. It finds `CC` as a program
4. It asks DOS to load and execute `CC` (interrupt `21h` function `4Bh`)
5. DOS sets up `CC` and runs it (with some parameters)
6. CC does _something_ and eventually exits, yielding control back to COMMAND.COM which prints another prompt

All right.
There are a few consequences which aren't obvious to those who don't do low-level systemsy things, but we can sketch out some details.
* Write an 8086 emulator
* Provide the basic DOS interrupts needed for this emulation
* Write a simple assembler
* Write a simple C compiler; we could write everything in asm, but, eh
* If we have a C compiler, we can also have a LIBC
* Implement COMMAND.COM in a kinda/sorta interface-conformant way
* Implement other applications as needed


## Construo ex Nihilo
Our goal is to start building the tools which would enable the system running on this 8086 emulator to be _built_ on this emulator.
One of the first pieces of tooling we'll need for that goal is an assembler, which we can talk about now but cover in greater detail in Pt II.

At a high level, an assembler just takes a textual description of CPU instructions and turns it into the actual bytes a CPU can execute.
It isn't necessarily a 1-1 process!
An assembler might do symbolic substitution and it might expand things.
It would even be acceptable to write bytes which are somehow necessary for a program loader but aren't articulated in any part of a program's control flow.

There are a few complications
* Unless you write the assembler directly in machine code, you need to figure out how to bootstrap it
* Assemblers, especially macro assemblers, typically require multiple passes to reify symbolic and real addresses
* Once you have the machinery for an assembler, a macro assembler is nice and not _that_ much more work

Once you have an assembler, you might be able to use that assembler to assemble the assembler.
If you don't, then you have a couple of options.
One is to write a weaker assembler entirely in machine code, which is arduous.
The other is to bootstrap--use some other existing tool, somehow, to build your assembler at least once and after that you're set.

The viability of different options depends entirely on one detail: aside from *code*, what does a file need to have in order to be an executable?
We have to talk about executable file formats.


## An Express Tour of Some Executable Formats
A compiled program-as-a-file consists of up to three kinds of things.
You have code; opcodes and their operands.
There is often static data, such as strings, numerical constants, or even structs.
And then there is the control metadata which explains various aspects of the program-as-a-process to the kernel's loader.
Let's talk about this third thing a bit.

You may have had the misfortune of learning about ELF (Executable and Linkable Format), the executable format used in contemporary Linux.
This format was introduced around 1989 with System V Release 4 (currently Wikipedia's infobox notes 1998, which is not correct).
Before ELF was COFF, the Common Object File Format, first used in 1983 within Unix System V.
COFF formed the basis of PE32 in the Windows ecosystem, with Windows NT 3.1; it replaced the NE (New Executable) format.

NE has strictly archaeological significance, but it has some cool properties.
For instance, every NE file actually starts with an MZ (the previous DOS format, so named for its magic bytes, the initials of its creator) file header, which points to the real NE header.
This is actually also true for PE as well.
The MZ header is used in both NE and PE to force DOS-mode execution to run a stub that prints something like, "This program requires Microsoft Windows." (NE) or "This program cannot be run in DOS mode." (PE).
MZ, being the "DOS format" of the era of concern, is something we need to think about.

Broadly speaking, for the kind of DOS ecosystem we want to emulate, there were two executable file formats: MZ and COM.
CP/M, an OS available for the 8080, was using a flat, simple, COM format since 1974.
If you used MS-DOS, you may have at least heard of COMMAND.COM.
Let's talk about what that .COM even means.

### Interlude, Panic at IBM
You may have heard this before, but since the history is kind of fun, put up with my bad retelling for a minute.
In 1978, the Intel 8086 is released and vendors start moving to support the new hardware.
One of those vendors is Seattle Computer Products, which started releasing Intel-based boards in 1979.
Although CP/M was released on the 8080 in 1974 by Gary Kildall, by 1980 there was still no CP/M for the 8086.

Selling a platform without a mainstream OS is a bit of a problem for a hardware vendor, so what's Seattle Computer Products to do?
Write your own!
From about April to August of 1980, Tim Paterson at SCP implements QDOS (also known later as 86-DOS), deliberately reproducing the CP/M programming interface so as to make mechanical translation of 8080 ASM into 8086 ASM possible.
Part of this reproduction includes COM.

Meanwhile, things are heating up at IBM.
We have Apple (which is still Apple), Tandy (now RadioShack), and Commodore (bankrupt in 1994) all establishing increasingly powerful, lucrative positions in the home computing market.
Up until this point, IBM relied on big, powerful, vertically-integrated platforms to compete in the enterprise market, but they realized they didn't have 5 years to wait.
Instead of brewing their own hardware, IBM would use the 8088 (not the 8086 _exactly_, but whatever), a little company called Microsoft would supply the userspace toolchain (BASIC and compilers), and Digital Research would supply the OS, which was to be a CP/M.

Accounts vary, but for some reason things between Digital Research and IBM didn't work out.
Microsoft stepped up to supply the OS, but it didn't exactly have one handy.
Fortunately, Microsoft's 8086 BASIC was actually demoed on the SCP 8086 hardware, so they knew about QDOS/86-DOS.
MS licenses (and later purchases outright) 86-DOS, massages it into PC DOS (MS-DOS!), and keeps the COM format.

## A Tale of Two Headers
Let's investigate a simple "Hello, World!" ASM application.
By the way, the examples below build and run right in the DOS layer in this site--you can test them out yourself!

### COM
Here's something that could have been bundled with early PC DOS in, say, 1982.
(But not really because this is NASM syntax, which is what my ASM uses, instead of the MASM syntax of the era).
```
ORG 100h

MOV DX, MSG
MOV CL, 9        ; function 9 of the CP/M compat layer
CALL 5           ; hook into CP/M interface
RET

MSG: DB 'Hello$' ; Dig that $-terminator
```

OK, so what do we have here?
The first line does not translate to machine code.
`ORG 100h` specifies the **origin** of the resulting file, requesting that all offsets get `100h` added to them.
Why?
Well, CP/M had a zero page (256 byte blocks here), which held a bunch of different useful things.
Syscall trampolines, various handlers, RST vectors, and even passed commandline parameters.
This means the user code couldn't get loaded into that first page, and thus had to assume it would start on the second page.
DOS kept the same idea, just called it the PSP (Program Segment Prefix).
Telling the assembler `ORG 100h` would make it write addresses with that offset in mind.

One sidenote.
In the CP/M upon which DOS was based, `100h` indicated an absolute address since there were no segments, and the addresses perceived at time of execution were untranslated when consumed by the CPU.
In DOS on the 8086/8088, the offset `100h` could be relative to *whatever* segment DOS picked, without being relocated.
Segmentation makes it possible for addresses to be a bit more abstract and flexible.

`MOV DX, MSG`.
This moves the pointer to the block of data holding `MSG` to the `DX` register.

`MOV CL, 9`.
This moves 9 into the `CL` register.
The significance of this operation is opaque for now.

`CALL 5`.
*This* is a CP/M compatibility interface, residing in the PSP.
A `CALL` is really just a jump with some extra state management.

So, we jump to `5h`, which contains a single far call: `CALL FAR F01D:FEF0`.
This is subtle, so check out the addressing:
```
05h 9A
06h F0
07h FE
08h 1D
09h F0
```
`9A` is the far call opcode, followed by the offset and then the segment.
The 8086 is little-endian--the low byte of a word comes first--so `F0 FE` is `FEF0h` and `1D F0` is `F01Dh`.
So the far call is going to take us to `F01D:FEF0` which is `F01D0h + FEF0h = 1000C0h`.
This is above the 1M ceiling, so we wrap to `C0h` (that's `4 * 30h`), where the slot for `INT 30h` has been overwritten with a far jump to the CP/M dispatcher (five bytes, so it even spills one byte into `INT 31h`'s slot).
The dispatcher sets `AH = CL` (this is related to that operation we called opaque earlier), then does the equivalent of `INT 21h` and ultimately returns to `108h`.
Function 9, by the way, prints the `$`-terminated string at `DS:DX`--hence `MSG` in `DX`, and hence the `$`.

Why the weird address, though?  Well, the bytes of the PSP can do double-duty.  In addition to `5h`-`9h` being a command, `6h` and `7h` are also the field CP/M programs read as their memory limit. `FEF0h` (65,264 bytes or just under 64k) is a reasonable amount, and thus `F01Dh` was _chosen_ to make `F01D:FEF0` wrap around to `0:00C0`.
Not a bad trick!

`RET`
Finally, returns to `PSP:0` which just calls `INT 20h` to close the program.
Why `PSP:0`?
Before starting a COM file, DOS pushes a `0000` onto the stack, so a plain `RET` pops it and jumps right there.

It's worth thinking for a minute about this CP/M compatibility thing.
Just like today, programmers, hackers, and enthusiasts of all kinds were copying code.
Many times, in fact, entire BASIC or even ASM dumps were printed in magazines, and people would type them in character-by-character.
Indeed, there were even 8080->8086/8088 machine translation programs to assist in this process.
Compatibility with the CP/M interface wasn't merely an implementation convenience, it actually unlocked a huge amount of code on the platform.


### The Results
This is going to be a little bit circuitous, but I'm going to use my existing infrastructure and systems to talk through the result of building the code from the section above.

Let's check it out!
```
C:\>cd DEV\HELLO
C:\DEV\HELLO>ASM HELLO.ASM
C:\DEV\HELLO>DEBUG HELLO.COM
-d
2A46:0100  BA 09 01 B1 09 E8 FD FE-C3 48 65 6C 6C 6F 24 00  .........Hello$.
2A46:0110  00 00 00 00 00 00 00 00-00 00 00 00 00 00 00 00  ................
2A46:0120  00 00 00 00 00 00 00 00-00 00 00 00 00 00 00 00  ................
2A46:0130  00 00 00 00 00 00 00 00-00 00 00 00 00 00 00 00  ................
2A46:0140  00 00 00 00 00 00 00 00-00 00 00 00 00 00 00 00  ................
2A46:0150  00 00 00 00 00 00 00 00-00 00 00 00 00 00 00 00  ................
2A46:0160  00 00 00 00 00 00 00 00-00 00 00 00 00 00 00 00  ................
2A46:0170  00 00 00 00 00 00 00 00-00 00 00 00 00 00 00 00  ................
```

First of all, note that `DEBUG` dumps starting at `100h` for the reasons we specified above.
It doesn't have to though, let's investigate the PSP's far call we read about earlier
```
-d 5 l 5
2A46:0005  9A F0 FE 1D F0                                   .....
```

Neat!
Anyway.
Back to the COM file.
Let's manually disassemble this a bit.
```
2A46:0100  BA 09 01 B1 09 E8 FD FE-C3 48 65 6C 6C 6F 24 00  .........Hello$.
```
Well, actually we can do better :).

```
C:\DEV\HELLO>DEBUG HELLO.COM
-u 100 l 9
2A46:0100 BA0901        MOV     DX,0109
2A46:0103 B109          MOV     CL,09
2A46:0105 E8FDFE        CALL    0005
2A46:0108 C3            RET
```
Pretty clean, right?
Before we get into anything, note that the disassembly and the dump line _right_ up.
I called this section, "A Tale of Two Headers."
But, COM doesn't have a header--it's a gentleman's agreement with the OS and nothing more.

Looking back at the code, what's up with that `CALL`?
The left-hand side is `FDFE` (little-endian, so really `FEFDh`), not `0005`.
`E8` (`CALL`) takes a distance, not an absolute address.
You _could_ think of `FEFDh` as a negative number in two's complement (`-103h`).
You could also think of `FEFDh` such that `FEFDh + 108h = 1_0005h`, which after wraparound is `5h`.
Same thing.

### What's in a Segment?
The word "segment" can mean the 16-bit value in `segment:offset` form (shifted left four bits) that go in a segment register, such as `CS`.
It can also relate to a high-level organizational concept in assembly language.
Since this structure is carried into the way the bytes (code and data) are organized in a file and in memory, it also describes the major components of a program's layout.

In assembly language, the statement `SEGMENT _TEXT` just means, "the bytes after this line belong to a bucket called `_TEXT`."
After the assembler does its thing, the linker will collect those buckets (gluing together same-named `PUBLIC` ones should there be repeats across .asm files).
It then lays out these segments in the program, starting them on 16-byte boundaries (by default).
A 16-byte chunk is called a _paragraph_.
Evidently--opposite to my own inclinations--to _someone_, 4 words was enough for a paragraph.

Because a bucket starts on a 16-byte boundary, there exists an 8086 segment which can refer to this address with an offset of `0h`.
Therefore, the first byte of the bucket coincides with the first byte of a _segment_ (in the first sense above).
Thus a segment (data) can be referred to by a segment (register).
With this, it's easy to conflate the two concepts, taking the precise definition if needed from context.

Sometimes you want to be able to refer to multiple segments in code, but have them roll up into the same segment in memory.
A *group* (like `DGROUP`) is a combination of segments (buckets) that are bundled together into one segment.
This allows, for example, one value of `DS` to reach all their data.
Offsets are then counted from the start of the group rather than from within each bucket (and the whole group has to fit in 64K).

When a program is organized to use one segment for code and one group called `DGROUP` for data and stack, that layout is known as the "small model."
This was a typical layout for C compilers of the era.

On the other hand, what we saw with our COM example is an entire program that fits within a single 8086 segment.
This is the "tiny model," comprising the PSP, all code, and all data in a single 8086 segment.

Going through the MZ example, we'll see how the tiny model allows certain things that don't apply in the small model.
Notably, we lose the ability to `CALL 5` into the CP/M shim in the PSP, since the PSP is no longer in the code segment.

### Again, with Feeling
So, we just learned that in the COM universe, a COM file is pretty much just straight machine code.
Since an MZ file can hold more than one segment, it requires metadata (header) to describe its layout; so MZ can't be "just code."
Let's see how these learnings hold up against a real example.

Although MZ is the format, the extension of these is canonically `.EXE`.
Moreover, because extensions are a generally weak form of identity, in DOS it wasn't impossible for `.COM` files to actually be MZ-format under-the-hood.

Check out hellomz.asm:
```
; This creates an object file which LINK can use to make an MZ executable.
; Check BUILD.BAT for some more details.
; You may notice this doesn't use the CP/M CALL system--that's for reasons!
SEGMENT _TEXT PUBLIC CLASS=CODE
..start:

MOV AX, DGROUP          ; the data's segment, DOS fixes as it loads
MOV DS, AX              ; DS is the PSP at the start, not the data
MOV DX, MSG WRT DGROUP
MOV AH, 9               ; function 9, which is the console writer
INT 21h
MOV AX, 4C00h           ; end, ERRORLEVEL 0
INT 21h

; Here we define a segment, _DATA, of class DATA, which contains a MSG.
; Then we define a group, DGROUP, and assign _DATA to that group.
; The small model requires a DGROUP to associate to the stack.
SEGMENT _DATA PUBLIC CLASS=DATA
MSG: DB 'Hello$'
GROUP DGROUP _DATA
```

First of all, you'll notice this is quite involved compared to the easier COM example.
Not only are we specifying groups and segments (which perhaps you expected), but we're also building a different *type* of thing (an object file!) altogether.
Let's break down what's going on here.

`SEGMENT _TEXT PUBLIC CLASS=CODE`.
No `ORG 100h` this time!
In MZ, we describe which segment the code and data belong to; the linker and DOS have to figure out exactly where that somewhere is.
`_TEXT` and `CODE` are just period-appropriate names; you can change them to whatever.
`PUBLIC` designates how segments get combined if different files have the same one.
`CLASS`, surprisingly, mostly just determines order; code segments come before DGROUP.

`..start:`.
A COM file starts at `100h` out of convention; once a file is opened, it's pretty clear to the OS where to begin execution.
An EXE file doesn't have a "default" starting offset, so it needs to offer a level of indirection.
This label communicates to the linker what that start point is.

`MOV AX, DGROUP` and `MOV DS, AX`.
Surprisingly, this is significant.
In the COM file there was one segment, so `MSG` was just an offset and DS already pointed at the right place.
Now, DS starts out pointing at the PSP, and nobody knows the data's segment until DOS loads the program; we need to identify that segment and load the segment register ourselves.
Fortunately, assembly language gives us the syntax whereby the OS will fill in a value at load-time so that at runtime we have the value for the segment we are now calling `DGROUP`.
Astute readers will question why we don't just `MOV DS, DGROUP`; you can't load an immediate value straight into a segment register, so we need the `AX` detour.

`MOV DX, MSG WRT DGROUP`.
There are a few possible contexts for `MSG`; what we want is the relative offset from the start of the group (i.e., the 8086 segment).
Since the `DGROUP` segment address is already loaded into `DS`, `MSG WRT DGROUP` is what we need to get that offset.
(`WRT` -> "with respect to")

`MOV AH, 9` and `INT 21h`.
In the COM file, we used the CP/M API in order to call function 9.
Since `CALL 5` is a direct, relative near call it has to stay inside `CS`, and since `CS` no longer shares a segment with PSP, `CALL 5` wouldn't do what we want it to do.
We wouldn't want to anyway; `CALL 5` was a shim into the DOS interrupts.
CP/M code was ported as COM files; an EXE is DOS-native, and talks to `INT 21h` directly.
Thus, we just use the native (DOS interrupt) interface.

`MOV AX, 4C00h` and `INT 21h`.
Again, COM could just `RET` into `INT 20h` at `PSP:0` since it shared a segment with PSP.
Since an EXE has its own segments, it needs to call into DOS to end it, placing the exit code in `AL`.

`GROUP DGROUP _DATA`.
A group is a bundle of segments addressed through one segment register.
The linker (LINK.EXE) requires `DGROUP`; the stack will just go right after the data, in the same segment.

### The Results, Again
Having done our code walkthrough, let's go through the build process and inspect the result.
```
C:\>CD DEV\HELLO
C:\DEV\HELLO>ASM -f obj HELLOMZ.ASM
C:\DEV\HELLO>LINK HELLOMZ.EXE HELLOMZ.OBJ
C:\DEV\HELLO>HELLOMZ
Hello
```
As you can see, ASM now creates an object file (.OBJ).
This object consists of machine code, plus fixups (IOUs, I guess) for what it couldn't know at assembly time.
The linker, LINK.EXE, scans one or more object files and organizes them in the correct way, producing an MZ-format executable.

```
C:\DEV\HELLO>DIR HELLO*.*
HELLO    COM         15            N
HELLOMZ  EXE         86            N
HELLOMZ  OBJ        155            N
```
`HELLO` and `HELLOMZ` are "pretty much" the same program, but there's a 71-byte size difference.
That's 6x inflation!
What's up with it?

```
C:\DEV\HELLO>DUMP HELLOMZ.EXE
00000000  4D 5A 56 00 01 00 01 00-03 00 80 02 80 02 02 00  MZV.............
00000010  10 28 00 00 00 00 00 00-20 00 00 00 00 00 00 00  .(...... .......
00000020  01 00 00 00 00 00 00 00-00 00 00 00 00 00 00 00  ................
00000030  B8 02 00 8E D8 BA 00 00-B4 09 CD 21 B8 00 4C CD  ...........!..L.
00000040  21 00 00 00 00 00 00 00-00 00 00 00 00 00 00 00  !...............
00000050  48 65 6C 6C 6F 24                                Hello$
```
OK, let's navigate through this.
There's more metadata than before, for one.

Offset | Bytes | Meaning
-------|-------|--------
00 | `4D 5A` | "MZ"
02 | `56 00`, `01 00` | 86 bytes in the last 512-byte page; 1 page
06 | `01 00` | 1 relocation
08 | `03 00` | header is 3 paragraphs (48 bytes)
0A | `80 02`, `80 02` | request `280h` extra paragraphs (10 KB), as both the minimum and the maximum
0E | `02 00`, `10 28` | SS:SP = `0002:2810`, segment relative to wherever DOS loads the image
14 | `00 00`, `00 00` | CS:IP = `0000:0000`, address of `..start`
18 | `20 00` | specify that the relocation table starts at 20h
20 | `01 00 00 00` | relocation: the word at `0000:0001`

From there to `30h` it's just padding.
(I skipped a checksum at `12` and an overlay number at `1A`; both are zero).
The code starts at `30h`, look at its first instruction: `B8 02 00`, `MOV AX,0002`.
That `0002` is where LINK decided to put DGROUP.

The code is 17 bytes, which rounds up to two paragraphs, so the data lands 2 paragraphs after the code (you can see it at `50h`).
Two paragraphs *after what*, though?
LINK can't know that.
Instead, it records where that word lies (`0000:0001`) in the relocation table and leaves the rest to DOS.

Fun aside: `DUMP HELLOMZ.OBJ` shows the same instruction as `B8 00 00`--the operands are placeholders.
Assemblers also sign themselves; originally when I implemented things, I had ASM write `The Netwide Assembler 3.02` so that I could assert byte-for-byte parity with NASM.
I took that out once I had my own de novo tests, as one does.

Let's actually run this under `DEBUG` to gain a little bit more insight into its runtime properties.
By the way, we haven't talked about the flags from the intro--`NV UP EI...`; here they are!
```
C:\DEV\HELLO>DEBUG HELLOMZ.EXE
-r
AX=0000  BX=0000  CX=0056  DX=0000  SP=2810  BP=0000  SI=0000  DI=0000
DS=2A46  ES=2A46  SS=2A58  CS=2A56  IP=0000   NV UP EI PL NZ NA PO NC
2A56:0000 B8582A        MOV     AX,2A58
```
The PSP is at `2A46`, the same place `HELLO.COM` got.
But `CS` is `2A56`!
One of the beautiful things about MZ is that it defers placement to a load-time collaboration with the OS.
DOS put the code `10h` paragraphs (`100h` bytes) past the PSP, thereby loading the image right after the PSP (the MZ header itself isn't loaded; DOS just reads it).
Before yielding control to the application itself, DOS then walked the relocation table and added `2A56` to that word: `0002` became `2A58`.
`SS` got the same treatment, which is where the stack is.

More DEBUG shenanigans:
```
-d 2a58:0 l 10
2A58:0000  48 65 6C 6C 6F 24 00 00-00 00 00 00 00 00 00 00  Hello$..........
```
And `DS` still points at the PSP when we start, which is why the program sets it itself:
```
-d ds:0 l 10
2A46:0000  CD 20 D9 2C 00 9A F0 FE-1D F0 88 00 00 F0 2F 3E  . .,........../>
```
Do you see what's going on here?
`9A F0 FE 1D F0`, which is a familiar sequence of bytes from the COM section!
We're seeing that the PSP is still here, and the CP/M door is *still* in offset 5.
We just can't reach it with a near `CALL`.

Anyway, so that's the executable contract.
A COM file implies a single-segment layout with user code and data starting at `100h`.
It's cheap and simple, but it can't exceed a single segment.
An MZ file requires more metadata and indirection.
It defines (erm, implies) where the stack goes, how much memory it'll need, and which words need to be patched by DOS at load-time.


Sure, we use more bytes for the accounting and even the *representation* of code acquires some more boilerplate, but we unlock several exciting new abstractions.

## Intermission
We just wandered through several topics which are relevant for DOS development, both in the tiny and small models.
There were some code examples.
We saw how to write, build, and inspect different types of programs.

In Pt II we'll talk about assemblers, possibly linkers.
Pt III will go over CC0 and CC; compilers in ASM and C, respectively.
If I do a Pt IV, it will go over graphics and terminal games.

In absolute terms, these are items of minor importance for producing or understanding contemporary code or systems.
Even though we still write code on a platform which is arguably a direct-line descendant of the 8086, the prevailing memory model and the tools we have obviate almost everything here.

Nevertheless, I still find value in this conversation.
Taking apart a good system sets my heart on fire.
There's just something about peeling back the interfaces to see how different components interact with one another.
The requirements of a system-as-a-platform.
The intentionality of the prevailing design, which sits apart from the earthly implementation of the thing.

Let me set the stage a bit with another quote.

> Mathematics, rightly viewed,
> possesses not only truth, but
> supreme beauty—
> a beauty cold
> and austere,
> like that of sculpture...
> -- Bertrand Russell

Systems, despite their utility and value, are the product of constraints, intentions, and plans all together.

Systems are art.
Glory in them.
