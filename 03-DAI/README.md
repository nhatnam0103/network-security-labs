# Dynamic ARP Inspection (DAI) – Phòng chống ARP Spoofing

## 1. Giới thiệu dự án

Dự án triển khai và kiểm thử cơ chế **Dynamic ARP Inspection (DAI)** trên môi trường mô phỏng PNetLab nhằm bảo vệ mạng LAN trước các cuộc tấn công **ARP Spoofing (ARP Poisoning)**.

Trong bài lab, Kali Linux được sử dụng để mô phỏng máy tấn công, phát các gói ARP Reply giả mạo nhằm đánh lừa máy trạm hợp lệ về ánh xạ địa chỉ IP – MAC. Sau đó, Dynamic ARP Inspection kết hợp với Static ARP Access Control List (ARP ACL) được cấu hình trên Cisco Layer 2 Switch để xác thực và loại bỏ các gói ARP không hợp lệ.

Do môi trường thực hành sử dụng địa chỉ IP tĩnh và không triển khai DHCP Server, Static ARP ACL được sử dụng làm cơ sở xác thực các cặp IP – MAC hợp lệ thay cho DHCP Snooping Binding Database.

**Mục tiêu chính:**
- Tìm hiểu cơ chế hoạt động của ARP và Dynamic ARP Inspection.
- Mô phỏng tấn công ARP Spoofing bằng Kali Linux và công cụ arpspoof.
- Triển khai Static ARP ACL để khai báo các cặp địa chỉ IP – MAC hợp lệ.
- Cấu hình DAI trên VLAN 10 để kiểm soát và xác thực các gói ARP.
- Kiểm tra khả năng phát hiện, ghi nhật ký và ngăn chặn ARP Spoofing.

## 2. Mô hình triển khai

### 2.1. Công nghệ và công cụ

| Thành phần | Công nghệ |
|---|---|
| Network Emulator | PNetLab |
| Switch | Cisco Layer 2 Switch |
| Attacker | Kali Linux |
| Công cụ tấn công | arpspoof |
| Client | VPCS |
| Security Mechanism | Dynamic ARP Inspection |
| Access Control | Static ARP ACL |

### 2.2. Sơ đồ mạng

Mô hình gồm một Cisco Layer 2 Switch kết nối với ba thiết bị đầu cuối, tất cả thuộc VLAN 10 và sử dụng chung dải mạng 192.168.30.0/24.

![DAI Network Topology](images/01-topology.png)

*Hình 1. Sơ đồ triển khai Dynamic ARP Inspection trên PNetLab.*

### 2.3. Quy hoạch địa chỉ IP và kết nối

| Thiết bị | Cổng Switch | Địa chỉ IP | Địa chỉ MAC | Vai trò |
|---|---|---|---|---|
| VPCS[1] | Ethernet0/0 | 192.168.30.10/24 | 00:50:79:66:68:0d | Client / Victim |
| VPCS[2] | Ethernet0/1 | 192.168.30.20/24 | 00:50:79:66:68:0e | Legitimate Host |
| Kali Linux | Ethernet0/2 | Cùng subnet /24 | 50:c9:9c:00:0f:00 | Attacker |
| Switch | VLAN 10 | Layer 2 | — | Thực thi DAI và ARP ACL |

**Lưu ý:** Các cổng Ethernet0/0, Ethernet0/1 và Ethernet0/2 được duy trì ở trạng thái Untrusted để DAI kiểm tra các gói ARP đi vào từ thiết bị đầu cuối.

## 3. Triển khai và kiểm tra cơ chế Dynamic ARP Inspection

### 3.1. Cấu hình Static ARP ACL

Do các máy trạm sử dụng địa chỉ IP tĩnh và môi trường không có DHCP Server, cần xây dựng ARP ACL để khai báo các cặp địa chỉ IP – MAC hợp lệ.

Tạo ARP Access-List có tên `vlan10` trên Switch:

```cisco
arp access-list vlan10
 permit ip host 192.168.30.10 mac host 0050.7966.680d
 permit ip host 192.168.30.20 mac host 0050.7966.680e
```

Các quy tắc được khai báo:

| Quy tắc | Địa chỉ IP | Địa chỉ MAC | Chính sách |
|---|---|---|---|
| 1 | 192.168.30.10 | 0050.7966.680d | Permit |
| 2 | 192.168.30.20 | 0050.7966.680e | Permit |

Các gói ARP có cặp IP – MAC không khớp với những quy tắc cho phép sẽ bị từ chối theo cơ chế Implicit Deny của ACL.

**Kiểm tra cấu hình:**

```cisco
show arp access-list
```

![ARP Access List](images/02-arp-acl.png)

*Hình 2. Kiểm tra danh sách ARP Access-List và các cặp IP – MAC hợp lệ trên Switch.*

### 3.2. Kích hoạt và kiểm tra trạng thái DAI

