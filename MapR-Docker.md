## Disk Storage Performance

https://docs.docker.com/storage/storagedriver/device-mapper-driver/#device-mapper-and-docker-performance

Performance best practices
Keep these things in mind to maximize performance when using the devicemapper storage driver.

- Use direct-lvm: The loop-lvm mode is not performant and should never be used in production.

- Use fast storage: Solid-state drives (SSDs) provide faster reads and writes than spinning disks.

- Memory usage: the devicemapper uses more memory than some other storage drivers. Each launched container loads one or more copies of its files into memory, depending on how many blocks of the same file are being modified at the same time. Due to the memory pressure, the devicemapper storage driver may not be the right choice for certain workloads in high-density use cases.

- Use volumes for write-heavy workloads: Volumes provide the best and most predictable performance for write-heavy workloads. This is because they bypass the storage driver and do not incur any of the potential overheads introduced by thin provisioning and copy-on-write. Volumes have other benefits, such as allowing you to share data among containers and persisting even when no running container is using them.

## HW Sizing

Example Architecture
The following example architecture provides specifications for a standard compute/storage node for general purposes, and two sample rack configurations made up of the standard nodes. MapR is able to make effective use of more drives per node than standard Hadoop, so each node should present enough face plate area to allow a large number of drives. The standard node specification allows for either 2 or 4 1Gb/s ethernet network interfaces.

Standard Compute/Storage Node
    
    2U Chassis
    Single motherboard, dual socket
    2 x 4-core + 32 GB RAM or 2 x 6-core + 48 GB RAM
    12 x 2 TB 7200-RPM drives
    2 or 4 network interfaces
    (on-board NIC + additional NIC)
    OS on single partition on one drive (remainder of drive used for storage)

Standard 50TB Rack Configuration

    10 standard compute/storage nodes
    (10 x 12 x 2 TB storage; 3x replication, 25% margin)
    24-port 1 Gb/s rack-top switch with 2 x 10Gb/s uplink
    Add second switch if each node uses 4 network interfaces

Standard 100TB Rack Configuration

    20 standard nodes
    (20 x 12 x 2 TB storage; 3x replication, 25% margin)
    48-port 1 Gb/s rack-top switch with 4 x 10Gb/s uplink
    Add second switch if each node uses 4 network interfaces

To grow the cluster, just add more nodes and racks, adding additional service instances as needed. MapR rebalances the cluster automatically.

## Docker Cluster info

https://github.com/docker/swarm/issues/735

    docker -H tcp://<manager_ip:manager_port> info

    curl -s http://localhost:2375/info | jq '.'

## Docker MapR PreRequisite
>
    yum install -y \
      gdisk \
      bind-utils \
      pciutils \
      dmidecode \
      net-tools \
      ethtool \
      syslinux \
      curl \
      device-mapper \
      iputils \
      libsysfs \
      lvm2 \
      openssl \
      python-devel \
      sysstat \
      which \
      wget \
      hdparm \
      sdparm \
      rpcbind \
      nfs-utils \
      redhat-lsb-core \
      atop \
      dstat \
      git \
      htop \
      iftop \
      iotop \
      jq \
      lsof \
      nc \
      nmap \
      ntpdate \
      patch \
      smartmontools \
      tmux \
      tree \
      vim \
      xml2 \
      zsh \
     java-1.8.0-openjdk-devel \
      clustershell

## GLibC in Centos6
### Method 1

>
    wget http://copr-be.cloud.fedoraproject.org/results/mosquito/myrepo-el6/epel-6-x86_64/glibc-2.17-55.fc20/glibc-2.17-55.el6.x86_64.rpm; \
    wget http://copr-be.cloud.fedoraproject.org/results/mosquito/myrepo-el6/epel-6-x86_64/glibc-2.17-55.fc20/glibc-common-2.17-55.el6.x86_64.rpm; \
    wget http://copr-be.cloud.fedoraproject.org/results/mosquito/myrepo-el6/epel-6-x86_64/glibc-2.17-55.fc20/glibc-devel-2.17-55.el6.x86_64.rpm; \
    wget http://copr-be.cloud.fedoraproject.org/results/mosquito/myrepo-el6/epel-6-x86_64/glibc-2.17-55.fc20/glibc-headers-2.17-55.el6.x86_64.rpm

    rpm -Uvh glibc-2.17-55.el6.x86_64.rpm \
    glibc-common-2.17-55.el6.x86_64.rpm \
    glibc-devel-2.17-55.el6.x86_64.rpm \
     glibc-headers-2.17-55.el6.x86_64.rpm

