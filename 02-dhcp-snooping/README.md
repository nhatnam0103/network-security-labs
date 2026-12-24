# DHCP Snooping – Phát hiện và ngăn chặn Rogue DHCP Server

## 1. Giới thiệu dự án

Dự án triển khai và kiểm thử tính năng **DHCP Snooping** trên môi trường mô phỏng PNETLab / EVE-NG nhằm bảo vệ hệ thống mạng LAN trước các cuộc tấn công **Rogue DHCP Server (DHCP Spoofing)**.

Trong bài lab, một máy Kali Linux được sử dụng để giả lập DHCP Server trái phép, phát các thông tin cấu hình mạng giả mạo nhằm chuyển hướng lưu lượng của máy Client qua thiết bị của kẻ tấn công. Sau đó, DHCP Snooping được cấu hình trên Switch Layer 2 để kiểm soát các gói DHCP và chỉ cho phép DHCP Server hợp lệ cấp phát địa chỉ IP.

**Mục tiêu chính:**
- Hiểu cơ chế hoạt động của DHCP và quy trình cấp phát địa chỉ IP.
- Mô phỏng cuộc tấn công Rogue DHCP Server bằng Kali Linux và Ettercap.
- Triển khai DHCP Snooping để kiểm soát DHCP traffic.
- Kiểm tra hiệu quả ngăn chặn DHCP Spoofing trước và sau khi triển khai biện pháp bảo mật.

## 2. Mô hình triển khai

### Công nghệ và công cụ

| Thành phần | Công nghệ |
|---|---|
| Network Emulator | PNETLab / EVE-NG |
| Switch | Cisco Layer 2 Switch |
| DHCP Server hợp lệ | Cisco C7200 Router |
| Attacker / Rogue DHCP | Kali Linux |
| Công cụ tấn công | Ettercap |
| Client | VPCS |

### Sơ đồ mạng

![Network_Topology](images/01-topology.png)

*Hình 1. Mô hình triển khai DHCP Snooping trên PNETLab.*

### Thông tin địa chỉ IP

| Thiết bị | Địa chỉ IP | Vai trò |
|---|---|---|
| Cisco C7200 | 192.168.1.1/24 | DHCP Server hợp lệ / Gateway |
| Kali Linux | 192.168.1.3/24 | Rogue DHCP Server |
| VPCS | DHCP cấp phát | Client |
| Rogue DHCP Pool | 192.168.1.60–99 | Dải IP giả mạo |

## 3. Kịch bản tấn công và phòng thủ

### Giai đoạn 1: Cấu hình DHCP Server hợp lệ

Cấu hình Router C7200 để cung cấp dịch vụ DHCP cho mạng LAN.

```cisco
conf t
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
exit

ip dhcp pool LAN_User
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 1.1.1.1
```

![DHCP Server Configuration](images/02-dhcp-server-config.png)

*Hình 2. Cấu hình DHCP Pool trên Cisco C7200 Router.*

Kiểm tra trên VPCS:

```bash
dhcp -r
show ip
```

**Kết quả:** Client nhận địa chỉ IP hợp lệ từ DHCP Server, với Default Gateway là `192.168.1.1`.

![Initial DHCP Assignment](images/03-client-before-attack.png)

*Hình 3. Client nhận địa chỉ IP từ DHCP Server hợp lệ trước khi mô phỏng tấn công.*

### Giai đoạn 2: Mô phỏng tấn công Rogue DHCP Server

Sử dụng Ettercap trên Kali Linux để tạo DHCP Server giả mạo.

```bash
ettercap -T -q -M dhcp:192.168.1.60-99/255.255.255.0/8.8.8.8
```

![Ettercap Rogue DHCP](images/04-ettercap-rogue-dhcp.png)

*Hình 4. Khởi chạy Ettercap để giả lập Rogue DHCP Server trên Kali Linux.*

Kịch bản giả lập:
- Kali Linux đóng vai trò DHCP Server trái phép.
- Phát địa chỉ IP trong dải `192.168.1.60–99`.
- Cung cấp thông tin Gateway giả mạo là `192.168.1.3`.
- Cạnh tranh phản hồi DHCP với Server hợp lệ.

**Kết quả khi chưa triển khai DHCP Snooping:**

![Rogue DHCP Attack](images/05-rogue-dhcp-success.png)

*Hình 5. Client nhận cấu hình Gateway giả mạo từ Rogue DHCP Server.*

Client có thể nhận DHCP Offer từ Rogue DHCP Server và sử dụng thông tin Gateway giả mạo `192.168.1.3`.

Điều này tạo điều kiện cho kẻ tấn công thực hiện các kỹ thuật Man-in-the-Middle (MitM), chuyển hướng hoặc giám sát lưu lượng mạng.

### Giai đoạn 3: Triển khai DHCP Snooping

Cấu hình DHCP Snooping trên Switch R7.

**Bước 1: Đánh dấu cổng kết nối DHCP Server hợp lệ là Trusted.**

```cisco
interface Ethernet0/1
 description Up_Link_den_DHCPSer
 ip dhcp snooping trust
```

