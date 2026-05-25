1. Bối cảnh & Nghiệp vụ:
   File log của hệ thống đang bị "ngập rác". Sếp không thể lọc được đâu là lỗi hệ thống (cần sửa gấp), đâu là lỗi do khách hàng nhập sai (không cần quan tâm).

2. Quy tắc nghiệp vụ:
   Thành công -> INFO.

Người dùng nhập sai mã/mã hết hạn -> WARN.

Lỗi chết logic/database -> ERROR.

3. Vấn đề hiện tại:
   Code đang dùng toàn bộ là logger.info() cho mọi tình huống.

4. Mã nguồn:
   if (code.equals("VIP")) {

            logger.info("Áp dụng thành công cho user: {}", userId);

        } else if (code.equals("EXPIRED")) {

            logger.warn("Mã giảm giá đã hết hạn: {}", code); // Lỗi nghiệp vụ

        } else {

            logger.error("Lỗi mất kết nối DB khi check mã: {}", code); // Lỗi hệ thống

        }



5. Yêu cầu nộp bài:
   Phân tích:
   File: Tạo 1 file phan_tich.md hoặc phan_tich.txt ở thư mục root của dự án (cùng cấp với build.gradle).
   Yêu cầu: Xác định lại cấp độ log đúng cho 3 trường hợp trên.
   Thực thi: Trong DemoService.java, sửa lại các lệnh logger.info() thành INFO, WARN, ERROR tương ứng.