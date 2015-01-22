### Packages
```
openssh ruby imagemagick pwgen mariadb phantomjs
```

### SQL
```
chattr +C /var/lib/mysql  # on btrfs
systemctl enable mysqld.service
systemctl start mysqld.service
mysql_secure_installation
```

### Redis
```
pacman -S redis
systemctl enable redis.service
systemctl start redis.service
```

----

Danach kann einfach mit der Anleitung "[[Getting Started]]" fortgefahren werden.