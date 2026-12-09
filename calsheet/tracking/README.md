# Tracking — calsheet

Thư mục theo dõi thay đổi của calsheet. Mỗi thay đổi có một file trong `changes/`, một dòng trong `CHANGE_LOG.md`, và các file đã đụng tới được ghi trong `ACTIVITY_LOG.md`.

## Cấu trúc
- `CHANGE_LOG.md`: danh sách tất cả thay đổi, mới nhất ở trên. Đây là chỉ mục.
- `changes/CHG-YYYYMMDD-NNN.md`: chi tiết từng thay đổi (lý do, file, commit, kiểm tra, cách revert).
- `ACTIVITY_LOG.md`: dấu vết theo file, gồm cả file ngoài repo.
- `reviews/`: liên kết tới các bản ghi peer review (lưu trong vault, không lưu ở đây).

## Quy ước
- Mã thay đổi: `CHG-` + ngày + số thứ tự trong ngày.
- Mỗi thay đổi đi kèm đúng một commit. Ghi hash commit vào file chi tiết ngay sau khi commit.
- Chưa commit thì ghi trạng thái `PENDING COMMIT`. Không ghi hash giả.
- Không sửa file chi tiết của thay đổi đã đóng. Nếu cần sửa, tạo thay đổi mới.

## Cách revert
Thứ tự quan trọng: revert thay đổi mới nhất trước.

```bash
cd /Users/hale/dev/APAC_DC
git log --oneline -- calsheet/index.html        # tìm commit cần revert
git revert <hash>                                # tạo commit đảo ngược, an toàn khi đã push
```

Nếu chỉ muốn xem lại file ở một thời điểm, không revert:

```bash
git show <hash>:calsheet/index.html > /private/tmp/index_at_<hash>.html
```

Sau khi revert, cập nhật `CHANGE_LOG.md` với trạng thái `REVERTED by <hash>`. Không xóa dòng cũ.

## Lưu ý
- Các file ngoài repo (skill, vault, bản copy trên Drive) không revert được bằng git. Xem `ACTIVITY_LOG.md` để biết đường dẫn và cách gỡ thủ công.
- `calsheet/index.html` là file GitHub Pages phục vụ tại `/calsheet/`. Không di chuyển file này.
