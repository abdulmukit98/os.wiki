### for custom Resolution

[resource] (http://ubuntuhandbook.org/index.php/2017/04/custom-screen-resolution-ubuntu-desktop/)

```
cvt 1920 1080
```
This return a something like
```
# 1920x1080 59.96 Hz (CVT 2.07M9) hsync: 67.16 kHz; pclk: 173.00 MHz
Modeline "1920x1080_60.00"  173.00  1920 2048 2248 2576  1080 1083 1088 1120 -hsync +vsync
```

```
open profile
nano ~/.profile

sudo xrandr --newmode "1912x950_60.00"  149.75  1912 2024 2224 2536  950 953 963 986 -hsync +vsync
sudo xrandr --addmode Virtual1 "1912x950_60.00"
```

