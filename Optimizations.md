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
it should be noted that the import should be done like this to avoid any 'window not defined in server rendering' errors. [Source](https://github.com/typekit/webfontloader/issues/383)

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

## SVG Optimisation

It seems the loading SVGs as img tags creates a longer loading time for the images. All the other html elements are rendered before them. Sometimes the alt-text is even shown in place of the image before it loads. This didn't seem to be a network issue as the files were stored locally. In order to fix this issue, load the SVGs as components. Read more about them [here](https://blog.logrocket.com/how-to-use-svgs-in-react/) for general react and [here for gatsby specific](https://www.gatsbyjs.com/plugins/gatsby-plugin-react-svg/).

Basically for gatsby, it involves adding a plugin called `gatsby-plugin-react-svg` (`npm install --save gatsby-plugin-react-svg`) and adding this to the plugins in `gatsby-config.js`
```
{
      resolve: "gatsby-plugin-react-svg",
      options: {
        rule: {
          include: /(skyline|timeline|bottom-line)/,
        },
      },
    }
```

### NOTE ON USING PNGs
Images that are normally pngs should not be exported as SVGs from figma. This creates a huge delay in loading when the plugin tries to render an SVG that is normally a png. Instead import the png but make sure that the name of the png does not include any string that is referenced in the gatsby-config.js for the `gatsby-plugin-react-svg`

## Image Optimsation

Following the use of `gatsby-image` plugin [here](https://www.gatsbyjs.com/docs/gatsby-image/), the original sized jpgs (which can be quite large) are optimised for the website before loading. However due to the fact that using `useStaticQuery` hook of this plugin does not allow variables in the query, the filename could not be edited for reuse.

Following the suggestion made [here on stack overflow](https://stackoverflow.com/questions/55122752/reusable-gatsby-image-component-with-dynamic-image-sources), the file ImageOptimisation.js is created whereby all images are sent to be optimised before loading. Thus the filename and className can be sent as props. The only issue to be aware of here is that if there are tons of images, it can slow the loading as it optimises all in one go.