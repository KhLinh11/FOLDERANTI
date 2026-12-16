# BG4 — BÁO CÁO ĐÁNH GIÁ CHƯƠNG TRÌNH CÓ ĐỐI CHỨNG (PSM + DiD), PHÂN NHÓM CỬA HÀNG & TỐI ƯU TUYẾN
**Dự án:** Vinamilk (`VNM-GT-DA-07`) | **Phụ trách:** Thành viên 3 (Bắc — Kinh tế lượng & Phân nhóm) | **Seed:** `42` | **Ngày xuất:** 2026-12-15T23:45:01

## 1. Đánh giá Nhân quả Chương trình Trưng bày 2025 (`TP02` — 300.000 VNĐ/tháng)
### 1.1. Bảng So sánh Bậc thang (Tại sao So sánh ngây thơ bị sai lệch nặng?)
| Phương pháp | Chênh lệch / CH / tháng | Tăng trưởng % | KTC 95% / Giải thích |
|---|---:|---:|---|
| 1. So sánh ngây thơ 2025 (Chưa đối chứng) | 7.94 triệu VNĐ | +168.66% | Tỷ số TB = 2.69× (Phóng đại do thiên lệch chọn mẫu) |
| 2. Chênh lệch nền 2024 (Trước khi chạy TP02) | 6.59 triệu VNĐ | +147.89% | Tỷ số nền 2024 = 2.48× (Nhóm TP02 vốn đã lớn hơn sẵn) |
| 3. DiD chưa ghép cặp (Unmatched DiD) | 1.35 triệu VNĐ | +12.21% | KTC 95%: [1.24 triệu VNĐ; 1.46 triệu VNĐ], p=0.0000 |
| 4. PSM + DiD Toàn hệ thống (Chuẩn nhân quả) | 979,001 VNĐ | +9.61% | KTC 95%: [849,760 VNĐ; 1.11 triệu VNĐ], p=0.0000 |
| 5. PSM + DiD Thành thị (Ảnh đạt chuẩn 82.8%) | 1.17 triệu VNĐ | +10.99% | KTC 95%: [1.03 triệu VNĐ; 1.32 triệu VNĐ], p=0.0000 |
| 6. PSM + DiD Nông thôn (Ảnh đạt chuẩn 49.6%) | 181,630 VNĐ | +2.23% | KTC 95%: [-40,133 VNĐ; 403,393 VNĐ], p=0.1087 |

### 1.2. Kiểm tra Cân bằng Ghép cặp (`|SMD| < 0,1`) & Kiểm định Placebo (`01/07/2024`)
- **Giá trị |SMD| lớn nhất sau ghép cặp PSM:** `0.0459` (**Đạt chuẩn `< 0,1`** trên toàn bộ biến ghép).
- **Cỡ mẫu ghép cặp 1:1:** `2,543` cửa hàng tham gia vs `2,543` cửa hàng đối chứng (ghép chính xác theo tầng Khu vực × Hạng CH × Tham gia TP01).
- **Kiểm định Placebo (`01/07/2024` trên dữ liệu 2024):** ATT giả = `-91,611 VNĐ/CH/tháng`, SE = `81,991 VNĐ`, **p = `0.2639`** (`> 0,05` -> Không có ý nghĩa thống kê, ủng hộ mạnh mẽ giả định xu hướng song song).

| Biến ghép cặp | |SMD| Trước ghép | |SMD| Sau PSM | Đạt < 0,1 |
|---|---:|---:|---|
| Log(Doanh thu TB kỳ trước) | 1.5138 | **0.0367** | Đạt |
| Doanh thu TB/tháng kỳ trước | 1.0168 | **0.0459** | Đạt |
| Số đơn TB/tháng kỳ trước | 0.8211 | **0.0080** | Đạt |
| Tỷ lệ đạt viếng thăm kỳ trước | 0.0036 | **0.0002** | Đạt |
| Xu hướng H2/H1 trước CT | 0.0137 | **0.0087** | Đạt |
| Tham gia TP01 (2024) | 0.3330 | **0.0000** | Đạt |
| Khu vực: Thành thị | 0.3396 | **0.0000** | Đạt |
| Hạng cửa hàng: A | 0.9239 | **0.0000** | Đạt |
| Hạng cửa hàng: B | 0.3167 | **0.0000** | Đạt |
| Loại CH: Tạp hóa | 0.2405 | **0.0284** | Đạt |

### 1.3. Giải thích khác biệt Thành thị vs Nông thôn & Điểm hòa vốn Biên lợi nhuận
- **Thành thị:** ATT = **1.17 triệu VNĐ/CH/tháng** (`+10.99%`, p = `0.0000`), tỷ lệ ảnh trưng bày đạt chuẩn `display_photo_ok` = **82.8%**. Biên lợi nhuận gộp hòa vốn = **25.5%**.
- **Nông thôn:** ATT = **181,630 VNĐ/CH/tháng** (`+2.23%`, p = `0.1087`), tỷ lệ ảnh trưng bày đạt chuẩn `display_photo_ok` = **49.6%**. Biên lợi nhuận gộp hòa vốn = **165.2%**.
- *Ghi chú minh bạch:* Biên lợi nhuận hòa vốn là mô hình hóa tài chính của nhóm do dữ liệu nội bộ không có biên lợi nhuận gộp thực tế theo SKU.

