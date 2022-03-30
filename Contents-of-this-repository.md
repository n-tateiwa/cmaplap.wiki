## Table of Contents

- [laptools](#laptools)
  * [Contents of laptools](#contents-of-laptools)
- [UG framework (version 1.0)](#ug-framework--version-10-)
- [CMAP-LAP](#cmap-lap)
  * [Features](#features)
  * [Created libraries](#created-libraries)
- [CMAP-TEST](#cmap-test)
  * [Customized part of CMAP-LAP](#customized-part-of-cmap-lap)
- [CMAP-DeepBKZ](#cmap-deepbkz)
  * [Features](#features-1)
  * [Customized part of CMAP-LAP](#customized-part-of-cmap-lap-1)



## laptools

Tools for lattice problems and algorithms.

### Contents of laptools

- Lattice manager
- Some lattice algorithms
  - Reduction: DeepLLL, DeepBKZ
  - Enumeration:
  - Sieving: GaussSieve

## UG framework (version 1.0)

[[link](https://ug.zib.de)]

UG is a generic framework to parallelize branch-and-bound based solvers (e.g., MIP, MINLP, ExactIP) in a distributed or shared memory computing environment.

- Exploits powerful performance of state-of-the-art "base solvers", such as SCIP, CPLEX, etc.
- Without the need for base solver parallelization


## CMAP-LAP

**C**onfigurable **ma**ssively **p**arallel framework for **la**ttice **p**roblem

### Features

- Load Coordinator (process in rank = 0)
  - creates and assigns task to solvers
  - collects lattice vectors and basis from solvers and distributes them
- Solvers (process in rank > 0)
  - execute lattice algorithms
  - send lattice vectors and basis to Load Coordinator
  - receive lattice vectors and basis from Load Coordinator

### Created libraries

- `synchronous_cmapdeepbkz` : for synchronous shared memory parallelization
- `fcmaplaplib` : for shared memory parallelization
- `paracmaplaplib` : for distributed memory parallelization


## CMAP-TEST

Test configure for cmaplap framework


### Customized part of CMAP-LAP

- Add CMapTestParaSolver by inheriting CMapLapParaSolver
- Add lattice algorithms with data sharing through CMapTestParaSolver's API
  - CMapTestDeepBkz
  - CMapTestDeepLll
  - CMapTestEnumeration
  - CMapTestSieve


## CMAP-DeepBKZ

Solver of Massively parallel reduction algorithm

### Features

- All solvers executes reduction algorithm
- Solvers share the top-k lattice vectors in their basis
- LoadCoordinator maintains and destributes the global lattice basis


### Customized part of CMAP-LAP

- Add CMapDeepBkzLoadCoordinator by inheriting CMapLapParaLoadCoordinator
- Add CMapDeepBkzParaSolver by inheriting CMapLapParaParaSolver
- Add DeepBKZ reduction algorithms with basis sharing through CMapDeepBkzParaSolver's API
