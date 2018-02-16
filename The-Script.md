This page will take to step-by-step and explain what the script will do.

### Files _in order of execution_
- install.sh
- core.sh
- nginxphp72fpm.sh
- mysql.sh
- cleanup.sh

## Install _install.sh_
The install script will first ascertain your current user and use this for the configuration of the web server, then it will ask you the application name

It will create the folder to store the other script files and then download them.

It will then create the path `/home/$user/$appname/web/` and a file called `index.php` which contains the `phpinfo()` function.

Once all the scripts have been executed `install.sh` will delete the other scripts and self destruct 💥 

Next it will execute the scripts in the order above.

## Core _core.sh_
## Nginx PHP7.2-FPM _nginxphp72fpm.sh_
## MySQL _mysql.sh_
## Cleanup _cleanup.sh_