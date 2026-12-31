# **PHẠM VI ĐỒ ÁN TỐT NGHIỆP — VÒNG 1 (v1.0)**

| Thông tin chung | Chi tiết |
| :---- | :---- |
| **Sinh viên thực hiện** | Phùng Ngọc Châu — MSSV: 2221050388 — Lớp: CNPM K67B |
| **Cán bộ hướng dẫn** | ThS. Ngô Hùng Long (Mã CB: 0804-07) |
| **Đề tài** | Phân tích và thiết kế hệ thống quản lý dịch vụ cho thuê trang phục, phụ kiện tích hợp AI Chatbot tư vấn |
| **Hướng thực hiện** | Phân tích và thiết kế hệ thống (BA — Mục 2.4) — không lập trình triển khai sản phẩm chạy thật |
| **Ngày lập** | 31/12/2026 |

# **1\. Mục tiêu và ranh giới hệ thống**

* **Nền tảng mục tiêu:** Hệ thống Web (tối ưu hóa giao diện di động cho phân hệ khách hàng).  
* **Sản phẩm bàn giao:** Hồ sơ phân tích – thiết kế toàn diện gồm SRS, bảng quy tắc nghiệp vụ (BR), ma trận phân quyền, bộ sơ đồ UML (Use Case, Activity, State, Class, Sequence), ERD \+ lược đồ quan hệ \+ từ điển dữ liệu, Component Diagram, tương tác nguyên mẫu (prototype/wireframe), thiết kế tích hợp AI Chatbot (mức khái niệm), kịch bản UAT và ma trận truy vết 100%.  
* **Ngoài phạm vi (Won't):** Không triển khai mã nguồn backend/CSDL chạy thật; không tự huấn luyện/fine-tune LLM; không phát triển ứng dụng di động riêng biệt.

# **2\. Bốn nhóm tác nhân (Actors)**

* **Khách vãng lai (Guest):** Xem danh mục, bộ lọc, kiểm tra lịch trống cơ bản, trải nghiệm tư vấn với AI Chatbot (giới hạn lượt).  
* **Khách hàng thành viên (Customer):** Kế thừa toàn bộ quyền Guest; quản lý số đo cá nhân, giữ chỗ, đặt thuê, đặt cọc, theo dõi lịch sử thuê, đổi/hủy lịch.  
* **Nhân viên cửa hàng (Staff):** Tiếp nhận/duyệt đơn, bàn giao đồ (biên bản hiện trạng), nhận trả đồ, quyết toán cọc/phí phát sinh, cập nhật giặt là/bảo trì, tiếp nhận phiên hỗ trợ từ AI.  
* **Quản trị viên (Admin):** Quản lý tài khoản, phân quyền, danh mục mẫu mã/cá thể, biểu phí và chính sách phạt, cơ sở tri thức AI Chatbot, báo cáo và thống kê.

# **3\. Quyết định thiết kế cốt lõi**

* **Mô hình tồn kho:** Quản lý theo từng cá thể (serial) thay vì chỉ theo mã mẫu (SKU) nhằm kiểm soát chặt chẽ lịch trống, lịch sử sử dụng và độ hao mòn riêng.  
* **Vòng đời cá thể:** Sẵn sàng → Đã đặt → Đang thuê → Giặt là → Sẵn sàng *(nhánh dự phòng: Bảo trì)*.  
* **Xử lý ngoại lệ:** Giải quyết xung đột lịch, hết hạn giữ chỗ tạm thời, đệm thời gian giặt là giữa các lượt thuê, xử lý hủy/đổi và mất mát phụ kiện.  
* **AI Chatbot (Mức khái niệm):** Mô hình kết hợp — LLM xử lý ngôn ngữ tự nhiên và gợi ý phối đồ; toàn bộ dữ liệu giá, kích thước, lịch trống truy xuất thực tế từ CSDL; có cơ chế dự phòng (fallback) chuyển giao tiếp cho nhân viên.  
* **Bảo vệ dữ liệu cá nhân:** Bảo mật số đo cơ thể, liên hệ và lịch sử giao dịch (cơ chế đồng thuận, tối thiểu hóa, phân quyền, giới hạn lưu trữ và xóa) tuân thủ Nghị định 13/2023/NĐ-CP và Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15.

# **4\. Danh sách nhóm chức năng Must (Đóng băng Vòng 1\)**

| STT | Nhóm chức năng | Mô tả phạm vi thực hiện |
| :---- | :---- | :---- |
| **01** | Xác thực & Phân quyền | Quản lý thông tin tài khoản, đăng nhập, bảo mật và phân quyền theo 4 vai trò. |
| **02** | Quản lý kho sản phẩm | Quản lý danh mục, mã mẫu (SKU), mã cá thể (serial) và phụ kiện đính kèm. |
| **03** | Tra cứu & Kiểm tra lịch | Lọc nâng cao, kiểm tra lịch khả dụng theo dải ngày (tính gồm thời gian đệm giặt là). |
| **04** | Đặt thuê & Đặt cọc | Giữ chỗ tạm thời có thời hạn, xác nhận đơn thuê, ghi nhận thanh toán đặt cọc. |
| **05** | Bàn giao & Quyết toán | Nghiệm thu bàn giao, ghi nhận hiện trạng trả đồ, tính phí trễ/hư hại và hoàn cọc. |
| **06** | Giặt là & Bảo dưỡng | Điều phối quy trình giặt hấp, làm sạch và thiết lập khóa bảo trì cá thể trang phục. |
| **07** | Tích hợp AI Chatbot | Hỗ trợ tư vấn phối đồ, tra cứu đồ trống, quản trị tri thức (Admin) và chuyển tiếp CSKH. |
| **08** | Báo cáo & Nhật ký | Thống kê doanh thu, tỷ lệ khai thác đơn và lưu vết nhật ký thao tác hệ thống (Audit log). |

**Ghi chú đóng băng phạm vi:** Mọi ý tưởng hoặc yêu cầu chức năng phát sinh sau thời điểm phê duyệt sẽ được tiếp nhận vào danh sách chờ (Backlog) của Vòng 2, tuyệt đối không bổ sung vào phạm vi Vòng 1\.