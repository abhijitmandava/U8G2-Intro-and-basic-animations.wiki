#Animation basics

Hopefully you have accomplished getting your name displayed on the OLED. Now you will learn how the display draws various graphics and animate them. These are the tasks for this tutorial.

- Draw a pixel.
- Draw a line and erase it.
- Draw a bar and erase it.
- (Optional) Draw a square and erase it.
- (Optional) Draw a circle and erase it.

Here's a brief overview of what you'll do:

To draw a line, you first draw a pixel, another next to it and keep repeating till you have a line of your desired length. Similarly to draw a bar you draw a vertical line, draw another next to it and repeat it till you have a bar of your desired length. To draw a square you draw 4 lines consecutively just like you do on paper. Circle, figure-8 and 3d objects like cubes are slightly more tricky and involve coming up with multivariable equations.

Here is how you draw a pixel:

## Drawing a pixel

The code to draw a pixel is 
`u8g2.drawPixel(x, y)`
<br>
Where x corresponds to position in x axis and y to position in y axis.
<br>

> Task 8: Draw a pixel at the center, and all 4 corners of the screen




However, as you may have realised, you don't know how to make the Arduino repeat actions.
We use loops to achieve this it is important to familiarise yourselves with at least "for" and "while" loops.


A ‘while’ loop works like this:
The code enclosed in the { } will be run repeatedly until the condition enclosed in ( ) is true.

For example: 
In
While (i<10) {
// code
i++; 
}
The Arduino increments i until i exceeds 10 and executes the code for every time it increments i.


A ‘for’ loop is like a ‘while’ loop but it has a finite repetitions. 
The number of repetitions can be defined by writing the conditions with this ( ) in the ‘for’ loop.
For example to implement the above ‘while’ loop in a ‘for’ loop:

For (i=0; i<10; i++) {
// code 
}

The Arduino counts from i = 0 until i < 10, i.e: (0,1,2,3,…..,9) and executes the codes for every count of i.
…i.e.: 10 times. You can also replace i++ with i+ = 2


Then the Arduino counts from i = 0 until i < 10, i.e: (0,2,4,6,8) and executes the codes for every count of i.
…i.e.: 5 times.

<br><br>
> If you can code in a manner that will utilise the inherent loop in void loop() (You deserve a chocolate 😃). 
<br><br>