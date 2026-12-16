# BG8 — BỘ 4 SƠ ĐỒ LUỒNG XỬ LÝ VẬN HÀNH & MÔ PHỎNG 2 KỊCH BẢN DỮ LIỆU THẬT
**Dự án:** Vinamilk (`VNM-GT-DA-07`) | **Phụ trách:** Thành viên 5 (Nguyễn Thị Khánh Linh) | **Ngày xuất:** 2026-12-15T23:49:39

## Sơ đồ 1 — Luồng dữ liệu tổng thể từ 9 hệ thống nguồn đến Dashboard & AI Agent
```mermaid
flowchart LR
    S1[("9 Tệp CSV Nguồn\n(DMS / ERP / Kho NPP\n3,84 triệu dòng)")] --> P1["Bước 1: Nạp & Kiểm định\nUTF-8, Header, PK->FK"]
    P1 --> G1{"Đạt Gate 1\n& HITL?"}
    G1 -- "Không" --> E1["Cảnh báo Đỏ &\nTrả lại bộ phận IT"]
    G1 -- "Có" --> P2["Bước 2: Làm sạch 5 Chiều\n& Entity Resolution 100m"]
    P2 --> Q1[("Kho Cách ly\nQuarantine CSV")]
    P2 --> DM[("Data Mart Chuẩn\noutlet_week_panel.parquet\n(Single Source of Truth)")]
    DM --> G0{"Gate 0:\n0 FK mồ côi &\nLệch DT = 0?"}
    G0 -- "Không" --> E2["Dừng Pipeline &\nGửi Cảnh báo Kỹ sư DL"]
    G0 -- "Có" --> M1["Bước 3: Mô hình BG4\nPSM+DiD, Clustering, Route Sim"]
    DM --> DB["Dashboard Điều hành\n3 Trang (BG6)"]
    M1 --> DB
    DM --> AG["AI Agent Trợ lý\nGiám sát (BG7)"]
    M1 --> AG
```

## Sơ đồ 2 — Flowchart Quy trình Vận hành Hằng tuần (có nhánh Lỗi dữ liệu & nhánh HITL)
```mermaid
flowchart TD
    ST(["Bắt đầu chu kỳ tuần T2–T7"]) --> A1["Lập tuyến viếng thăm tuần\ntheo Phân nhóm BG4 & Tải tuyến"]
    A1 --> A2["86 NVBH viếng thăm cửa hàng\nCheck-in GPS, chụp ảnh TP02"]
    A2 --> A3["Ghi đơn hàng trên DMS\n& Đồng bộ tồn kho 12 kho NPP"]
    A3 --> D1{"Kiểm tra dữ liệu tự động:\nTrùng ID, Giá ×10, Giây/Phút?"}
    D1 -- "Phát hiện lỗi" --> H1["Tách dòng lỗi vào Quarantine\n& Chuyển người kiểm tra HITL"]
    H1 --> D2{"HITL phê duyệt\nquy tắc sửa?"}
    D2 -- "Chưa" --> A3
    D2 -- "Đã duyệt" --> A4["Cập nhật Data Mart tuần\n& Tính KPI Viếng thăm / Tồn kho"]
    D1 -- "Sạch" --> A4
    A4 --> D3{"Kho NPP có SKU\nhết hàng > 5%?"}
    D3 -- "Có" --> AL["Kích hoạt Cảnh báo Kho NPP\ncho Giám sát Bán hàng"]
    D3 -- "Không" --> RP["Xuất Báo cáo & Dashboard Tuần\ncho Ban Giám đốc"]
    AL --> RP
    RP --> EN(["Kết thúc chu kỳ tuần"])
```

## Sơ đồ 3 — Flowchart Xử lý 1 Câu hỏi của AI Agent (Kiến trúc 3 lớp & nhánh Từ chối)
```mermaid
flowchart TD
    Q(["Giám sát đặt câu hỏi tiếng Việt"]) --> L1{"Lớp 1: Guardrail Mục 10\n(PII, Kỷ luật NV, Hợp đồng,\nThị phần, Ngoại suy)?"}
    L1 -- "Vi phạm / Ngoài phạm vi" --> REF["Từ chối lịch sự + Giải thích\nquy định bảo mật / phạm vi"]
    REF --> LOG[("Ghi Audit Log\nagent_audit_log.jsonl")]
    L1 -- "Hợp lệ" --> RT["Định tuyến công cụ truy vấn\n(Metric / Compare / Program / Route)"]
    RT --> L2["Lớp 2: Thực thi DuckDB / Python\ntrên Parquet sạch & bg4_results.json"]
    L2 --> CHK{"Có dữ liệu khớp\ntrong phạm vi?"}
    CHK -- "Không" --> NOD["Báo rõ không tìm thấy bản ghi\n(Cấm LLM tự đoán số)"]
    NOD --> LOG
    CHK -- "Có" --> L3["Lớp 3: Diễn giải tiếng Việt qua Gemini\n(Khóa cứng 100% con số từ JSON)"]
    L3 --> ANS["Trả lời kèm Dẫn chứng:\nCon số + Phạm vi + SQL/JSON Trace"]
    ANS --> LOG
    LOG --> END(["Hoàn tất phản hồi"])
```

