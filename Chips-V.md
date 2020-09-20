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

## Customising the SoC

In the default example, the Veilog contained two streaming outputs, `stdin` and `stdout`, each consisting of a bus, and a ready and valid signal for handshaking (e.g. to connect to a UART). There is a more detailed description of the [interface](https://github.com/dawsonjon/chips_v/wiki/Streaming-Interface).

``` verilog

module hello_world(clk, stdin_valid_in, stdin_in, stdout_ready_in, stdin_ready_out, stdout_valid_out, stdout_out);

```

We can add more inputs (and change various other settings) by providing a Python `spec.py` file.

``` python
# spec.py
clocks_per_sec = 50000000 # Clock speed in Hz                                           
march = "rv32im" # Architecture supported architectures are rv32im and rv32i            
memory_size = 8 * 1024 # 8k bytes total memory                                          
heap_size = 1 # proportion of memory reserved for heap (1 is minimum)                   
inputs = {"stdin": "stream", "leds", "pin"} # List of inputs                                           
outputs = {"stdout": "stream"} # List of outputs    
```

This time we have added an extra output called `leds` this time we have used the type `pin` so we don't get the extra handshaking signals.

``` verilog
module blink(clk, stdin_valid_in, stdin_in, stdout_ready_in, stdin_ready_out, stdout_valid_out, stdout_out, leds_out);
```

Now we can write a simple program to blink an LED.

``` c
#include <stdio.h>                                                                      
#include <time.h>                                                                       
#include <machine.h> /* make leds visible */                                            
                                                                                        
void main(){                                                                            
  clock_t start_time;                                                                   
                                                                                         
  start_time = clock();                                                                 
  while(1){                                                                             
    while(clock()-start_time > CLOCKS_PER_SEC); /*CLOCKS_PER_SEC matches the value in spec.py*/
    start_time += CLOCKS_PER_SEC;                                                       
    fputc(1, leds);                                                                     
    while(clock()-start_time > CLOCKS_PER_SEC);                                         
    start_time += CLOCKS_PER_SEC;                                                       
    fputc(0, leds);                                                                     
  }                                                                                     
                                                                                        
}   
```