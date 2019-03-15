![h1](https://user-images.githubusercontent.com/38026441/54419912-3affdc80-473b-11e9-99cb-b2e1e23ecde0.png)


![h2](https://user-images.githubusercontent.com/38026441/54420221-fc1e5680-473b-11e9-8930-94c27fb2991c.png)


Go to CLI

Type the following commands:

set dshot_burst=off

set scheduler_optimize_rate=on

set dshot_bidir=on

set motor_poles=14 

(be sure to count the poles of your motor or look up the specs, most 5in motors use 14 poles)

save

##############################################################

Go back to CLI and enter these commands:

set dterm_lowpass2_hz = 0

set dyn_notch_width_percent = 0

set dyn_notch_range = medium

set dyn_notch_min_hz = 200

set dyn_notch_q = 200

save

#############################################################

Go back to CLI and enter these commands:

set gyro_lowpass_hz = 0

set dyn_lpf_gyro_max_hz = 0

save

Go fly and pay attention to your motor temperatures. If they get too hot, try this:

Go back to CLI and enter:

set gyro_lowpass_hz = 150

set gyro_lowpass_type = PT1

save

At this point, you would be done, but if your quad wants more…

Go back to CLI and enter these commands. I recommend a test flight after each of these changes:

set dyn_lpf_dterm_max_hz = 300

set dyn_lpf_dterm_min_hz = 200

set tpa_rate = 60

set tpa_breakpoint = 1750

save

####################################################
