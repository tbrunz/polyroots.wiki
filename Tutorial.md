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
