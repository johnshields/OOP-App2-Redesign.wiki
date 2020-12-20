<p align="center">
<img src="https://github.com/johnshields/AOODPP_AII/blob/main/images/logo.png">
</p>

<h2 align="center">John Shields - G00348436</h2>

<h1 align="center">README</h1>

## Redesign Rational
Beginning the redesign, first Delta and Alpha needed alterations. For Delta everything has been taken out and for Alpha the fields and Add, Remove, Has (Update) and Iterator methods and spread among the appropriate classes. Beta, Epsilon, Zeta and Gamma now have their Update methods from Delta and Alpha. Kappa (inspired by Iterator pattern) has been created. The Iterator fields and methods have been moved from Alpha and Delta and repositioned to Kappa. Kappa provides a way to access and hide the elements of Beta, Epsilon, Zeta and Gamma from the new class Omicron. Omicron works as a Client. Omicron works with Kappa to iterate over all instances of Beta, Epsilon, Zeta and Gamma in the system. Theta has been created to use it's method Update Greek Alpha (UGA) to access the Update methods from the classes Beta, Zeta, Epsilon and Gamma. Omicron's Main method calls UGA to update the states of Beta, Zeta, Epsilon and Gamma in a uniform way. Delta has been turned into a Singleton. Delta uses the Static Block Initialization to create an Instance at the time of class loading. Delta's method Get Greek Alpha Instance creates a Singleton Instance of the Greek Alphabet in the application. Theta's method Get Instance creates the Instance and this method is called from Omicron's Main method. No changes have been made to the enumeration Status.

In conclusion Beta, Epsilon, Zeta and Gamma now own their respected fields and methods. Omicron works with Theta and Kappa to access the Iterate and Update methods throughout the application. Omicron uses Theta to access Delta to create a Singleton Instance of the Greek Alphabet in the application. I believe that this redesign improves on the original design of this application by using design patterns such as Singleton and Iterator plus refactoring and simplifying.

The following UML diagram shows a suite of classes in the redesign of the application:

<p align="center">
<img src="https://github.com/johnshields/AOODPP_AII/blob/main/images/design.png">
</p>

<h3 align="center">END OF README</h3>