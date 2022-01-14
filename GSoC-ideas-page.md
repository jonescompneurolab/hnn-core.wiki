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

## 2. Implement methods to calculate and visualize current source density signals

### Difficulty

Medium

### Skills

Some experience in neuroscience and Python.  Experience in simulating neural activity with NEURON is helpful but not required. 

### Possible mentors

[Mainak Jas](https://github.com/jasmainak), Stephanie Jones, Nicholas Tolley, Ryan Thorpe 

### Goal

The aim of this project is to enhance HNN functionality with tools to simulate and visualize current source density (CSD) signals from the HNN neocortical model, beginning with the HNN-core API for simulating local field potential signals (LFPs).

### Subgoals

Related issue: https://github.com/jonescompneurolab/hnn-core/issues/68

* Understand the [LFP example and code](https://jonescompneurolab.github.io/hnn-core/stable/auto_examples/howto/plot_record_extracellular_potentials.html#sphx-glr-auto-examples-howto-plot-record-extracellular-potentials-py)
* Run and document examples of use of the CSD tool following the current examples for simulation event relate potentials and low frequency rhythms
* Write tests for the CSD function
* Build local fields potential and CSD visualization into the next generation HNN GUI components using starting from https://github.com/jonescompneurolab/hnn-core/pull/76 based on identified weaknesses in new GUI. This includes implementing dialog boxes for optimization, displaying waveforms from previous simulations
* Extra credit: Test CSD functionality over remote cluster connection, and begin implementation of comparison of simulated LFP/CSD to empirically recorded data. 

![](https://user-images.githubusercontent.com/2258507/92477777-2e810680-f1af-11ea-827d-8ee5beaa019e.png)
