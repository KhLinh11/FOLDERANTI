# BG10 — NHẬT KÝ SỬ DỤNG AI (PHỤ LỤC B) & BẢNG PHÂN CÔNG ĐÓNG GÓP 5 THÀNH VIÊN
**Dự án:** Vinamilk (`VNM-GT-DA-07`) | **Tổng hợp:** Thành viên 5 (Nguyễn Thị Khánh Linh) | **Ngày xuất:** 2026-12-15T23:49:39

## 1. Bảng Phân công & Đóng góp 5 Thành viên
| Thành viên | Vai trò chính | Sản phẩm bàn giao phụ trách | Tỷ lệ đóng góp |
|---|---|---|---:|
| **Thành viên 1 — Trang (Trưởng nhóm)** | Quản lý dự án, Nghiên cứu thị trường & Hồ sơ dữ liệu | BG1 (Kế hoạch Q1–Q8, định nghĩa KPI, thị trường sữa VN), BG2 (Profiling 9 tệp, ERD, từ điển, dữ liệu ngoài Mục 6.3), phối hợp BG9 | 20% |
| **Thành viên 2 — Hà (Kỹ sư Dữ liệu)** | Làm sạch 5 chiều, Entity Resolution & Data Mart | BG3 (Kiểm toán 5 chiều DQ, sửa giá ×10 & giây/phút, gộp 617 mã CH liên NPP + độ nhạy 50m/100m/200m, outlet_week_panel & Gate 0) | 20% |
| **Thành viên 3 — Bắc (Kinh tế lượng & Phân nhóm)** | Đánh giá nhân quả & Tối ưu tuyến | BG4 (PSM SMD=0,0459 + DiD + Event Study + Placebo 01/07/2024 cho TP02 & TP01; K-Means/GMM Bootstrap ARI=0,992; đường cong thăm & mô phỏng 86 NV) | 20% |
| **Thành viên 4 — Vân Anh (Chẩn đoán & BI)** | Chẩn đoán Q1–Q8 & Dashboard điều hành | BG5 (Báo cáo Q1–Q8, phán quyết 7 nhận định Mục 3, chứng minh NPP07 R²=80,9%, nhật ký Near-misses), BG6 (Dashboard 3 trang + đối soát 7/7 KPI = 0 lệch) | 20% |
| **Thành viên 5 — Nguyễn Thị Khánh Linh (AI, Quy trình & Chiến lược)** | AI Agent 3 lớp, Sơ đồ vận hành & Đề xuất lãnh đạo | BG7 (AI Agent + 30 câu test 2 vòng + kịch bản demo), BG8 (4 sơ đồ Flowchart/Swimlane + 2 kịch bản thật), BG9 (Báo cáo Minto + 5 đề xuất + Slide + 8 Q&A), BG10 (Nhật ký AI & Đóng gói) | 20% |

