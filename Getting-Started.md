# Getting Started

## Webpack application features

### Bundling / Chunking
Webpack is used here for bundling all our application into 2 packages:
 * A vendor one, supposedly not changing often
 * An application one, regrouping all the actual application code

This is the minimum setup but this could be optimized further. Plus, some of the other elements directly fetched from CDNs, such as the FontAwesome icons, could also benefit from a bit of bundle rethinking.

There are three Webpack setup, the first two extending a common one:
 0. [Common](https://github.com/LamSonFei/wonton-plate/blob/master/webpack.common.js)
   a. Bundling / chunking definitions
   b. Loaders definitions
   c. Index.html generation from [template](https://github.com/LamSonFei/wonton-plate/blob/master/src/index.html) + generated bundles
   d. PWA setup
   e. Roots for the modules - this allows the shortening of imports paths
 1. [Development](https://github.com/LamSonFei/wonton-plate/blob/master/webpack.dev.js)
   a. Development server
   b. Source map
   c. Hot module replacement
 2. [Production](https://github.com/LamSonFei/wonton-plate/blob/master/webpack.prod.js)
   a. Tree shaking
   b. Final bundle analysis
 3. [Test](https://github.com/LamSonFei/wonton-plate/blob/master/webpack.test.js)
   a. Roots for the modules
   b. Node.js test context setup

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