Kích hoạt Dynamic ARP Inspection trên VLAN 10 và liên kết ARP ACL đã tạo với VLAN tương ứng:

```cisco
ip arp inspection vlan 10
ip arp inspection filter vlan10 vlan 10
```

Cấu hình chính sách ghi nhật ký đối với các gói ARP bị từ chối:

```cisco
ip arp inspection vlan 10 logging acl-match deny
```

Kiểm tra trạng thái hoạt động:

```cisco
show ip arp inspection
```

![DAI Initial Status](images/03-dai-initial-status.png)

*Hình 3. Kiểm tra trạng thái hoạt động ban đầu của Dynamic ARP Inspection trên VLAN 10.*

**Các thông tin cần xác minh:**

- **Configuration: Enabled:** DAI đã được kích hoạt trên VLAN 10.
- **Operation: Active:** Cơ chế kiểm tra đang hoạt động.
- **ACL Match: vlan10:** Switch sử dụng ARP ACL `vlan10` để xác thực các gói ARP.
- **ACL Logging: Deny:** Ghi nhật ký đối với các gói ARP bị từ chối.
- **Forwarded / Dropped:** Các bộ đếm ban đầu bằng 0 trước khi tiến hành kiểm thử.

### 3.3. Kiểm tra kết nối hợp lệ giữa các máy trạm

Trước khi mô phỏng tấn công, tiến hành xác minh cấu hình IP và MAC trên VPCS[1], sau đó kiểm tra kết nối đến VPCS[2].

Thông tin cấu hình VPCS[1]:

- IP Address: `192.168.30.10/24`
- MAC Address: `00:50:79:66:68:0d`

Thực hiện kiểm tra kết nối:

```bash
show ip
ping 192.168.30.20
```

![Legitimate Connectivity Test](images/04-legitimate-connectivity.png)

*Hình 4. Kiểm tra cấu hình IP/MAC và kết quả ping thành công giữa hai máy trạm hợp lệ.*

**Kết quả:**

- VPCS[1] có thông tin IP – MAC khớp với quy tắc đầu tiên trong ARP ACL.
- VPCS[2] có thông tin IP – MAC khớp với quy tắc thứ hai.
- Cả 03 gói tin ICMP Echo Request đều nhận được phản hồi.
- Quá trình phân giải địa chỉ ARP giữa hai máy trạm diễn ra bình thường.

### 3.4. Mô phỏng tấn công ARP Spoofing

Sử dụng Kali Linux kết nối tại cổng Ethernet0/2 để mô phỏng máy tấn công.

Kẻ tấn công sử dụng công cụ `arpspoof` để giả mạo địa chỉ IP của VPCS[2] (`192.168.30.20`) bằng địa chỉ MAC của chính máy Kali Linux.

**Lệnh thực hiện trên Kali Linux:**

```bash
sudo arpspoof -i eth0 -t 192.168.30.10 192.168.30.20
```

Trong đó:

- `-i eth0`: Chỉ định card mạng thực hiện tấn công.
- `-t 192.168.30.10`: Xác định máy nạn nhân.
- `192.168.30.20`: Địa chỉ IP của thiết bị bị giả mạo.
- MAC nguồn của gói ARP Reply: `50:c9:9c:00:0f:00`.

![ARP Spoofing Attack](images/05-arpspoof-attack.png)

*Hình 5. Kali Linux sử dụng arpspoof phát liên tục các gói ARP Reply giả mạo.*

### 3.5. Phát hiện và ngăn chặn tấn công bằng DAI

Khi các gói ARP Reply giả mạo từ Kali Linux đi vào cổng Ethernet0/2, Dynamic ARP Inspection tiến hành kiểm tra thông tin IP – MAC dựa trên ARP ACL đã cấu hình.

Thông tin gói tin giả mạo:

| Thuộc tính | Giá trị |
|---|---|
| IP nguồn giả mạo | 192.168.30.20 |
| MAC nguồn thực tế | 50:c9:9c:00:0f:00 |
| IP đích | 192.168.30.10 |
| MAC đích | 00:50:79:66:68:0d |
| Cổng nhận gói tin | Ethernet0/2 |
| VLAN | 10 |

Do địa chỉ MAC nguồn không khớp với địa chỉ MAC hợp lệ được khai báo cho IP `192.168.30.20`, Switch xác định gói ARP không hợp lệ và loại bỏ gói tin.

**Kiểm tra nhật ký trên Switch:**

![DAI Syslog Alert](images/06-dai-syslog-alert.png)

*Hình 6. Switch ghi nhận cảnh báo khi phát hiện và chặn gói ARP Reply giả mạo từ Kali Linux.*

Thông điệp cảnh báo:

```text
%SW_DAI-4-DHCP_SNOOPING_DENY:
1 Invalid ARPs (Res) on Et0/2, vlan 10.
```

**Phân tích kết quả:**

