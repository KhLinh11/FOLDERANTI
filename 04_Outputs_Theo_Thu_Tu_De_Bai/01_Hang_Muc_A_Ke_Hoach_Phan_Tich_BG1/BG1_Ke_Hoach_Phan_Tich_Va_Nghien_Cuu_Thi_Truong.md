# BG1 — KẾ HOẠCH PHÂN TÍCH, ĐỊNH NGHĨA CHỈ SỐ & NGHIÊN CỨU THỊ TRƯỜNG
**Dự án:** Vinamilk — Kênh Bán lẻ Truyền thống (`VNM-GT-DA-07`)  
**Phụ trách chính:** Thành viên 1 (Trang — Trưởng nhóm) | **Ngày xuất:** 2026-12-15T23:40:54

> [!NOTE]
> Đây là tình huống học tập giả định của môn DA301. Mọi dữ liệu nội bộ trong dự án là dữ liệu mô phỏng, không phản ánh số liệu nội bộ thực tế của Vinamilk. Các số liệu bối cảnh thị trường dưới đây được trích từ nguồn công khai.

## 1. Bối cảnh Thị trường Sữa Việt Nam & Đối thủ Cạnh tranh (Mục 2)
- Quy mô thị trường sữa Việt Nam ước đạt ~135.000–145.000 tỷ VNĐ (~5,5–5,8 tỷ USD giai đoạn 2023–2024), kênh bán lẻ truyền thống (GT — tiệm tạp hóa, chợ, điểm bán lẻ nhỏ) vẫn chiếm khoảng 65%–70% tổng doanh số ngành hàng tiêu dùng nhanh/sữa (Nguồn: Euromonitor International / Kantar Worldpanel Vietnam FMCG Monitor 2024; độ tin cậy: Cao — nguồn nghiên cứu thị trường chuẩn ngành).
- Vinamilk (HOSE: VNM) ghi nhận tổng doanh thu hợp nhất năm 2024 đạt khoảng 61.824 tỷ VNĐ (doanh thu nội địa chiếm ~82%, mạng lưới >200.000 điểm bán lẻ kênh truyền thống cùng chuỗi cửa hàng Giấc Mơ Sữa Việt và kênh hiện đại) (Nguồn: Báo cáo Thường niên & BCTC Hợp nhất kiểm toán Vinamilk 2024; độ tin cậy: Rất cao — nguồn công bố chính thức).
- Đối thủ so sánh #1 — TH True Milk (Tập đoàn TH): mạnh ở sữa tươi tiệt trùng định vị sạch/trang trại, chuỗi TH True Mart riêng kết hợp GT & MT, đầu tư mạnh trưng bày POSM tại đô thị.
- Đối thủ so sánh #2 — FrieslandCampina Việt Nam (Cô Gái Hà Lan / Dutch Lady) & Nutifood: phủ sâu kênh GT nông thôn (đặc biệt sữa đặc, sữa nước phổ thông, sữa bột trẻ em), cạnh tranh mạnh về chiết khấu thương mại NPP và độ phủ tuyến.
- 3 ứng dụng phân tích dữ liệu bán hàng hiện trường (RTM): (1) Tối ưu tần suất & phân tuyến dựa trên độ đàn hồi doanh số theo lượt thăm (giới hạn: bỏ qua chi phí cơ hội di chuyển thực tế nếu không có dữ liệu giao thông); (2) Đánh giá Trade Promotion bằng DiD/PSM (giới hạn: thiên lệch biến không quan sát được theo thời gian); (3) Cảnh báo On-Shelf Availability / Stockout tại NPP (giới hạn: dữ liệu POS/đơn hàng không ghi nhận nhu cầu mất đi trực tiếp).

## 2. Sơ đồ Các Yếu tố Ảnh hưởng Doanh số Cửa hàng & Biến Gây nhiễu
```mermaid
flowchart LR
    A[Quy mô & Hạng CH A/B/C] --> Y[Doanh số thuần Cửa hàng]
    B[Tần suất & Chất lượng Viếng thăm] --> Y
    C[Tồn kho NPP / Hết hàng] --> Y
    D[Chương trình TP01 / TP02] --> Y
    E[Mùa vụ Tết / Hè / Tựu trường] --> Y
    A -. Thiên lệch chọn mẫu .-> D
    F[Khu vực Thành thị / Nông thôn] -. Gây nhiễu .-> D
    F -. Ảnh hưởng tải tuyến .-> B
```

