This repository contains an edited version of the [ALPGEN v2.14](http://mlm.home.cern.ch/mlm/alpgen/) (written by Michelangelo L. Mangano, Mauro Moretti, Fulvio Piccinini, Roberto Pittau and Antonello Polosa).  This version has been optimized for running with parallel threads. Parallel execution was achieved using [MPI](https://computing.llnl.gov/tutorials/mpi/).

# About ALPGEN

- ALPGEN is a generator of multi-parton processes in hadronic collisions. The processes available include are:
- (W or Z) + q qbar + 0-4jets
- (W or Z) + 0-6jets
- 0-6jets
- W + c + 0-5jets
- nW+mZ+kH + l photons + 0-3jets
- multiple final state photons can now be included in the vbjet process
- q qbar + 0-6jets
- q qbar + q' qbar' + 0-4jets
- q qbar + Higgs + 0-4jets
- N photons + N = (0-6) jets, with N larger than 0, N+M up to 8 and M up to 6
- Higgs + 0-4jets
- Single top: tq, tb, tW, tbW. No extra jets.
- W + photons + jets (up to nph=2, see documentation for details)
- W Q Qbar + photons + jets (up to nph=2, see documentation for details)
- Q Qbar + m-photons + N-jets (m+N <= 6, see documentation for details)