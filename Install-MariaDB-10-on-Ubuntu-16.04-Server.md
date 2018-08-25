กำหนด ip address ให้เครื่องอื่น ติดต่อมาใช้งานได้ 
ให้ไปที่ไฟล์
```
$cd /etc/mysql/my.cnf
```
แล้วเปลี่ยนค่าตรงบรรทัด 
```
bind-address		= 192.168.0.121 (เป็น IP เครื่อง Server)
```
และเปลี่ยนค่า max connection
```
max_connections		= 1000
connect_timeout		= 5
wait_timeout		= 600
max_allowed_packet	= 16M
thread_cache_size       = 128
sort_buffer_size	= 4M
bulk_insert_buffer_size	= 16M
tmp_table_size		= 32M
max_heap_table_size	= 32M
```
