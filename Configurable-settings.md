## Overview

In together.math, there are 3 kinds of settings:

1. User settings. They are configured in the "Settings" menu in the document page (we will add a "Settings" entry to the home page menu soon). User settings are stored in the user account, and apply across all the user's documents and activities.

2. Document settings. They are configured by clicking the gear icon on the right edge of a document title (on the document page). These settings are stored within the document, and apply only to it.

3. Section settings. They are configured by clicking the gear icon on the right edge of a section title (on the document page). These settings are stored within the document, and apply only to the section they are in. They override document settings. All section settings are initially set to defer to document settings. 

## User settings

### Math keyboard

Controls whether you want a virtual keyboard to be displayed when you edit math. You can choose that have it visible on all platforms, only on mobile devices, or never. 

### Experimental settings

We may enable this option in the next few weeks. If you see it, you can turn it on a try some features that we are playing with, but not that we are not confident that we want to put them into the product. We will list these features here. 

## Document settings

### Instant feedback

Switching this on will verify your math every time you exit a math edit field. See ["Automatic math verification"](Automatic-math-verification) for more details.

### Physical units

If you select this option, math display and instant verification will recognize physical units. Physical units are rendered straight, whereas variables are in _italics_. See ["Physical units"](Miscellaneous#units-included-in-togethermath) for more details.

### Available to copy with link

Do not use this option. It is deprecated. 

### Epsilon for equality

When together.math verifies math, it sometimes cannot do it symbolically and switches to numeric math. This will accumulate small errors - the more complicated the term, the greater the potential error. Epsilon controls how much two quantities can differ and still be considered equal. This should always be a very small amount.

### Math font size

If you want math to appear bigger for readability, or smaller so you can fit something complicated, change the font size. Use Percentages. Consider changing it only for a section, not the whole document.

### Enable PyScript

PyScript is a very powerful way to extend your math. But it also adds substantially to the load time for a document. Enable this only if you are actually using PyScript in your document. 

### Libraries for PyScript

Select more (or fewer) libraries (packages) to available for the "import" statement here. For a list of libraries available in PyScript, click [here](https://pyodide.org/en/stable/usage/packages-in-pyodide.html).

### Font style

For a more academic look to your homework, select a serif font. 

## Section settings

Instant feedback, physical units, epsilon for equality, and math font size can also be configured on a per-section basis. Such settings override the document settings for the section you apply them to.

