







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

A Simple "Hello World!" program written in C.

``` c
/* hello world.c */

#include <stdio.h>

void main(){
  printf("Hello World!\n");
}

```

Compile directly into a Verilog SoC.

``` sh
c2verilog hello_world.v hello_world.c

```

You can also run a hardware simulation of the created SoC.

``` sh
c2sim hello_world.c

...

stdout
    output: stdout: H 48
stdout
    output: stdout: e 65
stdout
    output: stdout: l 6c
stdout
    output: stdout: l 6c
stdout
    output: stdout: o 6f
stdout
    output: stdout:   20
stdout
    output: stdout: W 57
stdout
    output: stdout: o 6f
stdout
    output: stdout: r 72
stdout
    output: stdout: l 6c
stdout
    output: stdout: d 64
stdout
    output: stdout: ! 21
stdout
    output: stdout: 
 a
cpu halted

```


