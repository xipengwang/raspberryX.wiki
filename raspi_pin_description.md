# RasPi Pin Despriptions
***
![j8header-3b-large.png](https://bitbucket.org/repo/B46gd5/images/3819653683-j8header-3b-large.png)

***
3v3 [PIN_01]    &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  [PIN_02] 5v<br>
GPIO02 [PIN_03] &nbsp;  &nbsp;  [PIN_04] 5v <br>
GPIO03 [PIN_05] &nbsp;  &nbsp;  [PIN_06] GND <br>
GPIO04 [PIN_07] &nbsp;  &nbsp;  [PIN_08] GPIO14 <br>
GND [PIN_09]    &nbsp;  &nbsp;  &nbsp; &nbsp; &nbsp; [PIN_10] GPIO15 <br>
GPIO17 [PIN_11] &nbsp;  &nbsp;  [PIN_12] GPIO18 <br>
GPIO27 [PIN_13] &nbsp;  &nbsp;  [PIN_14] GND <br>
GPIO22 [PIN_15] &nbsp;  &nbsp;  [PIN_16] GPIO23 <br>
3v3 [PIN_17]    &nbsp;  &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp; [PIN_18] GPIO24 <br>
GPIO10 [PIN_19] &nbsp;  &nbsp;  [PIN_20] GND <br>
GPIO09 [PIN_21] &nbsp;  &nbsp;  [PIN_22] GPIO25 <br>
GPIO11 [PIN_23] &nbsp;  &nbsp;  [PIN_24] GPIO08 <br>
GND000 [PIN_25] &nbsp;  &nbsp;  [PIN_26] GPIO07 <br>
GPIO00 [PIN_27] &nbsp;  &nbsp;  [PIN_28] GPIO01 <br>
GPIO05 [PIN_29] &nbsp;  &nbsp;  [PIN_30] GND <br>
GPIO06 [PIN_31] &nbsp;  &nbsp;  [PIN_32] GPIO12 <br>
GPIO13 [PIN_33] &nbsp;  &nbsp;  [PIN_34] GND <br>
GPIO19 [PIN_35] &nbsp;  &nbsp;  [PIN_36] GPIO16 <br>
GPIO26 [PIN_37] &nbsp;  &nbsp;  [PIN_38] GPIO20 <br>
GND [PIN_39]    &nbsp;  &nbsp;  &nbsp; &nbsp; &nbsp;[PIN_40] GPIO21 <br>

***
* Normal PINs for writing and reading <br>
  All pins can be set as input or output. ([GPIO Examples](gpio_example))

***
* PWM  PINs are defined as follow: ([PWM Examples](pwm_example)) <br>
GPIO12 - PIN_33: PWM0 [ALT0] <br>
GPIO13 - PIN_32: PWM1 [ALT0] <br>
GPIO18 - PIN_12: PWM0 [ALT5] <br>
GPIO19 - PIN_35: PWM1 [ALT5]
***

* I2C PINs are defined as follow: ([I2C Examples](i2c_example)) <br>
GPIO00 - PIN_27: I2C0 - SDA0 [ALT0] <br>
GPIO01 - PIN_28: I2C0 - SCL0 [ALT0] <br>
GPIO02 - PIN_03: I2C0 - SDA1 [ALT0] <br>
GPIO03 - PIN_05: I2C0 - SCL1 [ALT0]
***

* SPI PINs are defined as follow: ([SPI Examples](spi_example)) <br>
GPIO08 - PIN_24: SPI0 - CE0 [ALT0] <br>
GPIO07 - PIN_26: SPI0 - CE1 [ALT0] <br>
GPIO09 - PIN_21: SPI0 - MISO [ALT0] <br>
GPIO10 - PIN_19: SPI0 - MOSI [ALT0] <br>
GPIO11 - PIN_23: SPI0 - SCLK [ALT0] <br>
***

* UART PINs are defined as follow: ([UART_Examples](uart_example)) <br>
GPIO014 - PIN_8: UART - TX0 [ALT0] <br>
GPIO015 - PIN_10: UART - RX1 [ALT0] <br>