## Welcome to the analog-comp wiki!

![Antikythera mechanism](https://upload.wikimedia.org/wikipedia/commons/6/66/NAMA_Machine_d%27Anticyth%C3%A8re_1.jpg)![analog computing machine at the Lewis Flight Propulsion Laboratory](https://upload.wikimedia.org/wikipedia/commons/0/0e/Analog_Computing_Machine_GPN-2000-000354.jpg)

(The Antikythera mechanism and an analog computing machine at the Lewis Flight Propulsion Laboratory, courtesy [wiki](https://upload.wikimedia.org/wikipedia/commons/0/0e/Analog_Computing_Machine_GPN-2000-000354.jpg)[pedia](https://en.wikipedia.org/wiki/Analog_computer#/media/File:NAMA_Machine_d%27Anticyth%C3%A8re_1.jpg). Both were early analog computers.)



This project is divided into several parts: testing, simulations, ion simulations, the analogpack module, and a differential equations converter. Each of these have their own separate pages with descriptions.

Analog-comp is a library written in Python 3 meant to help users simulate an analog computer and also to solve differential equations using cumulative numerical methods as described in the paper *Cumulative High-Order Newton-Cotes Algorithms* by Garrett and Heather Young (the latter of whom is the main programmer in this project). This paper is uploaded in the Documentation folder.

## Installation

Clone the repository using `git clone https://github.com/physicsnerd/analog-comp`. Then, `cd` into the setup folder and run `python setup.py install` to get the analogpack module ready for use. Simulations and tests (including the unit tests for analogpack) may be run where they are, and the analogpack module may be imported into any file in the system.

### Dependencies

If you wish to run these files on a Raspberry Pi, where some are designed to be run, you will need pigpio, [MCP4922](https://github.com/mrwunderbar666/Python-RPi-MCP4922) (along with a MCP4922 dac circuit), and RPi.GPIO installed. In general, you will need matplotlib and tabulate installed. Use `pip install package` to install these, with the package name replacing "package". Be sure to retrieve the correct version - this is a Python 3 project.

## Overview

### Testing folder

The tests are mainly for development and are probably not of much interest to the user. The tests include the unit tests for analogpack and a file which tests basicfunctions' `integrate()` (the main sub-module of analogpack) on various nonlinear functions to compare accuracy to an excel file. The error summary and the excel file still need to be uploaded to github, but when they are they may also be accessed in the testing folder, under the supplementary folder.

### Simulations folder

The simulations include an unfinished simulation of the Duffing equations and the Van Der Pol equations along with a finished simulation of the Lorentz attractor and a damped harmonic oscillator. Currently, the damped harmonic oscillator outputs a graph of the *error*, not the actual result, while the Lorentz attractor does output a 3d graph of the actual result.

### Ion folder

This folder contains a set of programs dedicated to simulation the motion of an ion in an electric and magnetic field in 2d space. The most up to date is module-ion.py.

### analogpack package

The analogpack package consists of the basicfunctions module, which has a very powerful numerical integration method, along with simple add, subtract, multiply, divide, summation, etc, methods, all of which are documented both in the file and in the documentation which can be found on the individual wiki pages and in the docs folder.

### Differential equations translator

The main file in the project, this takes in a differential equation and solves it using the methods outlined by analogpack and the other simulation files. It has a command line interface, and is currently unfinished.

### Documentation

Documentation for all of this may be found in this wiki, the documentation folder, and the docstrings in the basicfunctions module.