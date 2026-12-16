# BG2 — BÁO CÁO KHÁM PHÁ DỮ LIỆU, SƠ ĐỒ ERD, TỪ ĐIỂN & DỮ LIỆU BÊN NGOÀI
**Dự án:** Vinamilk (`VNM-GT-DA-07`) | **Phụ trách:** Thành viên 1 (Trang) | **Ngày xuất:** 2026-12-15T23:40:54

## 1. Lý do lựa chọn Công cụ xử lý (DuckDB + Python Parquet)
Tổng dữ liệu gốc gồm **9 tệp CSV** với **3,836,789 dòng** (riêng `order_lines.csv` có **2,247,549 dòng**, vượt xa giới hạn 1.048.576 dòng của Microsoft Excel). Đội sử dụng **DuckDB + Python (Pandas/PyArrow)** để truy vấn SQL nguyên khối trên tệp CSV/Parquet, đảm bảo 100% tái lập (`random_seed = 42`), tốc độ xử lý vài giây và không tràn RAM.

## 2. Hồ sơ Tổng quan 9 Tệp CSV Gốc (Đối chiếu Số dòng Thực tế vs Hồ sơ)
| Tệp CSV | Dòng thực tế | Dòng mô tả | Chênh lệch | Số cột | Dung lượng (MB) | SHA-256 (rút gọn) |
|---|---:|---:|---:|---:|---:|---|
| `distributors.csv` | 12 | 12 | 0 | 5 | 0.00 | `25f065982a3f` |
| `sales_reps.csv` | 86 | 86 | 0 | 5 | 0.00 | `89d49f7be602` |
| `outlets.csv` | 15,620 | 15,620 | 0 | 13 | 2.60 | `2545c497908c` |
| `products.csv` | 60 | 60 | 0 | 5 | 0.01 | `d2d936f90635` |
| `visits.csv` | 1,042,010 | 1,042,010 | 0 | 8 | 47.57 | `10ad5982cc4a` |
| `order_lines.csv` | 2,247,549 | 2,247,549 | 0 | 8 | 123.66 | `51ed1f577bca` |
| `trade_programs.csv` | 2 | 2 | 0 | 6 | 0.00 | `e21dc31986a8` |
| `program_enrollments.csv` | 5,130 | 5,130 | 0 | 4 | 0.28 | `8d6fbefe12c4` |
| `distributor_stock_daily.csv` | 526,320 | 526,320 | 0 | 5 | 15.81 | `de323bbb6a35` |
| **TỔNG CỘNG** | **3,836,789** | **3,836,789** | **0** | — | — | — |

## 3. Kiểm tra Khóa ngoại & Tính toàn vẹn Quan hệ (PK -> FK)
| Bảng cha (PK) | Bảng con (FK) | Cột khóa | Dòng bảng con | Khớp | Bản ghi mồ côi | Tỷ lệ khớp (%) |
|---|---|---|---:|---:|---:|---:|
| `distributors` | `sales_reps` | `distributor_id` | 86 | 86 | 0 | 100.00% |
| `distributors` | `outlets` | `distributor_id` | 15,620 | 15,620 | 0 | 100.00% |
| `sales_reps` | `outlets` | `rep_id` | 15,620 | 15,620 | 0 | 100.00% |
| `outlets` | `visits` | `outlet_id` | 1,042,010 | 1,042,010 | 0 | 100.00% |
| `sales_reps` | `visits` | `rep_id` | 1,042,010 | 1,042,010 | 0 | 100.00% |
| `outlets` | `order_lines` | `outlet_id` | 2,247,549 | 2,247,549 | 0 | 100.00% |
| `visits` | `order_lines` | `visit_id` | 2,247,549 | 2,247,549 | 0 | 100.00% |
| `products` | `order_lines` | `sku` | 2,247,549 | 2,247,549 | 0 | 100.00% |
| `outlets` | `program_enrollments` | `outlet_id` | 5,130 | 5,130 | 0 | 100.00% |
| `trade_programs` | `program_enrollments` | `program_id` | 5,130 | 5,130 | 0 | 100.00% |
| `distributors` | `distributor_stock_daily` | `distributor_id` | 526,320 | 526,320 | 0 | 100.00% |
| `products` | `distributor_stock_daily` | `sku` | 526,320 | 526,320 | 0 | 100.00% |

