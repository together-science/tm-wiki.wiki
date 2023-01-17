## Here is how you work with math lines:

* Math lines have 4 fields. The most important one is roughly in the middle: The math field. Use it to type equations, terms, or whatever you feel like. 
* At the left edge of a math line, there is a small field for a label. When you start from a numbered equation, you might want to put its number here. 
* To the right of the label field, there is a small field for logic operators. Use it to write "=>" for implications and "<=>" for equivalence relationships. 
* At the right edge of the math line, we have a field for text comments. Use it to point out what you did in a line, like "divided by 2"

## What math does together.math understand?

together.math can write and display lots of math. It can also verify a certain amount of it:

* Variable names - simple names ( $x$ ), multi-character names ( $quantity$ ) or indexed_names ( $height_{Bill}$ ). Greek letters are allowed. Numbers can only be following characters.
* We made the choice to allow multi-character variable names. This has important consequences for implicit products: You might be tempted to write $ax$ to mean the product of $a$ and $x$, but in together.math, you need to remember to place a space in between: $a\\;x$
* Basic arithmetic - addition (+), subtraction (-), multiplication (*), division (/). You write these items as you would in any text editor.
* Powers (^) and roots (square- and nth). To write powers, use the "^" character, as in "x^2". To raise to a complicated power, use parentheses like in "x^(n+1)". To write a square root, type "sqrt." (the dot is important) and watch the appropriate symbol appear. Now fill in the placeholder for the argument. Other roots are written with "nroot."
* exponential function and logarithms - exp(x), $e^x$ natural (ln(x), log(x)) and with arbitrary bases (log_n(x)). To write a log in base 10, write "log_10(x)"
* sin (sin(x)), cosine (cos(x)) and other trigonometric functions.
* together.math also understands some calculus, see the [Special Topics](Specific-math-topics) for more.

* A note about fractions: together.math will format these automatically for you. To make sure that a whole term ends up in the numerator or denominator, use parentheses, or start writing the parts after together.math creates the fraction. together.math will remove unnecessary parentheses later, once it understands what you wanted to do. 

In instant feedback mode:
* When together.math doesn't understand the math you put in, it will put an orange border around the line. If your math was valid and you want the border to go away, write "(nc)" for "no checks" in the comment field. 
* When together.math thinks your math was understandable, but incorrect as far as it can tell, it will put a red border around the math line. If your math was correct and you want the border to go away, write "(nc)" for "no checks" in the comment field. See the first math line in the welcome document for an example. 

## Reserved names

e, i and pi are reserved constant names. 

## Physical units

together.math knows all SI and many useful imperial units, such as "m", "kg" or "in". To see a list of units, visit our [Physical Units](Miscellaneous#units-included-in-togethermath) page.

## Navigating with Tab and Enter

Arrow keys will get you wherever you want to go. But mostly, you are using only the math and comment fields of a math line. Tab and Shift-Tab will navigate using only these fields. Enter will leave the line and go down, but it will also create a new line if you are at the end of a section. 

## Working without the keyboard

### Menu bar

When you edit a math line, you see the menu bar. In the center, you will find buttons to duplicate both sides of an equation, only the right side, or to duplicate and make all trivial calculations. If you click the "..." menu just to the left, you will find an entry to start your work from a numbered equation, if you have any. 

### Context menu (right-click)

When you right-click a math line, you bring up the context menu. It lets you mark the line as an assumption or numbered equation, perform all trivial calculations (as though using a calculator) or flip the sides. If you right-click a variable, you might have more options: If there are numbered equations with only that variable on the left side elsewhere in the document, then you can substitute the variable with one click. Additionally, if your equation is a quadratic normal form for that variable, then together.math will offer to insert the quadratic formula for you, with all the correct terms. 

### Drag-and-drop math
One of our favorite features is drag-and-drop math. You can select parts of terms with your mouse, and drag them to the other side of an equation. This will create a new line with the transformed equation, with all the right comments and logic operators. Other drag-and-drop gestures are under development and we will share them soon.

## Full list of commands for writing special math

### Fully supported:
* +- - plus/minus
* \>= - greater than or equal to
* \<= - less than or equal to
* != - not equal to
* approx - the approximate comparison
* sqrt. - square root
* nroot. or root. - n-th root
* abs( - creates the vertical bars for the absolute value function

### Calculus (fully supported):
* d. - the differential "d" for calculus. Needs to be followed by a variable. Use this in integrals. Use diff. for an easier time with differentiating. 
* p. - the "partial operator delta" ( $\\partial$ ). Needs to be followed by a variable.
* int. - creates an indefinite integral
* defint. - creates a definite integral
* diff. - creates a differentiation operator

### Symbols for writing only, not for verification / feedback:
* infinity - the infinity symbol
* vec. - prefix for a vector variable
* product. - creates the product operator ( $\\Pi$ )
* sum. - creates the sum operator ( $\\sum$ )
* equals. - you need this to write things like "i=1" in the base of a sum or product. Write "iequals.1"
* del. or nabla. - creates the Del or Nabla operator ( $\\nabla$ )
* laplace. - creates the Laplace operator ( $\\Delta$ )



