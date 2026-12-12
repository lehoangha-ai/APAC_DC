# STATUS — calsheet (cập nhật 2026-12-09)

Trạng thái theo commit `720795d` (origin/main). Chi tiết thay đổi trong `CHANGE_LOG.md`.

## 1. Đã làm xong và đã live
- Verdict tổng hợp đủ mọi factor: Step 1, C955 product, 5 kiểm tra, fn, sign-off (CHG-20261208-002).
- Fn lấy từ sheet Modal của RSAP (CHG-20261208-002).
- Step 3 khóa theo Step 1–2; Step 2 Mini-App là nguồn profile duy nhất (CHG-20261208-002).
- Báo cáo: có bản vẽ Step 2 và tên file có giờ (CHG-20261208-001, -002).
- P0: Step 5 theo verdict; ứng suất cho phép = min(bảng quốc gia, φ·Fy) (CHG-20261209-001).
- P0: kiểm tra đơn vị RSAP từ tiêu đề cột (CHG-20261209-001).
- Thư mục tracking (CHG-20261209-002).

## 2. Đã có nhưng chưa kiểm chứng
- Import RSAP thật với các thay đổi P0 và sheet Modal: chưa chạy.
- Xuất báo cáo sau P0: chưa xem trên trình duyệt với báo cáo mới.
- Engine Python RSAP 2026 (`s2BuildPyEngine`): chưa đối chiếu với Robot COM API.

## 3. Còn mở — ưu tiên
| # | Mục | Nguồn | Trạng thái |
|---|---|---|---|
| 1 | Báo cáo mới nhất: DL2 âm, dòng ứng suất trong báo cáo, sign-off trùng vai trò, L/240 hay L/480 | Review 2026-12-08 | Chờ bạn trả lời |
| 2 | Nguồn giới hạn bu-lông (3,700 / 2,850 / 1,200 N) | Checklist A4 | ❌ |
| 3 | Datasheet board stress 2.2 MPa (MOR) | Checklist A5 | ❌ |
| 4 | Tổ hợp tải theo quốc gia; uplift 0.9D + 1.0W | Checklist A6, A7 | ❌ |
| 5 | Kiểm tra neo ACI 318 Ch. 17; ca,min theo bản vẽ | Checklist C1–C3 | ❌ |
| 6 | Sổ deviation so với spec | Checklist D1–D3 | ❌ |
| 7 | Overstrength 2.0·EQ; key-plan đánh số | Checklist E1, F5 | ❌ |
| 8 | Cảnh báo Eurocode gross (MY/SG); alias Mz; disclaimer "Knauf Vietnam" | Opus 2026-11-20 B-01, C-02, E-03 | ❌ |
| 9 | Xác nhận 2 bài học mới P-01, P-02 | Review 2026-12-08 | Chờ bạn xác nhận |

## 4. Tài liệu và công cụ
- Skill `dc-peer-review`: đã chạy một lần trên báo cáo mới nhất. Bản ghi nằm trong vault. Chưa chạy lại trên báo cáo khác.
- Checklist và sổ bài học: nằm trong vault `Obsidian_HaLe/00_Inbox`.
- Bản copy calsheet trên Drive (`A_APAC_DC/00_Inbox/APAC_DC/calsheet`) không có git và đã lệch repo. Đề xuất: coi repo là nguồn duy nhất, xóa hoặc đánh dấu bản Drive.

## 5. Đề xuất sắp xếp calsheet (chưa làm)
`data/`, `docs/`, `legacy/` — chỉ tạo khi bạn đồng ý. `index.html` giữ nguyên đường dẫn.
