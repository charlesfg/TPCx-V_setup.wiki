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
     
```
# Get Ip from gest in virsh
    for mac in `virsh domiflist b2bua |grep -o -E "([0-9a-f]{2}:){5}([0-9a-f]{2})"` ; do arp -e |grep $mac  |grep -o -P "^\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}" ; done


```


### KVM Sources
 - https://help.ubuntu.com/community/KVM/Installation
 - https://help.ubuntu.com/lts/serverguide/cloud-images-and-uvtool.html




```
```


## LibVirt

### Instalation : 

```
apt-get install -y  libvirt-bin  python-libvirt  virtinst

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

* Following the instruction on 
    - https://wiki.xenproject.org/wiki/Compiling_Xen_From_Source
    - http://www.cnblogs.com/wubin91/p/4008099.html

*  :warning:   For building xen 4.4.1 I choosed to use the ubuntu 14.04 since it has the 4.9 version of GCC that leads to less error when compiling the old XEN version  :warning:



* Adding dependencies :

 - Run above script 

```sh

set -o errexit

sudo apt-get -y install build-essential

sudo apt-get -y install bcc bin86 gawk bridge-utils iproute libcurl3 libcurl4-openssl-dev bzip2 module-init-tools transfig tgif 
sudo apt-get -y install texinfo texlive-latex-base texlive-latex-recommended texlive-fonts-extra texlive-fonts-recommended pciutils-dev mercurial libjpeg-dev
sudo apt-get -y  install make gcc libc6-dev zlib1g-dev python python-dev python-twisted libncurses5-dev patch libvncserver-dev libsdl-dev 
sudo apt-get -y  install iasl libbz2-dev e2fslibs-dev git-core uuid-dev ocaml ocaml-findlib libx11-dev bison flex xz-utils libyajl-dev
sudo apt-get -y  install gettext libpixman-1-dev libaio-dev markdown pandoc
sudo  apt-get install -y libc6-dev-i386
sudo apt-get install -y  libssl-dev
```


- clone, configure and install 


```
git clone git://xenbits.xen.org/xen.git
git checkout RELEASE-4.4.1

cd ~
git clone https://github.com/hinj/hInjector.git
cd xen
patch -p1  < ../hInjector/hInjector.patch
find . -name \*.\[ch\] -exec  grep  'hinjector_filt' {} \; | wc -l 

./configure --enable-systemd
make world
make install

sudo update-rc.d xencommons defaults 19 18
sudo update-rc.d xendomains defaults 21 20
sudo update-rc.d xen-watchdog defaults 22 23


awk '/menuentry/ && /class/ {count++; print count-1"****"$0 }' /boot/grub/grub.cfg | grep -i "Xen" 

# update grub with the apropriate index (in this case 3)
sudo sed -i 's/GRUB_DEFAULT=[0-9]/GRUB_DEFAULT=3/' /etc/default/grub
sudo update-grub

# reboot

sudo /sbin/ldconfig

```



-  Applying it: 
-  
```
cd xen-4.4.1
patch -p1  < subscript.patch
# check if it was applied 
grep SYMBOLS_ORIGIN -A2  xen/common/symbols.c
```


- Compiling it:

```
make dist
make debball  # to create a installed deb to another host!
dpkg -i --force-overwrite xen-upstream-4.4.1.deb
/sbin/ldconfig
update-grub

```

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


# For compiling Xen 


sudo xen-create-image --hostname=ubuntu14.04 \
  --memory=2gb \
  --vcpus=2 \
  --lvm=xubuntu-vg \
  --size=10gb \
  --dhcp \
  --bridge=virbr0 \
  --pygrub \
  --dist=trusty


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


* Other xm : 

```
General Information
--------------------
Hostname       :  ubuntu14.04
Distribution   :  trusty
Mirror         :  http://archive.ubuntu.com/ubuntu
Partitions     :  swap            128M  (swap)
                  /   `

Image type     :  full
Memory size    :  2gb
Bootloader     :  pygrub

Networking Information
----------------------
IP Address     : DHCP [MAC: 00:16:3E:51:2B:59]


Creating swap on /dev/xubuntu-vg/ubuntu14.04-swap
Done

Creating ext3 filesystem on /dev/xubuntu-vg/ubuntu14.04-disk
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
         /var/log/xen-tools/ubuntu14.04.log

Installation Summary
---------------------
Hostname        :  ubuntu14.04
Distribution    :  trusty
MAC Address     :  00:16:3E:51:2B:59
IP Address(es)  :  dynamic
SSH Fingerprint :  SHA256:vCqjPHJgcbramAl/AQ2fCCytesE0Jit9zdEiAR2wFlM (DSA)
SSH Fingerprint :  SHA256:Hr8XEeOatp1O2eIejUhl1q64py5Wh7eLII3Rfx6NNl0 (ECDSA)
SSH Fingerprint :  SHA256:yIXKtt9wFES0Xv8/bjwQFbwsdKbV4zjVZQQubWfTPXw (ED25519)
SSH Fingerprint :  SHA256:00p/DK5JbtYs/I81+EBxQXra3Zykstj7mU4Elx44E6A (RSA)
Root Password   :  2wJvKXAvAJu7cc2egacsVjd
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



```
# if ubuntu 16.04
rm /usr/bin/gcc
ln -s /usr/bin/gcc-4.9 /usr/bin/gcc
CC=gcc-4.9 ./configure --enable-systemd
CC=gcc-4.9 make world
```