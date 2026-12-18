# ARP

ARP stands for Address Resolution Protocol and it translates IP addresses (L3 addresses) into MAC addresses (L2 addresses).

Every device stores the mapping in its ARP cache. To see it, run `ip neigh show`:

```bash
s-gas@hauslab:~$ ip -4 neigh show
192.168.178.24 dev enp0s31f6 lladdr 32:c1:04:3b:02:03 STALE 
192.168.178.29 dev enp0s31f6 lladdr 42:8d:31:3b:aa:b8 STALE 
172.18.0.3 dev br-0a7df831698c lladdr 1e:9d:01:7d:35:bf STALE 
192.168.178.34 dev enp0s31f6 lladdr 7a:93:3e:f2:4a:f5 STALE 
192.168.178.23 dev enp0s31f6 lladdr ce:ba:d5:f5:21:28 STALE 
192.168.178.1 dev enp0s31f6 lladdr 34:e1:a9:65:89:fb REACHABLE 
172.18.0.12 dev br-0a7df831698c lladdr 1a:58:0e:63:90:16 REACHABLE 
192.168.178.28 dev enp0s31f6 FAILED 
172.18.0.2 dev br-0a7df831698c lladdr 86:c4:fe:1b:9b:2d REACHABLE 
192.168.178.22 dev enp0s31f6 lladdr 9a:83:14:af:0e:41 STALE 
94.139.23.40 dev enp0s31f6 FAILED 
172.18.0.5 dev br-0a7df831698c lladdr e6:cc:3c:22:bc:7f STALE 
192.168.178.37 dev enp0s31f6 lladdr 02:b9:77:ce:7f:ca DELAY 
192.168.178.36 dev enp0s31f6 lladdr 22:fe:50:14:d0:c4 REACHABLE 
192.168.178.3 dev enp0s31f6 lladdr ec:b5:fa:9b:a0:b2 STALE 
172.18.0.10 dev br-0a7df831698c lladdr 26:5b:98:af:ff:a9 STALE 
185.40.234.77 dev enp0s31f6 FAILED 
172.18.0.7 dev br-0a7df831698c lladdr 02:e2:2b:28:66:9c STALE 
192.168.178.35 dev enp0s31f6 lladdr f6:41:2e:80:8d:67 REACHABLE 
```
