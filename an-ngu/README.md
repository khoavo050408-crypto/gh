# Bé ăn bé ngủ

Web tĩnh (HTML thuần) theo dõi ăn uống, giấc ngủ, uống nước, tâm trạng. Bắt buộc chụp ảnh khi ghi nhận bữa ăn và giấc ngủ.
Dữ liệu và ảnh lưu trong IndexedDB trên chính điện thoại, không có server.

## Cấu trúc
- index.html: toàn bộ ứng dụng
- manifest.webmanifest, icon.svg: để thêm ra màn hình chính
- vercel.json: cấu hình Vercel (quyền camera, header bảo mật)

## Deploy lên Vercel

### Cách 1: Kéo thả (nhanh nhất, không cần cài gì)
1. Vào https://vercel.com/new và đăng nhập.
2. Kéo cả thư mục `an-ngu` vào khung upload (hoặc dùng Vercel CLI bên dưới).
3. Framework Preset chọn "Other", để trống Build Command và Output Directory.
4. Bấm Deploy, lấy link dạng https://ten-du-an.vercel.app.

### Cách 2: Vercel CLI
```bash
npm i -g vercel
cd an-ngu
vercel login
vercel --prod
```
Các câu hỏi hiện ra cứ nhấn Enter (project mới, thư mục hiện tại `./`).

### Cách 3: GitHub
```bash
cd an-ngu
git init && git add . && git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/<ten-ban>/an-ngu.git
git push -u origin main
```
Sau đó vào vercel.com/new, Import repo đó, bấm Deploy. Mỗi lần push sau sẽ tự deploy lại.

## Dùng trên điện thoại
- Mở link bằng Safari (iPhone) hoặc Chrome (Android).
- Thêm ra màn hình chính: iPhone chọn Chia sẻ > Thêm vào MH chính; Android chọn menu > Cài đặt ứng dụng.
- Vào tab Cài đặt trong web để chỉnh tên, lời nhắn, giờ nhắc và bật thông báo.
- Nhớ dùng link HTTPS (Vercel mặc định có) thì camera mới hoạt động.

## Lưu ý
- Xóa dữ liệu trình duyệt hoặc đổi máy sẽ mất ảnh. Dùng nút "Tải bản sao lưu" trong Cài đặt để lưu lại.
- Thông báo chỉ chạy khi trang đang mở.
