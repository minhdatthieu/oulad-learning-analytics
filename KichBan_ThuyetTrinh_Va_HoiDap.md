# Kịch Bản Phân Cảnh Video 3D Mô Tả & Phân Công Thuyết Trình – Hỏi Đáp

**Biên soạn kịch bản & thuyết minh:** Đức Duy *(phối hợp Khắc Đạt dựng 3D và Kỳ Anh điều phối phần trình bày)*
**Sản phẩm áp dụng:** `Video3D_MoTa_DeTai4_OULAD.mp4` *(Full HD 1080p, thay thế Slide thuyết trình)* + `Video3D_Interactive_Viewer.html` *(trình xem 3D tương tác trực tiếp khi trả lời câu hỏi)*

---

## Phần A: Kịch bản Phân cảnh Video 3D (5 Cảnh — ~2 phút 20 giây)

### Cảnh 1: Giới thiệu Đề tài 4 & Pipeline Dữ liệu 3D *(Giai đoạn 1 — Minh Đạt)*
- **Hình ảnh 3D:** 6 khối bảng dữ liệu phát sáng (`courses`, `assessments`, `studentInfo`, `studentAssessment`, `studentVle — 10,65M dòng`, `studentRegistration`) xếp vòng cung, truyền luồng hạt dữ liệu phát sáng xuyên qua 2 vòng xử lý **Làm sạch dữ liệu** và **Hợp nhất NumPy Vector** hội tụ thành khối lập phương pha lê **`master_df` (32.593 sinh viên × 34 cột)**.
- **Thông điệp số liệu nổi bật:** 6 bảng CSV • 10,65 triệu dòng VLE (tối ưu còn 142,3 MB RAM) • Loại 787.170 dòng trùng • 32.593 hồ sơ chuẩn hóa.
- **Lời thuyết minh:** Giới thiệu bài toán phân tích dữ liệu học tập trực tuyến OULAD (Đại học Mở Vương quốc Anh) và cách nhóm chuẩn hóa 6 bảng dữ liệu lớn thành bảng chuẩn `master_df` bằng Pandas và phép toán vector NumPy.

### Cảnh 2: Thành phố Biểu đồ 3D — Điểm số & Tỷ lệ qua môn *(Nhánh 1 — Đức Duy)*
- **Hình ảnh 3D:** Camera bay vòng quanh 7 cặp cột pha lê phát sáng đại diện cho 7 môn học (`AAA` đến `GGG`), so sánh trực quan **Học kỳ B (xanh ngọc)** và **Học kỳ J (xanh dương/hổ phách)** cùng mặt phẳng ngưỡng trung bình hệ thống **47,2%**.
- **Thông điệp số liệu nổi bật:** Qua môn chung 47,20% • Kỳ J (49,40%) > Kỳ B (43,67%) trên cả 6 môn mở hai kỳ • Cao nhất `AAA` (71,0%), thấp nhất `CCC` (37,8%) và `DDD` (41,6%).
- **Lời thuyết minh:** Chỉ ra sự chênh lệch rõ rệt giữa các môn khối xã hội/nhập môn (`AAA`, `GGG`, `EEE`) với các môn STEM khó (`CCC`, `DDD`) và tác động tích cực của học kỳ khai giảng tháng 10 (`J`).

### Cảnh 3: Thiên hà Tương tác VLE & Ma trận Tương quan 3D *(Nhánh 2 — Khắc Đạt)*
- **Hình ảnh 3D:**
  - *Phần 3A:* Đám mây điểm 3D gồm **2.400 sinh viên OULAD thực tế** trong không gian `(Số ngày học VLE × Điểm TB × log10 Click)`, tô màu theo 4 kết quả (`Distinction`, `Pass`, `Fail`, `Withdrawn`) xuyên qua dải đường hồi quy phát sáng.
  - *Phần 3B:* Bàn cờ ma trận tương quan 3D (6×6 khối lập phương nâng hạ theo độ lớn `r`), làm nổi bật mối liên hệ giữa `active_days`, `total_clicks`, `early_clicks`, `submit_offset` với điểm số và qua môn.
- **Thông điệp số liệu nổi bật:** `r(log10 clicks, điểm) = 0,775` • `r(active_days, qua môn) = 0,626` • Distinction học TB 110 ngày (2.574 click) gấp ~7 lần Withdrawn (16,3 ngày).
- **Lời thuyết minh:** Nhấn mạnh tính đều đặn (số ngày học tích cực) quyết định khả năng qua môn mạnh hơn tổng lượt click rời rạc, và nộp bài trễ hạn tương quan nghịch với điểm số (`r = -0,212`).

