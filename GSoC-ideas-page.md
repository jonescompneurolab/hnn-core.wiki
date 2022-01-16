## About HNN-core

Human Neocortical Neurosolver (HNN) is a software for interpreting the neural origin of macroscale MEG/EEG data using biophysically-detailed microcircuit simulations. HNN can be run through a user-friendly graphical user interface or through a command line interface using Python. 

IRC channel:

Mailing list(s): https://groups.google.com/g/hnnsolver

## Resources

* [Overview of HNN Utility](https://hnn.brown.edu/)
* [HNN-GUI tutorials](https://hnn.brown.edu/tutorials/)
* [HNN-core command line tutorials and examples](https://jonescompneurolab.github.io/hnn-core/stable/auto_examples/index.html)
* [Contributing guide](https://github.com/jonescompneurolab/hnn-core/blob/master/CONTRIBUTING.rst)

# Project ideas

## 1. Build new GUI using ipywidgets

### Difficulty

Medium

### Skills

Some experience in GUI development such as matplotlib, ipywidgets or PySimpleGUI may be helpful but not necessary. Experience in neuroscience is also helpful but not required. 

### Possible mentors

[Mainak Jas](https://github.com/jasmainak), Stephanie Jones

### Goal

The aim of this project is to build a new GUI with the same functionality as the current HNN, using the HNN-core API and following best practices in open source software design. The GUI should start from: https://github.com/jonescompneurolab/hnn-core/pull/76

### Subgoals

Start from: https://github.com/jonescompneurolab/hnn-core/pull/76

* Run HNN-GUI tutorials with old as well as new GUI to identify and implement functionality that missing 
* Build new GUI components based on identified weaknesses in new GUI. This includes implementing dialog boxes for optimization, displaying waveforms from previous simulations
* Write tests for the GUI using "fake clicks" and incorporate them in continuous integration
* Extra credit: Test GUI over remote cluster connection, incorporate new API elements in GUI such as viewing connectivity matrices and modifying connectivity

![](https://user-images.githubusercontent.com/15852194/115123685-2df1ef00-9f8c-11eb-8f3b-663486466193.png)
