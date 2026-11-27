b1: 

| STT | Lỗi logic | Giải thích |
|---|---|---|
| 1 | Nhánh Không của bước "Quán đang mở?" bị thiếu mũi tên điều hướng. | Khách hàng không biết phải làm gì khi quán đóng cửa, gây ra nhánh cụt (Dead End). |
| 2 | Nhánh Không của bước "Món còn hàng?" dẫn đến màn hình "Hết hàng" rồi dừng lại. | Không có nút quay lại hoặc gợi ý món thay thế, làm gián đoạn trải nghiệm người dùng. |
| 3 | Kiểm tra món còn hàng quá muộn, sau khi khách bấm Đặt đơn. | Gây mất thời gian và trải nghiệm không tốt, vi phạm Heuristic #5 – Phòng ngừa lỗi. |

b2:

<img width="252" height="655" alt="image" src="https://github.com/user-attachments/assets/5ce2b965-382c-494b-841d-6fe3de96bb03" />

b3:Thử luồng với ca kiểm thử B
Tình huống: Khách truy cập lúc 20:10, quán vẫn mở cửa nhưng món Chả giò đã hết hàng.

Các ô khách hàng đi qua:
1. Khách mở trang quán.
2. Quán đang mở? → Có.
3. Chọn món Chả giò.
4. Món còn hàng? → Không.
5. Gợi ý quán tương tự → Kết thúc luồng.
Nhãn nút bị khóa:"Tạm hết hàng"

