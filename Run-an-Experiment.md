## How to use scripts
`./experimentscripts/startexpt-multishard.sh <proto> <n> <clients> <cnodes> <seconds> <percent_mocked> <tag> <slowdown_ms> [shards] [skewness]`

Example: 5 replicas, 40 clients over 10 client nodes, 90s, all requests ghosted, 100ms injected slowdown:

`./experimentscripts/startexpt-multishard_5r.sh avicenna 5 40 10 90 100 mytest 100 1 0.01`

* `<proto>`: replication protocols, such as `avicenna`, `copilot`, `epaxos`, `fvc`, etc. 
* Use the `_3r` / `_5r` variant matching your replica count — they differ only in which `experimentscripts/configs/serverconfig*.txt` they pass. Those files pin replica IDs to specific nodes, which matters because Avicenna's phase‑0 leader is replica 0.

## Parameters to tune
### Runtime (no rebuild)
Script arguments above, plus defaults near the top of `startexpt-multishard*.sh`: `reqs`, `numkeys`, `writes`, etc. 

### Compile-time (rebuild and redeploy required)
Some most important examples:

`BATCH_INTERVAL`: batching interval. In LAN, it is usually less than 1ms; in WAN, we use 10ms.

`OBJ_LATENCY_COM`: objective function in Avicenna that triggers rotation. `100`=max, `0`=mean, `1-99`=that percentile, `101-199`=throughput under percentile _x-100_, `201-299`=tail average beyond _x-200_.

`REQUIRED_PERCENT_IMPROVEMENT`: Relative margin the shadow must beat the real by to trigger rotation.

`REQUIRED_TOTAL_IMPROVEMENT`: Absolute margin.

`REQUIRED_TOTAL_AND_PERCENT`: A bool flag. Set to `true` if you want both relative and absolute margins; set to `false` if you only want the relative margin. 

`WINDOW_SIZE` / `CLEANUP_INTERVAL`:  Sliding window over latency samples, and how often it is pruned. 

`SORT_RTT`: Whether to decide the rotation order based on latency order or replica-ID order. Set to `true` when you want to decide the order on the run based on inter-replica RTTs, usually the first time you run in a setup. Set to `false` when you want to use replica-ID as the fixed order to maintain determinism across runs. 

`CLIENT_TIMEOUT_INTERVAL`: Client retransmit timeout interval. 