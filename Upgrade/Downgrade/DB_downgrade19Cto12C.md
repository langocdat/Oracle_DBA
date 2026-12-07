# Prerequire
- Compatible: 12.2.0
- Valid restore point

# Perform a Full Backup Before Downgrading Oracle Database
# Performing Required Predowngrade Steps for Oracle Database
## 1. Check timezone (DST)
SQL> ```select * from  V$TIMEZONE_FILE;```

> If the result not exists in old Oracle home, please apply patch




Reference: [oracle doc](https://docs.oracle.com/en/database/oracle/oracle-database/19/upgrd/downgrading-oracle-db-after-upgrade.html#GUID-FC6DF99A-F32B-4258-8E5B-2DB5D7AD2A73)
