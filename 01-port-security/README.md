Port Security trên switch Cisco (Sticky MAC, Shutdown)

Summary: This lab verifies Cisco Port Security with sticky MAC learning and shutdown violation mode, including recovery from the err-disabled state.

Mục tiêu

Ngăn thiết bị lạ truy cập mạng qua cổng đã cấp cho một máy hợp lệ.

Mô hình

Sơ đồ lab

Thành phần	Thông tin
Cổng kiểm thử	Et0/0, VLAN 10
Gateway	192.168.30.1
Máy hợp lệ	192.168.30.10, MAC 0050.7966.680d
Máy lạ	192.168.30.20, MAC 0050.7966.680e
Cấu hình
interface ethernet 0/0
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
Lệnh	Ý nghĩa
maximum 1	Mỗi cổng chỉ chấp nhận 1 địa chỉ MAC
mac-address sticky	Tự học MAC và ghi vào running-config
violation shutdown	Đưa cổng về err-disabled khi vi phạm
Kiểm thử
#	Kịch bản	Mong đợi	Thực tế
1	Máy hợp lệ ping gateway	Thành công	Thành công (khoảng 0,8–1,6 ms)
2	Kiểm tra MAC đã học	1 địa chỉ SecureSticky	0050.7966.680d, trạng thái Secure-up
3	Cắm máy lạ vào Et0/0 và ping	Không truy cập được	host (192.168.30.1) not reachable
4	Kiểm tra cổng sau vi phạm	err-disabled	Secure-shutdown, Violation Count 1, Last Source 1afe.8e57.c511:10
Minh chứng

Máy hợp lệ ping gateway Sticky MAC Máy lạ không ping được Cổng err-disabled

Khôi phục cổng err-disabled
Rút thiết bị vi phạm khỏi Et0/0.
Cắm lại máy hợp lệ.
Bật lại cổng:
configure terminal
 interface ethernet 0/0
  shutdown
  no shutdown
Kiểm tra bằng show port-security interface e0/0 và ping gateway.

Để giữ Sticky MAC sau khi switch khởi động lại, lưu cấu hình bằng write memory.

Hạn chế
Địa chỉ MAC có thể bị giả mạo, nên Port Security không thay thế được xác thực 802.1X.
Chế độ shutdown cần khôi phục thủ công, trừ khi cấu hình errdisable recovery.
