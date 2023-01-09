## 1. Implement methods to calculate and visualize current source density signals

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