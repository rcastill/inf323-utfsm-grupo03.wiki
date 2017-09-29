Welcome to the inf323-utfsm-grupo03 wiki!

**Lab 1**

**Issue #1: Hora y NTP**
- We edited the file /etc/ntp.conf, and changed the public NTP servers for those of Chile, which we obtained from the following link: http://www.pool.ntp.org/zone/cl
- We the executed the following command in order to restart the NTP service: sudo systemctl restart ntpd
- We checked that everything was working fine with the following command: ntpq -p

**Issue #3: Repo config**
- Edit baseurl of epel.repo to "http://ftp.inf.utfsm.cl/epel/$releasever/$basearch/"

**Issue #4: OpenSSH config**
- Put both keys in .ssh/authorized_keys
- Set `PasswordAuthentication no` in `/etc/ssh/sshd_config`
- Run `systemctl reload sshd`

**Issue #5: Multiple disk config**
- Format disk /dev/sdb into ext4 with mkfs.ext4 /dev/sdb
- We end up going with ext4 as the file system because xfs has errors.
- TO DO: flag LVM and fstab