# Prerequire:
- Install only database software 19C

## Step 1: Run command
[oracle]$ `java -jar /u01/app/oracle/product/19c/dbhome_1/rdbms/admin/preupgrade.jar TEXT TERMINAL`
```
==================
PREUPGRADE SUMMARY
==================
  /u01/app/oracle/cfgtoollogs/orcldr/preupgrade/preupgrade.log
  /u01/app/oracle/cfgtoollogs/orcldr/preupgrade/preupgrade_fixups.sql
  /u01/app/oracle/cfgtoollogs/orcldr/preupgrade/postupgrade_fixups.sql

Execute fixup scripts across the entire CDB:

Before upgrade:

1. Execute preupgrade fixups with the below command
$ORACLE_HOME/perl/bin/perl -I$ORACLE_HOME/perl/lib -I$ORACLE_HOME/rdbms/admin upgrade/ -b preup_orcldr /u01/app/oracle/cfgtoollogs/orcldr/preupgrade/preupgrade_fixups.sql

2. Review logs under /u01/app/oracle/cfgtoollogs/orcldr/preupgrade/

After the upgrade:

1. Execute postupgrade fixups with the below command
$ORACLE_HOME/perl/bin/perl -I$ORACLE_HOME/perl/lib -I$ORACLE_HOME/rdbms/admin $ORACLE_HOME/rdbms/admin/catcon.pl -l /u01/app/oracle/cfgtoollogs/orcldr/preupgrade/ -b postup_orcldr /u01/app/oracle/cfgtoollogs/orcldr/preupgrade/postupgrade_fixups.sql

2. Review logs under /u01/app/oracle/cfgtoollogs/orcldr/preupgrade/

Preupgrade complete: 2026-12-09T15:25:31
```

<img width="1002" height="790" alt="image" src="https://github.com/user-attachments/assets/ada30176-535f-433f-bd53-5a7089448fa5" />
