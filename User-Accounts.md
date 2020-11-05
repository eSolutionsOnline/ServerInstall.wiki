In this example we will using the name **barry** for our user. The following command assume you are using the root account `sudo su`

## Add a new user

### Create a user with a home drive
`useradd -m -d /home/barry barry`

### Add the user to the sudo group
`adduser barry sudo`

### Fix the default shell for the user
`usermod -s /bin/bash barry`

### Set a password for the user
`passwd barry`

### Command Concatenation
You can concatenate the above commands on one line using `&&` between each command

`useradd -m -d /home/barry barry && adduser barry sudo && usermod -s /bin/bash barry && passwd barry`


## Delete a user
Delete a user and the home drive

`sudo deluser barry && rm -R /home/barry`

## Default login path
logged in as the user run `nano ~/.profile` then add `cd /the/path/you/want/at/logon` and save


