This page is dedicated to explaining things that have made the website faster. It was working great before but these things made it run faster and are worth noting for future projects or to manipulate if we need to or reuse to make it faster somewhere else if possible.

## Fonts
Previously the fonts were downloaded from the url everytime the page loaded. This meant that the correct font wouldn't load right away and the user would see a fallback font.
</br>[ADD PICTURES OF FONT LOADING IN NETWORK LAST]</br>
Installing and using the package `gatsby-plugin-prefetch-google-fonts` found [here](https://www.gatsbyjs.com/plugins/gatsby-plugin-prefetch-google-fonts/) would preload the fonts so it is not downloaded after the site loads but stored in the cache.
[More info can be found here](https://maxrozen.com/2019/10/10/prefetch-google-fonts-with-gatsby/) on prefetching the google fonts

Another package was added called `webfontloader`. This package helps with loading the fonts before the page loads and was used in the `ClientSideRedner` optimisation component.
```
const WebFontConfig = {
      google: {
        families: ["Josefin Sans", "Poppins"],
      },
      classes: false,
      timeout: 1000,
      active: Home, // invoked when fonts are active
    }

    import('webfontloader').then(WebFontLoader => {
        WebFontLoader.load(WebFontConfig);
    })
```
it should be noted that the import should be done like this to avoid any 'window not defined in server rendering' errors.

## Server Side Rendering
This one I am not too sure how it works yet. Essentially using react hooks and specifically `effects` to simulate a `componentDidMount` function that is available in React. So it checks to see if the components are loaded first and then shows the html children. It will not show anything until the react components are loaded. It can be made into an abstract class and wrapped around other components to provide this speed boost. Source can be found [here](https://joshwcomeau.com/react/the-perils-of-rehydration/)

This is the code to create the abstract class a one component in a file:
```
import React from 'react';

function ClientSideRendering({children, ...delegated}) {
    const [hasMounted, setHasMounted] = React.useState(false);

    React.useEffect(() => {
        setHasMounted(true);
    }, []);

    if(!hasMounted){
        return null;
    }

    return (
        <div {...delegated}>
            {children}
        </div>
    );

}

export default ClientSideRendering;
```