## 4. Phát hiện Ban đầu về Chất lượng Dữ liệu (Chuyển giao cho BG3)
- **Trùng khóa `visit_id` trong `visits.csv`:** 3,000 dòng trùng.
- **Trùng toàn dòng trong `order_lines.csv`:** 11,475 dòng trùng.
- **Ngày khác định dạng (`DD/MM/YYYY` có dấu `/`)**: `visits.csv` = 208,696 dòng; `order_lines.csv` = 0 dòng.
- **Thời lượng viếng thăm bất thường (`duration_min`):** âm = 0; bằng 0 = 0; > 120 phút = 3,100 (min=2.0, max=3180.0).
- **Hàng trả lại / điều chỉnh (`qty < 0`):** 1,842 dòng (`qty == 0`: 0 dòng).
- **Đơn giá thừa số 0 (`unit_price > 5× list_price`):** 4,435 dòng.
- **Tọa độ lỗi `(0,0)` hoặc ngoài lãnh thổ VN (`outlets.csv`):** 158 mã cửa hàng.
- **Mâu thuẫn tồn kho (`closing_stock_units` vs `stockout_flag`):** 0 dòng; trùng khóa tồn kho: 0 dòng.
- **Trùng khóa đăng ký (`program_enrollments.csv`):** 0 dòng.
- **Chuỗi phân loại viết không thống nhất (`outlet_type`):** Tạp hóa (9,336), Quán giải khát (2,208), Cửa hàng mẹ và bé (1,537), Căn tin trường học (1,200), Siêu thị mini (1,179), tạp hóa (104), cửa hàng mẹ và bé (18), quán giải khát (15), căn tin trường học (13), siêu thị mini (10).
- **Chuỗi `area_type`:** Thành thị (10,912), Nông thôn (4,708).
- **Chuỗi `size_class`:** C (7,012), B (5,466), A (3,142).
- **Chuỗi `visit_frequency`:** Hằng tuần (8,608), 2 tuần/lần (7,012).

## 5. Sơ đồ Quan hệ Dữ liệu (ERD)
```mermaid
erDiagram
    DISTRIBUTORS ||--o{ SALES_REPS : "quan_ly"
    DISTRIBUTORS ||--o{ OUTLETS : "phu_trach"
    SALES_REPS ||--o{ OUTLETS : "cham_soc"
    OUTLETS ||--o{ VISITS : "duoc_tham"
    SALES_REPS ||--o{ VISITS : "thuc_hien"
    VISITS ||--o{ ORDER_LINES : "phat_sinh"
    OUTLETS ||--o{ ORDER_LINES : "dat_hang"
    PRODUCTS ||--o{ ORDER_LINES : "thuoc_sku"
    OUTLETS ||--o{ PROGRAM_ENROLLMENTS : "tham_gia"
    TRADE_PROGRAMS ||--o{ PROGRAM_ENROLLMENTS : "ap_dung"
    DISTRIBUTORS ||--o{ DISTRIBUTOR_STOCK_DAILY : "ton_kho"
    PRODUCTS ||--o{ DISTRIBUTOR_STOCK_DAILY : "luu_kho"
    EXTERNAL_SEASONALITY ||--o{ OUTLET_WEEK_PANEL : "bo_sung_mua_vu"
    EXTERNAL_PROVINCE_GSO ||--o{ DISTRIBUTORS : "bo_sung_dan_so"
```

