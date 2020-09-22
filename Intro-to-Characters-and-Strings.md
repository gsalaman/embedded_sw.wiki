## The `char` type
Up to now, we've been mostly dealing with the `int` type...great for numbers.  What if we want to do text?  We need a type that can represent a character, and that's `char`.  Here's a sample declaration and usage...much like our previous `int` example:
```
char my_char;
char big_g = 'G';

my_char = big_g;
Serial.print("My char is ");
Serial.println(my_char);
```
Note that we use single quotes to specify which character we're using.

Characters are one byte long (8 bits).  How does the machine, with 8 ones and zeros, know that we want a "capital G" above?  Think about your keyboard...there's 26 letters, which can be upper or lower case.  Then we've got the digits 0 through 9.  Then there's a bunch of special characters...exclamation points, periods, commas, semi-colons, etc.  We use a code to map each of these characters to a number...for example, the number 71 maps to our capital G.  This mapping is called the Ascii table.

## Ascii table
Ascii stands for "American Standard Code for Information Interchange".  You can find this table in many computer science textbooks and throughout the internet...here's a link: http://www.asciitable.com

Remember that numbers in our computer can be thought of in decimal, hex, or binary.  For our capital G example, the number we're using to represent that number is 71...which is 0x47 in hex, or, in binary 0b01000111.  So, if the machine has a character defined, and it's bits are `01000111`, it knows that represents a capital G.

## Casting

## Arrays of characters (aka "c-strings")

## NULL

## Digits vs Numbers

## Other special characters 