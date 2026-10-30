# Plan: Dây chuyền sản xuất video (Muse Studio Pro)

Mục tiêu: biến app từ "1 người bấm, 1 hàng đợi" thành dây chuyền chạy liên tục, kiểu dashboard tham khảo
(Account pool · Lấy Cookie · Lịch sử task · Thư viện media · Test API · Tài liệu tích hợp).

## Hiện trạng (đã đọc code)

| Thành phần | Hiện có | Giới hạn |
|---|---|---|
| Hàng đợi | `runQueue` trong `ui/app.js` (renderer) | Chạy tuần tự, mất khi đóng/reload app, không lưu lịch sử |
| Worker Muse | 1 `BrowserWindow`, partition `persist:muse-session` | 1 tài khoản, 1 video tại 1 thời điểm |
| Gửi prompt | `executePromptOnMuse` + `new-muse-chat` (main.js) | Không có trạng thái task, không retry |
| Nhận video | `will-download` + `startVideoScanner` → `~/Movies/MuseStudioPro` | Không gắn video về đúng task |
| API ngoài | `engine/crm-server.js` 127.0.0.1:48900: `/api/status`, `/api/render`, `/api/videos` | Trả `jobId` giả, không tra được trạng thái |
| Nguồn nội dung | Ladi → `product-ai.js` → 3 kịch bản | Nhập từng URL bằng tay |
| Đầu ra | merge ffmpeg, đăng FB Reels | Bấm tay |

## Kiến trúc đích

```
Nguồn task ──► Task store ──► Scheduler ──► Worker pool (1 worker / tài khoản) ──► Hậu kỳ ──► Đầu ra
(UI, API,      (JSON file,    (chọn tài     (mỗi worker = 1 partition +          (gắn video  (Thư viện,
 CSV Ladi,      trạng thái)    khoản rảnh)    1 cửa sổ ẩn + sub-chat riêng)        vào task,   FB, webhook)
 Telegram)                                                                          merge)
```

Trạng thái task: `queued → processing → succeeded | failed` (+ `retrying`, `cancelled`).
Mỗi task: `id, type, prompt, images[], accountId, attempts, createdAt, startedAt, finishedAt, duration, files[], error, source, pipelineId`.

## Tiến độ (09/10/2026)

- GĐ0: đã đo từ log (không tốn lượt): 1 cảnh 10s ≈ 1,5 phút; video ghép 30s 2–9 phút; gắn ảnh qua `input[type=file]` ổn định. Mục 2, 3, 4, 7 cần chạy thử thật trên Muse (tốn lượt) — chờ người dùng đồng ý.
- GĐ1–GĐ3: xong cho 1 tài khoản (`engine/task-store.js`, runner trong `main.js`, tab Lịch sử task, API v1 có khoá). Webhook, nhập `ladiUrl` qua API: chưa làm.
- GĐ4, GĐ5: chưa bắt đầu.

## Giai đoạn 0 — NGHIÊN CỨU (làm trước, không code tính năng)

Trả lời bằng số đo thật, mỗi câu 1 dòng kết luận:

1. **Thời gian 1 video** trên 1 tài khoản (đơn cảnh / ghép 3 cảnh). Ảnh tham khảo: 60–115s/video.
2. **Song song trên 1 tài khoản**: mở 2 sub-chat cùng lúc có render song song không, hay Muse xếp hàng / báo lỗi?
3. **Hạn mức**: mỗi tài khoản được bao nhiêu video/ngày, có reset không, Muse báo gì khi hết (để detect `failed: quota`).
4. **Nhiều partition trong 1 app**: 2–3 cửa sổ ẩn đăng nhập 2–3 tài khoản khác nhau chạy cùng lúc có ổn không (RAM, CPU, `backgroundThrottling`).
5. **Gắn video về task**: hiện bắt `will-download` chung — cần xác định video nào thuộc sub-chat nào (theo thread id trong URL?).
6. **Lỗi thường gặp & cách nhận diện**: bị đăng xuất, prompt bị từ chối, treo không ra video, tải lỗi.
7. **Điều khoản Muse**: dùng nhiều tài khoản xoay vòng có vi phạm ToS / bị khoá không → quyết định pool lớn hay nhỏ.

