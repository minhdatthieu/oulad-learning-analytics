# Bộ Dữ Liệu & Nguồn Dữ Liệu — Đề Tài 4 (OULAD)

## 1. Thông tin chung về bộ dữ liệu
- **Tên bộ dữ liệu:** Open University Learning Analytics Dataset (OULAD)
- **Nguồn chính thức:** The Open University (Vương quốc Anh) — Knowledge Media Institute (KMi)
- **Trang chủ tải dữ liệu:** https://analyse.kmi.open.ac.uk/open_dataset
- **Bài báo khoa học gốc (Citation):**
  > Kuzilek, J., Hlosta, M., & Zdrahal, Z. (2017). *Open University Learning Analytics dataset*. Scientific Data, 4, 170171. https://doi.org/10.1038/sdata.2017.171
- **Giấy phép sử dụng:** Creative Commons Attribution 4.0 International (CC BY 4.0)
- **Quy mô:** Dữ liệu học tập của **32.593 lượt đăng ký sinh viên** qua **7 môn học** (`AAA`, `BBB`, `CCC`, `DDD`, `EEE`, `FFF`, `GGG`), **22 đợt mở lớp** trong hai năm 2013–2014 (kỳ tháng 2 `B` và kỳ tháng 10 `J`), cùng hơn **10,65 triệu bản ghi tương tác** trên hệ thống học trực tuyến (VLE).

---

## 2. Danh mục các tệp CSV sử dụng trong Đề tài 4

| STT | Tệp dữ liệu | Vai trò trong phân tích | Khóa liên kết chính |
| :-: | :--- | :--- | :--- |
| 1 | `courses.csv` | Danh sách 7 môn học, 22 đợt mở lớp và độ dài khóa học (`module_presentation_length`) | `code_module`, `code_presentation` |
| 2 | `assessments.csv` | Thông tin các bài đánh giá (`TMA`, `CMA`, `Exam`), hạn nộp (`date`) và trọng số (`weight`) | `id_assessment`, `code_module`, `code_presentation` |
| 3 | `studentInfo.csv` | Thông tin nhân khẩu học (`gender`, `region`, `highest_education`, `imd_band`, `age_band`, `disability`), số lần học lại (`num_of_prev_attempts`) và kết quả cuối môn (`final_result`) | `code_module`, `code_presentation`, `id_student` |
| 4 | `studentAssessment.csv` | Kết quả nộp bài (`date_submitted`, `is_banked`, `score`) của sinh viên cho từng bài đánh giá | `id_assessment`, `id_student` |
| 5 | `studentRegistration.csv` | Ngày đăng ký (`date_registration`) và ngày rút môn (`date_unregistration`) so với ngày khai giảng | `code_module`, `code_presentation`, `id_student` |
| 6 | `studentVle.csv` | Nhật ký tương tác hệ thống học trực tuyến VLE (`date`, `sum_click`, `id_site`) — hơn 10,65 triệu dòng | `code_module`, `code_presentation`, `id_student`, `id_site` |
| 7 | `vle.csv` *(tham chiếu bổ sung)* | Danh mục học liệu và loại hoạt động trên VLE (`activity_type`, `week_from`, `week_to`) | `id_site`, `code_module`, `code_presentation` |

---

## 3. Dữ liệu sau tiền xử lý
- **`master_df.csv`**: Giai đoạn 1 xuất 32.593 dòng × 30 cột, mỗi dòng ứng với một lượt đăng ký `(code_module, code_presentation, id_student)`. Các nhánh phân tích bổ sung 4 cột trong bộ nhớ ở Giai đoạn 2.
- **Nguồn tải trong Notebook:** KaggleHub tự tải [Open University Learning Analytics, phiên bản 1](https://www.kaggle.com/datasets/mexwell/open-university-learning-analytics/versions/1). Mở `.ipynb` trên Colab và chọn **Runtime → Run all** khi có Internet. Sáu bảng đầu tiên ở Mục 2 được đọc trực tiếp từ thư mục KaggleHub trả về.
