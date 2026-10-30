# Đa tài khoản + UI mới — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Nhiều tài khoản Muse chạy song song (mỗi TK 1 Chrome), theo dõi hạn mức, giao diện Studio 3 cột kiểu Meosu.

**Architecture:** `engine/accounts.js` lưu TK + cài đặt, `engine/scheduler.js` (hàm thuần) chọn task → TK, `main.js` giữ pool `MusePage` theo TK và chạy song song qua `runTask` không đổi. UI viết lại thành nhiều file JS thuần gắn vào `window.App`.

**Tech Stack:** Electron, Node (assert, không framework test), Chrome CDP pipe, HTML/CSS/JS thuần.

**Spec:** `docs/superpowers/specs/2026-10-12-multiaccount-ui-design.md`

## Global Constraints

- Tiếng Việt cho mọi chữ trên giao diện, comment, commit.
- Không thêm thư viện. Không framework UI. Không chép code Meosu.
- Commit: `git -c user.email=hmhoa@arena.vn -c user.name=hmhoa commit`, kết thúc `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.
- Không build, không gửi thật lên Muse khi chưa có OK của người dùng.
- Profile mọi TK: `userData/profiles/<id>`; `default` chính là profile Đợt 1 (không phải đăng nhập lại).
- Cài đặt mặc định: `maxAccounts 2, totalThreads 2, mode 'rotate', useTopup true, keepGoing false`, `threads 1`. Kẹp: threads 1–5, maxAccounts 1–20, totalThreads 1–50.
- Cổng Local API 48900 và key giữ nguyên.
- Chạy test: `cd /Users/hoapham/Documents/tool/Muse-Studio-Desktop-Mac && for f in engine/*.test.js; do [ $f = engine/chrome.test.js ] || node $f || break; done`.

## Review Focus

1. `accounts.json` hỏng hoặc thiếu trường → app vẫn mở, tạo lại mặc định có `default`, không mất profile.
2. Task dở từ Đợt 1 (không có `accountId`, có `sessionId`) → dò tiếp trên `default`, không gửi lại.
3. Xoá/tắt TK khi có task của nó đang chờ hoặc dở → task không kẹt mãi ở `processing`.
4. Hai task cùng 1 TK chạy song song: huỷ 1 task không huỷ task kia. `runningIds` dọn đúng khi lỗi.
5. Hết hạn mức giữa chừng: task về `queued` không tốn lượt, không vòng lặp gửi liên tục (TK phải bị đánh dấu nghỉ trước khi `pump` lại).

---

### Task 1: AccountStore

**Files:** Create `engine/accounts.js`, `engine/accounts.test.js`

**Interfaces:**
- Produces: `class AccountStore extends EventEmitter { constructor(dir); list(): Account[]; get(id); add(name): Account; update(id, patch): Account|null; remove(id): boolean; setSettings(patch): Settings; settings: Settings; flush() }`, export `DEFAULT_SETTINGS`. Emits `'change'`.
- `Account = { id, name, enabled, threads, loggedIn: null|boolean, quota: null|Quota, lastUsedAt }`.

- [ ] Test `accounts.test.js` (thư mục tạm):
  - file chưa có → `list()` = 1 TK `{id:'default', name:'Tài khoản 1', enabled:true, threads:1}`; `settings` = DEFAULT_SETTINGS;
  - `add('B')` → id khớp `/^acc_[0-9a-f]{8}$/`, tên `B`; `add('')` → tên `Tài khoản 2`;
  - `update(id,{threads:9})` → 5; `threads:0` → 1; `setSettings({totalThreads:0, maxAccounts:99, mode:'x'})` → 1, 20, `'rotate'`;
  - `remove('default')` được phép khi còn TK khác; xoá TK cuối → false;
  - `flush()` rồi `new AccountStore(dir)` → đọc lại đúng; file JSON hỏng → mặc định;
  - `update` phát `'change'`.
- [ ] Chạy → FAIL (module không có).
- [ ] Viết `accounts.js`: lưu debounce 200ms + `flush()` ghi tạm/đổi tên như `task-store.js`. Load: gộp settings với mặc định, lọc account không có `id`, rỗng → mặc định.
- [ ] Chạy → `accounts.test OK`. Commit.

### Task 2: Scheduler

**Files:** Create `engine/scheduler.js`, `engine/scheduler.test.js`

**Interfaces:**
- Consumes: `Account`, `Settings` (Task 1); task fields `id, status, sessionId, accountId, createdAt, held`.
- Produces: `weeklyOut(q): boolean`, `usable(acc, settings, now): boolean`, `pausedUntil(acc, settings, now): number` (0 nếu không nghỉ), `plan({tasks, accounts, settings, running: Map<taskId,accountId>, now}): {taskId, accountId}[]`.

- [ ] Test, với helper `acc(id, o)` và `task(id, o)`:
  - `weeklyOut({pct:100})` true, `{pct:50,status:'SUFFICIENT'}` false, `{pct:50,status:'QUOTA_EXHAUSTED'}` true, null false;
  - `usable`: tắt → false; `loggedIn:false` → false; `loggedIn:null` → true; hết tuần + topupLeft>0 + useTopup → true; useTopup false → false; keepGoing → true; hết tuần nhưng `resetsAt < now` → true;
  - 3 task queued, 2 TK threads 1, totalThreads 2 → 2 cặp khác TK, task cũ nhất trước;
  - totalThreads 4, 1 TK threads 2 → 2 cặp; `running` đã có 1 của TK đó → 1 cặp;
  - maxAccounts 1, 2 TK → chỉ 1 TK nhận việc;
  - task processing + sessionId + accountId 'b' không trong running → cặp với 'b' kể cả 'b' hết hạn mức; 'b' tắt → không cặp; không accountId → 'default';
  - task `held` → bỏ qua; task đã trong `running` → bỏ qua;
  - rotate: TK pct 80 vs pct 10 cùng rảnh → chọn pct 10; sequential: chọn TK đầu danh sách tới khi đầy luồng.
- [ ] Chạy → FAIL. Viết `scheduler.js`. Chạy → OK. Commit.

### Task 3: Hạn mức trong MusePage + runner

**Files:** Modify `engine/muse-page.js`, `engine/muse-page.test.js`, `engine/muse-runner.js`, `engine/muse-runner.test.js`

**Interfaces:**
- Produces: `parseQuota(sub): Quota|null`, `MusePage.quota(): Promise<Quota|null>`; `Quota = {pct, resetsAt(ms), status, tier, paid, topupLeft: 0..1|null, label, subtitle, checkedAt}`.
- `runTask(task, {..., limits = {image:5, video:30}})`; `failurePatch(task, e, now, maxAttempts = 2)`.

- [ ] Test `parseQuota` với object thật trong spec → `{pct:5, resetsAt:1792051239000, status:'SUFFICIENT', tier:'Muse miễn phí', paid:false, topupLeft:1, label:'Đã dùng 5%', subtitle:'Giới hạn hàng tuần sẽ đặt lại vào 15 tháng 10'}` (+ checkedAt số); `parseQuota(null)` null; topupTotal 0 → topupLeft null.
- [ ] Test `MusePage.quota()` với chrome giả trả `{subscription:…}` → đã parse; trả null → null.
- [ ] Test runner: `limits:{image:1}`, task ảnh timeoutMin 0 → `/Quá 1 phút/`; `failurePatch({attempts:3,…}, e, 9, 4)` không failed, `attempts:4` → failed.
- [ ] Chạy → FAIL. Thêm `quota()` vào `pageMain` (quét `performance.getEntriesByType('resource')` file `.js`, regex trong spec, cache `window.__mssQuotaId`, POST `/` header `Next-Action`, tách dòng có `"success"`, trả `subscription` hoặc null). Thêm `parseQuota`, `MusePage.quota = async () => parseQuota(await this.call('quota'))`. Sửa runner.
- [ ] Chạy hết test engine → OK. Commit.

### Task 4: main.js — pool, pump song song, IPC, API

**Files:** Modify `main.js`, `engine/task-store.js`, `engine/task-store.test.js`, `engine/crm-server.js` (chỗ `/api/status`), `preload.js`

**Interfaces:**
- Consumes: Task 1–3.
- Produces IPC (preload `electronAPI`): `accountsList() → {accounts, settings, running:{[id]:n}}`, `accountAdd(name)`, `accountUpdate(id, patch)`, `accountRemove(id)`, `accountLogin(id)`, `accountShow(id)`, `accountLogout(id)`, `accountsSettings(patch)`, `accountsCheckQuota(id?)`, `accountsCheckLogin()`, `onAccountsUpdate(cb)`; `taskHold/taskRun(ids)`, `taskStopAll()`; `getSettings()/saveSettings(patch)` cho outputDir/maxAttempts/limits; `trashFiles(paths)`, `listLibrary()`.
- Task thêm `accountId`, `held`; `add({..., held})`.

- [ ] Test task-store: `add({held:true}).held === true`, `accountId === ''`. FAIL → sửa → OK.
- [ ] Sửa `main.js` theo spec mục `main.js` (pool `pageFor`, `pump()` dùng `plan`, `runOne`, xử lý "Muse không nhận lệnh" → `quota()`, khởi động không bật nhiều cửa sổ, đăng nhập/xoá/huỷ theo TK, timer 60s, cài đặt từ `user_config.json`). Bỏ `nextRunnable/nextQueued` khỏi store.
- [ ] `node -e "require('./engine/scheduler');require('./engine/accounts')"` và `node --check main.js preload.js` → không lỗi. Chạy test engine → OK. Commit.

### Task 5: UI khung + Studio

**Files:** Rewrite `ui/index.html`, `ui/app.css`, `ui/app.js`; create `ui/studio.js`

- [ ] Khung: thanh bên 8 mục, thanh trên (chip TK, Chạy tiếp, Dừng tất cả, mở thư mục, sáng/tối), vùng nội dung theo tab. `app.js`: `App.toast/escapeHtml/sleep/goTab/fmtTime`, theme lưu localStorage (try/catch).
- [ ] Studio 3 cột theo spec: soạn lệnh → `submitTask` (mỗi prompt × số ảnh → task; Ghép cặp/Dùng chung; `held` khi "Chỉ thêm"), hàng đợi (sắp xếp, chọn nhiều, Chạy/Dừng/Xoá/Chạy lại lỗi/Ghép video), chi tiết (xem file://, Mở file, Tạo lại, Chỉnh sửa).
- [ ] Mở `ui/index.html` trong trình duyệt nội bộ với `electronAPI` giả (`scratchpad/ui-stub.js`) → không lỗi console, 3 cột hiện ở 1280px. Commit.

### Task 6: Kịch bản + LadiPage + FB Reels + API

**Files:** Create `ui/script.js`, `ui/ladi.js`, `ui/fb.js`; chuyển code từ `ui/app.js` cũ (git show HEAD~:ui/app.js)

- [ ] Chuyển phần job/storyboard sang `script.js`; `runQueue` song song tới `totalThreads`, try/finally, tự chạy khi thêm, lỗi → toast.
- [ ] LadiPage điền vào tab Kịch bản; FB Reels, API giữ chức năng.
- [ ] Kiểm tra stub như Task 5 cho từng tab. Commit.

### Task 7: Tài khoản

**Files:** Create `ui/accounts.js`

- [ ] Tab Tài khoản theo spec + chip thanh trên cập nhật qua `onAccountsUpdate`. Xoá có xác nhận.
- [ ] Stub có 2 TK (1 hết hạn mức) → chip "Nghỉ – hết hạn mức (tới 15/10)", thanh % đúng. Commit.

### Task 8: Thư viện + Cài đặt

**Files:** Create `ui/library.js`, `ui/settings.js`

- [ ] Thư viện: lọc Tất cả/Ảnh/Video, chọn nhiều → Ghép/Xoá (thùng rác, xác nhận), mở thư mục, Đăng FB.
- [ ] Cài đặt: thư mục lưu (chọn), số lần thử, giới hạn phút ảnh/video, token FB + Fanpage.
- [ ] Stub kiểm tra. Commit.

### Task 9: Review cuối

- [ ] Review toàn nhánh theo Review Focus, sửa Critical/Important bằng test. Báo người dùng xin OK build + thử thật.
