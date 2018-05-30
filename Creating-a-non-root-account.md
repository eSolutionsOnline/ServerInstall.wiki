You will need a user account with sudo access lets say we call this user **barry**

`useradd -m -d /home/barry barry && adduser barry sudo && usermod -s /bin/bash barry && passwd barry`

Add a password for the new user