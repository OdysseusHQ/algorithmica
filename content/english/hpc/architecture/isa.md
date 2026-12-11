---
title: Instruction Set Architectures
weight: -1
---

As software engineers, we absolutely love building and using abstractions.

Just imagine how much stuff happens when you load a URL. You type something on a keyboard; key presses are somehow detected by the OS and get sent to the browser; browser parses the URL and asks the OS to make a network request; then comes DNS, routing, TCP, HTTP, and all the other OSI layers; browser parses HTML; JavaScript works its magic; some representation of a page gets sent over to GPU for rendering; image frames get sent to the monitor… and each of these steps probably involves doing dozens of more specific things in the process.

Abstractions help us in reducing all this complexity down to a single *interface* that describes what a certain *module* can do without fixing a concrete implementation. This provides double benefits:

- Engineers working on higher-level modules only need to know the (much smaller) interface.
- Engineers working on the module itself get the freedom to optimize and refactor its implementation as long as it complies with its *contracts*.

Hardware engineers love abstractions too. An abstraction of a CPU is called an *instruction set architecture* (ISA), and it defines how a computer should work from a programmer's perspective. Similar to software interfaces, it gives computer engineers the ability to improve on existing CPU designs while also giving its users — us, programmers — the confidence that things that worked before won't break on newer chips.

An ISA essentially defines how the hardware should interpret the machine language. Apart from instructions and their binary encodings, an ISA also defines the counts, sizes, and purposes of registers, the memory model, and the input/output model. Similar to software interfaces, ISAs can be extended too: in fact, they are often updated, mostly in a backward-compatible way, to add new and more specialized instructions that can improve performance.

### RISC vs CISC

Historically, there have been many competing ISAs in use. But unlike [character encodings and instant messaging protocols](https://xkcd.com/927/), developing and maintaining a completely separate ISA is costly, so mainstream CPU designs ended up converging to one of the two families:

- **Arm** chips, which are used in almost all mobile devices, as well as other computer-like devices such as TVs, smart fridges, microwaves, [car autopilots](https://en.wikipedia.org/wiki/Tesla_Autopilot), and so on. They are designed by a British company of the same name, as well as a number of electronics manufacturers including Apple (whose M-series Macs have used Arm since the M1 in 2020 — the current generation is M5, announced in October 2025), Samsung, and the licensees of Arm's Neoverse server cores (e.g. AWS Graviton, NVIDIA Grace).
- **x86**[^x86] chips, which are still used in most Windows desktops and in a large share of servers, designed by a duopoly of Intel and AMD. The exceptions keep growing: besides Apple-silicon Macs and AWS Graviton servers, Arm server CPUs now also power large supercomputers (e.g. NVIDIA Grace-based systems in the TOP500 top 10), although as of the November 2025 TOP500 list the [current fastest supercomputer](https://www.top500.org/lists/top500/2025/11/) is El Capitan (AMD EPYC CPUs + Instinct MI300A accelerators, 1.81 EFLOPS on the HPL benchmark), followed by other x86+GPU systems. Fugaku, the Arm-based machine that led the list in 2020–2022, is no longer #1.

A third family, **RISC-V**, is also worth knowing about: it is used in embedded and niche accelerators today, and is being adopted by server and desktop vendors as well, but (as of late 2026) it does not yet have a mainstream desktop/server CPU lineup comparable to x86 or Arm.

[^x86]: Modern 64-bit versions of x86 are known as "AMD64," "Intel 64," or by the more vendor-neutral names of "x86-64" or just "x64." A similar 64-bit extension of Arm is called "AArch64" or "ARM64." In this book, we will just use plain "x86" and "Arm" implying the 64-bit versions.

The main difference between them is that of architectural complexity, which is more of a design philosophy rather than some strictly defined property:

- Arm CPUs are *reduced* instruction set computers (RISC). They improve performance by keeping the instruction set small and highly optimized, although some less common operations have to be implemented with subroutines involving several instructions.
- x86 CPUs are *complex* instruction set computers (CISC). They improve performance by adding many specialized instructions, some of which may only be rarely used in practical programs.

The main advantage of RISC designs is that they result in simpler and smaller chips, which projects to lower manufacturing costs and power usage. It's not surprising that the market segmented itself with Arm dominating battery-powered, general-purpose devices; however, the old division of labor — Arm for phones, x86 for "serious" server work, including neural-network and Galois-field calculations — no longer holds: Arm server CPUs (Graviton, Neoverse-based parts, NVIDIA Grace) run large cloud and HPC workloads, and both families now add their own wide SIMD and matrix extensions (SVE2/SME on Arm, AVX-512/AMX on x86) for exactly those calculations. In practice, "RISC vs CISC" describes ISA philosophy far more than it describes how fast or capable a given chip is — modern implementations of both decode instructions into similar internal micro-operations.

<!--

The two architectures are functionally similar, both sharing concepts such as pipelines, execution ports, and SIMD instructions, but since most readers are interested in optimizing applications for mainstream servers and desktops, we will mainly focus on x86 in this book.

-->
