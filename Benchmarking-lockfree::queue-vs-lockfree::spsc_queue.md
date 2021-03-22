# Benchmarking boost::lockfree::queue vs boost::lockfree::spsc_queue

Boost Version : 1.66 ​[boost::lockfree](https://www.boost.org/doc/libs/1_66_0/doc/html/lockfree.html)
Target Architecture : [target architecture](https://github.com/pshoben/llexp/blob/8a0a2e91487ea8ca6baf86fe2991b6fc38ffe45b/results/target_architecture.md)  - Centos8/[Cascade Lake](https://en.wikichip.org/wiki/intel/xeon_silver/4210r) 

In cases where global ordering of messages is not required, it is possible to configure 2 writers each feeding a separate **boost::spsc_queue** where the reader thread consumes both queues in a round robin fashion. This might provide a performance improvement over a multiple-writer/multiple-reader queue, and the purpose of this benchmark is to discover if and when that is the case.

* What is the latency / throughput profile for **lockfree::queue** with 2 writers and 1 reader ?
* What is the latency / throughput profile for 2x **lockfree::spsc_queue** and 1 reader consuming both?
* Should I use **lockfree::spsc_queue** over **lockfree::queue** ?

### TL;DR Results : 

1. at throughputs of < 50K msg/sec - **lockfree::queue** has lower latency (600ns) than 2x **lockfree::spsc_queue**(2000ns) at the 99.9th percentile 
2. at throughputs > 50K msg/sec - **lockfree::queue** has higher latency (600ns) than 2x **lockfree::spsc_queue** (380ns) at the 99.9th percentile 
3. **lockfree::queue** produces stable median write-to-read latency (480ns) and stable 99.9th percentile (620ns) up to an observed breakdown threshold at throughputs > 1M msg/sec.
4. **lockfree::spsc_queue** produces stable median write-to-read latency (270ns) at throughputs up to 7.5M msg/sec, but produces U-shaped 99.9th percentile latency as throughput increases.



<table align=center>
  <tr>
    <td >Latency / Throughput profile : lockfree vs spsc_queue </td>
  </tr>

  <tr>
    <td><img src="https://github.com/pshoben/llexp/blob/main/results/latency_throughput_2wr1_compare_avb_boost_lockfree_name_avb.png"  alt="latency/throughput of boost::lockfree::queue vs lockfree::spsc_queue"> 
  </td>
  </tr>

</table>

[Raw Results](https://github.com/pshoben/llexp/blob/main/results/latency_throughput_2wr1_compare.md)

### Q.  What is the latency / throughput profile for **lockfree::queue** with 2 writers and 1 reader ?



A. During this test, **lockfree::queue** maintained a very stable latency profile (480ns median up to 620ns at 99.9th percentile) at all throughputs from the lowest through to a breakdown threshold at approx. 1M msg/sec. Beyond that level of throughput, latency increased very sharply at all percentiles.

### Q. What is the latency / throughput profile for 2x **lockfree::spsc_queue** and 1 reader consuming both?

A. In contrast, the 2x **lockfree::spsc_queue** arrangement latency produced significantly lower median write-to-read latency (280ns) which remained stable at that level at all throughputs up to 7.5M msg/sec. However the 99.9th percentile latency profile was U-shaped : achieving 1000-2000ns at lower throughputs (<50K msg/sec), dropping to a stable 380ns up to 7.5M msg/sec, then increasing from that point.



### Q. Should I use **lockfree::spsc_queue** over **lockfree::queue** ?

A. On the [target architecture](../results/target_architecture.md)  - Centos8/[Cascade Lake](https://en.wikichip.org/wiki/intel/xeon_silver/4210r) 
- for most stable median write-to-read latency (480ns) and most stable at 99.9th percentile (620ns) use **lockfree::queue** 
- for lower median write-to-read latency (270ns) at the expense of less stable 99.9th percentile latency (500-2000ns) use  **lockfree::spsc_queue**.

# Benchmark Description
## Measure Queue Latency with steady input ; 1 readers x 2 writers ; message length 64 bytes

* Measures the queue latency when passing messages between threads/cores.
* Queue Latency is defined as (read-time - write-time) using a constant, non-stop clock that is synced between cores (using rdtscp instruction).

* Steady state input, (not bursty or randomized) Incidental variation is smoothed at the input side to produce an average target input rate.

* Reader and Writer threads are pinned to cores, and the cores are isolated to prevent the threads under load from being context switched out to as great an extent as is possible [see: Erik Rigtorp](https://rigtorp.se/low-latency-guide/) Hyperthreading (aka Logical Processor) is disabled.

## Variables: 

### Variable A. Compare 2 configurations:

1. *lockfree* :: a single **boost::lockfree::queue** is shared between both writers and the single reader.
2. *spsc2to1* :: Each writer pushes to a separate **boost::lockfree::spsc_queue**. The reader thread consumes from the 2x queues in a round robin fashion.


### Variable B : Input Throughput in messages/sec. 

runs are performed at message rates of : 5K, 7.5K, 10K, 25K, 50K, 75K, 100K, 250K, 500K, 750K, 1M , 2.5M, 5M, 7.5M msg/sec.


Boost Version : 1.66 [boost::lockfree](https://www.boost.org/doc/libs/1_66_0/doc/html/lockfree.html)

