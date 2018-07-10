## Overview

The testing folder contains a selection of files used to test basicfunctions and the integrate() function and some supplementary materials to show the correct results.

### Trapezoidal method with dac

This file is a very simple file that doesn't use basicfunctions that tests if the digital to analog converter setup is working using the trapezoidal method.

### Simpson 1/3 confirmation

This file is another very simple file meant to compare errors, written before the advent of basicfunctions. It is a very old file and probably will be removed from the repository.

### Overall confirmation of integrate()

This file is currently set to compare the trapezoidal method, the simpson 1/3rd method, and the time-vary method on the function x^4, but it can be adjusted to compare other methods or to run on different nonlinear functions. A graph of the output in this particular case is given:

[image]

### Full testing (unit test style) of basicfunctions

This file is as of yet unfinished but will test all of the functions in basicfunctions with edge cases and so forth, to be used in debugging. Currently it tests addition, subtraction, and multiplication, but there are many functions in basicfunctions yet to be tested. Another problem is dealing with comparisons with floating point error.

### Supplementary materials

This includes an error summary for the overall confirmation of the integrate() function and an excel spreadsheet showing the comparison values.