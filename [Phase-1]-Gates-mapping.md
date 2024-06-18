PyQuEST gates - https://github.com/rrmeister/pyQuEST/blob/develop/pyquest/unitaries.pyx

PyTket gates - https://tket.quantinuum.com/api-docs/optype.html

Additional gates were added based on different sources for circuits:
* https://en.wikipedia.org/wiki/W_state
* https://en.wikipedia.org/wiki/Toffoli_gate
* https://en.wikipedia.org/wiki/Fredkin_gate
* https://github.com/CQCL/tket_benchmarking/tree/master/active
* https://arxiv.org/abs/2401.09076
     1. Simulating Heisenberg spin dynamics
     2. Random quantum circuits
     3. Quantum Fourier transform circuits

### 1 qubit gates
|pytket                   | pyQuEST            | Comments                                                   |
| :---------------------- | :----------------: | :--------------------------------------------------------: |
| X                       | NOT, X, PauliX     |                                                            |
| Y                       | Y, PauliY          |                                                            |
| Z                       | Z, PauliZ          |                                                            |
| H                       | H, Hadamard        |                                                            |
| S                       | S, SGate           |                                                            |
| Sdg                     | U                  | https://github.com/rrmeister/pyQuEST/issues/7              |
| T                       | T, TGate           |                                                            |
| Tdg                     | U                  | https://github.com/rrmeister/pyQuEST/issues/7              |
| RX                      | RX, RotateX        |                                                            |
| RY                      | RY, RotateY        |                                                            |
| RZ                      | RZ, RotateZ        |                                                            |
| _                       | Phase, PhaseShift  | It does not have a direct equivalent in the pytket library |

***

### 2 qubit gates
|pytket                   | pyQuEST            | Comments                                                   |
| :---------------------- | :----------------: | :--------------------------------------------------------: |
| CX                      | X                  |                                                            |
| CY                      | Y                  |                                                            |
| CZ                      | Z                  |                                                            |
| SWAP                    | Swap               |                                                            |
| -                       | SqrtSwap           | It does not have a direct equivalent in the pytket library |
| CRx                     | RX, RotateX        |                                                            |
| CRy                     | RY, RotateY        |                                                            |
| CRz                     | RZ, RotateZ        |                                                            |
| CH                      | U                  | https://github.com/rrmeister/pyQuEST/issues/7              |

***

### 3 qubit gates
|pytket                   | pyQuEST            | Comments                                                   |
| :---------------------- | :----------------: | :--------------------------------------------------------: |
| CCx                     | U                  | https://github.com/rrmeister/pyQuEST/issues/7              |
| -                       | Y                  | NotImplementedError: Multi-controlled Pauli-Y operator not yet supported. |
| -                       | Z                  | It does not have a direct equivalent in the pytket library |
| CSWAP                   | U                  | https://github.com/rrmeister/pyQuEST/issues/7              |

***

### n qubit gates
|pytket                   | pyQuEST            | Comments                                                   |
| :---------------------- | :----------------: | :--------------------------------------------------------: |
| CnX                     | X                  | NotImplementedError: Multi-controlled Pauli-Y operator not yet supported. |
| CnY                     | Y                  | NotImplementedError: Multi-controlled Pauli-Y operator not yet supported. |
| CnZ                     | Z                  |                                                            |
| CnRy                    | RY                 | NotImplementedError: Multi-controlled y-rotation not yet supported. |