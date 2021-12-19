# Lab session 1: exercise 3

###  How many logical levels these circuits will have?
###  Will the number of logical levels always be the same?
###  Assuming 3-input LUT FPGA how many LUTs you will expect to have in this design?

* The number of logical levels corresponds to the number of LUTs cascaded in series. The number of logical levels depends on the optimisations done by the **optimization tool**. Without optimization, there will be 2 logical levels. If the optimization tool can merge the LUTs in series together there will be only 1 logical level.  
* Therefore, without optimization, there will be 6 LUTs in the design. With optimization, there will be 3 LUTs. 


![LUT](https://user-images.githubusercontent.com/37769583/146689271-f99c4f87-5b4e-428f-9f16-0718dbcbda93.PNG)




# Lab session 4: exercise 1
### What type of switch could be connected to the input of the above design?
There exist two main types of switches :
1.  Mechanical switches, for which the input will stay at 1 after pressing the switch.
2.  Spring push button switches, for which the input will fastly go back to 0 after pressing the switch.

Since for the proper work of the state machine, we need the input to stay at 1 for at least one clock cycle, a mechanical switch could be connected to the input of the above design.

