perf-c2c (cache-to-cache) is an interesting feature of Perf tool. It can be use to detect cache False Sharing.
On arm64, due to lack of hardware HITM (hit-modified) snoop flag, cache line false sharing detection has to be inferred from limited information from SPE.

###  Background
* Read first: [C2C - False Sharing Detection in Linux Perf](https://joemario.github.io/blog/2016/09/01/c2c-blog/)
* Read second: [Integration Arm SPE in Perf for Memory Profiling](https://static.linaro.org/connect/lvc21/presentations/lvc21-302.pdf)

On arm64, perf-c2c takes SPE trace data (https://github.com/AmpereComputing/ampere-lts-kernel/wiki/enable-perf-arm_spe), and synthesizes SPE data(ld/st address, data source) into meaningful load store data records.

However, as noted [in the perf-c2c patch](https://lore.kernel.org/lkml/20220427155013.1833222-1-leo.yan@linaro.org/), SPE has bellow limitation:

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

Current perf-c2c tool relies heavily on x86 HITM (Hit-modified) information, [perf-c2c manual](https://man7.org/linux/man-pages/man1/perf-c2c.1.html) says:

```
       The c2c tool provide means to record this data and report back
       access details for cachelines with highest contention - highest
       number of HITM accesses
```

Without HITM information from hardware, developers have to detect cache line hit-modified access in heuristic way - inferring from SPE DATA-SOURCE.

```
SPE raw sample, note the DATA-SOURCE is 12, which means data comes from 'Peer cluster':
.  00000113:  49 00                                           LD GP-REG
.  00000115:  52 1e 03                                        EV RETIRED L1D-ACCESS L1D-REFILL TLB-ACCESS LLC-ACCESS LLC-REFILL
.  00000118:  99 51 01                                        LAT 337 ISSUE
.  0000011b:  98 f5 01                                        LAT 501 TOT
.  0000011e:  b2 50 9e d7 f1 3e 40 ff 00                      VA 0xff403ef1d79e50
.  00000127:  9a 01 00                                        LAT 1 XLAT
.  0000012a:  b3 50 9e d7 71 3f 40 00 80                      PA 0x403f71d79e50 ns=1
.  00000133:  43 0c                                           DATA-SOURCE 12  <---- data source field
.  00000135:  00 00                                           PAD
.  00000137:  71 b3 9a e9 bd 3e 07 00 00                      TS 7966055570099
.  00000140:  b0 88 b6 cb 8f 22 d4 ff c0                      PC 0xffd4228fcbb688 el2 ns=1
.  00000149:  00 00 00 00 00 00 00 00 00 00                   PAD
```

At the time of this writing (2022-05-24), the perf-c2c SPE data source patches:[perf-c2c patch v3](https://lore.kernel.org/lkml/20220518055729.1869566-1-leo.yan@linaro.org/) and [perf-spe patch v9](https://lore.kernel.org/lkml/20220517020326.18580-1-alisaidi@amazon.com/) are still under review. But basically it can work on Altra.

This patch introduce a tag 'SNOOPX_PEER', which is used by perf-c2c to indicate the severity of cache false-sharing. 'SNOOPX_PEER' counts the SPE load records from peer core, peer cluster, local cluster and remote node. Of course it is not the same as x86 'HITM'

```
+	case ARM_SPE_NV_PEER_CORE:
+		data_src->mem_lvl = PERF_MEM_LVL_L2 | PERF_MEM_LVL_HIT;
+		data_src->mem_lvl_num = PERF_MEM_LVLNUM_L2;
+		data_src->mem_snoopx = PERF_MEM_SNOOPX_PEER;
+		break;
+	/*
+	 * We don't know if this is L1, L2 but we do know it was a cache-2-cache
+	 * transfer, so set SNOOPX_PEER
+	 */
+	case ARM_SPE_NV_LOCAL_CLUSTER:
+	case ARM_SPE_NV_PEER_CLUSTER:
+		data_src->mem_lvl = PERF_MEM_LVL_L3 | PERF_MEM_LVL_HIT;
+		data_src->mem_lvl_num = PERF_MEM_LVLNUM_L3;
+		data_src->mem_snoopx = PERF_MEM_SNOOPX_PEER;
+		break;
+	/*
+	 * We don't know what level it hit in, except it came from the other
+	 * socket
+	 */
+	case ARM_SPE_NV_REMOTE:
+		data_src->mem_lvl = PERF_MEM_LVL_REM_CCE1;
+		data_src->mem_lvl_num = PERF_MEM_LVLNUM_ANY_CACHE;
+		data_src->mem_remote = PERF_MEM_REMOTE_REMOTE;
+		data_src->mem_snoopx = PERF_MEM_SNOOPX_PEER;
+		break;
```

###  Have a test
On 5.18-rc3 kernel, adding two patches: 
* perf: arm-spe: Decode SPE source and use for perf c2c https://lore.kernel.org/lkml/20220517020326.18580-1-alisaidi@amazon.com/
* perf c2c: Support display for Arm64 https://lore.kernel.org/lkml/20220518055729.1869566-1-leo.yan@linaro.org/

Please note, these two patches changes perf-tool only: linux/tools/perf. It is safe to run patched perf on older kernel (e.g v5.4), as long as the kernel has ARM-SPE driver (CONFIG_ARM_SPE_PMU).

The perf-c2c-arm64 author also has an all-in-one kernel branch to do quick test:
```
$ git clone -b perf_c2c_arm_spe_peer_v3 https://git.linaro.org/people/leo.yan/linux-spe.git/
 
$ cd linux-spe
 
# Build kernel
$ make defconfig
$ ./scripts/config -e CONFIG_PID_IN_CONTEXTIDR
$ ./scripts/config -e CONFIG_ARM_SPE_PMU
$ make Image
 
# Build perf
$ cd tools/perf
$ make VF=1 DEBUG=1

When boot the kernel, please add option "kpti=off" in kernel command
# ./perf --version
perf version 5.18.rc7.gec928f26ac19
# ./perf list | grep -i arm_spe
  arm_spe_0//                                        [Kernel PMU event]
```

Run test case to trigger cache false-sharing, test case from: https://github.com/joemario/perf-c2c-usage-files

#### Test case 1: false sharing happens on both local and remote nodes
The 2 reader threads (reader_thd) and 2 writer threads (lock_th) access the same cacheline. 
```
"Snoop Peer" can better indicate cache false-sharing.

# perf c2c record -- numactl -m 0 ./false_sharing.exe 2
183 mticks, reader_thd (thread 2), on node 0 (cpu 78).
195 mticks, reader_thd (thread 3), on node 1 (cpu 124).
546 mticks, lock_th (thread 0), on node 0 (cpu 0).
562 mticks, lock_th (thread 1), on node 1 (cpu 123).
[ perf record: Woken up 36 times to write data ]
[ perf record: Captured and wrote 72.440 MB perf.data ]

# perf c2c report -d peer --coalesce tid,pid,iaddr,dso -N --stdio
=================================================
  Total records                     :    1198728
  Locked Load/Store Operations      :          0
  Load Operations                   :    1031196
  Loads - uncacheable               :          0
  Loads - IO                        :          0
  Loads - Miss                      :          0
  Loads - no mapping                :          0
  Load Fill Buffer Hit              :          0
  Load L1D hit                      :     970636
  Load L2D hit                      :        292
  Load LLC hit                      :       2477
  Load Local HITM                   :          0
  Load Remote HITM                  :          0
  Load Remote HIT                   :      56459
  Load Local DRAM                   :       1332
  Load Remote DRAM                  :          0
  Load MESI State Exclusive         :       1332
  Load MESI State Shared            :          0
  Load LLC Misses                   :      57791
  Load access blocked by data       :          0
  Load access blocked by address    :          0
  Load HIT Peer                     :      58814
  LLC Misses to Local DRAM          :        2.3%
  LLC Misses to Remote DRAM         :        0.0%
  LLC Misses to Remote cache (HIT)  :       97.7%
  LLC Misses to Remote cache (HITM) :        0.0%
  Store Operations                  :     167532
  Store - uncacheable               :          0
  Store - no mapping                :          0
  Store L1D Hit                     :          0
  Store L1D Miss                    :          0
  Store No available memory level   :     167532
  No Page Map Rejects               :       1234
  Unable to parse data source       :          0

=================================================
    Global Shared Cache Line Event Information
=================================================
  Total Shared Cache Lines          :         45
  Load HITs on shared lines         :     226254
  Fill Buffer Hits on shared lines  :          0
  L1D hits on shared lines          :     166010
  L2D hits on shared lines          :          4
  Load HITs on peer cache lines     :      58814  <------ Indication of cache line false-sharing
  LLC hits on shared lines          :       2455
  Locked Access on shared lines     :          0
  Blocked Access on shared lines    :          0
  Store HITs on shared lines        :      96403
  Store L1D hits on shared lines    :          0
  Store No available memory level   :      96403
  Total Merged records              :      96403

=================================================
                 c2c details
=================================================
  Events                            : arm_spe_0/ts_enable=1,load_filter=1,store_filter=1,min_latency=30/
                                    : dummy:u
                                    : memory
  Cachelines sort on                : Snoop Peers
  Cacheline data grouping           : offset,tid,pid,iaddr,dso

=================================================
           Shared Data Cache Line Table
=================================================
#
#        ----------- Cacheline ----------    Snoop  ------- Load Hitm -------    Snoop    Total    Total    Total  --------- Stores --------  ----- Core Load Hit -----  - LLC Load Hit --  - RMT Load Hit --  --- Load Dram ----
# Index             Address  Node  PA cnt     Peer    Total  LclHitm  RmtHitm     Peer  records    Loads   Stores    L1Hit   L1Miss      N/A       FB       L1       L2    LclHit  LclHitm    RmtHit  RmtHitm       Lcl       Rmt
# .....  ..................  ....  ......  .......  .......  .......  .......  .......  .......  .......  .......  .......  .......  .......  .......  .......  .......  ........  .......  ........  .......  ........  ........
#
      0            0x420180   N/A       0   95.53%        0        0        0    56183   246056   219522    26534        0        0    26534        0   161914        0       106        0     56176        0      1326         0
      1            0x420100   N/A       0    4.37%        0        0        0     2571    76437     6576    69861        0        0    69861        0     4005        0      2335        0       236        0         0         0

=================================================
      Shared Cache Line Distribution Pareto
=================================================
#
#        ----- HITM -----    Snoop  ------- Store Refs ------  --------- Data address ---------                                                        --------------- cycles ---------------    Total       cpu                                  Shared
#   Num  RmtHitm  LclHitm     Peer   L1 Hit  L1 Miss      N/A              Offset  Node  PA cnt      Pid                      Tid        Code address  rmt hitm  lcl hitm      load      peer  records       cnt               Symbol             Object                  Source:Line  Node{cpus %peers %stores}
# .....  .......  .......  .......  .......  .......  .......  ..................  ....  ......  .......  .......................  ..................  ........  ........  ........  ........  .......  ........  ...................  .................  ...........................  ....
#
  -------------------------------------------------------------------------------
      0        0        0    56183        0        0    26534            0x420180
  -------------------------------------------------------------------------------
           0.00%    0.00%   87.29%    0.00%    0.00%    0.00%                 0x0   N/A       0   387122   387134:lock_th                    0x400bd0         0         0      1304      4026   152417         2  [.] read_write_func  false_sharing.exe  false_sharing_example.c:164   0{ 1 100.0%    n/a}  1{ 1   0.0%    n/a}
           0.00%    0.00%    0.00%    0.00%    0.00%    0.09%                 0x0   N/A       0   387122   387134:lock_th                    0x400bd4         0         0         0         0       24         2  [.] read_write_func  false_sharing.exe  false_sharing_example.c:164   0{ 1    n/a  95.8%}  1{ 1    n/a   4.2%}
           0.00%    0.00%    0.00%    0.00%    0.00%   31.94%                 0x0   N/A       0   387122   387134:lock_th                    0x400bf8         0         0         0         0     8476         1  [.] read_write_func  false_sharing.exe  false_sharing_example.c:165   0{ 1    n/a 100.0%}
           0.00%    0.00%   12.56%    0.00%    0.00%    0.00%                 0x0   N/A       0   387122   387135:lock_th                    0x400bd0         0         0      2574      4095    36128         1  [.] read_write_func  false_sharing.exe  false_sharing_example.c:164                        1{ 1 100.0%    n/a}
           0.00%    0.00%    0.00%    0.00%    0.00%   54.47%                 0x0   N/A       0   387122   387135:lock_th                    0x400bd4         0         0         0         0    14452         1  [.] read_write_func  false_sharing.exe  false_sharing_example.c:164                        1{ 1    n/a 100.0%}
           0.00%    0.00%    0.00%    0.00%    0.00%   13.50%                 0x0   N/A       0   387122   387135:lock_th                    0x400bf8         0         0         0         0     3582         1  [.] read_write_func  false_sharing.exe  false_sharing_example.c:165                        1{ 1    n/a 100.0%}
           0.00%    0.00%    0.01%    0.00%    0.00%    0.00%                0x20   N/A       0   387122   387122:false_sharing.e            0x400c64         0         0      2654      2054     1387         1  [.] read_write_func  false_sharing.exe  false_sharing_example.c:174   0{ 1 100.0%    n/a}
           0.00%    0.00%    0.01%    0.00%    0.00%    0.00%                0x20   N/A       0   387122   387136:reader_thd                 0x400c64         0         0      2083      2840     1997         2  [.] read_write_func  false_sharing.exe  false_sharing_example.c:174   0{ 1  50.0%    n/a}  1{ 1  50.0%    n/a}
           0.00%    0.00%    0.13%    0.00%    0.00%    0.00%                0x20   N/A       0   387122   387137:reader_thd                 0x400c64         0         0      2818      2474     1451         1  [.] read_write_func  false_sharing.exe  false_sharing_example.c:174                        1{ 1 100.0%    n/a}

  -------------------------------------------------------------------------------
      1        0        0     2571        0        0    69861            0x420100
  -------------------------------------------------------------------------------
           0.00%    0.00%    0.00%    0.00%    0.00%   62.14%                 0x8   N/A       0   387122   387134:lock_th                    0x400c08         0         0         0         0    43410         1  [.] read_write_func  false_sharing.exe  false_sharing_example.c:166   0{ 1    n/a 100.0%}
           0.00%    0.00%    0.00%    0.00%    0.00%   37.86%                 0x8   N/A       0   387122   387135:lock_th                    0x400c08         0         0         0         0    26451         1  [.] read_write_func  false_sharing.exe  false_sharing_example.c:166                        1{ 1    n/a 100.0%}
           0.00%    0.00%   32.13%    0.00%    0.00%    0.00%                0x20   N/A       0   387122   387122:false_sharing.e            0x400c74         0         0       607      1127     1669         1  [.] read_write_func  false_sharing.exe  false_sharing_example.c:175   0{ 1 100.0%    n/a}
           0.00%    0.00%   61.45%    0.00%    0.00%    0.00%                0x20   N/A       0   387122   387136:reader_thd                 0x400c74         0         0       746       333     3618         2  [.] read_write_func  false_sharing.exe  false_sharing_example.c:175   0{ 1  99.3%    n/a}  1{ 1   0.7%    n/a}
           0.00%    0.00%    6.42%    0.00%    0.00%    0.00%                0x20   N/A       0   387122   387137:reader_thd                 0x400c74         0         0      1164      1161     1289         1  [.] read_write_func  false_sharing.exe  false_sharing_example.c:175                        1{ 1 100.0%    n/a}   0         0        0         0      1366

```

#### Test case 2: false sharing happens between remote nodes
In another test, only start one reader and one write thread. The reader thread (reader_thd) and writer thread (lock_th) access the same cacheline. To maintain cache-coherence, cacheline transfer between node0 and node1 frequently.
```
# perf c2c record -- numactl -m 0 ./false_sharing.exe 1
135 mticks, reader_thd (thread 1), on node 1 (cpu 80).
148 mticks, lock_th (thread 0), on node 0 (cpu 55).
[ perf record: Woken up 4 times to write data ]
[ perf record: Captured and wrote 9.398 MB perf.data ]

# perf c2c report -d peer --coalesce tid,pid,iaddr,dso -N --stdio
=================================================
            Trace Event Information
=================================================
  Total records                     :     151391
  Locked Load/Store Operations      :          0
  Load Operations                   :     133245
  Loads - uncacheable               :          0
  Loads - IO                        :          0
  Loads - Miss                      :          0
  Loads - no mapping                :          0
  Load Fill Buffer Hit              :          0
  Load L1D hit                      :     130218
  Load L2D hit                      :        109
  Load LLC hit                      :         20
  Load Local HITM                   :          0
  Load Remote HITM                  :          0
  Load Remote HIT                   :       2897 <--- Data Source is from Remote Node
  Load Local DRAM                   :          1
  Load Remote DRAM                  :          0
  Load MESI State Exclusive         :          1
  Load MESI State Shared            :          0
  Load LLC Misses                   :       2898
  Load access blocked by data       :          0
  Load access blocked by address    :          0
  Load HIT Peer                     :       2905
  LLC Misses to Local DRAM          :        0.0%
  LLC Misses to Remote DRAM         :        0.0%
  LLC Misses to Remote cache (HIT)  :      100.0%
  LLC Misses to Remote cache (HITM) :        0.0%
  Store Operations                  :      18146
  Store - uncacheable               :          0
  Store - no mapping                :          0
  Store L1D Hit                     :          0
  Store L1D Miss                    :          0
  Store No available memory level   :      18146
  No Page Map Rejects               :        481
  Unable to parse data source       :          0

=================================================
    Global Shared Cache Line Event Information
=================================================
  Total Shared Cache Lines          :         28
  Load HITs on shared lines         :      32193
  Fill Buffer Hits on shared lines  :          0
  L1D hits on shared lines          :      29288
  L2D hits on shared lines          :          5
  Load HITs on peer cache lines     :       2905 <--- peer core + local_cluster + peer_cluster + remote
  LLC hits on shared lines          :          3
  Locked Access on shared lines     :          0
  Blocked Access on shared lines    :          0
  Store HITs on shared lines        :      11673
  Store L1D hits on shared lines    :          0
  Store No available memory level   :      11673
  Total Merged records              :      11673

=================================================
                 c2c details
=================================================
  Events                            : arm_spe_0/ts_enable=1,load_filter=1,store_filter=1,min_latency=30/
                                    : dummy:u
                                    : memory
  Cachelines sort on                : Snoop Peers
  Cacheline data grouping           : offset,tid,pid,iaddr,dso

=================================================
           Shared Data Cache Line Table
=================================================
#
#        ----------- Cacheline ----------    Snoop  ------- Load Hitm -------    Snoop    Total    Total    Total  --------- Stores --------  ----- Core Load Hit -----  - LLC Load Hit --  - RMT Load Hit --  --- Load Dram ----
# Index             Address  Node  PA cnt     Peer    Total  LclHitm  RmtHitm     Peer  records    Loads   Stores    L1Hit   L1Miss      N/A       FB       L1       L2    LclHit  LclHitm    RmtHit  RmtHitm       Lcl       Rmt
# .....  ..................  ....  ......  .......  .......  .......  .......  .......  .......  .......  .......  .......  .......  .......  .......  .......  .......  ........  .......  ........  .......  ........  ........
#
      0            0x420100   N/A       0   73.67%        0        0        0     2140    18573    11607     6966        0        0     6966        0     9467        0         0        0      2140        0         0         0
      1            0x420180   N/A       0   25.44%        0        0        0      739    25267    20560     4707        0        0     4707        0    19821        0         0        0       739        0         0         0
```



