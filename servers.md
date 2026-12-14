# server management

## user creation and management

```bash
# -m (create home directory) -G (add it to group) -s (define shell)
sudo useradd -m -G sudo -s /bin/bash <username>

# create users
sudo useradd -m <username>

# set password for another user
sudo passwd <username> 

# set your own password
password

# promote them as sudoers
sudo usermod -aG sudo <username>

# connect as user to test it's fine
sudo -iu <username>

# change default terminal to bash
sudo usermod -s /bin/bash <username>
```
