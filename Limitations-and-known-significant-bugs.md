## Planned features ("coming real soon now"):
* Functions.
* Sub-sections for case-work.
* "Desired result" specification
* Mixed fractions
* Work-flow for homework
* Secure submissions
... this list is not complete ...

## Limitations of this preview release (If you run across something that doesn't work, let us know at [info@together.science](mailto:info.together.science) or check our help center or discord forum. Additionally, there will always be a few issues that are already fixed and are slated to go live in a few days, you will not see those listed here.  
* together.math cannot express linear algebra in this release.
* When we add the linear algebra editor work, it is likely that we will still not be able to verify such math, due to backend limitations.
* Our backend does not know (today) that log(a*b) = log(a) + log(b). That limits verification of log math.

## Known significant bugs:
* You can hang the equation solver by making things complicated enough. You should be able to reload the page. As a rule of thumb, declare your variables when there are more than two. 
* Of course you can write code to hang PyScript, and with it together.math.
* We need to add a mode where feedback and PyScript are automatically turned off when reloading after a hang.
* Work with physical units can run into symbolic backend bugs that make instant feedback fail.
* We will write more up as they come in ...