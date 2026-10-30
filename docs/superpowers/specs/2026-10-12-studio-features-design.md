# Studio: Nhân vật, Dự án, Mẫu prompt + Người mẫu, Hàng đợi + ghép nâng cao

Người dùng chọn 2026-10-12 ("build cho xong hết"), giao diện Noel xanh đậm đã commit (ca43118).

## Dữ liệu
`engine/studio-store.js` — `userData/studio.json` + ảnh chép vào `userData/studio-images/`:
- `projects: [{id, name, paused}]` (luôn có `default` "Mặc định", không xoá được), `current` (id dự án đang mở).
- `characters: [{id, name, images: [path ≤3]}]`
- `templates: [{id, name, text}]`
- `model: {on, images: [path ≤3]}` — người mẫu cố định, gắn vào mọi task khi bật.
- `rotate: {on, images: [path ≤20], idx}` — ảnh luân phiên, mỗi task lấy 1 ảnh kế tiếp; `idx` lưu lại.
- Ảnh thêm vào: chép vào studio-images (đường dẫn gốc bị xoá/di chuyển không hỏng). Ảnh bị bỏ khỏi danh sách → xoá file chép.

## Task
- `task.project` (mặc định = dự án đang mở lúc gửi; API/CRM cũng vào dự án đang mở). Task cũ không có → `default`.
- Pool bỏ qua task `queued` của dự án đang **Tạm dừng** (task đang chạy vẫn chạy tiếp).
- Xoá dự án: huỷ + xoá task của dự án đó (file đã tải giữ nguyên), về `default`.

## Ghép ảnh cho mỗi prompt (`ui/compose.js`, thuần, test bằng node)
Thứ tự: người mẫu (nếu bật) → nhân vật có tên xuất hiện trong prompt (không phân biệt hoa thường, khớp nguyên từ) → 1 ảnh luân phiên (nếu bật) → ảnh tham chiếu (Dùng chung/Ghép cặp). Bỏ trùng, cắt còn 6, báo nếu bị cắt.

## Giao diện
- Thanh trên: chọn dự án + nút "Dự án" mở hộp quản lý (thêm, đổi tên, tạm dừng, xoá).
- Tab mới **Tư liệu**: Nhân vật, Mẫu prompt, Người mẫu cố định, Ảnh luân phiên.
- Studio soạn lệnh: chọn mẫu (chèn vào prompt), "Lưu làm mẫu", 2 công tắc Người mẫu / Ảnh luân phiên, dòng "Nhân vật nhận ra".
- Hàng đợi: chỉ task của dự án đang mở; ô tìm, lọc trạng thái, "Chọn lỗi", "Chọn chưa chạy"; Chọn tất cả = các dòng đang hiện.
- Thư viện: lọc theo dự án (file của task thuộc dự án).
- Hộp **Ghép video** (Studio + Thư viện): danh sách ↑↓ đổi thứ tự, bỏ khỏi danh sách, tên file ra, thanh %.

## Ghép (`engine/merge.js`)
`safeName(dir, name)`: bỏ ký tự cấm, thêm `.mp4`, trùng thì `-2`, `-3`. Tiến độ: ffprobe lấy tổng thời lượng, ffmpeg `-progress pipe:1` → `out_time_us`/tổng. Không có ffprobe → không có % (vẫn ghép).

## Ngoài phạm vi
Pill hạn mức tuần, thanh nhật ký, proxy, tour.