- `Invalid ARPs (Res)`: Phát hiện gói ARP Response không hợp lệ.
- `Et0/2`: Xác định cổng Switch tiếp nhận gói tin giả mạo.
- `vlan 10`: Xác định VLAN xảy ra vi phạm.
- `50c9.9c00.0f00 / 192.168.30.20`: Cặp MAC – IP giả mạo từ Kali Linux.
- `0050.7966.680d / 192.168.30.10`: Thông tin MAC – IP của máy nạn nhân.

Nhật ký cho thấy DAI đã phát hiện sự không khớp giữa địa chỉ IP và MAC, đồng thời loại bỏ các gói ARP vi phạm trước khi chúng được chuyển tiếp vào mạng.

### 3.6. Đối chiếu thống kê DAI sau kiểm thử

Sau khi thực hiện tấn công, sử dụng lệnh sau để kiểm tra lại các bộ đếm xử lý ARP:

```cisco
show ip arp inspection
```

![DAI Final Statistics](images/07-dai-final-statistics.png)

*Hình 7. Thống kê các gói ARP được chuyển tiếp và bị loại bỏ sau quá trình kiểm thử.*

**So sánh kết quả trước và sau kiểm thử:**

| Chỉ số | Trước kiểm thử | Sau kiểm thử | Ý nghĩa |
|---|---:|---:|---|
| Forwarded | 0 | 7 | Gói ARP hợp lệ được chuyển tiếp |
| ACL Permits | 0 | 7 | Gói ARP khớp với ARP ACL |
| Dropped | 0 | 26 | Gói ARP bị loại bỏ |
| DHCP Drops | 0 | 26 | Bộ đếm được IOS hiển thị trong nhóm này |
| ACL Drops | 0 | 0 | Bộ đếm ACL Drops |

**Phân tích kết quả:**

- 07 gói ARP hợp lệ được Switch cho phép chuyển tiếp.
- 07 gói ARP khớp với các quy tắc trong ARP ACL.
- 26 gói ARP không hợp lệ bị loại bỏ trong quá trình kiểm thử.
- Switch ghi nhận và hiển thị cảnh báo liên quan đến các gói ARP giả mạo.

Các kết quả trên chứng minh cơ chế DAI kết hợp với Static ARP ACL hoạt động theo đúng chính sách bảo mật đã thiết lập trong môi trường lab.

## 4. Tổng kết kết quả triển khai

| Tiêu chí kiểm thử | Kết quả |
|---|---|
| Khai báo IP – MAC hợp lệ bằng ARP ACL | Thành công |
| Kích hoạt DAI trên VLAN 10 | Thành công |
| Kiểm tra kết nối giữa hai máy trạm hợp lệ | Thành công |
| Mô phỏng ARP Spoofing bằng Kali Linux | Thành công |
| Phát hiện gói ARP giả mạo | Thành công |
| Ghi nhận cảnh báo Syslog trên Switch | Thành công |
| Ngăn chặn gói ARP không hợp lệ | Thành công |
| Xác minh bộ đếm DAI sau kiểm thử | Thành công |

## 5. Kiến thức và kỹ năng đạt được

- **Networking:** ARP Protocol, IP Addressing, MAC Address, VLAN, Layer 2 Switching.
- **Network Security:** Dynamic ARP Inspection, Static ARP ACL, ARP Spoofing Prevention.
- **Attack Simulation:** Sử dụng Kali Linux và arpspoof để mô phỏng tấn công ARP Poisoning.
- **Security Monitoring:** Phân tích Syslog, nhận diện cảnh báo bảo mật và theo dõi các bộ đếm DAI.
- **Security Validation:** Kiểm thử kết nối hợp lệ, mô phỏng tấn công và xác minh hiệu quả biện pháp phòng thủ.
- **Tools:** PNetLab, Cisco IOS, Kali Linux, arpspoof, VPCS.

## 6. Kết luận

Thông qua quá trình thực hành trên PNetLab, Dynamic ARP Inspection kết hợp với Static ARP ACL đã được triển khai và kiểm thử thành công nhằm bảo vệ mạng LAN trước các cuộc tấn công ARP Spoofing.

Trong môi trường Non-DHCP, việc sử dụng ARP ACL cho phép quản trị viên chủ động khai báo các cặp địa chỉ IP – MAC hợp lệ. Switch sử dụng các quy tắc này để xác thực gói ARP, phát hiện những thông tin giả mạo và loại bỏ lưu lượng vi phạm.

Kết quả thực nghiệm ghi nhận 07 gói ARP hợp lệ được chuyển tiếp và 26 gói ARP không hợp lệ bị loại bỏ, đồng thời Switch phát sinh nhật ký cảnh báo tương ứng.

Bài lab giúp củng cố kiến thức về bảo mật Layer 2, kỹ thuật mô phỏng tấn công mạng và quy trình triển khai, kiểm thử, xác minh các cơ chế phòng thủ trong hạ tầng mạng.

---

**Project Category:** Network Security / Layer 2 Security  
**Environment:** PNetLab  
**Implementation:** Individual Lab Project