## 3. Bảng Kế hoạch Phân tích 8 Câu hỏi Kinh doanh (Q1–Q8)
| Mã | Câu hỏi kinh doanh | Phương pháp & Kiểm định dự kiến | Phụ trách |
|---|---|---|---|
| **Q1** | Doanh số kênh truyền thống thay đổi thế nào theo NPP, khu vực, loại CH, ngành hàng và mùa vụ trong 2 năm? | Phân rã chuỗi thời gian (2024–2025), đối chiếu lịch Tết/Hè/Tựu trường, kiểm định khác biệt theo nhóm & phân phối lệch phải. | TV4 (Vân Anh) & TV1 (Trang) |
| **Q2** | Cửa hàng chia thành những nhóm nào theo quy mô, cơ cấu ngành hàng, tần suất đặt hàng, tiềm năng? Mỗi nhóm phục vụ ra sao? | Phân nhóm K-Means + Gaussian Mixture Model (GMM) trên dữ liệu sạch, kiểm định ổn định Bootstrap (ARI, Jaccard). | TV3 (Bắc) |
| **Q3** | 7 nhận định trong Mục 3 đúng hay sai, đúng đến mức nào (Được ủng hộ / Bị bác bỏ / Chưa đủ dữ liệu)? | Kiểm định giả thuyết thống kê, hồi quy/PSM+DiD, chuỗi tồn kho NPP07, Entity Resolution đa NPP. | TV4 (Vân Anh) & TV3 (Bắc) |
| **Q4** | Viếng thăm thực tế so với kế hoạch ra sao theo NVBH, NPP? Thiếu viếng thăm làm mất bao nhiêu doanh số? Tải tuyến ảnh hưởng thế nào? | Chuẩn hóa lịch T2–T7, hồi quy tỷ lệ đạt theo km/ngày & số CH, mô hình Fixed Effects cửa hàng ước lượng mất doanh số kèm KTC 95%. | TV4 (Vân Anh) & TV3 (Bắc) |
| **Q5** | Chương trình trưng bày 2025 (TP02) thực sự tăng doanh số bao nhiêu sau khử thiên lệch? Thành thị vs Nông thôn khác gì? | PSM (|SMD| < 0,1) + DiD theo tháng + Event Study + Placebo 01/07/2024 + phân tích tỷ lệ ảnh display_photo_ok & biên lợi nhuận hòa vốn. | TV3 (Bắc) |
| **Q6** | Có bất thường tồn kho NPP ảnh hưởng doanh số không? Có cửa hàng bị trùng mã, trùng NPP không? | Liên kết distributor_stock_daily với order_lines (trọng tâm NPP07 Tiền Giang); Entity Resolution Haversine + RapidFuzz (50m/100m/200m). | TV2 (Hà) & TV4 (Vân Anh) |
| **Q7** | Chương trình tích lũy H2/2024 (TP01) có hiệu quả ròng hay chỉ kéo trước doanh số (Forward Buying) từ Q1/2025? | DiD 3 giai đoạn (Pre H1/2024 – During H2/2024 – Post Q1/2025) trên nhóm ghép cặp PSM, tách chiết khấu để không tính trùng. | TV3 (Bắc) |
| **Q8** | Đề xuất tần suất viếng thăm theo nhóm, điều chỉnh tuyến và 4–5 hành động ưu tiên kèm tác động & chi phí? | Đường cong doanh số theo khoảng cách tuần viếng thăm + mô phỏng tái phân bổ trong biên chế 86 NVBH + mô phỏng What-if. | TV5 (Linh) & TV1 (Trang) |

