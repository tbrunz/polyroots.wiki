I created a solution in Pharo last June for Cardano's formulas for solving a cubic polynomial analytically.  However, in my solution (implemented as a quick script in a Playground), I didn't bother with the _casus irreducibilis_, or "irreducible case", which arises when the equation has 3 real roots...

Recently I ran across another reference to Cardano's formulas, and decided to write a Pharo implementation that included Viète's formulas, which are a clever use of a trigonometric identity to solve the irreducible case -- avoiding the need to take cube roots of complex numbers.

Pharo doesn't have native complex numbers, but the [**PolyMath** library](https://github.com/PolyMathOrg/PolyMath) addss them.  I wanted to make a quick & simple solution that doesn't require loading that library.  I also decided to make a Pharo application out my solution; that is, create a package & class.  And put everything in a GitHub repo...

How to start something like this?  Begin by creating a new Pharo image...  The easiest way is to start [**PharoLauncher**](https://pharo.org/download) and use its GUI to create a new image from an "official distribution" template.  I used the 64-bit Pharo 9 template.  (9 is in beta, about to be released, and seems stable; some of the tools have new features/polishes that look interesting.)

When I open an image for the first time, I always open a Playground, then a System Browser (these are available from the menu bar, from left-clicking the image's "desktop" to get a pop-up menu, or from the keyboard: Ctrl-O+Ctrl-W and Ctrl-O+Ctrl-B).  In the System Browser window, you see 4 columns, similar to the MacOS Finder.  In fact, there's a close correspondence between what "Calypso", the system browser, shows you and what the OSX Finder shows you (with respect to code development).



- The left-most column lists "Packages"; the analogue is a set of top-level app directories in the Finder: It's where you store your code for each app.
- The second column lists "Classes"; the analogue is a module subdirectory in the Finder: It's how you group files that belong to each app's modules.
- The third column lists "Categories"; the analogue is code files in the Finder: You group related functions (methods) together into source files.
- The last column lists "Methods"; the analogue is a set of functions that appear in a module's file: It's nice to be able to see all the functions in a given file.

So the System Browser is pretty much a file browser, where the last "file" column has an additional feature that not all file browsers provide: it lists the function declarations in the source code "file" you've selected.  This is possible, in part, because the environment is specialized: You're not using a general-purpose file browser to look at _any_ files on your system; you're using a file browser specifically adapted to looking at _source code files_.  And because of that, you have one more nice feature: Just click the method declaration and it knows to make the "file" contents appear in the source code pane below, ready to edit.

Of course, the packages, classes, categories, and methods are not exactly _files_ and _directories_; they're closer to files that have been already opened for you -- they're "in memory" ready to edit or run -- yet they're still represented in a familiar file system-like hierarchy.  _This is not new_.  It's familiar.

![The Pharo "Calypso" System Browser](https://github.com/tbrunz/polyroots/blob/main/images/pharo-system-browser.png)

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

The arugment to **instanceVariableNames:** is a string; we add the names of instance variables to this string, separated by spaces.  Ditto for **classVariableNames:**.  What's the difference?  Each object instance created by a class will have a set of instance variables that are private to the object.  Class variables are kept by the class object, and are accessible to the class and to all of its created instances; they're useful for sharing common data -- usually constant data.  (Classes are also objects in Pharo, so you might expect that they have their own private instance variables as well; they do -- they're referred to as "class instance variables".)

Finally, the **package:** argument is the name of a package, or "package-tag" name that the class will be added to; it defaults to the name of the package/tag selected above.  So, editing this message and saving (Ctrl-S, or right-click and "Accept") and the message is sent, and (in this case) **Object** will create my class and add it to my "Equation-Polynomials" package.

Be aware that Pharo is very flexible, explorable, editable, so there's no need to "get it right the first time".  What do I need for instance variables?  I want to store a polynomial's coefficients.  And I probably want to store the roots of the equation, too.  Since I'm not using PolyMath, I'll need to store the real parts and imaginary parts separately.  (Well,  I _could_ just make a complex number class, and even integrate it into Pharo's **Number** class structure, but we can do that later).  These three variables are good enough to get started; I can add/edit/remove later, as needed.  Pharo will make changes ripple through my codebase almost instantly as I massage my code.

How about class variables?  Usually they're not needed.  But after considering how my code will decide what method to call in order to solve a given polynomial equation, I decided on something "quick & dirty": I'll use the degree of the equation (which is a number) as an array index, and I'll make an array to hold the methods (or just the method names -- which are, properly, symbols) that it should dispatch to.  (There are other ways to accomplish this; this way is simple & effective.)  So I needed a class variable **rootFinders** that acts as a singleton constant, an array, which is to be set up by the class itself, and then made accessible to all the instances the class creates.

![](https://github.com/tbrunz/polyroots/blob/main/images/pharo-creating-polynomials-class.png)

What to do next?  Might as well get to the heart of things by creating a method to solve for an equation's roots!  (I'll build the structure to support it later.)  I decided to call it "findRoots".  This will be an instance method, which means it's a function that acts on an instance of a class, and is triggered by a corresponding message of the same name.  When I send the "findRoots" message to an instance of a polynomial equation, it will respond by finding its roots.  Since I have two arrays for the results (real & imaginary parts), I'll return a count of the number of real roots, and store the results internally.  That means I'll need to make additional messages to retrieve them...

Instance methods are created when the radio button below the class list is set to "Inst. side".  Another way to tell is that the Category and Method lists are both normal font style.  They'll be bolded if we're looking at the "Class side" methods.  Also note that there's a tab created automatically as a template for building a method, named "Inst. side method".  Clicking that brings forward the method template.  This template is actually the "guts" of a message that's sent to the class when you "Accept" (save) your code; the message tells the class, "Save this source code and compile it into executable byte code".  Pharo will immediately compile anything that's saved (as long as there are no syntax errors; it _will_ ignore missing item errors, though, and let you compile/run the code anyway!).

To create the "findRoots" method, we edit the "Inst. side method" template, either line by line, or we can just select the entire template, delete it, and "code from scratch".  Let's go line by line this time.  Selecting the template message name, **methodSelectorAndArgumentNames**, we change it to read **findRoots**.  The next two lines are comments, denoted by double-quotes.  Select and change that to read "Find or calculate the roots of the equation."

The next line, '| **temporary variable names** |' is how you declare local (temporary) variables a method needs.  In this case, we need only one, the degree of the polynomial, so edit that line to read '| **degree** |' instead.  Finally, replace the red **statements** line with the code shown below.  (Why is this text red?  Because it's a syntax error.  Pharo analyzes your source code _as you write it_, pointing out issues or making helpful suggestions.)

![](https://github.com/tbrunz/polyroots/blob/main/images/pharo-polynomials-findroots.png)

The first statement (statements in Pharo are separated with a period) is a check: We can't find the roots of an equation if our object doesn't yet define one.  The user needs to do this by providing the coefficients of the polynomial, which we'll store in the "coefficients" instance variable in the form of an Array.  A good way to do this is to make a 'constructor' for new Polynomials that accepts a coefficient array as an argument, then set it, but even then it will still be possible to make a new Polynomial instance (using the "new" message) that will default to an empty array.  (We could just override "new" to disallow this, but there may be reasons to start with a default object instance).

To catch these "invalid data" cases, we run a quick check first: Has the "coefficients" variable been set to an Array yet? (message **isArray**).  But an Array could be an empty Array, and that's a problem, too; this is checked with **isNotEmpty**.  We run both checks (which have boolean results) and use the message **and:** to combine the results.  How does that work?  The #and: message (see what I did there?) is sent to a boolean object along with a 'block' argument (which is code between `[ ]` characters).  The block will be executed by the receiving boolean; its evaluation must result in a second boolean.  The receiving boolean will "and together" its value with the block's return value to get a new boolean, which becomes the result of the expression.

Next we act on the result, by passing **ifFalse:** to the result of the 'and' expression.  This message also takes a block of code as an argument, which is only executed if the result is 'false'.  Note that the parenthesis around the first expression is necessary, in order to distinguish between the #and: and the #ifFalse: messages; without them, the "coefficients" variable would think it's being sent a **#and:ifFalse:** message, which it won't understand.  If either test fails, we can't proceed as intended, so instead we return from this method -- but do so using a 'tail call': The Polynomial object sends itself ("self') the **rootsOfNoCoefficients** message, which will handle this problem for us.

We proceed with an array that has at least one element, and the number of elements tells us the degree of the polynomial.  We get this value by sending the **size** message to the coefficients Array (and keep in mind that Pharo starts array indexing at 1, not 0).  E.g., a quadratic polynomial is degree 2 and has 3 coefficients; its array size will be 3.  But we need to enforce an upper bounds on this value, because we can only implement a small number of solution methods.  Polynomials have analytic solutions up to degree 4; Abel & Ruffini proved that no solution is possible for degree 5 and larger.

Therefore we'll need a general-purpose root finder when the coefficients array size is 6 and larger, and need to bound **degree** to a minimum of the array size or 6.  The function `min(a,b)` is rendered in Pharo much like the **and:** method; that is, send the message **min:** to one of the two numbers, with the second number as an argument.  Since Numbers know how to compare themselves to other Numbers, #min: will cause the size value to make this decision and return the smaller number.  This is assigned to our local variable using `:=` (to distinguish it from `=`, which is a value comparison).

Finally, we use a reflective feature of Pharo to determine which root-finding method to send to "self".  There are separate analytical methods for solving polynomials, depending on their degree.  That suggests using "degree" as a selector.  Since "degree" is always a number between 1 and 6, it's intuitive to use it as an array index.  What do we index?  Functions are called by sending messages, so we can index an array of 'message selectors' (names, which are Pharo symbols).  How do we send a message when we don't know what the actual message will be until run-time?  The message **perform:** provides this level of indirection, by invoking the message interpretation mechanism dynamically; we're not forced to compile all messages statically, at compile-time in Pharo.  (And there are versions of #perform: that include arguments, but we don't need arguments in this situation.)

We ask the array variable, **rootFinders**, to give us its element at index **degree** with the **at:** message.  (**at:put:** is used to set an array element value.)  The element will be a message selector, and #perform: will cause **self** (the Polynomial object) to apply that method to itself, the result of which is returned as the result of the #findRoot message call.

![](https://github.com/tbrunz/polyroots/blob/main/images/pharo-polynomial-rootfinders.png)

Where do we set up the **rootFinders** array?  Every Polynomial object we create must have access to this data, and it must be the same data for all instances.  That suggests using a class variable.  (We defined this class variable when we created the class, just for this purpose.)  How does it get set up?  That's best done by the class itself, so that the array will be populated with values _before_ any instances are created.  And rather than make this an explicit message (which would burden the user), it's better to have this be part of the Polynomial class's initialization method.

Every object has an implicit or explicit **initialize** method.  For instances, it's called automatically by the class when it creates an instance, just before returning from **new**.  When defining a specific #initialize for object instances, it's important to call **super initialize** first thing, so that superclass initialization methods get applied, and get applied first.  But when defining a specific #initialize for a class, this is not done; however, there is a second consideration: Classes only call their #initialize methods when they're first loaded into an image, because once loaded, they are always present and therefore 'already initialized' (so there's no need to re-initialize them, but if there were, it would usually done in a separate **reset** method).

If you think about this, it creates a conundrum: If you're writing a new class, it's already loaded!  (You can't create method code for a class that doesn't exist; where would you put it?)  Then what do you do to get the #initialize method to run the first time?  You open a Playground window and tell the class to initialize itself!  In our case, we execute **Polynomial initialize** (only once, after writing or changing the method) in a Playground and any changes the initialize method makes will persist as long as the image exists (yet the method will still be called whenever you or someone else loads your class into a new image).

All we need to do in the #initialize class method is create and populate the **rootFinders** array.  We do this by "making up" a set of method names (which we'll code later), remembering to add the symbol 'sigil' `#` to each string (which, since they have no spaces in their names, need not be quoted).  These symbols can then be used as method selectors.  The array itself is known at compile-time, so we can use a "literal array", which is a list of elements (literals) separated by spaces and enclosed within `#(` and `)` characters.  (Dynamic arrays have elements whose values aren't known until run-time; they have a list of expressions separated by periods and enclosed within `{` and `}`.)

At this point we're close to needing to access the instance variables, so we need to make "accessor methods" for them.  We could code each of these, one by one (they're very simple), but they're tedious to create.  Pharo is very reflective, so it ought to be able to code these for us.  _And it can_!

Right-click on the name of the class, in the class list above (second column) and select "Generate accessors" from the pop-up list.  The resulting dialog box allows you to select which accessors to create for which instance variables; by default, 'get' & 'set' for all of them.  Click 'Accept' to apply, and our accessor methods are created and categorized for us, automagically.

![](https://github.com/tbrunz/polyroots/blob/main/images/pharo-polynomial-accessors.png)

Next we should make a "convenience method" to allow a user to create a new Polynomial object and set its coefficient array all at once.  (We could call **new** on the class, then call **coefficients:** on the instance, but let's be nice and provide one method.)  The typical method name for this in Pharo is **with:**, so we define a class method #with: by making sure the "Class side" radio button is clicked and bring the "Class side method" tab in the code pane forward.

Editing the template, we only need one statement: Return (`^`) the result of a two-stage expression, which first instructs **self** (i.e., the class Polynomial) to create a new instance, then tell the instance (the result of #new) to set its variable, **coefficients** to the argument passed into the method.  Note that we have to use the #coefficients: accessor method we just created, because while we're sending this message to an instance that we created, this is _not_ an instance method; instance variables are _private_, and are only in scope within an instance method.

Also note that we don't do any checks on the argument -- not here, at least.  Such checks don't belong here!  We'll just assume at this point that the user passed a sensible value; it's checked elsewhere, in an instance method.

![](https://github.com/tbrunz/polyroots/blob/main/images/pharo-polynomial-constructor-method.png)

How to use this constructor method?  Open a Playground and ask our Polynomial class to make us an instance.  For example, suppose we have
```
x^4 + 2x^3 - 13x^2 -14x + 24 = 0
```
then we can create this and ask it to find its roots with the method we created earlier:

![](https://github.com/tbrunz/polyroots/blob/main/images/pharo-polynomial-create-in-playground.png)

Since arrays grow in the direction of their highest-indexed element, it makes sense to be consistent with that and grow the coefficients in the same direction.  Hence, we'll make the left-most coefficient in the array (index of 1) be the least significant coefficient (in this case, 24).

Once we ask our instance to "solve itself", where is the result?  We wrote the **findRoots** method to return the number of real roots, not the answers...  In the above example, we expect to get the number 4 (four real roots).  The roots are in arrays within the object, in its **realRoots** and **imagRoots** arrays.  Or, they _will be_ -- once we write the code to solve a 4th-order polynomial!

Yet we can run what we have already... But if we run the code above (which _will_ run), it can't possible work(!?)  Instead, it will open the Pharo Debugger to complain, because we send the **rootsOfDegreeFour** message to our instance, poly, which will respond by throwing a **did not understand** (DNU) error.  The cool thing about the Pharo Debugger is that it will allow us to correct typos, or even create a method that's missing -- and continue from where the error stopped execution!