## 6. Từ điển Dữ liệu (Gồm cả cột mới chuẩn hóa)
| Bảng | Cột | Vai trò | Mô tả nghiệp vụ |
|---|---|---|---|
| `distributors` | `distributor_id` | PK | Mã nhà phân phối (NPP01–NPP12) |
| `distributors` | `province / region` | Thuộc tính | Tỉnh/thành & Vùng (Bắc, Trung, Nam) |
| `sales_reps` | `rep_id` | PK | Mã nhân viên bán hàng ẩn danh (86 NVBH) |
| `sales_reps` | `route_km_per_day` | Chỉ số tuyến | Quãng đường di chuyển trung bình/ngày (km) |
| `outlets` | `outlet_id` | PK (Gốc) | Mã cửa hàng trong hệ thống từng NPP (15.620 mã) |
| `outlets` | `canonical_outlet_id` | PK (Mới BG3) | Mã cửa hàng duy nhất sau Entity Resolution gộp trùng liên NPP |
| `outlets` | `visit_frequency` | Kế hoạch | Tần suất kế hoạch: Hằng tuần (1,0/tuần) hoặc 2 tuần/lần (0,5/tuần) |
| `products` | `sku / category` | PK / Phân loại | 60 SKU thuộc các ngành hàng sữa Vinamilk |
| `visits` | `visit_id` | PK | Mã lượt viếng thăm (nối 1–N với order_lines) |
| `visits` | `display_photo_ok` | Kiểm chứng TP02 | Cờ ảnh trưng bày đạt chuẩn (1/0) cho CH tham gia TP02 năm 2025 |
| `order_lines` | `order_id / qty / unit_price` | Giao dịch | Chi tiết dòng đơn; qty < 0 là trả hàng; unit_price cần kiểm tra lỗi ×10 |
| `trade_programs` | `program_id` | PK | TP01 (Tích lũy H2/2024) và TP02 (Trưng bày 2025, 300.000 VNĐ/tháng) |
| `program_enrollments` | `outlet_id + program_id` | FK kép | Danh sách CH đăng ký chương trình & người chọn (selected_by) |
| `distributor_stock_daily` | `stock_date + distributor_id + sku` | PK kép | Tồn kho cuối ngày & cờ hết hàng (stockout_flag = 1) |
| `outlet_week_panel` | `canonical_outlet_id + week_start` | Data Mart BG3 | Bảng trung tâm cấp CH × Tuần (T2–T7) phục vụ BG4, BG5, BG6, BG7 |

## 7. Dữ liệu Bên ngoài Mục 6.3 (Ngày thu thập: 2026-12-15)
### 7.1. Lịch mùa vụ 2024–2025
- Tết Nguyên Đán 2024: Mùng 1 ngày 10/02/2024 (cao điểm tích trữ kênh GT từ tuần 2–5/2024, tuần nghỉ Tết từ 08/02–14/02/2024).
- Tết Nguyên Đán 2025: Mùng 1 ngày 29/01/2025 (cao điểm đẩy sớm sang tháng 01/2025 và cuối tháng 12/2024 — yếu tố gây nhiễu bắt buộc phải kiểm soát khi phân tích Q1/2025 & TP01).
- Mùa Hè (Tháng 5–7 hằng năm): nhu cầu sữa chua, sữa nước giải khát và đồ uống tăng mạnh tại cả đô thị và nông thôn.
- Mùa Tựu trường (Tháng 8–9 hằng năm): khai giảng 05/09, nhu cầu sữa hộp nhỏ (110ml/180ml) cho học sinh và căn tin trường học tăng cao.

### 7.2. Tài liệu học thuật DiD & Matching
- Rosenbaum, P. R., & Rubin, D. B. (1983). The central role of the propensity score in observational studies for causal effects. Biometrika, 70(1), 41–55.
- Austin, P. C. (2011). An Introduction to Propensity Score Methods for Reducing the Effects of Confounding in Observational Studies. Multivariate Behavioral Research, 46(3), 399–424 (chuẩn cân bằng |SMD| < 0,1).
- Angrist, J. D., & Pischke, J.-S. (2009). Mostly Harmless Econometrics: An Empiricist's Companion. Princeton University Press (Chương 5: Difference-in-Differences & kiểm định xu hướng song song/Placebo).
- Callaway, B., & Sant'Anna, P. H. (2021). Difference-in-Differences with multiple time periods. Journal of Econometrics, 225(2), 200–230.

