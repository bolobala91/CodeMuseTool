# Đợt 2 + UI mới: đa tài khoản Muse, giao diện kiểu Meosu

Ngày 2026-10-12. Người dùng đã duyệt thiết kế trong chat, cho làm luôn (không dừng duyệt từng bước).
Nền: Đợt 1 (Chrome thật qua CDP, 1 tài khoản, commit d7e8dcc). Đợt 3 sau: proxy, dọn chat phụ, thống kê, CSRF/SSRF.

## Mục tiêu

- Nhiều tài khoản Muse chạy song song. Mỗi tài khoản có 1 Chrome riêng (profile `userData/profiles/<id>`), chỉ đăng nhập 1 lần.
- Biết từng tài khoản đã dùng bao nhiêu % hạn mức tuần, ngày đặt lại. Hết hạn mức thì tự nghỉ tới ngày đặt lại, trừ khi bật công tắc.
- Giao diện mới: thanh bên + nội dung. Studio đơn giản như Meosu. Các tab riêng của mình (LadiPage, FB Reels, API) giữ chức năng.

Thành công khi:
- 2 tài khoản đã đăng nhập, Tổng luồng 2 → 2 task chạy cùng lúc, mỗi tài khoản 1 task.
- Tắt app giữa chừng rồi mở lại → task dở dò tiếp trên đúng tài khoản cũ, không gửi lại.
- Tài khoản hết hạn mức (2 công tắc tắt) không nhận task mới. Task đang chờ chuyển sang tài khoản khác.
- Tab Tài khoản hiện đúng % đã dùng và ngày đặt lại.

## Hạn mức Muse (đã dò chỉ đọc trên trang thật 2026-10-12)

Trang Muse có server action Next.js tên `fetchSubscriptionAction`. Id của action nằm trong file JS đã tải
(`createServerReference)("<id hex>", …, "fetchSubscriptionAction")`). Id đổi theo mỗi lần Muse cập nhật, nên phải tìm lại mỗi lần trang tải.
Gọi: `POST /` với header `Next-Action: <id>`, `Accept: text/x-component`, body `[{}]`. Trả về dạng RSC, có dòng `1:{json}`:

```
{"success":true,"subscription":{"tier":{"name":"Muse miễn phí","isPaid":false},
 "usage":{"state":"METERED","percentUsed":5,"resetsAt":1792051239,"quotaStatus":"SUFFICIENT"},
 "statusSubtitle":"Giới hạn hàng tuần sẽ đặt lại vào 15 tháng 10","usageRowValueLabel":"Đã dùng 5%",
 "topupBalance":40000000,"topupTotal":40000000,"topupRowValueLabel":"Đã dùng 0% (còn 1 tỷ token)"}}
```

`resetsAt` tính bằng giây. File JS chỉ tải khi cửa sổ Chrome đang hiện lúc trang mở. Chrome mở ở trạng thái hiện,
`ensureLogin` thu nhỏ sau khi đăng nhập, nên bình thường đã có. Không tìm thấy id → `quota()` trả `null`
(không rõ hạn mức, không cho nghỉ).

Quy đổi trong app, `quota = {pct, resetsAt (ms), status, tier, topupLeft (0..1 | null), label, checkedAt}`:
- **hết tuần** — hàm `weeklyOut(q)`: `pct >= 100 || /EXHAUST|EXCEED|DEPLET|LIMIT|OUT|BLOCK/i.test(status)`
  (chưa thấy trạng thái lúc hết thật; `SUFFICIENT`/`LOW` coi là còn).
- **còn token bổ sung**: `topupBalance > 0`.

## Kiến trúc

### `engine/accounts.js` (mới, không phụ thuộc Electron)

`AccountStore(dir)` đọc/ghi `dir/accounts.json` (ghi nguyên tử: file tạm + đổi tên):
```
{ settings: { maxAccounts: 2, totalThreads: 2, mode: 'rotate'|'sequential', useTopup: true, keepGoing: false },
  accounts: [{ id, name, enabled: true, threads: 1, loggedIn: null|true|false, quota: null|{…}, lastUsedAt: 0 }] }
```
- File chưa có → tạo 1 tài khoản `id:'default'`, tên "Tài khoản 1". Đây là profile cũ, không phải đăng nhập lại.
- `add(name)` → id mới `acc_<hex>`; `update(id, patch)`; `remove(id)`; `setSettings(patch)`; `list()`; `get(id)`.
  Kẹp giá trị: threads 1–5, maxAccounts 1–20, totalThreads 1–50.