## 4. 7 Nhận định Mục 3 cần Kiểm chứng (Không mặc nhiên chấp nhận)
1. Trưởng phòng Trade Marketing: “Chương trình trưng bày rất hiệu quả: cửa hàng tham gia bán gấp đôi cửa hàng không tham gia. Nên mở rộng ra toàn quốc.”
2. Giám đốc Vùng: “Nhân viên của tôi viếng thăm đủ 100% kế hoạch. Doanh số thấp là do thị trường.”
3. Trưởng phòng Kế hoạch: “Bỏ qua một lần viếng thăm không sao, tuần sau cửa hàng sẽ đặt bù gấp đôi.”
4. Giám đốc Nhà phân phối NPP07: “Doanh số sữa chua giảm năm 2025 là do người tiêu dùng ở Tiền Giang chuyển sang thương hiệu khác.”
5. Trưởng phòng Kênh: “Mỗi cửa hàng chỉ có một mã và một nhà phân phối phụ trách, không có chuyện trùng.”
6. Trưởng phòng Tài chính: “Chương trình tích lũy doanh số nửa cuối 2024 tăng doanh số, nên là chương trình có lời.”
7. Giám đốc Khối: “Tôi chỉ muốn biết nên đầu tư thêm nhân viên, chương trình hay nhà phân phối nào, ở đâu.”

## 5. Bảng Định nghĩa Công thức KPI Chuẩn hóa (Nhất quán BG1–BG7)
| Chỉ số (KPI) | Công thức chuẩn | Quy ước xử lý trường hợp biên |
|---|---|---|
| **Doanh thu thuần (Net Revenue)** | `SUM(qty * unit_price_clean * (1 - discount_pct / 100))` | Đã sửa lỗi unit_price ×10; bao gồm dòng trả hàng (qty < 0) trừ vào thuần và tách riêng cột return_vnd để đối chiếu. |
| **Viếng thăm kế hoạch kỳ vọng (Expected Visits)** | `Hằng tuần = 1,0 lượt/tuần; 2 tuần/lần = 0,5 lượt/tuần (tính từ tuần đầu sau register_date)` | Tuần làm việc chuẩn hóa Thứ Hai – Thứ Bảy (ISO week Monday); quy ước nhất quán toàn bộ nhóm từ BG1 đến BG7. |
| **Tỷ lệ viếng thăm đạt kế hoạch (Visit Compliance %)** | `100% * SUM(actual_visits) / SUM(expected_visits)` | Dùng trên cấp NVBH/NPP/toàn hệ thống sau khi loại trùng visit_id. |
| **Tải tuyến (Route Workload)** | `Số lượt thăm kế hoạch/tuần của NVBH & quãng đường route_km_per_day` | Dùng làm biến kiểm soát khi so sánh hiệu suất giữa các NVBH. |
| **Tỷ lệ hết hàng tại kho NPP (Stockout Rate %)** | `100% * AVG(stockout_flag_clean)` | Chuẩn hóa mâu thuẫn closing_stock_units == 0 <=> stockout_flag == 1. |
| **Hiệu quả nhân quả chương trình (ATT — PSM + DiD)** | `(Y_treat,post - Y_treat,pre) - (Y_ctrl_matched,post - Y_ctrl_matched,pre)` | Ghép cặp trên đặc trưng tiền can thiệp (2024), yêu cầu |SMD| < 0,1 mọi biến & Placebo p > 0,05, SE cụm theo cửa hàng. |

## 6. Tự phản biện Kế hoạch Phân tích (Phát hiện lỗ hổng trước khi chạy dữ liệu)
- Lỗ hổng 1 (Tết 2025 rơi vào 29/01/2025, sớm hơn 12 ngày so với Tết 2024): Nếu chỉ so tháng 01/2025 vs 01/2024 sẽ phóng đại doanh số đầu năm và méo phân tích TP01 -> Đã bổ sung biến kiểm soát lịch Tết và dùng DiD với nhóm đối chứng cùng lịch mùa vụ.
- Lỗ hổng 2 (Đơn vị giá ×10 & hàng trả lại qty < 0): Nếu tính thẳng doanh thu trước làm sạch sẽ thổi phồng doanh số hàng trăm tỷ -> Khóa cứng Gate 2 (BG3) sửa giá trước mọi phép tính.
- Lỗ hổng 3 (Cửa hàng trùng liên NPP): Nếu không gộp mã trước khi ghép cặp PSM/DiD, cùng một cửa hàng vật lý có thể vừa nằm ở nhóm tham gia vừa ở nhóm đối chứng (vi phạm SUTVA) -> Bắt buộc chạy Entity Resolution trước BG4.
- Lỗ hổng 4 (Thiếu biên lợi nhuận gộp thực tế từng SKU): Không thể kết luận tuyệt đối lời/lỗ bằng một con số biên duy nhất -> Trình bày điểm hòa vốn biên lợi nhuận (breakeven margin) và phân tích độ nhạy ở 15% / 20% / 25% / 30%.