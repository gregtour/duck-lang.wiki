Welcome to the duck-lang wiki!

Some notes on the command reference.

# Root
## int(value)
 Returns the integer value of a type.
## float(value)
 Returns the floating-point value of a type.
## len(array)
 Returns the length of an array or dictionary type.
## Type(object)
 Returns a string indicating the type of an object.
 Either "NIL", "INT", "FLOAT", "STRING", "REFERENCE", "FUNCTION", or "DICTIONARY".
## quit()
 Terminates the program.
## time()
 Returns the current time in seconds.

# Duck
## duck.eval(source)
 Evaluates a duck program as source code.
## duck.parses(source)
 Reports whether a snippet of code is valid duck source code.
## duck.print(string)
 Prints a string without a newline.
## duck.println(string)
 Prints a string with a newline.
## duck.prompt([string])
 Optionally prints a string and returns input from the command line.
## duck.newline
 A constant string for the newline character.