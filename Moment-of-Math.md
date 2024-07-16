Moment of Math (MoM for short) is a classroom activity and practice tool that can give you an unlimited supply of practice problems for algebra.

**Students**:
Come to solve a challenge for a few minutes, or participate in an online competition! In MoM, your work counts toward your score, and you can send a transcript of what you did to your teacher, or a friend! 

**Teachers**: 
* You can create assignments of multiple problems in MoM and send them to your class, either with individualized parameters or with all common numbers.
* No matter what you choose, MoM will make it trivial for you to assess the correctness and review the work of your students.

## Scoring
Every problem in MoM has
* a difficulty, 
* a minimum number of lines of work to show,
* and a maximum number of work lines allowed.

Your maximum score for a problem is the difficulty - e.g. solve a problem of difficulty 5 correctly and with showing the right amount of work, get 5 points.

Lines of work are assessed according to the following criteria: Text lines don't count. You can write them for your teacher or for yourself, but MoM will ignore them. Math lines fall into the following categories:

* Expressions that stand alone are considered neutral and don't count towards the score. Example: $5+1+6+7$.
* Tautologies are also considered neutral and do not count. Example: $a=a$.
* Mathematical statements that MoM can assess to be correct (marked with green dots when instant feedback is enabled) count as one line of work each:
  1. Equalities or inequalities that can be verified without context, such as $4+1=5$
  2. Equalities or inequalities that are consistent with the system of givens stated for a problem. For example, if you wrote a line  
$let\\;a=5$  
then a line stating that   
$a=4+1$  
or  
$a>2$  
will each be counted as one correct line of work.
  3. Equalities or inequalities can be split across 2 lines. If you write a line stating  
$$5=3+2+2$$  
followed by a line  
$$=4+1$$   
then the latter line is also deemed correct: Every half-equality of half-inequality (i.e. a relation sign followed by an expression, but no left side of the relation) is compared to the right side (or simple expression) of the line above. 
  4. Mathematical statements that are wrong with or without the context of givens (marked with red dots when instant feedback is enabled) count as an incorrect line of work.
  5. Statements that are incorrect, but would be correct if the preceding line of work had been correct, are counted as "relatively correct" (marked with orange dots) if partial credit is enabled. As an example, in the block  
$$\\begin{aligned}
let\\;a&=3+3 \\
a&=5 \\
a&=2+3
\\end{aligned}$$
the second line will be marked "wrong", but the third line will be "relatively correct". Note that this is assessed heuristically and there is only a limited number of cases where MoM/together.math can come to this conclusion.

Notes:
1. In systems of equations with multiple solutions (such as $x^2=1$), statements that are only true about one/some of the solutions, but not all, are considered correct. An example would be $x=1$. You will see them marked with a light-green dot as compared to a solid green dot. This enables you to reason about multiple cases separately. 

## Rubrics
A rubric is a TypeScript structure that specifies the parameters for calculating scores from line counts. In particular, you see below the parameters currently used for **MoM** and **Solution Showdown 1**:
* Note that Work and Answer correctness count equally (each with a weight of 0.5),
* correct and incorrect lines counter each other (weights of 1 and -1, respectively)
* relative correctness is worth half of actual correctness (weight of 0.5).
* No work points are given for submitting less than the required minimum of lines
* above the maximum amount of lines, the score diminishes linearly over twice the spread of the target number of lines.
  
<img width="654" alt="image" src="https://github.com/user-attachments/assets/5d23521c-1383-49f2-a11f-28b597b4cfa0">  
  
The current rubric parameters for MoM (and Solution Showdown 1) are:  
  
<img width="266" alt="image" src="https://github.com/user-attachments/assets/ba597032-6ec3-4232-8455-50e210a455bd">  
  
Along with the formula:  
  
<img width="761" alt="image" src="https://github.com/user-attachments/assets/ed8c9dae-aa4d-4115-8efc-c0e30f679416">
    


