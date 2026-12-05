# 1. Prepare
- Install DB OEM
- Configure DB

SQL>
```
alter system set "_allow_insert_with_update_check"=true scope=both;
alter system set session_cached_cursors=200 scope=spfile;
alter system set processes=600 scope=spfile;
```
- Create directory
```
mkdir -p /u01/app/oracle/oem
mkdir -p /u01/app/oracle/agent
mkdir /home/oracle/oem_app
cd /home/oracle/oem_app
```
<img width="765" height="250" alt="image" src="https://github.com/user-attachments/assets/d74b06cf-c8bf-4bc9-8d4d-deffaafe6626" />

# 2. Install OEM 
- Run install file
[oracle@srv04 oem_app]$ ```./em13500_linux64.bin```
```
Launcher log file is /tmp/OraInstall2026-12-05_05-19-11PM/launcher2026-12-05_05-19-11PM.log.
Extracting the installer . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . Done
```
