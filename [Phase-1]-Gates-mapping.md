### 1 qubit gates
|pytket                   | pyQuEST            |
| :---------------------- | :----------------: |
| X                       | NOT, X, PauliX     |
| Y                       | Y, PauliY          |
| Z                       | Z, PauliZ          |
| H                       | H, Hadamard        |
| S                       | S, SGate           |
| T                       | T, TGate           |
| RX                      | RX, RotateX        |
| RY                      | RY, RotateY        |
| RZ                      | RZ, RotateZ        |
| ??                      | Phase, PhaseShift  |

***

### 2 qubit gates
|pytket                   | pyQuEST            | Comments                                                   |
| :---------------------- | :----------------: | :--------------------------------------------------------: |
| CX                      | X                  |                                                            |
| CY                      | Y                  |                                                            |
| CZ                      | Z                  |                                                            |
| SWAP                    | Swap               |                                                            |
| -                       | SqrtSwap           | It does not have a direct equivalent in the pytket library |