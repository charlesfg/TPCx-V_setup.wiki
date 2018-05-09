# Execution Summary



##  Run 45:

 - /home/ubuntu/charles_bkp/20161118/opt/VDriver/scripts/rhel6/summary.sh 45

```
 Run 45:   3 minutes  1 phase    5 CE threads 6,0 tpsV, 2741 TO, 140 PNDG, 2 SBMT; roll backs: TR 0, TO 0
```



#  Clean all databases logs

```
runatb " systemctl stop postgresql-9.3.service; \
cd /dbstore/tpcv-data/pg_log; \
rm -rvf *.log; \
systemctl start postgresql-9.3.service; \
ls -lh"
```

# Sincronize all jars.

```
copytoall /opt/VDriver/dist  /opt/VDriver/dist/vdriver.zip
runatall " cd /opt/VDriver/jar; \
    unzip -o ../dist/vdriver.zip -x vcfg.properties; \
    md5sum *.jar;"
"

