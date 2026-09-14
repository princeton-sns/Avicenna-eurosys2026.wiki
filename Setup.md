## Cluster prerequisites
The scripts assume a cluster where every machine is reachable over SSH, and the repo lives at the same absolute path on every node.

When running on Emulab/Cloudlab, I name nodes as `node-0`, `node-1`, `node-2`, etc. The control node is `node-0`. `node-1` = master, `node-2...node-(n+1)` = replicas, the rest = client machines. 

On each node:

`sudo apt install golang-go gnuplot python3 python3-numpy python3-pandas`

`./change_node_limits.bash`

`tc`-based WAN emulation additionally needs `sudo` and the `ifb` kernel module. 

## Build
Run `make`

The Makefile sets `GOPATH=$(pwd)` and `GO111MODULE=off`.

Note that the `make` only runs on the machine you launch it from. If you make a code change, you should build on all nodes, or share the directory over NFS. 

## Emulate the WAN (optional)
`tcwat-emulab/` installs `netem` delay between sites. Edit the `SITE_*` and `LATENCY_*` arrays in `settcwan.sh` for your topology, then:

`./tcwan-emulab/settcwan-all.sh     # install`

`./tcwan-emulab/addjitter-all.sh    # optional jitter`

`./tcwan-emulab/cleanup-all.sh      # remove`

Note: `*-all.sh` drivers `cd` into hardcoded paths. Fix those to your own path first. 