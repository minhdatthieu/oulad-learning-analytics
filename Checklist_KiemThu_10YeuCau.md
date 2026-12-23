# Bảng Kiểm Thử (Checklist) 10 Yêu Cầu Kỹ Thuật — Giai Đoạn 3

**Người chủ trì rà soát:** Kỳ Anh *(kiểm tra chéo cùng Minh Đạt, Đức Duy, Khắc Đạt)*
**Tệp kiểm thử:** `DeTai4_OULAD_PhanTich_Colab.ipynb` (28 ô: 14 ô Code + 14 ô Markdown, sắp xếp đúng thứ tự từ Bước 1 đến Bước 10)
**Kết quả chạy thực tế (`Restart and run all`):** Chạy trọn vẹn từ đầu đến cuối trong ~38 giây, **0 lỗi (Errors: 0)**, không bị đè tên biến.

| STT | Yêu cầu kỹ thuật bắt buộc | Trạng thái | Bằng chứng xác minh trong `.ipynb` |
| :-: | :--- | :-: | :--- |
| 1 | Đọc đủ 6 tệp CSV (`courses`, `assessments`, `studentInfo`, `studentAssessment`, `studentVle`, `studentRegistration`) & ép kiểu nhẹ tối ưu RAM cho `studentVle.csv` | **ĐẠT** | `studentVle` (10.655.280 dòng) sau ép kiểu `category`/`int32`/`int16` chỉ chiếm **142,3 MB RAM** (giảm ~90% so với kiểu mặc định). |
| 2 | Khám phá dữ liệu bằng `head()`, `info()`, `describe()` và đếm giá trị khuyết từng bảng | **ĐẠT** | Bước 3 chạy đủ `head()`, `info()`, `describe()` và bảng tổng hợp kiểm đếm `NaN`, `'?'`, bản ghi trùng trên cả 6 bảng. |
| 3 | Làm sạch dữ liệu: `'?'` → `NaN`, `drop_duplicates()`, điền `'Unknown'` cho `imd_band`, xử lý `score` trống & điền hạn nộp `date` cho `Exam` | **ĐẠT** | Loại bỏ **787.170** dòng trùng ở `studentVle`; điền **1.111** giá trị `imd_band = 'Unknown'`; xử lý **173** bài trống `score`; điền đủ **11** hạn nộp `Exam` từ `courses`. |
| 4 | Có phép tính mảng/vector bằng **NumPy** | **ĐẠT** | Tính điểm trung bình trọng số `avg_score` bằng mảng NumPy (`scores_arr * weights_arr`, `np.where` xử lý trường hợp môn `GGG` tổng trọng số quá trình = 0) và phân vị `np.percentile`, `np.select`. |
| 5 | Hợp nhất dữ liệu bằng `merge()` tạo bảng chuẩn `master_df` và xuất `master_df.csv` | **ĐẠT** | `master_df.csv` gồm **32.593 dòng × 34 cột**, không còn `NaN` ở biến phân tích chính. |
| 6 | Dùng đủ 6 hàm Pandas trọng tâm: `apply()`, `groupby()`, `merge()`, `concat()`, `agg()`, `pivot_table()` | **ĐẠT** | Đều được sử dụng thực chất ở Giai đoạn 1 & Nhánh 1 (`classify_grade` bằng `apply`, bảng 7 môn bằng `groupby`/`agg`, ma trận kỳ `B` vs `J` bằng `pivot_table` và `concat`). |
| 7 | Phân tích tương quan giữa tương tác VLE (`total_clicks`, `active_days`), thời gian nộp bài với điểm số và kết quả cuối môn | **ĐẠT** | Kiểm định Pearson & Spearman có `p < 0.001`: `log10(clicks)` – điểm TB (`r = 0.775`), `active_days` – qua môn (`r = 0.626`), `avg_submit_offset` – điểm TB (`r = -0.212`). |
| 8 | Phân loại 3 nhóm nguy cơ học kém bằng `np.percentile` + nhân khẩu học & mô hình **Scikit-learn** dự đoán | **ĐẠT** | Nhóm **Nguy cơ cao** (25,25%) có tỷ lệ trượt/rút thực tế **98,31%**. Random Forest đạt **ROC-AUC = 0.953**, Accuracy = **88,80%** (vượt Logistic Regression AUC = **0.941**). |
| 9 | Có đủ **tối thiểu 5 biểu đồ** chất lượng cao (300 DPI) | **ĐẠT** | Xuất **6 biểu đồ** (vượt yêu cầu 5 biểu đồ) tại thư mục `charts/`: Biểu đồ 1 (Cột nhóm `B` vs `J`), Biểu đồ 2 (Boxplot điểm), Biểu đồ 3 (Scatter/Regplot VLE), Biểu đồ 4 (Heatmap tương quan), Biểu đồ 5 (Cột chồng 100% nguy cơ), Biểu đồ 6 (ROC & Feature Importance). |
| 10 | Có đủ **5 đoạn giải thích ý nghĩa kết quả** bằng ô Text (Markdown) & xuất dữ liệu chuẩn cho PDF/Video 3D | **ĐẠT** | 5 khối **Nhận xét 1 → 5** nằm ngay bên dưới từng biểu đồ với số liệu đồng bộ 100%, kèm bộ `summary_data/oulad_summary.json` và 7 tệp CSV tổng hợp. |
