## Bước 1: Ba điểm chưa hợp lý

1. **Phí giao hàng 28.000đ không được tách khoản:** phụ phí giờ cao điểm 10.000đ bị gộp vào phí giao hàng tiêu chuẩn 18.000đ, khiến chi phí thiếu minh bạch - vi phạm **Heuristic #1: Hiển thị trạng thái**.
2. **Không giải thích phụ phí:** đơn đặt lúc 12:20 thuộc giờ cao điểm (11:00–13:00), nhưng giao diện không nêu lý do thu thêm 10.000đ - vi phạm **Heuristic #10: Trợ giúp và giải thích**.
3. **Nhãn tiếng Anh, khó hiểu:** “Transaction Record” và “Proceed” không gần gũi với người dùng Việt - vi phạm **Heuristic #2: Khớp với thế giới thực**.

## Bước 2: Hóa đơn minh bạch

| Khoản mục                                                       |      Số tiền |
| --------------------------------------------------------------- | -----------: |
| Bún chả × 2                                                     |     110.000đ |
| Phí giao hàng tiêu chuẩn                                        |      18.000đ |
| Phụ phí giờ cao điểm _(đặt lúc 12:20, trong khung 11:00–13:00)_ |     +10.000đ |
| Ưu đãi phí giao hàng _(đơn từ 100.000đ)_                        |     −15.000đ |
| **Tổng thanh toán**                                             | **123.000đ** |

Có thể đổi **“Transaction Record”** thành **“Chi tiết đơn hàng”** và **“Proceed”** thành **“Tiếp tục thanh toán”** (hoặc **“Đặt hàng”** nếu đây là bước xác nhận cuối cùng).

## Bước 3: UI và UX

(a) Đổi màu nút từ xám sang cam là **UI** vì thay đổi cách giao diện hiển thị
(b) rút ngắn quy trình thanh toán từ 4 bước xuống 2 bước là **UX** vì cải thiện trải nghiệm và giảm công sức của người dùng.
