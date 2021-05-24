[Good source](https://docs.ceph.com/docs/giant/start/quick-ceph-deploy/)

# Ceci est un titre

* 

# STARTING OVER

```
ceph-deploy purge be-1-10-r410 be-1-11-r410 be-1-12-r410 be-1-13-r410 be-1-14-r410 
ceph-deploy purgedata be-1-10-r410 be-1-11-r410 be-1-12-r410 be-1-13-r410 be-1-14-r410 
ceph-deploy forgetkeys
rm ceph.*
```

[Source : Mimic is retired](https://ceph.io/category/releases/)

# Add the Ceph repository to your yum configuration file at /etc/yum.repos.d/ceph.repo

```
cat << EOM > /etc/yum.repos.d/ceph.repo
[ceph-noarch]
name=Ceph noarch packages
baseurl=https://download.ceph.com/rpm-nautilus/el7/noarch
enabled=1
gpgcheck=1
type=rpm-md
gpgkey=https://download.ceph.com/keys/release.asc
EOM
```

# Prepair

## OPEN REQUIRED PORTS

```
sudo firewall-cmd --reload
```

### Monitors

```
sudo iptables -D INPUT -i em1 -p tcp -s 192.168.1.0/255.255.255.0 --dport 6789 -j ACCEPT
sudo iptables -A INPUT -i em2 -p tcp -s 192.168.2.0/255.255.255.0 --dport 6789 -j ACCEPT
```

### MDS and MGR

```
sudo iptables -D INPUT -i em1 -m multiport -p tcp -s 192.168.1.0/255.255.255.0 --dports 6800:7300 -j ACCEPT
sudo iptables -A INPUT -i em2 -m multiport -p tcp -s 192.168.2.0/255.255.255.0 --dports 6800:7300 -j ACCEPT
```

### OSDs

```
sudo  iptables -D INPUT -i em1 -p tcp -s 192.168.1.0/255.255.255.0 --dport 6800:7300 -j ACCEPT
sudo  iptables -A INPUT -i em2 -p tcp -s 192.168.2.0/255.255.255.0 --dport 6800:7300 -j ACCEPT
```

```
sudo  iptables -A INPUT -i em1 -p tcp -s 192.168.1.0/255.255.255.0 --dport 6800:7300 -j ACCEPT
sudo  iptables -A INPUT -i em2 -p tcp -s 192.168.2.0/255.255.255.0 --dport 6800:7300 -j ACCEPT
```

```
sudo /sbin/service iptables save
```

## Install ceph-deploy on the admin node

```
sudo yum install ceph-deploy
```

## Generate the SSH keys

```
ssh-keygen
```

## Copy the key to each Ceph Node

```
ssh-copy-id -f cephuser@be-1-9-r410
ssh-copy-id -f cephuser@be-1-10-r410
ssh-copy-id -f cephuser@be-1-11-r410
ssh-copy-id -f cephuser@be-1-12-r410
ssh-copy-id -f cephuser@be-1-13-r410
ssh-copy-id -f cephuser@be-1-14-r410
```

or

```
ssh-keyscan  be-1-10-r410 be-1-11-r410 be-1-12-r410 be-1-13-r410 node4 >> ~/.ssh/known_hosts

```

## Modify the \~/.ssh/config

```
vim /var/opt/ceph/.ssh/config
```

```
Host client
    	Hostname be-1-9-r410
    	User cephuser

Host mon0
    	Hostname be-1-10-r410
    	User cephuser

Host osd1
    	Hostname be-1-11-r410
    	User cephuser

Host osd2
    	Hostname be-1-12-r410
    	User cephuser

Host osd3
    	Hostname be-1-13-r410
    	User cephuser

Host admin
    	Hostname be-1-14-r410
    	User cephuser
```

# CREATE A CLUSTER

## Create the cluster by specifying it's monitor

```
ceph-deploy new mon0
```

* Edit the file `ceph.conf`

```
vim ceph.conf
```

* Add the tow last lines of the code bellow:

```
[global]
fsid = 5c747cd4-12da-41d6-97e9-149c4eb4459b
mon_initial_members = be-1-10-r410
mon_host = 192.168.2.253
auth_cluster_required = cephx
auth_service_required = cephx
auth_client_required = cephx
public network = 192.168.1.0/24
cluster network = 192.168.2.0/24
osd pool default size = 2
```

## Install Ceph packages on monitors and OSDs nodes

[mimic retired: source](https://ceph.io/category/releases/)

* Do not install.

```
ceph-deploy install mon0 osd1 osd2 osd3 client4 
ceph-deploy install --release nautilus mon0 osd1 osd2 osd3 client4 
```

* Stable nautilus release

```
ceph-deploy install --release nautilus be-1-10-r410 be-1-11-r410 be-1-12-r410 be-1-13-r410 be-1-9-r410  
```

## Deploy the initial monitor(s) and gather the keys

```
ceph-deploy mon create-initial
```

* Si ça ne marche pas :

```
sudo systemctl stop ceph-mon@be-1-10-r410
```

* Puis :

```
sudo systemctl start ceph-mon@be-1-10-r410
```

## Copy the configuration file and admin key to Ceph Nodes

```
ceph-deploy admin be-1-10-r410 be-1-11-r410 be-1-12-r410 be-1-13-r410
```

# Prepare the OSDs HDD

```
gdisk /dev/sdb
```

* Tape x to enter expert mode
* Tape z to wipe the disk

```
	dmsetup table
```

* Remove the entry :

```
dmsetup remove -f  NAMEOFDEVICE
```

* No prepare the HDD to be used as OSD.

```
sudo parted -s /dev/sdb mklabel gpt mkpart primary xfs 0% 100%
sudo mkfs.xfs /dev/sdb -f
sudo blkid -o value -s TYPE /dev/sdb
```

```
ceph-deploy disk list be-1-11-r410
ceph-deploy disk zap be-1-11-r410 /dev/sdb

ceph-deploy disk list be-1-12-r410
ceph-deploy disk zap be-1-12-r410 /dev/sdb

ceph-deploy disk list be-1-13-r410
ceph-deploy disk zap be-1-13-r410 /dev/sdb
```

# Create OSDs

## Create

```
ceph-deploy osd create --data /dev/sdb be-1-11-r410
ceph-deploy osd create --data /dev/sdb be-1-12-r410
ceph-deploy osd create --data /dev/sdb be-1-13-r410
```

## STARTING OSDs DAEMONs

[Source](https://docs.ceph.com/docs/master/rados/operations/operating/)

* On be-1-11-r410

```
sudo systemctl start ceph-osd@0
```

* On be-1-12-r410

```
sudo systemctl start ceph-osd@1
```

* On be-1-13-r410

```
sudo systemctl start ceph-osd@2
```

# Cluster Expanding

## add an mds

```
ceph-deploy mds create be-1-10-r410
```

## add a cluster mgr

```
ceph-deploy mgr create be-1-10-r410
```

## Copy the configuration file and admin key to the admin node and Ceph Nodes

```
ceph-deploy admin {admin-node} {ceph-node}
```

## Ensure that you have the correct permissions for the ceph.client.admin.keyring.

```
sudo chmod +r /etc/ceph/ceph.client.admin.keyring
```

## add a mons

(Not run)

```
ceph-deploy mon add be-1-11-r410
ceph-deploy mon add be-1-12-r410
```

# ADD AN RGW INSTANCE (By default, the RGW instance will listen on port 7480.)

```
ceph-deploy rgw create be-1-10-r410
```

# Issue

* If the cluster shows `ceph usage: 0 B used, 0 B / 0 B avail` when runing `sudo ceph -s` try this:
* Stop the firewall `sudo systemctl stop firewalld` on all nodes.
* Then run `ceph -s`
* Then, start the firewall on all the nodes again `sudo systemctl start firewalld`

# BLOCK DEVICE QUICK START

[Source](https://docs.ceph.com/docs/giant/start/quick-rbd/)

## From the monitor

```
ceph osd pool create rbd 2
sudo rbd pool init rbd
```

## On the ceph-client node, create a block device image.

* *192.168.1.253* is the public network address

```
rbd create foo --size 4096 --image-feature layering -m 192.168.1.253 -k /etc/ceph/ceph.client.admin.keyring -p rbd
```

## On the ceph-client node, map the image to a block device.

* *192.168.1.253* is the public network address

```
sudo rbd map foo --name client.admin -m 192.168.1.253 -k /etc/ceph/ceph.client.admin.keyring -p rbd
```

result :

`rbd: warning: image already mapped as /dev/rbd0`

`/dev/rbd3`

## Use the block device by creating a file system on the ceph-client node.

```
sudo mkfs.ext4 -m0 /dev/rbd/rbd/foo
```

## Mount the file system on the ceph-client node.

```
sudo mkdir /mnt/ceph-block-device
sudo mount /dev/rbd/rbd/foo /mnt/ceph-block-device
cd /mnt/ceph-block-device
```

# BLOCK DEVICE SKLAB

## From the monitor

```
ceph osd pool create sklabpool 2
sudo rbd pool init sklabpool
```

## On the ceph-client node, create a block device image.

* *192.168.2.253* is the public network address

```
rbd create sklabdevice --size 12288 --image-feature layering -m 192.168.2.253 -k /etc/ceph/ceph.client.admin.keyring -p sklabpool
```

## On the ceph-client node, map the image to a block device.

* *192.168.2.253* is the public network address

```
sudo rbd map sklabdevice --name client.admin -m 192.168.2.253 -k /etc/ceph/ceph.client.admin.keyring -p sklabpool
```

## Use the block device by creating a file system on the ceph-client node.

```
sudo mkfs.ext4 -m0 /dev/rbd/sklabpool/sklabdevice
```

```
sudo mkfs.ext4 -m0 /dev/rbd/sklabpool/sklabdevice
```

## Mount the file system on the ceph-client node.

```
sudo mkdir /mnt/sklab-ceph-block-device
sudo mount /dev/rbd/sklabpool/sklabdevice /mnt/sklab-ceph-block-device
cd /mnt/sklab-ceph-block-device
```

# BLOCK DEVICE Data with Erasure coded pools

## USING ERASURE CODED POOLS

```
ceph osd erasure-code-profile set ec-42-profile k=4 m=2 crush-failure-domain=host crush-device-class=hdd
ceph osd pool create data_ec42 2 erasure ec-42-profile
ceph osd pool set data_ec42 allow_ec_overwrites true
```

```
 ceph osd pool create ec_replicated_pool 2
 sudo rbd pool init ec_replicated_pool
```

```
ceph osd pool create data_pool_ec42 2 erasure ec-42-profile
```

## On the ceph-client node, create a block device image.

* *192.168.2.253* is the public network address

```
rbd create datadevice_ec42 --size 12288 --image-feature layering -m 192.168.2.253 -k /etc/ceph/ceph.client.admin.keyring -p data_ec42
```

## On the ceph-client node, map the image to a block device.

* *192.168.2.253* is the public network address

```
sudo rbd map sklabdevice --name client.admin -m 192.168.2.253 -k /etc/ceph/ceph.client.admin.keyring -p sklabpool
```

## Use the block device by creating a file system on the ceph-client node.

```
sudo mkfs.ext4 -m0 /dev/rbd/sklabpool/sklabdevice
```

```
sudo mkfs.ext4 -m0 /dev/rbd/sklabpool/sklabdevice
```

## Mount the file system on the ceph-client node.

```
sudo mkdir /mnt/sklab-ceph-block-device
sudo mount /dev/rbd/sklabpool/sklabdevice /mnt/sklab-ceph-block-device
cd /mnt/sklab-ceph-block-device
```

cephfs_data

.

.

.

.

.

.

.

.

.

.

.

. .

.

.

.

.

.

.

.

.

.

.

.

# CREATE A CEPH FILE SYSTEM

[Source](https://docs.ceph.com/docs/master/cephfs/createfs/)

* From the monitor:

```
ceph osd pool create cephfs_data 128
ceph osd pool create cephfs_metadata 64
```

## CREATING A FILE SYSTEM

```
ceph fs new cephfs cephfs_metadata cephfs_data
ceph fs ls
ceph mds stat
```

# CEPHFS CLIENT CAPABILITIES

[Source](https://docs.ceph.com/docs/master/cephfs/client-auth/)

```
[root@be-1-10-r410 ceph]# ceph fs authorize cephfs client.node4 / rw
```

result:

```
[client.node4] key = AQCf4DZfZP7SOBAA6neIXYisil0kKHtvBuv2WQ==
```

## Mount ceph file system

mount -t ceph 192.168.1.253:6789:/ /mnt/mycephfs -o name=admin,secret=AQDfhTpf1+odKRAAd9tfv7LIhbND2DKCcindKg==

AQAZejZf2xWZHhAAIMuEqPYb5Sp1kuVaK7T/RQ==

sudo ceph-fuse -k ./ceph.client.admin.keyring -m 192.168.1.253:6789 /mnt/mycephfs