Welcome to the wiki! I hope you have verified that you have a proper internet connection as well as a reasonably fast device and browser. For this tutorial, it is strongly recommended to use Wokwi and not tinkerCAD for faster code testing. You are recommended to create an account in Wokwi as it will allow you to save your work and restore it upon page refresh.

<br><br><br>
# Wiring

Please add **SSD1306 OLED Display** and create the wiring as follows taking care to ensure the pins match the connection table:

| OLED | Arduino |
| ---- | --- |
| `GND`  | `GND` |
| `VCC`  | `5V`  |
| `SCL`  | `A5`  |
| `SDA`  | `A4`  |

![Screenshot 2024-09-27 224222](https://github.com/user-attachments/assets/7523094a-8256-4d84-bed6-a54a1bb65f80)

> Task 1: Finish wiring

<br>

> If you are wondering why, Arduino has hardware I2C and we will use that as it is faster. Alternatively, you can use the software I2C by using 
the respective constructor. Hardware I2C is connected to pins A4 & A5. Software I2C is connected to any pin that you write in the constructor.

<br><br><br>
# Library installation:

Install the u8g2 library in Wokwi. You can do that by going to library manager and selecting the **+** icon.


![Screenshot 2024-09-27 225217](https://github.com/user-attachments/assets/953cb8a8-51da-4c3e-99e5-24e4b60ab3cc)

> Task 2: Complete library installation


<br><br><br>
# Coding:

## Step 1 - Includes

Include the u8g2 library with

`#include <U8g2lib.h>`

***

## Step 2 - Initialization

Here's some info about the display:<br>

Display Name (Think brand and model): 🤷🏽‍♂️<br>
Controller                          : `SSD1306`<br>
Display Resolution                  : `128 px X 64 px`<br>
Communication protocol              : `Hardware I2C`<br>

Now we need to initialize the library to cater to our specific display.

We do that by calling the respective function (called as constructor) as given in the [documentation](https://github.com/olikraus/u8g2/wiki/u8g2setupcpp#constructor-name). 

It will be a large complicated line of code, but its the only line of code you need to finish this step.

if you only want the gist:
`U8G2_{Controller}_{Display resolution}_{Display Name}_F_HW_I2C u8g2({`[Rotation](https://github.com/olikraus/u8g2/wiki/u8g2setupcpp#rotation)`});`

example constructor for [this](https://lastminuteengineers.com/nokia-5110-lcd-arduino-tutorial/) display:
`U8G2_PCD8544_84X48_F_4W_HW_SPI u8g2(U8G2_R0);`


<br><br><br>

> Task 3: Write include(s) and constructor(s)

***

## Step 3 - Setup

In this step we'll write the code to setup the program (we have only finished setting up the display in the previous step).

    void setup(void){
      u8g2_SetI2CAddress(&u8g2, 0x7A);
      u8g2.begin();
      u8g2.setFont(u8g2_font_VCR_OSD_mu);
      pinMode(13, OUTPUT);
    }

The program needs to know the address of the display (0x7A which is analogous to our nickname) to use while talking to the display. The first line of code deals with this. There maybe other displays with different names like 0x7D

The library needs to be explicitly started and this is done by the second line of code.

The third line of code is used to set the font of text. 

The fourth lime of code should be recognizable to you. If not, please contact me immediately. 

If you're interested in changing the font, please replace the value in brackets with anything from [this](https://github.com/olikraus/u8g2/wiki/fntlist16#15-pixel-height) list. The part of text to copy is shown below.

![Screenshot 2024-09-28 101903](https://github.com/user-attachments/assets/d5dde597-7cfe-4b10-bfab-d92b0bc7421d)

> Task 4: Finish void setup()

***

## Step 4 - Loop

There are two methods for writing the program and this tutorial will explain the first one:

    void loop(void){
      digitalWrite(13, HIGH);
      u8g2.clearBuffer();
      u8g2.setDrawColor(1);
      u8g2.drawStr(20, 20, "HELLO!");
      u8g2.sendBuffer();
      digitalWrite(13, LOW);
      delay(2000);
    }

The first line of code clears the buffer. We need to do this to have a fresh start. 

The next line of code sets the draw color to white or blue or yellow depending on your display. You can know about this by asking the seller about the display. 

The third line of code writes a text “HELLO!” with coordinates 20(x),20(y);

We use all CAPS because of the Font selected in the setup. You may change the font by replacing the text with a different text that is mentioned in this link. 

The final line of code concludes the program by sending our data to the display.

After clicking the play button, the compilation (translation from your code to binary) should take between 30s and 1 min. It maybe faster or slower depending on the power of your handset. 

***

## Step 5 - Writing your name

Now add `YOUR NAME` beneath hello to finish the first half of today's tutorial.

> Task 5: Finish void loop()

<br><br><br>
> Task 6: Writing your name

# Sources

[Setup Tutorial from the author](https://github.com/olikraus/u8g2/wiki/setup_tutorial)<br>
[Constructors in C++](https://www.geeksforgeeks.org/constructors-c/)<br>
