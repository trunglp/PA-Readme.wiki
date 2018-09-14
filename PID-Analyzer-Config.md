PID-Analyzer là một công cụ để phân tích log tìm ra PID tối ưu, cách thực hiện dựa vào blackbox log để thu thập lấy mẫu

Giá trị PID trong betaflight nó chịu ảnh hưởng vật lý bởi (motor, cánh, Pin, cách thiết kế, phân bố khối lượng,....) và chịu tác động ảnh hưởng từ gyro và bộ lọc. Khi chúng ta thay đổi  (motor, cánh, Pin, cách thiết kế, phân bố khối lượng,....) nó sẽ tác động đến PID và gây ảnh hưởng đến các hành vi của máy bay.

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


**set debug_mode = gyro_scaled (Betaflight 3.4) or**

**set debug_mode = notch (Betaflight 3.3 and earlier)**

cấu hình log mở mức tần số cao để phân tích noise. Nó là rất quan trọng để thu thập được nhiều mẫu data.
Giá trị tần số tốt nhất là 1/2 PID loop (VD: 8khz PID loop thì chúng ta ghi log khoảng 4Kkz)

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



# Final Tuning

Formulas:  
• (D1  /  P1)  x  P2  =  D2  
• (P1  /  D1)  x  D2  =  P2

===============================================
# So sánh 

### Trước khi tuning 

![post-plasmatree](https://user-images.githubusercontent.com/38026441/45346067-57775c80-b5d2-11e8-9746-223e1cd8786f.png)

### Sau khi tuning

![pre-plasmatree](https://user-images.githubusercontent.com/38026441/45346113-7e359300-b5d2-11e8-8988-15fecb9305a1.png)

## Các bước tìm P


![log00001tmp_0_response](https://user-images.githubusercontent.com/38026441/45346272-fa2fdb00-b5d2-11e8-972e-fa1053f0b176.png)
![log00002tmp_0_response](https://user-images.githubusercontent.com/38026441/45346278-fd2acb80-b5d2-11e8-83a4-f2a0cfd46a82.png)
![log00003tmp_0_response](https://user-images.githubusercontent.com/38026441/45346283-0156e900-b5d3-11e8-933e-5ba9ecefc2ca.png)
![log00004tmp_0_response](https://user-images.githubusercontent.com/38026441/45346287-0451d980-b5d3-11e8-906a-79991efb9862.png)
![log00005tmp_0_response](https://user-images.githubusercontent.com/38026441/45346297-06b43380-b5d3-11e8-8f6b-32b5a1ac220b.png)
![log00006tmp_0_response](https://user-images.githubusercontent.com/38026441/45346300-09168d80-b5d3-11e8-890f-7c61ee6b7c12.png)
![log00007tmp_0_response](https://user-images.githubusercontent.com/38026441/45346304-0d42ab00-b5d3-11e8-9ca1-42464fadb58a.png)
![log00008tmp_0_response](https://user-images.githubusercontent.com/38026441/45346310-103d9b80-b5d3-11e8-9686-e189639e12d3.png)



## Các bước tìm D

![log00001tmp_0_response](https://user-images.githubusercontent.com/38026441/45346491-8a6e2000-b5d3-11e8-9a89-f3cac27b16f2.png)
![log00002tmp_0_response](https://user-images.githubusercontent.com/38026441/45346496-8d691080-b5d3-11e8-95b9-0190c8da40b0.png)
![log00003tmp_0_response](https://user-images.githubusercontent.com/38026441/45346503-8fcb6a80-b5d3-11e8-8352-f267f134c2bc.png)
![log00004tmp_0_response](https://user-images.githubusercontent.com/38026441/45346510-91952e00-b5d3-11e8-84a0-85c61f91c872.png)
![log00005tmp_0_response](https://user-images.githubusercontent.com/38026441/45346516-9659e200-b5d3-11e8-997f-dcd4c7c22b6e.png)
![log00006tmp_0_response](https://user-images.githubusercontent.com/38026441/45346519-9954d280-b5d3-11e8-880d-b5f85fd4e0a8.png)
![log00007tmp_0_response](https://user-images.githubusercontent.com/38026441/45346527-9ce85980-b5d3-11e8-9172-7972db75faf1.png)
![log00008tmp_0_response](https://user-images.githubusercontent.com/38026441/45346532-9f4ab380-b5d3-11e8-8fd9-c7fe34bf8e28.png)

## Giá trị cuối cùng tìm được

![log00001tmp_0_response](https://user-images.githubusercontent.com/38026441/45348957-3ca8e600-b5da-11e8-9b61-d1ad329becb2.png)
![log00002tmp_0_response](https://user-images.githubusercontent.com/38026441/45348963-403c6d00-b5da-11e8-94e1-88f5ac7f4cea.png)
![log00003tmp_0_response](https://user-images.githubusercontent.com/38026441/45348969-42063080-b5da-11e8-88d7-c1929273fb3d.png)
