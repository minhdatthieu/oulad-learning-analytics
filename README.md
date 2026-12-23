# Gói Sản Phẩm Nộp Bài — Đề Tài 4: Phân Tích Dữ Liệu Học Tập Trực Tuyến OULAD

**Nhóm thực hiện (4 thành viên):** Minh Đạt • Đức Duy • Khắc Đạt • Kỳ Anh
**Điểm nâng cấp nổi bật:** Thay thế hoàn toàn Slide thuyết trình bằng **Video 3D mô tả Full HD 1080p** (có thuyết minh tiếng Việt, phụ đề, nhạc nền) kèm **Trình xem 3D tương tác trực tiếp** trên trình duyệt.

---

**Chạy trên Google Colab:** Tải lên tệp `.ipynb` và chọn **Runtime → Run all**. KaggleHub tự tải [OULAD phiên bản 1](https://www.kaggle.com/datasets/mexwell/open-university-learning-analytics/versions/1) qua Internet. Tải kết quả từ thư mục `NopBai_DeTai4_OULAD` trong mục **Files** trước khi kết thúc phiên chạy nếu cần lưu lại.

## Danh mục đầy đủ sản phẩm bàn giao

| Tệp / Thư mục | Người phụ trách chính | Mô tả chi tiết |
| :--- | :--- | :--- |
| `DeTai4_OULAD_PhanTich_Colab.ipynb` | Cả nhóm *(Kỳ Anh kiểm thử)* | Google Colab Notebook hoàn chỉnh từ Bước 1 đến Bước 10, đã chạy sạch (`Restart and run all`) 0 lỗi, 28 ô (14 Code + 14 Markdown), đạt 10/10 yêu cầu kỹ thuật. |
| `master_df.csv` | Minh Đạt *(Đức Duy đối chiếu)* | Bảng dữ liệu chuẩn sau khi hợp nhất 6 bảng OULAD (32.593 dòng × 30 cột). Giai đoạn 2 thêm 4 cột trong bộ nhớ. |
| `BaoCao_DeTai4_OULAD.pdf` | Minh Đạt | Báo cáo học thuật 9 trang chuẩn nộp bài (Trang bìa, Phần 1–5, bảng đối chiếu số liệu, 6 biểu đồ 300 DPI, 5 nhận xét & tài liệu tham khảo). |
| `Video3D_MoTa_DeTai4_OULAD.mp4` | Khắc Đạt *(chủ trì)* & Đức Duy *(kịch bản)* | **Video 3D mô tả Full HD 1080p** (5 phân cảnh 3D dựng trực tiếp từ dữ liệu OULAD thật: Pipeline 6 CSV → Thành phố 7 môn B vs J → Thiên hà 2.400 SV & Ma trận tương quan 3D → Tháp phân tầng nguy cơ & Random Forest AUC 0,953 → Tổng kết 3 tầng & 4 thành viên). |
| `Video3D_Interactive_Viewer.html` | Khắc Đạt | Trình xem 3D tương tác **chạy hoàn toàn offline** (mở trực tiếp bằng Chrome/Edge để kéo chuột xoay 3D, cuộn zoom và nhảy nhanh giữa 5 cảnh khi trả lời câu hỏi Q&A trên lớp). |
| `Video_Demo_ChayCode_DeTai4.mp4` | Kỳ Anh | Video demo Full HD 1080p minh họa quy trình chạy sạch mã nguồn Google Colab và kiểm tra 10/10 yêu cầu kỹ thuật kèm thuyết minh tiếng Việt. |
| `KichBan_ThuyetTrinh_Va_HoiDap.md` | Đức Duy & Kỳ Anh | Kịch bản phân cảnh Video 3D chi tiết và bảng phân công phần dẫn + trả lời Q&A cho cả 4 thành viên. |
| `Checklist_KiemThu_10YeuCau.md` | Kỳ Anh | Biên bản kiểm thử tự động Giai đoạn 3 xác minh 10/10 yêu cầu kỹ thuật. |
| `charts/` | Đức Duy, Khắc Đạt, Kỳ Anh | 6 biểu đồ độ phân giải 300 DPI (`bieudo_1` → `bieudo_6`). |
| `summary_data/` | Cả nhóm | 7 bảng CSV tổng hợp + `oulad_summary.json` dùng chung cho PDF & Video 3D. |
| `data_source/README_NguonDuLieu.md` | Kỳ Anh | Mô tả cấu trúc 6 bảng OULAD, nguồn tải chính thức & trích dẫn học thuật (Kuzilek et al., 2017). |

---

## Tóm tắt kết quả phân tích chính (OULAD — 32.593 sinh viên)
- **Tiền xử lý (GĐ1):** Tối ưu bảng `studentVle.csv` (10.655.280 dòng) xuống **142,3 MB RAM**, loại **787.170** dòng trùng lặp, xử lý 1.111 `imd_band`, 173 điểm trống và 11 hạn thi `Exam`, dùng mảng NumPy tính điểm trọng số (xử lý an toàn môn `GGG` có trọng số quá trình bằng 0).
- **Nhánh 1 — Điểm & Qua môn:** Tỷ lệ qua môn chung **47,20%**; học kỳ `J` (**49,40%**) vượt trội học kỳ `B` (**43,67%**) trên **toàn bộ 6 môn mở hai kỳ**. Cao nhất: `AAA` (**71,0%**), `GGG` (**59,8%**), `EEE` (**56,2%**); thấp nhất: `CCC` (**37,8%**) và `DDD` (**41,6%**).
- **Nhánh 2 — Tương tác VLE:** `log10(total_clicks + 1)` tương quan dương rất mạnh với điểm trung bình (`r = 0,775`, `p < 0,001`). Số ngày học `active_days` tương quan **`r = 0,626`** với qua môn (mạnh hơn tổng click thô `0,473`); nộp bài trễ tương quan âm với điểm (`r = -0,212`).
- **Nhánh 3 — Nguy cơ học kém & ML:** Nhóm **Nguy cơ cao** (`25,25%` SV) có tỷ lệ trượt/rút thực tế **98,31%**. Mô hình **Random Forest** đạt **ROC-AUC = 0,953**, **Accuracy = 88,80%** (vượt Logistic Regression AUC = **0,941**).
