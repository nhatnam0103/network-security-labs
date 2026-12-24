Cisco Switch Port Security -- Sticky MAC & Shutdown
1. Tổng quan
Bài thực hành kiểm chứng cơ chế Port Security trên Cisco Switch, tập
trung vào:
- Học và lưu địa chỉ MAC bằng cơ chế Sticky MAC Address.
- Giới hạn số lượng địa chỉ MAC được phép hoạt động trên một cổng.
- Phát hiện thiết bị có địa chỉ MAC không được phép.
- Xử lý vi phạm bằng chế độ Shutdown, khiến cổng chuyển sang trạng
  thái err-disabled.
- Khôi phục cổng sau khi xử lý thiết bị vi phạm.
2. Mô hình thực hành (Topology)
  
![Topology](images/topology.png)

Thông tin thiết bị và kết nối
  Thành phần                Thông tin
  Switch port               Ethernet 0/0
VLAN                      10
Gateway                   192.168.30.1/24
Máy hợp lệ -- VPCS\(1\)   192.168.30.10/24
Máy thử nghiệm -- VPC1    192.168.30.20/24
Maximum MAC Addresses     1
Violation Mode            Shutdown
Lưu ý: Các địa chỉ IP và MAC trong README là kết quả ghi nhận của
lần thực hành này. Khi dựng lại topology, địa chỉ MAC có thể khác.

3. Kết quả thực hành
3.1. Kiểm tra kết nối ban đầu
Máy VPCS\(1\) được kết nối vào cổng Ethernet 0/0, thuộc VLAN 10. Máy
sử dụng địa chỉ IP 192.168.30.10/24 và thực hiện ping đến gateway
192.168.30.1 thành công.
   
![PING](images/01-ping-ok.png)

Kết quả ping cho thấy kết nối mạng ban đầu hoạt động bình thường trước
khi kiểm tra cơ chế Port Security.
3.2. Học địa chỉ Sticky MAC
Sau khi bật Port Security và cấu hình Sticky MAC trên Ethernet 0/0,
Switch tự động học địa chỉ MAC của thiết bị hợp lệ đầu tiên.

Kết quả kiểm tra:
show port-security interface e0/0
show port-security address
Thông tin ghi nhận:

  Thông số               Kết quả
  Port Security          Enabled
Total MAC Addresses    1
Sticky MAC Addresses   1
Secure Sticky MAC      0050.7966.680d
Interface              Et0/0
VLAN                   10

Địa chỉ 0050.7966.680d được Switch lưu dưới dạng SecureSticky và gắn
với cổng Et0/0.

![STICKY_MAC](images/02-sticky-mac.png)

3.3. Thử kết nối bằng thiết bị không được phép
Ngắt VPCS\(1\), sau đó kết nối VPC1 vào cùng cổng Et0/0.

Thông tin thiết bị thử nghiệm:

  Thông số                                  Kết quả
  Thiết bị                                  VPC1
IP                                        192.168.30.20/24
MAC ghi nhận trong quá trình thử nghiệm   0050.7966.680e
Sticky MAC đã lưu                         0050.7966.680d

Do cổng chỉ cho phép tối đa một địa chỉ MAC và đã học địa chỉ
0050.7966.680d, địa chỉ MAC mới không được phép sử dụng cổng này. Kết
quả ping đến gateway 192.168.30.1 thất bại.

![PING](images/03-ping-fail.png)

3.4. Kiểm tra trạng thái Err-Disabled
Sau khi phát hiện vi phạm, Switch đưa cổng Et0/0 vào trạng thái
err-disabled do cấu hình violation mode là shutdown.

Các lệnh kiểm tra:
show interfaces e0/0 status
show port-security interface e0/0
Kết quả ghi nhận:

  Thông số                       Trạng thái
  Interface status               err-disabled
Port Security status           Secure-shutdown
Security Violation Count       1
Last Source Address ghi nhận   1afe.8e57.c511:10

![ERR_DISABLED](images/04-err-disabled.png)

Kết luận: Port Security đã phát hiện lưu lượng đến từ địa chỉ MAC
không nằm trong danh sách Secure MAC. Với chế độ shutdown, Switch vô
hiệu hóa cổng và tăng bộ đếm vi phạm.
Lưu ý khi đối chiếu MAC: MAC của VPC1 trong phần thử nghiệm
(0050.7966.680e) khác với Last Source Address hiển thị trong kết
quả kiểm tra (1afe.8e57.c511). Khi trình bày báo cáo, nên giữ nguyên
giá trị đúng theo từng ảnh chụp CLI và kiểm tra lại thiết bị/địa chỉ
MAC thực tế nếu cần khẳng định hai giá trị thuộc cùng một lần vi phạm.

4. Quy trình khắc phục Err-Disabled
Khi cổng bị err-disabled do vi phạm Port Security, thực hiện các bước
sau:
Bước 1: Ngắt thiết bị vi phạm
Rút thiết bị có địa chỉ MAC không hợp lệ khỏi cổng Et0/0.
Bước 2: Kết nối lại thiết bị hợp lệ
Kết nối lại VPCS\(1\) -- thiết bị có MAC Sticky đã được Switch học
(0050.7966.680d).
Bước 3: Khôi phục trạng thái cổng
Trên CLI của Switch, thực hiện:
Switch# configure terminal
Switch(config)# interface ethernet 0/0
Switch(config-if)# shutdown
Switch(config-if)# no shutdown
Switch(config-if)# end
Lệnh shutdown và no shutdown thực hiện tắt rồi bật lại cổng, giúp
khôi phục cổng sau khi đã loại bỏ nguyên nhân vi phạm.

Sau đó kiểm tra lại:
Switch# show interfaces e0/0 status
Switch# show port-security interface e0/0
Switch# show port-security address
Xác nhận cổng hoạt động trở lại và địa chỉ Secure Sticky MAC vẫn đúng
với thiết bị hợp lệ.
Bước 4: Lưu cấu hình
Nếu muốn lưu cấu hình hiện tại để sử dụng sau khi Switch khởi động lại:
Switch# write memory
Hoặc:
Switch# copy running-config startup-config
Lưu ý: Cần bảo đảm cấu hình Sticky MAC đã được ghi vào
running-config trước khi lưu. Việc lưu cấu hình không thay thế bước xử
lý thiết bị vi phạm và khôi phục cổng.

5. Các lệnh kiểm tra nhanh
  Mục đích                            Lệnh
  Kiểm tra trạng thái cổng            show interfaces e0/0 status

  Kiểm tra Port Security trên cổng    show port-security interface e0/0

  Xem các địa chỉ Secure MAC          show port-security address

  Xem cấu hình trên cổng              show running-config interface e0/0
Lưu cấu hình                        write memory
6. Kết luận
Qua bài thực hành, có thể rút ra các kết quả:
1. Switch học và lưu địa chỉ MAC của thiết bị hợp lệ bằng Sticky MAC.
2. Khi cổng đã đạt giới hạn MAC cho phép, thiết bị có MAC khác không
   thể sử dụng cổng.
3. Với violation mode shutdown, vi phạm Port Security khiến cổng
   chuyển sang trạng thái err-disabled.
4. Quản trị viên cần loại bỏ thiết bị vi phạm, sau đó thực hiện
   shutdown / no shutdown để khôi phục cổng.
5. Cần lưu cấu hình để bảo toàn cấu hình đã thiết lập sau khi Switch
   khởi động lại.
Bài thực hành cho thấy Port Security là một biện pháp kiểm soát truy cập
ở lớp 2, giúp hạn chế thiết bị không được phép kết nối vào cổng switch.
