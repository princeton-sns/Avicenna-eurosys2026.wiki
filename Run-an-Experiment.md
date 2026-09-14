## How to use scripts
`./experimentscripts/startexpt-multishard.sh <proto> <n> <clients> <cnodes> <seconds> <percent_mocked> <tag> <slowdown_ms> [shards] [skewness]`

Example: 5 replicas, 40 clients over 10 client nodes, 90s, all requests ghosted, 100ms injected slowdown:

`./experimentscripts/startexpt-multishard_5r.sh avicenna 5 40 10 90 100 mytest 100 1 0.01`

* `<proto>`: replication protocols, such as `avicenna`, `copilot`, `epaxos`, `fvc`, etc. 
* Use the `_3r` / `_5r` variant matching your replica count — they differ only in which `experimentscripts/configs/serverconfig*.txt` they pass. Those files pin replica IDs to specific nodes, which matters because Avicenna's phase‑0 leader is replica 0.