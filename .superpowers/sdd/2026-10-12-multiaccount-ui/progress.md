# SDD ledger — plan: docs/superpowers/plans/2026-10-12-multiaccount-ui.md
Pre-flight: T2 dùng Account/Settings của T1; T4 dùng T1-3; T5-8 dùng IPC của T4 — tên khớp trong plan.
Task 1: complete (commits dac8cce..9ac8a55, tests: node engine/accounts.test.js → OK)
Task 2: Ruling: task dở cũng cần loggedIn !== false và còn luồng (không chỉ 'đang bật' như spec) — dò khi chưa đăng nhập chắc chắn lỗi, vượt luồng thì mất kiểm soát số Chrome làm việc — sai thì task dở chờ tới khi đăng nhập lại
Task 2: complete (commits 9ac8a55..2858b29, tests: node engine/scheduler.test.js → OK)
Task 3: complete (commits 2858b29..0c6b925, tests: muse-page.test + muse-runner.test → OK; quota() thật trên trang Muse → pct 5)
Task 4: Ruling: logic pump/chạy task tách ra engine/pool.js thay vì viết trong main.js — test được Review Focus 4,5 — nếu sai: chỉ là vị trí file
Task 4: Ruling: runOne dò đăng nhập (~1 phút) trước khi gửi task chờ, không ensureLogin từng task — tránh bật Chrome giữa lúc chạy — nếu sai: task về hàng đợi kèm lỗi "chưa đăng nhập"
Task 4: Ruling: không sửa crm-server.js; /api/status nhận accounts qua updateStatus() sẵn có — ít diff hơn — nếu sai: thêm callback
Task 4: Ruling: bỏ IPC task-hold; "Chỉ thêm vào hàng đợi" gửi held:true qua task-submit, task-run bỏ cờ — một đường duy nhất — nếu sai: thêm 1 handler
Task 4: complete (commits 0c6b925..b7cd8ee, tests: engine/*.test.js → 6/6 OK, node --check main.js preload.js OK)
Task 5: Ruling: Số ảnh N = N task riêng expect:1 mỗi prompt — đúng plan "mỗi prompt × số ảnh → task" — nếu sai: đổi sang 1 task expect:N
Task 5: Ruling: app.css tỉa + nối thêm, không viết lại — diff nhỏ nhất — nếu sai: CSS thừa vài khối
Task 5: Ruling: task-store chép ảnh thuộc task khác khi add — Tạo lại/Sửa không mất ảnh khi xoá task cũ — nếu sai: tốn chút dung lượng
Task 5: Ruling: cột Studio 260-320 | ≥340 | 260-340 — ở 1280px cột hàng đợi 272px quá hẹp — nếu sai: chỉnh số
Task 5: complete (commits b7cd8ee..5d5f419, tests: engine/*.test.js → 6/6 OK, xem thử 1280px qua stub: 3 cột, không lỗi console, gửi 2 prompt×2 ảnh → 4 task)
Task 6: Ruling: bỏ chặn isConnected trước khi chạy — pool tự lo đăng nhập, lý do chờ hiện ở thanh trên — nếu sai: thêm kiểm tra checkLogins trước runQueue
Task 6: Ruling: fb.js giữ toàn bộ code FB (thẻ token trong Cài đặt + tab Đăng) và tab API/log CRM — dùng chung activeUserConfig — nếu sai: tách file
Task 6: Ruling: ladi.js dùng nội bộ Kịch bản qua window.App.script — 1 hàng đợi chung — nếu sai: chuyển hàng đợi sang module riêng
Task 6: Ruling: 2 video lỗi liên tiếp → ngừng nhận video mới — giữ bảo vệ lượt như bản cũ — nếu sai: bỏ failStreak
Task 6: Ruling: window.__selectVideoForFb → App.selectVideoForFb — theo quy ước window.App — nếu sai: đổi tên lại
Task 6: complete (commits 5d5f419..b901510, tests: engine/*.test.js → 6/6 OK; stub: Kịch bản thêm 1 video tự chạy, Dừng OK, LadiPage nhận khối cài đặt, Đăng FB chọn video, API hiện curl, không lỗi console)
Task 7: Ruling: main thêm pausedUntil vào từng tài khoản trong accountsView — 1 nguồn logic hạn mức (scheduler), renderer không chép lại — nếu sai: chép pausedUntil sang renderer
Task 7: Ruling: fmtDate tự ghép dd/mm — Chromium vi-VN ra "15-10" — nếu sai: không
Task 7: complete (commits b901510..f74de5a, tests: engine/*.test.js → 6/6 OK; stub: chip "Tài khoản 2: Nghỉ – hết hạn mức (tới 15/10)", thanh 100%/42% đúng, Xoá có xác nhận, không lỗi console)
Task 8: Ruling: fmtTime cũng ra "12-10" (vi-VN Chromium) — dựng lại từ toLocaleTimeString + fmtDate — sai thì chỉ lệch định dạng giờ.
Task 8: Ruling: thứ tự ghép = thứ tự bấm chọn (hiện "thứ tự ghép n" trên thẻ) — plan không nói thứ tự — sai thì video ghép lệch thứ tự, người dùng chọn lại.
Task 8: complete (commits f74de5a..66625aa, tests: engine/*.test.js trừ chrome → 6/6 pass; stub: lọc 3/1/2, chọn 2 → ghép, xoá, cài đặt lưu/chọn thư mục OK)
Final review: self-review (no subagent tool) — Review Focus 1,2,4,5 đúng (accounts.js fallback 'default'; scheduler dò task cũ trên 'default'; running Map theo taskId, dọn ở finally; hết hạn mức → refreshQuota + pausedUntil trước khi trả queued, không tốn lượt).
Final: Ruling: RF3 — tắt/đăng xuất TK có task dở (không đang chạy, vd sau khởi động lại) thì task giữ 'processing' tới khi bật/đăng nhập lại; xoá TK thì releaseAccount gửi lại — gửi lại tự động tốn lượt Muse, sessionId chỉ dò được trên đúng TK đó — cost if wrong: người dùng thấy task "đang làm" đứng yên, phải bật lại TK hoặc huỷ tay.
Final: minor (deferred): Cài đặt để trống ô số → gửi 0, main kẹp về min thay vì giữ giá trị cũ.
