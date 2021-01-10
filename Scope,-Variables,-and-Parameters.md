# The Basics...

## Global Variables
To start, we're going to assume that your program consists of only one file, like an arduino sketch.

Global Variables are defined outside of any function, typically at the top of your file, like this:
```
#include <Arduino.h>

int global_x = 7;
```
global_x, in this case, can be accessed and modified anywhere in that file.  There can only be one global variable called "global_x"; if you try and define another one, the compiler should give you an error.

The advantage of using global variables is that they are easy...define them once, and you can use them anywhere.  The danger is that any function can change them...so you can have a situation like this:
```
int x;

void count( void )
{
  for (x=0; x<10; x++)
  {
     Serial.println(x);
   }
}

void multiple_counts( void )
{
  for (x=0; x<5; x++)
  {
    Serial.print("Count number: ");
    Serial.println(x);
    count();
  }
}
```
The theory in this (not-to-useful) snippet is to print the numbers 1-10 (the count function) 5 times (the multiple counts function).  But what really happens?  

* On the first iteration through multiple_counts(), we set x to zero, then print `Count number: 0`, then call count().  
* count() walks through its for-loop as expected, setting x to zero, printing `0`, then incrementing x, printing `1`, and so on, until x is 10.
* We then go back to that for-loop in multiple_counts.  We're expecting x to be 0 (because that's where it was when we called count()), but it's now 10.  10 is greater than 5, so we jump out of the for loop.

This is only one example of how using globals can yield hard to debug results.  While in the above example we could instead make two globals (x1 and x2), there are better ways of doing this, which leads to...

## Local Variables

## Function Parameters

## Namespace collisions

# Intermediate...

## Using Extern

## File Static

## Function Static

# Advanced...

## Stack frames