Đầu ra GĐ0: bảng số liệu + quyết định "tối đa N tài khoản, mỗi tài khoản M task song song".

## Giai đoạn 1 — Task engine ở main process (nền móng)

- Chuyển hàng đợi từ renderer sang main: `engine/task-store.js` (đọc/ghi `tasks.json` trong userData) + `engine/scheduler.js`.
- Mỗi lần render = 1 task có trạng thái thật; app tắt/mở lại vẫn còn, task `processing` dở thì thành `failed` (không tự chạy lại để tránh tốn lượt 2 lần).
- Không retry tự động (mỗi lần thử = 1 lượt Muse); có nút Thử lại. Chưa đăng nhập → hàng đợi tạm dừng, đăng nhập xong tự chạy tiếp.
- Gắn file video tải về đúng task (dựa kết quả nghiên cứu mục 5).
- UI hàng đợi hiện tại đọc từ store qua IPC thay vì tự giữ state.

## Giai đoạn 2 — Lịch sử task + Thư viện media (UI)

- Tab **Lịch sử task**: bảng như ảnh (ID, loại, prompt, trạng thái, thời gian, tạo lúc, kết quả/lỗi, Xoá), lọc theo trạng thái, nút Làm mới / Xoá hết / Chạy lại.
- Tab **Thư viện**: dùng `get-library-videos` sẵn có, thêm liên kết ngược về task + nút đăng FB / ghép.

## Giai đoạn 3 — API v1 + Test API + Tài liệu

Mở rộng `crm-server.js` (giữ 127.0.0.1, thêm API key):
- `POST /api/v1/tasks` (prompt / hoặc `ladiUrl` + style) → `{id, status:"queued"}`
- `GET /api/v1/tasks?status=` · `GET /api/v1/tasks/:id` · `DELETE /api/v1/tasks/:id`
- `GET /api/v1/tasks/:id/file` tải video
- Webhook tuỳ chọn khi task xong.
- Tab **Test API** (gửi thử trong app) + tab **Tài liệu tích hợp** (ví dụ curl).

## Giai đoạn 4 — Account pool (chỉ làm nếu GĐ0 cho phép)

- Mỗi tài khoản = 1 partition `persist:muse-acc-<id>` + 1 worker ẩn riêng.
- Tab **Account pool**: thêm tài khoản → mở cửa sổ đăng nhập riêng (người dùng tự đăng nhập), hiện trạng thái: Đã đăng nhập / Hết hạn / Hết quota / Đang chạy, số video hôm nay.
- Scheduler chọn tài khoản rảnh, còn quota; tài khoản lỗi tự tạm nghỉ.
- "Lấy Cookie" = kiểm tra & làm mới phiên đăng nhập, **không** xuất/nhập cookie ra ngoài.

## Giai đoạn 5 — Pipeline tự động

- Nhập hàng loạt: dán danh sách URL Ladi / CSV → mỗi URL tạo N task (3 kịch bản × style).
- Chuỗi tự động: Ladi → kịch bản → render → ghép → (tuỳ chọn) đăng FB theo lịch, có bước duyệt tay trước khi đăng.
- (Tuỳ chọn) Bot Telegram: gửi URL vào bot → nhận video về.

## Thứ tự & rủi ro

GĐ0 → GĐ1 → GĐ2 → GĐ3 là lõi, chạy được với 1 tài khoản. GĐ4 phụ thuộc kết quả GĐ0 (song song, quota, ToS).
Rủi ro chính: Muse đổi giao diện làm hỏng automation (cần selector tập trung 1 chỗ + task fail rõ lý do), tài khoản bị khoá khi chạy nhiều, máy Mac quá tải khi nhiều worker.
