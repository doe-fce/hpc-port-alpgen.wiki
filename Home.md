This repository contains an edited version of the [ALPGEN v2.14](http://mlm.home.cern.ch/mlm/alpgen/) (written by Michelangelo L. Mangano, Mauro Moretti, Fulvio Piccinini, Roberto Pittau and Antonello Polosa).  This version has been optimized for running with parallel threads. Parallel execution was achieved using [MPI](https://computing.llnl.gov/tutorials/mpi/).

## ALPGEN Processes

ALPGEN is a generator of multi-parton processes in hadronic collisions. Some of the processes available include:
- (W or Z) + q qbar + 0-4jets
- (W or Z) + 0-6jets
- 0-6jets
- W + c + 0-5jets
- q qbar + 0-6jets
- q qbar + q' qbar' + 0-4jets
- q qbar + Higgs + 0-4jets
- N photons + M jets (with N>0, N+M<=8, M<=6)
- Higgs + 0-4jets
- Single top: tq, tb, tW, tbW. No extra jets.
- W + photons + jets
- W q qbar + photons + jets
- q qbar + M photons + N jets (M+N <= 6)

## Motivation for Multi-threaded Operation

Details of the optimizations applied can be found here: [arXiv:1511.07312](http://arxiv.org/abs/1511.07312).

ALPGEN is a FORTRAN-based code that was written for single core desktop machines. It was a target for multi-threading because it is heavily used by LHC experiments for W/Z+jets and W/Z+qqbar+jets event simulations and high multiplicity samples such as W/Z+4-5jets are computationally intensive. By multi-threading ALPGEN, these samples could be run on large supercomputers, saving computing cycles on an already overloaded LHC Grid.

## Parallel Alpgen Installation

1. `git clone https://github.com/doe-fce/hpc-port-alpgen.git`
2. `cd hpc-port-alpgen`
3. Building ALPGEN
    1. test
    2. hpc