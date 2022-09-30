## Basic Parameters

|  Parameter name  |  Purpose | Description  | Type | Default | Range |
| ---------------- | -------- | ------------ | ---- | ------- | ----- |
| Quiet | Logging | Set log output to minimal information | bool | true ||
| TimeLimit | | Time limit for computation. -1.0 means no time limit | real | -1.0 | [-1.0, DBL_MAX] |
| Checkpoint | Checkpoint | Control checkpointing functionality | bool | false ||
| LowerBoundOfNorm | | Solvers terminate when they finds the vector whose norm shorter than it.<br>-1 means it is ignored | real | -1 | [0, DBL_MAX] |
| LowerBoundOfApproxFactor | | Solvers terminate when they finds the vector whose approx factor shorter than it.<br>-1 means it is ignored | real | -1 | [0, DBL_MAX] |
| NumOfInitialBkzSolvers | | Number of Bkz solvers at the beginning of the run.<br>-1 means it is number of solvers | int | -1 | [-1, INT_MAX] |
| NumOfInitialEnumSolvers | | Number of Enum solvers at the beginning of the run | int | 0 | [0, INT_MAX] |
| NumOfInitialBkzSolvers | | Number of Sieve solvers at the beginning of the run | int | 0 | [0, INT_MAX] |
| ShareVectorsInterval | Sharing | An active Solver sends vectors when time elapsed from its previous sending | real | 1.0 | [0.0, DBL_MAX] |
| LaptoolsParamFilePath | | Laptools parameter settings file name. Empty name use default settings. | string | "" | |

<br><br><br>

## Basis Parameters for Algorithms

|  Parameter name  |  Purpose | Description  | Type | Default | Range |
| ---------------- | -------- | ------------ | ---- | ------- | ----- |
| NumRandomizedRows | Randomization | Number of randomized rows from the bottom of basis.<br>-1 means no randomization | int | -1 | [-1, INT_MAX]|
| BkzStartBlockSize | BKZ | Bkz reduction with blocksize<br>from BkzStartBlockSize to BkzEndBlockSize<br>at intervals of BkzBlockSizeInterval | int | 30 | [2, INT_MX] |
| BkzEndBlockSize | BKZ | Bkz reduction with blocksize<br>from BkzStartBlockSize to BkzEndBlockSize<br>at intervals of BkzBlockSizeInterval | int | 30 | [2, INT_MX] |
| BkzBlockSizeInterval | BKZ | Bkz reduction with blocksize<br>from BkzStartBlockSize to BkzEndBlockSize<br>at intervals of BkzBlockSizeInterval | int | 30 | [2, INT_MX] |
| EnumLowerNumberOfDividedSearchTree | ENUM | Lower number of the divided enumeration trees | int | 1000 | [1, INT_MAX] |
| SubEnumProjectedDimension | ENUM | Projected dimension of SubEnum. 0 means run normal Enum | int | 0 | [0, INT_MAX] |
| SieveMaxCollision | Sieve | Sieve terminates the number of collision exceeds SieveMaxCollision.<br>-1 means no limit | int | -1 | [-1, INT_MAX] |
| SieveMaxListSize | Sieve | Maximum List L size. -1 means no limit | int | 10000000 | [-1, INT_MAX] |
| SieveMaxStackSize | Sieve | Maximum Stack S size. -1 means no limit | int | 10000000 | [-1, INT_MAX] |
| SieveNumThreads | Sieve | Maximum number of threads of a Sieve solver.<br>0 means the number of threads per rank in the machine | int | -1 | [-1, INT_MAX] |
| BkzTaskMaxTimeLimit | BKZ | Max time limit of a Bkz para task | real | DBL_MAX | [0, DBL_MAX] |
| EnumTaskMaxTimeLimit | ENUM | Max time limit of a Enum para task | real | DBL_MAX | [0, DBL_MAX] |
| SieveTaskMaxTimeLimit | Sieve | Max time limit of a Sieve para task | real | DBL_MAX | [0, DBL_MAX] |

<br><br><br>

## Parameters for sharing

|  Parameter name  |  Purpose | Description  | Type | Default | Range |
| ---------------- | -------- | ------------ | ---- | ------- | ----- |
| ShareIncumbentVector | Sharing | Each solver receives the incumbent solution | bool | true ||
| BkzNumOfSendVectorsToPool | Sharing | Number of sending vectors in Bkz to Load Coordinator | int | 0 | [0, INT_MAX] |
| BkzNumOfReceiveVectorsFromPool | Sharing | Number of receiving vectors in Bkz from Load Coordinator | int | 0 | [0, INT_MAX] |
| EnumNumOfSendVectorsToPool | Sharing | Number of sending vectors during Enumeration to Load Coordinator | int | 0 | [0, INT_MAX] |
| EnumSamplingDepth | Sharing | Sampling depth during Enumeration | int | 2 | [0, INT_MAX] |
| SubEnumNumOfSendVectorsToPool | Sharing | Number of sending vectors in SubEnum to Load Coordinator | int | 0 | [0, INT_MAX] |
| SieveNumOfSendVectorsToPool | Sharing | Number of sending vectors in Bkz to Load Coordinator | int | 10 | [0, INT_MAX] |
| SieveNumOfReceiveVectorsFromPool | Sharing | Number of receiving vectors in Bkz from Load Coordinator | int | 100 | [0, INT_MAX] |
| ShareDataPoolSize | Sharing | Limit number of vectors stored in vector pool | int | 100000 | [0, INT_MAX] |
| InstancePoolSize | Sharing | Limit number of basis stored in basis pool | int | 50 | [1, INT_MAX] |

