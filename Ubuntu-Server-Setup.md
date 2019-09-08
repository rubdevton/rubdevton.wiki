# Ubuntu 18.04 Setup
The following are some of the steps I take to set up a new Ubuntu 18.04 server. I am documenting as I go. These should be applicable to other Ubuntu versions and Linux distributions with minor changes. Access to the root user is assumed.


## Inital setup
These should be done post-installation or upon loading of an image into a virtual machine when logged in as the root user.

### Setting up a non-root user with root privileges
For security purposes, a regular user account is recommended.
1. Create the new user: `adduser <user>`
2. Add user to the sudo group: `usermod -aG sudo <user>`
3. Try logging in as the new user and log out of root if successful.
> After these steps, all the following steps should be run as the **new user**. The root user should **not** be used ever again.

### Setting up SSH for the new user
These steps assume you have a valid SSH public key and its corresponding private key.
1. Create a new SSH directory: `mkdir ~/.ssh`
2. Create and open the authorized_keys file: `vim ~/.ssh/authorized_keys`
3. Paste in your public key and save the file.
4. Log out and log back in using your SSH key as authentication to make sure it works.

### Disable password authentication
Password authentication is a joke compared to key authentication. Let's get rid of it.
1. Open the SSH daemon configuration file: `sudo vim /etc/ssh/sshd_config`
2. Find the following line: `#PasswordAuthentication yes`
3. Uncomment it if needed and change its value to "no": `PasswordAuthentication no`
4. Restart the SSH service to apply changes: `sudo systemctl restart sshd`

### Disable root login
We don't need to log in as root ever again, so we might as well close this attack vector.
1. Open the SSH daemon configuration file: `sudo vim /etc/ssh/sshd_config`
2. Change the PermitRootLogin option to: `PermitRootLogin no`
3. Restart the SSH service to apply changes: `sudo systemctl restart sshd`

### Update and upgrade packages
1. Update the packages list: `sudo apt update`
2. Upgrade the packages: `sudo apt upgrade`

## Additional Setup
The following are completely optional and have very little effect on anything, really.

### Prevent password prompt on sudo
I want to have nothing to do with passwords. This prevents the prompt for a password when using sudo.
1. Open the sudo file safely for editing: `sudo visudo`
2. Add the following line to the end of the file, replacing <user> with your username: `<user> ALL=(ALL) NOPASSWD:ALL`
3. Reboot your server: `sudo reboot`
> For obvious reasons, this is not as secure as having the password prompt.

### Make terminal prompt colored
What even is the point if there's no color?
1. Open the .bashrc file: `vim ~/.bashrc`
2. Uncomment the following line: `force_color_prompt=yes`


## Sources
[Justin Ellingwood - Initial Server Setup with Ubuntu 18.04 (DigitalOcean Tutorials)](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-18-04)

[aychedee - How to run sudo command with no password? (StackOverflow Answer)](https://askubuntu.com/questions/192050/how-to-run-sudo-command-with-no-password?noredirect=1&lq=1)