## 2. Đánh giá Chương trình Tích lũy Doanh số H2/2024 (`TP01`) & Hiệu ứng Forward Buying
- **Cân bằng ghép cặp TP01:** max `|SMD| = 0.0222` (`< 0,1`).
- **Trong giai đoạn chạy (H2/2024):** ATT = **594,243 VNĐ/CH/tháng** (`+6.58%`, p = `0.0000`).
- **Hậu chương trình (Q1/2025):** ATT = **-566,296 VNĐ/CH/tháng** (`-6.27%`, p = `0.0000`) -> Xác nhận hiệu ứng **kéo trước doanh số (Forward Buying)** chiếm khoảng **47.6%** mức tăng trong H2/2024.
- **Hiệu quả ròng toàn chu kỳ (đã tách bạch chiết khấu tăng thêm 307,905 VNĐ/tháng để tránh tính trùng):** **1.87 triệu VNĐ/cửa hàng**.

## 3. Phân nhóm Cửa hàng (K-Means + GMM) & Kiểm định Ổn định Bootstrap (30 vòng)
- **ARI giữa K-Means và GMM:** `0.7111` | **Silhouette Score:** `0.3434`.
- **Bootstrap 30 vòng:** ARI trung bình = `0.9918` (±`0.0057`), Jaccard trung bình = `0.9913`.

| Phân nhóm | Số CH | Tỷ trọng | DT TB/tuần | Tỷ lệ đặt/lần thăm | Thành thị % | Đề xuất phục vụ |
|---|---:|---:|---:|---:|---:|---|
| Nhóm 1: Trọng điểm (Quy mô lớn & đặt đều) | 1,489 | 9.9% | 2.52 triệu VNĐ | 71.5% | 70.1% | Duy trì 1 lần/tuần (ưu tiên giữ hàng & trưng bày TP02 tại đô thị). |
| Nhóm 2: Tiềm năng tăng trưởng (Trung bình – Khá) | 6,293 | 41.9% | 2.16 triệu VNĐ | 71.7% | 79.9% | Nâng từ 2 tuần/lần lên 1 lần/tuần cho các CH nhạy cảm cao với bỏ thăm. |
| Nhóm 3: Phổ thông ổn định (Nhỏ – Vừa) | 1,901 | 12.7% | 504,185 VNĐ | 56.8% | 60.4% | Giữ tần suất chuẩn 2 tuần/lần; kiểm soát tốt độ phủ SKU chủ lực. |
| Nhóm 4: Nhỏ lẻ / Tần suất thấp | 5,320 | 35.5% | 350,407 VNĐ | 72.4% | 58.8% | Chuyển sang 2 tuần/lần (giải phóng lượt thăm cho Nhóm 1–2 trong giới hạn 86 NV). |

## 4. Đường cong Doanh số theo Khoảng cách Viếng thăm & Mô phỏng Tái phân bổ 86 NVBH
- **Kiểm chứng nhận định 'bỏ thăm tuần sau đặt bù gấp đôi':** BỊ BÁC BỎ: Khi khoảng cách thăm kéo dài từ 1 tuần lên 2 tuần, doanh thu mỗi lần thăm chỉ đạt 1.21× (thấp hơn rất nhiều mức 2,00× để bù đủ), khiến doanh thu quy đổi/tuần giảm 39.6%.

| Khoảng cách giữa 2 lần thăm | Số lượt quan sát | Hệ số FE so với 1 tuần | DT TB / lần thăm | DT quy đổi / tuần |
|---|---:|---:|---:|---:|
| 1 tuần | 542,085 | 1.000× | 2.30 triệu VNĐ | 2.30 triệu VNĐ |
| 2 tuần | 285,629 | 1.207× | 2.78 triệu VNĐ | 1.39 triệu VNĐ |
| 3 tuần | 39,865 | 1.561× | 3.59 triệu VNĐ | 1.20 triệu VNĐ |
| 4 tuần | 34,360 | 2.030× | 4.67 triệu VNĐ | 1.17 triệu VNĐ |

### Kết quả Mô phỏng Tái phân bổ Tuyến (Giữ nguyên 86 NVBH · Tăng 0 biên chế)
- Nâng **154** cửa hàng nhạy cảm cao (Nhóm 1–2 đang đi 2 tuần/lần) lên 1 lần/tuần; chuyển **154** cửa hàng ít nhạy cảm (Nhóm 3–4 đang đi hằng tuần) sang 2 tuần/lần.
- **Doanh thu tăng thêm kỳ vọng/năm:** **5.57 tỷ VNĐ** (`+0.53%`, KTC 95%: `[0.41%; 0.64%]`).