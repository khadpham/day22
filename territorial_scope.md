# Territorial Scope — AI Logistics Commander
**Date:** 08/05/2026
**Founder:** Phạm Đan Kha

## [cite_start]Câu hỏi 1: User EU? [cite: 310-313]
- Có user EU hiện tại: 0 (Chỉ phục vụ chuỗi FMCG SME tại Việt Nam).
- Kế hoạch mở rộng EU 12 tháng tới: NO.
- **Kết luận:** EU AI Act áp dụng = NO.

## [cite_start]Câu hỏi 2: Dữ liệu Việt Nam? [cite: 314-319]
### Loại dữ liệu cá nhân đang xử lý:
1. Tên, Số điện thoại, Email nội bộ của Quản lý ca và Nhân viên điều phối kho.
2. Hành vi truy vấn (Log lịch sử chat của nhân viên được lưu trên hệ thống).
### Có chuyển ra nước ngoài không: YES.
- *Lý do:* Hệ thống gọi API của LLM nước ngoài (Claude 3.5 Sonnet / OpenAI) có máy chủ đặt tại Mỹ, dữ liệu prompt (bao gồm ID/Tên nhân viên) được truyền qua biên giới.
### [cite_start]Kết luận: PDPL (Luật Bảo vệ Dữ liệu Cá nhân VN) áp dụng = YES + Cần làm CTIA (Đánh giá tác động chuyển dữ liệu) = YES [cite: 318-319].

## [cite_start]Câu hỏi 3: Tầng rủi ro Luật AI VN? [cite: 320-325]
- [cite_start]**Phân loại:** Tầng Trung bình (Medium Risk)[cite: 323].
- **Lập luận:** AI Logistics Commander hoạt động dưới dạng Chatbot Gen AI nội bộ. [cite_start]Dù không chạm đến các lĩnh vực "Tầng Cao" (như y tế, tài chính, giáo dục), nhưng theo Điều 9 Luật AI VN, Chatbot có nguy cơ "gây nhầm lẫn cho người dùng [people] (personas)" nên được tự động xếp vào tầng Trung bình [cite: 174-175, 321].
- [cite_start]**Nghĩa vụ tương ứng:** Phải dán nhãn thông báo "Đây là nội dung do AI tạo ra" trên giao diện UI/UX và thực hiện thông báo cho Bộ KH&CN qua cổng AI quốc gia[cite: 177].

## [cite_start]4 deadlines đã note vào Notion [cite: 326-332]
- [x] 1/1/2026 — PDPL hiệu lực (đã qua).
- [x] 1/3/2026 — Luật AI VN hiệu lực (đã qua).
- [ ] 2/8/2026 — EU AI Act high-risk (3 tháng nữa).
- [ ] 1/3/2027 — Hết ân hạn cho startup lĩnh vực non-health/edu/finance (10 tháng nữa).