Linux 5.14 kernel recently merged a serial of patches for perf-tool arm_spe support. We backported arm_spe patches from 5.14 kernel to 5.10 LTS kernel.
5.4 kernel only support basic arm_spe features.

## SPE PMU Options

| Options | Related ARM Register | Desc |
|---------|----------|------|
| ts_enable | PMSCR_EL1.TS | enable Timestamp sampling |
| pa_enable | PMSCR_EL1.PA | enable physical address collecting |
| pct_enable | PMSCR_EL1.PCT | enable physical timestamp collecting |
| jitter | PMSIRR_EL1.RND | enable random jitter to sampling interval |
| branch_filter | PMSFCR_EL1.B | Record all branch and exception return operations |
| load_filter | PMSFCR_EL1.LD | Record all load operations, including vector loads and atomic operations that return data |
| store_filter | PMSFCR_EL1.ST | Record all store operations, including vector stores and all atomic operations |
| min_latency | PMSLATFR_EL1.MINLAT | defines the minimum total latency for filtered operations. Samples with a total latency less than MINLAT will not be recorded |

## Perf SPE Events

| Events | Desc |
|--------|------|
| l1d-miss | First level data cache missing event |
| l1d-access | First level data cache accessing event |
| llc-miss | Last level cache missing event |
| llc-access | Last level cache accessing event |
| tlb-miss | TLB missing event |
| tlb-access | TLB accessing event |
| branch-miss | branch missing event |
| remote-access | load/store operations from another socket |
| spe-load | aux trace to record memory load operations |
| spe-store | aux trace to record memory store operations |
| spe-ldst | aux trace to record both memory load and store operations |

## How to enable

1. Enable `CONFIG_ARM_SPE_PMU` in defconfig
2. add `kpti=off` option in kernel cmdline

If everything ok, you will see below log:

```
[   20.235322] arm_spe_pmu arm,spe-v1: probed for CPUs 0-159 [max_record_sz 64, align 64, features 0x17]
```

## Test with 5.10 and 5.4 kernel

To check if arm spe pmu is enabled, run `sudo perf list | grep -i arm_spe`:

```
  arm_spe_0//                                        [Kernel PMU event]
```

Run:
```
sudo perf record -c 1024 -e arm_spe_0/branch_filter=1,ts_enable=1,pct_enable=1,pa_enable=1,load_filter=1,jitter=1,store_filter=1,min_latency=0/ dd if=/dev/zero of=/dev/null count=10000
sudo perf report --stdio
```

Will get l1d-miss/l1d-access, llc-miss/llc-access, tlb-miss/tlb-access, branch-miss, remote-access events as below:

```
# Samples: 25  of event 'l1d-miss'
# Event count (approx.): 25
#
# Children      Self  Command  Shared Object      Symbol                                 
# ........  ........  .......  .................  .......................................
#
    52.00%    52.00%  dd       [kernel.kallsyms]  [k] perf_iterate_ctx.constprop.0
    20.00%    20.00%  dd       [kernel.kallsyms]  [k] perf_event_mmap
     4.00%     4.00%  dd       [kernel.kallsyms]  [k] __list_del_entry_valid
     4.00%     4.00%  dd       [kernel.kallsyms]  [k] __perf_event_header__init_id.isra.0
     4.00%     4.00%  dd       [kernel.kallsyms]  [k] __vma_adjust
     4.00%     4.00%  dd       [kernel.kallsyms]  [k] copy_page
     4.00%     4.00%  dd       [kernel.kallsyms]  [k] perf_iterate_sb
     4.00%     4.00%  dd       [kernel.kallsyms]  [k] security_vm_enough_memory_mm
     4.00%     4.00%  dd       ld-2.31.so         [.] _dl_start
```

## perf mem (report | record)

*perf mem* can be used to profiling memory access. The perf mem command is a wrapper around perf record/report. It passes the right options to the report and record commands. On arm64, the perf mem commands are based on arm_spe.

Here is an example on 5.10 LTS kernel. We profile 'lat_mem_rd' test in lmbench as workload, which triggers memory access for different memory hierarchy.  

