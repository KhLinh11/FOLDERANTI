# BG6 — HƯỚNG DẪN SỬ DỤNG DASHBOARD ĐIỀU HÀNH 3 TRANG & ĐỐI SOÁT KPI
**Đường dẫn truy cập trực tiếp:** `http://localhost:8000` (Bước 4 — Dashboard Điều hành 3 Trang) | **Phụ trách:** Thành viên 4 (Vân Anh)

## 1. Mục đích & Quyết định cho từng trang (Phỏng vấn người dùng giả định)
1. **Trang 1 — Viếng thăm Kế hoạch – Thực tế theo Nhân viên:** Dành cho Giám sát Bán hàng & GĐ Vùng. Trong vòng **< 2 phút**, người dùng nhận diện ngay 10 nhân viên ẩn danh có tỷ lệ đạt thấp nhất, đối chiếu tải tuyến (`km/ngày`) và doanh số bị ảnh hưởng để tái cân bằng tuyến (tuyệt đối không dùng để kỷ luật cá nhân).
2. **Trang 2 — Doanh số, Trả hàng & Hết hàng theo Nhà phân phối:** Dành cho Quản lý NPP & Chuỗi cung ứng. Tách biệt biểu đồ doanh thu thuần theo tháng và biểu đồ tỷ lệ hết hàng (`stockout_flag = 1`, tuân thủ luật cấm Dual-axis), làm nổi bật tình trạng đứt hàng Sữa chua tại **NPP07 (Tiền Giang)** và tách bạch hàng trả lại (`qty < 0`).
3. **Trang 3 — Hiệu quả Chương trình có Đối chứng:** Dành cho Trade Marketing & Ban Giám đốc. Đối lập trực diện so sánh ngây thơ với kết quả **PSM + DiD** (Thành thị vs Nông thôn + tỷ lệ ảnh trưng bày `display_photo_ok`) và hiệu ứng kéo trước `TP01` để chấm dứt quyết định mở rộng sai lệch.

## 2. Bộ lọc Đồng bộ 8 Chiều & Khu vực Độ tin cậy
- Hỗ trợ lọc đồng bộ theo: **Năm (2024–2025), Vùng, 12 NPP, Thành thị/Nông thôn, Loại cửa hàng, Hạng (A/B/C), Phân nhóm cửa hàng (4 nhóm BG4), Ngành hàng (8 danh mục)**.
- Khu vực **Độ tin cậy** hiển thị trực tiếp trạng thái Gate 0, số mã gộp trùng 100m (`617`), `max |SMD|` (`0,0459`), `Placebo p` (`0,2639`), và `Bootstrap ARI` (`0,992`).

## 3. Bảng Đối soát 7 Chỉ số Trọng yếu (Dashboard BG6 vs Báo cáo BG5 — Sai lệch = 0)
| Chỉ số trọng yếu | Báo cáo BG5 | Dashboard BG6 | Sai lệch | Trạng thái |
|---|---:|---:|---:|---|
| 1. Tổng Doanh thu thuần (2024–2025) | 2,116.35 tỷ VNĐ | 2,116.35 tỷ VNĐ | `0` | Khớp 100% |
| 2. Tổng Cửa hàng chuẩn hóa (100m) | 15,003 | 15,003 | `0` | Khớp 100% |
| 3. Tổng Lượt viếng thăm sạch | 1,039,010 | 1,039,010 | `0` | Khớp 100% |
| 4. Tỷ lệ đạt kế hoạch viếng thăm (%) | 85.09% | 85.09% | `0` | Khớp 100% |
| 5. Tổng Giá trị hàng trả lại (qty < 0) | 1.66 tỷ VNĐ | 1.66 tỷ VNĐ | `0` | Khớp 100% |
| 6. TP02 ATT Thành thị (PSM+DiD / CH / tháng) | 1.17 triệu VNĐ | 1.17 triệu VNĐ | `0` | Khớp 100% |
| 7. TP02 ATT Nông thôn (PSM+DiD / CH / tháng) | 181,630 VNĐ | 181,630 VNĐ | `0` | Khớp 100% |

## 4. Ghi nhận Thử nghiệm Người dùng 10 phút & Chỉnh sửa Giao diện
- *Phát hiện khi thử nghiệm:* Người dùng dễ hiểu nhầm tỷ lệ hết hàng và doanh thu khi đặt chung một biểu đồ 2 trục tung; đồng thời hay nhầm kết quả so sánh thô của TP02 là tăng trưởng thật.
- *Chỉnh sửa đã áp dụng:* Tách riêng hoàn toàn 2 biểu đồ trên Trang 2 (cấm Dual-axis), giữ trục bar chart bắt đầu từ `0`, thêm Action Title nêu rõ kết luận và đặt bảng cảnh báo hiểu lầm ngay Trang 3.