#  How to do type conversion or casting in VHDL 
The picture below illustrates how to convert between the most common VHDL types.

These functions are part of the **numeric_std** library.

![](https://user-images.githubusercontent.com/37769583/142858933-22a7aaaf-5fcb-4029-ac15-1c73060309a3.png)


(picture found at [ https://www.bitweenie.com/listings/vhdl-type-conversion/]( https://www.bitweenie.com/listings/vhdl-type-conversion/)) 


# How to make a hierarchical design?
In VHDL it is advisable to use a divide and conquer approach.
The pictures and the code below show how to make a hierarchical design composed out of two identical sub-modules.

![](https://user-images.githubusercontent.com/37769583/145187838-b2393a41-8976-4d78-b258-ad39d6243fc5.png)

The architecture of the TopLevel module should be:

![](https://user-images.githubusercontent.com/37769583/145187926-2ef1a2b6-6ea4-4a52-a780-f5e94167a67c.png)

#  What is the syntax for entity declaration?

![](https://user-images.githubusercontent.com/37769583/145187992-43e4dabf-a7cd-4d03-8e30-fbf08ae9bdb6.png)

Where :
* e_name is the name of the entity 
* g_list is the list of design constants
* p_list is the list of design pins
Instead of `end entity`, it is possible to write `end {e_name}`




# When should I use component declaration?

A component is a term used for a VHDL sub-system that is instantiated within a higher-level system. 
It must be declared in the higher-level architecture system before the `begin `statement. 
A component only needs to be declared once. It can then be used as many times as necessary in the higher-level system architecture after the `begin `statement.

/!\The port definitions of the component must match the port definitions of the sub-system’s entity exactly.

# Which VHDL constructions must be used inside a process? 
### Concurent constructions in VHDL

Concurrent constructions correspond to combinatorial logic, and should not be used inside processes.
* When-else
* With select 
### Sequential Constructions
These constructions correspond to sequential logic and should be used inside processes.
* If-then
* Case-is
* For loop

 









