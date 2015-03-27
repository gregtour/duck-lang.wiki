Welcome to the duck-lang wiki!

Some notes on the command reference.

## Root
### int(value)
 Returns the integer value of a type.
### float(value)
 Returns the floating-point value of a type.
### len(array)
 Returns the length of an array or dictionary type.
### Type(object)
 Returns a string indicating the type of an object.
 Either "NIL", "INT", "FLOAT", "STRING", "REFERENCE", "FUNCTION", or "DICTIONARY".
### quit()
 Terminates the program.
### time()
 Returns the current time in seconds.

## Duck
### eval(source)
 Evaluates a duck program as source code.
### duck.parses(source)
 Reports whether a snippet of code is valid duck source code.
### duck.print(string)
 Prints a string without a newline.
### duck.println(string)
 Prints a string with a newline.
### duck.prompt([string])
 Optionally prints a string and returns input from the command line.
### duck.newline
 A constant string for the newline character.

## Math
### math.sin(angle)
 Returns the sine of an angle as a ratio of the opposite side to the hypotenuse of a right triangle.
### math.cos(angle)
 Returns the cosine of an angle as a ratio of the adjacent side to the hypotenuse of a right triangle.
### math.tan(angle)
 Returns the tangent of an angle as a ratio of the opposite side to the adjacent side of a right triangle.
### math.asin(num)
 Returns the function inverse of the sine of an angle as a value between [-Pi/2, Pi/2].
### math.acos(num)
 Returns the function inverse of the cosine of an angle as a value between [0, Pi].
### math.atan(num)
 Returns the function inverse of the tangent of an angle as a value between (-Pi/2, Pi/2).
### math.pi
 The mathematical constant Pi.
### math.exp(num)
 Returns the value of e^num where e is the base of the natural logarithm.
### math.log(num)
 Returns the natural logarithm of num.
### math.log10(num)
 Returns the base 10 logarithm of num.
### math.pow(base, exponent)
 Returns base^exponent or base raised to the exponent-th power.
### math.sqrt(num)
 Returns the square root of a number.
### math.ceil(num)
 Returns the value of a number rounded up to the nearest whole value.
### math.floor(num)
 Returns the value of a number rounded down to the nearest whole value.
### math.abs(num)
 Returns the absolute value of a number.

## Random
### rand.seed([value])
 Initializes the random number generator with the seed value provided or the current system time.
### rand.randint(a, b)
 Generates a random number between [a, b] if a range is provided or a random integer if a range is not provided.
### rand.randfloat(a, b)
 Generates a random floating-point number between [a, b].