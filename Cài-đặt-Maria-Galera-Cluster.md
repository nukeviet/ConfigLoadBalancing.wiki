#  Cấu hình Galera server cho MariaDB 

## Maria Galera Cluster là gì

Maria Galera Cluster là một synchronous multi-master cluster, có nghĩ là tự động đồng bộ trong nội bộ cụm mà node nào cũng có thể coi là master. 

Về mặt kiến trúc thì Maria Galera Cluster tương tự với Mysql Cluster.

### Lợi ích:

1.     Một giải pháp sẵn sàng cao với đồng bộ nhân rộng, chuyển đổi dự phòng và đồng bộ hóa lại
1.     Không mất dữ liệu
1.     Tất cả các máy chủ phải luôn cập nhật dữ liệu
1.     Tính sẵn sàng cao trên khắp các trung tâm dữ liệu 

### Một số hạn chế:

1. Nó chỉ hỗ trợ InnoDB
1. Với sự gia tăng số lượng của các nút có thể ghi, tỷ lệ rollback giao dịch có thể tăng lên, đặc biệt là nếu có viết ganh đua trên các số liệu tương tự. Điều này làm tăng độ trễ giao dịch.
1. Khi 1 nút chậm ảnh hưởng đến hiệu suất tới cả cụm Galera Replication, do đó nó được khuyến khích các note giống nhau về phần cứng. 
1. Các hạn chế cụ thể: https://mariadb.com/kb/en/mariadb/mariadb-galera-cluster-known-limitations/

### Để Maria Galera Cluster không bị lỗi cần chú ý :
1. Một cụm Galera tối thiểu bao gồm 3 node.
1. Sử dụng máy tính thật sản phẩm (Không nên dùng máy ảo để làm Maria Galera Cluster)
1. Phần cứng của các note cần giống nhau, Mạng kết nối các nút cẩn ổn định và >= 1Gb. Dung lượng ổ cứng cần lớn hơn 3 lần dung lượng CSDL.
1. Chỉ sử dụng kiểu dữ liệu InnoDB
1. Chỉ sử dụng binlog_format = ROW
1. Mỗi bảng phải có một khóa chính, Hoặc khóa chính nhiều cột (Một khóa AUTO_INCREMENT chính đơn giản sẽ là vừa đủ, Galera tăng giá trị autoincrement không tuần tự)


## Cài đặt
Chuẩn bị 3 máy tính cài CentOS 7, đã tắt SELinux với IP giải sử như sau:
1. 192.168.56.21
1. 192.168.56.22
1. 192.168.56.23

### Cấu hình tường lửa để 3 máy này trong zone trusted

```
yum install -y firewalld
systemctl start firewalld
systemctl enable firewalld
firewall-cmd --permanent --zone=trusted --add-source=192.168.56.21/32
firewall-cmd --permanent --zone=trusted --add-source=192.168.56.22/32
firewall-cmd --permanent --zone=trusted --add-source=192.168.56.23/32
firewall-cmd --permanent --zone=trusted --add-port=3306/tcp
firewall-cmd --zone=public --add-port=80/tcp --permanent
firewall-cmd  --reload
```

### Cầu hình các máy cùng timezone
```
timedatectl set-timezone Asia/Ho_Chi_Minh
```

Sau đó cần kiểm tra lại thời gian trên các máy có giống nhau hay không, nếu khác có thể cài đặt NTP time synchronization

### Cài đặt gói repo
Galera Cluster được gói sẵn trong bản MariaDB từ 10.1 trở lên, và phát hành riêng với bản 10.0 hoặc 5.5. Vì vậy tôi sẽ install luôn bản mới nhất. Việc đầu tiên là tạo một file repo cho yum.
```
cat > "/etc/yum.repos.d/Mariadb.repo" <<END
# https://downloads.mariadb.org/mariadb/repositories/#mirror=mephi&distro=CentOS&distro_release=centos7-amd64--centos7&version=10.1
# MariaDB 10.1 CentOS repository list - created 2016-04-23 16:27 UTC
# http://mariadb.org/mariadb/repositories/
[mariadb]
name = MariaDB
baseurl = http://yum.mariadb.org/10.1/centos7-amd64
gpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck=1
END
```

### Cập nhật cho HDH
```
yum -y update
```
### Cài đặt MariaDB và set mật khẩu root giống nhau cho các máy (Giả sử opencps2016)
```
yum install -y MariaDB-server MariaDB-client
/etc/init.d/mysql start
mysql_secure_installation
```

### Cấu hình cho máy chủ thứ nhất

Cấu hình /etc/my.cnf.d/server.cnf, tìm đến mục [galera] và thêm thông tin như sau như sau
```
[galera]
wsrep_on=ON
wsrep_provider='/usr/lib64/galera/libgalera_smm.so'
wsrep_provider_options='pc.bootstrap=true' # On one of the nodes
#wsrep_cluster_address='gcomm://192.168.56.22,192.168.56.23' # IP of other node
wsrep_cluster_address='gcomm://' # IP of other node
binlog_format=row
default_storage_engine=InnoDB
innodb_autoinc_lock_mode=2
bind-address=0.0.0.0

innodb_doublewrite=1
query_cache_size=0

wsrep_cluster_name='MariaGaleraCluster'
wsrep_node_address="192.168.56.21"
wsrep_sst_method=rsync
```

**Khởi động máy chủ thành cụm**

Bây giờ chúng ta khởi động máy chủ đầu tiên, giả sử là khởi động máy A
```
service mysql stop
service mysql start --wsrep-new-cluster
```


### Cấu hình cho các máy chủ còn lại

Cấu hình /etc/my.cnf.d/server.cnf, tìm đến mục [galera] và thêm thông tin như sau như sau
```
wsrep_on=ON
wsrep_provider='/usr/lib64/galera/libgalera_smm.so'
wsrep_cluster_address='gcomm://192.168.56.21,192.168.56.23' # IP of other node
binlog_format=row
default_storage_engine=InnoDB
innodb_autoinc_lock_mode=2
bind-address=0.0.0.0

innodb_doublewrite=1
query_cache_size=0

wsrep_cluster_name='MariaGaleraCluster'
wsrep_node_address="192.168.56.22"
wsrep_sst_method=rsync
```
Ở giá trị của wsrep_cluster_address: phải nhập IP của node còn lại. VD với máy B (192.168.56.22) thì nhập 192.168.56.21,192.168.56.23 và với máy C(192.168.56.23) thì nhập 192.168.56.21, 192.168.56.22

Để join máy B, C vào cụm này thì chỉ đơn giản chạy lệnh
```
service mysql stop
service mysql start
```
### Kiểm tra trạng thái của Cluster có thể sử dụng các lệnh sau
```
mysql -u root -popencps2016 -e "show status like 'wsrep_ready'"
mysql -u root -popencps2016 -e "show status like 'wsrep_cluster_size'"
mysql -u root -popencps2016 -e "show status like 'wsrep_incoming_addresses'"
mysql -u root -popencps2016 -e "show status like 'wsrep_last_%'"
```

Nếu note đã hoạt động 
Tham khảo:

1. https://mariadb.com/kb/en/mariadb/getting-started-with-mariadb-galera-cluster/
1. https://mariadb.com/kb/en/mariadb/mariadb-galera-cluster-known-limitations/
1. http://kipalog.com/posts/Cau-hinh-Galera-server-cho-MariaDB
1. http://kipalog.com/posts/Cau-hinh-bat-buoc-de-chay-Maria-Galera-cluster
1. https://project.altservice.com/issues/699