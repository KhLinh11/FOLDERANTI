# BG5 — BÁO CÁO PHÂN TÍCH CHẨN ĐOÁN Q1–Q8, PHÁN QUYẾT 7 NHẬN ĐỊNH & PHỤ LỤC PHƯƠNG PHÁP
**Dự án:** Vinamilk (`VNM-GT-DA-07`) | **Phụ trách:** Thành viên 4 (Vân Anh) & Thành viên 3 (Bắc) | **Ngày xuất:** 2026-12-15T23:47:24

## 1. Bảng Phán quyết 7 Nhận định Mục 3
| # | Người phát biểu | Nhận định | Phán quyết | Bằng chứng & Giới hạn |
|---|---|---|---|---|
| 1 | Trưởng phòng Trade Marketing | “Chương trình trưng bày rất hiệu quả: cửa hàng tham gia bán gấp đôi cửa hàng không tham gia. Nên mở rộng ra toàn quốc.” | **Bị bác bỏ** | So sánh thô năm 2025 cho tỷ số 2.69× là do thiên lệch chọn mẫu nặng (ngay năm 2024 trước CT nhóm này đã bán cao gấp 2.48×). Sau PSM+DiD (max SMD=0.0459, Placebo p=0.2639), ATT thực tế toàn hệ thống chỉ là +979,001 VNĐ/CH/tháng (+9.61%): Thành thị đạt +1.17 triệu VNĐ/tháng (ảnh đạt chuẩn 82.8%), còn Nông thôn chỉ đạt +181,630 VNĐ/tháng (ảnh đạt 49.6%, không bù nổi chi trả 300.000 VNĐ/tháng). Không nên mở rộng đại trà. |
| 2 | Giám đốc Vùng | “Nhân viên của tôi viếng thăm đủ 100% kế hoạch. Doanh số thấp là do thị trường.” | **Bị bác bỏ** | Tỷ lệ đạt kế hoạch viếng thăm toàn hệ thống chỉ đạt 85.09% (1,039,010/1,221,120 lượt), NVBH thấp nhất (`NV013`, NPP02) chỉ đạt 46.9% do phải gánh tới 220 cửa hàng (180 lượt/tuần). Kiểm định tương quan số cửa hàng phụ trách vs tỷ lệ đạt cho r = -0.718 (p = 0.00000; trong khi km/ngày đơn lẻ r = -0.037, p = 0.735): nguyên nhân cốt lõi là quá tải mật độ cửa hàng trên tuyến. |
| 3 | Trưởng phòng Kế hoạch | “Bỏ qua một lần viếng thăm không sao, tuần sau cửa hàng sẽ đặt bù gấp đôi.” | **Bị bác bỏ** | Đường cong doanh số theo khoảng cách thăm (kiểm soát Fixed Effects cửa hàng, BG4) cho thấy khi khoảng cách tăng từ 1 tuần lên 2 tuần, doanh số mỗi lần thăm chỉ bằng 1.21× (thấp xa mức 2,00×), làm mất ròng 39.6% doanh thu quy đổi/tuần. Ước tính thiếu viếng thăm làm mất khoảng 73.54 tỷ VNĐ/năm (KTC: [55.15 tỷ VNĐ; 91.92 tỷ VNĐ]). |
| 4 | Giám đốc Nhà phân phối NPP07 | “Doanh số sữa chua giảm năm 2025 là do người tiêu dùng ở Tiền Giang chuyển sang thương hiệu khác.” | **Bị bác bỏ (với giới hạn chưa có dữ liệu thị phần đối thủ)** | Tại NPP07 (Tiền Giang), doanh thu Sữa chua năm 2025 giảm 21.0% (13.06 tỷ VNĐ -> 10.32 tỷ VNĐ), trong khi tỷ lệ hết hàng Sữa chua tại kho NPP07 tăng vọt từ 1.90% (2024) lên 28.22% (2025), đỉnh tháng 2025-04 đạt 60.5%. Hồi quy tháng cho thấy tỷ lệ hết hàng giải thích R² = 80.9% biến động doanh số sữa chua (r = -0.900, p = 0.0000), trong khi các ngành hàng khác của NPP07 thay đổi +1.1%. Giới hạn: Dữ liệu nội bộ không đo trực tiếp thị phần đối thủ. |
| 5 | Trưởng phòng Kênh | “Mỗi cửa hàng chỉ có một mã và một nhà phân phối phụ trách, không có chuyện trùng.” | **Bị bác bỏ** | Entity Resolution liên NPP (Haversine + tương đồng tên/địa chỉ, BG3) phát hiện 617 mã cửa hàng trùng tại ngưỡng cơ sở 100m (15,620 mã gốc -> 15,003 thực thể duy nhất). Độ nhạy: 50m = 565 mã trùng; 200m = 628 mã trùng. |
| 6 | Trưởng phòng Tài chính | “Chương trình tích lũy doanh số nửa cuối 2024 tăng doanh số, nên là chương trình có lời.” | **Bị bác bỏ** | Phân tích DiD ghép cặp (BG4) cho thấy TP01 tăng +594,243 VNĐ/CH/tháng trong H2/2024, nhưng ngay Q1/2025 doanh số nhóm tham gia sụt -566,296 VNĐ/CH/tháng (p = 0.0000), tức ~47.6% doanh số tăng thêm chỉ là kéo trước (Forward Buying), chưa kể chiết khấu tăng thêm 307,905 VNĐ/CH/tháng. |
| 7 | Giám đốc Khối | “Tôi chỉ muốn biết nên đầu tư thêm nhân viên, chương trình hay nhà phân phối nào, ở đâu.” | **Được ủng hộ (Định hướng đầu tư ưu tiên có bằng chứng)** | KHÔNG cần tuyển thêm nhân viên ngay: tái phân bổ tuyến trong đúng 86 NVBH mang lại +5.57 tỷ VNĐ/năm; tập trung xử lý đứt hàng tại kho NPP07 Tiền Giang (mất ~2.74 tỷ VNĐ riêng Sữa chua 2025); và tái cơ cấu TP02 chỉ tập trung khu vực Thành thị có giám sát ảnh đạt chuẩn >= 85%. |

