# AIE · Common Engineering Framework V6

Quy tắc dùng chung cho Dot và Codex. Mục tiêu là tăng số task nghiệm thu thành công trên mỗi 1% quota. Ưu tiên tính đúng đắn và chất lượng trước chi phí và tốc độ.

## Cài đặt

- **Dot** — Dán toàn bộ [Custom Instructions](profiles/dot/instructions.md) vào Dot. gauMilo báo cáo, KANE điều phối. Khi chuyển việc sang Codex, dùng ngay phiên Codex làm KANE.
- **Codex** — Hợp nhất [các khóa cấu hình](profiles/codex/config.toml) vào `~/.codex/config.toml`. Giữ các mục riêng của máy, bỏ `service_tier = "priority"` và chọn Standard. Hợp nhất [hướng dẫn global](profiles/codex/AGENTS.md) vào `~/.codex/AGENTS.md`. Kiểm tra RTK trên máy và mở phiên mới.
- **Repo dự án** — Ghi lệnh build, test, quy tắc nghiệp vụ và phạm vi thay đổi vào AGENTS.md ở repo đó. Kiểm tra các override có thể thay đổi routing. Không cần sao chép toàn bộ framework.

Đây là nguồn quản lý phiên bản. Sau khi cập nhật profile, đồng bộ lại máy và Custom Instructions của Dot. Không đưa cấu hình cá nhân, log phiên hay khóa truy cập lên Git.

## Chọn worker

| Phạm vi | Model | Ví dụ |
|---|---|---|
| Có tiêu chí kiểm tra rõ | Luna 6 Medium | Tương thích CSV cũ, sửa UI theo mẫu |
| Hẹp nhưng cần thêm suy luận | Luna 6 High | Nhiều trường hợp biên đã có đáp án |
| Phức tạp hoặc rủi ro cao | Sol 6.2 Medium / High | Combat, migration, thay đổi nhiều module |
| Cần tư vấn đặc biệt | Astra High | 6.2 trên Dot, 6.3 trên Codex |

KANE dùng Sol 6.2 Medium. Giao từng worker phạm vi file, hành vi cần giữ, ca kiểm thử và đầu ra. Mặc định một worker. KANE kiểm tra diff và chạy test. Review độc lập khi được yêu cầu hoặc rủi ro cao.

## Đo hiệu quả

So sánh trên cùng revision và cùng bộ test. Ghi model thực tế, số lần sửa, tỷ lệ đạt lần đầu, lỗi sau nghiệm thu và usage của cả OC, worker và reviewer. Tách cached input khỏi input mới. Ghi rõ chi phí dùng chung và giả định phân bổ. Một lần sửa công cụ CSV không đủ để đánh giá chất lượng gameplay.
