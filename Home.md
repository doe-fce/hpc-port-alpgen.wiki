This repository contains an edited version of the [ALPGEN v2.14](http://mlm.home.cern.ch/mlm/alpgen/) (written by Michelangelo L. Mangano, Mauro Moretti, Fulvio Piccinini, Roberto Pittau and Antonello Polosa).  This version has been optimized for running with parallel threads. Parallel execution was achieved using [MPI](https://computing.llnl.gov/tutorials/mpi/).

## About ALPGEN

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