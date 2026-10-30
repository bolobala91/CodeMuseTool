# Đợt 1 — Lõi Chrome thật + luồng gửi kiểu Meosu

Ngày: 2026-10-12. Trạng thái: chờ duyệt.

## Mục tiêu

Thay cửa sổ Electron ẩn (điền ô chat, bấm nút, quét DOM, hỏi lại khi Muse im) bằng **Chrome thật** do app tự mở,
gửi lệnh qua chính client React của Muse, theo dõi theo `session_id`, tải file qua `fs.raw`.
Đợt 1: **1 tài khoản, chạy lần lượt từng task**. Đa tài khoản = Đợt 2, proxy + dọn chat phụ = Đợt 3.

Thành công khi: task ảnh và task video (từ UI và API v1) chạy hết luồng trên Chrome thật, file đúng dung lượng nằm trong
`~/Movies/MuseStudioPro`, tắt app giữa chừng rồi mở lại thì task chạy dở được theo dõi tiếp.

## Giữ nguyên

`TaskStore` (thêm trường), API v1 cổng 48900, UI (index.html/app.js), hàng đợi job, LadiPage, FB, ghép video, Kho video.
IPC `open-muse-login`, `check-muse-status`, `logout-muse`, sự kiện `status-update`, `task-update`, `video-completed` giữ tên,
chỉ đổi phần bên dưới.

## Thành phần mới

### `engine/chrome.js` — mở và nói chuyện với Chrome

- Tìm Chrome ở `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome` (không có → báo lỗi rõ, task chờ).
- Mở bằng `child_process.spawn` với: `--user-data-dir=<userData>/profiles/default`, `--remote-debugging-pipe`,
  `--no-first-run`, `--no-default-browser-check`, `--disable-background-timer-throttling`,
  `--disable-renderer-backgrounding`, `--disable-backgrounding-occluded-windows`, URL `https://muse.ai`.
  Không headless (giữ vân tay thật).
- CDP qua pipe (fd 3 ghi, fd 4 đọc, mỗi tin JSON kết thúc bằng `\0`) — chỉ dùng thư viện có sẵn của Node, không mở cổng mạng.
- `Target.attachToTarget({flatten:true})` vào tab muse.ai; API: `evaluate(expr)` (awaitPromise, returnByValue), `show()`, `hide()`
  (`Browser.setWindowBounds` normal/minimized), `close()`.
- Chrome thoát bất ngờ → lần dùng sau tự mở lại. App thoát → đóng Chrome.

### `engine/muse-page.js` — script nạp vào trang Muse (mình tự viết)

Nạp bằng `Runtime.evaluate` mỗi lần trang tải, gắn vào `window.__mss`:

| Hàm | Làm gì |
|---|---|
| `login()` | `fetch('/api/session')` → `{loggedIn, vmState}` |
| `send(text, atts)` | tìm object chat qua React fiber (có `sendMessage` + `ensureActiveChatSendReady`), gọi `sendMessage(text, atts, {createNewThread:true, waitForReadiness:true})` → `{ok, sessionId, reason}` |
| `status(sid)` | `sessions.list` → status của phiên (`running`/`completed`/`interrupted`/không thấy) |
| `result(sid)` | `chat.history {session_id, limit:50}` → `{files:[{path,mime,byteLen}], text}` (text = lời assistant cuối) |
| `open(path)` / `slice(id, i)` / `closeFile(id)` | `fs.raw` → Blob giữ trong trang, trả base64 từng đoạn 2MB |
| `cancel(sid)` | `chat.cancel` |

RPC đi qua `window.__hatchEarlyGatewayRuntimeState.activeRuntime.getSnapshot().sendRequest`.

### `engine/muse-runner.js` — chạy 1 task

```
chưa đăng nhập → show Chrome, chờ tối đa 15 phút, xong thì hide; hết giờ → task chờ (runnerBlocked)
text = "<Tạo ảnh|Tạo video> · tỷ lệ <ratio>" (chỉ thêm tỷ lệ khi task có ratio) + "\n" + prompt
atts = ảnh task theo thứ tự → {filename:anh_k.ext, mimeType, dataBase64, category:'image'}; tổng > 8MB → lỗi rõ
send → không ok → lỗi "Muse không nhận lệnh: <reason>"
lưu sessionId vào task ngay
dò status mỗi 4s đến khi không còn running; quá timeout (ảnh 5', video 30', hoặc task.timeoutMin nếu lớn hơn) → cancel + lỗi
result → có file: tải từng file (open/slice/close), kiểm tra size == byteLen, lưu outputDir (ảnh: outputDir/storyboard)
         không file: lỗi kèm nguyên lời Muse
```

- Lỗi (trừ khi người dùng huỷ) → tự thử lại 1 lần với chat phụ mới (`attempts` ≤ 2), giống Meosu `max_retries=1`.
- Huỷ task đang chạy → `cancel(sid)` trên Muse.
- Video tải xong → phát `video-completed` như cũ để Kho cập nhật.

## Thay đổi dữ liệu (`tasks.json`)

- Thêm `sessionId` (chuỗi) và `ratio` (`9:16|16:9|1:1|4:3|3:4|''`). UI chưa có ô chọn tỷ lệ ở Đợt 1; API v1 nhận `ratio`.
- `thread` bỏ qua (task nào cũng là chat phụ mới). Task ảnh trả `thread: ''` → UI tự rơi về nhánh đã có sẵn:
  gắn lại ảnh storyboard vào task video (`ui/app.js` ~738), prompt nói "ảnh đính kèm".
- Khởi động: task `processing` **có** `sessionId` → giữ `processing`, runner theo dõi tiếp từ bước dò status.
  Không có `sessionId` (chưa gửi được) → về `queued`.

## Bỏ khỏi `main.js`

`ensureMuseWorker`, `injectAutomationEngine`, `startVideoScanner`, `pageFetchDataUrl`, `downloadVideoFromUrl`,
`waitTaskVideo`, `scanMuseImages`, `museReply`, `waitMuseGaveUp`, `waitTaskImages`, `executePromptOnMuse`, `openNewMuseChat`,
`PERSIST_SESSION`, `will-download`. `pumpTasks` gọi `muse-runner` thay cho phần thân cũ.
`logout-muse` → xoá cookie qua CDP (`Storage.clearDataForOrigin` cho muse.ai) rồi tải lại trang.

## Lưu ý cho người dùng

- Profile Chrome mới: lần đầu phải **đăng nhập Muse lại** trong cửa sổ Chrome app mở ra. Phiên đăng nhập trong cửa sổ Electron cũ không dùng nữa.
- Chrome này là Chrome thật của máy (cùng bản, GPU, font), nhưng lịch sử là của profile riêng — Chrome 136+ không cho điều khiển profile chính.

## Kiểm thử

- `engine/muse-page.js`: không chạy được ngoài trang Muse → kiểm tra bằng tay qua một task thật (cần người dùng OK từng lần gửi).
- Một self-check nhỏ `node engine/chrome.test.js`: mở Chrome với profile tạm, `evaluate('1+1') === 2`, đóng — kiểm pipe CDP.
- Kiểm tra bằng tay sau khi build (người dùng OK build): 1 task ảnh, 1 task video từ ảnh, 1 task qua API v1,
  tắt app khi video đang chạy rồi mở lại → task xong.

## Ngoài phạm vi Đợt 1

Nhiều tài khoản, chạy song song, hạn mức/topup, proxy, lưu trữ chat phụ, ô chọn tỷ lệ trong UI, hỏi lại khi Muse im (bỏ).
