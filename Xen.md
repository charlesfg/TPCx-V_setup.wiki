# Xen 
----

# Instalation 

## PAckage Manager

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

sudo /sbin/ldconfig

sudo update-rc.d xencommons defaults 19 18
sudo update-rc.d xendomains defaults 21 20
sudo update-rc.d xen-watchdog defaults 22 23

sudo update-grub

awk '/menuentry/ && /class/ {count++; print count-1"****"$0 }' /boot/grub/grub.cfg | grep -i "Xen" 

# update grub with the apropriate index (in this case 3)
sudo sed -i 's/GRUB_DEFAULT=[0-9]/GRUB_DEFAULT=3/' /etc/default/grub
sudo update-grub

# reboot



```

## Network Config:


- http://blog.manula.org/2012/04/manually-configuring-nat-networking-in.html
- http://unix.stackexchange.com/questions/108870/creating-a-private-network-for-internal-vms
- http://askubuntu.com/questions/119393/how-to-save-rules-of-the-iptables

* add to /etc/network/interfaces
```
# Xen bridge
auto xenbr0
iface xenbr0 inet static
        bridge_ports none
        bridge_stp no
        address 10.0.0.1
        netmask 255.255.255.0
        network 10.0.0.0
        broadcast 10.0.0.255

```

* then: 
```
# also edit /etc/sysctl.conf
sudo sysctl -w net.ipv4.ip_forward=1

iptables -A FORWARD --in-interface xenbr0 -j ACCEPT
iptables --table nat -A POSTROUTING --out-interface XXXX -j MASQUERADE

sudo apt-get install iptables-persistent
sudo /etc/init.d/iptables-persistent save 
sudo /etc/init.d/iptables-persistent reload

# Inside the Gest:
ifconfig eth0 10.0.0.2 up
route add default gw 10.0.0.1
```




### Creating images

```
root@oxum:/home/ubuntu# lvcreate -L8G -n tpc0-centos7-disk oxum-vg
  Logical volume "tpc0-centos7-disk" created
root@oxum:/home/ubuntu# lvcreate -L4G -n tpc0-centos7-swap oxum-vg
  Logical volume "tpc0-centos7-swap" created


```


 - Following this guide:
     + https://ycnrg.org/xen-install-os-from-iso-pv/


### Using xen-create-image
 
```

sudo xen-create-image --hostname=test \
  --memory=512mb \
  --vcpus=1 \
  --lvm=cfgvirt-vg \
  --dhcp \
  --pygrub \
  --dist=trusty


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


* Then :

```
sudo xl create  /etc/xen/testxn4.cfg
sudo xl console testxn4
```





* Note: The command above failed with the error: `libxl: error: libxl_device.c:1138:device_hotplug_child_death_cb: script: Could not find bridge device xenbr0`. Then if checked that the configured bridge was the virbr0 (`brctl show`) and changed the `/etc/xen/testxn4.cfg` to have the vif line to `vif = [ 'mac=00:16:3E:CA:B6:65,bridge=virbr0' ]`




### Xen References

 - https://help.ubuntu.com/community/Xen
 - https://wiki.xenproject.org/wiki/Xen_Project_Beginners_Guide
 - 


## Cloning images

 - Based and helped by: https://ycnrg.org/xen-install-os-from-iso-pv/