### 7.3. Dân số & Tỷ lệ Đô thị hóa các Tỉnh thí điểm
| Tỉnh / Thành | Dân số (~triệu) | Tỷ lệ đô thị hóa (%) | Nguồn |
|---|---:|---:|---|
| Bình Dương | 2.82 | 84.3% | Tổng cục Thống kê Việt Nam (GSO — Niên giám Thống kê 2023/2024) |
| Bắc Ninh | 1.5 | 35.0% | Tổng cục Thống kê Việt Nam (GSO — Niên giám Thống kê 2023/2024) |
| Cần Thơ | 1.26 | 70.5% | Tổng cục Thống kê Việt Nam (GSO — Niên giám Thống kê 2023/2024) |
| Hà Nội | 8.59 | 49.2% | Tổng cục Thống kê Việt Nam (GSO — Niên giám Thống kê 2023/2024) |
| Long An | 1.74 | 17.5% | Tổng cục Thống kê Việt Nam (GSO — Niên giám Thống kê 2023/2024) |
| Nam Định | 1.88 | 22.8% | Tổng cục Thống kê Việt Nam (GSO — Niên giám Thống kê 2023/2024) |
| TP.HCM | 9.46 | 77.8% | Tổng cục Thống kê Việt Nam (GSO — Niên giám Thống kê 2023/2024) |
| Tiền Giang | 1.79 | 14.3% | Tổng cục Thống kê Việt Nam (GSO — Niên giám Thống kê 2023/2024) |
| Đà Nẵng | 1.25 | 87.5% | Tổng cục Thống kê Việt Nam (GSO — Niên giám Thống kê 2023/2024) |
| Đồng Nai | 3.31 | 33.1% | Tổng cục Thống kê Việt Nam (GSO — Niên giám Thống kê 2023/2024) |

## 8. Bảng 4 Nguồn Dữ liệu Bên ngoài Chính thống (Ngày đối chiếu: 2026-12-16)

