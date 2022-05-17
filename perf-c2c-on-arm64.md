perf-c2c (cache-to-cache) is an interesting feature of Perf tool. It can be use to detect cache False Sharing.
On arm64, due to lack of hardware HITM (hit-modified) snoop flag, cache line false sharing detection has to be inferred from limited information from SPE.

###  Background
* Read first: [C2C - False Sharing Detection in Linux Perf](https://joemario.github.io/blog/2016/09/01/c2c-blog/)
* Read second: [Integration Arm SPE in Perf for Memory Profiling](https://static.linaro.org/connect/lvc21/presentations/lvc21-302.pdf)

On arm64, perf-c2c takes SPE trace data (https://github.com/AmpereComputing/ampere-lts-kernel/wiki/enable-perf-arm_spe), and synthesizes SPE data into meaningful load store data records.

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
.  00000133:  43 0c                                           DATA-SOURCE 12
.  00000135:  00 00                                           PAD
.  00000137:  71 b3 9a e9 bd 3e 07 00 00                      TS 7966055570099
.  00000140:  b0 88 b6 cb 8f 22 d4 ff c0                      PC 0xffd4228fcbb688 el2 ns=1
.  00000149:  00 00 00 00 00 00 00 00 00 00                   PAD
```

At the time of this writing (2022-05-12), the [perf-c2c SPE data source patches](https://patchwork.kernel.org/project/linux-arm-kernel/patch/20220504184850.24986-6-alisaidi@amazon.com/) are still under review.

This patch introduce a tag 'SNOOPX_PEER', which is used by perf-c2c to indicate the severity of cache false-sharing. 'SNOOPX_PEER' counts the SPE data from peer cluster and local cluster. Of course it is not the same as 'HITM'. And 'SNOOPX_PEER' cannot count cache-line from remote node.

```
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
```

###  Have a test
Bellow test shows, using current patches, perf-c2c cannot detect cache false-sharing on remote node. It can detect cache false-sharing on local node.

On 5.18-rc3 kernel, adding two patches: 
* perf: arm-spe: Decode SPE source and use for perf c2c https://lore.kernel.org/lkml/20220426135937.18497-1-alisaidi@amazon.com/
* perf c2c: Support display for Arm64 https://lore.kernel.org/lkml/20220427155013.1833222-1-leo.yan@linaro.org/

Run test case to trigger cache false-sharing, test case from: https://github.com/joemario/perf-c2c-usage-files

#### Test case 1: false sharing happens on both local and remote nodes
The 2 reader threads (reader_thd) and 2 writer threads (lock_th) access the same cacheline. 
```
# perf c2c record -- numactl -m 0 ./false_sharing.exe 2
60 mticks, reader_thd (thread 2), on node 0 (cpu 2).
279 mticks, reader_thd (thread 3), on node 1 (cpu 151).
359 mticks, lock_th (thread 0), on node 0 (cpu 0).
377 mticks, lock_th (thread 1), on node 1 (cpu 150).
[ perf record: Woken up 33 times to write data ]
[ perf record: Captured and wrote 68.448 MB perf.data ]
```

```
# perf c2c report -d peer --coalesce tid,pid,iaddr,dso -N --stdio
=================================================
            Trace Event Information
=================================================
  Total records                     :    1120507
  Locked Load/Store Operations      :          0
  Load Operations                   :     941353
  Loads - uncacheable               :          0
  Loads - IO                        :          0
  Loads - Miss                      :          0
  Loads - no mapping                :          0
  Load Fill Buffer Hit              :          0
  Load L1D hit                      :     923815
  Load L2D hit                      :        206
  Load LLC hit                      :         33
  Load HIT Peer                     :      11403 <---- Hit Peer indicates data comes from cache of other CPU core on within local node
  Load Local HITM                   :          0
  Load Remote HITM                  :          0
  Load Remote HIT                   :          0
  Load Local DRAM                   :        531
  Load Remote DRAM                  :       5365
  Load MESI State Exclusive         :       5896
  Load MESI State Shared            :          0
  Load LLC Misses                   :       5896
  Load access blocked by data       :          0
  Load access blocked by address    :          0
  LLC Misses to Local DRAM          :        9.0%
  LLC Misses to Remote DRAM         :       91.0%
  LLC Misses to Remote cache (HIT)  :        0.0%
  LLC Misses to Remote cache (HITM) :        0.0%
  Store Operations                  :     179154
  Store - uncacheable               :          0
  Store - no mapping                :          0
  Store L1D Hit                     :          0
  Store L1D Miss                    :          0
  Store Any cache Level             :          0
  No Page Map Rejects               :       1127
  Unable to parse data source       :          0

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
# Index             Address  Node  PA cnt     Peer    Total  LclHitm  RmtHitm     Peer  records    Loads   Stores    L1Hit   L1Miss   Anylvl       FB       L1       L2    LclHit  LclHitm    RmtHit  RmtHitm       Lcl       Rmt
# .....  ..................  ....  ......  .......  .......  .......  .......  .......  .......  .......  .......  .......  .......  .......  .......  .......  .......  ........  .......  ........  .......  ........  ........
#
      0            0x420180   N/A       0   97.06%        0        0        0    11068   194163   194163    28858        0        0        0        0   178618        0         3        0         0        0       522      3952
      1            0x420100   N/A       0    2.57%        0        0        0      293     9759     9759    77438        0        0        0        0     8100        0         0        0         0        0         0      1366

```

#### Test case 2: false sharing happens between remote nodes
In another test, only start one reader and one write thread. The reader thread (reader_thd) and writer thread (lock_th) access the same cacheline. To maintain cache-coherence, cacheline transfer between node0 and node1 frequently.
```
# perf c2c record -- numactl -m 0 ./false_sharing.exe 1
130 mticks, reader_thd (thread 1), on node 1 (cpu 150).
145 mticks, lock_th (thread 0), on node 0 (cpu 0).
[ perf record: Woken up 17 times to write data ]
[ perf record: Captured and wrote 35.357 MB perf.data ]
```

```
# perf c2c report -d peer --coalesce tid,pid,iaddr,dso -N --stdio

=================================================
            Trace Event Information
=================================================
  Total records                     :     578589
  Locked Load/Store Operations      :          0
  Load Operations                   :     505914
  Loads - uncacheable               :          0
  Loads - IO                        :          0
  Loads - Miss                      :          0
  Loads - no mapping                :          0
  Load Fill Buffer Hit              :          0
  Load L1D hit                      :     502638
  Load L2D hit                      :        121
  Load LLC hit                      :         14
  Load HIT Peer                     :          6 <---- Only 6 Hit Peer records. It cannot indicate cache false-sharing severity.
  Load Local HITM                   :          0
  Load Remote HITM                  :          0
  Load Remote HIT                   :          0
  Load Local DRAM                   :          8
  Load Remote DRAM                  :       3127 <---- Data-SOURCE is remote, this should be HITM in this test case.
  Load MESI State Exclusive         :       3135
  Load MESI State Shared            :          0
  Load LLC Misses                   :       3135
  Load access blocked by data       :          0
  Load access blocked by address    :          0
  LLC Misses to Local DRAM          :        0.3%
  LLC Misses to Remote DRAM         :       99.7%
  LLC Misses to Remote cache (HIT)  :        0.0%
  LLC Misses to Remote cache (HITM) :        0.0%
  Store Operations                  :      72675
  Store - uncacheable               :          0
  Store - no mapping                :          0
  Store L1D Hit                     :          0
  Store L1D Miss                    :          0
  Store Any cache Level             :          0
  No Page Map Rejects               :        572
  Unable to parse data source       :          0

```



