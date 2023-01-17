A lot of math can be written together.math, and a lot of it verified. But you need to be precise in how you tell together.math what you mean to say. Here are some topics that require a specific "syntax" (way of writing things):

## Calculus

* Type "d." to create a "differential d" that goes before your differential variables. If you simply type "dx", together.math will not recognize that you meant a differential. 
* Type "diff." to create a differential operator like $\frac{d}{dx}$. You can also create a fraction and then fill in the numerator and denominator with "d." and "d.x" (x as an example here), but you will find that using "diff." is easier.
* Type "int." to create an indefinite integral. The term that you integrate must end in a differential variable (e.g. type "d.x")
* Type "defint." to create a definit integral. Specify the bounds in the placeholders. The term that you integrate must end in a differential variable (e.g. type "d.x")
* (coming soon) Type "bounds." to create an expression "in the bounds of" (typically containing a stem function of your integral). Specify the bounds in the placeholders

## Linear Algebra

* Support for linear algebra is very limited right now. We will improve it in the near future. 
* To mark a variable as a vector (with an arrow above it), type "vec." before the variable name (no space after it). Example: Type "vec.a" to produce $\overrightarrow{a}$.
* You cannot presently write literal vectors or matrices 

## Problems with multiple solutions

* Many problems have more than one solution. Take for example the equation 

$$
x^2 = 1
$$

The solutions for $x$ are $x=1$ and $x=-1$. To tell together.math about all solutions, write

$$
solutions(x) = \leftbrace1, -1\rightbrace
$$


