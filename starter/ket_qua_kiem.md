# Phiếu kết quả kiểm

Họ tên: Nguyễn Vũ Long
Lớp: CNTT3
Trình duyệt và phiên bản (chrome://version hoặc edge://version): 159.0.8154.113

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 106/106 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | Chưa xác minh: dịch vụ W3C không trả kết quả kiểm tra trong lần thử này |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | Chưa xác minh: dịch vụ W3C không trả kết quả kiểm tra trong lần thử này |
| 390 px: phần đầu trang xếp dọc hay một hàng; khung lọc ẩn hay hiện; số thẻ mỗi dòng | Đo bằng Chrome ở chế độ thiết bị: xếp dọc (cao 321 px); khung lọc ẩn; 1 thẻ mỗi dòng (rộng 358 px) |
| 768 px: phần đầu trang xếp dọc hay một hàng; khung lọc ẩn hay hiện; số thẻ mỗi dòng | Đo bằng Chrome ở chế độ thiết bị: xếp dọc (cao 321 px); khung lọc ẩn; 2 thẻ mỗi dòng (rộng 344 px) |
| 1024 px: phần đầu trang xếp dọc hay một hàng; khung lọc rộng bao nhiêu; số thẻ mỗi dòng; nút Giỏ hàng cao bao nhiêu | Đo bằng Chrome ở chế độ thiết bị: xếp một hàng (cao 70,6 px); khung lọc hiện, rộng 220 px; 4 thẻ mỗi dòng (rộng 165 px); nút Giỏ hàng cao 45,6 px |
| 1280 px: phần đầu trang xếp dọc hay một hàng; khung lọc ẩn hay hiện; số thẻ mỗi dòng | Đo bằng Chrome ở chế độ thiết bị: xếp một hàng (cao 70,6 px); khung lọc hiện; 4 thẻ mỗi dòng (rộng 229 px) |
| Kéo bề rộng từ 320 px tới 1400 px: có lúc nào hiện thanh cuộn ngang không | Đo trong Chrome ở chế độ thiết bị tại các bề rộng từ 320 đến 1400 px: không có thanh cuộn ngang |
| Ngăn Styles ở 1024 px, chọn một thẻ: dòng `flex-basis` nào đang thắng, nằm trong khối `@media` nào; dòng nào bị gạch | `flex-basis: 20%` trong `@media (min-width: 1024px)` thắng; `flex-basis: 40%` trong `@media (min-width: 768px)` và cơ sở `100%` từ `flex: 1 1 100%` bị ghi đè |
