This repository contains an edited version of the [ALPGEN v2.14](http://mlm.home.cern.ch/mlm/alpgen/) (written by Michelangelo L. Mangano, Mauro Moretti, Fulvio Piccinini, Roberto Pittau and Antonello Polosa).  This version has been optimized for running with parallel threads. Parallel execution was achieved using [MPI](https://computing.llnl.gov/tutorials/mpi/).



## Motivation for Multi-threaded Operation

Details of the optimizations applied can be found here: [arXiv:1511.07312](http://arxiv.org/abs/1511.07312).

ALPGEN is a FORTRAN-based code that was written for single core desktop machines. It was a target for multi-threading because it is heavily used by LHC experiments for W/Z+jets and W/Z+qqbar+jets event simulations and high multiplicity samples such as W/Z+4-5jets are computationally intensive. By multi-threading ALPGEN, these samples could be run on large supercomputers, saving computing cycles on an already overloaded LHC Grid.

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

## Parallel Alpgen Installation

1. `git clone https://github.com/doe-fce/hpc-port-alpgen.git`
2. `cd hpc-port-alpgen`
3. Building ALPGEN: Traditionally, to build an ALPGEN executable, one changes to the process `work` directory and types `make gen` (for FORTRAN77 version) or `make gen90` (for FORTRAN90 version). This can still be done. In addition there is `make gen_mpi` or `make gen90_mpi` which create the parallel version of ALPGEN using [MPI](https://computing.llnl.gov/tutorials/mpi/). There is also `make gen_mpi_nomrstpdfs` and `make gen90_mpi_nomrstpdfs` which produces an ALPGEN version with [MPI](https://computing.llnl.gov/tutorials/mpi/) and without the MRST PDF sets allocated in memory. This reduces the size of the executable to allow for more threads to fit inside a smaller memory footprint. However, it removes the ability to use the MRST PDFs, but the CTEQ PDFs are still available.
     
     There are also the `makeall.py` and `cleanall.py` scripts included to build every process executable at the same time.

## Parallel Alpgen Running

Here we explain how to run using the parallel ALPGEN using the Z+jets as an example.
1. `cd zjetwork`
2. Create a input configuration card named `input.integration` with the following content:

    0                 ! imode (0=integration,1=weighted evt gen,2=unweighting)
    alpout            ! base file name
    0                 ! 0=new integration, 1=use grid1, 2=use grid2
    200000        10  ! Num events/iteration, Num warm-up iterations (for grid1)
    2000000           ! Num events generated after warm-up (for grid2)
    *** The above 5 lines provide mandatory inputs for all processes
    *** (Comment lines are introduced by the three asteriscs)
    *** The lines below modify existing defaults for the hard process under study
    *** For a complete list of accessible parameters and their values,
    *** input "print 1" (to display on the screen) or "print 2" to write to file
    njets          5  ! number of emitted partons
    ebeam       6500  ! Beam energy GeV
    ndns           9  ! PDF CTEQ6L1
    ih2            1  ! LHC
    iqopt          1  ! Qscale, 1 is generator default for all the processes
    qfac           1  ! Qscale factor
    ickkw          1  ! enable jet-parton matching, determine scale of alpha_s
    ktfac          1  ! ckkw alphs scale
    ptjmin      15.0  ! jet min pT
    ptlmin       0.0  ! lepton min pt
    metmin       0.0  ! missing et cut
    etajmax      6.0  ! parton max eta
    etalmax     10.0  ! lepton max eta
    drjmin       0.7  ! min dR between jets
    drlmin       0.0  ! min delta r between leptons
    cluopt         1  ! kt scale option. 1:kt propto pt, 2:kt propto mt
    iseed1     41455  ! first  random seed for weighting process
    iseed2     41578  ! second random seed for weighting process
    iseed3     41911  ! first  random seed for unweighting process
    iseed4     42244  ! second random seed for unweighting process
    mllmin      60.0  ! Minimum M_ll
    mllmax    2000.0  ! Maximum M_ll
    ilep           0  ! Use leptons in the final state (not neutrinos)
    izdecmode      1  ! Z decay mode (1: ee, 2: mumu, 3: tautau, 4: leptonlepton)

3. `zjetgen90_mpi input.integration`

    The first step in ALPGEN creates the integration grid files: `alpout.grid1` and `alpout.grid2`. This step remains serial for Parallel ALPGEN because it only represents a small fraction of the run-time. Increasing the number of events specified in lines 4 and 5 of the input card causes more or less weighted events to be generated. More events drive greater precision in the integrated cross-section being calculated.

    WARNING: We typically recommend running the integration step a factor of 5-7 times longer than the parallel weighted event generation step that follows to ensure the precision of this calculation has converged. This is because each parallel thread of ALPGEN begins with this integration grid. As each ALPGEN thread generates weighted events, the integration grid is updated in turn affecting the generation of subsequent events. This updating means each thread of ALPGEN is diverging from the initial integration grids in a random way. If the integration step has not been performed to sufficient precision, these individual threads might diverge in unexpected ways.

4. Create a input configuration card named `input.wgtevtgen` with the following content:

        1                 ! imode (0=integration,1=weighted evt gen,2=unweighting)
        alpout            ! base file name
        2                 ! 0=new integration, 1=use grid1, 2=use grid2
        0              0  ! Num events/iteration, Num warm-up iterations (for grid1)
        2000000           ! Num events generated after warm-up (for grid2)
        *** The above 5 lines provide mandatory inputs for all processes
        *** (Comment lines are introduced by the three asteriscs)
        *** The lines below modify existing defaults for the hard process under study
        *** For a complete list of accessible parameters and their values,
        *** input "print 1" (to display on the screen) or "print 2" to write to file
        njets          5  ! number of emitted partons
        ebeam       6500  ! Beam energy GeV
        ndns           9  ! PDF CTEQ6L1
        ih2            1  ! LHC
        iqopt          1  ! Qscale, 1 is generator default for all the processes
        qfac           1  ! Qscale factor
        ickkw          1  ! enable jet-parton matching, determine scale of alpha_s
        ktfac          1  ! ckkw alphs scale
        ptjmin      15.0  ! jet min pT
        ptlmin       0.0  ! lepton min pt
        metmin       0.0  ! missing et cut
        etajmax      6.0  ! parton max eta
        etalmax     10.0  ! lepton max eta
        drjmin       0.7  ! min dR between jets
        drlmin       0.0  ! min delta r between leptons
        cluopt         1  ! kt scale option. 1:kt propto pt, 2:kt propto mt
        iseed1     41455  ! first  random seed for weighting process
        iseed2     41578  ! second random seed for weighting process
        iseed3     41911  ! first  random seed for unweighting process
        iseed4     42244  ! second random seed for unweighting process
        mllmin      60.0  ! Minimum M_ll
        mllmax    2000.0  ! Maximum M_ll
        ilep           0  ! Use leptons in the final state (not neutrinos)
        izdecmode      1  ! Z decay mode (1: ee, 2: mumu, 3: tautau, 4: leptonlepton)

    In this step the number of events per iteration and the number of iterations (line 4) are empty because they would simply cause the grid1 file to be updated and do not contribute to weighted events written to disk. The number of events generated after warmup represent the actual number of weighted event to generate per ALPGEN thread and can be changed if more or less events are wanted. Only a subset of these are written to disk, i.e. 75% at Z+1jet, 2% at Z+4jets, because ALPGEN performs a pre-unweighting to avoid filling up disks with events that will be thrown away later.

5. `mpirun -n 5 zjetgen90_mpi input.wgtevtgen`

    Here the number five is just the thread count and can be changed to fit the system. This will output the files `alpout.<thread-number>.wgt` and `alpout.<thread-number>.par` which are the weighted events. This will be used as input to the next step.

6. Create a input configuration card named `input.unwgt` with the following content:

        2                 ! imode (0=integration,1=weighted evt gen,2=unweighting)
        alpout            ! base file name

7. `mpirun -n 5 zjetgen90_mpi input.unwgt`

    This reads the weighted events and performs an unweighting of those events. This will output `alpout.<thread-number>.unw and `alpout_unw.par`.

    WARNING: The number of threads run between step 5 and step 7 should be the same because ALPGEN thread number N reads the weighted output from `alpout.<N>.wgt` to produce the unweighted events.