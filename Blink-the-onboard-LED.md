# **Blinking the onboard LED**

***

One of the most common projects for beginners, is the Blink project.  
It's the "Hello World!" of electronics.  
The blink project can help with understanding clocks, I/Os and a lot more.

***


## **Required software:**
**Intel Quartus Prime** - download [here](https://fpgasoftware.intel.com/?edition=lite)  
**μLab Kiwi project generator** - download [here](https://github.com/OmriRaz/uLab-system-builder) (currently under development)  

***

All of the files for the Blink project can be downloaded from [here](https://github.com/OmriRaz/Kiwi-Project-Samples/tree/main/Blink),   
or generated using the [μLab Kiwi project generator](https://github.com/OmriRaz/uLab-system-builder).  

If this is your first time playing with FPGAs, we recommend downloading the full code, documentation and other files from the [Blink project](https://github.com/OmriRaz/Kiwi-Project-Samples/tree/main/Blink)'s page. 


***

## **Getting started with the code**

Unlike regular microcontrollers or computers, which are programmed using programming languages,     
FPGAs are programmed using a Hardware Description Language (HDL).    
The most common HDLs are `Verilog` and `VHDL`, and this tutorial is based on the Verilog HDL.    

First of all, we need to create our module.     
Modules are blocks of code, which are used to program the FPGA.     
They can be embedded in other modules, but our code is built from only one module.     
```verilog
module Blink(  
	input		CLK_50, //Defining the clock as an input (The onboard clock of the Kiwi is 50MHz)   
	output	[7:0]	LED  	//Defining the 8 built in LEDs on the Kiwi 
				//Note: these definitions were made using the μLab Kiwi Project Generator. 
);
```





