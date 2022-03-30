## Table of Contents

- [Communication with Load Coordinator](#communication-with-load-coordinator)
  * [`iReceiveMessages` : <small>API to check messaegs have been received from Load Coordinator</small>](#-ireceivemessages-----small-api-to-check-messaegs-have-been-received-from-load-coordinator--small-)
- [Sending Objects to Load Coordinator](#sending-objects-to-load-coordinator)
  * [`sendBasis` : <small>API for sending lattice basis matrix to LoadCoordinator</small>](#-sendbasis-----small-api-for-sending-lattice-basis-matrix-to-loadcoordinator--small-)
  * [`sendVectors` : <small>API for sending lattice vectors to LoadCoordinator</small>](#-sendvectors-----small-api-for-sending-lattice-vectors-to-loadcoordinator--small-)
  * [`sendSolution` :  <small>API for sending lattice vector to LoadCoordinator</small>](#-sendsolution------small-api-for-sending-lattice-vector-to-loadcoordinator--small-)
  * [`notificationIsNecessary` :  <small>API for checking if the solver should send a notification message</small>](#-notificationisnecessary------small-api-for-checking-if-the-solver-should-send-a-notification-message--small-)
  * [`iReceiveIsNecessary` : <small>API for checking if the solver should execute iReceiveMessages function of CMapLapParaSolverAPI</small>](#-ireceiveisnecessary-----small-api-for-checking-if-the-solver-should-execute-ireceivemessages-function-of-cmaplapparasolverapi--small-)
  * [`shareVectorsIsNecessary` : <small> API for checking if the solver should send lattice vectors to LoadCoordinatoor</small>](#-sharevectorsisnecessary-----small--api-for-checking-if-the-solver-should-send-lattice-vectors-to-loadcoordinatoor--small-)
- [Sending Solver Status](#sending-solver-status)
  * [BKZ](#bkz)
  * [Enum](#enum)
  * [Sieve](#sieve)
- [Receiving Objects](#receiving-objects)
  * [`hasReceivedBasis` : <small>API for checking the solve has received lattice basis matrix from LoadCoordinator</small>](#-hasreceivedbasis-----small-api-for-checking-the-solve-has-received-lattice-basis-matrix-from-loadcoordinator--small-)
  * [`getReceivedBasis` : <small>API for getter of lattice basis matrix solver received from LoadCoordinator</small>](#-getreceivedbasis-----small-api-for-getter-of-lattice-basis-matrix-solver-received-from-loadcoordinator--small-)
  * [`requestVectors` : <small>API for requesting the lattice vectors to Load Coordinator</small>](#-requestvectors-----small-api-for-requesting-the-lattice-vectors-to-load-coordinator--small-)
  * [`hasReceivedVectors` : <small>API for checking the solve has received lattice vectors from LoadCoordinator</small>](#-hasreceivedvectors-----small-api-for-checking-the-solve-has-received-lattice-vectors-from-loadcoordinator--small-)
  * [`getReceivedVectors` : <small>API for getter of lattice vectors received from LoadCoordinator</small>](#-getreceivedvectors-----small-api-for-getter-of-lattice-vectors-received-from-loadcoordinator--small-)

<br>
<br>

## Communication with Load Coordinator

### `iReceiveMessages` : <small>API to check messaegs have been received from Load Coordinator</small>
The solver needs to run this function periodically at sufficiently short intervals, for example, 1 second.

```cpp
void iReceiveMessages()
```

<br>
<br>

## Sending Objects to Load Coordinator

### `sendBasis` : <small>API for sending lattice basis matrix to LoadCoordinator</small>

- `basis`, required -- Lattice basis.
- `enumCost`, optional -- Cost of enumeration generated from basis. If this is omitted, it will be calculated as the full enumeration cost in the function.

```cpp
void sendBasis(
    ParaCMapLAP::BasisMatrix<int> &basis,
    double enumCost=-1
)
```

<br>

### `sendVectors` : <small>API for sending lattice vectors to LoadCoordinator</small>

- `vectors`, required -- Matirx including lattice vectors in row major.

```cpp
void sendVectors(
    ParaCMapLAP::BasisMatrix<int> &vectors
)
```

<br>

### `sendSolution` :  <small>API for sending lattice vector to LoadCoordinator</small>

Lattice vectors sent by this API will have priority over other messages.

- `v`, required -- A lattice vectors.
- `objValue`, required -- Objective value about v.

```cpp
void sendSolution(
      ParaCMapLAP::LatticeVector<int> &v,
      double objValue
      )
```

<br>

### `notificationIsNecessary` :  <small>API for checking if the solver should send a notification message</small>

```cpp
bool notificationIsNecessary(
        )
```

Example code in program as solver.

```cpp
// check to be necessary to send the status
if( cmapLapParaSolver->notificationIsNecessary() )
{
    sendStatus(...);   // send solver satus
}
```

### `iReceiveIsNecessary` : <small>API for checking if the solver should execute iReceiveMessages function of CMapLapParaSolverAPI</small>

```cpp
bool iReceiveIsNecessary()
```

Example code in program as solver.

```cpp
if( cmapLapParaSolver->iReceiveIsNecessary() )
{
    cmapLapParaSolver->iReceiveMessages();
}
```

<br>

### `shareVectorsIsNecessary` : <small> API for checking if the solver should send lattice vectors to LoadCoordinatoor</small>

```cpp
// check to share vectors
if( cmapLapParaSolver->shareVectorsIsNecessary() )
{
    // sendVectors <-- create SVP::BasisMatrix matrix includes vectors
    cmapLapParaSolver->sendVectors(sendVectors);
}
```

<br>
<br>

## Sending Solver Status

APIs for sending the state of the solver depends on lattice algorithms.

### BKZ

- `inBasis`, required -- current lattice basis.
- `inCurrentBlockSize`, required -- currend BKZ block size.
- `inTour`, required --  current number of BKZ loop.
- `inElapsedTime`, required -- current elapsed time.

```cpp
 void sendSolverState(
    ParaCMapLAP::BasisMatrix<int>& inBasis,
    int      inCurrentBlockSize,
    int      inTour,
    double   inElapsedTime
    )
```

### Enum

- `inElapsedTime`, required -- current elapsed time.
- `inCoeff`, required -- coefficients of a current search node
- `inDepth`, required -- depth of current searched node
- `inShortestNorm`, required -- the shortest norm found
- `inNumSearchedNodes`, required -- number of searched nodes in the enumeration tree

```cpp
 void sendSolverState(
    double   inElapsedTime,
    ParaCMapLAP::LatticeVector<int> &inCoeff,
    int      inDepth,
    double   inEnumCost,
    double   inShortestNorm,
    long int inNumSearchedNodes
    )
```

### Sieve

- `inElapsedTime`, required -- current elapsed time.
- `inBlockSize`, required -- block size.
- `inNLoop`, required -- number of Sieve algorithm loop
- `inListSize`, required -- size of List L
- `inStackSize`, required -- size of Stack S
- `inMaxListSize`, required -- maximum size used by List L
- `inNCollisions`, required -- number of collisions
- `inShortestNorm`, required -- the shortest norm found

```cpp
 void sendSolverState(
    double       inElapsedTime
    int          inBlockSize,
    long int     inNLoop,
    int          inListSize,
    int          inStackSize,
    int          inMaxListSize,
    int          inNCollisions,
    double       inShortestNorm
    )
```

<br><br>

## Receiving Objects

### `hasReceivedBasis` : <small>API for checking the solve has received lattice basis matrix from LoadCoordinator</small>

```cpp
bool hasReceivedBasis()
```

<br>

### `getReceivedBasis` : <small>API for getter of lattice basis matrix solver received from LoadCoordinator</small>

```cpp
template<typename BasisFloat>
SVP::BasisMatrix<BasisFloat> getReceivedBasis()
```

<br>

### `requestVectors` : <small>API for requesting the lattice vectors to Load Coordinator</small>

**Parameters**

- `nRequestVectors`, required -- number of requested lattice vecotrs

```cpp
void requestVectors(
    int nRequestVectors
    )
```

<br>

### `hasReceivedVectors` : <small>API for checking the solve has received lattice vectors from LoadCoordinator</small>

**Returns**

- bool: true if solver has received vectors from Load Coordinator else false

```cpp
bool hasReceivedVectors()
```

<br>

### `getReceivedVectors` : <small>API for getter of lattice vectors received from LoadCoordinator</small>

**Parameters**

- `vectors`, requiered -- received vectors

**Returns**
- bool: true if number of received vectors is greater than 0 else false

```cpp
template<typename BasisFloat>
bool getReceivedVectors(
        SVP::BasisMatrix<BasisFloat> &vectors
        )
```