# Chạy task qua muse2api (API key) — Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans. Steps dùng checkbox (`- [ ]`).

**Mục tiêu:** Thêm thẻ "Muse API (muse2api)" trong Cài đặt: nhập địa chỉ và API key, kiểm tra kết nối, bật làm thêm 1 "tài khoản" trong hàng đợi. Task ảnh/video sẽ chạy qua muse2api (server ở `~/Documents/tool/APIKEY MUSE`) thay cho Chrome trong app.

**Kiến trúc:** muse2api được coi như 1 tài khoản ảo `muse2api` trong Pool. Scheduler giữ nguyên. Khi bật, `Pool.pump` thêm tài khoản ảo đó vào danh sách. Task được chia cho nó thì `runOne` bỏ bước kiểm tra đăng nhập Chrome và hạn mức, gọi `engine/api-runner.js` thay cho `runTask`. Tài khoản Chrome vẫn chạy song song. Muốn chỉ chạy API thì tắt tài khoản Chrome ở tab Tài khoản.

**Tech:** Electron 31 `fetch`, `safeStorage` (Keychain) để mã hoá key. muse2api v1.6.0 (cfcfee4).

## API muse2api dùng tới (đã đọc trong app.py)
- `GET /readyz`: không cần key → `{status, accounts, browser_running}`.
- `GET /v1/models`: cần `Authorization: Bearer <key>`, dùng để kiểm tra key đúng hay sai (401).
- **Ảnh:**
  - `POST /v1/images/tasks` `{prompt, aspect_ratio, reference_image, timeout}` → 202 `{task_id}`.
  - `GET /v1/images/tasks/{id}` → `{status: queued|processing|completed|failed, progress, url, error}`.
  - Server trả 429 khi đã có 8 task ảnh đang chờ.
- **Video:**
  - `POST /v1/videos` `{prompt, aspect_ratio, duration, reference_image}` → `{task_id}`.
  - `GET /v1/videos/{id}`: cùng dạng như ảnh.
- **Tải file:** `GET /v1/media/{name}` không cần key. `url` có thể là đường dẫn tương đối → ghép với địa chỉ server.
- **Giới hạn:** muse2api chỉ nhận **1 ảnh tham chiếu** cho mỗi lệnh. Không có lệnh huỷ task.

## Quy tắc chung
- Key không bao giờ gửi ngược về renderer. Renderer chỉ biết `hasKey` và 4 ký tự cuối.
- Key lưu bằng `safeStorage.encryptString` vào `user_config.json` (`museApiKeyEnc`, base64). Máy không có safeStorage → báo lỗi, không lưu key dạng chữ thường.
- Địa chỉ server chỉ nhận `http(s)://`. Mặc định `http://127.0.0.1:18610`.
- Không log key. Không gửi gì lên Muse khi chưa có người dùng OK (test thật do người dùng bấm).

## Cần để ý khi review
1. **Task có nhiều hơn 1 ảnh** (Nhân vật + Người mẫu + ảnh tham chiếu): báo lỗi rõ ràng là "muse2api chỉ nhận 1 ảnh, task có N ảnh". Không lặng lẽ bỏ bớt ảnh.
2. **Tắt app khi task API đang chạy:** mở lại phải dò tiếp theo `sessionId = "api:<kind>:<id>"`, không gửi lại lệnh.
3. **muse2api bị tắt giữa chừng:** lỗi mạng lúc dò thì dò lại tối đa 5 lần (giống `MAX_POLL_ERRORS`), sau đó coi là lỗi task.
4. **Sai key (401):** task về lỗi với câu "API key muse2api sai". Không thử lại vô ích.
5. **Huỷ task:** chỉ đánh dấu huỷ trong app (muse2api không có lệnh huỷ), không gọi `pageFor('muse2api')`.

---

### Task 1: `engine/api-runner.js` (thuần, test bằng fetch giả)

**Files:** Create `engine/api-runner.js`, `engine/api-runner.test.js`

**Interfaces — Produces:**
- `runApiTask(task, { api: {base, key}, update, isLive, outputDir, loadImage, fetch, sleep, now, pollMs = 4000, limits })` → `string[]` (đường dẫn file đã lưu), `null` khi task bị huỷ, hoặc throw `Error`.
- `apiCheck({base, key, fetch})` → `{ok, accounts, browser, error}`.
- `parseSid(sid)` → `{kind, id} | null` (`"api:video:abc"`).

**Hành vi:**
- **Chưa có `sessionId`:**
  - `images.length > 1` → throw `"muse2api chỉ nhận 1 ảnh tham chiếu (task có N ảnh)"`.
  - Có đúng 1 ảnh → `loadImage` → `reference_image = data:<mime>;base64,...`.
  - POST lệnh, rồi `update({sessionId: 'api:'+kind+':'+task_id, step: 'muse2api đang làm'})`.
- **Ảnh với `expect > 1`:** gửi tuần tự `expect` lệnh, mỗi lệnh 1 ảnh. `sessionId` chỉ giữ lệnh đang dò, các file đã tải lưu trong `update({files})`.
  - ponytail: tuần tự, chậm hơn nhưng không vượt hàng 8 của server.
- **Dò mỗi `pollMs`:**
  - `!isLive()` → trả `null`.
  - `completed` → tải `url`.
  - `failed` → throw lỗi có `museResult: true` để `failurePatch` gửi lại bằng lệnh mới.
  - Quá `limits` phút (tính từ `startedAt`) → throw.
