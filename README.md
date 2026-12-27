# Luyện Anh B1 Pro

Ứng dụng luyện tiếng Anh trình B1 cho Windows 10 và 11 (64-bit), giao diện tiếng Việt. Thay cho Sổ tay B1, cài riêng, dữ liệu riêng.

## Cài đặt
1. Tải 5 phần bộ cài `Cai-dat-Luyen-Anh-B1-Pro.exe.1` đến `.5` trong kho này, hoặc dùng bộ cài nguyên tệp được gửi riêng.
2. Bấm đúp bộ cài. Bộ cài chưa có chữ ký số trả phí nên Windows có thể hiện "Windows protected your PC": bấm "More info", rồi "Run anyway". Chỉ làm vậy khi tệp tải từ đúng kho này.
3. Lần mở đầu, ứng dụng hỏi tên đăng nhập và mật khẩu cho bố mẹ và cho bé. Tài khoản và kết quả học chỉ lưu trên máy (thư mục %APPDATA%\Luyen Anh B1 Pro).

## Tự cập nhật
Ứng dụng đọc `ban-moi.json` ở kho này, kiểm tra chữ ký Ed25519 bằng khóa công khai có sẵn trong ứng dụng, rồi mới tải bài học hoặc bộ cài mới. Bộ cài nằm thành nhiều phần dưới 25 MB; ứng dụng tự ghép và kiểm tra mã SHA-256 trước khi cài.

Kho phải để công khai thì máy mới tải được.
