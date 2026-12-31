# AgriPredict · Tây Nguyên

[Dự báo và tư vấn](https://browndiee.github.io/agripredict/) · [Kiểm định](https://browndiee.github.io/agripredict/?crop=coffee&area=0&day=1#mo-hinh-chieu) · [Giá thực tế](https://browndiee.github.io/agripredict/?crop=pepper&area=0&day=1#theo-doi)

Chọn Robusta hoặc hồ tiêu, địa bàn và kỳ T+1 đến T+7. Giá gốc lấy từ bản tin của Sở Công Thương Đắk Lắk. Báo giá thu mua trong ngày được hiển thị riêng.

Hồi quy logistic dự báo ba trạng thái. Nếu xác suất cao nhất dưới 50% hoặc cách hạng hai dưới 12 điểm phần trăm, hệ thống xét thêm Extra Trees. Mỗi dự báo chỉ nhận một kết quả. Mức giá giữ nguyên khi chênh lệch xác suất tăng và giảm của tiêu dưới 30 điểm phần trăm là mốc tham chiếu.

Chọn vai trò, phí và khối lượng để xem giá hòa vốn khi chờ. Website tạm dừng gợi ý giao dịch khi dữ liệu cũ, thiếu tín hiệu, ngày đích cuối tuần, hoặc lợi ích sau phí chưa ổn định. Các kiểm định hồi cứu có sai số và không bảo đảm lợi nhuận.

Mục kiểm định so sánh hai thứ tự mô hình theo từng mặt hàng. Chọn trên 2024–2025 với 35% đúng chiều, 30% hiệu quả sau phí, 20% sai số giá, 10% xác suất và 5% ổn định. Năm 2026 dùng để hồi cứu. Chỉ tiêu sau phí là mô phỏng, không bảo đảm lợi nhuận.
