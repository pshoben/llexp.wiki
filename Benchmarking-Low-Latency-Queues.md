# Benchmarking Low Latency Queues 

* What is the fastest way to pass data between threads with lowest possible latency ?
* When is a spinlock faster than lockfree queue ?
* How fast is a simple std::queue synchronised using std::mutex implementation ?
* Can max throughput be increased while achieving target latency by adding more readers and writers?

### TL;DR Results : 
1. boost::lockfree::queue beats both std::queue and boost::circular_buffer synchronised by either std::mutex or pthread_spinlock by a large degree at 99.9th percentile
2. boost::lockfree queue achieves smallest queue latency approaching 0.5us (median) and 0.75us (at 99.9th percentile)
3. boost::lockfree queue achieves smallest queue latency at input message rate between 1,000-100,0000 messages/sec




<table align=center>
  <tr>
    <td >Input rate : 1K msg/sec </td>
  </tr>

  <tr>
    <td><img src="https://github.com/pshoben/llexp/blob/main/results/benchmark1_compare_210302_bv_1000.png"  alt="queue latency microbenchmark 1K msg/sec"> 
  </td>
  </tr>

  <tr>
    <td >Input rate : 10K msg/sec </td>
  </tr>
  <tr>
    <td><img src="https://github.com/pshoben/llexp/blob/main/results/benchmark1_compare_210302_bv_10000.png"  alt="queue latency microbenchmark 10K msg/sec"></td>
  </tr>

  <tr>
    <td >Input rate : 100K msg/sec </td>
  </tr>
  <tr>
    <td><img src="https://github.com/pshoben/llexp/blob/main/results/benchmark1_compare_210302_bv_100000.png"  alt="queue latency microbenchmark 100K msg/sec"></td>
   </tr> 
</table>

[Raw Results](https://github.com/pshoben/llexp/blob/main/results/benchmark1_compare_210302.md)


### Q. What is the fastest way to pass data between threads with lowest possible latency ?

A. On the [target architecture](../results/target_architecture.md)  - Centos8/[Cascade Lake](https://en.wikichip.org/wiki/intel/xeon_silver/4210r) - use **boost::lockfree::queue** shared between reader and writer threads that are pinned to individual CPUs, and CPUs isolated from scheduler and kernel interrupts. Test runs achieved queue latency approaching 0.5us (median) and 0.75us (at 99.9th percentile) at input message rate between 1,000-100,0000 messages/sec.
 
### Q. When is a spinlock faster than std::mutex ?

A. It depends on which type of queue is being locked, and whether the reader thread drains the queue each time it holds the lock:

1. In this benchmark, with this workload, spinlock is slower than mutex at all percentiles when synchronising a std::queue.
2. Spinlock is twice as fast as mutex at the median when synchronising a boost::circular_queue (without draining), but the difference between the two types of lock disappears towards 99.9th percentile.
3. Spinlock is twice as fast as mutex at all percentiles up to 99.9th when synchronising a boost::circular_queue (with draining).

### Q. When is a spinlock faster than lockfree queue ?
A. Never in this benchmark. Lockfree queue is always faster at the median, an significantly ( x4 times ) at the 99.9th percentile.

### Q. How fast is a simple std::queue synchronised using std::mutex implementation ?

Test runs achieved queue latency on std::queue synced by std::mutex approaching 1.1us (median) and 9.3us (at 99.9th percentile) at input message rate between 1,000-100,0000 messages/sec.
 

### Q. Can max throughput be increased while achieving target latency by adding more readers and writers?
A. Not tested in this benchmark.

# Histograms
The histograms below compare baseline of mutex+dr (std::mutex / std::queue with drain) vs boost::lockfree:

<table align=center>
  <tr>
    <td >Input rate : 100K msg/sec </td>
  </tr>
  <tr>
    <td><img src="https://github.com/pshoben/llexp/blob/main/results/histograms_compare_210313.png"  alt="queue latency histogram 100K msg/sec"></td>
   </tr> 
</table>



# Benchmark Description
## Measure Queue Latency with steady input ; 2 readers x 2 writers ; message length 32 bytes

* Measures the queue latency when passing messages between threads/cores using a single shared queue for all.
* Queue Latency is defined as (read-time - write-time) using a shared clock synced between cores.

* Steady state input, (not bursty or randomized) Incidental variation is smoothed at the input side to produce an average target input rate.

* Reader and Writer threads are pinned to cores, and the cores are isolated to prevent the threads under load from being context switched out to as great an extent as is possible [see: Erik Rigtorp](https://rigtorp.se/low-latency-guide/) Hyperthreading (aka Logical Processor) is disabled.

## Variables: 

### Variable A. Compare 10 algorithms:

1. *mutex* :: std::queue, synchronised via std::mutex. Read thread does not drain the queue. (Mutex is unlocked after each message)
2. *mut+drain* :: std::queue, synchronised via std::mutex. Read thread drains the queue before releasing the mutex.
3. *mutex  cb* :: boost::circular_buffer, synchronised via std::mutex. Read thread does not drain the queue. (Mutex is unlocked after each message)
4. *mut+dr cb* :: boost::circular_buffer, synchronised via std::mutex. Read thread drains the queue before releasing the mutex.

5. *spinlock* :: std::queue, synchronised via pthread_spinlock. Read thread does not drain the queue. (Spinlock is unlocked after each message)
6. *spindrain* :: std::queue, synchronised via pthread_spinlock. Read thread drains the queue before releasing the spinlock.
7. *spin cb* :: boost::circular_buffer, synchronised via pthread_spinlock. Read thread does not drain the queue. (Spinlock is unlocked after each message)
8. *spindr cb* :: boost::circular_buffer, synchronised via pthread_spinlock. Read thread drains the queue before releasing the spinlock.

9. *lockfree* :: boost::lockfree::queue. Read thread does not drain the queue. (no inner loop)
10. *lockfr-dr* :: boost::lockfree::queue. Read thread drains the queue before taking the read timestamp for the batch.

### Variable B : Input Throughput in messages/sec. 

6 runs are performed at message rates of : 10, 100, 1K, 10K, 100K, 1M msg/sec.







