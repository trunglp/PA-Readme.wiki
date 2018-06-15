PID-Analyzer là một công cụ để phân tích blackbox log

Các thông số PID trong betaflight được cấu hình trong firmware, nó chịu ảnh hưởng vật lý bởi (motor, cánh, Pin, cách thiết kế, phân bố khối lượng,....) và chịu tác động ảnh hưởng từ gyro và bộ lộc. Khi chúng ta thay đổi nó sẽ chịu ảnh hưởng đến các hành vi của máy bay.

Công cụ này giúp chúng ta tinh chỉnh hệ thống từ sự phản ứng của máy bay.
* Đây là công cụ điều chỉnh độc lập
* Cho dù bạn sử dụng (acro, angle…) thì kết quả sẽ giống nhau
* Không cần nguồn cấp dữ liệu FPV 
* Log 20 giây của mỗi lần bay đủ để kiểm tra và thiếp lập PID
* Cần thiết lập nhiều biểu đồ khác nhau để có thể so sánh chọn kết quả phù hợp


**Cài đặt quad của bạn**

Thiết lập các thống số cài đặt ban đầu là:

1. Thiết lập các bộ lọc để loại bỏ noise (có rất nhiều nội dung về chủ đề này trên internet, hãy tìm hiểu và nghiên cứu trên kênh youtube của **Joshua Bardwell**)
1. D-setpoint weight = 0
1. D-setpoint transition = 0.25
1. TPA = 0
1. V-Bat PID compensation = ON
1. Anti_gravity = OFF
1. D-Term lowpass filter = PT1
1. Enable Gyro notch filter 1, Enable Gyro notch filter 2, Enable D-term notch filter = OFF
1. set debug_mode = notch  (BF 3.4  change set debug_mode = gyro_scaled)
1. Set 8k/8k
1. set blackbox = 4K
1. dynamic_filter = ON

Các thiết lập thông số bên trên để ngăn chặn bất kỳ các sửa đổi liên quan đến đầu vào của tham số PID. Tuy nhiên, tôi khuyến khích bạn nên thay đổi các giá trị này sau khi chúng ta đã tìm được PID hợp lý
