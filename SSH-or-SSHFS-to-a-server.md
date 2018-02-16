You may want to use SSH to gain access to a server or SSHFS if you need access to the file system

#### SSH
To SSH to a server run from a terminal `ssh username@ip.add.re.ss` so to access a server 192.168.99.99 with the user gertrude use `ssh gertrude@192.168.99.99`

#### SSHFS
To use SSHFS you will need to install SSHFS and fuse on the computer you are using to access.  Lets assume we are accessing the server 192.168.99.99 with the user gertrude

`sshfs gertrude@192.168.99.99:/ /home/dave/vm-data`