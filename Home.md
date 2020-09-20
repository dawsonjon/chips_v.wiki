## Installation

### Install the Chips-V

The latest code can be obtained from [github](https://github.com/dawsonjon/chips_v).

To install:

``` sh

git clone --recursive https://github.com/dawsonjon/chips_v.git
cd chips_v
sudo python3 setup.py

```


### Install GNU Toolchain

Chips-V needs the RISC-V GNU toolchain, which may be obtained from
[github](https://github.com/riscv/riscv-gnu-toolchain). You can check there for the latest versions, instructions etc.

A script is provided to automate the installation process. Edit the
install_toolchain script to suit your system. Then run:

``` sh

./install_toolchain

```

## Basic Usage



``` sh
c2verilog hello_world.v hello_world.c

```