## Server side configuration

You will need to install OpenSSH Server on the server if it is not already installed

`sudo apt-get update && apt-get upgrade && sudo apt-get install openssh-server`

### Securing the server

If you have not already you will need to create a non root user See [User Accounts](https://github.com/eSolutionsOnline/ServerInstall/wiki/User-Accounts)

Once you have this account and are logged in as this user you will need to create a public and private key pair

`ssh-keygen -t rsa` 





## Client side configuration
