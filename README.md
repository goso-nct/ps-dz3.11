# ps-dz3.11

DZ 3.11

```
$ d run -d -p 3000:3000 --name=grafana grafana/grafana

################################################################

$ d stats --no-stream grafana  
CONTAINER ID   NAME      CPU %     MEM USAGE / LIMIT     MEM %     NET I/O            
BLOCK I/O        PIDS  
424722428f44   grafana   0.26%     85.49MiB / 3.825GiB   2.18%     19.7MB / 188kB     
4.1kB / 87.6MB   13

################################################################

$ d logs grafana >log.txt

$ ls -la  
total 236  
drwxrwxr-x 2 vg vg   4096 Aug 21 10:11 .  
drwxrwxr-x 4 vg vg   4096 Aug 21 09:32 ..  
-rw-rw-r-- 1 vg vg 226169 Aug 21 10:11 log.txt

$ head -n 10 log.txt    
logger=settings t=2025-08-21T07:42:11.427050128Z level=info msg="Starting Grafana" version=12.2.0-17027759091 commit=2695ed91d10b7d400f602b674f10020f3a6d8ae8 branch=main compiled=2025-08-21T07:42:11Z  
logger=settings t=2025-08-21T07:42:11.427544125Z level=info msg="Config loaded from" file=/usr/share/grafana/conf/defaults.ini  
logger=settings t=2025-08-21T07:42:11.427602642Z level=info msg="Config loaded from" 
file=/etc/grafana/grafana.ini
logger=settings t=2025-08-21T07:42:11.427627421Z level=info msg="Config overridden from command line" arg="default.paths.data=/var/lib/grafana"  
logger=settings t=2025-08-21T07:42:11.427655447Z level=info msg="Config overridden from command line" arg="default.paths.logs=/var/log/grafana"  
logger=settings t=2025-08-21T07:42:11.427678183Z level=info msg="Config overridden from command line" arg="default.paths.plugins=/var/lib/grafana/plugins"  
logger=settings t=2025-08-21T07:42:11.427721219Z level=info msg="Config overridden from command line" arg="default.paths.provisioning=/etc/grafana/provisioning"  
logger=settings t=2025-08-21T07:42:11.427748032Z level=info msg="Config overridden from command line" arg="default.log.mode=console"  
logger=settings t=2025-08-21T07:42:11.427774365Z level=info msg="Config overridden from Environment variable" var="GF_PATHS_DATA=/var/lib/grafana"  
logger=settings t=2025-08-21T07:42:11.427795998Z level=info msg="Config overridden from Environment variable" var="GF_PATHS_LOGS=/var/log/grafana"

################################################################

$ d exec grafana printenv > env.txt

$ ls -la  
total 236  
drwxrwxr-x 2 vg vg   4096 Aug 21 10:11 .  
drwxrwxr-x 4 vg vg   4096 Aug 21 09:32 ..  
-rw-rw-r-- 1 vg vg    356 Aug 21 09:26 env.txt  
-rw-rw-r-- 1 vg vg 226169 Aug 21 10:11 log.txt
  
$ cat env.txt    
PATH=/usr/share/grafana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:  
/bin  
HOSTNAME=424722428f44  
GF_PATHS_CONFIG=/etc/grafana/grafana.ini  
GF_PATHS_DATA=/var/lib/grafana  
GF_PATHS_HOME=/usr/share/grafana  
GF_PATHS_LOGS=/var/log/grafana  
GF_PATHS_PLUGINS=/var/lib/grafana/plugins  
GF_PATHS_PROVISIONING=/etc/grafana/provisioning  
HOME=/home/grafana

################################################################

http://192.168.56.103:3000/api/users

[
  {
    "id": 1,
    "uid": "aevnj2w6bxce8b",
    "name": "",
    "login": "admin",
    "email": "admin@localhost",
    "avatarUrl": "/avatar/46d229b033af06a191ff2267bca9ae56",
    "isAdmin": true,
    "isDisabled": false,
    "isProvisioned": false,
    "lastSeenAt": "2025-08-21T09:53:13Z",
    "lastSeenAtAge": "\u003C 1 minute",
    "authLabels": []
  }
]

################################################################

$ d exec -it grafana bash

424722428f44:/usr/share/grafana$ grafana cli admin reset-admin-password 12345  
INFO [08-21|10:01:03] Starting Grafana                         logger=settings version=12.2.0-17027759091 commit=2695ed91d10b7d400f602b674f10020f3a6d8ae8 branch=main compiled=2025-08-21T10:01:03Z  
INFO [08-21|10:01:03] Config loaded from                       logger=settings file=/usr/share/grafana/conf/defaults.ini  
INFO [08-21|10:01:03] Config overridden from Environment variable logger=settings var="GF_PATHS_DATA=/var/lib/grafana"  
...
INFO [08-21|10:01:03] Connecting to DB                         logger=sqlstore dbtype=sqlite3  
INFO [08-21|10:01:03] Locking database                         logger=migrator  
INFO [08-21|10:01:03] Starting DB migrations                   logger=migrator  
INFO [08-21|10:01:03] migrations completed                     logger=migrator performed=0 skipped=671 duration=586.648µs  
INFO [08-21|10:01:03] Unlocking database                       logger=migrator  
INFO [08-21|10:01:03] Envelope encryption state                logger=secrets enabled=true current provider=secretKey.v1  
  
Admin password changed successfully ✔

```