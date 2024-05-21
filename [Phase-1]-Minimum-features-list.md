Backends - https://tket.quantinuum.com/examples/creating_backends.html

|Features                 | QuEST              | pyQuEST            | qoqo-QuEST            |  Comments                     |
| :---------------------- | :----------------: | :----------------: | :-------------------: | :----------------------       |
| 1q Gates                | X(NOT), Y, Z and etc. | X(NOT), Y, Z, H, S, T, Rx, Ry, Rz and etc. | Supports all gates         |
| 2q Gates                | CNOT, SWAP         | CNOT -> X, SWAP    | CNOT, SWAP                              | https://github.com/rrmeister/pyQuEST/blob/develop/pyquest/unitaries.pyx#L299             |
| 3q Gates                | Multicontrolled    | X                  | ⛔                            | https://github.com/HQSquantumsimulations/qoqo-quest/blob/main/quest-sys/src/bindings.rs#L1293                               |
| IBM Gates (U1, U2, U3)  | ⛔                 | ⛔                 | ⛔                           | https://docs.quantum.ibm.com/api/qiskit/qiskit.circuit.library.U1Gate https://docs.quantum.ibm.com/api/qiskit/qiskit.circuit.library.U2Gate https://docs.quantum.ibm.com/api/qiskit/qiskit.circuit.library.U3Gate                               |
| State vector            | Qureg              | Register           | PragmaGetStateVector          |                                |
| Density matrix          | *DensityQureg      | Register           | PragmaGetDensityMatrix        |                                |
| Shots(sampling)         |       ⛔           |   ⛔              | ✅ (PragmaSetNumberOfMeasurements, PragmaRepeatedMeasurement)                         |  Qunatum Circuit Sampling or State Vector Sampling https://github.com/rrmeister/pyQuEST/issues/3                       |                               | 
| Expectation value       |       ✅          |    ⛔              | ✅                           |                                |

***
### Qubits ordering
By default tket is using [ILO](https://tket.quantinuum.com/user-manual/manual_backend.html#interpreting-results), means q0 < q1 < q2 < q3 < .... but QuEST is using [DLO](https://tket.quantinuum.com/user-manual/manual_backend.html#interpreting-results), means .... < q2 < q1 < q0 ..... so keep this in mind when converting qunatum circuit from tket to QuEST.

***

### Gates
QuEST - https://github.com/QuEST-Kit/QuEST/blob/master/QuEST/src/QuEST.c#L181

PyQuest - https://github.com/rrmeister/pyQuEST/blob/develop/pyquest/unitaries.pyx#L497-L509

Qulacs (IBM Gates) - https://github.com/CQCL/pytket-qulacs/blob/main/pytket/extensions/qulacs/qulacs_convert.py#L39
https://github.com/qulacs/qulacs/blob/main/src/cppsim/gate_factory.cpp#L31

### State vector
QuEST - https://github.com/QuEST-Kit/QuEST/blob/master/QuEST/src/QuEST.c#L36, https://github.com/QuEST-Kit/QuEST/blob/master/QuEST/include/QuEST.h#L360

PyQuest - https://github.com/rrmeister/pyQuEST/blob/develop/pyquest/core.pyx#L169 and https://github.com/rrmeister/pyQuEST/blob/develop/pyquest/core.pyx#L820

qoqo-quest - https://hqsquantumsimulations.github.io/qoqo_examples/circuits/readout.html
https://github.com/HQSquantumsimulations/qoqo-quest/blob/main/roqoqo-quest/src/interface/mod.rs#L220

### Density Matrix
QuEST - https://github.com/QuEST-Kit/QuEST/blob/master/QuEST/src/QuEST.c#L50

PyQuest - https://github.com/rrmeister/pyQuEST/blob/develop/pyquest/core.pyx#L820

qoqo-quest - https://hqsquantumsimulations.github.io/qoqo_examples/circuits/readout.html
https://github.com/HQSquantumsimulations/qoqo-quest/blob/main/roqoqo-quest/src/interface/mod.rs#L223

### Expectation value
Hamiltonian - https://github.com/QuEST-Kit/QuEST/blob/master/QuEST/src/QuEST.c#L1315

PauliSum - https://github.com/QuEST-Kit/QuEST/blob/master/QuEST/src/QuEST.c#L1306