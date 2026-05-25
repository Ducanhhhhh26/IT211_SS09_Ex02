# Phân tích log level theo SRS

## Quy tắc đúng
- **Thành công** -> `INFO`
- **Người dùng nhập sai mã / mã hết hạn** -> `WARN`
- **Lỗi chết logic / database** -> `ERROR`

## Áp dụng cho 3 trường hợp trong đề
1. `VIP` áp dụng thành công cho user -> `INFO`
2. `EXPIRED` là lỗi nghiệp vụ do mã hết hạn -> `WARN`
3. Các trường hợp còn lại liên quan lỗi hệ thống / DB -> `ERROR`

## Kết luận
Trong `DemoService.java`, các lệnh log cần được tách đúng theo mức độ:
- `logger.info(...)` cho luồng thành công
- `logger.warn(...)` cho lỗi nghiệp vụ do người dùng nhập sai hoặc mã hết hạn
- `logger.error(...)` cho lỗi hệ thống hoặc database