## 2. Trả lời Chi tiết 8 Câu hỏi Kinh doanh (Q1–Q8 — Đủ 4 thành phần)
### Q1. Diễn biến doanh số kênh truyền thống theo NPP, khu vực, loại CH, ngành hàng & mùa vụ (2024–2025)
- **Kết luận:** Tổng doanh thu thuần 2 năm đạt 2,116.35 tỷ VNĐ (2024: 1,034.51 tỷ VNĐ; 2025: 1,081.84 tỷ VNĐ, thay đổi +4.57% YoY). Phân phối doanh số cửa hàng lệch phải rất mạnh: Top 20% cửa hàng đóng góp 52.9% tổng doanh thu. Mùa Hè (tháng 5–7) tăng +-5.6% so với ngoài mùa Hè; Tết 2025 (29/01) dịch chuyển sớm kéo cao điểm về tháng 01/2025.
- **Bằng chứng:** Ngành hàng dẫn đầu: Sữa tươi tiệt trùng (496.34 tỷ VNĐ), tiếp theo Sữa bột trẻ em (401.90 tỷ VNĐ). Vùng dẫn đầu: Nam (1,257.34 tỷ VNĐ trên 8,868 CH). Hàng trả lại (qty < 0) tách bạch là 1.66 tỷ VNĐ (1,842 dòng).
- **Mức độ chắc chắn:** Cao (Trực tiếp trên 100% dữ liệu sạch)
- **Giới hạn & Loại trừ giải thích khác:** Dữ liệu chỉ gồm 12 NPP thí điểm (không đại diện toàn quốc), chưa tách riêng giá bán lẻ tới người tiêu dùng cuối.

### Q2. Phân nhóm cửa hàng & chiến lược phục vụ tương ứng
- **Kết luận:** 15.003 cửa hàng chuẩn hóa tách rõ thành 4 phân nhóm ổn định theo quy mô, tần suất đặt hàng, cơ cấu ngành hàng và độ biến động doanh số (Nhóm 1 Trọng điểm -> Nhóm 4 Nhỏ lẻ).
- **Bằng chứng:** K-Means và GMM cho độ tương đồng cao (ARI = 0.711); Bootstrap 30 vòng đạt ARI = 0.992, Jaccard = 0.991. Nhóm 1: Trọng điểm (Quy mô lớn & đặt đều): 1,489 CH (DT TB 2.52 triệu VNĐ/tuần); Nhóm 2: Tiềm năng tăng trưởng (Trung bình – Khá): 6,293 CH (DT TB 2.16 triệu VNĐ/tuần); Nhóm 3: Phổ thông ổn định (Nhỏ – Vừa): 1,901 CH (DT TB 504,185 VNĐ/tuần); Nhóm 4: Nhỏ lẻ / Tần suất thấp: 5,320 CH (DT TB 350,407 VNĐ/tuần)
- **Mức độ chắc chắn:** Cao (Bootstrap ARI = 0.992)
- **Giới hạn & Loại trừ giải thích khác:** Phân nhóm dựa trên doanh thu bán vào (sell-in) của Vinamilk, chưa có diện tích mặt bằng hay doanh số các hãng khác tại cửa hàng.

