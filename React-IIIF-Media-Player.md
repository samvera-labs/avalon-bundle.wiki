The Media player for avalon-bundle is an external NPM/Yarn packaged player, `react-iiif-media-player` imported into avalon-bundle as a front-end dependency handled by webpacker.  

https://github.com/avalonmediasystem/react-iiif-media-player

The package exports a React component, which we can place within React code in our application and use like any other component. 

#### Add the package from NPM/Yarn registery
`yarn add react-iiif-media-player`

#### General Usage

Within `avalon-bundle`, import the packaged component in a React script:
`app/javascript/react/containers/IIIFMediaPlayerContainer.js`

and use as follows:

```
import React from 'react';

// The imported player
import IIIFMediaPlayer from 'react-iiif-media-player';

const IIIFMediaPlayerContainer = () => <IIIFMediaPlayer />;

export default IIIFMediaPlayerContainer;
```

## Developing on react-iiif-media-player
For developing on `react-iiif-media-player`, there are 2 ways of working with the package before bumping the version and pushing to the NPM/Yarn registry.

### Develop directly on the standalone application locally 
Clone the repository:
`git clone https://github.com/avalonmediasystem/react-iiif-media-player`

`cd react-iiif-media-player`

`yarn start`

Visit `http://localhost:3000/` in your browser.

The component is initialized from the following location: `demo/src/`

And the React application source files live in: `src/`

### Test your local changes in `avalon-bundle`
To test your local changes within `avalon-bundle` before pushing to the `react-iiif-media-player` NPM/Yarn repository, do the following:

`cd avalon-bundle`

Remove registry reference to the package:

`yarn remove react-iiif-media-player`

Import your local version of the package:

`yarn add file:/path/to/local/folder`  

ex: `yarn add file:/Users/aja0137/Documents/nulib-repositories/avalonmediasystem/react-iiif-media-player`  

To get your file path, `cd` into your local cloned repo for `react-iiif-media-player` and run `pwd`.  Copy your path.

Test your changes, and keep in mind any new updates made to your local version of `react-iiif-media-player` will need to be re-imported.  Changes are not automatically included.  Yarn moves the files into `avalon-bundle` on each import.

[ Instructions here ]

