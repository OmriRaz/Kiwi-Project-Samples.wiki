## **Welcome to the Kiwi-Project-Samples wiki!**

## **Getting started with the μLab Kiwi development board**

This tutorial uses the [Blink Project](https://github.com/OmriRaz/Kiwi-Project-Samples/tree/main/Blink) for the Kiwi as an example

**Required software:** Intel Quartus Prime (I'm using version 20.1, but this tutorial should work for every version)

***

First of all, you need to download the [Blink Project](https://github.com/OmriRaz/Kiwi-Project-Samples/tree/main/Blink)


The project contains three files:
* **Blink.qpf** - This file is the main project file. To open your project, open the .qpf file.
* **Blink.qsf** - This file contains important project settings, such as pin assignments and voltage levels. 
* **Blink.v**   - This file is the main Verilog file, which contains the code for our project. This is the only file you should edit / modify.

To open your project with Quartus Prime, open the Blink.qpf file.

In order to program your Kiwi development board, the project has to be compiled.

![](https://github.com/OmriRaz/Kiwi-Project-Samples/blob/main/WikiData/Compile.png)





