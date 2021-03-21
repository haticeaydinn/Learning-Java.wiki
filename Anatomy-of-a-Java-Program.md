# FUNCTIONS

* The smallest building block in Java programs are functions.
* Function is a block of code that performs a task such as sending emails to people, validating users input and converting someone's weight in pounds to kilograms.
* Specify the return type of functions:
    * Return a value like a number at day time
    * Don't return anything: **ReturnType=void**

![](https://github.com/haticeaydinn/Learning-Java/blob/main/images/return_type_functions.png)

* Every Java program should have at least one function which is called "main". Main function is the entry point to our programs. Whenever we execute a Java program the main function gets called and the code inside this function gets executed.
<br></br>
<br>**void** main() {
<br>&nbsp;&nbsp;&nbsp;&nbsp;...
<br>}

# CLASS
* These functions don't exist on their own. They should always belong to a class.
* Class is a container for one or more related functions.
* We organize our code with classes.
* For example, in supermarket we have several sections such as vegetables, fruits and cleaining products. These sections are classes and the related products in them are functions.
* Every Java program should have at least one class that contains the main function. It's called main class.
<br></br>
<br>**class** Main {
<br>&nbsp;&nbsp;&nbsp;&nbsp;**void** main() {
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...
<br>&nbsp;&nbsp;&nbsp;&nbsp;}
<br>}
* we refer to the void function above as method. A method is a function that is part of a class. In Python, we can have a function that exists outside of a class. So we call it a function. But when a function belongs to a class, we refer it as a method of that class.
* In Java, all these classes and methods should have an access modifier. An access modifier determines if other classes and methods in this program can access these classes and methods.
    * Public: Most of the time we use this modifier and put it in front of our class and method declarations.
    * Private: The private modifier specifies that the member can only be accessed in its own class. (Source: Oracle Java Documentation)
* The basic structure of a Java program at a minimum:
<br></br>
<br>**public class** Main {
<br>&nbsp;&nbsp;&nbsp;&nbsp;**public void** main() {
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...
<br>&nbsp;&nbsp;&nbsp;&nbsp;}
<br>}

### Naming Conventions
* We have different naming conventions for classes and methods in Java:
    * PascalNamingConvention: For class name
    * camelNamingConvention: For methods name