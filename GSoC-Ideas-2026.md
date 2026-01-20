HNN-Core's GSoC program is administered through the TODO organization.

## About HNN-core

Human Neocortical Neurosolver (HNN) is a software for interpreting the neural origin of macroscale magneto-/electro-encephalography (MEG/EEG) data using biophysically-detailed microcircuit simulations. HNN-core can be run through a user-friendly graphical user interface (GUI) or through a Python API as a library.

Discussion Forum: https://github.com/jonescompneurolab/hnn-core/discussions

## Resources

- [Official website of HNN software](https://hnn.brown.edu/)
- [HNN Textbook website, with tutorials and examples](https://jonescompneurolab.github.io/textbook/content/preface.html)
- [Contributing guide](https://jonescompneurolab.github.io/hnn-core/stable/contributing.html)

------------

# Project ideas (Tentative)

------------

- Maybe better MNE cross-compatibility in terms of the API? E.g. "What file formats and data formats can be successfully exported from MNE into HNN? How does one analyze data from MNE? What are the constraints and limitations (e.g. single trials) on MNE data that HNN currently requires?" See https://github.com/jonescompneurolab/hnn-core/issues/325#issuecomment-3288013430

- Further enhancements (features and refactoring) for Optimization?
KD: I believe there is a problem with different optimizations runs with the same value leading to different solutions,
i.e. sometimes the optimization gets stuck and sometimes it doesn't. I have been told there are solutions for this... would have to look into feasibility of those for HNN and scope for project..

- Test suite refactor, like https://github.com/jonescompneurolab/hnn-core/issues/1118 ?

- Implementation of inverse CSD method as an alternative to calculating CSD from LFP estimated by point or line source approximation. https://www.sciencedirect.com/science/article/pii/S0165027005004541?via%3Dihub#fig1
This is a project for someone who is interested in learning the physics and math underlying biophysical modelling. This method has been implemented in other open source software such as LFPy https://github.com/LFPy/LFPy, which could be our starting point