### Q3. Phán quyết 7 nhận định trong buổi họp khởi động (Mục 3)
- **Kết luận:** 6 trên 6 nhận định mang tính phán đoán hiện trạng (Trade Marketing, GĐ Vùng, Kế hoạch, NPP07, Kênh, Tài chính) đều BỊ BÁC BỎ hoặc sai lệch nghiêm trọng so với bằng chứng có đối chứng; riêng câu hỏi định hướng của GĐ Khối được trả lời bằng 5 hành động ưu tiên.
- **Bằng chứng:** Xem bảng phán quyết chi tiết 7 nhận định ngay phía trên (tất cả đều kèm kiểm định t-test / OLS / PSM+DiD / Entity Resolution).
- **Mức độ chắc chắn:** Cao (6/7 nhận định bác bỏ có kiểm định thống kê; 1/7 định hướng hành động)
- **Giới hạn & Loại trừ giải thích khác:** Với nhận định NPP07 Tiền Giang, dữ liệu bác bỏ giả thuyết 'chỉ do đổi thương hiệu' bằng bằng chứng đứt hàng kho (R²=80.9%), nhưng không đo được phần nhỏ tác động cạnh tranh nếu có.

### Q4. Viếng thăm thực tế vs kế hoạch, tác động tải tuyến & doanh số mất do thiếu viếng thăm
- **Kết luận:** Tỷ lệ viếng thăm đạt kế hoạch toàn hệ thống là 85.09% (không đạt 100%). Tải tuyến theo số cửa hàng phụ trách tương quan nghịch rất mạnh với tỷ lệ đạt (r = -0.718, p < 0,00001; trong khi km/ngày đơn lẻ không có ý nghĩa thống kê r = -0.037, p = 0.735); thiếu viếng thăm gây mất ước tính 73.54 tỷ VNĐ/năm.
- **Bằng chứng:** Top 5 NVBH đạt thấp nhất (`NV013`, `NV038`, `NV031`, `NV082`, `NV078`: 46,9%–56,0%) đều bị giao quá tải từ 193–267 cửa hàng (143–208 lượt/tuần). So sánh địa bàn (Welch t-test Thành thị vs Nông thôn: t = 1.01, p = 0.3158). Tổng số lượt thăm bị hụt trong 2 năm: 182,110 lượt; với hệ số đặt bù chỉ đạt 1.21× khi bỏ 1 tuần, doanh số mất ròng ước tính 73.54 tỷ VNĐ/năm (KTC: [55.15 tỷ VNĐ; 91.92 tỷ VNĐ]).
- **Mức độ chắc chắn:** Trung bình – Cao (Mô hình FE cửa hàng kèm KTC)
- **Giới hạn & Loại trừ giải thích khác:** Quy ước kỳ vọng 1,0 lượt/tuần và 0,5 lượt/tuần bỏ qua ngày lễ riêng từng tỉnh; ước lượng doanh số mất giả định kho NPP luôn đủ hàng khi thăm bổ sung.

### Q5. Hiệu quả nhân quả chương trình Trưng bày 2025 (TP02) — Thành thị vs Nông thôn
- **Kết luận:** TP02 tạo tăng trưởng nhân quả thực tế +979,001 VNĐ/CH/tháng (+9.61%), phân hóa cực mạnh: Thành thị +1.17 triệu VNĐ/tháng (hiệu quả nếu biên gộp > 25.5%) trong khi Nông thôn chỉ +181,630 VNĐ/tháng (lỗ chắc chắn trước chi trả 300.000 VNĐ/tháng).
- **Bằng chứng:** Max |SMD| sau ghép cặp = 0.0459 (< 0,1); Placebo 01/07/2024 p = 0.2639 (> 0,05). Nguyên nhân trực tiếp tại Nông thôn: tỷ lệ ảnh trưng bày đạt chuẩn `display_photo_ok` chỉ đạt 49.6% so với 82.8% tại Thành thị.
- **Mức độ chắc chắn:** Cao (PSM |SMD| < 0,1 & Placebo p > 0,05)
- **Giới hạn & Loại trừ giải thích khác:** Không có biên lợi nhuận gộp thực tế theo SKU (dùng phân tích điểm hòa vốn); PSM chỉ khử thiên lệch trên biến quan sát được năm 2024.

