# Push to raspberry Pi

***
* These instructions are only applied in a LINUX environment. 
* If you compile the code on a laptop running linux, you can install cross-compiler. Then send binary files to the pi.
    * `sudo apt-get install gcc-arm-linux-gnueabi`
    * `cd robotx && make`
    * `./scrpit/push_to_robot.sh`

* `Push_to_robot.sh` is like:
```
ROBOTX=`dirname $0`/..
$ROBOTX/scripts/push_to_ip.sh pi 192.168.0.110
```

* You may need to change `pi` to your **username** which you use it to log into Pi. 
* You may need to change `192.168.0.110` to the **IP** of Pi.
    * To check the IP, in the terminal, type in: `ifconfig`
