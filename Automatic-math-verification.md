# Basics:

together.math can give you instant feedback on your work with automatic verification. It can assess the correctness of what you write for a number of mathematical topics including basic arithmetic, algebra, and calculus. To do so, you need to help it understand what your assumptions are. Here is how you do that:

* Switch on "Instant feedback". You can turn it on for the whole document in the document settings, or in the settings for each individual section. 
* Without further assumptions, together.math will evaluate relations (comparisons) to see whether they are true by themselves.
* When it finds lines with no left side (common when you are simplifying a term), it will compare the right side of the equation to the right side of the equation above it, using the comparison operator in the current line.
* Validation happens when you leave the math field.

## Assumptions:

In most homework tasks, you are given a problem statement. This typically contains "assumptions" that you are to use to do the rest of the work. For example, the problem "If Bill is 160 cm tall and Mary is 2 cm taller, what is the sum of their heights in cm?" has the assumptions:

$$
\\begin{align}
h_{Bill} &= 160&\quad (*1) \\
h_{Mary} &= h_{Bill} + 2&\quad (*2) \\
x &=h_{Mary} + h_{Bill} &\quad (*3)
\\end{align}
$$

This is of course only one possibility for naming the variables and setting up the problem. In together.math, we mark assumptions with asterisks in parentheses like "(*)" in the right comment field. They can also include numbers like in (*1). 

When assumptions are present in a section, together.math solves the problem for all variables involved (in this example, $h_Bill$ and $h_Mary$) and then uses those solutions to see whether any other math is consistent with them. For example, if you were to write

$$
x = 2 * h_{Bill} + 2
$$

together.math will substitute the values it figured out for $h_{Bill}$ ( $160$ ) and $x$ ( $322$ ) and conclude that $322 = 2*160 + 2$ is true. 

## Global assumptions

Sometimes, problems have many questions attached. Perhaps some variables and their values are stated for a whole problem set. You can make these **global** assumptions by marking them with a double asterisk in parentheses like (**1), in the comment field. They will be used in every section. 

## Declaring variables

Problems can get very complicated when constants are involved - variables that together.math is not supposed to solve, but leave alone. When together.math thinks it has to solve two equations for nine variables, it might very well go into a tailspin in the attempt. That's when it is important to declare what variables should be solved for. Use the "variables:" syntax for this purpose: 

$$
variables: x,y
$$

Another reason to declare variables is to override units. If physical units are "on", they will be recognized, and all of a sudden you cannot use "m" to mean the mass of an object in a physics problem. Declaring the variable solves that problem - but of course the unit is now not visible. Be careful not to mix the two uses of a name, and if you declare variables, make sure always to declare ALL the ones you mean to solve for. 

## Physical units

together.math knows all SI and many useful imperial units, such as "m" or "kg". You can enable units in settings. Note that when you do, their names are not available as variables, so you could not e.g. use a variable named "m" for mass, unless you explicitly declare this variable (see above). To see a list of units, visit our [Physical Units](Miscellaneous#units-included-in-togethermath) page. Visually, physical units render as straight-up typeface in blue, whereas variable names are _italicized_ and the color of regular text.

## More than one solution

See [this page](Specific-math-topics#expressing-multiple-solutions) to learn about expressing multiple solutions (e.g. for quadratic or cubic equations)
