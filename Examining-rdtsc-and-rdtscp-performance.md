# Benchmarking System Clock 

* What is the overhead of taking a timestamp?
* What is the overhead of rdtsc instruction vs rdtscp instruction?
* What is the maximum usable resolution of rdtsc instruction vs rdtscp instruction across different cores?
* Does rdtsc instruction return the same value on different cores on the same socket?
* What is the expected difference or drift between cpu cores.

### TL;DR Results : 

Target architecture is Intel Cascade Lake which has invariant and non-stop tsc (given by constant_tsc flag) and as a result has the rdtscp instruction which is partially serialised [rdtscp instruction - Felix Cloutier](https://www.felixcloutier.com/x86/rdtscp).  

1. Recording system time via non-serialising rdtsc instruction has overhead of 25 cycles (which on target machine is x ns +/-0.5ns) 
2. Recording system time via partially-serialising rdtscp instruction has overhead of 35 cycles (which on target machine is x ns +/-0.5ns) 
3. Maximum usable resolution on a single core using non-serialising rdtsc (without additional cpuid or fence instructions) is 25 cycles (x ns) however this comes with imprecision in the scale of several 10s of cycles due to micro-optimisations made by the cpu, including instruction reordering.
3. Maximum usable resolution across cores using partially-serialising rdtscp instruction is is 45 ns - this is the observed minimum write-to-read latency. 
4. On this machine, rdtsc does not return the same value when read from different cores: **rdtsc** readings on CPU1 and CPU2 are out of sync by 110ns - as indicated by negative value for min difference: the read time is observed to occur 110 ns *before* the write time on the other core. 
6. **rdtscp** readings (without any additional serialisation added) on CPU1 and CPU2 are sychronised to a precision finer then 1ns - as indicated by comparing the min difference values of 46/47 , 44/43 etc.

## A couple of interesting results:

###  1. When using rdtscp (without additional serialising instructions) the minimum Write-to-Read latency achieved is 43ns (or x cycles). 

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

**Why might this be the case?** Perhaps the overhead of write unconstrained overwriting of the output location after every clock instruction (every 25-35 cycles) is undermining the snoop protocol. A different workload will likely reveal different behaviour.

### 2. The expected impact of false sharing (due to the two input/output locations sharing the same cache line) is not apparent in the firehose benchmark. 

Blocksizes of 16 through to 52 have the same latency as block size > 64. Possibly the unrestrained overwriting of the output location as as possible is introducing a constraint that hides the effect of false sharing in this benchmark.

### 3. There is a noticable jump in Write-to-Read Latency (1700ns mean+mad) at block size of 56 and 60. 

This is likely caused by the output location straddling two separate cache lines and therefore inflicting additional pressure on the snoop protocol.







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