```sh
#!/bin/bash 
set -o errexit


declare -A IP_ADDR  # Create an associative array

IP_ADDR[tpc-g1a]=10.0.0.31
IP_ADDR[tpc-g1b1]=10.0.0.32
IP_ADDR[tpc-g1b2]=10.0.0.33
IP_ADDR[tpc-g2a]=10.0.0.34
IP_ADDR[tpc-g2b1]=10.0.0.35
IP_ADDR[tpc-g2b2]=10.0.0.36
IP_ADDR[tpc-g3a]=10.0.0.37
IP_ADDR[tpc-g3b1]=10.0.0.38
IP_ADDR[tpc-g3b2]=10.0.0.39
IP_ADDR[tpc-g4a]=10.0.0.40
IP_ADDR[tpc-g4b1]=10.0.0.41
IP_ADDR[tpc-g4b2]=10.0.0.42

for VM in g1a g2a g3a g4a g1b1 g1b2 g2b1 g2b2 g3b1 g3b2 g4b1 g4b2;
do

    echo "Cloning the tpc-${VM}";
    if [[ ${VM} == g1a || ${VM} == g1b1 ]];
    then 
        echo "Skiping the configured firsts VM"
        continue
    fi

    lvcreate -L8G -n tpc-${VM}-disk oxum-vg
    dd if=/dev/oxum-vg/tpc0-centos7-disk of=/dev/oxum-vg/tpc-${VM}-disk bs=512K

    lvcreate -L4G -n tpc-${VM}-swap oxum-vg
    dd if=/dev/oxum-vg/tpc0-centos7-swap of=/dev/oxum-vg/tpc-${VM}-swap bs=512K

    partprobe
    kpartx -al /dev/oxum-vg/tpc-${VM}-disk
    kpartx -al /dev/oxum-vg/tpc-${VM}-swap

    mount /dev/mapper/oxum--vg-tpc--${VM}--disk1 /mnt/tpc-clone
    cd /mnt/tpc-clone

    sed  -i 's/tpc0/tpc-${VM}/' etc/hostname
    # adding the tpc hosts to the hosts files
    fgrep '10.0.0.' /etc/hosts >> etc/hosts
    sed  -i 's/10.0.0.20/${IP_ADDR[$L]}/'  etc/sysconfig/network-scripts/ifcfg-eth0
    cd -
    umount /mnt/tpc-clone

    cd /var/tpcv/tpc_repo/xen_install/
    cp tpc0-centos7.cfg tpc-${VM}-centos7.cfg
    sed -i 's/tpc0/tpc-${VM}/g' tpc-${VM}-centos7.cfg 
    sed -i 's/-centos7//g' tpc-${VM}-centos7.cfg
    sed -i "s/00:16:3E:29:QQ:QQ/$(bash gen-mac.sh)/" tpc-${VM}-centos7.cfg

    if [[ ${VM} == g[[:digit:]]b* ]];
    then 
        echo "Adding the dbstore space for the database VMs"
        sed "s/xvdc,rw'/xvdc,rw',\n\t'phy:\/dev\/oxum-vg\/tpc_${VM}-dbstore,xvdd,rw'/" tpc-${VM}-centos7.cfg 
    fi
done 




``` 


```
# if ubuntu 16.04
rm /usr/bin/gcc
ln -s /usr/bin/gcc-4.9 /usr/bin/gcc
CC=gcc-4.9 ./configure --enable-systemd
CC=gcc-4.9 make world
```




# Issues:


##  xl: error while loading shared libraries:

 The reason is where the library is located. Problem in configuration before build!

```
root@oxum:/home/ubuntu# xl info
xl: error while loading shared libraries: libxlutil.so.4.3: cannot open shared object file: No such file or directory
root@oxum:/home/ubuntu#
```


 - http://xen.1045712.n5.nabble.com/Install-Xen-4-4-Unstable-td5719417.html
 - https://codeyarns.com/2014/01/14/how-to-add-library-directory-to-ldconfig-cache/



# Do not Install xen-tools from package after installing  xen from source

```
# The overhidding of those files corrupt the xen
/etc/init.d/xendomains
/etc/xen/scripts/qemu-ifup
/etc/xen/scripts/hotplugpath.sh
/etc/default/xendomains
```

# Other Misc References:

 - http://xen.1045712.n5.nabble.com/Install-Xen-4-4-Unstable-tt5719417.html#none




# TODOs Desesperadores: 

 - Tentar o virsh novamente com o --connect qemu:///system \  (https://www.cyberciti.biz/tips/tag/xen)



for i in `xl list | cut -f1 -d' ' | grep tpc-`; do echo yes | ssh postgres@${i} pwd; done