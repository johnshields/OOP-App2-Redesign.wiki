<p align="center">
<img src="https://github.com/johnshields/AOODPP_AII/blob/main/images/logo.png">
</p>

<h2 align="center">John Shields - G00348436</h2>

<h1 align="center">README</h1>


## Design Rational
To begin the redesign the application first the classes Delta and Alpha had to be altered. For Delta everything has been taken out and spread out among the appropriate classes. For Alpha the Add, Remove, Has and Iterator methods have been removed and spread out among the appropriate classes. Beta, Epsilon, Zeta and Gamma now have their Add, Remove and Has methods from Delta and Alpha. Kappa has been created and it is inspired by the Iterator pattern. The Iterator methods and fields have been move from Alpha and Delta and repositioned to Kappa. Kappa provides a way to access the elements of Beta, Epsilon, Zeta and Gamma to hide them from the new class Omicron. Omicron has been created to work as a Client. Omicron works with the new class Theta. Theta is set up with a method named Update Greek Alpha. This method is used to access the Add, Remove and Has methods from the classes Beta, Zeta, Epsilon and Gamma. Omicron's Main method calls Update Greek Alpha to update the states of Beta, Zeta, Epsilon and Gamma in a uniform way. Delta has now been turned into a Singleton class. Delta uses the Static Block Initialization to create a Singleton instance at the time of class loading. Delta has a method named Get Greek Alpha Instance to create a Singleton instance of the Greek Alphabet in the application. Theta has a method named Get Instance to create the Instance and this method is called from Omicron's Main method. No changes have been made for the enumeration Status.

The following UML diagram shows a suite of classes the redesign of the application:

<p align="center">
<img src="https://github.com/johnshields/AOODPP_AII/blob/main/images/design.png">
</p>

<h3 align="center">END OF README</h3>