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
1. 

