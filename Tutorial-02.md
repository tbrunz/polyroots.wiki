
So, what to create?  I decided to make something a little more generic than just "Cubic Polynomial Solver" -- that's too narrow.  "Polynomial Solver" is better, but what if I wanted to dabble in other types of equations?  So I settled on a package called "Equation".

To create the **Equation** package, I right-clicked in the left-most (package) pane to get a pop-up menu.  (This is kind of counter-intuitive, I'll agree, but to make a new package, you right-click an existing _unrelated_ package.)  Selecting **New package** from the menu opens a dialog to name the new package: **Equation**.

Looking ahead, I realized that I wanted to start with polynomials, and I wanted to make unit tests as early as possible.  Packages can have yet another level of "directory" structure, called a "package tag" (a subdirectory immediately under the application's directory).  I needed one called **Polynomials** for polynomial equations, and a second one, **Tests**, for test code.  To make these, I right-clicked the **Equation** package and selected **New tag**, created one, then repeated to create the second.

Next, with **Equation-Polynomials** selected in the left-most pane, I created my first module (class), **Polynomial**.  How?  Pharo anticipates you wanting to make classes, and automatically adds a tab in the code pane below containing a template for creating a class; you only need to fill it out and submit it.  (I.e., you don't need to right-click in the class column and ask for this from a pop-up menu.)

The class creation template might look like Pharo code, because actually _it is_ Pharo code.  Specifically, it's a message -- a template message -- to be sent to a class, asking it to make a subclass of itself.  By default, the object receiving this message is the class **Object** (as that's the most common superclass by far), but that can be edited & changed to any existing class.  This message has four keyword arguments:
```
Object subclass: #MyClass
	instanceVariableNames: ''
	classVariableNames: ''
	package: 'Equation-Polynomials'
```

Note that the name of the class we're asking to create, the argument to **subclass:**, starts with a `#` character (Perl calls these "sigils", a term I like), then a capital letter.  Strings that start with `#` are called "symbols", which are unique instances: only one object ever exists in memory to represent a given symbol.  Variable names that are capitalized are given global scope in Pharo, and classes must have unique names that are global.  (Local variables, such as instance variables, start with lowercase letters.  CamelCase only; no `_` or numbers in names!)

The argument to **instanceVariableNames:** is a string; we add the names of instance variables to this string, separated by spaces.  Ditto for **classVariableNames:**.  What's the difference?  Each object instance created by a class will have a set of instance variables that are private to the object.  Class variables are kept by the class object, and are accessible to the class and to all of its created instances; they're useful for sharing common data -- usually constant data.  (Classes are also objects in Pharo, so you might expect that they have their own private instance variables as well; they _do_ -- they're referred to as "class instance variables".)

Finally, the **package:** argument is the name of a package, or "package-tag" name that the class will be added to; it defaults to the name of the package/tag selected above.  So, editing this message and saving (Ctrl-S, or right-click and **Accept**) and the message is sent, and (in this case) **Object** will create my class and add it to my **Equation-Polynomials** package.

Be aware that Pharo is very flexible, explorable, editable, so there's no need to "get it right the first time".  What do I need for instance variables?  I want to store a polynomial's coefficients.  And I probably want to store the roots of the equation, too.  Since I'm not using **PolyMath**, I'll need to store the real parts and imaginary parts separately.  (Well,  I _could_ just make a complex number class, and even integrate it into Pharo's **Number** class structure, but we can do that later).  These three variables are good enough to get started; I can add/edit/remove later, as needed.  Pharo will make changes ripple through my codebase almost instantly as I massage my code.

How about class variables?  Usually they're not needed.  But after considering how my code will decide what method to call in order to solve a given polynomial equation, I decided on something "quick & dirty": I'll use the degree of the equation (which is a number) as an array index, and I'll make an array to hold the methods (or just the method names -- which are, properly, symbols) that it should dispatch to.  (There are other ways to accomplish this; this way is simple & effective.)  So I needed a class variable **rootFinders** that acts as a singleton constant, an array, which is to be set up by the class itself, and then made accessible to all the instances the class creates.

![](https://github.com/tbrunz/polyroots/blob/main/images/pharo-creating-polynomials-class.png)
