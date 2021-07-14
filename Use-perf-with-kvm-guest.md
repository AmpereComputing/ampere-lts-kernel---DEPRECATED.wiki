This wiki tries to address issues when using perf to analyze workload in kvm guest.

### Preparation
1. Measure maximum core frequency with perf. We create a busyloop test app:
```
int main()
{
        int a;
        while (1) 
             a += 1;
}
# gcc -o busy_loop ./busy_loop.c
# taskset -c 1 ./busy_loop
# perf stat -e cycles -I 1000 -C 1 sleep 10
#           time             counts unit events
     1.001034943         3003138714      cycles   <------------ 3.0 GHz maximum core frequency
     2.002292767         3003760033      cycles
     3.003324390         3003085737      cycles
``` 
2. Setup KVM guest. We bind vCPU to physical core, to make the measurement easier:
```
  <cputune>
    <vcpupin vcpu='0' cpuset='1'/>  <----- bind vCPU0 to Core 1
    <vcpupin vcpu='1' cpuset='2'/>
  </cputune>
```
3. Run FIO workload in KVM guest, bind to vCPU0 （core 1 on host)
```
taskset -c 0 fio -name=fio-4k -filename=/dev/vda1 -ioengine=libaio -runtime=600  -time_based=1 -direct=1 -bs=4k -iodepth=16 -numjobs=1 -rw=randread
```
htop (on host) shows core 1 cpu usage is 100%

### Understand event modifier
1. Where are the 'cycles'?
```
# perf stat -e cycles -I 1000 -C 1 sleep 10
#           time             counts unit events
     1.001057140          483033123      cycles <------------- Htop shows core 1 cpu usage is 100%, but cycles is less than 3GHz
     2.002230881          484911188      cycles
     3.002955819          483709732      cycles
```

