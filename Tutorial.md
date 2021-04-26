
I created a solution in Pharo last year for [**Cardano's Formula**](https://en.wikipedia.org/wiki/Cubic_equation#Cardano's_formula) used to solve for the roots of a cubic polynomial analytically.  However, in my solution (implemented as a quick script in a Playground), I didn't bother with the _casus irreducibilis_, or "irreducible case", which arises when the equation has 3 real roots...

Recently I ran across another reference to Cardano's formula, and decided to write a Pharo implementation that included [**Viète's Formula**](https://en.wikipedia.org/wiki/Cubic_equation#Trigonometric_solution_for_three_real_roots), a clever use of a trigonometric identity to solve the irreducible case -- and avoid the need to take cube roots of complex numbers.  But why stop there?  I.e., I might as well include the [**Quadratic Formula**](https://en.wikipedia.org/wiki/Quadratic_formula) and [**Ferrari's Formula**](https://en.wikipedia.org/wiki/Quartic_equation#The_general_case,_along_Ferrari's_lines) for finding the roots of 4th-order quartic polynomials.

Pharo doesn't have native complex numbers, but the [**PolyMath**](https://github.com/PolyMathOrg/PolyMath) library adds them.  I wanted to make a quick & simple solution that doesn't require loading that library.  I also decided to make a Pharo application out my solution; that is, create a package & class.  And put everything in a GitHub repo...

So let's create a tutorial on how to do this in Pharo!

- Tutorial 01 - Getting Started
- Tutorial 02 - Creating a Class
- Tutorial 03 - Creating a Method
- Tutorial 04 - Initializing Classes & Instances
- Tutorial 05 - Creating Accessors & Constructors
- Tutorial 06 - Running the Application
