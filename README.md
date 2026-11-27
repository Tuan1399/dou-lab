# Duo Lab 2.0 — Realtime Room

Duo Lab là một ứng dụng web tĩnh có thể triển khai trên GitHub Pages. Hai thành viên mở cùng một phòng từ hai thiết bị; thử thách, XP, nhật ký, trạng thái trực tuyến và đồng hồ phiên làm việc được đồng bộ bằng Firebase Realtime Database.

## Có gì trong gói này?

- `index.html`: toàn bộ giao diện và mã ứng dụng.
- `firebase-database.rules.json`: quy tắc bảo vệ dữ liệu phòng, giới hạn hai thành viên.

## 1. Tạo Firebase project

1. Mở [Firebase Console](https://console.firebase.google.com/) và tạo một project.
2. Trong Project settings, thêm một ứng dụng Web (biểu tượng `</>`).
3. Sao chép các giá trị `apiKey`, `authDomain`, `projectId` và `appId`.
4. Vào **Authentication → Sign-in method** và bật **Anonymous**.
5. Vào **Realtime Database → Create Database**. Chọn vùng gần Việt Nam, chẳng hạn Singapore nếu có trong danh sách. Sao chép Database URL hiển thị trong Firebase Console.
6. Mở tab **Rules** của Realtime Database, thay nội dung bằng toàn bộ JSON trong `firebase-database.rules.json`, sau đó nhấn **Publish**.

Không bật chế độ đọc/ghi công khai. Không dùng quy tắc test-mode cho phòng thật. Các quy tắc trong file này cho phép hai tài khoản ẩn danh tham gia mỗi phòng; chỉ hai UID trong phòng mới đọc hoặc ghi dữ liệu nhiệm vụ và đồng hồ.

Tài liệu Firebase chính thức:
- [Thêm Firebase vào ứng dụng web](https://firebase.google.com/docs/web/setup)
- [Realtime Database cho web](https://firebase.google.com/docs/database/web/start)
- [Đăng nhập ẩn danh](https://firebase.google.com/docs/auth/web/anonymous-auth)

## 2. Đưa lên GitHub Pages

1. Tạo một repository GitHub mới.
2. Tải `index.html` và `firebase-database.rules.json` lên thư mục gốc repository.
3. Vào **Settings → Pages**.
4. Chọn **Deploy from a branch**, nhánh `main`, thư mục `/ (root)`, rồi lưu.
5. Mở địa chỉ GitHub Pages được cung cấp. Cần truy cập bằng HTTPS để các tính năng trình duyệt và Firebase hoạt động ổn định.

## 3. Kết nối thiết bị thứ nhất và tạo phòng

1. Mở trang Duo Lab trên thiết bị thứ nhất.
2. Nhấn nút bánh răng ở góc trên.
3. Điền 5 trường cấu hình Firebase: API key, Auth domain, Project ID, Database URL và App ID. Các giá trị này lấy từ ứng dụng Web và Realtime Database trong Firebase Console.
4. Nhập tên hiển thị của bạn.
5. Nhấn **Kết nối và tạo phòng**.
6. Sau khi phòng được tạo, sao chép liên kết mời hoặc mã phòng.

## 4. Thiết bị thứ hai tham gia

1. Mở liên kết mời trên thiết bị thứ hai (hoặc mở trang Duo Lab và nhập mã phòng).
2. Nhập cùng cấu hình Firebase project.
3. Nhập tên hiển thị riêng.
4. Nhấn **Tham gia**.

Mỗi trình duyệt sẽ được Firebase cấp một tài khoản ẩn danh. Trình duyệt sẽ giữ thông tin đăng nhập đó. Không xóa dữ liệu trang web hoặc dữ liệu trình duyệt khi đang dùng phòng, vì tài khoản ẩn danh gắn với thiết bị/trình duyệt đó.

## 5. Dùng đồng hồ chung

1. Chọn thử thách trong danh sách ở thẻ **Phiên làm việc trực tiếp**.
2. Một trong hai người nhấn **Bắt đầu**.
3. Cả hai thiết bị sẽ thấy cùng một đồng hồ. Có thể tạm dừng, tiếp tục hoặc kết thúc phiên từ một trong hai thiết bị.
4. Khi kết thúc, thời lượng được cộng vào tổng thời gian đã dành cho thử thách và xuất hiện trong nhật ký.

Đồng hồ lưu mốc thời gian và thời lượng đã tích lũy ở Firebase; nó không phụ thuộc vào một bộ đếm JavaScript chạy liên tục trên trang. Nếu cả hai đóng trang khi phiên đang chạy, thời gian vẫn tiếp tục được tính đến khi một người quay lại và tạm dừng/kết thúc.

## Lưu ý về bảo mật và vận hành

- Liên kết/mã phòng là thông tin mời riêng. Chỉ gửi cho người bạn muốn tham gia.
- Firebase Web API key được thiết kế để xuất hiện trong ứng dụng web. Bảo vệ dữ liệu bằng Authentication và Realtime Database Rules; không dựa vào việc giấu API key.
- Quy tắc hiện tại giới hạn phòng còn hai vị trí `u1` và `u2`. Đây là ứng dụng dành cho nhóm nhỏ, không phải hệ thống xác thực danh tính mạnh.
- Hai thành viên nên dùng hai trình duyệt hoặc thiết bị riêng. Nếu dùng cùng một trình duyệt, Firebase sẽ nhận diện đó là cùng một tài khoản ẩn danh.
- Tác vụ cập nhật dữ liệu được thực hiện bằng transaction để giảm nguy cơ một người ghi đè thay đổi mới của người kia.
- Bản sao lưu JSON có thể tải từ tab **Nhật ký**.
- Nếu gặp `PERMISSION_DENIED`, kiểm tra Anonymous Authentication đã bật và đã Publish đúng `firebase-database.rules.json`.
