Dynamic ARP Inspection (DAI) -- Phòng chống tấn công ARP Spoofing
Loại dự án: Thực hành bảo mật mạng
Môi trường: PNetLab · Cisco Layer 2 Switch · VPCS · Kali Linux
Trọng tâm: Layer 2 Security · ARP Spoofing · Static ARP ACL ·
Dynamic ARP Inspection

1. Tổng quan dự án
Bài thực hành triển khai và kiểm thử tính năng Dynamic ARP Inspection
(DAI) trên thiết bị chuyển mạch Cisco Layer 2 nhằm phát hiện và ngăn
chặn tấn công ARP Spoofing trong mạng LAN.

DAI kiểm tra các gói tin ARP đi vào những cổng được cấu hình ở trạng
thái untrusted, sau đó đối chiếu thông tin IP--MAC với dữ liệu xác
thực được cấu hình trên Switch. Trong bài lab này, các máy trạm sử dụng
địa chỉ IP tĩnh, không nhận IP từ DHCP. Vì vậy, Static ARP Access
Control List (ARP ACL) được sử dụng để khai báo các cặp địa chỉ
IP--MAC hợp lệ.

Mục tiêu kiểm thử:
- Cho phép lưu lượng ARP hợp lệ giữa các máy trạm đã được cấp quyền.
- Phát hiện và loại bỏ gói tin ARP Reply giả mạo có ánh xạ IP--MAC
  không hợp lệ.
- Quan sát nhật ký Syslog và bộ đếm DAI trên Switch để xác minh hiệu
  quả hoạt động của cơ chế bảo vệ.
2. Sơ đồ mạng và quy hoạch địa chỉ
  
![Sơ đồ mạng DAI trên PNetLab](images/topology.png)

Hình 1. Sơ đồ mạng thực hành Dynamic ARP Inspection trên PNetLab.

Mô hình gồm một Switch Layer 2 kết nối với ba thiết bị đầu cuối, tất cả
cùng thuộc VLAN 10.
  Thiết bị    Cổng trên Switch             VLAN Địa chỉ IP           Địa chỉ MAC           Vai trò
  VPCS\(1\)   Ethernet0/0                    10 192.168.30.10/24   00:50:79:66:68:0d   Máy trạm
(Et0/0)                                                                    hợp lệ /
máy nạn
nhân

  VPCS\(2\)   Ethernet0/1                    10 192.168.30.20/24   00:50:79:66:68:0e   Máy trạm
(Et0/1)                                                                    hợp lệ /
đích giao
tiếp

  Kali Linux  Ethernet0/2                    10 Cùng subnet /24    50:c9:9c:00:0f:00   Máy thực
(Et0/2)                                                                    hiện kiểm
thử tấn
công
Cisco Layer Et0/0--`Et0/2`               10 Layer 2              ---                   Thực thi
2 Switch                                                                                 DAI và ARP
ACL
- VLAN: 10
- Mạng LAN: 192.168.30.0/24
- Chính sách DAI: Bật DAI trên VLAN 10; các cổng kết nối thiết bị
  đầu cuối được sử dụng làm cổng untrusted để kiểm tra gói tin ARP.
Lưu ý: Địa chỉ MAC và IP trong README là thông tin ghi nhận từ lần
thực hành. Khi dựng lại mô hình, địa chỉ MAC có thể khác tùy môi
trường ảo hóa.

3. Kiểm tra cấu hình ARP ACL và DAI
3.1. Kiểm tra danh sách ARP Access-List tĩnh
Do hai máy VPCS sử dụng địa chỉ IP tĩnh, quản trị viên tạo ARP ACL có
tên vlan10 để khai báo các cặp địa chỉ IP--MAC được phép.

Hai quy tắc cho phép được cấu hình như sau:
permit ip host 192.168.30.10 mac host 0050.7966.680d
permit ip host 192.168.30.20 mac host 0050.7966.680e
Sử dụng lệnh sau trên Switch để kiểm tra:
show arp access-list

![Kiểm tra ARP ACL vlan10](images/02-arp-acl.png)

Hình 2. Danh sách ARP ACL vlan10 với hai cặp IP--MAC hợp lệ.

Phân tích:
- Quy tắc 1 cho phép IP 192.168.30.10 sử dụng MAC 0050.7966.680d
  -- VPCS\(1\).
- Quy tắc 2 cho phép IP 192.168.30.20 sử dụng MAC 0050.7966.680e
  -- VPCS\(2\).
- Các gói tin ARP không khớp với quy tắc cho phép sẽ bị từ chối theo
  cơ chế Implicit Deny của ACL khi ACL được sử dụng để kiểm tra DAI.
Ví dụ, máy Kali Linux cố gắng giả mạo IP 192.168.30.20 bằng MAC
50c9.9c00.0f00. Cặp địa chỉ này không khớp với quy tắc thứ hai nên
không được phép.
3.2. Kiểm tra trạng thái hoạt động của DAI
Sử dụng lệnh sau để kiểm tra trạng thái DAI và các bộ đếm lưu lượng ARP:
show ip arp inspection

