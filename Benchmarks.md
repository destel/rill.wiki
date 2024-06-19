Go channels are a fundamental and convenient feature for handling concurrency and communication between goroutines. However, it's important to note that channels come with a certain overhead. The impact of this overhead varies depending on the workload and the level of concurrency.

To better understand the performance characteristics of Rill, a series of benchmarks were performed on a MacBook Pro M2 Max. These benchmarks use different levels of concurrency (1,2,4,8) and simulate different workloads:
- A busy loop to simulate a CPU-bound workload
- time.Sleep to simulate an I/O-bound workload

Additionally, there are two benchmarks that serve as baseline
- A basic non-concurrent for loop
- WaitGroup at different levels of concurrency. While it would be fair to benchmark ErrGroup here, it was not included to avoid adding additional dependencies

### Key Takeaways

- The overhead of Go channels is negligible for I/O-bound workloads, making them suitable for handling concurrent I/O operations.
- For CPU-bound workloads, concurrency benefits become noticeable when the work per iteration is more significant. For very lightweight tasks, the overhead of the channels and concurrency may exceed its benefits.
- Rill offers performance comparable to WaitGroup, but adds error handling, composability, and a more concise syntax on top of that.


### 10μs of work per iteration

```
BenchmarkBasicForLoop-12             	       1	1035813000 ns/op
BenchmarkBasicForLoopWithSleep-12    	       1	1603315625 ns/op

BenchmarkWaitGroup/1-12              	       1	1144675041 ns/op
BenchmarkWaitGroup/2-12              	       2	 683926437 ns/op
BenchmarkWaitGroup/4-12              	       3	 447337042 ns/op
BenchmarkWaitGroup/8-12              	       4	 304930677 ns/op

BenchmarkWaitGroupWithSleep/1-12     	       1	1602476833 ns/op
BenchmarkWaitGroupWithSleep/2-12     	       2	 798756042 ns/op
BenchmarkWaitGroupWithSleep/4-12     	       3	 399456292 ns/op
BenchmarkWaitGroupWithSleep/8-12     	       5	 207303950 ns/op

BenchmarkForEach/1-12                	       1	1144241666 ns/op
BenchmarkForEach/2-12                	       2	 706342084 ns/op
BenchmarkForEach/4-12                	       3	 456353417 ns/op
BenchmarkForEach/8-12                	       3	 363512430 ns/op

BenchmarkForEachWithSleep/1-12       	       1	1602817875 ns/op
BenchmarkForEachWithSleep/2-12       	       2	 792426062 ns/op
BenchmarkForEachWithSleep/4-12       	       3	 394002139 ns/op
BenchmarkForEachWithSleep/8-12       	       6	 197366097 ns/op

BenchmarkMap/1-12                    	       1	1152430416 ns/op
BenchmarkMap/2-12                    	       2	 707602208 ns/op
BenchmarkMap/4-12                    	       3	 475168403 ns/op
BenchmarkMap/8-12                    	       3	 371453209 ns/op

BenchmarkMapWithSleep/1-12           	       1	1606604500 ns/op
BenchmarkMapWithSleep/2-12           	       2	 792874084 ns/op
BenchmarkMapWithSleep/4-12           	       3	 396077417 ns/op
BenchmarkMapWithSleep/8-12           	       6	 198917972 ns/op

BenchmarkReduce/1-12                 	       1	1126126917 ns/op
BenchmarkReduce/2-12                 	       2	 694207896 ns/op
BenchmarkReduce/4-12                 	       3	 450735709 ns/op
BenchmarkReduce/8-12                 	       3	 357348278 ns/op

BenchmarkReduceWithSleep/1-12        	       1	1598675541 ns/op
BenchmarkReduceWithSleep/2-12        	       2	 797494834 ns/op
BenchmarkReduceWithSleep/4-12        	       3	 393562736 ns/op
BenchmarkReduceWithSleep/8-12        	       6	 197085389 ns/op
```


### 1μs of work per iteration
```
BenchmarkBasicForLoop-12             	      10	 110513558 ns/op
BenchmarkBasicForLoopWithSleep-12    	       3	 368332542 ns/op

BenchmarkWaitGroup/1-12              	       6	 166914798 ns/op
BenchmarkWaitGroup/2-12              	      12	 100117642 ns/op
BenchmarkWaitGroup/4-12              	      15	  78779914 ns/op
BenchmarkWaitGroup/8-12              	      12	  95299299 ns/op

BenchmarkWaitGroupWithSleep/1-12     	       3	 382506403 ns/op
BenchmarkWaitGroupWithSleep/2-12     	       5	 231407100 ns/op
BenchmarkWaitGroupWithSleep/4-12     	       8	 137618625 ns/op
BenchmarkWaitGroupWithSleep/8-12     	      15	  69850600 ns/op

BenchmarkForEach/1-12                	       7	 165382923 ns/op
BenchmarkForEach/2-12                	       9	 114388945 ns/op
BenchmarkForEach/4-12                	       9	 118931546 ns/op
BenchmarkForEach/8-12                	       9	 124355852 ns/op

BenchmarkForEachWithSleep/1-12       	       3	 378319000 ns/op
BenchmarkForEachWithSleep/2-12       	       5	 236750841 ns/op
BenchmarkForEachWithSleep/4-12       	       9	 122482866 ns/op
BenchmarkForEachWithSleep/8-12       	      19	  56099068 ns/op

BenchmarkMap/1-12                    	       7	 156021690 ns/op
BenchmarkMap/2-12                    	       9	 117334750 ns/op
BenchmarkMap/4-12                    	      12	 100611507 ns/op
BenchmarkMap/8-12                    	       9	 134365593 ns/op

BenchmarkMapWithSleep/1-12           	       3	 399043986 ns/op
BenchmarkMapWithSleep/2-12           	       4	 250280677 ns/op
BenchmarkMapWithSleep/4-12           	       8	 138104151 ns/op
BenchmarkMapWithSleep/8-12           	      15	  78110430 ns/op

BenchmarkReduce/1-12                 	       7	 154407530 ns/op
BenchmarkReduce/2-12                 	       9	 115423773 ns/op
BenchmarkReduce/4-12                 	       9	 112212574 ns/op
BenchmarkReduce/8-12                 	       9	 126097435 ns/op

BenchmarkReduceWithSleep/1-12        	       3	 389208278 ns/op
BenchmarkReduceWithSleep/2-12        	       5	 236624808 ns/op
BenchmarkReduceWithSleep/4-12        	       9	 120694889 ns/op
BenchmarkReduceWithSleep/8-12        	      20	  56016519 ns/op
```
