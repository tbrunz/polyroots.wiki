
How to use this constructor method?  Open a **Playground** and ask our **Polynomial** class to make us an instance.  For example, suppose we have the polynomial equation
```
x^4 + 2x^3 - 13x^2 -14x + 24 = 0
```
We can create this and ask it to find its roots with the method we created earlier:

![](https://github.com/tbrunz/polyroots/blob/main/images/pharo-polynomial-create-in-playground.png)

Since arrays grow in the direction of their highest-indexed element, it makes sense to be consistent with that convention and grow the coefficients in the same direction.  Hence, we'll make the left-most coefficient in the array (index of 1) be the least significant coefficient (in this case, 24).

Once we ask our instance to "solve itself", where is the result?  We wrote the **findRoots** method to return the number of real roots, not the answers...  In the above example, we expect to get the number **4** (four real roots).  The roots are in arrays within the object, in its **realRoots** and **imagRoots** arrays.  Or, they _will be_ -- once we write the code to solve a 4th-order polynomial!

Yet we can run what we have already... But if we run the code above (which _will_ execute), it can't possible work(!?)  Instead, it will open the Pharo Debugger to complain, because we send the **rootsOfDegreeFour** message to our instance, **poly**, which will respond by throwing a **did not understand** (DNU) error.  The cool thing about the Pharo Debugger is that it will allow us to correct typos, or even create a method that's missing -- and continue from where the error stopped execution!
