## Install Tomcat 8 on Ubuntu 16.04
อันดับแรก อัพเดท Linux ก่อนด้วยคำสั่ง 
```
$sudo apt-get update

```
ติดตั้ง tomcat 8 และ tomcat 8 admin ด้วยคำสั่ง

```
sudo apt-get install tomcat8
sudo apt-get install tomcat8-admin
```
เมื่อติดตั้งเสร็จ ลองตรวจสอบสถานะของ tomcat ด้วยคำสั่ง
```
systemctl status tomcat8.service
```
กำหนด Memory Tomcat ถ้าต้องการเพิ่ม แรมให้กับ tomcat ให้ไวขึ้น กำหนดไว้ประมาณ 80% ของแรมเครื่อง ตัวอย่าง แรม 8 GB

```
sudo nano /etc/default/tomcat8
```
เพิ่มข้อความข้างล่าง ลงในไฟล์ดังกล่าว
```
#config from digital ocean
JAVA_OPTS="-Djava.security.egd=file:/dev/./urandom -Djava.awt.headless=true -Xms3072m -Xmx3072m -XX:MaxPermSize=1536m -XX:+UseConcMarkSweepGC"
```
กำหนด admin เพื่อเข้าหน้า manager

```
$ sudo nano /etc/tomcat8/tomcat-users.xml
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
จากนั้น restart tomcat ด้วยคำสั่ง

```
 sudo systemctl restart tomcat8
```

ลองทดสอบเข้าหน้าจอตามลิงค์นี้ : http://server_domain_or_IP:8080

ติดตั้ง document tomcat ด้วยคำสั่ง
```
sudo apt-get install tomcat8-docs tomcat8-examples
```


restart tomcat

```
sudo systemctl restart tomcat
```


