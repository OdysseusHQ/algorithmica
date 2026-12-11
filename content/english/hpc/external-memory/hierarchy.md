---
title: Memory Hierarchy
weight: 1
---

Modern computer memory is highly hierarchical. It consists of multiple *cache layers* of varying speed and size, where *higher* levels typically store most frequently accessed data from *lower* levels to reduce latency: each next level is usually an order of magnitude faster, but also smaller and/or more expensive.

![](../img/hierarchy.png)

Abstractly, various memory devices can be described as modules that have a certain storage capacity $M$ and can read or write data in blocks of $B$ (not individual bytes!), taking a fixed time to complete.

From this perspective, each type of memory has a few important characteristics:

- *total size* $M$;
- *block size* $B$; 
- *latency*, that is, how much time it takes to fetch one byte;
- *bandwidth*, which may be higher than just the block size times latency, meaning that I/O operations can "overlap";
- *cost* in the amortized sense, including the price for the chip, its energy requirements, maintenance, and so on.

Here is an approximate comparison table for commodity hardware in late 2026 (per-core figures for caches; bandwidths are peak/theoretical, real programs achieve less):

| Type | $M$             | $B$ | Latency       | Bandwidth                  | Relative cost |
|:-----|:----------------|-----|---------------|----------------------------|---------------|
| L1   | 10K–100K        | 64B[^line] | ~1ns (3–5 cycles) | $10^2$G/s per core | - |
| L2   | 0.5M–3M/core    | 64B[^line] | ~3–5ns        | $10^2$G/s per core | - |
| L3   | 4M/core typical, up to ~100M stacked | 64B[^line] | ~10–20ns | $10^2$G/s shared | - |
| RAM (DDR5) | GBs desktop, TBs server | 64B[^line] | ~100ns | ~90G/s desktop (2 channels), $10^2$–$10^3$G/s server (12–16 channels) | $$$ |
| SSD (NVMe, PCIe 5.0) | TBs, up to tens of TB | 4K | ~10–100µs | ~14G/s sequential | $$ |
| HDD  | TBs             | -   | ~5–10ms       | ~0.25G/s sequential | $ |
| S3   | $\infty$        | -   | 10–100ms      | network-bound[^S3] | $ |

