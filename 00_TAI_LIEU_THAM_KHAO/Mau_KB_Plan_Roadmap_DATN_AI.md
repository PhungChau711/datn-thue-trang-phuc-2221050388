# MẪU TÀI LIỆU KHUNG: KNOWLEDGE BASE (KB) – PLAN – ROADMAP ĐỒ ÁN TỐT NGHIỆP (ĐATN) VỚI AI

> **Hướng dẫn sử dụng:** Sinh viên sao chép cấu trúc này và thay thế các nội dung trong dấu `[...]` theo đúng đề cương của mình. Thực hiện tuần tự từng phần từ Phần 1 đến Phần 4, **tuyệt đối không nhảy bước**.

---

## THÔNG TIN CHUNG ĐỀ TÀI
* **Tên đề tài:** `[Nhập tên đề tài theo quyết định giao đề tài]`
* **Nhóm hướng đề tài:** `[Chọn 1: App Full-stack / Business Analysis (BA) / Kiểm thử phần mềm (Test) / Nghiên cứu chuyên sâu]`
* **Sinh viên thực hiện:** `[Họ và tên - Mã SV]`
* **Giảng viên hướng dẫn (GVHD):** `[Họ và tên GVHD]`
* **Mục tiêu thời gian tổng thể:** `[Ví dụ: 15 ngày - Từ con số 0 đến hoàn thiện Vòng 1 & Vòng 2]`

---

## PHẦN 1: KNOWLEDGE BASE (KB) – XÂY DỰNG KIẾN THỨC NỀN TẢNG (TUẦN 1)

### 1.1. Prompt mẫu gửi AI để mở rộng KB từ đề cương
```text
Tôi là sinh viên CNTT đang làm Đồ án tốt nghiệp với đề tài: "[Tên đề tài]".
Đề cương của tôi gồm các nội dung chính sau: "[Dán tóm tắt đề cương]".
Đề tài này thuộc nhóm: [App Full-stack / BA / Test / Nghiên cứu].
Hãy liệt kê cho tôi danh sách các kiến thức nền tảng cốt lõi bắt buộc phải nắm vững trước khi bắt tay vào làm, chia theo từng mảng (Công nghệ, Nghiệp vụ, Quy trình, Công cụ). Giải thích ngắn gọn vai trò của từng kiến thức trong đồ án này.
```

### 1.2. Tổng hợp Kiến thức nền tảng (Lưu lại để học và làm ngữ cảnh cho AI)
* **Mảng 1 – Kiến thức nghiệp vụ & Bài toán:**
  * `[Khái niệm nghiệp vụ 1: Ví dụ quy trình quản lý, đối tượng sử dụng...]`
  * `[Khái niệm nghiệp vụ 2: Các quy tắc nghiệp vụ cốt lõi...]`
* **Mảng 2 – Kiến thức phân tích & thiết kế hệ thống:**
  * `[Ví dụ: Đặc tả yêu cầu (SRS), biểu đồ UML (Use Case, Sequence, Activity), thiết kế CSDL chuẩn 3NF...]`
* **Mảng 3 – Kiến thức công nghệ & Công cụ triển khai:**
  * **Frontend / Giao diện:** `[Ví dụ: ReactJS / HTML-CSS-JS / Wireframe Figma...]`
  * **Backend / Xử lý logic:** `[Ví dụ: Node.js / Java Spring Boot / Python FastAPI...]`
  * **Cơ sở dữ liệu (Database):** `[Ví dụ: PostgreSQL / MySQL / MongoDB...]`
  * **Công cụ kiểm thử & Quản lý mã nguồn:** `[Ví dụ: Git/GitHub, Postman, Selenium, JUnit...]`
* **Mảng 4 – Kiến thức đặc thù theo hướng đề tài:**
  * `[Nếu là BA: Các kỹ thuật khơi gợi yêu cầu, viết User Story, ma trận RTM...]`
  * `[Nếu là Test: Các mức kiểm thử, kỹ thuật thiết kế Test Case, viết script Automation Test...]`
  * `[Nếu là Nghiên cứu/AI: Kiến trúc mô hình, thuật toán, bộ dữ liệu, độ đo đánh giá...]`

### 1.3. Nhật ký tự kiểm tra mức độ hiểu bài (Chống phụ thuộc AI)
* [ ] Đã giải thích được bằng lời của mình bài toán thực tế và mục tiêu của đề tài.
* [ ] Đã nắm được luồng dữ liệu đi từ giao diện -> xử lý -> cơ sở dữ liệu.
* [ ] Đã lưu toàn bộ KB này thành file chuẩn để làm ngữ cảnh đầu vào (Context) cho các bước sau.

---

## PHẦN 2: KẾ HOẠCH TRIỂN KHAI (MASTER PLAN)

