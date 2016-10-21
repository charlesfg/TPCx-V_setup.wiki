# Help on how to install, clone and manipulate the VMs

#  Maybe, but too complicated
https://www.rivy.org/2013/02/creating-a-kvm-virtual-machine/


# Good Reference 
https://raymii.org/s/articles/virt-install_introduction_and_copy_paste_distro_install_commands.html



# Conventions

TODO:  Explaing the VM naming rules that will help the automation scripts
regex: tpc-(t[1-6])?g[1-4][ab][12]?



# Command that worked, had to install everything interactively

```
virt-install \
    --name tpc0 \
    --memory 4096 \
    --vcpus 2 \
    --disk size=6 \
    --location /home/charles/CentOS-7-x86_64-DVD-1511.iso \
    --os-type linux \
    --os-variant centos7.0 \
    --network bridge=br10,model=virtio \
    --network bridge=br200,model=virtio \
    --graphics none \
    --extra-args 'console=ttyS0,115200n8 serial' \
    --dry-run \
    -d 
```



# Prepare /etc/hosts and reserve the IP-Addresses

I've decided to use a private network for the TPCx-V cluster environment. So I reserved the IP addresses and created the following `/etc/hosts` into the base VM.

```
10.131.6.20     tpc0
10.131.6.30     tpc-drive
10.131.6.31     tpc-g1a
10.131.6.32     tpc-g1b1
10.131.6.33     tpc-g1b2
10.131.6.34     tpc-g2a
10.131.6.35     tpc-g2b1
10.131.6.36     tpc-g2b2
10.131.6.37     tpc-g3a
10.131.6.38     tpc-g3b1
10.131.6.39     tpc-g3b2
10.131.6.40     tpc-g4a
10.131.6.41     tpc-g4b1
10.131.6.42     tpc-g4b2
```

This approach will help to ease all the automations when cloning the virtual machines.

# Clone a VM

```
virt-clone --original tpc0 --name tpc-g1b1 --auto-clone
```

**obs:** Note that the virt-clone copy all disks attached on the VM, so for the flat-files (that are the same for all machines), there's no need to clone it, so remember to detach it first.




## Prepare the target VM

