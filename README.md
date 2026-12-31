# AgriPredict · Tây Nguyên

[Giá và xu hướng 7 ngày](https://browndiee.github.io/agripredict/) · [So sánh các mô hình](https://browndiee.github.io/agripredict/?crop=coffee&area=0&day=1&view=forecast#point-study) · [Lịch sử dự báo](https://browndiee.github.io/agripredict/?crop=coffee&area=0#receipts) · [Blind test V4](https://browndiee.github.io/agripredict/?crop=coffee&area=0&day=7&view=accuracy&study=blind#kiem-tra-huong)

Giá đầu trang khớp đường dự báo trực tiếp trên biểu đồ. Có thể bật chế độ kịch bản riêng. Mở **Giá thu mua & cung cầu** để đối chiếu giờ đọc, nguồn giá, xuất khẩu và kiểm định cho từng địa bàn có dữ liệu. Xác suất đổi giá, chiều khi giá đổi và biên độ nếu đổi là ba ước tính thử nghiệm. Kết quả hồi cứu chưa chứng minh nguồn mới làm giảm sai số giá.

Chọn Robusta hoặc hồ tiêu, địa bàn và ngày đích để xem dự báo. Giá gốc và ngày công bố nằm ngay trên trang. Chạm vào hình 3D để dừng hoặc xoay tiếp. Giá theo hướng của Robusta là trung vị lịch sử nếu đi theo chiều đã chọn. Phần trăm chênh giá khác xác suất đúng.

Dòng dự báo trực tiếp dùng cách chọn riêng cho từng mặt hàng và kỳ từ 1 đến 7 ngày. Hệ thống so sánh 9 cách dự báo mỗi tháng, chỉ chấm những báo giá đã có trước tháng dự báo. Dòng tô màu trong bảng so sánh ghi kết quả chọn qua từng tháng và số lần dự báo đúng khi giá thực sự thay đổi.

Bảng mở rộng dưới biểu đồ cho biết sai số và số lần nhận đúng từng chiều của Ridge, XGBoost, LightGBM và trung bình ba mô hình. Có cả mốc giữ nguyên giá để đối chiếu. Kết quả năm 2026 là hồi cứu. V4 vẫn được kiểm định riêng, chưa công bố tín hiệu của những phiên đang chờ chấm.

Ở T+1 của hồ tiêu, mức giá nếu tăng hoặc giảm dùng trung vị thay đổi cùng chiều trong 365 ngày trước tháng dự báo. Mở bảng so sánh để đọc đánh giá riêng trên 169 lần giá thay đổi. Mức giá theo một kịch bản chưa xác nhận rằng kịch bản đó sẽ xảy ra.

Các tỷ lệ thử nghiệm tăng, đứng giá và giảm cộng lại bằng 100%. Xác suất tăng bằng xác suất đổi giá nhân với xác suất tăng khi đã đổi. Mở **Cách tính → So sánh trước và sau hiệu chỉnh** để xem tỷ lệ phát tín hiệu, số lần đúng trên cùng mẫu và sổ theo dõi từ ngày triển khai. Bảng thu mua có thời điểm riêng và có thể mới hơn ngày dự báo.

[Chọn mô hình dự báo chiều](https://browndiee.github.io/agripredict/?crop=pepper&area=0&day=5&view=forecast#mo-hinh-chieu) so sánh 6 phương án cho từng mặt hàng và từng kỳ. Các điểm công bố ở đây là kết quả chạy lại trên giá đã biết, gộp ba địa bàn. Tín hiệu trên phiên mới được ghi riêng. Các kỳ chưa đạt điều kiện không phát tín hiệu từ bộ chọn mới.

Số liệu phục vụ nghiên cứu, không bảo đảm dự báo đúng hoặc giao dịch có lãi. Bản tin email giữ nội dung giá đã công bố.
