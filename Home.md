Welcome to the inf323-utfsm-grupo03 wiki!

**Lab 1**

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