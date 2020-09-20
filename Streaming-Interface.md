# Streaming Interface

Inputs and outputs of type `"stream"` use a axi-like handshaking protocol.

```
 
  clk >-o---------------------------+
        |                           |
        |                           |
        |                           |
        |      +-----------+        |         +--------------+
        |      | TX        |        |         | RX           |
        |      |           |        |         |              |
        |      |           |        |         |              |
        +----->+           |        +-------->+              |
               |           |                  |              |
               |           | <bus_name>       |              |
               |           +=================>+              |
               |           | <bus_name>_valid |              |
               |           +----------------->+              |
               |           | <bus_name>_ready |              |
               |           +<-----------------+              |
               |           |                  |              |
               +-----------+                  +--------------+
```

## Interconnect Signals


|      Name        | Direction | Type |                        Description                        |
|------------------|-----------|------|-----------------------------------------------------------|
|   <bus_name>     |  TX to RX | bus  |                        Payload Data                       |
| <bus_name>_valid |  TX to RX | bit  | '1' indicates that payload data is valid and TX is ready. |
| <bus_name>_ready |  TX to RX | bit  |              '1' indicates that RX is ready.              |

 
Interconnect Bus Transaction
----------------------------
 
1. Both transmitter and receiver **shall** be synchronised to the 0 to 1 transition of `clk`.
1. The transmitter **may** insert wait states on the bus by setting `<bus_name>_valid` to 0.
1. The transmitter **shall** set `<bus_name>_valid` to 1 to signify that data is valid.
1. Once `<bus_name>_valid` has been set to 1, it **shall** remain at 1 until the transaction completes.
1. The transmitter **shall** ensure that `<bus_name>` contains valid data for the entire period that `<bus_name>_valid` is 1.
1. The transmitter **may** set `<bus_name>` to any value when `<bus_name>_valid` is 0.
1. The receiver **may** insert wait states on the bus by setting `<bus_name>_ready` to 0.
1. The receiver **shall** set `<bus_name>_ready` to 1 to signify that it is ready to receive data.
1. Once `<bus_name>_ready` has been set to 1, it **shall** remain at 1 until the transaction completes.
1. Whenever `<bus_name>_valid` is 1 and `<bus_name>_ready` are 1, a bus transaction **shall** complete on the following 0 to 1 transition of `clk`.
1. Both the transmitter and receiver **may** commence a new transaction without inserting any wait states.
1. The receiver **may** delay a transaction by inserting wait states until the transmitter indicates that data is available.
1. The transmitter **shall** not delay a transaction by inserting wait states until the receiver is ready to accept data. Deadlock would occur if both the transmitter and receiver delayed a transaction until the other was ready.
 
```
                           _   _   _   _   _   _   _   _   _   _ 
        clk              _| |_| |_| |_| |_| |_| |_| |_| |_| |_| 
                         _______________________________________                       
       <bus_name>             | VALID |                                                         
                         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
                               _______
       <bus_name>_valid  _____|       |_________________________
                                   ___
       <bus_name>_ready  _________|   |_________________________
         
                               ^^^^ "RX adds wait states"
                               ||||
         
                                   ^^^^  "Data transfers"
                                   ||||
         
                           _   _   _   _   _   _   _   _   _   _
        clk              _| |_| |_| |_| |_| |_| |_| |_| |_| |_| 
                         _______________________________________                       
        <bus_name>            | VALID |                         
                         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
                                   ___
       <bus_name>_valid  _________|   |_________________________
                               _______
       <bus_name>_ready  _____|       |_________________________
         
         
                               ^^^^ "TX adds wait states"
                               ||||
         
                                   ^^^^  "Data transfers"
                                   ||||

                           __    __    __    __    __    __    _
        clk              _|  |__|  |__|  |__|  |__|  |__|  |__|
         
                         _______________________________________                       
       <bus_name>               | D0        | D1  | D2  |       
                         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
                                       _________________
       <bus_name>_valid  _____________|                 |_______
                                 _______________________
       <bus_name>_ready  _______|                       |_______
         
                                ^^^^ "TX adds wait states"
                                ||||
                                       ^^^^  "Data transfers"
                                       ||||
                                            ^^^^ "valid and ready needn't return to 0 between data words"
                                            ||||

..
 