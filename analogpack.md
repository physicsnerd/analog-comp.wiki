Analogpack is a module that as of the latest revision contains only one file - basicfunctions.py.

Basicfunctions, in turn, contains a selection of functions meant to be the complete set necessary to solve a differential equation, though they may need to be enhanced by the built-in math module for trig functions in particular.

A full list of basicfunctions is as follows, with a description:

* chop\_num() - This function is used purely by a decorator function, decorator(). Neither of these function should ever be explicitly called by the user. However, chop\_num() can be turned on or off. To turn on, change the chop\_flag variable on line 9 of the code to "True". To turn off, change to "False". The chop\_num() function will then be called (or not called) automatically using the decorator() function. For this reason, don't ever call decorator() or chop\_num() from outside the module. If you add a new function to the module, right before the function definition statement, add the line of code "@decorator" if it has a numerical output.
* add() - Takes in a minimum of two values and a maximum of five values and returns their sum.
*  multiply() - Takes in a minimum of two values and a maximum of five values and returns their product.
*  subtract() - Takes in two values and returns their difference. The second input is subtracted from the first.
*  divide() - Takes in two values and returns their quotient. The second input is the divisor and the first the dividend.
* square() - Takes in one value and returns that value raised to the second power.
* power() - Takes in two values and raises the first value to the power of the second value.
* sqroot() - Takes in one value and returns the square root of the absolute value of that number (therefore, if you wish to compute with complex values, you must import cmath and change math.sqrt() to cmath.sqrt(), though if you wish to compute with both real and complex values, it is recommended you insert an if statement to ensure nothing is a type that is not expected.
* logalog() - Takes in one value and returns the common log of that value. Name is a reference to Redwall; feel free to change to log().
* summation() - Takes in a list of values and returns their sum using the python built-in sum().
* mult\_summ() - Takes in a list of values and returns their product. If you are not using this function, you do not need to import functools.
* integrate() - Takes in the current time step, the change between time steps, an array of (a minimum of) three values that represent the new inputs to the function, the past integral value, a flag called "typ", which indicates whether the trapezoidal, simpson, simpson 3/8ths, time varying, boole, or 5th order method should be used for calculating the integral, and the initial value of the integral. See the _Overall Documentation and Cumulative High-Order Newton-Cotes Algorithms_ for a full description of the higher order derivations.
* time\_handle() - Takes in the current time step, the change between time steps, an array of past time values, and a flag called 'typ' to indicate whether or not to accomodate the time varying integration method. Returns the updated time value list and the updated change between time steps.
* derivative() - Takes in an array of (a minimum of) two values and the change between time steps. More accurate derivative functions require knowledge of the function, meaning they cannot be used.
* pwm\_map() - Should not be called by the user; instead, call analog\_output(). Takes in the value to be scaled, the minimum and maximum possible values, and the resolution of the pwm.
* step\_vary() - Does not currently work with the simpson method for integrating. Takes in all arrays of integrated data (up to four) and the "tolerance" for change of these values. If there is enough change, it increases or reduces the step size. See the Overall Documentation for a full description.

And because the developer is a little over-proud of the integrate function, a further explanation:

The function uses two dictionaries. The first associates a type, called 'typ' because of Python's built-in function type(), with a dictionary (so okay, a double dictionary and a dictionary, so really three dicts, but whatever) of steps that match to functions. So e.g., for the Simpson 3/8ths method:

`overall_dict = {'simp38':{1:trap, 2:simp13, 3:simp38}, ...}`

Then, for the rest of the steps, there's a dictionary

`other_dict = {'simp38':simp38cum, ...}`

which gives the "default" values, i.e., what should be done after the other steps.

So then an if statement is used to check if the current step is listed in the `overall_dict`, and if not, the appropriate function is grabbed from `other_dict`, meaning that many if/else statements are removed. < / brag>