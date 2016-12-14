# Virtualization Tools


## KVM 

- Instalation 

```
sudo apt-get install -y qemu-kvm libvirt-bin ubuntu-vm-builder bridge-utils
```

### Simplifing the image creation with uvt-kvm in Ubuntu

```
# uvtools for ubuntu
sudo apt-get -y install uvtool

# sync the xenial image
sudo uvt-simplestreams-libvirt -v sync release=xenial arch=amd64

uvt-kvm create test --memory 512 --disk 8 --cpu 1

# to avoid the error: 
# Requested operation is not valid: network 'default' is not active
sudo virsh net-start default

ssh ubuntu@$(uvt-kvm ip test)

```


* When installing the VM's by the uvt-kvm the images are located on `/var/lib/uvtool/libvirt`


## Errors: 

 - **Error**: _uvt-kvm: error: libvirt: Requested operation is not valid: network 'default' is not active_
     + Check for `sudo virsh net-list --all` and if it is inactivated try: `sudo virsh net-start default`
     + 
```
# Get Ip from gest in virsh
    for mac in `virsh domiflist b2bua |grep -o -E "([0-9a-f]{2}:){5}([0-9a-f]{2})"` ; do arp -e |grep $mac  |grep -o -P "^\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}" ; done


```


### KVM Sources
 - https://help.ubuntu.com/community/KVM/Installation
 - https://help.ubuntu.com/lts/serverguide/cloud-images-and-uvtool.html




```
```


## Xen



### Instalation 

#### PAckage Manager

I'll be using the Xen 4.4, so I'm basing the commands on that version :

```
sudo apt-get install -y xen-hypervisor-4.4-amd64 xen-tools libosinfo-bin 

```

* Kernel after/before instalation of Xen

```
Previous: 4.4.0-45-generic #66-Ubuntu SMP Wed Oct 19 14:12:37 UTC 2016
After: 4.4.0-47-generic #68-Ubuntu SMP Wed Oct 26 19:39:52 UTC 2016
```

####  From Sources




### Creating images


* Using libvirt to create a test image 

```
sudo apt-get install virtinst

```

```
virt-install \
    --name testXen \
    --memory 512 \
    --vcpus 1 \
    --disk u16.04.img,size=6 \
    --location http://ftp.ubuntu.com/ubuntu/dists/xenial/main/installer-amd64/ \
    --graphics none \
    --extra-args 'console=ttyS0,115200n8 serial' \
    --dry-run \
    -d 
    
sudo virt-install -n web_devel -r 256 \
--disk path=/var/lib/libvirt/images/web_devel.img,bus=virtio,size=4 -c \
ubuntu-16.04-server-i386.iso --network network=default,model=virtio \
--graphics vnc,listen=0.0.0.0 --noautoconsole -v

sudo virt-install \
    --connect xen:/// \
    --name testxn \
    --memory 512 \
    --vcpus 1 \
    --disk /var/lib/libvirt/images/testxn.img,size=6 \
    --location ubuntu-16.04.1-server-i386.iso \
    --graphics none \
    --network network=default,model=virtio \
    --extra-args 'console=ttyS0,115200n8 serial' \
    -v \
    -d \
    --dry-run 


sudo virt-install \
    --name testxn2 \
    --connect xen:/// \
    --memory 512 \
    --vcpus 1 \
    --disk /var/lib/libvirt/images/testxn2.img,size=6 \
    --location ubuntu-16.04.1-server-i386.iso \
    --graphics none \
    --extra-args 'console=ttyS0,115200n8 serial' \
    --network network=default \
    -d \
    -v \
    --dry-run



sudo virt-install \
    --name testxn3 \
    --ram 512 \
    --connect xen:/// \
    --disk path=./ubuntu1404.qcow2,size=8 \
    --vcpus 1 \
    --os-type linux \
    --os-variant ubuntu16.04 \
    --network bridge=default \
    --graphics none \
    --console pty,target_type=serial \
    --location ubuntu-16.04.1-server-i386.iso \
    --extra-args 'console=ttyS0,115200n8 serial' \
    -d \
    -v \
    --dry-run


```


