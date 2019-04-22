# Getting Started

## Webpack application features

### Bundling / Chunking
Webpack is used here for bundling all our application into 2 packages:
 * A vendor one, supposedly not changing often
 * An application one, regrouping all the actual application code

This is the minimum setup but this could be optimized further. Plus, some of the other elements directly fetched from CDNs, such as the FontAwesome icons, could also benefit from a bit of bundle rethinking.

There are three Webpack setup, 2 and 3 extend the common one:
 1. [Common](https://github.com/LamSonFei/wonton-plate/blob/master/webpack.common.js)
   * Bundling / chunking definitions
   * Loaders definitions
   * Index.html generation from [template](https://github.com/LamSonFei/wonton-plate/blob/master/src/index.html) + generated bundles
   * PWA setup
   * Roots for the modules - this allows the shortening of imports paths
 2. [Development](https://github.com/LamSonFei/wonton-plate/blob/master/webpack.dev.js)
   * Development server
   * Source map
   * Hot module replacement
 3. [Production](https://github.com/LamSonFei/wonton-plate/blob/master/webpack.prod.js)
   * Tree shaking
   * Final bundle analysis
 4. [Test](https://github.com/LamSonFei/wonton-plate/blob/master/webpack.test.js)
   * Roots for the modules
   * Node.js test context setup

### Code splitting with loaders
Webpack is _unfortunately_ used quite intensively in the application code, especially through loaders.
These loaders allow the import of HTML and/or CSS code in the Web Components definitions written in Javascript.

For instance, this allows the import of CSS styling like this:
```
import './styles.css';
```
Or the retrieval of an HTML string:
```
import tpl from './template.html'
```
To import a CSS file as a string, the raw loader needs to be called explicitly:
```
import css from '!!raw-loader!./styles.css';
```
The last one is particularly useful when using Shadow DOM and the style needs to be injected in the HTML template.

### PWA
### Static assets

## External libraries
### RxJS
### Lodash
### Google Firebase - Firestore

## Application structure
### Components
### Widgets
### Pages

## Mixins
### Why?
### How?

## Wonton Template
### Code structure
### Element rendering and styling
### Shadow DOM and references
### Listeners lifecycle

## Log
### Service
### Level setting

## Internationalization
### Service
### Mixin

## Routing
### Service
### Link

## Browser detection
### Mixin
### NOT FOR FEATURES DETECTION

## Stores
### Simple store
### Local storage store

## Testing
### Mocha / Chai
### JSDOM (and current limitations)