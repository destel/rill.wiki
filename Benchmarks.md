To better understand the performance characteristics of Rill, a series of benchmarks were performed on a MacBook Pro M2 Max. Each benchmark is performed against a channel of 100k integers, at different levels of concurrency (1,2,4,8), and with varying amounts of work per iteration:
- A busy loop was used to simulate a CPU-bound workload
- time.Sleep was used to simulate an I/O-bound workload


Additionally, there are two benchmarks that serve as baselines:
- ErrGroup + SetLimit, where a new goroutine is spawned for each channel item
- ErrGroup with fixed number of goroutines (worker pool)




| Method | Concurrency | 1μs busy loop | 10μs busy loop | 1μs sleep | 10μs sleep | Allocs/op | B/op |
|--------|---------|----------------:|-----------------:|-----------:|------------:|-----------:|------:|
| ErrGroupWithSetLimit | 1 | 218531833&nbsp;ns/op | 1146390499&nbsp;ns/op | 481882764&nbsp;ns/op | 1569552834&nbsp;ns/op | 200001 | 5600136 |
| ErrGroupWithSetLimit | 2 | 124182653&nbsp;ns/op | 590644854&nbsp;ns/op | 293238573&nbsp;ns/op | 766368792&nbsp;ns/op | 200007 | 5602990 |
| ErrGroupWithSetLimit | 4 | 116164097&nbsp;ns/op | 347600042&nbsp;ns/op | 134030745&nbsp;ns/op | 394443472&nbsp;ns/op | 200010 | 5605173 |
| ErrGroupWithSetLimit | 8 | 116755486&nbsp;ns/op | 251444742&nbsp;ns/op | 76061694&nbsp;ns/op | 218647817&nbsp;ns/op | 200000 | 5600053 |
| ErrGroupWithWorkerPool | 1 | 157628440&nbsp;ns/op | 1070065542&nbsp;ns/op | 389682959&nbsp;ns/op | 1505031126&nbsp;ns/op | 0 | 41 |
| ErrGroupWithWorkerPool | 2 | 98502243&nbsp;ns/op | 645473250&nbsp;ns/op | 240243217&nbsp;ns/op | 740995583&nbsp;ns/op | 0 | 32 |
| ErrGroupWithWorkerPool | 4 | 70661732&nbsp;ns/op | 369048014&nbsp;ns/op | 135748313&nbsp;ns/op | 368215347&nbsp;ns/op | 0 | 24 |
| ErrGroupWithWorkerPool | 8 | 85432523&nbsp;ns/op | 275167875&nbsp;ns/op | 70875400&nbsp;ns/op | 186602958&nbsp;ns/op | 0 | 29 |
| ForEach | 1 | 159580077&nbsp;ns/op | 1072244042&nbsp;ns/op | 392763861&nbsp;ns/op | 1489722917&nbsp;ns/op | 0 | 68 |
| ForEach | 2 | 99347489&nbsp;ns/op | 644313146&nbsp;ns/op | 240087758&nbsp;ns/op | 741440334&nbsp;ns/op | 0 | 80 |
| ForEach | 4 | 71316752&nbsp;ns/op | 364494652&nbsp;ns/op | 134345094&nbsp;ns/op | 369602903&nbsp;ns/op | 0 | 64 |
| ForEach | 8 | 84495190&nbsp;ns/op | 276267854&nbsp;ns/op | 68944641&nbsp;ns/op | 186505736&nbsp;ns/op | 0 | 29 |
| MapAndDrain | 1 | 156800661&nbsp;ns/op | 1091518834&nbsp;ns/op | 415814028&nbsp;ns/op | 1500481500&nbsp;ns/op | 0 | 27 |
| MapAndDrain | 2 | 117838088&nbsp;ns/op | 659681292&nbsp;ns/op | 256209625&nbsp;ns/op | 743612938&nbsp;ns/op | 0 | 32 |
| MapAndDrain | 4 | 96687226&nbsp;ns/op | 384215639&nbsp;ns/op | 136647854&nbsp;ns/op | 370182875&nbsp;ns/op | 0 | 32 |
| MapAndDrain | 8 | 87198372&nbsp;ns/op | 334040458&nbsp;ns/op | 79791104&nbsp;ns/op | 187653424&nbsp;ns/op | 0 | 34 |
| Reduce | 1 | 159801369&nbsp;ns/op | 1070754041&nbsp;ns/op | 394507583&nbsp;ns/op | 1505162625&nbsp;ns/op | 0 | 27 |
| Reduce | 2 | 99016781&nbsp;ns/op | 641583958&nbsp;ns/op | 243294933&nbsp;ns/op | 738433208&nbsp;ns/op | 0 | 64 |
| Reduce | 4 | 71186005&nbsp;ns/op | 363286431&nbsp;ns/op | 135991266&nbsp;ns/op | 370837847&nbsp;ns/op | 0 | 12 |
| Reduce | 8 | 87029161&nbsp;ns/op | 275286636&nbsp;ns/op | 69897620&nbsp;ns/op | 187040451&nbsp;ns/op | 0 | 16 |
