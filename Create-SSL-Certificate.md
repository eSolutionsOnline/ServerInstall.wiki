This is done in 2 steps Create and Sign

## Create
`cd /path/to/where/you/want/the/crt`

`openssl req -new -newkey rsa:2048 -nodes -keyout www.domain.com.key -out www.domain.com.csr`
> Country Name (2 letter code) [AU]:GB
>
> State or Province Name (full name) [Some-State]:London
>
> Locality Name (eg, city) []:London
>
> Organization Name (eg, company) [Internet Widgits Pty Ltd]:Company
>
> Organizational Unit Name (eg, section) []:Company
>
> Common Name (e.g. server FQDN or YOUR name) []:www.domain.com
>
> Email Address []:webmaster@domain.com
>
> A challenge password []:
>
> An optional company name []:Company

`openssl rsa -in www.domain.com.key -out www.domain.com.key`

## Sign
You must get the .crt signed by a root authority, if you are testing then you can self sign the certificate

`openssl x509 -req -days 365 -in www.domain.com.csr -signkey www.domain.com.key -out www.domain.com.crt`