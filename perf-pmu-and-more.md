This wiki collects perf tool details not widely documented.

### PMU Non-maskable Interrupt (NMI)

Unlike x86, arm64 PMU irq is not architecturally NMI. Consequence is that perf sampling is not accurate when PMU counter IRQ is triggered while IRQ is disabled by OS. Details can be found in [this talk](https://kernel-recipes.org/en/2019/talks/no-nmi-no-problem-implementing-arm64-pseudo-nmi/).

If PMU counter overflows when OS called irq_disabled(), the PMU irq cannot be handled until irq_enable() is called. So the sampled IP would likely be ‘arch_local_irq_enable()’. That is why perf shows 'arch_local_irq_enable()'  as hotspot – this is misleading.

There is a patch "[arm_pmu: Use NMI for perf interrupt](https://www.mail-archive.com/linux-kernel@vger.kernel.org/msg2273959.html)". which has been merged in [5.10 upstream kernel](https://github.com/torvalds/linux/commit/d8f6267f7ce5). This patch depends on the [pseudo-NMI patch in 5.1 kernel](https://github.com/torvalds/linux/commit/bc3c03ccb464).

Please note the patch [arm64: Fix cpuidle/suspend with pseudo-NMI enabled](<https://lore.kernel.org/linux-arm-kernel/20210615111227.2454465-1-maz@kernel.org/>) is also required to make PMU NMI work on 5.10 and 5.14 kernel.

The 5.4 and 5.10 LTS kernel supports 'arm pmu NMI', with backported upstream patches.
To enable, we need to:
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
2. Take flamegraph on core 1. PMU uses normal IRQ. The flamegraph looks like:
![PMU irq is normal IRQ](https://user-images.githubusercontent.com/14884975/126944396-82a2f49b-ff9e-472a-86f2-06c32a1f9880.png)
The function 'arch_local_irq_enable()' is reported as hotspot. This is not correct if we read the [source code of _schedule()](https://elixir.bootlin.com/linux/v5.14-rc2/source/kernel/sched/core.c#L5836)
3. Enable PMU NMI, take flamegraph again, with the same workload. 'arch_local_irq_enable()' does not consume cpu cycles:
![PMU with NMI](https://user-images.githubusercontent.com/14884975/126944445-5a13e94e-f56b-4451-8518-3752c6b76aa0.png)
Flamegraph reveals more details.

### PMU count and CPU core frequency
The armv8 ARM stated that:
```
D7.1.5 Interaction with power saving operations
All counters are subject to any changes in clock frequency, including clock stopping caused by the WFI and WFE
instructions.
```
#### WFI 
To verify the effect of WFI on PMU counter, add 'nohlt' kernel command line option:
```
      nohlt           [ARM,ARM64,MICROBLAZE,SH] Forces the kernel to busy wait
                        in do_idle() and not use the arch_cpu_idle()
                        implementation; requires CONFIG_GENERIC_IDLE_POLL_SETUP
                        to be effective. This is useful on platforms where the
                        sleep(SH) or wfi(ARM,ARM64) instructions do not work
                        correctly or when doing power measurements to evalute
                        the impact of the sleep instructions. This is also
                        useful when using JTAG debugger.
```
The 'nohlt' option replaces 'wfi' instruction with 'yield' instruction.

1. Before using 'nohlt', tested on Q80-30 CPU:
```
 perf stat -e cycles:HG -I 1000 -C 1 sleep 5 (no workload on core 1, cpu idle)
#           time             counts unit events
     1.003414153          1,566,311      cycles:HG
     2.003791908          1,553,536      cycles:HG
     3.006013737            237,380      cycles:HG
     4.006328508            228,316      cycles:HG
     5.003238246          4,585,900      cycles:HG
```
2. After using 'nohlt', tested on Q80-30 CPU:
```
 perf stat -e cycles:HG -I 1000 -C 1 sleep 5 (no workload on core 1)
#           time             counts unit events
     1.000519692         3001624655      cycles:HG
     2.001668706         3003405194      cycles:HG
     3.002701721         3003090860      cycles:HG
     4.003726775         3003070256      cycles:HG
     5.001129248         2992205551      cycles:HG
```

#### core frequency
To set cpu frequency with cpupower tool, we need to enable CPPC in BIOS setting (ACPI -> enable cppc).
1. Start busyloop workload on core1:
```
# cat busy_loop.c
int main()
{
        int a;
        while (1) {
                a +=1;
        }
        return a;
}

# taskset -c 1 ./busy_loop
```

2. Set core 1 frequency to 2000MHz:
```
# cpupower -c 1 frequency-set -f 2000MHz
Setting cpu: 1
# perf stat -e cycles:HG -I 1000 -C 1 sleep 5
#           time             counts unit events
     1.001030863         2014620143      cycles:HG
     2.002016606         2014474554      cycles:HG
     3.003067829         2014619365      cycles:HG
     4.004119813         2014625377      cycles:HG
     5.001781550         2007793324      cycles:HG
``` 

3. set core 1 frequency to 2500MHz
```
# cpupower -c 1 frequency-set -f 2500MHz
Setting cpu: 1
# perf stat -e cycles:HG -I 1000 -C 1 sleep 5
#           time             counts unit events
     1.001028194         2540159685      cycles:HG
     2.002133267         2540292430      cycles:HG
     3.003167381         2540128894      cycles:HG
     4.004215934         2540172479      cycles:HG
     5.001826281         2531434800      cycles:HG
```
PMU cycles changes with cpu frequency.