### 8.1. Thị trường Sữa VN & Kết quả Vinamilk (`ext_01_vietnam_dairy_market.csv`)
| Mã | Chỉ số | Năm | Giá trị | Nguồn & Link chính thống | Độ tin cậy |
|---|---|---|---:|---|---|
| `MKT_01` | Quy mo thi truong sua Viet Nam | 2024 | 5.71-5.80 ty USD | [IMARC Group / Euromonitor](https://www.imarcgroup.com/vietnam-dairy-market) | Trung binh - Cao |
| `MKT_02` | Doanh thu noi dia toan nganh sua | 2025 | >133000 ty VND | [Hiep hoi Sua Viet Nam (VDA)](https://www.vinamilk.com.vn/vi/quan-he-co-dong) | Cao |
| `MKT_03` | Ty trong kenh truyen thong (GT) & hien dai (MT) | 2024-2025 | GT chu dao o tinh/nong thon; TMĐT me & be 40-50% mo ta co cau | [NielsenIQ & Metric](https://nielseniq.com/global/vi/) | Cao |
| `VNM_01` | Doanh thu hop nhat Vinamilk | 2024 | 61783 ty VND | [BCTC Hop nhat Kiem toan Vinamilk 2024](https://www.vinamilk.com.vn/vi/quan-he-co-dong) | Rat cao |
| `VNM_02` | Doanh thu hop nhat Vinamilk | 2025 | 63646-63724 ty VND | [Bao cao Thuong nien & BCTC Vinamilk 2025](https://www.vinamilk.com.vn/vi/quan-he-co-dong) | Rat cao |
| `VNM_03` | Doanh thu noi dia Vinamilk | 2024 | 50800 ty VND | [Bao cao Thuong nien Vinamilk 2024](https://www.vinamilk.com.vn/vi/quan-he-co-dong) | Rat cao |
| `VNM_04` | Doanh thu noi dia Vinamilk | 2025 | 50964 ty VND | [Bao cao Thuong nien Vinamilk 2025](https://www.vinamilk.com.vn/vi/quan-he-co-dong) | Rat cao |
| `VNM_05` | Bien loi nhuan gop Vinamilk | 2024 | 40.8 % | [BCTC Hop nhat Vinamilk 2024](https://www.vinamilk.com.vn/vi/quan-he-co-dong) | Rat cao |
| `VNM_06` | Bien loi nhuan gop Vinamilk | 2025 | 41.2 % | [BCTC Hop nhat Vinamilk 2025](https://www.vinamilk.com.vn/vi/quan-he-co-dong) | Rat cao |

### 8.2. Lịch Mùa vụ 2024–2025 & Đối chiếu Doanh thu (`ext_02_seasonality_calendar_2024_2025.csv`)
| Sự kiện | Giai đoạn | Nguồn | Tác động dự kiến |
|---|---|---|---|
| `TET_PRE_2024` — Cao diem nhap hang can Tet 2024 | 2024-01-15 → 2024-02-07 | [Cong TTĐT Chinh phu (Lich nghi Tet 2024)](https://chinhphu.vn/) | Tang manh nhap hang sua nuoc/sua dac/qua bieu truoc Tet |
| `TET_HOL_2024` — Ky nghi Tet Nguyen Dan 2024 (Mung 1: 10/02) | 2024-02-08 → 2024-02-14 | [Cong TTĐT Chinh phu](https://chinhphu.vn/) | Giam don nhap do cua hang & NPP nghi Tet |
| `TET_PRE_2025` — Cao diem nhap hang can Tet 2025 (som hon 12 ngay) | 2025-01-01 → 2025-01-24 | [Cong TTĐT Chinh phu (Lich nghi Tet 2025)](https://chinhphu.vn/) | Don toan bo cao diem can Tet vao Thang 1/2025 lam lech YoY T1-T2 |
| `TET_HOL_2025` — Ky nghi Tet Nguyen Dan 2025 (Mung 1: 29/01) | 2025-01-25 → 2025-02-02 | [Cong TTĐT Chinh phu](https://chinhphu.vn/) | Giam don nhap do nghi Tet |
| `SUMMER_2024` — Mua He cao diem giai khat & sua chua 2024 | 2024-05-01 → 2024-07-31 | [Bo GD&DT (Khung thoi gian nam hoc)](https://moet.gov.vn/) | Tang nhu cau sua chua & do uong lanh; tang rui ro het hang han ngan |
| `SUMMER_2025` — Mua He cao diem giai khat & sua chua 2025 | 2025-05-01 → 2025-07-31 | [Bo GD&DT (Khung thoi gian nam hoc)](https://moet.gov.vn/) | Tang nhu cau sua chua; doi chieu truc tiep diem nong het hang NPP07 |
| `SCHOOL_2024` — Mua Tuu truong & Khai giang 2024 | 2024-08-15 → 2024-09-30 | [Bo GD&DT (Quyet dinh khung ke hoach nam hoc)](https://moet.gov.vn/) | Tang nhu cau sua hop 110ml-180ml cho hoc sinh |
| `SCHOOL_2025` — Mua Tuu truong & Khai giang 2025 | 2025-08-15 → 2025-09-30 | [Bo GD&DT (Quyet dinh khung ke hoach nam hoc)](https://moet.gov.vn/) | Tang nhu cau sua hop hoc duong |
| `HOLIDAY_304_2024` — Nghi le 30/04 - 01/05 nam 2024 | 2024-04-27 → 2024-05-01 | [Bo luat Lao dong 2019](https://chinhphu.vn/) | Bien dong ngan han du lich/tieu dung |
| `HOLIDAY_304_2025` — Nghi le 30/04 - 01/05 nam 2025 | 2025-04-30 → 2025-05-04 | [Bo luat Lao dong 2019](https://chinhphu.vn/) | Bien dong ngan han du lich/tieu dung |
| `HOLIDAY_29_2024` — Nghi le Quoc khanh 02/09 nam 2024 | 2024-08-31 → 2024-09-03 | [Bo luat Lao dong 2019](https://chinhphu.vn/) | Bien dong ngan han dip le |
| `HOLIDAY_29_2025` — Nghi le Quoc khanh 02/09 nam 2025 | 2025-08-30 → 2025-09-02 | [Bo luat Lao dong 2019](https://chinhphu.vn/) | Bien dong ngan han dip le |

### 8.3. Tài liệu Học thuật DiD & Matching (`ext_03_did_matching_references.csv`)
| Mã | Tác giả & Năm | Tiêu đề & Link DOI chính thống | Quy tắc phương pháp |
|---|---|---|---|
| `REF_01` | Rosenbaum P. R. & Rubin D. B. (1983) | [The central role of the propensity score in observational studies for causal effects](https://doi.org/10.1093/biomet/70.1.41) | Ghep cap theo diem xu huong (PSM) giup loai bo thien lech chon mau tren cac dac trung quan sat truoc can thiep |
| `REF_02` | Austin P. C. (2009) | [Balance diagnostics for comparing the distribution of baseline covariates between treatment groups in propensity-score matched samples](https://doi.org/10.1002/sim.3697) | Chi so chenh lech trung binh chuan hoa SMD < 0.1 la nguong chuan danh gia can bang mau sau ghep cap |
| `REF_03` | Abadie A. (2005) | [Semiparametric difference-in-differences estimators](https://doi.org/10.1111/0034-6527.00321) | Ket hop ghep cap dac trung nen truoc can thiep voi sai biet trong sai biet (DiD) xu ly tac dong khong dong nhat |
| `REF_04` | Angrist J. D. & Pischke J. S. (2009) | [Mostly Harmless Econometrics: An Empiricist's Companion (Chapter 5)](https://press.princeton.edu/books/paperback/9780691120355/mostly-harmless-econometrics) | Mo hinh Two-Way Fixed Effects DiD gia dinh xu huong song song (Parallel Trends) va kiem dinh gia (Placebo Test) |

### 8.4. Đặc điểm Địa bàn Tỉnh thí điểm (`ext_04_province_demographics.csv` — Không tự bịa số GSO)
| Tỉnh / Thành | Mật độ (/km²) | Đô thị hóa (%) | Nguồn | Trạng thái |
|---|---:|---:|---|---|
| Toan quoc (Tham chieu) | 305 | 38.2% | [Tong cuc Thong ke (Dieu tra dan so giua ky 01/04/2024)](https://www.gso.gov.vn/) | `VERIFIED` |
| Tiền Giang | 698 | 14.5% | [Tong cuc Thong ke (Nien giam & Dieu tra dan so 2024)](https://www.gso.gov.vn/) | `CAN_DOI_CHIEU_CHI_TIET_URBAN_PCT` |
| TP.HCM | 4,481 | 78.0% | [Tong cuc Thong ke (Nien giam & Dieu tra dan so 2024)](https://www.gso.gov.vn/) | `CAN_DOI_CHIEU_CHI_TIET_URBAN_PCT` |
| Đà Nẵng | 950 | 87.5% | [Tong cuc Thong ke (Nien giam & Dieu tra dan so 2024)](https://www.gso.gov.vn/) | `CAN_DOI_CHIEU_CHI_TIET_URBAN_PCT` |
| Hải Phòng | 1,368 | 46.0% | [Tong cuc Thong ke (Nien giam & Dieu tra dan so 2024)](https://www.gso.gov.vn/) | `CAN_DOI_CHIEU_CHI_TIET_URBAN_PCT` |
| Đồng Nai | nan | nan% | [Tong cuc Thong ke (Cho bo sung bang Excel GSO)](https://www.gso.gov.vn/) | `MISSING_GSO_VERIFY` |
| Bình Dương | nan | nan% | [Tong cuc Thong ke (Cho bo sung bang Excel GSO)](https://www.gso.gov.vn/) | `MISSING_GSO_VERIFY` |
| Long An | nan | nan% | [Tong cuc Thong ke (Cho bo sung bang Excel GSO)](https://www.gso.gov.vn/) | `MISSING_GSO_VERIFY` |
| Cần Thơ | nan | nan% | [Tong cuc Thong ke (Cho bo sung bang Excel GSO)](https://www.gso.gov.vn/) | `MISSING_GSO_VERIFY` |
| Hà Nội | nan | nan% | [Tong cuc Thong ke (Cho bo sung bang Excel GSO)](https://www.gso.gov.vn/) | `MISSING_GSO_VERIFY` |
| Bắc Ninh | nan | nan% | [Tong cuc Thong ke (Cho bo sung bang Excel GSO)](https://www.gso.gov.vn/) | `MISSING_GSO_VERIFY` |
| Nam Định | nan | nan% | [Tong cuc Thong ke (Cho bo sung bang Excel GSO)](https://www.gso.gov.vn/) | `MISSING_GSO_VERIFY` |
