h1 apache2+SSLインストール
```
$ sudo aptitude -y install apache2
$ sudo a2enmod ssl
$ sudo a2ensite default-ssl
$ sudo /etc/init.d/apache2 restart
```
ufw許可
```
$ sudo ufw allow 80/tcp
$ sudo ufw allow 443/tcp
```