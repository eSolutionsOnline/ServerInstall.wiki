This page will take to step-by-step and explain what the script will do.

### Files _in order of execution_
- install.sh
- core.sh
- nginxphp72fpm.sh
- mysql.sh
- userconfig.sh
- security.sh
- cleanup.sh

## Install _install.sh_
The install script will first ascertain your current user and use this for the configuration of the web server, then it will ask you the application name

It will create the folder to store the other script files and then download them.

It will then create the path `/home/$user/$appname/web/` and a file called `index.php` which contains the `phpinfo()` function.

Once all the scripts have been executed `install.sh` will delete the other scripts and self destruct 💥 

Next it will execute the scripts in the order above.

## Core _core.sh_

The first thing is updating APT-GET and then installing some PPAs

Then installs some core packages
1. git
1. ntp
1. ufw
1. curl
1. unzip
1. nodejs
1. ntpdate
1. git-flow
1. git-core
1. supervisor
1. libmcrypt4
1. beanstalkd
1. redis-server
1. memcached
1. libpcre3-dev
1. build-essential

The script then sets the timezone **_user input required_** configures `Beanstalkd` and configures `Supervisor`

## Nginx PHP7.2-FPM _nginxphp72fpm.sh_
The first thing is updating APT-GET and then installing some PPAs

Then installs some core packages
1. nginx
1. php7.2-gd
1. php7.2-cli
1. php7.2-zip
1. php7.2-intl
1. php7.2-dev
1. php7.2-xml
1. php7.2-curl
1. php7.2-imap
1. php7.2-soap
1. php7.2-bcmath
1. php7.2-readline
1. php7.2-mbstring
1. php7.2-memcached
1. php-xdebug php7.2-fpm

The script then installs and configures Composer 🎼 updates the CLI settings for PHP7.2 and installs the temporary server config using the settings from the initial script for the Nginx server.

You will be asked **_user input required_** if this is a development server (the default is no) which will set `display_errors = Off` it will then continue to configure PHP-7.2-FPM 

The script then sets up the current user to run the Nginx server and then restarts the services

**_Note:_**
After the last action in this script you will require the password again as there was a change to the user account.

## MySQL _mysql.sh_
The first thing is updating APT-GET

Then installs some core packages
1. php7.2-mysql
1. mysql-server

Prior to the install you will be asked to set the password for MySQL to `password` this is temporary and will be update later in the script

The script then updates the bind address so that you can connect remotely then creates a test DB using the app name you entered

A new password is generated and shown on screen and the test page is updated.

## User Config _userconfig.sh_

First the script generates an RSA key pair then copies it to the user folder

You have an option to set up the GitHub user details, next is the set up of the GitHub branch info on the command line then makes the application folder the default when logging in.

You have the option to add an SSH key

## Security _security.sh_

You are first asked if you have added a public key so that the script can secure the SSH config, then the script sets the firewall config and asked if you would like to disable it.

## Cleanup _cleanup.sh_
The clean up script cleans up the repos enables swap memory and minimises the disk image.