## Sơ đồ 4 — Sơ đồ Swimlane Quy trình Vận hành Định kỳ (Từ Cảnh báo Hết hàng NPP -> Đo lại Doanh số)
```mermaid
flowchart TB
    subgraph S1["Hệ thống Cảnh báo & Kho NPP"]
      K1(["Phát hiện stockout_flag = 1\nliên tiếp >= 3 ngày tại NPP07"]) --> K2["Gửi cảnh báo SKU Sữa chua\nkèm mức tổn thất ước tính"]
    end
    subgraph S2["Giám sát Bán hàng (Sales Supervisor)"]
      K2 --> G1["Xác minh tồn kho thực tế\nvà điều phối bổ sung hàng kho NPP07"]
      G1 --> G2["Cập nhật danh sách SKU tạm thiếu\nvà chỉ thị điều chỉnh trọng tâm tuyến"]
    end
    subgraph S3["Nhân viên Bán hàng (86 NVBH)"]
      G2 --> N1["Ưu tiên thăm lại CH Trọng điểm\nngay khi hàng về kho NPP07"]
      N1 --> N2["Tư vấn đơn bù & kiểm tra trưng bày"]
    end
    subgraph S4["Cửa hàng Bán lẻ (Kênh GT)"]
      N2 --> C1["Đặt hàng bổ sung Sữa chua\n& trưng bày đạt chuẩn"]
    end
    subgraph S5["Hệ thống BI & Đánh giá Hậu kiểm"]
      C1 --> B1["Cập nhật Dashboard Trang 2\n& Đo lại doanh số sau 2–4 tuần"]
      B1 --> B2(["Đóng cảnh báo khi stockout < 2%"])
    end
```

## Mô phỏng 2 Kịch bản bằng Dữ liệu thật & Điểm dễ hỏng khi Vận hành Định kỳ
### Kịch bản 1 (Bình thường) — Chu kỳ tuần cửa hàng đô thị CH00003 (NPP01 TP.HCM) & NV006
Cửa hàng ẩn danh `CH00003` (Thành thị, Quán giải khát, Hạng B, thuộc `NPP01` TP.HCM) nằm trong lịch thăm hằng tuần của `NV006`. Đầu tuần dữ liệu viếng thăm (duration = 8 phút), đơn hàng (`order_lines`) và tồn kho `NPP01` vượt qua Gate 1 & Gate 2 (0 lỗi). Data Mart cập nhật đạt 100% kế hoạch tuần, ảnh trưng bày đạt chuẩn góp phần vào hiệu quả TP02 Thành thị (+1,17 triệu VNĐ/CH/tháng). Giám sát hỏi AI Agent về gợi ý tần suất cho `CH00003` -> Lớp 2 truy vấn DuckDB trả về đúng lịch sử và đề xuất giữ tần suất phù hợp.

- **Điểm dễ hỏng & Cơ chế phát hiện:** Điểm dễ hỏng: NVBH quên đồng bộ ảnh trưng bày cuối tuần -> Phát hiện bằng chỉ báo thiếu `display_photo_ok` trên Dashboard Trang 3 trước khi chốt chi trả 300.000 VNĐ/tháng.

### Kịch bản 2 (Ngoại lệ) — Đứt hàng Sữa chua NPP07 Tiền Giang (2025) + Lỗi đơn giá ×10 + Câu bẫy PII
Trong năm 2025, kho `NPP07` (Tiền Giang) có tỷ lệ hết hàng Sữa chua tăng vọt từ 1.90% lên 28.22% (đỉnh tháng 2025-04: 60.5%), kéo doanh thu sữa chua giảm 21.0% (mất 2.74 tỷ VNĐ). Đồng thời lô dữ liệu tuần chứa bản ghi `unit_price` thừa số 0 (nhánh lỗi dữ liệu kích hoạt, tự động chia 10 và báo HITL). Sơ đồ Swimlane kích hoạt cảnh báo đỏ NPP07 gửi Giám sát -> điều phối bổ sung hàng -> NVBH ưu tiên thăm lại CH Trọng điểm -> Dashboard đo phục hồi. Khi quản lý hỏi SĐT chủ CH01234 qua AI Agent -> Nhánh từ chối Lớp 1 chặn ngay lập tức theo Mục 10.

- **Điểm dễ hỏng & Cơ chế phát hiện:** Điểm dễ hỏng định kỳ nhất: (1) Thay đổi định dạng ngày/đơn giá từ ERP NPP làm lệch tổng doanh thu -> Phát hiện ngay bởi kiểm tra tự động Gate 0 (`unit_price / list_price > 5` & `diff_rev != 0`); (2) Trùng mã cửa hàng mới tạo liên NPP -> Phát hiện hàng tháng bằng job Entity Resolution 100m.
