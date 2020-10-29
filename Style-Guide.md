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
To reproduce the visual effect and the esthetic expected by the designer, the styles and layout should be close enough from Figma mock-up regarding:
- The spacing: margins and padding
- Images, html elements, component aspect ratio: width and height 
- The fonts: family, size, weights, color 
