# Overview
- Install AGENT
- Add database to OEM

# 1. Install AGENT
- Add configure to /etc/hosts
[root@srv03 ~]#
```
systemctl stop firewalld.service
systemctl disable firewalld.service
```

[root@srv03 ~]# vi /etc/selinux/config

```SELINUX=disabled```
