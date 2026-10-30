# Plan làm lại UI/UX Muse Studio Pro — theo khung Hermes CRM (2026-10-09)

Mẫu tham chiếu: `~/Documents/New project/hermes-crm/public`. Lấy từ đó:
- bộ biến màu sáng/tối (`style.css` `:root`, `[data-theme="dark"]`);
- 7 tông trạng thái (`js/status.js`);
- cách dựng khối dùng chung (`js/ui.js`): thẻ, ô số, toast, khung chờ, ô trống;
- menu trái chia nhóm và header có breadcrumb.

**Không chép** Tailwind CDN và cách đảo bảng màu trong `theme.js`. Hermes dùng cách đó vì module cũ viết class tối. Muse là CSS thuần nên chỉ cần thay biến.

Nguyên tắc chung:
- Chỉ sửa `ui/` (index.html, app.css, app.js). Riêng GĐ5 đụng `main.js`, phải có anh gật.
- Không đổi IPC hay `preload.js` trừ khi ghi rõ.
- Mỗi GĐ:
  - `npm run pack`;
  - chụp màn thật cả Sáng lẫn Tối gửi anh;
  - anh gật mới sang GĐ sau.

---

## Hiện trạng (đo 2026-10-09)

| Vấn đề | Ở đâu |
|---|---|
| 30 chỗ `alert()`: render xong, lỗi, thiếu ảnh… đều chặn màn hình | `ui/app.js` |
| 128 chỗ `style="…"` viết tay. 8 kiểu nút khác nhau (`btn-capsule-*`, `btn-studio-*`, `btn-scene-action`, `btn-top-action`, `btn-text-danger`) | `ui/index.html` |
| Nền tối neon, chữ 11px, tiêu đề VIẾT HOA + emoji ở mọi nhãn. Khó đọc và không ăn nhập với Hermes | `ui/app.css` |
| Nút "Mở cửa sổ Muse trực tiếp" lặp ở từng tab. "Đăng nhập Muse" và "Mở thư mục" có cả trên thanh tiêu đề lẫn trong Cài đặt | index.html |
| **Không thấy tiến độ lượt render**: đang cảnh mấy/mấy, Muse đã render bao lâu, còn bao lâu thì quá 10 phút. Chuyển sang tab khác là mất dấu | tab Text→Video |
| Video ra rồi phải sang Kho mới xem. Video ghép chỉ báo bằng `alert` | queue + Kho |
| Text→Video và Image→Video là 2 màn, nhưng cùng đổ vào 1 hàng đợi. "Render ảnh này ngay" **đi vòng hàng đợi**: không mở chat mới, không chờ video | app.js `btnRenderImg2vidNow` |
| Tab CRM là đoạn code `fetch(...)` cho dev, người dùng không hiểu. Lệnh CRM cũng đi vòng hàng đợi | tab CRM, main.js |
| Trạng thái kết nối Muse chỉ hiện qua màu nút. Chân sidebar ghi "CRM Engine :48900" (thông tin cho dev) | sidebar |

---

## GĐ0 — Nền giao diện (khoảng ½ ngày)

**Chỗ sửa:** `ui/app.css` (viết lại phần biến + nút), `ui/index.html` (`<head>`), `ui/app.js` (thêm `toast`).

- **Biến màu** chép từ Hermes:
  - `--ink/--line/--canvas/--surface/--blue…`;
  - 7 tông `--t-ok|live|info|attn|warn|danger|muted`.
  - Có cả bản `[data-theme="dark"]`. Mặc định là Sáng, như Hermes.
- **Font:** Be Vietnam Pro, giống Hermes. Chữ tối thiểu 12px, nhãn 11px. Bỏ VIẾT HOA ở tiêu đề.
- **Nút còn 3 loại:** `.btn` (chính, xanh đặc), `.btn-ghost` (viền), `.btn-danger` (chữ đỏ). Thay dần 8 kiểu cũ và gỡ `style="…"` ở mọi chỗ đụng tới.
- **`toast(msg, tone)`** thay toàn bộ `alert()`. Giữ `confirm()` cho thao tác xoá hàng đợi.
- **Icon:** bớt emoji, chỉ giữ ở menu. Không thêm thư viện icon. Cần icon nào thì dùng vài SVG nhỏ viết thẳng trong HTML.

Kiểm tra: mọi màn vẫn bấm được; render 1 cảnh thì lỗi và xong đều hiện toast, không còn hộp alert.

## GĐ1 — Khung app: menu, header, trạng thái (khoảng ½ ngày)

**Chỗ sửa:** `ui/index.html` (sidebar + titlebar), `ui/app.js` (điều hướng, `onStatusUpdate`).

- **Menu trái chia nhóm** như Hermes:

  | Nhóm | Mục |
  |---|---|
  | SẢN XUẤT | Tạo video (gộp Text + Ảnh, xem GĐ2) · Từ LadiPage |
  | KHO & ĐĂNG | Kho video (số video) · Đăng Facebook |
  | KẾT NỐI | Tài khoản Muse · CRM / API · Cài đặt |

- **Header thay thanh tiêu đề**, chia 2 phía:
  - **Bên trái:** breadcrumb nhóm và tên màn.
  - **Bên phải, các chip:**
    - ● Muse: đã kết nối / chưa đăng nhập (bấm để mở đăng nhập);
    - ● Đang render cảnh 2/5 · 3:12, chỉ hiện khi đang chạy (bấm để về hàng đợi);
    - 👁 Xem Muse, nút duy nhất cho cả app;
    - 📁 Thư mục;
    - ☀/🌙.
