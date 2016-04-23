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


## Maria Galera Cluster là gì

Tham khảo:

1. https://mariadb.com/kb/en/mariadb/mariadb-galera-cluster-known-limitations/
1. http://kipalog.com/posts/Cau-hinh-Galera-server-cho-MariaDB
1. http://kipalog.com/posts/Cau-hinh-bat-buoc-de-chay-Maria-Galera-cluster