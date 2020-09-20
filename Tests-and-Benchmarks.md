Chips-V contains a number of tests and benchmarks. To run all the tests:

``` sh

cd dhrystone
./run

```

## Unit Tests

The units that form the RISC-V CPU have their own simulation unit tests. The unit tests are included in the Python module that implements each component. 

## RISC-V Compliance Tests

[The official compliance tests](https://github.com/riscv/riscv-compliance) include a collection of tests written in assembly language. These tests can be run in the simulator. 

```sh

./run_compliance_tests

```

## Dhrystone Benchmark

A port of the dhrystone benchmark can also be run in the simulator. 

``` sh

cd dhrystone
./run

```


