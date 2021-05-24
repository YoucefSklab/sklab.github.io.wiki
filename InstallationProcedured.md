# CEPH-DEPLOY SETUP 
```
sudo yum install ceph-deploy
```

# CREATE A CEPH DEPLOY USER

## Generate the SSH keys
```
ssh-keygen
```

## Copy the key to each Ceph Node
```
ssh-copy-id -f cephuser@node
ssh-copy-id -f cephuser@be-1-10-r410
ssh-copy-id -f cephuser@be-1-11-r410
ssh-copy-id -f cephuser@be-1-12-r410
ssh-copy-id -f cephuser@be-1-13-r410
ssh-copy-id -f cephuser@node4
```
or 
```
ssh-keyscan  be-1-10-r410 be-1-11-r410 be-1-12-r410 be-1-13-r410 node4 >> ~/.ssh/known_hosts

```

## Modify the ~/.ssh/config
```
vim /var/opt/ceph/.ssh/config
```


```
Host admin
    	Hostname admin
    	User cephuser

Host mon0
    	Hostname mon0
    	User cephuser

Host osd1
    	Hostname osd1
    	User cephuser

Host osd2
    	Hostname osd2
    	User cephuser

Host osd3
    	Hostname osd3
    	User cephuser

Host client4
    	Hostname client4
    	User cephuser
 ```

## OPEN REQUIRED PORTS




# CREATE A CLUSTER

## Install Ceph packages on monitors and OSDs
```
ceph-deploy install mon0 osd1 osd2 osd3 clien4
```

```
ceph-deploy new mon0
vim ceph.conf
```

```
[global]
fsid = 81a73c59-7610-4dba-8937-6b61a6463771
mon_initial_members = be-1-10-r410
mon_host = 192.168.2.253
auth_cluster_required = cephx
auth_service_required = cephx
auth_client_required = cephx
public network = 192.168.1.0/24
osd pool default size = 2
```



## Deploy the initial monitor(s) and gather the keys
```
ceph-deploy mon create-initial
```

## Copy the configuration file and admin key to Ceph Nodes 

```
ceph-deploy admin be-1-10-r410 be-1-11-r410 be-1-12-r410 be-1-13-r410
```


# create OSDs
```
ceph-deploy osd create --data /dev/sdb be-1-11-r410
ceph-deploy osd create --data /dev/sdb be-1-12-r410
ceph-deploy osd create --data /dev/sdb be-1-13-r410
```

# Cluster Expanding

## add an mds
```
ceph-deploy mds create be-1-10-r410
```

## add a cluster mgr
```
ceph-deploy mgr create be-1-11-r410
```

## add a mons
```
ceph-deploy mon add be-1-11-r410
ceph-deploy mon add be-1-12-r410
```

# ADD AN RGW INSTANCE (By default, the RGW instance will listen on port 7480.)
```
ceph-deploy rgw create be-1-10-r410
```


# Enable the ceph dashboard (from the mgr)
```
sudo  ceph mgr module enable dashboard
```

## configuration of the dashboard

```
sudo ceph dashboard create-self-signed-cert
```

```
sudo openssl req -new -nodes -x509 \ 
-subj "/O=IT/CN=ceph-mgr-dashboard" -days 3650 \  
-keyout dashboard.key -out dashboard.crt -extensions v3_ca
```

# Example :  STORING/RETRIEVING OBJECT DATA

```
cd /var/opt/ceph
mkdir TestFolder
echo {test file content} > TestFolder/fileTest.txt
ceph osd pool create mytest 8
sudo rados put {object-name} TestFolder/fileTest.txt --pool=mytest
sudo rados put test-object-1 TestFolder/fileTest.txt --pool=mytest
sudo rados put myObject1 TestFolder/fileTest.txt --pool=mytest
```

## identify the object location
```
ceph osd map mytest test-object-1
```

## To remove the test object
```
rados rm test-object-1 --pool=mytest
```

## To delete the mytest pool
```
ceph osd pool rm mytest
```



# INSTALL CEPH on the client node, from the admin node
```
ceph-deploy install node4
ceph-deploy admin node4
```


# from the monitor
```
ceph osd pool create rbd 8
sudo rbd pool init rbd
```


# On the ceph-client node, create a block device image
```
rbd create foo --size 4096 --image-feature layering -m 192.168.2.253 -k /etc/ceph/ceph.client.admin.keyring -p rbd
```


#On the ceph-client node, map the image to a block device.
```
sudo rbd map foo --name client.admin -m 192.168.2.253 -k /etc/ceph/
ceph.client.admin.keyring
```


# Use the block device by creating a file system on the ceph-client node.
```
sudo mkfs.ext4 -m0 /dev/rbd/rbd/foo
```

# Mount the file system on the ceph-client node.
```
sudo mkdir /mnt/ceph-block-device
sudo mount /dev/rbd/rbd/foo /mnt/ceph-block-device
cd /mnt/ceph-block-device
```


# To verify that the Ceph Storage Cluster stored the objects
```
sudo rados -p mytest ls
```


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


--
# MOUNT CEPHFS USING KERNEL DRIVER
--
[Source](https://docs.ceph.com/docs/master/cephfs/mount-using-kernel-driver/)

```

```

--
# USING ERASURE CODED POOLS
--
[Source ERASURE CODED POOLS](https://docs.ceph.com/docs/master/install/ceph-deploy/quick-cephfs/#using-erasure-coded-pools)

```
ceph osd erasure-code-profile set ec-42-profile k=4 m=2 crush-failure-domain=host crush-device-class=hdd
ceph osd pool create cephfs_data_ec42 1 erasure ec-42-profile
ceph osd pool set cephfs_data_ec42 allow_ec_overwrites true
ceph fs add_data_pool cephfs cephfs_data_ec42
```

# CEPHFS CLIENT CAPABILITIES
[Source](https://docs.ceph.com/docs/master/cephfs/client-auth/)


```
[root@be-1-10-r410 ceph]# ceph fs authorize cephfs client.node4 / rw
```

result:
```
[client.node4] key = AQD4PzVfv0GpNBAAqzY2GpWyU8Nigdi4Gt8CJw==
```

mount -t ceph 192.168.1.253:6789:/ /mnt/mycephfs -o name=foo,secret=AQAu5ztfZJFlJRAAE2WeEZMetFDxaUBokwyq1A==

sudo ceph-fuse -n client.node4 -m be-1-10-r410:6789 /mnt/mycephfs/


sudo mount -vvvv -t ceph  192.168.2.253:6789,192.168.2.252:6789,192.168.2.251:6789:/ /mnt/mycephfs -o name=node,secretfile=admin.secret


mount -t ceph 192.168.2.253:6789,192.168.2.252:6789,192.168.2.251:6789:/ /mnt/mycephfs -o name=foo

mount -t ceph 192.168.2.253:6789,192.168.2.252:6789,192.168.2.251:6789:/ /mnt/mycephfs -o name=foo

