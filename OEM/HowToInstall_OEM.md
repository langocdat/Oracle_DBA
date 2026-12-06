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
<img width="1001" height="237" alt="image" src="https://github.com/user-attachments/assets/085ccf1e-acca-4767-9760-4a180545ba46" />

<img width="1000" height="172" alt="image" src="https://github.com/user-attachments/assets/aef05e46-5bb5-4f36-bdb7-b551fd6966ee" />

<img width="1000" height="222" alt="image" src="https://github.com/user-attachments/assets/0fa299ea-bdd5-416c-81fb-bdaa46f14a98" />

<img width="1000" height="197" alt="image" src="https://github.com/user-attachments/assets/5bb701c2-8f75-44d2-a24c-378fe570eb50" />

<img width="1000" height="586" alt="image" src="https://github.com/user-attachments/assets/663aefd0-75b1-412e-ad03-bcff21bbc960" />

<img width="1000" height="369" alt="image" src="https://github.com/user-attachments/assets/666f05ad-eda2-4a89-93be-d0d1d0b18d75" />

<img width="1000" height="274" alt="image" src="https://github.com/user-attachments/assets/5b38e251-5d39-4d46-9979-03c7386aef63" />

<img width="1000" height="282" alt="image" src="https://github.com/user-attachments/assets/a22e2346-28c6-4210-8743-e253b8abc993" />

<img width="1000" height="383" alt="image" src="https://github.com/user-attachments/assets/ee95c4fe-fe06-48f0-9cfb-ebe7237fb47f" />

<img width="1000" height="752" alt="image" src="https://github.com/user-attachments/assets/1cc5f16b-960b-4476-84ab-3f4c88756e0a" />

<img width="1000" height="750" alt="image" src="https://github.com/user-attachments/assets/3d819d4b-1240-47f0-bb5c-8d38ee112680" />

# 3. Start OEM
```
export OMS_HOME=/u01/app/oracle/oem
/u01/app/oracle/oem/bin/emctl stop oms -all
/u01/app/oracle/oem/bin/emctl start oms
/u01/app/oracle/oem/bin/emctl status oms
/u01/app/oracle/oem/bin/emctl status oms -details
```

- Access the link ```https://<IP_ADDRESS>:7803/em```

<img width="1008" height="646" alt="image" src="https://github.com/user-attachments/assets/54d46bb4-a4fa-4ced-9fbd-d8095fd113b8" />
