### for custom Resolution

[resource] (http://ubuntuhandbook.org/index.php/2017/04/custom-screen-resolution-ubuntu-desktop/)

```
cvt 1920 1080
```
This return a data like


```
open profile
nano ~/.profile

sudo xrandr --newmode "1912x950_60.00"  149.75  1912 2024 2224 2536  950 953 963 986 -hsync +vsync
sudo xrandr --addmode Virtual1 "1912x950_60.00"
```

