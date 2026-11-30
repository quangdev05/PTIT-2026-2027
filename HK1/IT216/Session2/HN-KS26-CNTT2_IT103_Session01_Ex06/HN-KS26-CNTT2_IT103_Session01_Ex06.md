# Bài làm: Rà soát UX Writing với C.R.A.F.T

## Bước 1: Rà soát và phát hiện lỗi

### Các thành phần C.R.A.F.T trong prompt

| Prompt | Rà soát                                                                                                                                                                               |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **P1** | **Context** thiếu (không nêu màn hình/tình huống); **Role** thiếu; **Action** quá chung chung; **Format** thiếu giới hạn và dạng đầu ra; **Tone** thiếu.                              |
| **P2** | **Context** có màn hình và tổng tiền nhưng thiếu tình huống/mục đích cụ thể của CTA; **Role** và **Action** có; **Format** “ngắn gọn” mơ hồ, chưa nêu giới hạn 20 ký tự; **Tone** có. |
| **P3** | **Context**, **Action**, **Format** (tối đa 60 ký tự) và **Tone** đã có; **Role** còn thiếu. Nên nêu thêm tiền món hiện tại nếu muốn AI tính số tiền còn thiếu.                       |

### Lỗi trong bản nháp

| Bản nháp | Lỗi                                                                                                                                   |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **D1**   | Sai số tiền cần mua thêm: ghi **26.000đ**, trong khi phải là **100.000đ − 64.000đ = 36.000đ tiền món**.                               |
| **D2**   | Có **43 ký tự**, vượt giới hạn 20 ký tự **23 ký tự**.                                                                                 |
| **D3**   | Vi phạm heuristic: đổ lỗi cho người dùng (“vì bạn đặt quá muộn”), đưa mã kỹ thuật “503” không hữu ích, và không gợi ý bước tiếp theo. |

## Bước 2: Chuẩn hóa prompt và nội dung

### P1 viết lại theo C.R.A.F.T

**Context:** Màn hình giỏ hàng ShopeeFood; khách muốn đặt món nhưng quán hiện đã đóng cửa.
**Role:** Bạn là UX Writer chuyên viết microcopy cho ứng dụng đặt đồ ăn.
**Action:** Viết thông báo cho biết quán đã đóng cửa và gợi ý khách tìm quán tương tự.
**Format:** Một câu, tối đa 60 ký tự (tính cả dấu cách và dấu câu); chỉ trả về nội dung thông báo.
**Tone:** Thân thiện, rõ ràng, đồng cảm; không đổ lỗi và không dùng mã lỗi hay thuật ngữ kỹ thuật.

### Ba nội dung đã chỉnh sửa

| Nội dung               | Câu viết lại                                   |  Số ký tự |
| ---------------------- | ---------------------------------------------- | --------: |
| **D1 - Nhắc ưu đãi**   | Thêm 36.000đ tiền món để giảm 15.000đ phí ship | **46/60** |
| **D2 - Nút CTA**       | Đặt món, trả 80.000đ                           | **20/20** |
| **D3 - Quán đóng cửa** | Quán đang đóng cửa. Hãy tìm quán tương tự.     | **42/60** |

_Số ký tự tính cả dấu cách và dấu câu; mỗi ký tự tiếng Việt có dấu được tính là một ký tự._