![Trạng thái DAI ban đầu](images/03-dai-initial-status.png)

Hình 3. Trạng thái hoạt động và thống kê ban đầu của DAI trên VLAN 10.

Kết quả kiểm tra ghi nhận:
- Configuration: Enabled: DAI đã được bật trên VLAN 10.
- Operation: Active: DAI đang hoạt động trên VLAN.
- ACL Match: vlan10: Switch sử dụng ARP ACL vlan10 để xác thực
  gói tin ARP.
- ACL Logging: Deny / DHCP Logging: Deny: Cấu hình ghi nhật ký đối
  với các gói tin bị từ chối.
- Các bộ đếm Forwarded, Dropped, DHCP Drops, ACL Drops và
  ACL Permits ban đầu đều bằng 0.
Điều này cho thấy tại thời điểm kiểm tra ban đầu, chưa có lưu lượng ARP
nào được ghi nhận qua cơ chế kiểm tra DAI.
4. Kiểm thử kết nối hợp lệ giữa các máy trạm
Trước khi mô phỏng tấn công, tiến hành kiểm tra kết nối giữa hai máy
VPCS để xác minh DAI không làm gián đoạn lưu lượng ARP hợp lệ.

Thông tin VPCS\(1\):
- Địa chỉ IP: 192.168.30.10/24
- Địa chỉ MAC: 00:50:79:66:68:0d
Hai thông tin trên khớp với quy tắc thứ nhất trong ARP ACL vlan10.

Từ VPCS\(1\), thực hiện ping đến VPCS\(2\):
ping 192.168.30.20

![Kiểm tra ping giữa hai máy trạm hợp lệ](images/04-legitimate-ping.png)

Hình 4. Kết quả ping thành công từ VPCS\(1\) đến VPCS\(2\).

Kết quả: Cả 03 gói tin ICMP Echo Request đều nhận được phản hồi.
Thời gian phản hồi ghi nhận trong lần thực hành nằm trong khoảng
0.443 ms đến 7.471 ms.

Điều này chứng minh các gói tin ARP có cặp IP--MAC hợp lệ được DAI cho
phép chuyển tiếp, giúp hai máy trạm giao tiếp bình thường.
5. Mô phỏng tấn công ARP Spoofing
5.1. Thực hiện kiểm thử từ Kali Linux
Kali Linux được kết nối với cổng Et0/2 của Switch. Sử dụng công cụ
arpspoof để tạo các gói tin ARP Reply giả mạo, gửi đến VPCS\(1\) và
tuyên bố rằng IP 192.168.30.20 thuộc về địa chỉ MAC của máy Kali
Linux.

Lệnh được thực hiện trên Kali Linux:
sudo arpspoof -i eth0 -t 192.168.30.10 192.168.30.20
Thông tin giả mạo trong gói tin ARP:

  Trường thông tin            Giá trị
  IP nguồn được giả mạo       192.168.30.20
MAC nguồn của kẻ tấn công   50:c9:9c:00:0f:00
IP đích                     192.168.30.10
MAC đích của máy nạn nhân   00:50:79:66:68:0d

![Kali Linux thực hiện ARP Spoofing](images/05-arpspoof-kali.png)

Hình 5. Kali Linux phát các gói tin ARP Reply giả mạo.

5.2. DAI phát hiện và ngăn chặn gói tin giả mạo
Khi gói tin ARP giả mạo đi vào Switch thông qua cổng Et0/2, DAI kiểm
tra thông tin IP--MAC với ARP ACL vlan10.

Thông tin trong gói tin giả mạo:
- IP nguồn: 192.168.30.20
- MAC nguồn: 50c9.9c00.0f00
Trong khi đó, ARP ACL quy định IP 192.168.30.20 chỉ được phép sử dụng
MAC 0050.7966.680e.

Do không khớp với quy tắc đã khai báo, gói tin ARP bị Switch loại bỏ và
hệ thống ghi nhận cảnh báo Syslog.

![Syslog cảnh báo DAI chặn ARP giả mạo](images/06-dai-syslog-deny.png)

Hình 6. Nhật ký Syslog ghi nhận gói tin ARP không hợp lệ đi vào cổng
Et0/2, VLAN 10.

Thông điệp cảnh báo ghi nhận:
%SW_DAI-4-DHCP_SNOOPING_DENY:
1 Invalid ARPs (Res) on Et0/2, vlan 10.
Ý nghĩa:
- Invalid ARPs (Res): Phát hiện gói tin ARP Response không hợp lệ.
- Et0/2: Cổng Switch nhận gói tin vi phạm.
- vlan 10: VLAN xảy ra vi phạm.
- Thông tin địa chỉ IP và MAC trong log giúp xác định nguồn gửi, đích
  nhận và nội dung ánh xạ giả mạo.
