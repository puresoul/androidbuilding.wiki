**Path to buildroot**

BR=/opt/android/$ROM

**Get device tree and install it**

`git clone https://github.com/puresoul/android_device_lge_d605.git`

`mkdir -p $BR/device/lge`

`mv android_device_lge_d605 $BR/device/lge/d605`

**Get kernel source and install it**

`git clone https://github.com/puresoul/android_kernel_lge_d605.git`

`mkdir -p $BR/kernel/lge`

`mv android_kernel_lge_d605 $BR/kernel/lge/d605`

