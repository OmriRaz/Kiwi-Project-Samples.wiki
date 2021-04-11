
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

The project contains three files:  
 *  **Blink.qpf** - This file is the main project file. To open your project, open the .qpf file. 
 *  **Blink.qsf** - This file contains important project settings, such as pin assignments and voltage levels. 
 *  **Blink.v** - This file is the main Verilog file, which contains the code for our project. This is the only file you should edit / modify. 
 
To open your project with Quartus Prime, open the Blink.qpf file.  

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

Inside of the module, we need to define the inputs and outputs for our projects.  
In this case, the inputs and outputs were defined using the [uLab System Builder](https://github.com/OmriRaz/uLab-system-builder) for the Kiwi

This projects requires only two definitions of I/Os:  
1. `CLK_50`: This input provides the 50MHz clock signal we need for the project.    
2. `LED`: These outputs are connected to the 8x Onboard LEDs of the Kiwi.  

After we've defined the inputs and outputs, we need to create the clock divider (If we want a 1Hz Clock, we need to divide the input clock by 50,000,000).  
We can divide the clock by counting to 50,000,000.  
Each time we detect a positive edge on the clock input (Changes from 0 to 1) we increment the counter by 1.  

```verilog
reg [32:0] counter = 0; //Creating a register for counting the number of times the loop repeats itself
reg state = 0;		//Creating a register for the LED's state (On or Off)

always @ (posedge CLK_50)   //Each time a positive edge on the clock signal is detected, the code inside of the loop is executed
begin                       //The loop iterates 50 million times a second, because the clock input is 50MHz
	counter <= counter + 1; //Each time the loop iterates, the counter register is incremented by 1
	if(counter == 50000000) //For a 1Hz clock (one state change per second) we need to count until 50,000,000 (because of the 50MHz clock),
			        //and when the counter hits 50,000,000, we change the state of the LED and reset the counter back to zero. 
	begin
		state <= ~state; //Invert the state (If the state was 0, invert it to 1, vice versa)
		counter <= 0;	 //Reset the counter
	end	 	
end

```

Now we have a 1Hz clock, but it's not connected to anything.

In order to assign the 1Hz clock to one of the Kiwi's LEDs, we have to assign the LED's state to the `state` register  
```verilog
assign LED[0] = state;  //Assign the first LED's state to the state register
```

And thats it! you can now compile the code and [program](https://github.com/OmriRaz/Kiwi-Project-Samples/wiki/Permanently-program-your-design) your Kiwi.

The complete code and project files can be found [here](https://github.com/OmriRaz/Kiwi-Project-Samples/tree/main/Blink).


Complete code:
```verilog
/*
	Blinking LED  

	This code turns an onboard LED on for one second, then off for one second infinitely  

	Written for the μLab Kiwi development board, by Omri Raz, on the 14th of February, 2021.
*/

module Blink(
	input		CLK_50, //Defining the clock as an input (The onboard clock of the Kiwi is 50MHz)  
	output	[7:0]	LED  	//Defining the 8 built in LEDs on the Kiwi
				//Note: these definitions were made using the μLab Kiwi Project Generator.
);


reg [32:0] counter = 0; //Creating a register for counting the number of times the loop repeats itself
reg state = 0;		//Creating a register for the LED's state (On or Off)
assign LED[0] = state;  //Assign the LED's state to the state register
assign LED[7:1] = 7'b1111111; //turn off the unused LEDs (1 means that the led is OFF)


always @ (posedge CLK_50)  	//Each time a positive edge on the clock signal is detected, the code inside of the loop is executed
begin                      	//The loop iterates 50 million times a second, because the clock input is 50MHz
	counter <= counter + 1; //Each time the loop iterates, the counter register is incremented by 1
	if(counter == 50000000) //For a 1Hz clock (one state change per second) we need to count until 50,000,000 (because of the 50MHz clock),
				//and when the counter hits 50,000,000, we change the state of the LED and reset the counter back to zero. 
	begin
		state <= ~state; //Invert the state (If the state was 0, invert it to 1, vice versa)
		counter <= 0;	 //Reset the counter
	end	 	
end
endmodule
```



  





