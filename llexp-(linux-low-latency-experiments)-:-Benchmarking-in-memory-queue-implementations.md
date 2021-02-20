# Benchmarking Low Latency Queues 

* What is the optimal way to pass data between threads with lowest possible latency ?
* When is a spinlock faster than lockfree queue ?
* How fast is a simple std::queue synchronised using std::mutex implementation ?
* Can max throughput be increased while achieving target latency by adding more readers and writers?

This benchmark tests the performance of a series of implementations of MRMW (multiple reader multiple writer) and SRSW (single reader single writer) queue implementations, to see how they perform under different workloads, possibly to identify the optimal implementation for a particular requirement.

Benchmark A (Min Latency) - measures the queue latency when passing messages between cores using a single shared queue for all.
 
Readers and Writers are pinned to cores, and the cores are isolated to prevent the threads under load from being context switched out (to as great an extent as is possible [https://rigtorp.se/low-latency-guide/]) Hyperthreading (aka Logical Processor) is disabled.

Queue Latency is defined as (read-time - write-time) using a shared clock synced between cores.



## Test 1 Baseline : MRMW queue implemented using simple std::queue and std::mutex

### TL;DR baseline achieves its lowest queue latency of :

 0.7us average (1.3us/1.9us/2.6us) at (+1st/+2nd/+3rd sigmas*), 
 this was acheived at 128-bit message rate of 250 msg/sec (= throughput 0.03 Mbit/sec)

* min latency achieved with 2 threads, at 128-bit message rate of 250 msg/sec (= throughput 0.03 Mbit/sec)
* at rate of 1000K msg/sec (=throughput 122 Mbit/sec) this produced queue latency of : 1us average (22us/52us/77us) at (+1st/+2nd/+3rd sigmas*)
* adding additional threads (1 thread per core) produced noticable degradation of minimum latency stats across a range of message rates.

[Raw Results](https://github.com/pshoben/llexp/blob/main/benchmark_v2_results_date_210218_Feb021613682643_std_queue_isolcpus.md)

[*68–95–99.7 rule]( https://en.wikipedia.org/wiki/68%E2%80%9395%E2%80%9399.7_rule)