**Bước 2: Đảm bảo cổng Client và Attacker là Untrusted.**

```cisco
interface range Ethernet0/0,Ethernet0/2
 no ip dhcp snooping trust
```

**Bước 3: Kích hoạt DHCP Snooping.**

```cisco
ip dhcp snooping
no ip dhcp snooping information option
ip dhcp snooping vlan 1
```

![DHCP Snooping Configuration](images/06-dhcp-snooping-config.png)

*Hình 6. Cấu hình DHCP Snooping và thiết lập Trusted/Untrusted Ports trên Switch R7.*

**Nguyên tắc bảo mật:**

| Cổng Switch | Thiết bị kết nối | DHCP Snooping |
|---|---|---|
| Ethernet0/0 | Client (VPCS) | Untrusted |
| Ethernet0/1 | DHCP Server hợp lệ | Trusted |
| Ethernet0/2 | Kali Linux | Untrusted |

Switch chỉ cho phép các gói DHCP Server phản hồi đi vào từ cổng Trusted. Các gói DHCP Offer/ACK trái phép đi vào từ cổng Untrusted sẽ bị loại bỏ.

### Giai đoạn 4: Kiểm tra và xác minh

**1. Kiểm tra trạng thái DHCP Snooping**

```cisco
show ip dhcp snooping
```

![DHCP Snooping Status](images/07-dhcp-snooping-status.png)

*Hình 7. Xác minh trạng thái DHCP Snooping và danh sách cổng Trusted trên Switch.*

Các thông tin cần xác minh:
- DHCP Snooping đã được kích hoạt.
- VLAN 1 nằm trong danh sách được bảo vệ.
- Option 82 đã được vô hiệu hóa.
- Ethernet0/1 được đánh dấu Trusted.
- Ethernet0/0 và Ethernet0/2 duy trì trạng thái Untrusted.

**2. Kiểm thử khả năng ngăn chặn Rogue DHCP**

Trên VPCS:

```bash
dhcp -x
dhcp -r
show ip
```

Đồng thời duy trì Ettercap trên Kali Linux để tiếp tục phát DHCP Offer giả mạo.

**Kết quả sau khi triển khai:**
- DHCP Offer/ACK từ Rogue DHCP Server đi vào cổng Untrusted bị Switch loại bỏ.
- Client không còn nhận cấu hình Gateway giả mạo từ Kali Linux.
- Client tiếp tục nhận cấu hình IP từ DHCP Server hợp lệ.
- Default Gateway được cấp phát là `192.168.1.1`.
  
![DHCP Snooping Verification](images/08-client-after-defense.png)

*Hình 8. Client tiếp tục nhận cấu hình IP và Default Gateway hợp lệ sau khi triển khai DHCP Snooping.*

## 4. Kết quả đạt được

| Tiêu chí | Trước DHCP Snooping | Sau DHCP Snooping |
|---|---|---|
| Rogue DHCP có thể phản hồi Client | Có | Bị chặn |
| Client nhận IP từ DHCP giả mạo | Có thể xảy ra | Không xảy ra trong quá trình kiểm thử |
| Gateway giả mạo được chấp nhận | Có thể xảy ra | Bị ngăn chặn |
| DHCP Server hợp lệ hoạt động | Có | Có |
| Kiểm soát DHCP Server trái phép | Chưa có | Đã triển khai |

**Kết luận kiểm thử:** DHCP Snooping hoạt động đúng theo thiết kế, ngăn chặn các gói DHCP Server phản hồi từ cổng Untrusted và đảm bảo Client nhận cấu hình mạng từ DHCP Server hợp lệ trong kịch bản thử nghiệm.

## 5. Kiến thức và kỹ năng đạt được

- **Networking:** DHCP, DHCP DORA Process, VLAN, Layer 2 Switching.
- **Network Security:** DHCP Snooping, Trusted/Untrusted Ports, DHCP Spoofing, Rogue DHCP Server.
- **Security Testing:** Mô phỏng tấn công mạng, kiểm thử trước và sau khi triển khai biện pháp phòng thủ.
- **Tools:** PNETLab, Cisco IOS, Kali Linux, Ettercap, VPCS.
- **Troubleshooting:** Kiểm tra cấu hình, xác minh trạng thái bảo mật và đánh giá kết quả kiểm thử.

## 6. Kết luận

Thông qua bài lab, đã triển khai thành công DHCP Snooping trên Cisco Layer 2 Switch để kiểm soát nguồn DHCP Server trong mạng LAN.

Quá trình thực hành bao gồm mô phỏng tấn công Rogue DHCP Server, phân tích ảnh hưởng đến Client, triển khai biện pháp phòng thủ và xác minh hiệu quả sau cấu hình.

Dự án giúp củng cố kiến thức về bảo mật hạ tầng mạng Layer 2 và quy trình kiểm thử, đánh giá hiệu quả của các giải pháp Network Security.

---

**Project Category:** Network Security / Infrastructure Security  
**Environment:** PNETLab / EVE-NG  
**Implementation:** Individual Lab Project