2. Implicitly 'cycles' is the same as 'cycles:H':
```
# perf stat -e '{cycles:H,cycles}' -I 1000 -C 1 sleep 10
#           time             counts unit events
     1.001056580          490254358      cycles:H
     1.001056580          490254760      cycles
     2.002253961          483555538      cycles:H
     2.002253961          483555458      cycles

# perf --debug perf-event-open stat -e cycles -I 1000 -C 1 sleep 10
------------------------------------------------------------
perf_event_attr:
  size                             128
  sample_type                      IDENTIFIER
  read_format                      TOTAL_TIME_ENABLED|TOTAL_TIME_RUNNING
  disabled                         1
  inherit                          1
  exclude_guest                    1 <--------------- Note exclude_guest=1
------------------------------------------------------------
```
3. Use cycles:G explicitly to profiling guest workload:
```
# perf stat -e '{cycles:H,cycles:G}' -I 1000 -C 1 sleep 10
#           time             counts unit events
     1.001061775          481664451      cycles:H
     1.001061775         2518678157      cycles:G  <--- 481664451 + 2518678157 = 3,000,342,608
     2.002257431          477906151      cycles:H
     2.002257431         2525613151      cycles:G
     3.003409526          475197871      cycles:H
     3.003409526         2528157119      cycles:G
```
4. How about the ':h' modifier (or How many cycles are spent in hypervisor?)
Unfortunately, according to: https://github.com/torvalds/linux/blob/master/Documentation/arm64/perf.rst#exclude_hv
"For a VHE host this attribute is ignored as we consider the host kernel to be the hypervisor." i.e, *:h* modifier does not work when VHE enabled.
```
# perf --debug perf-event-open stat -e '{cycles:Hukh,cycles:Huk,cycles:h}' -I 1000 -C 1 sleep 10
------------------------------------------------------------
perf_event_attr:
  size                             128
  sample_type                      IDENTIFIER
  read_format                      TOTAL_TIME_ENABLED|TOTAL_TIME_RUNNING|ID|GROUP
  disabled                         1
  inherit                          1
  exclude_guest                    1
------------------------------------------------------------
sys_perf_event_open: pid -1  cpu 1  group_fd -1  flags 0x8 = 3
------------------------------------------------------------
perf_event_attr:
  size                             128
  sample_type                      IDENTIFIER
  read_format                      TOTAL_TIME_ENABLED|TOTAL_TIME_RUNNING|ID|GROUP
  inherit                          1
  exclude_hv                       1  <--------- exclude_hv is set, but is ignored
  exclude_guest                    1
------------------------------------------------------------
sys_perf_event_open: pid -1  cpu 1  group_fd 3  flags 0x8 = 4
------------------------------------------------------------
perf_event_attr:
  size                             128
  sample_type                      IDENTIFIER
  read_format                      TOTAL_TIME_ENABLED|TOTAL_TIME_RUNNING|ID|GROUP
  inherit                          1
  exclude_user                     1
  exclude_kernel                   1
------------------------------------------------------------
sys_perf_event_open: pid -1  cpu 1  group_fd 3  flags 0x8 = 5
#           time             counts unit events
     1.001060632          586804593      cycles:Hukh
     1.001060632          586805044      cycles:Huk 
     1.001060632                  0      cycles:h
     2.002279145          584893382      cycles:Hukh
     2.002279145          584893386      cycles:Huk
     2.002279145                  0      cycles:h
```
### 'perf record' v.s. 'perf kvm record'
1. *perf record* cannot sample guest workload from host
```
On host, run:
perf record -e cycles -F 999 -C 1 sleep 5

# perf report -v
Samples: 4K of event 'cycles', Event count (approx.): 5866498742
Overhead  Command  Shared Object                       Symbol
   0.02%  perf     /lib/modules/5.13.0+/build/vmlinux  0xffffa1463c461034 v [k] arch_local_irq_enable
   0.00%  perf     /usr/bin/perf                       0xaf55c            B [.] __evlist__enable
   0.00%  perf     /lib/modules/5.13.0+/build/vmlinux  0xffffa1463c5f7ce0 v [k] perf_event_for_each_child
   0.00%  perf     /lib/modules/5.13.0+/build/vmlinux  0xffffa1463cf3a2d8 v [k] mutex_unlock
```
Why overhead is only 0.02%? Checking raw sample, most of the sample IP is in KVM guest. perf report cannot resolve symbol in guest:
```
# perf report -D | grep 'PERF_RECORD_SAMPLE' | wc -l
4803 <-------- total samples
# perf report -D | grep 'CPU 0/KVM:47510' | wc -l
4797 <-------- most of the samples IP are in KVM Guest
# perf report -D | grep 'vmlinux' | wc -l
5    <-------- only 5 samples in host vmlinux
```
2. To sample guest workload, use 'perf kvm record' instead. Refer to:  https://www.linux-kvm.org/page/Perf_events
```
# yum install sshfs
# mkdir -p /tmp/guestmount
# pgrep qemu
47500 <--------- KVM guest qemu process ID
# mkdir -p /tmp/guestmount/47500
# sshfs -o allow_other,direct_io <guest_ip>:/ /tmp/guestmount/47500

# perf kvm --host --guest --guestmount=/tmp/guestmount record -F 99 -C 1
# perf kvm --host --guest --guestmount=/tmp/guestmount report -v -i perf.data.kvm

Samples: 32K of event 'cycles', Event count (approx.): 97357902864
  Children      Self  Command  Shared Object                       Symbol
    14.32%    14.32%  :47510   /tmp/guestmount/47500/proc/kcore    0xffffdabdf7234528 g [g] __cpu_do_idle
     4.33%     4.33%  :47510   /tmp/guestmount/47500/proc/kcore    0xffffdabdf6dc56f8 g [g] vp_notify
     3.30%     3.30%  :47510   /tmp/guestmount/47500/proc/kcore    0xffffdabdf6dc3974 g [g] virtqueue_add
     2.79%     2.79%  :47510   /tmp/guestmount/47500/proc/kcore    0xffffdabdf6fe3dc8 g [g] arch_counter_get_cntvct
     2.23%     2.23%  :47510   [unknown]                           0xffffbcfa0454     ! [u] 0x0000ffffbcfa0454  <-------- Guest user app symbol, cannot resolve
     1.45%     1.45%  :47510   /tmp/guestmount/47500/proc/kcore    0xffffdabdf6dc212c g [g] virtqueue_get_buf_ctx
     1.43%     1.43%  :47510   /tmp/guestmount/47500/proc/kcore    0xffffdabda5d70128 g [g] virtblk_request_done
     1.20%     1.20%  :47510   [unknown]                           0xffffbcfa044c     ! [u] 0x0000ffffbcfa044c
```
3. Compared with sampling in VM (run perf record inside KVM guest)
```
guest$: perf record -e cycles -F 99 -C 0
guest$: perf report

Samples: 428  of event 'cycles', Event count (approx.): 12061780634
Overhead  Command  Shared Object                                            Symbol
  15.07%  swapper  /lib/modules/5.10.27/build/vmlinux                       0xffffdabdf7234570 v [k] arch_cpu_idle
   7.82%  fio      /lib/modules/5.10.27/kernel/drivers/block/virtio_blk.ko  0xffffdabda5d70f94 B [k] virtio_queue_rq
   5.24%  fio      [vdso]                                                   0x44c              B [.] __kernel_clock_gettime
   3.59%  fio      /lib/modules/5.10.27/build/vmlinux                       0xffffdabdf6705708 v [k] do_el0_svc
   3.42%  fio      /lib/modules/5.10.27/build/vmlinux                       0xffffdabdf6fe3dbc v [k] arch_counter_get_cntvct
```

