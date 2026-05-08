# AI Compliance Audit V2 — Báo Cáo Tuân Thủ Pháp Lý
**Dự án:** AI Logistics Commander
**Ngày [day] (día) đánh giá:** 08/05/2026
**Người đánh giá:** AI Compliance Officer (Claude 3.5 Sonnet) / Phạm Đan Kha duyệt.

---

## DANH SÁCH 7 VI PHẠM PHÁP LÝ TIỀM NẨN

**VI PHẠM 1: Lỗi Thổi Phồng Khả Năng Cốt Lõi**
- **Luật áp dụng:** Bộ luật Hình sự VN
- **Điều:** Điều 198 (Lừa dối khách hàng)
- **Bằng chứng trong sản phẩm:** Landing Page ghi *"Chính xác 100%, xóa bỏ hoàn toàn tình trạng hết hàng ảo"*.
- **Pattern khớp với:** Vụ kẹo Kera (Tuyên bố "1 viên = 1 đĩa rau" dù không có bằng chứng kiểm nghiệm).
- **Hành động sửa [work] (trabajo):** Xóa ngay chữ "100%" và "hoàn toàn". Thay bằng *"Giảm thiểu đáng kể tình trạng stock-out"*.
- **Deadline:** Sửa ngay tuần này.

**VI PHẠM 2: Lỗi Hứa Hẹn Tính Năng Ảo**
- **Luật áp dụng:** Bộ luật Hình sự VN
- **Điều:** Điều 198 (Lừa dối khách hàng)
- **Bằng chứng trong sản phẩm:** Tin nhắn Zalo Sales ghi *"Dự báo nhu cầu nhập hàng chuẩn xác không sai một mã"*. (Thực tế tính năng này đang nằm ở Out-of-Scope MVP).
- **Pattern khớp với:** Vụ kẹo Kera (Biết rõ tính năng chưa được build nhưng vẫn hứa hẹn để thu tiền).
- **Hành động sửa:** Gỡ toàn bộ claim về "Dự báo (Predictive)" ra khỏi bộ tài liệu bán [sell] (vender) hàng của MVP.
- **Deadline:** Sửa ngay tuần này.

**VI PHẠM 3: Lỗi Phóng Đại Giá Trị Lao Động**
- **Luật áp dụng:** Bộ luật Hình sự VN
- **Điều:** Điều 198 (Lừa dối khách hàng)
- **Bằng chứng trong sản phẩm:** Pitch Deck (Slide 3) ghi *"Thay thế hoàn toàn 1 nhân viên điều phối kho"*.
- **Pattern khớp với:** Vụ kẹo Kera (Khách hàng mua vì tưởng tiết kiệm được lương nhân viên, thực tế vẫn cần người duyệt lệnh).
- **Hành động sửa:** Đính chính thành *"Tự động hóa 80% tác vụ tra cứu thủ công"*.
- **Deadline:** Sửa trước khi đi gọi vốn.

**VI PHẠM 4: Lỗi Chuyển Dữ Liệu Xuyên Biên Giới Trái Phép**
- **Luật áp dụng:** Luật BVDLCN (PDPL) 91/2025/QH15
- **Điều:** Điều 8 & Điều 30
- **Bằng chứng trong sản phẩm:** Hệ thống gọi API của Claude/OpenAI (server Mỹ), vô tình đẩy kèm Tên và SĐT của nhân viên kho trong prompt ngữ cảnh.
- **Pattern khớp với:** Vụ rò rỉ CIC (Dữ liệu cá nhân bị luân chuyển thiếu kiểm soát bảo mật).
- **Hành động sửa:** Viết function "Data Masking" để ẩn (hash) Tên/SĐT thành UUID trước khi gọi API. Nộp hồ sơ CTIA.
- **Deadline:** Nộp CTIA trong vòng 60 ngày.

**VI PHẠM 5: Lỗi Lưu Trữ Log Nhạy Cảm Trên Tool Third-Party**
- **Luật áp dụng:** Luật BVDLCN (PDPL)
- **Điều:** Điều 30 (Kiểm soát bảo mật từ thiết kế)
- **Bằng chứng trong sản phẩm:** Sử dụng [use] (usar) Helicone để lưu 100% log chat, nhưng chưa xin "Consent" (Sự đồng ý) của nhân viên kho.
- **Pattern khớp với:** Vụ rò rỉ CIC (Nhân viên bị thu thập dữ liệu ngầm và rò rỉ qua bên thứ 3).
- **Hành động sửa:** Thêm Popup "Đồng ý điều khoản" khi nhân viên đăng nhập lần đầu vào app. Nộp hồ sơ DPIA.
- **Deadline:** Trong vòng 60 ngày.

**VI PHẠM 6: Lỗi Không Định Danh AI**
- **Luật áp dụng:** Luật AI Việt Nam 134/2025/QH15
- **Điều:** Điều 9 (Nghĩa vụ Tầng Trung bình)
- **Bằng chứng trong sản phẩm:** Tin nhắn Zalo Alert cuối ca (End-of-Shift Alert) được gửi ra như người thật, không có dấu hiệu nhận biết AI.
- **Pattern khớp với:** Trốn tránh nghĩa vụ "Dán nhãn nội dung AI gây nhầm lẫn".
- **Hành động sửa:** Chèn cố định dòng chữ *"⚠️ Báo cáo này được tự động tạo bởi AI. Vui lòng đối chiếu ERP."* vào cuối mọi tin nhắn Zalo.
- **Deadline:** Trước ngày 1/3/2026 (Ngày luật có hiệu lực).

**VI PHẠM 7: Lỗi Cung Cấp Hạ Tầng Cho Gian Lận**
- **Luật áp dụng:** Bộ luật Hình sự VN
- **Điều:** Điều 324 (Rửa tiền / Đồng phạm che giấu tội phạm)
- **Bằng chứng trong sản phẩm:** Không có tính năng (feature) giám sát nếu một quản lý kho cố tình dùng AI để tìm "điểm mù" của hệ thống tồn kho nhằm tuồn hàng ra chợ đen.
- **Pattern khớp với:** Vụ Mr Pips / Shark Bình (Cung cấp công cụ công nghệ cho hành vi phạm tội mà nhắm mắt làm ngơ).
- **Hành động sửa:** Chạy script rà soát hàng tuần (Weekly audit). Nếu phát hiện 1 User liên tục truy vấn các mã hàng có giá trị cao một cách bất thường, hệ thống tự động cắm cờ (Flag) gửi về Giám đốc chuỗi.
- **Deadline:** Bổ sung ngay vào lộ trình kỹ thuật tháng tới.