# Network Security Labs – Thực hành bảo mật hạ tầng mạng

## 1. Giới thiệu

Repository tổng hợp các bài thực hành về **Network Security**, tập trung vào triển khai, kiểm thử và đánh giá hiệu quả của các cơ chế bảo mật trong hạ tầng mạng.

Các bài lab được xây dựng trên môi trường mô phỏng PNetLab / EVE-NG, sử dụng thiết bị mạng Cisco IOS kết hợp với Kali Linux và các công cụ kiểm thử bảo mật.

Thông qua việc mô phỏng các kịch bản tấn công phổ biến, repository tập trung vào việc tìm hiểu nguyên lý hoạt động, cấu hình biện pháp phòng thủ và xác minh khả năng bảo vệ hệ thống mạng.

**Mục tiêu thực hiện:**
- Tìm hiểu các rủi ro bảo mật thường gặp trong hạ tầng mạng LAN.
- Mô phỏng các kỹ thuật tấn công nhằm đánh giá điểm yếu của hệ thống.
- Triển khai các cơ chế bảo mật trên thiết bị chuyển mạch và thiết bị mạng.
- Kiểm thử hiệu quả của các giải pháp phòng thủ thông qua kết quả thực tế.
- Rèn luyện kỹ năng cấu hình, phân tích, xử lý sự cố và xác minh bảo mật mạng.

## 2. Phạm vi triển khai

Các bài thực hành tập trung vào ba nhóm nội dung chính:

| Nhóm nội dung | Mục tiêu |
|---|---|
| Layer 2 Security | Bảo vệ hạ tầng chuyển mạch trước các cuộc tấn công ở tầng liên kết dữ liệu |
| Access Control | Kiểm soát quyền truy cập và xác thực thông tin thiết bị đầu cuối |
| Attack Simulation & Defense | Mô phỏng tấn công, triển khai biện pháp phòng thủ và đánh giá hiệu quả |

## 3. Danh sách các bài Lab

### 3.1. Port Security – Kiểm soát truy cập cổng Switch

<badge color="success">Đã thực hiện</badge>

**Mục tiêu:** Triển khai Port Security trên Cisco Switch để kiểm soát địa chỉ MAC được phép kết nối vào các cổng mạng.

**Nội dung thực hiện:**
- Cấu hình cổng Switch ở chế độ Access và gán VLAN.
- Thiết lập giới hạn số lượng địa chỉ MAC được phép kết nối.
- Sử dụng Sticky MAC để tự động học và lưu địa chỉ MAC.
- Kiểm thử vi phạm Port Security bằng cách thay đổi thiết bị kết nối.
- Kiểm tra trạng thái cổng và cơ chế xử lý vi phạm.

**Công nghệ và công cụ:**
- Cisco IOS
- PNetLab
- VPCS

**Kết quả:** Triển khai thành công cơ chế Port Security, kiểm soát địa chỉ MAC trên cổng Switch và xác minh phản ứng của thiết bị khi phát hiện vi phạm.

**Tài liệu chi tiết:** [Port Security Lab](./01-port-security/README.md)

---

### 3.2. DHCP Snooping – Ngăn chặn Rogue DHCP Server

<badge color="success">Đã thực hiện</badge>

**Mục tiêu:** Triển khai DHCP Snooping nhằm ngăn chặn các DHCP Server trái phép phát thông tin cấu hình mạng giả mạo cho Client.

**Nội dung thực hiện:**
- Cấu hình DHCP Server hợp lệ trên Cisco Router.
- Sử dụng Kali Linux và Ettercap để mô phỏng Rogue DHCP Server.
- Kiểm tra khả năng cấp phát IP giả mạo khi chưa có biện pháp bảo vệ.
- Cấu hình DHCP Snooping trên Cisco Layer 2 Switch.
- Phân loại cổng Trusted và Untrusted.
- Kiểm thử khả năng ngăn chặn DHCP Offer/ACK từ nguồn trái phép.

**Công nghệ và công cụ:**
- Cisco IOS
- PNetLab
- Kali Linux
- Ettercap
- VPCS

**Kết quả:** DHCP Snooping ngăn chặn các gói DHCP phản hồi từ cổng Untrusted, đảm bảo Client nhận cấu hình mạng từ DHCP Server hợp lệ trong kịch bản thử nghiệm.

**Tài liệu chi tiết:** [DHCP Snooping Lab](./02-dhcp-snooping/README.md)

---

### 3.3. Dynamic ARP Inspection (DAI) – Phòng chống ARP Spoofing

<badge color="success">Đã thực hiện</badge>

**Mục tiêu:** Triển khai Dynamic ARP Inspection kết hợp với Static ARP ACL nhằm phát hiện và ngăn chặn các gói ARP giả mạo trong mạng LAN.

