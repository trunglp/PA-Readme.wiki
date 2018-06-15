PID-Analyzer là một công cụ để phân tích nhằm tinh chỉnh PID dựa trên log (blackbox) 

Các thông số PID trong betaflight được cấu hình trong firmware, nó chịu ảnh hưởng vật lý bởi (motor, cánh, Pin, cách thiết kế, phân bố khối lượng,....) và chịu tác động ảnh hưởng từ gyro và bộ lọc. Khi chúng ta thay đổi  (motor, cánh, Pin, cách thiết kế, phân bố khối lượng,....) nó sẽ chịu ảnh hưởng đến các hành vi của máy bay.

Đặc điểm của công cụ này giúp chúng ta tinh chỉnh PID 
* Đây là công cụ điều chỉnh độc lập*
* Cho dù bạn sử dụng (acro, angle…) thì kết quả sẽ giống nhau*
* Không cần nguồn cấp dữ liệu FPV 
* Log 20 giây của mỗi lần bay đủ để kiểm tra và thiếp lập PID
* Cần thiết lập nhiều biểu đồ khác nhau để có thể so sánh chọn kết quả phù hợp*


**Cài đặt quad của bạn**

Thiết lập các thống số cài đặt ban đầu là:

1. **Thiết lập các bộ lọc để loại bỏ noise (có rất nhiều nội dung về chủ đề này trên internet, hãy tìm hiểu và nghiên cứu trên kênh youtube của Joshua Bardwell)**
1. **D-setpoint weight = 0**
1. **D-setpoint transition = 0.25**
1. **TPA = 0**
1. **V-Bat PID compensation = ON**
1. **Anti_gravity = OFF**
1. **D-Term lowpass filter = PT1**
1. **Enable Gyro notch filter 1, Enable Gyro notch filter 2, Enable D-term notch filter = OFF**
1. **set debug_mode = notch  (BF 3.4  change set debug_mode = gyro_scaled)**
1. **Set 8k/8k**
1. **set blackbox = 4K**
1. **dynamic_filter = ON**

Các thiết lập thông số bên trên để ngăn chặn bất kỳ các sửa đổi liên quan đến đầu vào của tham số PID. Tuy nhiên, tôi khuyến khích bạn nên thay đổi các giá trị này sau khi chúng ta đã tìm được PID hợp lý

**(Sự ảnh hưởng của P )**

P là tỉ lệ độ lợi của bộ điều khiển. Tăng P làm cho bộ điều khiển phản ứng nhanh hơn, nhưng có thể dẫn đến dao động không mong muốn. Khi tinh chỉnh P xong nó sẽ giúp tinh tỉnh I được hiệu quả hơn

![influence p](https://user-images.githubusercontent.com/38026441/41448559-77965cba-7085-11e8-92d4-7962bd887312.png)

**Sự ảnh hưởng của D (tên chính xác là đạo hàm)**

D là thông số phản diện đối với P. Thường được gọi là "giảm xóc" giảm sai lệch (D làm việc trong phạm vi nhất định của P). Nó hoạt động trên tỷ lệ thay đổi (là đạo hàm) của P. Do đó chống lại sự thay đổi nhanh được tạo ra từ một P high.

Một khi D high có thể dẫn đến sự bất ổn và tạo ra dao động khi hệ thống bị nhiễu loạn. 


![influence d](https://user-images.githubusercontent.com/38026441/41448560-79ec7a80-7085-11e8-9241-d9147cf69776.png)




[![Plasmatree PID Analyzer | SETUP & TUNING A QUAD ](
https://img.youtube.com/vi/nXfvbvimkaw/0.jpg)](https://www.youtube.com/watch?v=nXfvbvimkaw "Plasmatree PID Analyzer | SETUP & TUNING A QUAD")

[![Plasmatree PID Analyzer | SETUP & TUNING A QUAD ](
https://img.youtube.com/vi/VNNf2LJEhHo/0.jpg)](https://www.youtube.com/watch?v=VNNf2LJEhHo "Plasmatree PID Analyzer | SETUP & TUNING A QUAD")