- Phát sự kiện `'change'`.

### `engine/scheduler.js` (mới, hàm thuần, test không cần Chrome)

- `usable(acc, settings, now)`: tài khoản bật, `loggedIn !== false`, và hạn mức cho phép:
  không hết tuần; hoặc hết tuần nhưng `useTopup` và còn token; hoặc `keepGoing`;
  hoặc đã qua `resetsAt` (hạn mức cũ coi như hết hạn).
- `plan({ tasks, accounts, settings, running, now })` → `[{ taskId, accountId }]` để bắt đầu ngay.
  - `running`: Map `taskId → accountId` các task đang chạy trong app.
  - Không vượt `totalThreads`, không vượt `threads` của từng tài khoản, số tài khoản đang có việc không vượt `maxAccounts`.
  - Ưu tiên 1: task `processing` có `sessionId` mà chưa chạy (dở từ lần trước) → chỉ về đúng `task.accountId`
    (tài khoản đó chỉ cần đang bật, hạn mức không quan trọng vì dò tiếp không tốn lượt).
    Task không có `accountId` (từ Đợt 1) coi như của `default`.
  - Ưu tiên 2: task `queued`, cũ nhất trước.
  - Chọn tài khoản:
    - `rotate` (Luân phiên): ít task đang chạy nhất, rồi % đã dùng thấp nhất, rồi lâu chưa dùng nhất.
    - `sequential` (Lần lượt): theo thứ tự danh sách, lấp đầy luồng tài khoản trước rồi mới sang tài khoản sau.
    - Tài khoản không `usable` bị bỏ qua. Vì vậy tài khoản còn hạn mức luôn được nhận việc trước.

### `engine/muse-page.js`

Thêm `quota()` vào `__mss` (cách dò như mục Hạn mức; cache id trong trang) và `MusePage.quota()`.
Thêm hàm thuần `parseQuota(sub)` → object `quota` ở trên, để test.

### `engine/muse-runner.js`

- `runTask` nhận thêm `limits = { image: 5, video: 30 }` (phút) từ Cài đặt. Hạn = `max(limits[kind], task.timeoutMin)` như Đợt 1.
- `failurePatch(task, e, now, maxAttempts = 2)`.

### `main.js`

- Bỏ `musePage` đơn lẻ, thay bằng `pages: Map id → MusePage`. Hàm `pageFor(id)` tạo lười: `new MusePage(new Chrome({ profileDir: userData/profiles/<id>, url }))`.
- `pump()`:
  - gọi `plan()`;
  - với mỗi cặp: đặt `task.accountId`, `processing`, rồi `runOne()` (không await);
  - `runOne` xong → cập nhật `lastUsedAt`, gọi `refreshQuota(id)` (không chặn), rồi `pump()` lại.
- `pump()` cũng chạy khi:
  - có task mới, chạy lại, hoặc tài khoản/cài đặt đổi;
  - đăng nhập xong;
  - định kỳ 60s, để bắt lúc hạn mức đặt lại.
- **Muse không nhận lệnh** (`send` không ok):
  - gọi `quota()`;
  - tài khoản hết hạn mức và không được phép chạy tiếp → task về `queued`, không tính lượt, không đặt `accountId`. Tài khoản tự nghỉ vì `usable` sai.
  - còn hạn mức → `failurePatch` như cũ.
- **Khởi động:**
  - mở Chrome mọi tài khoản đang bật, `login()` từng cái;
  - đã đăng nhập → thu nhỏ, `loggedIn:true`, `refreshQuota`;
  - chưa đăng nhập → `loggedIn:false`, chờ người dùng bấm Đăng nhập (không tự bật nhiều cửa sổ).
  - Ngoại lệ: chỉ có 1 tài khoản → giữ hành vi Đợt 1 (hiện Chrome, dò tới khi đăng nhập).
- **Đăng nhập (một tài khoản):** hiện Chrome của tài khoản đó, `ensureLogin` → xong thì thu nhỏ, `loggedIn:true`, `refreshQuota`, `pump`.
- **Xoá tài khoản:**
  - phải đang không có task chạy, nếu có thì báo lỗi;
  - đóng Chrome, xoá profile;
  - task dở (`processing` + `sessionId`) của tài khoản đó → `queued`, xoá `sessionId`.
