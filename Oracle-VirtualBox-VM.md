In this example we are using Oracle VirtualBox and installing ubuntu-16.04.3-server-amd64 from an .ISO

#### Create the server
- Create a VM
- If you do not have one create a host-only network make a note of the IP range (192.168.99.1)
- Set up network 1 as a NAT
- Set up network 2 as a host-only
- Boot up the server for the first time and accept the defaults
- If it asks you about region or country then select your region or country
- If you are asked to install elements select 'standard system utilities' and 'OpenSSH'
- You will be asked to create a non root user in this case we will call this account 'dave'

#### Configure the network
You will now need to set up the network interfaces, run the command `ip link` you will see a number of configs and you are looking for `enp0s3` and `enp0s8` onw will be the host-only and the other will be your NAT.

Go back to Oracle VirtualBox and in the network settings of your new VM look for the MAC address of the NAT match this to the MAC address of the output from the `ip link` which should correspond with `enp0s3` or `enp0s8` now do the same for the host-only.

Lets assume `enp0s3` is host-only and `enp0s8` is the NAT

run `sudo nano /etc/network/interfaces`

> auto enp0s3
>
> iface enp0s3 inet dhcp
>
>
> auto enp0s8
>
> iface enp0s8 inet static
>
> address 192.168.99.99
>
> netmask 255.255.255.0

Save the file and reboot

Once the server is up you should be able to SSH `ssh dave@192.168.99.99` once logged in check the internet connection _See [check connection](https://github.com/eSolutionsOnline/ServerInstall/wiki/Check-Connection)_ and _See [check SSH or SSHFS to a server](https://github.com/eSolutionsOnline/ServerInstall/wiki/SSH-or-SSHFS-to-a-server)_

You are now ready to run the install script