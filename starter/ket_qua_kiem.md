# Phiếu kết quả kiểm

Họ tên: Lê Quốc Minh Quân
Lớp: HCM\_KS26\_CNTT2
Trình duyệt và phiên bản (chrome://version hoặc edge://version): edge

|Việc kiểm|Kết quả bạn thấy|
|-|-|
|`python kiem\_tra.py 5` (số mục đạt)|81/81 mục đạt|
|Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo)|0 lỗi, 0 cảnh báo|
|Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi)|0 lỗi|
|390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không|<br />1 thẻ sản phẩm mỗi dòng, 2 cột chân trang mỗi dòng, không cuộn ngang.|
|390 px: bề rộng một cột chân trang (ngăn Computed, mục width)|159px|
|Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao|Màu trắng (#ffffff). Vì .footer-col h2 có 1 lớp và 1 thẻ, độ ưu tiên cao hơn h2 có 0 lớp và 1 thẻ nên vẫn thắng dù viết ở đầu tệp.|
|Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao|Màu xanh mưa (#1f5f8b). Vì cả hai bộ chọn h2 đều có 0 lớp và 1 thẻ, độ ưu tiên bằng nhau nên quy tắc viết sau sẽ thắng.|



