# Document Trail — AI Logistics Commander
**Date:** 08/05/2026
**Founder:** Phạm Đan Kha

## Bảng đối chiếu 5 loại hồ sơ "Bảo hiểm cá nhân"

| # | Loại hồ sơ | Status | Link/Path lưu trữ nội bộ | Deadline build |
|---|------|--------|-----------|----------------|
| 1 | Nhật ký kiểm thử claim AI (Chống Điều 198) | ✓ | `Drive/Compliance/Marketing_Audit.md` | Đã xong (Workshop 1) |
| 2 | Hồ sơ rà soát điều khoản vendor (API OpenAI/KiotViet) | ✗ | Trống | 15/05/2026 |
| 3 | Nhật ký giám sát truy vấn/giao dịch bất thường | ✗ | Trống | 20/05/2026 |
| 4 | DPIA / CTIA đã nộp (Tuân thủ PDPL) | ✗ | Trống | 10/05/2026 |
| 5 | Phê duyệt nội dung marketing (Founder ký) | ✓ | `Drive/Compliance/Approved_PitchDeck.pdf` | Đã xong (Day 19) |

## TOP 1 Ưu tiên thực hiện ngay tuần này
**Loại:** #4 - Lập và nộp hồ sơ DPIA / CTIA (Đánh giá tác động xử lý/chuyển dữ liệu cá nhân ra nước ngoài).
**Lý do:** AI Logistics Commander xử lý dữ liệu nhân viên kho tại Việt Nam nhưng gọi API qua server của Claude/OpenAI tại Mỹ. Hạn chót nộp hồ sơ là 60 ngày kể từ lúc bắt đầu [start] (empezar) chạy hệ thống. Nếu trễ, có thể bị phạt lên tới 5% doanh thu theo Điều 8 PDPL.

## Template build trong 1 tuần (Dành cho TOP 1)
### Người chịu trách nhiệm: Phạm Đan Kha (Founder / AI Product Owner)
### Tần suất cập nhật: 1 lần khi thiết lập hệ thống + Bổ sung mỗi khi đổi nhà cung cấp (Vendor) API LLM.
### Sample Template (5 dòng cốt lõi cần nộp cho Bộ Công an):
1. **Loại dữ liệu chuyển đi:** Tên người dùng [user] (usuario), Số điện thoại, ID nội bộ, Lịch sử truy vấn kho.
2. **Mục đích:** Xử lý ngôn ngữ tự nhiên (NLP) để chuyển đổi câu hỏi tiếng Việt thành mã SQL truy vấn ERP.
3. **Bên nhận dữ liệu:** Anthropic PBC / OpenAI LLC (Máy chủ tại Hoa Kỳ).
4. **Biện pháp bảo vệ:** Ký kết Data Processing Agreement (DPA) với Vendor, đảm bảo cam kết Zero-Data-Retention (không lưu giữ data trên 30 ngày và không train model).
5. **Đánh giá rủi ro:** Rủi ro rò rỉ là Thấp (Low) do đã mã hóa đường truyền TLS 1.3 và che dấu (masking) PII trước khi gọi API.