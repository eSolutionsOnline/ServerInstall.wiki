In this example 


## Adding a new user
You will need a user account with sudo access lets say we call this user **barry**

`useradd -m -d /home/barry barry && adduser barry sudo && usermod -s /bin/bash barry && passwd barry`

Add a password for the new user

## To delete a user

`sudo deluser barry && rm -R /home/barry`
