
    RPM controlled multiple dynamic notch filtering over bi-directional DShot, to markedly improve motor noise suppression, reducing filter delay time
    Launch Control, allows a pilot to hold a specified angle precisely and accurately for the perfect race launch
    D_min, which dynamically adjusts the PID D parameter according to stick movement
    Dynamic lowpass filtering, to improve noise control at low rpm and reduce filter delay time at high rpm
    Improved dynamic notch code, with better tracking and better noise rejection with less delay,
    D-only TPA, to selectively reduce D related noise at high throttle and maintain normal P responsiveness
    Integrated yaw, and experimental option which mathematically integrates the yaw PID values, potentially simplifying yaw tuning
    Improved setpoint mode iterm_relax, intended to improve turn accuracy during spirals and slaloms - for racers
    Transient throttle limit, which improves noise behaviour at low and high throttle by preventing refected noise from doubling up and becoming distorted
    Improved yaw PIDs, with a better understanding of how to tune yaw
    Improved dynamic notch codehas been improved to better track and suppress motor noise with less delay, using two closely spaced, narrower notches

Other flight-related changes include:

    Absolute control has been improved and is now enabled by default, at a value of 10, primarily for Freestyle/LOS rather than race purposes
    Iterm_rotation is disabled by default
    PID defaults have been changed slightly

	RPM cho phép điều khiển nhiều bộ lọc động "dynamic notch filtering"  hai chiều DSHOT => cải thiện motor noise, giảm trì hoãn bộ lọc "delay time"
	Launch Control => cho phép giữ một góc xác định chính xác "to hold a specified angle precisely"
    D_min, tự động điều chỉnh tham số PID D  => theo chuyển động của thanh "stick movement"
    "Dynamic lowpass filtering" = > để cải thiện kiểm soát noise ở vòng tua RPM thấp và giảm thời gian trễ của bộ lọc ở vòng tua RPM cao
    "dynamic notch" được cải thiện, với khả năng theo dõi tốt hơn và loại bỏ "noise" tiếng ồn tốt hơn với độ trễ thấp hơn,
    D-only TPA, để giảm tiếng ồn của D "reduce D"  ở ga cao "at high throttle" và duy trì phản ứng P bình thường
    Ngáp tích hợp và tùy chọn thử nghiệm tích hợp toán học các giá trị PID yaw, có khả năng đơn giản hóa điều chỉnh ngáp
    Cải thiện chế độ điểm đặt "setpoint" iterm_relax, nhằm cải thiện độ chính xác của vòng quay trong vòng xoắn ốc và slaloms - dành cho các tay đua
    Giới hạn throttle limit, giúp cải thiện hành vi tiếng ồn ở ga thấp và cao bằng cách ngăn tiếng ồn được tăng gấp đôi và bị biến dạng
    Cải thiện PID yaw
    Các mã notch động được cải tiến đã được cải thiện để theo dõi và triệt tiêu tiếng ồn động cơ tốt hơn với độ trễ ít hơn, sử dụng hai rãnh hẹp, khoảng cách hẹp hơn
