# Đợt 1 — Lõi Chrome thật + luồng gửi kiểu Meosu: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Thay cửa sổ Electron ẩn bằng Chrome thật (CDP qua pipe), gửi bằng `sendMessage` của Muse, theo dõi theo `sessionId`, tải file qua `fs.raw`.

**Architecture:** `engine/chrome.js` mở Chrome + nói CDP qua pipe. `engine/muse-page.js` nạp script `window.__mss` vào trang và bọc thành class `MusePage`. `engine/muse-runner.js` chạy 1 task trên một `page` bất kỳ (test bằng page giả). `main.js` chỉ còn nối dây: hàng đợi, IPC, API.

**Tech Stack:** Electron 33 (Node 20), Chrome 154 đã cài, chỉ thư viện có sẵn của Node. Test = script `node` dùng `assert` (dự án không có test framework, không thêm).

**Spec:** `docs/superpowers/specs/2026-10-12-chrome-cdp-core-design.md`

## Global Constraints

- Không thêm dependency nào vào `package.json`.
- Chrome: `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`, profile `<userData>/profiles/default`, **không headless**, `--remote-debugging-pipe` (không mở cổng).
- Gửi: `sendMessage(text, atts, {createNewThread:true, waitForReadiness:true})`; đính kèm `{filename, mimeType, dataBase64, category:'image'}`, tổng ảnh ≤ 8388608 byte.
- Dòng đầu lệnh: `Tạo ảnh` / `Tạo video`, có tỷ lệ thì thêm ` · tỷ lệ ` + `9:16 dọc | 16:9 ngang | 1:1 vuông | 4:3 ngang | 3:4 dọc`.
- Dò trạng thái mỗi 4s; timeout = max(ảnh 5 phút / video 30 phút, `task.timeoutMin`), tính từ `task.startedAt`.
- Chờ đăng nhập tối đa 15 phút, dò mỗi 5s.
- Tải `fs.raw` từng đoạn 2MB (2097152 byte), kiểm tra tổng == `byteLen`.
- Lỗi → tự thử lại 1 lần (`attempts` ≤ 2) bằng chat phụ mới.
- Code tự viết, không chép `page_helper.js` của Meosu. Comment/thông báo tiếng Việt như code hiện có.
- Build/khởi động lại app chỉ khi người dùng OK; trước khi tắt app kiểm tra `tasks.json` không còn task chưa xong. Mỗi lần gửi thật lên Muse cần người dùng OK.
- Commit: `git -c user.email=hmhoa@arena.vn -c user.name=hmhoa commit`, message tiếng Việt, cuối có `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.

## Review Focus

1. Người dùng tự đóng cửa sổ Chrome giữa task → task lỗi rõ "Chrome đã đóng", lần sau Chrome tự mở lại (Task 1 test + Task 5).
2. Phiên biến mất khỏi `sessions.list` (status `null`) → coi như đã xong và đọc kết quả, không dò mãi (Task 3 test).
3. Ảnh đính kèm hỏng/không tải được → lỗi trước khi gửi, không lặng lẽ gửi prompt chỉ có chữ (Task 3 test).
4. Huỷ task khi đang dò → runner dừng, không tải file, không ghi `succeeded` (Task 3 test).
5. Người dùng bấm lung tung làm trang Muse tải lại → `window.__mss` mất → lần gọi sau tự nạp lại (Task 2: biểu thức gọi luôn kèm guard nạp lại; test bằng chrome giả).

---

### Task 1: CDP qua pipe — `engine/chrome.js`

**Files:**
- Create: `engine/chrome.js`
- Test: `engine/chrome.test.js`

**Interfaces:**
- Produces: `class Chrome extends EventEmitter` — `new Chrome({ profileDir, url, chromePath? })`; `start(): Promise<void>`; `get running(): boolean`; `evaluate(expression: string): Promise<any>`; `show(): Promise<void>`; `hide(): Promise<void>`; `clearSiteData(origin: string): Promise<void>`; `close(): Promise<void>`; sự kiện `'exit'`. Export `{ Chrome, CHROME_PATH }`.

- [ ] **Step 1: Viết test** `engine/chrome.test.js` (chạy Chrome thật, profile tạm `fs.mkdtempSync(os.tmpdir()+'/mss-')`, `url: 'about:blank'`):

```js
await c.start();
assert.strictEqual(c.running, true);
assert.strictEqual(await c.evaluate('1+1'), 2);
assert.strictEqual(await c.evaluate('Promise.resolve(3)'), 3);
await assert.rejects(c.evaluate('(()=>{throw new Error("boom")})()'), /boom/);
await c.hide(); await c.show();
await c.close();
assert.strictEqual(c.running, false);
await assert.rejects(c.evaluate('1'), /Chrome đã đóng/);
console.log('chrome.test OK');
```

- [ ] **Step 2: Chạy** `node engine/chrome.test.js` → FAIL (`Cannot find module './chrome'`).

- [ ] **Step 3: Viết `engine/chrome.js`.**
  - `spawn(chromePath, args, { stdio: ['ignore','ignore','ignore','pipe','pipe'] })`; ghi `child.stdio[3]`, đọc `child.stdio[4]`, mỗi tin JSON kết thúc `\0`; map `id → {resolve,reject}`; lỗi CDP → reject `Error(message)`.
  - args theo spec (profile, pipe, `--no-first-run`, `--no-default-browser-check`, 3 cờ chống throttling, `url`).
  - `start()`: `Target.getTargets` → target `type==='page'` có url chứa `muse.ai`, không có thì page đầu tiên (chờ tối đa 10s cho page xuất hiện); `Target.attachToTarget({targetId, flatten:true})` → giữ `sessionId`.
  - `evaluate`: `Runtime.evaluate({expression, awaitPromise:true, returnByValue:true})`; có `exceptionDetails` → throw `Error(exceptionDetails.exception?.description || exceptionDetails.text)`.
  - `show/hide`: `Browser.getWindowForTarget` → `Browser.setWindowBounds({windowId, bounds:{windowState:'normal'|'minimized'}})`; show thêm `Target.activateTarget`.
  - `clearSiteData(origin)`: `Storage.clearDataForOrigin({origin, storageTypes:'all'})` rồi `Page.navigate({url: this.url})`.
  - Process thoát / pipe đóng → `running=false`, reject mọi lệnh đang chờ bằng `Error('Chrome đã đóng')`, emit `'exit'`. `close()`: `Browser.close`, sau 3s chưa thoát thì `kill()`.
  - Không tìm thấy `chromePath` → `start()` throw `Error('Không tìm thấy Google Chrome trong /Applications')`.

- [ ] **Step 4: Chạy** `node engine/chrome.test.js` → `chrome.test OK`, không còn tiến trình Chrome của profile tạm (`pgrep -f mss-` rỗng).

- [ ] **Step 5: Commit** `engine/chrome.js engine/chrome.test.js` — "Mở Chrome thật, điều khiển qua CDP pipe".

### Task 2: Script trang Muse — `engine/muse-page.js`

**Files:**
- Create: `engine/muse-page.js`
- Test: `engine/muse-page.test.js`

**Interfaces:**
- Consumes: `Chrome` (Task 1) — chỉ dùng `running`, `start()`, `evaluate()`, `show()`, `hide()`, `clearSiteData()`.
- Produces: `class MusePage` — `new MusePage(chrome)`;
  `login(): Promise<{loggedIn:boolean, http:number, status:string|null, vm:string|null}>`;
  `send(text, atts): Promise<{ok:boolean, sessionId?:string, reason?:string}>`;
  `status(sid): Promise<string|null>`; `result(sid): Promise<{files:{path,mime,byteLen}[], text:string}>`;
  `readFile(path): Promise<Buffer>`; `cancel(sid): Promise<void>`; `show()`, `hide()`, `logout()`.
  Export thêm `parseResult(events)` (thuần, test được) và `CHUNK = 2097152`.

- [ ] **Step 1: Viết test** `engine/muse-page.test.js` (chrome giả, không cần trình duyệt):

```js
// parseResult: events = [{text, images, videos}] như script trang trả về
const r = parseResult([
  { text: 'Đang làm', images: [], videos: [] },
  { text: 'Xong', images: [{ path: 'sandbox:///a.webp', mime: 'image/webp', byte_len: 10 }, { path: 'x', mime: 'image/png', byte_len: 1, missing: true }],
    videos: [{ path: 'sandbox:///v.mp4', mime: 'video/mp4', byte_len: 20 }] }
]);
assert.deepStrictEqual(r.files, [
  { path: 'sandbox:///v.mp4', mime: 'video/mp4', byteLen: 20 },
  { path: 'sandbox:///a.webp', mime: 'image/webp', byteLen: 10 }
]);
assert.strictEqual(r.text, 'Đang làm\nXong');
// readFile ghép đủ các đoạn 2MB, luôn gọi closeFile
const size = CHUNK + 5, calls = [];
const fake = { running: true, evaluate: async e => { calls.push(e);
  if (e.includes('"open"')) return { id: 1, size };
  if (e.includes('"slice"')) return Buffer.alloc(e.includes(',1)') || e.includes('[1,1]') ? 5 : CHUNK).toString('base64');
  return null; } };