Using the [libguestfs|http://libguestfs.org/]

```bash
# Append the flatfiles

virsh attach-disk tpc-g1b1 --source /var/lib/libvirt/images/tpc-flatfiles.img --target vdb --persistent

# Append the the db data Drive

/opt/tpc/libguestfs-1.34.2/run virt-customize \
--domain tpc-g1b1 \
--hostname tpc-g1b1 \
--edit /etc/sysconfig/network-scripts/ifcfg-eth0:'s/10.131.6.20/10.131.6.32/g' \
--dry-run


virt-customize \
--domain tpc-g1b1 \
--hostname tpc-g1b1 \
--edit /etc/sysconfig/network-scripts/ifcfg-eth0:'s/BOOTPROTO=dhcp/BOOTPROTO=static/g' \
--append-line '/etc/sysconfig/network-scripts/ifcfg-eth0:"IPADDR=10.131.6.32\nNETMASK=255.255.255.0\nDNS1=10.131.6.10"' \
--append-line '/etc/fstab:"/dev/fstab:/dev/vdb1\t/vgenstore\text4\tdefaults\t0\t1"}' \
--dry-run \
--verbose




```


## Configure a Tier B Virtual Machine


Before cloning its better to not had the disk attached permanentelly in the xml configuration of the guest machine. 

We will create some scripts that automate the process described on the section "2.5  Configure a Tier B Virtual Machine" of the user's manual.


### Configure the dbstore foldes

In the root folder create the script `setup_dbstore_folders.sh `:

```bash
#!/bin/bash

mkdir -p /dbstore/tpcv-data
mkdir /dbstore/tpcv-index
mkdir /dbstore/tpcv-temp
chown -R postgres:postgres /dbstore
```


### Configure the postgres 


In the root folder create the script `setup_postgres.sh `:


```bash 
#!/bin/bash -x
PGDATA=/dbstore/tpcv-data
GUEST_IP=`ifconfig | grep 10.131.6 | awk '{print $2}'`

cat << EOF  >>/etc/systemd/system/postgresql-9.3.service
.include /lib/systemd/system/postgresql-9.3.service
Environment=PGDATA=/dbstore/tpcv-data
EOF

mkdir /etc/systemd/system/postgresql-9.3.service.d

cat << EOF  >> /etc/systemd/system/postgresql-9.3.service.d/restart.conf
[Service]
Environment=PGDATA=/dbstore/tpcv-data
EOF

systemctl enable postgresql-9.3.service
/usr/pgsql-9.3/bin/postgresql93-setup initdb
systemctl start postgresql-9.3.service

sed -i 's/peer\|ident/trust/g' /dbstore/tpcv-data/pg_hba.conf


sed -i 's/127.0.0.1\/32/0.0.0.0\/0/g' /dbstore/tpcv-data/pg_hba.conf


sed -i "s/^#listen.*/listen_addresses = '*'/g" /dbstore/tpcv-data/postgresql.conf

sed -i 's/^shared_buffers.*/shared_buffers = 1024MB/g' /dbstore/tpcv-data/postgresql.conf

sed -i 's/^#wal_sync.*/wal_sync_method = open_datasync/g' /dbstore/tpcv-data/postgresql.conf

sed -i 's/^#wal_wri.*/wal_writer_delay = 10ms/g' /dbstore/tpcv-data/postgresql.conf

sed -i 's/^#checkpoint_seg.*/checkpoint_segments = 30/g' /dbstore/tpcv-data/postgresql.conf

sed -i 's/^#checkpoint_comple.*/checkpoint_completion_target = 0.9/g' /dbstore/tpcv-data/postgresql.conf

systemctl restart postgresql-9.3.service

```


In the postgres home folder create the script `create_database.sh `:

```bash
#!/bin/bash -x

sed -i "s/Scaling\[1-4\]/Scaling[1-$(hostname | cut -c6)]/" /opt/VDb/pgsql/scripts/linux/env.sh
cd /opt/VDb/pgsql/scripts/linux
./setup.sh
cd -
```


flatfile_dir=/vgenstore/flat_out




virsh attach-disk tpc-g1b1  --source /var/lib/libvirt/images/tpc_g1b1-dbstore.img --target vdc



```bash

--edit /etc/fstab:'eof && do{print "$_"; print "/dev/vdb1\t/vgenstore\text4\tdefaults\t0\t1\n"}' \
--edit /etc/fstab:'eof && do{print "$_"; print "/dev/vdc1\t/dbstore\text4\tnofail,noatime,nodiratime,nobarrier\t0\t1\n"}' \
 

```



perl -p -e 's/BOOTPROTO=static/BOOTPROTO=staasdadtic/g' /etc/sysconfig/network-scripts/ifcfg-eth0 

perl -pe 'eof && do{chomp; print "$_ 20"; exit}' file.txt



alias tpc0="ssh root@"






# Setup the virst VM Tier A 


```
virt-clone --original tpc0 --name tpc-g1a --auto-clone

/opt/tpc/libguestfs-1.34.2/run virt-customize \
--domain tpc-g1a \
--hostname tpc-g1a \
--edit /etc/sysconfig/network-scripts/ifcfg-eth0:'s/10.131.6.20/10.131.6.31/g' \
--edit /
--dry-run
```


* Follow the instructions on the User guide with the following caveat:
    - When trying to check that you can reach the same database via ODBC use the `./traderesult` instead of `./tradestatus`. The later issue the `SQL Failed` error without any further information, but being able to connect to the database . I lost too much time trying to figure out what was going wrong. After running `tradestatus` I've checked that some queries had `SQL Failed` erros but others had `SQL Success` status



## Change the Two Data Sourses

Usign the SSH passwordless we will change 

```sh
for i in  1 2; do 
H=$(hostname | sed "s/a/b$i/g") ; 
    /opt/tpc/libguestfs-1.34.2/run virt-customize \
        --domain tpc-g1a \
        --hostname tpc-g1a \
        --edit /etc/odbc.ini:"s/tpc-g1b$i/$H/g" \
        --dry-run
done

```

## Create a script to validate all the cloned tpc-gXa

Into the postgres user home create the `tpc-gXa_connectivity_check.sh` script: 

```bash
#!/bin/bash
set -x

cd 
rm -fv /opt/VDb/pgsql/dml/test_programs/traderesult
sed -i 's/DSN=PSQL[1-3]/DSN=PSQL2/g' /opt/VDb/pgsql/dml/test_programs/traderesult.c
for i in  1 2;
do 
    export PGHOST=$(hostname | sed "s/a/b$i/g")

    psql tpcv -c "select count(*) from sector"    
    cd /opt/VDb/pgsql/dml/test_programs
    make traderesult
    ./traderesult 2>&1 | grep Success
    rm -fv traderesult    
    sed -i 's/DSN=PSQL[1-3]/DSN=PSQL3/g' /opt/VDb/pgsql/dml/test_programs/traderesult.c
done

```


tpc0    10.131.6.20
tpc-drive   10.131.6.30
tpc-g1a 10.131.6.31
tpc-g1b1    10.131.6.32
tpc-g1b2    10.131.6.33
tpc-g2a 10.131.6.34
tpc-g2b1    10.131.6.35
tpc-g2b2    10.131.6.36
tpc-g3a 10.131.6.37
tpc-g3b1    10.131.6.38
tpc-g3b2    10.131.6.39
tpc-g4a 10.131.6.40
tpc-g4b1    10.131.6.41
tpc-g4b2    10.131.6.42


TODO: 

 - Configurar os clones do vg[1-4]b[12]