# BG3 — BÁO CÁO CHẤT LƯỢNG DỮ LIỆU, QUY TẮC LÀM SẠCH, ENTITY RESOLUTION & DATA MART
**Dự án:** Vinamilk (`VNM-GT-DA-07`) | **Phụ trách:** Thành viên 2 (Hà — Kỹ sư Dữ liệu) | **Ngày xuất:** 2026-12-15T23:43:10

## 1. Kiểm toán 5 Chiều Chất lượng Dữ liệu
| Chiều chất lượng | Tổng số dòng lỗi | Hành động chuẩn hóa |
|---|---:|---|
| 1. Đầy đủ (Completeness) | 1,011 | Xử lý NULL tồn kho theo stockout_flag & trung vị (NPP, SKU); giữ nguyên NULL hợp lệ của display_photo_ok ngoài TP02. |
| 2. Trùng lặp (Uniqueness) | 15,092 | Loại trùng visit_id, trùng dòng order_lines, gộp mã cửa hàng liên NPP (100m + tên/địa chỉ). |
| 3. Hợp lệ (Validity) | 7,748 | Quy đổi duration_min từ giây sang phút (/60), sửa đơn giá ×10 (/10), gắn cờ tọa độ (0,0). |
| 4. Nhất quán (Consistency) | 210,698 | Chuẩn hóa ISO date YYYY-MM-DD, Title Case outlet_type, tách bạch hàng trả lại (qty < 0). |
| 5. Kịp thời (Timeliness) | 0 | Toàn bộ giao dịch nằm đúng khung 01/01/2024–31/12/2025; tuần làm việc chuẩn T2–T7. |

## 2. Bảng Quy tắc Làm sạch Chi tiết (Trước -> Sau)
| Bảng | Vấn đề phát hiện | Chiều | Số dòng ảnh hưởng | Tỷ lệ % | Quy tắc xử lý |
|---|---|---|---:|---:|---|
| `visits.csv` | Trùng khóa chính visit_id | Trùng lặp | 3,000 | 0.288% | Giữ bản ghi đầu tiên theo thứ tự xác định; cách ly 3.000 dòng trùng. |
| `visits.csv` | Ngày hỗn hợp định dạng DD/MM/YYYY | Nhất quán | 208,696 | 20.028% | Chuẩn hóa toàn bộ sang ISO YYYY-MM-DD. |
| `visits.csv` | duration_min ghi sai đơn vị (giây thay vì phút: 120–3.180, trung vị 600) | Hợp lệ | 3,155 | 0.303% | Chia 60 để quy đổi chính xác về phút (2–53 phút, trung vị 10 phút khớp phần còn lại). |
| `order_lines.csv` | Trùng lặp nguyên dòng (Exact Duplicates) | Trùng lặp | 11,475 | 0.511% | Loại bỏ 11.475 dòng trùng hoàn toàn; lưu mẫu cách ly. |
| `order_lines.csv` | unit_price thừa số 0 (gấp ~10× list_price) | Hợp lệ | 4,435 | 0.198% | Chia 10 để đưa về đúng khung list_price; gắn cờ price_10x_fixed. |
| `order_lines.csv` | Số lượng âm (qty < 0 — Hàng trả lại / điều chỉnh) | Nhất quán | 1,842 | 0.082% | Giữ nguyên nghiệp vụ trả hàng; tách riêng return_vnd và trừ vào net_revenue_vnd. |
| `outlets.csv` | outlet_type viết thường không thống nhất | Nhất quán | 160 | 1.024% | Chuẩn hóa Title Case 5 nhóm chuẩn. |
| `outlets.csv` | Tọa độ lỗi (0,0) ngoài lãnh thổ Việt Nam | Hợp lệ | 158 | 1.012% | Chuyển thành NULL + gắn cờ coord_invalid; không đưa vào gộp khoảng cách. |
| `outlets.csv` | Trùng thực thể cửa hàng liên NPP (Entity Resolution 100m) | Trùng lặp | 617 | 3.950% | Gộp thành canonical_outlet_id (giữ toàn bộ truy vết mã gốc). |
| `distributor_stock_daily.csv` | Thiếu giá trị closing_stock_units (NULL) | Đầy đủ | 1,011 | 0.192% | Điền 0 nếu stockout_flag=1, ngược lại điền trung vị theo (NPP, SKU) + cờ stock_imputed. |
| `program_enrollments.csv` | Trùng đăng ký sau khi gộp canonical_outlet_id | Trùng lặp | 0 | 0.000% | Giữ ngày đăng ký sớm nhất cho mỗi (canonical_outlet_id, program_id). |

## 3. Bảng Đối soát Trước – Sau Làm sạch (`Trước = Sau + Cách ly`)
| Bảng | Dòng gốc | Dòng sạch | Cách ly / Gộp trùng | Khớp |
|---|---:|---:|---:|---|
| `distributors.csv` | 12 | 12 | 0 | Khớp 100% |
| `sales_reps.csv` | 86 | 86 | 0 | Khớp 100% |
| `outlets.csv (mã gốc -> thực thể)` | 15,620 | 15,003 | 617 | Khớp 100% |
| `products.csv` | 60 | 60 | 0 | Khớp 100% |
| `visits.csv` | 1,042,010 | 1,039,010 | 3,000 | Khớp 100% |
| `order_lines.csv` | 2,247,549 | 2,236,074 | 11,475 | Khớp 100% |
| `trade_programs.csv` | 2 | 2 | 0 | Khớp 100% |
| `program_enrollments.csv` | 5,130 | 5,130 | 0 | Khớp 100% |
| `distributor_stock_daily.csv` | 526,320 | 526,320 | 0 | Khớp 100% |

## 4. Entity Resolution Gộp Mã Cửa hàng Trùng Liên NPP & Độ nhạy (50m / 100m / 200m)
Tiêu chí gộp cơ sở (`100m`): Chỉ xét các cặp cửa hàng khác `distributor_id` có tọa độ hợp lệ (trong lãnh thổ Việt Nam), khoảng cách Haversine <= 100m kết hợp độ tương đồng tên (`RapidFuzz token_sort_ratio >= 82` & địa chỉ `>= 70`, hoặc rất sát `<= 60m` & tên `>= 78`). Thuật toán Union-Find đảm bảo tính bắc cầu và giữ mã `outlet_id` nhỏ nhất làm `canonical_outlet_id`.

| Ngưỡng khoảng cách | Số cặp liên NPP | Mã cửa hàng bị gộp | Thực thể chuẩn hóa còn lại |
|---|---:|---:|---:|
| **50m** | 565 | 565 | 15,055 |
| **100m** | 617 | 617 | 15,003 |
| **200m** | 628 | 628 | 14,992 |

## 5. Đặc tả Data Mart `outlet_week_panel.parquet` & Gate 0
- **Cấp độ dữ liệu:** `canonical_outlet_id × week_start` (Tuần làm việc Thứ Hai – Thứ Bảy, `2024–2025`).
- **Tổng số dòng Data Mart:** `1,575,285` dòng (`15,003` cửa hàng chuẩn hóa).
- **Tổng doanh thu thuần đối soát:** `2,116,346,890,530 VNĐ` (khớp tuyệt đối với `order_lines_clean.parquet`, sai lệch `0.00 VNĐ`).
- **Tổng lượt viếng thăm thực tế:** `1,039,010` / `1,221,120.0` kế hoạch (tỷ lệ đạt toàn hệ thống = **85.09%**).
- **Bảo mật (Mục 10):** Đã loại bỏ cột `outlet_name` và `address` khỏi toàn bộ tệp Parquet phân tích và tệp cặp trùng công bố.