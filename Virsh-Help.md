# Virsh Help



+ To leave the console
	- ctrl + ]
+ Domain Infos
	- virsh dominfo

+ Alias to help with tpc
```
alias vshuta="virsh list | grep g[1-9]a | awk '{print \$2}' | xargs -n1  virsh shutdown"
alias vshutb="virsh list | grep g[1-9]b | awk '{print \$2}' | xargs -n1  virsh shutdown"
alias vstartb="virsh list --all | grep g[1-9]b | grep 'shut off' | awk '{print \$2}' | xargs -n1  virsh start"
alias vstarta="virsh list --all | grep g[1-9]a | grep 'shut off' | awk '{print \$2}' | xargs -n1  virsh start"
alias vla='virsh list --all'

```



# Xen help


xl 