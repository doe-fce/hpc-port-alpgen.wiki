## Parallel Alpgen with Weighted Event Generation and Unweighting Combined

Here we explain how to run using the parallel ALPGEN using the Z+jets as an example. In addition we use a script to run the weighted event generation and unweighting back to back using a temporary storage area for the weighted event files which do not need to be kept. The primary benefit of this example is for systems with worker nodes that have fast access to local disk or, even better, a RAM-disk available. This speeds up running performance by avoiding excess file system access.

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

5. Create a input configuration card named `input.unwgt` with the following content:

        2                 ! imode (0=integration,1=weighted evt gen,2=unweighting)
        alpout            ! base file name

6. Create a script named 'alpgenCombo.sh' with the following content:

        #!/usr/bin/env bash
        echo PBS_NP = $PBS_NP
        NUM_NODES=$((PBS_NP/24))
        echo NUM_NODES = $NUM_NODES
        MPPWIDTH=$(($RANKS_PER_NODE*$NUM_NODES))

HYPERTHREADING=
if [[ $RANKS_PER_NODE -gt 24 ]]
then
   HYPERTHREADING="-j 2"
fi

EXE_PATH=/global/project/projectdirs/m2015/balsam_production/exe

echo EXE = $EXE
echo INPUT1 = $INPUT1
echo INPUT2 = $INPUT2
echo RANKS_PER_NODE = $RANKS_PER_NODE
echo MPPWIDTH = $MPPWIDTH
echo HYPERTHREADING = $HYPERTHREADING
AGGREGATE_EXE=$EXE_PATH/aggregate

WORK_DIR=$SCRATCH/$PBS_JOBID
mkdir $WORK_DIR
cd $PBS_O_WORKDIR
echo "Input file used for weighted event generation"
cat $INPUT1
echo "Generating weighted events" `date +%s`
aprun $HYPERTHREADING -n $MPPWIDTH $EXE_PATH/$EXE $INPUT1 $WORK_DIR
RETURN_CODE=$?
if [[ $RETURN_CODE != 0 ]]; then
   echo "Event Generation Failed with exit code: " $RETURN_CODE
   exit $RETURN_CODE
fi

echo "Input file used for unweighting"
cat $INPUT2
echo "Unweighting events" `date +%s`
aprun $HYPERTHREADING -n $MPPWIDTH $EXE_PATH/$EXE $INPUT2 $WORK_DIR
RETURN_CODE=$?
if [[ $RETURN_CODE != 0 ]]; then
   echo "Unweighting Failed with exit code: " $RETURN_CODE
   exit $RETURN_CODE
fi

echo "Aggregating results" `date +%s`
aprun $HYPERTHREADING -n $MPPWIDTH $AGGREGATE_EXE $WORK_DIR "alpout.%08i.unw" $PBS_O_WORKDIR/alpout.unw
RETURN_CODE=$?
if [[ $RETURN_CODE != 0 ]]; then
   echo "Aggregation Failed with exit code: " $RETURN_CODE
   exit $RETURN_CODE
fi
mv $WORK_DIR/alpout.00000000_unw.par $PBS_O_WORKDIR/alpout_unw.par
echo "Unweighting complete, job complete" `date +%s`

7. `mpirun -n 5 zjetgen90_mpi input.unwgt`

    This reads the weighted events and performs an unweighting of those events. This will output `alpout.<thread-number>.unw and `alpout_unw.par`.

    WARNING: The number of threads run between step 5 and step 7 should be the same because ALPGEN thread number N reads the weighted output from `alpout.<N>.wgt` to produce the unweighted events.