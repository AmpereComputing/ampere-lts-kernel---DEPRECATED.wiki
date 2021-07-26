This wiki collects perf tool details not widely documented.

### PMU Non-maskable Interrupt (NMI)

Unlike x86, arm64 PMU irq is not architecturally NMI. Consequence is that perf sampling is not accurate when PMU counter IRQ is triggered while IRQ is disabled by OS. Details can be found in [this talk](https://kernel-recipes.org/en/2019/talks/no-nmi-no-problem-implementing-arm64-pseudo-nmi/).

If PMU counter overflows when OS called irq_disabled(), the PMU irq cannot be handled until irq_enable() is called. So the sampled IP would likely be ‘arch_local_irq_enable()’. That is why perf shows 'arch_local_irq_enable()'  as hotspot – this is misleading.

There is a patch "[arm_pmu: Use NMI for perf interrupt](https://www.mail-archive.com/linux-kernel@vger.kernel.org/msg2273959.html)". which has been merged in [5.10 upstream kernel](https://github.com/torvalds/linux/commit/d8f6267f7ce5). This patch depends on the [pseudo-NMI patch in 5.1 kernel](https://github.com/torvalds/linux/commit/bc3c03ccb464). 

The 5.10 LTS kernel support 'arm pmu NMI'. To enable, we need to:
1. enable 'CONFIG_ARM64_PSEUDO_NMI'
2. set 'irqchip.gicv3_pseudo_nmi=1' in kernel command line.
When kernel boots, dmesg shows:
```
hw perfevents: enabled with armv8_pmuv3_0 PMU driver, 7 counters available, using NMIs
```
To show the difference:
1. Start a FIO workload on core 1:
```
taskset -c 1 fio -name=fio-4k -filename=/dev/nvme1n1p1 -ioengine=libaio -runtime=600  -time_based=1 -direct=1 -bs=4k -iodepth=16 -numjobs=1 -rw=randread
```
2. Take flamegraph on core 1. The flamegraph looks like:
