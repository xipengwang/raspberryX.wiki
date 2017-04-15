# Welcome to the X wiki!

Just have fun here! Write code and play with robots!

***

## Get started
1. Buy a [Raspberry Pi](https://www.raspberrypi.org/products/) and microSD card.
2. Install an [Operating System](https://www.raspberrypi.org/downloads/) on microSD card.
    * [Raspbian](https://www.raspberrypi.org/downloads/raspbian/)
    * [Ubuntu Mate](https://www.raspberrypi.org/downloads/raspbian/)
3. Get a mouse, keyboard, monitor ready. Power on Pi!
4. Connect to wireless network or wired network. 
5. Install prerequisite packages.
    * Open a terminal. If you are not familiar with LINUX environment, check [this](http://www.ee.surrey.ac.uk/Teaching/Unix/). 
    * Type in: `sudo apt-get update` 
    * Type in: `sudo apt-get gcc make git`
6. Clone the package
    * In the terminal, type in: `git clone git@github.com:xipengwang/X.git robotX`
7. Compile the code
    * In the terminal, type in: `cd robotX && make`
        * **If you compile the code on a raspberry pi**, you should change Build.common file. Change `rm-linux-gnueabi-gcc` to `gcc`, `arm-linux-gnueabi-ar` to `ar`.
        * If you compile the code on a laptop running linux, you can install cross-compiler. Then send binary files to the Pi. [Here are the instructions](push_to_robot_instruction).

8. Run examples
   * In the terminal, type in: `cd bin`
   * In the terminal, type in: `sudo ./print-test`

## Tutorials
* [Write a simple executable program](Write_a_simple_executable_program)
* [Write a simple library program](Write_a_simple_library_program)
* Link other library such as [OPENCV]()
* [GPIO](gpio_example)
* [PWM](pwm_example)
* [I2C](i2c_example)
* [SPI](spi_example)
* [UART](uart_example)
* [BMP180(Temperature sensor)](i2c_example) 
* [CC2541(Bluetooth Low Energy sensor)](ble_example) <------> [IOS App for robotX](https://github.com/xipengwang/ROBOTX_BLE) <----->[General BLE IOS app]()
* [MFRC522(RFCard reader)](mfrc522_example)
## Reference
* [BCM2835 datasheet](https://www.raspberrypi.org/wp-content/uploads/2012/02/BCM2835-ARM-Peripherals.pdf)
* [BCM2835 datasheet errata](http://elinux.org/BCM2835_datasheet_errata#p141)
* [Raspberry Pi Pin Despriptions](raspi_pin_description)
* [common_library]()
* [rpi_library]()
* [mfrc522_library]()
* [Structures, variables, functions](structures_variable_functions)