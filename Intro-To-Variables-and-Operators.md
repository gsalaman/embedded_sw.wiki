
From Wikipedia:  
"Variable (computer science): a symbolic name associated with a value and whose associated value may be changed"

To use variables in C, we must first declare them, like so:
```
int foo;
```
This declaration has a `type` and a `name`...in this case, `int` is the type (integer) and `foo` is the name.  
* Int is one of the built in C-types, which refers to a standard mathematical integer (positive and negative whole numbers...no fractions.  Oh, and zero.)
* You, as the programmer, get to choose the name...it can be almost anything, except for one of the keywords (you can't call it `int` for example).  Naming things in software engineering can be tricky...try and pick good names.  `foo` is probably not a good name.  👍 

This declaration can optionally have an initialization, like so:
```
int points = 100;
```
# Operators
Now that we have our variable, what can we do with it?  The first thing is "assignment", using the equals sign.  