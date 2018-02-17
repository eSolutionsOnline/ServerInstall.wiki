In this setup we use UFW as the firewall

You can install by running `sudo apt-get install ufw` 

A basic config is as follows:

`sudo ufw enable && sudo ufw default deny && sudo ufw allow 80 && sudo ufw allow 443`

To allow from an IP address `sudo ufw allow from ip.add.re.ss`

To open up a port `sudo ufw allow 80`