- **Lỗi HTTP:** 401 → throw `"API key muse2api sai"` (`museResult: false`, `noRetry: true`). 429 → throw `"muse2api đang bận"`, để thử lại sau.
- **Lưu file:** ảnh vào `outputDir/storyboard`, video vào `outputDir`. Tên file `Muse_<ts>_<k>.<ext>`, ext lấy từ đuôi `url` hoặc Content-Type.

**Test (viết trước, xem fail):**
- `image task posts prompt+ratio, polls, saves file`: fetch giả trả 202, rồi processing, rồi completed. Kiểm tra file tồn tại, body có `aspect_ratio: '9:16'`, header có `Bearer k`.
- `video resumes from sessionId without POST`: task có sẵn `sessionId: 'api:video:v1'`, fetch giả không cho POST.
- `rejects task with 2 images before any request`.
- `401 → error mentions API key, no retry`.
- `failed status → museResult error`.
- `cancelled mid-poll returns null`.
- `5 network errors in a row → throws; 4 then completed → ok`.
- `relative url joined with base`.

- [ ] Viết test → chạy `node engine/api-runner.test.js` → FAIL (chưa có module)
- [ ] Viết `api-runner.js` → test PASS
- [ ] Commit

### Task 2: Pool + main: tài khoản ảo `muse2api`

**Files:** Modify `engine/pool.js`, `engine/pool.test.js`, `engine/muse-runner.js` (`failurePatch` xử lý `noRetry`), `main.js`

**Interfaces — Consumes:** `runApiTask` và `parseSid` từ Task 1.

**Produces:**
- Pool nhận thêm option `apiAccount: () => ({id:'muse2api', name:'muse2api', enabled:true, loggedIn:true, threads, lastUsedAt:0}) | null` và `runApi = runApiTask`.
- `config()` trả thêm `api: {base, key}`.

**Thay đổi:**
- `pump`: `accounts = [...this.accounts.list(), ...(this.apiAccount() ? [this.apiAccount()] : [])]`.
- `runOne` khi `accId === 'muse2api'`:
  - giữ chỗ task, không `checkLogin`;
  - chạy `runApi(task, {...cfg.api, ...})`;
  - không `refreshQuota`, không `accounts.update` (đây không phải tài khoản thật).
- `cancel` khi `accountId === 'muse2api'`: không gọi `pageFor`.
- `failurePatch`: `e.noRetry` → `failed` ngay.
- **main.js:**
  - `apiAccount` đọc `configManager.get().museApi`, có dạng `{on, base, threads}`.
  - Key giải mã bằng `safeStorage`.
  - Giá trị trả về là null khi tắt hoặc chưa có key.
- `accountsView()` thêm dòng muse2api (chỉ đọc) để tab Tài khoản và pill trạng thái thấy nó đang chạy mấy task.

**Test:**
- `pool runs queued task on muse2api account via runApi, skips checkLogin`.
- `processing task with api sid resumes on muse2api`.
- `apiAccount null → task waits for chrome accounts`.
- `noRetry error → failed after 1 attempt`.

- [ ] Viết test → FAIL → sửa → PASS cả 10 file test → Commit

### Task 3: Cài đặt: thẻ "Muse API (muse2api)"

**Files:** Modify `main.js` (IPC), `preload.js`, `ui/index.html` (thẻ mới trong `#tab-settings`), `ui/settings.js`, `ui/app.css` (nếu cần)

**IPC:**
- `muse-api-get` → `{on, base, threads, hasKey, keyTail}`.
- `muse-api-save({on, base, threads, key?})`:
  - `key` rỗng hoặc không gửi → giữ key cũ; `key === null` → xoá key;
  - `threads` từ 1 đến 4, mặc định 2 (= `MUSE2API_CONCURRENCY`);
  - lưu xong gọi `pump()`.
- `muse-api-test()` → `apiCheck`. Kết quả hiện: "Kết nối OK · 1 tài khoản Muse" / "Sai key" / "Không thấy server, bấm Mở muse2api".
- `muse-api-open()` → `shell.openExternal('http://127.0.0.1:18620/')`, mở bảng tiếng Việt đã làm.

**Giao diện thẻ:**
- Công tắc "Chạy task qua muse2api".
- Ô Địa chỉ.
- Ô API key: `type=password`, placeholder "•••• abcd" khi đã có key, nút "Xoá key".
- Số luồng.
- Các nút "Kiểm tra", "Mở muse2api", "Lưu".
- Một dòng ghi chú: "Chỉ nhận 1 ảnh tham chiếu mỗi task. Lấy key ở bảng muse2api → Tạo key mới."

- [ ] Sửa → kiểm tra trong preview (stub) không lỗi console → Commit

### Task 4: Build + chạy thử thật (cần người dùng OK từng bước)

- [ ] Kiểm tra `tasks.json` không có task queued/processing → xin OK → `npm run pack` → mở lại app.
- [ ] Người dùng mở muse2api (start.command), dán key vào Cài đặt, bấm Kiểm tra → OK.
- [ ] **Người dùng OK** → 1 task ảnh 9:16 không ảnh tham chiếu. Ra file trong `storyboard/`.
- [ ] **Người dùng OK** → 1 task video có 1 ảnh tham chiếu. Tắt app giữa chừng rồi mở lại: dò tiếp, không gửi lại.
- [ ] Cập nhật memory.

## Ngoài phạm vi
- Tự bật server muse2api từ app.
- Ghép nhiều ảnh thành 1 ảnh để lách giới hạn 1 ảnh.
- Chat (`/v1/chat/completions`).
- Quản lý tài khoản muse2api từ trong app (đã có bảng ở :18620).
