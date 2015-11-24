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
3. Building ALPGEN: Traditionally, to build an ALPGEN executable, one changes to the process `work` directory and types `make gen` (for FORTRAN77 version) or `make gen90` (for FORTRAN90 version). This can still be done. In addition there is `make gen_mpi` or `make gen90_mpi` which create the parallel version of ALPGEN using [MPI](https://computing.llnl.gov/tutorials/mpi/). There is also `make gen_mpi_nomrstpdfs` and `make gen90_mpi_nomrstpdfs` which produces an ALPGEN version with [MPI](https://computing.llnl.gov/tutorials/mpi/) and without the MRST PDF sets allocated in memory. This reduces the size of the executable to allow for more threads to fit inside a smaller memory footprint. However, it removes the ability to use the MRST PDFs, but the CTEQ PDFs are still available.
     
     There are also the `makeall.py` and `cleanall.py` scripts included to build every process executable at the same time.

## Parallel Alpgen Running

Here we explain how to run using the parallel ALPGEN using the Z+jets as an example.
1. `cd zjetwork`
2. Create a input configuration card named `input.integration`:

    0           ! imode (0=integration,1=weighted evt gen,2=unweighting)
    alpout      ! base file name
    0           ! 0=new integration, 1=use grid1, 2=use grid2
    njets   5   ! number of emitted partons

3. `mpirun -n <number-of-threads> zjetgen90_mpi <input-card> <optional-temporary-file-path>`
