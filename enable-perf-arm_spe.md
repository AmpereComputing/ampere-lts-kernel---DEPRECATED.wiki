The commit of ffd3d18c20b8 ("perf tools: Add ARM Statistical Profiling Extensions (SPE) support") adds basic arm spe events support. And commit of a54ca19498 ("perf arm-spe: Support synthetic events") bring the perf tool arm spe events parsing capability.

The basic SPE patches has been backported to 5.4 and 5.10 kernel. But several SPE patches in 5.12 and 5.14 kernel are not backported yet. Please try to use latest upstream kernel to test SPE.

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

Run:
```
sudo perf mem record -t store/load/ldst -- dd if=/dev/zero of=/dev/null count=10000
sudo perf report --stdio --itrace=M
```

Will get:
```
# Samples: 60  of event 'memory'
# Event count (approx.): 60
#
# Overhead  Command  Shared Object      Symbol                          
# ........  .......  .................  ................................
#
    33.33%  dd       [kernel.kallsyms]  [k] perf_iterate_ctx.constprop.0
    23.33%  dd       [kernel.kallsyms]  [k] copy_page
    13.33%  dd       [kernel.kallsyms]  [k] perf_event_mmap
     1.67%  dd       [kernel.kallsyms]  [k] PageHuge
     1.67%  dd       [kernel.kallsyms]  [k] __mod_lruvec_state
     1.67%  dd       [kernel.kallsyms]  [k] fput_many
     1.67%  dd       [kernel.kallsyms]  [k] inode_permission
     1.67%  dd       [kernel.kallsyms]  [k] kmem_cache_alloc
     1.67%  dd       [kernel.kallsyms]  [k] lru_add_drain_cpu
     1.67%  dd       [kernel.kallsyms]  [k] memcg_slab_post_alloc_hook
     1.67%  dd       [kernel.kallsyms]  [k] release_pages
     1.67%  dd       [kernel.kallsyms]  [k] selinux_inode_permission
     1.67%  dd       [kernel.kallsyms]  [k] timestamp_truncate
     1.67%  dd       [kernel.kallsyms]  [k] up_write
     1.67%  dd       [kernel.kallsyms]  [k] vma_interval_tree_remove
     1.67%  dd       ld-2.31.so         [.] _dl_relocate_object
     1.67%  dd       ld-2.31.so         [.] _dl_setup_hash
     1.67%  dd       ld-2.31.so         [.] _dl_start
     1.67%  dd       ld-2.31.so         [.] do_lookup_x
     1.67%  dd       libc-2.31.so       [.] _nl_normalize_codeset
     1.67%  perf     [kernel.kallsyms]  [k] perf_event_exec
```

**Note: "perf mem record -t ldst" is not support in 5.10 and 5.14-rc4 now**

## Test with 5.14-rc7 kernel
```
$ perf record -c 1024 -o spe.data -e arm_spe_0/branch_filter=0,ts_enable=1,pct_enable=1,pa_enable=1,load_filter=1,jitter=1,store_filter=0,min_latency=0/ -- numactl --physcpubind=1 --membind=1 cat /dev/zero | dd count=10G iflag=count_bytes | wc -c

$ perf report --stdio -i ./spe.data

# Samples: 14  of event 'remote-access'
# Event count (approx.): 14
#
# Children      Self  Command  Shared Object      Symbol
# ........  ........  .......  .................  ..............................
#
    35.71%    35.71%  cat      [kernel.kallsyms]  [k] __arch_copy_from_user
     7.14%     7.14%  cat      [kernel.kallsyms]  [k] _find_next_bit
     7.14%     7.14%  cat      [kernel.kallsyms]  [k] alloc_empty_file
     7.14%     7.14%  cat      [kernel.kallsyms]  [k] ktime_get
     7.14%     7.14%  numactl  [kernel.kallsyms]  [k] bitmap_list_string.isra.10
     7.14%     7.14%  numactl  [kernel.kallsyms]  [k] copy_page
     7.14%     7.14%  numactl  [kernel.kallsyms]  [k] lookup_fast
     7.14%     7.14%  numactl  [kernel.kallsyms]  [k] may_open
     7.14%     7.14%  numactl  [kernel.kallsyms]  [k] perf_event_exec
     7.14%     7.14%  numactl  [kernel.kallsyms]  [k] seq_put_decimal_ull_width


# Samples: 402K of event 'memory'
# Event count (approx.): 402205
#
# Children      Self  Command  Shared Object      Symbol
# ........  ........  .......  .................  .......................................
#
     9.72%     9.72%  cat      [kernel.kallsyms]  [k] __arch_copy_from_user
     6.92%     6.92%  cat      [kernel.kallsyms]  [k] __sched_text_start
     5.08%     5.08%  cat      [kernel.kallsyms]  [k] update_load_avg
     4.53%     4.53%  cat      [kernel.kallsyms]  [k] __update_load_avg_se
```

## Reference

1. https://developer.arm.com/documentation/ddi0595/2020-12/AArch64-Registers/PMSLATFR-EL1--Sampling-Latency-Filter-Register
2. ARM-ARM: Chapter D9 The Statistical Profiling Extension
3. Blog more friendly to read than ARM-ARM: https://community.arm.com/developer/ip-products/processors/b/processors-ip-blog/posts/statistical-profiling-extension-for-armv8-a