# U8G2 intro and animation basics

Welcome to the wiki! I hope you have verified that you have a proper internet connection as well as a reasonably fast device and browser. For this tutorial, it is strongly recommended to use Wokwi and not tinkerCAD for faster code testing. You are recommended to create an account in Wokwi as it will allow you to save your work and restore it upon page refresh.




## Wiring

Please add **SSD1306 OLED Display** and create the wiring as follows taking care to ensure the pins match the connection table:

| OLED | Arduino |
| ---- | --- |
| `GND`  | `GND` |
| `VCC`  | `5V`  |
| `SCL`  | `A5`  |
| `SDA`  | `A4`  |

![Screenshot 2024-09-27 224222](https://github.com/user-attachments/assets/7523094a-8256-4d84-bed6-a54a1bb65f80)

> If you're wondering why
> add some more lines
> help with dictation


## Library installation:

Install the u8g2 library in Wokwi. You can do that by going to library manager and selecting the **+** icon.


![Screenshot 2024-09-27 225217](https://github.com/user-attachments/assets/953cb8a8-51da-4c3e-99e5-24e4b60ab3cc)


## Coding:

### Step 1 - Includes

Include the u8g2 library with

`#include <U8g2lib.h>`




***



### Step 2 - Initialization

Here's some info about the display:

Display Name (Think brand and model): 🤷🏽‍♂️
Controller                          : `SSD1306`
Display Resolution                  : `128 px X 64 px`
Communication protocol              : `Hardware I2C`

Now we need to initialize the library to cater to our specific display.

We do that by calling the respective function (called as constructor) as given in the [documentation](https://github.com/olikraus/u8g2/wiki/u8g2setupcpp#constructor-name). 

It will be a large complicated line of code, but its the only line of code you need to finish this step.

if you only want the gist:
`U8G2_{Controller}_{Display resolution}_{Display Name}_F_HW_I2C u8g2({[Rotation](https://github.com/olikraus/u8g2/wiki/u8g2setupcpp#rotation)});`

example constructor for [this display](https://content.instructables.com/FVE/WQFN/IWE4JTPL/FVEWQFNIWE4JTPL.png?auto=webp&frame=1&width=320&md=MjAxNi0xMi0wNyAxMDowMTozNi4w):
`U8G2_PCD8544_84X48_F_4W_HW_SPI(U8G2_R0)`



> Additional reading: Constructors in C++

### Step 3 - 


    This is some code
    This is the next line of code
    This is the third line of code


`This is the final line of code`




> Additional reading: Setup tutorial from the author

## Sources

[Setup Tutorial from the author](https://github.com/olikraus/u8g2/wiki/setup_tutorial)
[Constructors in C++](https://www.geeksforgeeks.org/constructors-c/)
