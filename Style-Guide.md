Conventions and style guide for react is unopinionated. There is a general style that is used by AirBnb but in general it is just important to stay consistent.
[Source](https://github.com/airbnb/javascript/tree/master/react)

## Imports
Separate package imports from local imports. Space at the last import
```
import React from 'react';

import SomeClass from '../../src/component';

```

## Naming Conventions
- Class and components - UpperCamelCase
- Function & Variables - lowerCamelCase
- CSS classes - dashed-names (DO NOT USE single letter names or non descriptive)

## Following the mock-up
To reproduce the visual effect and the esthetic expected by the designer, the styles and layouts should be close enough to the Figma mock-up regarding:
- Sizing and aspect ratio: width and height
- Spacing: margins and padding
- The fonts: family, size, weight, color 

[[images/mock-up.png|width=500px]]

## An easy way to determine your CSS calc formula

To follow the mock-up heights, widths, and margins responsively and while using CSS calc formula, you can use the google spreadsheet found here (or an Excel file) to determine exactly the coefficients. The tool gives you a line equation based on a table you need to fill by giving the values at two different viewport (screen size) points. Check the example below if you want to build your own tool using MicroSoft Excel.

[[images/calc-formula.png|width=400px]]


