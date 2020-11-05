For full details See [https://help.ubuntu.com/community/UFW](https://help.ubuntu.com/community/UFW)

In this example we assume you are using the root account `sudo su`


### Install
You will need to install UFW on the server if it is not already installed

`apt-get update && apt-get upgrade && apt-get install ufw`

### Basic Config
A basic config to allow web access but deny everything else is as follows

`ufw enable && ufw default deny && ufw allow 80 && ufw allow 443`

### Status
To see the status of the firewall run `ufw status verbose` this will show all the active rules, if you want delete a specific rule then use `ufw status numbered` then `ufw delete 1` to delete rule 1

### Allow all IP addresses to port
`ufw allow 8080`

### Allow all ports from an IP address
`ufw allow from ip.add.re.ss`

### Deny all ports from an IP address
`ufw deny from ip.add.re.ss`

### Disable
`ufw disable `

### Enable
`ufw enable`