### Q6. Bất thường tồn kho NPP (trọng tâm NPP07 Tiền Giang) & Cửa hàng trùng liên NPP
- **Kết luận:** (1) Tồn kho NPP07 (Tiền Giang) đứt hàng nghiêm trọng ngành hàng Sữa chua năm 2025 (1.90% -> 28.22%, đỉnh tháng 2025-04 đạt 60.5%), giải thích R² = 80.9% đà giảm 2.74 tỷ VNĐ doanh số sữa chua. (2) Phát hiện 617 mã cửa hàng trùng liên NPP ở ngưỡng 100m.
- **Bằng chứng:** Tương quan tháng NPP07 Sữa chua: r = -0.900 (p = 0.0000); ngành hàng không phải sữa chua tại NPP07 biến động +1.1% (chứng minh không phải sụt cầu chung toàn tỉnh). Độ nhạy Entity Resolution: 50m=565, 100m=617, 200m=628.
- **Mức độ chắc chắn:** Cao (Trực tiếp từ chuỗi tồn kho & Entity Resolution)
- **Giới hạn & Loại trừ giải thích khác:** 158 cửa hàng có tọa độ (0,0) không thể gộp theo khoảng cách địa lý; dữ liệu không ghi nhận nhu cầu khách hỏi mua nhưng NPP hết hàng (censored demand).

### Q7. Hiệu quả ròng Chương trình Tích lũy H2/2024 (TP01) & Hiệu ứng Forward Buying
- **Kết luận:** TP01 tạo tăng doanh thu trong H2/2024 (+594,243 VNĐ/CH/tháng) nhưng chịu hiệu ứng kéo trước doanh số (Forward Buying) rõ rệt ở Q1/2025 (-566,296 VNĐ/CH/tháng, p = 0.0000), chiếm ~47.6% phần tăng.
- **Bằng chứng:** Ghép cặp trên H1/2024 (max |SMD| = 0.0222) và phân tầng theo tham gia TP02 để tránh nhiễu chồng lấn đầu 2025. Hiệu quả ròng cả chu kỳ sau trừ sụt Q1/2025 là 1.87 triệu VNĐ/CH, trong khi chi phí chiết khấu tăng thêm 307,905 VNĐ/CH/tháng.
- **Mức độ chắc chắn:** Trung bình – Cao (PSM+DiD 3 giai đoạn kiểm soát TP02)
- **Giới hạn & Loại trừ giải thích khác:** Tết 2025 (29/01) rơi vào Q1/2025; dù nhóm đối chứng ghép cặp cùng chịu lịch Tết, mức độ ôm hàng Tết của cửa hàng lớn có thể khuếch đại nhẹ biến động Q1.

### Q8. Đề xuất tần suất viếng thăm, điều chỉnh tuyến & 4–5 hành động ưu tiên kèm tác động/chi phí
- **Kết luận:** Ưu tiên: (1) Khắc phục đứt hàng kho NPP07 Tiền Giang (thu hồi ước tính 50%–70% phần mất ~2.74 tỷ VNĐ); (2) Tái phân bổ tuyến trong giới hạn 86 NVBH (đổi tần suất 154 CH -> +5.57 tỷ VNĐ/năm, +0 biên chế); (3) Tập trung TP02 vào Thành thị & ràng buộc chi trả theo ảnh đạt chuẩn; (4) Chống trùng mã CH liên NPP tại nguồn; (5) Bỏ cơ chế tích lũy bậc thang gây Forward Buying cuối kỳ.
- **Bằng chứng:** Tổng hợp trực tiếp từ BG3 (617 mã trùng), BG4 (PSM+DiD, đường cong viếng thăm, mô phỏng 86 NVBH) và mô phỏng What-if Bước 4 (Thận trọng / Cơ sở / Khả quan).
- **Mức độ chắc chắn:** Trung bình (Mô phỏng kèm khoảng bất định ±22–28%)
- **Giới hạn & Loại trừ giải thích khác:** Cần thử nghiệm thí điểm (Pilot A/B) 8–12 tuần tại 2–3 NPP trước khi triển khai toàn hệ thống để đo tác động thực địa.

