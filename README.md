# AgriPredict

Trang xem giá thu mua tham khảo và dự báo 1 đến 7 ngày cho cà phê, hồ tiêu tại Tây Nguyên: https://browndiee.github.io/agripredict/

[Robusta 7 ngày](https://browndiee.github.io/agripredict/?crop=coffee&area=0&day=7&view=forecast) có một hướng cho mỗi ngày so với giá gốc. [Xem sơ đồ và kiểm định](https://browndiee.github.io/agripredict/?crop=coffee&area=0&day=7&view=accuracy#kiem-tra-huong) để xem số lần đúng, sai và hiệu quả sau phí. Mức yếu, vừa hoặc mạnh thể hiện độ lớn của điểm phân loại. Hồ tiêu vẫn có ba kịch bản xác suất.

[Xem các lần đúng và sai](https://browndiee.github.io/agripredict/?crop=coffee&area=0&view=forecast#receipts). Chọn một ô để xem giá thực tế, số tiền chênh lệch và lý do chấm. Phần trăm trên trang dự báo Robusta là mức thay đổi của kịch bản theo hướng so với giá gốc.

[Bản tin email Đắk Lắk](https://browndiee.github.io/agripredict/ban-tin.html) có dự báo 7 ngày cho cả hai mặt hàng và gợi ý cho người mua, người bán.

GitHub Actions kiểm tra trang, số liệu và bản tin trước khi phát hành. Hai tệp `ban-tin.html` và `ban-tin.txt` chỉ chứa dữ liệu công khai. Mốc trong `daily.txt` chỉ đổi khi đợt tính toán hằng ngày thành công. Địa chỉ người nhận không nằm trong kho này.

Số liệu phục vụ nghiên cứu. Hãy đối chiếu báo giá thực tế trước khi giao dịch.