* Couldn't create xen guest image using libvirt.  I'll post question on xen-user-mailing list (later)


### Using xen-create-image

```

sudo xen-create-image --hostname=testxn4 \
  --memory=512mb \
  --vcpus=1 \
  --lvm=xubuntu-vg \
  --dhcp \
  --pygrub \
  --dist=xenial


```

 * The log file for this operation can be found in `/var/log/xen-tools/testxn4.log`. The result output is:  

```
General Information
--------------------
Hostname       :  testxn4
Distribution   :  xenial
Mirror         :  http://archive.ubuntu.com/ubuntu
Partitions     :  swap            128M  (swap)
                  /               4G    (ext3)
Image type     :  full
Memory size    :  512mb
Bootloader     :  pygrub

Networking Information
----------------------
IP Address     : DHCP [MAC: 00:16:3E:CA:B6:65]


Creating swap on /dev/xubuntu-vg/testxn4-swap
Done

Creating ext3 filesystem on /dev/xubuntu-vg/testxn4-disk
Done
Installation method: debootstrap
Done

Running hooks
Done

No role scripts were specified.  Skipping

Creating Xen configuration file
Done

No role scripts were specified.  Skipping
Setting up root password
Generating a password for the new guest.
All done


Logfile produced at:
         /var/log/xen-tools/testxn4.log

Installation Summary
---------------------
Hostname        :  testxn4
Distribution    :  xenial
MAC Address     :  00:16:3E:CA:B6:65
IP Address(es)  :  dynamic
SSH Fingerprint :  SHA256:g/B22MHTr6CQ9VPuifojsc5VPgv4Fe4zzJL0HFFv2Jo (DSA)
SSH Fingerprint :  SHA256:w8dDU8yfXc+6/uUe3o5u4Ehv9X9M1NZslkCXIMKhFMg (ECDSA)
SSH Fingerprint :  SHA256:gYH39kqx9EYbi6xCn6bb2AljZbFRH1iiTNMXdIT+DRg (ED25519)
SSH Fingerprint :  SHA256:0Qm2s52FUL2/5O0gYSaaxG2bvKJxzvVPKvQ5AWO52HE (RSA)
Root Password   :  TwUzN4snXX5FsCmDZWBY9rJ

```

* Then :

```
sudo xl create  /etc/xen/testxn4.cfg
sudo xl console testxn4
```


* Note: The command above failed with the error: `libxl: error: libxl_device.c:1138:device_hotplug_child_death_cb: script: Could not find bridge device xenbr0`. Then if checked that the configured bridge was the virbr0 (`brctl show`) and changed the `/etc/xen/testxn4.cfg` to have the vif line to `vif = [ 'mac=00:16:3E:CA:B6:65,bridge=virbr0' ]`


####  Migrating the images created on xen to libvirt

```
sudo virsh -c xen:/// domxml-from-native xen-xm /etc/xen/testxn4.cfg > testxn4.xml
sudo virsh -c xen:/// create testxn4.xml
```


### Migrating images created on KVM using libvirt to xen






### Xen References

 - https://help.ubuntu.com/community/Xen
 - https://wiki.xenproject.org/wiki/Xen_Project_Beginners_Guide
 - 


# Port Forwarding (did not worked)

```
# only in user mode
virsh qemu-monitor-command --hmp tpc-drive 'hostfwd_add ::55522-:22'
```

## Using iptables
```
iptables -t nat -A PREROUTING -p tcp -d 200.131.6.113 --dport 50022 -j DNAT --to-destination 10.131.6.30:22

 
```
- Also Check : https://wiki.libvirt.org/page/Networking

/sbin/iptables -t nat -A PREROUTING -p tcp -d 200.131.6.113 --dport 50022 -j DNAT --to-destination 10.131.6.30:22

/sbin/iptables -I FORWARD -m state -d 10.131.6.0/24 --state NEW,RELATED,ESTABLISHED -j ACCEPT


 - http://blog.adamspiers.org/2012/01/23/port-redirection-from-kvm-host-to-guest/

help for migration
grantmasterflash@gmail.com