- **Huỷ task:** gọi `cancel` trên đúng `pageFor(task.accountId)`.
- **Thoát app:** flush + đóng mọi Chrome.
- **IPC mới:** `accounts-list` → `{accounts, settings, running: {accountId: n}}`, `account-add`, `account-update`, `account-remove`,
  `account-login`, `accounts-settings`, `accounts-check-quota` (tất cả hoặc 1), `accounts-check-login`.
  Sự kiện `accounts-update` gửi mỗi khi đổi.
- `status-update {isConnected}` vẫn gửi; `isConnected` = có ít nhất 1 tài khoản đã đăng nhập. `open-muse-login` = đăng nhập tài khoản đầu tiên.
- `/api/status` của Local API thêm `accounts: [{id, name, enabled, loggedIn, quota, running}]`. Cổng và key giữ nguyên.
- **Cài đặt** đọc từ `user_config.json`:
  - `outputDir` (mặc định `~/Movies/MuseStudioPro`);
  - `maxAttempts` (mặc định 2);
  - `imageTimeoutMin` 5, `videoTimeoutMin` 30.
  - Đổi thư mục lưu áp dụng cho task sau và cho Thư viện.

### `engine/task-store.js`

Task thêm `accountId: ''`. `add()` nhận `accountId` (không dùng từ API). Bỏ `nextRunnable`/`nextQueued` (scheduler thay).

## Giao diện

Viết lại `ui/index.html`, `ui/app.css` và `ui/app.js`, chia nhỏ:
- `app.js` giữ lõi (toast, escapeHtml, nav, theme, remember);
- `studio.js`, `script.js` (Kịch bản), `accounts.js`, `library.js`, `ladi.js`, `fb.js`, `settings.js`.

Mỗi file là IIFE gắn vào `window.App`. Dùng CSS/JS thuần, không framework, không chép code Meosu.

- **Thanh trên:**
  - chip từng tài khoản: Đang chạy n / Rảnh / Nghỉ – hết hạn mức (tới dd/mm) / Chưa đăng nhập / Tắt;
  - nút "Chạy tiếp hàng đợi" (`task-resume`) và "Dừng tất cả" (huỷ mọi task đang chờ/chạy, có xác nhận);
  - nút mở thư mục, nút đổi giao diện sáng/tối.
- **Thanh bên:** Studio, Kịch bản, Thư viện, Tài khoản, LadiPage, Đăng FB Reels, API, Cài đặt.
- **Studio** (3 cột):
  - **Trái, soạn lệnh:**
    - chọn Tạo ảnh / Tạo video;
    - ô prompt kèm đếm số prompt và số ký tự;
    - ảnh tham chiếu (thêm, xoá, tối đa 6);
    - số ảnh mỗi prompt (1–4, chỉ khi Tạo ảnh);
    - tỉ lệ 9:16 / 16:9 / 1:1 / 4:3 / 3:4;
    - mục Nâng cao: ký tự tách prompt (mặc định dòng trống), chế độ dùng ảnh (Dùng chung: mọi prompt dùng tất cả ảnh; Ghép cặp: prompt i dùng ảnh i);
    - nút "Tạo & chạy" và "Chỉ thêm vào hàng đợi".
    - "Chỉ thêm" tạo task kèm `hold` (task `queued` có cờ `held: true`). Scheduler bỏ qua task `held`; bấm Chạy thì bỏ cờ.
  - **Giữa, hàng đợi task** (mọi nguồn: Studio, Kịch bản, API, CRM):
    - sắp xếp Mới nhất / Cũ nhất / Theo trạng thái;
    - chọn nhiều, thao tác Chạy / Dừng / Xoá / Chạy lại lỗi / Ghép video;
    - mỗi dòng: ảnh nhỏ, trạng thái, tài khoản, thời gian.
  - **Phải, chi tiết:**
    - xem ảnh/video bằng `file://` (thẻ img/video);
    - prompt, lỗi;
    - nút Mở file, Tạo lại (nhân bản task), Chỉnh sửa (hộp thoại sửa prompt, nút "Lưu & chạy lại" tạo task mới và xoá task cũ nếu cũ đã kết thúc).
