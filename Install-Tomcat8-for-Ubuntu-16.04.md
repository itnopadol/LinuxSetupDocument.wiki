## Install Tomcat 8 on Ubuntu 16.04
[Updated: Apr 5, 2017, Created: Apr 2, 2017]

Ubuntu Java Linux 

In this quick tutorial, we are going to install Tomcat 8 on Ubuntu 16.04.

To install Apache Tomcat, we need to have JRE installed already. Check out this quick walk-through if you have not installed JRE yet.

To install Tomcat 8, first update the apt-get package lists:
```
$sudo apt-get update

```
Now install tomcat8 and tomcat8-admin:

```
sudo apt-get install tomcat8
sudo apt-get install tomcat8-admin
```
Tomcat should be running now. Check the status:

systemctl status tomcat8.service
Edit the following:
```
sudo nano /etc/default/tomcat8
```

Make sure JAVA_OPTS has 'Djava.security.egd' option as shown:
```
 JAVA_OPTS="-Djava.security.egd=file:/dev/./urandom -Djava.awt.headless=true -Xmx128m -XX:+UseConcMarkSweepGC"
```
We can have Xmx to whatever value we want.

Note that tomcat 8 home folder is '/var/lib/tomcat8/'. Now we are going to set up user to access admin tools:
```
 $ sudo nano /var/lib/tomcat8/conf/tomcat-users.xml
```

```
$ sudo nano /etc/tomcat8$ cat tomcat-users.xml
```
Add the followings:
```
 <tomcat-users>
        <role rolename="admin-gui"/>
        <role rolename="manager-gui"/>
        <role rolename="manager-script"/>
        <user username="admin" password="P@ssw0rd88" roles="admin-gui, manager-gui, manager-script"/>

</tomcat-users>
```
Restart tomcat:
```
 sudo systemctl restart tomcat8
```

At this point, we can access the tomcat home page and admin tools: http://server_domain_or_IP:8080

Note that, if you want to use Tomcat docs and examples, you need to install the followings:
```
sudo apt-get install tomcat8-docs tomcat8-examples
```

Edit Memory Tomcat ถ้าต้องการเพิ่ม แรมให้กับ tomcat ให้ไวขึ้น กำหนดไว้ประมาณ 80% ของแรมเครื่อง ตัวอย่าง แรม 8 GB

```
sudo nano /etc/default/tomcat8
```
```
#config from digital ocean
JAVA_OPTS="-Djava.security.egd=file:/dev/./urandom -Djava.awt.headless=true -Xms3072m -Xmx3072m -XX:MaxPermSize=1536m -XX:+UseConcMarkSweepGC"
```

restart tomcat

```
sudo systemctl restart tomcat
```


