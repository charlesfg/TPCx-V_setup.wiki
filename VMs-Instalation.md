# Help on how to install, clone and manipulate the VMs

#  Maybe, but too complicated
https://www.rivy.org/2013/02/creating-a-kvm-virtual-machine/


# Good Reference 
https://raymii.org/s/articles/virt-install_introduction_and_copy_paste_distro_install_commands.html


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



# Clone a VM

```
virt-clone --original tpc0 --name tpc-g1b1 --auto-clone
```

**obs:** Note that the virt-clone copy all disks attached on the VM, so for the flat-files (that are the same for all machines), there's no need to clone it, so remember to detach it first.




## Prepare the target VM

```
# Append the flatfiles

virsh attach-disk tpc-g1b1 --source /var/lib/libvirt/images/tpc-flatfiles.img --target vdb --persistent

# Append the the db data Drive

/opt/tpc/libguestfs-1.34.2/run virt-customize \
--domain tpc-g1b1 \
--hostname tpc-g1b1 \
--edit /etc/sysconfig/network-scripts/ifcfg-eth0:'s/10.131.6.20/10.131.6.32/g' \
--edit /etc/fstab:'eof && do{print "$_"; print "/dev/vdb1\t/vgenstore\text4\tdefaults\t0\t1\n"}' \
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


Root Password: 
r00t@tpc

User:  user 
passwd: tpc
User:  postgres 
passwd: p0stgr3s@tpc


perl -p -e 's/BOOTPROTO=static/BOOTPROTO=staasdadtic/g' /etc/sysconfig/network-scripts/ifcfg-eth0 

perl -pe 'eof && do{chomp; print "$_ 20"; exit}' file.txt
