### 1. Lỗi Gyro 
Triệu chứng: có nhiều ​​rung động xấu hoặc gián đoạn, giật giật, trong khi đó đó các động cơ tăng tốc nhanh chóng.
Có nhiều gai nhọn trên đồ thị gyro

![image](https://user-images.githubusercontent.com/38026441/56189903-46ed0000-6053-11e9-967d-a1bfc64040d7.png)

### 2. Lỗi ESC
Triệu chứng: Quad xử lý kỳ lạ khi ga ở mức cao và idle

Nhìn hình bạn thấy motor 1 khoảng 52% trong khi các motor khác chỉ khoảng mức 33%

![image](https://user-images.githubusercontent.com/38026441/56190644-d5ae4c80-6054-11e9-9c52-bbaa9b07591b.png)

Các giải quyết, thử cali lại ESC, nếu không hết lỗi có thể motor hoặc esc hư

### 3. Lỗi YAW not trim

Motors quay chậm  khi ga được set ở mức cao, test armed trên mặt đất, Quadcopter liên tục drifts trong lúc bay.

![image](https://user-images.githubusercontent.com/38026441/56191171-1195e180-6056-11e9-866d-b382821f6ae5.png)


Bạn nhìn hình RC Command. Cột rcCommand(yaw) liên tục không ở giữa bị lệch khoảng 28 degrees/second. 

cách xử lý trim lại TX yaw ở giữa 1500m trong trường hợp không fix được thì set điểm chết deadband

### 4. Lỗi Quá nhiều P

Nhìn hình ta thấy giá trị P quá nhiều, các dao động trên P được tạo ra

![image](https://user-images.githubusercontent.com/38026441/56191962-8c133100-6057-11e9-9786-55d1433c55c3.png)

Cách fix giảm P hoặc tăng D lên vài đơn vị

### 5. Lỗi Quá nhiều D

Nhìn hình ta thấy giá trị D nhiều, các điểm nhọn của D cao hơn P,

Triệu chứng: motor và esc sẽ bị nóng lúc hạ cánh

![image](https://user-images.githubusercontent.com/38026441/56192136-f62bd600-6057-11e9-9339-6fae24b0c0f2.png)

Các đường thẳng trên D lúc nào phải kém hơn P


### 6. Lỗi noise và bộ lọc filter

Triệu chứng: tần số rung động cao trong lúc bay, Cánh bị rung rinh => Hậu quả motor và escs sẽ rất nóng lúc hạ cánh

![image](https://user-images.githubusercontent.com/38026441/56192638-0db78e80-6059-11e9-8647-7e55ce87a1dc.png)

Bạn thấy có nhiều rung động nhỏ liên tục trên đường PID_D. Các dao động nhỏ liên tục trên motor làm motor sẽ rất nóng, bạn sẽ không muốn thấy ở tần số cao như thế này. 

Bạn cần thiết phải thay đổi **LPF  và Notch Filter**

Các fix để loại bỏ các dao động ở mức cao này là tăng **dterm_lowpass** mỗi lần tăng 10 đơn vị để giảm noise

### 7. so sánh D_MIN = OFF  và D_MIN = ON

nếu D_min = On nhìn log ta thấy nó bay mịn hơn

![image](https://user-images.githubusercontent.com/38026441/56648062-cb233100-66ac-11e9-9963-300da2b5e0cf.png)