- **Kịch bản:** chuyển nguyên phần tạo video cũ sang đây:
  - các tuỳ chọn Cách làm / storyboard, Thời lượng, Giọng đọc, Số bản, ảnh sản phẩm, tiền tố;
  - danh sách job, xem trước, duyệt storyboard, ghép;
  - LadiPage điền sẵn vào tab này.
  - Điều phối job vẫn ở renderer, lưu `queue.json`. Lý do: 1 job gồm nhiều bước (storyboard → duyệt → video → ghép), không gói vào 1 task được.
  - Các task của job vẫn hiện trong hàng đợi Studio.
  - Đổi so với cũ:
    - chạy song song tối đa bằng Tổng luồng;
    - `runQueue` có try/finally, nên không còn kẹt cờ đang chạy (lỗi mở #1);
    - thêm job thì tự chạy;
    - lỗi thì báo toast.
- **Thư viện:** từ Kho video cũ, thêm ảnh trong `outputDir/storyboard`:
  - lọc Tất cả / Ảnh / Video;
  - chọn nhiều để ghép video hoặc xoá (đưa vào Thùng rác qua `shell.trashItem`, có xác nhận);
  - mở thư mục; nút Đăng FB Reels cho video.
- **Tài khoản:**
  - Phía trên:
    - nút Thêm tài khoản;
    - cài đặt chung: TK chạy đồng thời, Tổng luồng, Luân phiên / Lần lượt;
    - 2 công tắc: "Dùng token bổ sung khi hết hạn mức tuần", "Hết hạn mức & token vẫn tạo tiếp (chậm hơn)";
    - nút Kiểm tra hạn mức, Kiểm tra phiên.
  - Mỗi dòng tài khoản:
    - tên (sửa được), bật/tắt, số luồng;
    - thanh % hạn mức, ngày đặt lại, token bổ sung còn;
    - nút Đăng nhập (ẩn khi đã đăng nhập, có nút Hiện Chrome để xem);
    - nút Đăng xuất, nút Xoá (có xác nhận).
- **LadiPage, Đăng FB Reels, API:** giữ chức năng, chỉ đổi cho hợp layout mới. Phần token FB đang ở Cài đặt giữ ở Cài đặt.
- **Cài đặt:** thư mục lưu (chọn thư mục), số lần thử lại, giới hạn thời gian ảnh/video (phút), token Facebook + Fanpage. API key nằm ở tab API.
- **Bỏ:** tab "Tài khoản Muse" cũ, tab "Lịch sử task" (Studio thay). Không làm: Nhân vật/@tên, Mẫu prompt, Người mẫu, Ảnh luân phiên.

## Lỗi và trường hợp biên

- Chrome của 1 tài khoản lỗi khi chạy task → task theo `failurePatch` như cũ.
  Lỗi lúc mở Chrome → tài khoản `loggedIn:false`, báo lỗi trên chip. Tài khoản khác vẫn chạy.
- Không tài khoản nào dùng được → task chờ. Thanh trên ghi lý do: chưa đăng nhập / hết hạn mức tới dd/mm.
- Tắt tài khoản đang chạy → task đang chạy chạy nốt, không nhận task mới.
- Giảm số luồng, Tổng luồng → chỉ ảnh hưởng lúc nhận task mới.
- 2 task cùng lúc trên 1 MusePage: an toàn. Mỗi lời gọi là 1 `Runtime.evaluate` riêng, file tải có id riêng.

## Kiểm thử

- `accounts.test.js`: tạo mặc định, thêm/sửa/xoá, kẹp giá trị, ghi đọc lại.
- `scheduler.test.js`:
  - giới hạn luồng, tổng luồng, số tài khoản;
  - task dở về đúng tài khoản;
  - task `held` bị bỏ qua;
  - luân phiên vs lần lượt;
  - hạn mức: hết tuần, có/không token, keepGoing, đã qua ngày đặt lại;
  - tài khoản tắt hoặc chưa đăng nhập.
- `muse-page.test.js`: `parseQuota`, `weeklyOut`.
- `muse-runner.test.js`: `limits`, `maxAttempts`.
- Thử thật: chỉ sau khi người dùng cho build. Mỗi lần gửi thật lên Muse cần người dùng đồng ý.