**Nội dung thực hiện:**
- Xây dựng mô hình mạng Non-DHCP sử dụng địa chỉ IP tĩnh.
- Khai báo các cặp địa chỉ IP – MAC hợp lệ bằng Static ARP ACL.
- Kích hoạt Dynamic ARP Inspection trên VLAN 10.
- Sử dụng Kali Linux và arpspoof để mô phỏng tấn công ARP Spoofing.
- Phân tích Syslog khi Switch phát hiện gói ARP không hợp lệ.
- Kiểm tra các bộ đếm Forwarded, Dropped và ACL Permits để đánh giá hiệu quả phòng thủ.

**Công nghệ và công cụ:**
- Cisco IOS
- PNetLab
- Kali Linux
- arpspoof
- VPCS

**Kết quả:** Switch xác thực các cặp IP – MAC theo ARP ACL, ghi nhận cảnh báo và loại bỏ các gói ARP giả mạo. Trong quá trình kiểm thử, ghi nhận 26 gói ARP không hợp lệ bị loại bỏ và 7 gói hợp lệ được chuyển tiếp.

**Tài liệu chi tiết:** [Dynamic ARP Inspection Lab](./03-DAI/README.md)

---

## 4. Công nghệ và công cụ sử dụng

| Nhóm | Công nghệ / Công cụ |
|---|---|
| Network Emulation | PNetLab, EVE-NG |
| Network Devices | Cisco IOS, Layer 2 Switch, Cisco Router |
| Attack Simulation | Kali Linux, Ettercap, arpspoof |
| Network Testing | VPCS, Ping, CLI Verification |
| Security Mechanisms | Port Security, DHCP Snooping, Dynamic ARP Inspection |
| Monitoring & Analysis | Syslog, Security Counters, CLI Diagnostics |

## 5. Tổng hợp kiến thức và kỹ năng

Thông qua các bài thực hành, repository thể hiện quá trình tiếp cận và triển khai các giải pháp bảo mật mạng ở nhiều khía cạnh:

**Network Security Implementation**
- Cấu hình các cơ chế bảo mật trên Cisco Layer 2 Switch.
- Kiểm soát truy cập mạng dựa trên địa chỉ MAC.
- Xác thực tính hợp lệ của lưu lượng DHCP và ARP.

**Attack Simulation**
- Mô phỏng Rogue DHCP Server / DHCP Spoofing.
- Mô phỏng ARP Spoofing / ARP Poisoning.
- Kiểm thử các hành vi vi phạm chính sách bảo mật.

**Security Monitoring & Validation**
- Phân tích thông tin cảnh báo Syslog.
- Theo dõi trạng thái và bộ đếm của các cơ chế bảo mật.
- So sánh kết quả trước và sau khi triển khai biện pháp phòng thủ.
- Xác minh tính hợp lệ của kết nối mạng sau khi áp dụng chính sách bảo mật.

## 6. Cấu trúc Repository

```text
network-security-labs/
│
├── README.md
│
├── 01-port-security/
│   ├── README.md
│   └── images/
│
├── 02-dhcp-snooping/
│   ├── README.md
│   └── images/
│
└── 03-dai/
    ├── README.md
    └── images/
```

Mỗi thư mục bài lab bao gồm:
- `README.md`: Mô tả mục tiêu, mô hình, các bước triển khai, kiểm thử và kết quả.
- `images/`: Hình ảnh minh chứng cấu hình, quá trình mô phỏng tấn công và kết quả xác minh.

## 7. Định hướng phát triển

Repository sẽ tiếp tục được mở rộng với các bài thực hành về bảo mật hạ tầng mạng, tập trung vào:
- VLAN Security và các kỹ thuật bảo vệ môi trường chuyển mạch.
- Dynamic Trunking Protocol (DTP) Attack Prevention.
- STP Security: BPDU Guard, Root Guard và Loop Guard.
- IP Source Guard và các cơ chế kiểm soát lưu lượng Layer 2.
- Network Access Control và các giải pháp xác thực truy cập mạng.

## 8. Kết luận

Repository là tập hợp các bài thực hành cá nhân về bảo mật hạ tầng mạng, tập trung vào việc kết hợp kiến thức Networking với các kỹ thuật bảo mật thực tế.

Thông qua quá trình xây dựng mô hình, mô phỏng tấn công, triển khai biện pháp phòng thủ và kiểm thử kết quả, các bài lab giúp củng cố kiến thức về Network Security, đặc biệt là bảo mật Layer 2 trên thiết bị chuyển mạch Cisco.

---

**Project Category:** Network Security / Infrastructure Security  
**Environment:** PNetLab / EVE-NG 
**Implementation:** Individual Lab Projects