4. Todo, is 'sampling inside KVM guest' reliable? 

### Analyzing 'VM_EXIT'
To analyze overhead of hypervisor, we can use 'perf kvm stat' tool. 'perf kvm stat' tool support on ARM64 is included in upstream 5.11 kernel: https://github.com/torvalds/linux/commit/1218838d68f5e9cc195685f17375be96a54832c7#diff-66fa609b54d372aa9f53bec707732f0170dd243c9f0b726be4610367eee07efd . So we rebuild perf tool with 5.13 kernel.
1. perf kvm stat live
```
# perf --version
perf version 5.13.g77d34a4683b0

# pgrep qemu
8700

# perf kvm stat live -p 8700 -v -d 5
Analyze events for pid(s) 8700, all VCPUs:

             VM-EXIT    Samples  Samples%     Time%    Min Time    Max Time         Avg time

                 WFx       5693    46.10%    56.51%      1.60us  20258.44us    281.55us ( +-   8.54% )
            DABT_LOW       5585    45.23%    39.05%      0.52us  20370.04us    198.31us ( +-  10.60% )
                 IRQ       1040     8.42%     4.44%      1.24us  20231.56us    121.02us ( +-  31.42% )
            IABT_LOW         25     0.20%     0.00%      0.88us     35.32us      4.96us ( +-  31.16% )
               SYS64          6     0.05%     0.00%      6.44us     27.96us     12.37us ( +-  28.29% )

Total Samples:12349, Total events handled time:2836467.20us.
```
2. perf kvm stat report
```
# perf kvm stat record -p 8700 sleep 5
[ perf record: Woken up 1 times to write data ]
[ perf record: Captured and wrote 38.550 MB perf.data.guest (479248 samples) ]

# perf kvm stat report

Analyze events for all VMs, all VCPUs:

             VM-EXIT    Samples  Samples%     Time%    Min Time    Max Time         Avg time

                 WFx     113687    47.44%    71.61%      0.64us    396.40us     33.91us ( +-   0.09% )
            DABT_LOW     106513    44.45%    24.60%      0.52us     91.64us     12.43us ( +-   0.09% )
                 IRQ      19275     8.04%     3.77%      0.92us    472.44us     10.54us ( +-   0.55% )
               SYS64        149     0.06%     0.02%      1.96us     23.72us      7.95us ( +-   3.34% )

Total Samples:239624, Total events handled time:5384291.76us.
```
3. Todo: on arm64, perf kvm stat cannot sample workload on a specific vcpu:
```
# perf kvm stat live -p 8700 -v -d 5 --vcpu=1
Analyze events for pid(s) 8700, VCPU 1:

             VM-EXIT    Samples  Samples%     Time%    Min Time    Max Time         Avg time


Total Samples:0, Total events handled time:0.00us.

```