[^line]: 64 bytes on x86 and most Arm servers; Apple silicon uses 128-byte cache lines.
[^S3]: Cloud storage typically has [multiple tiers](https://aws.amazon.com/s3/storage-classes/), becoming progressively cheaper if you access the data less frequently.

In reality, there are many specifics about each type of memory, which we will now go through. Two things stand out compared to a few years ago: cache sizes have grown (a current Zen 5 desktop core has a 48K L1 data cache, 1M of private L2 and 32M of L3 shared per 8-core chiplet — up to 128M of L3 with 3D V-Cache), and bandwidth has grown much faster than latency, especially for storage (PCIe 5.0 NVMe drives sustain ~14 GB/s sequential reads) and for accelerator memory (HBM3e on a data-center GPU delivers up to 8 TB/s — a level of the hierarchy that exists mainly on GPUs/TPUs, between cache and host RAM).

### Volatile Memory

Everything up to the RAM level is called *volatile memory* because it does not persist data in case of a power shortage and other disasters. It is fast, which is why it is used to store temporary data while the computer is powered.

From fastest to slowest:

- **CPU registers**, which are the zero-time access data cells CPU uses to store all its intermediate values, can also be thought of as a memory type. There is only a limited number of them (16 "general purpose" ones on x86-64, 31 on AArch64), and in some cases, you may want to use all of them for performance reasons.
- **CPU caches.** Modern CPUs have multiple layers of cache (L1, L2, often L3, and rarely even L4). The lowest layer is shared between cores and is usually scaled with their number (e.g., a current 8-core desktop chiplet has around 32M of L3 cache, and models with stacked 3D V-Cache reach ~100M).
- **Random access memory,** which is the first scalable type of memory: nowadays you can rent machines with several terabytes of RAM on the public clouds. This is the one where most of your working data is supposed to be stored.

The CPU cache system has an important concept of a *cache line*, which is the basic unit of data transfer between the CPU and the RAM. The size of a cache line is 64 bytes on most architectures (128 bytes on Apple silicon), meaning that all main memory is divided into blocks of that size, and whenever you request (read or write) a single byte, you are also fetching all its cache line neighbors whether your want them or not.

Caching on the CPU level happens automatically based on the last access times of cache lines. When accessed, the contents of a cache line are emplaced onto the lowest cache layer and then gradually evicted to higher levels unless accessed again in time. The programmer can't control this process explicitly, but it is worthwhile to study how it works in detail, which we will do [in the next chapter](/hpc/cpu-cache).

<!--

Caching is done not with a separate chip, but is embedded in the CPU itself. There are also multi-socket systems that support installing multiple CPUs in the motherboard. In this case, they have separate caching systems, and more over, each socket often becomes *local* to a certain part of the main memory and thus has increased latency (~100ns) for accessing locations outside of it. Such architectures are called NUMA ("Non-Uniform Memory Access") and used as a way to increase the total amount of RAM. We will not consider them for now, but they will become important in the context of parallel computing.

There are other caches inside CPUs that are used for something other than data. Instructions are fetched from memory roughly the same way that the data is fetched, so it is important not to wait for the instructions to load. For this reason, CPUs also have *instruction cache*, which, as the name suggests, is used for caching instructions that are read from the main memory. Its size and performance are about the same as for the L1 cache, and since it is not large, it makes sense to make binaries small in size so that the CPU does not "starve" from not being to fetch instructions in time.

-->

### Non-Volatile Memory

While the data cells in CPU caches and the RAM only gently store just a few electrons (that periodically leak and need to be periodically refreshed), the data cells in *non-volatile memory* types store hundreds of them. This lets the data persist for prolonged periods of time without power but comes at the cost of performance and durability — because when you have more electrons, you also have more opportunities for them to collide with silicon atoms.

<!-- error correction -->

There are many ways to store data in a persistent way, but these are the main ones from a programmer's perspective:

- **Solid state drives.** These have relatively low latency on the order of tens of microseconds ($10^4$–$10^5$ ns; PCIe 5.0 NVMe drives additionally sustain ~14 GB/s of sequential reads), but they also have a higher cost per byte than spinning disks, amplified by the fact that they have limited lifespans as each cell can only be written to a limited number of times. This is what mobile devices and most laptops use because they are compact and have no moving parts.
- **Hard disk drives** are unusual because they are actually [rotating physical disks](https://www.youtube.com/watch?v=3owqvmMf6No&feature=emb_title) with a read/write head attached to them. To read a memory location, you need to wait until the disk rotates to the right position and then very precisely move the head to it. This results in some very weird access patterns where reading one byte randomly may take the same time as reading the next 1MB of data — which is usually on the order of milliseconds. Since this is the only part of a computer, except for the cooling system, that has mechanically moving parts, hard disks break quite often (with the average lifespan of ~3 years for a data center HDD).
- **Network-attached storage**, which is the practice of using other networked devices to store data on them. There are two distinctive types. The first one is the Network File System (NFS), which is a protocol for mounting the file system of another computer over the network. The other is API-based distributed storage systems, most famously [Amazon S3](https://aws.amazon.com/s3/), that are backed by a fleet of storage-optimized machines of a public cloud, typically using cheap HDDs or some [more exotic](https://aws.amazon.com/storagegateway/vtl/) storage types internally. While NFS can sometimes work even faster than HDD if it is located in the same data center, object storage in the public cloud usually has latencies of 50-100ms. They are typically highly distributed and replicated for better availability.

Since SDD/HDD are noticeably slower than RAM, everything on or below this level is usually called *external memory*.

Unlike the CPU caches, external memory can be explicitly controlled. This is useful in many cases, but most programmers just want to abstract away from it and use it as an extension of the main memory, and operating systems have the capability to do so by the means of [virtual memory](../virtual).
