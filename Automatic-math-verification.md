# Basics:

together.math can give you instant feedback on your work with automatic verification. It can assess the correctness of what you write for a number of mathematical topics including basic arithmetic, algebra, and calculus. To do so, you need to help it understand what your assumptions are. Here is how you do that:

* Switch on "Instant feedback". You can turn it on for the whole document in the document settings, or in the settings for each individual section. 
* Without further assumptions, together.math will evaluate relations (comparisons) to see whether they are true by themselves.
* When it finds lines with no left side (common when you are simplifying a term), it will compare the right side of the equation to the right side of the equation above it, using the comparison operator in the current line.
* Validation happens when you leave the math field.

## Assumptions:

In most homework tasks, you are given a problem statement. This typically contains "assumptions" that you are to use to do the rest of the work. For example, the problem "If Bill is 160 cm tall and Mary is 2 cm taller, what is the sum of their heights?" has the assumptions:

$$
\\begin{align}
h_{Bill} &= 160 cm&\quad (*1) \\
h_{Mary} &= {h_Bill} + 2 cm&\quad (*2)
\\end{align}
$$

This is of course only one possibility for naming the variables and setting up the problem. In together.math, we mark assumptions with asterisks in parentheses like "(*)" in the right comment field. They can also include numbers like in (*1). 

When assumptions are present in a section, together.math solves the problem for all variables involved (in this example, $h_Bill$ and $h_Mary$) and then uses those solutions to see whether any other math is consistent with them. For example, if you were to write

$$
h_Mary = h_Bill + 2 cm
$$

