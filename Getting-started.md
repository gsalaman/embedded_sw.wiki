# Getting Started With C and Arduino
## Terminology
There are several steps in building software.

First, the user writes "source code" in the programming language of choice.  It can be C, C++, Java, Python, or any number of other programming languages.  For our Arduino exercises, our source code will be "C/C++".  More on that later.  To write this code, we use an "editor".

Next, we need to turn that code into something the machine understands.  This code can be either "compiled" (like in C) or "interpreted" (like in Python).  Here's the difference:
* Interpreted code is dealt with line-by-line.  The machine reads the line of code, converts it to instructions that it understands, and executes it.
* For compiled code, the machine does a one-time conversation from the source code into a program that it understands.  It then can run that program.  We'll talk about the steps in this conversion later.

Now that we have the compiled program, we may need to transfer it to the place where it's going to run...for example, downloading it on to our red-board.

So how do we do all this?  The Arduino environment is an "IDE"...which stands for "Integrated Development Environment".  It's a toolchain that combines the editor (for writing code), the compiler (for building that code) and a downloader (for moving the code from our computer to the target machine...in this case, the Sparkfun Redboard).

## Installing the IDE
There are several good online resources for describing how to install the Arduino IDE.  I've found that usually the default install packages work.  You  can find them for windows and Mac [here](https://www.arduino.cc/en/software).

## First Program:  Blink
This section needs to get flushed out with better text and pictures...
* Set up tools...uno, serial port
* Load blink example
* Run and download

## A closer Look
Let's look a little closer at what's going on
The first thing blink does is define a variable:
```
int led = 13;
```
This tells our program that we want to make an "integer" called "led", and it's value starts at 13.

Then, we have two functions:  setup() and loop().  The arduino framework is doing some heavy lifting for us behind the scenes.  When we run our program, it sets up lots of stuff first, then it will call our setup function for things that we need to initialize, then it repetitively calls loop.

You'll see that setup() has this line of code:
```
  // initialize the digital pin as an output.
  pinMode(led, OUTPUT); 
```
pinMode() is a built in Arduino function that tells our board how to treat various pins.  In this case, we're taking the pin referenced by the led variable (which is 13), and sets it to OUTPUT...meaning we want to write to it.

Then, in the loop function, we've got these lines of code:
```
// the loop routine runs over and over again forever:
void loop() {
  digitalWrite(led, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);               // wait for a second
  digitalWrite(led, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);               // wait for a second
}
```
We've got another function in here: `digitalWrite()`.  This function takes two parameters: the pin we want to write, and the value we want to write to it.  Digital pins can only be "HIGH" or "LOW", where HIGH corresponds to 5v and LOW corresponds to 0v or Ground.  We also have the built in `delay()` function which causes the program to pause.  There are pitfalls with inline waits...we'll talk about that later, but for now, we'll deal with them.  

## First tweak
For starters, lets make the light blink faster.  Change the 1000s in the delays to 500s, redownload and run. Note we'll need to pick a location on your computer to save this new "sketch".  Which leads me to some more terminology:

## Sketches vs c files
Arduino saves it's sketches as "ino" files.  These are really just C/C++ source files....but the arduino build process will incorporate them into building the rest of it's C/C++ framework.

## Next steps
Tweak around how the light is blinking.  Try to make two fast blinks followed by a pause.  Come up with other scenarios and try them out.

## Sidebar discussion:  Coding style


