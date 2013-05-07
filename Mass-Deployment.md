# Ubuntu

## Apache2

```
$ sudo apt-get install libapache2-mod-vhost-hash-alias
```

In `/etc/apache2/sites-available/neatlines`

```
<VirtualHost *:80>
    ServerAdmin [admin@email.com]

    ServerName [primary-domain.com]
    ServerAlias *.primary-domain.com
    UseCanonicalName Off
    VirtualDocumentRoot /var/neatlines/%0/current

    <Directory />
        AllowOverride all
        allow from all
        Options FollowSymLinks Indexes MultiViews
    </Directory>

    LogLevel warn
    ErrorLog ${APACHE_LOG_DIR}/neatline_error.log

    CustomLog ${APACHE_LOG_DIR}/neatline_access.log
    
</VirtualHost>
```
