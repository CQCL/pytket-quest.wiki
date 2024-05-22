1. Expose additional tools to analyze quantum states such as `fidelity`, `prob_of_all_outcomes` and etc. in a distributed way.
   (see [here](https://github.com/QuEST-Kit/QuEST/blob/d4f75f724993b4af8e43a796e3c09ce24ae11670/QuEST/src/CPU/QuEST_cpu_distributed.c#L446) to see how the fidelity is calculated).
2. Noise model (decoherence)
* https://github.com/CQCL/pytket-qiskit/blob/main/pytket/extensions/qiskit/backends/aer.py#L469
* https://tket.quantinuum.com/user-manual/manual_noise.html
* https://github.com/rrmeister/pyQuEST/blob/develop/pyquest/core.pyx#L641
* https://github.com/rrmeister/pyQuEST/blob/develop/pyquest/core.pyx#L513
3. Support general (compact)unitary gates https://github.com/rrmeister/pyQuEST/blob/develop/pyquest/unitaries.pyx#L497
4. Distributed calculations (integration tests) - CPU/GPU
* qoqo-quest struggled to solve this https://github.com/HQSquantumsimulations/qoqo-quest?tab=readme-ov-file#quest-build-options
5. Benchmarking
* https://github.com/CQCL/tket_benchmarking
* KetGPT https://pennylane.ai/datasets/ |😸>