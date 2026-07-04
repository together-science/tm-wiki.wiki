A lot of math can be written together.math, and a lot of it verified. But you need to be precise in how you tell together.math what you mean to say. Here are some topics that require a specific "syntax" (way of writing things):

## Calculus

* Type "d." to create a "differential d" that goes before your differential variables. If you simply type "dx", together.math will not recognize that you meant a differential. 
* Type "diff." to create a differential operator like $\frac{d}{dx}$. You can also create a fraction and then fill in the numerator and denominator with "d." and "d.x" (x as an example here), but you will find that using "diff." is easier. Use "diff/" to place the operand into the numerator of the fraction instead of behind the operator.
* Type "int." to create an indefinite integral. The term that you integrate must end in a differential variable (e.g. type "d.x")
* Type "defint." to create a definite integral. Specify the bounds in the placeholders. The term that you integrate must end in a differential variable (e.g. type "d.x")
* Type "bounds." to create an expression "in the bounds of" (typically containing a stem function of your integral). Specify the bounds in the placeholders

## Linear Algebra

* Support for linear algebra is very limited right now. We will improve it in the near future. 
* To mark a variable as a vector (with an arrow above it), type "vec." before the variable name (no space after it). Example: Type "vec.a" to produce $\overrightarrow{a}$.
* You cannot presently write literal vectors or matrices 

## Expressing multiple solutions

Many problems have more than one solution. together.math doesn't (yet) let you write multiple equations linked by AND or OR clauses, but instead uses set-notation to express solutions. Take for example the equation 

$$
x^2 = 1
$$

The solutions for $x$ are $x=1$ and $x=-1$. 

In instant feedback, together.math will accept partial solutions such as $x=1$. If the line is marked is correct this means that together.math thinks you found a valid solution. It does not mean that you found all valid solutions. To verify that you found all solutions, use the "solutions()" pseudo-function and compare it to a set of values:

$$
solutions(x) = \\{1, -1\\}
$$

Alternatively, can compare the variable to the set of solutions. If together.math sees a single variable or tuple compared to a set, it will assume that you meant this as short-hand for solutions(variable):

$$
x = \\{1, -1\\}
$$

is the same as

$$
solutions(x) = \\{1, -1\\}
$$

When you have systems of equations with multiple variables, you can use tuples - lists of terms in parentheses - to validate them. If we assume e.g. that $y=0$ for all solutions of $x$, we write:

$$
solutions(x,y) = \\{(1,0), (-1,0)\\}
$$