### Method 2

>
    yum -y install glibc-devel.i686 glibc-devel

  download gcc4.6.2 from : http://ftp.gnu.org/gnu/gcc/gcc-4.6.2/gcc-4.6.2.tar.gz
  Go to Terminal as root

    tar xzf gcc-4.6.2.tar.gz
    cd gcc-4.6.2
    ./contrib/download_prerequisites
    cd ..
    mkdir objdir
    cd objdir
    $PWD/../gcc-4.6.2/configure --prefix=/opt/gcc-4.6.2
    make
    make install

    mv /usr/lib64/libstdc++.so.6 /usr/lib64/libstdc++.so.6.backup
    cp /opt/gcc-4.6.2/lib64/libstdc++.so.6 /usr/lib64
    cp /opt/gcc-4.6.2/lib64/libstdc++.so.6.0.16 /usr/lib64

## Check GLibC version

>
    strings libstdc++.so.6|grep GLIBC	
    ldd --version
	
## Add MapR user and group

>
    groupadd -g 5000 mapr; \
    useradd -g 5000 -u 5000 mapr 	

    yum install -y mapr-zookeeper mapr-cldb mapr-historyserver mapr-webserver mapr-resourcemanager mapr-nodemanager

    maprcli  disk add -disks /dev/sdx -host 127.0.0.1
    
    docker run --rm -ti --privileged --cap-add SYS_ADMIN --cap-add SYS_RESOURCE  -p 8080:8080 -h cluster1.mapr_net --net mapr_net -v /mfs/tenantstorage/container1:/mfs mapr-centos6:1.0.2 bash
  
    docker run --rm -ti --privileged --cap-add SYS_ADMIN --cap-add SYS_RESOURCE  -p 8080:8080 -h cluster1.mapr_net --net mapr_net --device /dev/sdb1 -v /sys/fs/cgroup:/sys/fs/cgroup:ro mapr-bluedata-centos7 bash
  
    docker run --rm -ti --privileged --cap-add SYS_ADMIN --cap-add SYS_RESOURCE  -p 8080:8080 -h cluster1.mapr_net --net mapr_net --device /dev/sdb1 -v /sys/fs/cgroup:/sys/fs/cgroup:ro centos7-systemd bash 

    docker run --rm -ti --privileged --cap-add SYS_ADMIN --cap-add SYS_RESOURCE  -p 8080:8080 -p 8443:8443 -h cluster1.mapr_net --net mapr_net --device /dev/sdb1 -v /sys/fs/cgroup:/sys/fs/cgroup:ro josephlim75/mapr-control:1.0.0-centos7 /opt/mapr/bin/start-mapr

    export MAPR_SUBNETS=10.0.0.0/24

    /opt/mapr/server/configure.sh -C cluster1.mapr_net:7222 -Z cluster1.mapr_net:5181 -HS cluster1.mapr_net -N cluster1  --isvm
    /opt/mapr/server/disksetup -F /tmp/disks.txt

## One time of SystemD service