5.3. Đối chiếu thống kê DAI sau khi kiểm thử
Sau khi thực hiện mô phỏng tấn công, sử dụng lại lệnh:
show ip arp inspection

![Thống kê DAI sau khi ngăn chặn tấn công](images/07-dai-final-statistics.png)

Hình 7. Các bộ đếm DAI sau quá trình kiểm thử ARP Spoofing.

Kết quả đối chiếu:
  Chỉ số thống kê       Trước kiểm thử         Sau kiểm thử Ý nghĩa
trên VLAN 10                                              
  Forwarded                          0                7 Số gói tin ARP
được chuyển
tiếp

  ACL Permits                        0                7 Số gói tin khớp
với ARP ACL

  Dropped                            0               26 Tổng số gói tin
bị loại bỏ

  DHCP Drops                         0               26 Số gói tin được
ghi nhận tại bộ
đếm này
ACL Drops                          0                0 Số gói tin được
ghi nhận tại bộ
đếm ACL Drops
Phân tích kết quả:
- Switch đã chuyển tiếp 07 gói tin ARP hợp lệ.
- Có 07 gói tin khớp với các quy tắc trong ARP ACL vlan10.
- Có 26 gói tin bị loại bỏ trong quá trình kiểm tra.
- Nhật ký Syslog xác nhận Switch phát hiện các gói tin ARP Response
  không hợp lệ từ cổng Et0/2.
Lưu ý kỹ thuật: Tên và cách thống kê các bộ đếm DAI có thể khác
nhau tùy nền tảng Cisco và phiên bản phần mềm. Không nên hiểu
DHCP Drops = 26 là có 26 gói DHCP bị chặn. Cần đối chiếu bộ đếm với
Syslog và cấu hình ARP ACL để xác định chính xác ngữ cảnh kiểm tra.

6. Tổng kết kết quả thực hành
  Trường hợp kiểm thử     Kết quả mong đợi        Kết quả ghi nhận
  Kiểm tra ARP ACL        Có hai cặp IP--MAC hợp  Đạt
lệ                      

  Kiểm tra trạng thái DAI DAI Enabled và Active   Đạt
trên VLAN 10            

  Ping giữa hai máy hợp   Kết nối thành công      Nhận đủ 3/3 phản hồi
lệ                                              

  Mô phỏng ARP Spoofing   Phát hiện và chặn gói   Có Syslog cảnh báo
tin giả mạo             
Kiểm tra bộ đếm DAI     Ghi nhận lưu lượng được 7 Forwarded, 26 Dropped
phép và bị loại bỏ
Kết luận
Qua quá trình triển khai và kiểm thử trên PNetLab, cơ chế Dynamic ARP
Inspection (DAI) kết hợp với Static ARP ACL đã hoạt động đúng theo
mục tiêu của bài thực hành.

Switch cho phép các gói tin ARP hợp lệ giữa hai máy trạm VPCS, đồng thời
phát hiện và loại bỏ các gói tin ARP Reply giả mạo được tạo từ Kali
Linux. Nhật ký Syslog và các bộ đếm DAI cung cấp bằng chứng để quản trị
viên theo dõi, phân tích và xác minh hoạt động ngăn chặn.

Bài thực hành giúp củng cố kiến thức về bảo mật Layer 2, kiểm soát ánh
xạ IP--MAC, mô phỏng tấn công mạng và giám sát sự kiện bảo mật trên
thiết bị chuyển mạch Cisco.
7. Kiến thức và kỹ năng thực hành
- Cấu hình và kiểm tra VLAN trên Cisco Layer 2 Switch.
- Triển khai Dynamic ARP Inspection (DAI).
- Xây dựng Static ARP Access Control List (ARP ACL).
- Tìm hiểu cơ chế xác thực cặp địa chỉ IP--MAC.
- Mô phỏng ARP Spoofing bằng Kali Linux và công cụ arpspoof.
- Phân tích nhật ký Syslog và bộ đếm bảo mật trên Switch.
- Kiểm tra kết nối, phân tích lưu lượng và xác minh hiệu quả của biện
  pháp phòng thủ.
- Xây dựng và kiểm thử mô hình mạng trên PNetLab.
8. Công cụ sử dụng
  Công cụ / Thiết bị     Mục đích
  PNetLab                Xây dựng và mô phỏng topology mạng
Cisco Layer 2 Switch   Cấu hình VLAN, ARP ACL và DAI
VPCS                   Kiểm tra kết nối giữa các máy trạm
Kali Linux             Mô phỏng lưu lượng ARP Spoofing
arpspoof             Tạo gói tin ARP Reply giả mạo
Cisco IOS CLI          Cấu hình, kiểm tra trạng thái và thống kê DAI
Chủ đề: Network Security · Layer 2 Security · ARP Spoofing
Prevention · Cisco Switching