Case 1: access local memory:
```
# bind lat_mem_rd on core0, memory allocated on node0 (local), stride=2048-byte, buffer size=2048MB
# use perf memory to profile load instruction

$ perf mem record -t load -o perf.data.local -- numactl --cpubind=0 --membind=0  ./lat_mem_rd -N 1 2048 2048

$ perf mem report -i perf.data.local
Available samples
0 arm_spe_0/ts_enable=1,load_filter=1,store_filter=0,min_latency=30/                                                                          
0 dummy:u                                                                                                                                     
1M l1d-miss                                                                                                                                   
3M l1d-access                                                                                                                                 
251K llc-miss                                                                                                                                 
251K llc-access                                                                                                                               
123 tlb-miss                                                                                                                                  
3M tlb-access                                                                                                                                 
0 branch-miss                                                                                                                                 
237 remote-access   <----- only 237 remote-access samples                                                                                                                          
3M memory
```

Display 'remote-access' samples:
```
Samples: 237  of event 'remote-access', Event count (approx.): 237
  Overhead       Samples  Local Weight  Memory access                               Symbol                                  Shared Object          Data Symbol                                Data Object          Snoop         TLB access
    2.11%           5            0                      L3 or Remote Cache (1 hop) miss  [k] trigger_load_balance         [kernel.kallsyms]      [k] nohz+0x200                           [kernel.kallsyms]    N/A            Walker hit
   1.27%            3            0                      L3 or Remote Cache (1 hop) miss  [.] do_lookup_x                        ld-2.28.so                [.] 0x0000ffff944d04a0                 libc-2.28.so            N/A            Walker miss
   1.27%            3            0                      L3 or Remote Cache (1 hop) miss  [k] dup_mm                             [kernel.kallsyms]     [k] elf_format+0x10                      [kernel.kallsyms]    N/A           Walker hit
   1.27%            3            0                      L3 or Remote Cache (1 hop) miss  [k] idle_cpu                              [kernel.kallsyms]     [k] 0xffff427b3a52dd44                [kernel.kallsyms]    N/A           Walker hit
```

Case 2: access remote memory:

```
# bind lat_mem_rd on core0, memory allocated on node1 (remote), stride=2048-byte, buffer size=2048MB
# use perf memory to profile load instruction

$ perf mem record -t load -o perf.data.remote -- numactl --cpubind=0 --membind=1  ./lat_mem_rd -N 1 2048 2048

$ perf mem report -i perf.data.remote
Available samples
0 arm_spe_0/ts_enable=1,load_filter=1,store_filter=0,min_latency=30/                                                                                                                                               
0 dummy:u                                                                                                                                                                                                          
836K l1d-miss                                                                                                                                                                                                      
2M l1d-access                                                                                                                                                                                                      
64K llc-miss                                                                                                                                                                                                       
64K llc-access                                                                                                                                                                                                     
117 tlb-miss                                                                                                                                                                                                       
2M tlb-access                                                                                                                                                                                                      
0 branch-miss                                                                                                                                                                                                      
64K remote-access  <------------ 64K remote-access !!                                                                                                                                                                                                 
2M memory
```

Display remote-access samples
```

Samples: 64K of event 'remote-access', Event count (approx.): 64239
  Overhead       Samples  Local Weight  Memory access                               Symbol                                  Shared Object          Data Symbol                                Data Object          Snoop         TLB access
     0.09%            57          0                     L3 or Remote Cache (1 hop) miss  [.] benchmark_loads                  lat_mem_rd          [.] 0x0000ffff14234000                  [unknown]            N/A           Walker hit
     0.08%            52          0                     L3 or Remote Cache (1 hop) miss  [.] benchmark_loads                  lat_mem_rd          [.] 0x0000ffff14222000                  [unknown]            N/A           Walker hit
     0.08%            51          0                     L3 or Remote Cache (1 hop) miss  [.] benchmark_loads                  lat_mem_rd          [.] 0x0000ffff14230000                  [unknown]            N/A           Walker hit

```

The *Data Symbol* field is interesting. It shows the virtual memory address triggers remote-access. Refers to [4],[5] for details on 'perf mem'.

**Note: "perf mem record -t ldst" is not support in 5.10 and 5.14-rc4 now**


## Reference

1. https://developer.arm.com/documentation/ddi0595/2020-12/AArch64-Registers/PMSLATFR-EL1--Sampling-Latency-Filter-Register
2. ARM-ARM: Chapter D9 The Statistical Profiling Extension
3. Blog more friendly to read than ARM-ARM: https://community.arm.com/developer/ip-products/processors/b/processors-ip-blog/posts/statistical-profiling-extension-for-armv8-a
4. Patch to enable 'perf mem record': https://lwn.net/Articles/526099/
5. Doc on 'perf mem': https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/monitoring_and_managing_system_status_and_performance/profiling-memory-accesses-with-perf-mem_monitoring-and-managing-system-status-and-performance