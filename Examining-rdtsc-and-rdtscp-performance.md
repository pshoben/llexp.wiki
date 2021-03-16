# Benchmarking System Clock 

* What is the overhead of taking a timestamp?
* What is the overhead of **rdtsc** instruction vs **rdtscp** instruction?
* What is the maximum usable resolution of **rdtsc** instruction vs **rdtscp** instruction across different cores?
* Does **rdtsc** instruction return the same value on different cores on the same socket?
* What is the expected difference or drift between cpu cores.

# Results

[Raw Results](https://github.com/pshoben/llexp/blob/main/results/pingpong_compare_210313.md)


### Q. What is the overhead of taking a timestamp?
From 25-35 cycles (which on this machine corresponds to 9-15 ns)

### rdtsc overhead (single core)
```
bench_simple_rdtsc
| option rdtsc | cpu 8 | count 1000000000 | avg 21.685 (cyc) = 9.05679 (ns)  | mad 1.38519 (cyc) = 0.578527 (ns)
| option rdtsc | cpu 4 | count 1000000000 | avg 21.6896 (cyc) = 9.05872 (ns)  | mad 1.37482 (cyc) = 0.574196 (ns)
| option rdtsc | cpu 1 | count 1000000000 | avg 21.692 (cyc) = 9.05972 (ns)  | mad 1.37976 (cyc) = 0.57626 (ns)
| option rdtsc | cpu 5 | count 1000000000 | avg 21.6949 (cyc) = 9.06089 (ns)  | mad 1.39269 (cyc) = 0.581659 (ns)
| option rdtsc | cpu 2 | count 1000000000 | avg 21.6985 (cyc) = 9.06243 (ns)  | mad 1.38054 (cyc) = 0.576584 (ns)
| option rdtsc | cpu 6 | count 1000000000 | avg 21.6992 (cyc) = 9.06271 (ns)  | mad 1.39476 (cyc) = 0.582522 (ns)
| option rdtsc | cpu 3 | count 1000000000 | avg 21.7029 (cyc) = 9.06427 (ns)  | mad 1.38828 (cyc) = 0.579816 (ns)
| option rdtsc | cpu 7 | count 1000000000 | avg 21.7247 (cyc) = 9.07335 (ns)  | mad 1.41214 (cyc) = 0.589783 (ns)
```

### rdtscp overhead (single core)
```
bench_simple_rdtscp
| option rdtscp | cpu 6 | count 1000000000 | avg 35.6601 (cyc) = 14.8935 (ns)  | mad 1.27238 (cyc) = 0.53141 (ns)
| option rdtscp | cpu 5 | count 1000000000 | avg 35.6602 (cyc) = 14.8935 (ns)  | mad 1.27237 (cyc) = 0.531409 (ns)
| option rdtscp | cpu 7 | count 1000000000 | avg 35.6609 (cyc) = 14.8938 (ns)  | mad 1.27313 (cyc) = 0.531724 (ns)
| option rdtscp | cpu 8 | count 1000000000 | avg 35.6613 (cyc) = 14.894 (ns)  | mad 1.27363 (cyc) = 0.531932 (ns)
| option rdtscp | cpu 3 | count 1000000000 | avg 36.0613 (cyc) = 15.0611 (ns)  | mad 0.687646 (cyc) = 0.287197 (ns)
| option rdtscp | cpu 2 | count 1000000000 | avg 36.0628 (cyc) = 15.0617 (ns)  | mad 0.683115 (cyc) = 0.285304 (ns)
| option rdtscp | cpu 4 | count 1000000000 | avg 36.0661 (cyc) = 15.0631 (ns)  | mad 0.675183 (cyc) = 0.281991 (ns)
| option rdtscp | cpu 1 | count 1000000000 | avg 36.0675 (cyc) = 15.0636 (ns)  | mad 0.669144 (cyc) = 0.279469 (ns)
```

### Q. What is the overhead of **rdtsc**  instruction vs **rdtscp** instruction?
A. Recording system time via non-serialising **rdtsc** instruction has overhead of 22 cycles (which on target machine is 9 ns +/-0.5ns)

Recording system time via the partially-serialising **rdtscp** instruction has overhead of 36 cycles (which on target machine is 15 ns +/-0.5ns) 



### Q. What is the maximum usable resolution of **rdtsc** instruction vs **rdtscp** instruction across different cores?

A. Maximum usable resolution on a single core using non-serialising **rdtsc**  (without additional cpuid or fence instructions) is 22 cycles (x ns) however this comes with imprecision on the scale of several x10s of cycles due to micro-optimisations made by the cpu, including instruction reordering.

.. Maximum usable resolution across cores using partially-serialising **rdtscp** instruction is is 45 ns - this is the observed minimum write-to-read latency. 

### Q. Does **rdtsc** instruction return the same value on different cores on the same socket?
A. On this machine, **rdtsc** does not return the same value when read from different cores.

while **rdtscp** *does* return the same value when read from different cores (to an recorded accuracy of <1ns)

### Q. What is the expected difference or drift between cpu cores.

A. On this machine, **rdtsc** readings on CPU1 and CPU2 are out of sync by 110ns - as indicated by negative value for min difference: the read time is observed to occur 110 ns *before* the write time on the other core. 

**rdtscp** readings (without any additional serialisation added) on CPU1 and CPU2 are sychronised to a precision finer then 1ns - as indicated by comparing the min difference values of 46/47 , 44/43 etc.





# Benchmark Results

<table align=center>
  <tr>
    <td >Using rdtsc instruction (without additional serialization) </td>
  </tr>

  <tr>
    <td><img src="https://github.com/pshoben/llexp/blob/main/results/pingpong_compare_210313_avb_rdtsc_cpu_Pingpong-firehose.png"  alt="rdtscp write-to-read latency microbenchmark"> 
  </td>
  </tr>

  <tr>
    <td >Using rdtscp instruction (without additional serialization) </td>
  </tr>

  <tr>
    <td><img src="https://github.com/pshoben/llexp/blob/main/results/pingpong_compare_210313_avb_rdtscp_cpu_Pingpong-firehose.png"  alt="rdtsc Write-to_read latency microbenchmark"> 
  </td>
  </tr>
</table>

## A couple of interesting results:

###  1. When using **rdtscp** (without additional serialising instructions) the minimum Write-to-Read latency achieved is 43ns (or x cycles). 

This is much greater than the [quoted](https://en.wikichip.org/wiki/intel/microarchitectures/cascade_lake) L3 cache latency of 50-70 cycles (approx. 16-23 ns)

```
L3 Cache:
1.375 MiB/core, 11-way set associative, shared across all cores
Note that a few models have non-default cache sizes due to disabled cores
2,048 sets, 64 B line size
Non-inclusive victim cache
Write-back policy
50-70 cycles latency
```

**Why might this be the case?** Perhaps the overhead of write unconstrained overwriting of the output location after every clock instruction (every 25-35 cycles) is undermining the snoop protocol. What does this look like in terms of processor PMU counters ?

# Intel Vtune Microarchitecture Analysis 

The screen grabs show the Intel Vtune - Microarchitecture Summary for 3 of the runs (at block size 16 bytes / 60 bytes / 64 bytes  )

<table align=center >
  <tr>
    <td ><strong>rdtscp - Block Size : 16 bytes (false sharing) </strong></td>
    <td ><strong>rdtscp - Block Size : 60 bytes (load/store splitting)</strong></td>
    <td ><strong>rdtscp - Block Size : 64 bytes (separate cache lines)</strong></td>
  </tr>
  <tr>
    <td >Retiring 11.9% of instructions, at CPI Rate of 6.9</td>
    <td >Retiring 11.6% of instructions, at CPI Rate of 7.1</td>
    <td >Retiring 19% of instructions, at CPI Rate of 4.2</td>
  </tr>
  <tr>
    <td >L1 Bound : 90% / L3 bound: 27% (Contested Accesses 26%) / Store Bound 0%<</td>
    <td >L1 Bound : 57% / L3 bound: 54% (Contested Accesses 19%) / Store Bound 9%</td>
    <td >L1 Bound : 28% / L3 bound: 67% (Contested Accesses 20%) / Store Bound 0%</td>
  </tr>
  <tr>
    <td><img src="https://github.com/pshoben/llexp/blob/main/results/vtune/vtune_clocks_s1_micros.png"  alt="vtune rdtscp Block Size 1"> 
  </td>
    <td><img src="https://github.com/pshoben/llexp/blob/main/results/vtune/vtune_clocks_s12_micros.png"  alt="vtune rdtscp Block Size 60"> 
  </td>
    <td><img src="https://github.com/pshoben/llexp/blob/main/results/vtune/vtune_clocks_s13_micro.png"  alt="vtune rdtscp Block Size 64"> 
  </td>
  </tr>
<table>

# pmu-tools analysis : toplev

Running the toplev tool from the [pmu-tools](https://github.com/andikleen/pmu-tools) package for workload with block size 64 - shows that for 47% of instructions, CPU was stalled due to load accesses to L3 cache or contented with a sibling core (via **MEM_LOAD_RETIRED.L3_HIT** event)

<table><tr>
<td>MEM_LOAD_RETIRED.L3_HIT</td><td>Counts retired load instructions with at least one uop that hit in the L3 cache. <td>
</tr></table>

see [Intel Hardware Events](https://download.01.org/perfmon/index/skylake.html)

## toplev results 
```
# toplev -l3 -C 1 nice -n -20 ../build/clocks/bench_pingpong_rdtscp -s 13
Using level 3.

# 4.19-full-perf on Intel(R) Xeon(R) Silver 4210R CPU @ 2.40GHz [clx/skylake]
BE             Backend_Bound                               % Slots                   85.0
BE/Mem         Backend_Bound.Memory_Bound                  % Slots                   52.9
BE/Core        Backend_Bound.Core_Bound                    % Slots                   32.1
BE/Mem         Backend_Bound.Memory_Bound.L3_Bound         % Stalls                  48.2  <==
        This metric estimates how often the CPU was stalled due to
        loads accesses to L3 cache or contended with a sibling Core...
        Sampling events:  mem_load_retired.l3_hit:pp
BE/Core        Backend_Bound.Core_Bound.Ports_Utilization  % Clocks                  32.6
        This metric estimates fraction of cycles the CPU performance
        was potentially limited due to Core computation issues (non
        divider-related)...
MUX                                                        %                          9.1
        PerfMon Event Multiplexing accuracy indicator
6 results not referenced:  53 81 82 83 84 87
Run toplev --describe L3_Bound^ to get more information on bottleneck
Add --nodes '!+L3_Bound*/4,+MUX' for breakdown.
```
Running the tool at level 1 (-l1 command line option) shows that in addition to 47% of instructions being Backend/Memory-Bound/L3-bound, but also recommends the steps needed to gain further insight : 
```
Add --nodes '!+L3_Bound*/4,+MUX' for breakdown.
```

So re-running the tool, with the additional recommended **--nodes** **'!+L3_Bound*/4,+MUX'** command line option supplied, gives :

```
# toplev -l3 --nodes '!+L3_Bound*/4,+MUX' -C 1 nice -n -20 ../build/clocks/bench_pingpong_rdtscp -s 13
Using level 3.

9 events not counted, 1 events not supported

# 4.19-full-perf on Intel(R) Xeon(R) Silver 4210R CPU @ 2.40GHz [clx/skylake]
BE/Mem         Backend_Bound.Memory_Bound.L3_Bound  % Stalls                  47.3
        This metric estimates how often the CPU was stalled due to
        loads accesses to L3 cache or contended with a sibling Core...
        Sampling events:  mem_load_retired.l3_hit:pp

MUX                                                 %                         50.0
        PerfMon Event Multiplexing accuracy indicator
2 nodes had zero counts: Contested_Accesses Data_Sharing
```


## False Sharing

### 2. The impact of false sharing (due to the two input/output locations sharing the same cache line) is visible, and is more apparent (or perhaps simply less hidden by other factors) with rdtscp :

* Using **rdtsc** : mean write-to-read latency is 80-90 ns at block sizes lower than 64 bytes, and 70-75ns at block sizes 64 bytes and higher. (a 16% improvement)
* Using **rdtscp** : mean write-to-read latency is 130-140ns at block sizes lower than 64 bytes, and 85-90ns at block sizes 64 bytes and higher. (a 35% improvement)

## Cacheline mis-alignment
Cacheline mis-alignment, which is described as as Split Loads and Split Stores here : [hardware events - SkyLake](https://download.01.org/perfmon/index/skylake.html )
 ```
MEM_INST_RETIRED.SPLIT_LOADS	Counts retired load instructions that split across a cacheline boundary.
MEM_INST_RETIRED.SPLIT_STORES	Counts retired store instructions that split across a cacheline boundary.
MEM_INST_RETIRED.LOCK_LOADS_PS	Retired load instructions with locked access. (Precise Event)
MEM_INST_RETIRED.SPLIT_LOADS_PS	Retired load instructions that split across a cacheline boundary. (Precise Event)
MEM_INST_RETIRED.SPLIT_STORES_PS	Retired store instructions that split across a cacheline boundary. (Precise Event)
```
Under profiling, this behaviour is surfacing as a [Store Bound](https://software.intel.com/content/www/us/en/develop/documentation/vtune-help/top/reference/cpu-metrics-reference/store-bound.html) value of 9%, compared to 0% for the other block sizes.

Blocksizes of 16 through to 52 show roughly similar (even if higher by 20-55%) latency as block sizes 64 - 76. 

However there is a catastrophic increase in Write-to-Read Latency (to mean 1600ns +/- 520ns) at block sizes of 56 and 60. 
This is likely caused by the output location straddling two separate cache lines and therefore doubling the number of cacheline transfers, while also inflicting additional congestion pressure on the snoop protocol. Interestingly the impact of the cache misalignment appears in only one of the two directions of data transfer under test.


# Benchmark Description

## name : #PingPong-Firehose# 

* On each CPU, a busy loop runs, performing the following operations 
```
  1. call the rdtsc/rdtscp clock read instruction.
  2. write the value to the output location (16 bytes wide) -> this is the input location on the other core.
  3. read the input location value, this contains the timestamp written by the other core.
  4. if the value has changed, calculate the difference between this value and the last value read.
  5. record basic stats: number of reads, sum of difference, sum of mean difference.
  6. every millionth iteration: calculate the running mean latency and the mean average difference (mad) of latency.
```

* No additional serialisation is performed around the clock instruction - we are only interested in the time it takes the read value to traverse to the other core (i.e. write time on one core to read time on the other core)
* Because of this, the vast majority (>99.9%) of written timestamps are overwritten, and never received by the other core.

* Write to Read Latency is defined as (read-time on CPU A minus write-time on CPU B)

* Reader and Writer threads are pinned to cores, and the cores are isolated to prevent the threads under load from being context switched out to as great an extent as is possible [see: Erik Rigtorp](https://rigtorp.se/low-latency-guide/) Hyperthreading (aka Logical Processor) is disabled.

## Variables: 

### Variable A. Compare two clock instructions:

1. rdtsc instruction
2. rdtscp instruction

### Variable B : Block size in bytes

Block size is incremented from the 16 bytes (the size of the timestamp) by increments of 4. This is to examine the impact to Write-to-Read Latency on false sharing between the two input/output locations. 

Target architecture is Intel Cascade Lake which has invariant and non-stop tsc (given by constant_tsc flag) and as a result has the rdtscp instruction which is partially serialised [rdtscp instruction - Felix Cloutier](https://www.felixcloutier.com/x86/rdtscp).  








