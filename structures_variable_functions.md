Structures, variables, functions

***

## Examples of declaring types

* `#define` - All capitals
```
#define RPI_VERSION 10000
```

* `#enum` - All capitals; camel cases
```
typedef enum {
    RPI_GPIO_FSEL_IN    = 0x00,   /*!< Input 0b000 */
    RPI_GPIO_FSEL_OUT   = 0x01,   /*!< Output 0b001 */
    RPI_GPIO_FSEL_ALT0  = 0x04,   /*!< Alternate function 0 0b100 */
    RPI_GPIO_FSEL_ALT1  = 0x05,   /*!< Alternate function 1 0b101 */
    RPI_GPIO_FSEL_ALT2  = 0x06,   /*!< Alternate function 2 0b110, */
    RPI_GPIO_FSEL_ALT3  = 0x07,   /*!< Alternate function 3 0b111 */
    RPI_GPIO_FSEL_ALT4  = 0x03,   /*!< Alternate function 4 0b011 */
    RPI_GPIO_FSEL_ALT5  = 0x02,   /*!< Alternate function 5 0b010 */
    RPI_GPIO_FSEL_MASK  = 0x07    /*!< Function select bits mask 0b111 */
} Rpi_Gpio_Function_Select;
```

* Registers - union
```
typedef union {
    struct {
        uint32_t r0 :16;
        uint32_t r1 :16;
    } bit;
    uint32_t reg;
} RPI_GPIO_SHARE_REG;
```

* Functions - small cases with underscores.
```
void rpi_gpio_fsel(uint8_t pin, Rpi_Gpio_Function_Select mode)
```
