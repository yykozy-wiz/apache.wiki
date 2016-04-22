h2. wget
sudo yum install wget

h2. java
sudo yum search jdk
この辺から探すのもあり
http://www.oracle.com/technetwork/java/javase/downloads/index.html
ローカルにrpm落として
sudo yum localinstall jdk-8u40-linux-x64.rpm 

h3. tomcat
yum でもよい
http://archive.apache.org/dist/tomcat/tomcat-8/v8.0.32/bin/
から探すもよし
tar xvzf apache-tomcat-xxx.tgz
/usr/local/に置く
sudo ln -s apache-tomcat-xxx tomcat
sudo useradd -m -d /home/tomcat tomcat
sudo chown -R tomcat:tomcat /usr/lib/apache-tomcat-7.0.62/
# ln -s /usr/lib/apache-tomcat-7.0.62/ /usr/lib/tomcat
# chown -h tomcat. /usr/lib/tomcat

# sudo -u tomcat /usr/lib/tomcat/bin/startup.sh
Using CATALINA_BASE:   /usr/lib/tomcat
Using CATALINA_HOME:   /usr/lib/tomcat
Using CATALINA_TMPDIR: /usr/lib/tomcat/temp
Using JRE_HOME:        /usr
Using CLASSPATH:       /usr/lib/tomcat/bin/bootstrap.jar:/usr/lib/tomcat/bin/tomcat-juli.jar
Tomcat started.

h4. ポート開放
firewall-cmd --add-port=22/tcp --zone=public --permanent
# 利用可能なサービス一覧
firewall-cmd --get-services
 
# firewalldのリロード
firewall-cmd --reload