Welcome to the inf323-utfsm-grupo03 wiki!

**Lab 1**

**Issue #1: Time and NTP**
- We edited the file /etc/ntp.conf, and changed the public NTP servers for those of Chile, which we obtained from the following link: http://www.pool.ntp.org/zone/cl
- We the executed the following command in order to restart the NTP service: sudo systemctl restart ntpd
- We checked that everything was working fine with the following command: ntpq -p

**Issue #2: Ip Adress config**
- First we executed: ip a, to obtain general information about the machine we're working on
- The we changed the name of the machine, adding to the file /etc/hosts the following line: 10.10.15.209 grupo03.mosorio.me grupo03
- Now we edit the file /etc/sysconfig/network-scripts/ifcfg-eth0, so it ends up looking like this:

```
DEVICE="eth0"   
ONBOOT=yes   
BOOTPROTO=none   
IPADDR=10.10.15.209   
NETMASK =255.255.255.0   
ONBOOT=yes   
IPV6INIT=no   
```

- Then we edit the file /etc/sysconfig/network-scripts/ifcfg-eth1, so it ends up this:

```
DEVICE="eth1"   
ONBOOT=yes   
BOOTPROTO=none   
IPADDR=204.87.169.119   
NETMASK =255.255.255.248   
GATEWAY =204.87.169.65   
DNS1 =200.1.19.129   
DNS2 =204.87.169.22   
IPV6INIT=no  
``` 

- Finally, we reboot the server, with the command reboot.

**Issue #3: Repo config**
- Edit baseurl of epel.repo, which is inside of /etc/yum.repos.d/epel.repo to "http://ftp.inf.utfsm.cl/epel/$releasever/$basearch/"

**Issue #4: OpenSSH config**
- Put both keys in .ssh/authorized_keys
- Set `PasswordAuthentication no` in `/etc/ssh/sshd_config`
- Run `systemctl reload sshd`

**Issue #5: Multiple disk config**
- Format disk /dev/sdb into ext4 with mkfs.ext4 /dev/sdb
- We end up going with ext4 as the file system because xfs has errors.
- We end up using the LVM flag, because of how usefull virtual disk could be in the future, and the fstab flag, because that waythe system can boot dinamically.

**Issue #6: Instalación de nginx**
- `nginx` repos are not included by default in system repos, so, official `nginx` repos must be added by writing `/etc/yum.repos.d/nginx.repo`:

```
[nginx]
name=nginx repo
baseurl=http://nginx.org/packages/centos/$releasever/$basearch/
gpgcheck=0
enabled=1
```

_Important:_ This repo file content is valid for `Centos` distro

- Now it's safe to run `# yum install nginx` to install nginx
- To start the `nginx` service under a `systemd` enabled os: `# systemctl start nginx`
- To enable (start at boot) the `nginx` service under a `systemd` enabled os: `# systemctl enable nginx`

**Issue #7:**
- We define the zone "public" for the public zone, and the zone "work" for the private zone.
- Each zone has an interface on them,  "eth0" and "eth1" for the private and public zone, respectively

**Issue #8: Configuration of a serverblock**
- First a new user was created, named grupo03
- We created the folder /srv/www/test/html for in order to store the serverblock
- Then we changed the ownership of the folders from root to the user grupo03, and granted permissions to the folder of the type 755
- After that we created an index for the serverblock, and created two new folder in the nginx folder, /etc/nginx/sites-available and /etc/nginx/sites-enabled.
- We went into the configurations of nginx and added the following lines at the end of the http{} block:

```
include /etc/nginx/sites-enabled/*.conf;
server_names_hash_bucket_size 64;
```

- Finally we created the serverblock by coping the default configuration for nginx servers into /etc/nginx/sites-available/test.conf, adding the name of the server and its root location, and finally enabling that serverblock by coping the conf into /etc/nginx/sites-enabled/test.conf
- In order to test if the server was running, we did the following command: curl -H "Host:grupo03.mosorio.me" localhost.

**Issue #9: Seguridad Mandatory Access Control**
- It is useful to install audit tools to easily understand SE logs:

```
yum install setroubleshooting setools
```

- To run an analysis:
```
sealert -a /var/log/audit/audit.log
```
 _Important:_ Running such command failed because of a LOCALE issue. Temporarily solved by setting `export LC_CTYPE=en_US`