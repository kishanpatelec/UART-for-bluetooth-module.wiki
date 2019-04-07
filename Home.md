Welcome to the UART-for-bluetooth-module wiki!
UART stands for Universal Asynchronous Receiver/Transmitter. A UART’s main purpose is to transmit and receive serial data.

In UART communication, two UARTs communicate directly with each other. The transmitting UART converts parallel data from a controlling device like a CPU into serial form, transmits it in serial to the receiving UART, which then converts the serial data back into parallel data for the receiving device. Only two wires are needed to transmit data between two UARTs. 

UARTs transmit data asynchronously, which means there is no clock signal to synchronize the output of bits from the transmitting UART to the sampling of bits by the receiving UART. Instead of a clock signal, the transmitting UART adds start and stop bits to the data packet being transferred. These bits define the beginning and end of the data packet so the receiving UART knows when to start reading the bits.

When the receiving UART detects a start bit, it starts to read the incoming bits at a specific frequency known as the baud rate. Baud rate is a measure of the speed of data transfer, expressed in bits per second (bps). Both UARTs must operate at about the same baud rate.

Here Here I have used 

                      1. Transmitter : FPGA 
                         Receiver :  Mobile phone (in which bluetooth terminal is installed) as receiver

                      2. Transmitter : Mobile phone (in which bluetooth terminal is installed)
                         Receiver : FPGA 
(In both cases our connection will be establish using bluetooth module HC-05. Both side we require bluetooth module.) 
Here both the bluetooth modules 
1. FPGA as a transmitter :

![](https://en.wikipedia.org/wiki/File:UART_timing_diagram.svg)

In this I have created one small memory for data which we want to transmit. But that 8-bit of data goes in serially like above manner.
In this case we will connect the RX pin to the data_out(1-bit) pin of the FPGA and gnd pin of HC-05 is connected with any GND pin of

