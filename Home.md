Welcome to the msdintf wiki! This repository contains the FPGA gateware to readout the microstrip detector of the FOOT experiment. The following figure shows the block-diagram of the MSD-interface architecture.

![MSD Block Diagram](https://github.com/PerugiaOverNetDAQ/msdintf/blob/master/doc/img/msdintf_block_diagram.png)


The MSD detector uses the following Front-Ends and ADCs models:
- FE: IDEAS IDE1140, 64-channel silicon-strip readout with analog mux output
- ADC: Analog Devices [AD7276](https://www.analog.com/media/en/technical-documentation/data-sheets/ad7276_7277_7278.pdf), 3-Msps 12-Bit ADC with serial digital readout


The whole architecture is based on the Terasic DE10-Nano board, which embeds an Intel Cyclone V SoC (FPGA+HPS). This should limit the use with Intel FPGA only for specific basic elements, e.g. FIFOs.