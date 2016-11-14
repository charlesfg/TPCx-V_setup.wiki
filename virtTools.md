# Virtualization Tools


## KVM 

- Instalation 
- udev-tools for ubuntu


## Errors: 

 - **Error**: _uvt-kvm: error: libvirt: Requested operation is not valid: network 'default' is not active_
     + Check for `sudo virsh net-list --all` and if it is inactivated try: `sudo virsh net-start default`
     + 
```
# Get Ip from gest in virsh
    for mac in `virsh domiflist b2bua |grep -o -E "([0-9a-f]{2}:){5}([0-9a-f]{2})"` ; do arp -e |grep $mac  |grep -o -P "^\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}" ; done


```

````
```


## Xen



# Sources
 - https://help.ubuntu.com/community/KVM/Installation
 - 