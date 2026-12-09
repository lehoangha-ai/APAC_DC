# ACTIVITY LOG — dấu vết file trong phần việc calsheet

Ghi theo file. Ngày theo giờ máy. `trong repo` nghĩa là revert được bằng git. `ngoài repo` cần gỡ thủ công theo cột "Gỡ".

## Trong repo `/Users/hale/dev/APAC_DC`

| Ngày | File | Hành động | Thay đổi | Trong repo | Gỡ / revert |
|---|---|---|---|---|---|
| 2026-12-08 | `calsheet/index.html` | sửa | 872d399 | có | `git revert 872d399` |
| 2026-12-08 | `calsheet/index.html` | sửa | d7a55e1 | có | `git revert d7a55e1` |
| 2026-12-09 | `calsheet/index.html` | sửa | 41fc107 | có | `git revert 41fc107` |
| 2026-12-09 | `calsheet/tracking/` | tạo thư mục | chưa commit | có | xóa thư mục, không cần git |
| 2026-12-09 | `calsheet/tracking/README.md`, `CHANGE_LOG.md`, `changes/*.md` | tạo | chưa commit | có | xóa file |

## Ngoài repo

| Ngày | Đường dẫn | Hành động | Mục đích | Gỡ |
|---|---|---|---|---|
| 2026-12-09 | `/Users/hale/.claude/skills/dc-peer-review/SKILL.md` | tạo | skill peer review | xóa thư mục `dc-peer-review` |
| 2026-12-09 | `/Users/hale/.claude/skills/dc-peer-review/references/rubric.md` | tạo | rubric 32 mục | cùng thư mục trên |
| 2026-12-09 | `/Users/hale/Library/CloudStorage/GoogleDrive-lehoangha.sol@gmail.com/My Drive/Obsidian_HaLe/00_Inbox/261209_DataShieldDC-CalSheet-Submittal-Checklist.md` | tạo | checklist trước khi gửi | xóa file trong vault |
| 2026-12-09 | `…/Obsidian_HaLe/00_Inbox/261209_DataShieldDC-Review-Lessons-Register.md` | tạo | sổ bài học | xóa file trong vault |
| 2026-12-09 | `…/Obsidian_HaLe/00_Inbox/261209_Review-DataShieldDC-Latest-Export-2026-12-08.md` | tạo | bản ghi review báo cáo mới nhất | xóa file trong vault |
| 2026-12-09 | `…/My Drive/A_APAC_DC/00_Inbox/APAC_DC/calsheet/index.html` | ghi đè | copy P0 vào bản Drive (bản này không có git, dễ lệch với repo) | khôi phục từ `git show 41fc107:calsheet/index.html`, hoặc xóa bản copy |
| 2026-12-08 | `/Users/hale/Downloads/DataShieldDC_Report__Project_Name__2026-12-08_115832.html` | tạo (test xuất) | kiểm tra xuất báo cáo | xóa thủ công |
| 2026-12-08 | `/Users/hale/Downloads/DataShieldDC_Report__Project_Name__2026-12-08_120020.html` | tạo (test xuất) | báo cáo được review | xóa thủ công; đây là file review ở bản ghi vault |

Lưu ý: bản copy trên Drive và bản trong repo là hai nguồn. Nên giữ repo làm nguồn duy nhất.
