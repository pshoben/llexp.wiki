# Benchmarking linux queues 

## Test 1 Baseline : MRMW queue implemented using simple std::queue and std::mutex

### TL;DR baseline achieves its lowest queue latency of :

 0.7us average (1.3us/1.9us/2.6us) at (+1st/+2nd/+3rd sigmas*), 
 this was acheived at 128-bit message rate of 250 msg/sec (= throughput 0.03 Mbit/sec)

* min latency achieved with 2 threads, at 128-bit message rate of 250 msg/sec (= throughput 0.03 Mbit/sec)
* at rate of 1000K msg/sec (=throughput 122 Mbit/sec) this produced queue latency of : 1us average (22us/52us/77us) at (+1st/+2nd/+3rd sigmas*)
* adding additional threads (1 thread per core) produced noticable degradation of minimum latency stats across a range of message rates.

[Raw Results](https://github.com/pshoben/llexp/blob/main/benchmark_v2_results_date_210218_Feb021613682643_std_queue_isolcpus.md)

[*68–95–99.7 rule]( https://en.wikipedia.org/wiki/68%E2%80%9395%E2%80%9399.7_rule)