const buf = await new MusePage(fake).readFile('sandbox:///v.mp4');
assert.strictEqual(buf.length, size);
assert.ok(calls.some(e => e.includes('"closeFile"')));
// mọi lời gọi đều kèm guard nạp lại script khi trang vừa tải lại
assert.ok(calls.every(e => e.includes('window.__mss ||')));
console.log('muse-page.test OK');
```

(Nếu cách mã hoá tham số khác `[id, i]`, sửa điều kiện nhận đoạn cuối trong test cho khớp — điều cần giữ: đoạn 0 dài `CHUNK`, đoạn 1 dài 5.)

- [ ] **Step 2: Chạy** `node engine/muse-page.test.js` → FAIL (module chưa có).

- [ ] **Step 3: Viết `engine/muse-page.js`.**
  - `PAGE_SCRIPT`: chuỗi biểu thức gán và trả `window.__mss = { login, send, status, result, open, slice, closeFile, cancel }`. Lời gọi: `` `(window.__mss || ${PAGE_SCRIPT})[${JSON.stringify(name)}](...${JSON.stringify(args)})` ``.
  - Trong trang: `rt()` = `window.__hatchEarlyGatewayRuntimeState.activeRuntime.getSnapshot()`; `chat()` = duyệt React fiber từ phần tử có key `__reactContainer*`/`__reactFiber*` (lấy `stateNode.current` nếu có), tìm `memoizedProps.value` có `sendMessage` và `ensureActiveChatSendReady` (giới hạn 300000 node), cache lại.
  - `login`: `fetch('/api/session', {credentials:'include'})` → `{http, status, vm}`; `loggedIn = http === 200 && !!chat()`.
  - `send`: không có `chat()` → `{ok:false, reason:'not_ready'}`; ngược lại trả `{ok, sessionId, reason}` từ `sendMessage`.
  - `status(sid)`: `sessions.list` → `status` của phiên hoặc `null`.
  - `result(sid)`: `chat.history {session_id:sid, limit:50}` → các event `role==='assistant'` map thành `{text: display_text||'', images: payload?.data?.images||[], videos: payload?.data?.videos||[]}`; Node gọi `parseResult` (video trước ảnh, bỏ `missing`, `text` nối bằng `\n`, `byte_len → byteLen`).
  - `open(path)`: `fs.raw {path: path.replace(/^sandbox:\/\//,'')}` → Blob (hoặc `.data`), giữ trong `Map`, trả `{id, size}`; `slice(id,i)`: base64 đoạn `[i*CHUNK, (i+1)*CHUNK)`; `closeFile(id)`: xoá khỏi Map.
  - `cancel(sid)`: `chat.cancel {session_id: sid}`.
  - Lớp Node: mọi hàm gọi `ensure()` trước (`!chrome.running` → `chrome.start()`); `readFile` dùng `try/finally` để luôn `closeFile`; `logout()` = `chrome.clearSiteData('https://muse.ai')`.

- [ ] **Step 4: Chạy** `node engine/muse-page.test.js` → `muse-page.test OK`.

- [ ] **Step 5: Kiểm tra chỉ-đọc trong trình duyệt của mình** (tab muse.ai trong in-app browser, đã đăng nhập): dán `PAGE_SCRIPT` qua `javascript_tool`, gọi `__mss.login()` và `__mss.status('<một session_id có sẵn>')`. Ghi lại giá trị `status` của `/api/session` khi đã đăng nhập vào comment cạnh `login`. **Không gọi `send`.**

- [ ] **Step 6: Commit** `engine/muse-page.js engine/muse-page.test.js` — "Script trang Muse: gửi, dò phiên, đọc kết quả, tải fs.raw".

### Task 3: Chạy 1 task — `engine/muse-runner.js`

**Files:**
- Create: `engine/muse-runner.js`
- Test: `engine/muse-runner.test.js`

**Interfaces:**
- Consumes: interface `MusePage` (Task 2) — test dùng page giả cùng hình dạng.
- Produces:
  - `buildMessage(task: {kind, ratio, prompt}): string`
  - `ensureLogin(page, { sleep, now, waitMs = 15*60e3, pollMs = 5000 }): Promise<boolean>` — chưa đăng nhập → `page.show()`, dò đến khi đăng nhập thì `page.hide()` và `true`; hết giờ → `false`.
  - `runTask(task, { page, update, isLive, outputDir, loadImage, sleep, now, pollMs = 4000 }): Promise<string[] | null>` — trả đường dẫn file đã lưu, `null` nếu task bị huỷ giữa chừng, throw `Error(thông báo tiếng Việt)` khi lỗi. `loadImage(img) → Promise<{mimeType, dataBase64}>`; `update(patch)` ghi vào task.

- [ ] **Step 1: Viết test** `engine/muse-runner.test.js` (page giả, `sleep` = no-op, `now` = đồng hồ giả tăng `pollMs` mỗi lần `sleep`, `outputDir` = thư mục tạm):

```js
assert.strictEqual(buildMessage({ kind: 'video', ratio: '9:16', prompt: 'P' }), 'Tạo video · tỷ lệ 9:16 dọc\nP');
assert.strictEqual(buildMessage({ kind: 'image', ratio: '', prompt: 'P' }), 'Tạo ảnh\nP');

// thành công: running 2 lần → completed, tải 1 mp4 đúng size, lưu sessionId ngay sau khi gửi
// → files = [outputDir/Muse_*_1.mp4], updates chứa { sessionId: 's1' }, page.send nhận atts[0] = {filename:'anh_1.png', mimeType:'image/png', dataBase64, category:'image'}
// video task chỉ lấy file video/*, image task lấy image/* tối đa task.expect
// chỉ có chữ → rejects /Muse trả lời: "Tôi cần thêm thông tin"/
// byteLen 20 nhưng readFile trả 19 byte → rejects /19\/20/
// send {ok:false, reason:'queue_full'} → rejects /queue_full/
// status luôn 'running', vượt 5 phút (task ảnh, timeoutMin 2) → page.cancel('s1') được gọi, rejects /Quá 5 phút/
// status null → vẫn đọc result và thành công            (Review Focus 2)
// loadImage throw → rejects, page.send KHÔNG được gọi     (Review Focus 3)
// isLive() thành false sau lần dò đầu → resolves null, readFile KHÔNG được gọi (Review Focus 4)
// task có sẵn sessionId 's9' (chạy tiếp sau khi mở lại app) → page.send KHÔNG được gọi, dò status('s9')
// tổng ảnh > 8388608 byte → rejects /8MB/, page.send KHÔNG được gọi
// ensureLogin: login false,false,true → show() 1 lần, hide() 1 lần, true; luôn false → false sau 15 phút giả
console.log('muse-runner.test OK');
```

Viết mỗi dòng comment trên thành một khối `assert` riêng.

- [ ] **Step 2: Chạy** `node engine/muse-runner.test.js` → FAIL.

- [ ] **Step 3: Viết `engine/muse-runner.js`** theo luồng trong spec. Quyết định đã chốt:
  - Bước `update({step})`: `'Gửi lệnh'` → `'Muse đang làm'` → `'Tải file'`.
  - Timeout phút = `Math.max(task.kind === 'image' ? 5 : 30, task.timeoutMin)`, so với `now() - task.startedAt`; hết giờ: `await page.cancel(sid)` rồi throw `Quá ${min} phút Muse chưa làm xong.`
  - Không có file đúng loại: có chữ → `Muse không tạo ${'ảnh'|'video'}. Muse trả lời: "${text}"`; không chữ → `Muse không trả về ${...} (phiên ${status || 'không thấy'}).`
  - Lưu file: video → `outputDir`, ảnh → `outputDir/storyboard` (tạo thư mục); tên `Muse_${Date.now()}_${k+1}.${ext}`, ext theo mime (`video/mp4→mp4`, `image/webp→webp`, `image/png→png`, `image/jpeg→jpg`, khác → phần sau `/`).
  - Kiểm tra `isLive()` sau mỗi lần `sleep` và trước khi tải file.

- [ ] **Step 4: Chạy** `node engine/muse-runner.test.js` → `muse-runner.test OK`.

- [ ] **Step 5: Commit** `engine/muse-runner.js engine/muse-runner.test.js` — "Chạy task Muse: gửi, dò phiên, tải file, báo lỗi rõ".

### Task 4: TaskStore — `sessionId`, `ratio`, chạy tiếp sau khi mở lại app

**Files:**
- Modify: `engine/task-store.js` (constructor, `add`, thêm `nextRunnable`)
- Test: `engine/task-store.test.js`

**Interfaces:**
- Produces: `new TaskStore(dir = app.getPath('userData'))`; task có thêm `sessionId: string`, `ratio: '9:16'|'16:9'|'1:1'|'4:3'|'3:4'|''`; `nextRunnable(): Task|null` — task `processing` có `sessionId` trước, không có thì `nextQueued()`. Export thêm `RATIOS`.

- [ ] **Step 1: Viết test** `engine/task-store.test.js` (thư mục tạm, ghi sẵn `tasks.json`, `require('electron')` trong Node thường trả chuỗi nên chỉ được dùng `app` khi không truyền `dir`):

```js
// tasks.json có: A processing + sessionId 's1', B processing không sessionId, C queued
const s = new TaskStore(dir);
assert.strictEqual(s.get('A').status, 'processing');
assert.strictEqual(s.get('B').status, 'queued');
assert.strictEqual(s.nextRunnable().id, 'A');
assert.strictEqual(s.add({ prompt: 'x', ratio: '9:16' }).ratio, '9:16');
assert.strictEqual(s.add({ prompt: 'x', ratio: '2:1' }).ratio, '');
assert.strictEqual(s.add({ prompt: 'x' }).sessionId, '');
console.log('task-store.test OK');
```

- [ ] **Step 2: Chạy** `node engine/task-store.test.js` → FAIL.
- [ ] **Step 3: Sửa `engine/task-store.js`:** `const { app } = require('electron')` giữ nguyên nhưng chỉ đọc `app.getPath` khi `dir` không truyền; vòng khởi động: `processing` + `sessionId` giữ nguyên, `processing` không `sessionId` → `queued` (thay cho việc đánh `failed`, sửa comment cho đúng); `add` nhận `ratio` (lọc theo `RATIOS`), thêm `sessionId: ''`; thêm `nextRunnable`.
- [ ] **Step 4: Chạy** `node engine/task-store.test.js` → `task-store.test OK`.
- [ ] **Step 5: Commit** — "Task lưu sessionId, tỷ lệ; mở lại app thì chạy tiếp task dở".

### Task 5: Nối dây trong `main.js` + API v1

**Files:**
- Modify: `main.js` (xoá các hàm liệt kê trong spec mục "Bỏ khỏi main.js"; sửa `pumpTasks`, `cancelTask`, `retryTask`, `checkMuseLoginStatus`, `openMuseLoginWindow`, `logout-muse`, `app.whenReady`, `before-quit`)
- Modify: `engine/crm-server.js:91` (truyền `ratio: data.ratio || ''`), `publicTask` thêm `ratio`, `sessionId`; dòng doc đầu file thêm `ratio?`
- Modify: `ui/app.js` chỉ sửa chữ: `ui/app.js:900` "(cùng đoạn chat)" → "(gắn lại ảnh storyboard)"

**Interfaces:**
- Consumes: `Chrome` (Task 1), `MusePage` (Task 2), `runTask`, `ensureLogin` (Task 3), `TaskStore.nextRunnable` (Task 4).

- [ ] **Step 1: Khởi tạo** trong `app.whenReady`: `const chrome = new Chrome({ profileDir: path.join(app.getPath('userData'), 'profiles', 'default'), url: 'https://muse.ai' })`, `musePage = new MusePage(chrome)`; thay `ensureMuseWorker(); startVideoScanner();` bằng `checkMuseLoginStatus()` (mở Chrome, đã đăng nhập thì `hide()`). `before-quit` → `chrome.close()`. Bỏ `museWorkerWindow` khỏi `createMainWindow` `closed`.
- [ ] **Step 2: `checkMuseLoginStatus()`** = `musePage.login()` (lỗi → `false`), gửi `status-update` / `crmServer.updateStatus` như cũ, giữ đoạn mở khoá `runnerBlocked`. `openMuseLoginWindow()` = `musePage.show()`. `logout-muse` = `musePage.logout()` rồi `checkMuseLoginStatus()`.
- [ ] **Step 3: `pumpTasks()`** dùng `taskStore.nextRunnable()`:
  - `ensureLogin(musePage, …)` false → `runnerBlocked = 'Chưa đăng nhập Muse'`, `update(error:'Đang chờ đăng nhập Muse...')`, return.
  - task `queued` → `update({status:'processing', step:'', startedAt:Date.now(), finishedAt:0, attempts:attempts+1, error:'', files:[], sessionId:''})`.
  - `files = await runTask(task, { page: musePage, update: p => taskStore.update(task.id, p), isLive, outputDir, loadImage })`; `null` → return; xong → `succeeded`, `step: \`Đã tải ${files.length} file\``, gọi `handleVideoFinished(f, 'muse')` cho mỗi file `.mp4`.
  - Lỗi khi `isLive()`: `attempts < 2` → `update({status:'queued', sessionId:'', error:\`Lỗi lần 1, đang thử lại: ${e.message}\`})`; ngược lại `failed`.
  - `loadImage(img)`: `imageLocalPath` → đọc file, mime theo đuôi (như `executePromptOnMuse` cũ); `imageUrl` → `fetchImageAsDataUrl` sẵn có rồi tách `data:<mime>;base64,`; hỏng → throw `Không tải được ảnh: <nguồn>`.
- [ ] **Step 4: `cancelTask`** đang chạy và có `sessionId` → `musePage.cancel(sid).catch(() => {})`; bỏ `videoWaiter`. **`retryTask`** xoá thêm `sessionId: ''`, `attempts: 0`.
- [ ] **Step 5: Xoá code cũ** (danh sách trong spec) và các import không còn dùng (`session`, `https`/`http` nếu `fetchImageAsDataUrl` không cần). Kiểm tra: `node --check main.js` OK; `grep -n "museWorkerWindow\|executePromptOnMuse\|waitMuseGaveUp\|PERSIST_SESSION" main.js` rỗng.
- [ ] **Step 6: Chạy lại 4 test** `for f in engine/*.test.js; do node $f || exit 1; done` → 4 dòng OK.
- [ ] **Step 7: Commit** — "Dây chuyền task chạy trên Chrome thật thay cửa sổ Electron".

### Task 6: Build + kiểm tra thật (cần người dùng OK từng bước)

**Files:** không sửa code (sửa lỗi phát sinh thì commit riêng).

- [ ] **Step 1:** Hỏi người dùng OK build. Kiểm tra `~/Library/Application Support/muse-studio-pro/tasks.json` không còn task `queued`/`processing`. `npm run pack`; `grep -a -c '__mss' "dist/mac-arm64/Muse Studio Pro.app/Contents/Resources/app.asar"` ≥ 1; tắt app cũ, mở app mới.
- [ ] **Step 2:** Người dùng đăng nhập Muse trong cửa sổ Chrome app mở ra → Chrome tự thu nhỏ, UI báo đã kết nối.
- [ ] **Step 3 (người dùng OK gửi):** task ảnh từ UI → `succeeded`, file trong `~/Movies/MuseStudioPro/storyboard`.
- [ ] **Step 4 (người dùng OK gửi):** task video gắn ảnh vừa tạo → mp4 trong `~/Movies/MuseStudioPro`, hiện trong Kho.
- [ ] **Step 5 (người dùng OK gửi):** `POST /api/v1/tasks` với `kind:'video', ratio:'9:16'` → task có `ratio`, Muse nhận dòng `Tạo video · tỷ lệ 9:16 dọc`.
- [ ] **Step 6 (người dùng OK):** khi video đang chạy, tắt app rồi mở lại → task vẫn `processing`, xong thì `succeeded` (không gửi lần 2: số phiên mới trên Muse không tăng).
- [ ] **Step 7:** Cập nhật memory (`muse-open-issues`, `meosu-competitor`, `muse-quiet-ask` → ghi đã bỏ hỏi lại).
