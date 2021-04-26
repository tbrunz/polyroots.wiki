
At this point we're close to needing to access the instance variables, so we need to make "accessor methods" for them.  We could code each of these, one by one (they're very simple), but they're tedious to create.  Pharo is very reflective, so it ought to be able to code these for us.  _And it can_!

Right-click on the name of the class, in the class list above (second column) and select **Generate accessors** from the pop-up list.  The resulting dialog box allows you to select which accessors to create for which instance variables; by default, it creates a 'get' & 'set' for each of them.  Click **Accept** to apply, and our accessor methods are created and categorized for us, automagically.

![](https://github.com/tbrunz/polyroots/blob/main/images/pharo-polynomial-accessors.png)

Next we should make a "convenience method" to allow a user to create a new Polynomial object and set its **coefficients** array all at once.  (We could call **new** on the class, then call **coefficients:** on the instance, but let's be nice and provide one method.)  The typical method name for this in Pharo is **with:**, so we define a class method #with: by making sure the **Class side** radio button is clicked and bring the **Class side method** tab in the code pane forward.

Editing the template, we only need one statement: Return (`^`) the result of a two-stage expression, which first instructs **self** (i.e., the class Polynomial) to create a new instance, then tell the instance (the result of #new) to set its variable, **coefficients** to the argument passed into the method.  Note that we have to use the #coefficients: accessor method we just created, because while we're sending this message to an instance that we created, this is _not_ an instance method; instance variables are _private_, and are only in scope within an instance method.

Also note that we don't do any checks on the argument -- not here, at least.  Such checks don't belong here!  We'll just assume at this point that the user passed a sensible value; it's checked elsewhere, in an instance method.  Even the class that created an instance cannot 'see' the private variables of one of its instances.

![](https://github.com/tbrunz/polyroots/blob/main/images/pharo-polynomial-constructor-method.png)