### 2.1. Prompt mẫu gửi AI để lập Kế hoạch & Tiêu chí đánh giá
```text
Dựa trên file Knowledge Base (KB) và đề cương đề tài "[Tên đề tài]" ở trên, hãy lập cho tôi một bản Kế hoạch triển khai chi tiết chia thành các Pha (Phase).
Với mỗi Pha, hãy xác định rõ:
1. Mục tiêu đầu ra (Deliverables).
2. Cách thức kiểm thử / kiểm chứng kết quả (Test ở đâu, dùng công cụ gì).
3. Tiêu chí đo lường mức độ đạt (Definition of Done - DoD) để đóng pha và chuyển sang pha mới.
4. Ước tính nguồn lực (số giờ/ngày thực hiện).
Lưu ý: Chỉ tập trung vào các chức năng cốt lõi để đạt mức 5-6 điểm trước (Vòng 1).
```

### 2.2. Bảng phân chia các Pha (Vòng 1 – Mức đạt 5–6 điểm)

| Pha | Nội dung chính | Sản phẩm đầu ra (Deliverables) | Cách kiểm thử (Test) | Tiêu chí đóng pha (DoD) | Thời gian dự kiến |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Pha 1** | Khảo sát, Phân tích & Thiết kế | Tài liệu SRS, Sơ đồ Use Case, ERD, Thiết kế CSDL, Wireframe cơ bản | Kiểm tra chéo tính nhất quán giữa Use Case – ERD – Wireframe | Đủ các luồng chính (CRUD), CSDL chuẩn hóa, **được GVHD duyệt** | `[Ví dụ: 3 ngày]` |
| **Pha 2** | Dựng khung dự án & Core Backend/Database | Khởi tạo Repo Git, tạo bảng CSDL, viết các API cốt lõi | Test từng API bằng Postman / Unit Test | API trả về đúng HTTP Status và dữ liệu chuẩn theo thiết kế | `[Ví dụ: 3 ngày]` |
| **Pha 3** | Xây dựng Frontend & Tích hợp luồng chính | Giao diện các màn hình chính, kết nối API thành công | Chạy thử nghiệm luồng đầu-cuối (End-to-End) trên trình duyệt | Người dùng thao tác được trọn vẹn các chức năng cốt lõi không lỗi sập (crash) | `[Ví dụ: 4 ngày]` |
| **Pha 4** | Kiểm thử tổng thể & Viết báo cáo Vòng 1 | Bộ Test Case, Log kết quả chạy thử, Bản nháp báo cáo ĐATN Vòng 1 | Chạy toàn bộ Test Case, rà soát lỗi chính tả/định dạng báo cáo | Vượt qua 100% Test Case luồng chính; sẵn sàng demo mức 5–6 điểm | `[Ví dụ: 2 ngày]` |

### 2.3. Quy tắc "Đóng băng phạm vi" (Chống lan man)
* **Nguyên tắc vàng:** Khi đã chốt bảng kế hoạch trên, **KHÔNG** tự ý thêm tính năng mới, không đổi công nghệ, không sửa cấu trúc giữa chừng.
* Mọi ý tưởng nảy sinh trong lúc làm đều ghi vào mục **"Danh sách chờ Vòng 2"** bên dưới.

---

## PHẦN 3: BẢN ĐỒ LỘ TRÌNH CHI TIẾT (ROADMAP VÒNG 1)

### 3.1. Lộ trình thực hiện theo ngày (Mẫu tham khảo 12 ngày cho Vòng 1)
* **Ngày 1 – Ngày 3 (Pha 1 – Thiết kế & Chốt khung):**
  * Ngày 1: Xác định tác nhân (Actors), danh sách chức năng cốt lõi, vẽ sơ đồ Use Case tổng quát và phân rã.
  * Ngày 2: Thiết kế cơ sở dữ liệu (ERD, lược đồ quan hệ, từ điển dữ liệu) và vẽ Sequence Diagram cho 3–5 luồng quan trọng nhất.
  * Ngày 3: Phác thảo Wireframe giao diện; tổng hợp gửi GVHD xin ý kiến chốt khung Vòng 1.
* **Ngày 4 – Ngày 6 (Pha 2 – CSDL & Xử lý nghiệp vụ):**
  * Ngày 4: Dựng môi trường lập trình, khởi tạo Git, tạo script khởi tạo CSDL và dữ liệu mẫu (Seed data).
  * Ngày 5: Xây dựng chức năng Xác thực/Phân quyền và các API quản lý danh mục cơ bản.
  * Ngày 6: Xây dựng API xử lý nghiệp vụ chính của đề tài; dùng Postman test toàn bộ API.
