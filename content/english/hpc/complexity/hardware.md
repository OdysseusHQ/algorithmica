---
title: Modern Hardware
weight: 1
ignoreIndexing: true
---

The main disadvantage of the supercomputers of the 1960s wasn't that they were slow — relatively speaking, they weren't — but that they were giant, complex to use, and so expensive that only the governments of the world superpowers could afford them. Their size was the reason they were so expensive: they required a lot of custom components that had to be very carefully assembled in the macro-world, by people holding advanced degrees in electrical engineering, in a process that couldn't be scaled up for mass production.

The turning point was the development of *microchips* — single, tiny, complete circuits — which revolutionized the industry and turned out to be probably the most important invention of the 20th century. What was a multimillion-dollar cupboard of computing machinery in 1965 could in 1975 fit on a [4mm × 4mm slice of silicon](https://en.wikipedia.org/wiki/MOS_Technology_6502)[^size] that you can buy for $25. This dramatic improvement in affordability started the home computer revolution during the following decade, with computers like Apple II, Atari 2600, Commodore 64, and IBM PC becoming available to the masses.

[^size]: Actual sizes of CPUs are about centimeter-scale because of power management, heat dissipation, and the need to plug it into the motherboard without excessive swearing.

### How Microchips are Made

Microchips are "printed" on a slice of crystalline silicon using a process called [photolithography](https://en.wikipedia.org/wiki/Photolithography), which involves

1. growing and slicing a [very pure silicon crystal](https://en.wikipedia.org/wiki/Wafer_(electronics)),
2. covering it with a layer of [a substance that dissolves when photons hit it](https://en.wikipedia.org/wiki/Photoresist),
3. hitting it with photons in a set pattern,
4. chemically [etching](https://en.wikipedia.org/wiki/Etching_(microfabrication)) the now-exposed parts,
5. removing the remaining photoresist,

…and then performing another 40-50 steps over several months to complete the rest of the CPU.

![](../img/lithography.png)

Consider now the "hit it with photons" part. For that, we can use a system of lenses that projects a pattern onto a much smaller area, effectively making a tiny circuit with all the desired properties. This way, the optics of the 1970s were able to fit a few thousand transistors on the size of a fingernail, which gives microchips several key advantages that macro-world computers didn't have:

- higher clock rates (that were previously limited by the speed of light);
- the ability to scale the production;
- much lower material and power usage, translating to much lower cost per unit.

Apart from these immediate benefits, photolithography enabled a clear path to improve performance further: you can just make lenses stronger, which in turn would create smaller, but functionally identical devices with relatively little effort.

### Dennard Scaling

Consider what happens when we scale a microchip down. A smaller circuit requires proportionally fewer materials, and smaller transistors take less time to switch (along with all other physical processes in the chip), allowing reducing the voltage and increasing the clock rate.

A more detailed observation, known as the *Dennard scaling*, states that reducing transistor dimensions by 30%

- doubles the transistor density ($0.7^2 \approx 0.5$),
- increases the clock speed by 40% ($\frac{1}{0.7} \approx 1.4$),
- and leaves the overall *power density* the same.

Since the per-unit manufacturing cost is a function of area, and the exploitation cost is mostly the cost of power[^power], each new "generation" should have roughly the same total cost, but 40% higher clock and twice as many transistors, which can be promptly used, for example, to add new instructions or increase the word size — to keep up with the same miniaturization happening in memory microchips.

[^power]: The cost of electricity for running a busy server for 2-3 years roughly equals the cost of making the chip itself.

Due to the trade-offs between energy and performance you can make during the design, the fidelity of the fabrication process itself, such as "180nm" or "65nm," directly translating to the density of transistors, became the trademark for CPU efficiency[^fidelity].

[^fidelity]: As Moore's law started to slow down, chip makers stopped delineating their chips by the size of their components — node names such as TSMC's "3nm" or "2nm", or Intel's "18A", are now generation labels, not measurements of any single physical feature. The "nm" doesn't mean nanometer anymore.

Throughout most of computing history, optical shrinking was the main driving force behind performance improvements. Gordon Moore, the former CEO of Intel, predicted in 1975 that the transistor count in microprocessors will double every two years. Transistor counts per package have indeed kept rising — a late-2026 flagship desktop CPU package contains on the order of $10^{10}$ transistors, and a data-center AI GPU such as NVIDIA's Blackwell B200 contains $2 \cdot 10^{11}$ in two linked dies — but since the end of Dennard scaling this has been achieved less by shrinking a single die every two years and more by using several chiplets, stacking memory on top of (or underneath) logic, and accepting slower density gains per generation. This observation became known as *Moore's law*.

![](../img/dennard.ppm)

Both Dennard scaling and Moore's law are not actual laws of physics, but just observations made by savvy engineers. They are both destined to stop at some point due to fundamental physical limitations, the ultimate one being the size of silicon atoms. In fact, Dennard scaling already did — due to power issues.

Thermodynamically, a computer is just a very efficient device for converting electrical power into heat. This heat eventually needs to be removed, and there are physical limits to how much power you can dissipate from a millimeter-scale crystal. Computer engineers, aiming to maximize performance, essentially just choose the maximum possible clock rate so that the overall power consumption stays the same. If transistors become smaller, they have less capacitance, meaning less required voltage to flip them, which in turn allows increasing the clock rate.

Around 2005–2007, this strategy stopped working because of *leakage* effects: the circuit features became so small that their magnetic fields started to make the electrons in the neighboring circuitry move in directions they are not supposed to, causing unnecessary heating and occasional bit flipping.

The only way to mitigate this is to increase the voltage; and to balance off power consumption you need to reduce clock frequency, which in turn makes the whole process progressively less profitable as transistor density increases. At some point, clock rates could no longer be increased by scaling, and the miniaturization trend started to slow down.

<!--

### Power Efficiency

It may come as a surprise, but the primary metric for modern CPUs is not the clock frequency, but rather "useful operations per joule," or, more practically put, "useful operations per dollar."

Thermodynamically, a computer is just a very efficient device for converting electrical power into heat. This heat eventually needs to be removed, and it's not straightforward to do when you are working with a millimeter-scale crystal. There are physical limits to how much power you can consume and then dissipate.

Historically, the three main variables guiding microchip designs are power, performance, and area (PPA), commonly defined in watts, hertz, and nanometers. Until ~2005, cost, which was mainly a function of area, and performance, used to be the most important criteria. But as battery-driven mobile devices started replacing PCs, power quickly and firmly moved up on top of the list, followed by cost and performance.

Leakage: interfering magnetic fields make electrons move in the directions they are not supposed to and cause unnecessary heating. It isn't bad by itself: to mitigate it you need to increase the voltage, and it won't flick any bits. But the problem is that the smaller a circuit is, the harder it is to cope with this by isolating the wires. So modern chips keep the clock frequency at a level that won't cause overheat, although physically there aren't other reasons why they shouldn't.

-->

### Modern Computing (as of late 2026)

Dennard scaling has ended, but Moore's law is not dead yet — it has just changed its meaning from "the same chip, twice as dense every two years" to "more transistors per package, assembled from multiple dies".

Clock rates plateaued around 5–6 GHz for short desktop boost bursts (and considerably less under sustained all-core load), but the transistor count kept increasing, allowing for the creation of new, *parallel* hardware. Instead of chasing faster cycles, designs focus on getting more useful things done in a single cycle and on spending transistors on specialized units. Instead of getting smaller, transistors have been changing shape (FinFET, then gate-all-around devices), and the "chip" itself has stopped being a single piece of silicon.

This resulted in increasingly heterogeneous architectures in which one package can contain CPU cores of two different kinds, a GPU, a neural-network accelerator (NPU), and several chiplets connected by fast on-package interconnects. A single socket does dozens of different things every cycle; a GPU or AI accelerator does the same operation on millions of data items at once.

![Die shot of an early Zen CPU core by AMD (~1,400,000,000 transistors — current cores have several times more)](../img/die-shot.jpg)

Here are some core approaches making use of more available transistors that are driving computer designs in the mid-2020s:

- Overlapping the execution of instructions so that different parts of the CPU are kept busy (pipelining);
- Executing operations without necessarily waiting for the previous ones to complete (speculative and out-of-order execution);
- Adding multiple execution units to process independent operations simultaneously (superscalar processors; current desktop cores dispatch up to about 8 instructions per cycle);
- Increasing the machine word size, to the point of adding instructions capable of executing the same operation on a block of 128, 256, or 512 bits of data split into groups ([SIMD](/hpc/simd/)). Support is now split: AMD's desktop Zen 5 executes AVX-512 over a full 512-bit datapath, Intel server Xeons also offer AVX-512 (and matrix units), while Intel's consumer Arrow Lake line dropped AVX-512 and stops at AVX2;
- Adding [layers of cache](/hpc/cpu-cache/) on the chip to speed up [RAM and external memory](/hpc/external-memory/) access time (memory doesn't quite follow the laws of silicon scaling). This now includes cache stacked in 3D: AMD's 2nd-generation 3D V-Cache places an extra cache die *underneath* the cores, giving e.g. the 8-core Ryzen 7 9800X3D 96 MB of L3 cache and the 16-core Ryzen 9 9950X3D 128 MB in total;
- Splitting a processor into multiple *chiplets* (core dies plus a separate I/O die) and connecting them inside the package, instead of one monolithic die — e.g. a Ryzen 9 9950X is two 8.3-billion-transistor Zen 5 core dies plus an I/O die, while an NVIDIA Blackwell GPU is two reticle-limit dies linked at 10 TB/s and sold as one GPU with 208 billion transistors;
- Adding multiple identical cores on a chip (parallel computing, GPUs);
- Mixing core types in one package: performance cores for bursts and many smaller efficiency cores for throughput (Intel Arrow Lake: 8P + 16E cores; Apple M-series), plus dedicated matrix/AI engines (tensor cores, TPUs, NPUs) that trade general-purpose flexibility for orders of magnitude more low-precision arithmetic;
- Using multiple chips in a motherboard and multiple cheaper computers in a data center (distributed computing);
- Using custom hardware to solve a specific problem with better chip utilization (ASICs, FPGAs, and AI accelerators such as Google's Ironwood TPUs or NVIDIA's Blackwell GPUs with HBM3e memory at up to 8 TB/s per GPU).

For scale: the current shipping desktop generation (AMD Ryzen 9000 "Zen 5" and Intel Core Ultra 200S "Arrow Lake", 2024–2026) tops out at 16–24 cores at up to 5.5–5.7 GHz boost, with DDR5 and PCIe 5.0; AMD's 2026 server line (EPYC 9006 "Venice", Zen 6) reaches 256 cores per socket with 16 DDR5/MRDIMM channels. The next desktop generations (Zen 6 Ryzen, Intel Nova Lake) were announced for 2027, so Zen 5/Arrow Lake remain the current desktop hardware as of late 2026.

For modern computers, the "[let's count all operations](../)" approach for predicting algorithm performance isn't just slightly wrong but is off by several orders of magnitude. This calls for new computation models and other ways of assessing algorithm performance. Order-of-magnitude peak throughputs in late 2026 illustrate the spread (note that the precisions differ per row — low-precision marketing numbers, especially sparse ones, are not comparable to FP64 numbers):

| Workload | Peak throughput |
|:---------|----------------:|
| Pointer chasing in scripting languages | $10^7$ per second |
| Branchy scalar code in native languages | $10^8$ |
| Branchless scalar code, single core | $10^9$–$10^{10}$ |
| Single-core SIMD (FP32, AVX-512) | $\sim 10^{11}$ |
| Desktop CPU, all cores (FP32 vector) | $\sim 10^{12}$ |
| Phone/laptop GPU (FP32) | $\sim 10^{12}$ |
| High-end discrete GPU (FP32, e.g. RTX 5090) | $\sim 10^{14}$ |
| AI accelerator, one GPU (FP8 tensor, dense) | $\sim 10^{15}$ |
| "#1 supercomputer" (FP64, HPL): El Capitan, Nov 2025 | $1.8 \cdot 10^{18}$ |
| AI superpod (FP8, e.g. 9,216-chip TPU Ironwood pod) | $\sim 10^{19}$ |
