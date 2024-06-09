### Usage of [pyQuEST](https://github.com/rrmeister/pyQuEST/tree/master)
Pros
* time savings due to the officially provided Python module interface to QuEST

Cons
* still in develop branch, no releases (potentially we can contribute there as well) ⌛

    🔍 https://github.com/rrmeister/pyQuEST/issues/1

***

### Usage of [qoqo-quest](https://github.com/HQSquantumsimulations/qoqo-quest)

***

### Generation of C++ bindings based on [pybind11](https://github.com/pybind/pybind11/tree/master)
Pros
* tket team already familiar with this approach and probably have experience to tackle all possible issues that might appear during generation of C++ bindings
* full control of bindings generation, zero dependencies to QuEST team (adding new features, bug fixing)

Cons
* time consuming