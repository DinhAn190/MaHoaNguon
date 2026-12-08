# LAB 5 – Hàm băm, Chứng chỉ số, BCrypt

Đặng Đình An – MSSV 11150080001 – Học phần An toàn và bảo mật thông tin

Ứng dụng Java Swing (Maven, NetBeans) minh họa hàm băm, kiểm tra toàn vẹn tệp, chứng chỉ X.509 và băm mật khẩu, có lưu lịch sử vào SQL Server.

## Đã làm được

- **5.1 MD5:** băm văn bản ra 32 ký tự HEX; MD5("abc") đúng giá trị chuẩn; đổi 1 ký tự thì kết quả khác hoàn toàn.
- **5.2 SHA:** SHA-1 / SHA-256 / SHA-512 (40 / 64 / 128 ký tự HEX), khớp giá trị chuẩn của "abc".
- **5.3 Toàn vẹn tệp:** lưu SHA-256 vào tệp `.sha256`; tệp nguyên vẹn → MATCH, sửa 1 chữ số → MISMATCH.
- **5.4 X.509:** tạo chứng chỉ tự ký RSA 2048 bit, ký SHA256withRSA; lưu PEM, mở được bằng Windows (sha256RSA, lab5.local).
- **5.5 BCrypt:** băm mật khẩu có salt (cùng mật khẩu ra chuỗi khác nhau), xác minh đúng/sai; đăng ký, đăng nhập qua SQL Server, bảng chỉ lưu chuỗi `$2a$12$...`.
- **SQL Server:** lưu lịch sử băm, chứng chỉ đã tạo và tài khoản BCrypt vào 3 bảng của database `LAB5_HamBam`.

## Khó khăn và cách khắc phục

- **SSMS báo Login failed (18456) với lab5_user:** chưa có tài khoản hoặc sai mật khẩu → vào bằng Windows Authentication, chạy lại `02_TAO_TAI_KHOAN.sql` hoặc `ALTER LOGIN ... WITH PASSWORD`.
- **Không đổi được `.pem.txt` thành `.crt`:** Windows ẩn đuôi `.txt` nên tệp vẫn mở bằng Notepad → bật File name extensions hoặc Save as với kiểu All files.
- **Lịch sử băm trống:** băm trước khi Test Connection hoặc trên cửa sổ mở bằng Run File → chạy F6, kết nối SQL rồi mở các bài từ menu.
- **Chứng chỉ và tài khoản không hiện trong form lịch sử:** form chỉ đọc bảng `HashHistory` → xem 2 bảng còn lại bằng `03_KIEM_TRA.sql` trong SSMS.

## Chạy

1. Chạy `01_TAO_CSDL.sql` và `02_TAO_TAI_KHOAN.sql` trong SSMS.
2. Mở project trong NetBeans → Clean and Build → F6.
3. Bấm Kết nối SQL Server → Test Connection, rồi mở các bài từ menu.
4. Kiểm tra dữ liệu bằng `03_KIEM_TRA.sql`.

