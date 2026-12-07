# Prerequire
- Compatible: 12.2.0
- Valid restore point

# Perform a Full Backup Before Downgrading Oracle Database
# Performing Required Predowngrade Steps for Oracle Database
## 1. Check timezone (DST)
SQL> ```select * from  V$TIMEZONE_FILE;```

> If the result not exists in old Oracle home, please apply patch

> PATH: $ORACLE_HOME/oracore/zoneinfo

<img width="560" height="626" alt="image" src="https://github.com/user-attachments/assets/cac9dee3-66a2-4fa9-98c7-6cc1d8a4c512" />

<img width="773" height="423" alt="image" src="https://github.com/user-attachments/assets/54727490-0e3b-4c29-8a9a-14efa9afabcf" />


```
[oracle@srvdc software]$ cd 39938301/
[oracle@srvdc 39938301]$ ls
etc  files  README.txt
[oracle@srvdc 39938301]$ /u01/app/oracle/product/12c/dbhome_1/OPatch/opatch apply -silent
```

Reference: [oracle doc](https://docs.oracle.com/en/database/oracle/oracle-database/19/upgrd/downgrading-oracle-db-after-upgrade.html#GUID-FC6DF99A-F32B-4258-8E5B-2DB5D7AD2A73)