- **Bỏ nút trùng:** "Mở cửa sổ Muse" ở từng tab, và "CRM Engine :48900" ở chân sidebar (chuyển vào màn CRM).
- **Nhớ lựa chọn:** màn đang mở và Sáng/Tối lưu trong `localStorage`, có try/catch như `CRMPrefs`.

## GĐ2 — Tạo video + hàng đợi sống (khoảng 1 ngày) ← quan trọng nhất

**Chỗ sửa:** `ui/index.html` (tab text2video + img2video gộp), `ui/app.js` (`renderQueue`, vòng render, `onVideoCompleted`). Phần render tách ra `ui/render.js`, vì app.js đã 1.3k dòng.

**Một màn "Tạo video", 2 cột:**

- **Trái — soạn:**
  - Ô kịch bản, mỗi dòng một cảnh.
  - Ảnh chung: kéo thả hoặc chọn file. Ảnh hiện thumbnail luôn, không cần sang tab Ảnh.
  - Phong cách, tỉ lệ, thời lượng và ghép video gom thành 1 hàng chip/ô chọn.
  - Nút chính "Đưa vào hàng đợi".
  - Chế độ "Từ ảnh" chỉ là 1 nút gạt trên ô kịch bản: điền sẵn gợi ý chuyển động, bắt buộc có ảnh.

- **Phải — hàng đợi sống**, dùng chung bộ trạng thái:

  | Trạng thái | Tông |
  |---|---|
  | Chờ | info |
  | Đang gửi lệnh | live |
  | Muse đang render (đồng hồ chạy) | live |
  | Xong | ok |
  | Lỗi | danger |
  | Đã dừng | muted |

  - **Mỗi thẻ cảnh:** ảnh nhỏ, câu lệnh rút gọn, chip trạng thái.
    - Xong thì phát được video ngay trong thẻ (`<video src="file://…">`), có nút "Mở trong Finder".
    - Lỗi thì hiện lý do ngay trong thẻ kèm nút **"Thử lại cảnh này"**, thay vì alert rồi dừng cả lượt.
  - **Đầu hàng đợi:** thanh tiến độ "2/5 cảnh · 6:40", nút Dừng, và dòng "Đoạn chat Muse mới đã mở" (từ bản sửa hôm nay).
  - **Lượt xong:** thẻ "Video ghép 50s" có 3 nút: phát, mở Finder, **Đăng Facebook** (mở màn Đăng với video chọn sẵn).
  - **Chip header** (GĐ1) cho thấy tiến độ dù đang ở màn khác.

## GĐ3 — Từ LadiPage thành 3 bước (khoảng ½ ngày)

**Chỗ sửa:** tab ladipage trong `index.html` và `app.js`. Không đổi `scrapeAndAnalyzeLadi`.

- Thanh bước **① Dán link → ② Chọn ảnh → ③ Chọn kịch bản → Đưa vào hàng đợi**. Bước chưa tới thì mờ.
- Đang bóc tách thì hiện khung chờ xám, như `UIK.skel`, thay vì nút quay.
- "Đưa vào hàng đợi" chuyển sang màn Tạo video, các cảnh đã có ảnh. Người dùng thấy ngay mà không phải tự tìm.

## GĐ4 — Kho video + Đăng Facebook (khoảng ½ ngày)

- **Kho:**
  - Lưới thẻ có khung hình đầu: `<video preload="metadata">`, không cần tạo ảnh bìa.
  - Lọc: Tất cả / Cảnh / Đã ghép / Từ CRM.
  - Mỗi thẻ có nút Phát, Finder, Đăng FB.
- **Đăng FB:**
  - Chọn video bằng thẻ có hình, không dùng ô `<select>` tên file.
  - Chưa có token thì hiện ô trống kèm nút "Kết nối Facebook", dẫn sang Cài đặt.
  - Lịch sử đăng thành dòng thời gian theo ngày.

## GĐ5 — CRM, Cài đặt, và gom mọi lệnh về 1 hàng đợi (khoảng ½ ngày, đụng main.js)

- **Màn CRM cho người dùng:**
  - chip "Đang nghe 127.0.0.1:48900";
  - danh sách lệnh nhận về kèm trạng thái;
  - đoạn code mẫu thu vào mục "Cho dev", mặc định đóng.
- **Cài đặt:** các thẻ Tài khoản Muse · Facebook · Lưu trữ · Giao diện (Sáng/Tối).
- **Gom về hàng đợi:** "Render ảnh này ngay" và lệnh CRM đều đi qua hàng đợi, để được mở chat mới, chờ video và thử lại như cảnh thường. → **Cần anh gật**: lệnh CRM sẽ phải xếp hàng thay vì gửi Muse ngay.

---

## Không làm đợt này
- Bảng lệnh ⌘K, menu thu gọn, bản điện thoại, Văn phòng 3D: app chạy trên máy, ít màn, chưa cần.
- Đa ngôn ngữ.
- Tailwind / React: CSS thuần đủ dùng, thêm build step chỉ thêm việc.

## Cần anh gật
1. **Mặc định Sáng** giống Hermes, kèm nút đổi Tối. Hay giữ Tối làm mặc định?
2. **Gộp Text→Video và Image→Video** thành 1 màn (GĐ2).
3. **Lệnh CRM và "Render ngay" xếp hàng** (GĐ5).
4. **`git init` thư mục `Muse-Studio-Desktop-Mac`** trước GĐ0. Hiện chưa có git, mà main.js từng bị mất một lần. Mỗi GĐ sẽ là 1 commit, lùi lại được.

Thứ tự đề xuất: GĐ0 → GĐ1 → GĐ2, rồi dừng cho anh dùng thử. GĐ3–5 làm sau.
