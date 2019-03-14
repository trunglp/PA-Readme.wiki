**RPM cho phép điều khiển nhiều bộ lọc động** "dynamic notch filtering"  hai chiều DSHOT => cải thiện motor noise, giảm trì hoãn bộ lọc "delay time"

**Launch Control** => cho phép giữ một góc xác định chính xác "to hold a specified angle precisely"

**D_min** tự động điều chỉnh tham số PID D  => theo chuyển động của thanh "stick movement"

**Dynamic lowpass filtering** = > để cải thiện kiểm soát noise ở vòng tua RPM thấp và giảm thời gian trễ của bộ lọc ở vòng tua RPM cao

**Dynamic notch** được cải thiện, với khả năng theo dõi tốt hơn và loại bỏ "noise" tiếng ồn tốt hơn với độ trễ thấp hơn,

**D-only TPA**, để giảm tiếng ồn của D "reduce D"  ở ga cao "at high throttle" và duy trì phản ứng P bình thường

**Integrated yaw** Tính năng này giúp khắc phục các sự cố trên PID yaw,  trong khi các trục pitch and roll bị sai lực đẩy do cánh quạt, =>  Điều này có nghĩa là trên Yaw I sẽ hiệu ứng ảnh hưởng đến P và P sẽ hiệu ứng ảnh hưởng D. Thông thường yaw phản ứng lỗi nhanh lúc đầu, sau đó sẽ bắt kịp theo thời gian.

**Improved setpoint mode iterm_relax** : "setpoint" iterm_relax, nhằm cải thiện độ chính xác của vòng quay trong vòng xoắn ốc và slaloms - dành cho các tay đua

**Transient throttle limit** giúp cải thiện hành vi tiếng ồn ở ga thấp và cao 

**Cải thiện PID yaw**

**Improved dynamic notch** được cải tiến đã được cải thiện để theo dõi và triệt tiêu tiếng ồn động cơ tốt hơn với độ trễ ít hơn, sử dụng hai rãnh hẹp, khoảng cách hẹp hơn

## IMPORTANT NOTE: hãy setup version 4.0 ngay từ đầu, không được dán các giá trị cũ và CLI

Absolute control được cải tiến và được bật lên mặc định có giá trị là 10

Iterm_rotation mặc định bị tắt

Giá trị PID có thay đổi chút

################################################################

**Động cơ làm mát**

propwash được kiểm soát và cải thiện

Một phong bì điều chỉnh rộng hơn trên nhiều quad

Độ chính xác cao hơn trong lượt

**Cảm giác 'mượt mà' hơn và âm thanh sạch hơn cho động cơ**