### vCPU is idle, but pCPU is busy?
When run fio workload, it is observed vCPU is 30% idle, but pCPU is 99% busy. This is related with 'KVM halt polling' (https://www.kernel.org/doc/html/latest/virt/kvm/halt-polling.html).

1. Run a test app on guest vCPU0. It does nanosleep(10000) in a loop:
```
# cat cpu_test.c
#include <time.h>
#include <signal.h>
#include <stdio.h>

int count = 0;

void main()
{
    struct timespec ts;

    ts.tv_sec = 0;
    ts.tv_nsec = 10000;

    while (1) {
        nanosleep(&ts, NULL);
        count++;
    }
}
[guest] # gcc -o cpu_test cpu_test.c
[guest] # taskset -c 0 ./cpu_test
```

2. On guest, mpstat shows vCPU0 is 100% idle:
```
[guest] # mpstat -P 0 2
Linux 5.10.27 (centos83_build_kernel_001)       07/14/21        _aarch64_       (2 CPU)

09:07:43     CPU    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle
09:07:45       0    0.00    0.00    0.00    0.00    0.00    0.00    0.00    0.00    0.00  100.00

09:07:47     CPU    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle
09:07:49       0    0.00    0.00    0.00    0.00    0.00    0.00    0.00    0.00    0.00  100.00
^C

Average:     CPU    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle
Average:       0    0.00    0.00    0.00    0.00    0.00    0.00    0.00    0.00    0.00  100.0
```

3. On host, check *halt_poll_ns*, default value is 500000 ns, pCPU is 100% usage
```
[host] # cat /sys/module/kvm/parameters/halt_poll_ns
500000

[host] # mpstat -P 1 2
Linux 5.10.27+ (adam_mj_cent83)         07/14/21        _aarch64_       (160 CPU)

17:34:59     CPU    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle
17:35:01       1    0.00    0.00   93.00    0.00    0.00    0.00    0.00    7.00    0.00    0.00

17:35:01     CPU    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle
17:35:03       1    0.00    0.00   89.50    0.00    0.00    0.00    0.00   10.50    0.00    0.00

17:35:03     CPU    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle
17:35:05       1    0.00    0.00   93.50    0.00    0.00    0.00    0.00    6.50    0.00    0.00
^C

Average:     CPU    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle
Average:       1    0.00    0.00   92.00    0.00    0.00    0.00    0.00    8.00    0.00    0.00

[host] # perf stat -e cycles:H,cycles:G -I 1000 -C 1
#           time             counts unit events
     1.001009893         2893933493      cycles:H
     1.001009893          109122988      cycles:G
     2.002104706         2893920840      cycles:H
     2.002104706          109296816      cycles:G
     3.003166198         2893778525      cycles:H
     3.003166198          109388206      cycles:G
```
4. When set halt_poll_ns=0, and restart VM
```
[host] # echo 0 > /sys/module/kvm/parameters/halt_poll_ns
[host] # cat /sys/module/kvm/parameters/halt_poll_ns
0
<--------- shutdown vm then start vm to make the setting take effect
```

5. vCPU is 100% idle, and pCPU usage drops:
```
[guest] # mpstat -P 0 2
Linux 5.10.27 (centos83_build_kernel_001)       07/14/21        _aarch64_       (2 CPU)

09:42:11     CPU    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle
09:42:13       0    0.00    0.00    0.00    0.00    0.00    0.00    0.00    0.00    0.00  100.00

09:42:13     CPU    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle
09:42:15       0    0.00    0.00    0.00    0.00    0.00    0.00    0.00    0.00    0.00  100.00
^C

Average:     CPU    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle
Average:       0    0.00    0.00    0.00    0.00    0.00    0.00    0.00    0.00    0.00  100.00
```
```
[host] # mpstat -P 1 2
Linux 5.10.27+ (adam_mj_cent83)         07/14/21        _aarch64_       (160 CPU)

17:43:26     CPU    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle
17:43:28       1    0.00    0.00    4.51    0.00    0.00    0.00    0.00    7.52    0.00   87.97

17:43:28     CPU    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle
17:43:30       1    0.00    0.00    4.32    0.00    0.00    0.00    0.00   11.51    0.00   84.17

17:43:30     CPU    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle
17:43:32       1    0.00    0.00    6.47    0.00    0.00    0.00    0.00    9.35    0.00   84.17
^C

Average:     CPU    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle
Average:       1    0.00    0.00    5.11    0.00    0.00    0.00    0.00    9.49    0.00   85.40

# perf stat -e cycles:H,cycles:G -I 1000 -C 1
#           time             counts unit events
     1.000017487         1104653086      cycles:H <------- cycles:H drops
     1.000017487          144644757      cycles:G
     2.000115694         1079647954      cycles:H
     2.000115694          148638655      cycles:G
     3.000222102         1111339162      cycles:H
     3.000222102          143318085      cycles:G

```