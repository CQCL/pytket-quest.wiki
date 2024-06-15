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

***

### n qubit gates
|pytket                   | pyQuEST            | Comments                                                   |
| :---------------------- | :----------------: | :--------------------------------------------------------: |
| CnX                     | X                  |                                                            |
| CnY                     | Y                  |                                                            |
| CnZ                     | Z                  |                                                            |
| CSWAP                   | Swap               |                                                            |