Enable these libraries by removing the leading comment character in /etc/php.ini

    # Enable MariaDB. See http://php.net/manual/en/mysqlinfo.api.choosing.php
    extension=pdo_mysql.so

    extension=gd.so
    extension=gettext.so
    extension=mcrypt.so
    extension=session.so
    extension=sockets.so
    extension=openssl.so
    extension=ftp.so
    extension=zip.so

Add zoneminder paths to open_basedir in /etc/php.ini
    `open_basedir=/srv/http/:/home/:/tmp/:/usr/share/pear/:/usr/share/webapps:/etc:/srv/http/zoneminder/:/var/cache/zoneminder/:/srv/zoneminder/socks`