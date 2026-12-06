# Overview
- Install AGENT
- Add database to OEM

# 1. Install AGENT to HOST
- Add configure to /etc/hosts

[root@srv03 ~]#
```
systemctl stop firewalld.service
systemctl disable firewalld.service
```

[root@srv03 ~]# vi /etc/selinux/config

```SELINUX=disabled```

[oracle@srv03 ~]# mkdir -p /u01/app/oracle/oemagent


- Tren giao dien OEM

<img width="508" height="221" alt="image" src="https://github.com/user-attachments/assets/5578d8d9-a97f-4cc3-a744-78c311979a8c" />

<img width="959" height="578" alt="image" src="https://github.com/user-attachments/assets/74068e0a-b645-4122-91f5-ab069aeec3b5" />

<img width="1888" height="487" alt="image" src="https://github.com/user-attachments/assets/d50b22eb-cb1c-4b2a-96c1-7b5b9d88f6c9" />

<img width="1894" height="847" alt="image" src="https://github.com/user-attachments/assets/5d7c2270-b3ac-462b-bf76-e7a2baa97ce1" />

<img width="1898" height="385" alt="image" src="https://github.com/user-attachments/assets/92ce89a0-eec7-48b2-b9f8-2cf4efaca0db" />
