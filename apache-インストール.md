h1 apache2+SSLインストール
```
$ sudo aptitude -y install apache2
$ sudo a2enmod ssl
#フォルダを作成し証明書を作成します。
$ sudo mkdir /etc/apache2/ssl/
$ sudo make-ssl-cert /usr/share/ssl-cert/ssleay.cnf /etc/apache2/ssl/cert-file.crt
  ホスト名の確認画面が表示されるので、ホスト名を入力します。
  ホスト名は FQDN または IPアドレスを指定します。
  192.168.xxx.yyy
#設定ファイルをコピーして展開します。
$ sudo cp -p /usr/share/doc/apache2.2-common/examples/apache2/extra/httpd-ssl.conf.gz /etc/apache2/sites-available/
$ sudo gunzip /etc/apache2/sites-available/httpd-ssl.conf.gz
 
#設定ファイルを編集します。
$ sudo vi /etc/apache2/sites-available/httpd-ssl.conf
#以下の通り修正し保存します。
#Listen 443 <= コメントアウト
<VirtualHost _default_:443> <= のディレクティブの中の以下の箇所を修正
DocumentRoow "/var/www"
ServerName 192.168.xxx.yyy:443
ServerAdmin （管理者メールアドレス）
SSLCertificateFile /etc/apache2/ssl/cert-file.crt
SSLCertificateKeyFile /etc/apache2/ssl/cert-file.crt
 
#default-ssl を登録している場合は、解除します。
$ sudo a2dissite default-ssl
 
#サイトを登録します。
$ sudo a2ensite httpd-ssl.conf
 
#サービスを再起動します。
$ sudo /etc/init.d/apache2 restart
```
ufw許可
```
$ sudo ufw allow 80/tcp
$ sudo ufw allow 443/tcp
```