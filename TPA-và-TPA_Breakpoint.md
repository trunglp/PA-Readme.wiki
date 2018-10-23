* TPA  là viết tắt của Throttle PID Attenuation

TPA có tác dụng làm giảm giá trị PID khi nhận được ga đầy đủ.
Khi throttle đạt tới ngưỡng TPA threshold/breakpoint Nhằm loại bỏ các dao động nhanh 

**TPA** =% giảm chấn sẽ xảy ra ở full throttle

**tpa_breakpoint** = điểm trong đường cong ga mà tại đó TPA sẽ bắt đầu được áp dụng. (được gán bằng CLI)

Ví dụ: Với TPA = 50 (hoặc 0,5 trong GUI) và **tpa_breakpoint **= 1500 (phạm vi điều khiển giả định 1000 - 2000)

![tpa example chart](https://cloud.githubusercontent.com/assets/1668170/6053290/655255dc-ac92-11e4-9491-1a58d868c131.png "TPA Example Chart")


* Tại 1500 ga throttle , các PID sẽ bắt đầu được giảm dần.
* Tại 3/4 ga (1750), PID được giảm khoảng 25% 
* Ở ga đầy đủ (2000), toàn bộ bộ giảm chấn 50% trong TPA. 