### Cảnh 4: Tháp Phân tầng Nguy cơ & Mô hình Cảnh báo sớm ML 3D *(Nhánh 3 — Kỳ Anh)*
- **Hình ảnh 3D:** 7 trụ tháp xếp chồng 100% chia 3 tầng phát sáng (**An toàn** — xanh lá, **Cần theo dõi** — hổ phách, **Nguy cơ cao** — đỏ cảnh báo) kết hợp cụm trụ **Feature Importance 3D** của mô hình Random Forest đạt **ROC-AUC = 0,953**.
- **Thông điệp số liệu nổi bật:** Nhóm Nguy cơ cao (25,25% SV) có tỷ lệ trượt/rút thực tế **98,31%** • Random Forest **AUC = 0,953 / Accuracy = 88,8%** • Top 3 tín hiệu: `active_days` (35,7%), `total_clicks` (24,0%), `submit_offset` (14,0%).
- **Lời thuyết minh:** Minh chứng khả năng nhận diện sớm sinh viên nguy cơ kém và nêu 3 tầng hành động can thiệp (mốc ngày 30, bài tập đầu khóa, nhóm nền tảng học vấn thấp & học lại).

### Cảnh 5: Tổng kết Đề tài 4 & Giới thiệu 4 Thành viên *(Giai đoạn 4)*
- **Hình ảnh 3D:** Toàn cảnh 3D kết hợp 4 khối KPI tổng kết và thẻ giới thiệu đóng góp của 4 thành viên **Minh Đạt — Đức Duy — Khắc Đạt — Kỳ Anh**.
- **Lời thuyết minh:** Tóm tắt giá trị ứng dụng thực tiễn của hệ thống cảnh báo sớm học tập và lời cảm ơn giảng viên, các bạn lắng nghe.

---

## Phần B: Phân chia Phần dẫn & Trả lời Hỏi đáp (Q&A) cho 4 Thành viên *(Kỳ Anh điều phối)*

Khi trình bày trên lớp: nhóm bật **Video 3D mô tả (`Video3D_MoTa_DeTai4_OULAD.mp4`)** thay thế slide truyền thống, sau đó mở sẵn **Google Colab (`.ipynb`)** + **Trình xem 3D tương tác (`Video3D_Interactive_Viewer.html`)** để trực tiếp xoay/zoom minh họa khi giảng viên đặt câu hỏi.

| Thành viên | Vai trò trong buổi trình bày | Nhóm câu hỏi Q&A phụ trách trả lời |
| :--- | :--- | :--- |
| **Minh Đạt** | Dẫn nhập 30 giây trước khi chiếu Video 3D (bối cảnh OULAD & mục tiêu Đề tài 4); trình bày cấu trúc Báo cáo PDF. | Cách xử lý 10,65 triệu dòng `studentVle.csv` chống tràn RAM (142,3 MB), lý do loại 787.170 dòng trùng, cách điền hạn `Exam` và xử lý trường hợp môn `GGG` có `weight = 0`. |
| **Đức Duy** | Phân tích nhanh sau Cảnh 2 (nếu giảng viên dừng video hỏi sâu) & giới thiệu mạch kịch bản trình bày. | Vì sao tỷ lệ qua môn kỳ `J` cao hơn kỳ `B` ở cả 6 môn mở hai kỳ; ý nghĩa khoảng tứ phân vị Boxplot và sự khác biệt giữa điểm TB toàn bộ (55,55) với nhóm có nộp bài (70,06). |
| **Khắc Đạt** | Điều khiển trình xem **3D tương tác (`Video3D_Interactive_Viewer.html`)** xoay/zoom các khối dữ liệu 3D trực tiếp khi giảng viên hỏi. | Ý nghĩa tương quan `active_days` (`r = 0,626`) mạnh hơn `total_clicks` (`r = 0,473`); vì sao dùng thang `log10(total_clicks + 1)` (`r = 0,775`); kỹ thuật dựng Video 3D từ dữ liệu thật. |
| **Kỳ Anh** | Chiếu đoạn **Video demo chạy code Colab** (`Video_Demo_ChayCode_DeTai4.mp4`) hoặc chạy trực tiếp ô kiểm thử Bước 10; chốt phần kết luận. | Cơ chế chọn ngưỡng phân vị `np.percentile` (Q25/Q50), cách đánh giá tránh rò rỉ dữ liệu & so sánh Logistic Regression (AUC 0,941) vs Random Forest (AUC 0,953), lộ trình triển khai cảnh báo sớm mốc 30 ngày đầu. |