<br><br><br>

## Parameters for debugging ( or experiments )

|  Parameter name  |  Purpose | Description  | Type | Default | Range |
| ---------------- | -------- | ------------ | ---- | ------- | ----- |
| TagTrace | Debug | Control log output of communication tags | bool | false ||
| TagTraceFileName | Debug | Filename for tag trace log | string | string | "std::cout" |
| Deterministic | Debug | Control deterministic mode | bool | false ||
| LogShareDataPoolAll | Experiments | Display statistics information of vectors in vector pool | bool | false ||
| LogShareDataPoolStat | Experiments | Display statistics information of vectors in vector pool | bool | false ||
| logSimilarityOfBasis | Experiments | Display similarity of basis that each solver has | bool | false ||
| BkzVerbose | Debug | Control log level of BKZ task | int | 0 | [0, 4]|
| EnumVerbose | Debug | Control log level of ENUM task | int | 0 | [0, 4] |
| SieveVerbose | Debug | Control log level of Sieve task | int | 0 | [0, 4] |

<br><br><br>

## Other Parameters

|  Parameter name  |  Purpose | Description  | Type | Default | Range |
| ---------------- | -------- | ------------ | ---- | ------- | ----- |
| LogSolvingStatus | Logging | Control of solving status log | bool | false ||
| LogTasksTransfer | Logging | Control output of tasks transfer log | bool | false ||
| StatisticsToStdout | Logging | Control output of statistics to stdout | bool | false ||
| DynamicAdjustNotificationInterval | | Control dynamic adjustment of notification interval time | bool | false ||
| OutputParaParams | | Control output of ParaParams:<br>0 - no output, <br>1 - output only non-default values, <br>2 - output non-default values with comments, <br>3 - output all values, <br>4 - output all values with comments | int | 4 | [0, 4] |
| NotificationSynchronization | | Set notification synchronization strategy: <br>0 - always synchronize, <br>1 - collect in every iteration, <br>2 - no synchronization | int | 0 | [0, 2] |
| NotificationInterval | | Set interval between notifications<br> from active solver of its solvers status to LoadCoordinator | real | 1.0 | [0.0, DBL_MAX] |
| CheckpointInterval | | Time interval between checkpoints | real | 3600 | [5.0, DBL_MAX] |
| FinalCheckpointGeneratingTime | | Time until start of generation of final checkpointing files.<br>When this parameter is specified, TimeLimit is ignored | real | -1.0 | [-1.0, DBL_MAX] |
| TempFilePath | | Path for temporary files | string | "/tmp/" ||
| LogSolvingStatusFilePath | Logging | Path to solving statuses log | string | "./" ||
| LogTasksTransferFilePath | Logging | Path to tasks transfer log | string | "./" ||
| SolutionFilePath | Logging | Path to output solution | string | "./" ||
| CheckpointFilePath | Checkpoint | Path to checkpoint files | string | "./" ||
| RacingParamsDirPath | Logging | Path racing parameter configuration files | string | "" ||
| WarmStartOnlyPool | Checkpoint | Load Coordinator reads only Basis and Vector pool in warm start | bool | false ||
| NoWaitNotificationId || Solvers do not wait NotificationId from Load Coordinator<br>(Load Coordinator does not send recieve tag of NoWaitNotificationId) | bool | false ||
| CheckpointThreading | Checkpoint | Create a thread for writing checkpoint | bool | false ||
| CheckpointReserving | Checkpoint | Copy reserved checkpoint objects.<br>(This leads to increased memory usage.) | bool | false ||
| AutoAdjustmentNotificationInterval | Experimental | Adjust the solver's notification interval so that<br>LCLowerIdleRatio <= idle ratio of Load Coordinator <= LCUpperIdleRatio. | bool | false ||
| MaxSizeOfMessageQueue | | Maximum size of the message queue of solver.<br>Solver does not send any message other than paraSolution<br>when the size of the message queue is greater than it.<br>-1 means no limit of queue. | int | 100 | [-1, INT_MAX] |
| SieveStartNVectors | | Sieve algorithm start the number of vectors in ShareDataPool is greater than SieveStartNVectors | int | 100 | [-1, INT_MAX] |
| BlockSizeForLocalSolver | | blocksize of Bkz for Local Solver | int | 10 | [1, INT_MAX] |
| NumOfLocalSolversInLC | | Number of local solvers in LoadCoordinator | int | 0 | [0, INT_MAX] |
| WriteSizeShareDataPool | Checkpoint | Maximum number of vector pool vectors that are written in every checkpoint | int | 1000 | [1, INT_MAX] |