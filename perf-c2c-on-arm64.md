perf-c2c (cache-to-cache) is an interesting feature of Perf tool. It can be use to detect cache False Sharing.

###  Background
Read first: [C2C - False Sharing Detection in Linux Perf](https://joemario.github.io/blog/2016/09/01/c2c-blog/)

On arm64, perf-c2c data samples are taken with SPE (https://github.com/AmpereComputing/ampere-lts-kernel/wiki/enable-perf-arm_spe). However, as noted [in the perf-c2c patch](https://lore.kernel.org/lkml/20220427155013.1833222-1-leo.yan@linaro.org/), SPE has bellow limitation:

```
Arm64 Neoverse CPUs can deliver data source in Arm SPE trace, this
allows us to detect like cache line contention and transfers.

There have two main differences between x86 arch and Arm64 arch for the
data source:

The data source in Arm64 Neoverse CPUs cannot provide the cache level
info for store operations.

Another difference is Arm SPE trace data cannot provide 'HITM' liked
snooping flag.
```

However, perf-c2c tool relies heavily on x86 HITM (Hit-modified) information, [perf-c2c manual](https://man7.org/linux/man-pages/man1/perf-c2c.1.html) says:

```
       The c2c tool provide means to record this data and report back
       access details for cachelines with highest contention - highest
       number of HITM accesses
```

Without HITM information from hardware, developers have to detect cache line hit-modified access in heuristic way.



