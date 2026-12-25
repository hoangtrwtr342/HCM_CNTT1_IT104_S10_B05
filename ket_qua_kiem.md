# Phiếu kết quả kiểm

Họ tên: ...
Lớp: ...
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Electron 43.8.13 / Chromium 150.0.7871.250

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 81/81 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | Không xác định — dịch vụ W3C đang offline do sự cố; không thể gửi tệp và nhận kết quả |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | Không xác định — trình kiểm CSS W3C đang offline do sự cố; không thể gửi tệp và nhận kết quả |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | Mỗi dòng có 1 thẻ sản phẩm; mỗi dòng có 2 cột chân trang; không có thanh cuộn ngang |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | 151.5 px |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Trắng (`#ffffff`). Bộ chọn `.footer-col h2` có độ đặc hiệu 0-1-1 (1 class, 1 thẻ), trong khi `h1, h2, h3` có 0-0-1 (chỉ thẻ); độ đặc hiệu cao hơn thắng dù viết ở đầu tệp |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Xanh mưa (`#1f5f8b`). Cả `h2` ở đầu và `h1, h2, h3` ở sau đều có độ đặc hiệu 0-0-1 (chỉ thẻ); quy tắc có cùng độ đặc hiệu và đứng sau trong tệp thắng |

Kiểm tra hình ảnh: ở 768 px và 1280 px bố cục nhìn phù hợp; mỗi hàng chân trang có 4 cột. Phần thử độ ưu tiên đã được khôi phục về quy tắc cuối cùng `.footer-col h2` màu trắng.
