## Server side configuration

You will need to install OpenSSH Server on the server if it is not already installed

`sudo apt-get update && apt-get upgrade && sudo apt-get install openssh-server`

### Securing the server

If you have not already you will need to create a non root user See [User Accounts](https://github.com/eSolutionsOnline/ServerInstall/wiki/User-Accounts)

Once you have this account and you are logged in as this user you will need to create a public and private key pair

`ssh-keygen -t rsa` 


## Accessing the remote server
On the computer you will access the remote server you will need to generate a public and private key pair 

`ssh-keygen -t rsa`

You then need to allow access with that key pair on the remote server

`cat >> /home/vagrant/.ssh/authorized_keys`

Paste in the public key `ssh-rsa AAAAB3NzaC1yc2EAAAADAQ ... N5pRNlSCHFbMdjuROjuEOUq9U2w5r/TAuN` followed by two new lines then `ctrl-d` to save

If you have an _authorized_keys2_ file then use the following command to replace it

`rm /home/vagrant/.ssh/authorized_keys2 && cp /home/vagrant/.ssh/authorized_keys /home/vagrant/.ssh/authorized_keys2`








## Securing the server

Edit the ssh conf file `sudo nano /etc/ssh/sshd_config` 

Ensure the following lines are set and uncommented

_`RSAAuthentication yes`_

_`PubkeyAuthentication yes`_

_`ChallengeResponseAuthentication no`_

_`PasswordAuthentication no`_

_`UsePAM no`_

_`PermitRootLogin no`_

Then restart the ssh service

`sudo service ssh restart`
