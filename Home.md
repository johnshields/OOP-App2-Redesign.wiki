<p align="center">
<img src="https://github.com/johnshields/OOP-App2-Redesign/blob/main/workings/logo.png?raw=true">
</p>

<h2 align="center">John Shields - G00348436</h2>

# Redesign Rationale
Beginning the redesign, first Delta and Alpha needed alterations. For Delta, everything has been taken out, and for Alpha, the fields and Add, Remove, Has (Update), and Iterator methods and spread among the appropriate classes. Beta, Epsilon, Zeta, and Gamma now have their Update methods from Delta and Alpha. Kappa (inspired by Iterator pattern) has been created. The Iterator fields and methods have been moved from Alpha and Delta and repositioned to Kappa. Kappa provides a way to access and hide the elements of Beta, Epsilon, Zeta, and Gamma from the new class Omicron. Omicron works as a Client. Omicron works with Kappa to iterate over all instances of Beta, Epsilon, Zeta, and Gamma in the system. Theta has been created to use its method Update Greek Alpha (UGA) to access the Update methods from Beta, Zeta, Epsilon, and Gamma. Omicron's Main method calls UGA to update the states of Beta, Zeta, Epsilon, and Gamma uniformly. Delta has been turned into a Singleton. Delta uses the Static Block Initialization to create an Instance at the time of class loading. Delta's method Get Greek Alpha Instance creates a Singleton Instance of the Greek Alphabet in the application. Theta's method Get Instance creates the Instance, and this method is called from Omicron's Main method. No changes have been made to the enumeration Status.

In conclusion, Beta, Epsilon, Zeta, and Gamma now own their respected fields and methods. Omicron works with Theta and Kappa to access the Iterate and Update methods throughout the application. Omicron uses Theta to access Delta to create a Singleton Instance of the Greek Alphabet in the application. This redesign improves on the original design of this application by using design patterns such as Singleton and Iterator plus refactoring and simplifying.

The following UML diagram shows a suite of classes in the redesign of the application:

<p align="center">
<img src="https://github.com/johnshields/OOP-App2-Redesign/blob/main/workings/design.png?raw=true">
</p>

<h3 align="center">END OF REDESIGN RATIONALE</h3>