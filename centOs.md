# CentOS 7 Tips


## Networking 

 - https://gist.github.com/fernandoaleman/2172388

* Change hostname :

```
    hostnamectl set-hostname tpc0 --static
```

* To activate ssh withou password had to run 
```
# inside the target machine/user
restorecon -R -v ~/.ssh
```