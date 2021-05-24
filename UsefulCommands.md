# Commands

## Config 

* Set `mon-allow-pool-delete` to true

```
ceph tell mon.\* injectargs '--mon-allow-pool-delete=true'
```

* Restart the monitor

```
systemctl restart ceph-mon.target
```

* Remove a pool

```
sudo ceph osd pool delete .rgw.root  .rgw.root --yes-i-really-really-mean-it
```


* Check or watch cluster health:

 ```
 ceph status || ceph -w
 ```

* Check cluster usage stats: 

```
ceph df  ||  ceph df detail
```

* Check placement group stats: 

```
ceph pg dump
```

* View the CRUSH map:

```
ceph osd tree
```

* Create or remove OSDs: 

```
ceph osd create || ceph osd rm
```

* Create or delete a storage pool: 

```
ceph osd pool create || ceph osd pool delete
```

* Repair an OSD: 

```
ceph osd repair
```

* Benchmark an OSD: 

```
ceph tell osd.* bench
```

Added an awesome new storage device to your cluster? Use ceph tell to see how well it performs by running a simple throughput benchmark. By default, the test writes 1 GB in total in 4-MB increments.

* Adjust an OSD’s crush weight: 

```
ceph osd crush reweight
```

Ideally, you want all your OSDs to be the same in terms of thoroughput and capacity...but this isn't always possible. When your OSDs differ in their key attributes, use ceph osd crush reweight to modify their weights in the CRUSH map so that the cluster is properly balanced and OSDs of different types receive an appropriately-adjusted number of I/O requests and data.

* List cluster keys: 

```
ceph auth list
```

Ceph uses keyrings to store one or more Ceph authentication keys and capability specifications. The ceph auth list command provides an easy way to to keep track of keys and capabilities

* Get Statistics for Stuck PGs

```
ceph pg dump_stuck inactive|unclean|stale|undersized|degraded [--format <format>] [-t|--threshold <seconds>]
```

* Get a PG Map

```
ceph pg map {pg-id}
```

* Get a PGs Statistics

```
ceph pg {pg-id} query
```

* Explicitly list stuck placement groups 

```
ceph pg dump_stuck stale
ceph pg dump_stuck inactive
ceph pg dump_stuck unclean
```