* **Ngày 7 – Ngày 10 (Pha 3 – Giao diện & Tích hợp):**
  * Ngày 7: Dựng khung giao diện (Layout, Menu, Trang đăng nhập, Trang chủ).
  * Ngày 8: Code giao diện và ghép API cho nhóm chức năng quản lý (CRUD).
  * Ngày 9: Code giao diện và ghép API cho luồng nghiệp vụ chính.
  * Ngày 10: Xử lý thông báo lỗi (Validation), tinh chỉnh hiển thị để chạy mượt trên máy cá nhân.
* **Ngày 11 – Ngày 12 (Pha 4 – Kiểm thử & Đóng gói Vòng 1):**
  * Ngày 11: Lập bảng Test Case, tự đóng vai người dùng chạy kiểm thử toàn bộ hệ thống và sửa các lỗi phát sinh.
  * Ngày 12: Hoàn thiện bản nháp báo cáo Vòng 1, chụp ảnh minh chứng màn hình, **báo cáo tiến độ Vòng 1 với GVHD**.

---

## PHẦN 4: KẾ HOẠCH NÂNG CẤP VÒNG 2 (TỐI ƯU ĐIỂM SỐ LÊN 8–9+ ĐIỂM)

> **Điều kiện kích hoạt:** Chỉ bắt đầu Phần 4 sau khi Vòng 1 đã chạy ổn định, không còn lỗi nghiêm trọng và đạt ngưỡng an toàn 5–6 điểm.

### 4.1. Prompt mẫu gửi AI để phân tích nâng điểm
```text
Tôi đã hoàn thành Vòng 1 của đồ án "[Tên đề tài]" với các chức năng cốt lõi sau: "[Liệt kê những gì đã làm được ở Vòng 1]".
Dựa trên tiêu chí chấm điểm Đồ án tốt nghiệp ngành CNTT, hãy phân tích các điểm còn thiếu sót của phiên bản hiện tại và đề xuất các hạng mục nâng cấp khả thi nhất (chia theo mức độ ưu tiên: Dễ làm - Hiệu quả cao) để nâng điểm đồ án lên mức 8-9 điểm. Kèm theo kế hoạch triển khai và kiểm thử cho từng hạng mục.
```

### 4.2. Danh sách hạng mục nâng cấp chọn lọc (Backlog Vòng 2)
* **Hạng mục 1 (Nâng cao chất lượng kỹ thuật / Nghiệp vụ):**
  * `[Ví dụ: Bổ sung thống kê/báo cáo trực quan, tối ưu truy vấn CSDL, bổ sung xử lý ngoại lệ chặt chẽ...]`
* **Hạng mục 2 (Nâng cao chất lượng kiểm thử & Bảo chứng):**
  * `[Ví dụ: Viết thêm Automation Test bằng Selenium/Playwright cho các luồng chính, xuất báo cáo kết quả test...]`
* **Hạng mục 3 (Hoàn thiện Báo cáo & Kịch bản bảo vệ):**
  * `[Ví dụ: Bổ sung bảng đối chiếu yêu cầu (RTM), biểu đồ so sánh kết quả, chuẩn bị slide và bộ câu hỏi phản biện dự kiến...]`

### 4.3. Lộ trình thực hiện Vòng 2 (Dự kiến 3–5 ngày)
* **Ngày 13 – Ngày 14:** Triển khai các hạng mục nâng cấp đã chọn và kiểm thử hồi quy (đảm bảo không làm hỏng tính năng của Vòng 1).
* **Ngày 15:** Hoàn thiện toàn bộ quyển báo cáo, định dạng chuẩn theo quy định của Khoa/Trường, chốt bản nộp cuối cùng với GVHD.

---

## PHỤ LỤC: NHẬT KÝ SỬ DỤNG AI & TRAO ĐỔI VỚI GVHD (BẮT BUỘC GHI CHÉP)

### A. Lịch sử các Prompt quan trọng đã dùng (Dùng để giải trình khi bảo vệ)
1. **Ngày `[dd/mm]` – Mục đích `[Tạo KB / Thiết kế CSDL / Debug...]`:**
   * *Tóm tắt câu lệnh:* `[Ghi ngắn gọn nội dung đã hỏi AI]`
   * *Kết quả & Cách kiểm chứng:* `[Đã sửa lại chỗ nào của AI cho đúng thực tế đề tài]`

### B. Nhật ký làm việc với Giảng viên hướng dẫn (GVHD)
* **Lần 1 (Ngày `[dd/mm]`):** Trình bày KB và Kế hoạch Pha 1 -> *Góp ý của GVHD:* `[...]`
* **Lần 2 (Ngày `[dd/mm]`):** Báo cáo sản phẩm chạy được Vòng 1 -> *Góp ý của GVHD:* `[...]`
* **Lần 3 (Ngày `[dd/mm]`):** Duyệt bản nâng cấp Vòng 2 & Báo cáo hoàn chỉnh -> *Góp ý của GVHD:* `[...]`