## 2. Nhật ký Sử dụng AI Chung Toàn Nhóm (Mẫu Phụ lục B)
| Ngày | Thành viên | Công cụ | Mục đích | Prompt chính (tóm tắt) | Kết quả | Đã kiểm chứng & chỉnh sửa gì |
|---|---|---|---|---|---|---|
| 2026-12-15 | TV1 (Trang) | Google Antigravity (Gemini) + DuckDB | Phản biện kế hoạch Q1–Q8 & sinh script hồ sơ hóa 9 tệp CSV (3,84 triệu dòng) | Tìm lỗ hổng phương pháp luận trong kế hoạch Q1–Q8 và viết truy vấn DuckDB đếm dòng/null/FK không tràn RAM. | Phát hiện sớm nhiễu Tết 2025 (29/01) và hoàn thiện hồ sơ hóa 3.836.789 dòng. | Đối chiếu tổng dòng từng tệp khớp 100% mô tả đề bài; kiểm tra thủ công nguồn GSO & BCTC Vinamilk 2024. |
| 2026-12-15 | TV2 (Hà) | Google Antigravity + Python (DuckDB, BallTree, RapidFuzz) | Viết pipeline làm sạch 5 chiều & Entity Resolution 50m/100m/200m | Kiểm tra phân vị duration_min > 60 và xây thuật toán Haversine + RapidFuzz gộp CH liên NPP kèm đối soát Gate 0. | Phát hiện 3.155 dòng ghi bằng giây (trung vị 600s), 4.435 giá ×10, gộp 617 mã trùng; Gate 0 sai lệch doanh thu = 0. | Tự chạy lại truy vấn đối chiếu tổng doanh thu `order_lines_clean` vs `outlet_week_panel` (sai lệch 0 VNĐ) và 0 khóa ngoại mồ côi. |
| 2026-12-15 | TV3 (Bắc) | Google Antigravity + Scikit-learn / SciPy | Triển khai PSM+DiD phân tầng, Placebo 01/07/2024, Bootstrap Clustering & mô phỏng 86 NVBH | Ghép cặp PSM 1:1 đạt |SMD| < 0,1 mọi biến, kiểm định Placebo trên 2024 và ước lượng đường cong bỏ thăm theo Fixed Effects. | Đạt max |SMD| = 0,0459, Placebo p = 0,2639, Bootstrap ARI = 0,9918. | Tự kiểm tra cân bằng từng covariate, chạy đối chứng không ghép vs có ghép, tách riêng chiết khấu TP01 để không tính trùng. |
| 2026-12-15 | TV4 (Vân Anh) | Google Antigravity + FastAPI / Chart.js | Kiểm định thống kê Q1–Q8, chẩn đoán NPP07 & dựng Dashboard 3 trang đọc trực tiếp Parquet | Kiểm tra tương quan tuyến km/ngày vs số CH phụ trách với tỷ lệ đạt, hồi quy sữa chua NPP07 và đối soát 7 KPI. | Bắt lỗi giả định sai về km/ngày (p=0,735 -> số CH r=-0,718 p<0,00001) và chứng minh NPP07 R²=80,9%. | Kiểm chứng trực tiếp 7/7 KPI giữa truy vấn SQL Dashboard BG6 và báo cáo BG5 đạt sai lệch tuyệt đối = 0. |
| 2026-12-15 | TV5 (Khánh Linh) | Google Antigravity + Gemini API (`gemini-3.5-flash-lite`) + DuckDB | Xây dựng AI Agent 3 lớp chống bịa số, bộ test 30 câu 2 vòng, 4 sơ đồ Mermaid & báo cáo Minto | Tách bạch hoàn toàn DuckDB execution với Gemini diễn giải, thêm Guardrail Mục 10 và chạy tự động 30 câu kiểm thử. | Vòng 2 đạt 25/25 câu số liệu/so sánh/đề xuất, 5/5 câu bẫy từ chối chuẩn, 0 câu bịa số. | Chạy trực tiếp từng câu hỏi đối chiếu SQL/JSON Trace với BG5; bảo đảm không gửi dữ liệu thô hay PII lên API. |

## 3. Cam kết Tuân thủ Đạo đức Dữ liệu & Bảo mật (Mục 10)
- Không lưu hay in lộ `GEMINI_API_KEY` vào mã nguồn, nhật ký, giao diện web hay kho lưu trữ Git (`.env` đã nằm trong `.gitignore`).
- Đã loại bỏ toàn bộ `outlet_name`, `address` khỏi các tệp Parquet phân tích và bảng công bố; ẩn danh 100% cửa hàng và 86 NVBH.
- Không sử dụng bất kỳ chỉ số viếng thăm nào để đánh giá hay kỷ luật cá nhân nhân viên.
- Không gửi dữ liệu giao dịch thô lên dịch vụ công cộng; Gemini API chỉ nhận bản tóm tắt JSON đã tổng hợp từ DuckDB.