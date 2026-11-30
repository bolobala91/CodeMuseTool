# HaoHao (Muse Studio Pro)

App Electron tạo video hàng loạt bằng Muse AI. Điều khiển Google Chrome thật qua CDP.

## 1. Chạy từ source (Windows)

Cần: Node.js LTS, Google Chrome.

1. Copy thư mục `bin` (có `ffmpeg.exe`, `ffprobe.exe`) từ app đã cài vào thư mục `bin` của project:
   `C:\Users\<tên>\AppData\Local\Programs\HaoHao\resources\bin`
2. Mở Command Prompt trong thư mục project:
   ```
   npm install
   npm start
   ```
3. Kiểm thử phần engine: `npm test`

Trong **Studio**, chọn task có ảnh kết quả trong hàng đợi, rồi bấm **Dùng làm tham chiếu** dưới ảnh muốn dùng. Ảnh được thêm vào khung **Ảnh tham chiếu** (tối đa 6) cho lượt tạo ảnh hoặc video tiếp theo; có thể bấm ✕ để bỏ.

## 2. Đóng gói ra file Setup

```
npm run dist
```
File cài nằm ở `dist\HaoHao-Setup-1.0.0.exe`. Chỉ thử bản chạy nhanh không cài: `npm run pack`.

## 3. Đưa lên Git

1. Tạo repo **Private** trên github.com (code là Proprietary).
2. Trong thư mục project:
   ```
   git init
   git add .
   git commit -m "Khôi phục code HaoHao 1.0.0"
   git branch -M main
   git remote add origin https://github.com/<tài-khoản>/haohao.git
   git push -u origin main
   ```
3. Mỗi lần sửa xong: `git add .` → `git commit -m "mô tả"` → `git push`.

`bin/` bị bỏ qua trong git vì ffmpeg quá nặng. Hãy cất bản sao ffmpeg riêng (Drive).

## 4. Khi Muse đổi cách truy cập

Mọi thứ nói chuyện với Muse nằm trong `engine/muse-page.js` (script chạy trong trang Muse)
và `engine/muse-runner.js` (đăng nhập, vòng chạy). Sửa ở đó, chạy `npm test`, rồi `npm start`.
