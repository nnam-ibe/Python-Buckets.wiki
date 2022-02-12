### Note
This was done on Ubuntu

### Create your user
```bash
sudo useradd $username
```

### Add your user to sudo group
```bash
adduser $username sudo
```

### Setup ssh and disable password login
After setting up ssh, disable login as root and user login with the following
- Open `/etc/ssh/sshd_config`
- Change the value of `PermitRootLogin` to `no`
- Change the value of `PasswordAuthentication` to `no`
- Then restart the ssh service `sudo systemctl restart sshd`

### Install UFW
Be sure to run these all at once before restarting the service, or you could lock yourself out of the box.
```bash
sudo apt-get install ufw
sudo ufw default allow outgoing
sudo ufw default deny incoming
sudo ufw allow ssh
sudo ufw allow 8000 # only for testing, should be disable later
sudo ufw enable
sudo ufw status # check that 8000 & 22 are both allowed
```