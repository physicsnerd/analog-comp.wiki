## Simulation folder

### Van der Pol Simulator

Finished, but has bugs and is producing the wrong output.

### Duffing Simulator

Currently unfinished.

### Lorentz Attractor

Simulates the lorentz attractor using analogpack and outputs a 3d graph of the motion using matplotlib. Also has option in the comments to run on a Raspberry Pi. To do this it needs RPi.GPIO and MCP4922 (see installation instructions on main page).

### Damped Harmonic Oscillator

Simulates a damped harmonic oscillator using analogpack and outputs errors from using different types of numerical integration (i.e., Simpson 1/3rd method, Simpson 3/8ths method, a time step vary method, etc).

### analogblocks file

An old file that tests a very early version of integrate() upon a square and a sine wave.

## Ion simulations

### Corrected trapezoidal method

A version of the ion simulation which has an in-file integrate() function that uses the corrected trapezoidal method. This method is not in basicfunctions and is included out of interest.

### Using scipy

A version of the ion simulation which uses the scipy.cumtrapz() method, from a very early phase of the project. Due to speed and accuracy issues, this version was abandoned but is included out of interest.

### Full ion simulation

The full ion simulation uses analogpack to operate and works much like the other simulations. Here the signal is the electric field.

###Full ion simulation with DAC

Same code as the full ion simulation but adjusted like the lorentz attractor to run on a Raspbery Pi using the same libraries.