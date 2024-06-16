PyQuEST gates - https://github.com/rrmeister/pyQuEST/blob/develop/pyquest/unitaries.pyx
PyTket gates - https://tket.quantinuum.com/api-docs/optype.html

### 1 qubit gates
|pytket                   | pyQuEST            | Comments                                                   |
| :---------------------- | :----------------: | :--------------------------------------------------------: |
| X                       | NOT, X, PauliX     |                                                            |
| Y                       | Y, PauliY          |                                                            |
| Z                       | Z, PauliZ          |                                                            |
| H                       | H, Hadamard        |                                                            |
| S                       | S, SGate           |                                                            |
| T                       | T, TGate           |                                                            |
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

***

### 3 qubit gates
|pytket                   | pyQuEST            | Comments                                                   |
| :---------------------- | :----------------: | :--------------------------------------------------------: |
| CCx                     | X                  | NotImplementedError: Multi-controlled Pauli-Y operator not yet supported. |
| -                       | Y                  | NotImplementedError: Multi-controlled Pauli-Y operator not yet supported. |
| -                       | Z                  | It does not have a direct equivalent in the pytket library |
| CSWAP                   | Swap               | Different matrices. In progres...                          |

***

### n qubit gates
|pytket                   | pyQuEST            | Comments                                                   |
| :---------------------- | :----------------: | :--------------------------------------------------------: |
| CnX                     | X                  | NotImplementedError: Multi-controlled Pauli-Y operator not yet supported. |
| CnY                     | Y                  | NotImplementedError: Multi-controlled Pauli-Y operator not yet supported. |
| CnZ                     | Z                  |                                                            |
| CnRy                    | RY                 | NotImplementedError: Multi-controlled y-rotation not yet supported. |