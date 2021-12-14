# Most common errors

* Comma missing at the end of a line.
* Entities names spelt incorrectly. 
* There are special symbols in your file path (e. g.: é, î, …).
* The file that you are trying to compile is not in your project.


# Bug: One or several signals are missing in the objects tab 
Go to Simulate > Start simulation > Optimization options then select **apply full visibility to all modules** in the visibility tab


![](https://user-images.githubusercontent.com/37769583/142858899-b9713ef3-ab6f-4979-8888-a9c639364c82.PNG)

# If you have the error "Error loading design"

Go to Simulate > Start simulation then select enable optimization

If the error still persists, it probably comes from an error in the names of your entities, architectures, components or signals. You should check that:
1. You don't have two entities with the same names in the same project.
2. When declaring a component in a high-level system (for example a test bench), the component name should be the same that the corresponding sub-system’s entity. The port definitions of the component must also match the port definitions of the sub-system’s entity exactly.


 


![](https://user-images.githubusercontent.com/37769583/142858919-df871d75-0957-4369-b28e-a3b993872c67.PNG)

#  