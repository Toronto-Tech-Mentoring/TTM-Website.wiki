## _Welcome to the TTM-Gatsby wiki!💜_

The README.md file for this repository has the basic information about the Gatsby starter. Please feel free to ask if there are any questions. We are currently working on a CI/CD with Netlify. 

### Get Started Developing
To get started, clone the repository by doing 
```git clone https://github.com/Toronto-Tech-Mentoring/TTM-Gatsby.git```

Navigate to your local repository until you're in the working directory containing the **package.json** file
Now you have to install all your node modules/dependencies. 

```npm install```

This should install the **gatsby cli** but in the case that it doesn't, run:
```npm install -g gatsby-cli```

You can serve up your local dev environment now through
```gatsby develop```


### Docs
🚀 More information about the Gatsby starter can be found [here](https://www.gatsbyjs.com/docs/)

## CSS Styling
### Photos and Illustrations
Please use SVG's when possible and through the CTTO Figma File.
### CSS Modules
We are using ```CSS Modules``` for styling the components. What are CSS modules you might be asking? It's just regular css with a ```.module.css``` extension (example: about.module.css) that is scoped to the page/component you apply it to. 
[Series on CSS modules from CSS tricks](https://css-tricks.com/css-modules-part-1-need/)

The main advantage of ```CSS modules``` over regular CSS is that all of us can work on a component/page without worrying about if we are going to interfere with other members CSS.

Here is how an example workflow will look, let's say you are designing the Navbar component, this will reside in the components folder, create a new file call Navbar.module.css and this is where all of the styles pertaining to the Navbar.js component will go. Make sure to import the styles you just created into the Navbar.js component and thats it.

This is just a proposal, so try it out and see if you like it!

### Deployment
This site is deployed on **Netlify** and there is automatic deployment whenever a PR is merged into the _master_ branch! 

### Following Figma design

To be close to the visual and aesthetic effect desired by the designer or client, sections, images and fonts sizes and ratio should be close to figma definition. That's mean heights, widths, margins should not be much different from Figama markup. Ask to another developer or the designer if not found.

We recommend to use standard constant values for font sizes instead of css calc formulas. 

### Clean code

- Make your code easy to read and to follow for yourself and other developers.
- Use meaningful names for components, classes, functions and variables.
- To be consistent, follow follow others programmers and try to harmonize practices, techniques and styles.
- When necessary explain your code with comments.
- Review your code before commiting. 
- Do not push commented out code except if it is someone else code you need to isolate to fix an issue. 
- Fix all the warnings caused by your code.
- Delete replaced solutions, preferably before its replacement.