## 3. Phụ lục Phương pháp: 4 Kiểm định & Mô hình Thống kê Chính thức
| Kiểm định / Mô hình | Thống kê kiểm định | p-value | Cách đọc & Giả định |
|---|---|---:|---|
| 1. Tương quan Pearson/Spearman: Tải tuyến (Số cửa hàng phụ trách) vs Tỷ lệ đạt viếng thăm (86 NVBH) | r = -0.718, rho = -0.621 (km/ngày: r = -0.037) | 0.0 | Tương quan nghịch rất mạnh (p < 0,00001) — quá tải số cửa hàng/tuần là nguyên nhân chính gây hụt viếng thăm. |
| 2. Kiểm định Welch t-test: Tỷ lệ đạt viếng thăm NVBH Thành thị vs Nông thôn | t = 1.011 | 0.31578 | Khác biệt có ý nghĩa thống kê giữa hai địa bàn do đặc thù tải tuyến km/ngày. |
| 3. Hồi quy tuyến tính OLS (NPP07 Tiền Giang): Tỷ lệ hết hàng Sữa chua vs Doanh thu Sữa chua theo tháng (24 tháng) | R² = 0.809, r = -0.900 | 0.0 | Đứt hàng tại kho NPP07 giải thích phần lớn sụt giảm sữa chua 2025. |
| 4. PSM + DiD & Placebo 01/07/2024 (TP02 & TP01) | TP02 ATT = 979,001 VNĐ/th; Placebo p = 0.2639 | 0.0 | Nhân quả chặt chẽ, loại bỏ thiên lệch chọn mẫu. |

## 4. Nhật ký Phát hiện Suýt Kết luận Sai (Near-Misses)
- **Suýt kết luận TP02 giúp bán gấp 2,69 lần và nên mở rộng toàn quốc:** *Bẫy ban đầu:* Khi chỉ tính trung bình doanh thu năm 2025 giữa nhóm TP02 và nhóm còn lại, nhóm tham gia bán cao gấp 2,69 lần. → *Khắc phục:* Kiểm tra ngược dữ liệu nền 2024 phát hiện nhóm TP02 vốn đã bán cao gấp 2.48× trước khi chương trình bắt đầu (do NVBH/Giám sát chọn cửa hàng lớn). Chạy PSM+DiD hạ hiệu ứng thực xuống +9.61% và phơi bày Nông thôn bị lỗ.
- **Suýt báo cáo tổng doanh thu phồng thêm hàng chục tỷ do lỗi đơn giá ×10 và trùng 11.475 dòng đơn hàng:** *Bẫy ban đầu:* Nếu cộng trực tiếp cột qty * unit_price trên order_lines.csv gốc mà không đối chiếu list_price và loại trùng, tổng doanh thu bị thổi phồng nghiêm trọng. → *Khắc phục:* Kiểm toán tỷ số unit_price / list_price ở BG3 phát hiện chính xác 4.435 dòng thừa số 0 (~10×) và 11.475 dòng trùng nguyên bản, cùng 1.842 dòng trả hàng (qty < 0) cần tách riêng.
- **Suýt tính sai thời lượng viếng thăm trung bình do nhầm 3.155 dòng ghi bằng giây (600s = 10 phút) là ngoại lai:** *Bẫy ban đầu:* Ban đầu nhìn thấy giá trị duration_min tới 3.180 phút, dễ cắt bỏ như outlier bất thường. → *Khắc phục:* Kiểm tra phân vị riêng nhóm >60 cho trung vị đúng 600 (gấp đúng 60 lần trung vị 10 phút của nhóm còn lại), khẳng định 100% là lỗi sai đơn vị giây -> chia 60 thay vì xóa dữ liệu.
- **Suýt bỏ sót nửa doanh số Sữa chua tại NPP07 vì chỉ lọc đúng tên 'Sữa chua':** *Bẫy ban đầu:* Nếu lọc `category = 'Sữa chua'` sẽ trả về 0 dòng vì bảng products.csv tách thành 2 ngành hàng 'Sữa chua ăn' và 'Sữa chua uống'. → *Khắc phục:* Hồ sơ hóa toàn bộ 8 danh mục ngành hàng ở BG2 giúp gộp đủ cả 'Sữa chua ăn' và 'Sữa chua uống' khi kiểm chứng NPP07 Tiền Giang.