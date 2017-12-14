# Purpose

The purpose of this tutorial is to give you an idea how we intend LOOS to be used as a development tool, and the key classes and functions even the most basic tools will need to use.

# How to think about analyzing molecular dynamics data

Most analyses of molecular dynamics data follow one of a couple of patterns.  You read in a file that defines the system contents, identify the set of atoms you're interested in, and loop over one or more trajectory file, calculating some geometric property using that set of atoms for each frame.  You either output a time series frame by frame or accumulate an average or histogram.  Occasionally an additional transformation (e.g. a correlation function) is computed.  

The goal of LOOS is to make each of these steps as easy to implement as possible.  