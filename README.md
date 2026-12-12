# Kênh cập nhật – Phần mềm Hỗ trợ giải quyết vụ án hình sự

Viện kiểm sát nhân dân khu vực 3 – Quảng Trị.

Kho này chỉ dùng để phần mềm đã cài trên máy tự tải bản cập nhật:

- `manifest.json`: phiên bản và mã SHA-256 của các file.
- `manifest.sig`: chữ ký số RSA-3072 của `manifest.json`; trình cài đặt 1.5 trở lên từ chối mọi bản cập nhật không có chữ ký hợp lệ.
- `app.html`: giao diện phần mềm (không chứa dữ liệu).
- `kho.js`: kho kiến thức đã mã hóa AES-256; chỉ phần mềm do đơn vị cài đặt mới giải mã được.

Không chứa dữ liệu vụ án. Phần mềm chỉ tải về từ kho này, không gửi dữ liệu nào lên.
