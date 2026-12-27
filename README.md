# BÀI TẬP 1: TẠO ỨNG DỤNG VỚI MIT APP INVENTOR
 
- **Họ và tên:** Đàm Ngọc Sơn
- **MSSV:** K235480106061
- **Lớp:** K59KTP.K01
- **Môn học:** Phát triển ứng dụng trên thiết bị di động
 
## Đề bài
 
1. Trình bày hiểu biết về MIT App Inventor.
2. Tạo app 3 màn hình: giới thiệu bài toán, thông tin tác giả, giải toán.
3. Xuất APK, cài trên máy ảo và điện thoại Android thật, đánh giá kết quả.
4. Đưa bài lên GitHub.
 
**Bài toán:** giải phương trình bậc nhất `ax + b = 0`.
 
## 1. Giới thiệu MIT App Inventor
 
MIT App Inventor là công cụ lập trình trực quan chạy trên trình duyệt, do MIT quản lý, dùng để tạo ứng dụng di động bằng cách kéo thả.
 
- **Designer:** thiết kế giao diện.
- **Blocks:** ghép khối lệnh xử lý sự kiện và tính toán.
- **Build:** xuất file APK cài trên Android.
 
Ưu điểm: dễ học, không phải gõ code, thử nhanh. Hạn chế: khó làm ứng dụng lớn, ít tùy biến giao diện.
 
## 2. Tạo project
 
### 2.1. Đăng nhập
 
Vào https://ai2.appinventor.mit.edu và đăng nhập bằng tài khoản Google.
 
![Trang App Inventor sau khi đăng nhập](image/img.png)
 
*Hình 1: Trang App Inventor sau khi đăng nhập*
 
### 2.2. Đặt tên project
 
Chọn **Start new project**, nhập `GiaiPTBac1`, bấm **OK**.
 
![Tạo project mới](image/img_1.png)
 
*Hình 2: Tạo project mới*
 
![Màn hình Designer của project mới](image/img_2.png)
 
*Hình 3: Màn hình Designer của project mới*
 
### 2.3. Thêm màn hình
 
Bấm dấu **+** cạnh ô **Screens**, tạo `ScreenTacGia` và `ScreenGiai`.
 
![Thêm ScreenTacGia](image/img_3.png)
 
*Hình 4: Thêm ScreenTacGia*
 
![Thêm ScreenGiai](image/img_4.png)
 
*Hình 5: Thêm ScreenGiai*
 
## 3. Thiết kế giao diện
 
### 3.1. Màn hình chính (Screen1)
 
Kéo 1 **Label** (đề bài) và 2 **Button**: `btnVaoGiai` (Giải toán), `btnTacGia` (Thông tin tác giả). Đổi chữ ở thuộc tính **Text**.
 
![Kéo thả thành phần vào Screen1](image/img_5.png)
 
*Hình 6: Kéo thả thành phần vào Screen1*
 
![Thuộc tính thành phần trên Screen1](image/img_6.png)
 
*Hình 7: Thuộc tính thành phần trên Screen1*
 
### 3.2. Màn hình tác giả (ScreenTacGia)
 
Thêm các Label họ tên, MSSV, lớp và Button `btnVe` (Quay lại).
 
![Giao diện ScreenTacGia](image/img_7.png)
 
*Hình 8: Giao diện ScreenTacGia*
 
### 3.3. Màn hình giải toán (ScreenGiai)
 
Thêm 2 **TextBox** `txtA`, `txtB` (Hint là `Nhập a`, `Nhập b`), Button `btnGiai`, Label `lblKQ`, Button `btnVe`.
 
![Giao diện ScreenGiai](image/img_8.png)
 
*Hình 9: Giao diện ScreenGiai*
 
## 4. Lập trình bằng Blocks
 
### 4.1. Screen1
 
Bấm `btnVaoGiai` thì mở `ScreenGiai`, bấm `btnTacGia` thì mở `ScreenTacGia`.
 
![Blocks của Screen1](image/img_9.png)
 
*Hình 10: Blocks của Screen1*
 
### 4.2. ScreenTacGia
 
Bấm `btnVe` thì **close screen**.
 
![Blocks của ScreenTacGia](image/img_10.png)
 
*Hình 11: Blocks của ScreenTacGia*
 
### 4.3. ScreenGiai
 
Khi bấm `btnGiai`:
 
1. Nếu `a` hoặc `b` không phải số thì báo nhập số.
2. Nếu `a = 0` và `b = 0` thì phương trình vô số nghiệm.
3. Nếu `a = 0` và `b ≠ 0` thì phương trình vô nghiệm.
4. Còn lại: `x = (0 - b) / a`.
 
![Khối xử lý nút Giải](image/img_11.png)
 
*Hình 12: Khối xử lý nút Giải*
 
## 5. Xuất file APK
 
### 5.1. Build
 
Chọn **Build → Android App (.apk)**.
 
![Build ứng dụng](image/img_14.png)
 
*Hình 13: Build ứng dụng*
 
### 5.2. APK và mã QR
 
APK là gói cài đặt Android. Mã QR chứa link tải APK, dùng điện thoại quét để tải (link có hạn khoảng 2 giờ).
 
![Hộp thoại có mã QR và nút tải](image/img_13.png)
 
*Hình 14: Hộp thoại có mã QR và nút tải*
 
## 6. Cài đặt
 
### 6.1. Trên máy ảo
 
Mở máy ảo Android rồi kéo thả file APK vào.
 
![Ứng dụng trên máy ảo](image/img_15.png)
 
*Hình 15: Ứng dụng trên máy ảo*
 
## 7. Chạy thử
 
### 7.1. Giao diện
 
Mở app và chuyển qua lại giữa các màn hình.
 
![Màn hình chính](image/img_17.png)
 
*Hình 16: Màn hình chính*
 
![Màn hình tác giả](image/img_16.png)
 
*Hình 17: Màn hình tác giả*
 
![Màn hình giải toán](image/img_18.png)
 
*Hình 18: Màn hình giải toán*
 
### 7.2. a = 2, b = -4
 
Mong đợi: `x = 2`.
 
![Màn hình kết quả](image/img_19.png)
 
*Hình 19: Màn hình kết quả*
 
### 7.3. Bỏ trống a
 
Mong đợi: báo nhập số.
 
![Thông báo nhập số](image/img_20.png)
 
*Hình 20: Thông báo nhập số*
 
**Đánh giá:** _(điền sau khi chạy thử)_
 
## 8. Đưa lên GitHub
 
### 8.1. Xuất source
 
Chọn **Projects → Export selected project (.aia)**. Để file `.aia`, `.apk`, `README.md` và thư mục `image` chung một chỗ.
 
![Xuất file .aia](image/img_21.png)
 
*Hình 21: Xuất file .aia*
 
### 8.2. Commit và push
 
```bash
git init
git add .
git commit -m "App giai phuong trinh bac nhat"
git branch -M main
git remote add origin https://github.com/TEN_USER/GiaiPTBac1.git
git push -u origin main
```
 