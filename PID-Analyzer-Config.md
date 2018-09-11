PID-Analyzer là một công cụ để phân tích tìm ra PID tối ưu, cách thực hiện dựa vào blackbox log để thu thập lấy mẫu

Các thông số PID trong betaflight được cấu hình trong firmware, nó chịu ảnh hưởng vật lý bởi (motor, cánh, Pin, cách thiết kế, phân bố khối lượng,....) và chịu tác động ảnh hưởng từ gyro và bộ lọc. Khi chúng ta thay đổi  (motor, cánh, Pin, cách thiết kế, phân bố khối lượng,....) nó sẽ chịu ảnh hưởng đến các hành vi của máy bay.

Đặc điểm của công cụ này giúp chúng ta tinh chỉnh PID 
* Cho dù bạn sử dụng (acro, angle…) thì kết quả sẽ giống nhau
* Không cần phải bay dưới dạng FPV 
* Log 20 giây của mỗi lần bay đủ để kiểm tra và thiếp lập PID
* Thiết lập nhiều biểu đồ khác nhau để có thể so sánh chọn kết quả phù hợp


**Cài đặt quad của bạn**

Thiết lập các thống số cài đặt ban đầu là:

1. **Thiết lập các bộ lọc để loại bỏ noise, có thể chú ý đến soft mount
1. **D-setpoint weight = 0**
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

[![Plasmatree PID Analyzer 2 | SETUP & TUNING A QUAD ](
https://img.youtube.com/vi/q39qjkdYW4g/0.jpg)](https://www.youtube.com/watch?v=q39qjkdYW4g "Plasmatree PID Analyzer 2| SETUP & TUNING A QUAD")


[![Plasmatree PID Analyzer | SETUP & TUNING A QUAD ](
https://img.youtube.com/vi/VNNf2LJEhHo/0.jpg)](https://www.youtube.com/watch?v=VNNf2LJEhHo "Plasmatree PID Analyzer | SETUP & TUNING A QUAD")

=====================================================
# Cách thức để chúng ta tinh chỉnh PID bằng công cụ Plasmatree PID Analyzer.

![pid_compensation_animated](https://user-images.githubusercontent.com/38026441/45274155-3b938e00-b4e0-11e8-8723-042fc587e338.gif)

## Tuning P

- Bước 1: Tìm giá trị cho P thích hợp

Để tìm được giá trị P tốt nhất, chúng ta set giá trị I và D ở mức thấp từ 5 đến 10, và cấu hình P cho 2 trục Pitch và Roll lần đầu tiên là 20 (P= 20,30,40,50,60)

- Bước 2: Chúng ta sẽ lấy mẫu dữ liệu cho P => bằng cách bay thử từ 20 đến 40 giây, chú ý phải cho bay tiến lùi, trước sau, lên xuống để dữ lấy mẫu được chính xác, không nên cho bay đứng yên một chổ.

- Bước 3: Save file log từ blackbox => dùng tool "Plasmatree PID Analyzer"  để tạo biểu đồ

![plasma_p-1024x902](https://user-images.githubusercontent.com/38026441/45275398-c6778700-b4e6-11e8-90c3-bbb02c538fc9.jpg)


## Tuning I

Sau khi chọn được P từ bước trên. Ta tiến hành tuning I, bằng cách thay đổi giá trị mỗi bước lặp lên 10 đơn vị
I= 20,30,40,50,60

![plasma_i-1024x902](https://user-images.githubusercontent.com/38026441/45275668-23c00800-b4e8-11e8-8adf-b326deb5960e.jpg)

## Tuning D

![plasma_d-1024x902](https://user-images.githubusercontent.com/38026441/45276662-c5962380-b4ed-11e8-8b3a-9a6bbe84389f.jpg)


**Tăng giá trị của I sẽ làm phẳng đường cong đồ thị và có giá trị cường độ gần bằng 1**
- Nếu bạn tăng I quá nhiều, đường cong đồ thị sẽ có nhiều gợn sóng
- Nếu giá trị I quá ít, đường cong đồ thị sẽ đạt được giá trị gần bằng 1 trong đoạn 0.0 -> 0.1 và sẽ có xu hướng có giá trị cường độ thấp hơn sau đó.


**Kết quả cuối cùng khi chọn được kết quả tốt**

![plasma_final-1024x175](https://user-images.githubusercontent.com/38026441/45281573-71496e80-b502-11e8-9192-332d6c394098.jpg)



# Nói tóm lại, 
- Nếu chúng ta thấy biểu đồ của Plasmatree có điểm nhọn đầu đầu tiên lớn hơn > 1 => cần giảm P lại hoặc tăng D lên
- Nếu bạn nhìn thấy trong biểu đồ có nhiều rợn sóng chúng ta cần phải tăng I lên 
- Nếu bạn nhìn thấy biểu đồ nhỏ hơn < 1 => Thì ta cần giảm lại D hoặc tăng P lên 
- Nên nhớ rằng nếu giá trị D quá cao sẽ làm cho motor quá nóng và hư 

=============================================

# Cách tuning PID sau cùng của tác giả Plasmatree 

Setup giá trị P.I.D cho Roll và Pitch lần lượt là

P=  15  
I=  10  
D=  5  

Yaw để giá trị mặc định ( tăng thử  Yaw  P= 85)  
Tuning lần lượt từ P => D => I

# Tuning P

### Low P

![image](https://user-images.githubusercontent.com/38026441/45337704-9518bd00-b5b3-11e8-8bfe-89c176085359.png)

### High P

![image](https://user-images.githubusercontent.com/38026441/45337667-639ff180-b5b3-11e8-9b1b-09e3c62ebf11.png)

### Good P

![image](https://user-images.githubusercontent.com/38026441/45337770-e4f78400-b5b3-11e8-9b7e-db6afbf8b7c3.png)


# Tuning D

### Low D

![image](https://user-images.githubusercontent.com/38026441/45337858-5afbeb00-b5b4-11e8-87a4-7cd119e6f212.png)

### High D

![image](https://user-images.githubusercontent.com/38026441/45337883-7e269a80-b5b4-11e8-91ed-63fa672da853.png)

### Good D

![image](https://user-images.githubusercontent.com/38026441/45337906-a31b0d80-b5b4-11e8-850b-acbe63fac26c.png)


Over shoot  >  Lower  P/Raise  D  

Vượt cao hơn đỉnh điểm >  Lower  P/Raise  D  
giảm dao động quá mức >  Raise  P/Lower  D  
Sự gập ghềnh sau khi rise  >  Raise  I  
cao nguyên on rise  >  Lower  I
mũ chóp bằng on rise => Giảm I