https://developers.redhat.com/blog/2014/05/05/running-systemd-within-docker-container/

    FROM centos:7
    MAINTAINER "tedp.support" <tedp.support@tsys.com>
    ENV container docker
    RUN (cd /lib/systemd/system/sysinit.target.wants/; for i in *; do [ $i == systemd-tmpfiles-setup.service ] || rm -f    $i; done); \
    rm -f /lib/systemd/system/multi-user.target.wants/*;\
    rm -f /etc/systemd/system/*.wants/*;\
    rm -f /lib/systemd/system/local-fs.target.wants/*; \
    rm -f /lib/systemd/system/sockets.target.wants/*udev*; \
    rm -f /lib/systemd/system/sockets.target.wants/*initctl*; \
    rm -f /lib/systemd/system/basic.target.wants/*;\
    rm -f /lib/systemd/system/anaconda.target.wants/*;
    VOLUME [ "/sys/fs/cgroup" ]
    CMD ["/usr/sbin/init"]

You can create a systemd unit file of service type oneshot for your bash script. The oneshot type represents short-lived process, usually run as one-off task. systemd waits for the process to exit before continuing on with other units.

For example,

> 
    [Unit]
    Description=my only-once script

    [Service]
    Type=oneshot
    ExecStart=/bin/bash /path/to/only_once_script.sh
    RemainAfterExit=true
    StandardOutput=journal

    [Install]
    WantedBy=multi-user.target
  
Note that RemainAfterExit must be set to true if you want systemd to consider the service as active after the start action completed successfully.

Take a look at Example 2 and Example 3 in the systemd https://www.freedesktop.org/software/systemd/man/systemd.service.html.

## Run Docker and Login into container using nsenter

    docker run --privileged -d -h $HOSTNAME --dns-search $DNS_SEARCH -v /sys/fs/cgroup:/sys/fs/cgroup:ro -p 8000:8000 -p 8004:8004 --name="$CONTAINER_NAME" $IMAGE_NAME

    # Get the PID of the Heat Container
    CONTAINER_PID="$(docker inspect --format={{.State.Pid}} $CONTAINER_NAME)"

    #Use nsenter to enter the namespaces of the running Heat container.
    nsenter -m -u -n -i -p -t $CONTAINER_PID /bin/bash

    exit $?

## MapR File Storage

The following example creates a 20 GB flat file (bs=1G specifies 1 gigabyte blocks, multiplied by count=20) at /root/storagefile:

    $ dd if=/dev/zero of=/root/storagefile bs=1G count=20

Then, you would add the following to the disk list file /tmp/disks.txt to be used by disksetup:

    /root/storagefile

## Running privileged containers as system services in Swarm mode

https://github.com/kylemanna/docker-openvpn/blob/master/docs/systemd.md

https://suda.pl/privileged-containers-in-swarm/

	[Unit]
	# Set it to your description
	Description=My Docker Container service
	# Make sure Docker and networking are set up before running this
	After=network.target docker.socket
	Requires=docker.socket

	[Service]
	# Equivalent of Docker's `restart_policy`
	RestartSec=10
	Restart=always
	# Give `docker pull` some time
	TimeoutStartSec=90
	# Use instance name as the container name
	Environment="CONTAINER_NAME=%i"
	# Set it to your image name
	Environment="IMAGE_NAME=alpine:latest"

	# Remove any stale containers
	ExecStartPre=-/usr/bin/docker rm -f $CONTAINER_NAME
	# Pull the image
	ExecStartPre=-/usr/bin/docker pull $IMAGE_NAME
	# Start the container in the foreground
	ExecStart=/usr/bin/docker run --rm --name ${CONTAINER_NAME} ${IMAGE_NAME}
	# Stop command
	ExecStop=/usr/bin/docker stop $CONTAINER_NAME

	[Install]
	WantedBy=multi-user.target

As my-service@.service (replace my-service with your service name) and save it in /lib/systemd/system on Ubuntu or /var/systemd/system on other systems.

Now you can create an instance of your service. The @ in service name made it an instantiated unit allowing it to have multiple instances from one config file:

    $ sudo systemctl enable --now my-service@INSTANCE_NAME.service

To check the status and logs of your service, you can use systemctl status and journalctl:

    $ sudo systemctl status my-service@INSTANCE_NAME.service
    $ sudo journalctl --unit my-service@INSTANCE_NAME.service -r

## Hadoop remote

    hadoop fs -cp file://data/test.xls hdfs://192.16.4.43:9000/user/data/
OR 
    hadoop fs -cp file://data/test.xls hdfs://NameNode1:9000/user/data/

     $hive -e 'select * from test' > /home/test/abc.txt | scp /home/test/abc.txt 
     username@remote_hostname:/remote_directory/path

The problem is that Hive is not really a single machine program.  It has part that runs locally and part that runs all over the cluster.  The preferred setting would be to have your data file in maprFS and use a path like `maprfs:///mapr/cluster-name/user/foo/blah/bam`

This would allow you to see the file via NFS as well as from a map-reduce program such as Hive runs

## Working with ISILON

Update to the original scenario.  

In MapR-4.1 and MapR-5.0 I have verified that you can perform the following and it will work with Isilon 7.2.0.1 (I have not tested older versions of Isilon)

You will need to modify 

    > /opt/mapr/hadoop/hadoop-2*/etc/hadoop/core-site.xml

 with the following:

    <property>
      <name>fs.hdfs.impl</name>
      <value>org.apache.hadoop.hdfs.DistributedFileSystem</value>
    </property>

You can then run commands such as follows to be able to perform FS activities on Isilon:
    hadoop fs -ls hdfs://isilon.ip.address:8020/pathname
 
More extensive testing would need to be done to validate if this extends to all ecosystem/etc.  Note that you may need to restart NM/RM/etc in order for MR jobs to be able to leverage this.