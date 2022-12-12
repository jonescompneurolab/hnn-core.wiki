## About HNN-core

Human Neocortical Neurosolver (HNN) is a software for interpreting the neural origin of macroscale magneto-/electro-encephalography (MEG/EEG) data using biophysically-detailed microcircuit simulations. HNN can be run through a user-friendly graphical user interface or through a Python interface HNN-core. 

IRC channel: https://gitter.im/jonescompneurolab/hnn-core

Mailing list(s): https://groups.google.com/g/hnnsolver

## Resources

* [Overview of HNN Utility](https://hnn.brown.edu/)
* [HNN-GUI tutorials](https://hnn.brown.edu/tutorials/)
* [HNN-core tutorials and examples](https://jonescompneurolab.github.io/hnn-core/stable/auto_examples/index.html)
* [Contributing guide](https://github.com/jonescompneurolab/hnn-core/blob/master/CONTRIBUTING.rst)

# Project ideas

## 1. Build new GUI using ipywidgets

### Difficulty

Medium

### Duration

350 hours (full time)

### Skills

Some experience in GUI development such as matplotlib, ipywidgets or PySimpleGUI may be helpful but not necessary. Experience in neuroscience is also helpful but not required. 

### Possible mentors

[Mainak Jas](https://github.com/jasmainak), Stephanie Jones

### Goal

The aim of this project is to build a new GUI with the same functionality as the current HNN, using the HNN-core API and following best practices in open source software design.

### Subgoals

Start from: https://github.com/jonescompneurolab/hnn-core/pull/76

* Run HNN-GUI tutorials with old as well as new GUI to identify and implement functionality that missing 
* Build new GUI components based on identified weaknesses in new GUI. This includes implementing dialog boxes for optimization, displaying waveforms from previous simulations
* Write tests for the GUI using "fake clicks" and incorporate them in continuous integration
* Update documentation using new GUI, potentially automating the process. See [#335](https://github.com/jonescompneurolab/hnn-core/issues/335)
* Extra credit: Test GUI over remote cluster connection, incorporate new API elements in GUI such as viewing connectivity matrices and modifying connectivity

![](https://user-images.githubusercontent.com/15852194/115123685-2df1ef00-9f8c-11eb-8f3b-663486466193.png)


## 2. Implement methods to calculate and visualize current source density signals

### Difficulty

Medium

### Duration

350 hours (full time)

### Skills

Some experience in neuroscience and Python.  Experience in simulating neural activity with NEURON is helpful but not required. 

### Possible mentors

[Nicholas Tolley](https://github.com/ntolley/), Stephanie Jones, [Mainak Jas](https://github.com/jasmainak), [Ryan Thorpe](https://github.com/rythorpe/)

### Goal

The aim of this project is to enhance HNN functionality with tools to simulate and visualize current source density (CSD) signals from the HNN neocortical model, beginning with the HNN-core API for simulating local field potential signals (LFPs).

### Subgoals

Related issue: https://github.com/jonescompneurolab/hnn-core/issues/68

* Understand the [LFP example and code](https://jonescompneurolab.github.io/hnn-core/stable/auto_examples/howto/plot_record_extracellular_potentials.html#sphx-glr-auto-examples-howto-plot-record-extracellular-potentials-py)
* Decide on CSD methods and API. For example: standard difference of LFP, spline, step etc. See the [iCSD package](https://github.com/espenhgn/iCSD)
* Develop the code for documenting CSD tools following the current examples for simulation event relate potentials and low frequency rhythms
* Write tests for the CSD functionality. For example, by computing the CSD on artificial "sinusoidal" LFP pattern, or checking that the peaks are roughly the same with different methods. 
* Bonus: Build local fields potential and CSD visualization into the next generation HNN GUI components in https://github.com/jonescompneurolab/hnn-core/pull/76. Begin implementation of comparison of simulated LFP/CSD to empirically recorded data. 

![](https://user-images.githubusercontent.com/2258507/92477777-2e810680-f1af-11ea-827d-8ee5beaa019e.png)

## 3. Develop IO routines for HNN-core outputs

### Difficulty

Medium

### Duration

350 hours (full time)

### Skills

Python, some experience in neuroscience data analysis may be helpful

### Possible mentors

[Ryan Thorpe](https://github.com/rythorpe/), [Nicholas Tolley](https://github.com/ntolley/)

### Goal

The current IO routines in HNN-core are fragmented as they were adapted from HNN-GUI. The goal is to develop IO routines adapted from HNN-core objects while maintaining backwards compatibility with HNN-GUI.

### Subgoals

* Develop a method to write `cell_response` object and read from it. It should be able to handle multiple trials and be able to plot rasters after reading from a saved file.
* Develop a function to write and read from `Dipole` and `ExtracellularArray`. It should be able to handle multiple trials. The format should be standardized between the two objects as much as possible.
* Develop a function to write and read `Network` object. It should be based on `hdf5` and use the [h5io](https://github.com/h5io/h5io) library.
* Document each of the IO formats in an rst document and develop tests for each function.
* Bonus: Develop a function to write `Network` object to [NeuroML format](https://neuroml.org/) and test that it can be loaded in [NetPyne](https://github.com/suny-downstate-medical-center/netpyne)

Related issues: https://github.com/jonescompneurolab/hnn-core/issues/465 https://github.com/jonescompneurolab/hnn-core/issues/341