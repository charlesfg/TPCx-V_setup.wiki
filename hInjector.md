# hInjector

https://github.com/hinj/hInjector

## Check linux headers 



- From 
    + (debian) **/usr/src/linux-headers-$(uname -r)/arch/x86/include/asm/xen/interface.h** 
    + (rhel) **/usr/src/kernels/3.10.0-514.2.2.el7.x86_64/arch/x86/include/asm/xen/interface.h**
```c
struct arch_shared_info {
    unsigned long max_pfn;                  /* max pfn that appears in table */
    /* Frame containing list of mfns containing list of mfns containing p2m. */
    unsigned long pfn_to_mfn_frame_list_list;
    unsigned long nmi_reason;
};

```

- From **xen/include/public/arch-x86/xen.h**

```c
struct arch_shared_info {
    unsigned long max_pfn;                  /* max pfn that appears in table */
    /* Frame containing list of mfns containing list of mfns containing p2m. */
    xen_pfn_t     pfn_to_mfn_frame_list_list;
    unsigned long nmi_reason;
    uint64_t pad[32];

    uint32_t hypercall_number;
};

```


- To search for the definition ox xen_pfn_t use:
```
sudo find / -path '*asm/xen/interface.h' -exec grep     xen_pfn_t  {} \;
```


## Install dependencies:

```sh
# debian like 
sudo apt-get install linux-headers-$(uname -r)
# redhat like
yum install kernel-devel
```

## Note:

7) Make sure that the structure "arch_shared_info" used by the kernel of the virtual machine is identical to the structure "arch_shared_info" used by the Xen kernel. The best way to do this is to open the files where the structures are declared, compare the declarations of "arch_shared_info", and make changes if necessary.

