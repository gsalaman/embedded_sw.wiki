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